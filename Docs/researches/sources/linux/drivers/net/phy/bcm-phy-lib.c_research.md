# Research: sources/linux/drivers/net/phy/bcm-phy-lib.c

## Purpose

This file is the shared Broadcom PHY helper library. It exports register access helpers, interrupt handling, auto power-down, EEE, downshift, statistics, analog workarounds, jumbo-frame support, cable diagnostics, Wake-on-LAN, LED brightness control, and LRE/BroadR-Reach configuration helpers.

## Important APIs/Data Structures

- Expansion, shadow, misc, and RDB helpers include `bcm_phy_read_exp`, `bcm_phy_write_exp`, `bcm_phy_modify_exp`, `bcm_phy_read_shadow`, `bcm_phy_write_shadow`, and RDB variants.
- Interrupt helpers include `bcm_phy_ack_intr`, `bcm_phy_config_intr`, and `bcm_phy_handle_interrupt`.
- Power/link helpers include `bcm_phy_enable_apd`, `bcm_phy_set_eee`, `bcm_phy_downshift_get`, and `bcm_phy_downshift_set`.
- `struct bcm_phy_hw_stat` and `bcm_phy_hw_stats[]` define shared ethtool statistics.
- Cable-test helpers report ethtool pair result and fault length data.
- WOL helpers are `bcm_phy_set_wol`, `bcm_phy_get_wol`, and `bcm_phy_wol_isr`.

## Control Flow

Most public helpers wrap low-level MDIO sequences and export symbols for family drivers. Accessors select the required indirect register window, then read/write data. Interrupt handling reads status and mask registers, computes unmasked pending sources, and triggers the phylib state machine. Cable test start forces a safe autoneg state, optionally switches RDB-capable PHYs to legacy access, starts diagnostics, and restores access mode. Cable test status polls completion and emits ethtool reports.

## Dependencies

The file depends on Broadcom register definitions, phylib, MDIO helpers, ethtool and ethtool netlink APIs, Ethernet address utilities, module exports, and bitfield helpers.

## Integration Points

Broadcom PHY drivers select `BCM_NET_PHYLIB` and call these exported functions. `bcm-cygnus.c` uses AFE, APD, EEE, downshift, stats, and interrupt helpers. Other Broadcom files can consume WOL, LED, cable-test, PTP stubs from the header, and LRE helpers.

## Risks

Indirect register access requires correct MDIO bus locking; both locked and unlocked helper variants exist and must be used in the right context. Cable diagnostics temporarily switch access modes and autoneg settings. WOL programming mixes address filters, masks, IRQ wake state, and LED4 interrupt routing. Downshift range checks and EEE interaction affect link reliability.

## Test/Build Signals

Build signal is `CONFIG_BCM_NET_PHYLIB` producing `bcm-phy-lib.o` with exported symbols resolving for consumers. Runtime signals include interrupt state-machine triggers, stable APD/EEE settings, ethtool statistics increasing from shadow counters, cable-test netlink results, WOL option round trips, and LED brightness writes.
