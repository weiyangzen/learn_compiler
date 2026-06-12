# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn10/dcn10_init.h

## Purpose
This header declares the DCN10 hardware sequencer constructor for code that needs to install DCN10 sequencing function tables into a `struct dc` instance.

## Important APIs/Data Structures
The only API is `void dcn10_hw_sequencer_construct(struct dc *dc);`. The only named data structure is the forward-declared `struct dc`, which owns the public `hwss` table and private `hwseq->funcs` table populated by the implementation.

## Control Flow
The header has no implementation. Its role is to let ASIC/resource initialization call the constructor without including the broader DCN10 hardware-sequencer implementation header.

## Dependencies
It has only an include guard and a forward declaration of `struct dc`. This keeps the constructor declaration lightweight and avoids pulling the full hardware sequencer private API into every caller.

## Integration Points
The corresponding `dcn10_init.c` implementation populates function tables using DCN10, DCE110, and selected DCN20 functions. Any DCN10 resource initialization unit can include this header to bind a `struct dc` instance to the DCN10 sequencer.

## Risks
The main risk is declaration duplication: `dcn10_hw_sequencer_construct()` is also declared by `dcn10_hwseq.h`, so signature changes must update both headers. A mismatch would be caught at build time or by conflicting declarations.

## Test/Build Signals
Build signals are successful inclusion from constructor callers and matching declaration against `dcn10_init.c`. Runtime validation is indirect: if the constructor is reachable and called, DCN10 display init should dispatch through the expected sequencer tables.
