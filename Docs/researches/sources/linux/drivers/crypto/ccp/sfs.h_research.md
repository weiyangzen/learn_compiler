# Research: sources/linux/drivers/crypto/ccp/sfs.h

## Purpose
Defines the Seamless Firmware Servicing internal state and its extended-mailbox command-buffer layout.

## Important APIs/Data Structures
- `struct sfs_misc_dev` wraps the reference-counted miscdevice for `/dev/sfs`.
- `struct sfs_command` models the firmware-facing extended request buffer: fixed header, one-page inline status/aux buffer, and a flexible-array payload area for the SFS package.
- `struct sfs_device` stores `dev`, `psp`, the backing HV_FIXED page, the typed command buffer pointer, and miscdevice linkage.
- Declares `sfs_dev_init()` and `sfs_dev_destroy()`.

## Control Flow
- The flexible-array definition in `struct sfs_command` explains why `sfs.c` allocates a large contiguous buffer and treats the first page as header/status space followed by package payload.

## Dependencies
- Includes SFS UAPI, PSP SEV/platform headers, and `set_memory` support.
- Depends on PSP extended mailbox header definitions from `psp-dev.h`.

## Integration Points
- Consumed by `sfs.c` and coordinated by `psp-dev.c`.
- The `psp_device.sfs_data` pointer is expected to reference this structure.

## Risks
- The structure layout is firmware-contract-sensitive, especially the assumption that the first page can be split between header and status/extended-status data before the flexible payload.
- The header exposes direct access to memory-attribute sensitive state (`page`, `command_buf`), so misuse outside `sfs.c` would be dangerous.

## Test/Build Signals
- The flexible-array plus page-level types are build signals that the implementation depends on contiguous physical allocation and page-size assumptions.
- Interface drift in PSP extended header size or SFS UAPI structs would break the build or runtime layout quickly.
