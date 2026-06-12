# Research: sources/linux/drivers/net/phy/realtek/realtek_main.c

## Purpose
This file is the main Realtek Ethernet PHY driver table and callback implementation for many RTL8201, RTL8211, RTL822x, RTL8251, RTL836x, RTL9000, and related Realtek PHY variants. It adapts generic phylib behavior with Realtek page selection, interrupt handling, RGMII delay programming, Wake-on-LAN, LED hardware control, NBASE-T feature discovery, SFP-mode handling, and RTL8224 cable diagnostics.

## Important APIs and data structures
The primary public integration point is `realtek_drvs[]`, registered through `module_phy_driver()`. Each entry supplies phylib callbacks such as `probe`, `config_init`, `config_aneg`, `read_status`, `config_intr`, `handle_interrupt`, `suspend`, `resume`, `read_mmd`, `write_mmd`, LED callbacks, and cable-test callbacks.

`struct rtl821x_priv` stores per-PHY device-tree options and runtime state: optional clock, ALDPS enable, clock-output disable, spread-spectrum clocking flags, and the cached RTL8211F interrupt-enable register for suspend/resume.

Important helper groups include:

- `rtl821x_read_page()` and `rtl821x_write_page()` for Clause 22 page selection.
- `rtl821x_read_ext_page()` and `rtl821x_modify_ext_page()` for Realtek extension page access.
- `rtlgen_decode_physr()` and `rtlgen_read_status()` for vendor status decoding, including downshifted speed and master/slave state.
- `rtl822xb_read_mmd()` and `rtl822xb_write_mmd()` for mapping VEND2 MMD registers over Clause 22 pages when direct Clause 45 access is unavailable.
- `rtl822x_*` callbacks for 2.5G/5G/10G feature discovery, advertisement, SerDes mode, in-band status, and rate matching.
- `rtl8211f_*` callbacks for RGMII delay, WoL, LED control, interrupt restore, clock control, ALDPS, and SSC.
- `rtl8224_*` helpers for package-level pair order/polarity and ethtool cable-test result reporting.

## Control flow
Device matching begins in `realtek_drvs[]`. Exact `PHY_ID_MATCH_*` entries handle known chips, while custom match callbacks distinguish generic Realtek IDs, internal NBASE-T PHYs, RTL8226 capability, and Clause 45 RTL8221B/RTL8251B variants.

Probe-time flow allocates `rtl821x_priv` for RTL8211-family devices, enables an optional clock, reads device-tree properties, and for RTL8211F disables pending WoL events before optionally registering a wake IRQ. For RTL8224, `rtl8224_probe()` joins the four PHY ports into one package by base MDIO address.

Initialization flow is variant-specific. RTL8211E and RTL8211F program RGMII TX/RX delays according to `phydev->interface`. RTL8211F additionally applies opt-in ALDPS, SSC, and clock-output settings. RTL822x initialization chooses SerDes option mode from advertised host interfaces and updates `possible_interfaces` and rate-matching behavior. RTL8224 initialization applies package MDI pair-order and polarity properties.

Status flow generally delegates to generic phylib first, then reads Realtek status registers to correct speed, duplex, and master/slave state. RTL822x status also augments link partner advertisement for 2.5G/5G and updates the active host interface from SerDes mode on B-generation parts.

Interrupt flow follows the Realtek status/enable register layout for each family: acknowledge pending bits, enable link or PME sources, and trigger the phylib state machine when relevant status bits are observed. RTL8211F separates link interrupts from PME wake events.

Cable-test flow on RTL8224 forces a 1000/full mode, starts RTCT on all four pairs, polls completion, reads SRAM result registers, translates hardware fault bits into ethtool result codes, and reports optional fault length for open/short cases.

## Dependencies
The file depends on Linux phylib, MDIO/MMD helpers, ethtool netlink cable-test helpers, device-tree property access, optional clocks, PM wake IRQ helpers, and local Realtek headers `realtek.h`, `net/phy/realtek_phy.h`, and `../phylib.h`. It also conditionally calls `rtl822x_hwmon_init()` when `CONFIG_REALTEK_PHY_HWMON` is enabled.

## Integration points
The driver integrates with phylib through `struct phy_driver` callbacks and the MDIO device table. It integrates with ethtool through LED hardware control, Wake-on-LAN, link modes, tunables implied by phylib, and cable-test callbacks. Device-tree properties influence clocking, ALDPS, SSC, clock output, wake source, and RTL8224 package wiring.

## Risks
Several code paths write undocumented or magic vendor registers, especially RTL8211F SSC/clock control, RTL8211 forced 100 Mbps behavior, and RTL822x SerDes setup. Page save/restore correctness is important because many operations temporarily change the selected register page. Clause 22 emulation of VEND2 MMD access depends on accurate register-to-page mapping. Wake and suspend paths are sensitive because WoL must preserve interrupt state without powering down the PHY when wake is enabled. RTL8224 package writes affect multiple ports and rely on consistent package addressing.

## Test and build signals
Build coverage comes from compiling the Realtek PHY driver with phylib and optional `CONFIG_REALTEK_PHY_HWMON`. Runtime signals include successful MDIO probe/match, correct ethtool-supported modes, interrupt-driven link changes, WoL magic-packet wake behavior on RTL8211F, LED trigger offload validation, stable suspend/resume with clocks, SerDes interface changes on RTL822x, and successful `ethtool --cable-test` reports on RTL8224.
