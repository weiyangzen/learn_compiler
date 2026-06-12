# Research: sources/linux/drivers/firmware/efi/capsule-loader.c

## Purpose
This file implements `/dev/efi_capsule_loader`, a miscdevice that accepts a firmware capsule image from userspace, stores it page-by-page, validates its header, and submits it to EFI capsule update support.

## Important APIs/Data Structures
The central state is `struct capsule_info`, with header metadata, total byte counts, allocated data pages, physical addresses, reset type, and optional capsule mapping. Publicly visible entry points are file operations `efi_capsule_open()`, `efi_capsule_write()`, and `efi_capsule_release()`. `efi_capsule_setup_info()` is weak so platform quirks can override header handling.

## Control Flow
Open allocates a fresh `capsule_info`. Writes allocate pages as needed, copy sequential user data, parse the header once enough bytes arrive, call `efi_capsule_supported()`, resize page/physical arrays, and submit via `efi_capsule_update()` when the declared image size has arrived. Release frees incomplete uploads but intentionally leaves successfully submitted capsule pages alive for firmware consumption across reset.

## Dependencies
The loader depends on EFI runtime services, capsule core APIs, highmem page mapping, miscdevice infrastructure, user-copy helpers, vmalloc/vmap, and optional platform-specific weak overrides.

## Integration Points
Userspace firmware update tools write capsule binaries to `/dev/efi_capsule_loader`. The file integrates with `capsule.c` for firmware capability checks and update submission. Kconfig exposes this as `CONFIG_EFI_CAPSULE_LOADER`.

## Risks
The write path assumes sequential writes from the start of the image. Errors set `NO_FURTHER_WRITE_ACTION`, causing later writes to return `-EIO` until close. Successfully submitted pages cannot be freed before reboot. Header size, image size, and page-array resizing must remain consistent.

## Test/Build Signals
Build requires `CONFIG_EFI_CAPSULE_LOADER`. Runtime signals include miscdevice registration, successful write/close behavior, `Successfully uploaded capsule file` logs, correct reset-type reporting, and error paths for unsupported capsules, oversized uploads, and incomplete writes.
