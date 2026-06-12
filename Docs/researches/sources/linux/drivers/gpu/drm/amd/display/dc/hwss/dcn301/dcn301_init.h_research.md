# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn301/dcn301_init.h

## Purpose
This header declares the DCN 3.0.1 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn301_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
There is no runtime flow in the header.

## Dependencies
Only the opaque `dc` type is required. The implementation manages all concrete HWSS dependencies.

## Integration Points
Resource construction includes this header to install the DCN301 HWSS tables.

## Risks
The closing comment says `__DC_DCN30_INIT_H__` while the actual guard is `__DC_DCN301_INIT_H__`; this is cosmetic but can mislead reviews. Signature drift would break compilation.

## Test/Build Signals
Compiler checks catch declaration/definition mismatch. Runtime signal is successful constructor use for DCN301.
