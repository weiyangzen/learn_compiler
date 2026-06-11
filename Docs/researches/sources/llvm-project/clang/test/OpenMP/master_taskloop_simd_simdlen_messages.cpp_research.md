# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_simdlen_messages.cpp

Source group: `group-005882-187eb2fa08b6`
Grouped report: `Docs/researches/groups/group-005882-187eb2fa08b6_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_simdlen_messages.cpp`
- Purpose: same diagnostic matrix as the prior file, but for `simdlen(...)` on `master taskloop simd`.
- Important symbols/config: identical structure around `tmain`, `foobool`, `S1`, and malformed expressions; checks duplicate `simdlen`, ICE enforcement, positivity, missing `)` recovery, and “extra tokens ignored” behavior.
- Dependencies/integration/risk: shares the same `-verify` contract with OpenMP pragma parsing. Useful for comparing `simdlen` and `safelen` handling parity; any divergence here usually indicates parser/semantic drift.
