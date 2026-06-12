# Research: sources/linux/drivers/nfc/nxp-nci/core.c

## Purpose
Provides the generic NXP NCI NFC driver core independent of bus transport. It allocates/registers the NCI device, manages controller mode transitions, sends NCI frames through transport callbacks, wires firmware download, and handles selected proprietary RF notifications.

## Important APIs/data structures
Public APIs are `nxp_nci_probe()` and `nxp_nci_remove()`. `nxp_nci_ops` implements NCI `.open`, `.close`, `.send`, `.fw_download`, and proprietary `.core_ops`. `struct nxp_nci_info` stores the NCI device, PHY callbacks, max payload, mode, lock, and firmware worker state.

## Control flow
Probe allocates `nxp_nci_info`, initializes firmware work/completion and lock, optionally sets the physical layer to cold mode, allocates an NCI device with NXP protocol masks and four bytes headroom, registers it, and returns the `nci_dev`. Open requires cold mode, asks the PHY to enter NCI mode, and marks mode NCI. Close asks the PHY to enter cold mode. Send rejects missing write callback or wrong mode, delegates to PHY write, and consumes the skb on success. Remove completes any in-progress firmware operation, cancels firmware work, forces cold mode, unregisters, and frees the NCI device.

## Dependencies
Depends on the NFC NCI core, PHY callbacks from a transport, work/completion support initialized for `firmware.c`, and mutex locking for mode transitions.

## Integration points
Called by `nxp-nci/i2c.c` with I2C PHY operations and maximum payload. Firmware download is implemented in `firmware.c`. Proprietary RF notifications log PLL lock and TX LDO faults through registered NCI driver ops.

## Risks
`nxp_nci_open()` sets `info->mode = NXP_NCI_MODE_NCI` even if `set_mode()` returns an error, because assignment happens unconditionally after callback execution inside the non-cold path. Mode checks in send are not protected by `info_lock`, so concurrent close/remove paths rely on higher-level NFC serialization.

## Test/build signals
Build requires `firmware.c` for `nxp_nci_fw_download` and `nxp_nci_fw_work`. Runtime signals include successful `nci_register_device()`, mode GPIO transitions through PHY callbacks, NCI traffic only in NCI mode, and logs for proprietary RF errors when hardware reports them.
