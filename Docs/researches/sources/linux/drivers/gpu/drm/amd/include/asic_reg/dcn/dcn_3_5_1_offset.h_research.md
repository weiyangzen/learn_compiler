# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_412740cf4065_0001: lines 1-2728
- chunk_2438f8e0a70a_0002: lines 2729-5265
- chunk_0d02d3720ea8_0003: lines 5266-7878
- chunk_691d36550ce6_0004: lines 7879-10406
- chunk_61eca8a6d57b_0005: lines 10407-12999
- chunk_a535ece4dfd4_0006: lines 13000-15259

## Synthesized Findings

### chunk_412740cf4065_0001 lines 1-2728

# Chunk Research: chunk_412740cf4065_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 1-2728

## Scope

This chunk is the opening slice of the generated DCN 3.5.1 register offset header. It contains the SPDX/copyright header, the file include guard, and macro definitions for AMD display/audio register offsets and indirect register indexes. There are no functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible range contains 2,338 `#define` lines: one include guard, 662 `reg*` register-offset macros, 661 matching `reg*_BASE_IDX` macros, and 1,014 `ix*` indirect-index macros. The unpaired `reg` count is expected at this chunk boundary because line 2728 defines `regDCHUBBUB_DET3_CTRL` while its `_BASE_IDX` is in the following chunk.

Major covered blocks are:

- HDA/Azalia controller registers for global capabilities, CORB/RIRB, immediate command/response, DMA position, and wall-clock aliasing.
- Azalia indirect sink information, CRC result, stream latency/FIFO, endpoint, input endpoint, root codec, function group, and descriptor indexes.
- DCN351 display-decoded HDA/Azalia stream, endpoint, controller, root, and input-endpoint register pairs.
- DCCG clock/control registers and DCCG DFS registers.
- DMU power-gating, performance monitor, misc, interrupt-handler controller, FGSEC, RBBMIF, and DMCUB registers.
- MMHUBBUB MCIF writeback and MMHUBBUB global/register/performance-monitor definitions.
- The beginning of DCHUBBUB SDPIF and return-path registers, ending inside the return-path DET control sequence.

## APIs And Data Defined

This header exports C preprocessor constants. Its API is naming-convention based:

- `reg<REGISTER>` gives a register offset value.
- `reg<REGISTER>_BASE_IDX` gives the SOC15/DCN base index that consumers add to the offset.
- `ix<INDIRECT_REGISTER>` gives an indirect register index, usually selected through an index/data register pair rather than accessed as a direct MMIO offset.

The direct register offsets in this chunk use base index `3` for the top-level HDA Azalia controller block at `0x4b7000` and base index `2` for display-decoded DC/DCCG/DMU/MMHUBBUB/DCHUBBUB blocks starting around offsets `0x0000` through `0x04be`. The indirect `ix*` macros use small index values such as `0x0000`, `0x0001`, and endpoint-local ranges; they do not have `_BASE_IDX` partners because they are not direct SOC15 offsets.

The Azalia endpoint blocks are highly regular. `azf0stream0_streamind` through `azf0stream15_streamind` define five per-stream indirect indexes for FIFO size, latency counter control, worst-case latency, cumulative latency, and request count. `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` define repeated converter and pin-control indexes for audio widget capabilities, stream/channel IDs, digital converter controls, supported formats/rates, audio descriptors 0-13, sink info 0-8, hot-plug/unsolicited response controls, channel-status overrides, LPIB snapshots, coding type, and format-change status. `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` define input converter and pin widget indexes.

The direct Azalia display-decoded blocks define index/data register pairs for streams 0-15, endpoints 0-7, and input endpoints 0-7. These are the direct MMIO registers used to access the indirect `ix*` register spaces. The controller/root/function group definitions include codec vendor/subsystem IDs, power state, reset, converter synchronization, GTC group offsets, and audio port connectivity.

The DCCG/DMU/MMHUBBUB/DCHUBBUB definitions expose display clock, power, interrupt, microcontroller, writeback, VM, SDPIF security/no-alloc, memory power, CRC, DCC statistics, compression buffer, and DET control register offsets. Bit-level fields for these registers are not defined here; they are in the matching shift/mask header.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor structure is the opening include guard:

1. License and copyright comments.
2. `#ifndef _dcn_3_5_1_OFFSET_HEADER` / `#define _dcn_3_5_1_OFFSET_HEADER`.
3. A generated sequence of address-block comments followed by macro definitions.

Runtime control flow appears in consumers. In `display/dc/resource/dcn351/dcn351_resource.c`, macros such as `SR`, `SRI_ARR`, and `DCCG_SRII` expand register-list macros into structure fields by computing `BASE(reg..._BASE_IDX) + reg...`, where `BASE_INNER(seg)` resolves through `ctx->dcn_reg_offsets[seg]`. `dmub/src/dmub_dcn351.c` uses the same pattern through `REG_OFFSET_EXP(reg_name)` when initializing DMUB register offsets. IRQ setup includes this header and uses related register macros through IRQ entry macros.

Indirect Azalia control flow is implicit: software writes one of the `ix*` values into a corresponding direct `*_INDEX` register and then reads or writes the paired `*_DATA` register. This chunk defines both sides for many Azalia stream/endpoint/input-endpoint spaces, but it does not implement the read/write sequence.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write hardware, mutate driver state, take locks, perform polling, or define volatile objects.

The constants indirectly control hardware state when included by DCN351 display code. Wrong values here would cause consumer register tables to point at the wrong MMIO address or indirect register index. Affected state surfaces include:

- HDA/Azalia command rings, interrupt/status registers, stream index/data windows, endpoint index/data windows, codec function group controls, hot-plug response, audio descriptors, sink info, and input endpoint controls.
- DCCG display clock and DTO controls, clock-gating controls, and DFS-related state.
- DMU/DMCUB power-gating, interrupt, scratch, mailbox, GPINT, and performance-monitor state.
- MMHUBBUB writeback and memory hub state.
- DCHUBBUB VM/AGP/HBM aperture, SDPIF security/no-allocation attributes, request-rate limiting, memory power state, return-path CRC/DCC statistics, compression buffer, and DET controls.

Several macros intentionally alias the same offset because different fields share one physical register. Examples visible near the beginning include `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` sharing `0x4b7000`, and `regWAKE_ENABLE` and `regSTATE_CHANGE_STATUS` sharing `0x4b7003`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h` supplies field shifts and masks for the offsets in this file. Offset macros alone are insufficient for safe bit programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header to populate DCCG, audio, hubbub, MMHUBBUB, DMU, power-gating, VMID, DIO, and other DCN351 resource register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header to initialize DMUB DCN35 register offsets through `REG_OFFSET_EXP`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for IRQ register table construction alongside the matching shift/mask header.
- Register-list macros from hardware object headers such as audio, DCCG, hubbub, MMHUBBUB, DMU, and DMUB headers depend on exact macro names from this generated offset header.
- `ctx->dcn_reg_offsets[]` and the broader SOC15/IP base infrastructure provide the base address selected by each `_BASE_IDX`; this file supplies only offset and base-index constants.
- The source of truth is the ASIC register database or hardware specification used to generate this header. The local header structure suggests generated metadata, but local code cannot independently verify silicon correctness.

## Risks And Invariants

- Pairing invariant: every direct `reg*` offset should have a matching `reg*_BASE_IDX`. This chunk has one boundary exception: `regDCHUBBUB_DET3_CTRL` appears without its base-index partner because the range ends immediately after the offset macro.
- Prefix semantics matter. `reg*` macros are direct register offsets; `ix*` macros are indirect indexes. Treating an `ix*` value as a direct MMIO offset would target the wrong address space.
- `_BASE_IDX` values are as important as offset values. An otherwise correct register offset with the wrong base index would be added to the wrong DCN/SOC15 base.
- The repeated Azalia endpoint, stream, and input-endpoint blocks differ mostly by instance number. Generation or manual-edit errors could silently wire one endpoint/stream instance to another.
- Many direct registers are index/data windows into indirect spaces. Consumers must preserve correct ordering and serialization around writes to `*_INDEX` followed by `*_DATA`; this header does not encode locking or sequencing.
- Shared-address aliases are expected for packed registers with multiple named fields. Audits should not treat all duplicate offsets as errors, but duplicates must remain synchronized with the matching field masks.
- The header is global preprocessor namespace. Including incompatible ASIC-family offset headers in one translation unit could create duplicate macro names or select the wrong register layout.
- The DCHUBBUB VM, AGP, HBM, security-level, no-alloc, and memory-power offsets affect memory request routing and power state; wrong constants here can cause display hangs, page/address translation failures, or writes to unrelated display registers.
- The chunk starts at the file include guard but does not contain the closing `#endif`, so syntax validation must consider later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_dcn_3_5_1_OFFSET_HEADER` is outside this chunk.
- `regDCHUBBUB_DET3_CTRL_BASE_IDX` and the rest of the `dce_dc_dchubbubl_hubbub_ret_path_dispdec` register block follow line 2728.
- Later chunks likely contain the remaining DCHUBBUB return-path controls and the bulk of DCN display pipeline register offsets, including HUBP, DPP, OPP, OTG, MPC, DSC, DIO, AUX, and related blocks referenced by DCN351 resource and IRQ code.
- Bit-level meanings, reserved fields, write-one-to-clear semantics, and polling requirements require `dcn_3_5_1_sh_mask.h` and consumer code outside this chunk.
- The actual hardware programming sequences for Azalia indirect access, DCCG clock setup, DMU/DMCUB operations, MMHUBBUB writeback, and DCHUBBUB VM/power programming are not present in this offset-only slice.


### chunk_2438f8e0a70a_0002 lines 2729-5265

# Chunk Research: chunk_2438f8e0a70a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 2729-5265

## Scope

This chunk is a generated AMD DCN 3.5.1 register offset header slice. It contains preprocessor macros only: each hardware register gets a `reg...` offset value and a paired `reg..._BASE_IDX` value, nearly always `2`. The visible purpose is to publish MMIO register IDs for the AMD display core blocks consumed by the DRM AMD display driver register-access tables.

The requested range contains 2,389 `#define` lines: 1,194 register-offset macros and 1,195 `_BASE_IDX` macros. The one extra base-index macro is the opening line, `regDCHUBBUB_DET3_CTRL_BASE_IDX`, whose matching `regDCHUBBUB_DET3_CTRL` offset is immediately before the chunk at line 2728.

## APIs

- Register-offset macros are the public API of this header slice. Callers include this file and use names like `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regDCN_VM_CONTEXT0_CNTL`, `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regDPP_TOP0_DPP_CONTROL`, or `regCM1_CM_CONTROL` as symbolic register addresses.
- Every visible register macro is paired with a `*_BASE_IDX` macro. In this chunk those base indexes all resolve to `2`, which identifies the register base array entry used by the AMD DC register-access helper layer.
- Lines 2744-2903 define DCHUBBUB hubbub/arbiter controls: memory power, arbitration watermarks A-D, self-refresh/Z8 and p-state watermarks, host VM, MALL, timeout, surface check, VTG controls, soft reset, clock, performance measurement, status, timeout interrupt, FMON, and indexed debug registers.
- Lines 2905-2924 define `DC_PERFMON6_*` counters for the DCHUBBUB perfmon address block.
- Lines 2927-3164 define DCN VM request-interface registers for VM contexts 0-15, including control and page-table base/start/end high/low pairs, plus default address and fault control/status/address registers.
- Lines 3168-4379 define four repeated HUBP/HUBPREQ/HUBPRET/cursor/perfmon instances for pipe indices 0-3. These expose surface configuration, tiling, viewport, request sizing, MALL, clocks, surface and metadata addresses, flip controls, cursor position/hotspot/color/dmdata, request-return status, and per-HUBP perf counters.
- Lines 4400-5203 define DPP0 and DPP1 blocks: DPP top control/CRC/host-read, CNVC format and color-keying/pre-CSC controls, cursor CNVC registers, DSCL scaler coefficient/tap/viewport/ratio/manual-replicate/memory-power controls, CM color-management controls and gamma-correction RAM programming registers, and DPP perfmon counters.
- Lines 5224-5265 begin DPP2 coverage with DPP top and the first CNVC_CFG2 registers through `regCNVC_CFG2_COLOR_KEYER_GREEN`; the rest of the CNVC_CFG2 block continues after this chunk.

## Control Flow

There is no executable control flow in this range. The only compile-time flow is C preprocessor substitution: driver code that references these macro names receives integer literal offsets, and code that references the paired `_BASE_IDX` receives the base-index literal.

The data organization has a structural flow by hardware block. Address-block comments introduce a register group and record the hardware block base address. Within repeated display-pipe blocks, the same logical register families recur with different instance numbers and offset ranges: HUBP0 starts at `0x05e5`, HUBP1 at `0x06c1`, HUBP2 at `0x079d`, HUBP3 at `0x0879`; DPP0 starts at `0x0cc5`, DPP1 at `0x0e30`, and DPP2 starts at `0x0f9b` in this slice.

## State

- The header itself stores no runtime state. It encodes static hardware state locations as preprocessor constants.
- The primary state modeled by the macros is display-engine register state: DCHUBBUB arbitration and memory-power state, VM context page-table/fault state, HUBP surface-address and flip state, cursor state, scaler state, color-management LUT/gamma state, and perfmon counter state.
- Register offsets are mostly monotonically increasing within each hardware address block, but gaps are meaningful and reflect undocumented, reserved, or out-of-scope hardware addresses. Examples include DCHUBBUB moving from `0x0541` to timeout registers at `0x0547`, HUBP0 skipping from `0x05f9` to measurement windows at `0x05fd`, and CNVC_CFG2 skipping `0x0fb2` after the color-keyer channel registers.
- Repeated instance state is encoded in macro names rather than arrays. For example, `HUBPREQ0_*` through `HUBPREQ3_*` and `CM0_*`/`CM1_*` represent separate hardware blocks with parallel register layouts.

## Dependencies

- Consumers depend on AMD display-core register access infrastructure that combines `reg...` offsets with `reg..._BASE_IDX` values. The specific access macros and register lists are outside this chunk.
- Field masks and shifts are not defined here; they are normally provided by sibling generated headers such as mask/shift files for the same ASIC register set.
- The meaning of each register is defined by AMD DCN 3.5.1 hardware documentation and generated register metadata. This file only exposes numeric offsets and block comments.
- The opening and closing chunk boundaries depend on neighboring chunks: line 2729 completes the `regDCHUBBUB_DET3_CTRL` pair begun before the slice, and line 5265 ends at the base-index pair for `regCNVC_CFG2_COLOR_KEYER_GREEN` while `regCNVC_CFG2_COLOR_KEYER_BLUE` continues at line 5266.
- Downstream C code may depend on exact macro spelling and generated instance numbering. Names like `regDC_PERFMON6_*`, `regDC_PERFMON8_*`, `regDC_PERFMON10_*`, and `regDC_PERFMON12_*` correspond to physical perfmon blocks, not a simple contiguous sequence in this slice.

## Risks

- Manual edits are high risk because this is generated hardware mapping data. A one-digit offset error or swapped instance suffix can redirect MMIO accesses to the wrong register and cause display corruption, hangs, or incorrect power/performance programming.
- The chunk boundary is not semantically aligned at either end. Any merge step must reconnect `regDCHUBBUB_DET3_CTRL_BASE_IDX` with the previous offset macro and `regCNVC_CFG2_COLOR_KEYER_GREEN_BASE_IDX` with the following CNVC_CFG2 continuation.
- The `_BASE_IDX` values are uniform in this chunk, which makes copy/paste errors hard to spot by inspection. Validation should compare against the generator source or the same ASIC's authoritative register database rather than only checking local formatting.
- Repeated HUBP and DPP blocks look mechanically similar but have different offset strides and associated perfmon block numbers. Treating them as identical arrays without preserving the generated offsets can break pipe-specific register programming.
- The header provides offsets but no type, access-width, reset-value, volatility, or read/write permission metadata. Call sites must get those constraints from other generated headers or driver knowledge.
- Gaps in offset ranges should not be compacted. They likely correspond to reserved hardware addresses or registers defined in other chunks/headers.

## Unresolved Cross-Chunk References

- The DCHUBBUB block starts before line 2729, including `regDCHUBBUB_DET3_CTRL` at line 2728 and earlier DCHUBBUB DCC/compbuf definitions.
- The DPP2 CNVC_CFG2 block continues after line 5265 with color-keyer blue, alpha LUT, pre-dealpha, pre-CSC, and additional conversion/color registers.
- Later chunks are needed to see the rest of DPP2 and any additional DPP/HUBP instances beyond those visible here.
- Sibling mask/shift headers are needed to map these offsets to individual bitfields such as watermark fields, VM fault status bits, flip controls, cursor controls, scaler coefficients, and color-management LUT programming fields.
- Driver source files that consume these macros, including generated register lists and AMD DC resource/hardware sequencing code, are outside this chunk; this slice cannot show which offsets are actively used on DCN 3.5.1 paths.


### chunk_0d02d3720ea8_0003 lines 5266-7878

# Chunk Research: chunk_0d02d3720ea8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 5266-7878

## Scope And Role

This chunk is a generated AMD DCN 3.5.1 ASIC register-offset header segment. It contains preprocessor constants only: each visible hardware register macro is paired with a matching `_BASE_IDX` macro, and every `_BASE_IDX` value in this range is `2`.

The chunk starts in the middle of the DPP2 CNVC configuration block, then covers the remaining DPP2 display pipe register groups, a full DPP3 display pipe register set, OPP output-pixel-processing blocks for pipes 0-3, OPTC/OTG timing blocks for instances 0-3, DIO I2C/misc/HPD blocks, DIO perfmon registers, and DP AUX instances 0-3 plus the beginning of AUX4. It defines 1,189 register offsets and 1,189 matching base-index constants.

## APIs And Register Surface

- The public API surface is the macro namespace consumed by AMDGPU DC/DCN register tables, register-list macros, and MMIO read/write helper code. There are no C functions, types, variables, or executable statements.
- DPP2 continuation:
  - `regCNVC_CFG2_*` continuation for color key blue, alpha LUT, pre-dealpha, pre-CSC matrices A/B, coefficient format, pre-degamma, and pre-realpha.
  - `regCNVC_CUR2_*` cursor color/control/scale-bias registers.
  - `regDSCL2_*` scaler, tap, filter ratio/init, recout, line-buffer, memory power, and output-buffer controls.
  - `regCM2_*` color-management controls, post-CSC, gamut remap, bias, gamma correction LUT/RAM controls, output CSC, dealpha, degamma, regamma LUT/RAM controls, debug index/data, and power/debug registers.
  - `regDC_PERFMON13_*` DPP2 perfmon counter/control/value registers.
- DPP3 complete visible pipe set:
  - `regDPP_TOP3_*`, `regCNVC_CFG3_*`, `regCNVC_CUR3_*`, `regDSCL3_*`, `regCM3_*`, and `regDC_PERFMON14_*`.
  - These mirror the DPP2 families with instance suffix `3` and base address `0x1104` for DPP-local blocks, plus perfmon base `0x4994`.
- OPP pipe blocks:
  - `regFMT0_*` through `regFMT3_*` for clamp, dynamic expansion, bit depth, control, CRC, and 4:2:2 formatting.
  - `regDPG0_*` through `regDPG3_*` for display pattern generator control/status.
  - `regOPPBUF0_*` through `regOPPBUF3_*` output buffer controls.
  - `regOPP_PIPE0_*` through `regOPP_PIPE3_*` pipe control.
  - `regOPP_PIPE_CRC0_*` through `regOPP_PIPE_CRC3_*` CRC controls/results.
  - `regOPP_TOP_*`, `regOPP_ABM_CONTROL`, `regDSCRM0_*` through `regDSCRM3_*`, and `regDC_PERFMON16_*`.
- OPTC/OTG blocks:
  - `regODM0_*` through `regODM3_*` ODM input/global/mux control registers.
  - `regOTG0_*` through `regOTG3_*` timing-generator register groups, including totals, blanking, sync, vertical/horizontal timing, control, interrupts, status, CRC, test pattern, stereo, force-count, global swap-lock, dynamic refresh, master update lock, underflow, frame count, vline controls, manual flow control, 3D structure, and spare registers.
  - `regGSL_SOURCE_SELECT`, `regODM_MEM_PWR_CTRL`, `regOPTC_CLOCK_CONTROL`, `regOPTC_INPUT_CLOCK_CONTROL`, and `regOPTC_MISC_SPARE_REGISTER`.
  - `regDC_PERFMON17_*` OPTC perfmon registers.
- DIO blocks:
  - `regDC_I2C_*` DDC/I2C control, arbitration, software status/data, setup, speed, interrupt, and read-request registers.
  - `regDIO_*` status, stream encoder source select, PHY control/status, CRC, DFT, FEC status, and link control registers.
  - `regHPD0_*` through `regHPD4_*` hot-plug detect interrupt/status/filter registers.
  - `regDC_PERFMON18_*` DIO perfmon registers.
  - `regDP_AUX0_*` through `regDP_AUX3_*` complete AUX channel control/status/data/DPHY/GTC/wake register groups.
  - `regDP_AUX4_*` begins at `AUX_CONTROL` and reaches only `AUX_DPHY_RX_CONTROL0` before the chunk ends.

## Control Flow

There is no runtime control flow. The only structure is declaration order:

1. Register block comments name the hardware address block and base address.
2. Register offset macros are listed in increasing offset order within each block.
3. Each register macro is immediately followed by its `_BASE_IDX` macro.
4. Repeated hardware instances use identical register-family layouts with different instance suffixes and offset ranges.

Any operational flow, such as programming DPP color conversion before scaling or using AUX status after issuing an AUX transaction, is outside this header and belongs to driver code that consumes these macros.

## State And Data Effects

- This header segment mutates only the preprocessor namespace. It introduces `reg...` and `reg..._BASE_IDX` constants.
- All visible `_BASE_IDX` definitions are `2`, so consumers must combine these offsets with the same base-index selector used by surrounding DCN 3.5.1 register tables.
- Register offsets are numeric constants, not byte addresses by themselves. The exact interpretation depends on AMDGPU register access helpers and the base-index/address translation tables outside this chunk.
- The repeated instance layout is a key invariant:
  - OPP pipe base addresses progress by `0x168` for pipe instances 0-3.
  - ODM base addresses progress by `0x40`.
  - OTG base addresses progress by `0x200`.
  - HPD base addresses progress by `0x20`.
  - DP AUX base addresses progress by `0x70`.

## Dependencies

- Consuming code needs this header included through the AMDGPU/DCN ASIC register include chain; this chunk provides only offsets, not field masks, shifts, or semantic enums.
- Bitfield definitions for these registers are expected in companion mask/shift headers, likely named for the same DCN 3.5.1 register block.
- Runtime access depends on AMDGPU/DC register helper macros/functions that map `regFOO` plus `regFOO_BASE_IDX` into MMIO addresses.
- Hardware semantics depend on DCN display IP blocks: DPP/CNVC/DSCL/CM, OPP/FMT/DPG/CRC/DSCRM, OPTC/ODM/OTG/GSL, DIO/I2C/HPD/DP AUX, and DC perfmon.
- The generated offsets depend on the ASIC register database used to produce `dcn_3_5_1_offset.h`; manual edits would risk drifting from the hardware spec.

## Risks And Invariants

- This chunk starts mid-block with `regCNVC_CFG2_COLOR_KEYER_BLUE`; the `CNVC_CFG2` block header and earlier registers are in the previous chunk. Treating this as a complete CNVC_CFG2 inventory would miss pixel format, alpha/keyer control, and red/green/alpha keyer registers.
- This chunk ends mid-block in `regDP_AUX4_*`; later AUX4 status, GTC sync, and wake-control definitions are outside this range.
- The offset/base-index pair invariant is important. Adding, removing, or renaming only one side of a pair would break register-list macros that expect both names.
- Instance suffixes are semantically meaningful. For example, `regOTG2_*` is not interchangeable with `regOTG3_*` even when the register family names match.
- These are low-level hardware constants. A wrong hex value can silently redirect reads/writes to unrelated registers, causing display bring-up failures, hotplug/AUX failures, color/scaler corruption, or difficult-to-debug perfmon results.
- Because this file is generated, local formatting and ordering should remain mechanically consistent with adjacent chunks. Hand-maintained abstractions should be built in consuming code, not in this offset header.
- The chunk includes many repeated names differing only by instance number and register suffix; automated analysis should avoid collapsing them as duplicates.

## Unresolved Cross-Chunk References

- Previous lines define the start of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, including the block comment/base address and the first `regCNVC_CFG2_*` registers.
- Later lines complete `dce_dc_dio_dp_aux4_dispdec` and likely continue with additional DP AUX/DIO register instances or subsequent hardware blocks.
- Companion mask/shift definitions are outside this chunk, so field-level meanings for controls, status bits, interrupt bits, and LUT formats are unresolved here.
- Driver code that consumes these macros is outside this file; this chunk does not show which registers are programmed during boot, modeset, color management, hotplug, AUX transactions, or perfmon collection.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.


### chunk_691d36550ce6_0004 lines 7879-10406

# Chunk Research: chunk_691d36550ce6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 7879-10406

## Scope

This chunk is a generated AMD DCN 3.5.1 register-offset header segment. It contains preprocessor constants only: each visible hardware register normally has one `reg...` offset macro and one matching `reg..._BASE_IDX` macro. There are no C functions, structs, enums, conditionals, loops, includes, or direct MMIO operations in this range.

The slice contains 2,395 `#define` lines: 1,198 register-offset macros and 1,197 `*_BASE_IDX` macros. The mismatch is because the requested line range ends on `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` before its matching `_BASE_IDX` line. All visible `*_BASE_IDX` values in this chunk are `2`.

The range starts mid-address-block at the tail of `DP_AUX4` and ends mid-address-block at the start of `PWRSEQ0`.

## APIs and Register Macro Surface

The public API surface is the macro namespace consumed by AMDGPU/DC display code and generated register tables. The visible macro families are:

- Tail of `DP_AUX4`: DPHY RX control/status, DPHY TX status, GTC sync control/error/status, GTC sync controller status, and AUX PHY wake control.
- `VPG0` through `VPG4`: generic packet access/data, generic secondary packet frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0` through `AFMT4`: ACP, VBI packet control, audio packet controls, audio info, IEC 60958 channel-status registers, audio CRC control/result, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0` through `DME4`: `DME_CONTROL` and `DME_MEMORY_CONTROL`.
- `DIG0` through `DIG4`: digital front-end/back-end controls, clock/enables, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, TMDS controls, and `DIG_VERSION`.
- `DP0` through `DP4`: DisplayPort link, stream, DPHY, training, CRC, secondary packet, audio M/N, MST/MSE, MSA timing, MSO, DSC, metadata, ALPM, GSP, auxless ALPM, and symbol-count registers.
- DCIO global/chip registers: generic DC registers, clock/ref-clock controls, UNIPHY link/channel crossbar controls, pinstraps, pattern generation, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/GENLK groups, drive-strength controls, and AUX/I2C pad power status.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: `UNIPHY0` appears as an empty address-block marker in this range; `UNIPHY1` through `UNIPHY4` define contiguous `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` ranges.
- Start of `PWRSEQ0`: panel/power-sequencer GPIO enable/control/mask/output, panel power-sequence control/state, and the first delay register.

Address-block comments visible in this chunk:

- Continuation of `dce_dc_dio_dp_aux4_dispdec`, base `0x1c0` from the preceding lines, 8 visible register macros from `regDP_AUX4_AUX_DPHY_RX_CONTROL1` at line 7879 through `regDP_AUX4_AUX_PHY_WAKE_CNTL` at line 7893.
- `dce_dc_dio_dig0_vpg_vpg_dispdec`, base `0x154a0`, 10 register macros from `regVPG0_VPG_GENERIC_PACKET_ACCESS_CTRL` through `regVPG0_VPG_MPEG_INFO1`.
- `dce_dc_dio_dig0_afmt_afmt_dispdec`, base `0x154cc`, 20 register macros from `regAFMT0_AFMT_ACP` through `regAFMT0_AFMT_MEM_PWR`.
- `dce_dc_dio_dig0_dme_dme_dispdec`, base `0x15544`, 2 register macros.
- `dce_dc_dio_dig0_dispdec`, base `0x0`, 55 register macros from `regDIG0_DIG_FE_CNTL` through `regDIG0_DIG_VERSION`.
- `dce_dc_dio_dp0_dispdec`, base `0x0`, 88 register macros from `regDP0_DP_LINK_CNTL` through `regDP0_DP_LINK_SYMBOL_COUNT_CONTROL`.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`, base `0x15930`, 10 register macros.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`, base `0x1595c`, 20 register macros.
- `dce_dc_dio_dig1_dme_dme_dispdec`, base `0x159d4`, 2 register macros.
- `dce_dc_dio_dig1_dispdec`, base `0x490`, 55 register macros.
- `dce_dc_dio_dp1_dispdec`, base `0x490`, 88 register macros.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`, base `0x15dc0`, 10 register macros.
- `dce_dc_dio_dig2_afmt_afmt_dispdec`, base `0x15dec`, 20 register macros.
- `dce_dc_dio_dig2_dme_dme_dispdec`, base `0x15e64`, 2 register macros.
- `dce_dc_dio_dig2_dispdec`, base `0x920`, 55 register macros.
- `dce_dc_dio_dp2_dispdec`, base `0x920`, 88 register macros.
- `dce_dc_dio_dig3_vpg_vpg_dispdec`, base `0x16250`, 10 register macros.
- `dce_dc_dio_dig3_afmt_afmt_dispdec`, base `0x1627c`, 20 register macros.
- `dce_dc_dio_dig3_dme_dme_dispdec`, base `0x162f4`, 2 register macros.
- `dce_dc_dio_dig3_dispdec`, base `0xdb0`, 55 register macros.
- `dce_dc_dio_dp3_dispdec`, base `0xdb0`, 88 register macros.
- `dce_dc_dio_dig4_vpg_vpg_dispdec`, base `0x166e0`, 10 register macros.
- `dce_dc_dio_dig4_afmt_afmt_dispdec`, base `0x1670c`, 20 register macros.
- `dce_dc_dio_dig4_dme_dme_dispdec`, base `0x16784`, 2 register macros.
- `dce_dc_dio_dig4_dispdec`, base `0x1240`, 55 register macros.
- `dce_dc_dio_dp4_dispdec`, base `0x1240`, 88 register macros.
- `dce_dc_dcio_dcio_dispdec`, base `0x0`, 22 register macros from `regDC_GENERICA` through `regDCIO_SOFT_RESET`.
- `dce_dc_dcio_dcio_chip_dispdec`, base `0x0`, 54 register macros from `regDC_GPIO_GENERIC_MASK` through `regAUXI2C_PAD_ALL_PWR_OK`.
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`, no register macros visible in this range.
- `dce_dc_dcio_dcio_uniphy1_dispdec`, base `0x360`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy2_dispdec`, base `0x6c0`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy3_dispdec`, base `0xa20`, 58 reserved register macros.
- `dce_dc_dcio_dcio_uniphy4_dispdec`, base `0xd80`, 58 reserved register macros.
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`, 7 visible register macros from `regPWRSEQ0_DC_GPIO_PWRSEQ_EN` through `regPWRSEQ0_PANEL_PWRSEQ_DELAY1`.

## Control Flow

There is no runtime control flow. The only sequencing is declaration order in the generated header, grouped by `// addressBlock` and `// base address` comments.

The major pattern is a repeated display-link instance layout. For instances 0-4, the generated order is VPG, AFMT, DME, DIG, and DP. DIG and DP for each instance share the same comment base address progression: instance 0 uses `0x0`, instance 1 uses `0x490`, instance 2 uses `0x920`, instance 3 uses `0xdb0`, and instance 4 uses `0x1240`. VPG/AFMT/DME blocks use their own higher generated base comments.

The macro offset order is mostly contiguous within subgroups but has intentional gaps. For example, DIG blocks jump from HDMI/BE controls into TMDS ranges, DP blocks contain gaps around DPHY, MSE, secondary-packet, ALPM, and GSP-related ranges, and DCIO/UNIPHY ranges are grouped separately. Consumers should use the literal macro values rather than deriving offsets from neighboring names.

## State and Data Model

This chunk models hardware MMIO register state as compile-time constants:

- `reg...` macros define numeric register offsets, such as `0x2068` for `regVPG0_VPG_GENERIC_PACKET_ACCESS_CTRL`, `0x2242` for the first visible `VPG1` macro, and `0x2cc1` for `regDCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED57`.
- `reg..._BASE_IDX` macros define the register base index used by the AMDGPU/DC register access layer. In this chunk every visible base index is `2`.
- Address-block comments provide generated metadata about logical hardware blocks and base addresses, but the executable C-facing interface is the set of macros.

No mutable software state is introduced here. Real state lives in hardware registers that external driver code reads or writes through these generated offsets and matching mask/shift definitions.

## Dependencies

This chunk depends on generated-header conventions shared across AMD DCN register files:

- Macro names must stay synchronized with register-list tables, mask/shift headers, and driver code that uses the `reg...` identifiers.
- Each offset macro and its `*_BASE_IDX` partner form a contract for the register access layer. Missing, renamed, or mismatched pairs can compile in some contexts but break table initializers or target the wrong base.
- The values are DCN 3.5.1-specific hardware addresses. They should not be generalized to other DCN versions without comparing the corresponding generated offset headers.

Visible cross-family dependencies include:

- VPG, AFMT, DME, DIG, and DP instance numbers align by display link. Code selecting link instance 3, for example, would expect `VPG3`, `AFMT3`, `DME3`, `DIG3`, and `DP3` macro families to describe related hardware paths.
- HDMI/TMDS controls are exposed under `DIGn`, while DisplayPort link, DPHY, secondary packet, MST/MSE, DSC, and ALPM controls are exposed under `DPn`. Encoder programming code may use one or both families depending on output mode.
- DCIO GPIO/DDC/HPD/GENLK and UNIPHY macros are shared lower-level infrastructure for physical routing, hotplug, AUX/DDC behavior, and PHY/link control below the per-link DIG/DP blocks.
- PWRSEQ macros feed panel power and backlight sequencing paths, but this chunk includes only the beginning of `PWRSEQ0`.

## Risks

- The chunk starts in the middle of `dce_dc_dio_dp_aux4_dispdec`; the address-block comment and earlier `DP_AUX4` macros are outside this line range.
- The chunk ends on `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` without the following `regPWRSEQ0_PANEL_PWRSEQ_DELAY1_BASE_IDX`, so this range has one unpaired offset macro by construction.
- The register families are highly repetitive. Instance suffix errors, copied offsets, or incorrect base-index values would be hard to catch visually and could still compile while programming the wrong hardware register.
- Several blocks use comment base address `0x0` while the register offsets are nonzero, and DIG/DP pairs share per-instance base comments. The comments should not be treated as a complete addressing formula without the register access layer's base-index semantics.
- `dce_dc_dcio_dcio_uniphy0_dispdec` appears as an address-block marker with no visible macros, while `UNIPHY1` through `UNIPHY4` contain full reserved ranges. This may be a cross-chunk boundary artifact.
- The `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` macros expose reserved hardware offsets. Their names do not document field semantics and should not be interpreted beyond register address availability.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DP_AUX4` block metadata and earlier AUX4 registers before `regDP_AUX4_AUX_DPHY_RX_CONTROL1`.
- Following chunk: completion of `PWRSEQ0`, starting with the expected `_BASE_IDX` for `regPWRSEQ0_PANEL_PWRSEQ_DELAY1` and additional power-sequencer/backlight registers.
- Other chunks: any link instance beyond 0-4, additional AUX/DDC definitions, and additional PWRSEQ instances are outside this range.
- Field-level behavior is unresolved here. The matching DCN 3.5.1 mask/shift headers and driver call sites are needed to determine bit meanings, legal values, side effects, and sequencing requirements for each register.


### chunk_61eca8a6d57b_0005 lines 10407-12999

# Chunk Research: chunk_61eca8a6d57b_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 10407-12999

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.5.1 display hardware. It contains only preprocessor constants: register address macros named `reg...` and paired `reg..._BASE_IDX` macros. There are no functions, structs, enums, runtime branches, or inline helpers in this range.

The slice contains 2377 `#define` lines: 1189 register-offset definitions and 1188 `_BASE_IDX` definitions. The mismatch is caused by chunk boundaries: the first line is a dangling `_BASE_IDX` for a PWRSEQ0 register defined in the previous chunk, and the last visible MPC register does not include its `_BASE_IDX` before the chunk ends.

## APIs and Exports

The exported API surface is the macro namespace used by AMDGPU/DC display register tables and register accessor helpers. Consumers include generated or hand-authored DCN resource code that builds register-list structures from macros such as `regDSCC0_DSCC_CONFIG0`, `regDP_SYM32_ENC1_DP_SYM32_ENC_VID_MSA0`, or `regMPCC_OGAM2_MPCC_OGAM_LUT_DATA`.

Macro families in this range:

- `regPWRSEQ0_*` tail and complete `regPWRSEQ1_*`: panel power sequencing, GPIO power sequencing, backlight PWM, delay, reference divider, register lock, and spare offsets. These use base index `2`.
- `regDSC_TOP{0..3}_*`, `regDSCCIF{0..3}_*`, `regDSCC{0..3}_*`: four DSC instances with top control, CIF config, core config/status/interrupt, PPS config registers `0..22`, memory power, error accumulation/status, rate buffer fullness, rate-control buffer fullness, and debug bus rotate registers. These use base index `2`.
- `regDC_PERFMON19_*` through `regDC_PERFMON22_*` plus `regDC_PERFMON3_*`: display performance monitor blocks for DSC and writeback, exposing counter control/state, perfmon control, compare/current values, and high/low counter storage. These use base index `2`.
- `regDWB_*`: one Display Writeback block, including top-level clock/reset/control/config/status registers, capture dimensions and CRC, scaler/filter/CSC coefficients, gamut remap, output gamma RAM A/B programming, memory power, and debug/error registers. These use base index `2`.
- `regDCHVM_*`: DCHVM control, debug, RIOMMU control, and status offsets. These use base index `2`.
- `regDP_STREAM_ENC{0..3}_*`: HPO DP stream encoder clock, input mux, audio, clock-ramp FIFO status/control, and spare offsets. These use base index `2`.
- `regAPG{0..3}_*`: audio packet generator control/status, packet control, audio CRC, memory power, and spare offsets. These use base index `2`.
- `regDME{6..9}_*`: DME control and memory control offsets associated with the HPO DP stream encoder groups. These use base index `2`.
- `regVPG{6..9}_*`: video packet generator generic packet access/data, frame/immediate update, generic status, memory power, ISRC access/data, and MPEG info offsets. These use base index `2`.
- `regDP_SYM32_ENC{0..3}_*`: HPO DP 32-symbol encoder control, video FIFO, MSA and pixel-format double buffering, MSA payload registers, horizontal blanking, GSP/SDP/audio/metadata packet controls, stream/VBID/panel replay/CRC, symbol count, memory power, and spare offsets. These use base index `2`.
- `regDP_LINK_ENC{0..1}_*`: HPO DP link encoder clock and spare offsets for the first two links visible in this chunk. These use base index `2`.
- `regDP_DPHY_SYM32{0..1}_*`: DP DPHY 32-symbol control/status, SAT update and VC rate controls, VC SAT/status registers, training pattern PRBS/custom payload registers, error/symbol override/counting, and CRC registers. These use base index `2`.
- `regMPCC{0..3}_*`: MPC blend/composition channel registers for top/bottom source selection, OPP assignment, control/state-machine control, update-lock selection, top/bottom gains, movable cursor/composition location, background color, memory power, and status. These use base index `3`.
- `regMPCC_OGAM{0..3}_*`: per-MPCC output gamma and gamut-remap programming surface, including LUT index/data/control, RAM A/B start/slope/base/end/offset/region controls for RGB channels, coefficient format/mode, and remap matrix coefficients A/B. These use base index `3`.
- `regMPC_*` and `regADR_*`/`regCFG_*`/`regCUR_*` prefix start: beginning of the global MPC config block with clock/reset, CRC selection/results, perfmon event, bypass background, host read, pending status, and update-lock-set registers. These use base index `3`, but the block continues after this chunk.

## Address Block Map

Major address blocks and visible line coverage:

- Lines 10407-10423: tail of `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, continuing from the previous chunk.
- Lines 10426-10457: `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, base `0x1b0`.
- Lines 10460-10984: DSC instances 0-3 and their perfmon blocks, with DSC instance bases `0x0`, `0x170`, `0x2e0`, and `0x450`; perfmon bases `0xc140`, `0xc2b0`, `0xc420`, and `0xc590`.
- Lines 10987-11232: writeback `dce_dc_wb0` top, perfmon, and DWBCP/color pipeline blocks.
- Lines 11235-11248: `dce_dc_dchvm_hvm_dispdec`.
- Lines 11251-12117: HPO DP stream/link/DPHY/SYM32 encoder blocks for stream groups 0-3, including APG, DME, and VPG sub-blocks.
- Lines 12120-12253: MPCC instances 0-3.
- Lines 12257-12974: MPCC output gamma instances 0-3.
- Lines 12977-12999: beginning of `dce_dc_mpc_mpc_cfg_dispdec`, which continues in the next chunk.

## Control Flow

There is no executable control flow. Ordering is still semantically important because it mirrors hardware address-block layout and instance replication:

- The PWRSEQ0 block is already in progress at the chunk start, then PWRSEQ1 follows as a second instance.
- DSC blocks repeat a pattern of top, CIF, core, then perfmon for instances 0-3.
- HPO DP blocks repeat per stream group: stream encoder, APG, DME, VPG, then a large `DP_SYM32_ENC` block; link encoder and DPHY blocks are visible only for the first two groups in this chunk.
- MPC/MPCC definitions switch base index from `2` to `3`; this is a visible register-space transition from display decoder/HPO blocks into MPC blocks.

## State Model

The header itself stores no mutable software state. It describes hardware state addressability:

- `_BASE_IDX` selects the register base aperture used by the AMDGPU register access layer. Lines in this chunk use base index `2` for PWRSEQ, DSC, DWB, DCHVM, and HPO DP blocks, and base index `3` for MPC/MPCC blocks.
- Register names imply stateful hardware domains: panel power/backlight sequencing, DSC compression programming and status, perf counters, writeback capture/color/gamma, virtual memory/IOMMU status, DP stream and packet generation, DP PHY training/test/CRC, MPCC blending, output gamma LUT RAM programming, gamut remap coefficients, CRC, pending status, and update locks.
- Many hardware states are double-buffered or update-gated by naming convention: `DOUBLE_BUFFER_CONTROL`, `FRAME_UPDATE_CTRL`, `IMMEDIATE_UPDATE_CTRL`, `UPDATE_LOCK_SEL`, and `*_VUPDATE_LOCK_SET*`.

## Dependencies

This chunk depends on the broader AMDGPU/DC register-generation convention:

- Symbol consumers must include this offset header together with corresponding mask/shift headers for field-level access. This chunk only gives register offsets and base indices, not bit definitions.
- Register access macros elsewhere must combine `reg...` and `reg..._BASE_IDX` correctly. The names here are not self-sufficient without the DC register access layer.
- The visible instance numbering has cross-family coupling: HPO DP stream encoders 0-3 line up with APG0-3, VPG6-9, DME6-9, and DP_SYM32_ENC0-3. That mapping is implied by naming and address order, not encoded as C data here.
- MPCC and MPCC_OGAM blocks depend on later MPC config definitions for global clocks, reset, CRC, pending status, host reads, and update-lock behavior.

## Risks

- Chunk-boundary incompleteness: line 10407 is only `regPWRSEQ0_PANEL_PWRSEQ_DELAY1_BASE_IDX`; its register offset is in the previous chunk. Line 12999 shows `regMPC_HOST_READ_CONTROL` without the paired `_BASE_IDX`, which should be in the next chunk. Any generated report or parser must merge adjacent chunks before validating one-to-one macro pairs.
- Base-index transition risk: consumers must not assume all offsets in this file chunk use the same base. The transition to base index `3` at MPCC/MPC is significant.
- Instance mapping risk: similar repeated blocks make copy/paste or generated-table mistakes hard to spot. A wrong instance number can still compile while targeting a different hardware block.
- Sparse-address risk: some families have intentional gaps, such as DSC debug registers after rate-control blocks and DP SYM32 controls around metadata/MSA/CRC areas. Code must use named macros instead of deriving offsets by arithmetic unless the generator contract explicitly permits it.
- Hardware sequencing risk: power, memory power, update-lock, gamma LUT, MSA, packet, and PHY training registers likely require ordering constraints enforced elsewhere. This header provides no sequencing guardrails.
- Reserved/spare/debug risk: `SPARE`, debug, CRC, perfmon, and error-status registers are exposed as ordinary macros. Accessing them outside supported diagnostics may have hardware-specific side effects.

## Unresolved Cross-Chunk References

- Previous chunk: full start of PWRSEQ0, including address-block comment and `regPWRSEQ0_PANEL_PWRSEQ_DELAY1`, is needed to pair with the first visible `_BASE_IDX`.
- Previous chunks: earlier file prologue, include guards, comments, and any indirect `ix...` or non-`reg...` definitions are outside this slice.
- Next chunk: the rest of `dce_dc_mpc_mpc_cfg_dispdec` after `regMPC_HOST_READ_CONTROL`, including the missing `regMPC_HOST_READ_CONTROL_BASE_IDX` and later MPC config/update-lock definitions.
- Whole-file merge: should verify that every visible register macro has a corresponding `_BASE_IDX` after accounting for the first and last partial pairs, and that repeated HPO DP and MPCC instance sets match the expected ASIC register schema.


### chunk_a535ece4dfd4_0006 lines 13000-15259

# Chunk Research: chunk_a535ece4dfd4_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`
Line range: 13000-15259

## Scope

This chunk is the final slice of the generated DCN 3.5.1 register-offset header. It starts in the middle of an MPC register pair with `regMPC_HOST_READ_CONTROL_BASE_IDX`, then continues through the tail of the MPC block, output color-space conversion offsets, HPO/HDMI encoder blocks, ABM instances, MPCC MCM color-management instances, DLPC, DPIA, HDA/Azalia audio, DIO DPIA muxes, DIG stream mapper registers, and the closing `#endif`.

The content is data-only C preprocessor API. It defines register offset constants and paired `*_BASE_IDX` constants. There are no functions, structs, enums, inline helpers, loops, or executable statements in this range.

## APIs And Data Defined

- The public API surface is a set of `#define` symbols named `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`.
- `reg<REGISTER>` symbols hold generated register offsets, for example `regMPC_OUT0_MUX 0x03d8`, `regAFMT5_AFMT_ACP 0x091b`, `regMPCC_MCM0_MPCC_MCM_SHAPER_CONTROL 0x0453`, `regDPIA_MU_CLOCK_CTRL 0x13800`, and `regDIG4_STREAM_MAPPER_CONTROL 0x1f11`.
- `reg<REGISTER>_BASE_IDX` symbols hold the base-segment selector consumed by AMD display register-access macros. Visible base index values are `0`, `1`, `2`, and `3`; most display/HPO/MPC/ABM/MPCC/DPIA registers use `3`, DIO/DLPC/DIG use `2`, most HDA/Azalia controller endpoint aliases use `0`, and the wall-clock alias uses `1`.
- The requested range contains 1,067 visible register-offset macros and 1,068 visible base-index macros. The extra base-index macro is because line 13000 is the `regMPC_HOST_READ_CONTROL_BASE_IDX` partner for a register offset defined in the previous chunk.

Major visible register families include:

- MPC pending/update-lock and DWB selection: DPP pending status, pending misc status, four sets of `ADR/CFG/CUR` vupdate lock registers, and `regMPC_DWB0_MUX`.
- MPC output mux, denormalization, clamp, and output CSC: `regMPC_OUT0_*` through `regMPC_OUT3_*`, a common CSC coefficient-format register, and per-output CSC mode plus A/B coefficient rows.
- DC performance monitors for MPC and HPO: `regDC_PERFMON15_*` and `regDC_PERFMON23_*` with counter control, state, value, high, and low registers.
- HPO/HDMI stream encoder subblocks: AFMT5 audio/infoframe registers, VPG5 generic packet and ISRC/MPEG registers, DME5 control and memory control, HPO top clock/hardware control, DP stream mapper control registers, HDMI link encoder control/clock control, HDMI FRL config/status/memory control, HDMI stream encoder clock/input/fifo controls, and HDMI TB encoder packet/ACR/audio/video-related registers.
- ABM instances 0-3: each instance exposes PWM user/ambient/target/current/final/min duty-cycle controls, update/sample/lock controls, ABM1 control and coefficient selection, ACE offsets/thresholds, histogram and luma-statistics controls, histogram bin controls, 24 histogram result registers, and a backlight master lock.
- MPCC MCM instances 0-3: each instance contains shaper controls, RGB offsets/scales, shaper LUT index/data/write mask, RAMA/RAMB start/end/region controls, 3D LUT mode/index/data/control/output normalization/output offsets, 1D LUT controls, 1D LUT RAMA/RAMB start/slope/base/end/offset/region controls, and memory power control.
- DLPC and DPIA: DLPC enable/count/snapshot/power/resync/spare/counter-init registers, plus DPIA MU clock/reset controls for ports 0-3, TPI status, interrupts, RBBMIF timeout/status, microsecond reference, port adapter status, glue control, and performance counter controls/index/data.
- HDA/Azalia and DIO tail blocks: AZ controller CORB/RIRB/immediate command/DMA/wall-clock aliases, endpoint immediate command data/index aliases, four DPIA mux controls, and five DIG stream mapper controls.

## Control Flow

There is no runtime control flow in this chunk. Its control effect is indirect: driver code includes this generated header and token-pastes or table-initializes these names to calculate MMIO addresses.

The expected consuming pattern is:

1. DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` with the matching shift/mask header.
2. Register-list macros reference symbols such as `regMPC_OUT0_CSC_MODE` and `regMPC_OUT0_CSC_MODE_BASE_IDX`.
3. Register-access helpers combine the offset and base index with SoC base-address tables.
4. The resulting addresses are used by MMIO read, write, and update helpers for display programming.

Because this is the tail of the file, it also closes the include guard. Any chunk-local extraction that omits earlier lines is not a complete standalone header.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants define compile-time data used to access display hardware state.
- Consumers can use these constants to program or inspect MPC output routing and color conversion, HPO/HDMI packet/audio/FRL/TB state, ABM backlight and histogram state, MPCC color-management LUT state, DLPC power/count state, DPIA MU state, HDA/Azalia command/ring state, DIO mux selection, and DIG stream mapping.
- `*_BASE_IDX` values are semantically part of the address. A correct numeric offset paired with the wrong base index can still target the wrong register aperture.
- Some symbols intentionally alias the same offset in the HDA/Azalia blocks, where different logical views of a register share addresses such as `0x0000`, `0x0001`, `0x0004`, `0x0005`, and `0x0006`.

## Dependencies

- This file is a generated ASIC register-map header for DCN 3.5.1 under the AMD DRM display stack.
- Field-level interpretation depends on the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h` header. This chunk only gives offsets and base-index selectors, not bit masks or shifts.
- Runtime use depends on AMD display register-access infrastructure that maps base index values to absolute MMIO bases and combines them with `reg*` offsets.
- Consumers are typically DCN/HPO/MPC/MPCC/ABM/DIO/DPIA/HDA display modules that build register tables from these generated names. The exact call sites are outside this chunk.
- The address-block comments encode the generator's hardware block grouping and base-address metadata, but the generator/source register database is not present here.

## Risks And Invariants

- Exact generated values are the primary invariant. Any manual change to an offset or base index can silently redirect MMIO to an unrelated hardware register.
- Offset and base-index macros must remain paired by exact name. Line 13000 is a cross-chunk pair half for `regMPC_HOST_READ_CONTROL`; local pair checkers must account for that.
- Token-pasting consumers require exact spelling, instance numbering, and suffix order. Renaming `regABM3_*`, `regMPCC_MCM2_*`, or `regHDMI_TB_ENC_*` symbols would break builds even if numeric values were unchanged.
- Repeated instance blocks are highly regular but not interchangeable. ABM0-ABM3, MPCC_MCM0-MPCC_MCM3, and DPIA/DIG/DIO mux instance registers must preserve their instance-specific prefixes and offsets.
- Shared HDA/Azalia offsets are intentional register aliases, not necessarily duplicate-generation errors.
- The visible MPCC MCM blocks are large indexed LUT programming surfaces. A wrong LUT index/data/control offset can corrupt color-management programming rather than failing obviously at compile time.
- The final `#endif` is part of the header's syntactic integrity. Regenerating or slicing the file must preserve the include guard opened in an earlier chunk.

## Unresolved Cross-Chunk References

- `regMPC_HOST_READ_CONTROL` itself is defined before line 13000; this chunk only contains its `_BASE_IDX` partner.
- The include guard opening, license text, and earlier register families are outside this range.
- The matching shift/mask definitions for all registers listed here are outside this file range and must be read from `dcn_3_5_1_sh_mask.h`.
- Absolute MMIO addresses cannot be resolved from this chunk alone because the base-address tables and register-access macros are external.
- The driver functions that program ABM, MPCC MCM, HPO/HDMI, DPIA, DIO, DIG, DLPC, and HDA registers are outside this chunk, so access ordering, locking, and runtime sequencing cannot be validated here.

