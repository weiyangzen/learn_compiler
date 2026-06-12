# Research: sources/linux/tools/gpio/gpio-event-mon.c

## Purpose

`gpio-event-mon.c` monitors rising and/or falling edge events on one or more GPIO lines through the GPIO v2 character-device API.

## Important APIs and Data Structures

- `monitor_device()` requests event-capable input lines and reads `struct gpio_v2_line_event` records from the line fd.
- `struct gpio_v2_line_config` carries input, edge, clock, open-drain/source, and debounce settings.
- `GPIO_V2_LINE_ATTR_ID_DEBOUNCE` is added as a per-line config attribute when `-b` is supplied.
- Command options include chip name, repeated offsets, event count, edge selection, event clock selection, and line electrical flags.

## Control Flow

`main()` parses options, builds the line config, defaults to both edges if neither edge is selected, then calls `monitor_device()`. The monitor requests lines, reads initial values with `gpiotools_get_values()`, prints a summary, then repeatedly reads fixed-size event records until the requested loop count is reached or an error occurs.

## Dependencies

The tool depends on `/dev/gpiochip*`, GPIO v2 UAPI structs and flags, POSIX `read()`, and shared helpers from `gpio-utils.c`.

## Integration Points

It is one of the tools built by `tools/gpio/Makefile` and demonstrates GPIO v2 event reading for userspace consumers.

## Risks

The EAGAIN check compares `errno == -EAGAIN`, but `errno` is positive, so nonblocking empty reads would be treated as generic failures. The tool opens the chip fd separately but performs the actual request through `gpiotools_request_line()`, making the extra chip fd mostly a liveness check. Timestamp semantics depend on selected event clock flags and kernel support.

## Test and Build Signals

Build success requires GPIO v2 UAPI. Runtime signals include initial line values and `GPIO EVENT at ... rising/falling edge` lines. A loop count with `-c` gives a bounded test; missing edge flags should print a defaulting message.
