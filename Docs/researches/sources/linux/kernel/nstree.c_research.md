# Research: sources/linux/kernel/nstree.c

## Purpose
`nstree.c` maintains globally unique namespace IDs and searchable namespace trees. It tracks namespaces in per-type rbtrees/lists, a unified tree/list, and owner-user-namespace trees, then exposes lookup and `listns()` enumeration.

## Important APIs/Data Structures
- `struct ns_tree_root` contains an rbtree and ordered list for namespace iteration.
- Global roots include `mnt_ns_tree`, `net_ns_tree`, `uts_ns_tree`, `user_ns_tree`, `ipc_ns_tree`, `pid_ns_tree`, `cgroup_ns_tree`, `time_ns_tree`, and the internal `ns_unified_root`.
- `ns_tree_lock` is a seqlock used by writers and RCU-style readers.
- `ns_tree_node_init()`, `ns_tree_root_init()`, `ns_tree_node_empty()`, `ns_tree_node_add()`, and `ns_tree_node_del()` manage tree/list nodes.
- `__ns_tree_add_raw()`, `__ns_tree_remove()`, `ns_tree_lookup_rcu()`, `__ns_tree_adjoined_rcu()`, and `__ns_tree_gen_id()` are the core exported/visible helpers.
- `struct klistns` and `SYSCALL_DEFINE4(listns)` implement userspace namespace ID listing.

## Control Flow
Namespace insertion takes the writer seqlock, inserts the namespace into its per-type tree, inserts it into the unified tree, and, if it has an owning user namespace, inserts it into that owner's tree. Removal reverses those steps under the writer seqlock. Lookup chooses a type-specific tree or unified tree and retries on seqlock changes while running under RCU. `listns()` validates the userspace request, bounds the output count, prepares a kernel iterator state, and either lists namespaces owned by a requested user namespace or lists from the unified/type-specific tree. Enumeration uses rbtrees to seek past the last seen namespace ID, ordered lists for forward iteration, active-reference acquisition to legitimize candidates, and permission checks before copying IDs to userspace.

## Dependencies
- `linux/nstree.h` defines tree roots, nodes, namespace ID constants, and public wrappers.
- `linux/proc_ns.h` supplies namespace operation callbacks, `ns_get_unless_inactive()`, and current namespace checks.
- RCU list helpers and bidirectional list deletion protect concurrent enumeration.
- `linux/user_namespace.h` and `nscommon.c` active-reference logic govern owner traversal and permission filtering.
- Syscall and uaccess helpers copy `struct ns_id_req` and write namespace IDs.

## Integration Points
- Namespace subsystems call `ns_tree_add()`/`ns_tree_remove()` around namespace lifetime.
- `nscommon.c` initializes the per-namespace tree nodes before insertion.
- `listns()` provides the userspace enumeration surface over the tracked namespace IDs.
- Namespace ownership trees let callers list namespaces owned by a specific user namespace.

## Risks
- Tree/list ordering must stay consistent; inserting a duplicate rbtree node while also list-linking would corrupt iteration.
- Readers rely on both RCU and seqlock retry discipline; using lookup helpers outside RCU is flagged by lockdep warnings.
- Permission filtering differs for current namespace, privileged init namespace callers, and owner-user namespace capability.
- This source has duplicated `BUILD_BUG_ON()` and `VFS_WARN_ON_ONCE()` lines; they are harmless semantically but indicate code-generation or merge noise to review.

## Test/Build Signals
- Build should cover `listns` syscall declarations and namespace type bitmask definitions.
- Runtime tests should create namespaces of multiple types, list all namespaces, list by single type, continue from `last_ns_id`, and list by owner user namespace.
- Error signals include `-EINVAL` for malformed request sizes/spare fields, `-EOPNOTSUPP` for unknown type bits, `-EOVERFLOW` for too many output IDs, `-ENOENT` for exhausted continuation, and `-EFAULT` for bad userspace buffers.
