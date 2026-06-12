# Research: sources/llvm-project/compiler-rt/tools/gwp_asan/stack_trace_compressor_fuzzer.cpp

## Purpose
Fuzzes GWP-ASan stack trace compression round trips.

## Important APIs/Data Structures
Uses `gwp_asan::compression::pack`, `unpack`, `std::vector<uint8_t>`, `uintptr_t`, and `kBytesForLargestVarInt`.

## Control Flow
The harness tries unpacking arbitrary bytes, packs the input as pointer-sized elements, unpacks the compressed output, verifies decoded count, and compares every decoded element to the original.

## Dependencies
Depends on `gwp_asan/stack_trace_compressor.h`, C/C++ standard headers, and libFuzzer.

## Integration Points
Directly exercises the compressor implementation linked by the CMake target.

## Risks
Trailing bytes smaller than `sizeof(uintptr_t)` are intentionally ignored; buffer sizing must remain worst-case safe.

## Test/Build Signals
Failures call `abort()` with diagnostics or surface through libFuzzer/sanitizers.
