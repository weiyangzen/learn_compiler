# Research: sources/linux/drivers/nfc/nxp-nci/i2c.c

## Purpose
Implements the I2C physical layer for NXP NCI controllers. It controls enable/firmware GPIOs, writes NCI or firmware frames, reads IRQ-driven frames in the correct mode, and registers the generic NXP NCI core.

## Important APIs/data structures
`struct nxp_nci_i2c_phy` stores the I2C client, NCI device, enable/firmware GPIOs, and hard-fault status. `i2c_phy_ops` supplies `.set_mode` and `.write` to the generic core. Separate read helpers parse NCI frames and firmware frames.

## Control flow
Probe checks I2C functionality, allocates PHY data, installs ACPI GPIO mapping, obtains enable and optional firmware GPIOs, calls `nxp_nci_probe()` with max payload 32, and requests a threaded IRQ. `set_mode()` drives firmware and enable GPIOs, waits 10-15 ms, and clears hard faults when entering cold mode. Writes retry once after standby-like errors and enforce full-length sends. IRQ handling locks the core info, selects read format based on `info->mode`, sets hard fault on `-EREMOTEIO`, and dispatches the skb to `nci_recv_frame()` or `nxp_nci_fw_recv_frame()`.

## Dependencies
Uses Linux I2C, GPIO descriptors, ACPI/OF matching, interrupts, unaligned helpers through firmware format, and the generic NXP NCI APIs.

## Integration points
Matches I2C ID `nxp-nci_i2c`, OF `nxp,nxp-nci-i2c`, and ACPI IDs `NXP1001`, `NXP1002`, and `NXP7471`. It supplies the only transport in this subset for `nxp_nci_probe()`.

## Risks
The IRQ handler returns `IRQ_NONE` with `WARN_ON_ONCE` if device state is unexpectedly missing, which can expose probe/remove races. Hard faults block future writes until cold mode. Firmware GPIO is optional, but firmware download support in the core requires `set_mode`; platforms without a real FW GPIO may still depend on the enable pin behavior.

## Test/build signals
Build requires I2C, GPIO, NFC NCI, and NXP NCI core. Runtime signals include valid GPIO acquisition, IRQ registration, successful NCI header/payload reads, successful firmware frame CRC/status routing, and no `Read failed with error` or hard-fault lockout.
