# Research: sources/linux/kernel/cgroup/namespace.c

## Purpose
This file implements cgroup namespace creation, installation, lookup, ownership, and teardown. A cgroup namespace gives processes a cgroup-root view anchored at the css_set captured when the namespace is created.

## Important APIs and Data Structures
The main data structure is `struct cgroup_namespace`, which contains `struct ns_common`, a user namespace, ucounts, and a `root_cset`. Important functions include `copy_cgroup_ns()`, `free_cgroup_ns()`, `cgroupns_install()`, `cgroupns_get()`, `cgroupns_put()`, and `cgroupns_owner()`. The proc namespace operations are registered as `cgroupns_operations`.

## Control Flow
`copy_cgroup_ns()` returns the old namespace unless `CLONE_NEWCGROUP` is requested. For a new namespace it checks `CAP_SYS_ADMIN`, charges the user's `UCOUNT_CGROUP_NAMESPACES`, snapshots current's css_set under `css_set_lock`, allocates and initializes the namespace, stores the user namespace and root css_set, and adds it to the namespace tree. `cgroupns_install()` validates capabilities in both the caller and target user namespaces, then swaps the task's nsproxy cgroup namespace reference.

Teardown through `free_cgroup_ns()` removes the namespace from the namespace tree, drops the root css_set, decrements ucounts, drops the user namespace, frees the common namespace object, and finally releases memory after an RCU grace period.

## Dependencies
The file depends on cgroup internal css_set helpers, namespace common helpers, `nsproxy`, proc namespace operations, user namespace capabilities, ucounts limits, the namespace tree, RCU freeing, and task locking.

## Integration Points
`copy_cgroup_ns()` is used by clone/unshare namespace creation. `cgroupns_operations` integrates with `/proc/<pid>/ns/cgroup`, setns installation, namespace reference management, and namespace ownership queries. Cgroup path rendering elsewhere uses the namespace root css_set stored here.

## Risks
Namespace creation cannot take `cgroup_mutex`, so css_set capture relies on `css_set_lock` and correct reference handling. Capability checks must cover both creating and installing namespaces. Ucount charges must be released on all allocation failure paths. Freeing is RCU-delayed because namespace tree traversal can be concurrent.

## Test and Build Signals
Build coverage requires cgroup namespace support and proc namespace operations. Runtime tests should clone and unshare with `CLONE_NEWCGROUP`, exercise permission failures without `CAP_SYS_ADMIN`, inspect `/proc/<pid>/ns/cgroup`, use setns into another cgroup namespace, and verify ucount exhaustion and teardown reference handling.
