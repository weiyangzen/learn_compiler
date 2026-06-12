# Research: sources/linux/arch/powerpc/platforms/powernv/opal-flash.c

## Purpose
This file exposes a sysfs-driven firmware update workflow for OPAL-managed flash images. It lets userspace upload a candidate image, validate it, commit or reject temporary firmware sides, and request flashing on the next reboot/shutdown path.

## Important APIs/Data Structures
- Persistent state structs:
  - `struct image_data_t`
  - `struct image_header_t`
  - `struct validate_flash_t`
  - `struct manage_flash_t`
  - `struct update_flash_t`
- Upload and image lifecycle helpers:
  - `alloc_image_buf()`
  - `free_image_buf()`
  - `image_data_write()`
- OPAL-facing actions:
  - `opal_flash_validate()`
  - `opal_flash_manage()`
  - `opal_flash_update()`
  - `opal_flash_update_print_message()`
- Sysfs attributes:
  - binary `image`
  - text `validate_flash`
  - text `manage_flash`
  - text `update_flash`

## Control Flow
- `opal_flash_update_init()` checks firmware support, allocates a 4 KiB validation buffer, creates the sysfs control group and binary image file, and initializes default state.
- Upload flow:
  - `image_data_write()` starts a new image when `pos == 0`, freeing any old image and canceling a pending flash request if necessary.
  - `alloc_image_buf()` parses the on-disk header, extracts the big-endian image size, validates length limits, `vzalloc()`s a pinned buffer, and marks pages reserved.
  - Subsequent writes fill the image buffer; when the full image size has been written, state transitions to `IMAGE_READY`.
- Validation flow:
  - Writing `1` to `validate_flash` copies the first 4 KiB into the validation buffer and calls `opal_validate_flash()`.
  - Reading `validate_flash` returns either an error/status code or the result token plus firmware-provided version detail payload, then resets the one-shot status.
- Manage flow:
  - Writing `0` or `1` to `manage_flash` rejects or commits the temporary side through `opal_manage_flash()`.
  - Reading `manage_flash` returns the last status and resets it.
- Update flow:
  - Writing `1` to `update_flash` converts the uploaded image into an OPAL scatter-gather list and calls `opal_update_flash()`.
  - Writing `0` cancels a pending update request.
  - `opal_flash_update_print_message()` is meant to run just before reboot to warn operators about the long flash operation.

## Dependencies
- OPAL flash APIs (`opal_validate_flash`, `opal_manage_flash`, `opal_update_flash`) and OPAL scatter-gather helpers.
- Sysfs/bin-attribute infrastructure, vmalloc/page pinning helpers, reboot path logging, and mutex protection.
- The candidate image format's header fields, especially the big-endian size.

## Integration Points
- Publishes firmware-update controls under `/sys/firmware/opal`.
- Interacts with reboot/shutdown code through `opal_flash_update_print_message()`.
- Depends on `opal_kobj` existing before it can create its sysfs interface.

## Risks
- The file pins uploaded image pages with `SetPageReserved`, so cleanup correctness is important to avoid leaking special page state.
- Validation only sends the first 4 KiB to firmware, matching the protocol but not proving the entire image content.
- Update state is user-driven through sysfs, so partial uploads, cancellation, and repeated writes must be handled carefully.
- The workflow assumes image size from the header is trustworthy enough to size allocations before full content is available.

## Test/Build Signals
- Built unconditionally in the PowerNV platform, but activated only when `OPAL_FLASH_VALIDATE` exists at runtime.
- Initialization success is visible via the `image`, `validate_flash`, `manage_flash`, and `update_flash` sysfs entries.
- Runtime signals include successful validation result codes, accepted update requests, and the pre-reboot flashing warning messages.
