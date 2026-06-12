# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/command_table.h

## Purpose
`command_table.h` declares the legacy BIOS command-table interface used by the Display Core BIOS parser. It centralizes the callback surface that `command_table.c` fills after probing ATOM BIOS table revisions.

## Important APIs/Data Structures
The central data structure is `struct cmd_tbl`. It contains function pointers for digital encoder control, transmitter control, pixel clock programming, spread spectrum, display PLL adjustment, CRTC source selection, DAC control, load detection, timing programming, CRTC enable/memory request, external encoder control, display power gating, and DCE clock programming. The only declared function is `dal_bios_parser_init_cmd_tbl(struct bios_parser *bp)`.

## Control Flow
The header has no executable control flow. It defines the contract: construction code writes callbacks into `struct cmd_tbl`, and consumers must check or call the pointers through the BIOS parser object. Some members are legacy-only, such as DAC load detection and `select_crtc_source`.

## Dependencies
The header forward-declares `struct bios_parser` and `struct bp_encoder_control`, while the remaining parameter and enum types are expected to be visible through the including BIOS parser headers. It is tightly coupled to `command_table.c` and legacy ATOM command structures.

## Integration Points
`struct bios_parser` embeds or references this table so parser-facing operations can call BIOS commands without exposing the revision-specific implementation details. Clock-manager and link/encoder setup code indirectly depend on these function pointers through `dc_bios` function wrappers.

## Risks
The same tag name, `struct cmd_tbl`, is also declared by `command_table2.h` with a similar but not identical member set. Mixing legacy and firmware-parser headers in the same translation unit would be fragile. Unsupported members can remain NULL depending on BIOS revisions, so callers must respect parser capability checks.

## Test/Build Signals
The header is validated by C compilation of legacy BIOS parser users. API drift is most likely to appear as build failures in files that initialize or call `struct cmd_tbl`, while runtime gaps appear as unsupported BIOS operations on older ASICs.
