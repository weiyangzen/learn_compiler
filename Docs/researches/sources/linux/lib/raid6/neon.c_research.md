# Research: sources/linux/lib/raid6/neon.c

## Purpose

Provides ARM NEON RAID6 syndrome wrapper templates around generated NEON inner implementations.

## Important APIs and Data Structures

- Defines `raid6_have_neon()` and `RAID6_NEON_WRAPPER(1/2/4/8)`.
- Exports `raid6_neonx1`, `raid6_neonx2`, `raid6_neonx4`, and `raid6_neonx8` `struct raid6_calls`.

## Control Flow

- Each wrapper enters `scoped_ksimd()`, calls the generated `raid6_neonN_*_real()` function, and exits the SIMD section.
- Both full generation and XOR syndrome wrappers are provided for each unroll factor.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `<asm/simd.h>` in kernel or user-space stubs for testing.

## Integration Points

- Referenced by `raid6_algos[]` when kernel-mode NEON is enabled.
- The actual NEON code is generated from `neon.uc` and compiled with FPU flags by the Makefile.

## Risks

- The split translation-unit design prevents accidental NEON instructions outside SIMD guards; merging code would risk kernel SIMD misuse.
- Valid callback relies on accurate `cpu_has_neon()`.

## Test and Build Signals

- Build signal is generated `neon*.c` plus wrapper compilation.
- Runtime signal is NEON algorithm selection and correct RAID6 parity checks.
