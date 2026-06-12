# Research: sources/linux/tools/leds/Makefile

## Purpose
This Makefile builds LED userspace tools from C sources in the `tools/leds` directory.

## Important APIs/Data Structures
It defines `CFLAGS = -Wall -Wextra -g -I../../include/uapi`, an `all` target for `uledmon` and `led_hw_brightness_mon`, a generic `%: %.c` compile rule, and `clean`.

## Control Flow
The default `all` target compiles both listed tools from matching `.c` files. The clean target removes the generated binaries.

## Dependencies
It depends on a C compiler, the local Linux UAPI include tree, and source files named `uledmon.c` and `led_hw_brightness_mon.c` outside this work item.

## Integration Points
It integrates with Linux LED class UAPI headers and the tools build subtree. The generated utilities likely exercise user LED and hardware brightness monitoring interfaces.

## Risks
Only the Makefile is in scope here, so source-level behavior is not assessed. The generic rule assumes one source per binary and does not express header dependencies. Builds will fail if the corresponding `.c` files are absent from the checkout.

## Test/Build Signals
Run `make` in `sources/linux/tools/leds` to build both tools and `make clean` to remove them. Compiler warnings are enabled and should be treated as useful signals.
