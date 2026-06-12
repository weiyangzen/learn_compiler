# Research: sources/linux/include/linux/raid/xor.h

## Purpose
This header declares the generic XOR parity generation entry point used by RAID implementations.

## Important APIs/data structures
The single API is `xor_gen(void *dest, void **srcs, unsigned int src_cnt, unsigned int bytes)`, which XORs `src_cnt` source buffers over `bytes` bytes into `dest`.

## Control flow
RAID code prepares a destination parity buffer and an array of source buffer pointers, then calls `xor_gen()` to compute or update parity. The implementation details and CPU-specific optimization selection are outside this header.

## Dependencies
The header has no explicit includes. It relies on consumers already having standard pointer and unsigned integer types available.

## Integration points
This is consumed by MD RAID levels that require XOR parity, especially RAID4/5 style parity calculations and recovery helpers. It may also be used by generic parity code shared with RAID6.

## Risks
The API does not encode buffer size or alignment beyond `bytes`; callers must ensure all source and destination buffers are valid and non-overlapping in ways supported by the implementation. Incorrect `src_cnt` or byte count can silently corrupt parity.

## Test/build signals
Build signals are successful MD RAID parity consumers. Runtime signals include RAID5 parity check/repair tests, degraded read reconstruction, and architecture parity self-tests where available.
