# Research: sources/linux/drivers/scsi/isci/probe_roms.c

## Purpose

`probe_roms.c` locates and copies ISCI OEM parameter data from three possible firmware sources: PCI option ROM, Linux firmware file, and EFI variable. The result is an allocated `struct isci_orom` that higher initialization code can validate and apply.

## Important APIs/Data Structures

- Public functions are `isci_request_oprom`, `isci_request_firmware`, and `isci_get_efi_var`.
- `isci_efivar_name` encodes the EFI variable name `RstScuO` as UTF-16 characters.
- The file consumes `struct isci_oem_hdr`, `struct isci_orom`, signature constants, version-independent table sizes, and `ISCI_FW_NAME` from `probe_roms.h`.
- Checksum handling is byte-sum based: valid OEM data has a total sum of zero over the OEM header plus copied table data.

## Control Flow

- `isci_request_oprom` maps the PCI BIOS ROM, allocates an `isci_orom`, scans in `$OEM` signature increments, copies the OEM header and payload, verifies checksum, verifies the inner `ISCUOEMB` signature, reports success, unmaps the ROM, and returns the table. If scanning completes without a valid table, it logs a parse error and returns `NULL`.
- `isci_request_firmware` requests `isci/isci_firmware.bin`, rejects undersized data or bad inner signature, allocates a managed copy, copies the firmware bytes, applies an AFE transmit amplitude override for older silicon revisions, releases the firmware, and returns the copied table or `NULL`.
- `get_efi` hides the `CONFIG_EFI` build condition.
- `isci_get_efi_var` allocates a 1024-byte EFI buffer, points `rom` past the OEM header, reads the EFI variable when EFI is available, validates the OEM header signature, checksum, and inner table signature, and returns the table pointer inside the managed buffer.

## Dependencies

- Includes Linux firmware, EFI, PCI BIOS ROM, and device-managed allocation APIs.
- Includes `probe_roms.h` for all firmware table structures and constants.
- Uses driver helpers such as silicon revision tests, but this file's local responsibility is limited to retrieving and lightly checking raw parameter blobs.
- Uses `dev_warn`, `dev_err`, and `dev_info` for source-specific diagnostics.

## Integration Points

- `probe_roms.h` defines the binary layout that all three retrieval paths parse.
- The returned `struct isci_orom` feeds later OEM parameter validation and controller-specific selection; this file does not itself validate every field in `struct sci_oem_params`.
- `port_config.c` indirectly depends on the selected OEM parameters because `mode_type` and port phy masks choose APC or MPC behavior.

## Risks

- `isci_request_oprom` computes `copy_len` from `oem_hdr.len - sizeof(oem_hdr)`; malformed short lengths could underflow before `min`, so source trust and surrounding validation matter.
- Firmware copy allocation uses `fw->size`; callers must ensure the table is at least the expected layout before indexing controller entries.
- EFI retrieval uses a fixed 1024-byte buffer and assumes the OEM header plus `struct isci_orom` fit in that space.
- The checksum loop in the option ROM path sums `sizeof(*rom)` even if fewer bytes were copied, relying on zeroed allocation for missing bytes.
- The firmware path checks the inner signature but does not do the same OEM header checksum used by OROM/EFI sources.

## Test/Build Signals

- Build signals include successful compilation both with and without `CONFIG_EFI`, because `get_efi` changes behavior by configuration.
- Runtime source-selection signals are log messages for OROM discovery, OROM parse failure, missing firmware, missing EFI variable, invalid signatures, and checksum failures.
- Validation should include good and bad signatures, checksum failures, undersized firmware, EFI disabled, EFI missing variable, and older-silicon AFE override paths.
- No standalone tests are defined; meaningful coverage requires controlled firmware blobs or mocked platform firmware access.
