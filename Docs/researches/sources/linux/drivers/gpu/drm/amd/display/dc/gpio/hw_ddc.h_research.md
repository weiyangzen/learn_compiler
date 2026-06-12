# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.h

## Purpose
Declares the DDC hardware GPIO wrapper.

## Important APIs/Data Structures
Defines `struct hw_ddc`, containing a `struct hw_gpio` base plus pointers to `ddc_registers`, shifts, and masks. Defines `HW_DDC_FROM_BASE` and declares `dal_hw_ddc_init` and `dal_hw_ddc_get_pin`.

## Control Flow
No runtime control flow exists in the header.

## Dependencies
Includes `ddc_regs.h` and relies on `hw_gpio` and container macros being available through the include chain.

## Integration Points
Used by factories for construction and descriptor assignment, by `gpio_base.c` for storage, and by `hw_ddc.c` for implementation.

## Risks
The container macro assumes the embedded-base layout is unchanged; struct layout changes would break downcasts.

## Test/Build Signals
Compilation validates type layout assumptions. Runtime DDC open/configuration validates correct descriptor pointers.
