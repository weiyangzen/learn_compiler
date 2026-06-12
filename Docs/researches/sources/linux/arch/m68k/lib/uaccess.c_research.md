# Research: sources/linux/arch/m68k/lib/uaccess.c

## Purpose
This file implements low-level m68k user-memory access primitives for copying data between kernel and user space and for zeroing user buffers.

## Important APIs/data structures
The exported functions are `__generic_copy_from_user()`, `__generic_copy_to_user()`, and `__clear_user()`. They are implemented with inline assembly using `MOVES` loads/stores and exception-table fixups.

## Control flow
Each routine works in longword units first, then handles residual word and byte tails. If a fault occurs on a `MOVES` access, `.fixup` code reconstructs the remaining byte count and returns the number of bytes not copied or cleared. The control flow is encoded directly in the inline assembly labels and `__ex_table` mappings.

## Dependencies
It depends on `<linux/uaccess.h>`, the `MOVES` macro selected for the target core, and the kernel exception-table mechanism.

## Integration points
Generic user-copy APIs on m68k can route through these helpers. Networking checksum code in `checksum.c` implements a specialized user-copy path with a similar exception-table pattern.

## Risks
This code sits on the kernel/user protection boundary. Fault-fixup math must exactly match the bytes already processed, or callers will mis-handle short copies and potentially leak stale data assumptions.

## Test/build signals
Runtime signals are correct partial-copy semantics on faulting user addresses and correct full-copy behavior on valid mappings. The exported symbols indicate these are expected to be shared broadly across the kernel.
