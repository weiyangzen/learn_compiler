# Research: sources/linux/drivers/nfc/nfcmrvl/i2c.c

## Purpose
Provides the I2C transport for Marvell NFC NCI controllers. It registers an I2C client driver, reads NCI packets from an interrupt thread, writes outbound NCI frames over I2C, and connects the transport to the common `nfcmrvl` NCI core.

## Important APIs/data structures
`struct nfcmrvl_i2c_drv_data` stores the `i2c_client`, parent device, private NCI core pointer, and transport flags. The `i2c_ops` implementation supplies `.nci_open`, `.nci_close`, `.nci_send`, and `.nci_update_config`. Probe/remove are `nfcmrvl_i2c_probe()` and `nfcmrvl_i2c_remove()`.

## Control flow
Probe checks I2C functionality, allocates driver data, obtains platform data or parses device tree for IRQ polarity and IRQ number, requests a threaded IRQ, registers the common NCI device as `NFCMRVL_PHY_I2C`, and enables firmware download support. The IRQ thread reads an NCI header, allocates an skb, reads payload bytes, and passes the completed frame to `nfcmrvl_nci_recv_frame()`. Send writes the skb with `i2c_master_send()`, retries once after `-EREMOTEIO`, checks full-length completion, and consumes or frees the skb.

## Dependencies
Uses Linux I2C, OF IRQ parsing, threaded interrupts, NCI skb allocation helpers, and common Marvell APIs from `nfcmrvl.h`.

## Integration points
The transport is selected by compatible string `marvell,nfc-i2c` or I2C ID `nfcmrvl_i2c`. `nfcmrvl_nci_register_dev()` supplies the NFC/NCI device and firmware downloader. RX paths feed both normal NCI operation and firmware download, depending on common core state.

## Risks
I2C read assumes a control-header-sized prefix even though data frames may share the same first three bytes layout. A persistent `-EREMOTEIO` marks `NFCMRVL_PHY_ERROR`, suppressing further IRQ handling. DT parsing requires a valid IRQ and silently chooses rising polarity unless `i2c-int-falling` is present.

## Test/build signals
Build requires I2C, IRQ, NFC NCI, and the Marvell core. Runtime signs include successful IRQ registration, `registered with nci successfully`, clean packet reads, and no `Invalid frame payload length` or `read failed` logs.
