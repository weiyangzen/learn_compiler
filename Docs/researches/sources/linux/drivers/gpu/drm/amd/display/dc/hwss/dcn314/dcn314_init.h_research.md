# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn314/dcn314_init.h

## Purpose
This header declares the DCN 3.1.4 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and declares `void dcn314_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
The header contains no executable logic. It supports constructor calls from DCN314 resource setup.

## Dependencies
Only the opaque `dc` type and include guard are required.

## Integration Points
It is paired with `dcn314_init.c`, which installs DCN314 public/private HWSS tables.

## Risks
Declaration drift would break compilation. Runtime behavior depends on the implementation table remaining synchronized with DCN314 hardware needs.

## Test/Build Signals
Compiler checks catch signature mismatch. Runtime signal is successful DCN314 constructor use and functioning HWSS dispatch.
