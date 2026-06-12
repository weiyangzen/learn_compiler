# Research: sources/linux/tools/gpio/gpio-hammer.c

## Purpose

`gpio-hammer.c` repeatedly toggles one or more GPIO output lines as a simple stress and demonstration tool for the GPIO chardev API.

## Important APIs and Data Structures

- `hammer_device()` requests output lines, reads their initial values, toggles `struct gpio_v2_line_values.bits`, writes values back, and rereads state.
- Command options: `-n` chip name, repeated `-o` line offsets, optional `-c` loop count.
- `GPIOHANDLES_MAX` limits the number of offsets accepted.

## Control Flow

`main()` parses chip and offsets, checks the offset count, and calls `hammer_device()`. The worker requests all lines as outputs, initializes a values mask, reads current state, prints initial states, then loops once per second toggling all requested bits until `loops` is reached or indefinitely when `loops` is zero.

## Dependencies

The tool depends on Linux GPIO v2 UAPI support, shared `gpio-utils` helpers, and POSIX sleep/stdio APIs.

## Integration Points

It is built by `tools/gpio/Makefile` and exercises the same request/value helper layer as the event monitor.

## Risks

The overflow error reports `i + 1`, which can overstate the count because `i` has already counted occurrences. Toggling real GPIO lines can affect hardware, so it should only be run on safe test pins. Initial output values are not explicitly specified before request beyond default config semantics.

## Test and Build Signals

A successful bounded run with `-c` prints initial states and status updates for each line, then exits with a newline. Errors return negative errno values from request/get/set helpers.
