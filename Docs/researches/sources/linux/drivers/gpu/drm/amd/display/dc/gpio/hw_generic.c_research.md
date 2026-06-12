# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.c

## Purpose
Implements the generic GPIO hardware wrapper, mainly for mux configuration on generic GPIO pins.

## Important APIs/Data Structures
Exports `dal_hw_generic_init` and `dal_hw_generic_get_pin`. Uses `struct hw_generic` with generic register, shift, and mask descriptors and installs a `hw_gpio_pin_funcs` table with custom `set_config`.

## Control Flow
Initialization allocates and constructs a `hw_generic` wrapper. `set_config` validates config data and updates the mux register's `GENERIC_EN` and `GENERIC_SEL` fields. Other operations delegate to common `hw_gpio` functions.

## Dependencies
Uses Linux slab allocation, GPIO interfaces/types, `hw_gpio.h`, `hw_generic.h`, `reg_helper.h`, and `generic_regs.h`.

## Integration Points
Factories allocate generic hardware objects and assign descriptors. `dal_mux_setup_config` in `gpio_service.c` reaches this code via `dal_gpio_set_config`.

## Risks
The initializer checks `en > GPIO_DDC_LINE_MAX`, which is a DDC enum bound rather than a generic GPIO bound. Descriptor arrays must be assigned before `set_config` runs.

## Test/Build Signals
Runtime validation should open a generic GPIO, apply mux enable/select settings, and verify invalid config returns `GPIO_RESULT_INVALID_DATA`.
