# Research: sources/linux/tools/testing/selftests/gpio/gpio-cdev-uaf.c

## Purpose
C helper that attempts to access GPIO character-device file descriptors after the backing simulated chip is removed, validating safe `ENODEV` behavior rather than use-after-free.

## Important APIs/Data Structures
Uses configfs gpio-sim creation helpers, GPIO v1/v2 ioctls (`GPIO_GET_LINEHANDLE_IOCTL`, `GPIO_GET_LINEEVENT_IOCTL`, `GPIO_V2_GET_LINE_IOCTL`), and access probes `poll`, `read`, and `ioctl`.

## Control Flow
Creates a gpio-sim chip and bank, opens the chip or derived line/event/request fd, removes the chip, then performs the requested access and expects harmless failure/empty poll behavior.

## Dependencies
Requires mounted configfs, gpio-sim, GPIO UAPI headers, and `/dev/gpiochip*` device creation.

## Integration Points
Invoked by `gpio-cdev-uaf.sh` for each fd/access combination.

## Risks
Path buffers are fixed-size and assume short chip/bank names. Any cleanup failure can leave configfs artifacts.

## Test/Build Signals
Exit success means the dangling fd access behaved safely; stderr identifies setup or ioctl failures.
