# Research: sources/llvm-project/clang/test/AST/ByteCode/crash-GH49103-2.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/crash-GH49103-2.cpp`
- Purpose: crash regression for `__make_integer_seq` failure handling across language modes.
- Important symbols/configuration: incomplete template `template<class> struct A;`, invalid base `struct S : __make_integer_seq<A, int, 42> { };`, and global `S s;`.
- Dependencies/integration: runs from C++98 through C++2c with the new interpreter and `-verify`.
- Risks/study notes: minimal reproducer for GitHub issue 49103; the value is stability across all standard modes rather than semantic depth.
