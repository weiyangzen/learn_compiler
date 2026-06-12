# Research: sources/llvm-project/libc/benchmarks/LibcMemoryBenchmark.h

## Purpose
This header declares the memory benchmark data model and setup utilities used to measure libc memory routines.

## Important APIs/Data Structures
Key structures are `StudyConfiguration`, `Runtime`, `Study`, `AlignedBuffer`, `OffsetDistribution`, `MismatchOffsetDistribution`, `ParameterBatch`, `CopySetup`, `MoveSetup`, `SetSetup`, and `ComparisonSetup`.

## Control Flow
A benchmark chooses a setup type, uses distributions to fill `ParameterBatch::Parameters` with offset/size pairs, checks that every parameter stays within the allocated buffer, then calls the selected memory function through the setup's `Call()` wrapper.

## Dependencies
It depends on `LibcBenchmark.h`, `LibcFunctionPrototypes.h`, `MemorySizeDistributions.h`, LLVM SmallVector/Alignment/MathExtras, optional, random, and C allocation/free functions via included standard support.

## Integration Points
The header is shared by JSON schema, custom memory benchmark main, Google Benchmark main, and memory benchmark tests.

## Risks
Bitfield sizes limit offsets and sizes to 16 KiB minus one. `AlignedBuffer` assumes `aligned_alloc` succeeds and frees raw storage. Randomized alignment semantics must match command-line configuration.

## Test/Build Signals
Builds of `libc-memory-benchmark`, `json`, and both benchmark runners validate the API; unit tests cover representative buffer and distribution invariants.
