# Research: sources/linux/include/linux/cgroup_namespace.h

## Purpose
Defines cgroup namespace state and helpers for copying, referencing, freeing, and formatting cgroup paths relative to a namespace.

## Important APIs/Data Structures
- `struct cgroup_namespace` embeds `ns_common`, a user namespace pointer, a root cset pointer, and a root cgroup pointer.
- `init_cgroup_ns` is the initial namespace instance.
- `to_cg_ns()` converts from `ns_common` to cgroup namespace.
- Enabled APIs include `copy_cgroup_ns()`, `free_cgroup_ns()`, `get_cgroup_ns()`, `put_cgroup_ns()`, and `cgroup_path_ns()`.
- Disabled stubs return the old namespace or no-op.

## Control Flow
Namespace copy during clone either reuses or creates a cgroup namespace, pins it through `get_cgroup_ns()`, formats paths relative to namespace roots, and releases through `put_cgroup_ns()`/`free_cgroup_ns()`.

## Dependencies
Includes `linux/ns_common.h` and forward-depends on cgroup/user namespace structures through declarations.

## Integration Points
Used by clone/unshare namespace code, proc/cgroup path reporting, and cgroup APIs that need namespace-relative visibility.

## Risks
Reference handling is critical because namespace roots point into cgroup/css_set state. Disabled builds must still satisfy callers. Path formatting must respect namespace delegation boundaries and buffer length.

## Test/Build Signals
Build signals include namespace config mismatches. Runtime tests should cover clone with and without cgroup namespace flags, path rendering inside nested namespaces, refcount put/free, and disabled-config stubs.
