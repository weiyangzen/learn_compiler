# Research: sources/linux/drivers/net/ethernet/sfc/ptp.c

## Purpose
This file implements Precision Time Protocol and hardware timestamp support for SFC NICs. It manages firmware PTP enablement, PHC registration, time synchronization between host and NIC, timestamp conversion/correction, PTP packet TX/RX handling, filters, PPS events, and ethtool timestamp configuration.

## Important APIs/Data Structures
- `struct efx_ptp_data` is the main PTP state: queues, workqueues, filters, timestamp config, conversion callbacks, correction values, event fragments, PHC/PPS state, synchronization buffer, stats, and TX method.
- `struct efx_ptp_timeset`, `struct efx_ptp_match`, and `struct efx_ptp_rxfilter` represent MC synchronization samples, queued packet match state, and installed PTP receive filters.
- Public APIs include `efx_ptp_probe()`, `efx_ptp_remove()`, `efx_ptp_change_mode()`, `efx_ptp_set_ts_config()`, `efx_ptp_get_ts_info()`, `efx_ptp_tx()`, `efx_ptp_event()`, `efx_time_sync_event()`, and RX timestamp attachment helpers.
- PHC callbacks `efx_phc_adjfine()`, `efx_phc_adjtime()`, `efx_phc_gettime()`, `efx_phc_settime()`, and `efx_phc_enable()` implement Linux PTP clock operations through MCDI.

## Control Flow
Probe allocates PTP state, allocates a DMA synchronization flag, creates workqueues, chooses queue-based or MC-based TX, initializes filters/config, fetches NIC time format attributes and timestamp corrections, and registers a PHC on primary functions. Deferred channel probing installs a PTP extra-channel type only if firmware accepts `PTP_OP_DISABLE`.

Enabling PTP inserts multicast filters, sends `PTP_OP_ENABLE`, resets event assembly state, and performs baseline host/NIC synchronization when timestamp mode changes. Synchronization starts an asynchronous MCDI operation, waits for the MC to signal readiness through the DMA flag, repeatedly writes host time to NIC memory, finishes the RPC, validates time windows, and derives PPS host time.

TX packets are queued to a workqueue. Depending on hardware capability, they are either transmitted through a timestamped TX queue or copied into an MCDI `PTP_OP_TRANSMIT` command; both paths install unicast return filters after timestamp-sensitive work. RX PTP packets are queued until matching events or timeout, while general PTP packets are delivered in order. MAC timestamp-capable RX attaches timestamps from packet prefixes by combining minor prefix time with the latest sync event major time.

## Dependencies
The implementation depends on Linux PTP/PPS APIs, skb and UDP/IP parsing, workqueues, MCDI PTP commands, SFC filter insertion/removal, TX enqueue helpers, NIC-type PTP callbacks, and timestamp format details returned by firmware attributes.

## Integration Points
`ptp.h` exposes the public interface to TX/RX, ethtool, event, and datapath lifecycle code. `net_driver.h` channel type hooks integrate PTP as an extra channel. Ettool timestamp operations call the get/set config functions. Event processing dispatches PTP and time-sync events here. TX paths call `efx_ptp_is_ptp_tx()` and `efx_ptp_tx()` for eligible event packets.

## Risks
PTP correctness depends on timely workqueue execution, valid firmware timestamp corrections, and frequent sync events. The RX/event matching path intentionally preserves packet ordering but can deliver packets without timestamps on timeout. Event fragmentation errors trigger a PTP reset. Unicast filter cleanup is time-based and must avoid leaking filter entries. PHC operations rely on MCDI availability and clamp frequency adjustment to `MAX_PPB`.

## Test/Build Signals
Build needs PTP clock, PPS, networking timestamp, and SFC MCDI support. Runtime signals include `ethtool -T` timestamp capabilities, `SIOCSHWTSTAMP`/netlink timestamp config, PHC registration on primary functions, `ptp4l` synchronization, TX and RX hardware timestamps, PPS enable events, multicast/unicast filter insertion and expiry, time-sync event handling, and clean PTP stop/remove on datapath restart.
