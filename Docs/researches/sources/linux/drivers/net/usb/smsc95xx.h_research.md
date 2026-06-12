# Research: sources/linux/drivers/net/usb/smsc95xx.h

## Purpose
Register, command, and bitfield definitions for SMSC/Microchip LAN95xx USB Ethernet devices. The header is the hardware contract consumed by `smsc95xx.c` for packet framing, MAC/PHY configuration, EEPROM, interrupt endpoint handling, checksum offload, multicast filtering, WOL, and power management.

## Important APIs/Data Structures
- TX command masks describe data offset, first/last segment, buffer size, checksum enable, CRC/padding controls, and frame length.
- RX status masks describe filter failure, frame length, error summary, broadcast/multicast flags, runt/long/CRC/MII/dribble errors, and frame type.
- System control/status registers include identity/revision, interrupt status, RX/TX config, hardware config, FIFO info, power management, LED/GPIO, automatic flow control, EEPROM, burst cap, straps, dataport, interrupt endpoint control, and bulk-in delay.
- MAC register constants cover receive/transmit enable, duplex, promiscuous/all-multicast/hash filtering, address registers, hash table registers, MII access/data, flow control, VLAN, WUFF, WUCSR, and checksum offload control.
- PHY vendor constants cover EDPD timing, mode status, Auto-MDIX control/status, interrupt source/mask, and special speed reporting.

## Control Flow
The header has no executable control flow. Runtime flows in `smsc95xx.c` use these constants to reset hardware, poll busy bits, parse RX status words, build TX command words, configure offload engines, manage MDIO transactions, program WOL filters, and interpret interrupt endpoint status.

## Dependencies
- Requires Linux bit macros through consumers for `BIT`-based interrupt endpoint values.
- Consumed primarily by `smsc95xx.c`; it does not declare functions or allocate state.
- The values mirror LAN95xx hardware register layout and must stay aligned with silicon documentation.

## Integration Points
- `smsc95xx_rx_fixup` and `smsc95xx_tx_fixup` consume RX/TX command masks directly.
- Reset/startup paths consume `HW_CFG`, `PM_CTRL`, `BURST_CAP`, `AFC_CFG`, `MAC_CR`, `TX_CFG`, `RX_CFG`, and `COE_CR`.
- Phylib and MDIO paths consume `MII_ADDR`, `MII_DATA`, and PHY vendor constants.
- WOL/suspend paths consume `WUFF`, `WUCSR`, `PM_CTL_*`, and wake-filter count constants.

## Risks
- A wrong mask or register offset can silently corrupt hardware state, packet lengths, checksum behavior, or wake filters.
- Similar SMSC75xx and SMSC95xx names are not interchangeable; copying constants across headers would be hazardous.
- Feature detection depends on chip IDs in `ID_REV`; incomplete or incorrect IDs can select the wrong workaround set.
- Wake filter counts differ between LAN9500 and LAN9500A families, so WOL programming must honor the correct constants.

## Test/Build Signals
- Build signal: `smsc95xx.c` must compile against every macro referenced in reset, MDIO, RX/TX, ethtool, and PM paths.
- Runtime signal: correct constants show up as successful EEPROM reads, valid MAC setup, working PHY interrupts, correct RX/TX framing, and expected suspend/WOL behavior.
- Failure signal: bad definitions typically surface as busy-bit timeouts, bad RX lengths or checksums, missing link interrupts, or wake failures.
