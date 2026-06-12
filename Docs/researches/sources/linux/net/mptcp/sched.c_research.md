# Research: sources/linux/net/mptcp/sched.c

## Purpose

`sched.c` implements the MPTCP packet scheduler registry and the built-in default scheduler. It lets kernel or BPF-backed scheduler ops register by name, initializes/releases the selected scheduler for each MPTCP socket, and asks the active scheduler to mark subflows for normal send or retransmission.

## Important APIs and Data Structures

- `mptcp_sched_list` is the RCU-protected global list of registered `struct mptcp_sched_ops`.
- `mptcp_sched_default` chooses subflows through `mptcp_subflow_get_send()` and `mptcp_subflow_get_retrans()`.
- `mptcp_sched_find()`, `mptcp_get_available_schedulers()`, `mptcp_validate_scheduler()`, `mptcp_register_scheduler()`, and `mptcp_unregister_scheduler()` manage scheduler discovery and registration.
- `mptcp_init_sched()` attaches a scheduler to `msk->sched` and holds the owning module/BPF object.
- `mptcp_release_sched()` releases per-socket scheduler state and module/BPF references.
- `mptcp_sched_get_send()` and `mptcp_sched_get_retrans()` clear shortcut cases, check existing scheduled bits, and invoke the current scheduler ops.

## Control Flow

At init, `mptcp_sched_init()` registers the default scheduler. Lookup walks the RCU list by scheduler name. Registration validates that `get_send` exists, takes the list spinlock, rejects duplicate names, and appends with RCU list primitives. Unregistration refuses to remove the default scheduler and otherwise removes the entry under the same lock.

Per socket, `mptcp_init_sched()` selects the requested scheduler or default, obtains a module/BPF reference with `bpf_try_module_get()`, stores it in `msk->sched`, and calls optional `init()`. Release clears `msk->sched`, calls optional `release()`, and drops the reference.

Send scheduling first handles fallback directly: if the first subflow can send and has stream memory, it is marked scheduled. Otherwise it returns an error. Non-fallback scheduling returns immediately if any subflow is already scheduled, then invokes default or custom `get_send()`.

Retransmission scheduling rejects fallback, returns if any subflow is already scheduled, then invokes default `get_retrans()`, custom `get_retrans()`, or custom `get_send()` as a fallback.

## Dependencies

This file depends on `protocol.h` for `struct mptcp_sock`, `struct mptcp_subflow_context`, scheduler ops declarations, subflow iteration macros, fallback checks, and core subflow selection helpers. It also uses Linux list, RCU list, spinlock, module, and BPF module-reference helpers.

## Integration Points

- `protocol.c` calls `mptcp_sched_init()` during global MPTCP init, `mptcp_init_sched()` during socket initialization and passive clone creation, `mptcp_release_sched()` during socket destruction, and `mptcp_sched_get_send()`/`mptcp_sched_get_retrans()` during transmit and retransmit paths.
- Sysctl/control-plane code outside this subset can list available schedulers and choose a scheduler by name through `mptcp_sched_find()`.
- Custom scheduler modules integrate by filling `struct mptcp_sched_ops` and registering with this file.

## Risks

- `mptcp_sched_find()` is documented as requiring the RCU read lock, but `mptcp_register_scheduler()` calls it while holding the spinlock. This works only if list mutation and lookup assumptions remain compatible.
- Scheduler callbacks mark subflows via `subflow->scheduled`; callers later clear those bits. A buggy custom scheduler can leave stale scheduled bits or mark unusable subflows.
- Fallback bypasses custom scheduling entirely. Custom schedulers must not assume they are called in fallback mode.
- Module/BPF reference handling must stay paired in init/release or sockets can retain unloadable scheduler code.

## Test and Build Signals

- Build signals include successful compilation of `struct mptcp_sched_ops` references and module/BPF helper usage.
- Runtime tests should list available schedulers, select default and custom schedulers, open/close sockets to exercise init/release, transmit over active and backup subflows, retransmit after subflow loss, and verify fallback still sends only on the first TCP subflow.
- Concurrency tests should register/unregister non-default schedulers while creating sockets to exercise RCU/list behavior.
