# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_afmt.h

## Purpose
This header defines the DCN3 audio formatter base interface, DCN30 wrapper, register descriptors, field metadata, function table, and constructor prototypes.

## Important APIs/Data Structures
Macros include `DCN30_AFMT_FROM_AFMT`, `AFMT_DCN3_REG_LIST`, `DCN3_AFMT_MASK_SH_LIST`, and `AFMT_DCN3_REG_FIELD_LIST`. Structures include `dcn30_afmt_registers`, `dcn30_afmt_shift`, `dcn30_afmt_mask`, generic `afmt_funcs`, generic `afmt`, and `dcn30_afmt`. It declares setup, mute, info update, DP/HDMI audio, and construction functions.

## Control Flow
The header itself has no runtime flow. It defines the dispatch contract used by `dcn30_afmt.c` and any code that holds an `afmt` base pointer.

## Dependencies
It depends on register helper macros like `SRI` and `SE_SF` at expansion sites, `container_of`, `struct dc_context`, audio types, and standard integer/bool definitions from surrounding includes.

## Integration Points
Resource code expands the register lists and constructs `dcn30_afmt`; stream/audio code calls the function table through `struct afmt`.

## Risks
The generic `afmt_funcs` includes optional power callbacks that may be null, so implementations must guard them. Register field lists must match all fields touched by the `.c` implementation.

## Test/Build Signals
Compile-time table initialization validates register names. Runtime signals include correct AFMT packet controls, audio source selection, channel enable bits, and memory power behavior.
