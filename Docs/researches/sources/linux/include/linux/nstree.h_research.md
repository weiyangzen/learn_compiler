# Research: sources/linux/include/linux/nstree.h

## Purpose
`nstree.h` declares namespace tree roots and operations for adding, removing, assigning IDs to, and looking up namespaces. It gives namespace code a common red-black-tree/list infrastructure for global, per-type, and ownership views.

## Important APIs/Data Structures
- Global roots include `cgroup_ns_tree`, `ipc_ns_tree`, `mnt_ns_tree`, `net_ns_tree`, `pid_ns_tree`, `time_ns_tree`, `user_ns_tree`, and `uts_ns_tree`.
- `ns_tree_node_init()`, `ns_tree_root_init()`, `ns_tree_node_add()`, and `ns_tree_node_del()` operate on generic tree nodes.
- `ns_tree_gen_id()`, `ns_tree_add()`, `ns_tree_add_raw()`, `ns_tree_remove()`, `ns_tree_lookup_rcu()`, and `ns_tree_adjoined_rcu()` provide namespace-specific operations.
- `ns_tree_active()` tests whether a namespace's per-type tree node is linked.

## Control Flow
Concrete namespace pointers are mapped to the proper tree root using `_Generic`. `ns_tree_add()` assigns an ID for non-init namespaces or reuses the predefined init ID, then inserts the common namespace into its tree. Lookup runs under RCU by namespace ID and clone type; adjacent lookup can find previous or next namespaces for ordered traversal.

## Dependencies
The header depends on namespace tree types, `nsproxy`, rbtrees, seqlocks, RCU lists, cookies, and nsfs UAPI constants. It also relies on `to_ns_common()`, `ns_init_ns()`, and `ns_init_id()` from the namespace common type layer.

## Integration Points
Namespace creation and destruction paths call tree add/remove. nsfs/listing code uses lookup and adjacency helpers to expose active namespaces to userspace. Owner trees support relationships between owner namespaces and owned namespaces.

## Risks
Tree operations must be paired with namespace reference transitions; removing too early can make live namespaces undiscoverable, while removing too late can expose inactive namespaces. `_Generic` coverage must track all supported namespace types. RCU lookup requires callers to obey lifetime and locking rules around returned pointers.

## Test/Build Signals
Tests should create and destroy namespaces of each type, verify unique IDs, ordered traversal, lookup by ID/type, and removal on final reference. RCU and list-debug builds should catch stale traversal and list/rbtree corruption.
