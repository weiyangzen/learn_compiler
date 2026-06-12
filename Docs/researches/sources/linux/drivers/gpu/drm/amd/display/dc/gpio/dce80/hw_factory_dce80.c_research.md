# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.c

## Purpose
Defines the DCE 8.0 GPIO hardware factory, primarily for DDC and HPD pin instantiation and register binding.

## Important APIs/Data Structures
Exports `dal_hw_factory_dce80_init(struct hw_factory *factory)`. It creates DCE8 HPD register/mask tables and DDC data/clock tables using shared `hpd_regs.h` and `ddc_regs.h` macro definitions.

## Control Flow
DDC register definition switches on data versus clock IDs; HPD definition assigns HPD register, shift, and mask tables. Init sets the same broad counts as DCE6: 8 DDC entries, 7 generic, 6 HPD, 31 GPIO pad, 2 sync, and 4 GSL.

## Dependencies
Depends on DCE 8 register/mask headers, GPIO hardware object headers, `reg_helper.h`, HPD register macros, and DDC register macros.

## Integration Points
Selected by `hw_factory.c` for DCE 8.x versions and called by `gpio_service.c` during GPIO open.

## Risks
Generic pin counts are present but the factory function table lacks `define_generic_registers`, so generic opens need generation-specific scrutiny.

## Test/Build Signals
Build verifies DCE8 register macros. Runtime checks should cover DDC EDID polling and HPD interrupt filter setup.
