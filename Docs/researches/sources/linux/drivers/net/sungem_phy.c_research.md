# Research: sources/linux/drivers/net/sungem_phy.c

## Purpose
`sungem_phy.c` provides PHY support routines for the Sun GEM Ethernet MAC driver. It probes MII PHY IDs, matches them against a local table of Broadcom, Marvell, and generic MII definitions, and supplies per-PHY operation callbacks for initialization, suspend, autonegotiation, forced speed/duplex setup, link polling, link decoding, and fiber enablement.

## Important APIs/data structures
The exported API is `sungem_phy_probe(struct mii_phy *phy, int mii_id)`. It resets the addressed PHY, reads `MII_PHYSID1`/`MII_PHYSID2`, selects a `struct mii_phy_def`, stores it in `phy->def`, and returns `-ENODEV` on failure.

The important operation tables are `struct mii_phy_ops` instances such as `bcm5201_phy_ops`, `bcm54xx` users, `bcm5421_phy_ops`, `bcm5461_phy_ops`, `marvell88e1111_phy_ops`, and `generic_phy_ops`. Matching metadata lives in `struct mii_phy_def` entries with `phy_id`, `phy_id_mask`, `name`, `features`, `magic_aneg`, and `ops`. The `mii_phy_table[]` array orders exact vendor matches before the generic catch-all.

## Control flow
PHY probe first records the MII address, calls `reset_one_mii_phy()` to clear isolate/reset state, reads the 32-bit ID, and scans `mii_phy_table[]` until `(id & mask) == phy_id`. Later, the MAC driver calls the selected operations through `phy->def->ops`.

Generic 10/100 flow uses `genmii_setup_aneg()` to write advertisement and restart autonegotiation, `genmii_setup_forced()` to program BMCR speed/duplex bits, `genmii_poll_link()` to sample link status, and `genmii_read_link()` to derive speed, duplex, pause, and advertising state.

Gigabit Broadcom and Marvell flows extend the generic path with vendor registers. Broadcom init functions reset DSP/auxiliary settings and 1000BASE-T advertisements, `bcm54xx_*` helpers handle gigabit autonegotiation and link decode, and `bcm5421`/`bcm5461` helpers can switch fiber modes. Marvell helpers handle page/register programming, autonegotiation, forced mode, and link status decoding.

## Dependencies
This file depends on `linux/mii.h`-style register definitions, `linux/ethtool.h` feature flags such as supported 10/100/1000 modes, kernel delay helpers, module support, and the sungem-specific `struct mii_phy` contract including `sungem_phy_read()` and `sungem_phy_write()`.

The implementation assumes the MAC driver supplies valid MII read/write callbacks and later interprets `phy->speed`, `phy->duplex`, `phy->pause`, and `phy->advertising`.

## Integration points
The primary integration point is the sungem MAC driver's PHY discovery and link-management loop. After `sungem_phy_probe()`, the MAC driver uses the selected operation table to initialize hardware, configure user-requested link settings, poll link changes, read negotiated link state, suspend PHYs, or enable fiber paths where supported.

The module exports `sungem_phy_probe`, so the PHY helper can be linked separately from the main MAC driver while still serving only the sungem MII abstraction.

## Risks
Vendor-specific register sequences are hardware-sensitive. Changing reset delays, shadow register writes, DSP workarounds, or autonegotiation restart order can regress old Broadcom or Marvell PHYs.

The generic catch-all table entry means probe can succeed for unknown PHYs. That is useful for fallback, but it risks treating an unsupported gigabit or fiber PHY as a basic MII device with incomplete feature reporting. Link decoding also depends on reading status registers in the right order because some MII bits latch.

Error paths must clear `phy` link state on probe failure. Misreported `features`, `pause`, speed, or duplex can cause the MAC to advertise invalid capabilities or configure the wrong link mode.

## Test/build signals
Build signals are successful compilation of the sungem PHY module and resolution of the exported `sungem_phy_probe` symbol. Table initialization should catch callback signature drift for `struct mii_phy_ops`.

Runtime validation should cover probe on each known PHY ID where hardware is available, generic fallback, autonegotiated and forced 10/100/1000 modes, link up/down polling, suspend/resume behavior, fiber enablement for BCM5421/BCM5461, pause advertisement, and failure injection around MII read/write/reset operations.
