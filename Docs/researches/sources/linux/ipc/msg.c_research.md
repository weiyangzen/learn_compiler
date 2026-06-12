# Research: sources/linux/ipc/msg.c

## Purpose
`msg.c` implements System V message queues: `msgget`, `msgctl`, `msgsnd`, and `msgrcv`, plus namespace initialization/exit and `/proc/sysvipc/msg` reporting. It manages queue creation, permission checks, blocking sender/receiver lists, message selection by type, IPC control operations, and resource accounting.

## Important APIs/Data Structures
`struct msg_queue` is the kernel object for a queue, embedding `kern_ipc_perm`, timestamps, byte/message counters, byte limit, last sender/receiver pids, and lists for queued messages, sleeping receivers, and sleeping senders. `struct msg_receiver` records a blocked receive request, selection mode, max size, and delivered message pointer. `struct msg_sender` records blocked senders waiting for space. Search modes include any, equal, not-equal, less-or-equal, and checkpoint/restore message-number copy.

Public and syscall-facing functions include `ksys_msgget()`, `ksys_msgctl()`, `ksys_msgsnd()`, `ksys_msgrcv()`, compat variants, `msg_init_ns()`, `msg_exit_ns()`, and `msg_init()`.

## Control Flow
`msgget` delegates to generic `ipcget()` with `newque()` as the creator. `msgctl` dispatches info/stat/set/remove commands; destructive or mutating commands take the namespace id rwsem in write mode through `msgctl_down()`. `msgsnd` validates message size/type, copies the payload using `load_msg()`, locks the queue, waits for capacity if needed, then either directly delivers to a compatible sleeping receiver via `pipelined_send()` or appends to `q_messages`. `msgrcv` converts type flags into a search mode, finds a matching queued message or blocks on `q_receivers`, and uses release/acquire ordering so a woken receiver can consume a delivered message without relocking in the fast path.

## Dependencies
The implementation depends on the generic IPC id/permission helpers from `util.h`, IPC namespace state, LSM security hooks, audit hooks, RCU, per-CPU counters for message bytes/headers, wake queues, user-copy helpers, compat conversion helpers from `compat.c`, and shared message allocation/copy functions from `msgutil.c`.

## Integration Points
`namespace.c` calls `msg_init_ns()` and `msg_exit_ns()` for per-namespace lifecycle. `ipc_sysctl.c` exposes `msg_ctlmax`, `msg_ctlmnb`, and `msg_ctlmni`. The old `sys_ipc` multiplexer in `syscall.c` calls the `ksys_*` functions. `/proc/sysvipc/msg` is registered by `msg_init()` and displays queue state.

## Risks
The lockless receive handoff is subtle: `r_msg` must be published with release semantics and consumed with acquire semantics to avoid stale payload state. Queue removal must wake blocked senders and receivers with `-EIDRM` while respecting RCU lifetime. Type selection and `MSG_COPY` must preserve historical ABI semantics. Per-CPU counters and queue byte counters must stay balanced on direct delivery versus queued delivery. Permission changes can invalidate sleeping receivers and must expunge them.

## Test/Build Signals
Build coverage requires `CONFIG_SYSVIPC`; compat and checkpoint/restore add extra paths. Runtime tests should cover queue creation limits, `IPC_STAT/SET/RMID`, `MSG_STAT_ANY`, send/receive ordering by type, `MSG_EXCEPT`, negative type selection, blocking and `IPC_NOWAIT`, `MSG_NOERROR`, `MSG_COPY` when configured, removal while tasks sleep, `/proc/sysvipc/msg` output, and namespace-specific sysctl limits.
