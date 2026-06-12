# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c

## Purpose

This file builds the DCN 3.0.1 display resource pool used by the AMD display core for this ASIC family. It maps register lists into object-specific register tables, declares hardware capability limits, creates every display hardware object needed by `struct resource_pool`, wires DC resource callbacks, initializes DML with the DCN 3.0.1 IP and SoC bounding boxes, and tears the pool back down on failure or driver unload.

The implementation is also where ASIC-specific policy is set: pipe fuses are read, color pipeline capabilities are advertised, VBIOS LTTPR flags are imported, DCCG and IRQ services are selected, and DCN 3.0.1-specific FPU helper calls are wrapped inside `DC_FP_START()` / `DC_FP_END()`.

## Important APIs and Data Structures

- `struct dcn301_resource_pool` is the allocation wrapper whose `base` is returned as `struct resource_pool`.
- `res_cap_dcn301` advertises four timing generators, OPPs, video planes, audio blocks, stream encoders, DDCs, and PLLs, plus one DWB, sixteen VMIDs, two MPC 3D LUTs, and three DSC instances.
- `plane_cap` describes universal DCN planes with ARGB8888, NV12, FP16, and P010 support, per-pixel alpha, 16x upscale limits, and DCN301-specific downscale values.
- Register tables such as `clk_src_regs`, `audio_regs`, `stream_enc_regs`, `link_enc_regs`, `dpp_regs`, `opp_regs`, `hubp_regs`, `hubbub_reg`, `dccg_regs`, and `vmid_regs` bind generated register offsets and masks to object constructors.
- `res_create_funcs` delegates generic `resource_construct()` sub-creation for straps, audio, stream encoders, and HW sequencer.
- `dcn301_res_pool_funcs` is the central integration table. It exports destruction, link encoder creation, panel control creation, bandwidth validation via the DCN30 path, watermark/DLG calculation via DCN301 FPU wrappers, DML population, stream add/remove, DSC attachment, writeback population, MCIF arbitration, 3D LUT handling, bounding-box update, and tiling/startup helpers.
- `cap_funcs` currently exposes DCC compression capability through `dcn20_get_dcc_compression_cap`.

## Control Flow

`dcn301_create_resource_pool()` allocates `struct dcn301_resource_pool`, calls `dcn301_resource_construct()`, and returns `&pool->base` on success. Construction sets VBIOS scratch register pointers, chooses resource caps, fills DC caps/debug/config fields, initializes VM helper state, then creates objects in a strict dependency order.

The constructor creates pixel clock sources and a DP DTO clock source first, then DCCG. It validates and patches the SoC bounding box, optionally initializes SoC bounding-box data from BIOS-provided `bp_soc_bb_info`, optionally programs SMU watermark ranges, reads pipe fuses, reduces `dcn3_01_ip.max_num_dpp` and `max_num_otg`, and calls `dml_init_instance()` with `DML_PROJECT_DCN30`.

After DML setup, it creates IRQ service, HUBBUB, DIO, then loops over non-fused pipes to create HUBP, DPP, OPP, and timing generator objects. It adjusts `timing_generator_count`, `pipe_count`, and `mpcc_count` to the surviving pipe count. It then creates ABM instances, MPC, DSCs, DWB, MMHUBBUB, AUX engines, hardware I2C objects, generic audio/stream encoder resources, the hardware sequencer, plane capability entries, and final capability function hooks.

Failure follows a single `create_fail` path that invokes `dcn301_destruct()`. The destructor releases stream encoders and their VPG/AFMT children, DSCs, MPC, HUBBUB, DIO, pipe-level DPP/IPP/HUBP/IRQ objects, DDC/AUX/I2C state, OPPs, timing generators, DWB/MMHUBBUB, audio, clock sources, 3D LUT and shaper resources, DP clock source, ABMs, and DCCG.

## Dependencies

The file depends on DC core types (`dc.h`, `resource.h`, `core_types.h` through the header), DCN 3.0/3.0.1 hardware object headers, generated ASIC register offset and mask headers, DML/VBA headers, DCN301 FPU helpers, VM helper setup, BIOS/SMU interfaces, IRQ service construction, DMUB ABM, DCE AUX/I2C/audio/clock-source helpers, and common DCN20/DCN30 resource helpers.

## Integration Points

The exported entry point is `dcn301_create_resource_pool()`, which is selected by higher-level DC initialization for the matching ASIC. The populated `resource_pool` plugs into the rest of display core through `dcn301_res_pool_funcs`. DML integration happens through global `dcn3_01_soc` and `dcn3_01_ip`, including run-time pipe-fuse adjustment. BIOS integration occurs through scratch registers, LTTPR queries, and optional SoC bounding-box data. Power-management integration occurs through SMU watermark range programming and `update_bw_bounding_box`.

## Risks

The constructor mutates global DML IP bounding-box fields after reading fuses, so repeated initialization paths or shared assumptions about `dcn3_01_ip` can become fragile. The apparent duplicate declaration of `pipe_fuses` in the constructor would be a compile-time issue in normal C and should be treated as a high-signal source check. Resource allocation is long and sequential, so every new resource must be mirrored in `dcn301_destruct()` or failures will leak partially-created objects. The file relies on FPU sections for bounding-box and watermark paths; calling those helpers without the `DC_FP` guard would be unsafe on unsupported configurations.

## Test and Build Signals

Compile coverage should catch duplicate local declarations, missing register macro definitions, constructor prototype drift, and callback signature mismatches. Runtime bring-up should verify successful resource-pool construction, pipe-fuse reductions, DML initialization, display mode validation through the inherited DCN30 validator, watermark programming, AUX/I2C probing, and cleanup on injected allocation failures. Display tests should include fused-pipe configurations, DSC use, writeback, 3D LUT use, LTTPR-capable DP links, and suspend/resume paths that exercise ABM, DCCG, and clock-source teardown.
