# Research: sources/linux/drivers/media/pci/mantis/mantis_ioc.h

## Purpose
`mantis_ioc.h` defines small enums and declarations for Mantis GPIO, stream routing, and EEPROM-related helper functions.

## Important APIs/Data Structures
It defines `enum mantis_stream_control` with `STREAM_TO_HIF` and `STREAM_TO_CAM`, plus `enum mantis_gpio_control` with GPIO direction/state-style constants. It declares `mantis_get_mac`, `mantis_gpio_set_bits`, and `mantis_stream_control`.

## Control Flow
The API supports probe-time MAC discovery and stream setup, runtime GPIO power/reset toggling from DVB/frontend code, and optional stream switching for CAM paths.

## Dependencies
It depends on `struct mantis_pci` from shared Mantis state and register semantics implemented in `mantis_ioc.c`.

## Integration Points
Included by `mantis_cards.c`, `mantis_dvb.c`, and board frontend files that need power or voltage GPIO operations.

## Risks
The GPIO enum is broad but the implementation only exposes bit set/clear; direction and mode semantics are not implemented through these declarations.

## Test/Build Signals
Compile-time signal is matching exported definitions. Runtime signal is stable GPIO-controlled frontend power and correct stream direction after probe.
