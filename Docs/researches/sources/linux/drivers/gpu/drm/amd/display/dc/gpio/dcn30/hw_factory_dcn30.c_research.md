# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.c

## Purpose
Defines the DCN 3.0 GPIO factory for Sienna Cichlid-era register files, including HPD, DDC, and generic mux register binding.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn30_init(struct hw_factory *factory)`. Static descriptors include six HPD entries, DCN2-style DDC data/clock entries, and generic A/B mux entries.

## Control Flow
`define_generic_registers`, `define_ddc_registers`, and `define_hpd_registers` assign register descriptors to hardware objects. Init advertises 8 DDC data/clock, 4 generic, 6 HPD, 28 GPIO pad, and zero VIP/sync/GSL.

## Dependencies
Uses Sienna Cichlid IP offsets, DCN 3.0 display headers, DPCS/NBIO/MMHUB headers, `reg_helper.h`, and shared HPD/DDC/generic register macro headers.

## Integration Points
Selected by `hw_factory.c` for several DCN 3.0/3.1-family versions; called by GPIO service open paths.

## Risks
The block comment names `dal_hw_factory_dcn10_init`, indicating copy-forward maintenance risk. Array sizes and advertised pin counts must remain aligned with enum values.

## Test/Build Signals
Build validates the large set of generated register headers. Runtime signals are HPD/DDC opens and generic mux writes on DCN3 hardware.
