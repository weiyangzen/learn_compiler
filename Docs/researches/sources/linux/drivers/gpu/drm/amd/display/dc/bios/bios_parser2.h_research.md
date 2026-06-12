# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser2.h

## Purpose

`bios_parser2.h` declares the factory for the newer atomfirmware-based BIOS parser. It is the companion header for `bios_parser2.c` and is used by the parser interface layer to prefer modern BIOS parsing before falling back to the legacy parser.

## Important APIs/Data Structures

The only API is `struct dc_bios *firmware_parser_create(struct bp_init_data *init, enum dce_version dce_version);`. It returns a `dc_bios` base pointer for a successfully constructed atomfirmware parser or `NULL` if the BIOS image is missing, unsupported, or malformed for this parser.

## Control Flow

The header has no executable control flow. It enables factory control flow in `bios_parser_interface.c`: call the newer parser first, and only call the legacy parser if this factory returns `NULL`.

## Dependencies

Like the legacy parser header, this header does not include the type definitions it references. It relies on include order to provide `struct dc_bios`, `struct bp_init_data`, and `enum dce_version`.

## Integration Points

The primary integration point is `dal_bios_parser_create`, which includes this header and calls `firmware_parser_create`. The object returned by this factory is consumed through `dc_bios->funcs`, so this header does not expose implementation details or parser-specific callbacks.

## Risks

The header is intentionally thin but not self-contained. Any new translation unit including it without prior DC BIOS type declarations will fail to compile. The function name `firmware_parser_create` also differs from the file name and from `bios_parser_create`, so readers must know that it maps to the atomfirmware parser.

## Test/Build Signals

The main signal is that `bios_parser_interface.c` compiles and links with `bios_parser2.c`. A factory-level smoke test should show that supported ATOM 2.2+ BIOS images are accepted here and older images return `NULL` for fallback.
