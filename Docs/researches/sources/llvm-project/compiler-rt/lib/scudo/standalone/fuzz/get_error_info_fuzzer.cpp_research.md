# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/fuzz/get_error_info_fuzzer.cpp

## Purpose
`get_error_info_fuzzer.cpp` fuzzes Scudo’s crash-diagnostic parser for memory-tagging faults, ensuring corrupted external buffers do not crash the analyzer.

## Important APIs/data structures
It defines `LLVMFuzzerTestOneInput` and uses `Allocator<scudo::AndroidConfig>::getErrorInfo`. Fuzz input is split into `FaultAddr`, `MemoryAddr`, memory bytes, memory tags, stack depot bytes, region info bytes, and ring-buffer bytes. It fills a `scudo_error_info` output structure.

## Control flow
The fuzzer consumes two addresses, then constructs a combined memory/tag string. It computes memory size as groups of 16 bytes plus one tag byte, prepares a region-info vector sized by the allocator’s region-info array size, then calls `getErrorInfo` with all fuzzed buffers.

## Dependencies
It defines `SCUDO_FUZZ`, includes allocator config, `combined.h`, `common.h`, libFuzzer provider headers, and standard string/vector.

## Integration points
This directly targets the static diagnostic logic in `combined.h`, especially stack depot validation, region-info interpretation, inline MTE metadata scanning, and allocation ring-buffer scanning.

## Risks
The target is intentionally hostile: any unchecked pointer arithmetic, size overflow, invalid stack depot metadata, or ring-buffer interpretation bug can crash the fuzzer. Correctness depends on `getErrorInfo` treating all buffers as potentially corrupted.

## Test/build signals
libFuzzer runs with sanitizer instrumentation should produce no crashes or undefined behavior. Coverage should include tiny buffers, overflowed address ranges, malformed depot data, and arbitrary ring-buffer sizes.
