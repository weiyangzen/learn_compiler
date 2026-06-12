# Research: sources/linux/include/linux/dlm_plock.h

## Purpose
This header declares the DLM POSIX lock bridge used to coordinate file-region locks across a DLM lockspace.

## Important APIs/Data Structures
The APIs are `dlm_posix_lock()`, `dlm_posix_unlock()`, `dlm_posix_cancel()`, and `dlm_posix_get()`. They accept a `dlm_lockspace_t`, resource number, `struct file`, command, and `struct file_lock` where appropriate.

## Control Flow
Filesystem POSIX locking code routes lock, unlock, cancel, and query operations through these helpers. The DLM layer translates local VFS lock requests into distributed plock state and returns normal lock operation status.

## Dependencies
It depends on the DLM lockspace type from `linux/dlm.h`, VFS `struct file`, and file locking data from `struct file_lock`.

## Integration Points
The header integrates DLM-backed filesystems with the generic POSIX lock path, ensuring file locks are coherent across cluster nodes.

## Risks
The resource number must be stable for the file being locked. Cancellation and query semantics need to match VFS expectations or blocked lock waiters can be left in the wrong state.

## Test/Build Signals
Signals include clustered filesystem builds, POSIX lock/unlock tests across multiple nodes, blocked lock cancellation, and `F_GETLK` behavior through `dlm_posix_get()`.
