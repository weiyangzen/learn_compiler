# Research: sources/linux/fs/smb/smbdirect/socket.h

## Purpose
Defines the private SMB Direct socket state machine, per-socket data structure, logging helpers, status-check macros, send/receive/MR/RW I/O structures, and socket initialization routine used throughout the SMB Direct implementation.

## Important APIs/data structures
- `enum smbdirect_socket_status` enumerates lifecycle states from created, listening, resolve/connect/negotiate phases, connected, error, disconnecting, disconnected, and destroyed.
- `smbdirect_socket_status_string()` converts statuses to readable strings.
- `enum smbdirect_keepalive_status` tracks idle keepalive state.
- `struct smbdirect_socket` is the core object containing status, wait queues, workqueues, references, RDMA CM state, IB resources, parameters, connect/listen/accept state, send/receive credit and buffer state, MR pool state, RDMA RW credit state, statistics, and logging callbacks.
- `smbdirect_socket_init()` initializes every embedded lock, list, wait queue, work item, reference, counter, default workqueue pointer, and disabled callback.
- `struct smbdirect_send_io`, `struct smbdirect_send_batch`, `struct smbdirect_recv_io`, `struct smbdirect_mr_io`, and `struct smbdirect_rw_io` define the work-request wrappers used in data and RDMA paths.

## Control flow
The header's executable inline path is `smbdirect_socket_init()`, which zeroes the socket, assigns global workqueues, installs disabled work callbacks, initializes krefs, sets default RDMA expected event and poll context, initializes listener/free/reassembly/MR lists and locks, zeros credit counters, and installs placeholder logging callbacks that warn if used before being replaced.

Status-check macros read `first_error` and `status`, log expected versus actual state, optionally warn, and optionally schedule cleanup. Logging macros call the socket's `needed` callback before formatting through `vaprintf`.

## Dependencies
The header depends on wait queues, workqueues, krefs, mempools, spinlocks, mutexes, completions, and RDMA RW declarations. It also depends on `smbdirect_globals` being declared before inclusion, which is handled by `internal.h`.

## Integration points
Every SMB Direct `.c` file manipulates fields defined here. `socket.c` owns lifecycle and cleanup transitions; `connect.c` and `accept.c` drive status through setup and negotiation; `connection.c` consumes send/receive/reassembly fields; `mr.c` consumes MR fields; `rw.c` consumes RDMA RW fields; `debug.c` reads statistics and negotiated values.

## Risks
`struct smbdirect_socket` is large and tightly coupled; layout changes can affect many files and embedded users. Work items are initialized to disabled warning callbacks until the relevant lifecycle phase installs real handlers, so queuing too early indicates a logic error. Several macros reference the identifier `sc` in logging branches, so call sites must use the conventional variable name or compile will fail. Default logging callbacks warn if callers forget to install logging before emitting logs. Atomic counters and list fields require their documented locks/wait queues; misuse can cause credit leaks, hangs, or list corruption.

## Test/build signals
Build signals include all files compiling with the macros, no missing global workqueue declaration, and correct sizes for batch storage users. Runtime validation should inspect initialization defaults, disabled work not firing in valid paths, status-string coverage, logging callback installation, credit counter initialization, listener and reassembly list initialization, and MR/RW state defaults.
