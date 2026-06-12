# Research: sources/linux/tools/leds/led_hw_brightness_mon.c

## Purpose
This small userspace monitor watches an LED class device's `brightness_hw_changed` sysfs attribute and prints a monotonic timestamp plus brightness value whenever hardware or firmware changes brightness outside normal kernel control.

## Important APIs/Data Structures
- Uses `LED_MAX_NAME_SIZE` from `<linux/uleds.h>` to size `brightness_file_path`.
- Opens `/sys/class/leds/<device-name>/brightness_hw_changed` read-only.
- Uses `struct pollfd` with `POLLPRI`, which is the standard sysfs notification event for urgent attribute changes.
- Uses `struct timespec` from `clock_gettime(CLOCK_MONOTONIC, ...)` for event timestamps.

## Control Flow
1. Require exactly one device-name argument.
2. Build the sysfs `brightness_hw_changed` path and open it.
3. Perform an initial `read()` to drain any prior event and avoid spurious poll wakeups.
4. Loop forever: `poll()` for `POLLPRI`, timestamp the wakeup, read the brightness string, seek back to offset zero, and print timestamp/value.
5. On poll, read, or seek failure, close the descriptor and return the failing status.

## Dependencies
- Linux LED class sysfs support with a `brightness_hw_changed` attribute for the named LED.
- libc file, poll, time, and conversion APIs.
- Kernel UAPI header `<linux/uleds.h>` for `LED_MAX_NAME_SIZE`.

## Integration Points
- Pairs with LED drivers that expose hardware brightness change notifications.
- Intended to be built by the tools/leds build and run manually for diagnostics.
- Output can be consumed by test harnesses that expect lines shaped like `[seconds.nanoseconds] value`.

## Risks
- `snprintf()` is called with `LED_MAX_NAME_SIZE` rather than the full buffer size, truncating earlier than necessary and potentially omitting the suffix for long device names.
- The read buffer is not explicitly NUL-terminated before `atoi()`, relying on sysfs output and buffer size to include termination/newline safely.
- Poll error logging prints `ret` instead of `errno`, losing the real failure reason.
- Infinite loop requires external interruption; there is no signal-aware cleanup beyond normal process teardown.

## Test/Build Signals
- Build requires Linux headers exposing `linux/uleds.h`.
- Runtime smoke test needs an LED device with `brightness_hw_changed`; otherwise opening the path fails with a clear message.
- Functional signal is a new printed line after a hardware brightness change notification.
