# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c

## Purpose
`dce60_resource.c` builds resource pools for DCE 6.0, 6.1, and 6.4 display hardware. It adapts the DCE110-style pool wrapper to older DCE6 register maps and exposes three constructors for the sub-generations with different resource caps and PLL arrangements.

## Important APIs and Data Structures
- Public constructors: `dce60_create_resource_pool()`, `dce61_create_resource_pool()`, and `dce64_create_resource_pool()`.
- `dce60_res_pool_funcs` delegates validation and stream mapping to DCE100 helpers while providing DCE60-specific destroy, link encoder, and panel control creation.
- `res_cap`, `res_cap_61`, and `res_cap_64` set pipe/DDC/audio/stream encoder counts for each sub-generation.
- Static register tables cover DCE6 timing generators, IPP, transform, mem input, OPP, link/stream encoders, AUX/I2C, audio, DMCU, ABM, clock sources, panel control, and HWSEQ.
- Per-block creator helpers allocate DCE wrappers and call the appropriate DCE/DCE60 construct functions.

## Control Flow
Each public constructor allocates a `dce110_resource_pool` and calls a sub-generation construct function. The construct functions set BIOS register tables, pick caps, assign DC capability defaults, create DP and pixel clock sources based on BIOS external DP clock availability, create DMCU/ABM/IRQ service, create per-pipe TG/MI/IPP/XFM/OPP resources, create AUX plus hardware and software I2C engines, fill plane caps, disable DP clock sharing, call generic `resource_construct()`, and construct the DCE60 HW sequencer. Failures call `dce60_resource_destruct()` and return `NULL` to the caller.

## Dependencies
Dependencies include DCE6 and GMC6 register headers, DCE60 timing generator and HWSEQ code, DCE shared constructors, DCE100 resource validation/mapping helpers, DCE110 pool layout and casting macro, DCE60 IRQ service, BIOS clock information, and generic resource construction.

## Integration Points
- Used by hardware selection for older DCE6-family ASICs.
- Reuses the DCE100 validation model through `dce60_res_pool_funcs`.
- Uses DCE110 naming and data wrappers for several shared block types.
- Software I2C engines are created for each DDC, unlike some newer files that leave `sw_i2cs` null.

## Risks
- The three construct functions are highly duplicated; fixes to common allocation or cleanup logic must be applied consistently.
- PLL0 handling differs by generation and external DP clock availability; wrong selection can break DP or non-DP clock assignment.
- Static register arrays must align with each `res_cap*` value.
- Destruction assumes partially created arrays are safe to walk by `pipe_count` and `num_ddc` after construction failures.

## Test/Build Signals
- Build signals include successful compilation with DCE6 register headers and DCE100 helper linkage.
- Runtime signals include clean creation for DCE60/DCE61/DCE64 paths, correct DP clock source selection, no `dm_error()` allocation failures, successful DCE60 HW sequencer construction, and display validation through DCE100 callbacks.
