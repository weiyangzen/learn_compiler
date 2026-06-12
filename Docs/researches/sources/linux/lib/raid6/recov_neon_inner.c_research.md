# Research: sources/linux/lib/raid6/recov_neon_inner.c

## Purpose

Implements the NEON intrinsics inner loops for RAID6 recovery.

## Important APIs and Data Structures

- Defines AArch32 fallback `vqtbl1q_u8()` when needed.
- Implements `__raid6_2data_recov_neon()` and `__raid6_datap_recov_neon()`.

## Control Flow

- The two-data loop processes 16 bytes at a time, computes P and Q deltas, performs nibble table lookups with vector table instructions, reconstructs one failed data vector, derives the other by XOR, and stores both.
- The data-plus-P loop table-multiplies Q delta, stores recovered data, and XORs it into P.

## Dependencies

- Depends on `<arm_neon.h>` and declarations in `neon.h`.
- Called only by `recov_neon.c` inside `scoped_ksimd()`.

## Integration Points

- Provides SIMD math for the NEON recovery backend while wrapper code handles pointer setup and kernel SIMD state.
- Supports both AArch32 and AArch64 table lookup semantics.

## Risks

- Bytes must be a multiple of 16 for the loop to terminate exactly.
- The AArch32 emulation of `vqtbl1q_u8` must preserve AArch64 lookup behavior.
- Direct calls outside SIMD guards are unsafe in kernel.

## Test and Build Signals

- Build signal is compilation with NEON FPU flags.
- Runtime signal is NEON recovery backend passing dual-failure and data-plus-P cases.
