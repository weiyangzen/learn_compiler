# Research: sources/linux/tools/testing/selftests/gpio/gpio-line-name.c

## Purpose
Small GPIO cdev helper that reads and prints a line name by offset.

## Important APIs/Data Structures
Uses `struct gpio_v2_line_info` and `GPIO_V2_GET_LINEINFO_IOCTL`.

## Control Flow
Parses chip path and numeric offset, opens the chip, performs line-info ioctl, prints `info.name`, and exits.

## Dependencies
Requires Linux GPIO v2 UAPI and accessible GPIO character device.

## Integration Points
Used by GPIO sim and aggregator shell tests to compare configured line names against cdev-visible state.

## Risks
Offset parsing accepts `strtoul` range truncation into the struct field; invalid trailing characters are rejected.

## Test/Build Signals
Exit success prints the line name; open/ioctl/usage failures exit nonzero.
