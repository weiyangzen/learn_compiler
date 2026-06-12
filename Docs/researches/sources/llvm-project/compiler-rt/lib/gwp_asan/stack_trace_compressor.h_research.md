# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/stack_trace_compressor.h

## Purpose
This header declares GWP-ASan stack trace compression and decompression APIs.

## Important APIs/Data Structures
Declares `gwp_asan::compression::pack` and `unpack`, operating on `uintptr_t` frame arrays and `uint8_t` packed buffers.

## Control Flow
No runtime flow is implemented here. Comments describe the delta plus zig-zag plus varint scheme and the expected return values.

## Dependencies
Depends on standard size and integer headers.

## Integration Points
Included by `common.cpp`, `crash_handler.cpp`, and compression/crash-handler tests. The functions keep `AllocationMetadata` traces within fixed-size buffers.

## Risks
Callers must pass correct buffer lengths and handle truncation/error return values. The binary format is internal but affects report quality and metadata size.

## Test/Build Signals
`tests/compression.cpp` is the direct validation suite; backtrace tests provide integration coverage.
