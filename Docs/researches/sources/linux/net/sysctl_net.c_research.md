# Research: sources/linux/net/sysctl_net.c

## Purpose
`sysctl_net.c` provides the network namespace aware sysctl infrastructure for `/proc/sys/net`. It creates the root net sysctl directory, initializes a per-net `ctl_table_set`, applies namespace-aware permissions and ownership, and exposes registration helpers for network sysctl tables.

## Important APIs/Data Structures
The file defines `net_sysctl_root`, `sysctl_pernet_ops`, `net_header`, `net_sysctl_init()`, `register_net_sysctl_sz()`, and `unregister_net_sysctl_table()`. Helper callbacks include `net_ctl_header_lookup()`, `is_seen()`, `net_ctl_permissions()`, `net_ctl_set_ownership()`, and `ensure_safe_net_sysctl()`.

## Control Flow
At init, `net_sysctl_init()` registers an empty top-level `net` sysctl directory outside network namespaces, then registers per-net operations. For each network namespace, `sysctl_net_init()` calls `setup_sysctl_set()` on `net->sysctls`; exit calls `retire_sysctl_set()`. When a subsystem registers a net sysctl table, `register_net_sysctl_sz()` validates writable entries for non-init namespaces and then calls `__register_sysctl_table()`.

## Dependencies
The file depends on sysctl core APIs, network namespace state in `current->nsproxy->net_ns`, user namespace capability checks, kernel/module address classification helpers, and pernet subsystem registration.

## Integration Points
Network subsystems use `register_net_sysctl_sz()` and `unregister_net_sysctl_table()` to install per-net sysctl tables. Permission handling integrates with `CAP_NET_ADMIN` in the target net namespace's user namespace and maps ownership to namespace root UID/GID when valid.

## Risks
Writable sysctls in non-init namespaces can leak global kernel or module state if their `data` pointer targets global storage. `ensure_safe_net_sysctl()` mitigates this by warning and clearing write bits, but that means misregistered tunables silently become read-only after the warning. Permission expansion for `CAP_NET_ADMIN` intentionally grants owner-like access, so capability checks must use the correct user namespace.

## Test/Build Signals
Signals include successful `net_sysctl_init()` during networking init, `/proc/sys/net` visibility, per-net sysctl registration from protocol modules, namespace-specific ownership and permissions, warning coverage for unsafe writable global data, and clean table unregistration during namespace teardown.
