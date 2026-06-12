# Research: sources/linux/arch/powerpc/include/asm/nohash/kup-booke.h

## Purpose
Implements KUAP/KUP helpers for Book-E nohash systems by using `SPRN_PID` as the user-access enable/disable mechanism.

## Important APIs/data structures
- `__kuap_lock()`, `__kuap_save_and_lock()`, `kuap_user_restore()`, and `__kuap_kernel_restore()` handle entry/exit state transitions.
- `uaccess_begin_booke()`, `uaccess_end_booke()`, `allow_user_access()`, `prevent_user_access()`, `prevent_user_access_return()`, and `restore_user_access()` provide the runtime user-access toggles.
- `__bad_kuap_fault()` reports whether a fault happened while access was blocked.

## Control flow
On entry to sensitive kernel sections the code clears `SPRN_PID` and synchronizes with `isync`. User accesses temporarily restore the current thread PID, then clear it again afterward. Exception return paths restore user access if KUAP is enabled.

## Dependencies
Depends on `asm/mmu.h`, `linux/sched.h`, `asm/reg.h`, and the current thread PID storage. Most code is gated by `CONFIG_PPC_KUAP`.

## Integration points
Used by generic uaccess and fault-handling code for Book-E platforms implementing KUAP-style protections.

## Risks
This is security-sensitive control-flow code. Missing a restore or lock transition would either overexpose user memory to the kernel or spuriously block valid accesses and faults.

## Test/build signals
Signals include KUAP-enabled Book-E builds and runtime fault/uaccess coverage that exercises entry, nested save-and-lock, and restoration paths.
