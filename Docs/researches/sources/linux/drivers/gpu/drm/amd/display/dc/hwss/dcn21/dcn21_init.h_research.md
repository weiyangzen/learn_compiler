# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn21/dcn21_init.h

## Purpose
This header declares the DCN 2.1 hardware sequencer constructor.

## Important APIs/Data Structures
It forward declares `struct dc` and exposes `void dcn21_hw_sequencer_construct(struct dc *dc);`.

## Control Flow
The header has no executable logic. It enables resource/ASIC setup code to call the DCN21 constructor.

## Dependencies
Only an opaque `struct dc` declaration is required. The implementation owns the concrete HWSS table dependencies.

## Integration Points
It is the public boundary for `dcn21_init.c` and is used where the display core selects the DCN21 HWSS implementation.

## Risks
The closing comment references `__DC_DCN20_INIT_H__`, while the actual guard is `__DC_DCN21_INIT_H__`; this is cosmetic but can confuse audits. Signature mismatch would be caught at build time.

## Test/Build Signals
Build catches constructor declaration mismatches. Runtime signal is successful installation of DCN21 HWSS tables.
