# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn32/dcn32_hubp.h

## Purpose
This header defines the DCN 3.2 HUBP field additions and declares the DCN32-specific public functions. It extends DCN31 with MALL, VMPG/SubVP, and UCLK p-state force fields.

## Important APIs/Data Structures
`HUBP_MASK_SH_LIST_DCN32(mask_sh)` expands `HUBP_MASK_SH_LIST_DCN31` and adds `USE_MALL_SEL`, `USE_MALL_FOR_CURSOR`, `VMPG_SIZE`, `PTE_BUFFER_MODE`, `BIGK_FRAGMENT_SIZE`, `FORCE_ONE_ROW_FOR_FRAME`, `DATA_UCLK_PSTATE_FORCE_EN`, `DATA_UCLK_PSTATE_FORCE_VALUE`, `CURSOR_UCLK_PSTATE_FORCE_EN`, and `CURSOR_UCLK_PSTATE_FORCE_VALUE`. The prototypes declare p-state updates, MALL selection, SubVP buffering preparation, phantom HUBP post-enable, cursor attributes, init, and construction.

## Control Flow
There is no executable control flow. The macro defines which register fields are available to `REG_UPDATE` and related helper calls in the DCN32 implementation.

## Dependencies
It includes DCN20, DCN21, DCN30, and DCN31 HUBP headers. Its field list assumes generated register definitions for `HUBP0_DCHUBP_MALL_CONFIG`, `HUBP0_DCHUBP_VMPG_CONFIG`, and `HUBPREQ0_UCLK_PSTATE_FORCE`.

## Integration Points
The header is consumed by DCN32 resource/register table code and by later HUBP implementations that reuse DCN32 helpers. In particular, DCN401 and DCN42 include paths rely on `hubp32_cursor_set_attributes`, `hubp32_phantom_hubp_post_enable`, and `hubp32_prepare_subvp_buffering`.

## Risks
The p-state and MALL fields are performance/power sensitive. Missing or mis-mapped fields could compile but cause SubVP, cursor caching, or UCLK transition behavior to fail at runtime. Because the macro inherits the full DCN31 surface, any mismatch between DCN31 assumptions and DCN32 register specs can propagate.

## Test/Build Signals
The primary build signal is successful generation of DCN32 shift/mask structs and compilation of `dcn32_hubp.c`. Runtime signals include MALL selection taking effect, cursor p-state force toggling correctly, SubVP buffering behavior matching display timing expectations, and no register-access warnings for VMPG or UCLK fields.
