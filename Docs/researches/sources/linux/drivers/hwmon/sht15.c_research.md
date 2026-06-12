# Research: sources/linux/drivers/hwmon/sht15.c

## Purpose
This platform driver bit-bangs Sensirion SHT1x temperature and humidity sensors over GPIO lines. It exposes temperature, humidity, low-battery faults, heater control, and device name through legacy hwmon sysfs attributes.

## Important APIs/Data Structures
- `struct sht15_data` stores GPIOs, work items, waitqueue, cached raw values/status, CRC/checksum state, read state, regulator state, and IRQ synchronization.
- Low-level GPIO protocol helpers implement connection reset, transmission start, command send, ACK/NAK, byte read, status read/write, and soft reset.
- `sht15_measurement()` starts a measurement and waits for the data-line falling IRQ/work completion.
- Conversion helpers compute temperature with voltage compensation and humidity with temperature compensation.

## Control Flow
Probe allocates state, initializes work/locking/waitqueue, optionally enables a `vcc` regulator and notifier, requests clock/data GPIOs, requests a falling-edge IRQ on data, resets the connection and device, creates a sysfs group, and registers hwmon. Reads refresh status or measurements if stale. Measurement reads humidity then temperature, using IRQ/work to read data when ready; checksum failures trigger soft reset and configuration restore. Remove unregisters hwmon/sysfs, soft-resets the sensor, and disables regulator/notifier.

## Dependencies
The driver depends on platform devices, GPIO descriptors, IRQs, workqueues, waitqueues, regulator framework, bit reversal, hwmon legacy registration, manual sysfs groups, and OF/platform IDs.

## Integration Points
Device tree compatible `sensirion,sht15` and platform IDs for SHT10/11/15/71/75 bind the driver. Hwmon files are manually created on the platform device before `hwmon_device_register()`.

## Risks
The protocol is timing-sensitive and fully bit-banged. IRQ/work synchronization is complex, especially when the data line is already low after enabling the IRQ. Regulator notifier schedules voltage updates but `supply_uv_valid` is set false and not explicitly checked by conversion code. Checksum mode infrastructure exists, but no visible attribute in this file enables it.

## Test/Build Signals
Build should include GPIO, IRQ, regulator optional paths, and hwmon sysfs helpers. Runtime tests should cover GPIO request failures, no regulator versus regulator present, measurement timeout, checksum reset behavior if enabled, heater writes, low-battery status reads, remove cleanup, and supported platform/OF IDs.
