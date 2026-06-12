# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_16cab77e68e4_0001: lines 1-2614
- chunk_59db75f50b77_0002: lines 2615-5119
- chunk_d1385bad47b6_0003: lines 5120-7582
- chunk_6a37bb1fea0c_0004: lines 7583-10143
- chunk_cca88c8c764d_0005: lines 10144-12733
- chunk_d2fb61b25e2d_0006: lines 12734-15425
- chunk_5ec9ec9e74e9_0007: lines 15426-16662

## Synthesized Findings

### chunk_16cab77e68e4_0001 lines 1-2614

# Chunk Research: chunk_16cab77e68e4_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 1-2614

## Scope

This chunk is the opening portion of the generated DCN 4.1.0 register offset header. It starts the MIT-licensed header guard `_dcn_4_1_0_OFFSET_HEADER` and then declares C preprocessor constants for SOC15-style display register offsets. Each hardware register is represented as a `reg...` macro containing the register offset plus a paired `reg..._BASE_IDX` macro selecting the display base segment used by access helpers.

The chunk contains no functions, structs, enums, or runtime code. Its API surface is entirely macro definitions consumed by DCN401 display, DMUB, IRQ, GPIO, clock, and resource code.

## APIs And Data Provided

- Header guard and licensing metadata:
  - SPDX identifier: `MIT`.
  - Copyright: 2024 Advanced Micro Devices, Inc.
  - Guard begins as `_dcn_4_1_0_OFFSET_HEADER`.
- Register offset macros:
  - Form: `#define regREGISTER_NAME 0x....`.
  - Used as numeric register offsets before adding the segment base.
- Segment-index macros:
  - Form: `#define regREGISTER_NAME_BASE_IDX N`.
  - `BASE_IDX` value `1` is used for DCCG-related registers in the first DCCG blocks.
  - `BASE_IDX` value `2` dominates the remaining display decoder/MMIO blocks in this chunk.
- Address-block comments:
  - Each block is introduced by `// addressBlock: ...` and `// base address: ...`.
  - Comments encode hardware block grouping and instance base, but the actual C API exposed to users is the flat macro namespace.

## Register Groups In This Chunk

- Lines 10-266: DCCG/DISP clock generation.
  - `dcn_dcec_dccg_dccg_dfs_dispdec` and `dcn_dcec_dccg_dccg_dispdec`.
  - Covers `DENTIST_DISPCLK_CNTL`, PHY PLL pixel-clock resync controls, DP/DSC/DPP DTO controls, clock-gating controls, DISPCLK/SOCCLK/SYMCLK controls, OTG pixel-rate controls for OTG0-OTG5, audio DTO controls, VSYNC latch/counter controls, and DCCG test/reset controls.
  - Includes HDMICHARCLK and PHYASYMCLK controls using base index `2` after the main DCCG base-index `1` range.
- Lines 267-832: DMU, DMCUB, RBBMIF, interrupt handler/control, display power gating.
  - `dcn_dcec_dmu_fgsec_dispdec`: DMCUB RBBMIF security control.
  - `dcn_dcec_dmu_rbbmif_dispdec`: RBBMIF timeout/status/interrupt registers.
  - `dcn_dcec_dmu_ihc_dispdec`: GPU timer read/start-position registers, many `DISP_INTERRUPT_STATUS_CONTINUE*` registers, and interrupt destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, HDCP, DIO, DCIO, AZ, AUX, DSC, and HPO.
  - `dcn_dcec_dmu_dmu_misc_dispdec`: DMU clock, SMU interrupt, deep-sleep allowance, and DMU clock-gating controls.
  - `dcn_dcec_dmu_dc_pg_dispdec`: display power-gating domain config/status registers, DCPG interrupt controls, IP request/status, and memory power request.
  - `dcn_dcec_dmu_dmcub_dispdec`: DMCUB memory-region offsets/tops, code-window registers, interrupt registers, fault-address registers, inbox/outbox rings, timers, scratch registers, GPINT data, memory power, control/reset, host interrupt CSR, and register mailbox messages.
- Lines 833-1062: Display writeback top and color pipeline.
  - `dcn_dcec_wb0_dispdec_dwb_top_dispdec`: DWB clock/memory power, flow-control, window/source dimensions, CRC, output, backpressure, host read, overflow, reset, and debug registers.
  - `dcn_dcec_wb0_dispdec_dwbcp_dispdec`: DWB HDR multiplier, gamut remap matrices, output gamma LUT controls, and RAMA/RAMB piecewise region/slope/offset controls.
- Lines 1063-1201: MMHUBBUB writeback and general MMHUBBUB.
  - `dcn_dcec_mmhubbub_mcif_wb0_dispdec`: MCIF writeback buffer manager state, buffer pitches/statuses, luma/chroma addresses and high parts, arbitration, pstate/self-refresh, QoS, VMID, buffer size/resolution, and timing controls.
  - `dcn_dcec_mmhubbub_mmhubbub_dispdec`: writeback watermarks, MMHUBBUB warmup, minimum TTO, control, SMU watermark control, outstanding counters, memory power, clock/reset, DMU interface error status, client unit ID, and warmup VMID control.
- Lines 1202-1579: HDA/Azalia audio controller, streams, endpoints, and input endpoints.
  - `dcn_dcec_hda_azf0controller_dispdec`: Azalia controller clock gating, audio DTO, DMA controls, RIRB/CORB controls, stream enable/format, converter/channel/status, allocation, FIFO, wall-clock, and debug controls.
  - `dcn_dcec_hda_azf0root_dispdec`: root global capabilities/control/status, CORB/RIRB base/size/pointers, interrupt controls, state-change/status, wake, and wall-clock counter.
  - `dcn_dcec_hda_az_misc_dispdec`: Azalia misc clock/PHY controls.
  - `dcn_dcec_hda_azf0stream0` through `stream15`: repeated two-register stream descriptors at staggered base addresses.
  - `dcn_dcec_hda_azf0endpoint0` through `endpoint7`: repeated two-register endpoint descriptors.
  - `dcn_dcec_hda_azf0inputendpoint0` through `inputendpoint7`: repeated two-register input endpoint descriptors.
- Lines 1580-2083: HUBBUB memory/display fabric and VM request interface.
  - `dcn_dcec_dchubbubl_hubbub_dispdec`: arbitration outstanding limits, saturation/QoS, DRAM state, retraining, urgency/self-refresh/pstate watermarks for sets A and B, MALL controls, surface-check addresses, VTG controls, global timer, reset/clock, performance measurement, timeout detection/interrupt, FMON, and debug.
  - `dcn_dcec_dchubbubl_hubbub_sdpif_dispdec`: SDPIF config, VM physical request, forced IO status, FB/AGP/HBM aperture and offset registers, security/no-alloc controls for pipes and data paths, request-rate limit, memory power, and MCACHE invalidation control.
  - `dcn_dcec_dchubbubl_hubbub_ret_path_dispdec`: return-path memory power, CRC, DCC statistics, compbuf controls, DET controls, decompression status, and debug.
  - `dcn_dcec_dchubbubl_hubbub_vmrq_if_dispdec`: VM context registers for multiple contexts, L2 protection/fault/default-page handling, VM aperture defaults, VM inv-eng controls/ack/status, VM debug/performance, page-table fault address/status, retire/dummy page registers, and requester fault counters.
- Lines 2084-2376: HUBP0, HUBPREQ0, HUBPRET0, cursor0.
  - `dcn_dcec_dcbubp0_dispdec_hubp_dispdec`: viewport, request-size, DCHUBP control, clock, VMPG/MALL, MCACHEID, debug, measurement, and MALL status.
  - `dcn_dcec_dcbubp0_dispdec_hubpreq_dispdec`: surface pitch, VMID, primary/secondary surface addresses and high parts for luma/chroma, surface control/flip/in-use tracking, TTU/QoS, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal delivery parameters, cursor settings, ref-to-pix frequency, DRQ limit, memory power/status, pstate force, and status registers.
  - `dcn_dcec_dcbubp0_dispdec_hubpret_dispdec`: HUBPRET control, memory power/status, read-line controls/values, underrun status, and arbiter control.
  - `dcn_dcec_dcbubp0_dispdec_cursor0_dispdec`: cursor control, position, hot spots, surface addresses/high parts, size, settings, request sizes, chunking, DST offset, and debug.
- Lines 2377-2614: Start of HUBP1/HUBPREQ1/HUBPRET1.
  - `dcn_dcec_dcbubp1_dispdec_hubp_dispdec`: HUBP1 equivalent of the HUBP0 register group, using base address comment `0x370`.
  - `dcn_dcec_dcbubp1_dispdec_hubpreq_dispdec`: HUBPREQ1 equivalent of HUBPREQ0, also with base address comment `0x370`.
  - `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec`: begins HUBPRET1 at line 2601 and includes only the first six registers in this chunk, ending at `regHUBPRET1_HUBPRET_READ_LINE0_BASE_IDX` on line 2614.

## Control Flow

There is no direct control flow in this header. Control flow is indirect through macro expansion in consumers:

- DCN401 resource construction macros such as `SR`, `SR_ARR`, `SRI`, and `SRI_ARR` combine `reg...` and `reg..._BASE_IDX` values with `ctx->dcn_reg_offsets[seg]` to populate register-address tables.
- DMUB DCN401 code uses a similar `REG_OFFSET_EXP(reg_name)` macro to create concrete register addresses from `BASE(reg..._BASE_IDX) + reg...`.
- Generic SOC15 access helpers in `dm_services.h` add `DCE_BASE.instance[0].segment[reg##_BASE_IDX]` and optional instance offsets when reading or writing registers.

The practical flow is: include this offset header, include the matching shift/mask header, expand a local register-list macro, then later perform reads/writes through helper macros that expect the offset and field metadata to agree.

## State Modeled

The header models static hardware address state, not mutable software state.

- Clock and timing state: DCCG, DISPCLK, DPPCLK, DSCCLK, DP DTO, audio DTO, VSYNC, OTG pixel rate, PHY PLL resync.
- Firmware/controller state: DMCUB memory map, code windows, interrupts, inbox/outbox mailboxes, timers, scratch registers, fault registers, GPINT.
- Interrupt state: display interrupt status/continuation and routing/destination registers.
- Power state: display power-gating domains, DMCUB memory power, DWB/MMHUBBUB/HUBBUB/HUBP/HUBPREQ/HUBPRET memory power.
- Writeback and color state: DWB flow, CRC, output controls, gamut matrices, output gamma LUT and piecewise RAM programming.
- Display memory/VM state: MCIF writeback buffers, HUBBUB watermarks, FB/AGP/HBM aperture, VM contexts, invalidation, page-table fault/debug state.
- Plane/cursor fetch state: HUBP/HUBPREQ surface addresses, flip tracking, TTU/QoS, viewport, prefetch/vblank/nominal delivery, cursor geometry and addresses.
- Audio state: Azalia controller/root/stream/endpoint registers.

## Dependencies

- Must be paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h` for field masks and shifts. Offsets alone do not identify bit fields.
- Included directly by at least:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- Depends on consumer-provided base resolution:
  - DC code uses `ctx->dcn_reg_offsets[seg]`.
  - DMUB/IRQ code defines or uses `DCN_BASE__INST0_SEG2`/`BASE(...)`.
  - SOC15 helpers use `DCE_BASE.instance[0].segment[...]`.
- Must remain synchronized with same-generation generated headers for masks/shifts and with hardware register block definitions. Nearby generation families include `dcn_4_2_0_offset.h` and earlier DCN 3.x offset headers, but offsets can differ by generation.

## Risks And Edge Cases

- Macro namespace is flat. Duplicate or generation-mismatched register names can silently bind consumer register tables to the wrong address if the wrong offset header is included.
- `reg..._BASE_IDX` is semantically as important as the offset. A correct offset with the wrong base index yields a wrong final MMIO address.
- Line 43 appears malformed: `regPHYPLLE_PIXCLK_RESYNC_CNTL_BASE_IDX` expands to `1                                                               1`. In normal expression contexts this can become invalid C tokenization (`1 1`) rather than a simple numeric value. This should be checked against the generator or upstream source before relying on that macro.
- This chunk cuts through the middle of the HUBPRET1 block. `regHUBPRET1_HUBPRET_READ_LINE1`, underrun, arbiter, and any following HUBP/HUBPREQ/HUBPRET instances are outside this range.
- Hardware instance patterns are only partially visible. HUBP0 and HUBP1 are present, but later HUBP instances likely appear in later chunks and are required to understand full plane count/register-array sizing.
- Commented address-block base addresses are not enough by themselves to calculate final addresses; consumers add segment bases and sometimes instance offsets.
- Generated register holes are intentional in places, but they are easy to misread as omissions. Examples include DMCUB regions skipping some region IDs, gaps in offset values, and DCCG ranges with non-contiguous offsets.
- Some similarly named audio DTO macros use `MODULE` while adjacent names use `MODULO`; consumers must use exact macro names from local register-list definitions.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_dcn_4_1_0_OFFSET_HEADER` is outside this chunk.
- The rest of the HUBPRET1 address block starts in the next chunk after line 2614.
- Later HUBP/HUBPREQ/HUBPRET/cursor instances are not visible here but are likely needed to complete DCN401 plane and cursor register-array mapping.
- Field-level semantics for every register require `dcn_4_1_0_sh_mask.h`, which is not part of this chunk.
- The C register-list macros that choose which of these defines are actually used live in DCN401 component headers and source files outside this chunk.
- The hardware-origin generation source for these offsets is not present in this header; any suspected typo or offset mismatch must be resolved against the generator/upstream register database.


### chunk_59db75f50b77_0002 lines 2615-5119

# Chunk Research: chunk_59db75f50b77_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`  
Line range: 2615-5119

## Scope Summary

This chunk is a generated AMD DCN 4.1.0 register-offset header slice. It contains preprocessor constants only: every visible hardware register is exposed as a `reg...` macro with a numeric register index, paired with a `reg..._BASE_IDX` companion macro. There are no functions, structs, enums, executable branches, or local includes in this line range.

The range starts at the tail of `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec`, continues through complete HUBP/HUBPREQ/HUBPRET/CURSOR register groups for DCBUBP instances 2 and 3, then covers DPP pipe instances 0 through 3 from CNVC/CM cursor/scaler/color-management/DPP-top blocks. The chunk ends inside the `dcn_dcec_dpp3_dispdec_cm_dispdec` color-management block at `regCM3_CM_GAMCOR_LUT_INDEX`.

There are 1198 non-`_BASE_IDX` register constants visible in this slice. All visible `_BASE_IDX` companion values are `2`, so this range belongs to the display register base segment selected by `BASE(2)` in consumers.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace for register table construction and MMIO access:

- Offset macros use the form `reg<block><instance>_<register>` and expand to hexadecimal register indices, for example `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCURSOR0_3_DMDATA_CNTL`, `regDSCL2_SCL_MODE`, and `regCM3_CM_GAMCOR_LUT_INDEX`.
- Base-index macros use the exact same name plus `_BASE_IDX`, for example `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS_BASE_IDX`. Consumers combine `BASE(reg..._BASE_IDX) + reg...`.
- Address-block comments preserve generated hardware grouping and per-instance base addresses. DCBUBP1 uses base `0x370`, DCBUBP2 uses `0x6e0`, DCBUBP3 uses `0xa50`, and DPP instances use bases `0x0`, `0x5ac`, `0xb58`, and `0x1104`.

Visible address-block coverage:

| Lines | Register count | Address block | Base |
| --- | ---: | --- | --- |
| 2615-2622 | 4 | tail of `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec` | `0x370` |
| 2625-2669 | 21 | `dcn_dcec_dcbubp1_dispdec_cursor0_dispdec` | `0x370` |
| 2670-2733 | 30 | `dcn_dcec_dcbubp2_dispdec_hubp_dispdec` | `0x6e0` |
| 2734-2893 | 78 | `dcn_dcec_dcbubp2_dispdec_hubpreq_dispdec` | `0x6e0` |
| 2894-2917 | 10 | `dcn_dcec_dcbubp2_dispdec_hubpret_dispdec` | `0x6e0` |
| 2918-2963 | 21 | `dcn_dcec_dcbubp2_dispdec_cursor0_dispdec` | `0x6e0` |
| 2964-3027 | 30 | `dcn_dcec_dcbubp3_dispdec_hubp_dispdec` | `0xa50` |
| 3028-3187 | 78 | `dcn_dcec_dcbubp3_dispdec_hubpreq_dispdec` | `0xa50` |
| 3188-3211 | 10 | `dcn_dcec_dcbubp3_dispdec_hubpret_dispdec` | `0xa50` |
| 3212-3257 | 21 | `dcn_dcec_dcbubp3_dispdec_cursor0_dispdec` | `0xa50` |
| 3258-3323 | 31 | `dcn_dcec_dpp0_dispdec_cnvc_cfg_dispdec` | `0x0` |
| 3324-3363 | 18 | `dcn_dcec_dpp0_dispdec_cm_cur_dispdec` | `0x0` |
| 3364-3553 | 93 | `dcn_dcec_dpp0_dispdec_dscl_dispdec` | `0x0` |
| 3554-3751 | 97 | `dcn_dcec_dpp0_dispdec_cm_dispdec` | `0x0` |
| 3752-3766 | 6 | `dcn_dcec_dpp0_dispdec_dpp_top_dispdec` | `0x0` |
| 3767-3832 | 31 | `dcn_dcec_dpp1_dispdec_cnvc_cfg_dispdec` | `0x5ac` |
| 3833-3872 | 18 | `dcn_dcec_dpp1_dispdec_cm_cur_dispdec` | `0x5ac` |
| 3873-4062 | 93 | `dcn_dcec_dpp1_dispdec_dscl_dispdec` | `0x5ac` |
| 4063-4260 | 97 | `dcn_dcec_dpp1_dispdec_cm_dispdec` | `0x5ac` |
| 4261-4276 | 6 | `dcn_dcec_dpp1_dispdec_dpp_top_dispdec` | `0x5ac` |
| 4277-4342 | 31 | `dcn_dcec_dpp2_dispdec_cnvc_cfg_dispdec` | `0xb58` |
| 4343-4382 | 18 | `dcn_dcec_dpp2_dispdec_cm_cur_dispdec` | `0xb58` |
| 4383-4572 | 93 | `dcn_dcec_dpp2_dispdec_dscl_dispdec` | `0xb58` |
| 4573-4770 | 97 | `dcn_dcec_dpp2_dispdec_cm_dispdec` | `0xb58` |
| 4771-4785 | 6 | `dcn_dcec_dpp2_dispdec_dpp_top_dispdec` | `0xb58` |
| 4786-4851 | 31 | `dcn_dcec_dpp3_dispdec_cnvc_cfg_dispdec` | `0x1104` |
| 4852-4891 | 18 | `dcn_dcec_dpp3_dispdec_cm_cur_dispdec` | `0x1104` |
| 4892-5081 | 93 | `dcn_dcec_dpp3_dispdec_dscl_dispdec` | `0x1104` |
| 5082-5119 | 18 | start of `dcn_dcec_dpp3_dispdec_cm_dispdec` | `0x1104` |

## Control Flow

There is no runtime control flow in this header slice. The effective flow is compile-time macro expansion:

1. A DCN 4.1.0 consumer includes `dcn_4_1_0_offset.h`, usually with `dcn_4_1_0_sh_mask.h`.
2. Resource or service macros concatenate register names using helpers such as `SRI_ARR(...)`, `SRI(...)`, or `REG_OFFSET_EXP(...)`.
3. The macro expansion resolves each register to `BASE(reg..._BASE_IDX) + reg...`, with `BASE(2)` used by all visible entries in this chunk.
4. Runtime code reads or writes the resulting offsets through AMDGPU display register helpers.

Direct visible consumers include `dmub/src/dmub_dcn401.c` and `dc/irq/dcn401/irq_service_dcn401.c`, both of which include this offset header and the matching mask/shift header. The broader DCN 4.0.1 resource path also constructs HUBP and DPP register arrays in `dc/resource/dcn401/dcn401_resource.h`, using the same macro families defined here.

## State and Data Structures

This chunk defines immutable constants, not in-memory state. The hardware state addressed by the constants includes:

- HUBPRET read-line state for instance 1: read-line value/status and interrupt registers.
- Cursor fetch and metadata state for instances 1, 2, and 3: cursor control, surface address low/high, size, position, hot spot, stereo control, destination offset, cursor memory power status/control, DMDATA address/control/QoS/status/software data, and HUBP 3D LUT address/control/DLG parameters.
- HUBP2/HUBP3 surface viewport state: surface/address/tiling config, primary/secondary viewport starts and dimensions for luma and chroma, MCACHE split coordinate, request size, hubp control, clock control, VM page config, MALL config/status, MCACHE ID config, debug buses, and measurement windows.
- HUBPREQ2/HUBPREQ3 fetch/request state: pitch, VMID, primary/secondary luma/chroma addresses, flip controls, surface in-use and earliest-in-use addresses, DCN expansion, TTU/QoS registers for surfaces and cursors, VM aperture/TLB settings, blank/destination/scaler timing, prefetch/vblank/flip/nominal parameters, per-line delivery, cursor settings, ref-to-pixel frequency conversion, memory power, UCLK p-state force, and status registers.
- CNVC_CFG0-3 converter state: surface pixel format, format control, floating-point bias/scale per color channel, color-keyer controls and color channels, alpha LUT, pre-dealpha, pre-CSC matrix/bias coefficients, coefficient format, pre-degamma, and pre-realpha.
- CM_CUR0-3 cursor color-management state: cursor color controls, FP scale/bias, and A/B matrix mode plus matrix coefficients.
- DSCL0-3 scaler state: coefficient RAM tap selection/data, scaler mode/tap control, 2-tap/manual replicate controls, luma/chroma horizontal and vertical scale ratios and initial phases, overscan/blanking/recout/MPC geometry, line-buffer format/memory, DSCL and OBUF memory power, EASF/scaler-control matrix settings, EASF ring estimation and bilateral-filter PWL segments, and ISHARP controls/PWL segments.
- CM0-2 complete color-management state in this chunk: post-CSC controls/matrices/bias, CM bias, gamma-correction LUT index/data/control, RAM A/B PWL start/end/region/offset controls, random seeds, memory power, test debug, dealpha, HDR multiplier, gamut-remap matrix, clamp/range/denorm controls, MPC alpha, shaper and 3D LUT controls/data/offsets, and final test debug.
- CM3 partial state: control, post-CSC matrix/bias, CM bias, gamma-correction control, and LUT index through line 5119.
- DPP_TOP0-2 top-level state: DPP control, required opportunistic clock, clock control, debug, debug bus, and host read.

## Dependencies

The chunk depends on the outer include guard and file-level license/header context defined outside the requested range. It does not include headers or declare dependencies directly.

Practical consumers depend on these definitions in several ways:

- `dmub_dcn401.c` uses `REG_OFFSET_EXP(reg_name)` as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`, so every listed DMUB register must have both offset and base-index macros.
- `irq_service_dcn401.c` similarly computes IRQ register offsets with `SRI(...)`/`SRI_DMUB(...)`, depending on the same naming convention and base-index pairing.
- `dcn401_resource.h` uses `SRI_ARR(name, block, id)` to build runtime register arrays for HUBP and DPP instances. Many names in this chunk are referenced there, including `HUBPREQ`, `HUBP`, `HUBPRET`, `CURSOR0_`, `CNVC_CFG`, `CM_CUR`, `DSCL`, `CM`, and `DPP_TOP`.
- Field-level masks and shifts are not in this file. Consumers pair these offsets with `dcn_4_1_0_sh_mask.h` and with higher-level DC display register structures.
- The numeric base indices rely on the local definition of `DCN_BASE__INST0_SEG2` and `BASE_INNER/BASE` helpers in consumers; this chunk only supplies the selector value `2`.

## Risks and Edge Cases

- This is generated hardware data. A one-digit offset or `_BASE_IDX` error can compile cleanly while causing runtime register access to hit the wrong display block.
- The range begins mid-address-block. Lines 2601-2614 contain the start of `HUBPRET1`, but this chunk only sees `HUBPRET1_HUBPRET_READ_LINE1` through `HUBPRET1_HUBPRET_READ_LINE_STATUS`.
- The range ends mid-address-block. `CM3` continues after line 5119 with `CM_GAMCOR_LUT_DATA`, `CM_GAMCOR_LUT_CONTROL`, RAM A/B PWL controls, memory-power/test-debug, shaper, 3D LUT, and related color-management offsets.
- The same logical register families repeat across instances, but the offsets are not simply interchangeable. DPP instance base spacing and DCBUBP instance base spacing differ, and cross-version DCN headers may define the same names at different offsets.
- Numeric gaps appear inside blocks, for example around HUBPREQ VM/TLB and surface-flip ranges. Code must not infer contiguous register ranges from surrounding macros.
- All visible base indices are `2`, while earlier file sections can use other base indices. Mixing symbols from the wrong generated header or wrong ASIC family may still compile if names match but will target the wrong MMIO address.
- `DPP_REG_LIST_DCN401_COMMON_RI` in `dcn401_resource.h` references full CM register families. Because this chunk only contains the beginning of `CM3`, full validation of DPP3 color-management coverage requires later chunks.

## Unresolved Cross-Chunk References

- Previous chunk content is needed for the complete `HUBPRET1` block before line 2615, and likely for earlier HUBP/HUBPREQ/CURSOR instance 0/1 definitions used by the same `HUBP_REG_LIST_DCN401_RI(id)` macro.
- Later chunk content is needed for the rest of `CM3` after line 5119 and for subsequent DPP3/DPP4+ or other display blocks in the same oversized header.
- Field masks, shifts, and bit semantics for every register named here live in the matching `dcn_4_1_0_sh_mask.h` or related generated headers, not in this offset slice.
- The exact set of initialized instances and how many DPP/HUBP pipes are exposed on a given ASIC is determined by DCN 4.0.1 resource creation code outside this chunk.
- Register generation provenance is not visible here. Any intentional reserved gaps, renamed registers, or DCN 4.1.0-specific differences from earlier DCN versions must be resolved against adjacent chunks or the generator source.


### chunk_d1385bad47b6_0003 lines 5120-7582

# Chunk Research: chunk_d1385bad47b6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 5120-7582

## Scope

This chunk is a middle slice of the generated AMD DCN 4.1.0 register-offset header. It defines preprocessor constants for register offsets and matching `*_BASE_IDX` selectors. The range contains no executable C, function bodies, structs, enums, or inline helpers.

The slice starts inside the `regCM3_CM_GAMCOR_*` color-management gamma-correction block, continues through DPP top instance 3, MPC MPCC blend/composition blocks, MPC config registers, MPCC output gamma blocks 0-3, and most of MPCC MCM blocks 0-3. It ends in the middle of the `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_*` matrix coefficient sequence.

## APIs And Data Defined

- The public API surface is the macro namespace exported by this generated header. Each hardware register normally has two macros: `reg...` for the offset and `reg..._BASE_IDX` for the base-address segment index.
- In this requested range there are 2,407 `#define` lines: 1,204 register-offset macros and 1,203 matching base-index macros. The one-count difference is because line 7582 defines `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A`, while its `_BASE_IDX` partner is on the next line outside the chunk.
- `regCM3_*` definitions at the beginning finish part of a CM3 color-management block using base index `2`. Visible registers include `CM_GAMCOR_LUT_DATA`, `CM_GAMCOR_LUT_CONTROL`, RAM A/B gamma-correction control, start/slope/base/end/offset, region registers 0-33, HDR multiplier, memory power status, dealpha, coefficient format, and test/debug index/data registers.
- `regDPP_TOP3_*` covers DPP top instance 3 at address block `dcn_dcec_dpp3_dispdec_dpp_top_dispdec`, base address `0x1104`, base index `2`. It exposes DPP control, soft reset, CRC value/control, and host read control offsets.
- `regMPCC0_*` through `regMPCC3_*` define four repeated MPCC composition instances at base addresses `0x0`, `0x54`, `0xa8`, and `0xfc`, with base index `3`. Each instance exposes top/bottom mux selection, OPP ID, control, state-machine control, update-lock selection, top/bottom gain, alpha multiplier, background color, output color, status, memory power control, and debug register offsets.
- `regMPC_*`, `regCFG_*`, `regADR_*`, `regCUR_*`, and `regHUBP*_*` definitions under the MPC config address block expose global MPC and muxing controls: output muxing, clock gating, underflow/status flags, cursor multiplexer registers, pipeline and debug controls, test/debug index/data, 3D LUT muxing, CGTT status, MPCC status/query debug registers, HUBP status for instances 0-3, and MPC memory power controls.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*` define four repeated output-gamma blocks at base addresses `0x0`, `0x178`, `0x2f0`, and `0x468`, base index `3`. Each block includes OGAM control, LUT index/data/control, RAM A/B start/slope/base/end/offset/region registers, memory power controls, and optional 3D LUT fast-load select/status registers.
- `regMPCC_MCM0_*` through most of `regMPCC_MCM3_*` define MPCC matrix/color-management blocks at base addresses `0x0`, `0x2c0`, `0x580`, and `0x840`, base index `3`. Visible fields include MPC mode and enable, pre/post color-space-conversion coefficients for matrices A and B, bias and scale registers, 1D LUT RAM A/B programming registers, first and second gamut-remap coefficient matrices, memory power control, and 3D LUT fast-load control.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is indirect and compile-time:

1. DCN 4.1.0 display driver code includes this offset header with the matching mask/shift header.
2. Register-list macros paste symbolic names into `reg...` and `reg..._BASE_IDX` tokens.
3. Register access helpers combine the offset with a base segment selected by the base index, then use the resulting MMIO address for read, write, update, polling, or table initialization.
4. Higher-level display paths use those register tables to program color management, output gamma, MPCC blending, output muxing, cursor routing, memory power state, and debug/status reads.

Because the chunk is data-only, a change here does not introduce branches or calls. It can still change driver behavior by redirecting later MMIO operations to the wrong register or segment.

## State And Data Effects

- The macros themselves have no mutable state and perform no reads or writes.
- The constants represent hardware MMIO address data. Consumers use them to affect DCN display state, including gamma-correction LUT contents, DPP instance 3 control/reset/CRC state, MPCC composition configuration, MPC mux selection, output gamma RAMs, MCM color matrices, 1D LUTs, 3D LUT fast-load controls, cursor muxing, underflow/status registers, and memory power controls.
- The `*_BASE_IDX` values are part of the address calculation contract. In this chunk, DPP/CM3-related registers use base index `2`, while MPC/MPCC/OGAM/MCM-related registers use base index `3`.
- The repeated instance blocks encode hardware stride and instance mapping through distinct macro names and offsets. For example, MPCC instances stride by `0x54`, MPCC OGAM instances by `0x178`, and MPCC MCM instances by `0x2c0`.
- The register order mirrors generated hardware block layout. Consumers usually depend on names rather than order, but order helps detect missing pairs and truncated chunk boundaries.

## Dependencies

- This header depends on the generated ASIC register-map source for DCN 4.1.0; the authoritative semantics of each register are not encoded in this offset-only file.
- Field meanings require the matching DCN 4.1.0 mask/shift header, expected to live beside this file as `dcn_4_1_0_sh_mask.h`.
- Runtime access depends on AMDGPU display register helpers and generated register-list macros that token-paste `reg...` and `reg..._BASE_IDX` names into address tables.
- Absolute MMIO addresses require external base-address tables or macros for base index `2` and base index `3`; this chunk only supplies per-block offsets and selector indexes.
- The visible register families are consumed by DCN display components responsible for color management, DPP top programming, MPC/MPCC composition, output gamma, MCM gamut remap, cursor muxing, and debug/status collection.

## Risks And Invariants

- The main invariant is exact fidelity to the generated DCN 4.1.0 register map. A single wrong numeric offset or base index can silently make the driver program the wrong MMIO register.
- Offset macros and `*_BASE_IDX` macros must remain paired. This chunk begins after earlier `regCM3_CM_GAMCOR_CONTROL` and `regCM3_CM_GAMCOR_LUT_INDEX` definitions and ends before one required `_BASE_IDX`, so whole-file validation must account for cross-chunk continuation.
- Token-pasting consumers require exact macro names. Renaming, changing instance numbers, or changing suffix order can cause compile failures or incorrect table entries even when values look plausible.
- Repeated MPCC, OGAM, and MCM instance blocks are highly regular. Copy/paste or generation drift between instances may compile cleanly while targeting the wrong instance, especially around stride boundaries such as `0x54`, `0x178`, and `0x2c0`.
- Base index `2` versus `3` is a critical address-space distinction in this chunk. Accidentally carrying one block's base index into another block would preserve local offset shape but change the absolute register address.
- The macro namespace mixes prefixes such as `regMPCC_MCM*` and `regMPCC_MCM*_MPC_MCM_*`. The difference appears intentional and should not be normalized without checking generated source data.
- Some status/debug and power-control registers can affect hardware sequencing when consumed incorrectly. Offset mistakes in memory power or fast-load registers can cause display bring-up, color-programming, or diagnostics failures.

## Unresolved Cross-Chunk References

- Lines before 5120 contain the start of the CM3 color-management block, including nearby post-CSC, bias, `CM_GAMCOR_CONTROL`, and `CM_GAMCOR_LUT_INDEX` macros. This chunk only sees the continuation from `CM_GAMCOR_LUT_DATA` onward.
- Lines after 7582 contain the missing `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A_BASE_IDX`, the rest of the MCM3 second gamut-remap matrix B coefficients, and later DCN 4.1.0 register blocks.
- The matching mask/shift definitions are outside this chunk, so field-level behavior and legal bit values cannot be verified here.
- The C source files that build register tables and invoke MMIO helpers are outside this chunk; this report infers consumers from macro naming and standard AMD display register-header usage.
- The hardware-generation inputs that explain gaps, aliases, and instance strides are not visible in this chunk.


### chunk_6a37bb1fea0c_0004 lines 7583-10143

# Chunk Research: chunk_6a37bb1fea0c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 7583-10143

## Scope

This chunk is a declarative slice of AMD DCN 4.1.0 register-offset definitions. It contains preprocessor constants only: `reg...` register offset macros plus matching `reg..._BASE_IDX` macros. There are no functions, structs, enums, or executable statements in this range.

The line window starts in the middle of the `MPCC_MCM3` address block and ends in the middle of the `DP2` address block. Inside the complete portion of the chunk, address-block comments divide the register map into MPC output color-space conversion, OPP/ABM/output-pipe blocks, OPTC/ODM/OTG timing blocks, and DIO DP/DIG encoder blocks.

## APIs And Register Surface

The API exposed by this chunk is the macro namespace consumed by the AMD display driver register-access tables. Each logical register appears as an offset macro and almost always a paired `_BASE_IDX` macro. The offset value is the register address relative to the generated address-space model, while `_BASE_IDX` selects the register base segment used by AMD's generated register helpers.

Major register families visible in this chunk:

- `regMPCC_MCM3_*` at lines 7583-7603 completes the visible tail of MCM3 second gamut-remap, memory power, and 3D LUT fast-load registers. The first visible line is only a `_BASE_IDX` for a register whose offset definition is in the previous chunk.
- `regMPC_OUT*` and `regMPC_OCSC_*` at lines 7606-7748 cover MPC output muxing, denorm controls, clamp values, per-output CSC modes and coefficient banks A/B for outputs 0-3, plus OCSC test debug index/data.
- `regABM0_*` through `regABM3_*` at lines 7751-8075 expose four adaptive backlight management blocks. Each ABM instance includes PWM user/ambient/target/current/final/minimum levels, update sample rate, locks, ACE controls, histogram/luma statistics, bin shift flags/indexes, result index/data, and backlight master lock.
- `regDPG*`, `regFMT*`, `regOPPBUF*`, `regOPP_PIPE*`, and `regOPP_PIPE_CRC*` at lines 8079-8399 define four OPP instances. These cover display pattern generator controls/status, formatter clamp/dither/bit-depth/420/422 controls, OPP buffer controls, pipe control, and pipe CRC control/masks/results.
- `regDSCRM*` and OPP top-level registers at lines 8407-8435 provide DSC forward configuration per instance plus global `OPP_MEM_PWR_CTRL`, `OPP_DEBUG_CONTROL`, and `OPP_ABM_CONTROL`.
- `regODM0_*` through `regODM3_*` at lines 8439-8523 expose four ODM input blocks with global control, CRTC/OPP IDs, memory power control/status, debug controls, and spare registers.
- `regOTG0_*` through `regOTG3_*` at lines 8527-9475 expose four timing-generator instances. Each instance includes horizontal/vertical timing, blanking, sync, trigger, force-count, flow/stereo/interlace/status, snapshots, interrupts, update locks, CRC windows and readbacks, static screen, 3D, global sync, manual controls, DRR controls, M constants, request/update/pstate/spare registers.
- `regGSL_*`, `regOPTC_*`, and `regODM_MEM_*` at lines 9479-9495 provide OPTC miscellaneous/global sync and ODM memory power controls/status.
- `regDP0_*` and `regDP1_*` at lines 9499-10001 define complete DisplayPort encoder blocks for instances 0 and 1. The visible surface includes link control, pixel format, MSA colorimetry/misc/timing, video timing and M/N, link framing, DPHY training/symbol/CRC/fast-training, TU and secondary-data controls, audio M/N, MSE/MSO controls/status, ALPM, GSP, symbol counters, panel replay, and double-buffer controls.
- `regDIG0_*` and `regDIG1_*` at lines 9691-10120 define digital front/back-end and HDMI/TMDS-related encoder controls for instances 0 and 1, including FE/BE enable/clock/control, output CRC, test/random patterns, FIFO control, HDMI metadata/audio/ACR/VBI/infoframe/generic packets, HDCP I2C controls, TMDS controls, AFMT, and DIG version.
- `regDP2_*` begins at lines 10123-10143 with the start of DisplayPort encoder instance 2. Only the first ten non-`_BASE_IDX` DP2 registers are in this chunk, ending at `regDP2_DP_VID_N`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

- Address-block comments identify the hardware block and declared base address.
- Register macros are grouped by hardware instance and then by register order within that block.
- Every normal offset macro is followed by a `_BASE_IDX` macro, which external AMD register-access code uses with generated register lists and field/mask headers.

External driver code supplies the actual control flow by including this header, choosing register macros for a hardware generation, and performing MMIO reads/writes through AMD display register helper macros.

## State

The chunk encodes static hardware-address metadata rather than mutable software state. The important state dimensions are:

- Register identity: macro names such as `regOTG2_OTG_MASTER_EN` or `regDP1_DP_SEC_CNTL7`.
- Register offset: hexadecimal constants such as `0x1c5d` for `regOTG2_OTG_MASTER_EN` or `0x2292` for `regDP1_DP_SEC_CNTL7`.
- Register base index: paired constants, usually `2` for OPP/OPTC/DIO blocks in this chunk and `3` for MPC/ABM-related blocks. These base indexes are part of the generated AMD register-addressing contract.
- Hardware instance replication: several blocks repeat with regular instance strides. Examples include ABM bases `0x0`, `0x104`, `0x208`, `0x30c`; OPP pipe bases `0x0`, `0x168`, `0x2d0`, `0x438`; ODM bases `0x0`, `0x40`, `0x80`, `0xc0`; OTG bases `0x0`, `0x200`, `0x400`, `0x600`; and DIO DP/DIG bases `0x0`, `0x490`, `0x920`.
- Incomplete boundary state: line 7583 is a base-index macro whose matching offset macro is before this chunk, and line 10143 is an offset macro whose matching base-index macro is after this chunk.

## Dependencies

This header slice depends on the rest of the AMD DCN generated register-header set:

- Field and mask definitions in adjacent generated headers for DCN 4.1.0. This file supplies offsets only; bit layouts are not present here.
- AMD display-core register tables that reference these macro names to build per-generation `reg_offsets`, `shift`, and `mask` tables.
- MMIO read/write helper macros in the AMD DRM display driver that combine `reg...` offsets with `_BASE_IDX` values.
- The hardware register map for DCN 4.1.0 display controller blocks, including MPC, MPCC/MCM, OPP, OPTC/OTG/ODM, DIO DP, DIG, HDMI, TMDS, HDCP, and ABM units.
- The surrounding portions of `dcn_4_1_0_offset.h`, because this chunk starts and ends inside generated hardware-block groups.

## Risks

- Macro names and values are part of the build-time contract for AMD display code. Renaming or removing a macro can break compilation in register-table initializers even though this file has no executable logic.
- Wrong offsets or `_BASE_IDX` values can cause driver reads/writes to target the wrong MMIO register. The risk is high for repeated instance blocks because many names differ only by an instance number while offsets follow similar but not always visually obvious strides.
- The chunk includes timing-generator control registers such as update locks, master enable, global sync, interrupts, DRR, and pstate controls. Bad mappings in these macros could affect modeset timing, vblank/interrupt behavior, variable refresh, or display synchronization.
- DP/DIG/HDMI/TMDS register definitions cover link training, stream metadata, audio packetization, HDCP I2C controls, ALPM, GSP, symbol counters, and panel replay. Misaddressing these registers can cause link bring-up, audio, content protection, or low-power display regressions.
- The generated pattern is easy to damage mechanically. A missing `_BASE_IDX`, swapped instance prefix, or copied offset from a sibling instance might not be caught by C syntax checks.
- Because the chunk begins and ends mid-block, local-only review cannot prove completeness for `MPCC_MCM3` or `DP2`; the adjacent chunks must be checked before making claims about those full blocks.

## Unresolved Cross-Chunk References

- The matching offset definition for `regMPCC_MCM3_MPC_MCM_SECOND_GAMUT_REMAP_C31_C32_A_BASE_IDX` is outside this chunk, immediately before line 7583. The full `MPCC_MCM3` MCM/3D LUT/gamut-remap block requires the previous chunk.
- Earlier `MPCC_MCM3` register families, including the start of first and second gamut-remap coefficient groups, are outside this range. This chunk only contains the tail of that block.
- `regDP2_DP_VID_N` at line 10143 is missing its paired `_BASE_IDX` within this chunk; the definition continues at line 10144 and beyond. The complete `DP2` block, and likely subsequent DIO instances, require the next chunk.
- Bit-field meanings, access types, reset values, and programming sequences are not visible in this offset-only header. They must be researched in companion mask/shift headers, AMD display register programming code, or hardware documentation.
- No include sites are visible in this chunk. The exact consumers that instantiate these macros into `dcn_4_1_0` register tables must be resolved elsewhere in the AMD display driver tree.


### chunk_cca88c8c764d_0005 lines 10144-12733

# Chunk Research: chunk_cca88c8c764d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 10144-12733

## Scope

This chunk is a generated AMD DCN 4.1.0 register-offset header slice. It is not executable C; its API surface is the collection of preprocessor symbols mapping named display-engine registers to numeric offsets plus paired `_BASE_IDX` constants.

The range starts in the middle of the `dcn_dcec_dio_dp2_dispdec` register block: the visible first line is only `regDP2_DP_VID_N_BASE_IDX`, while the corresponding `regDP2_DP_VID_N` offset and earlier DP2 registers are in the previous chunk. It then covers complete blocks for DIO `DIG2`/`DP3`/`DIG3`, AFMT, DME, VPG, DOUT I2C, DIO misc, DIG stream mapper, DCIO, UNIPHY, PWRSEQ, DSC, DCOH PHY mux/AUX/HPD, and HPO top. It ends after `regDP_STREAM_MAPPER_CONTROL1` in the `dcn_dcec_hpo_dp_stream_mapper_dispdec` block, leaving the rest of that block to the next chunk.

## APIs And Data Contracts

- Each register has the generated contract `#define reg<name> <offset>` followed by `#define reg<name>_BASE_IDX <base_index>`. This chunk contains 2380 visible `#define` lines: 1190 register offsets and 1190 `_BASE_IDX` definitions.
- The dominant base index is `2`, used by DIO, DCIO, DCOH, PWRSEQ, DSC, AUX, and HPD registers. The HPO registers at the end use base index `3`, visible in `regHPO_TOP_*_BASE_IDX` and `regDP_STREAM_MAPPER_CONTROL*_BASE_IDX`.
- Address-block comments are part of the generated register-map metadata. They associate a family of symbols with a hardware block name and a block base address, for example `dcn_dcec_dio_dig2_dispdec` at base `0x920`, `dcn_dcec_dcio_dcio_uniphy1_dispdec` at base `0x360`, and `dcn_dcec_dcoh_dp_aux3_dispdec` at base `0x150`.
- Consumer code generally includes this file through ASIC-specific register lists and uses these symbols as compile-time constants for MMIO register tables, register access macros, and per-engine address translation. The field definitions and masks are not present in this offset header.
- Repeated instance families expose a stable naming pattern: `DP2`/`DP3`, `DIG2`/`DIG3`, `AFMT0`-`AFMT3`, `DME0`-`DME3`, `VPG0`-`VPG3`, `DCIO_UNIPHY0`-`DCIO_UNIPHY3`, `DSCC0`-`DSCC3`, `DSCCIF0`-`DSCCIF3`, `DSC_TOP0`-`DSC_TOP3`, `DP_AUX0`-`DP_AUX3`, and `HPD0`-`HPD3`.

## Control Flow And Structure

There is no runtime control flow in this chunk. The effective structure is generated, ordered register data:

- Lines 10144-10312 finish the visible tail of `DP2`, covering DP video M/N timing, framing, DPHY training/test/CRC/fast-training, transfer-unit controls, secondary-data and audio packet registers, MST/MSE registers, MSO, GSP, ALPM, symbol counters, and panel replay control.
- Lines 10315-10742 define full `DIG2`, `DP3`, and `DIG3` DIO encoder blocks. `DIG2` and `DIG3` include front-end controls, test/CRC/FIFO, HDMI packet/control/status/audio/ACR/infoframe/generic-packet, HDCP, TMDS, and DIG version registers. `DP3` mirrors the DP link/video/DPHY/secondary/MSE/MSO/ALPM/counter/panel-replay pattern visible for `DP2`.
- Lines 10745-11054 enumerate per-DIG AFMT, DME, and VPG blocks for instances 0-3. AFMT includes audio/infoframe/sample and memory power registers; DME has control and memory control; VPG has generic, GSP, SPD, VSC, HDR metadata, and MPEG packet registers.
- Lines 11057-11191 cover DIO support blocks: an empty visible `hdcp1kp` address block marker, DOUT I2C control/status/data/timing/interrupt registers, DIO misc status/scratch/BIST/interrupt registers, and DIG stream mapper controls for `DIG0`-`DIG6`.
- Lines 11195-11865 define DCIO and DCIO chip/pad/PHY-related registers, then four UNIPHY reserved-control arrays of 58 registers each for UNIPHY0-3.
- Lines 11869-11902 define PWRSEQ and panel backlight/GPIO-related offsets.
- Lines 11905-12478 define DSC compressor blocks for instances 0-3. Each instance includes 60 `DSCCn_*` offsets, one `DSCCIFn_DSCCIF_CONFIG0`, and five `DSC_TOPn_*` offsets.
- Lines 12481-12718 define DCOH top, PHY mux, DisplayPort AUX, and HPD blocks. The AUX blocks repeat 16 registers per instance, while HPD blocks repeat five registers per instance.
- Lines 12721-12733 begin HPO register coverage with top clock/hardware controls and the first two DP stream mapper controls.

## State And Invariants

- This header stores no mutable state. Hardware state is represented indirectly by the registers named here; writes and reads occur in consumers outside this chunk.
- Register definitions are intended to be paired: every complete visible offset has a same-name `_BASE_IDX` on the following line. The exception is the first visible line, which is a `_BASE_IDX` whose offset partner is just before the chunk boundary.
- Within repeated blocks, offsets are mostly contiguous but not gap-free. Examples include DP gaps around secondary-data and ALPM registers, AUX gaps before `AUX_PHY_WAKE_*`, and DCOH/PHY mux spacing. Consumers must use the explicit constants rather than deriving offsets by incrementing.
- Instance spacing is visible but should be treated as generated data, not an algorithmic promise: DP2 starts at offsets around `0x2366` in the previous chunk and continues here through `0x23cb`; DP3 spans `0x248a`-`0x24ef`; DIG2 spans `0x22db`-`0x2339`; DIG3 spans `0x23ff`-`0x245d`.
- Several families encode reserved or placeholder hardware addresses, especially `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`. Despite the reserved names, these are still exported offsets and may be required by generated tables or low-level PHY handling.
- Base-address comments and `_BASE_IDX` constants must remain consistent with the generated ASIC map. Changing either without regenerating the rest of the register headers risks misaddressing MMIO.

## Dependencies

- This file depends on AMD's generated DCN 4.1.0 ASIC register database. It is paired with other generated headers for shifts, masks, and register field definitions under the same `asic_reg/dcn` include tree.
- Linux AMDGPU Display Core code depends on these register names being stable across include tables and macros. The offsets are architecture-specific and must match the DCN 4.1.0 hardware register layout.
- The register families depend conceptually on DisplayPort, HDMI, DSC, HPD, AUX, PHY mux, power sequencing, and DCIO hardware blocks. The operational sequencing for programming these registers is implemented elsewhere.
- Cross-version neighbors such as `dcn_4_2_0_offset.h` contain similar names and patterns, but values and block coverage are ASIC-specific. Consumers should include the correct versioned header rather than sharing constants across DCN revisions.

## Risks

- Chunk-boundary risk: the range begins with a dangling `_BASE_IDX` for `regDP2_DP_VID_N`; any chunk-local parser that expects offset/base pairs to start on an offset line will report a false mismatch.
- Chunk-boundary risk: the range ends inside `dcn_dcec_hpo_dp_stream_mapper_dispdec` after `regDP_STREAM_MAPPER_CONTROL1`; later controls in that block are outside this report.
- Generated-header risk: manual edits to offsets, `_BASE_IDX` values, or address-block comments can silently break MMIO register access. These constants should be regenerated from the authoritative register database.
- Pairing risk: code generators or validators should account for paired definitions and avoid treating `_BASE_IDX` symbols as independent registers.
- Derivation risk: repeated instance layouts look regular, but gaps and per-block base indexes make arithmetic derivation unsafe without validating against the explicit definitions.
- Reserved-register risk: names containing `RESERVED` are still part of the exported register namespace. Removing them because they appear unused can break table shape assumptions or hardware bring-up/debug paths.
- Version-drift risk: nearby DCN versions expose similar symbol names, so accidental include-path mixing can compile while targeting wrong offsets.

## Unresolved Cross-Chunk References

- The beginning of `dcn_dcec_dio_dp2_dispdec`, including `regDP2_DP_LINK_CNTL` through `regDP2_DP_VID_N`, is before line 10144 and must be researched in the previous chunk.
- The rest of `dcn_dcec_hpo_dp_stream_mapper_dispdec`, including controls after `regDP_STREAM_MAPPER_CONTROL1`, starts after line 12733 and belongs to the next chunk.
- Any shift/mask definitions for these offsets are not visible here; they should be researched in the corresponding DCN 4.1.0 mask/shift headers.
- Runtime users that program these registers, including link encoder, AUX, HPD, DSC, DCIO, and power-sequencing code, are outside this header slice.
- The generated source database and scripts that produced this header are not visible in the chunk, so provenance and regeneration rules remain cross-file concerns.


### chunk_d2fb61b25e2d_0006 lines 12734-15425

# Chunk Research: chunk_d2fb61b25e2d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 12734-15425

## Scope

This chunk is a generated-style AMD DCN 4.1.0 ASIC register offset header segment. It contains no functions, structs, enums, or executable C statements. Its API surface is a dense sequence of preprocessor constants mapping named display/audio hardware registers and indirect debug indexes to numeric offsets, plus matching `*_BASE_IDX` constants for direct register macros.

The requested range starts inside `dcn_dcec_hpo_dp_stream_mapper_dispdec`: line 12734 is the trailing `regDP_STREAM_MAPPER_CONTROL1_BASE_IDX`, followed by `CONTROL2` through `CONTROL5`. The block declaration and first controls are in the previous chunk. The range ends exactly at `ixMPCC_MCM3_ID12_MPCC_MCM_SECOND_GAMUT_REMAP`; the next block, `otg0_otgdebugind`, starts after this chunk at line 15427.

The range contains 2,353 `#define` lines: 1,245 register/index names and 1,108 `*_BASE_IDX` companion macros.

## APIs And Data Defined

The chunk defines C preprocessor constants used by AMDGPU display code and generated register-access tables. Normal `reg*` names represent MMIO register offsets; `reg*_BASE_IDX` names identify the register base/aperture index that access helpers use alongside the offset. `ix*` names represent indirect/debug index IDs and do not have `*_BASE_IDX` companions in this range.

Major direct register groups:

- HPO HDMI and FRL/stream encoder blocks: `regHDMI_LINK_ENC_*`, `regHDMI_FRL_ENC_*`, `regHDMI_STREAM_ENC_*`, `regAFMT4_*`, `regDME4_*`, `regVPG4_*`, and `regHDMI_TB_ENC_*`, all using base index 3.
- HPO DP stream encoders 0-3: `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{5..8}_*`, `regVPG{5..8}_*`, and `regDP_SYM32_ENC{0..3}_*`. These use base index 2.
- HPO DP link/PHY blocks: `regDP_LINK_ENC{0..3}_*` and `regDP_DPHY_SYM32{0..3}_*`, also base index 2.
- Display link power/control and DPCS system blocks: `regDLPC_*`, `regDPCSSYS_CR{0..3}_*`, and `regRDPCSTX{0..3}_*`.
- Host HDA/AZ audio controller and streams: `regAZCONTROLLER0_*`, `regAZENDPOINT0_*`, `regAZINPUTENDPOINT0_*`, `regAZROOT0_*`, and `regAZSTREAM{0..7}_0_*`, mostly base index 0 with alias registers using base index 1.
- DCEC HDA/AZ audio controller and streams: generic HDA registers such as `regGLOBAL_CAPABILITIES`, plus `regAZCONTROLLER1_*`, `regAZENDPOINT1_*`, `regAZINPUTENDPOINT1_*`, `regAZROOT1_*`, and `regAZSTREAM{0..7}_1_*`, using base index 3.

Indirect/debug index groups:

- CNVC and CM debug IDs: `ixID*_CNVC_*` and `ixID*_CM_*`.
- Writeback and MPC/MPCC debug IDs: `ixID*_WB_*`, `ixID*_MPC_OUT*`, and `ixMPCC{0..3}_*`.
- MPCC OGAM/MCM debug IDs: `ixMPCC_OGAM{0..3}_*` and `ixMPCC_MCM{0..3}_*`.

Several names intentionally share the same numeric offset because they address different fields or aliases within the same hardware register. Examples visible here include HDA CORB/RIRB control/status/size registers, immediate command data/index registers, AZ stream `FIFO_SIZE` and `FORMAT`, and stream link-position alias registers.

## Control Flow

There is no direct runtime control flow in this chunk. The preprocessor simply exposes constants to any translation unit that includes this header.

Runtime behavior is introduced by consumers outside this file. Driver code selects these macros when programming DCN 4.1.0 display hardware paths: HDMI FRL/TB, DP HPO stream/link/symbol encoders, DPCS transmitter lanes, HDA audio controllers/streams, and debug/diagnostic muxes. Access helpers combine a `reg*` offset with the associated `*_BASE_IDX` to read or write the correct register space.

The visible layout encodes repeated hardware instances rather than branches:

- DP stream, APG, DME, VPG, SYM32, link, DPHY, DPCSSYS CR, and RDPCSTX blocks are repeated for instances 0-3 with monotonically increasing base addresses.
- HDA stream descriptors are repeated for streams 0-7 in two address spaces: host HDA (`*_0`, base indexes 0/1) and DCEC HDA (`*_1`, base index 3).
- MPCC debug IDs are repeated for MPCC instances 0-3.

## State And Data Effects

The header itself has no storage and mutates no software state. All values are compile-time constants.

The constants are stateful in their hardware meaning. Consumers can use these addresses to control or observe:

- HDMI HPO link/FRL/TB encoder configuration, packet generation, ACR, CRC, encryption, FIFO status, and memory power controls.
- DP HPO stream encoder muxing/audio, APG packet/audio info generation, VPG generic packets, DME controls, SYM32 video MSA/SDP/CRC/ALPM/memory-power controls, and DPHY training/SST/MST/FEC/interrupt/status registers.
- DPCS transmitter control and PLL update override registers.
- HDA command rings, response rings, immediate command interfaces, DMA position buffers, wall-clock aliases, and output stream descriptor registers.
- Display debug snapshots for CNVC, CM, writeback, MPC OCSC, MPCC, OGAM, and MCM.

Because this file is only offsets, all locking, ordering, polling, reset sequencing, register field masks, and side-effect management must be supplied by consuming code and related mask/shift headers.

## Dependencies

This chunk depends on the broader generated register header contract used by AMD display code:

- Register access macros elsewhere must know how to interpret `regFOO` plus `regFOO_BASE_IDX`.
- Field mask/shift definitions for these registers are not in this offset header; they are expected in sibling DCN 4.1.0 mask/shift headers or generated register lists.
- The address block comments and base-address comments document the generator's hardware block grouping, but they are comments only and are not compiled.
- Consumers must include this file in contexts where macro names like `regDP_SYM32_ENC0_DP_SYM32_ENC_CONTROL` and `ixMPCC0_ID01_MPCC_SEL_DB` do not collide with other ASIC-generation headers.
- Hardware correctness depends on the DCN 4.1.0 register map, including the base-index spaces 0, 1, 2, and 3 that appear in this chunk.

## Risks And Invariants

- Chunk boundaries are not semantic C boundaries. The start is a continuation of the DP stream mapper block, and the end precedes the OTG debug-index blocks. Per-file summaries must merge these edges with adjacent chunk reports.
- Numeric offsets and base indexes are the primary invariant. Changing either side of a `reg*`/`reg*_BASE_IDX` pair can redirect reads/writes to the wrong hardware aperture.
- Instance repetition is regular but not interchangeable. Stream encoder instances, APG/DME/VPG numbering, DPHY numbering, DPCS lanes, HDA stream indexes, and MPCC debug IDs must remain aligned with hardware instance numbering.
- Alias offsets are intentional. Deduplicating or "fixing" repeated numeric values would be risky because repeated offsets often represent separate fields in the same HDA register or explicit alias windows.
- The empty `dcn_dcec_dio_hdcp1kp_pkdbdec` block at lines 15222-15225 declares only an address block/base comment with no macros in this slice. A tool that expects every block to define at least one register would mis-handle it.
- `ix*` indirect/debug constants use small local indexes beginning at zero or one, while `reg*` constants use MMIO offset spaces. Mixing these categories in generated tables or accessors would be a serious bug.
- Base index values vary across adjacent subsystems. Host HDA uses base indexes 0/1, HPO DP uses 2, and HDMI/DCEC HDA use 3; code that assumes one base index for the whole chunk would be wrong.

## Unresolved Cross-Chunk References

- The `dcn_dcec_hpo_dp_stream_mapper_dispdec` block begins before line 12734, including the block comment and `regDP_STREAM_MAPPER_CONTROL0`/`CONTROL1` offset definitions.
- The next debug-index families begin after line 15425 with `otg0_otgdebugind`; those are outside this report.
- Sibling mask/shift headers for the registers named here are outside the requested range.
- Call sites that use these constants through AMDGPU register access helpers are outside this header chunk.
- The generator or authoritative source that produced this offset map is not visible here, so this report cannot validate the numeric offsets against hardware documentation.


### chunk_5ec9ec9e74e9_0007 lines 15426-16662

# Chunk Research: chunk_5ec9ec9e74e9_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 15426-16662

## Scope

This chunk is the final slice of the generated DCN 4.1.0 register offset header. It contains preprocessor constants for indirect-indexed display/audio register offsets, plus the closing `#endif` for `_dcn_4_1_0_OFFSET_HEADER`.

The line range covers OTG debug indirect blocks, Azalia/HD-audio F2 codec endpoint/root/input endpoint indirect blocks, audio descriptor and sink-info tables, CRC result channels, Azalia stream latency/FIFO blocks, and repeated Azalia F0 output/input endpoint maps.

## APIs and Data Surface

This header exposes no functions, structs, or runtime API entry points. Its public surface is C preprocessor macros consumed by AMD display driver register-access code. In this chunk all compiled symbols are `#define` constants with `ix` prefixes, indicating indexed/indirect offsets rather than direct `reg...` MMIO offsets.

Major macro groups in this slice:

- `ixOTG0_*` through `ixOTG3_*`: OTG debug data offsets `OTG_DBG_DATA1` through `OTG_DBG_DATA10`, SCL interface, and DOUT interface offsets. The `otg2_otgdebugind` group also includes shared-looking `ixDCIO_DEBUG_ID` and `ixDCIO_DEBUG1B` through `ixDCIO_DEBUG22` constants.
- `ixAZALIA_F2_CODEC_*`: F2 output codec converter, pin-control, configuration-default, speaker/channel allocation, descriptor, multichannel, lipsync/HBR, sink-info, codec status, LPIB, coding/format-change, wireless display, keepalive, and parameter offsets.
- `ixAUDIO_DESCRIPTOR0` through `ixAUDIO_DESCRIPTOR13`: descriptor-table element offsets.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_*` sink-info offsets: manufacturer/product IDs, sink description length, two port IDs, and `ixSINK_DESCRIPTION0` through `ixSINK_DESCRIPTION17`.
- `ixAZALIA_INPUT_CRC[0-1]_CHANNEL[0-7]` and `ixAZALIA_CRC[0-1]_CHANNEL[0-7]`: per-channel CRC result offsets.
- `ixAZALIA_F2_CODEC_INPUT_*`: F2 input converter and input pin-control offsets, including multichannel enables, HBR, LPIB, input status, infoframe, and channel-status low/high.
- `ixAZALIA_F2_CODEC_ROOT_*` and `ixAZALIA_F2_CODEC_FUNCTION_*`: root/function node metadata and controls such as vendor/device ID, revision, subordinate node count, power state, subsystem ID, converter synchronization, reset, group type, supported rates/formats, and power states.
- `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`: identical five-offset stream blocks for FIFO size, latency counter control, worst-case latency count, cumulative latency count, and cumulative request count.
- `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*`: identical 69-offset output endpoint maps for converter capabilities/control, pin capabilities/control, audio descriptors, multichannel controls, sink-info entries, hot-plug/unsolicited response, channel status override, LPIB, format/status interrupts, audio enable status, and `ENDPOINT_FGCG_REP_DIS`.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: identical 23-offset input endpoint maps for input converter capabilities/control and input pin-control state.

All address-block comments in this chunk report `base address: 0x0`, so each numeric value is an offset within the selected indirect block rather than a complete physical address.

## Control Flow

There is no executable control flow. The chunk is generated declarations only: address-block comments, base-address comments, `#define` constants, blank lines, and the header guard terminator.

The implied runtime flow is outside this file:

1. Driver code selects an indirect hardware block or indexed register aperture.
2. It uses one of these `ix...` constants as the register index/offset within that block.
3. Companion shift/mask headers and register helper macros perform field packing, reads, and writes.

This chunk itself performs no validation, no register access, and no sequencing of hardware operations.

## State and Hardware Meaning

The constants name hardware-visible registers, not software-owned state. The visible state domains are:

- OTG debug observation state for four output timing generators, exposing debug-data windows and selected scaler/output interface taps.
- Display Core IO debug state, visible in the `otg2_otgdebugind` group as `DCIO_DEBUG_ID` and several debug index offsets.
- Azalia F2 output audio endpoint state: converter stream format/stream ID/digital converter controls, pin sense/configuration/defaults, speaker and channel allocation, ACP/audio descriptor access, multichannel output enables, lipsync/HBR reporting, ELD/sink information access, channel-status overrides, output status, LPIB snapshots, coding/format-change status, wireless-display ID, and remote keepalive.
- Azalia F2 input endpoint state: input converter format/stream ID/digital converter controls, input pin sense/configuration/defaults, channel allocation, multichannel input enables, HBR, LPIB snapshots, input status, infoframe, and channel-status reporting.
- Azalia root/function codec state: codec identity, revision, node topology, function power state, subsystem ID response words, converter synchronization, reset, supported rates/formats, and power-state capabilities.
- Audio stream instrumentation state for 16 F0 streams: FIFO sizing and latency/request counters.
- Per-endpoint F0 output state for endpoints 0-7: each endpoint has a local offset map beginning at converter widget capabilities and ending at endpoint fine-grain clock-gating repeat disable.
- Per-input-endpoint F0 state for input endpoints 0-7: each endpoint has a smaller local map for input converter and input pin status/control.

Repeated endpoint and stream groups deliberately reuse the same local offset values for each instance. The endpoint number is encoded in the macro name, not in the offset value.

## Dependencies

This chunk depends on the rest of the generated AMD display register model:

- The header guard starts near the top of `dcn_4_1_0_offset.h`; this chunk only closes it. Earlier chunks define the direct `reg...` offsets and other `ix...` blocks.
- Companion `dcn_4_1_0_sh_mask.h` macros are needed to interpret or update bitfields inside the registers named here.
- AMD display register access helpers must know which indirect aperture/address block corresponds to comments such as `azendpoint_f2codecind`, `azf0endpoint0_endpointind`, or `otg0_otgdebugind`.
- Hardware-generated register documentation is needed for enum values and access semantics behind controls such as digital converter control, unsolicited response, HBR, LPIB snapshot control, format-change status, hot-plug control, input status, power state, reset, and FGCG repeat disable.
- C source using these constants must include this header in a context where duplicate macro names from other ASIC generations are avoided or selected intentionally.

## Risks and Gotchas

- The file is generated and highly repetitive. Manual edits or script-based transformations can easily introduce instance skew across `AZF0ENDPOINT0-7`, `AZF0INPUTENDPOINT0-7`, or `AZF0STREAM0-15`.
- Repeated local offsets are expected. For example, every F0 output endpoint starts at `0x0001` and ends at `0x0070`; consumers must select the correct indirect endpoint block rather than assuming globally unique offsets.
- `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`. This alias appears intentional, but code generators or audits that expect one name per value may flag it incorrectly.
- The `otg2_otgdebugind` block includes `ixDCIO_DEBUG_*` definitions not repeated under OTG0, OTG1, or OTG3. That asymmetry may be a generated placement detail, not proof that DCIO debug registers are physically owned only by OTG2.
- Several names describe status, interrupt status, reset, hot-plug, unsolicited response, and snapshot controls. Offset constants alone do not define read/write side effects; read-modify-write code must rely on field masks and hardware semantics.
- F2 codec offsets use larger verb-like values such as `0x2200`, `0x3707`, `0x7f0c`, while F0 endpoint indirect maps use compact local offsets such as `0x0001`, `0x0024`, and `0x0068`. Mixing these two address models would target the wrong indexed register.
- The chunk ends the file at line 16662. Any downstream process expecting additional definitions after `azf0inputendpoint7_inputendpointind` should treat the absence as end-of-header, not a missing next chunk.

## Unresolved Cross-Chunk References

- The opening license, header guard, and the earlier direct register-offset sections are outside this chunk. This slice only contains the final indirect blocks and the guard close.
- The preceding chunk defines earlier address blocks that may provide related DCN, DIO, audio, or indirect-access context needed to understand how the selected block index is programmed.
- Bitfield-level definitions for all registers in this chunk are outside this file, primarily in companion shift/mask headers.
- The access path for each indirect block is not visible here: the chunk identifies block names in comments, but not the C helper or index/data register pair used to access them.
- Enum meanings and side effects for audio codec controls, pin capabilities, sink info, LPIB snapshotting, hot-plug/unsolicited-response handling, audio enable/disable/format-change interrupt status, and endpoint FGCG behavior are not visible in this offset-only chunk.

