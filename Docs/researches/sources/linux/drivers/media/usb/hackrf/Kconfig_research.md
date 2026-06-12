# Research: sources/linux/drivers/media/usb/hackrf/Kconfig

## Purpose
Defines the Kconfig symbol that enables the HackRF USB software-defined radio driver as a built-in driver or loadable module.

## Important APIs/Data Structures
The central symbol is `USB_HACKRF`, a `tristate` option labeled `HackRF`. It depends on `VIDEO_DEV` and selects `VIDEOBUF2_VMALLOC`. The help text identifies the driver as a Video4Linux2 driver for HackRF SDR hardware and states that module builds produce a module named `hackrf`.

## Control Flow
When this Kconfig entry is visible through its parent menu, the user or configuration system can set `USB_HACKRF` to `y`, `m`, or unset. Enabling the symbol also enables the vmalloc videobuf2 memory backend through `select VIDEOBUF2_VMALLOC`. The sibling Makefile consumes the resulting `CONFIG_USB_HACKRF` value to decide whether to build `hackrf.o`.

## Dependencies
The local dependency is `VIDEO_DEV`, tying the driver to V4L2 core support. `VIDEOBUF2_VMALLOC` is selected because the driver needs vmalloc-backed videobuf2 queues. USB and SDR menu context is expected from the parent Kconfig hierarchy that sources this file.

## Integration Points
This file provides the build-time configuration switch used by `sources/linux/drivers/media/usb/hackrf/Makefile`. It also establishes the module naming contract in help text: selecting `m` should lead to a `hackrf` module.

## Risks
The dependency list is intentionally small. If this Kconfig entry were moved or sourced outside its existing USB media context, it might need additional USB or SDR-specific dependencies. Because `VIDEOBUF2_VMALLOC` is selected rather than depended on, enabling HackRF forces that buffer backend into the configuration.

## Test/Build Signals
Kconfig tests should confirm that `USB_HACKRF` is unavailable without `VIDEO_DEV`, can be selected as `m` or `y` when V4L2 core support is present, and selects `VIDEOBUF2_VMALLOC`. Build tests should confirm that `CONFIG_USB_HACKRF=m` produces a `hackrf` module through the sibling Makefile.
