# Research: sources/linux/drivers/hwmon/powerz.c

## Purpose
This file implements a USB hwmon driver for ChargerLAB POWER-Z USB-C testers. It sends a vendor command over a bulk endpoint, reads a fixed telemetry packet, and exposes bus voltage/current, averages, connector voltages, device voltage, and temperature through hwmon.

## Important APIs/Data Structures
- `struct powerz_sensor_data` is a packed 64-byte-ish telemetry layout containing little-endian bus values, averages, CC/DP/DM/DD voltages, and temperature bytes.
- `struct powerz_priv` owns the DMA-safe transfer buffer, mutex, completion, URB, and status.
- `powerz_read_data()` performs the command-out then data-in URB sequence and waits up to 5 ms.
- `powerz_info` declares six voltage channels, one current channel, and one temperature channel.

## Control Flow
Probe allocates private state and a URB, stores it in USB interface data, and registers a hwmon device. A hwmon read locks the mutex, sends command bytes on endpoint `0x01`, chains a receive URB on endpoint `0x81` in the command completion callback, waits for completion, validates actual length, and converts the telemetry struct into hwmon units. Disconnect kills and frees the URB while holding the same mutex and nulls it to block further reads.

## Dependencies
The driver depends on USB core, bulk URBs, DMA-safe transfer storage, completions, mutexes, and the hwmon registration API.

## Integration Points
USB device ID matching covers POWER-Z KM002C and KM003C interface zero. Hwmon callbacks expose labels and read-only values. The code uses `devm_hwmon_device_register_with_info()` but manually owns the URB because USB disconnect must invalidate it.

## Risks
The telemetry packet layout contains unknown fields and fixed offsets. A 5 ms timeout may be tight on slow or busy systems. The same URB is reused for command and data phases, making completion sequencing important. Reads after disconnect rely on `priv->urb` being set to NULL under the mutex.

## Test/Build Signals
Build should include USB and hwmon support. Runtime tests should cover both USB IDs, repeated reads under load, disconnect during read, short packet rejection, negative current conversion, labels, and endpoint command/data sequencing.
