# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.h

## Purpose
Declares the generic GPIO hardware wrapper and its construction/access APIs.

## Important APIs/Data Structures
Defines `struct hw_generic`, containing a `struct hw_gpio` base and generic register/shift/mask descriptor pointers. Defines `HW_GENERIC_FROM_BASE` and declares `dal_hw_generic_init` and `dal_hw_generic_get_pin`.

## Control Flow
No executable flow exists in this header.

## Dependencies
Includes `generic_regs.h` and `hw_gpio.h`.

## Integration Points
Used by DCN factories, `gpio_base.c`, `gpio_service.c`, and `hw_generic.c`.

## Risks
The container macro depends on the embedded base layout. The include guard uses mixed-case spelling, which is harmless but inconsistent.

## Test/Build Signals
Build validates type and macro availability. Runtime generic mux configuration validates descriptor wiring.
