# Research: sources/linux/arch/sparc/kernel/una_asm_64.S

## Purpose
This file provides SPARC64 assembly helpers for unaligned integer loads and stores, including ASI-aware accesses for alternate address spaces.

## Important APIs/Data Structures
- Exported helpers: `__do_int_store` and `do_int_load`.
- Uses saved/restored `%asi` and `__retl_efault` exception-table fixups.
- `do_int_load` accepts destination pointer, access size, source pointer, signedness flag, and ASI value.

## Control Flow
- `__do_int_store` swaps `%asi` to the requested address space, stores bytes individually for 2/4/8-byte accesses, restores `%asi`, and returns status.
- `do_int_load` similarly switches `%asi`, reconstructs 2/4/8/16-byte values from byte reads, optionally sign-extends narrow loads, restores `%asi`, and returns.
- Faulting byte accesses use `__ex_table` so the helper exits with `-EFAULT`.

## Dependencies
- Consumed by `unaligned_64.c`.
- Assumes shared low-level helpers like `__retl_efault` exist in the SPARC64 assembly environment.

## Integration Points
- Kernel misalignment emulation delegates raw data movement here after the C side decodes instruction size, endianness, and ASI semantics.
- ASI handling is important for `get_user`-style alternate-space accesses and sun4u/sun4v address-space differences.

## Risks
- Incorrect `%asi` restore would corrupt subsequent kernel accesses.
- The 16-byte path is encoded as two 64-bit results, so caller expectations must remain aligned with that packing.
- Endianness correction is partly done by the C caller; the contract is subtle.

## Test/Build Signals
- Built only for SPARC64 paths that emulate kernel misaligned accesses.
- Exception-table coverage around every byte transfer is the key build/runtime safety mechanism.

