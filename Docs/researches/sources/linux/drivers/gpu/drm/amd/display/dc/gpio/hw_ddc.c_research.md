# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c

## Purpose
Implements the DDC-specific hardware GPIO pin wrapper and DDC configuration logic for I2C, AUX, and EDID polling modes.

## Important APIs/Data Structures
Exports `dal_hw_ddc_init` and `dal_hw_ddc_get_pin`. Uses `struct hw_ddc` with DDC register, shift, and mask descriptors, and installs a `hw_gpio_pin_funcs` table with a custom `set_config`.

## Control Flow
Initialization allocates and constructs `hw_ddc`, then stores DDC-specific function pointers. `set_config` reads current pull-down/AUX state, switches on `config_data->config.ddc.type`, updates MASK/aux-control/setup registers, applies required sleeps for dual-mode detection, and returns GPIO results.

## Dependencies
Uses GPIO interface/type headers, `hw_gpio.h`, `hw_ddc.h`, `reg_helper.h`, and `gpio_regs.h`.

## Integration Points
Factories initialize DDC hardware objects and assign descriptor tables before `gpio_service.c` opens/configures DDC data/clock pins. `dal_ddc_open` in the service layer calls into this `set_config`.

## Risks
The function relies on descriptor fields being zero when optional AUX registers do not exist. Incorrect descriptor assignment can write wrong registers or skip needed AUX/I2C mode updates.

## Test/Build Signals
Runtime validation should cover I2C mode, AUX mode, poll-for-connect, poll-for-disconnect, and disable-polling paths for both legacy and DCN2-style descriptors.
