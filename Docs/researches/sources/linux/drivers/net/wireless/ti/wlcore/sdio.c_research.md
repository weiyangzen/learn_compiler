# Research: sources/linux/drivers/net/wireless/ti/wlcore/sdio.c

## Purpose

`sdio.c` is the SDIO bus glue for wlcore. It implements raw SDIO read/write/power/block-size operations, parses device-tree data, instantiates the chip-family platform device consumed by wlcore, and handles SDIO suspend behavior needed for WoWLAN.

## Important APIs and Data Structures

- `struct wl12xx_sdio_glue` stores the parent SDIO device and child wlcore platform device.
- `sdio_ops` is a `struct wl1271_if_operations` with `.read`, `.write`, `.power`, and `.set_block_size` callbacks.
- `wl1271_devices` matches TI WL1271 SDIO function IDs.
- OF match data maps compatible strings such as `ti,wl1271`, `ti,wl1283`, and `ti,wl1837` to `struct wilink_family_data` with firmware/NVS names.
- Driver entry is `wl1271_sdio_driver`, registered through `module_sdio_driver()`.

## Control Flow

- `wl1271_probe()` accepts only SDIO function number `0x02`, allocates platform data and glue, installs `sdio_ops`, sets SDIO card quirks for FN0 ELP access and block mode behavior, parses OF IRQ/family/clock data, checks host PM caps, and stores glue as SDIO driver data.
- It identifies wl18xx versus wl12xx by SDIO revision because both report the same device ID, allocates a platform device named by family, attaches IRQ and optional wake IRQ resources, attaches platform data, and registers the platform device.
- Raw reads and writes claim the SDIO host, use CMD52 for `HW_ACCESS_ELP_CTRL_REG`, and CMD53 block or memcpy operations for other addresses. Optional `dump` prints hex dumps.
- Power-on resumes the SDIO card, claims host, hardware-resets the card, and enables the SDIO function. Power-off disables the function and releases runtime PM on the card.
- Suspend checks `wl->wow_enabled`; if WoWLAN is active, it requires `MMC_PM_KEEP_POWER` and asks the SDIO host to keep card power during suspend.
- Remove balances the probe-time runtime PM decrement and unregisters the child platform device.

## Dependencies

- Linux SDIO/MMC APIs: `sdio_claim_host`, `sdio_f0_readb`, `sdio_readsb`, `sdio_memcpy_fromio`, `sdio_writesb`, `sdio_enable_func`, `sdio_disable_func`, host PM capability APIs, and MMC reset/quirks.
- Device tree APIs: OF match, IRQ parsing, clock-frequency properties.
- wlcore platform contract: `struct wlcore_platdev_data`, `struct wl1271_if_operations`, `wilink_family_data`, and platform IRQ resources consumed by `main.c`.
- Runtime PM on the MMC card device.

## Integration Points

- The child platform device causes the wl12xx/wl18xx platform driver to allocate/configure `struct wl1271` and call `wlcore_probe()`.
- The `sdio_ops` callbacks are used by wlcore IO helpers for all bus transactions and power sequencing.
- SDIO suspend observes `wl->wow_enabled`, which is set by wlcore mac80211 suspend handling in `main.c`.

## Risks

- The function-number filter is strict; nonstandard platform descriptions exposing WLAN on a different function will not bind.
- CMD52 handling for the ELP register is special; using normal CMD53 for it could break wake/sleep behavior.
- Runtime PM is split between SDIO function/card and wlcore platform device; imbalance can leave the card powered or inaccessible.
- The wl18xx family detection by SDIO revision is a hardware workaround; incorrect revisions could instantiate the wrong platform device.
- Probe has multiple platform-device setup failure paths; resource ownership must remain paired with devm allocations and `platform_device_put()`.

## Test and Build Signals

- Build signals require `CONFIG_MMC`, SDIO, OF variants, and wlcore headers to expose the bus ops contract.
- Runtime signals include SDIO probe on function 2, child platform device creation, successful wlcore firmware boot over SDIO, suspend with/without `MMC_PM_KEEP_POWER`, and optional hex dump output when `dump=1`.
- Regression tests should include WoWLAN suspend on hosts with and without keep-power support, ELP wake writes, block-size setup, and wl12xx versus wl18xx DT compatibles.
