# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_interface.c

## Purpose

`bios_parser_interface.c` is the factory and destroy shim for AMD DC BIOS parsers. It hides the choice between the newer atomfirmware parser and the legacy ATOM parser from higher-level display code.

## Important APIs/Data Structures

`dal_bios_parser_create(struct bp_init_data *init, enum dce_version dce_version)` returns a `struct dc_bios *`. It first calls `firmware_parser_create`; if that returns `NULL`, it calls `bios_parser_create`.

`dal_bios_parser_destroy(struct dc_bios **dcb)` retrieves `*dcb` and delegates destruction to `bios->funcs->bios_parser_destroy`. The destroy callback is parser-specific and frees the concrete container.

## Control Flow

Creation is a two-step fallback flow: prefer atomfirmware parsing, then use legacy parsing for older ASICs or older BIOS table revisions. Destruction is a vtable dispatch through the constructed parser's `dc_vbios_funcs`.

## Dependencies

The file includes service and logging headers, the parser interface header, `bios_parser.h`, and `bios_parser2.h`. It depends on both parser implementations being linked into the build and on each parser installing a valid `bios_parser_destroy` callback into `dc_bios->funcs`.

## Integration Points

This is the main entry point for code that wants a parser without knowing the BIOS format. The returned `dc_bios` object is used through function pointers. The fallback behavior integrates the modern and legacy parser files into one factory contract.

## Risks

`dal_bios_parser_destroy` does not null-check `dcb`, `*dcb`, `bios->funcs`, or `bios->funcs->bios_parser_destroy` before dispatching. That is fine if callers obey the factory contract, but it is not defensive against partial construction or double-destroy. Creation silently falls back from modern to legacy parser, so debugging why the newer parser rejected an image requires instrumentation inside the constructors.

## Test/Build Signals

Build verifies both parser factory declarations and definitions. Runtime signals include modern BIOS images selecting `firmware_parser_create`, older images selecting `bios_parser_create`, malformed images returning `NULL`, and destroy nulling the caller's pointer through the parser-specific destroy function.
