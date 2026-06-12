# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser.h

## Purpose

`bios_parser.h` declares the creation entry point for the legacy ATOM BIOS parser implemented in `bios_parser.c`. It is a small internal header that lets the parser interface layer instantiate the old parser when newer atomfirmware parsing is not applicable.

## Important APIs/Data Structures

The only API is `struct dc_bios *bios_parser_create(struct bp_init_data *init, enum dce_version dce_version);`. The function returns a `dc_bios` base pointer on success and `NULL` on construction failure. It relies on `struct bp_init_data`, `enum dce_version`, and `struct dc_bios` being visible to the including translation unit through other included headers.

## Control Flow

The header itself has no executable control flow. Its declaration enables `bios_parser_interface.c` to attempt legacy parser construction after the newer parser fails. Inside the implementation, this function performs allocation, BIOS table validation, vtable installation, and command-helper setup.

## Dependencies

The header does not include dependencies directly beyond its guard. It assumes consumers have already included declarations for `struct bp_init_data`, `enum dce_version`, and `struct dc_bios`. In practice it is included by implementation files that already include `dc_bios_types.h` or parser interface headers.

## Integration Points

Its integration point is the parser factory path. `dal_bios_parser_create` includes this header and calls `bios_parser_create` as the fallback parser for older ASIC/VBIOS formats. The returned object is consumed through the `dc_bios` function table rather than through legacy-parser-specific APIs.

## Risks

Because the header depends on prior type declarations, include ordering matters. This is acceptable in the local code style but makes the header less self-contained. The generic name `bios_parser_create` also means callers must understand that it is specifically the legacy parser, not the atomfirmware parser.

## Test/Build Signals

A successful build of `bios_parser_interface.c` and `bios_parser.c` is the main signal. Linkage verifies that this declaration matches the definition in `bios_parser.c` and that the factory can call the legacy parser without conflicting with `firmware_parser_create`.
