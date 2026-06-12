# Research: sources/linux/tools/leds/uledmon.c

## Purpose
This userspace tool creates a user LED class device through `/dev/uleds` and monitors brightness changes sent back by the uleds kernel interface. It is a diagnostic/example program for the userspace LED device facility.

## Important APIs/Data Structures
- `struct uleds_user_dev` from `<linux/uleds.h>` carries the LED name and max brightness.
- `LED_MAX_NAME_SIZE` constrains the copied device name.
- `/dev/uleds` is opened read-write; a write registers the userspace LED, and reads return brightness integers.
- Timestamps use `CLOCK_MONOTONIC` and `struct timespec`.

## Control Flow
1. Require exactly one device-name argument.
2. Copy the name into `uleds_dev.name` and set `max_brightness` to 100.
3. Open `/dev/uleds`, write the device descriptor to create the LED class device, then loop on `read()`.
4. For each brightness value read, timestamp and print it.
5. On open/write/read failure, report via `perror()`, close when needed, and return nonzero.

## Dependencies
- Kernel uleds driver and accessible `/dev/uleds` device node.
- Linux UAPI `<linux/uleds.h>` and libc file/time APIs.
- Permissions sufficient to open and write `/dev/uleds`.

## Integration Points
- Creates a LED visible under `/sys/class/leds/<device-name>` for other LED tooling.
- Complements `led_hw_brightness_mon.c` by demonstrating the userspace LED control path.
- Can be used by manual tests that write brightness values through sysfs and observe monitor output.

## Risks
- `uleds_dev` is not zero-initialized before `strncpy()`, so fields or name tail bytes can contain stack garbage if the UAPI struct has padding or if the name fills the buffer.
- `strncpy()` may leave `name` without a terminating NUL for names at least `LED_MAX_NAME_SIZE` bytes long.
- The code prints an `int brightness` with `%u`, which is a signedness mismatch.
- Infinite loop has no graceful stop path except signal termination.

## Test/Build Signals
- Build requires kernel headers with `struct uleds_user_dev`.
- Runtime success is signaled by a new user LED class device and timestamped brightness lines after brightness changes.
- Common runtime failure is `Failed to open /dev/uleds` when the driver is unavailable or permissions are insufficient.
