# Research: sources/linux/drivers/net/ethernet/sfc/siena/ptp.c

## Purpose
`ptp.c` implements hardware timestamping and Precision Time Protocol support for sfc_siena. It manages firmware-assisted PTP enablement, PHC registration, timestamp conversion, host/NIC synchronization, PTP packet TX/RX handling, PTP event assembly, PPS notifications, and datapath timestamp attachment.

## Important APIs/Data Structures
- `struct efx_ptp_data` is the main state object: PTP channel, RX/TX queues, event lists, workqueues, filters, timestamp config, mode, conversion functions, sync/correction metadata, PHC, PPS work, stats, and MCDI transmit buffer.
- `struct efx_ptp_match` stores packet match keys and expiry in `skb->cb`.
- `struct efx_ptp_event_rx` stores MC receive timestamp events until matching packets arrive.
- `struct efx_ptp_timeset` stores host/NIC synchronization samples.
- Public APIs include `efx_siena_ptp_defer_probe_with_channel()`, `efx_siena_ptp_channel()`, timestamp config/info getters/setters, `efx_siena_ptp_is_ptp_tx()`, `efx_siena_ptp_tx()`, `efx_siena_ptp_change_mode()`, `efx_siena_ptp_event()`, `efx_siena_time_sync_event()`, `__efx_siena_rx_skb_attach_timestamp()`, datapath start/stop, and TX timestamp conversion.
- `efx_phc_clock_info` supplies PHC callbacks for adjust frequency/time, get/set time, and PPS enable.

## Control Flow
Probe is deferred by first sending a PTP disable command; success installs an extra PTP channel type. PTP channel probe allocates `efx_ptp_data`, a small coherent sync buffer, workqueues, RX/TX queues, event pool, conversion functions from firmware attributes, timestamp corrections, and optionally registers a PHC on the primary function.

Mode changes call stop/start as needed, install multicast filters for PTP event/general UDP ports, enable firmware PTP mode, and perform baseline host/NIC synchronization. Synchronization starts an MCDI PTP synchronize request, waits for the MC ready flag in DMA memory, repeatedly writes host time to MC-visible memory, collects timesets, rejects bad windows, and records the PPS host time.

TX PTP packets are queued to a worker. Depending on capability, the worker either sends via a timestamped TX queue or through `MC_CMD_PTP_OP_TRANSMIT` and attaches the returned timestamp. RX PTP packets are intercepted by the PTP channel, parsed for version/UUID/sequence, queued, and matched later with MC PTP RX events. Inline timestamp-capable hardware instead attaches RX timestamps in the normal RX delivery path using sync-event major/minor reconstruction.

PTP event handling assembles fragmented MCDI events, dispatches RX/fault/PPS event types, queues received timestamp events, or schedules PPS work. Datapath stop temporarily disables sync events and stops PTP; datapath start restarts PTP and re-enables sync events.

## Dependencies
- Includes Linux IP/UDP/time/PPS/PTP clock headers and local `mcdi`, `io`, `farch_regs`, `tx`, and `nic` headers.
- Uses MCDI PTP commands for attributes, corrections, enable/disable, synchronize, transmit, status, adjust, and read time.
- Uses filter helpers to steer PTP multicast UDP traffic to the PTP channel.
- Uses `efx_enqueue_skb()`, checksum helpers, SKB queues, workqueues, and kernel PHC/PPS APIs.

## Integration Points
- TX path calls `efx_siena_ptp_is_ptp_tx()` and `efx_siena_ptp_tx()` for eligible UDP/319 packets.
- RX path calls `efx_rx_skb_attach_timestamp()` from `ptp.h`; PTP channel `receive_skb` intercepts PTP traffic.
- Event processing passes PTP MCDI events to `efx_siena_ptp_event()` and time-sync events to `efx_siena_time_sync_event()`.
- Ettool timestamp info/config and PTP stats are provided through exported functions.
- NIC type hooks provide PTP time writes and sync-event timestamping configuration.

## Risks
- MC event timestamping depends on matching packet/event UUID and sequence within `PKT_EVENT_LIFETIME_MS`; timeouts deliver packets without timestamps.
- Event fragmentation errors set `reset_required` and restart PTP asynchronously.
- Inline timestamp reconstruction depends on recent sync events and tolerance windows; missing sync events can suppress timestamps.
- Workqueue paths protect the fast path from MCDI latency but introduce queueing and lifetime complexity.
- Only the primary function registers PHC; secondary functions depend on primary PHC availability for ethtool info.
- PTP uses `skb->cb`, so callers must not need prior control-block contents after handing to PTP.

## Test/Build Signals
- Build validates kernel PHC/PPS and MCDI PTP protocol structures.
- Runtime signals include successful PTP probe, PHC registration, hardware timestamp config via ethtool, PTP TX/RX timestamps, PPS event delivery, increasing PTP stats, and clean behavior across datapath stop/start and reset.
