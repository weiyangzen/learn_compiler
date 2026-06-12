# Research: sources/linux/drivers/net/ethernet/dec/tulip/media.c

## Purpose
`media.c` implements Tulip-family media management primitives: software MDIO access, media-table driven transceiver selection, MII duplex detection, and PHY discovery. It is the shared support layer used by the main Tulip PCI driver and its chip-specific timer/link-change code.

## Important APIs/Data Structures
The exported functions are `tulip_mdio_read()`, `tulip_mdio_write()`, `tulip_select_media()`, `tulip_check_duplex()`, and `tulip_find_mii()`. They operate on `struct net_device` and the `struct tulip_private` private state declared in `tulip.h`.

Important shared data includes `tp->base_addr` for MMIO/PIO CSR access, `tp->mii_lock` for serial MDIO arbitration, `tp->mtable` and `struct medialeaf` for EEPROM media descriptions, `tp->phys[]` and `tp->advertising[]` for discovered PHYs, and `tp->csr6`/`tp->full_duplex` for active MAC mode. The local `comet_miireg2offset[]` maps selected MII registers to ADMtek Comet-specific register offsets when the Comet internal PHY is addressed as PHY 30.

## Control Flow
MDIO read/write first reject invalid register numbers. Comet internal accesses bypass bit-banged MDIO and read/write mapped chip registers. LC82C168 uses a separate register at offset `0xA0`; other chips bit-bang CSR9 with preamble, command, turnaround, and data phases.

`tulip_select_media()` chooses the active port from the EEPROM media table when available. It handles 21140 serial media leaves, 21142/21143 non-MII media leaves, MII leaves with reset and init sequences, and placeholder type 5/6 leaves. Without a media table it falls back to LC82C168-specific setup or generic MII/Fx/100base defaults. The selected mode is folded into `tp->csr6`, preserving existing low control bits and full-duplex state.

`tulip_check_duplex()` reads BMSR/LPA twice as needed, detects absent PHY or missing link, intersects link partner ability with local advertising, updates `tp->full_duplex`, adjusts `TxThreshold` for 100M vs 10M, toggles `FullDuplex`, and restarts Rx/Tx if CSR6 changed. `tulip_find_mii()` scans PHY addresses, records valid PHYs, normalizes advertising, and enables or disables autonegotiation depending on forced media.

## Dependencies
This file depends on Linux MII definitions, PCI I/O helpers, delays, spinlocks, netdevice state, and the Tulip declarations in `tulip.h`. It references shared symbols such as `medianame`, `tulip_media_cap`, `tulip_debug`, `t21142_csr14`, and `tulip_restart_rxtx()`.

## Integration Points
`tulip_core.c` calls `tulip_select_media()` during device bring-up and before MII scanning for media-table MII leaves. Timer paths in `timer.c`, `pnic.c`, and `pnic2.c` call `tulip_check_duplex()` or rely on `tp->csr6` state shaped here. The private ioctl path in `tulip_core.c` exposes `tulip_mdio_read()` and `tulip_mdio_write()` to MII register operations.

## Risks
The code is highly timing-sensitive: MDIO clocks, PHY reset delays, and posted-write flushes are required for old hardware. Media-table parsing uses packed EEPROM leaf data with manual offsets and casts, so malformed tables or endian assumptions can corrupt mode selection. `tulip_select_media()` does not write CSR6 directly; callers must restart or start Rx/Tx after updating `tp->csr6`. Duplex changes restart the MAC and must be called with the surrounding lock discipline expected by callers.

## Test/Build Signals
Build signals are compile-time references from `tulip.h` prototypes and from `tulip_core.c`, `timer.c`, and PNIC code paths. Runtime test signals include debug messages for PHY status, selected media, MII link partner capability, and CSR12/CSR6 values. Practical validation requires a Tulip-family device or emulator with MII and non-MII media cases, forced media options, and link up/down transitions.
