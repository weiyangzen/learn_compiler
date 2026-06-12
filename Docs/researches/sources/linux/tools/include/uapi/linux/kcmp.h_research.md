# Research: sources/linux/tools/include/uapi/linux/kcmp.h

## Purpose

`kcmp.h` defines the userspace comparison types for the `kcmp` syscall, which compares selected kernel resources between two processes.

## Important APIs and Data Structures

`enum kcmp_type` identifies comparable resource classes: files, VM, filesystem context, signal handlers, IO context, SysV sem undo state, epoll target file, file-private data, and system V memory. `struct kcmp_epoll_slot` carries `efd`, `tfd`, and `toff` to identify an epoll interest slot.

## Control Flow

Userspace selects a `kcmp_type` and supplies type-specific indexes to the syscall. For epoll target comparison, the extra slot structure identifies the epoll fd and target fd/offset tuple.

## Dependencies

The header includes `<linux/types.h>` for `__u32` and `__u64`.

## Integration Points

It integrates process inspection/checkpoint tooling with kernel object identity comparisons, especially for determining shared resources across tasks.

## Risks

The meaning of indexes depends on `kcmp_type`; using the wrong argument shape yields invalid comparisons. Results expose equality/ordering of kernel resources, so callers need permission and error handling around process access.

## Test and Build Signals

Signals include compiling `kcmp` syscall users, comparing known shared and unshared resources after fork/dup/clone, and epoll slot comparison tests with valid and invalid descriptors.
