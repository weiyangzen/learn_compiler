# Research: sources/linux/drivers/iio/common/st_sensors/st_sensors_buffer.c

## Purpose
Provides the common triggered-buffer sample collection path for ST IIO sensors.

## Important APIs/Data Structures
- `st_sensors_get_buffer_element()` reads active scan channels from sensor registers into `sdata->buffer_data`.
- `st_sensors_trigger_handler()` is the exported trigger handler used by ST sensor drivers.
- `struct st_sensor_data` supplies `regmap`, `num_data_channels`, `buffer_data`, and optional hardware timestamp.

## Control Flow
The trigger handler chooses a timestamp from `sdata->hw_timestamp` when using the device's own trigger, otherwise from `iio_get_time_ns()`. It then iterates active scan bits, aligns the buffer pointer for each storage size, reads each channel by `regmap_bulk_read()`, pushes the scan with timestamp, and notifies trigger completion.

## Dependencies
Depends on IIO buffer and trigger consumer APIs, regmap bulk reads, active scan masks, and ST common data structures from `linux/iio/common/st_sensors.h`.

## Integration Points
Compiled into the `st_sensors` helper module when `CONFIG_IIO_BUFFER` is enabled. Concrete ST drivers use `st_sensors_trigger_handler` as their triggered buffer callback.

## Risks
Any regmap read failure drops the scan and still notifies trigger completion. The code assumes active scan indices map to the first `num_data_channels` channel specs and that `sdata->buffer_data` is large/aligned enough for the configured scan.

## Test/Build Signals
Build signals include exported symbol availability under `IIO_ST_SENSORS`. Runtime signals include successful triggered buffer reads for active masks, correct timestamp source selection, and no alignment faults.
