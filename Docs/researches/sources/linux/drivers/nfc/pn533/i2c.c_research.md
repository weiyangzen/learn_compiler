# Research: sources/linux/drivers/nfc/pn533/i2c.c

## Purpose
Implements the I2C transport for PN532/PN533-compatible NFC controllers. It sends standard PN533 frames over I2C, reads READY-prefixed frames from IRQ context, aborts commands by sending ACK, and registers the PN533 common NFC core.

## Important APIs/data structures
`struct pn533_i2c_phy` stores the I2C client, common `pn533` pointer, aborted flag, and hard-fault status. `i2c_phy_ops` supplies `.send_frame`, `.send_ack`, and `.abort_cmd`. Probe/remove are `pn533_i2c_probe()` and `pn533_i2c_remove()`.

## Control flow
Probe validates I2C support, allocates PHY data, initializes common PN533 state as `PN533_DEVICE_PN532` with ACK/response protocol, allocates an NFC device without Type B protocols, requests a falling shared threaded IRQ, finalizes chip setup, and registers NFC. Send writes the frame and retries once after `-EREMOTEIO`. IRQ reads a fixed maximum frame including one READY byte, verifies READY, strips it, trims to the frame size from common frame ops, and calls `pn533_recv_frame()` unless an abort is in progress. Abort marks the command aborted, sends ACK, and notifies common code with `-ENOENT`.

## Dependencies
Uses Linux I2C, threaded IRQs, NFC core, skbs, and PN533 common exported APIs.

## Integration points
Matches OF compatibles `nxp,pn532`, deprecated `nxp,pn533-i2c`, and `nxp,pn532-i2c`, plus I2C ID `pn533_i2c`. The transport feeds frames into `pn533_recv_frame()` and uses common setup/registration helpers.

## Risks
Read always requests the maximum frame length; hardware/I2C adapters must tolerate that protocol behavior. `phy->priv` is needed for frame sizing in IRQ reads and must be set before interrupts arrive. Hard faults permanently suppress IRQ processing after remote I/O failure.

## Test/build signals
Build requires I2C and PN533 core. Runtime signs are successful firmware-version read during finalize setup, valid READY byte handling, no `cannot read` logs, and NFC device registration with PN532 protocol limitations.
