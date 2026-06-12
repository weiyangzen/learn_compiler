# Research: sources/linux/drivers/nfc/st21nfca/i2c.c

## Purpose

This file implements the I2C physical and LLC framing layer for ST21NFCA HCI controllers. It powers the chip, performs initial platform reboot synchronization, encodes/decodes framed HCI LLC packets with byte stuffing and CRC, and registers the shared HCI core.

## Important APIs/Data Structures

- `struct st21nfca_i2c_phy` stores I2C client, HCI device, enable GPIO, secure-element presence, pending RX skb, current read length, CRC retry count, power/run-mode flags, hard-fault state, and PHY mutex.
- Constants define SOF/EOF byte, escape byte, byte-stuffing mask, frame headroom/tailroom, and HCI LLC sizing.
- `i2c_phy_ops` supplies enable, disable, and write callbacks to the shared HCI core.
- Match tables bind I2C/ACPI/OF devices to the transport.

## Control Flow

Probe allocates PHY state, acquires enable GPIO and secure-element properties, initializes the platform by sending a proprietary reboot frame and waiting for fill bytes, then calls `st21nfca_hci_probe` with LLC name and framing sizes. Enable asserts the enable GPIO, marks powered/HCI mode, and waits. Write adds length and CRC, wraps the frame in SOF/EOF bytes, byte-stuffs reserved values, and sends it over I2C. The read side accumulates I2C chunks, detects frame start, computes expected frame size, verifies CRC, removes framing/CRC, repacks byte-stuffed content, and passes valid skbs to the NFC HCI receive path through the shared HCI device. Remove unregisters the shared HCI core.

## Dependencies

The file depends on I2C core APIs, GPIO descriptors, CRC-CCITT, firmware/ACPI/OF helpers, IRQ handling, NFC HCI and LLC APIs, and local ST21NFCA core declarations.

## Integration Points

It registers the physical transport used by `st21nfca_hci_probe`. Device properties supply secure-element presence. The NFC HCI core uses the provided PHY ops for writes and power transitions, while the IRQ/read path feeds decoded LLC frames back into the HCI stack.

## Risks

Byte stuffing and CRC handling are tightly coupled; any off-by-one in frame headroom/tailroom or repack logic corrupts all traffic. Platform init expects a full buffer of fill bytes after reboot, which may be sensitive to hardware timing. `hard_fault` blocks future writes, so transient I2C failures can become persistent until re-probe.

## Test/Build Signals

Build requires NFC HCI, NFC SHDLC/LLC support, I2C, GPIO, IRQ, and CRC-CCITT. Runtime signals include successful platform reboot synchronization, HCI core registration, valid CRC receive frames, correct byte-stuffing round trips, and clean HCI removal.
