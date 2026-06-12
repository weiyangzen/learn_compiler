# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c

## Purpose
Defines the DCN 2.0 GPIO hardware factory, including DDC, HPD, and generic mux register descriptors for Navi-generation register headers.

## Important APIs/Data Structures
Exports `dal_hw_factory_dcn20_init(struct hw_factory *factory)`. It builds HPD arrays, DCN2-style DDC arrays with AUX control registers, and generic A/B mux arrays.

## Control Flow
Factory callbacks attach static register/shifts/masks to allocated hardware objects. Init sets 8 DDC entries, 4 generic pins, 6 HPD pins, 28 GPIO pads, and zero sync/GSL/VIP entries.

## Dependencies
Uses DCN 2.0 offset/mask headers, Navi10 IP offsets, register helper macros, and shared HPD/DDC/generic register macro headers.

## Integration Points
Selected for `DCN_VERSION_2_0` by `hw_factory.c`; consumed by `gpio_service.c` when opening DDC, HPD, and generic pins.

## Risks
DDC arrays include DDC1-6 plus VGA while pin counts reserve 8 entries, so enum-to-array bounds depend on the shared GPIO enum layout.

## Test/Build Signals
Compilation validates DCN2 register fields. Runtime coverage should verify AUX/I2C DDC mode changes and generic mux setup.
