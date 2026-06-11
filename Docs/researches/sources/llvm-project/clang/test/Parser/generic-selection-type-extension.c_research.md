# Research: sources/llvm-project/clang/test/Parser/generic-selection-type-extension.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/generic-selection-type-extension.c`
- Purpose: broad coverage for Clang’s `_Generic(type, ...)` extension in C and C++ modes.
- Key details: accepts simple, tagged, array, pointer-to-array, `__typeof__`, and locally defined types; rejects parenthesized type names; in C++ adds dependent names like `S<int>::T<inst>::foo` and ensures ordinary initialization expressions are not misparsed as type operands. `bar` uses `_Generic` in a template default argument.
- Integration/risk/study notes: key parser disambiguation file between type-id and expression in `_Generic`’s first slot.
