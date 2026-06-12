# Research: sources/linux/lib/raid6/recov_rvv.c

## Purpose

Implements RISC-V Vector RAID6 recovery backends.

## Important APIs and Data Structures

- Defines `__raid6_2data_recov_rvv()`, `__raid6_datap_recov_rvv()`, public wrappers, and `raid6_recov_rvv`.
- Uses `vrgather.vv` nibble table lookups and RVV vector loads/stores.

## Control Flow

- Wrappers perform scalar-style delta-syndrome setup and table selection, then enter `kernel_vector_begin()` for the inner vector loop.
- Inner loops set vector length to 16 bytes, compute Q/P deltas, gather low/high nibble products, reconstruct missing data, store, and advance by 16 bytes.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `rvv.h` for `rvv_has_vector` and vector state helpers.

## Integration Points

- Listed in `raid6_recov_algos[]` under `CONFIG_RISCV_ISA_V`.
- Complements RVV syndrome generators from the RAID6 build.

## Risks

- The inner loop uses fixed 16-byte AVL rather than arbitrary VLEN processing.
- Vector state bracketing and feature detection are mandatory.
- Inline assembly clobber coverage must remain correct.

## Test and Build Signals

- Build signal is assembler support for RVV instructions.
- Runtime signal is `rvv` recovery selection and passing RAID6 recovery tests.
