# Research: sources/linux/include/linux/dlm.h

## Purpose
This header exposes the Distributed Lock Manager interface for clustered filesystems and other kernel users that need lockspaces and distributed lock/unlock operations.

## Important APIs/Data Structures
`struct dlm_slot` describes cluster node slot metadata. `struct dlm_lockspace_ops` provides callbacks for recovery results. The API uses opaque `dlm_lockspace_t`, lockspace creation with `dlm_new_lockspace()`, release with `dlm_release_lockspace()`, and lock operations through `dlm_lock()` and `dlm_unlock()`. Flags define lockspace behavior, release modes, and lock operation semantics.

## Control Flow
A user creates or joins a named lockspace, then submits lock requests with a mode, resource name, lock status block, flags, and completion callbacks. Unlock paths pass the lock ID and flags, and lockspace release can wait for no locks, unused state, normal release, recovery, or no-event modes.

## Dependencies
The header depends on DLM constants from UAPI headers and callback types used by cluster-aware subsystems.

## Integration Points
It is the kernel contract between clustered filesystems such as GFS2 and the DLM core. It also pairs with `dlm_plock.h` for POSIX lock mediation.

## Risks
Lock mode, flag, and callback misuse can produce distributed deadlocks or recovery races. Lockspace release mode must match outstanding locks and cluster state.

## Test/Build Signals
Build signals are DLM client modules compiling against the prototypes. Runtime signals include cluster join/leave, lock conversion, unlock callbacks, recovery callbacks, and lockspace release under node failure.
