# Research: sources/llvm-project/clang/test/PCH/variables.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/variables.c`
Purpose: broad symbol/macro regression for variables, redefinitions, token pasting, and `__COUNTER__` across PCH load. The header phase declares `x`, `ip`, defines `z`, `z2`, macros like `MAKE_HAPPY`, `FUNCLIKE_MACRO`, and `UNIQUE`; the use phase triggers type/redefinition errors and checks that `UNIQUE(a)` continues incrementing (`a2`). Risk is macro state or counter state resetting incorrectly.
