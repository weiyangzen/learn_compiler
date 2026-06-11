# Research: sources/llvm-project/clang/test/CodeGen/user-func-gnu-inline-redecl.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/user-func-gnu-inline-redecl.c`
Purpose: checks that a later non-`gnu_inline` redeclaration/definition wins for optimization. `some_size`, `mycall`, and `yourcall` should all resolve to the out-of-line body returning `2`; risk is preserving GNU inline semantics too aggressively after redeclaration.
