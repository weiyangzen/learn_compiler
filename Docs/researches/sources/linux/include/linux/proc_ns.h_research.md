# Research: sources/linux/include/linux/proc_ns.h

## Purpose
Defines procfs namespace operations and namespace inode allocation helpers for `/proc/<pid>/ns` style namespace files.

## Important APIs/Data Structures
`struct proc_ns_operations` contains callbacks for `get`, `put`, `install`, `owner`, and `get_parent`. The header declares operation tables for network, UTS, IPC, PID, user, mount, cgroup, and time namespaces. It also defines initial namespace inode constants and `get_proc_ns()`.

## Control Flow
Namespace files use the operation table appropriate to their namespace type. With `CONFIG_PROC_FS`, `proc_alloc_inum()` and `proc_free_inum()` are external; otherwise allocation writes inode `1` and succeeds.

## Dependencies
Includes `linux/nsfs.h` and UAPI namespace definitions; references tasks, paths, inodes, pid namespaces, user namespaces, and nsset state.

## Integration Points
Procfs namespace entries, namespace installation, `setns`, namespace ownership checks, and nsfs file handling consume this contract.

## Risks
Incorrect `get`/`put` pairing leaks namespace references. Owner and parent callbacks are security-sensitive because they influence namespace permission and hierarchy checks.

## Test/Build Signals
Build with and without procfs, and runtime tests for `/proc/self/ns/*`, setns install paths, and namespace inode uniqueness are relevant.
