# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.h

## Purpose
This header defines the DCN 3.5 HUBP field extension and public prototypes. Its main addition over DCN32 is the `HUBP_FGCG_REP_DIS` field used to control fine-grain clock-gating replacement behavior.

## Important APIs/Data Structures
`HUBP_MASK_SH_LIST_DCN35(mask_sh)` expands the DCN32 mask list and appends `HUBP_FGCG_REP_DIS`. `DCN35_HUBP_REG_FIELD_VARIABLE_LIST(type)` builds shift/mask struct contents by embedding `DCN32_HUBP_REG_FIELD_VARIABLE_LIST(type)` and adding the new FCGC field. The header defines `struct dcn35_hubp2_shift` and `struct dcn35_hubp2_mask`, then declares construction, FCGC control, pixel-format programming, surface config, and init.

## Control Flow
There is no executable flow. The macros determine struct layout and field availability for the DCN35 implementation.

## Dependencies
It includes `dcn31/dcn31_hubp.h` and `dcn32/dcn32_hubp.h`, inheriting their field and API surfaces. The struct-building macro depends on `DCN32_HUBP_REG_FIELD_VARIABLE_LIST`, which is expected to come from lower-generation HUBP headers.

## Integration Points
ASIC register table code uses `HUBP_MASK_SH_LIST_DCN35` to populate masks/shifts. `dcn35_hubp.c` accepts `struct dcn35_hubp2_shift` and `struct dcn35_hubp2_mask` in its constructor and casts them back to the common DCN20 shift/mask base after storing pointers.

## Risks
The derived shift/mask structs must remain layout-compatible with the common base fields expected by inherited helpers. If `HUBP_FGCG_REP_DIS` is omitted in hardware headers or masks, FCGC programming will target an invalid field. Any mismatch in the inherited DCN32 field list affects all DCN35 operations.

## Test/Build Signals
Successful compilation of DCN35 register tables is the first signal. Runtime validation should confirm `hubp35_set_fgcg` changes the intended clock-control field and that inherited DCN32 fields remain valid for surface, cursor, MALL, and p-state operations.
