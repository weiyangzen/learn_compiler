# Research: sources/llvm-project/clang/test/AST/static-compound-literals-reeval.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/static-compound-literals-reeval.cpp`
Codegen check for successful compilation of a `constinit` object initialized from a compound literal, especially under ASAN-sensitive reevaluation paths. It FileChecks LLVM IR for a zero-initialized internal compound literal and documents a known wrong-value bug (`z.z` becomes `1` despite `z.y->r` being `0`), so this is part correctness test, part bug marker.
