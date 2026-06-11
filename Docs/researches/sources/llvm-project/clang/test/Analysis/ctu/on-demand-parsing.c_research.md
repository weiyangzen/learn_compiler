# Research: sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.c`
Linux-only CTU test using source-based on-demand parsing via `compile_commands.json` and `invocations.yaml` rather than prebuilt PCHs. It mirrors the C coverage from `ctu/main.c` and confirms imported semantics, macro diagnostics, implicit function behavior, and unsupported import failure under the on-demand pathway.
