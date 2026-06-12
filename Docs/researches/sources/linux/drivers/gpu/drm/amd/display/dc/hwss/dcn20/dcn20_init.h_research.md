# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.h

## Purpose
This header exposes the DCN 2.0 hardware sequencer constructor to the rest of the display core while hiding the function-table definitions inside the `.c` file.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn20_hw_sequencer_construct(struct dc *dc);`. No data structures are defined here beyond the opaque `dc` reference.

## Control Flow
There is no executable flow in the header. Include sites use the declaration to call the constructor during display-core initialization for the DCN20 generation.

## Dependencies
The header is intentionally light and depends only on the existence of `struct dc`. Include guards prevent duplicate declaration.

## Integration Points
This is the public include boundary for `dcn20_init.c`. Resource or ASIC construction code can include it without pulling all lower-level HWSS implementation headers.

## Risks
The trailing include-guard comment is correct for DCN20. The main risk is constructor signature drift between this declaration and the implementation, which would break builds.

## Test/Build Signals
Compiler coverage should catch declaration/definition mismatches and missing includes at constructor call sites. Runtime validation is indirect through successful DCN20 HWSS construction and subsequent `dc->hwss` calls.
