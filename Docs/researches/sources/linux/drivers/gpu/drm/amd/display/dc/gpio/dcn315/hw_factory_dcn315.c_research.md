# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c

## Purpose
Defines the DCN 3.1.5 GPIO factory, using locally defined DCN base segments plus generated DCN 3.1.5 register headers.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn315_init(struct hw_factory *factory)`. Defines static HPD, DDC, and generic descriptor arrays and their shift/mask companions.

## Control Flow
Callbacks attach descriptors to hardware objects based on GPIO ID and enum. Init advertises 8 DDC data/clock, 4 generic, 6 HPD, 28 GPIO pad, and zero VIP/sync/GSL.

## Dependencies
Uses DCN 3.1.5 offset/mask headers, shared register helper macros, and shared HPD/DDC/generic descriptor macros.

## Integration Points
Selected by `hw_factory.c` for `DCN_VERSION_3_15` and then used by GPIO service open paths.

## Risks
Locally defined base segment constants must match the generated register header expectations. Generic arrays again contain fewer concrete descriptors than the advertised count.

## Test/Build Signals
Build catches register macro mismatches. Runtime checks should include DDC mode transitions and HPD sense/filter setup on DCN3.1.5.
