# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c

## Purpose
Defines the DCN 4.2 GPIO factory for the newest listed register set, binding HPD, DDC, and generic mux descriptors.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn42_init(struct hw_factory *factory)`. Static descriptor arrays cover five HPD entries, DDC data/clock entries, and generic mux descriptors.

## Control Flow
The three `define_*_registers` callbacks attach descriptor arrays to hardware objects. Init advertises 8 DDC data/clock, 4 generic, 5 HPD, 28 GPIO pad, and no VIP/sync/GSL.

## Dependencies
Uses DCN 4.2.0 and DPCS 4.0.0 register headers, `reg_helper.h`, and shared HPD/DDC/generic descriptor headers.

## Integration Points
Selected by `hw_factory.c` for `DCN_VERSION_4_2`; consumed by GPIO service open paths.

## Risks
As with DCN4.01, the factory has broad DDC counts but the paired translator maps a reduced DDC set, so line support must be checked through both pieces.

## Test/Build Signals
Build validates DCN4.2 register macros. Runtime checks should cover HPD1-5 and supported DDC mode changes.
