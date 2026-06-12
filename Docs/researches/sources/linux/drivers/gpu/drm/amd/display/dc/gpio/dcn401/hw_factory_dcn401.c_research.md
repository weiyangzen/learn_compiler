# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c

## Purpose
Defines the DCN 4.01 GPIO factory for DDC, HPD, and generic GPIO register binding.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn401_init(struct hw_factory *factory)`. Static tables describe HPD entries, DDC data/clock entries, and generic mux descriptors for DCN 4.01 register fields.

## Control Flow
Descriptor callbacks attach static tables to allocated hardware objects. Init advertises 8 DDC data/clock, 4 generic, 5 HPD, 28 GPIO pad, and no VIP/sync/GSL pins.

## Dependencies
Uses DCN 4.1.0 offset/mask headers, shared register helper macros, and HPD/DDC/generic descriptor headers.

## Integration Points
Selected by `hw_factory.c` for `DCN_VERSION_4_01`; consumed by GPIO service open paths.

## Risks
The advertised DDC count remains 8 while the translator maps fewer DDC lines, so enum validation depends on the higher-level open and translate path.

## Test/Build Signals
Build checks DCN4.01 register macro compatibility. Runtime validation should cover HPD1-5 and supported DDC lines.
