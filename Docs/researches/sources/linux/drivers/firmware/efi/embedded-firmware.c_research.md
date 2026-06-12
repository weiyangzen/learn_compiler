# Research: sources/linux/drivers/firmware/efi/embedded-firmware.c

## Purpose
This file scans EFI boot-services code regions for known embedded peripheral firmware blobs on DMI-matched systems, copies matching blobs into kernel memory, and serves them to drivers by name.

## Important APIs/Data Structures
Important global state includes `efi_embedded_fw_list` and `efi_embedded_fw_checked`, both exported for firmware tests. `embedded_fw_table[]` contains DMI tables that point to `struct efi_embedded_fw_desc` descriptors. Public API `efi_get_embedded_fw()` returns blob data and size by name.

## Control Flow
`efi_check_for_embedded_firmwares()` iterates configured DMI tables, finds the first matching system entry, gets its firmware descriptor, then scans each `EFI_BOOT_SERVICES_CODE` memory descriptor. `efi_check_md_for_embedded_firmware()` maps the region, searches 8-byte-aligned offsets for the descriptor prefix, verifies the full SHA-256, copies the blob, and appends it to the list. Lookup later requires that scanning has completed.

## Dependencies
Dependencies include DMI matching, EFI memory descriptors, memremap, SHA-256, list management, and optional touchscreen DMI descriptors.

## Integration Points
Peripheral drivers can call `efi_get_embedded_fw()` when firmware files are unavailable from normal firmware loading. Test firmware code imports the exported list/check flag under the `TEST_FIRMWARE` namespace.

## Risks
The scanner assumes embedded firmware appears only in `EFI_BOOT_SERVICES_CODE` and at 8-byte alignment. Full-region mapping can fail. DMI descriptors may contain driver-specific data after an empty firmware descriptor, so empty names are skipped.

## Test/Build Signals
Build follows `CONFIG_EFI_EMBEDDED_FIRMWARE` object selection. Runtime signals are `Found EFI embedded fw 'name'` logs, `efi_embedded_fw_checked` becoming true, successful driver lookups, and no false positives due to SHA-256 verification.
