# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_panel_cntl.h

## Purpose
This header declares the DCN31 panel-control object and debug PWM frequency limits.

## Important APIs/Data Structures
`MIN_DEBUG_FREQ_HZ` is 200 and `MAX_DEBUG_FREQ_HZ` is 6250. `struct dcn31_panel_cntl` only embeds `struct panel_cntl base`, reflecting that DCN31 direct register metadata is not stored here. The constructor takes `struct panel_cntl_init_data`.

## Control Flow
The header has no runtime control flow. It constrains debug PWM frequency handling through constants consumed by the C implementation.

## Dependencies
It includes `panel_cntl.h` and `dce/dce_panel_cntl.h`. The latter provides compatibility with shared panel-control data structures even though DCN31 panel operation is DMUB-driven.

## Integration Points
Resource creation uses `dcn31_panel_cntl_construct` to create a panel-control object whose functions send DMUB commands. The base panel-control interface remains the integration contract for link and backlight code.

## Risks
Because no register pointers are stored in `struct dcn31_panel_cntl`, any code expecting DCN301-style direct register access cannot use this type. Debug frequency constants must remain aligned with firmware-supported values.

## Test/Build Signals
Compile validation is mostly type-level. Runtime validation should focus on DMUB command paths and debug PWM frequency boundary behavior at 200 Hz and 6250 Hz.
