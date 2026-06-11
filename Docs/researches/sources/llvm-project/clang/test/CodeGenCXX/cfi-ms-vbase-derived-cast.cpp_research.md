# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-derived-cast.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-ms-vbase-derived-cast.cpp`
- Purpose: tests MSVC CFI-derived-cast through a virtual base in templated code.
- Key pieces: abstract `foo`, template `bar<T> : virtual foo`, `baz : bar<baz>`, and `bar<T>::f()` performing `static_cast<T&>(*this)`.
- Integration / risks / study notes: checks that CodeGen performs vbtable/vbase-offset loads before the `llvm.type.test`; this is a good study case for MSVC virtual-base adjustment.
