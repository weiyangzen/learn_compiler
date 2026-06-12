# Research: sources/linux/fs/afs/misc.c

## Purpose
`misc.c` supplies shared error handling for AFS operations. It translates remote AFS, VL, UAE, RxKAD/RxGK, Kerberos, and RxRPC abort codes into Linux errno values, then prioritizes accumulated errors across retry attempts.

## Important APIs/Data Structures
- `afs_abort_to_error(u32 abort_code)` maps protocol abort numbers to negative Linux error codes.
- `afs_prioritise_error(struct afs_error *e, int error, u32 abort_code)` updates an `afs_error` accumulator while preserving more meaningful or higher-priority failures.
- `struct afs_error` is defined in `internal.h` and records `error`, `abort_code`, `responded`, and `aborted`.

## Control Flow
Abort mapping is a large `switch` with explicit cases for low errno values, VICE volume errors, VL server errors, unified AFS error-table values, RxKAD/RxGK security failures, Kerberos unsupported key types, and unsupported operation aborts. Error prioritization treats success as clearing the accumulator, stores remote aborts as responded failures, and otherwise preserves earlier stronger network/system failures according to a fixed fallthrough ordering.

## Dependencies
The file includes `afs_fs.h` for AFS/VL abort constants, `protocol_uae.h` for UAE constants, and Kerberos/RxRPC constants through kernel crypto and internal headers.

## Integration Points
`rotate.c`, VL rotation code, and inline helpers in `internal.h` use `afs_prioritise_error()` via `afs_op_accumulate_error()` to choose the final errno after trying multiple servers or addresses. `afs_abort_to_error()` is the central remote-abort translation used when RxRPC reports `-ECONNABORTED`.

## Risks
Incorrect mappings can change user-visible errno behavior and retry decisions. The prioritization order is subtle: later low-level address errors may be ignored if a more informative timeout, memory, RF-kill, or response-derived error is already present. Conditional RxGK constants must remain guarded for kernels or configs where they are unavailable.

## Test/Build Signals
Compile-time signals include availability of all referenced abort constants under enabled configs. Runtime signals appear as final syscall errnos after server aborts, volume movement/offline scenarios, authentication failures, and multi-address failover. Unit-like validation would focus on table mappings and accumulator precedence.
