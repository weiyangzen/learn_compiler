# Research: sources/linux/drivers/nfc/s3fwrn5/nci.c

## Purpose

This file implements S3FWRN5 proprietary NCI command handling, primarily RF-register configuration after firmware update.

## Important APIs/Data Structures

- `s3fwrn5_nci_prop_ops` registers response handlers for proprietary opcodes `NCI_PROP_SET_RFREG`, `NCI_PROP_START_RFREG`, `NCI_PROP_STOP_RFREG`, and `NCI_PROP_FW_CFG`.
- `s3fwrn5_nci_prop_rsp` completes NCI requests using the status byte in a proprietary response.
- `s3fwrn5_nci_rf_configure` loads an RF register firmware blob and sends the configuration sequence.
- `struct nci_prop_fw_cfg_cmd`, `struct nci_prop_set_rfreg_cmd`, and `struct nci_prop_stop_rfreg_cmd` are the command payload contracts declared in `nci.h`.

## Control Flow

RF configuration requests a firmware blob, computes a 16-bit checksum by summing 32-bit words, sends default clock configuration through `NCI_PROP_FW_CFG`, starts RF-register mode, sends the blob in 252-byte indexed sections using `NCI_PROP_SET_RFREG`, and finishes with `NCI_PROP_STOP_RFREG` carrying the checksum. Each `nci_prop_cmd` waits for the matching proprietary response via the registered response table.

## Dependencies

The file depends on the firmware loader, NCI core proprietary command support, S3FWRN5 state from `s3fwrn5.h`, and the local NCI protocol definitions in `nci.h`.

## Integration Points

`core.c` calls `s3fwrn5_nci_rf_configure` after firmware download while the chip is in NCI mode and wake is asserted. The `s3fwrn5_nci_prop_ops` array is installed into `s3fwrn5_nci_ops` so the NCI core can complete proprietary command requests.

## Risks

Checksum calculation assumes the RF-register blob size is aligned for 32-bit word access. The section sender copies up to 252 bytes into a fixed-size buffer and sends `len + 1`, so off-by-one changes would corrupt the index/data layout. Firmware-request failure skips RF configuration, which may leave updated firmware with stale RF parameters.

## Test/Build Signals

Build signals include successful registration of four proprietary ops and linkage with `core.c`. Runtime signals include firmware blob `sec_s3fwrn5_rfreg.bin` loading, "rfreg configuration update: success", and no NCI proprietary command errors during start, set-section, or stop.
