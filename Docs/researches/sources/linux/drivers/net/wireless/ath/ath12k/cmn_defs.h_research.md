# Research: sources/linux/drivers/net/wireless/ath/ath12k/cmn_defs.h

## Purpose

`cmn_defs.h` centralizes small cross-module ath12k limits used by the multi-device and multi-link code paths. It defines maximum radio/device counts, scan-link accounting, total link capacity, and MU group count.

## Important APIs and Data Structures

The file exports only macros: `MAX_RADIOS`, `ATH12K_MAX_DEVICES`, `ATH12K_GROUP_MAX_RADIO`, `ATH12K_SCAN_MAX_LINKS`, `ATH12K_NUM_MAX_LINKS`, and `MAX_MU_GROUP_ID`. `ATH12K_NUM_MAX_LINKS` combines mac80211 MLD link capacity with ath12k scan links.

## Control Flow

There is no runtime control flow. The macros shape compile-time array sizes and bounds in structures such as `ath12k_hw_group`, `ath12k_vif`, and TX statistics arrays.

## Dependencies

The header includes `<net/mac80211.h>` for `IEEE80211_MLD_MAX_NUM_LINKS`. It is included by `core.h`, which spreads these limits into most ath12k modules.

## Integration Points

`MAX_RADIOS` sizes `ab->pdevs[]`, firmware pdev arrays, regulatory arrays, and per-device radio loops. `ATH12K_MAX_DEVICES` and `ATH12K_GROUP_MAX_RADIO` constrain hardware grouping and inter-device MLO. `ATH12K_NUM_MAX_LINKS` sizes per-vif link arrays that include regular MLD links and scan-only links. `MAX_MU_GROUP_ID` sizes MU group statistics in `struct ath12k_htt_tx_stats`.

## Risks

Changing these values affects many structure sizes and loop bounds. Raising limits may increase memory footprint and expose assumptions in firmware, QMI, mac80211 integration, or device-tree grouping. Lowering limits can truncate valid hardware group layouts. `ATH12K_NUM_MAX_LINKS` depends on mac80211's MLD limit and must be reviewed when upstream mac80211 changes link capacity.

## Test and Build Signals

Build failures would appear as array-size, bounds, or type errors in modules including `core.h`. Runtime validation requires multi-radio and multi-device bring-up, scan-link allocation, MLO operation, and TX statistics paths that use MU group arrays.
