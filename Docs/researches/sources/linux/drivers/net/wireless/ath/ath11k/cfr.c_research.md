# Research: sources/linux/drivers/net/wireless/ath/ath11k/cfr.c

## Purpose
`cfr.c` implements Channel Frequency Response capture support. It configures a direct-buffer ring for CFR DMA data, correlates DMA buffer release events with WMI peer CFR TX capture events, emits CSI/CFR records to userspace through relayfs/debugfs, and manages per-peer or unassociated-peer CFR enablement.

## Important APIs and data structures
- `ath11k_cfr_init()` and `ath11k_cfr_deinit()` allocate/free per-radio CFR direct-buffer rings, lookup tables, locks, relay files, and debugfs controls.
- `ath11k_process_cfr_capture_event()` consumes WMI peer capture metadata and correlates it with DBR data by buffer address and PPDU id.
- `ath11k_cfr_process_data()` handles DBR payloads, parses `struct ath11k_cfr_dma_hdr`, calculates tone count, and stores pending data in the LUT.
- `ath11k_cfr_send_peer_cfr_capture_cmd()` validates user/mac80211 CFR settings and sends WMI peer capture configuration.
- Debugfs handlers expose `enable_cfr`, `cfr_unassoc`, and relay output `cfr_capture`.
- `ath11k_cfr_get_dbring()` exposes the CFR ring to DBR event dispatch only when CFR is enabled.

## Control flow
Initialization first checks firmware service support and hardware CFR support. For each radio with direct-buffer capability, it initializes locks/IDR, allocates a bounded LUT, sets up a DBR SRNG, configures DBR handler parameters, fills buffers, sends WMI DMA ring config, and registers debugfs/relay files. At runtime, DBR release events call the CFR data handler through `dbring.c`; WMI capture events call `ath11k_process_cfr_capture_event()`. Each side marks its LUT entry and `ath11k_cfr_correlate_and_relay()` releases data only when both events are present and PPDU IDs match. Released data is written as a CFR header, payload, and end magic; the held DBR buffer is then replenished.

## Dependencies
This file depends on `core.h`, `debug.h`, relayfs, debugfs, WMI CFR capture definitions, direct-buffer ring helpers, DMA buffer release metadata, and ath11k station/vdev state. It relies on `ab->hw_params.cfr_support`, `cfr_stream_buf_size`, and `cfr_num_stream_bufs` from hardware params, plus WMI service bit `WMI_TLV_SERVICE_CFR_CAPTURE_SUPPORT`.

## Integration points
`core.c` initializes CFR after spectral support and deinitializes it before spectral/thermal/mac teardown. `dbring.c` calls `ath11k_cfr_get_dbring()` and invokes the configured CFR handler for `WMI_DIRECT_BUF_CFR` release events. WMI event parsing supplies `ath11k_cfr_peer_tx_param` to `ath11k_process_cfr_capture_event()`. MAC/peer paths can update CFR phymode and unassociated peer pools.

## Risks
The correlation path holds DBR buffers until matching TX events arrive; missed TX events can exhaust buffers unless pending DBR cleanup catches them. LUT indexing uses DBR buffer ids and must stay within `lut_num`; direct-buffer capabilities larger than `CFR_MAX_LUT_ENTRIES` are truncated. Input parsing for `cfr_unassoc` is strict and user-facing. CFR data length is derived from DMA header tone and chain fields, so malformed firmware data can lead to rejected captures or length mismatches. Relay/debugfs resources are per-radio and must be torn down only for enabled CFR instances.

## Test/build signals
Build coverage requires `CONFIG_ATH11K_CFR`; the header provides stubs otherwise. Runtime signals include creation of `enable_cfr`, `cfr_unassoc`, and `cfr_capture` debugfs entries, successful WMI CFR enable commands, increasing DBR/TX/release counters under traffic, and no persistent `lut failure`, invalid tone, or peer power-save failure warnings.
