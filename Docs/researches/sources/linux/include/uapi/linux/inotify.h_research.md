# Research: sources/linux/include/uapi/linux/inotify.h

## Purpose
Defines the inotify event structure, watch masks, event masks, init flags, and ioctl for setting the next watch descriptor.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_LINUX_INOTIFY_H`, 28 object-like macros, 0 function-like macros, 1 named struct/union declarations, 0 enum declarations. Named structures/unions: `inotify_event`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `IN_CLOSE` (3), `IN_MOVED` (2), `IN_DELETE` (2), `IN_MOVE` (2), `IN_MASK` (2), `IN_ACCESS` (1), `IN_MODIFY` (1), `IN_ATTRIB` (1).

Representative constants and aliases:
- `IN_ACCESS` = `0x00000001`
- `IN_MODIFY` = `0x00000002`
- `IN_ATTRIB` = `0x00000004`
- `IN_CLOSE_WRITE` = `0x00000008`
- `IN_CLOSE_NOWRITE` = `0x00000010`
- `IN_MOVED_TO` = `0x00000080`
- `IN_IGNORED` = `0x00008000`
- `IN_MASK_ADD` = `0x20000000`
- `IN_ONESHOT` = `0x80000000`
- `IN_ALL_EVENTS` = `(IN_ACCESS | IN_MODIFY | IN_ATTRIB | IN_CLOSE_WRITE | \`
- `IN_CLOEXEC` = `O_CLOEXEC`
- `IN_NONBLOCK` = `O_NONBLOCK`
- `INOTIFY_IOC_SETNEXTWD` = `_IOW('I', 0, __s32)`
- `IN_OPEN` = `0x00000020`

## Control Flow
Applications create an inotify fd, add watches with masks, read variable-length inotify_event records, and optionally use INOTIFY_IOC_SETNEXTWD for deterministic descriptors.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/fcntl.h>`, `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
fsnotify/inotify kernel code, file-watching libraries, build tools, and event loops use this header.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Event name is variable length; mask bits mix requested events and returned flags; queue overflow and ignored-watch handling must be explicit.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
inotify selftests, filesystem event tests, event-loop library builds, and ioctl coverage are relevant. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
