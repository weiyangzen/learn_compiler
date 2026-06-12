# Research: sources/linux/tools/gpio/gpio-watch.c

## Purpose

`gpio-watch.c` monitors GPIO line-info change events for unrequested lines on a GPIO chip.

## Important APIs and Data Structures

- `struct gpio_v2_line_info req` requests a watch with `GPIO_V2_GET_LINEINFO_WATCH_IOCTL`.
- `struct gpio_v2_line_info_changed chg` is read from the chip fd when watched line metadata changes.
- `pollfd` waits for `POLLIN | POLLPRI` on the chip character device.

## Control Flow

`main()` expects a gpiochip path followed by one or more line offsets. It opens the chip, registers a line-info watch for each offset, then polls forever. On each event it reads a change record, maps the event type to requested/released/config changed, and prints the line offset and timestamp.

## Dependencies

The tool depends on GPIO v2 line-info watch ioctls, a `/dev/gpiochip*` path supplied by the caller, and POSIX open/poll/read APIs.

## Integration Points

It is built with the other GPIO tools but does not use `gpio-utils.c`. It directly demonstrates the GPIO v2 watch API for observing consumers and config changes.

## Risks

It runs indefinitely and has no signal-specific cleanup. Any invalid offset or unsupported watch ioctl exits immediately. The usage expects a full chip path, unlike other tools that accept a chip name without `/dev/`.

## Test and Build Signals

Build success verifies the watch structs/constants exist in the UAPI header. Runtime success prints `line <n>: requested/released/config changed at <timestamp>` when another process requests, releases, or reconfigures a watched line.
