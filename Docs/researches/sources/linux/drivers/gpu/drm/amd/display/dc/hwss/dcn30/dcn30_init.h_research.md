# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn30/dcn30_init.h

## Purpose
This header exposes the DCN 3.0 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn30_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
No executable flow exists in the header. It enables generation/resource setup code to install the DCN30 HWSS tables.

## Dependencies
The header keeps dependencies minimal with only the opaque `dc` type and an include guard.

## Integration Points
It is included by `dcn30_init.c` consumers and by variant constructors such as DCN302/DCN303 that build from the DCN30 base.

## Risks
The only substantive risk is declaration drift with the implementation. Include-guard correctness protects repeated includes.

## Test/Build Signals
Compilation catches signature mismatch. Runtime confidence comes from successful DCN30 table construction and downstream HWSS calls.
