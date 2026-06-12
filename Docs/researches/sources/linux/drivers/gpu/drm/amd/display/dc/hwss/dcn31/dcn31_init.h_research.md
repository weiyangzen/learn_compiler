# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn31/dcn31_init.h

## Purpose
This header declares the DCN 3.1 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn31_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
There is no executable logic. Include sites use the declaration to install the DCN31 HWSS tables.

## Dependencies
Only the opaque `dc` type and include guard are required.

## Integration Points
It is the public include boundary for `dcn31_init.c`.

## Risks
Declaration drift is the primary risk. Runtime behavior depends on the function tables in the implementation.

## Test/Build Signals
Compiler errors catch signature mismatch. Runtime signal is successful DCN31 HWSS construction.
