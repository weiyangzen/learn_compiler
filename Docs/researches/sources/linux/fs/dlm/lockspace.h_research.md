# Research: sources/linux/fs/dlm/lockspace.h

## Purpose

`lockspace.h` declares the lockspace lifecycle and lookup interface used by DLM subsystems. It also defines the internal `DLM_LSFL_FS` flag that marks a lockspace user as an in-kernel filesystem user with direct callback support.

## Important APIs/data structures

- `DLM_LSFL_FS` marks filesystem/kernel lockspaces.
- `dlm_lockspace_init()` and `dlm_lockspace_exit()` manage global lockspace infrastructure.
- `dlm_find_lockspace_global(uint32_t id)`, `dlm_find_lockspace_local(void *id)`, and `dlm_find_lockspace_device(int minor)` return referenced `struct dlm_ls` objects from different identifiers.
- `dlm_put_lockspace()` releases a lookup reference.
- `dlm_stop_lockspaces()` stops running lockspaces when userspace control is unavailable.
- `dlm_new_user_lockspace()` creates a userspace-facing lockspace with flags, LVB length, optional lockspace ops, and an output handle.

The header declares `struct dlm_ls` through included context rather than defining new structures.

## Control flow

Including code calls initialization at DLM module setup, creates user lockspaces through `dlm_new_user_lockspace()`, finds active lockspaces before processing user or network operations, balances lookups with `dlm_put_lockspace()`, and calls `dlm_stop_lockspaces()` when the userspace control daemon disappears. The detailed lifecycle flow is implemented in `lockspace.c`.

## Dependencies

The declarations need DLM lockspace types, `uint32_t`, and `struct dlm_lockspace_ops`. In practice, callers include `dlm_internal.h` and UAPI DLM headers before or beside this file.

## Integration points

- `lock.c` uses lockspace lookup/release around public kernel lock APIs and packet receive.
- `dir.c` includes the header while participating in recovery and directory rebuilds tied to lockspace state.
- User-device code uses device-minor lookup and `dlm_new_user_lockspace()`.
- Module initialization and shutdown call the global init/exit functions.

## Risks

- Every successful `dlm_find_lockspace_*()` call increments `ls_count`; missed `dlm_put_lockspace()` calls can block final removal.
- The header exposes only `dlm_new_user_lockspace()`; filesystem creation is implemented in `lockspace.c` but expected to be declared through other public DLM headers.
- `DLM_LSFL_FS` is marked internal and slated for future removal, so new code should avoid depending on it beyond existing lifecycle paths.

## Test/build signals

Build signals are successful compilation of lock, directory, user-device, and module code that includes this header. Runtime signals include balanced lockspace references, correct global/local/device lookup behavior, user lockspace creation rejecting unsupported softirq flags, and `dlm_stop_lockspaces()` stopping active lockspaces when control infrastructure is gone.

