# Research: sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/composite-triviality.cpp`
Purpose: broad regression for `DIFlagNonTrivial` on composite types, combined with pass-by-value flags. Key symbols are `Explicit`, `Struct`, `Annotated`, `Union`, `Trivial*`, `NonTrivial*`, and global instances that force emission. Study note: useful for understanding Clang’s debug-only notion of triviality versus user-visible special members.
