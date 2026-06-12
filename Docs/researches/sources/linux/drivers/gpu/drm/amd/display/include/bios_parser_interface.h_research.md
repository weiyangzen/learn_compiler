# Research: sources/linux/drivers/gpu/drm/amd/display/include/bios_parser_interface.h

## Purpose
Declares the public creation and destruction interface for the display BIOS parser. It lets display code construct a `dc_bios` parser object from raw BIOS data and a DCE/DCN version.

## Important APIs/Data Structures
Defines `struct bp_init_data` with `struct dc_context *ctx` and `uint8_t *bios`. Declares `dal_bios_parser_create(struct bp_init_data *init, enum dce_version dce_version)` and `dal_bios_parser_destroy(struct dc_bios **dcb)`.

## Control Flow
No runtime control flow in the header. Implementations are expected to allocate/initialize parser state on create and release it on destroy.

## Dependencies
Includes `dc_bios_types.h`, which supplies `struct dc_bios`, `struct dc_context`, and `enum dce_version` dependencies used by the interface.

## Integration Points
Display initialization code uses this interface to bridge raw VBIOS tables into `dc_bios` services. The selected `dce_version` ties BIOS parsing behavior to the ASIC/display generation.

## Risks
The BIOS pointer has no size in `bp_init_data`, so safety depends on implementation-side BIOS validation. Passing the wrong DCE/DCN version can select incompatible table parsing paths.

## Test/Build Signals
Build signals include `dc_bios_types.h` type compatibility and symbol resolution for parser implementations. Runtime signals are parser creation success, safe destruction, and correct BIOS table access for the requested display generation.
