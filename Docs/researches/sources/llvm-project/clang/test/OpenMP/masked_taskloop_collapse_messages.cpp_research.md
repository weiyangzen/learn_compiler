# Research: sources/llvm-project/clang/test/OpenMP/masked_taskloop_collapse_messages.cpp

Source group: `group-005878-ab94ddef3b78`
Grouped report: `Docs/researches/groups/group-005878-ab94ddef3b78_research.md`

## `sources/llvm-project/clang/test/OpenMP/masked_taskloop_collapse_messages.cpp`
Diagnostic coverage for the `collapse` clause on `masked taskloop`, including parse errors, non-ICE arguments, non-positive values, overflow beyond 64-bit representability, duplicate clauses, and missing loop nests. The templated `tmain` ensures instantiation-sensitive diagnostics, while `main` covers concrete C++ cases and malformed nested syntax. Integration role is sema validation of loop-nest requirements for this directive; study note is that many diagnostics are shared with generic OpenMP loop handling but specialized to the combined directive name.
