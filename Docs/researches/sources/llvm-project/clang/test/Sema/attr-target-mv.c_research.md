# Research: sources/llvm-project/clang/test/Sema/attr-target-mv.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-target-mv.c`
Purpose: x86 function multiversioning semantic test for `__attribute__((target(...)))` under `-triple x86_64-linux-gnu`. Important symbols are families like `no_default`, `has_def`, `redecl*`, `redef*`, `mv_after_use`, overload/attribute-mixing cases, and unsupported FMV feature `sha`. Integration role: locks Clang Sema rules for default-version requirements, prototype enforcement, redeclaration identity, first-use restrictions, calling-convention/return-type consistency, and incompatibilities with `overloadable` / `no_caller_saved_registers`; risk/study note: many cases depend on declaration ordering, so this is a good map of the FMV state machine rather than codegen behavior.
