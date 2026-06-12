# Research: sources/linux/drivers/net/ethernet/allwinner/sun4i-emac.h

## Purpose
`sun4i-emac.h` defines the Allwinner A10 EMAC register offsets, control bits, status extractors, and magic constants consumed by `sun4i-emac.c`.

## Important APIs and Data Structures
The header defines offsets for control, TX mode/flow/control/length/status/FIFO registers, RX control/hash/status/FIFO/count registers, interrupt control/status, MAC control, inter-packet gap, collision window, max frame length, MII clock config, MAC address registers, and source address filter registers.

Important bit macros include `EMAC_CTL_RESET`, `EMAC_CTL_TX_EN`, `EMAC_CTL_RX_EN`, RX filtering and FIFO flush bits, interrupt enable/status masks, duplex and speed configuration bits, and RX status extraction macros `EMAC_RX_IO_DATA_LEN()` and `EMAC_RX_IO_DATA_STATUS()`.

Magic constants include `EMAC_EEPROM_MAGIC` and `EMAC_UNDOCUMENTED_MAGIC`; the C driver uses the undocumented magic to validate RX FIFO framing.

## Control Flow
There is no executable flow. The macros are used by the C driver during power-up, reset, open/stop, TX FIFO writes, RX FIFO parsing, interrupt handling, PHY speed/duplex updates, and MAC address programming.

## Dependencies
The header is self-contained and relies on basic C preprocessor definitions.

## Integration Points
`sun4i-emac.c` includes this header directly. Kconfig-selected MDIO/PHY code uses the register fields indirectly through driver operations.

## Risks
Incorrect bit definitions can break hardware bring-up or packet handling. `EMAC_RX_IO_DATA_STATUS_LEN_ERR` is a multi-bit mask, so call sites must treat it as a mask rather than a single enumerated value. The undocumented magic value is central to RX recovery and may vary on unsupported hardware revisions.

## Test and Build Signals
Build signals are inclusion by `sun4i-emac.c` without macro conflicts. Runtime signals include successful reset/power-up, correct interrupt status clearing, valid RX length/status parsing, MAC address registers matching the netdev address, and speed/duplex changes reflected in MAC registers.
