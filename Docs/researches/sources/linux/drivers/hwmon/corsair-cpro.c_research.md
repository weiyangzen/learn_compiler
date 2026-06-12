# Research: sources/linux/drivers/hwmon/corsair-cpro.c

## Purpose
This HID hwmon driver supports Corsair Commander Pro and Corsair 1000D controller devices. It communicates through vendor HID reports to expose temperature probes, fan RPM, fan PWM, fan targets, and voltage rails, while leaving hidraw access enabled.

## Important APIs and Data Structures
`struct ccp_device` stores the HID device, hwmon/debugfs devices, command and response buffers, response completion, spinlock, command mutex, fan target cache, connection bitmaps, labels, and firmware/bootloader versions. Protocol constants define get/set opcodes, buffer sizes, channel counts, and response errors.

Key functions are `send_usb_cmd()`, `ccp_raw_event()`, `get_data()`, `set_pwm()`, `set_target()`, `get_fan_cnct()`, `get_temp_cnct()`, `ccp_read()`, `ccp_write()`, and `ccp_is_visible()`.

## Control Flow
Probe allocates buffers, parses/starts/opens HID with hidraw, initializes locks and completion, starts HID I/O, queries connected temperature probes and fans, initializes debugfs version files, and registers the `corsaircpro` hwmon device. Commands fill a 63-byte report, reset the response completion under spinlock, send the report, wait up to 300 ms, verify 16-byte response size, and translate response error codes.

Raw HID events copy the first response into the shared buffer and complete waiters. Hwmon reads issue command-specific queries and scale temperature from centi-Celsius to milli-Celsius or PWM percent to 0-255. Writes set fixed PWM or fan target RPM and update the cached target state.

## Dependencies
The driver depends on HID, hwmon, debugfs, completions, spinlocks, mutexes, bitmaps, and Corsair USB ids. It uses `late_initcall()` for built-in ordering after HID.

## Integration Points
Hwmon exposes chip registration, up to four temperatures, six fan inputs/targets, six PWM controls, and three voltage inputs, with visibility based on connection bitmaps. Debugfs exposes firmware and bootloader versions if the queries succeed. Hidraw stays enabled, so userspace drivers can coexist but may race report traffic.

## Risks
Because the hardware does not use report ids, hidraw and kernel-driver reports can be mixed. Only one command is protected by the command mutex, while raw event completion must filter by timing. Fan target reads return only the last value set through this driver, not device state. Response-size or unsupported-command errors surface directly to hwmon reads.

The local source contains likely build/logic issues: `set_target()` sends the same command twice, `get_fw_version()` has an extra closing brace, and several functions end with unnecessary semicolons after closing braces.

## Test/Build Signals
Build should cover HID/debugfs/hwmon integration and late init. Runtime tests should verify connected-channel visibility, command timeout behavior, response error translation, PWM scaling, fan target caching, debugfs version creation, and clean HID close/stop on probe failure and remove.
