# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6bfea5984b25_0001: lines 1-2690
- chunk_30b1528a112c_0002: lines 2691-5207
- chunk_ca8584169027_0003: lines 5208-7706
- chunk_08978d66b829_0004: lines 7707-10284
- chunk_1bf0ef5802cb_0005: lines 10285-12827
- chunk_c67c81e15951_0006: lines 12828-15513
- chunk_691fd44d22a8_0007: lines 15514-15686

## Synthesized Findings

### chunk_6bfea5984b25_0001 lines 1-2690

# Chunk Research: chunk_6bfea5984b25_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 1-2690

## Scope

This chunk is the opening slice of the generated DCN 3.1.6 register-offset header. It starts with the AMD MIT-style license, opens the `_dcn_3_1_6_OFFSET_HEADER` include guard, and defines C preprocessor constants for DCN 3.1.6 display, audio, DMCU/DMCUB, writeback, MMHUBBUB, DCHUBBUB, and VM register offsets.

The range is data-only preprocessor content. It contains no C functions, structs, enums, global objects, inline helpers, or executable statements. The chunk ends inside the DCHUBBUB SDPIF/VM register block after `regDCN_VM_CONTEXT15_PAGE_TABLE_START_ADDR_LO32_BASE_IDX`; the remaining context 15 end-address/default/fault registers and the closing include guard are outside this requested range.

## APIs And Data Defined

The public API surface is a large set of `#define` constants named like `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`.

- `reg<REGISTER>` constants hold register offsets, for example `regDMCUB_INBOX0_BASE_ADDRESS 0x01d0`, `regAZF0STREAM0_AZALIA_STREAM_INDEX 0x035e`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x04fd`, and `regDCN_VM_CONTEXT15_PAGE_TABLE_START_ADDR_LO32 0x05c6`.
- `reg<REGISTER>_BASE_IDX` constants hold the DCN base segment selector used by token-pasting register-table macros. Values visible in this chunk include `0`, `1`, `2`, and `3`.
- The chunk contains 2,353 visible `#define` lines: 1,176 register-offset macros, 1,176 `BASE_IDX` macros, and the include-guard definition. There is no unpaired register macro at the line-2690 boundary.
- Several names intentionally alias the same offset, especially HDA/Azalia and legacy VGA indexed/data registers. Examples include Azalia global capability/version aliases at `0x4b7000`, CORB/RIRB register field aliases, and VGA aliases such as `regCRTC8_IDX`/`regCRTC8_DATA` and `regATTRDW`/`regATTRX`/`regATTRDR`.

Major visible register families include:

- Early HDA/Azalia decoder blocks using `BASE_IDX 3`: AZ controller 0, endpoint/root immediate command aliases, input endpoint aliases, and wall-clock/CORB/RIRB/controller registers.
- Legacy VGA/MMHUBBUB blocks: memory read/write page addresses, indexed VGA ports, render/mode/security/status/control registers, VGA source selection, and VGAIF/MCIF controls.
- HDA/Azalia controller and stream blocks using relative base `0`: AZ controller 1, endpoint/input/root aliases, and output stream descriptors 0-7 with control/status, link position, cyclic buffer length, format, BDL pointer, and link-position alias registers.
- DCCG clocking and timing registers: pixel-rate resync controls, DP/DTB/HDMI DTO phase and modulo registers, DISPCLK/DPPCLK/DSCCLK/DTBCLK controls, audio DTO, VSYNC latch/counter controls, soft reset, and SYMCLK clock-enable/disable controls.
- DC performance monitor instances `regDC_PERFMON0_*` through `regDC_PERFMON6_*`, with repeated counter control/state/value/high/low register shapes across DCCG, DMU, writeback, MMHUBBUB, audio, and DCHUBBUB blocks.
- DMU, DMCU, RBBMIF, and DMCUB registers: firmware address ranges, RAM access, mailbox/master/slave communication, interrupt controls, timer/scratch registers, secure controls, memory-region offsets/tops, region 3 code-window addresses, inbox/outbox pointers, and fault/status registers.
- Writeback/display writeback blocks: DWB top control, scaler/tap/filter setup, color conversion and gamut remap coefficients, output gamma LUT/index/control, ROM A/B gamma region and slope registers, and writeback performance monitor registers.
- MCIF writeback/MMHUBBUB blocks: buffer manager status/control, buffer Y/C addresses and high addresses, luma/chroma sizes, buffer resolutions, arbitration, p-state/watermark/QoS, warmup, memory power/clock/reset, outstanding counters, and return-path DCC/CRC/test registers.
- Azalia F0 display-audio blocks: controller/root function parameters and codec verbs/responses, stream index/data pairs 0-15, endpoint index/data pairs 0-7, input endpoint index/data pairs 0-7, audio port connectivity, GTC group offsets, clock control, and audio performance monitor registers.
- DCHUBBUB and VM blocks: arbitration watermarks A-D, self-refresh and DRAM clock-change controls, host VM, surface-check addresses, VTG controls, timeout detection, SDPIF aperture/location registers, return-path and DCC controls, VM request/status/debug registers, and VM contexts 0-15 through the context 15 page-table start low register.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at lines 24-25, whose closing `#endif` is beyond this chunk.

The effective consuming flow is:

1. DCN 3.1.6-specific C files include `dcn_3_1_6_offset.h` with the matching `dcn_3_1_6_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Base-address helpers combine `BASE(reg<name>_BASE_IDX)` with `reg<name>` to produce absolute MMIO offsets for register tables.
4. Display, DMUB, audio, writeback, hubbub, interrupt, VM, and clock code uses those tables through normal AMD display register read/write/update helpers.

This chunk therefore changes runtime behavior only indirectly. An incorrect offset or base segment can redirect later MMIO accesses to the wrong hardware register, altering display initialization, DMCUB communication, clock programming, audio routing, writeback programming, VM setup, memory-arbitration watermarks, or interrupt/status handling.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data for hardware address calculation.

State affected by consumers includes DCCG clocks/DTOs, DMCU/DMCUB firmware and mailbox state, power-gating domains, DC interrupt routing/status, writeback buffer programming, MCIF/MMHUBBUB memory request behavior, Azalia audio controller/codec/stream state, DCHUBBUB arbitration and timeout state, and DCN VM context page-table programming.

The paired `BASE_IDX` values are part of the register-address contract. The same numeric offset can refer to different absolute addresses if paired with a different base segment, and this header intentionally mixes segment indexes for different address spaces.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and uses `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)` to populate DMUB DCN 3.1 register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header for the DCN 3.1.6 display resource implementation.
- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; it supplies masks and shifts for many registers whose offsets are defined here.
- DCN base segment values are supplied by consumers, for example `DCN_BASE__INST0_SEG0` through `DCN_BASE__INST0_SEG5` in the visible DCN 3.1.6 consumers. This header supplies segment indexes, not base addresses.
- Register access depends on common AMD display infrastructure such as register-list macros, `reg_helper.h`, DMUB register-table setup, and lower-level MMIO read/write/update helpers.
- Neighbor DCN offset headers such as `dcn_3_1_2_offset.h`, `dcn_3_1_4_offset.h`, `dcn_3_2_0_offset.h`, and later DCN generations share much of the generated shape but have ASIC-specific differences and must not be treated as interchangeable.

## Risks And Invariants

- The main invariant is generated-register-map fidelity. Changing any numeric offset or `BASE_IDX` can silently program the wrong register.
- Macro names are API. Token-pasting consumers require exact `reg` prefixes, instance numbers, block names, and `_BASE_IDX` suffixes.
- Duplicate offsets are often intentional aliases. Generic duplicate-value checks need block and semantic awareness, especially for HDA/Azalia and legacy VGA registers.
- `BASE_IDX` values are not cosmetic. DCN 3.1.6 consumers combine these indexes with hard-coded segment base constants; a correct offset with the wrong segment still resolves to the wrong absolute MMIO address.
- Repeated instance blocks have regular but hardware-specific strides, such as Azalia streams/endpoints/input endpoints and VM contexts. Copying offsets across instances without preserving the generated stride can compile cleanly while targeting the wrong instance.
- The chunk includes security- and fault-adjacent DMCUB/VM registers. Incorrect addresses for `DMCUB_SEC_CNTL`, fault-address/status registers, or VM page-table context registers could affect firmware isolation, fault diagnosis, or GPU virtual-memory programming.
- The file is generated-style preprocessor data. Manual cleanup, renaming, or sorting risks breaking compile-time token-pasting assumptions even if the resulting text looks more regular.
- This range is not a complete standalone header because the include guard closes later in the file.

## Unresolved Cross-Chunk References

- The DCN VM context 15 register sequence continues after line 2690 with `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32`, default address registers, VM fault controls/status/address registers, and later blocks.
- The rest of `dcn_3_1_6_offset.h` after this chunk contains additional DCN 3.1.6 blocks and the final `#endif`; full register-map completeness cannot be checked from this slice alone.
- Field-level meanings, valid values, and bit layouts are outside this file and must be checked in `dcn_3_1_6_sh_mask.h` and the consuming DC/DMUB code.
- Absolute MMIO addresses cannot be resolved from this chunk alone because segment base constants and `BASE(...)` are defined by consumers.
- The generator or source register database is not visible here, so the authoritative reason for gaps, aliases, skipped region numbers, and block-specific base indexes remains external.


### chunk_30b1528a112c_0002 lines 2691-5207

# Chunk Research: chunk_30b1528a112c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 2691-5207

## Scope

This chunk is a middle slice of the generated AMD DCN 3.1.6 register offset header. It contains C preprocessor `#define` constants for MMIO register offsets and companion `*_BASE_IDX` selector macros. It is not executable code and does not define functions, structs, or runtime data.

The range starts inside an existing DCN VM register family, at `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, and ends inside the DPP1 color-management shaper RAMB region list at `regCM1_CM_SHAPER_RAMB_REGION_16_17`. The include guard, earlier display/audio/DCN blocks, and the continuation of DPP1 CM plus later DPP instances are outside this chunk.

Within this range there are 2,393 `#define` lines: 1,197 register-offset macros and 1,196 `*_BASE_IDX` macros. The one visible mismatch is caused by the chunk ending on `regCM1_CM_SHAPER_RAMB_REGION_16_17`; its `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX` appears immediately after the chunk at line 5208.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU DCN resource and DMUB code. The usual pattern is:

- `reg<REGISTER_NAME>`: an offset value, such as `0x060a`.
- `reg<REGISTER_NAME>_BASE_IDX`: an index into the DCN base segment table, usually `2` for this chunk.

Consumers combine these with macros such as `BASE(reg..._BASE_IDX) + reg...` in `dcn316_resource.c` and `dmub_dcn316.c` to populate register-address tables.

Major register families visible in this chunk:

- Tail of DCN VM context/fault offsets: context 15 page table end high/low, default address high/low, VM fault control/status, and fault address high/low. These continue a VM block from the previous chunk.
- `DC_PERFMON6`: DCHUBBUB performance counter control/state/value registers, using address block `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec` and base address comment `0x1534`.
- HUBP pipe instances 0-3: `HUBP0` through `HUBP3` define surface config, address/tiling config, primary/secondary viewport registers for luma/chroma, request sizing, hubp control/clock, VMPG, debug, and clock measurement windows. Pipe instance base comments step by `0x370`: `0x0`, `0x370`, `0x6e0`, `0xa50`.
- HUBPREQ pipe instances 0-3: `HUBPREQ0` through `HUBPREQ3` define pitch, VMID settings, primary/secondary surface and metadata addresses, flip controls and interrupts, current/earliest in-use address latches, expansion modes, TTU/QoS controls, VM aperture and L1 TLB controls, blanking/destination/prefetch/vblank/nominal delivery parameters, cursor settings, DCC controls, UCLK pstate forcing, and flip parameter sets.
- HUBPRET pipe instances 0-3: `HUBPRET0` through `HUBPRET3` define DET/read-return control, crossbar and plane packing related controls, memory power control/status, and read-line status.
- Cursor pipe instances 0-3: `CURSOR0_0` through `CURSOR0_3` define cursor control, position, hot spot, size, surface address high/low, pitch, color, settings, and DMDATA software data registers.
- HUBP-local performance monitors: `DC_PERFMON7` through `DC_PERFMON10` cover pipe-local hubp performance counter controls and values. `DC_PERFMON11` covers the DPP0 performance monitor later in the chunk.
- DPP0 blocks: `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DPP_TOP0`, and `DC_PERFMON11`.
- DPP1 partial blocks: `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and the first 229 `CM1` register offsets through `CM_SHAPER_RAMB_REGION_16_17`.

Notable DPP0/DPP1 register groups:

- CNVC config registers: surface pixel format, format control, floating-point bias/scale, color keyer channels, alpha LUT, pre-dealpha, pre-degamma, pre-real-alpha, pre-CSC matrices and coefficient format.
- CNVC cursor registers: cursor conversion control, color entries, and floating-point scale/bias.
- DSCL registers: scaler coefficient RAM access, scaler modes/taps, filter scale/init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, RECOUT/MPC sizing, line-buffer format/memory, and scaler/output buffer memory power.
- CM registers: control, bias, gamut remap, post CSC, gamma correction LUT and region descriptors, blending gamma LUT and region descriptors, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper LUT and region descriptors, 3D LUT support for DPP0, and test debug registers.
- DPP top registers: DPP control, soft reset, CRC values/control, and host read control.

## Control Flow

There is no local runtime control flow. The file is preprocessor data.

The effective control flow is in consumers that expand register-list macros:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header, defines `BASE`, `SR`, `SRI`, and related macros, then builds static register tables for DPPs, HUBPs, OPPs, OPTCs, HUBBUB, and other DCN hardware objects.
- The same DCN316 resource file instantiates DPP register tables with `DPP_REG_LIST_DCN30(id)` for ids 0-3. This chunk supplies DPP0 and DPP1 offsets needed by those macro expansions; DPP2/DPP3 are later in the source file.
- The DCN316 resource file instantiates HUBP register tables with `HUBP_REG_LIST_DCN30(id)` for ids 0-3 and HUBP masks with `HUBP_MASK_SH_LIST_DCN31(...)`. This chunk supplies the offset side for HUBP/HUBPREQ/HUBPRET/CURSOR instances 0-3.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and builds DMUB service register offsets through `REG_OFFSET_EXP(reg_name)`.

The chunk therefore affects runtime behavior indirectly: wrong constants here cause consumers to read or write the wrong MMIO addresses, but the branch decisions, polling loops, update ordering, and locking behavior are outside the chunk.

## State And Data Effects

The macros themselves have no storage or side effects. When consumed by display driver code, they address hardware state in several major DCN pipeline domains:

- VM and fault state: DCN VM page table end/default address and fault status/address registers identify virtual-memory boundaries and fault reporting.
- Surface fetch state: HUBP/HUBPREQ offsets program pixel format, tiling, viewport geometry, request sizes, pitches, surface addresses, metadata addresses, DCC settings, TMZ flags, VMID settings, and flip controls.
- Timing and QoS state: HUBPREQ destination, blanking, prefetch, vblank, nominal, per-line delivery, TTU, QoS, and UCLK pstate registers drive memory-fetch scheduling and delivery timing.
- Cursor state: cursor position, hot spot, dimensions, surface address, pitch, colors, DMDATA, and conversion settings are exposed for each of four pipes.
- Return/read state: HUBPRET offsets expose DET buffer, read-return/crossbar controls, memory power state, and read-line status.
- DPP conversion/scaling/color state: CNVC, DSCL, CM, and DPP_TOP registers shape input conversion, cursor conversion, scaling filters, line-buffer/output-buffer state, gamut/post-CSC transforms, gamma correction, blend gamma, HDR multiplication, shaper LUTs, 3D LUTs, memory power, debug, and CRC/top-level DPP controls.
- Performance-monitor state: `DC_PERFMON6` through `DC_PERFMON11` offsets select events, control counters, and read counter values for DCHUBBUB, HUBP, and DPP blocks.

The offsets are mostly sequential within each block and are instance-offset copies of the same logical register set. For example HUBP/HUBPREQ/HUBPRET/CURSOR instances use the same register names with numeric instance prefixes and different base-address comments.

## Dependencies

- This header depends on the surrounding include guard `_dcn_3_1_6_OFFSET_HEADER`, which is declared before this chunk and closed after the full file.
- Field masks and shifts are not in this chunk. Consumers pair these offsets with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`.
- The base-index values depend on DCN316 base segment definitions in consumers, such as `DCN_BASE__INST0_SEG0` through `DCN_BASE__INST0_SEG5` in `dcn316_resource.c` and `dmub_dcn316.c`.
- The macro naming scheme depends on resource helper macros such as `SRI(reg_name, block, id)`, `SR`, and `REG_OFFSET_EXP`. For instance `SRI(DCSURF_PRIMARY_SURFACE_ADDRESS, HUBPREQ, 0)` resolves to `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS_BASE_IDX` and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- HUBP field use depends on hubp register and mask-list macros in DCN hubp headers, especially DCN31/DCN30 lists that reference `HUBP0_*`, `HUBPREQ0_*`, and `HUBPRET0_*` names as templates for all instances.
- DPP field use depends on `dcn30_dpp.h`, where `DPP_REG_LIST_DCN30(id)` references `CM`, `CNVC_CFG`, `CNVC_CUR`, `DSCL`, `DPP_TOP`, and `CURSOR0_` macro families supplied in this chunk for DPP0/DPP1.
- Register meanings depend on AMD DCN hardware specifications. This offset header only provides addresses, not access rules, legal values, field encodings, sequencing requirements, or volatile status semantics.

## Risks And Invariants

- Offset/base-index pairs must stay paired. A missing or wrong `*_BASE_IDX` changes the final MMIO address even if the register offset is correct.
- The chunk boundary splits logical definitions. The start omits earlier DCN VM context macros and the end omits the `BASE_IDX` for `regCM1_CM_SHAPER_RAMB_REGION_16_17`, plus the remaining DPP1 shaper, 3D LUT, and debug registers.
- Generated instance patterns are an invariant. HUBP/HUBPREQ/HUBPRET/CURSOR instances 0-3 should remain structurally aligned; accidental edits to one instance can create pipe-specific failures that are difficult to trace.
- DPP0 and DPP1 CM blocks are large repeated LUT/register families. Missing one region descriptor, swapping RAMA/RAMB, or mixing channel suffixes `_R`, `_G`, and `_B` could corrupt color programming without compile-time errors.
- Several register names represent latch/status registers (`SURFACE_INUSE`, `SURFACE_EARLIEST_INUSE`, `HUBPRET_READ_LINE_STATUS`, memory power status, perf counter values). Treating them like ordinary writable config registers in consumers would be risky, but access permissions are not documented here.
- Surface address and metadata address registers are split high/low and luma/chroma. Consumers must preserve correct order and pairing to avoid fetching the wrong memory surface.
- Flip, update-lock, DCC, TMZ, VMID, pstate-force, and QoS registers affect display correctness, security attributes, power behavior, and memory scheduling. Wrong offsets can surface as blank screens, underflow, hangs, corruption, or fault storms.
- These macros are global preprocessor names. Including multiple ASIC offset headers in one translation unit can collide if they define the same `reg...` names with different values.
- Manual edits to this generated file are high risk unless synchronized with the corresponding `dcn_3_1_6_sh_mask.h`, resource macro lists, and the hardware register source used to generate the header.

## Unresolved Cross-Chunk References

- Earlier chunks define the include guard, the start of the DCN VM block, and all register families before `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`.
- The `regDCN_VM_CONTEXT15_*` and fault macros at the start of this range are only the tail of a larger VM context/fault register group; context 0-14 definitions and earlier context 15 fields are outside this chunk.
- The next line after this chunk defines `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX`; later lines continue DPP1 CM with remaining shaper RAMB regions, memory power 2, 3D LUT, and test debug registers.
- DPP2/DPP3 CNVC/DSCL/CM/DPP_TOP/perfmon offsets are not in this chunk, although `dcn316_resource.c` creates DPP register tables for ids 0-3.
- The shift/mask definitions that explain each register field are in `dcn_3_1_6_sh_mask.h`, not this offset header.
- Runtime users that determine legal programming order, locking, polling, and read-modify-write behavior live in DCN HUBP, DPP, resource, hwseq, and DMUB code outside this chunk.


### chunk_ca8584169027_0003 lines 5208-7706

# Chunk Research: chunk_ca8584169027_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`  
Line range: 5208-7706

## Scope

This chunk is a generated AMD DCN 3.1.6 register-offset header slice. It contains preprocessor constants only: `reg...` register offset macros and companion `reg..._BASE_IDX` macros. There are no functions, structs, enums, local variables, executable statements, or control-flow constructs.

The requested range contains 2,399 `#define` lines. The line range starts inside the existing DPP1 color-management block with the `_BASE_IDX` for `regCM1_CM_SHAPER_RAMB_REGION_16_17`, continues through the tail of DPP1 CM, covers complete DPP2 and DPP3 display-pipe register groups, defines MPC/MPCC composition and output-gamma groups, and ends at `regMPC_OUT2_CSC_MODE_BASE_IDX` inside the MPC output color-space conversion block.

## APIs and Macro Surface

The API surface is the generated macro namespace consumed by AMDGPU display register tables and MMIO helper code. Each complete register in the range normally has two compile-time constants:

- `reg<block>_<register>`: the register offset value, such as `regCNVC_CFG2_FORMAT_CONTROL 0x0fa6`, `regCM3_CM_3DLUT_DATA 0x11d4`, or `regMPC_OUT1_CSC_MODE 0x05ae`.
- `reg<block>_<register>_BASE_IDX`: the base-index selector for the AMD register-access aperture. DPP/DPP-CM/DPP-perfmon groups in this chunk use base index `2`; MPC/MPCC groups use base index `3`.

Visible address-block groups are:

- Lines 5208-5250: tail of `dce_dc_dpp1_dispdec_cm_dispdec`, including late `CM1` shaper RAMB region descriptors, CM memory power/status, 3D LUT programming, 3D LUT output normalization/offsets, and CM test-debug index/data.
- Lines 5253-5268: `dce_dc_dpp1_dispdec_dpp_top_dispdec`, defining `DPP_TOP1` control, soft reset, CRC values/control, and host read control.
- Lines 5269-5290: `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON12` counter control, state, current value, high, and low registers.
- Lines 5291-5356: `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, defining `CNVC_CFG2` surface pixel format, format control, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix banks, coefficient format, pre-degamma, and pre-realpha offsets.
- Lines 5357-5368: `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`, defining `CNVC_CUR2` cursor control, cursor palette colors, and FP scale/bias.
- Lines 5369-5440: `dce_dc_dpp2_dispdec_dscl_dispdec`, defining `DSCL2` scaler coefficient RAM, mode/tap/control, luma/chroma scale ratios and initial phases, black color, update, viewport/recout/manual recout, debug, coefficient RAM conflict, mode status, and memory power offsets.
- Lines 5441-5944: `dce_dc_dpp2_dispdec_cm_dispdec`, defining a full `CM2` color-management register family: degamma/gamma correction, gamut remap, alpha/gamut coefficients, blend gamma, HDR multiplier, memory power, dealpha, shaper LUT/RAMA/RAMB, 3D LUT, output normalization/offset, and test debug.
- Lines 5945-5960: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, defining `DPP_TOP2` control/reset/CRC/host-read offsets.
- Lines 5961-5982: `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON13` offsets.
- Lines 5983-6048: `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, defining the `CNVC_CFG3` equivalent of DPP2 pixel conversion, keying, alpha, and pre-CSC controls.
- Lines 6049-6060: `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, defining `CNVC_CUR3` cursor control/color/FP scale-bias offsets.
- Lines 6061-6132: `dce_dc_dpp3_dispdec_dscl_dispdec`, defining the `DSCL3` scaler equivalent of DPP2 scaler registers.
- Lines 6133-6636: `dce_dc_dpp3_dispdec_cm_dispdec`, defining the `CM3` color-management equivalent of the DPP2 CM block.
- Lines 6637-6652: `dce_dc_dpp3_dispdec_dpp_top_dispdec`, defining `DPP_TOP3` control/reset/CRC/host-read offsets.
- Lines 6653-6674: `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON14` offsets.
- Lines 6675-6802: `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`, defining four MPCC compositor instances with top/bottom selection, OPP id, control, alpha, background color, gains, memory power, mux status, and status/error registers.
- Lines 6803-6874: `dce_dc_mpc_mpc_cfg_dispdec`, defining global MPC clock gating, soft reset, control, out-mux, output controls, debug, CRC, GSL, clock control, and DWB mux offsets.
- Lines 6875-6896: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON15` offsets.
- Lines 6897-7616: `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec`, defining four MPCC output-gamma/gamut-remap instances with OGAM LUT/index/data controls, RAMA/RAMB piecewise region descriptors, memory power, gamut remap mode/format, and A/B coefficient banks.
- Lines 7617-7706: start of `dce_dc_mpc_mpc_ocsc_dispdec`, defining MPC output muxes, output denormalization controls for outputs 0-3, shared output CSC coefficient format, and CSC mode/coefficient A/B banks for outputs 0 and 1, ending at the `MPC_OUT2_CSC_MODE` pair.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is controlled by the header guard at file scope outside this range, and the contents are a declarative list of generated hardware-register constants.

The generated ordering still conveys hardware programming structure:

- The chunk begins by finishing a DPP1 CM programming area: shaper RAMB region descriptors are followed by memory power, 3D LUT access, 3D LUT output adjustment, and test-debug registers.
- DPP2 and DPP3 are emitted in display-pipe order: pixel conversion (`CNVC_CFG`), cursor (`CNVC_CUR`), scaler (`DSCL`), color management (`CM`), top-level DPP control, and DPP-local perfmon.
- MPC content is emitted after the DPP blocks: per-MPCC composition instances, global MPC configuration/perfmon, per-MPCC output gamma and gamut remap, then output color-space conversion.
- Repeated hardware instances use regular suffixes and offset strides. DPP2 and DPP3 duplicate most CNVC/DSCL/CM/DPP_TOP/perfmon names with different instance numbers and offset ranges. MPCC0-3 and MPCC_OGAM0-3 similarly repeat with different base offsets.

Downstream AMDGPU code supplies the actual control flow when it selects this ASIC register map, builds register tables, and passes these macros into register read/write/update helpers.

## State and Data Semantics

The macros describe hardware-visible MMIO register locations rather than C-owned state. State categories visible in this slice include:

- DPP1 late color-management state: shaper RAMB piecewise regions, CM memory power/status, 3D LUT mode/index/data/read-write control, normalized output factors/offsets, and debug selection/data.
- DPP2/DPP3 pixel conversion state: surface format, format control, floating-point bias/scale, color keyer and alpha controls, pre-dealpha/pre-realpha/pre-degamma, pre-CSC matrix banks, and coefficient format.
- DPP2/DPP3 cursor state: cursor control, cursor color entries, and cursor FP scale/bias.
- DPP2/DPP3 scaler state: coefficient RAM selection/data, scaler mode and tap control, luma/chroma horizontal and vertical ratios, initial phase values, black color, update controls, viewport dimensions and starts, recout/manual recout, debug status, conflict status, and memory power.
- DPP2/DPP3 CM state: degamma and gamma correction LUTs, gamut remap matrices, alpha/gamut coefficient banks, blend gamma LUT/RAMA/RAMB regions, HDR multiplier, memory power, dealpha, shaper LUT/RAMA/RAMB regions, 3D LUT access/data/output normalization, and debug registers.
- DPP top and perfmon state: per-DPP control/reset/CRC/host-read registers plus `DC_PERFMON12`, `DC_PERFMON13`, and `DC_PERFMON14` counter controls, state, and values.
- MPCC composition state: source muxing, OPP routing, alpha multiplication, background color, top/bottom gain, memory power, mux status, idle/busy/disabled status, and data-error flags for MPCC0-3.
- MPC global state: clock gating, soft reset, MPC control, output mux and output controls, debug controls/data, CRC result/selection, GSL controls, clock controls, and DWB muxing.
- MPCC OGAM/gamut state: per-instance output gamma LUT controls/data, RAMA/RAMB piecewise region programming, memory power, gamut remap mode/format, and A/B matrix coefficient banks.
- MPC OCSC state visible before the chunk boundary: output muxes 0-3, denormalization clamps for outputs 0-3, shared output CSC coefficient format, and output CSC mode/coefficient banks for outputs 0 and 1 plus the mode register for output 2.

The numeric offsets and base indices form a hardware ABI. Similar names across instances are not interchangeable: for example `CM2` and `CM3` describe separate DPP pipes, `DC_PERFMON12` through `DC_PERFMON15` belong to different blocks, and MPCC/OGAM instances use distinct offset ranges under base index `3`.

## Dependencies

This header slice depends on the generated AMD display register model under `drivers/gpu/drm/amd/include/asic_reg`. It is intended to be included with matching DCN 3.1.6 register field definitions and AMDGPU display register-access infrastructure.

Visible and implied dependencies include:

- Matching field shift/mask definitions, especially the sibling DCN 3.1.6 `*_sh_mask.h` header, for the bit layout of each offset defined here.
- AMDGPU DC register-table construction for DPP, CNVC, cursor, DSCL, CM, DPP top, DPP perfmon, MPC, MPCC, MPCC OGAM, gamut remap, and output CSC blocks.
- Register access helpers that combine a `reg...` offset with its `reg..._BASE_IDX` selector.
- Hardware instance conventions encoded by generated comments such as `dce_dc_dpp2_dispdec_cm_dispdec`, `dce_dc_mpc_mpcc_ogam3_dispdec`, and `dce_dc_mpc_mpc_ocsc_dispdec`.
- Adjacent chunks of this same oversized header, because the requested range begins inside a logical DPP1 CM block and ends inside a logical MPC OCSC block.

## Risks and Edge Cases

- The first line in the requested range is only `regCM1_CM_SHAPER_RAMB_REGION_16_17_BASE_IDX`; the corresponding offset macro is at line 5207, outside this chunk. Pair-based tooling must tolerate the split.
- The chunk ends after `regMPC_OUT2_CSC_MODE_BASE_IDX`. The output-2 CSC coefficient registers, output-3 CSC registers, and any later OCSC debug/test registers are outside this range.
- The file is generated hardware ABI. Manual changes to offsets, instance suffixes, or base indices can compile cleanly while redirecting MMIO access to the wrong register.
- Repeated block shapes increase copy/paste and table-generation risk. DPP2 vs DPP3, CM2 vs CM3, MPCC0-3, OGAM0-3, and output CSC0-3 all use very similar macro names with different offsets.
- Base index `2` vs `3` is semantically significant. Reusing an offset with the wrong `_BASE_IDX` can target the wrong register aperture even if the register name looks correct.
- Many color paths use double-buffered or paired data banks: RAMA/RAMB LUT regions, A/B CSC coefficient banks, and per-channel R/G/B offsets. Deduplicating or partially copying these macros can break color programming.
- Sparse offset ranges are normal. Consumers should not infer that every numeric address between two visible offsets is a valid register.
- Perfmon numbering is block-specific. `DC_PERFMON12`, `13`, and `14` are tied to DPP1/DPP2/DPP3 in this chunk, while `DC_PERFMON15` belongs to MPC.

## Unresolved Cross-Chunk References

- The preceding chunk is required for the start of the DPP1 CM block, including `regCM1_CM_SHAPER_RAMB_REGION_16_17` at line 5207 and earlier shaper/gamma/color-management offsets.
- The following chunk is required to complete `dce_dc_mpc_mpc_ocsc_dispdec`, beginning after `regMPC_OUT2_CSC_MODE_BASE_IDX` with output-2 CSC coefficients and later OCSC definitions.
- Matching shift/mask chunks are required to explain bit fields, enable bits, status bits, and coefficient encoding for these offsets.
- Runtime users are outside this header slice. The merged per-file research should connect these macros to AMDGPU DC register table macros, color-management programming, scaler setup, MPCC/MPC composition, perfmon access, and output CSC programming.
- Neighboring DCN version headers are needed to determine which offsets are specific to DCN 3.1.6 versus shared with nearby DCN 3.1.x register maps.


### chunk_08978d66b829_0004 lines 7707-10284

# Chunk Research: chunk_08978d66b829_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 7707-10284

## Scope

This chunk is a generated DCN 3.1.6 ASIC register offset header segment. It contains preprocessor constants only: each hardware register macro has a matching `_BASE_IDX` macro. There are no C functions, structs, runtime branches, or direct reads/writes in this range.

The chunk defines 1,193 register offset names and 1,193 matching base-index names, for 2,386 `#define reg...` macros. These symbols are consumed by AMDGPU display code through register-list tables and register access helpers elsewhere in the driver.

## APIs And Register Families

The public surface is the macro namespace exported by this header:

- `regMPC_OUT2_*`, `regMPC_OUT3_*`, and `regMPC_OCSC_TEST_DEBUG_*` continue the MPC output CSC block from the previous chunk. This slice begins mid-block at `regMPC_OUT2_CSC_C11_C12_A` and includes output 2/3 matrix coefficients, A/B coefficient banks, CSC mode for output 3, and OCSC test debug index/data registers.
- `dce_dc_mpc_mpc_rmu_dispdec` starts at line 7763 and defines `regMPC_RMU_*`, `regMPC_RMU0_*`, and `regMPC_RMU1_*`. It covers RMU control and memory power, shaper LUT programming, RAM A/B region tables, 3D LUT index/data/read-write controls, normalization factors, output offsets, gamut remap mode, coefficient sets, and debug index/data.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec` define four repeated ABM instances. Each instance exposes backlight/PWM programming, current and target backlight levels, luminance gain LUT access, test/debug controls, pipe selection, master lock, and VBI-related registers.
- `dce_dc_opp_dpg[0-3]_dispdec`, `dce_dc_opp_fmt[0-3]_dispdec`, `dce_dc_opp_oppbuf[0-3]_dispdec`, `dce_dc_opp_opp_pipe[0-3]_dispdec`, and `dce_dc_opp_opp_pipe_crc[0-3]_dispdec` define repeated OPP pipe resources: display pattern generator, format clamp/control, output pixel processor buffers, pipe control, and pipe CRC result registers.
- `dce_dc_opp_dscrm[0-2]_dispdec` defines DSC forward configuration registers for three DSCRM blocks. `dce_dc_opp_opp_top_dispdec` adds top-level OPP clock/ABM control. `dce_dc_opp_opp_dcperfmon_dc_perfmon_dispdec` defines `DC_PERFMON16` performance counter registers.
- `dce_dc_optc_odm[0-3]_dispdec` defines ODM input mux/global control registers and input CRC/debug registers for four ODM instances.
- `dce_dc_optc_otg[0-3]_dispdec` defines four full OTG timing-generator instances. Each instance includes horizontal/vertical totals, blanking and sync timing, startup/vupdate/vready parameters, master enable/update lock, trigger and global sync controls, dynamic refresh-rate registers, CRC windows/results, stereo/interlace/status/snapshot/readback, flow control, and spare registers.
- `dce_dc_optc_optc_misc_dispdec` defines misc OPTC/DWB/GSL selects and test/debug control. `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` defines `DC_PERFMON17` performance counter registers.
- `dce_dc_dio_hpd[0-4]_dispdec` defines five HPD interrupt/status/filter blocks.
- `dce_dc_dio_dp0_dispdec` defines DP0 link, stream, PHY, MSA, secondary packet, DSC, MST/MSE, MSO, ALPM, GSP, and debug/status registers.
- `dce_dc_dio_dig0_dispdec` defines DIG0 HDMI/TMDS/AFMT front-end/back-end control, packet/audio/ACR/infoframe, CRC/test-pattern, FIFO, and disable/version registers.
- `dce_dc_dio_dp1_dispdec` starts near the end of the chunk and defines the first part of DP1, ending at `regDP1_DP_SEC_FRAMING3`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time symbol substitution:

1. Driver source includes this offset header, usually together with matching mask/shift headers.
2. Register tables reference `reg...` macros for address offsets and `_BASE_IDX` macros for selecting the MMIO base aperture.
3. Register access wrappers combine the base index and offset to issue actual MMIO reads/writes.

The repeated instance naming (`ABM0` through `ABM3`, `OTG0` through `OTG3`, `HPD0` through `HPD4`, `DP0`/`DP1`) is the primary mechanism by which higher-level driver code selects a hardware block instance.

## State

The header itself owns no mutable state. It names hardware state held in display engine registers:

- MPC/RMU color pipeline state: CSC matrices, shaper LUTs, 3D LUTs, gamut remap coefficients, and RMU memory power controls.
- OPP state: ABM/backlight configuration, pattern generator mode, output format controls, buffers, pipe routing, CRC capture, DSC forwarding, and OPP-level clocks.
- OPTC state: ODM routing, OTG timing counters, frame/vblank/vsync timing, update locks, CRC windows/results, dynamic refresh rate, stereo/interlace modes, and performance counters.
- DIO state: HPD interrupt/filter state, DisplayPort link/PHY/stream/secondary-packet state, HDMI/TMDS packet/audio state, and DIG enable/status.

All `_BASE_IDX` values in this slice are numeric constants. Most MPC/OPP/OPTC definitions use base index `3`; DIO HPD/DP/DIG definitions use base index `2`.

## Dependencies

This chunk depends on the broader generated DCN register contract:

- Adjacent chunks provide the preceding and following parts of the same header, including the beginning of the MPC OCSC block before line 7707 and the rest of DP1 after line 10284.
- Matching mask/shift headers are required to interpret bitfields for these offsets. This file only identifies register addresses and base apertures.
- AMD display driver code depends on exact macro spelling and exact numeric values. These names are likely used in per-generation register lists, for example `*_regs` or `*_shift`/`*_mask` table construction.
- Register programming code must understand hardware sequencing rules not present here, such as update locks around OTG timing changes, ABM master locks, LUT index/data ordering, and HPD interrupt handling.

## Risks

- The chunk starts and ends inside larger logical blocks. Treating this range as standalone can hide that `regMPC_OUT2_CSC_MODE` is before this chunk and that the DP1 block continues after it.
- Manual edits are high risk because the file is generated and downstream code relies on exact offsets. A typo in either a register macro or `_BASE_IDX` macro can silently redirect MMIO access.
- Instance blocks are highly repetitive but not always perfectly contiguous in address space. Copy/paste assumptions across ABM/OPP/OTG/DP instances should be checked against the generated values.
- The address-block comments include base addresses, but the macros already contain final offsets used by the driver. Consumers should not add the comment base a second time unless the surrounding access layer explicitly expects relative offsets.
- Base index changes are architectural, not cosmetic. Mixing base index `2` DIO registers with base index `3` display-core registers would access the wrong aperture.

## Unresolved Cross-Chunk References

- Lines before 7707 contain the start of the MPC OCSC register family, including earlier `MPC_OUT0`, `MPC_OUT1`, and the missing `regMPC_OUT2_CSC_MODE` entry for the output-2 coefficients visible here.
- Lines after 10284 contain the remainder of `dce_dc_dio_dp1_dispdec`, including later DP1 secondary-packet, MST/MSE, DSC, MSO, ALPM, and GSP registers if the DP1 layout mirrors DP0.
- The file-level header guard, generation provenance, and earlier address-block ordering are outside this chunk.
- Bitfield meanings for every register in this range are unresolved here and must be read from the corresponding DCN 3.1.6 mask/shift header or hardware register specification.


### chunk_1bf0ef5802cb_0005 lines 10285-12827

# Chunk Research: chunk_1bf0ef5802cb_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 10285-12827

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register-offset header. It contains preprocessor-only register address definitions for AMD display I/O and DCIO blocks, with each visible register normally represented by a pair of macros: `reg<name>` for the register offset and `reg<name>_BASE_IDX` for the base-address segment selector.

The requested range starts inside the `dce_dc_dio_dp1_dispdec` address block at `regDP1_DP_SEC_FRAMING4` and ends inside the `dce_dc_dcio_dcio_uniphy5_dispdec` address block at `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32`. It does not include the file's include guard, earlier display blocks, the beginning of DP1, the remainder of UNIPHY5, or the closing `#endif`.

The visible content has 2,391 `#define reg...` lines: 1,196 offset macros and 1,195 `*_BASE_IDX` macros. The one-count difference is caused by the range ending after `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32` but before its `*_BASE_IDX` companion.

## APIs And Data Defined

- The API surface is a generated macro set consumed by AMD display driver register-table code. This chunk defines symbolic register offsets, not functions, structs, enums, or executable logic.
- All visible `*_BASE_IDX` values are `2`, so these definitions target the same generated base segment index even though the address-block comments show different per-instance base addresses.
- DP/DIG instance coverage includes the tail of `DP1`, complete `DIG1`, complete `DP2`, complete `DIG2`, complete `DP3`, complete `DIG3`, complete `DP4`, and complete `DIG4`.
- AFMT/DME/VPG coverage includes complete instance blocks for `AFMT0..AFMT4`, `DME0..DME4`, and `VPG0..VPG4`.
- AUX and DDC/I2C coverage includes complete `DP_AUX0..DP_AUX4`, `DC_I2C_*`, DIO scratch/link-control, and DC perf monitor 18 blocks.
- DCIO coverage includes generic DCIO registers, GPIO/DDC/HPD/AUX pad controls, complete `UNIPHY0..UNIPHY4` reserved macro-control offset ranges, and the beginning of `UNIPHY5`.

Major register families visible in the chunk include:

- DisplayPort stream/link registers: `DP_LINK_CNTL`, pixel format, MSA timing/colorimetry, video timing/N/M, DPHY training/scrambler/CRC, secondary data packets, audio `M/N`, MST/MSE slot allocation, MSO/DSC, ALPM, and GSP controls.
- DIG/HDMI/TMDS front-end and back-end registers: DIG CRC/test/FIFO status, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, AFMT gateway control, TMDS control characters, sync patterns, DC balancing, version, and force-disable controls.
- AFMT audio packet/infoframe registers: VBI packet control, audio packet controls, audio info, IEC 60958 words, audio CRC, ramp controls, status, source control, interrupt status, and memory power controls.
- DME/VPG packet blocks: DME control/memory control and VPG generic, AVI, gamut, vendor-specific, HDR, SPD, and MPEG info packet registers.
- AUX/I2C and GPIO/pad registers: DP AUX transaction controls, software data, interrupt control, PHY wake control, DDC I2C setup/speed/transaction/request/status, GPIO generic/DDC/GENLK/HPD/power-sequence/pad-strength controls, and AUX pad controls.
- DCIO/UNIPHY registers: generic DCIO controls, ref clock, UNIPHY A-G link/channel crossbar controls, write-command delay, pin straps, intercept state, GSL pad controls, soft reset, and reserved UNIPHY macro-control offset windows.

## Control Flow

There is no runtime control flow in this range. The macros affect control flow only indirectly when display driver code expands symbolic register names into MMIO addresses.

The typical consuming flow is:

1. DCN 3.1.6 display resource or hardware-block code includes this offset header and the matching `dcn_3_1_6_sh_mask.h` field/mask header.
2. Register-list macros or per-block register structs paste a symbolic register token into `reg<name>` and `reg<name>_BASE_IDX`.
3. Register access helpers combine the selected base segment with the offset macro to produce an MMIO address.
4. Runtime code reads, writes, or updates the computed address to configure DP/HDMI links, audio packets, AUX/DDC transactions, GPIO/HPD pads, DCIO reset/clock state, or UNIPHY link routing.

Because the chunk is a generated offset map, ordering is not executable control flow. Its order does, however, show repeated instance patterns and helps consumers/generators keep instance register tables aligned.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Consuming code uses these constants to address mutable hardware state in display output pipelines, including DP stream setup, HDMI/TMDS packet generation, AFMT audio formatting, AUX/DDC communication, GPIO/HPD state, DCIO clock/reset state, UNIPHY lane routing, and display performance counters.
- The paired `reg...` and `reg..._BASE_IDX` values are inseparable address-calculation data. A correct offset with the wrong base index can still target the wrong MMIO region.
- Repeated instance blocks are offset-strided: for example complete `DP2`, `DP3`, and `DP4` DP blocks use matching register families at offsets around `0x2308`, `0x2408`, and `0x2508`; complete `DIG1..DIG4` blocks use matching families around `0x218b`, `0x228b`, `0x238b`, and `0x248b`.
- The UNIPHY reserved macro-control windows are consecutive offset ranges per instance. `UNIPHY0..UNIPHY4` each expose reserved entries `0..57`; `UNIPHY5` is only partially visible here.

## Dependencies

- This file is a generated ASIC register contract for DCN 3.1.6. It depends on matching generated base-address data and register-access helper macros elsewhere in the AMDGPU display driver.
- The matching bitfield and mask definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; this chunk supplies only offsets and base indexes, not field semantics.
- Consumers commonly depend on token-pasting conventions: exact `reg` prefix, instance number placement, register stem, and `_BASE_IDX` suffix must be preserved.
- Runtime access depends on AMD display MMIO helpers and register-table initializers in `drivers/gpu/drm/amd/display`, which are outside this chunk.
- Hardware-level semantics come from DCN/DIO/DCIO display IP definitions; comments in this chunk identify address blocks and base addresses but do not explain bit behavior.

## Risks And Invariants

- The range is not syntactically or semantically complete as a standalone header slice. It starts after the beginning of `DP1` and ends before the `BASE_IDX` macro for `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32`.
- Exact numeric fidelity is the key invariant. Any changed offset or base index can silently redirect MMIO to the wrong register.
- Offset/base-index macro pairs must remain paired. The final visible offset macro's missing base-index macro is a chunk-boundary artifact, not necessarily a source error.
- Instance numbering is part of the API. Copying a `DP3`, `DIG4`, `AFMT2`, `VPG1`, or `UNIPHY5` name or value into the wrong instance can compile while programming the wrong hardware block.
- Repeated block shapes are intentional. DP, DIG, AFMT, DME, VPG, AUX, and UNIPHY instance blocks repeat with predictable naming and offset strides, so duplicate-looking patterns should not be treated as accidental duplication without checking the instance prefix.
- Several registers are control, interrupt, reset, or power-related (`DCIO_SOFT_RESET`, GPIO pad controls, AFMT memory power, AUX wake control, force-disable controls). Incorrect offsets in this chunk can affect link bring-up, hotplug/DDC behavior, audio metadata, or display output stability.
- Reserved UNIPHY macro-control names do not reveal field semantics. Their reserved naming increases the risk of mistaken manual edits because correctness depends on the generated hardware map rather than descriptive names.

## Unresolved Cross-Chunk References

- The beginning of the `DP1` block, including its link, stream, DPHY, and early secondary-data registers, is before line 10285.
- The `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32_BASE_IDX` macro and the rest of `UNIPHY5` reserved entries are after line 12827.
- The header guard, earlier DCN 3.1.6 offset blocks, later offset blocks, and final `#endif` are outside this chunk.
- Field masks, shifts, and bit-level semantics are outside this chunk in the matching `dcn_3_1_6_sh_mask.h` and related generated headers.
- The driver code that builds register tables and performs MMIO reads/writes is outside this chunk, so this report cannot verify which of the visible macros are referenced by each DCN 3.1.6 runtime path.
- The generator or authoritative register database for these offsets is not visible, so the source of address gaps, reserved ranges, and instance base-address choices remains external.


### chunk_c67c81e15951_0006 lines 12828-15513

# Chunk Research: chunk_c67c81e15951_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 12828-15513

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register-offset header. It contains C preprocessor constants only: `#define` symbols for memory-mapped display registers (`reg*` plus matching `*_BASE_IDX`) and indexed indirect registers (`ix*`). There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The requested range begins inside the `dce_dc_dcio_dcio_uniphy5_dispdec` block and ends inside the `azf0inputendpoint1_inputendpointind` block. The complete visible content covers the tail of UNIPHY5 reserved macro-control offsets, all UNIPHY6 reserved macro-control offsets, panel power sequencing instances 0-1, DSC instances 0-2, HPO/DP/HDMI stream and link encoder blocks, DCHVM, legacy VGA indirect indexes, and a large set of Azalia/HDA audio indirect codec, stream, endpoint, and input-endpoint indexes.

## APIs And Data Defined

- The `reg*` macros define register offsets used by AMD display MMIO access tables. Each normal offset macro is paired with a `*_BASE_IDX` macro, almost always value `2` in this chunk.
- The `ix*` macros define indirect register indexes, generally with base address comments of `0x0`. These do not have `*_BASE_IDX` companions in this chunk.
- The chunk starts with `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32_BASE_IDX` at line 12828, so the corresponding `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED32` offset and earlier UNIPHY5 reserved offsets are outside the requested range.
- Complete register-offset blocks visible in the chunk include:
  - `dce_dc_dcio_dcio_uniphy6_dispdec`, base `0x1440`: `regDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, each with base index `2`.
  - `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`, and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, base `0x1b0`: GPIO power sequence controls, panel power sequence state/delays/reference dividers, backlight PWM controls, register lock, and spare registers.
  - DSC instance blocks for `DSCC0/1/2`, `DSCCIF0/1/2`, `DSC_TOP0/1/2`, and associated `DC_PERFMON19/20/21`: compressor configuration/status/interrupts, PPS config registers `0`-`22`, error/stat counters, rate-buffer fullness, debug rotate controls, top/debug controls, and perf counter registers.
  - HPO and high-performance output blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0`-`3`, `regDC_PERFMON22_*`, HDMI stream encoder 0 `AFMT5/DME5/VPG5`, DP stream encoders 0-3, `APG0`-`3`, `DME6`-`9`, `VPG6`-`9`, DP Sym32 encoders 0-3, DP link encoders 0-1, and DP DPHY Sym32 blocks 0-1.
  - `dce_dc_dchvm_hvm_dispdec`, base `0x0`: `regDCHVM_CTRL0`, memory page control, clock control, RIOMMU control, fault address/status, and RIOMMU status.
- Indirect register blocks visible in the chunk include:
  - VGA indexed registers: sequencer indexes `ixSEQ00`-`ixSEQ04`, CRT controller indexes `ixCRT00`-`ixCRT22` with gaps, graphics controller indexes `ixGRA00`-`ixGRA08`, and attribute controller indexes `ixATTR00`-`ixATTR14`.
  - Azalia F2 codec blocks: output endpoint converter/pin parameters, 14 audio descriptors, sink information/manufacturer/product/port identifiers plus sink descriptions, input endpoint converter/pin parameters, and root function parameters.
  - Azalia CRC result blocks: input CRC0/CRC1 and output CRC0/CRC1 channel results for channels 0-7.
  - Azalia F0 stream blocks 0-15: each stream exposes FIFO size/status, status descriptor, FIFO write pointer, and cumulative request count indexes.
  - Azalia F0 output endpoint blocks 0-7: each repeats converter capabilities/format/channel/stream/digital controls, stream formats/rates, stripe/ramp/GTC controls, pin capabilities/sense/widget/channel-speaker controls, audio descriptors 0-13, multichannel/lipsync/HBR/sink info, hot-plug and unsolicited response controls, codec status overrides, LPIB snapshots, coding/format/wireless/keepalive controls, and audio enable/interrupt status indexes.
  - Azalia F0 input endpoint 0 is complete in the chunk. Input endpoint 1 begins at line 15497 and continues beyond the requested range; this chunk includes it through `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by AMD DC code through generated register lists and token-pasting macros.

Typical downstream control flow is indirect:

1. A DCN 3.1.6 implementation includes this offset header and the matching shift/mask header.
2. Register table macros paste a logical register name into the generated `reg*`/`*_BASE_IDX` or `ix*` names.
3. MMIO helpers combine a `reg*` offset with its base segment index, or use an `ix*` value as an indirect register selector.
4. Display, audio, DSC, HPO, power sequencing, and diagnostics code then reads or writes the resolved register address.

Bad values here do not change C branch structure directly, but they redirect later hardware accesses. That can change panel power sequencing, backlight PWM, DSC setup, high-performance output programming, DP/HDMI packet generation, audio endpoint setup, VGA compatibility access, or performance/CRC diagnostics.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants become compile-time data for register access tables.
- Visible state domains represented by the macros include UNIPHY reserved macro-control state, panel/GPIO/backlight power sequencing state, DSC compressor configuration and statistics, DC/HPO performance counters, HPO DP/HDMI stream state, DP Sym32/link/DPHY state, DCHVM/RIOMMU status and fault state, VGA indirect state, and Azalia/HDA audio codec/stream/endpoint state.
- `*_BASE_IDX` values are part of address derivation. In this chunk, visible `reg*` pairs use base index `2`; using the right numeric offset with the wrong base index would still compile but point at the wrong register segment.
- The indirect `ix*` values are register selector numbers, not ordinary MMIO offsets with a base-index pair. Consumers must use the proper indirect access path for these symbols.

## Dependencies

- This header depends on the generated AMD register database for DCN 3.1.6. The comments identify address blocks and base addresses, but the source database or generator is not present in this chunk.
- The matching field definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; this chunk only defines offsets/indexes, not bit masks or shifts.
- Consumers depend on AMD display register-access helpers and register-table macros elsewhere in the driver to combine `reg*`, `*_BASE_IDX`, and `ix*` constants with SoC base-address data.
- HPO, DSC, PWRSEQ, DCHVM, VGA, and Azalia implementation files outside this chunk provide the actual programming order, polling, locking, and error handling.
- Neighboring chunks of this same file are required for complete block definitions: UNIPHY5 begins before line 12828, and `AZF0INPUTENDPOINT1` continues after line 15513.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. This is generated hardware ABI data; changing an offset, index, base index, instance number, or suffix can silently misprogram hardware or break token-pasting consumers.
- Offset/base-index pairs must remain paired for `reg*` macros. The first line of the chunk is a dangling base-index macro for an offset defined before the chunk, so chunk-local pair validation must account for the previous chunk.
- Repeated instance blocks are intentionally regular but not interchangeable. DSC0/1/2 use different offsets and perfmon numbers; DP stream encoders 0-3, Sym32 encoders 0-3, APG/DME/VPG instances, and endpoint/stream indexes repeat a common shape with instance-specific prefixes.
- Gaps in numeric values are intentional in generated hardware maps. Examples include DSC debug/control gaps, HPO register spacing, VGA index gaps, Azalia pin-control gaps, and endpoint control ranges.
- `ix*` symbols look similar to `reg*` symbols but represent indirect indexes. Treating an `ix*` value as a direct MMIO offset would access the wrong hardware path.
- The `RESERVED*` UNIPHY macros still form part of the public generated interface. Removing or renaming them can break code that preserves register maps, debug dumps, or generated table alignment.
- This line range is not a standalone compilable header fragment; it lacks the include guard opening/closing and starts/ends inside logical address blocks.

## Unresolved Cross-Chunk References

- Lines before 12828 contain the start of `dce_dc_dcio_dcio_uniphy5_dispdec`, including its block comment, base address `0x10e0`, and `regDCIO_UNIPHY5_UNIPHY_MACRO_CNTL_RESERVED0` through the offset for `RESERVED32`.
- Lines after 15513 contain the rest of `azf0inputendpoint1_inputendpointind`, including hot-plug, unsolicited response force, configuration default, LPIB snapshot/LPIB/timer, input status, and infoframe indexes, followed by additional input endpoint blocks.
- Field-level meanings and valid bit encodings are unresolved without the matching `dcn_3_1_6_sh_mask.h` content and the hardware programming sequences in consumer source files.
- Absolute addresses are unresolved from this chunk alone because `*_BASE_IDX` must be combined with generated base-address tables/macros outside the chunk.
- The chunk does not show which ASIC resource tables instantiate these macros, so exact runtime users for each register family must be traced in DCN 3.1.6 display, HPO, DSC, audio, power sequencing, and diagnostics code.


### chunk_691fd44d22a8_0007 lines 15514-15686

# Chunk Research: chunk_691fd44d22a8_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 15514-15686

## Scope

This chunk is the final section of the generated DCN 3.1.6 register-offset header. It contains preprocessor constants for Azalia F0 codec input endpoint indirect registers, covering the tail of `AZF0INPUTENDPOINT1`, the complete repeated blocks for `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7`, and the closing `#endif` for the `_dcn_3_1_6_OFFSET_HEADER` include guard.

There is no executable C control flow in this chunk. Its public surface is a set of `#define` constants consumed by AMDGPU display/audio register access code and related generated register-description headers.

## APIs and Register Constants

The API exported here is macro-based: each `ixAZF0INPUTENDPOINT<N>_...` macro names an indirect register offset for endpoint `N`, with `N` in the visible range 1-7.

The chunk starts mid-block for endpoint 1 and exposes only the final pin-control offsets:

- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL` = `0x0054`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` = `0x0055`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` = `0x0056`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL` = `0x0064`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB` = `0x0065`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` = `0x0066`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` = `0x0067`
- `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` = `0x0068`

For endpoints 2-7, each `addressBlock: azf0inputendpoint<N>_inputendpointind` block has base address `0x0` and defines the same offset map:

- Converter parameter/control offsets:
  - `AUDIO_WIDGET_CAPABILITIES` = `0x0001`
  - `CONVERTER_FORMAT` = `0x0002`
  - `CHANNEL_STREAM_ID` = `0x0003`
  - `DIGITAL_CONVERTER` = `0x0004`
  - `STREAM_FORMATS` = `0x0005`
  - `SUPPORTED_SIZE_RATES` = `0x0006`
- Input pin parameter/control offsets:
  - `AUDIO_WIDGET_CAPABILITIES` = `0x0020`
  - `CAPABILITIES` = `0x0021`
  - `UNSOLICITED_RESPONSE` = `0x0022`
  - `RESPONSE_INPUT_PIN_SENSE` = `0x0023`
  - `WIDGET_CONTROL` = `0x0024`
  - `MULTICHANNEL_ENABLE` = `0x0036`
  - `MULTICHANNEL_ENABLE2` = `0x0037`
  - `RESPONSE_HBR` = `0x0038`
  - `CHANNEL_ALLOCATION` = `0x0053`
  - `HOT_PLUG_CONTROL` = `0x0054`
  - `UNSOLICITED_RESPONSE_FORCE` = `0x0055`
  - `RESPONSE_CONFIGURATION_DEFAULT` = `0x0056`
  - `LPIB_SNAPSHOT_CONTROL` = `0x0064`
  - `LPIB` = `0x0065`
  - `LPIB_TIMER_SNAPSHOT` = `0x0066`
  - `INPUT_STATUS_CONTROL` = `0x0067`
  - `INFOFRAME` = `0x0068`

These names follow the AMD generated-register convention where `ix` denotes an indirect-index register offset rather than a full MMIO address. The matching endpoint number is encoded in the macro name, while the offset values are identical across endpoint instances.

## Control Flow

This header chunk has no functions, branches, loops, or runtime sequencing. Its only compile-time control-flow element is the terminal `#endif`, which closes the include guard opened near the top of the file.

Runtime control flow is external: users of these constants select an endpoint block, use the corresponding `ixAZF0INPUTENDPOINT<N>...` macro as the indirect register index, and access the hardware through AMDGPU register read/write helpers defined outside this file.

## State and Data Model

The chunk does not declare storage or mutate software state. It contributes immutable compile-time integer constants to translation units that include `dcn_3_1_6_offset.h`.

Hardware state represented by these constants includes:

- Per-endpoint input converter capabilities and stream programming state.
- Per-endpoint input pin capabilities, hot-plug/unsolicited-response handling, widget control, multichannel/HBR support, channel allocation, LPIB snapshot/status registers, and infoframe-related state.
- Repeated Azalia F0 input endpoint instances 2-7, plus the final pin-control register indices for endpoint 1.

The `base address: 0x0` comments identify these as offsets within endpoint indirect-address spaces, not standalone absolute DCN register addresses. Full addressing depends on external index/data register mechanics and endpoint selection.

## Dependencies

This chunk depends on the surrounding generated header structure:

- The include guard `_dcn_3_1_6_OFFSET_HEADER`, opened earlier in the file and closed here.
- Earlier portions of this same file that define the Azalia controller, codec, output endpoint, and input endpoint 0/1 constants omitted from this line range.
- Companion generated headers in the same ASIC register family, especially mask/shift headers, that define bitfields for the register offsets named here.
- AMDGPU display/audio register access code that interprets `ix*` constants as indirect register indices and pairs them with the correct indexed-register access path.

The visible names are mirrored by similar endpoint blocks in other ASIC offset headers, indicating a generated hardware-description source rather than hand-authored driver behavior.

## Risks and Invariants

- The repeated endpoint maps must stay identical across endpoints 2-7. A single incorrect offset would misprogram only one audio input endpoint and could be hard to diagnose because the macro names differ only by endpoint number.
- Callers must not treat these `ix*` values as absolute MMIO addresses. They are small indirect offsets under endpoint-specific address blocks.
- The chunk begins in the middle of endpoint 1. Any analysis of the full endpoint 1 register surface must include the preceding chunk where converter and earlier pin-control offsets are defined.
- The closing `#endif` means this is the physical end of the header. Accidentally appending definitions after this guard would make them unprotected by the include guard.
- The line range contains constants only, so semantic validation depends on external generated-register consistency checks or comparison against AMD hardware register specifications.

## Unresolved Cross-Chunk References

- The beginning of `AZF0INPUTENDPOINT1` is outside this chunk. Its converter offsets and earlier input pin offsets must be recovered from the preceding line range to describe endpoint 1 completely.
- `AZF0INPUTENDPOINT0` and earlier Azalia input/output/controller address blocks are defined before this chunk and are needed to understand how the eight input endpoint blocks fit into the whole DCN 3.1.6 Azalia register map.
- Bitfield definitions for the named registers are not present in this offset header chunk; they should be in companion mask/shift generated headers for DCN 3.1.6.
- The actual indexed register read/write mechanism is implemented outside this generated header in AMDGPU/DC display code. This chunk only supplies numeric indices.

