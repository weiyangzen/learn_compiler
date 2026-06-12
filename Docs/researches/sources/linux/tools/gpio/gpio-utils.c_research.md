# Research: sources/linux/tools/gpio/gpio-utils.c

## Purpose

`gpio-utils.c` implements reusable GPIO v2 character-device helpers for requesting lines, reading/writing values, and providing one-shot get/set convenience APIs.

## Important APIs and Data Structures

- `gpiotools_request_line()` opens `/dev/<gpiochip>`, fills `struct gpio_v2_line_request`, issues `GPIO_V2_GET_LINE_IOCTL`, and returns a line fd.
- `gpiotools_get_values()` and `gpiotools_set_values()` wrap `GPIO_V2_LINE_GET_VALUES_IOCTL` and `GPIO_V2_LINE_SET_VALUES_IOCTL`.
- `gpiotools_gets()` requests input lines, builds a mask, reads values, and releases the line fd.
- `gpiotools_sets()` requests output lines with `GPIO_V2_LINE_ATTR_ID_OUTPUT_VALUES` initialized from caller values.

## Control Flow

The low-level request helper opens the chip, populates offsets/config/consumer/name, performs the ioctl, closes the chip fd, and returns the line fd or negative errno. One-shot get/set helpers construct a config, request lines, perform the operation or initial output setup, then release the line fd.

## Dependencies

The file depends on Linux GPIO v2 UAPI ioctls and structs, POSIX open/close, `asprintf()`, errno, and the bit helpers in `gpio-utils.h`.

## Integration Points

The command-line tools use these wrappers to avoid duplicating line request and value ioctl setup. The code is compiled into the GPIO tool intermediates by the directory Makefile and Build rules.

## Risks

`strcpy(req.consumer, consumer)` assumes the caller string fits the fixed UAPI consumer field. In `gpiotools_gets()`, `lv` is not fully zero-initialized before setting `mask`, so stale `bits` would be undesirable if the kernel does not overwrite it. Error messages still mention older GPIOHANDLE ioctl names in some paths.

## Test and Build Signals

Build success verifies GPIO v2 UAPI availability. Runtime signals include successful line request fds, correct multi-line bit ordering, and negative errno returns with stderr diagnostics on invalid chips, busy lines, or unsupported ioctls.
