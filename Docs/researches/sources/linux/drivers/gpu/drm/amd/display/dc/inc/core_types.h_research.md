# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/core_types.h

## Purpose
`core_types.h` is the central internal type graph for AMD DC. It ties together resource pools, pipe state, stream/plane resources, link resources, bandwidth outputs, DMUB commands, and full `dc_state` state snapshots used by validation and commit.

## Important APIs/data structures
`struct resource_funcs` defines the resource-management vtable: resource destruction, link initialization, encoder creation, bandwidth/global/plane validation, DML pipe population, link encoder assignment, pipe acquisition/release, stream add/remove, writeback population, bounding-box updates, DSC acquisition, phantom pipe setup, tiling defaults, cursor sizing, MCACHE programming, and encoder-switch state updates.

`struct resource_pool` stores arrays of hardware block instances: HUBP, DPP, OPP, timing generators, stream/link encoders, HPO encoders, DSC, DWB/MCIF, clock sources, audio, DCCG, HUBBUB, MPC, DIO, ABM, DMCU, PSR/replay, IRQs, and resource capability/function tables.

`struct pipe_ctx` is the per-pipe binding of plane state, stream state, plane resources, stream resources, link resources, clock source, PLL settings, link config, pipe topology links, DML register outputs, DET/MALL/mcache data, writeback pointers, update flags, pstate method, visual-confirm color, SubVP metadata, pixel-rate dividers, and wait state.

`struct resource_context`, `struct dc_state`, `struct bw_context`, `struct dcn_bw_output`, and `struct dce_bw_output` hold the persistent validation/commit snapshot and bandwidth results.

## Control flow
Validation builds or mutates `dc_state`, allocates resources into `resource_context`, populates DML inputs, calculates bandwidth/watermarks, sets `pipe_ctx.update_flags`, and hands the completed context to HWSS for programming. Resource functions manage acquisition/release and link encoder assignment as streams and planes change.

## Dependencies
This header includes nearly all relevant internal DC headers: `dc.h`, DCE/DCN calcs, DDC/BIOS types, memory input, HUBP, MPC, DWB, DIO, MCIF writeback, panel control, DMUB commands, power gating, SPL, encoders, clock source, audio, SMU/PSP, link HWSS, transform, DPP, and DML2 register types.

## Integration points
Almost every listed HW header connects through `resource_pool` or `pipe_ctx`. `hw_sequencer.h` consumes `dc_state`, `pipe_ctx`, `dc_dmub_cmd`, and block-sequence sizing. Bandwidth calculators write into `bw_context`; clock manager and resource code read it.

## Risks
The type is broad and stack-sensitive; comments explicitly warn that large fields should not be stack allocated. Duplicate or suspicious declarations appear, such as repeated `sw_i2cs` and an extra closing brace after `resource_context`, so full-project compilation is essential. Pointer ownership and refcounts in `dc_state` must stay consistent across cloned contexts.

## Test/build signals
Build signals are broad because most DC compilation units include this header. Runtime signals include successful state validation, atomic commit, link encoder reassignment, pipe splitting/ODM, DSC, writeback, SubVP/phantom pipes, suspend/resume, and leak-free `dc_state` reference handling.
