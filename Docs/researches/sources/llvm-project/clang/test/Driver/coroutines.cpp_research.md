# Research: sources/llvm-project/clang/test/Driver/coroutines.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/coroutines.cpp`
- Purpose: ensures plain C++ compilation likewise does not auto-enable `-fcoroutines`.
- Important config: single negative check.
- Integration role: guards against accidental default enablement in C++ mode.
- Risk/study note: complements the C test; no positive coroutine path here.
