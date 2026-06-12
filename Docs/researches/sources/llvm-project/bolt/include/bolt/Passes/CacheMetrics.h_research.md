# Research: sources/llvm-project/bolt/include/bolt/Passes/CacheMetrics.h

## Purpose
`CacheMetrics.h` declares a small reporting API for instruction-cache-related metrics over BOLT binary functions. It is used to calculate and print cache-line performance indicators for a set of functions.

## Important APIs and Data Structures
The namespace `bolt::CacheMetrics` exposes `printAll(raw_ostream &OS, const BinaryFunctionListType &BinaryFunctions)`. The function takes an output stream and the ordered/listed set of binary functions to analyze.

## Control Flow
Callers collect or access a `BinaryFunctionListType`, then invoke `printAll`. The implementation is expected to walk function layouts and instruction addresses/sizes to compute cache-line metrics and print them to the provided stream.

## Dependencies
The header depends on `BinaryContext.h` for `BinaryFunctionListType` and LLVM `raw_ostream`. It also includes `<vector>`.

## Integration Points
This reporting utility integrates with BOLT statistics output, layout evaluation, and optimization diagnostics. It observes the results of block/function layout passes and can help evaluate instruction-cache impact.

## Risks
Metrics are only meaningful after functions have address/layout information consistent with the stage being reported. If called too early, cache-line boundaries may be missing or approximate. The interface is reporting-only, so incorrect metrics are more likely to mislead tuning than to break output binaries.

## Test and Build Signals
Signals include stats-output tests and layout/cache metric checks. Build risk is minimal unless `BinaryFunctionListType` or raw stream APIs change.
