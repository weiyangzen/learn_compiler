# Research: sources/linux/drivers/nfc/st-nci/i2c.c

## Purpose

This file implements the I2C physical transport for ST-NCI controllers. It handles reset GPIO sequencing, IRQ-driven frame reads, I2C writes, secure-element presence properties, and NDLC/core registration.

## Important APIs/Data Structures

- `struct st_nci_i2c_phy` stores the I2C client, NDLC context, IRQ state, reset GPIO, and secure-element presence flags.
- `i2c_phy_ops` supplies write, enable, and disable callbacks to the NDLC layer.
- `st_nci_i2c_read` reads an NDLC-framed NCI packet using a fixed 4-byte minimum header and big-endian payload length.
- I2C, ACPI, and OF match tables bind ST NCI-compatible devices.

## Control Flow

Probe verifies I2C functionality, allocates PHY state, maps ACPI reset GPIOs, obtains the reset GPIO, reads `ese-present` and `uicc-present` properties, calls `ndlc_probe`, and requests a threaded IRQ. Enable toggles reset and enables IRQ if needed. Disable masks IRQ. Write sends the skb by I2C, retrying once after a standby-like error, and converts partial writes to `-EREMOTEIO`. The IRQ thread ignores hard faults, disables IRQ if unpowered, reads a full frame, and passes successful skbs to `ndlc_recv`.

## Dependencies

The file depends on I2C core APIs, IRQ threading, GPIO descriptor APIs, ACPI/OF matching, NFC headers, and the shared ST-NCI/NDLC interfaces.

## Integration Points

It registers as an I2C driver for ACPI IDs `SMO2101`/`SMO2102` and OF compatibles including `st,st21nfcb-i2c` and `st,st21nfcc-i2c`. Its PHY ops are consumed by `ndlc_probe`, which registers the shared NCI device.

## Risks

Invalid frame length checks compare a payload length against `ST_NCI_I2C_MAX_SIZE`, while allocation includes header plus length; boundary changes can affect maximum accepted frames. IRQ state must stay synchronized with NDLC power state to avoid reads while the chip is off. Read errors are mostly dropped in the IRQ handler rather than escalated, so repeated bus faults may require NDLC hard-fault handling elsewhere.

## Test/Build Signals

Build requires `NFC_NCI`, I2C, GPIO, IRQ, and ST-NCI core symbols. Runtime signals include reset GPIO acquisition, NDLC registration, IRQ registration, successful reset toggling on open, full-length I2C writes, and incoming frames reaching `ndlc_recv`.
