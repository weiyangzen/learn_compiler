# Research: sources/llvm-project/clang/test/Parser/pragma-attribute-context.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/pragma-attribute-context.cpp`
- Purpose: validates `#pragma clang attribute` context propagation and illegality inside struct declarations.
- Key details: macros push/pop an availability attribute inside `extern "C"` and nested namespaces; later uses of `f`, `g`, and `h` warn for unavailable calls. `BEGIN_PRAGMA` inside `struct InStruct` is rejected.
- Integration/risk/study notes: tests pragma scoping across declaration contexts and attribute application to following declarations.
