# Research: sources/llvm-project/libc/benchmarks/MemorySizeDistributions.h

## Purpose
This header declares the memory-size distribution model and lookup APIs for libc memory benchmarks.

## Important APIs/Data Structures
`MemorySizeDistribution` stores a `StringRef Name` and `ArrayRef<double> Probabilities`. Getter functions return distributions for `memmove`, `memcpy`, `memset`, and `memcmp`, and `getDistributionOrDie()` selects one by name.

## Control Flow
Benchmark code obtains the list matching its setup type, chooses a distribution by index or name, then constructs a discrete sampler over the probability array.

## Dependencies
It depends on LLVM `ArrayRef` and `StringRef`.

## Integration Points
The header is included by memory setup code, JSON-producing benchmark main, and Google Benchmark main.

## Risks
The probabilities are size-indexed, so callers interpret the sampled index directly as a byte count. The header does not validate normalization or array length.

## Test/Build Signals
Compilation of memory benchmark targets validates the declarations; runtime behavior is observed through selected distribution names in benchmark labels or JSON output.
