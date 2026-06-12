# Research: sources/linux/tools/include/uapi/linux/mount.h

## Purpose

`mount.h` defines legacy and modern mount API flags, fsconfig commands, mount attribute structures, and stat/list mount query payloads.

## Important APIs and Data Structures

Important constants include `MS_*` mount flags, `OPEN_TREE_*`, `MOVE_MOUNT_*`, `FSOPEN_CLOEXEC`, `FSPICK_*`, `FSMOUNT_*`, `MOUNT_ATTR_*`, `STATMOUNT_*`, `LISTMOUNT_REVERSE`, and `STATMOUNT_BY_FD`. Important structures include `mount_attr`, `statmount`, and `mnt_id_req`. `enum fsconfig_command` defines commands such as set flag, set string, set binary, create, reconfigure, and create-excl.

## Control Flow

The modern mount flow opens or picks a filesystem context, applies fsconfig commands, creates a detached mount, moves it into place, and can later query mount information using `statmount`/`mnt_id_req`. Legacy flags still serve `mount(2)` and remount paths.

## Dependencies

The file includes `<linux/types.h>` and references `O_CLOEXEC` from headers included by consumers such as `fs.h`.

## Integration Points

It integrates VFS mount operations, open-tree/move-mount APIs, idmapped mounts, namespace-aware mount creation, and mount information enumeration.

## Risks

Some `MS_*` flags are internal or historical despite being visible. Versioned size constants require callers to set structure sizes correctly. String offsets in `statmount` refer into returned buffers and must be validated.

## Test and Build Signals

Signals include mount flag compile tests, fsopen/fsconfig/fsmount/move_mount workflows, idmapped mount attribute tests, and statmount/listmount queries across namespace and subtree cases.
