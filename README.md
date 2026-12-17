# @webship.co/workspace-forge

<!-- links:start -->
**Links:** [npm](https://www.npmjs.com/package/@webship.co/workspace-forge) · [GitHub](https://github.com/webship/workspace-forge) · [Issues](https://github.com/webship/workspace-forge/issues) · [Releases](https://github.com/webship/workspace-forge/releases) · [Webship Workspace](https://webship.co/docs/webship-workspace/1.0.x)
<!-- links:end -->

The forge family's shared base for [Webship Workspace](https://github.com/webship/workspace)
plugins. A forge plugin (`@webship.co/workspace-github`, `-gitlab`, `-bitbucket`) is one call plus its
provider:

```ts
import { registerForge } from '@webship.co/workspace-forge';
export function register(api: PluginApi) { registerForge(api, provider(api)); }
```

`registerForge` registers the credential the dashboard uses for the host (`api.addForge`, which
`gh`-based work such as the AI-items sync picks up), draws the row menu on every project whose git
remote is at the host (open the repository, the open issues and pull or merge requests in the modal,
open a request from the current branch in a terminal, copy the clone URL), the repository chip on
the card, and the "Clone a repository into this folder" option of New folder. The `ForgeProvider`
says what differs between forges: the host, the CLI, how a remote URL reads, where the pages are,
how the open issues and requests are listed, the command that opens a request, the clone URL.

A provider may also put entries of its own in the row menu with `menuItems(ctx)`: `<li>` items shown after "Open the
repository". A tracker of the same service (`@webship.co/workspace-tracker`) puts "Issues — get, analyze, work…" there, and
its entries take the place of the plain "Open issues" list, so the service keeps one button. Without it nothing changes.

## Install

```bash
npm install @webship.co/workspace-forge
```

In a member plugin of the family, as a dependency. A workspace gets it with that plugin: `bash core/scripts/plugins.sh --require <plugin> --with-needs`.

## Languages

The strings this package draws are in `i18n/en.json`, written from the sources by the core's extractor, and translated in `i18n/ar.json`. A plugin that registers through this package gets them on a dashboard that speaks more than English; an older one shows the English text.

After changing a text a person reads, run `WORKSPACE_APP=<core>/core/workspace-app npm run i18n` and add its translation to each catalog: `npm test` fails on a string that is not in the catalogs.

The owner's words: `label:` in a member plugin's settings names its menu button instead of the provider's, one string or one per language (`label: { en: Acme Cloud, ar: … }`), falling back to the provider's name; `ownerLabel()` in `src/i18n.ts`, read on an older dashboard as its English.

## Sponsor

Webship-js, its step packs, Webship Workspace and its plugins are free and open source. If they help your team, please [sponsor Webship](https://webship.co/sponsor). Sponsorship keeps them working with every new release of the platforms they test.
