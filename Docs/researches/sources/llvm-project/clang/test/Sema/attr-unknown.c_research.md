# Research: sources/llvm-project/clang/test/Sema/attr-unknown.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-unknown.c`
Purpose: baseline unknown-attribute warning test under `-Wattributes`. Variables/functions `x` and `z` use bogus attributes `foobar` and `bogusattr`. Integration role: ensures unrecognized attributes degrade to warnings rather than hard failures.
