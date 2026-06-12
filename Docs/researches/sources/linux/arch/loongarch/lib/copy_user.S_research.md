# Research: sources/linux/arch/loongarch/lib/copy_user.S

## Purpose
This file implements `__copy_user`, the fault-tolerant low-level copy from one address range to another used for user memory transfers.

## Important APIs/Data Structures
The main symbols are `__copy_user`, `__copy_user_generic`, and on 64-bit `__copy_user_fast`. The function returns the number of bytes not copied if a fault occurs.

## Control Flow
The generic path copies byte by byte with separate exception-table entries on load and store. The fast path chooses a small-size jump table for short ranges, otherwise performs aligned 64/32/16/8-byte block copies and falls back to a bytewise residual loop from the failure point on exception.

## Dependencies
It depends on alternative patching, exception-table support, CPU feature detection for hardware unaligned access, and LoongArch register/ABI macros.

## Integration Points
This helper underpins the arch user-copy implementation used broadly by the kernel’s `copy_to_user`/`copy_from_user` style routines.

## Risks
As with `clear_user`, the risk is mostly in the complex fast-path assembly and fixup choreography. Incorrect residual accounting or fault resumption would violate user-copy semantics globally.

## Test/Build Signals
The key signals are successful assembly of all extable entries and correct runtime behavior on both normal and faulting user copies, especially partial-copy residual counts.
