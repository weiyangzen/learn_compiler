# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_factory_dce110.c

## Purpose
This file initializes the DCE11.0 GPIO hardware factory. It provides register tables and factory callbacks for HPD and DDC GPIO pins on DCE110 hardware.

## Important APIs/Data Structures
The file defines HPD and DDC register arrays, shift/mask tables, `define_ddc_registers`, `define_hpd_registers`, a `hw_factory_funcs` table, and the public `dal_hw_factory_dce110_init` initializer.

## Control Flow
Static macros expand DCE11 register addresses and masks into arrays. When a DDC pin is defined, `define_ddc_registers` chooses data or clock register tables based on `pin->id`, assigns GPIO base registers, and attaches shifts/masks. HPD definition assigns the indexed HPD register table. Initialization sets pin counts for each GPIO ID and installs the factory callback table.

## Dependencies
It depends on `dm_services.h`, GPIO type declarations, common hardware factory/GPIO/DDC/HPD/generic headers, DCE11 generated register headers, `reg_helper`, `hpd_regs.h`, and `ddc_regs.h`.

## Integration Points
The GPIO service/resource initialization path calls `dal_hw_factory_dce110_init` for DCE110 ASICs. DDC and HPD pin objects are then initialized through the callbacks listed in `funcs`.

## Risks
The DDC arrays include six numbered DDC entries plus VGA and I2C entries; pin count and index assumptions must stay aligned. Generic pins are counted but no generic init/get callbacks are provided in this factory.

## Test/Build Signals
Build validates DCE11 register macros. Runtime checks should cover all HPD indices, DDC data/clock pairs, VGA/I2C DDC entries, invalid pin IDs hitting assertions, and correct reported pin counts.
