# Research: sources/linux/drivers/net/wireless/ti/wlcore/rx.c

## Purpose

`rx.c` implements wlcore receive processing. It interprets firmware RX descriptors, reads aggregated RX buffers from device memory, converts metadata to mac80211 RX status, handles alignment quirks, diverts firmware logger packets, queues frames to the network stack, updates RX counters, and manages WoWLAN RX filters under `CONFIG_PM`.

## Important APIs and Data Structures

- `wlcore_rx(struct wl1271 *wl, struct wl_fw_status *status)` is the IRQ-driven RX entry point.
- `wl1271_rx_status()` fills `struct ieee80211_rx_status` from `struct wl1271_rx_descriptor`.
- `wl1271_rx_handle_data()` converts one firmware packet into an skb and queues it for deferred mac80211 delivery.
- `wl1271_rx_filter_enable()` and `wl1271_rx_filter_clear_all()` configure firmware RX data filters for WoWLAN.
- RX descriptors use `struct wl1271_rx_descriptor` from `rx.h`; buffer sizing uses firmware descriptor bitfields and quirks such as `WLCORE_QUIRK_RX_BLOCKSIZE_ALIGN`.

## Control Flow

- `wlcore_rx()` compares driver and firmware RX counters modulo `wl->num_rx_desc`, batches as many packet descriptors as fit in `wl->aggr_buf_size`, calls `wlcore_hw_prepare_read()`, and reads the aggregate buffer with `wlcore_read_data()`.
- Each packet in the aggregate buffer is parsed using descriptor-derived length and alignment state from chip-specific hardware ops. `wl1271_rx_handle_data()` validates packet length, rejects PLT data, handles logger packets by copying firmware logs, drops decrypt failures, allocates an skb, copies payload, adjusts padding, fills status, sets checksum state, and queues the skb to `wl->deferred_rx_queue`.
- Data frames mark their HLID in a local `active_hlids` bitmap. After all packets are processed, the driver writes the RX driver counter for older hardware and calls `wl12xx_rearm_rx_streaming()` with active links.
- RX filters call `wl1271_acx_set_rx_filter()`, then update `wl->rx_filter_enabled`; clear-all iterates all possible filter slots.

## Dependencies

- Hardware abstraction hooks: `wlcore_hw_get_rx_packet_len()`, `wlcore_hw_get_rx_buf_align()`, `wlcore_hw_prepare_read()`, and `wlcore_hw_set_rx_csum()`.
- Bus/IO functions: `wlcore_read_data()` and optional `wlcore_write32()` for end-of-transaction counter writes.
- mac80211 APIs for skb RX metadata, channel/frequency mapping, RX flags, and deferred delivery through `netstack_work`.
- Local modules: `debug.h`, `acx.h`, `tx.h`, `io.h`, `hw_ops.h`, and `../wl12xx/reg.h`.

## Integration Points

- `main.c` calls `wlcore_rx()` from the data interrupt path after reading firmware status.
- Firmware logger packets feed `wl12xx_copy_fwlog()` in `main.c`, which is later exposed through `sysfs.c`.
- RX active-link reporting feeds RX streaming control in the TX/power management path.
- WoWLAN filter helpers are called by `main.c` suspend configuration.

## Risks

- Descriptor size, packet length, and alignment handling are hardware-specific; a wrong quirk or size mask can corrupt aggregate parsing.
- Decrypt failure handling logs and drops frames before mac80211 sees them; MIC failure status is propagated only when descriptor encryption flags are present.
- `status->signal` reconstructs negative RSSI using bit operations; firmware format changes would affect reported signal/noise.
- RX counter modulo arithmetic and optional end-of-transaction writes must remain consistent with firmware expectations.
- `wl1271_rx_filter_enable()` warns but returns success if asked to enable an already enabled filter; callers must not treat that as a newly programmed filter.

## Test and Build Signals

- Build signals include valid descriptor definitions from `rx.h`, available hardware op hooks, and `CONFIG_PM` guarded filter exports.
- Runtime signals include successful RX traffic, correct RSSI/rate/band reporting, firmware log reads through sysfs, no aggregate parsing warnings, and stable operation across hardware with and without block-size alignment quirks.
- Suspend tests should verify RX filters are installed and cleared, WoWLAN wake patterns work, and BA/drop filtering does not break normal RX after resume.
