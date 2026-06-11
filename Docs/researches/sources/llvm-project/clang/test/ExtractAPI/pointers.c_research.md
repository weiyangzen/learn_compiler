# Research: sources/llvm-project/clang/test/ExtractAPI/pointers.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/pointers.c`
Tests pointer rendering in function parameters and return types. It verifies `*` and `**` placement in `declarationFragments` and `functionSignature`, across `foo`, `bar`, `baz`, and `qux`, using `%clang -extract-api` and JSON diff. Study note: return-pointer types are split into a type fragment plus trailing text fragments, which is easy to forget.
