# Research: sources/linux/drivers/net/wireless/ath/ath9k/init.c

## Purpose

`init.c` is the ath9k module and device initialization layer. It owns module parameters, global quirks, register access plumbing, DMA descriptor allocation, softc/hardware bring-up, mac80211 capability publication, and device teardown. It is the common initialization path used by bus frontends such as PCI and AHB.

## Important APIs and Data Structures

- `struct ath9k_eeprom_ctx` carries the asynchronous firmware EEPROM request completion and target `struct ath_hw`.
- Module parameters include `debug`, `nohwcrypt`, `blink`, `led_active_high`, `btcoex_enable`, `bt_ant_diversity`, `ps_enable`, `use_chanctx`, and `use_msi`.
- `ath_descdma_setup()` allocates coherent descriptor memory plus TX or RX buffer metadata and handles hardware that cannot fetch descriptors crossing 4 KiB boundaries.
- `ath9k_init_device()` is the exported common device bring-up entry used by bus drivers.
- `ath9k_deinit_device()` is the matching common teardown entry.
- `ath9k_set_hw_capab()` fills `struct ieee80211_hw` and `wiphy` capability fields, interface combinations, antenna masks, band tables, feature flags, queue counts, and data sizes.
- `ath9k_init_softc()` allocates and initializes `struct ath_hw`, binds `ath_common`, sets locks, tasklets, timers, work items, channel contexts, hardware ops, BT coexistence, channel/rate tables, and P2P/offchannel support.

## Control Flow

Module load calls `ath9k_init()`, which registers PCI first, then AHB, and applies DMI quirks such as disabling MSI on listed systems. A bus probe allocates `ieee80211_hw` and then calls `ath9k_init_device()`. That function calls `ath9k_init_softc()`, publishes mac80211 capabilities, initializes regulatory state, allocates TX and RX DMA resources, initializes TX power limits, registers the hardware with mac80211, initializes debugfs, applies regulatory hints, LEDs, and rfkill polling.

`ath9k_init_softc()` sets the hardware register operation callbacks, platform quirks, OF and nvmem EEPROM sources, user LED polarity, BT antenna diversity conditions, synchronization primitives, tasklets/work items, channel context state, cache-line size, hardware core initialization, TX queues, BT coexistence, channels/rates, crypto defaults, miscellaneous ANI/spectral state, and ASPM setup.

On failure, the code unwinds in reverse order through queue cleanup, `ath9k_hw_deinit()`, EEPROM release, skb release, RX cleanup, mac80211 unregister, and debug cleanup. On module unload, `ath9k_exit()` marks `is_ath9k_unloaded`, unregisters AHB and PCI, and logs unload.

## Dependencies

This file depends on Linux module, DMA, firmware, OF, nvmem, relay, DMI, cfg80211/mac80211, and radiotap APIs. Internal dependencies include `ath9k.h`, ath9k common channel/rate/crypto helpers, regulatory helpers, TX/RX setup, debugfs, LED/rfkill support, P2P/offchannel/channel-context code, BT coexistence setup, AHB/PCI bus registration, DFS detector setup, and hardware init/deinit functions.

## Integration Points

- Bus drivers call `ath9k_init_device()` and `ath9k_deinit_device()`.
- `ath_pci_init()`, `ath_pci_exit()`, `ath_ahb_init()`, and `ath_ahb_exit()` connect module lifetime to hardware buses.
- Register access callbacks are installed into `ah->reg_ops` and consumed by lower hardware code.
- `common->bus_ops` provides EEPROM read, cache-line read, bus type, and optional ASPM initialization.
- mac80211 sees the driver through `ieee80211_register_hw()` after `ath9k_set_hw_capab()` fills operation capabilities.
- OF/nvmem/firmware EEPROM paths influence hardware EEPROM flags before `ath9k_hw_init()`.

## Risks

- Descriptor allocation must preserve alignment and avoid 4 KiB boundary crossings on hardware without split transaction support; mistakes can corrupt DMA.
- EEPROM source selection changes `AH_USE_EEPROM` and swap flags, so OF/nvmem error handling affects whether hardware calibration data is valid.
- Capability publication is conditional on hardware caps, module parameters, and build options; mismatches can expose unsupported mac80211 operations.
- Error unwinding spans devm/dmam resources, explicit RX/TX cleanup, firmware references, and mac80211 registration state.
- DMI and platform quirks change MSI, PLL powersave, antenna diversity, GPIO, and PCIe workarounds; regressions can be device-specific.

## Test and Build Signals

Build coverage requires ath9k with PCI and/or AHB enabled and optional configs such as `CONFIG_ATH9K_CHANNEL_CONTEXT`, `CONFIG_ATH9K_BTCOEX_SUPPORT`, `CONFIG_ATH9K_PCOEM`, `CONFIG_MAC80211_LEDS`, and `CONFIG_ATH9K_DFS_CERTIFIED`. Runtime signals are successful module load, bus registration, `ieee80211_register_hw()` success, visible wiphy capabilities, EEPROM/nvmem logs, debugfs creation, RX/TX DMA allocation success, and clean unload without DMA, firmware, or IRQ lifetime warnings.
