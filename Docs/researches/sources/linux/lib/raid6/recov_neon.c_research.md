# Research: sources/linux/lib/raid6/recov_neon.c

## Purpose

Provides ARM NEON RAID6 recovery wrappers around NEON inner routines.

## Important APIs and Data Structures

- Defines `raid6_has_neon()`, `raid6_2data_recov_neon()`, `raid6_datap_recov_neon()`, and `raid6_recov_neon`.
- Uses `raid6_vgfmul` vector tables and inner functions declared in `neon.h`.

## Control Flow

- The wrappers compute delta syndromes by temporarily zeroing failed data pointers, restore the pointer table, pick GF vector tables, then call NEON inner recovery inside `scoped_ksimd()`.
- Data-plus-P recovery uses the Q inverse table and updates both missing data and P.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `<asm/simd.h>` and `neon.h` in kernel.

## Integration Points

- Listed in `raid6_recov_algos[]` when kernel-mode NEON is enabled.
- Pairs with `recov_neon_inner.c`, which is compiled with NEON flags.

## Risks

- Pointer-table mutation must be restored before entering SIMD recovery.
- NEON state must be guarded; user-space stubs are only for tests.
- Inner loops assume 16-byte SIMD chunks.

## Test and Build Signals

- Build signal is NEON wrapper and inner object linkage.
- Runtime signal is recovery algorithm log `neon` and successful recovery checks.
