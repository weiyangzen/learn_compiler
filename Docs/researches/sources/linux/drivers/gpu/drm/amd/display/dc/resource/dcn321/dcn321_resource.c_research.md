# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c

## Purpose

This file constructs and tears down the DCN 3.2.1 display resource pool. It binds DCN 3.2.1-specific register offsets, masks, shifts, capabilities, factory functions, debug defaults, DML configuration, DML2 options, and resource function callbacks into the generic AMD display core resource framework.

## Important APIs/Data Structures

- `res_cap_dcn321` declares 4 timing generators, 4 OPPs, 4 video planes, 5 audio/stream encoders, 4 HPO DP stream encoders, 2 HPO DP link encoders, 5 PLLs, 1 DWB, 5 DDC engines, 16 VMIDs, 4 MPC 3D LUTs, and 4 DSCs.
- `plane_cap` describes universal DCN planes with per-pixel alpha, ARGB/NV12/FP16/P010 support, 16x upscale, and 6:1 downscale factors.
- `debug_defaults_drv` sets production debug defaults, including DML2 disabled by default, SubVP/FPO policy flags, ODM policy, unbounded requesting, cursor behavior, and memory low-power bits.
- `res_create_funcs` provides common resource construction callbacks for straps, audio, stream encoders, HPO DP encoders, and HW sequencer.
- `dcn321_res_pool_funcs` installs the DCN 3.2.1 resource-pool behavior: destroy, link encoder creation, panel control, DCN32 bandwidth/DML/watermark helpers, pipe acquisition, stream add/remove, writeback population, 3D LUT acquire/release, bounding-box update, SubVP phantom pipes, MALL way calculation, cursor sizing, and tiling defaults.
- Factory functions create AUX, I2C, clock sources, DIO, HUBBUB, HUBP, DPP, MPC, OPP, timing generators, link encoders, stream encoders, HPO DP encoders, HWSeq, DWB, MMHUBBUB, and DSC blocks.

## Control Flow

`dcn321_create_resource_pool` allocates `struct dcn321_resource_pool`, calls `dcn321_resource_construct`, and returns the embedded generic pool on success. On failure it breaks to debugger, frees the pool, and returns null.

`dcn321_resource_construct` initializes BIOS and register tables, sets `pool->base.res_cap`, reads pipe fuses through `read_pipe_fuses`, reduces the usable pipe count for fused pipes, asserts unexpected pipe-0 or full-DCN fuse conditions, updates DML IP max DPP/OTG counts, and installs `dcn321_res_pool_funcs`.

It then programs DC caps and color caps, reads VBIOS LTTPR capability when available, applies production debug defaults, initializes VM helper, creates clock sources and DP clock source, creates DCCG, initializes DML with `dcn3_21_soc` and `dcn3_21_ip`, creates IRQ service, HUBBUB, DIO, per-pipe HUBP/DPP/OPP/TG/ABM resources while skipping fused pipes, creates PSR, MPC, DSCs, DWB, MMHUBBUB, AUX and I2C engines, and calls `resource_construct` for common audio/encoder/HWSeq/LUT resources.

After construction it initializes the DCN32 hardware sequencer function table, copies plane caps into `dc->caps.planes`, sets capability callbacks, optionally creates an OEM DDC service, and configures DML2 options including SubVP/MALL callbacks and DC-power-limited options. Any failure jumps to `create_fail`, destructs partial resources, and returns false.

`dcn321_resource_destruct` mirrors construction by releasing stream encoders, HPO encoders, DSCs, MPC, HUBBUB, DPPs, IPPs, HUBPs, IRQs, AUX/I2C, OPPs, timing generators, DWB/MMHUBBUB, audio, clock sources, MPC LUT/shaper objects, DP clock source, ABM, PSR, DCCG, DIO, and OEM DDC service.

## Dependencies

This file includes DCN32 base resource headers and many block-specific headers for hubbub, hubp, DPP, OPTC, OPP, DSC, VPG, AFMT, stream/link encoders, HPO DP, APG, clock source, audio, DCCG, DWB, MMHUBBUB, ABM, PSR, AUX/I2C, VMID, DML, and private DC state. Register initialization depends on DCN 3.2.1 offset/mask headers and NBIO offsets.

It depends on shared DCN32 helper functions declared in `dcn32_resource.h`, especially bandwidth, DML population, watermark, SubVP, MALL, pipe, and panel-control helpers.

## Integration Points

- The generic resource manager enters through `dcn321_create_resource_pool`.
- `resource_construct` consumes `res_create_funcs` to create common audio, stream encoder, HPO, virtual, HWSeq, and LUT resources.
- `dcn321_res_pool_funcs` is the main integration surface for runtime resource operations.
- DML1 is initialized through `dml_init_instance`; DML2 options are prepared for later use and reinitialized in `dcn321_update_bw_bounding_box` when DML2 state exists.
- Pipe fuses affect resource-pool array population and DML IP limits.
- Link service integration appears in optional OEM DDC service creation and destruction.
- DC capability tables advertise color, cursor, SubVP, DP HPO, DSC, LTTPR, MALL, and ODM behavior to higher display code.

## Risks

- Resource construction uses many sequential allocations with shared failure cleanup. Missing a resource in the destructor would leak memory or leave partially initialized state.
- Pipe-fuse handling compacts usable hardware instances into resource-pool arrays. Bugs here can desynchronize hardware register instance numbers from logical pipe indices.
- The destructor calls IRQ destruction inside the per-pipe loop; the nulling behavior of `dal_irq_service_destroy` matters for avoiding repeated destruction.
- DCN32 shared helpers are reused heavily. Changes to `dcn32_resource.h` or helper behavior can affect DCN 3.2.1 validation, SubVP, MALL, and DET behavior.
- Many caps and debug defaults are hardcoded. Incorrect defaults can silently alter validation or power-management policy.
- DML2 is configured even though the production debug default sets `using_dml2 = false`; future changes must keep DML1 and DML2 options consistent.

## Test/Build Signals

- Build signals include successful expansion of DCN 3.2.1 register macros, resolution of all block constructors, and no missing members in `struct resource_funcs`, `resource_caps`, or DML2 option structs.
- Runtime smoke signals are successful display initialization, creation of all expected hardware blocks, no create-fail path, and correct `dc->caps.max_planes` after pipe-fuse handling.
- Feature validation should cover fused-pipe configurations, DP HPO paths, DSC creation, SubVP/MALL DML2 callbacks, OEM I2C service handling, 3D LUT allocation, DWB/MMHUBBUB creation, and bandwidth-bounding-box updates.
