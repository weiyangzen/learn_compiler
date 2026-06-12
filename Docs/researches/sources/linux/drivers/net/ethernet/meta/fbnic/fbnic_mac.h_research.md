# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_mac.h

## Purpose

This header defines the public MAC-facing contract for the FBNIC driver. It centralizes MAC constants, link/FEC/AUI enums, sensor IDs, the MAC operation vtable, and the exported functions used by PCI, phylink, service work, and pause-storm configuration paths.

## Important APIs/Data Structures

- `struct fbnic_mac` is the primary abstraction. It contains callbacks for register initialization, link status/events, PHY preparation, stats collection, link up/down, and sensor reads.
- `FBNIC_RXB_PS_CLK_DIV`, `FBNIC_MAC_RXB_PS_TO()`, and related macros define pause-storm timer conversion between milliseconds and RXB hardware units.
- `FBNIC_MAX_JUMBO_FRAME_SIZE` sets the hardware jumbo frame ceiling used by MAC and netdev configuration.
- PMD state values model link training: `FBNIC_PMD_INITIALIZE`, `FBNIC_PMD_TRAINING`, `FBNIC_PMD_LINK_READY`, and `FBNIC_PMD_SEND_DATA`.
- `FBNIC_FEC_*` and `FBNIC_AUI_*` enums encode firmware/MAC link mode choices passed between firmware settings, phylink, and PCS status checks.

## Control Flow

The header does not execute control flow, but it defines how other files sequence MAC behavior. PCI initialization calls `fbnic_mac_init()`, phylink calls vtable callbacks in its MAC operations, service work calls pause-storm helpers, and firmware settings are converted through `fbnic_mac_get_fw_settings()` before phylink creation.

## Dependencies

It includes `<linux/types.h>` and forward-declares `struct fbnic_dev`. The vtable references stats structures such as `struct fbnic_fec_stats` and `struct fbnic_eth_mac_stats`, which are expected to be visible through including driver headers before or alongside this header.

## Integration Points

- `fbnic_pci.c` uses `fbnic_mac_init()` during probe and calls vtable init on resume.
- `fbnic_phylink.c` uses AUI/FEC enums and vtable callbacks for link management.
- `fbnic_netdev.h` exposes pause and phylink functions that indirectly depend on this header's MAC model.
- Service task code uses `fbnic_mac_check_tx_pause()` and `fbnic_mac_ps_protect_handler()`.

## Risks

- Enum bit layouts are semantically overloaded. FEC is treated as a bitmask, and AUI encodes lane count and modulation bits; changing values would break tests such as `aui & FBNIC_AUI_MODE_R2`.
- Pause-storm limits derive from CSR field widths. If CSR definitions change, the max timeout macro must continue to match hardware.
- `struct fbnic_mac` is a cross-file ABI inside the driver; adding callbacks requires updating all MAC implementations.

## Test/Build Signals

- Compile-time users should catch missing stats type declarations and callback signature drift.
- Link-mode testing should verify that firmware modes map to expected AUI/FEC values and that phylink lane/FEC reporting remains correct.
- Pause-storm ethtool/devlink configuration should verify max timeout rejection and default `PFC_STORM_PREVENTION_AUTO` behavior.
