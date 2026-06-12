# Research: sources/linux/drivers/nfc/s3fwrn5/nci.h

## Purpose

This header defines Samsung S3FWRN5 proprietary NCI opcodes, command/response payloads, and the RF configuration helper interface.

## Important APIs/Data Structures

- `NCI_PROP_SET_RFREG`, `NCI_PROP_START_RFREG`, `NCI_PROP_STOP_RFREG`, and `NCI_PROP_FW_CFG` are proprietary command IDs.
- `struct nci_prop_set_rfreg_cmd` stores an RF-register section index and up to 252 bytes of data.
- `struct nci_prop_stop_rfreg_cmd` carries the final checksum.
- `struct nci_prop_fw_cfg_cmd` carries clock configuration fields.
- `s3fwrn5_nci_rf_configure` and `s3fwrn5_nci_prop_ops` are consumed by the shared core.

## Control Flow

The header has no runtime flow. It provides the constants and payload layouts used by `nci.c` to run the sequence: configure firmware clock, start RF register update, send indexed sections, and stop with checksum.

## Dependencies

It includes `s3fwrn5.h`, which brings in NCI and driver state definitions. It relies on kernel fixed-width integer types and NCI driver ops declarations available through the included headers.

## Integration Points

`core.c` installs `s3fwrn5_nci_prop_ops` in `struct nci_ops` and calls `s3fwrn5_nci_rf_configure`. `nci.c` implements the command sequence using these definitions.

## Risks

The structures encode wire format, so field ordering and widths must remain aligned with the controller firmware. `struct nci_prop_set_rfreg_cmd` fixes the maximum section data at 252 bytes, matching `S3FWRN5_RFREG_SECTION_SIZE` in `nci.c`; either side changing alone would break transfers.

## Test/Build Signals

Build signals include `nci.c` compiling with the declared opcodes and structure names. Runtime test signals are successful proprietary NCI responses for all four opcodes during RF-register update.
