# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h

## Purpose
Provides reusable DDC GPIO register-list macros and descriptor structures for DDC data/clock pins across DCE and DCN factories.

## Important APIs/Data Structures
Defines `struct ddc_registers` with embedded `struct gpio_registers`, `ddc_setup`, `phy_aux_cntl`, and `dc_gpio_aux_ctrl_5`. Defines `struct ddc_sh_mask` for DDC setup, pull-down, AUX pad, and DCN2 AUX selection fields.

## Control Flow
There is no runtime flow. Macro families generate initializer entries for DDC data, DDC clock, VGA DDC, I2C pad, and DCN2 variants.

## Dependencies
Includes `gpio_regs.h` and depends on factory files to define `REG` and `SF_DDC` macros before expanding the lists.

## Integration Points
Included by per-generation factory files to create static DDC descriptor arrays used by `hw_ddc.c` register updates.

## Risks
Macro expansion is highly context-dependent; missing or incompatible `REG`/`SF_DDC` definitions produce broken initializers or wrong offsets.

## Test/Build Signals
Compilation of every factory using these macros is the main validation. Runtime DDC mode switching exercises the produced descriptors.
