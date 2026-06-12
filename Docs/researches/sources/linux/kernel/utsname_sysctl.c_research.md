# Research: sources/linux/kernel/utsname_sysctl.c

## Purpose

`utsname_sysctl.c` registers `/proc/sys/kernel` sysctl entries for UTS strings such as architecture, OS release, hostname, and domainname, with namespace-aware access to the current task's UTS namespace.

## Important APIs/Data Structures

- `uts_kern_table` defines `arch`, `ostype`, `osrelease`, `version`, `hostname`, and `domainname`.
- `proc_do_uts_string()` is the namespace-aware string handler when proc sysctl support is enabled.
- `get_uts()` remaps a table data pointer from `init_uts_ns` to the current namespace.
- `uts_proc_notify()` notifies poll waiters for hostname/domainname changes.
- `hostname_poll` and `domainname_poll` provide poll state.

## Control Flow

On sysctl read or write, `proc_do_uts_string()` copies the relevant namespace string into a temporary buffer under `uts_sem`, calls `proc_dostring()` without holding the lock, and on write mixes the new data into randomness, copies it back under the write lock, and notifies poll waiters. Initialization registers the table under `kernel`.

## Dependencies

The file depends on UTS namespace structures, proc sysctl infrastructure, randomness input, wait/poll support, and `uts_sem` locking.

## Integration Points

`utsname.c` provides the namespaces whose strings are accessed here. Userspace interacts through `/proc/sys/kernel/hostname` and related entries. Other kernel code can call `uts_proc_notify()` for enum-indexed notifications.

## Risks

The write path intentionally drops `uts_sem` while using `proc_dostring()`, so parallel partial writes at nonzero offsets can theoretically interleave incorrectly as noted in the source. Table order must stay synchronized with `enum uts_proc`. Read-only modes protect immutable fields, while hostname/domainname are writable.

## Test/Build Signals

Build with and without `CONFIG_PROC_SYSCTL`. Runtime checks include namespace-specific hostname/domainname reads and writes, poll notification on changes, read-only rejection for architecture/release fields, and concurrent partial write behavior.
