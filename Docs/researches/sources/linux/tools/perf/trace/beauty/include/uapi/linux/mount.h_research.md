# Research: sources/linux/tools/perf/trace/beauty/include/uapi/linux/mount.h

## Purpose

`mount.h` defines userspace ABI flags and structures for legacy `mount(2)` plus newer file-descriptor-based mount APIs such as `open_tree()`, `move_mount()`, `fsopen()`, `fsconfig()`, `fsmount()`, `fspick()`, `mount_setattr()`, `statmount()`, and `listmount()`.

## Important APIs and Data Structures

- `MS_*` constants cover filesystem-independent mount flags, propagation flags, remount-mask flags, and internal superblock flags exposed by historical ABI values.
- New mount API flags include `OPEN_TREE_*`, `MOVE_MOUNT_*`, `FSOPEN_CLOEXEC`, `FSPICK_*`, and `FSMOUNT_*`.
- `enum fsconfig_command` defines fs configuration operations: set flag/string/binary/path/fd and create/reconfigure commands.
- `MOUNT_ATTR_*` flags and `struct mount_attr` carry attribute set/clear masks, propagation changes, and idmapped mount user namespace fds.
- `struct statmount` is the extensible mount-info result format with fixed fields plus string offsets into `str[]`.
- `struct mnt_id_req` selects a mount or namespace for `statmount()` / `listmount()`.
- `STATMOUNT_*`, `LSMT_ROOT`, `LISTMOUNT_REVERSE`, and `STATMOUNT_BY_FD` define query masks and traversal behavior.

## Control Flow

Callers build mount state through a sequence of syscalls: open or pick a filesystem/mount object, configure it, materialize it, move it into a namespace, and optionally mutate attributes. Query paths pass `mnt_id_req` plus a mask; the kernel fills `statmount`, writes selected fields, places variable strings after the fixed structure, and reports supported fields through masks.

## Dependencies

The header includes `<linux/types.h>` for UAPI integer types. It also references `O_CLOEXEC`, which is expected to come from the broader fcntl/open flag environment when compiled with the complete UAPI include set.

## Integration Points

Perf trace can use this file to decode mount syscall flags, mount attribute bitsets, and statmount/listmount masks. The structures integrate with VFS mount namespaces, idmapped mounts, filesystem configuration, and proc-style mount inspection replacements.

## Risks

Legacy `MS_*` values include deprecated aliases and internal flags, so tools must distinguish user-requested mount flags from kernel-only state. `statmount` string fields are offsets into a variable tail and require size/overflow handling. Versioned structure sizes (`MOUNT_ATTR_SIZE_VER0`, `MNT_ID_REQ_SIZE_VER*`) are ABI contracts; growing the structs requires preserving older callers.

## Test and Build Signals

Build signals include clean preprocessing in perf trace beauty and no missing `O_CLOEXEC` definition in consuming contexts. Runtime signals include correct decoding of mount propagation, idmap, and statmount masks; query tests should cover too-small buffers returning overflow behavior and older structure sizes remaining accepted.
