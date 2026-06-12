# Research: sources/linux/drivers/net/ethernet/google/gve/gve_ptp.c

## Purpose

This file provides minimal PTP clock support for NIC receive timestamp expansion. It registers a PTP clock object, periodically reads the NIC timestamp through the admin queue, stores the latest raw NIC counter in `priv->last_sync_nic_counter`, and allocates the DMA report buffer used for timestamp reads.

## Important APIs and Data Structures

- `GVE_NIC_TS_SYNC_INTERVAL_MS`: 250 ms periodic calibration interval.
- `gve_clock_nic_ts_read`: admin-queue read of the NIC timestamp into `priv->nic_ts_report`, followed by `WRITE_ONCE` to `last_sync_nic_counter`.
- `gve_ptp_caps`: `struct ptp_clock_info` with unsupported get/set time operations and an auxiliary work callback.
- `gve_ptp_do_aux_work`: periodic PTP worker that skips reads during reset/admin-queue outage and reschedules itself.
- `gve_ptp_init` and `gve_ptp_release`: allocate/register and unregister/free `struct gve_ptp`.
- `gve_init_clock` and `gve_teardown_clock`: public lifecycle functions used by main device-resource setup/teardown.

## Control Flow

Clock initialization first registers a PTP clock wrapper, then allocates a coherent `struct gve_nic_ts_report` buffer. It performs an initial NIC timestamp read; if that fails, it frees the DMA buffer and releases the PTP clock. On success, it schedules auxiliary PTP work every 250 ms. Each aux work tick checks reset/admin-queue state, reads the NIC timestamp if safe, logs rate-limited read errors, and returns the next interval.

Teardown unregisters the PTP clock and frees the coherent timestamp report buffer if present. The PTP get/set time operations deliberately return `-EOPNOTSUPP`; this clock is not exposed as a fully settable PHC in this implementation.

## Dependencies

The file includes `gve.h` and `gve_adminq.h`. It depends on Linux PTP clock registration, coherent DMA allocation, admin queue timestamp reporting, device reset/admin-queue state helpers, endian conversion, and `WRITE_ONCE` visibility for timestamp synchronization.

## Integration Points

`gve_main.c` calls `gve_init_clock` when `priv->nic_timestamp_supported` is set and calls `gve_teardown_clock` during device-resource teardown. `gve_rx_dqo.c` uses `last_sync_nic_counter` to expand 32-bit RX completion timestamps into `ktime_t` values and exposes XDP RX timestamp metadata. `gve_ethtool.c` reports RX hardware timestamp capabilities and PHC index when the clock is enabled.

## Risks

The clock is used for timestamp expansion, not full time control, so userspace may see timestamp capability without get/set PHC time support. RX timestamp expansion assumes the last NIC clock read is within roughly the documented range of packet reception; if periodic sync stalls for too long, expanded timestamps can be invalid. Initialization treats clock setup failure as nonfatal in the main resource path, so timestamp features must check `gve_is_clock_enabled` before use. Aux work must not use the admin queue during reset or after teardown.

## Test and Build Signals

Build signals include successful PTP API use and admin timestamp report structure compatibility. Runtime tests should verify initialization when timestamp support is advertised, graceful fallback when PTP registration or DMA allocation fails, repeated aux timestamp reads, teardown without work-after-free, ethtool timestamp info, and RX/XDP hardware timestamp delivery in DQO mode.
