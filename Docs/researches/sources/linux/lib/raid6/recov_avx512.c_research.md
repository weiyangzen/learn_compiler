# Research: sources/linux/lib/raid6/recov_avx512.c

## Purpose

Implements AVX-512 RAID6 data recovery for two-data and data-plus-P failure modes.

## Important APIs and Data Structures

- Defines `raid6_has_avx512()`, `raid6_2data_recov_avx512()`, `raid6_datap_recov_avx512()`, and `raid6_recov_avx512`.
- Uses ZMM registers and nibble shuffle GF multiplication.

## Control Flow

- The wrapper first computes delta syndromes with missing pages mapped to zero, restores pointers, selects vector GF tables, and then reconstructs data in 64- or 128-byte chunks under `kernel_fpu_begin/end()`.
- Data-plus-P recovery multiplies Q delta by the inverse coefficient and XORs the result into P.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on AVX512F/BW/VL/DQ feature checks and `x86.h`.

## Integration Points

- Highest-priority x86 recovery backend in `raid6_recov_algos[]`.
- Shares the same recovery math as scalar and AVX2 implementations.

## Risks

- Incorrect feature gating can fault on AVX-512 instructions.
- Large vector state use has scheduling and state-save implications.
- The inline assembly operands are memory-heavy and sensitive to compiler constraints.

## Test and Build Signals

- Build signal is AVX-512 assembler support.
- Runtime signal is recovery algorithm log `avx512` and passing dual-failure recovery validation.
