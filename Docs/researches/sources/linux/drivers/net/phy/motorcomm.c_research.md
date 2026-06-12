# Research: sources/linux/drivers/net/phy/motorcomm.c

## Purpose

This file implements phylib support for Motorcomm YT8511, YT8521, YT8531, YT8531S, and YT8821 PHYs. It covers extended-register access, RGMII delays and drive strength, copper/fiber combo operation, Wake-on-LAN, LED hardware triggers, clock-output configuration, autonegotiation, suspend/resume, and YT8821 2.5G rate-matching behavior.

## Important APIs/Data Structures

- `motorcomm_phy_drvs[]` registers the supported PHY variants and their operation tables.
- `struct yt8521_priv` stores combo advertising, strap mode, polling mode, and selected register page for YT8521/YT8531S combo media handling.
- `ytphy_read_ext()`, `ytphy_write_ext()`, and `ytphy_modify_ext()` implement the vendor extended-register page-select/data access pattern, with locked wrappers for callers outside page-selected sections.
- `ytphy_get_wol()`, `ytphy_set_wol()`, and `yt8531_set_wol()` program magic-packet wake registers and interrupts.
- `yt8521_*` helpers manage UTP/fiber page arbitration, feature discovery, autonegotiation, status reads, reset, and LED trigger registers.
- `yt8821_*` helpers initialize SERDES/UTP tuning, choose SGMII versus 2500BASE-X, report rate matching, and update the active interface from negotiated speed.

## Control Flow

YT8511 config selects RGMII delay bits, enables a 125 MHz clock, sets fast-Ethernet delay controls, and keeps the PLL on in sleep. YT8521/YT8531S probe reads strap mode to choose UTP, fiber, or arbitration mode, optionally selects a fixed register page, and programs clock output from `motorcomm,clk-out-frequency-hz`. In combo mode, status reads prefer UTP, try fiber if UTP is down, and lock the active page and port while link is up.

Autonegotiation is page-aware: UTP uses standard twisted-pair advertisement plus master/slave setup, while fiber advertises 100baseFX/1000baseX or forces a selected fiber speed. Suspend and resume avoid powering down when WOL is enabled. YT8531 config applies RGMII delay, optional sleep/PLL properties, drive strength, and optional link-change TX clock inversion. YT8821 config chooses automatic BX2500/SGMII or forced 2500BASE-X mode, initializes SERDES and UTP analog settings, disables auto sleep, soft-resets, and later maps speed to interface.

## Dependencies

The driver depends on phylib C22 helpers, page selection helpers, ethtool link-mode conversion, WOL and LED trigger APIs, device-tree properties, generic C45 ability/LPA helpers for YT8821, and kernel bitfield utilities.

## Integration Points

Board integration uses device-tree properties such as `motorcomm,clk-out-frequency-hz`, `motorcomm,auto-sleep-disabled`, `motorcomm,keep-pll-enabled`, RGMII delay properties consumed by the generic delay helpers in this file, and optional TX clock inversion properties for YT8531. Userspace sees standard PHY link/autoneg behavior, WOL configuration, LED hardware offload, and YT8821 rate matching through phylib and ethtool.

## Risks

Page selection is central: using unlocked extended-register helpers without holding the MDIO lock or restoring pages can corrupt subsequent operations. YT8521 combo mode mutates `phydev->advertising` per page and then restores cached combo advertising, so mistakes can drop advertised modes. Fiber status has special latch/current BMSR handling to detect down transitions; bypassing it can leave stale link-up state. WOL programming needs a valid attached net device and MAC address. YT8821 analog tuning is a long ordered sequence, so partial failure must preserve page restoration and error propagation.

## Test/Build Signals

Build signals include successful registration of all five MDIO IDs and LED/WOL callback compilation. Runtime signals include correct page selection in UTP, fiber, and combo modes; working `ethtool -s` autoneg/forced modes; WOL magic-packet enable and suspend behavior; LED hardware trigger get/set; configured clock output; YT8531 drive-strength and TX-clock adjustments; YT8821 2.5G negotiation, interface updates, and rate-matching reporting.
