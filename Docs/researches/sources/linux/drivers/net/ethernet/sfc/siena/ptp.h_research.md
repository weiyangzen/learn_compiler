# Research: sources/linux/drivers/net/ethernet/sfc/siena/ptp.h

## Purpose
`ptp.h` declares the PTP and hardware timestamping interface used by the Siena driver. It connects netdev/ethtool timestamp configuration, TX/RX datapaths, event handling, and datapath lifecycle to `ptp.c`.

## Important APIs/Data Structures
- Probe/lifecycle declarations: `efx_siena_ptp_defer_probe_with_channel()`, `efx_siena_ptp_start_datapath()`, and `efx_siena_ptp_stop_datapath()`.
- Query/config declarations: `efx_siena_ptp_channel()`, timestamp config getters/setters, timestamp info, `efx_siena_ptp_get_mode()`, and `efx_siena_ptp_change_mode()`.
- Datapath declarations: `efx_siena_ptp_is_ptp_tx()`, `efx_siena_ptp_tx()`, `efx_siena_ptp_use_mac_tx_timestamps()`, and `efx_siena_ptp_nic_to_kernel_time()`.
- Event declarations: `efx_siena_ptp_event()`, `efx_siena_time_sync_event()`, and RX timestamp attachment.
- `efx_rx_skb_attach_timestamp()` inline checks `channel->sync_events_state == SYNC_EVENTS_VALID` before calling the heavier timestamp attach function.

## Control Flow
Most control flow is implemented in `ptp.c`. The notable inline control flow is the RX timestamp fast-path guard: normal RX delivery only attempts timestamp conversion when the channel has valid synchronization event state.

## Dependencies
- Includes Linux timestamping definitions through `<linux/net_tstamp.h>`.
- Includes `net_driver.h` for `struct efx_nic`, `struct efx_channel`, `struct efx_tx_queue`, and sync-event state.
- Forward declares `struct kernel_ethtool_ts_info`.

## Integration Points
- `nic_common.h` includes this header so RX and queue code can access PTP timestamp helpers.
- TX code uses the PTP TX classification and transmission declarations.
- Event code uses PTP event and time-sync event entry points.
- Ettool operations use timestamp config/info functions and PTP stats descriptors.

## Risks
- Including `net_driver.h` and being included by `nic_common.h` creates tight header coupling; signature changes can cascade widely.
- The inline timestamp guard assumes sync-event state transitions are managed correctly by `ptp.c` and NIC-type sync-event hooks.
- Callers must handle `-EOPNOTSUPP` when PTP data is absent.

## Test/Build Signals
- Build success validates prototypes across TX, RX, event, ethtool, and NIC lifecycle code.
- Runtime signals include timestamp config commands, PTP TX interception, RX timestamp attachment when sync events are valid, and datapath start/stop behavior.
