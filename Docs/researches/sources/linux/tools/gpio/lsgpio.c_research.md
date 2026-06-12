# Research: sources/linux/tools/gpio/lsgpio.c

## Purpose

`lsgpio.c` lists GPIO chips and their line names, consumers, flags, and selected attributes through the GPIO character-device ABI.

## Important APIs and Data Structures

- `struct gpiochip_info` is queried with `GPIO_GET_CHIPINFO_IOCTL`.
- `struct gpio_v2_line_info` is queried with `GPIO_V2_GET_LINEINFO_IOCTL` per line.
- `struct gpio_flag flagnames[]` maps GPIO v2 line flags to printable text.
- `print_attributes()` formats flags and debounce attributes.

## Control Flow

`main()` either lists a named device from `-n` or scans `/dev` for entries with the `gpiochip` prefix. `list_device()` opens `/dev/<device>`, prints chip metadata, iterates every line offset, queries line info, and prints name, consumer, flags, and debounce period.

## Dependencies

The tool depends on GPIO v2 UAPI ioctls, `/dev/gpiochip*`, directory scanning under `/dev`, and the shared `check_prefix()` helper from `gpio-utils.h`.

## Integration Points

It is built by `tools/gpio/Makefile` and provides inspection support for the same GPIO devices used by the hammer, event monitor, and watch tools.

## Risks

It scans only `/dev` names longer than `gpiochip`; exact-prefix behavior comes from `check_prefix()`. Line info can change while listing, so output is a snapshot with possible races. Unsupported GPIO v2 ioctls cause early failure for a chip.

## Test and Build Signals

A successful run prints `GPIO chip: ...` followed by one line per GPIO. Running without `-n` should enumerate all visible chips; running with `-n gpiochip0` tests direct chip access.
