# Research: sources/linux/arch/powerpc/include/asm/book3s/32/kup.h

## Purpose
Implements 32-bit Book3S KUAP helpers using segment-register protection. It saves/restores the current writable user segment and exposes helpers that bracket kernel user-access windows.

## Important APIs/Data Structures
Important APIs are `kuap_lock_one()`, `kuap_unlock_one()`, `uaccess_begin_32s()`, `uaccess_end_32s()`, `__kuap_save_and_lock()`, `__kuap_kernel_restore()`, `allow_user_access()`, `prevent_user_access()`, `prevent_user_access_return()`, `restore_user_access()`, and `__bad_kuap_fault()`. `KUAP_NONE` is the sentinel for no open user segment.

## Control Flow
On write-enabled user access the current thread stores the unlocked segment address and clears the `SR_KS` protection bit for that segment. Entry/exit helpers save per-thread state into `pt_regs`, relock on kernel re-entry, and fault handling can retarget or emulate unaligned stores when a fault crosses segment boundaries.

## Dependencies
Depends on Book3S 32-bit hash-MMU segment-register semantics, `pt_regs`, current-thread state, and optional `CONFIG_PPC_KUAP_DEBUG` assertions. It also uses synchronization requirements around `mtsr/mtsrin` via `isync`.

## Integration Points
Integrated into low-level exception/uaccess code for PPC32 Book3S kernels. It is the architecture enforcement layer beneath generic usercopy and fault handling on those systems.

## Risks
Segment-based protection is coarse and stateful, so mismatched save/restore calls or wrong segment addresses can leave user memory writable in kernel mode or cause false faults. The special handling for unaligned cross-segment stores adds more edge cases.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_PPC_KUAP` and debug variants. Runtime signals are correct usercopy behavior, expected KUAP fault handling, and absence of debug WARNs about unlocked segments.
