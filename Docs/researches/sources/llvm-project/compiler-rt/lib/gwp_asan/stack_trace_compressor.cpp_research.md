# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/stack_trace_compressor.cpp

## Purpose
This file implements compact stack-trace storage for GWP-ASan metadata using frame deltas, zig-zag encoding, and variable-length integers.

## Important APIs/Data Structures
Public functions are `gwp_asan::compression::pack` and `unpack`. Internal helpers are `varIntEncode`, `varIntDecode`, `zigzagEncode`, and `zigzagDecode`.

## Control Flow
Packing iterates frames, stores the first frame as a value and later frames as differences from the previous frame, zig-zag encodes each signed-like delta, and varint-encodes into the output buffer until space runs out. Unpacking decodes varints, reverses zig-zag, reconstructs cumulative addresses, and returns zero if trailing bytes or malformed varints remain.

## Dependencies
Depends on `stack_trace_compressor.h` and fixed-width integer/size types.

## Integration Points
`AllocationMetadata::CallSiteInfo::RecordBacktrace` compresses allocation/deallocation traces with `pack`; crash-handler accessors decompress them with `unpack`.

## Risks
Malformed packed data returns zero, which report code may interpret as no trace. Signed pointer deltas are represented through unsigned arithmetic and zig-zag helpers, so overflow edge cases are important.

## Test/Build Signals
`tests/compression.cpp` exercises single/multibyte varints, underflow/overflow-like deltas, round trips, malformed inputs, small buffers, and partial compression.
