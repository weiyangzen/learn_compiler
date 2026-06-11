# Research: sources/llvm-project/llvm/examples/OptSubcommand/Opts.td

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OptSubcommand/Opts.td`
Declarative option schema for the subcommand demo, defining `foo` and `bar` subcommands plus top-level/help/version and per-subcommand `uppercase` / `lowercase` flags. This file is the ABI/configuration source for the generated parser tables; study it as the authoritative visibility model, especially that `lowercase` is only registered for `foo`.
