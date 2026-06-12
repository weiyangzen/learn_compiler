# Research: sources/linux/lib/raid6/recov_avx2.c

## Purpose

Implements AVX2-accelerated RAID6 data recovery for two-data and data-plus-P failures.

## Important APIs and Data Structures

- Defines `raid6_has_avx2()`, `raid6_2data_recov_avx2()`, `raid6_datap_recov_avx2()`, and `raid6_recov_avx2`.
- Uses `raid6_vgfmul` nibble tables with `vpshufb`.

## Control Flow

- Like scalar recovery, it computes delta syndromes by zeroing missing pages and invoking selected `gen_syndrome()`.
- Then it enters kernel FPU state, uses vector shuffle lookups for GF multiplication, reconstructs missing bytes in 32- or 64-byte chunks, stores recovered data, and exits FPU state.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `x86.h`, AVX2/AVX feature checks, and kernel FPU APIs.

## Integration Points

- Listed in `raid6_recov_algos[]` on x86 with priority 2.
- Works with any selected generator because it calls `raid6_call.gen_syndrome()` for deltas.

## Risks

- Feature checks and FPU bracketing are correctness-critical.
- 32-bit and 64-bit code paths have different vector unrolls and registers.
- Byte counts must be compatible with vector chunking.

## Test and Build Signals

- Build signal is AVX2 assembly compilation.
- Runtime signal is recovery algorithm log `avx2x1` or `avx2x2` and successful RAID6 recovery tests.
