# Research: sources/linux/include/uapi/linux/dlm_plock.h

## Purpose
This header defines the DLM plock misc-device protocol for distributed POSIX file locks.

## Important APIs/Data Structures
The misc device name is `dlm_plock`, and the protocol version is `1.2.0`. Operations include lock, unlock, get, and cancel. `DLM_PLOCK_FL_CLOSE` marks close-related operations. `struct dlm_plock_info` carries version, operation type, exclusive/wait flags, pid, node ID, return value, filesystem ID, lock number, byte range, and owner.

## Control Flow
Userspace lock management code exchanges `dlm_plock_info` records with the misc device to request or answer distributed POSIX lock operations. The operation type selects lock/unlock/get/cancel behavior, and `rv` returns the result.

## Dependencies
The header depends on Linux fixed-width types.

## Integration Points
It integrates clustered filesystems using DLM for POSIX locks, plock helper daemons, and node-aware lock coordination.

## Risks
Byte-range endpoints, owner IDs, node IDs, and close flags must match VFS lock semantics. Incorrect return values can grant conflicting POSIX locks across nodes.

## Test/Build Signals
Build signals include plock helper compilation. Runtime signals include correct lock/unlock/get/cancel exchanges, blocking versus nonblocking behavior from `wait`, and consistent return values under multi-node contention.
