# Research: sources/llvm-project/clang/test/CodeGen/mips64-nontrivial-return.cpp

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips64-nontrivial-return.cpp`
Purpose: verifies that a non-trivial C++ class return still uses hidden `sret` on MIPS64 N64. Key symbols/config: polymorphic base `B`, derived `D`, global `gd0`, and `foo1` returning `D` with `sret`; integration role is C++ ABI coverage for non-trivial copy/destruction cases; study note is the virtual destructor is the property forcing non-trivial return handling.
