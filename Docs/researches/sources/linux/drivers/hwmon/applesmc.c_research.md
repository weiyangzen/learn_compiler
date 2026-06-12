# Research: sources/linux/drivers/hwmon/applesmc.c

## Purpose
- Implements the Apple System Management Controller driver for Intel-era Apple machines.
- Exposes SMC-backed fan, temperature, light sensor, accelerometer, key metadata, and keyboard-backlight controls through hwmon, sysfs, input, and LED interfaces.
- Handles low-level port I/O transactions to the SMC command/data ports and builds a cache of SMC key metadata.

## Important APIs/Data Structures
- `struct applesmc_entry` caches a four-character SMC key, data length, type, flags, and validity.
- Global `smcreg` stores register-cache state, fan and temperature counts, temperature key index, feature presence, and a mutex serializing SMC transactions.
- `wait_status()`, `send_byte()`, `send_command()`, `read_smc()`, and `write_smc()` implement the port-level SMC protocol.
- `applesmc_get_entry_by_index()` and `applesmc_get_entry_by_key()` populate and search cached key metadata.
- Dynamic `struct applesmc_node_group` arrays describe generated sysfs attributes for info, accelerometer, light, fan, and temperature groups.
- Input polling, LED classdev callbacks, and platform driver PM callbacks connect SMC features to kernel subsystems beyond hwmon.

## Control Flow
- Module init first checks a DMI whitelist for Apple systems, reserves the SMC I/O port range, registers a platform driver/device, initializes the SMC register cache, creates sysfs files, optional input/light/LED resources, and finally registers the hwmon device.
- Register initialization reads `#KEY`, allocates cache entries, reads fan count, discovers temperature key bounds, indexes temperature keys of type `sp78`, and probes feature keys for light, motion, and keyboard backlight.
- Sysfs reads resolve generated sensor attributes to SMC keys, call typed read helpers, and format values such as millidegree temperatures, RPM fan speeds, manual fan bits, or key metadata.
- The accelerometer path calibrates rest offsets, then input polling reads SMC X/Y motion keys and reports `ABS_X`/`ABS_Y`.
- Resume restores keyboard backlight state and hibernation restore reinitializes motion-sensor state before restoring backlight.

## Dependencies
- Depends on x86-style port I/O (`inb`/`outb`), platform device/driver APIs, DMI matching, hwmon legacy registration, input polling, LED classdev, workqueues, sysfs, mutexes, and endian helpers.
- Hardware keys and data formats are encoded as SMC four-character names such as `FNum`, `FS! `, `F%dAc`, `T*`, `ALV0`, `MOCN`, and `LKSB`.
- Uses direct dynamic sysfs file creation instead of modern `hwmon_chip_info` channel tables.

## Integration Points
- Registers as a platform device named `applesmc` only on DMI-matched Apple machines.
- Exposes hwmon-compatible fan and temperature sysfs names while also creating Apple-specific key browsing and accelerometer/light files.
- Integrates keyboard backlight with the LED subsystem via a single-thread workqueue to perform SMC writes outside the brightness callback.
- Integrates sudden-motion sensor readings with the input subsystem through a polled input device.

## Risks
- The SMC transaction protocol is timing-sensitive; status waits and extra flush reads are required for different SMC generations.
- The driver uses global state for the platform device, hwmon device, register cache, key index, backlight state, and input device, so it assumes a single SMC instance.
- Dynamic sysfs allocation and multi-stage init have many unwind paths; missing cleanup can leave files, workqueues, or reserved I/O regions.
- Some sysfs operations expose raw SMC key data, so invalid indexes or unexpected key lengths must be handled carefully.

## Test/Build Signals
- Build coverage validates platform, hwmon, input, LED, DMI, and I/O-port API usage.
- Runtime signals include successful DMI-gated load, reserved `0x300-0x31f` I/O range, populated fan and temperature attributes, and readable key metadata.
- Feature-specific tests should check accelerometer polling, light sensor formatting for both older and newer data lengths, keyboard backlight resume behavior, and fan manual/output writes.
- Error-path testing should verify clean unwind when SMC cache initialization or optional subsystem registration fails.
