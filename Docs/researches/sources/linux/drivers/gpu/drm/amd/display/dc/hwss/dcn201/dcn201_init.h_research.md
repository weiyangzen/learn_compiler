# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_init.h

## Purpose
This header exposes the DCN 2.0.1 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn201_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
There is no runtime flow in the header. Consumers include it and call the constructor during DCN201 display-core setup.

## Dependencies
The header has only an include guard and an opaque `dc` declaration, keeping dependencies minimal.

## Integration Points
It is paired with `dcn201_init.c` and used by ASIC/resource initialization code to install DCN201 HWSS tables.

## Risks
The risk is limited to declaration drift or an include-guard mismatch. The constructor assumes the implementation table remains in sync with the declaration.

## Test/Build Signals
Compiler checks catch signature mismatch. Runtime confirmation is successful population of `dc->hwss` and `dc->hwseq->funcs` for DCN201.
