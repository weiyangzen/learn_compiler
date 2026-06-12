# Research: sources/linux/drivers/nfc/microread/i2c.c

## Purpose
This file implements the I2C physical transport for Inside Secure Microread NFC HCI controllers. It frames HCI/SHDLC packets with a one-byte length and XOR CRC, performs IRQ-driven reads, sends frames over I2C with standby retry behavior, and registers the shared Microread HCI core.

## Important APIs/Data Structures
The transport state is `struct microread_i2c_phy`, which stores the I2C client, HCI device pointer, and hard-fault latch. The I2C driver is `microread_i2c_driver`, with `microread_i2c_probe` and `microread_i2c_remove`. PHY ops are `microread_i2c_write`, `microread_i2c_enable`, and `microread_i2c_disable`.

Constants define the I2C frame headroom/tailroom, LLC length/CRC sizes, minimum frame size, maximum payload, and maximum I2C frame size.

## Control Flow
Probe allocates the PHY, stores client data, registers a threaded rising-edge IRQ, then calls `microread_probe` with SHDLC LLC name, I2C frame headroom/tailroom, max payload, and the PHY ops. Remove unregisters the Microread core and frees the IRQ.

Writes wait briefly, prepend length, append XOR CRC, send through `i2c_master_send`, retry once on `-EREMOTEIO`, normalize successful full-length writes to zero, restore the skb frame, and return errors otherwise. The IRQ thread calls `microread_i2c_read`, which reads the length byte, validates range, allocates an skb, reads the remaining bytes, checks CRC, strips length/CRC, and passes the skb to `nfc_hci_recv_frame`. A remote I/O error latches `hard_fault` and reports a NULL frame to the HCI core.

## Dependencies
The file depends on I2C APIs, threaded IRQ support, NFC HCI and LLC declarations, skb helpers, delays, and the shared `microread_probe/remove` exports.

## Integration Points
`microread.c` provides the HCI logic and callbacks. This transport chooses `LLC_SHDLC_NAME`, so it integrates with the NFC SHDLC LLC layer. I2C device matching uses the ID string `microread`.

## Risks
CRC and length validation are the main framing defenses. Bad lengths force a flush read of the maximum frame buffer; if hardware remains desynchronized, follow-up frames may be lost. The write path mutates the skb and must restore framing even on errors. Hard faults stop future IRQ processing and writes, so transient I2C failures can disable the device until reprobe. Probe uses non-devm IRQ allocation and must free it on every failure after request.

## Test/Build Signals
Build requires `CONFIG_NFC_MICROREAD_I2C`, I2C, NFC HCI, and SHDLC. Runtime signals include successful IRQ registration, Microread HCI registration, valid length/CRC frame reception, standby retry behavior on writes, NULL-frame notification on hard I2C fault, and cleanup that frees IRQ after `microread_remove`.
