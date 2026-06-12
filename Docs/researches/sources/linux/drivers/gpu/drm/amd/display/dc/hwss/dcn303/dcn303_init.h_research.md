# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.h

## Purpose
This header declares the DCN 3.0.3 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn303_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
There is no executable flow.

## Dependencies
Only the opaque `dc` type and include guard are required.

## Integration Points
Resource setup includes this header to install DCN303-specific overrides on top of the DCN30 base table.

## Risks
Declaration drift would break builds. Runtime correctness depends on the constructor overriding all removed-register PG paths.

## Test/Build Signals
Compilation validates signature matching. Runtime signal is successful DCN303 HWSS construction.
