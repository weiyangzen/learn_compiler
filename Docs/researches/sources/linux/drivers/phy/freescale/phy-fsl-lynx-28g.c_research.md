# Research: sources/linux/drivers/phy/freescale/phy-fsl-lynx-28g.c

## Purpose
This driver manages NXP/Freescale Lynx 28G SerDes lanes for Ethernet-oriented modes. It exposes up to eight lanes as Generic PHY instances, discovers available PLL clock nets, maps PHY interface types to lane protocols, reconfigures lane protocol and PLL selection, powers lanes on/off, and periodically recovers lanes whose CDR lock drops.

## Important APIs/Data Structures
`struct lynx_28g_priv` owns the MMIO base, two PLL descriptors, eight lane descriptors, a spinlock for shared protocol-converter configuration registers, and delayed CDR work. `struct lynx_28g_lane` tracks the Generic PHY, lane ID, current mode, init state, and power state. `struct lynx_28g_pll` stores reset/control register snapshots and a bitmap of supported lane modes. `lynx_28g_proto_conf[]` holds electrical/protocol tuning for SGMII/1000Base-X, USXGMII, and 10GBase-R. `lynx_28g_ops` implements init, power on/off, set_mode, and validate.

## Control Flow
Probe maps registers, reads PLL configuration to populate supported modes, creates lane PHYs either from `phy` child nodes with `reg` properties or for all lanes if no children exist, registers a custom xlate, and schedules periodic CDR checking. Lane probe reads the current hardware protocol from `LNaPSS` and protocol-converter registers. Init marks a lane as managed, assumes it was powered at boot, and powers it down. Set mode validates `PHY_MODE_ETHERNET`, maps the requested interface submode, halts the lane if active, disables the old protocol converter, writes protocol/equalization registers, selects a compatible PLL and n-rate, enables the new protocol converter, updates state, and restores power if needed. The delayed work checks powered and initialized lanes for RX CDR lock and resets RX if lock is lost.

## Dependencies
The driver depends on Generic PHY Ethernet modes, `phy_interface_t` definitions, MMIO accessors, bitfield helpers, workqueues, and OF child-node parsing. The compatible string is `fsl,lynx-28g`.

## Integration Points
Ethernet MAC or PCS drivers use `phy_set_mode(PHY_MODE_ETHERNET, interface)` and Generic PHY power calls. Device tree may expose only selected lanes as child nodes named `phy`, or rely on all-lane creation. Protocol support is constrained by PLL hardware state read at boot rather than reprogramming PLLs dynamically.

## Risks
Power-on/off loops poll reset/halt bits without explicit timeout, so broken hardware can hang. Set-mode uses `WARN_ON()` for failure to enable the new protocol converter after changing lane configuration, which reports but does not unwind. The delayed CDR work locks `lane->phy->mutex` directly and requeues forever until remove; this is tightly coupled to Generic PHY internals. Supported modes depend on PLL snapshot state, so bootloader PLL configuration affects runtime capabilities.

## Test/Build Signals
Build signals are availability of Generic PHY Ethernet mode constants and PHY interface enums. Runtime signals include successful lane creation, no invalid child `reg` errors, valid mode detection from `LNaPSS`, successful `phy_validate()` for required MAC interfaces, and stable links without repeated CDR reset activity.
