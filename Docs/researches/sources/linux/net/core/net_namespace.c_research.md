# Research: sources/linux/net/core/net_namespace.c

## Purpose

`net_namespace.c` implements network namespace lifetime, registration of per-network-namespace subsystems, namespace IDs, rtnetlink namespace-ID operations, initial namespace setup, namespace cleanup, and proc namespace operations.

## Important APIs/Data Structures

- `init_net` is the initial network namespace and is exported.
- `net_namespace_list` holds live namespaces and is protected by `net_rwsem`.
- `pernet_list`, `first_device`, and `pernet_ops_rwsem` manage registered `struct pernet_operations`.
- `struct net_generic` stores per-subsystem generic data indexed by IDs allocated from `net_generic_ids`.
- Namespace-ID state is kept in each namespace's `netns_ids` IDR under `nsid_lock`.
- Exported APIs include `peernet2id_alloc()`, `peernet2id()`, `get_net_ns_by_id()`, `net_ns_get_ownership()`, `net_ns_barrier()`, `__put_net()`, `get_net_ns()`, `get_net_ns_by_fd()`, `get_net_ns_by_pid()`, `register_pernet_subsys()`, `unregister_pernet_subsys()`, `register_pernet_device()`, and `unregister_pernet_device()`.
- `netns_operations` connects network namespaces to proc namespace APIs when `CONFIG_NET_NS` is enabled.

## Control Flow

`net_ns_init()` allocates generic storage for `init_net`, preinitializes common namespace fields, runs `setup_net()` for all registered pernet operations, marks initialization complete, registers namespace debug initialization, and registers rtnetlink namespace-ID handlers.

Creating a namespace through `copy_net_ns()` either returns a reference to the old namespace or allocates a new namespace, charges namespace ucounts, preinitializes fields, and runs `setup_net()` under `pernet_ops_rwsem`. `setup_net()` assigns a namespace cookie, runs every pernet initializer in order, adds the namespace to the global list, and registers it with the namespace tree.

Dropping the last active namespace reference queues `cleanup_net()` work. Cleanup removes dying namespaces from discovery lists, unhashes namespace IDs that point to dying namespaces, destroys IDRs, runs pernet pre-exit/exit/free callbacks in reverse registration order, waits for RCU callbacks, and finally releases namespace common state, ucounts, key domains, user namespace references, and passive references.

Pernet registration allocates generic IDs when requested, appends operations to either subsystem or device position in `pernet_list`, initializes all existing namespaces, and unwinds in reverse on failure. Unregistration removes the operations and runs exits for all namespaces.

Rtnetlink handlers implement `RTM_NEWNSID`, `RTM_GETNSID`, and namespace-ID dumps with strict attribute validation, peer lookup by pid/fd/nsid, and notifications through `RTNLGRP_NSID`.

## Dependencies

The file depends on workqueues, rtnetlink, IDR/IDA, RCU lists, proc namespace infrastructure, user namespaces, ucounts, namespace tree helpers, netlink, sockets, ref tracking, optional key domains, optional debugfs refcount tracking, and pernet operation contracts from network namespace headers.

## Integration Points

Every namespace-aware networking subsystem integrates by registering `struct pernet_operations`. Device code relies on namespace lifetime and `net_rwsem` when walking live namespaces. Sysfs ownership uses `net_ns_get_ownership()`. Rtnetlink exposes namespace IDs to user space. `/proc/<pid>/ns/net`, `setns()`, namespace file descriptors, and process lookup use `netns_operations`, `get_net_ns_by_fd()`, and `get_net_ns_by_pid()`.

## Risks

Lifetime ordering is subtle: pernet exits must run after namespaces are removed from global discovery but before final memory release, and RCU barriers are required before callbacks can no longer reference a namespace. Lock ordering between `pernet_ops_rwsem`, `net_rwsem`, RTNL, and per-namespace locks must be preserved. Namespace-ID mappings can race with cleanup, so `maybe_get_net()` and `is_dying` checks are critical. Generic pernet IDs require matching `ops->id` and `ops->size`.

## Test/Build Signals

Build coverage should include `CONFIG_NET_NS` enabled and disabled paths, optional key support, and refcount tracker configs. Runtime validation includes creating/deleting network namespaces, registering/unregistering pernet subsystems, moving through `/proc/<pid>/ns/net` and fd-based namespace lookup, assigning/dumping nsids via rtnetlink, and verifying cleanup with `net_ns_barrier()` during module removal.
