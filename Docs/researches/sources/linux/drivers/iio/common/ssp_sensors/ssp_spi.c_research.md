# Research: sources/linux/drivers/iio/common/ssp_sensors/ssp_spi.c

## Purpose
Implements the SSP sensorhub SPI protocol transport. It creates AP-to-hub messages, performs GPIO handshaking, manages pending multi-part transfers, handles IRQ-delivered hub frames, and dispatches sensor data to registered IIO consumers.

## Important APIs/Data Structures
- `struct ssp_msg_header` is the packed wire header containing command, length, options, and data.
- `struct ssp_msg` tracks payload buffer, length/options, pending-list linkage, and completion.
- `ssp_offset_map` defines expected frame sizes for implemented sensor types; unsupported entries are marked `SSP_UNIMPLEMENTED`.
- Public helpers include `ssp_irq_msg()`, `ssp_clean_pending_list()`, `ssp_command()`, `ssp_send_instruction()`, `ssp_get_chipid()`, `ssp_set_magnetic_matrix()`, `ssp_get_sensor_scanning_info()`, and `ssp_get_firmware_rev()`.

## Control Flow
Outgoing messages are allocated with an aligned header plus payload. `ssp_do_transfer()` serializes access with `comm_lock`, drives AP-to-MCU handshake GPIO low, writes the header, optionally queues the message on the pending list, restores the handshake high, then waits for completion for read/write transfers. The threaded IRQ reads a header, classifies the message type, matches AP-to-hub replies to pending messages, performs the second read/write phase, and completes waiters. Hub-to-AP writes are read into a temporary buffer and parsed as data frames, debug messages, time-sync notifications, or reset requests.

## Dependencies
Depends on SPI, GPIO descriptor access, completions, mutex/list primitives, IIO private data dispatch, and SSP protocol constants from `ssp.h`. Sensor frame dispatch depends on consumers previously registered in `ssp_data.sensor_devs`.

## Integration Points
Called directly by `ssp_dev.c` for commands, MCU initialization, firmware revision checks, and IRQ processing. Incoming bypass data invokes each registered sensor's `process_data` callback, passing the IIO device, frame payload, and base timestamp.

## Risks
The protocol depends on strict GPIO handshake timing and pending-list matching by message options; mismatches can cause dead packets, timeouts, or stale completions. `ssp_parse_dataframe()` advances by `ssp_offset_map[sd]`, so unsupported sensors or malformed frames can corrupt parsing progress. DDR/DMA-safe allocation flags are used for SPI buffers, and changing allocation or alignment could break controller requirements. Timeout counters feed the parent watchdog reset path.

## Test/Build Signals
Build signals are successful linkage with the parent SSP driver and child IIO consumers. Runtime signals include successful WHOAMI, firmware revision, sensor scanning, magnetic matrix write, no pending-list leaks on reset, and valid IIO sample dispatch from IRQ frames.
