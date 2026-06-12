# Research: sources/linux/drivers/net/phy/microchip_t1.c

## Purpose

This file is the phylib driver for Microchip LAN87xx, LAN937x, and LAN887x single-pair Ethernet T1 PHYs. It handles vendor register access, initialization errata, RGMII/SGMII interface setup, interrupts, master/slave configuration, SQI reporting, cable diagnostics, LAN887x statistics, and optional LAN887x RDS PTP integration.

## Important APIs/Data Structures

- `microchip_t1_phy_driver[]` registers LAN87xx, LAN937x, and LAN887x driver entries.
- `access_ereg()` and `access_ereg_modify_changed()` provide LAN87xx-style banked extended-register access across SMI, MISC, PCS, AFE, and DSP banks.
- `struct access_ereg_val` and `struct lan887x_regwr_map` encode ordered register programming sequences.
- `struct lan887x_priv` stores LAN887x hardware statistics, the optional RDS PTP clock pointer, and one-time initialization state.
- Cable-test paths are split between LAN87xx register-bank diagnostics and LAN887x C45 diagnostics with normal and hybrid measurements.

## Control Flow

LAN87xx/LAN937x initialization runs a table of PHY/DSP/AFE writes, then configures RGMII delays according to `phydev->interface`. Its interrupt setup masks/unmasks link-down and communication-ready sources, while status reads derive link from a T1 mode-status bit and then use generic fixed-status/master-slave helpers. Cable diagnostics disable autoneg if needed, program DSP test values, poll completion, classify open/short/OK, and reinitialize hardware.

LAN887x probe allocates private state and applies a broad C45 setup table. Config init optionally probes the RDS PTP block when interrupts are valid, enables the event pin mux, clears loopback, sets a default LED mode, and configures RGMII or SGMII after checking SKU efuse restrictions. Speed changes soft-reset the PHY, force the selected PMA mode, then apply 100M or 1000M tuning. LAN887x interrupts dispatch link changes and P1588 module interrupts; cable diagnostics hard-reset into and out of test mode and compute fault distance using normal and hybrid TDR samples.

## Dependencies

The file depends on phylib, C22 and C45 MDIO helpers, ethtool cable-test reporting, generic T1 feature definitions, master/slave helpers, sorting for SQI samples, the optional `microchip_rds_ptp.h` interface, and module PHY-driver registration.

## Integration Points

Userspace integration is through standard PHY operations: link state, forced master/slave configuration, SQI, cable-test netlink reporting, ethtool statistics for LAN887x, loopback, interrupt-driven state changes, and hardware timestamping through `phydev->mii_ts` when RDS PTP is active. Board integration depends on the selected MAC interface mode and, for LAN887x, the SKU efuse exposing RGMII or SGMII capability.

## Risks

Many initialization values are hardware tuning or errata workarounds, so accidental reordering or omission can cause marginal links. LAN937x has a DSP bank-change workaround in `access_ereg()` that is easy to bypass if new code reads registers directly. LAN887x speed changes require both chip and CL22 resets; missing that sequence can leave stale link-sync state. Cable diagnostics disrupt normal PHY configuration and must restore interrupts, setup, and forced mode after completion. RDS PTP is initialized only when a valid interrupt is present, so timestamping behavior depends on IRQ wiring.

## Test/Build Signals

Build signals include successful compilation with and without `CONFIG_MICROCHIP_PHY_RDS_PTP`, and registration of the three MDIO IDs. Runtime signals include successful `.config_init`, correct RGMII/SGMII rejection for unsupported LAN887x SKUs, link interrupts driving `phy_trigger_machine()`, SQI values in the documented range, cable-test completion with ethtool results and fault length, LAN887x ethtool stats, and PHC/timestamp availability when PTP is enabled.
