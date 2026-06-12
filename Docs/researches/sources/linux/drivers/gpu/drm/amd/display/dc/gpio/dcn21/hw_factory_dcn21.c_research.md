# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c

## Purpose
Defines the DCN 2.1 GPIO factory for Renoir-style register bases, covering DDC, HPD, and generic mux pins.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn21_init(struct hw_factory *factory)`. Static register tables are generated for HPD, DCN2-style DDC data/clock lines, and generic A/B muxes.

## Control Flow
The factory callbacks assign register, shift, and mask arrays to allocated `hw_ddc`, `hw_hpd`, and `hw_generic` objects. Init sets counts to 8 DDC data, 8 DDC clock, 4 generic, 6 HPD, 28 GPIO pad, and zero VIP/sync/GSL.

## Dependencies
Uses DCN 2.1 offset/mask headers, Renoir IP offsets, `reg_helper.h`, and shared HPD/DDC/generic register-list headers.

## Integration Points
Selected for DCN 2.01 and 2.1 by `hw_factory.c`; used by `gpio_service.c` during GPIO open.

## Risks
The generic register descriptor array contains only A and B entries while the factory count is 4, so higher enum values require careful validation.

## Test/Build Signals
Build validates Renoir/DCN2.1 register symbols. Runtime coverage should include DDC AUX/I2C configuration and HPD filtering.
