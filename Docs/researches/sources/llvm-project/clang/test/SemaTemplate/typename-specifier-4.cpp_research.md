# Research: sources/llvm-project/clang/test/SemaTemplate/typename-specifier-4.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/typename-specifier-4.cpp`
Purpose: more dependent `typename`/`template` coverage around metafunction composition, redeclarations, ambiguous inherited types, and dependent using-declarations. Symbols include `metafun_apply2`, `swap_and_apply2`, `X0::Inner`, PR6268’s out-of-line dependent member definition, and `rdar8740998`/`rdar9068589`. Risks/study: ambiguous base lookup, dependent using declarations that resolve to values, and correct placement of both `typename` and `template`.
