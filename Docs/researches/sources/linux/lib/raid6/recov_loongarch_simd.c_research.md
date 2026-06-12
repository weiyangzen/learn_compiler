# Research: sources/linux/lib/raid6/recov_loongarch_simd.c

## Purpose

Implements LoongArch LSX and LASX RAID6 recovery backends.

## Important APIs and Data Structures

- Defines `raid6_recov_lsx` and `raid6_recov_lasx` when configured.
- Uses `raid6_vgfmul` nibble tables and LSX/LASX shuffle instructions.

## Control Flow

- Each backend follows the scalar delta-syndrome setup, then enters kernel FPU state and reconstructs missing data in SIMD chunks.
- Two-data recovery computes P and Q deltas, table-multiplies them, stores one missing data block, then XORs with P delta for the other; data-plus-P recovery solves from Q delta and fixes P.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `loongarch.h` for feature checks and FPU bracketing.

## Integration Points

- Listed in `raid6_recov_algos[]` for LoongArch with LASX preferred over LSX by priority.
- Complements `loongarch_simd.c` syndrome generation.

## Risks

- Recovery priorities are fixed rather than benchmarked, so assumptions about LASX/LSX performance matter.
- Raw vector instructions require valid feature checks and FPU state.
- The code processes fixed SIMD chunk sizes and assumes compatible byte counts.

## Test and Build Signals

- Build signal is LSX/LASX assembler support.
- Runtime signal is recovery algorithm selection and successful RAID6 dual-failure tests.
