# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c

## Purpose
Defines the DCN 3.2-family GPIO factory, binding DDC, HPD, and generic mux register descriptors for several DCN 3.x variants.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn32_init(struct hw_factory *factory)`. Static tables include HPD entries, DCN2-style DDC entries with AUX control fields, and generic mux descriptors.

## Control Flow
Factory callbacks assign the appropriate register tables to hardware pin objects. Init sets 8 DDC data/clock, 4 generic, 5 HPD, 28 GPIO pad, and zero VIP/sync/GSL.

## Dependencies
Uses DCN 3.2 offset/mask headers, register helper macros, and shared HPD/DDC/generic register macro headers.

## Integration Points
Selected by `hw_factory.c` for DCN 3.2, 3.21, 3.5, 3.51, and 3.6. GPIO service consumes the callbacks on open.

## Risks
Only five HPD pins are advertised, unlike earlier DCN3 factories with six. Callers must respect the factory count rather than assuming HPD6 exists.

## Test/Build Signals
Build validates DCN3.2 register symbols. Runtime signals include successful HPD1-5 use and DDC open/configuration.
