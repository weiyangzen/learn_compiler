# Research: sources/llvm-project/flang-rt/lib/runtime/buffer.cpp

## Purpose
Provides a small I/O buffer utility for rotating a circular buffer left without allocating a temporary array.

## Important APIs/data structures
Defines `Fortran::runtime::io::LeftShiftBufferCircularly(char *buffer, std::size_t bytes, std::size_t shift)`. The function mutates a flat byte buffer in place and has no custom runtime data structure of its own.

## Control flow
The function implements the classic triple-reverse rotation. It reverses the leading `shift` bytes, reverses the whole `bytes` span, then reverses the prefix of length `bytes - shift`. The comment illustrates turning `efgabcd` with shift `3` into `abcdefg`.

## Dependencies
Includes `flang-rt/runtime/buffer.h` and `<algorithm>`. It is inside `RT_OFFLOAD_API_GROUP_BEGIN/END`, with diagnostic push/pop wrappers around `std::reverse` to handle host/device warning policy.

## Integration points
Used by runtime I/O buffering code that needs to normalize or compact circular buffer contents while preserving data order. The public declaration comes from the runtime buffer header.

## Risks
Callers must pass valid bounds: `buffer` must reference at least `bytes` bytes, and `shift` must be in range. The implementation assumes byte-wise rotation and does not guard against null pointers or invalid shift values. Device compilation behavior depends on the availability and acceptability of `std::reverse` in the offload environment.

## Test/build signals
Unit tests should cover zero or full rotation expectations if callers permit those cases, one-byte buffers, partial shifts, and large buffers. Build coverage should include host and device/offload configurations. No local build or test was run for this research note.
