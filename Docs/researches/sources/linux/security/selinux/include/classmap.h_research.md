# Research: sources/linux/security/selinux/include/classmap.h

## Purpose
`classmap.h` defines the kernel-to-policy SELinux security class mapping table. It lists every class name and permission name that the kernel exposes to SELinux policy.

## Important APIs/Data Structures
The main data structure is `const struct security_class_mapping secclass_map[]`. Shared permission macros include `COMMON_FILE_SOCK_PERMS`, `COMMON_FILE_PERMS`, `COMMON_SOCK_PERMS`, `COMMON_IPC_PERMS`, `COMMON_CAP_PERMS`, and `COMMON_CAP2_PERMS`. The table covers security, process, filesystem, file, sockets, netlink variants, IPC, key, capability, binder, SCTP, Infiniband, BPF, perf, anon inode, io_uring, user namespace, memfd, and more.

## Control Flow
There is no runtime logic beyond table iteration. SELinux policy/class setup code reads the table in order until `{ NULL, {} }`, assigning class and permission numbers that must match generated constants and policy expectations.

## Dependencies
The table depends on `struct security_class_mapping` from `avc_ss.h`. Under `__KERNEL__`, it includes `<linux/capability.h>` and `<linux/socket.h>` to enforce compile-time checks against new Linux capabilities or address families.

## Integration Points
The table is central to policy load and permission decoding. Hook implementations in `hooks.c` use generated class and permission constants that must correspond to names and order here. `policycap.h` gates some classes or semantics, such as memfd-specific class behavior.

## Risks
Adding a Linux capability or protocol family without updating this table intentionally triggers a compile error. Reordering names or inserting permissions in the wrong location can change ABI-visible policy numbering. Socket class naming has a documented convention that must be preserved for lookup logic.

## Test/Build Signals
Compile-time errors for `CAP_LAST_CAP > CAP_CHECKPOINT_RESTORE` or `PF_MAX > 46` are explicit update signals. Policy load, SELinux userspace tools, AVC denials with correct class/permission names, and generated header consistency are runtime/build validation signals.
