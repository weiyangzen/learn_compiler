# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c

## Purpose
Defines the DCN 1.0 GPIO factory, adding generic mux register support to the DDC/HPD factory pattern used by DCE generations.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn10_init(struct hw_factory *factory)`. Static tables describe HPD, DDC data/clock, and generic GPIO mux registers, shifts, and masks.

## Control Flow
`define_generic_registers`, `define_ddc_registers`, and `define_hpd_registers` attach generation-specific register descriptors to allocated hardware pin objects. Init advertises 8 DDC entries, 7 generic pins, 6 HPD pins, 31 GPIO pads, 2 sync pins, and 4 GSL pins.

## Dependencies
Uses DCN 1.0 register/mask headers, SOC15/Vega offsets, `reg_helper.h`, `hpd_regs.h`, `ddc_regs.h`, and `generic_regs.h`.

## Integration Points
`hw_factory.c` selects this factory for DCN 1.0/1.01, and GPIO service calls these callbacks while opening DDC, HPD, or generic GPIO objects.

## Risks
The generic register arrays only define A and B entries even though the pin count is 7, so callers must not assume all advertised generic enums have register descriptors.

## Test/Build Signals
Build validates register macro expansion. Runtime signals include generic mux configuration through `dal_mux_setup_config` plus HPD/DDC operation.
