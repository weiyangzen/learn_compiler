# Research: sources/linux/arch/loongarch/lib/clear_user.S

## Purpose
This assembly file implements `__clear_user`, the low-level helper that zeros a user memory range and returns the number of bytes that could not be cleared after a fault.

## Important APIs/Data Structures
Important entry points are `__clear_user`, `__clear_user_generic`, and on 64-bit `__clear_user_fast`. The file uses alternative patching to choose the fast path on CPUs advertising `CPU_FEATURE_UAL`.

## Control Flow
`__clear_user` branches to the generic or fast implementation. The generic loop clears one byte at a time with an exception-table fixup that returns the remaining length on fault. The fast path uses aligned 8/16/32/64-byte stores for large ranges, a jump-table for small sizes, and exception-table fixups that fall back to bytewise clearing from the fault point.

## Dependencies
It depends on alternative patching, exception-table macros, register conventions, and CPU feature detection for unaligned-access capability.

## Integration Points
This is a standard architecture helper used by the generic user-copy layer and by any subsystem that needs fault-tolerant clearing of user buffers.

## Risks
The fast path is performance-oriented assembly with many exception-table entries, so offset or fixup mistakes would be hard to diagnose. Return-value semantics must stay aligned with the generic kernel expectation that the residual byte count is returned on fault.

## Test/Build Signals
Successful assembly of alternative and extable annotations is the build signal. Runtime validation is correct zeroing of user buffers plus correct residual counts on page faults.
