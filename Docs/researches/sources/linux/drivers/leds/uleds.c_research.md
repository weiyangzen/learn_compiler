# Research: sources/linux/drivers/leds/uleds.c

## Purpose
This misc driver lets userspace create a virtual LED class device and observe brightness changes through `/dev/uleds`.

## Important APIs/Data Structures
`enum uleds_state` tracks open-device state, and `struct uleds_device` stores the LED class device, name buffer, brightness value, wait queue, mutex, and state flags. The file registers `uleds_misc` with file operations `open`, `write`, `read`, `poll`, and `release`.

## Control Flow
`open()` allocates a per-file virtual LED object. The first `write()` receives userspace LED metadata/name, registers a LED class device, and marks the device registered. LED subsystem brightness updates call `uleds_brightness_set()`, which stores brightness and wakes readers. `read()` blocks or returns the latest brightness byte, and `poll()` reports readability when state changes. `release()` unregisters the LED and frees state.

## Dependencies
It depends on the miscdevice framework, LED class registration, user-copy helpers, wait queues, mutexes, poll support, and per-file private data.

## Integration Points
Userspace programs open `/dev/uleds`, create a named virtual LED, then read brightness changes made through the LED class sysfs interface or triggers. This is useful for testing LED trigger behavior without physical LED hardware.

## Risks
The userspace ABI depends on the expected write payload layout and name limits. Blocking reads must handle signal interruption and release races. The virtual LED exists only while the file is open, so consumers must handle disappearing LED devices.

## Test/Build Signals
Build requires the userspace LED driver config that selects this file. Runtime signals include `/dev/uleds`, successful creation of a LED class device after writing a name, readable brightness changes, and poll wakeups on brightness updates.
