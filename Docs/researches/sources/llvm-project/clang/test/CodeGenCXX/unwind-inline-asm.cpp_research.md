# Research: sources/llvm-project/clang/test/CodeGenCXX/unwind-inline-asm.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/unwind-inline-asm.cpp`
Purpose: check inline asm with and without `"unwind"` produces `invoke` versus `call`, so stack unwinding honors C++ destructors. `test()` creates a `DropBomb`, executes `asm volatile("call trap")`, then conditionally defuses it. Integration role is EH correctness around inline asm side effects.
