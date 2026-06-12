# Research: sources/linux/drivers/net/ethernet/atheros/alx/hw.c

## Purpose
This file implements low-level ALX hardware operations: MDIO/PHY register access, permanent MAC address loading, MAC/PHY/PCIe reset, ASPM setup, speed/duplex advertisement, link-state reads, MAC basic configuration, MSI-X masking, PHY information discovery, and hardware statistics accumulation.

## Important APIs/Data Structures
- Public helpers include `alx_get_perm_macaddr()`, `alx_reset_phy()`, `alx_reset_pcie()`, `alx_setup_speed_duplex()`, `alx_read_phy_link()`, `alx_reset_mac()`, `alx_configure_basic()`, and `alx_update_hw_stats()`.
- `struct alx_hw` stores PCI/MMIO state, MAC addresses, link state, flow-control, MDIO info, PHY IDs, and accumulated stats.
- Private helpers implement MDIO idle polling, clause 22/extended PHY reads/writes, debug-register access, oscillator reset, and MAC stop.

## Control Flow
PHY access serializes on `hw->mdio_lock`, selects a slower MDIO clock when link speed is unknown, writes command registers, and waits for idle. MAC address loading first checks station-address registers, then tries efuse reload, then flash/eeprom reload. Reset paths disable interrupts/queues, stop MAC, work around revision-specific PCIe/ASPM issues, reset DMA/MAC, recalibrate oscillator, and restore key control registers. Speed setup programs PHY advertisement or forced BMCR mode, records the configuration in the driver register, and marks the PHY initialized. Link reads double-read BMSR, then decode the PHY status register. Basic configuration writes MAC address, DMA, queue, MTU, interrupt moderation, flow-control thresholds, and RSS-disabled queue defaults. Stats update accumulates many MIB counters into `hw->stats`.

## Dependencies
The file depends on `reg.h` for hardware register definitions, `hw.h` for state/prototypes/macros, Linux PCI/MDIO/etherdevice/delay APIs, and MMIO helpers from the header.

## Integration Points
`main.c` calls these helpers during probe, open/close, link work, reset work, PM resume, PCI error recovery, RX mode updates, and stats export. `ethtool.c` calls speed/duplex, flow-control, and stats helpers.

## Risks
Many operations are revision-specific; incorrect revision detection can break reset, oscillator, or ASPM behavior. Hardware counters clear on read, so stats must be accumulated and protected by callers. MDIO timeouts propagate up into link setup and ethtool operations. `ethadv_to_hw_cfg()` contains nuanced legacy advertisement mapping and should be reviewed when changing link-mode handling.

## Test/Build Signals
Build verifies register definitions and helper prototypes. Runtime signals include successful MAC reset, valid permanent MAC address retrieval or fallback, PHY identification, stable link up/down transitions, ethtool stats increments, suspend/resume recovery, and PCI error recovery.
