# Research: sources/linux/kernel/nscommon.c

## Purpose
`nscommon.c` centralizes shared namespace bookkeeping for `struct ns_common`: initialization, proc inode allocation/freeing, owner discovery, active-reference propagation through user-namespace ownership, and visibility checks for namespace listing.

## Important APIs/Data Structures
- `__ns_common_init()` initializes `struct ns_common` fields, namespace tree nodes, owner roots, proc inode numbers, and active-reference counters.
- `__ns_common_free()` releases the proc namespace inode number.
- `ns_owner()` maps any namespace to its owning `struct user_namespace` via `proc_ns_operations::owner`.
- `__ns_ref_active_get()` and `__ns_ref_active_put()` maintain active namespace references and cascade changes through owning user namespaces.
- `may_see_all_namespaces()` checks whether current is in `init_pid_ns` and has `CAP_SYS_ADMIN` over the init user namespace.
- Under `CONFIG_DEBUG_VFS`, `ns_debug()` validates that each namespace type uses the expected `proc_ns_operations`.

## Control Flow
Initialization sets the regular refcount to one, clears namespace IDs and stashed dentries, initializes three namespace tree nodes plus the owner root, validates operation tables in debug builds, and either uses a supplied inode number or allocates one through procfs. Initial namespaces start with an active count of one; non-initial namespaces start inactive until installed. Active-reference get increments the target and, if it resurrected a zero count, walks owner namespaces and resurrects them too. Active-reference put decrements the target and, when it reaches zero, walks upward decrementing owner namespaces until it reaches an active owner or init namespace.

## Dependencies
- `linux/ns_common.h` defines the shared namespace object and refcount helpers.
- `linux/proc_ns.h` supplies `proc_ns_operations`, namespace inode helpers, and init namespace operations.
- `linux/nstree.h` supplies tree-node initialization.
- `linux/user_namespace.h` provides owner user namespace conversion and `init_user_ns`.
- `linux/vfsdebug.h` supplies `VFS_WARN_ON_ONCE()` diagnostics.

## Integration Points
- Namespace-specific code calls `ns_common_init()`/`ns_common_free()` wrappers around these helpers.
- Namespace trees depend on the initialized tree nodes and owner root before registration.
- `nstree.c` uses active references to avoid listing inactive namespaces.
- Credential and nsproxy switching paths in `nsproxy.c` call active get/put wrappers for user namespaces and namespace sets.

## Risks
- Owner callbacks are mandatory for non-init namespaces; missing or mismatched callbacks trigger debug warnings and can break active-reference propagation.
- Incorrect active-reference balancing can leave namespace ownership trees invisible too early or permanently active.
- Initial namespaces are special-cased by inode/ID checks; misidentifying an init namespace changes lifetime semantics.

## Test/Build Signals
- Build configurations with `CONFIG_DEBUG_VFS`, namespace feature toggles, and user namespaces should compile all switch cases.
- Runtime signals include absence of `VFS_WARN_ON_ONCE()` diagnostics during namespace create/free and setns operations.
- Tests should exercise namespace resurrection through an external reference, final active put cascades, and permission behavior of `may_see_all_namespaces()`.
