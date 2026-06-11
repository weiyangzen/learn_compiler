# Research: sources/llvm-project/llvm/benchmarks/xxhash.cpp

Source group: `group-006141-7251bda3171f`
Grouped report: `Docs/researches/groups/group-006141-7251bda3171f_research.md`

## `sources/llvm-project/llvm/benchmarks/xxhash.cpp`
- Purpose: measures throughput of `llvm::xxh3_64bits` over buffers of several sizes.
- Key symbols: `xorshift` PRNG filler and `BM_xxh3_64bits`, which allocates 4-byte aligned data and hashes it through `ArrayRef<uint8_t>`.
- Dependencies/integration: depends on LLVM’s `xxhash` wrapper and Google Benchmark; purely a hashing microbenchmark.
- Risks/study notes: benchmark does not `DoNotOptimize` the hash result, so optimizer behavior depends on the benchmark framework’s handling of opaque calls; input generation is outside the timed loop.
