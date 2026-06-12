# Research: sources/linux/drivers/net/ethernet/sfc/ptp.h

## Purpose
This header declares the SFC PTP and hardware timestamping interface used by the rest of the driver. It hides `struct efx_ptp_data` internals while exposing lifecycle, configuration, TX/RX, event, stats, and timestamp conversion hooks.

## Important APIs/Data Structures
- Probe/lifecycle APIs include `efx_ptp_probe()`, `efx_ptp_defer_probe_with_channel()`, `efx_ptp_update_channel()`, `efx_ptp_remove()`, `efx_ptp_start_datapath()`, and `efx_ptp_stop_datapath()`.
- Timestamp configuration APIs include `efx_ptp_set_ts_config()`, `efx_ptp_get_ts_config()`, and `efx_ptp_get_ts_info()`.
- Datapath APIs include `efx_ptp_is_ptp_tx()`, `efx_ptp_tx()`, `efx_ptp_event()`, `efx_time_sync_event()`, and `efx_rx_skb_attach_timestamp()`.
- Stats and conversion APIs include `efx_ptp_describe_stats()`, `efx_ptp_update_stats()`, `efx_ptp_use_mac_tx_timestamps()`, and `efx_ptp_nic_to_kernel_time()`.

## Control Flow
The header itself has no runtime flow. The inline `efx_rx_skb_attach_timestamp()` gates the full timestamp attachment call on `channel->sync_events_state == SYNC_EVENTS_VALID`, avoiding work when no reliable sync event has been received.

## Dependencies
It includes `linux/net_tstamp.h` and `net_driver.h` for timestamp configuration, skb, channel, and NIC types. It forward-declares `struct kernel_ethtool_ts_info`.

## Integration Points
TX code uses the PTP TX identification and handoff functions. RX delivery calls the timestamp attach helper. Event processing calls PTP event and time-sync handlers. Ettool and hwtstamp configuration paths call the config and info APIs. NIC startup/shutdown calls the datapath lifecycle functions.

## Risks
Callers must check PTP availability through return codes or `efx->ptp_data`; unsupported ports return `-EOPNOTSUPP`. The inline RX timestamp helper depends on channel sync-event state being maintained by event handling. TX timestamp conversion requires `efx->ptp_data` to remain valid through completion paths.

## Test/Build Signals
Compilation with `ptp.c` verifies declarations. Runtime signals include timestamp config get/set, RX timestamp attachment after sync events, PTP TX packet interception, stats exposure, datapath restart, and successful operation on hardware with and without MAC TX timestamp capability.
