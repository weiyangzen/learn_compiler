# Research: sources/linux/include/linux/ns_common.h

## Purpose
`ns_common.h` exposes common namespace initialization, ownership, reference-counting, and active-reference APIs for all namespace implementations. It is the operational companion to `ns_common_types.h`.

## Important APIs/Data Structures
- `__ns_common_init()`, `ns_common_init()`, `ns_common_init_inum()`, and `NS_COMMON_INIT()` initialize common namespace fields.
- `__ns_common_free()` and `ns_common_free()` release namespace common state.
- `ns_owner()`, `is_current_namespace()`, and `may_see_all_namespaces()` support ownership and visibility checks.
- `ns_ref_read`, `ns_ref_inc`, `ns_ref_get`, `ns_ref_put`, and `ns_ref_put_and_lock` wrap the memory lifetime reference count.
- `ns_ref_active_read`, `ns_ref_active_get`, `ns_ref_active_put`, and `ns_get_unless_inactive()` manage active visibility.

## Control Flow
Initialization maps a concrete namespace to its common header, clone type, operations, and inode. Reference helpers special-case init namespaces so their memory and active counts remain permanently pinned at one. Non-init namespaces use `refcount_t` for memory lifetime and `atomic_t` for active state; dropping the final memory reference is only valid once active references are gone.

## Dependencies
The header depends on `linux/ns/ns_common_types.h`, `linux/refcount.h`, `linux/vfsdebug.h`, and namespace UAPI constants. It relies on `to_ns_common()` and namespace init mapping macros from the types header.

## Integration Points
Concrete namespace code calls these helpers during create, get, put, and teardown paths. `nsfs` and namespace-tree code rely on active references to determine whether namespace handles can be opened or listed.

## Risks
Mixing active references with memory references incorrectly can expose inactive namespaces or free live ones. Init namespace handling intentionally avoids refcount changes and warns if counts drift. `ns_get_unless_inactive()` requires the caller to handle a `NULL` result when a namespace is no longer visible.

## Test/Build Signals
Signals include no VFS warnings from init namespace count checks, correct behavior when namespace file descriptors outlive tasks, and successful namespace teardown under RCU/refcount debug builds. Tests should exercise inactive namespace lookup refusal and valid resurrection paths.
