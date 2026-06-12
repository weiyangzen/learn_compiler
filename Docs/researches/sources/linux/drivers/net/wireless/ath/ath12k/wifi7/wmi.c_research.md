# Research: sources/linux/drivers/net/wireless/ath/ath12k/wifi7/wmi.c

## Purpose
This file initializes Wi-Fi 7 WMI resource configuration arguments for QCN9274-class and WCN7850-class hardware. It translates hardware capabilities, radio count, service bits, and target constants into the resource limits and feature knobs sent to firmware during startup.

## Important APIs/data structures
`ath12k_wifi7_wmi_init_qcn9274()` fills `struct ath12k_wmi_resource_config_arg` using scalable values derived from `ab->num_radios`, `TARGET_NUM_VDEVS(ab)`, `ath12k_core_get_max_peers_per_radio()`, RF chain count, raw-mode flag, and service-map peer metadata support.

`ath12k_wifi7_wmi_init_wcn7850()` fills a smaller fixed-client-style config: four vdevs, sixteen peers, thirty-two TIDs, native Wi-Fi decap, limited GTK/beacon offload values, TDLS/WOW/filter entries, WCN7850 peer-map versioning, and peer metadata version based on service support or `dp_peer_meta_data_ver`.

## Control flow
Both functions are straight-line resource population routines with a few branches. QCN9274 switches RX decap mode based on `ATH12K_FLAG_RAW_MODE` and sets peer metadata to V1B if firmware advertises support. WCN7850 always uses native Wi-Fi decap and chooses peer metadata V1A when the V1A/V1B service bit is present, otherwise falling back to the firmware-provided DP peer metadata version.

## Dependencies
The file includes `../core.h` and wifi7 `wmi.h`. It depends on target resource macros, `struct ath12k_base`, `struct ath12k_wmi_resource_config_arg`, service-map bits, ath12k core helper functions, and Linux bit operations.

## Integration points
`hw.c` stores these functions in `ath12k_wifi7_hw_params[].wmi_init`, so the selected hardware profile drives the WMI resource configuration sent during firmware bring-up. The resulting config influences vdev/peer capacity, decap mode, beacon offload, TWT, EMA, TDLS, WOW, and peer metadata format used by datapath peer mapping.

## Risks
Incorrect resource counts can cause firmware startup failures or later WMI command rejections. QCN9274 resource values scale with radio count, so bad `ab->num_radios` or RF chain capability data has broad effects. WCN7850 fixed limits are conservative and may need updates for new firmware capabilities. Peer metadata version mismatches can break peer map/unmap interpretation.

## Test/build signals
Build validates target macros and struct field names. Runtime signals include successful WMI init, firmware acceptance of resource config, vdev/peer creation at expected limits, raw-mode decap behavior for QCN9274, and peer map/unmap operation with advertised metadata versions.
