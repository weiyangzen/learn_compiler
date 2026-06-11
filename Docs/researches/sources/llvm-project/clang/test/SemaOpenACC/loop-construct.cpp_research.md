# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct.cpp`
Core canonical-loop semantic tests for `#pragma acc loop` and `loop seq`. `SeqLoopRules` intentionally shows that `seq` imposes few canonical-form requirements, whereas `LoopRules` enforces canonical initialization, a terminating condition, monotonic step, and acceptable loop-variable type (integer, pointer, or random-access iterator), including range-for acceptance only for arrays and random-access iterables. The file also covers allowed trivial assignment steps (`i = i + N`, `Itr = Itr + N`) and rejected non-monotonic rewrites, so it is the main executable specification for Clang’s canonical-loop analysis in OpenACC.
