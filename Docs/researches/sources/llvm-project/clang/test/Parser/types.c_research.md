# Research: sources/llvm-project/clang/test/Parser/types.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/types.c`
- Purpose: basic sanity for type/identifier namespace shadowing.
- Key details: typedef `X` is reused as a struct member name; typedef `foo` is shadowed by a local variable `foo *foo;` and member access still works.
- Integration/risk/study notes: small namespace and shadowing behavior test.
