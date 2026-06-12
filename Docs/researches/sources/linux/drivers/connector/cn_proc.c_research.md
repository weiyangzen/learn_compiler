# Research: sources/linux/drivers/connector/cn_proc.c

## Purpose
This file implements the connector-based process events publisher. It listens for userspace multicast control messages, tracks listener state, filters events per socket, and emits fork/exec/id/sid/ptrace/comm/coredump/exit notifications over the connector netlink channel.

## Important APIs/data structures
- `CN_PROC_MSG_SIZE` and `buffer_to_cn_msg()` provide the aligned stack-buffer layout used for `struct cn_msg` plus `struct proc_event`.
- `proc_event_num_listeners` tracks whether anyone is actively listening.
- `struct local_event` provides per-CPU sequencing plus a `local_lock_t` to keep message order stable during send.
- Event producers: `proc_fork_connector()`, `proc_exec_connector()`, `proc_id_connector()`, `proc_sid_connector()`, `proc_ptrace_connector()`, `proc_comm_connector()`, `proc_coredump_connector()`, `proc_exit_connector()`.
- Control path: `cn_filter()`, `send_msg()`, `cn_proc_ack()`, `cn_proc_mcast_ctl()`, `cn_proc_init()`.

## Control flow
Userspace first sends a connector control message handled by `cn_proc_mcast_ctl()`. That function validates namespace constraints, parses either a full `struct proc_input` or the legacy multicast-op-only payload, updates per-socket filter state in `sk->sk_user_data`, adjusts the global listener count, and replies with `cn_proc_ack()`. Once listeners exist, kernel hooks call event producer functions such as `proc_fork_connector()`: each builds a stack-local `cn_msg`/`proc_event`, fills event-specific payload fields, and hands it to `send_msg()`. `send_msg()` assigns a per-CPU sequence number, fills the CPU field, and broadcasts through `cn_netlink_send_mult()` with `cn_filter()` so each subscribed socket only receives the events it asked for.

## Dependencies
- Generic connector core APIs: `cn_add_callback()` and `cn_netlink_send_mult()`.
- Process-event ABI types from `<linux/cn_proc.h>`.
- Task, credential, PID namespace, and RCU helpers from the scheduler/security parts of the kernel.
- Netlink socket state via `struct sock` and `sk_user_data`.

## Integration points
- Registers a callback for `{ CN_IDX_PROC, CN_VAL_PROC }` in `cn_proc_init()`.
- Exposes events to user space through the connector multicast group `CN_IDX_PROC`.
- Depends on external kernel call sites invoking the exported `proc_*_connector()` functions when lifecycle events happen.
- Uses connector-core bind/release behavior to manage per-socket state lifetime.

## Risks
- Namespace filtering is strict: only callers in the initial user and PID namespaces can control subscriptions, which is intentional but easy to misread as a bug from containerized environments.
- Listener accounting and per-socket `sk_user_data` must stay consistent across listen/ignore transitions; otherwise the publisher could leak memory or overcount listeners.
- Event filtering mixes event-type masks with a special “non-zero exit only” mode, so future event additions must preserve that interpretation carefully.

## Test/build signals
- Build signal: the file is only compiled when `CONFIG_PROC_EVENTS` is enabled.
- Runtime positive signal: successful `cn_add_callback(..., "cn_proc", ...)` registration from `cn_proc_init()`.
- Runtime failure signals: `pr_warn("cn_proc failed to register")` on init failure, plus missing acknowledgements or absent events if listener setup or filtering is wrong.
