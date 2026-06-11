# Research: sources/llvm-project/clang/test/Frontend/plugins-order.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/plugins-order.c`
Purpose: checks deterministic ordering between always-run plugin actions and command-added plugins. Study note: explicit plugin addition reorders only the command plugins around fixed “always-before/after” hooks.
