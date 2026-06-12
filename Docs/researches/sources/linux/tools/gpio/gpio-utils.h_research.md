# Research: sources/linux/tools/gpio/gpio-utils.h

## Purpose

`gpio-utils.h` declares shared helpers and bit operations used by the GPIO userspace example tools.

## Important APIs and Data Structures

- Line lifetime APIs: `gpiotools_request_line()`, `gpiotools_release_line()`.
- Value APIs: `gpiotools_set_values()`, `gpiotools_get_values()`, `gpiotools_get()`, `gpiotools_gets()`, `gpiotools_set()`, and `gpiotools_sets()`.
- `check_prefix()` filters device names such as `gpiochip*`.
- Bit helpers manipulate `gpio_v2_line_values` masks and bit fields using `_BITULL()`.

## Control Flow

The header itself provides inline prefix and bit manipulation helpers. Non-inline functions are implemented in `gpio-utils.c` and operate on GPIO v2 line requests and value structs.

## Dependencies

It depends on `<linux/types.h>`, string functions, boolean types, and GPIO v2 structs from `<linux/gpio.h>` in translation units that include both headers.

## Integration Points

`lsgpio`, `gpio-hammer`, and `gpio-event-mon` include this header for shared request/value logic. The Makefile builds the implementation as a shared intermediate object.

## Risks

The bit helpers assume bit positions are valid for the UAPI mask width. `check_prefix()` requires the string to be longer than the prefix, so an exact match returns false by design.

## Test and Build Signals

Compile success of the GPIO tools verifies declarations match the current GPIO UAPI. Runtime validation comes from correct masks for multi-line get/set/event requests.
