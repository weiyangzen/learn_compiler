# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/hw.c

## Purpose
This file defines Wi-Fi 7 hardware selection and mac80211 integration for ath12k. It maps hardware revisions to parameter tables, supplies chip-specific hardware ops, ring masks, CE remap data, firmware/QMI/MHI/WMI settings, and installs a Wi-Fi 7 `ieee80211_ops` table with a custom TX function.

## Important APIs/data structures
`qcn9274_ops`, `wcn7850_ops`, and `qcc2072_ops` implement hardware callbacks for pdev/mac/ring mapping, RXDMA ring selection, TX completion ring recognition, ring selector choice, and frame link-agnostic classification. `ath12k_wifi7_hw_ring_mask_*` tables map interrupt groups to TX/RX/monitor/REO/WBM rings. `ath12k_wifi7_hw_params[]` is the central hardware matrix for QCN9274, WCN7850, QCC2072, IPQ5332, and IPQ5424 variants.

`ath12k_wifi7_mac_op_tx()` is the custom transmit entry point. `ath12k_ops_wifi7` binds it together with common ath12k mac80211 operations. `ath12k_wifi7_hw_init()` selects a matching hardware params row from `ab->hw_rev`, sets `ab->ath12k_ops`, initializes Wi-Fi 7 HAL state, and logs the chosen hardware name.

## Control flow
Hardware init scans `ath12k_wifi7_hw_params[]` for `ab->hw_rev`; if none matches, it returns `-EINVAL`. On success it attaches params and mac80211 ops, then calls `ath12k_wifi7_hal_init()`.

TX control starts by rejecting monitor-vdev TX, deriving an MLO link ID, locating the link vif/radio, populating `ATH12K_SKB_CB`, and routing management frames through `ath12k_mac_mgmt_tx()`. Data frames either transmit on one link via `ath12k_wifi7_dp_tx()` or, for multicast MLO cases, clone the skb per active link, update link addresses/key state, and transmit each copy with a common multicast GSN.

## Dependencies
The file includes many ath12k subsystem headers from the local tree: debug, core, CE, hardware, MHI, DP RX/TX, peer, WMI, WOW, debugfs, testmode, and HAL. It relies on mac80211/cfg80211 types and helpers, RCU, spinlocks, skb helpers, atomic counters, and hardware-specific CE/MHI/WMI symbols declared in other wifi7 files.

## Integration points
`pci.c` sets `ab->hw_rev` and calls `ath12k_wifi7_hw_init()`. Selected params point to MHI configs from `mhi.c`, WMI init functions from `wmi.c`, CE configs from wifi7 CE code, HAL ops initialized by wifi7 HAL code, and firmware directories. The TX function integrates mac80211 TX with ath12k DP TX and MLO peer/key lookup.

## Risks
Hardware params are high blast-radius configuration: incorrect firmware directory, ring mask, CE mapping, MHI config, or feature flag can break probe or runtime traffic. The MLO multicast TX path clones skbs per link and has several early-drop paths; missing peer/key state or copy allocation failures can cause link-specific loss. Lock ordering around DP peer lookup should remain consistent with common ath12k peer code.

## Test/build signals
Build validates references to hardware params, ops, and mac80211 callbacks. Runtime validation requires PCI probe for each supported hw_rev, firmware load/QMI boot, interface creation for supported modes, unicast TX/RX, MLO link selection, multicast MLO fanout, management TX, suspend/WOW paths for supported chips, and monitor mode where enabled.
