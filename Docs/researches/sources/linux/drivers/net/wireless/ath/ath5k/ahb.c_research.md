# Research: sources/linux/drivers/net/wireless/ath/ath5k/ahb.c

## Purpose
`ahb.c` implements the ath5k platform/AHB bus backend for AR231x/ATH25 WiSoC devices. It maps device registers, reads board-provided EEPROM and MAC data, enables platform-specific WLAN access bits, initializes ath5k hardware, and tears the device down on removal.

## Important APIs/Data Structures
- `ath5k_ahb_read_cachesize()` reports cache line size in 4-byte words for bus DMA behavior.
- `ath5k_ahb_eeprom_read()` reads EEPROM words from `struct ar231x_board_config` platform data.
- `ath5k_hw_read_srev()` stores the board-provided device ID as the MAC silicon revision.
- `ath5k_ahb_eeprom_read_mac()` chooses `wlan0_mac` or `wlan1_mac` based on platform device ID.
- `static const struct ath_bus_ops ath_ahb_bus_ops` wires AHB cache, EEPROM, and MAC readers into common ath5k attach code.
- `ath_ahb_probe()` and `ath_ahb_remove()` are the platform driver probe/remove callbacks for `"ar231x-wmac"`.

## Control Flow
Probe validates platform data, maps the memory resource, fetches IRQ, allocates `ieee80211_hw`, fills `struct ath5k_hw`, and enables WMAC access according to silicon generation. AR2315-or-newer devices enable AHB arbitration and byteswap bits, while older AR5312-style devices enable WLAN0/WLAN1 DMA access and may set a 2 GHz override for dual-band boards. It then calls `ath5k_init_ah()` with AHB bus ops and stores the hw pointer as driver data. Remove disables the same platform access bits, calls `ath5k_deinit_ah()`, unmaps MMIO, and frees the mac80211 hardware object.

## Dependencies
- Includes platform, module, nl80211, ethernet, and `ath25_platform.h` headers plus ath5k `ath5k.h`, `debug.h`, `base.h`, and `reg.h`.
- Depends on AR231x board config platform data, memory and IRQ resources, platform device IDs, and SoC registers such as `AR5K_AR2315_AHB_ARB_CTL`, `AR5K_AR2315_BYTESWAP`, and `AR5K_AR5312_ENABLE`.
- Integrates with mac80211 allocation through `ieee80211_alloc_hw()` and common ath5k init/deinit through `ath5k_init_ah()` and `ath5k_deinit_ah()`.

## Integration Points
- Registered as a `platform_driver` named `"ar231x-wmac"` via `module_platform_driver()`.
- Provides bus operations consumed by common ath5k EEPROM, reset, DMA, and attach paths.
- Uses board-config MAC addresses and radio EEPROM contents supplied by platform firmware/boot code.

## Risks
- Platform data is mandatory; missing or malformed `ar231x_board_config` prevents attach or can make EEPROM/MAC reads invalid.
- The EEPROM bounds check compares a shifted `u16 *` pointer against a buffer end derived from board config memory; off-by-one or bad platform buffers can affect calibration data reads.
- Direct SoC register access uses fixed physical addresses cast to `__iomem`; this is highly platform-specific.
- Probe error unwinding must keep MMIO, hw allocation, and platform enable bits balanced.

## Test/Build Signals
- Build coverage requires `CONFIG_ATH5K_AHB=y` with `ATH25`.
- Runtime probe should log clean attach for `"ar231x-wmac"` devices with memory and IRQ resources.
- Removal/unload should disable WLAN access bits and complete without leaked mappings or mac80211 hardware objects.
