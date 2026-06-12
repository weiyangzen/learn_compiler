# Research: sources/linux/net/devlink/netlink.c

## Purpose
`netlink.c` provides shared generic netlink plumbing for devlink: family definition, multicast groups, per-socket notification filters, devlink lookup from attributes, pre/post operation locking, nested handle encoding, reply allocation, and common dump iteration.

## Important APIs/Data Structures
`devlink_nl_family` defines the generic netlink family name, version, namespace support, parallel ops, generated split ops, multicast groups, and per-socket private storage. `struct devlink_nl_sock_priv` stores an RCU-protected `struct devlink_obj_desc` notification filter plus a spinlock.

Important helpers include `devlink_nl_notify_filter_set_doit()`, `devlink_nl_notify_filter()`, `devlink_nl_put_nested_handle()`, `devlink_nl_msg_reply_and_new()`, `devlink_get_from_attrs_lock()`, pre-doit variants, post-doit variants, and `devlink_nl_dumpit()`.

## Control Flow
Socket private init sets up the filter lock; destroy frees any filter through RCU. The filter-set command builds a compact descriptor from optional bus name, dev name, devlink index, and port index attributes, rejects empty filters by clearing the filter, and atomically replaces the socket filter under the spinlock.

Lookup accepts either a devlink index or a bus/dev name pair. For index-based devlinks using the synthetic index bus name, it parses the device name as an index. Found instances are reference-counted, devlink-locked, optionally device-locked, and then checked for registered state.

Pre-doit helpers store the locked devlink in `info->user_ptr[0]` and optionally resolve a required or optional port into `info->user_ptr[1]`. Post-doit releases locks and references. Dump helpers either dump a single filtered instance or iterate registered instances in the caller's net namespace, preserving position in `devlink_nl_dump_state`.

## Dependencies
The file depends on generic netlink, netlink socket private storage, RCU, spinlocks, net namespace helpers, devlink xarray lookup from `core.c`, port lookup helpers, and generated `devlink_nl_ops`.

## Integration Points
Generated devlink netlink operations use these pre/post/dump helpers. Feature-specific command handlers depend on `info->user_ptr[0]` and `[1]` being populated consistently. Notification send helpers in `devl_internal.h` use `devlink_nl_notify_filter()` to suppress multicast messages that do not match a socket filter.

## Risks
Lock and reference pairing is critical; every successful pre-doit path must reach the matching post-doit path. Attribute lookup rejects mixed index and name addressing, so userspace command compatibility depends on preserving those rules. Notification filters are RCU-managed and must not retain pointers outside their allocated descriptor. This source copy includes a duplicated `goto unlock;` in the port-required error path, which build checks should flag if syntactically problematic.

## Test/Build Signals
Tests should cover lookup by index, lookup by bus/dev name, synthetic index bus lookup, missing attributes, unregistered instance races, required and optional port pre-doit behavior, single-instance and all-instance dumps, per-socket notification filters, and generic netlink family registration with generated ops.
