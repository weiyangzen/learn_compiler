# Research: sources/linux/drivers/net/wireless/silabs/wfx/main.c

## Purpose
`main.c` owns WFX module registration, common device allocation, mac80211 hardware capability setup, firmware/PDS probe sequence, MAC address setup, debugfs initialization, and release.

## Important APIs/Data Structures
Public APIs include `wfx_init_common()`, `wfx_probe()`, `wfx_release()`, `wfx_api_older_than()`, and `wfx_send_pds()`. It defines rates, channels, HT capabilities, interface combinations, WoWLAN support, and the `ieee80211_ops` table.

## Control Flow
Transport probe calls `wfx_init_common()` then `wfx_probe()`. Probe creates the BH workqueue, initializes firmware with `wfx_init_device()`, polls for startup, validates API/security mode, sends PDS, subscribes IRQs, enables multi-TX confirmations, configures operational power mode, derives MAC addresses, registers mac80211 hardware, and initializes debugfs. Module init registers SPI and/or SDIO drivers.

## Dependencies
It depends on module, OF, GPIO, firmware, mac80211, SPI/SDIO transport declarations, `fwio`, `hwio`, BH, station, key, scan, debug, data TX, and MIB helpers.

## Integration Points
This file ties transport drivers to the shared core and ties the shared core to mac80211.

## Risks
Probe error unwinding must unsubscribe IRQs, unregister mac80211, flush BH, and destroy the workqueue in correct order. PDS is hardware-specific; missing or malformed PDS can make RF behavior unstable. Secure-link enforced firmware is unsupported.

## Test/Build Signals
Signals include module load/unload, SPI/SDIO driver registration, firmware version log, MAC address log, successful `ieee80211_register_hw()`, debugfs creation, and clean release.
