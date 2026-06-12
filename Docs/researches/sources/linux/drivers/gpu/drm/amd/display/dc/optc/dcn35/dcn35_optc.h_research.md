# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn35/dcn35_optc.h

## Purpose
This header defines DCN 3.5 and DCN 3.6 OPTC mask/shift extensions and declares the public DCN35 timing, CRC, DRR, long-vtotal, and FCGC helpers.

## Important APIs/Data Structures
- `OPTC_COMMON_MASK_SH_LIST_DCN3_5(mask_sh)` extends DCN32 with CRC1/2/3 data, CRC window readback, CRC window double-buffering, OPTC FCGC, vcount stop, and pipe-update fields.
- `OPTC_COMMON_MASK_SH_LIST_DCN3_6(mask_sh)` adds CRC polynomial selection and CRC32 result fields.
- Public functions include `dcn35_timing_generator_init()`, `dcn35_timing_generator_set_fgcg()`, `optc35_set_drr()`, `optc35_set_long_vtotal()`, `optc35_configure_crc()`, and `optc35_wait_otg_disable()`.

## Control Flow
The macro definitions feed register shift/mask table construction. The prototypes allow DCN35 implementations and later DCN versions to reuse CRC configuration, long-vtotal handling, and disable wait behavior.

## Dependencies
It includes `dcn10/dcn10_optc.h` and `dcn32/dcn32_optc.h`, so DCN35 inherits the DCN32 base field list before adding DCN35/DCN36 fields. The macro requires `SF` and generated register constants.

## Integration Points
This header is consumed by DCN35 resource initialization and later OPTC implementations, including DCN42's reuse of `optc35_configure_crc()`, `optc35_wait_otg_disable()`, `optc35_set_long_vtotal()`, and FCGC setup.

## Risks
DCN35 and DCN36 field availability differs; using the DCN36 macro on hardware without CRC32 fields would be invalid. CRC window/readback fields must match the source implementation's expectations for engine 0 and 1. Later DCN versions that reuse helpers need compatible register naming.

## Test/Build Signals
Compile signals include successful mask table construction for DCN35/DCN36 register headers. Runtime signals include CRC window programming, CRC32 field reads where supported, long-vtotal register writes, and OPTC FCGC register updates.
