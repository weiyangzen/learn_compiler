# Research: sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages.cpp`
- Purpose/config: large semantic matrix for `reduction(...)` on `taskloop` across OpenMP 4.5, 5.1, 5.2, and 6.0, plus C++98/C++11 and simd-only modes.
- Important symbols/dependencies: exercises reduction identifier parsing, built-in operators, version-specific `-` deprecation, declare-reduction lookup, incomplete/const/threadprivate/static-member items, references not naming the same storage in all threads, `nogroup` incompatibility, and `task` modifier rejection.
- Integration/risk/study notes: protects both grammar and subtle sharing/reduction rules; highest study value is the version drift in accepted identifiers and how taskloop forbids several otherwise-familiar reduction patterns from parallel/worksharing contexts.
