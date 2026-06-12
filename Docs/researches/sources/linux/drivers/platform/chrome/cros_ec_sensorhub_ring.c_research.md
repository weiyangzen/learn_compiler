# Research: sources/linux/drivers/platform/chrome/cros_ec_sensorhub_ring.c

## Purpose

This file implements ChromeOS EC sensorhub FIFO handling. It enables or disables EC FIFO interrupts, registers per-sensor push callbacks, consumes `EC_MKBP_EVENT_SENSOR_FIFO` notifier events, reads FIFO data from the EC, translates EC timestamps to AP time, handles batching/lost samples, and dispatches samples to IIO child drivers.

## Important APIs/Data Structures

- `cros_ec_sensorhub_register_push_data()` and `cros_ec_sensorhub_unregister_push_data()` manage per-sensor callback slots in `sensorhub->push_data`.
- `cros_ec_sensorhub_ring_fifo_enable()` sends `MOTIONSENSE_CMD_FIFO_INT_ENABLE`.
- `cros_ec_sensorhub_ring_allocate()` allocates FIFO metadata, callback arrays, and optional tight-timestamp batch state.
- `cros_ec_sensorhub_ring_add()` queries FIFO size, allocates the temporary ring buffer, registers the EC event notifier, and enables FIFO interrupts.
- `cros_ec_sensorhub_ring_remove()` disables FIFO interrupts and unregisters the notifier.
- Internal timestamp state includes `struct cros_ec_sensors_ts_filter_state`, EC overflow state, and per-sensor batch state.

## Control Flow

- Event notification enters `cros_ec_sensorhub_event()`, which filters for `EC_MKBP_EVENT_SENSOR_FIFO`, ignores events queued during suspend, copies FIFO info from `ec_dev->event_data`, records the AP event timestamp, and calls the ring handler.
- `cros_ec_sensorhub_ring_handler()` optionally refreshes FIFO info after lost samples, validates EC count/size, reads chunks with `MOTIONSENSE_CMD_FIFO_READ`, and processes each EC vector.
- `cros_ec_sensor_ring_process_event()` updates timestamps, handles timestamp-only, ODR-change, flush, and regular sample records, copies vector data, clamps future timestamps, and flags sensors represented in the batch.
- Tight-timestamp mode uses median-filtered EC-to-AP timestamp conversion, 32-bit EC timestamp overflow repair, and `cros_ec_sensor_ring_spread_add()` to interpolate batched samples.
- Legacy timestamp mode uses `cros_ec_sensor_ring_spread_add_legacy()` to spread samples between the first sample timestamp and current FIFO timestamp.
- Final samples are sent through `cros_sensorhub_send_sample()` to the registered IIO callback unless the sample is a flush marker.

## Dependencies

- Chrome EC motion-sense commands and sensorhub platform data.
- Linux IIO device type for callback ownership.
- Blocking notifier chain on `ec_dev->event_notifier`.
- Tracepoints from `cros_ec_sensorhub_trace.h`.
- Kernel sorting/bit helpers, mutexes, devm allocation, and delay APIs.

## Integration Points

- `cros_ec_sensorhub.c` calls allocate/add/remove and suspend/resume FIFO enable.
- IIO child sensor drivers register callbacks to receive pushed vectors and timestamps.
- The common EC event path must populate `ec_dev->event_data.data.sensor_fifo` and `ec_dev->last_event_time`.
- Tracepoints expose timestamp conversion, data delivery, and filter internals for debugging latency/jitter.

## Risks

- Timestamp conversion is complex: median filtering, fixed-point slope math, overflow repair, and batch spreading can produce stale or future timestamps if assumptions are violated.
- The handler uses a shared command buffer under `cmd_lock`; any caller bypassing that lock can corrupt command state.
- FIFO count/size mismatches, too many entries, or zero reads are treated as warnings and partial processing, so data loss may be visible only through logs.
- Lost samples reset tight timestamp batch state, which can force later samples to be dropped until a period can be recalculated.
- `unsigned long sensor_mask` bounds sensor batching; it assumes `sensor_num` fits the bitset usage.

## Test/Build Signals

- Build signal is successful linkage with `cros_ec_sensorhub.c` and exported push-data/FIFO APIs.
- Runtime signals include tracepoints `cros_ec_sensorhub_timestamp`, `cros_ec_sensorhub_data`, and `cros_ec_sensorhub_filter`.
- Warning logs identify FIFO mismatches, lost vectors, future timestamp shaving, and spreading drops.
- Functional signal is IIO child callbacks receiving monotonic, correctly timestamped samples from EC FIFO events.
