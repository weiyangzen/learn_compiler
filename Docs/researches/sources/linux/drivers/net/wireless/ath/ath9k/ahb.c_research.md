# Research: sources/linux/drivers/net/wireless/ath/ath9k/ahb.c

## Purpose

This file implements ath9k platform/AHB bus support for device-tree based SoCs with integrated Atheros/QCA WiFi MACs. It registers a Linux `platform_driver`, matches compatible strings to ath9k device ids, maps MMIO resources, requests the IRQ, allocates mac80211 hardware state, and delegates hardware initialization/deinitialization to the shared ath9k core.

## Important APIs/Data Structures

- `ath9k_of_match_table` maps device-tree compatible strings such as `qca,ar9130-wifi`, `qca,ar9330-wifi`, `qca,ar9340-wifi`, `qca,qca9530-wifi`, `qca,qca9550-wifi`, and `qca,qca9560-wifi` to AR/QCA device ids.
- `ath_ahb_bus_ops` provides `ATH_AHB` bus identity plus cache-size and EEPROM-read callbacks to shared ath9k code.
- `ath_ahb_probe()` performs platform resource setup, mac80211 allocation, IRQ registration, and `ath9k_init_device()` handoff.
- `ath_ahb_remove()` tears down the initialized device, IRQ, and mac80211 allocation.
- `ath_ahb_init()` and `ath_ahb_exit()` register and unregister the platform driver.

## Control Flow

On module or built-in initialization, `ath_ahb_init()` registers `ath_ahb_driver`. When a matching device-tree platform device appears, `ath_ahb_probe()` maps resource 0 with `devm_platform_ioremap_resource()`, obtains IRQ 0 with `platform_get_irq()`, fills channel context operations, allocates an `ieee80211_hw` with `ath9k_ops`, stores the device pointer with `platform_set_drvdata()`, initializes `struct ath_softc`, requests the shared IRQ using `ath_isr`, obtains the matched device id through `of_device_get_match_data()`, and calls `ath9k_init_device()`.

If initialization fails after IRQ registration, the probe path frees the IRQ and then frees the mac80211 hardware object. On removal, `ath_ahb_remove()` retrieves the `ieee80211_hw`, calls `ath9k_deinit_device()`, frees the IRQ, and releases `ieee80211_hw`.

## Dependencies

This file includes Linux module, platform device, Open Firmware, netlink wireless, and module device-table headers, plus `ath9k.h`. It depends on mac80211 allocation/free APIs, platform resource APIs, device-tree matching, shared ath9k functions (`ath9k_fill_chanctx_ops()`, `ath9k_init_device()`, `ath9k_deinit_device()`, `ath9k_hw_name()`), interrupt handler `ath_isr`, and device id constants defined elsewhere in ath9k.

## Integration Points

The file is compiled only when `CONFIG_ATH9K_AHB` is enabled. It integrates SoC platform devices with the same shared ath9k core used by other buses through `struct ath_bus_ops`. The `eeprom_read` operation deliberately reports that EEPROM data must be supplied externally, so platform data, device-tree properties, or other shared initialization paths must provide calibration data for these SoC devices.

## Risks

- A missing or mismatched device-tree compatible string prevents probe entirely or selects the wrong device id.
- `ath_ahb_eeprom_read()` always fails, so platforms must provide EEPROM/calibration data through another route or hardware initialization will fail later.
- IRQ setup occurs before `ath9k_init_device()`, so failure paths must preserve ordering and free the IRQ exactly once.
- The IRQ is requested with `IRQF_SHARED`; interrupt handling must tolerate sharing with other devices.
- `mem` is devm-managed but `ieee80211_hw` and IRQ registration are manually managed, creating mixed lifetime responsibilities.

## Test/Build Signals

Build signals require `CONFIG_ATH9K=y/m`, `CONFIG_ATH9K_AHB=y`, and `CONFIG_OF`. Runtime signals include platform driver registration, OF match success, MMIO mapping, valid IRQ retrieval, successful `request_irq()`, successful `ath9k_init_device()`, a `wiphy_info()` line reporting hardware name, MMIO address, and IRQ, and clean removal with no leaked IRQ or mac80211 hardware state.
