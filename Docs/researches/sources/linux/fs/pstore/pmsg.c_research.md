# Research: sources/linux/fs/pstore/pmsg.c

## Purpose
`pmsg.c` implements the userspace persistent message frontend. It creates `/dev/pmsg0` so user processes can write messages into the active pstore backend.

## Important APIs/Data Structures
The exposed lifecycle functions are `pstore_register_pmsg()` and `pstore_unregister_pmsg()`. File operations are `pmsg_fops`, with writes handled by `write_pmsg()`. State includes `pmsg_lock`, `pmsg_class`, and `pmsg_major`.

## Control Flow
Registration allocates a dynamic character-device major, creates a class named `pmsg`, installs a devnode mode helper that makes the node write-only for group/owner mode `0220`, and creates device `pmsg0`. A write builds a `PSTORE_TYPE_PMSG` record, validates the user buffer with `access_ok()`, serializes writes with `pmsg_lock`, and calls `psinfo->write_user()`. Unregistration destroys the device, class, and char device major.

## Dependencies
The file depends on the character-device API, device class creation, user-copy access checks, and pstore core globals from `internal.h`.

## Integration Points
`platform.c` calls `pstore_register_pmsg()` when the active backend advertises `PSTORE_FLAGS_PMSG`. Backend implementations such as `ram.c` and `zone.c` provide the actual `write_user()` behavior for pmsg records.

## Risks
The code assumes `psinfo` and `psinfo->write_user` are valid while registered. Registration error handling must unwind char device and class creation correctly. The write path checks the user pointer before locking, but the backend compatibility path still has to copy safely.

## Test/Build Signals
Build requires `CONFIG_PSTORE_PMSG`. Runtime signals include creation of `/dev/pmsg0`, write-only device node mode, serialized writes returning byte counts, and corresponding `pmsg-<backend>-<id>` files after recovery or remount.
