# Research: sources/llvm-project/clang/test/OpenMP/task_affinity_messages.cpp

Source group: `group-005979-03a9cd4df681`
Grouped report: `Docs/researches/groups/group-005979-03a9cd4df681_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_affinity_messages.cpp`
- **Purpose:** parser/semantic negative test for `#pragma omp task affinity(...)` syntax and expression requirements.
- **Important symbols/config:** deliberately malformed affinity clauses cover missing parentheses, undeclared identifiers, non-addressable lvalues, invalid array sections/shaping, bad iterators, negative extents, duplicate iterator names, and misuse of types like incomplete `S1` or vector types.
- **Dependencies/integration:** `-verify` with a high error limit under both `-fopenmp` and `-fopenmp-simd`; correctness is entirely encoded in expected diagnostics.
- **Risks/study notes:** broad surface-area coverage makes it valuable for parser regressions, but it is tightly coupled to exact wording and current clause validation order.
