# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-cross-dso.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-cross-dso.cpp`
- Purpose: validates cross-DSO CFI-vcall lowering on Itanium and MSVC ABIs.
- Key pieces: `A`, `caller(A*)`, anonymous-namespace `B`, and `g()`; checks for `llvm.type.test`, `__cfi_slowpath_diag`, and absence of bitset entry for anonymous `B`.
- Integration / risks / study notes: ensures public slowpath-based CFI works across DSOs and does not incorrectly expose local types; target-specific hash constants and vtable metadata are fragile.
