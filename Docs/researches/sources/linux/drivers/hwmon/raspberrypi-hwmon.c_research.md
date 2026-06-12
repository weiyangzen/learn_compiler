# Research: sources/linux/drivers/hwmon/raspberrypi-hwmon.c

## Purpose
This platform driver exposes Raspberry Pi undervoltage state as a hwmon input low-critical alarm. It polls firmware throttling flags, logs transitions, and sends hwmon notifications when the undervoltage sticky bit changes.

## Important APIs/Data Structures
- `struct rpi_hwmon_data` stores the hwmon device, Raspberry Pi firmware handle, last throttled value, and delayed work item.
- `UNDERVOLTAGE_STICKY_BIT` selects bit 16 of the firmware throttled response.
- `rpi_firmware_get_throttled()` calls `rpi_firmware_property()` with `RPI_FIRMWARE_GET_THROTTLED`.
- `rpi_read()` returns the cached undervoltage alarm as a boolean.

## Control Flow
Probe gets the firmware handle from the parent, registers hwmon device `rpi_volt`, initializes autocancel delayed work, and schedules polling after two seconds. Each poll asks firmware to return and clear sticky bits, compares the undervoltage bit to the cached value, logs detected/normal transitions, notifies hwmon, and reschedules. Suspend cancels the work; resume immediately runs the poll function.

## Dependencies
The file depends on the Raspberry Pi firmware interface, delayed work helpers, platform devices, hwmon, and PM callbacks.

## Integration Points
The parent firmware driver instantiates this platform device and provides `struct rpi_firmware`. Hwmon exposes `in0_lcrit_alarm` read-only and receives notification events on changes.

## Risks
Polling cannot run faster than sticky-bit behavior, so short transients are represented only through firmware sticky bits. Firmware call failures are logged once and leave the previous cached state unchanged. The read callback does not inspect type/attr because only one channel/attribute is registered.

## Test/Build Signals
Build should include Raspberry Pi firmware support and hwmon. Runtime tests should cover firmware success/failure, undervoltage transition notifications, suspend/resume work cancellation/rescheduling, and correct `in0_lcrit_alarm` value after firmware state changes.
