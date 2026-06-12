# Research: sources/linux/include/linux/nsfs.h

## Purpose
`nsfs.h` exposes helpers for representing namespaces as nsfs paths and names. It connects task namespace state, namespace operations, and VFS path construction for `/proc/<pid>/ns/*` and namespace file-handle users.

## Important APIs/Data Structures
- `ns_get_path()` resolves a namespace path for a task and namespace operation table.
- `ns_get_path_cb()` resolves a namespace path via a callback returning `struct ns_common *`.
- `ns_match()` compares a namespace against device and inode numbers.
- `ns_get_name()` formats a namespace name for a task and namespace type.
- `nsfs_init()` initializes the namespace filesystem.
- `current_in_namespace()` uses `_Generic` dispatch to compare a concrete namespace pointer against the current task's namespace.
- `nsproxy_ns_active_get()` and `nsproxy_ns_active_put()` manage active references held through an `nsproxy`.

## Control Flow
Path helpers obtain a namespace object from a task or callback, then use nsfs internals to construct a path. `current_in_namespace()` expands at compile time to the correct current namespace accessor, including `task_active_pid_ns()` and `current_user_ns()` for the special cases.

## Dependencies
The header depends on `linux/ns_common.h`, credentials, PID namespace access, and nsfs UAPI constants. It forward-declares `struct path`, `struct task_struct`, and `struct proc_ns_operations`.

## Integration Points
Procfs namespace symlinks, namespace file descriptors, bind mounts of namespace files, and namespace comparison ioctls use this interface. The active-reference helpers integrate with `nsproxy` lifetime management when tasks enter or leave namespace sets.

## Risks
Callers must not assume a namespace remains active without taking the right reference. `current_in_namespace()` evaluates concrete pointer types through `_Generic`, so unsupported namespace types fail at compile time. PID and user namespaces are not stored in exactly the same `nsproxy` slots as some other namespaces, which is why the macro has special mappings.

## Test/Build Signals
Tests should cover `/proc/<pid>/ns` path creation, namespace inode matching, setns/open behavior after task exit, and active-reference accounting across fork, clone, and unshare. Build signals include successful compilation for all configured namespace types.
