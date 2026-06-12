# Research: sources/linux/arch/powerpc/kernel/rtas_flash.c

## Purpose
This module implements the legacy procfs interface for staging RTAS firmware flash images, validating or managing temporary images, and triggering the actual firmware update during reboot.

## Important APIs/Data Structures
- `struct flash_block` and `struct flash_block_list`: in-kernel representation of the staged firmware image as 4 KB-aligned chunks.
- Per-operation state objects such as `rtas_update_flash_data`, `rtas_manage_flash_data`, and `rtas_validate_flash_data`.
- Proc handlers for `firmware_flash`, `firmware_update`, `manage_flash`, and `validate_flash`.
- `rtas_flash_term_hook`: exported by `rtas.c` and set here so reboot/poweroff paths can invoke `rtas_flash_firmware()`.

## Control Flow
- Writes to the firmware update proc files append user data into a linked list of slab-backed 4 KB blocks.
- On `rtas_flash_release()`, the staged list is validated by `flash_list_valid()`. If it passes, the list becomes the global `rtas_firmware_flash_list`; otherwise it is freed.
- `validate_flash_write()` collects at most the first 4 KB of a candidate image, and `validate_flash_release()` calls RTAS validation when enough data was supplied.
- `manage_flash_write()` parses a simple `"0"` or `"1"` command and translates it into `ibm,manage-flash-image` operations.
- During reboot, `rtas_flash_firmware()` cancels RTAS event scanning, rewrites the staged block list into the exact physical/big-endian layout firmware expects, and invokes `ibm,update-flash-64-and-reboot`.

## Dependencies
- RTAS token lookup and call helpers from `rtas.c`.
- Shared RTAS work/data buffer state (`rtas_data_buf` and its lock) for validation and reboot-time staging.
- Procfs, slab caches, reboot notifiers, and user copy helpers.
- `rtasd.c` through `rtas_cancel_event_scan()`.

## Integration Points
- User space interacts through `/proc/powerpc/rtas/*`.
- Reboot, halt, and power-off paths in `rtas.c` consult `rtas_flash_term_hook`, so a staged image affects system restart behavior.
- Firmware authorization and service availability are inferred from RTAS token presence.

## Risks
- The format translation for the final block list is destructive and intentionally hard to roll back.
- Firmware updates are only safe on actual reboot; other reboot types log and skip flashing.
- The code depends on sub-4 GB physical addresses and 4 KB alignment, with explicit failure if those assumptions break.
- Procfs commands are minimal and error-prone; partial writes or invalid status transitions can leave stale state until release/cleanup.

## Test/Build Signals
- Registered with `module_init(rtas_flash_init)` and `module_exit(rtas_flash_cleanup)`.
- Initialization is conditional on `RTAS_FN_IBM_UPDATE_FLASH_64_AND_REBOOT` being implemented.
- Successful build requires the PowerPC RTAS interfaces and procfs support; there are no dedicated tests in this file.
