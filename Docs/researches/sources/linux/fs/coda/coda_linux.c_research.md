# Research: sources/linux/fs/coda/coda_linux.c

## Purpose
This file contains Linux/Coda translation helpers for fids, control-name recognition, open flags, inode type conversion, and attribute conversion between Coda protocol attributes and Linux VFS attributes.

## Important APIs/Data Structures
- `coda_f2s()` formats a `CodaFid` for logging.
- `coda_iscontrol()` recognizes the special `.CONTROL` name.
- `coda_flags_to_cflags()` converts Linux open flags to Coda open flags.
- `coda_inode_type()` converts Coda vnode type to Linux `S_IF*` mode bits.
- `coda_vattr_to_iattr()` applies `struct coda_vattr` fields to a Linux inode.
- `coda_iattr_to_vattr()` converts Linux `struct iattr` changes to Coda attribute format with unset fields initialized to `-1`.

## Control Flow
Open-flag conversion inspects `O_ACCMODE` and creation/truncation/exclusive flags to produce the Coda protocol mask. Coda-to-Linux attribute conversion sets file type, mode, uid, gid, nlink, size, block count, and timestamps when the Coda field is not the sentinel `-1`. Linux-to-Coda conversion first initializes every field as unset, then copies only fields marked valid in `ia_valid`.

## Dependencies
The file depends on Coda protocol definitions from `<linux/coda.h>`, Venus interfaces from `coda_psdev.h`, Coda declarations from `coda_linux.h`, Linux inode/time/credential conversion helpers, and the initial user namespace for uid/gid mapping.

## Integration Points
`cnode.c` uses `coda_vattr_to_iattr()` and `coda_inode_type()` while instantiating inodes. `file.c` uses `coda_flags_to_cflags()` for Venus open/close. Directory and setattr paths use `.CONTROL` recognition and attribute conversion. Logging paths use fid formatting.

## Risks
`coda_f2s()` returns a static buffer, so concurrent or nested callers can overwrite the string. Attribute sentinel handling must stay compatible with Venus expectations. UID/GID conversion uses `init_user_ns`, which is simple but not idmap-aware. `coda_inode_type()` returns zero for unsupported vnode types, so callers must handle unknown type carefully.

## Test/Build Signals
Tests should cover all open-flag combinations, `.CONTROL` name matching by length, Coda type conversion, partial attribute updates, uid/gid conversion, timestamp round-trips, size-to-block conversion, and logging behavior where static buffers may be reused.
