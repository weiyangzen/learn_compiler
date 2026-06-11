# Research: sources/llvm-project/clang/test/C/drs/dr5xx.c

Source group: `group-005051-003ca9f01820`
Grouped report: `Docs/researches/groups/group-005051-003ca9f01820_research.md`

## `sources/llvm-project/clang/test/C/drs/dr5xx.c`
Purpose: focused DR502 test for flexible array members involving anonymous structs. Symbols/config: `struct s` valid example, `struct t` invalid nested flexible-array example. Deps/integration: struct layout/declaration semantics. Risks/study notes: distinguishes “anonymous struct contributes named prior member” from “anonymous struct itself becomes empty except FAM,” which Clang warns as GNU-only plus nesting-invalid.
