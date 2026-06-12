# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/fuzz/allocator_fuzzer.cpp

## Purpose
`allocator_fuzzer.cpp` is a libFuzzer target that stress-tests the combined Scudo allocator with random allocation, aligned allocation, deallocation, reallocation, and release-to-OS operations.

## Important APIs/data structures
It defines `LLVMFuzzerTestOneInput`. A static `Allocator<scudo::Config>` is initialized once. `FuzzedDataProvider` drives operations, and `std::vector<void *> Allocations` tracks live pointers.

## Control flow
The fuzzer sets release interval to 1000 ms, caps total tracked allocation bytes at 50 MiB, then consumes operations. It allocates sizes up to 1 MiB, optionally with 16 to 4096 byte alignment, checks alignment and non-null results, writes to usable memory, frees random entries, reallocates random entries, or calls `releaseToOS` with a fuzzed enum value. It frees all remaining allocations at the end.

## Dependencies
It defines `SCUDO_FUZZ`, includes `allocator_config.h` and `combined.h`, and uses libFuzzer’s `FuzzedDataProvider`.

## Integration points
This target exercises allocator initialization, primary/secondary allocation, size queries, release heuristics, and deallocation paths. It disables memory tagging if the system supports it because the fuzzer’s usage pattern is not MTE-safe.

## Risks
The realloc branch subtracts the new allocation size from `TotalAllocatedBytes` after already subtracting the old size, which looks like accounting drift. It also deallocates all pointers as `Malloc` origin even aligned allocations used `Memalign`, relying on current mismatch settings.

## Test/build signals
Successful libFuzzer runs without CHECK failures, crashes, leaks, or sanitizer findings validate this path. MTE-enabled environments should verify the disable path.
