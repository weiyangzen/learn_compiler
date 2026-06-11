# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-mfcall.cpp`
- Purpose: baseline CFI member-function-call instrumentation test, including hidden/default visibility and whole-program-vtables behavior.
- Key pieces: `B1/B2/B3/S` and `f(S*, void (S::*)())`; checks distinguish virtual member-pointer tests from nonvirtual metadata for bases `B1` and `B2`.
- Integration / risks / study notes: ensures correct use of `llvm.type.test` vs `llvm.public.type.test` and proper metadata names for both virtual and nonvirtual member pointers; visibility is the main integration switch.
