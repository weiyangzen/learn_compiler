# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-nvcall.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-nvcall.cpp`
- Purpose: tests nonvirtual-call CFI with strict and non-strict cast rules.
- Key pieces: `A`, derived types `B` and `C`, and entry points `bg(B*)` / `cg(C*)`.
- Integration / risks / study notes: demonstrates the non-strict rule permitting layout-compatible base metadata for `C::g`, while strict mode requires exact type `C`; metadata choice is the core behavior under test.
