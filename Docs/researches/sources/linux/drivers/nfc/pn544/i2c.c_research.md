# Research: sources/linux/drivers/nfc/pn544/i2c.c

## Purpose
Implements the I2C physical layer for the PN544 HCI driver, including GPIO power/mode control, SHDLC-style I2C length/CRC framing, IRQ-driven receive, and I2C firmware download for C2/C3 hardware variants.

## Important APIs/data structures
`struct pn544_i2c_phy` stores I2C client, HCI device, enable/firmware GPIOs, polarity, hardware variant, firmware worker state, firmware blob cursors, power/mode flags, and hard-fault status. `i2c_phy_ops` provides `.write`, `.enable`, and `.disable` to the HCI core. Firmware structs describe normal write/check frames and secure-write blobs.

## Control flow
Probe validates I2C, allocates PHY state, initializes firmware work, gets ACPI/DT GPIOs, detects enable polarity by toggling GPIO and sending reset, requests a rising threaded IRQ, and calls `pn544_hci_probe()` with SHDLC LLC parameters and firmware download callback. Normal enable sets HCI mode, disable toggles GPIOs through a reset/power-down sequence. Write temporarily prepends length and CRC, sends over I2C with one standby retry, then restores the skb. IRQ reads firmware status and schedules firmware work in FW mode, or reads a length/CRC-protected HCI frame and passes it to `nfc_hci_recv_frame()`.

## Dependencies
Uses Linux I2C, GPIO descriptors, ACPI/OF matching, threaded IRQs, firmware loader, CRC-CCITT, unaligned access, NFC HCI/LLC APIs, and the PN544 common HCI core.

## Integration points
Matches I2C ID `pn544`, ACPI `NXP5440`, and OF `nxp,pn544-i2c`. It registers with the common core using `LLC_SHDLC_NAME`, one byte headroom, two bytes tailroom, and `PN544_HCI_I2C_LLC_MAX_PAYLOAD`.

## Risks
Firmware download state is asynchronous and driven by IRQ status; missed IRQs can stall work without an explicit timeout in this file. The write path mutates skb framing in-place and must always remove length/CRC before returning. Polarity autodetection sends a reset command during probe and falls back to active high, which can fail on unusual boards. Corrupted length reads trigger bus flushing based on assumptions about one complete frame per IRQ.

## Test/build signals
Build requires NFC HCI, NFC SHDLC, I2C, GPIO, firmware, and CRC-CCITT. Runtime signals include detected EN polarity, successful HCI registration, CRC-clean I2C reads, no hard-fault `-EREMOTEIO`, and `nfc_fw_download_done()` after C2/C3 firmware updates.
