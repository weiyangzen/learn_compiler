# Research: sources/linux/lib/raid6/recov.c

## Purpose

Implements the generic scalar RAID6 recovery algorithms for two data failures and data-plus-P failures.

## Important APIs and Data Structures

- Defines `raid6_2data_recov_intx1()` and `raid6_datap_recov_intx1()`.
- Exports `raid6_recov_intx1` with priority 0.
- Provides user-space `raid6_dual_recov()` helper outside kernel.

## Control Flow

- Recovery temporarily replaces missing data pointers with the zero page and uses the failed buffers as delta-P/delta-Q scratch, calls the selected `raid6_call.gen_syndrome()`, restores pointers, chooses GF tables, and reconstructs bytes.
- Data-plus-P recovery solves the missing data from Q delta and updates P by XOR.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.

## Integration Points

- Acts as the always-available fallback recovery implementation.
- Optimized recovery backends mirror this pointer choreography and GF math with SIMD.

## Risks

- The function mutates the pointer array temporarily; all exits must restore it.
- GF table indexing depends on `faila < failb` ordering supplied by callers.
- Single data plus Q recovery is not implemented in the user-space helper.

## Test and Build Signals

- Build signal is core RAID6 library linkage.
- Runtime signal is successful recovery of known two-disk failure cases using scalar fallback.
