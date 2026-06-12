# Research: sources/llvm-project/libc/benchmarks/MemorySizeDistributions.cpp

## Purpose
This file embeds empirical memory-size probability distributions and exposes lookup lists for memory benchmark workloads.

## Important APIs/Data Structures
It defines `getMemmoveSizeDistributions()`, `getMemcpySizeDistributions()`, `getMemsetSizeDistributions()`, `getMemcmpSizeDistributions()`, and `getDistributionOrDie()`.

## Control Flow
CSV files are included into static `double` arrays. Each getter returns a static array of named `MemorySizeDistribution` entries for the relevant function family, including Google distributions and a uniform 384-to-4096 distribution. Lookup scans by name and fatally reports all available names on failure.

## Dependencies
It depends on `MemorySizeDistributions.h`, LLVM ErrorHandling/raw_ostream, and CSV include files under the benchmark distributions directory.

## Integration Points
Custom and Google memory benchmark runners use these distributions to sample size arguments that approximate real memory-function workloads.

## Risks
The data is compiled into the binary, so changing CSV files changes benchmark behavior. Lookup is string-exact and fatal on miss, making command-line spelling important.

## Test/Build Signals
Build success validates that all CSV include files exist and are syntactically usable as initializer lists. Runtime lookup failure reports available distribution names.
