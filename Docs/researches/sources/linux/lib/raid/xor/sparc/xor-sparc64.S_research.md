# Research: sources/linux/lib/raid/xor/sparc/xor-sparc64.S

## Purpose

Implements high-throughput SPARC64 VIS and Niagara XOR kernels.

## Important APIs and Data Structures

- Exports `xor_vis_{2,3,4,5}` and Niagara entry points used by glue.
- Uses VIS FPU registers, block ASIs, `ldda`/`stda`, `fxor`, `membar`, and FPRS handling.

## Control Flow

- VIS routines enter or validate VIS state, set block-primary ASI, stream 64/128-byte blocks through FP registers, XOR source streams, store destination blocks, restore ASI/FPRS state, and return.
- Niagara routines use chip-specific block/twin-load behavior for the same low-level handler contract.

## Dependencies

- Depends on `<asm/visasm.h>`, `<asm/asi.h>`, `<asm/dcu.h>`, and `<asm/spitfire.h>`.
- Called through `xor-sparc64-glue.c` and selected by `xor_arch.h`.

## Integration Points

- Provides the raw SPARC64 compute path for the RAID XOR core.
- Interacts with CPU-type detection through template forcing rather than benchmarking.

## Risks

- `xor_gen()` callers require nonzero byte counts, 512-byte multiples, and at least 64-byte aligned buffers; low-level loops assume those constraints rather than checking them locally.
- SIMD and assembly variants must only execute after feature detection and inside the architecture's kernel vector/FPU critical section when required.
- FPRS/ASI state restoration and memory barriers are correctness-critical.
- The file documents stricter alignment and length expectations for VIS routines; callers must satisfy the generic RAID XOR contract.

## Test and Build Signals

- Build signal is sparc64 assembler acceptance and glue linkage.
- Runtime signal is no VIS state faults plus KUnit parity success.
