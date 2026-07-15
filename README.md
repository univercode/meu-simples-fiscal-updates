# meu-simples-fiscal-updates

Repositório **público** de distribuição das atualizações OTA (over-the-air) do
**Meu Simples Fiscal**. Não contém código — apenas os artefatos publicados como
**GitHub Releases**, consumidos pelo auto-updater (`Bootstrap`) embutido no app.

## Como funciona

O instalador (MSI) do Meu Simples Fiscal inicia um `Bootstrap` que, a cada
abertura com internet:

1. Baixa o manifesto `msf-latest.properties` da release mais recente.
2. Se o `build` remoto for maior que o local, baixa o fat jar, confere o
   **SHA-256**, troca de forma atômica e inicia a versão nova.
3. Sem internet ou com SHA divergente, mantém a versão local (offline-first).

A URL do manifesto é fixa e sempre resolve para a última release:

```
https://github.com/univercode/meu-simples-fiscal-updates/releases/latest/download/msf-latest.properties
```

## Estrutura de cada release

Cada release (tag `msf-build<N>`) contém dois assets:

| Asset | Conteúdo |
|-------|----------|
| `msf-latest.properties` | Manifesto: `build=<N>`, `url=<link do jar>`, `sha256=<hash>` |
| `msf-build<N>.jar` | Fat jar shaded do app (versão `<N>`) |

Exemplo de `msf-latest.properties`:

```properties
build=2
url=https://github.com/univercode/meu-simples-fiscal-updates/releases/latest/download/msf-build2.jar
sha256=<sha256 minusculo>
```

## Como publicar uma nova versão

No repositório do app (`meu-simples-fiscal`), com o [GitHub CLI](https://cli.github.com/)
(`gh`) autenticado:

```powershell
# Gera o MSI e publica a atualizacao OTA em um passo:
./build-installer.ps1 -PublishOTA

# Ou, se ja tem o fat jar em target/, apenas publica:
./packaging/publish-update.ps1 -Build <N> -Upload
```

O script cria/atualiza a release `msf-build<N>` e envia os dois assets
(`--clobber`). Os apps instalados se atualizam sozinhos na próxima abertura com
internet.

> **Nota:** os downloads são anônimos (repositório público), então o app não
> precisa de token embutido.
