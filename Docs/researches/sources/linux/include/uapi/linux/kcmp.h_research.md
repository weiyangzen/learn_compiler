# Research: sources/linux/include/uapi/linux/kcmp.h

## Purpose
`kcmp.h` defines the comparison types and helper structure for the `kcmp` process-resource comparison syscall.

## Important APIs/Data Structures
`enum kcmp_type` names comparable resources: file tables, VM, files, filesystem context, signal handlers, SysV sem undo state, specific files, and epoll target-file membership. `struct kcmp_epoll_slot` describes the epoll file descriptor, target file descriptor, and target fd number for `KCMP_EPOLL_TFD`.

## Control Flow
User space calls `kcmp(pid1, pid2, type, idx1, idx2)` with one of these types. For epoll target comparison, one index points to a `kcmp_epoll_slot` that identifies the epoll instance and target.

## Dependencies
The header includes `<linux/types.h>` for fixed-width integer types.

## Integration Points
It integrates with checkpoint/restore tools, debuggers, process inspection utilities, and tests that need to determine whether two processes share kernel resources.

## Risks
The syscall is permission-sensitive and may be blocked by ptrace/security policy. Return values encode ordering/equality rather than rich object data. Epoll slot arguments must match the expected structure exactly.

## Test/Build Signals
Build checks should compile syscall wrappers and the epoll slot structure. Runtime tests should compare related processes that share and do not share file tables, VM, or file descriptors, and verify permission failures for unrelated processes.
