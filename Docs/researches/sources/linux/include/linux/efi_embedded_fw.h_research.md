# Research: sources/linux/include/linux/efi_embedded_fw.h

## Purpose
Declares the interface used by the EFI embedded firmware scanner to identify firmware blobs embedded in platform firmware and expose them to normal firmware-loading paths.

## Important APIs/Data Structures
`EFI_EMBEDDED_FW_PREFIX_LEN` fixes the prefix match length at eight bytes. `struct efi_embedded_fw` stores discovered firmware blobs on an internal list with name, data pointer, and length. `struct efi_embedded_fw_desc` describes a firmware signature using a registration name, prefix, expected byte length, and SHA-256 digest. `efi_get_embedded_fw()` retrieves a blob by name.

## Control Flow
Platform matching code uses DMI data such as `touchscreen_dmi_table` to select descriptors, scans firmware memory for matching prefixes and hashes, records matches as `efi_embedded_fw`, and later serves consumers through `efi_get_embedded_fw()`.

## Dependencies
Includes `linux/list.h` and `linux/mod_devicetable.h`; the implementation also depends on EFI embedded firmware support and DMI matching.

## Integration Points
Used by `efi_check_for_embedded_firmwares()` declared in `efi.h` and by firmware loader tests. Consumers request firmware by the registered name instead of parsing EFI memory themselves.

## Risks
Prefix-only matches are insufficient without length and SHA-256 validation. The header notes `struct efi_embedded_fw` is private except for firmware tests, so external users should not grow dependencies on its layout.

## Test/Build Signals
Signals include builds with `CONFIG_EFI_EMBEDDED_FIRMWARE`, DMI-table coverage for known devices, successful `efi_get_embedded_fw()` retrieval, and test-firmware cases that verify missing, matched, and hash-mismatch blobs.
