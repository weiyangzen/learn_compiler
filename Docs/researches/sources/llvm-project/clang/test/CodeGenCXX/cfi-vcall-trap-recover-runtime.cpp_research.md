# Research: sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-trap-recover-runtime.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cfi-vcall-trap-recover-runtime.cpp`
- Purpose: comprehensive runtime-mode matrix for CFI-vcall handlers.
- Key pieces: `S1`, `s1f(S1*)`, and RUN variants for trap, abort, recover, minimal runtime, and preserve-all-regs minimal runtime.
- Integration / risks / study notes: validates whether Clang uses `llvm.type.checked.load` vs `llvm.type.test`, which handler symbol it calls, and whether control flow traps, aborts, or recovers; highly brittle but very valuable for runtime integration coverage.
