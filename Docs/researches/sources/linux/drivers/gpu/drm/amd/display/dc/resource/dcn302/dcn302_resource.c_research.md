# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c

## Purpose

This file constructs the DCN 3.0.2 resource pool. It provides ASIC-specific register mappings, resource caps, plane caps, debug defaults, panel defaults, DML bounding-box initialization, object constructors, resource callbacks, and cleanup for a five-pipe DCN 3.0 generation GPU.

Compared with the DCN301 pool, this implementation uses a plain `struct resource_pool` allocation, supports five timing/display instances, creates a DMUB PSR object, supports OEM I2C service creation, and delegates mode validation/watermark behavior mostly to common DCN30 helpers while exporting a DCN302-specific bandwidth bounding-box update function.

## Important APIs and Data Structures

- `res_cap_dcn302` declares five timing generators, OPPs, video planes, audio blocks, stream encoders, DDCs, and DSCs, one DWB, sixteen VMIDs, and two MPC 3D LUTs.
- `plane_cap` describes universal planes with ARGB8888, NV12, FP16, and P010 support, 16x upscale, and downscale factors tuned for this generation.
- `debug_defaults_drv` sets production-driver behavior such as dynamic MPC split, DCC enablement, 8K downscale source width, DMUB command table use, max line-buffer preference, and DML2 disabled.
- `panel_config_defaults` enables PSR and permits replay by default.
- Register tables for HUBBUB, VMID, DIO, VPG, AFMT, audio, stream encoder, clock source, HWSEQ, HUBP, DPP, OPP, OPTC, MPC, DSC, DWB, MMHUBBUB, AUX, I2C, link encoder, panel control, BIOS, DCCG, and ABM feed their matching constructors.
- `res_create_funcs` wires strap reading, audio creation, stream encoder creation, and HW sequencer creation into common `resource_construct()`.
- `dcn302_res_pool_funcs` exposes destruction, link/panel construction, DCN30 bandwidth validation, DCN30 watermark/DLG calculation, DML population, stream and DSC operations, writeback and MCIF setup, post-blend 3D LUT management, bounding-box update, panel defaults, startup, and tiling helpers.

## Control Flow

`dcn302_create_resource_pool()` allocates a zeroed generic `struct resource_pool`, calls `dcn302_resource_construct()`, and returns it on success. The constructor sets BIOS scratch registers, resource caps, function pointers, DC capability fields, color-pipeline feature bits, LTTPR capability flags, debug defaults, and VM helper state.

Resource creation proceeds through clock sources and DP clock source, DCCG, SoC bounding-box initialization, DML initialization with `dcn3_02_soc` and `dcn3_02_ip`, IRQ service creation, HUBBUB, DIO, per-pipe HUBP/DPP creation, OPP creation, timing generator creation, DMUB PSR creation, ABM creation, MPC and DSC creation, DWB/MMHUBBUB creation, AUX/I2C creation, and generic `resource_construct()` for audio, stream encoders, virtual resources, and 3D LUTs. The tail constructs the DCN302 hardware sequencer, publishes per-plane caps, sets ODM combine capacity, installs `cap_funcs`, and optionally creates an OEM DDC service from VBIOS firmware info.

`init_soc_bounding_box()` validates the ASIC revision, sets DML IP pipe counts and `clamp_min_dcfclk`, calls the common patcher under the FPU guard, and optionally imports BIOS SoC bounding-box data through `dcn302_fpu_init_soc_bounding_box()`. `dcn302_update_bw_bounding_box()` wraps the matching FPU helper for later clock/bandwidth updates.

On failure, `dcn302_resource_destruct()` releases the same families of objects in reverse-ish groups: stream encoders and child VPG/AFMT, DSCs, MPC, HUBBUB, DIO, DPP/HUBP/IRQ, AUX/I2C, OPP, timing generators, DWB/MMHUBBUB, audio, clock sources, DP clock, 3D LUTs, ABMs, PSR, DCCG, and OEM DDC service.

## Dependencies

The file depends on DCN302 init, DCCG, and IRQ service headers; common DCN30 object constructors; DCN20 DSC/resource helpers; DCE audio/AUX/I2C/clock/panel helpers; DMUB ABM/PSR helpers; link service for OEM DDC; DML DCN30/DCN302 FPU helpers; generated ASIC register offsets/masks; BIOS scratch-register definitions; and the common VM/resource infrastructure.

## Integration Points

The exported APIs are `dcn302_create_resource_pool()` and `dcn302_update_bw_bounding_box()`. The resource pool integrates with the display core through `dcn302_res_pool_funcs`, with DML through `dcn3_02_soc` and `dcn3_02_ip`, with BIOS through scratch registers, LTTPR queries, SoC bounding-box data, and OEM I2C firmware fields, and with DMUB through PSR and ABM objects.

## Risks

Most validation behavior is inherited from DCN30 helpers, so DCN302-specific capability mismatches must be reflected in the caps, DML tables, and resource counts rather than local validation logic. The destructor destroys `pool->irqs` inside the pipe loop when non-null; because the pointer is nulled by the destroy helper in common patterns this is likely intentional, but any change to IRQ teardown semantics could make repeated iterations risky. Resource counts are array-bound assumptions for register tables, so adding or reducing a hardware instance requires synchronized updates across `res_cap_dcn302`, register arrays, loops, and DML IP values.

## Test and Build Signals

Build coverage should catch constructor signature drift, generated register macro changes, missing DCN302 FPU symbols, and callback table mismatches. Runtime tests should cover five-display resource creation, PSR object availability, OEM I2C creation when VBIOS advertises it, DML validation through DCN30 paths, bounding-box updates after clock table changes, AUX/I2C probing, writeback creation, DSC allocation, and allocation-failure cleanup.
