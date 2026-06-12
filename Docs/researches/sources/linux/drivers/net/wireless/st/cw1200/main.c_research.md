# Research: sources/linux/drivers/net/wireless/st/cw1200/main.c

## Purpose
This file provides CW1200 common mac80211 registration, hardware initialization, module parameters, supported bands/rates, PM/debug setup, and exported core probe/release functions used by SDIO and SPI transports.

## Important APIs/data structures
Key exports are `cw1200_core_probe`, `cw1200_core_release`, `cw1200_dpll_from_clk`, and global `cw1200_power_mode`. The file defines rate tables, 2.4 GHz/5 GHz channel tables, supported-band descriptors, `ieee80211_ops cw1200_ops`, WoWLAN support, queue TTLs, and module parameters for MAC address, SDD path, reference clock, power mode, and block-ack TID masks.

## Control flow
`cw1200_init_common` allocates `ieee80211_hw`, initializes `struct cw1200_common`, sets hardware capabilities, interface modes, bands, MAC address, work items, timers, waitqueues, queues, and TX policy state. `cw1200_core_probe` stores bus/platform data, registers BH, loads firmware, waits for WSM startup, sets operational mode/multi-TX confirmations, and registers with mac80211. Release disables IRQs, unregisters mac80211/debug/BH/queues/PM, releases SDD firmware, and frees the hw object.

## Dependencies
It depends on mac80211/cfg80211, firmware APIs, random MAC generation, local TX/RX, bus, firmware, HWIO, BH, STA, scan, debug, queue, WSM, and PM code.

## Integration points
Bus frontends call the exported probe/release APIs. mac80211 calls functions assigned in `cw1200_ops`, many implemented in `sta.c`, `scan.c`, and TX/RX code outside this subset.

## Risks
Probe ordering is strict: BH must run before firmware startup indication, and mac80211 registration happens only after firmware is ready. Error paths must unregister BH and free partially initialized queues/workqueues. The shared channel/rate arrays are static globals reused by devices.

## Test/build signals
Build with core and selected bus modules. Runtime signals are successful firmware startup within three seconds, `ieee80211_register_hw` success, debugfs creation, interface add/start callbacks, and clean core release.
