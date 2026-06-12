# Research: sources/linux/drivers/gpu/drm/arm/display/include/malidp_product.h

## Purpose
This header defines product ID packing and unpacking for Mali Display/Komeda hardware and describes a compact Komeda configuration ID layout.

## Important APIs/data structures
Macros include `MALIDP_CORE_ID()`, `MALIDP_CORE_ID_PRODUCT_ID()`, `MALIDP_CORE_ID_MAJOR()`, `MALIDP_CORE_ID_MINOR()`, and `MALIDP_CORE_ID_STATUS()`. Product constants cover D71, D32, and Linlon D6. `union komeda_config_id` packs maximum line size, pipeline count, scaler count, layer count, and rich-layer count into a 32-bit value.

## Control flow
There is no runtime control flow. Probing code reads hardware `core_id`, extracts fields, and compares the product ID to supported hardware constants.

## Dependencies
The file uses fixed-width `__u32` types and is included by Komeda device headers and D71 identification code.

## Integration points
`komeda_product_match()`, D71 `d71_identify()`, and Komeda sysfs `config_id` reporting use these definitions to expose product and configuration information.

## Risks
Bitfield layout in `union komeda_config_id` is ABI-sensitive for sysfs reporting. Product ID constants gate support for hardware variants, so missing IDs prevent probe.

## Test/build signals
Probe logs should print expected product/revision values, and sysfs `core_id`/`config_id` should match hardware and discovered pipeline resources.
