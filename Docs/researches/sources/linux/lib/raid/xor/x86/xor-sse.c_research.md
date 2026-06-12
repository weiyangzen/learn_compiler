# Research: sources/linux/lib/raid/xor/x86/xor-sse.c

## Purpose

Implements x86 SSE XOR templates with normal and 64-byte-prefetch scheduling.

## Important APIs and Data Structures

- Defines `xor_sse_{2,3,4,5}` and `xor_sse_*_pf64` helpers.
- Exports `xor_block_sse` and `xor_block_sse_pf64` via template wrappers.

## Control Flow

- The loops process 256-byte blocks using XMM `movaps`, `xorps`, `prefetchnta`, and stores.
- The pf64 variants organize loads/prefetches in 64-byte subblocks to test cache behavior differences.
- Wrappers manage kernel FPU state around inner dispatch.

## Dependencies

- Depends on `xor_impl.h` for `struct xor_block_template`, `DO_XOR_BLOCKS`, and registration with the core dispatcher.
- The exported implementation is selected or benchmarked by `xor-core.c`, then reached through the `xor_gen()` static call.
- Depends on `<asm/fpu/api.h>` and x86 SSE assembly constraints.

## Integration Points

- Registered by `x86/xor_arch.h` on x86_64 or XMM-capable CPUs when AVX is not forced.
- Calibration chooses between regular and pf64 templates.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- `movaps` requires the alignment promised by the XOR API.
- Prefetch tuning can regress on different cache hierarchies and must be benchmarked.

## Test and Build Signals

- Build signal is x86 SSE object compilation.
- Runtime signal is boot benchmark logs for `sse` variants and KUnit parity success.
