# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.h

## Purpose
This header exposes the DCN 3.0.2 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn302_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
There is no executable code in the header.

## Dependencies
The dependency surface is limited to the opaque `dc` type and include guard.

## Integration Points
Resource initialization includes this header to layer DCN302 overrides on the DCN30 base HWSS table.

## Risks
Only declaration drift is substantive. The behavior risk lives in the constructor and overridden power-gating routines.

## Test/Build Signals
Compilation catches signature mismatch. Runtime validation is successful DCN302 HWSS construction.
