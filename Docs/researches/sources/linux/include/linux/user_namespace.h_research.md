# Research: sources/linux/include/linux/user_namespace.h

## Purpose
Defines user namespace data structures, UID/GID/project ID mapping storage, per-user resource counters, and user namespace lifecycle APIs. It is the core header for namespace ownership and credential isolation.

## Important APIs/Data Structures
Important structures are `uid_gid_extent`, `uid_gid_map`, `user_namespace`, and `ucounts`. Enums define ucount and rlimit counter types. APIs allocate, get, put, create, unshare, compare, and query namespaces; manage proc map writes; manage setgroups policy; and increment/decrement resource counters and rlimit counts.

## Control Flow
Namespace creation initializes mappings, ownership, capabilities, sysctls, and counters. Credential or procfs operations write ID maps and setgroups policy. Resource users increment `ucounts`; teardown decrements references and frees namespace state through `put_user_ns` and `__put_user_ns`.

## Dependencies
Includes kref, nsproxy, ns_common, RCU list, sched, workqueue, rcuref, rwsem, sysctl, and err headers. It depends on credentials, procfs, sysctl, capabilities, and namespace infrastructure.

## Integration Points
Used by process creation, unshare/clone, proc UID/GID map files, capability checks, sysctl registration, and subsystems enforcing per-user namespace limits.

## Risks
ID-map extent limits and binary-search assumptions must remain consistent. Reference counting spans RCU, workqueues, and credential lifetimes. Incorrect setgroups or parent relationship checks can create privilege escalation. Disabled user namespaces use stubs that reject creation and collapse comparisons.

## Test/Build Signals
Build signals include `CONFIG_USER_NS` and non-userns configurations. Runtime tests should cover clone/unshare user namespaces, UID/GID/project mappings, setgroups restrictions, nested namespaces, counter limits, sysctl registration, and namespace teardown.
