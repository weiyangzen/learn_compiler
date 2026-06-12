# Research: sources/linux/include/linux/platform_data/cros_ec_sensorhub.h

## Purpose
This header defines the ChromeOS EC MEMS sensor hub platform interface. It connects EC motion-sense FIFO commands to Linux IIO sensor devices and maintains timestamp reconstruction state for batched EC sensor samples.

## Important APIs/data structures
- `struct cros_ec_sensor_platform` maps an IIO sensor instance to an EC-reported `sensor_num`.
- `cros_ec_sensorhub_push_data_cb_t` is the callback used to deliver vector samples and host-time timestamps to sensor drivers.
- `struct cros_ec_sensors_ring_sample` stores packed sensor ID, flags, vector data, and timestamp entries from the EC FIFO path.
- Timestamp repair state is split across `struct cros_ec_sensors_ec_overflow_state`, `struct cros_ec_sensors_ts_filter_state`, and `struct cros_ec_sensors_ts_batch_state`.
- `struct cros_ec_sensorhub` owns the EC command message, motion-sense params/response pointers, FIFO metadata, ring buffer, notifier, timestamp filter, per-sensor batch state, and push callbacks.
- Public functions register/unregister push callbacks and manage the ring/FIFO: `cros_ec_sensorhub_register_push_data`, `cros_ec_sensorhub_unregister_push_data`, `cros_ec_sensorhub_ring_allocate`, `cros_ec_sensorhub_ring_add`, `cros_ec_sensorhub_ring_remove`, and `cros_ec_sensorhub_ring_fifo_enable`.

## Control flow
Sensor drivers register a push-data callback for their EC sensor number. The sensorhub allocates a command buffer and ring, enables the EC FIFO, receives notifier kicks from the EC event path, reads motion-sense FIFO data, repairs/interpolates timestamps, and dispatches samples to the registered IIO devices.

## Dependencies
The header depends on `ktime`, mutexes, notifiers, IIO forward declarations, and motion-sense protocol structs from `cros_ec_commands.h`. Its timestamp logic assumes EC FIFO payloads use the motion-sense command definitions from the same protocol header.

## Integration points
- The parent ChromeOS EC device provides command execution and interrupt notifications.
- IIO sensor drivers consume `cros_ec_sensor_platform` and register callbacks against `struct cros_ec_sensorhub`.
- The EC motion-sense FIFO command family supplies `ec_params_motion_sense`, `ec_response_motion_sense`, and FIFO info used in the hub state.

## Risks
Timestamp reconstruction is sensitive to overflow, jitter, future timestamps, and FIFO batching assumptions. The shared `msg`, `params`, and `resp` storage requires `cmd_lock` discipline. Per-sensor callback registration must match EC sensor numbering, or samples may be delivered to the wrong IIO device.

## Test/build signals
Build coverage should compile EC sensorhub users with IIO and EC motion-sense definitions. Runtime signals include FIFO enable/disable success, sample delivery through callbacks, stable timestamps across EC counter overflow, and correct cleanup through `cros_ec_sensorhub_ring_remove`.
