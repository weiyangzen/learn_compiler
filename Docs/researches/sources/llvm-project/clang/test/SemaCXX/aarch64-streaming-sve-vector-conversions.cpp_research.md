# Research: sources/llvm-project/clang/test/SemaCXX/aarch64-streaming-sve-vector-conversions.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/aarch64-streaming-sve-vector-conversions.cpp`
AArch64 SVE/SME test for fixed-size GNU vectors versus scalable SVE types in normal, locally streaming, and streaming-compatible contexts. The typedef pairs and the three functions encode that conversions depend on matching streaming vector size domains; this is ABI-sensitive because streaming mode changes vector bitwidth assumptions.
