# Research: sources/linux/kernel/liveupdate/kexec_handover_debug.c

## Purpose
`kexec_handover_debug.c` provides optional debug validation for KHO scratch overlap checks. It is compiled only when `CONFIG_KEXEC_HANDOVER_DEBUG` is enabled.

## Important APIs and Data Structures
The single exported internal function is `kho_scratch_overlap(phys_addr_t phys, size_t size)`. It reads the global `kho_scratch` array and `kho_scratch_cnt` declared in `kexec_handover_internal.h`.

## Control Flow
The function iterates all scratch ranges and returns true when the requested physical range intersects any scratch area. Overlap is detected with the standard half-open range test: start before scratch end and end after scratch start.

## Dependencies
It depends on KHO internal globals initialized by `kexec_handover.c`. The non-debug build gets an inline stub in `kexec_handover_internal.h` that always returns false.

## Integration Points
`kexec_handover.c` calls `kho_scratch_overlap()` before preserving folios or contiguous pages. With debug enabled, it can reject attempts to preserve memory reserved as scratch for the next kernel.

## Risks
This file assumes `kho_scratch` and its count are valid when preservation APIs are used. Arithmetic overflow in `phys + size` would weaken the check for extremely large ranges, though callers normally pass page-sized preservation ranges.

## Test/Build Signals
Build coverage requires `CONFIG_KEXEC_HANDOVER_DEBUG=y`. Runtime signals are WARNs in the preservation callers when an overlap is detected. Tests should try preserving a scratch-backed physical range and verify `-EINVAL` from the caller.
