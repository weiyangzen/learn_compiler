# Research: sources/linux/drivers/net/usb/smsc95xx.c

## Purpose
`usbnet` mini-driver for SMSC/Microchip LAN95xx USB 2.0 Ethernet devices and related variants. It manages vendor register access, MDIO/phylib integration, IRQ-domain-backed PHY interrupts, EEPROM and ethtool operations, MAC reset/startup, flow control, checksum offload, WOL/suspend modes, and LAN95xx RX/TX framing.

## Important APIs/Data Structures
- `struct smsc95xx_priv` stores MAC/hash state, WOL/pause settings, feature flags, suspend flags, internal/external PHY state, IRQ chip/domain/fwnode, MII bus, PHY device, and the PM task used to select normal versus `_nopm` USB accessors.
- Register access helpers `smsc95xx_read_reg`, `smsc95xx_write_reg`, and `smsc95xx_write_reg_async` wrap SMSC vendor requests.
- MDIO/phylib integration includes `smsc95xx_mdio_read/write`, `smsc95xx_mdiobus_*`, PHY connection/start/stop, and link-change handling.
- Ettool operations include EEPROM get/set, register dump, WOL, pause parameters, self-test strings/counts, nway reset, and phylib link settings.
- `smsc95xx_info` wires bind, unbind, reset, PHY start/stop, RX/TX fixup, status, and power management into `usbnet`.

## Control Flow
- Bind allocates private state, initializes locks and defaults, discovers endpoints, allocates/registers an MDIO bus and IRQ domain, finds or creates the PHY, reads chip identity/features, initializes MAC address from device tree/EEPROM/random fallback, sets netdev operations and ethtool operations, and calls reset.
- Reset waits for device ready, performs lite reset, configures burst capacity and bulk-in delay based on speed and `turbo_mode`, initializes MAC control/hash state, configures checksum offload, writes MAC address, configures flow-control defaults, enables interrupts, and starts TX/RX paths.
- Status URBs carry a 4-byte interrupt word; PHY interrupt bits are forwarded into the driver's IRQ domain with `generic_handle_domain_irq`, letting phylib drive link handling.
- Link change updates MAC full-duplex/receive-own bits and flow-control registers based on `phydev` duplex, pause settings, and autonegotiated pause.
- RX fixup parses LAN95xx RX status words, strips alignment bytes and FCS/checksum trailer, validates errors and lengths, splits aggregated frames, and sets `CHECKSUM_COMPLETE` when RX checksum offload is enabled.
- TX fixup reserves eight or twelve bytes, emits TX command words, optionally prepends checksum preamble for partial checksums, and falls back to software checksum for short packets where hardware checksum is unsafe.
- Suspend records the current PM task, calls `usbnet_suspend`, chooses autosuspend modes when remote wake is supported, or configures WOL filters/magic/energy-detect before entering suspend modes. Resume clears wake state, reinitializes PHY hardware, and resumes `usbnet`; reset-resume runs reset first.

## Dependencies
- Header constants from `smsc95xx.h`.
- `usbnet` for USB netdev lifecycle, bulk transfer flow, PM, and driver-info callbacks.
- Linux phylib, MDIO, IRQ domain, IRQ chip, fwnode, ethtool, CRC16/CRC32, device-tree MAC, and net selftest helpers.
- USB vendor requests for SMSC register reads/writes and EEPROM operations.

## Integration Points
- Registered as USB driver `smsc95xx` for many SMSC/Microchip LAN9500/9505/9512/9530/9730/89530 IDs plus specific 10BASE-T1L/T1S modules.
- Integrates with phylib rather than only legacy `mii_if_info`, including PHY start/stop and IRQ delivery through an IRQ domain.
- Netdev feature integration includes TX checksum, RX checksum, and pause settings; ethtool exposes EEPROM, register dump, WOL, pause, and tests.
- Power management integrates remote-wakeup capability detection with `usb_autopm_get_interface_no_resume` fallback for chips without remote wake.

## Risks
- PM-aware register helpers depend on `pdata->pm_task`; incorrect task tracking can use the wrong USB PM path during suspend/resume.
- IRQ-domain and phylib setup adds lifetime complexity around bind/unbind, disconnect, and suspend.
- Hardware TX checksum has a documented short-packet limitation; changes to `smsc95xx_can_tx_checksum` or preamble generation risk bad checksums.
- WOL filter programming depends on feature flags for four versus eight filters and must write mask, command, offset, and CRC streams in hardware order.
- The inspected source subset includes some duplicate-looking declarations/lines, which are important compile/test signals in this research corpus.

## Test/Build Signals
- Build signal: successful compilation validates phylib, MDIO bus, IRQ domain, ethtool, PM, and `usbnet` callback integration.
- Probe/reset signal: ID revision, feature detection, MAC address source, MDIO bus registration, PHY discovery, and reset completion are key bring-up signals.
- Runtime signal: PHY interrupts should flow through the IRQ domain to phylib, link changes should update MAC duplex and flow-control registers, and ethtool register dumps should read from `ID_REV` through `COE_CR`.
- Data-path signal: RX checksum trailers should produce `CHECKSUM_COMPLETE`; TX partial checksum should use the hardware preamble except for short-packet software fallback.
