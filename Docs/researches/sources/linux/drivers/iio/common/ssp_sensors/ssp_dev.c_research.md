# Research: sources/linux/drivers/iio/common/ssp_sensors/ssp_dev.c

## Purpose
Implements the Samsung SSP sensorhub SPI parent driver. It owns MCU reset, firmware revision checks, IRQ setup, watchdog recovery, power-management notifications, and MFD child creation for SSP-backed IIO sensor devices.

## Important APIs/Data Structures
- `struct ssp_instruction` is the packed command payload used when enabling sensors or changing delays.
- `ssp_enable_sensor()`, `ssp_change_delay()`, `ssp_disable_sensor()`, `ssp_get_sensor_delay()`, and `ssp_register_consumer()` are exported in the `IIO_SSP_SENSORS` namespace for child sensor drivers.
- `ssp_rinato_info` and `ssp_thermostat_info` provide firmware names, expected firmware revisions, and magnetic matrix data selected by OF match data.
- `sensorhub_sensor_devs` registers accelerometer and gyroscope MFD child devices.
- `struct ssp_data` fields used here include GPIO descriptors, SPI device, firmware state, enabled sensor masks, per-sensor delay/batch arrays, pending-message state, watchdog state, and registered IIO consumers.

## Control Flow
Probe parses required GPIOs and OF match data, adds MFD children, configures SPI mode 1, initializes locks/lists/timers/work, requests a falling-edge threaded IRQ, enables IRQ wake, checks firmware revision, then initializes the MCU. MCU initialization clears pending messages, verifies chip ID, writes magnetic matrix data, reads available sensor bits, reads firmware revision, and sends dump-check command. Sensor enable/change/disable calls build `ssp_instruction` payloads and route them through `ssp_send_instruction()`. The watchdog timer periodically queues reset work when timeout or communication failure counters exceed thresholds. Suspend/resume send AP status commands, manage IRQ state, and gate the watchdog when sensors are active.

## Dependencies
Depends on Linux SPI, GPIO descriptor, IRQ, timer/workqueue, MFD, device property, and IIO infrastructure. It relies on SSP transport helpers such as `ssp_command()`, `ssp_send_instruction()`, `ssp_get_chipid()`, `ssp_set_magnetic_matrix()`, and `ssp_clean_pending_list()` from the SSP transport file, plus protocol constants and `struct ssp_data` from `ssp.h`.

## Integration Points
This is the parent device for SSP child IIO sensors. Child drivers call exported SSP helpers and register their `iio_dev` pointers through `ssp_register_consumer()`, allowing incoming MCU frames to be dispatched later. Device tree compatibles `samsung,sensorhub-rinato` and `samsung,sensorhub-thermostat` select firmware metadata. The SPI driver is named `sensorhub`.

## Risks
GPIO handshaking and IRQ balancing are fragile: `ssp_enable_mcu()` toggles IRQ and IRQ wake state based on `shut_down`, and mismatches can cause warning paths or missed interrupts. Firmware mismatch currently fails probe rather than scheduling a download. `ssp_disable_sensor()` decrements the enable refcount even if a sensor was not enabled, so callers must keep enable/disable balanced. Watchdog reset can race with in-flight communication unless pending list cleanup and locks remain correct.

## Test/Build Signals
Build coverage comes from the SSP sensorhub driver object and namespace exports. Runtime validation signals are probe success, chip ID match, firmware revision match, nonzero sensor scanning mask, successful MFD child creation, IRQ activity, and clean suspend/resume command returns.
