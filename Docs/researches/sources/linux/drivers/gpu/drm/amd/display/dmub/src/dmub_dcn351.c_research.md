# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c

## Purpose
Initializes runtime register offsets, masks, and shifts for DCN 3.5.1 using the DCN35 register shape. It provides the `init_reg_offsets` callback variant selected for `DMUB_ASIC_DCN351`.

## Important APIs/Data Structures
Exports `dmub_srv_dcn351_regs_init(struct dmub_srv *dmub, struct dc_context *ctx)`. The function writes into `struct dmub_srv_dcn35_regs *regs = dmub->regs_dcn35`, expanding `DMUB_DCN35_REGS()`, `DMCUB_INTERNAL_REGS()`, and `DMUB_DCN35_FIELDS()`.

## Control Flow
The function sequentially fills offsets, then masks, then shifts. It uses `ctx->dcn_reg_offsets[seg]` through `BASE_INNER()` so the table is computed at runtime instead of from fixed segment constants.

## Dependencies
Includes `dmub_srv.h`, `dmub_reg.h`, `dmub_dcn351.h`, and generated `dcn_3_5_1_offset.h` / `dcn_3_5_1_sh_mask.h`. Depends on `dc_context` carrying valid `dcn_reg_offsets`.

## Integration Points
`dmub_srv.c` installs this function as `hw_funcs.init_reg_offsets` for DCN351 while leaving the operational callbacks on the common DCN35 implementations.

## Risks
A missing or uninitialized `ctx->dcn_reg_offsets` will produce wrong register addresses. Since the function mutates a shared `dmub_srv_dcn35_regs` storage object, initialization order matters before any register access.

## Test/Build Signals
Compilation validates generated DCN351 symbols. Runtime signal is that DCN351 register initialization occurs before DMUB hardware operations and that DCN35 common callbacks work with the populated table.
