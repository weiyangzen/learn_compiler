# Research: sources/llvm-project/clang/test/Parser/designator.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/designator.c`
- Purpose: tests C designated initializer parsing, especially GNU missing-`=` extension handling.
- Key details: `X` uses `[4]4` to trigger the GNU extension warning and `[5] = 7` as the normal form. Nested designators into `struct foo Y[10]` verify correct parsing and rejection when the final `=` is omitted.
- Integration/risk/study notes: small but useful for array/field designator chains and extension diagnostics.
