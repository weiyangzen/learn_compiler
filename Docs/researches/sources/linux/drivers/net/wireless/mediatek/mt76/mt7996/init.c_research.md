# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/init.c

## Purpose

`init.c` owns MT7996-family device bring-up and tear-down. It translates EEPROM/chip-variant information into advertised mac80211/wiphy capabilities, initializes MAC/RRO/DMA/MCU-facing hardware state, registers additional radios, sets initial power and beamforming capabilities, exposes thermal/LED controls, and unwinds those resources during unregister.

## Important APIs/data structures

- `mt7996_register_device()` is the main registration entry point. It wires `struct mt7996_dev`, work items, reset/coredump state, hardware init, wiphy capabilities, auxiliary PHYs, NPU/RRO start, mt76 registration, thermal, debugfs, and coredump registration.
- `mt7996_unregister_device()` is the matching teardown path for work, thermal, coredump, mt76, RRO memory, MCU, tokens, DMA, RRO page maps, tasklets, and device memory.
- `mt7996_init_hardware()` sequences low-level initialization: interrupt clear, variant detection, DMA init, MCU init, WED/RRO memory init, FEM detection, EEPROM init, and global WCID allocation.
- `mt7996_init_wiphy()` and `mt7996_init_wiphy_band()` populate `struct ieee80211_hw`, `struct wiphy`, per-radio frequency ranges, interface combinations, offload flags, MLO support, extended capabilities, TX/RX aggregation limits, antenna masks, and HE/EHT/VHT stream caps.
- `mt7996_register_phy()` allocates and registers extra `struct mt76_phy`/`struct mt7996_phy` instances for band 1 and band 2, including MAC address selection, EEPROM override, TX queue assignment, WED HIF2 handling, and mt76 radio registration.
- Thermal support is exposed through hwmon attributes (`temp1_input`, `temp1_crit`, `temp1_max`, `throttle1`) and `struct thermal_cooling_device_ops`.
- RRO/WED state is held under `dev->wed_rro`, including address elements, BA bitmap memory, MSDU page memory, session memory, EMI ring pointers, poll lists, and cache/list locks.
- Capability tables include global/per-radio interface combinations, AP/STATION extended capability arrays, and per-iftype HE/EHT capability storage in `phy->iftype`.

## Control flow

Registration starts in `mt7996_register_device()`: initialize driver-private pointers and work items, call `mt7996_init_hardware()`, fill the primary wiphy, register optional second/third PHYs, initialize NPU, start RRO DMA, register the mt76 device, initialize thermal devices for every PHY, queue deferred `mt7996_init_work()`, then create debugfs and coredump support.

Hardware init first clears interrupts and chip-specific AFE state, initializes work/list/lock objects, detects variant type, initializes DMA, marks the primary PHY initialized, starts MCU firmware support, allocates RRO/WED coherent memory, detects FEM type, initializes EEPROM, and reserves global WCID 0 for beacon/management traffic.

Deferred `mt7996_init_work()` sends EEPROM data to firmware, performs MAC init, enables TX beamforming, and configures duplicate WTBL handling on non-MT7990 chips. This keeps expensive firmware-facing setup out of the immediate registration path.

Wiphy setup is layered. The primary wiphy gets global mac80211 features, MLO support, interface combinations, offload flags, ext features, LED callbacks, scan limits, and then band-specific capabilities. Each band setup assigns radio frequency range, per-radio interface limits, antenna masks, stream capabilities, TX beamforming caps, HE/EHT caps, and TX power tables.

RRO setup allocates coherent memory for hardware reorder address elements, BA bitmaps, MSDU page tables, optional EMI rings, and a session table. `mt7996_rro_hw_init()` then writes the corresponding physical addresses into hardware registers, with separate branches for MT7996, MT7992/MT7990, HWRRO v3, HWRRO v3.1, WED, and NPU modes.

Unregister cancels asynchronous work first, unregisters per-PHY thermal devices, unregisters coredump and mt76, releases RRO coherent memory, shuts down MCU and DMA-owned tokens, frees RRO page maps when needed, disables the IRQ tasklet, and frees the mt76 device.

## Dependencies

- Linux mac80211/cfg80211 types and helpers: `struct ieee80211_hw`, `struct wiphy`, interface combinations, iftype capability data, channel/DFS/regulatory APIs, and thermal/hwmon/LED APIs.
- mt76 core helpers for device/PHY allocation, EEPROM overrides, stream caps, TX queues, registration, WCID allocation, DMA and WED/NPU integration.
- MT7996-local headers: `mt7996.h`, `mac.h`, `mcu.h`, `coredump.h`, and `eeprom.h`.
- Firmware/MCU command helpers for EEPROM upload, RRO configuration, TX beamforming, RF register reads, thermal protection, fixed rate tables, and DFS background radar.
- Memory-mapped register macros from the local driver headers for MAC, RRO, reset, LED, AFE, and interrupt programming.

## Integration points

- Called by bus-specific probe code after `struct mt7996_dev` allocation, and called by removal paths for cleanup.
- Exposes device capabilities to mac80211 through `hw->wiphy`, including MLO, multi-radio interface combinations, HE/EHT capabilities, beacon/offload features, and regulatory notifier.
- Feeds firmware through MCU APIs during init, deferred init, RRO setup, thermal updates, TX beamforming setup, and regulatory changes.
- Integrates WED/NPU acceleration by selecting queue resources, RRO modes, address tables, HIF2 interrupt masks, and NPU address notifications.
- Provides thermal and hwmon sysfs integration rooted at each PHY wiphy device.
- Initializes work consumed by `mac.c` reset, dump, station rate-control, RRO, and watchdog paths.

## Risks

- Registration has many partially initialized stages; failures after DMA/MCU/RRO allocation depend on upper-layer cleanup paths to avoid leaks or dangling coherent memory.
- RRO initialization has several hardware-variant branches. Incorrect mode detection can program incompatible address table layouts or interrupt masks.
- `mt7996_wed_rro_free()` uses explicit coherent frees even though allocations are `dmam_alloc_coherent`; any future ownership change must keep lifetime rules consistent.
- Thermal threshold validation assumes `temp1_max` remains at least 10 degrees above `temp1_crit`; user writes outside this relationship are rejected, but concurrent firmware thermal state still depends on MCU command success after mutex release.
- Wiphy capabilities are derived from EEPROM, chain masks, chip IDs, and current channel width; wrong EEPROM parsing or chainmask shifts can advertise unsupported NSS/beamforming/EHT features.
- Deferred `init_work` means some firmware configuration happens after registration; userspace-visible operations during that window depend on callers flushing or tolerating incomplete setup.

## Test/build signals

- Compile coverage should include `CONFIG_HWMON`, `CONFIG_MT76_LEDS`, `CONFIG_NET_MEDIATEK_SOC_WED`, `CONFIG_MT7996_NPU`, and `CONFIG_MAC80211_MESH` combinations because this file has meaningful conditional branches for each.
- Device probe should show successful mt76 registration, optional band1/band2 registration, debugfs and coredump registration, and no failed MCU/RRO/EERPOM init return.
- Runtime sysfs/hwmon signals: `temp1_input`, `temp1_crit`, `temp1_max`, `throttle1`, and per-band `cooling_deviceN` links should appear when supported.
- Regulatory changes should trigger TX power recomputation, DFS state reset, and radar detector reconfiguration without errors.
- RRO/WED accelerated setups should pass traffic after `mt7996_dma_rro_start()` and should not leak RRO pages after unregister.
