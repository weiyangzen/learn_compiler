# Research: sources/linux/drivers/net/phy/microchip_t1s.c

## Purpose

This file is the phylib driver for Microchip 10BASE-T1S PHYs, covering LAN8670/1/2 revisions B1, C1, C2, D0 and LAN8650/1 internal PHY revisions B0/B1. It applies revision-specific application-note fixups, exposes fixed T1S link behavior, integrates PLCA controls, and provides direct C45 access for OPEN Alliance MAC-PHY internal PHYs.

## Important APIs/Data Structures

- `microchip_t1s_driver[]` registers one `struct phy_driver` per supported revision.
- Fixup arrays such as `lan867x_revb1_fixup_registers`, `lan865x_revb_fixup_registers`, and `lan867x_revd0_fixup_regs` encode application-note register programming.
- `lan865x_generate_cfg_offsets()` reads signed calibration offsets indirectly and feeds `lan865x_setup_cfgparam()` and `lan865x_setup_sqi_cfgparam()`.
- `lan86xx_plca_set_cfg()` wraps generic PLCA configuration and toggles collision detection based on PLCA enablement.
- `lan865x_phy_read_mmd()` and `lan865x_phy_write_mmd()` use direct C45 bus operations for MAC-PHY access.

## Control Flow

Each PHY revision enters its `.config_init` path after probe. Rev.B1 LAN867x checks reset completion and applies masked MMD modifications. Rev.C LAN867x reuses the first LAN865x fixups plus SQI fixups after deriving calibration offsets. Rev.D0 applies its own register table and selects semaphore-based always-active link status by default. LAN865x reads calibration offsets through the vendor indirect register interface, writes base fixups, inserts computed config parameters after the second write, then applies SQI configuration.

PLCA setting first updates LAN867x Rev.D0 link-status selection when applicable, delegates to `genphy_c45_plca_set_cfg()`, and disables collision detection for PLCA mode or enables it for CSMA/CD mode. Status reporting for most variants is fixed to link up, 10 Mbps, half duplex, no autonegotiation.

## Dependencies

The driver depends on phylib, C45 MMD helpers, generic PLCA helpers, OPEN Alliance 10BASE-T1x definitions reachable through phylib, bitfield helpers, and module PHY-driver registration.

## Integration Points

It integrates with MDIO device matching through exact PHY IDs, with ethtool PLCA operations via `.get_plca_cfg`, `.set_plca_cfg`, and `.get_plca_status`, and with generic OA TC14 cable test/SQI helpers on LAN867x Rev.D0. LAN865x internal PHYs integrate with OPEN Alliance MAC-PHY SPI/MDIO bridging by overriding `.read_mmd` and `.write_mmd`.

## Risks

The fixup tables are revision-specific and sourced from application notes; applying the wrong table or skipping computed offsets can degrade link quality. The fixed `lan86xx_read_status()` intentionally reports link up for limited hardware, which can surprise generic link-management code. Collision detection is deliberately disabled in PLCA mode, so incorrect PLCA state can change network behavior in noisy multidrop deployments. Direct C45 access for LAN865x assumes the underlying bus provides valid `__mdiobus_c45_read/write` operations.

## Test/Build Signals

Build signals are successful registration of the five PHY IDs and availability of generic PLCA/OA TC14 helpers. Runtime signals include successful reset-complete checks, no MMD write failures during `.config_init`, fixed 10 half-duplex status for supported parts, working PLCA get/set, LAN867x Rev.D0 cable test and SQI responses, and direct C45 reads on LAN865x MAC-PHY hardware.
