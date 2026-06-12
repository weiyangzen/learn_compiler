# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt792x_core.c

## Purpose
This file provides shared MT792x mac80211 glue, PM ownership control, firmware loading, ethtool stats, interface/channel-context management, TSF access, TX dispatch, wiphy initialization, and MAC address-list setup.

## Important APIs/Data Structures
Important exports include `mt792x_tx()`, `mt792x_stop()`, `mt792x_remove_interface()`, `mt792x_conf_tx()`, `mt792x_get_stats()`, `mt792x_get_tsf()`, `mt792x_set_tsf()`, `mt792x_tx_worker()`, ROC/CSA timers, `mt792x_flush()`, channel-context assignment helpers, ethtool stats helpers, `mt792x_init_wiphy()`, `mt792x_get_mac80211_ops()`, `mt792x_init_wcid()`, PM ownership functions, `mt792x_load_firmware()`, and `mt792x_config_mac_addr_list()`.

## Control Flow
TX selects the appropriate WCID from station/link/vif state, fixes MLO frame addresses for per-link transmission, tries to wake the device, and either sends immediately or queues under PM. Stop cancels work and disables MAC when relevant. Wiphy initialization configures interface limits, scan/ROC capabilities, offloads, flags, private data sizes, and aggregation limits based on EHT state and firmware CNM capability. Firmware capability probing reads a feature tag from the firmware trailer before cloning or disabling mac80211 ops. PM helpers serialize driver/firmware ownership transitions and trigger reset on failure.

## Dependencies
It depends on mac80211/cfg80211, mt76 connac PM/MCU/firmware helpers, page-pool ethtool helpers, MT792x MAC/DMA functions, and firmware files named in `mt792x.h`.

## Integration Points
Chip-specific drivers call these helpers from their mac80211 ops and probe paths. Firmware loading is reused by multiple transports. PM ownership wrappers dispatch through the transport-specific `hif_ops`.

## Risks
MLO link dereferences require correct RCU/lock context. Firmware trailer parsing assumes the release-info layout. PM ownership failures schedule resets, so call sites must tolerate asynchronous recovery. Wiphy capability changes affect user-visible supported interface combinations.

## Test/Build Signals
Build signals are exported symbol resolution across MT792x chips. Runtime signals include successful firmware capability parsing, correct interface-combination reporting, functional TX under PM, valid ethtool stats lengths, and stable driver/firmware ownership transitions.
