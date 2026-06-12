# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6a1275b894a8_0001: lines 1-2629
- chunk_ca958c40a16a_0002: lines 2630-5161
- chunk_e3ace2c320d5_0003: lines 5162-7655
- chunk_66fff8efb31c_0004: lines 7656-10197
- chunk_c34ddf9918f1_0005: lines 10198-12830
- chunk_90465126c889_0006: lines 12831-14737

## Synthesized Findings

### chunk_6a1275b894a8_0001 lines 1-2629

# Chunk Research: chunk_6a1275b894a8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 1-2629

## Scope

This chunk is the beginning of the generated DCN 3.2.0 register-offset header for AMD display hardware. It contains the AMD/MIT license, the opening include guard `_dcn_3_2_0_OFFSET_HEADER`, and a long sequence of preprocessor constants. There are no C functions, structs, enums, executable statements, or bitfield definitions in this range.

The visible data is organized by `// addressBlock:` comments. Each register normally has a pair of macros:

- `reg<NAME>`: register offset within an ASIC register segment.
- `reg<NAME>_BASE_IDX`: integer segment selector used by register access macros to add the correct DCN base segment.

Within lines 1-2629 there are 60 visible address blocks, 1183 register-offset macros, and 1182 complete `_BASE_IDX` companion macros. The missing companion is intentional for this chunk boundary: line 2629 defines `regCURSOR0_1_DMDATA_CNTL`, while `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` is on line 2630 outside the requested range.

## APIs And Data Contract

The public API surface is macro-only. DCN 3.2 display code includes this header and expands register lists into numeric MMIO addresses by combining `reg...` with either a runtime or compile-time segment base. Common consumer patterns include:

```c
BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name
BASE(reg ## block ## id ## _ ## reg_name ## _BASE_IDX) + reg ## block ## id ## _ ## reg_name
```

The macro names are the ABI between generated ASIC headers and hand-written display code. For example, clock, IRQ, GPIO, resource, DMUB, and GMC code include `dcn/dcn_3_2_0_offset.h` and expect names such as `regDENTIST_DISPCLK_CNTL`, `regDISP_INTERRUPT_STATUS`, `regDMCUB_REGION0_OFFSET`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regHUBP0_DCSURF_SURFACE_CONFIG`, `regHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `regCURSOR0_1_CURSOR_CONTROL` to exist.

The chunk covers these register families:

- DCCG/display clocks: DISPCLK, DP/HDMI stream clocks, PHYPLL resync controls, DTO phase/modulo registers, GTC, SYMCLK, DPPCLK, audio DTO, VSYNC latch/counter, and DCCG gate/reset controls.
- DMU and DMCUB infrastructure: RBBMIF status/timeout, display interrupt status and destination routing, power-gating domains, SMU interrupt controls, DMCUB region/window/scratch registers.
- Writeback and color/writeback processing: DWB top control, frame-capture controls, CRC, output control, gamut remap, OGAM LUT and region tables.
- VGA and MCIF/MMHUBBUB paths: legacy VGA registers, MCIF writeback buffers/arbitration, MMHUBBUB latency/warmup controls.
- HDA/Azalia audio: controller/root registers, stream 0-15 index/data registers, codec endpoint and input endpoint index/data registers.
- DCHUBBUB: arbitration watermarks A-D, MALL, timeout/status/debug, SDPIF configuration/security, return-path CRC/compbuf, VM context/request/fault registers.
- HUBP/HUBPREQ/HUBPRET/cursor instances 0 and 1: surface configuration, addresses, viewports, VM/TLB controls, flip/vblank/nominal delivery parameters, TTU/QoS, memory power controls, read-line status, cursor surface/DMDATA registers.

## Control Flow

There is no runtime control flow inside the chunk. The only local preprocessor control is the include guard opened near the top of the file. Runtime behavior appears when other DCN 3.2 source files include this header and use its constants in register-list construction or direct MMIO helpers.

Typical consumer flow is:

1. Include `dcn_3_2_0_offset.h` with the matching `dcn_3_2_0_sh_mask.h`.
2. Define local helper macros such as `BASE`, `SR`, `SRI`, `REG`, or `REGI`.
3. Expand block/register lists into hardware register tables or accessors.
4. Use those computed addresses through display-manager register read/write helpers.

The `_BASE_IDX` values are part of that flow. Some consumers use runtime `ctx->dcn_reg_offsets[seg]`; others use generated compile-time constants such as `DCN_BASE__INST0_SEG<seg>`. A wrong base index changes the final MMIO address even if the visible offset value is correct.

## State And Semantics

This file contributes immutable compile-time state. It does not allocate runtime storage. The state is semantic hardware metadata: names, offsets, and base-segment selectors for a specific DCN 3.2.0 ASIC register map.

Several address blocks share local offsets but differ by base index or hardware decode path. The DCCG block, for instance, uses both base index `1` and `2` in the same logical address-block area; VGA also has aliases where multiple macro names map to the same offset. These aliases are meaningful because the consumers name registers by hardware function, not by unique numeric address alone.

The per-instance HUBP/HUBPREQ/HUBPRET/cursor blocks show the generated naming convention for display pipes. Instance 0 appears with base address `0x0`; instance 1 appears with base address `0x370`; the register names encode the instance number (`HUBP0`, `HUBPREQ1`, `CURSOR0_1`, etc.) and the offset values are already instance-adjusted in this header.

## Dependencies

Visible and inferred dependencies include:

- Matching bitfield/mask definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`.
- DCN 3.2 consumers such as `display/dc/resource/dcn32/dcn32_resource.c`, `display/dc/irq/dcn32/irq_service_dcn32.c`, `display/dc/gpio/dcn32/hw_factory_dcn32.c`, `display/dc/gpio/dcn32/hw_translate_dcn32.c`, `display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `display/dmub/src/dmub_dcn32.c`, and `amdgpu/gmc_v11_0.c`.
- Register-access helper macros in display code that concatenate macro tokens into `reg...` and `reg..._BASE_IDX` names.
- DCN base-segment definitions or runtime offset arrays used by `BASE(...)`.
- The generated register-map source that produced this header; it is not visible in this chunk.

## Risks And Edge Cases

- The chunk is generated macro data. Manual edits are high risk because compile-time token concatenation will fail loudly for missing names, but wrong numeric offsets or base indexes can compile and cause wrong MMIO accesses.
- The chunk ends in the middle of a register/base-index pair. A chunk-local parser should not assume every visible `reg...` macro has its companion inside this range.
- Offsets are not globally unique. Some aliases deliberately share the same numeric value, especially VGA-style indexed/data registers. De-duplicating by address would lose semantic names needed by consumers.
- Base indexes are as important as offsets. Changing `reg..._BASE_IDX` from `1` to `2`, or vice versa, can redirect an otherwise valid local offset into a different segment.
- Instance numbering is encoded into macro names and offsets. Copying an instance-0 definition into instance-1 code, or mixing `HUBP`, `HUBPREQ`, `HUBPRET`, and `CURSOR` prefixes, would produce register tables that address the wrong display pipe sub-block.
- This header must remain synchronized with `dcn_3_2_0_sh_mask.h`; offset-only changes without matching mask-field validation can lead to reads/writes using fields from a different register layout.

## Unresolved Cross-Chunk References

- The include guard closes later in the file, outside this chunk.
- `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` is on line 2630, just after the requested range, and is needed to complete the final visible macro pair.
- The remainder of `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` continues after line 2629 with DMDATA QoS/status/software data registers.
- Later chunks are needed for HUBP/HUBPREQ/HUBPRET/cursor instances beyond the partial instance-1 cursor block and for the rest of the DCN 3.2.0 register map.
- Full runtime meaning depends on the consuming DCN 3.2 register-list macros and hardware block implementations, which are outside this generated offset chunk.


### chunk_ca958c40a16a_0002 lines 2630-5161

# Chunk Research: chunk_ca958c40a16a_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`  
Lines: 2630-5161

## Scope

This chunk is a generated DCN 3.2.0 ASIC register-offset header slice. It contains preprocessor register address macros and matching `_BASE_IDX` macros only; there are no C functions, structs, enums, inline helpers, or executable control flow.

The slice defines 2,392 macros total:

- 1,196 `reg...` register-offset macros.
- 1,196 `reg..._BASE_IDX` selector macros.

Every register macro in this chunk is followed by a paired `_BASE_IDX` macro. The values are literal register offsets such as `0x079d`; `_BASE_IDX` values are either `2` for DCBUBP/HUBP-related blocks or `3` for DPP/MPC-related blocks.

## Address Blocks And Register Families

The chunk is organized by generated `// addressBlock:` and `// base address:` comments. The major covered hardware regions are:

- DCBUBP pipe 2 at base `0x6e0`: HUBP2, HUBPREQ2, HUBPRET2, and CURSOR0_2.
- DCBUBP pipe 3 at base `0xa50`: HUBP3, HUBPREQ3, HUBPRET3, and CURSOR0_3.
- DPP instances 0-3 at bases `0x0`, `0x5ac`, `0xb58`, and `0x1104`: CNVC config, CNVC cursor, DSCL scaler, CM color-management/gamma, and DPP top.
- MPC/MPCC blocks under base index `3`: MPCC0-3, global MPC config, MPCC OGAM0, and the first macro of MPCC OGAM1.

Block inventory visible in this range:

| Lines | Address block | Base | Register macros |
| --- | --- | ---: | ---: |
| 2630-2638 | trailing previous `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` content | previous chunk | 4 |
| 2641-2690 | `dcn_dc_dcbubp2_dispdec_hubp_dispdec` | `0x6e0` | 23 |
| 2691-2864 | `dcn_dc_dcbubp2_dispdec_hubpreq_dispdec` | `0x6e0` | 85 |
| 2865-2888 | `dcn_dc_dcbubp2_dispdec_hubpret_dispdec` | `0x6e0` | 10 |
| 2889-2926 | `dcn_dc_dcbubp2_dispdec_cursor0_dispdec` | `0x6e0` | 17 |
| 2927-2976 | `dcn_dc_dcbubp3_dispdec_hubp_dispdec` | `0xa50` | 23 |
| 2977-3150 | `dcn_dc_dcbubp3_dispdec_hubpreq_dispdec` | `0xa50` | 85 |
| 3151-3174 | `dcn_dc_dcbubp3_dispdec_hubpret_dispdec` | `0xa50` | 10 |
| 3175-3212 | `dcn_dc_dcbubp3_dispdec_cursor0_dispdec` | `0xa50` | 17 |
| 3213-3278 | `dcn_dc_dpp0_dispdec_cnvc_cfg_dispdec` | `0x0` | 31 |
| 3279-3290 | `dcn_dc_dpp0_dispdec_cnvc_cur_dispdec` | `0x0` | 4 |
| 3291-3362 | `dcn_dc_dpp0_dispdec_dscl_dispdec` | `0x0` | 34 |
| 3363-3586 | `dcn_dc_dpp0_dispdec_cm_dispdec` | `0x0` | 110 |
| 3587-3602 | `dcn_dc_dpp0_dispdec_dpp_top_dispdec` | `0x0` | 6 |
| 3603-3668 | `dcn_dc_dpp1_dispdec_cnvc_cfg_dispdec` | `0x5ac` | 31 |
| 3669-3680 | `dcn_dc_dpp1_dispdec_cnvc_cur_dispdec` | `0x5ac` | 4 |
| 3681-3752 | `dcn_dc_dpp1_dispdec_dscl_dispdec` | `0x5ac` | 34 |
| 3753-3976 | `dcn_dc_dpp1_dispdec_cm_dispdec` | `0x5ac` | 110 |
| 3977-3992 | `dcn_dc_dpp1_dispdec_dpp_top_dispdec` | `0x5ac` | 6 |
| 3993-4058 | `dcn_dc_dpp2_dispdec_cnvc_cfg_dispdec` | `0xb58` | 31 |
| 4059-4070 | `dcn_dc_dpp2_dispdec_cnvc_cur_dispdec` | `0xb58` | 4 |
| 4071-4142 | `dcn_dc_dpp2_dispdec_dscl_dispdec` | `0xb58` | 34 |
| 4143-4366 | `dcn_dc_dpp2_dispdec_cm_dispdec` | `0xb58` | 110 |
| 4367-4382 | `dcn_dc_dpp2_dispdec_dpp_top_dispdec` | `0xb58` | 6 |
| 4383-4448 | `dcn_dc_dpp3_dispdec_cnvc_cfg_dispdec` | `0x1104` | 31 |
| 4449-4460 | `dcn_dc_dpp3_dispdec_cnvc_cur_dispdec` | `0x1104` | 4 |
| 4461-4532 | `dcn_dc_dpp3_dispdec_dscl_dispdec` | `0x1104` | 34 |
| 4533-4756 | `dcn_dc_dpp3_dispdec_cm_dispdec` | `0x1104` | 110 |
| 4757-4772 | `dcn_dc_dpp3_dispdec_dpp_top_dispdec` | `0x1104` | 6 |
| 4773-4806 | `dcn_dc_mpc_mpcc0_dispdec` | `0x0` | 15 |
| 4807-4840 | `dcn_dc_mpc_mpcc1_dispdec` | `0x54` | 15 |
| 4841-4874 | `dcn_dc_mpc_mpcc2_dispdec` | `0xa8` | 15 |
| 4875-4908 | `dcn_dc_mpc_mpcc3_dispdec` | `0xfc` | 15 |
| 4909-4978 | `dcn_dc_mpc_mpc_cfg_dispdec` | `0x0` | 33 |
| 4979-5158 | `dcn_dc_mpc_mpcc_ogam0_dispdec` | `0x0` | 88 |
| 5159-5161 | `dcn_dc_mpc_mpcc_ogam1_dispdec` | `0x178` | 1 |

## APIs And Macro Surface

The "API" exported by this chunk is the macro namespace consumed by AMD DCN register-list builders and MMIO access wrappers elsewhere in the DRM driver. Each macro gives a register's offset within its MMIO base-index domain; the paired `_BASE_IDX` macro selects the relevant base table.

Representative macro patterns:

- HUBP pipe registers: `regHUBP2_DCSURF_SURFACE_CONFIG`, `regHUBP2_DCHUBP_CNTL`, `regHUBP3_HUBP_MALL_STATUS`.
- HUBPREQ request/path registers: `regHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regHUBPREQ2_DCN_VM_MX_L1_TLB_CNTL`, `regHUBPREQ3_PREFETCH_SETTINGS`.
- HUBPRET timing/read-line registers: `regHUBPRET2_HUBPRET_CONTROL`, `regHUBPRET3_HUBPRET_READ_LINE_STATUS`.
- Cursor and DM data registers for cursor instances 1-3: `regCURSOR0_1_DMDATA_QOS_CNTL`, `regCURSOR0_2_CURSOR_CONTROL`, `regCURSOR0_3_DMDATA_SW_DATA`.
- DPP color/conversion/scaler registers: `regCNVC_CFGn_*`, `regCNVC_CURn_*`, `regDSCLn_*`, `regCMn_*`, and `regDPP_TOPn_*` for instances `0..3`.
- MPC composition registers: `regMPCCn_MPCC_*`, global `regMPC_*`, update-lock aliases such as `regADR_CFG_CUR_VUPDATE_LOCK_SET0`, and OGAM/gamut-remap registers such as `regMPCC_OGAM0_MPCC_OGAM_CONTROL`.

No macros in this chunk compute values or compose addresses directly. Composition is expected to happen in downstream code that combines `reg...` offsets with `_BASE_IDX` base selectors and bitfield masks from sibling headers.

## Control Flow

There is no runtime control flow. The only effective control is C preprocessor substitution:

1. A downstream source includes this header, directly or indirectly.
2. Register-list macros or table initializers reference `reg...` and `reg..._BASE_IDX` names.
3. The compiler replaces each name with the literal offset/base-index integer.
4. Runtime driver code performs MMIO access through separate register access helpers.

Ordering in this file still matters for humans and generated-registry consistency: address blocks appear in hardware-instance order, and repeated instance blocks use stable naming and offset strides.

## State Represented

This chunk does not own mutable software state. It describes hardware state locations:

- HUBP/HUBPREQ surface state: surface config, tiling, viewport dimensions, primary/secondary addresses, meta-surface addresses, surface control, flip control, in-use/earliest-in-use addresses, VM aperture/TLB controls, destination dimensions, prefetch, vblank/flip/nominal watermarks, per-state/control/status, and cursor settings.
- HUBPRET state: prefetch/read-line control, memory power control/status, interrupt, line value, and line status.
- Cursor state: cursor control, surface address, size, position, hot spot, stereo control, destination offset, memory power state, and DM data command/status/SW access.
- DPP state: CNVC pixel format, fixed-point bias/scale, color key, pre-CSC matrices, pre-degamma/realpha; cursor color/scale; DSCL filter coefficients, mode, taps, scale ratios, initial phases, overscan, output timing, line-buffer state, memory power; CM post-CSC, gamut-remap, bias, gamma correction RAM A/B segments, HDR multiplier, memory power, dealpha, and debug access; DPP top control/reset/CRC/host-read.
- MPC state: MPCC top/bottom selection, OPP ID, control/state-machine/update-lock, gain/background/memory-power/status; global MPC clock/reset/CRC/bypass/host-read/pending-status/update-lock/DWB mux; MPCC OGAM LUT/RAM/gamut-remap state.

## Dependencies

Direct compile-time dependencies:

- Header guard `_dcn_3_2_0_OFFSET_HEADER`, opened earlier in the file.
- C preprocessor availability; all content is `#define` plus comments.
- Consumers must use the exact generated macro names.

Likely sibling dependencies outside this chunk:

- Bit mask/shift headers for the same DCN 3.2.0 registers, typically used with these offset macros to access fields.
- DCN register-list construction macros that expect a paired `regFOO` and `regFOO_BASE_IDX` naming convention.
- Display driver register access helpers that interpret `_BASE_IDX` values `2` and `3`.
- Earlier and later chunks of this same header for complete instance coverage.

The same macro families appear in other ASIC-version offset headers, so version-specific consumers must include the matching DCN 3.2.0 header and not mix offsets from another generation.

## Risks And Invariants

- The file is generated-style data. Manual edits carry high risk because a wrong literal offset or `_BASE_IDX` silently redirects MMIO reads/writes to the wrong hardware register.
- The chunk starts mid-address-block at line 2630 with the tail of `CURSOR0_1` DM data macros from the preceding block. Any merged report must recover the missing `CURSOR0_1` block header and earlier cursor macros from the previous chunk.
- The chunk ends at line 5161 immediately after `regMPCC_OGAM1_MPCC_OGAM_CONTROL`; the rest of OGAM1 is in the next chunk. Treating this chunk alone as full OGAM1 coverage would be incorrect.
- Repeated instance blocks must stay structurally aligned. HUBP2 and HUBP3 blocks have the same 23-register shape; HUBPREQ2 and HUBPREQ3 have the same 85-register shape; DPP0-3 repeat CNVC/CUR/DSCL/CM/TOP shapes. If any generated offset or count differs, downstream instance indexing may break.
- `_BASE_IDX` values are part of the ABI between generated headers and access helpers. The DCBUBP/HUBP families in this slice use base index `2`, while DPP/MPC families use base index `3`; confusing these domains would produce valid-looking macros with invalid address resolution.
- Several hardware function groups expose indirect RAM/LUT access registers (`*_LUT_INDEX`, `*_LUT_DATA`, `*_REGION_*`, `*_COEF_RAM_*`). Consumers may depend on exact ordering for table programming sequences, although this header itself does not encode those sequences.
- Register names such as `ADR_CFG_CUR_VUPDATE_LOCK_SETn`, `CFG_VUPDATE_LOCK_SETn`, and `CUR_VUPDATE_LOCK_SETn` are global MPC update-lock selectors rather than MPCC-instance names; they should not be grouped mechanically under one `regMPC_` prefix only.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` and the missing header/base comments for the `CURSOR0_1_DMDATA_*` tail visible at lines 2630-2638.
- Earlier chunks: likely define DCCG, OPP, DIO, DWB, DCBUBP0/1 HUBP/HUBPREQ/HUBPRET, and DPP/MPC families that precede line 2630. Those are needed to confirm full DCN 3.2.0 instance coverage.
- Next chunk: continues `dcn_dc_mpc_mpcc_ogam1_dispdec` after line 5161 and likely provides OGAM1 RAM/LUT/gamut-remap peers corresponding to the complete OGAM0 block in this slice.
- Sibling mask/shift headers are required to understand field-level semantics for each register; this offset chunk only names register locations.
- Downstream users are not identified in this chunk. They are expected to be DCN 3.2.0 register-table and access code that references these macros by exact name.


### chunk_e3ace2c320d5_0003 lines 5162-7655

# Chunk Research: chunk_e3ace2c320d5_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 5162-7655

## Scope

This chunk is a contiguous slice of a generated AMD DCN 3.2.0 register-offset header. It contains only preprocessor `#define` constants and `// addressBlock` comments; it does not introduce C functions, structs, enums, executable statements, or conditional compilation.

The requested range starts inside the `dcn_dc_mpc_mpcc_ogam1_dispdec` address block, after the `regMPCC_OGAM1_MPCC_OGAM_CONTROL` address macro that appears just before this chunk. It then covers complete `MPCC_OGAM2`, `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, `MPC_OCSC`, `ABM0` through `ABM3`, and early `OPP` pipe blocks for instances 0, 1, and the start of instance 2. The range ends inside `dcn_dc_opp_fmt2_dispdec` after `regFMT2_FMT_CLAMP_COMPONENT_B`, before the corresponding `_BASE_IDX` and remaining FMT2/OPP2 macros in the next chunk.

## APIs And Data Contract

The public surface is a set of macro names consumed by AMDGPU display code and generated register-list headers. Each logical register offset normally appears as a pair:

```c
#define regBLOCK_REGISTER_NAME             0x....
#define regBLOCK_REGISTER_NAME_BASE_IDX    N
```

The first macro is the register's encoded offset. The `_BASE_IDX` macro selects the register base table index used by AMD's register access helpers. This chunk uses two visible base-index domains:

- `BASE_IDX 3` for MPC-side blocks such as MPCC OGAM, MPCC MCM, MPC OCSC, and ABM aliases in this range.
- `BASE_IDX 2` for OPP-side blocks such as DPG, FMT, OPPBUF, OPP_PIPE, and OPP_PIPE_CRC.

Major macro groups visible in this chunk:

- `regMPCC_OGAM1_*`, beginning mid-instance at `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, then OGAM LUT, RAMA/RAMB piecewise curve registers, and gamut-remap coefficient registers through `regMPCC_OGAM1_MPC_GAMUT_REMAP_C33_C34_B`.
- Complete `regMPCC_OGAM2_*` and `regMPCC_OGAM3_*` groups, each containing OGAM control/LUT registers, RAMA/RAMB start/end/offset/region registers, gamut-remap mode/format, and matrix coefficient pairs.
- Complete `regMPCC_MCM0_*` through `regMPCC_MCM3_*` groups. Each MCM instance includes shaper controls and LUT windows, shaper RAMA/RAMB regions, 3D LUT control/data windows, 1D LUT controls and RAMA/RAMB regions, and `MPCC_MCM_MEM_PWR_CTRL`.
- `regMPC_OCSC_*` output color-space conversion registers for OCSC instances 0 through 5, with control, C11-C12/C33-C34 coefficient pairs, and readback-register/data macros.
- `regABM0_*` through `regABM3_*` ambient/backlight modulation blocks, each with ABM control, backlight/current/gain/target registers, pipe/channel selection, histogram controls, 25 histogram result registers, and `BL_MASTER_LOCK`.
- OPP pipeline instance 0 and 1 blocks: `DPG`, `FMT`, `OPPBUF`, `OPP_PIPE`, and `OPP_PIPE_CRC`.
- Start of OPP pipeline instance 2: complete `DPG2` and first three `FMT2` clamp-component address macros.

The macros are compile-time register-map constants. Their contract is positional and naming-based: generated register tables and hand-written `REG()`/`SRI()`-style macros expect exact symbol spellings, matching offsets, and matching base indexes.

## Control Flow

There is no executable control flow in this line range. The compile-time flow is simple macro substitution: consumers include this header, expand a register macro name to an integer offset and a `_BASE_IDX` macro to a base-index selector, then pass those values into AMDGPU register access helpers.

Runtime control flow is therefore indirect and outside this chunk. Likely consumers configure display hardware features represented by the macro names:

- MPCC OGAM and MCM color-management paths for output gamma, shaper LUTs, 3D LUTs, 1D LUTs, gamut remapping, and memory power control.
- MPC OCSC matrix programming and coefficient readback.
- ABM histogram/backlight control paths for panel power and adaptive backlight behavior.
- OPP display-pipe formatter, test-pattern generator, output-buffer, pipe-control, and CRC paths.

Because this header only supplies numeric constants, sequencing constraints such as LUT index/data programming order, lock/update ordering, histogram read timing, and CRC capture order must be enforced by callers and by companion mask/shift headers, not here.

## State And Semantics

The chunk defines immutable build-time state: symbolic names for MMIO register offsets and register-base selectors. The numeric values appear generated and monotonically organized within each hardware instance, but they are not algorithmically computed in this header.

Important state represented by the macros includes:

- Dual-buffer RAM state for OGAM and 1D LUT programming, visible through repeated `RAMA_*` and `RAMB_*` region/control/offset macro families.
- LUT index/data programming windows, visible in `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, `*_3DLUT_INDEX`, `*_3DLUT_DATA`, and `*_3DLUT_READ_WRITE_CONTROL`.
- Color-matrix state, visible in gamut-remap and OCSC coefficient pair registers such as `C11_C12`, `C13_C14`, through `C33_C34`.
- Power-management state for MCM memory through `MPCC_MCM_MEM_PWR_CTRL`.
- ABM state for backlight level, current/target backlight, gain, histogram measurement, and lock coordination.
- OPP pipe state for DPG test output, FMT clamp/bit-depth/dither/420/422 settings, OPPBUF parameters, pipe control, and CRC result capture.

The `_BASE_IDX` values are part of the state contract. A correct register offset with the wrong base index would target the wrong register aperture in the generated AMD access model.

## Dependencies

Visible dependencies are mostly structural:

- Register bitfield names, masks, and shifts are not present here. Code using these offsets normally depends on companion headers in the same generated register family, such as DCN 3.2.0 mask/shift definitions.
- Consumers depend on AMDGPU/DC display register access macros that combine `reg...` offsets with `reg..._BASE_IDX` selectors.
- The source is part of the Linux AMDGPU DRM display stack under `drivers/gpu/drm/amd`; practical users are DCN 3.2 display-color, MPC, OPP, ABM, and diagnostic/CRC programming paths.
- The register map depends on the hardware specification or generator that emitted `dcn_3_2_0_offset.h`. That generator and spec are not visible in this chunk.

There are no local includes, type dependencies, or function dependencies inside the requested range.

## Risks

- The chunk starts and ends in the middle of logical register blocks. Line 5162 is only the `_BASE_IDX` for `regMPCC_OGAM1_MPCC_OGAM_CONTROL`, whose address macro is just before the range; line 7655 is `regFMT2_FMT_CLAMP_COMPONENT_B`, whose `_BASE_IDX` and remaining FMT2 macros are outside the range. A merged report must account for these split pairs.
- Macro pairs must remain synchronized. Dropping, duplicating, or renaming a `_BASE_IDX` macro can break generated register-list initializers even if the address macro remains correct.
- Base-index mismatches are high-impact and hard to detect by syntax checks. This chunk mixes `BASE_IDX 3` MPC-side definitions with `BASE_IDX 2` OPP-side definitions.
- The repeated generated patterns are vulnerable to copy/paste or generator drift across instances. `MPCC_OGAM2` and `MPCC_OGAM3`, `MPCC_MCM0` through `MPCC_MCM3`, `ABM0` through `ABM3`, and OPP pipe instances intentionally repeat with shifted base addresses; any single out-of-pattern offset can map a driver write to the wrong hardware register.
- Data-window registers such as LUT index/data and CRC result registers require caller-side ordering. This header cannot prevent stale reads, partial LUT updates, or wrong bank selection.
- No compile-time validation in this chunk verifies that offsets match hardware, that all instance blocks have the same register count, or that comments' base addresses match the generated numeric offsets.

## Unresolved Cross-Chunk References

- The beginning of `dcn_dc_mpc_mpcc_ogam1_dispdec` is in the previous chunk. Specifically, `regMPCC_OGAM1_MPCC_OGAM_CONTROL` precedes line 5162 while its `_BASE_IDX` is inside this chunk.
- The earlier `MPCC_OGAM0` block is outside this chunk and is needed to compare all OGAM instances 0 through 3.
- The `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX` macro and the rest of `dcn_dc_opp_fmt2_dispdec`, plus later OPPBUF2/OPP_PIPE2/CRC2 and higher OPP instances if present, are in the following chunk.
- Bitfield mask/shift semantics for all registers named here must be researched in companion generated headers, not in this offset-only chunk.
- Actual runtime programming order and feature ownership must be resolved from AMD DC source files that consume these macros.


### chunk_66fff8efb31c_0004 lines 7656-10197

# Chunk Research: chunk_66fff8efb31c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 7656-10197

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 register-offset header. It contains C preprocessor constants for display-core MMIO register offsets and their paired `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, or executable statements. It starts inside the `dcn_dc_opp_fmt2_dispdec` block with the tail of `regFMT2_*` definitions, covers complete OPP/OPTC/DIO block groups for several instances, and ends inside the `dcn_dc_dio_dig4_dispdec` block at `regDIG4_HDMI_ACR_48_0`.

Visible address-block coverage includes:

- Tail of OPP formatter instance 2: `regFMT2_FMT_DYNAMIC_EXP_CNTL` through `regFMT2_FMT_422_CONTROL`.
- OPPBUF, OPP pipe, pipe CRC, display pattern generator, formatter, DSC remap, and top-level OPP controls for OPP instances 2 and 3 where applicable.
- ODM input blocks `regODM0_*` through `regODM3_*`, four OTG timing-generator blocks `regOTG0_*` through `regOTG3_*`, and OPTC miscellaneous clock/GSL/ODM memory-power controls.
- HPD hotplug blocks `regHPD0_*` through `regHPD4_*`.
- DisplayPort link blocks `regDP0_*` through `regDP4_*`.
- Digital encoder blocks `regDIG0_*` through `regDIG3_*`, plus the beginning of `regDIG4_*`.

## APIs And Data Defined

- The API surface is 2,394 `#define` lines: 1,197 register-offset macros and 1,197 matching `*_BASE_IDX` macros.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regODM0_OPTC_DATA_SOURCE_SELECT 0x1acb`, `regOTG0_OTG_H_TOTAL 0x1b2a`, `regHPD0_DC_HPD_INT_STATUS 0x1ed4`, `regDP0_DP_LINK_CNTL 0x2108`, and `regDIG0_DIG_FE_CNTL 0x208b`.
- Every visible `*_BASE_IDX` value in this chunk is `2`, so consumers route these offsets through display register segment index 2.
- Complete repeated families in this range have regular instance strides:
  - ODM input instances 0-3 use base comments `0x0`, `0x40`, `0x80`, and `0xc0`, with eight visible registers each.
  - OTG instances 0-3 use base comments `0x0`, `0x200`, `0x400`, and `0x600`, with 104 visible registers each.
  - HPD instances 0-4 use base comments `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`, with five visible registers each.
  - DP and DIG link-encoder instances 0-4 share base comments `0x0`, `0x400`, `0x800`, `0xc00`, and `0x1000`; DP0-4 each have 83 visible registers, DIG0-3 each have 53 visible registers, and DIG4 is partial in this chunk.
- OTG macros cover horizontal/vertical timing, DRR, trigger/manual flow control, update locks, master enable, interrupt positions, CRC windows/results, static screen, 3D structure, GSL/global sync, DTO constants, DSC start position, pipe update status, and spare registers.
- DP macros cover link control, pixel format, MSA colorimetry/timing/VBID, stream enable, DPHY training/scrambling/CRC/fast training, secondary-data packets, audio M/N, MST/MSE scheduling, HBR2 patterns, MSO, DSC, ALPM, GSP packets, and AUX-less ALPM controls.
- DIG macros cover frontend control, output CRC, test patterns, FIFO, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GC/DB controls, TMDS controls, AFMT, backend enable, version, and forced disable. The visible DIG4 portion stops before the later HDMI ACR status, AFMT, backend, and TMDS registers.
- OPTC miscellaneous macros define `regGSL_SOURCE_SELECT`, `regOPTC_CLOCK_CONTROL`, `regODM_MEM_PWR_CTRL`, `regODM_MEM_PWR_CTRL3`, `regODM_MEM_PWR_STATUS`, and `regOPTC_MISC_SPARE_REGISTER`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are consumed by C code that builds register address tables at compile time or during DCN 3.2 resource initialization.

The typical consuming flow is:

1. A DCN 3.2 implementation file includes `dcn_3_2_0_offset.h` and the matching `dcn_3_2_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, or `REG(...)` combine `ctx->dcn_reg_offsets[reg*_BASE_IDX]` or `DCE_BASE.instance[0].segment[...]` with the generated offset value.
4. The resolved address is stored in a register table or passed to generic MMIO read/write/update helpers.

This chunk therefore changes behavior only indirectly. A wrong offset or base index would send later HPD, OTG, DP, DIG, ODM, OPP, or OPTC register access to the wrong hardware address, changing display timing, link training, stream formatting, packet generation, CRC capture, hotplug handling, or memory-power control.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses.
- State affected by consumers includes OPP formatter/output-buffer/CRC state, ODM input selection and memory configuration, OTG timing and update-lock state, hotplug interrupt/filter state, DisplayPort stream/link-training state, HDMI/TMDS packet and audio clock-regeneration state, DSC/MSO/ALPM controls, and OPTC/ODM memory-power status.
- The repeated instance prefixes are semantically significant. For example, `regDP2_DP_LINK_CNTL` and `regDP3_DP_LINK_CNTL` name the same logical register in different link instances, not interchangeable aliases.
- The paired `*_BASE_IDX` macros are part of the address contract. In this chunk all visible pairs use base index `2`, but consumers still rely on the pair existing with the exact pasted name.

## Dependencies

- DCN 3.2 display code includes this header from files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`; this chunk supplies only offsets and base indexes, not shifts or masks.
- Absolute addresses depend on generated base-address data and local macros such as `BASE(seg)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, and `REG(reg_name)`.
- Register programming depends on the broader AMD display MMIO helper layer, including generic register read/write/update functions and block-specific register-table initializers.
- Neighbor offset headers for other DCN revisions, such as `dcn_3_1_0_offset.h`, `dcn_3_2_1_offset.h`, or `dcn_3_6_0_offset.h`, may contain similar names but are separate ASIC contracts and cannot be substituted blindly.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Editing one numeric offset or one base index can silently retarget MMIO.
- Offset and base-index macros must remain paired. Token-pasting consumers compile against both names, so removing or renaming only one side breaks builds or address construction.
- Instance numbering and repeated block shape must stay aligned. DP/DIG instance strides and OTG/ODM/HPD instance groups are easy to corrupt with copy/paste edits because most names differ only by one digit.
- Duplicate-looking logical names across instances are intentional. A duplicate-value or duplicate-suffix checker must account for instance prefixes and address-block base comments.
- Gaps in numeric offsets are also intentional in generated hardware maps. Missing values do not by themselves imply missing macros.
- The line range is not a standalone C header fragment. It starts after earlier `regFMT2_FMT_CLAMP_COMPONENT_*` definitions and ends before the rest of the `regDIG4_*` block.
- Manual regeneration or formatting must preserve the `reg` prefix, instance digit placement, and `_BASE_IDX` suffix because DCN code constructs these identifiers through macro token pasting.

## Unresolved Cross-Chunk References

- Lines before 7656 contain the include guard, earlier DCN 3.2 register blocks, and the beginning of `dcn_dc_opp_fmt2_dispdec`, including at least the preceding `regFMT2_FMT_CLAMP_COMPONENT_B` pair.
- Lines after 10197 contain the remainder of `dcn_dc_dio_dig4_dispdec`, later DIO/AUX/UNIPHY/RDPCS-related blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require the matching `dcn_3_2_0_sh_mask.h` definitions outside this chunk.
- The code that decides when to program each register is outside the chunk in DCN resource, timing-generator, link-encoder, GPIO/HPD, IRQ, clock-manager, and DMUB implementation files.
- The generator or source database for this ASIC register map is not visible here, so the authoritative reason for offset gaps, instance strides, and block ordering remains external.


### chunk_c34ddf9918f1_0005 lines 10198-12830

# Chunk Research: chunk_c34ddf9918f1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 10198-12830

## Scope

This chunk is a generated AMD DCN 3.2.0 register-offset header slice. It contains preprocessor `#define` constants for display controller register addresses and their `_BASE_IDX` selectors. There are no C functions, structs, variables, or executable statements in the requested range.

The range starts inside the `dcn_dc_dio_dig4_dispdec` address block, at the `_BASE_IDX` companion for `regDIG4_HDMI_ACR_48_0`, and continues through DIO, DCIO, PWRSEQ, DSC, and HPO display blocks. It ends at the first `_BASE_IDX` companion in the `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, so both range boundaries are partial address-block cuts.

Within the requested lines there are 2,369 `#define` lines: 1,184 register-address macros and 1,185 `_BASE_IDX` macros. Most `_BASE_IDX` values are `2`; the HPO top, HPO stream-mapper, HPO HDMI, and HPO DP stream-encoder families use base index `3`.

## APIs And Data Defined

- `regDIG4_*` tail macros for HDMI ACR/status, AFMT linkage, DIG back-end control, TMDS control/status/pattern generation, DIG version, and forced DIG disable.
- `regAFMT0_*` through `regAFMT4_*` audio-formatter blocks for VBI/audio packet controls, HDMI/IEC 60958 channel-status registers, ramp controls, audio CRC, status, infoframe control, audio source control, and AFMT memory power.
- `regDME4_*` through `regDME8_*` and the first `regDME9_*` block for DME control and memory-control offsets.
- `regVPG4_*` through `regVPG8_*` plus the first `regVPG9_VPG_GENERIC_PACKET_ACCESS_CTRL` pair for generic packet access, generic packet data, GSP frame/immediate update, generic status, memory power, ISRC packet data, and MPEG info registers.
- `regDP_AUX0_*` through `regDP_AUX4_*` AUX-channel blocks for AUX control, software control/status/data, line-status data, DPHY TX/RX control/status, GTC sync controls/status, and PHY wake control.
- `regDC_I2C_*` DOUT I2C controller macros for arbitration, interrupts, software status, DDC hardware status, DDC speed/setup, transactions, data, EDID detect, and read-request interrupt.
- `regDIO_*` DIO miscellaneous scratch, ALPM wake interrupt, memory power, clock/power controls, DIG reset, HDMI RX status timing, and link-control macros.
- `regDCIO_*`, `regDC_GPIO_*`, `regUNIPHY*`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` macros for DCIO clocks/generic registers, channel crossbars, pin straps, GPIO/DDC/HPD/Genlock pads, AUX/I2C pad controls, and UNIPHY macro reserved registers for PHY instances 0-4.
- `regDC_GPIO_PWRSEQ_*`, `regPANEL_PWRSEQ_*`, `regBL_PWM_*`, and `regPWRSEQ_SPARE` panel power-sequencing and backlight PWM offsets.
- `regDSCC0_*` through `regDSCC3_*`, `regDSCCIF0_*` through `regDSCCIF3_*`, and `regDSC_TOP0_*` through `regDSC_TOP3_*` display stream compression blocks for DSC configuration, PPS programming, status/interrupt, memory power, error counters, rate-buffer fullness, debug registers, DSCCIF config, and top-level DSC control/debug.
- `regHPO_TOP_*`, `regDP_STREAM_MAPPER_*`, `regAFMT5_*`, `regDP_STREAM_ENC0_*` through `regDP_STREAM_ENC3_*`, `regAPG0_*` through `regAPG3_*`, and `regDP_SYM32_ENC0_*` through `regDP_SYM32_ENC2_*` HPO display macros for clocks, stream mapping, HDMI/HPO audio formatter, DP stream encoder control, APG audio packet generation, DME/VPG packet blocks, and 32-symbol DP encoder video/MSA/SDP/audio/CRC/memory-power controls.

These macros are the public register-address API exposed by this header to DCN32 display code. Consumers combine them with sibling mask/shift definitions from `dcn_3_2_0_sh_mask.h` and register-access helpers/macros in the AMD display stack.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time control flow is limited to the file-level include guard that begins before this range.

At compile time, downstream code includes this header and expands these names into integer register identifiers. Typical control flow around these constants lives in driver modules that configure display links, AUX/I2C transactions, GPIO/HPD pads, DSC engines, HDMI/DP packet encoders, HPO stream encoders, and power sequencing. This chunk only supplies the numeric address and base-index inputs to those register reads, writes, polling loops, and table initializers.

## State And Data Effects

The chunk itself has no state and performs no reads or writes. Its values affect hardware state indirectly when included by DCN32 code:

- A `reg...` macro selects a memory-mapped/display-register offset.
- Its matching `reg..._BASE_IDX` macro selects the register aperture/base table used by access helpers.
- Register writes by consumers can configure audio packet generation, HDMI/TMDS behavior, DP AUX and I2C transactions, GPIO and HPD pads, UNIPHY state, DSC PPS/configuration, backlight and panel sequencing, HPO stream mapping, DP MSA/SDP metadata, CRC, and memory-power controls.
- Register reads by consumers can observe status, CRC results, FIFO/status bits, AUX/I2C status, GPIO pin state, DSC errors, and memory-power states.

Correctness depends on every register macro remaining paired with its exact `_BASE_IDX` macro and on preserving the base-index distinction between ordinary DCN/DIO/DCIO/DSC address space (`2`) and HPO address space (`3`).

## Dependencies

- This header is guarded by `_dcn_3_2_0_OFFSET_HEADER`, declared before the requested range.
- It is included with `dcn/dcn_3_2_0_sh_mask.h` by DCN32 modules such as `dmub_dcn32.c`, `gmc_v11_0.c`, `irq_service_dcn32.c`, `hw_translate_dcn32.c`, `hw_factory_dcn32.c`, `dcn32_resource.c`, and `dcn32_clk_mgr.c`.
- Field-level access depends on sibling mask/shift macros, usually used through local helper macros such as `REG_FIELD`, `REG_SET`, `REG_UPDATE`, `SE_SF`, `DSC_SF`, or related AMD display register abstractions outside this chunk.
- The generated naming convention links repeated instances by suffix: AFMT0-4 map to legacy DIG audio formatter instances, AFMT5 appears under the HPO HDMI stream encoder, AUX0-4 map to five AUX instances, UNIPHY0-4 map to PHY instances, DSCC/DSCCIF/DSC_TOP0-3 map to four DSC instances, and HPO DP stream encoder/APG/VPG/SYM32 instances are numbered 0-3 in this region.
- Bit meanings, reset behavior, timing requirements, and side effects are not described here; they come from hardware documentation and the mask/shift headers.

## Risks And Invariants

- The requested range is not a syntactically or semantically complete subsystem: it starts after `regDIG4_HDMI_ACR_48_0` and ends before the rest of the `VPG9` and `DP_SYM32_ENC3` HPO encoder definitions.
- Macro pairs are the primary invariant. A register offset and its `_BASE_IDX` must stay adjacent and consistent; mismatches could silently target the wrong MMIO aperture.
- The repeated instance families use fixed numeric strides and consistent suffixes. Reordering or deleting one instance can break table-style initialization in consumers that expect `REG_LIST` or `*_REG_LIST` patterns to line up across instances.
- HPO macros in this chunk use base index `3` while most prior DIO/DCIO/DSC macros use base index `2`. Flattening or normalizing all base indexes would be a hardware access bug.
- Some visible blocks contain reserved or spare registers (`UNIPHY_MACRO_CNTL_RESERVED*`, `*_SPARE`). These names do not imply safe general-purpose use; consumers may depend on ASIC-specific behavior.
- DSC blocks expose many PPS and rate-control registers. Bad offsets here would manifest as DSC programming failures, visual corruption, link-training/display-mode failures, or broken error reporting rather than compiler-visible errors.
- AUX/I2C/GPIO/HPD definitions affect hotplug detection and DDC/EDID paths. Incorrect offsets can produce difficult boot/display enumeration failures.
- Because the header is generated, manual edits are high risk unless checked against the generating register database and corresponding `dcn_3_2_0_sh_mask.h` entries.

## Unresolved Cross-Chunk References

- The beginning of the `dcn_dc_dio_dig4_dispdec` block, including the `regDIG4_HDMI_ACR_48_0` address macro paired with line 10198, is before this chunk.
- The rest of the `dcn_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, including `regVPG9_VPG_GENERIC_PACKET_DATA` and following packet/status/memory-power registers, is after this chunk.
- The `dcn_dc_hpo_dp_sym32_enc3_dispdec` block follows this range and is needed for a complete HPO DP stream encoder 3 view.
- Field masks/shifts for all visible registers are outside this offset chunk in `dcn_3_2_0_sh_mask.h`.
- The actual register-access call sites and instance register-list construction live in DCN32 display, GPIO, IRQ, DSC, resource, clock, DMUB, and amdgpu GMC source files outside this range.
- The generator or source register database for this offset header is not visible in the requested lines, so address provenance and hardware-version deltas must be checked elsewhere.


### chunk_90465126c889_0006 lines 12831-14737

# Chunk Research: chunk_90465126c889_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 12831-14737

## Scope

This chunk is a generated AMD DCN 3.2 offset-header slice. It contains C preprocessor constants only, not executable code. The visible API is a set of register and indexed-register offset macros plus `_BASE_IDX` macros for MMIO aperture selection.

The range starts inside the tail of the `VPG9` generic packet register block, after earlier VPG9 definitions from the previous chunk. It ends at the file guard `#endif`, after the final `c20_phy_cr4_rdpcspipecrind` indexed PHY block.

## APIs And Data Defined

- Defines 1,616 macros in this line range: 1,380 register/index offset constants and 236 `_BASE_IDX` constants.
- Uses two naming families:
  - `reg...` macros for direct register offsets, commonly paired with `<same-name>_BASE_IDX`.
  - `ix...` macros for indexed register offsets, generally without `_BASE_IDX` in this slice.
- Completes the visible tail of `regVPG9_*` generic-packet controls: packet data, GSP frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info offsets.
- Defines HPO DisplayPort symbols and link/DPHY offsets:
  - `dcn_dc_hpo_dp_sym32_enc3_dispdec` exposes `regDP_SYM32_ENC3_*` video FIFO, MSA, pixel format, SDP/GSP, audio SDP, metadata packet, VBID/stream/panel replay, CRC, memory-power, and spare registers.
  - `dcn_dc_hpo_dp_link_enc0_dispdec` and `dcn_dc_hpo_dp_link_enc1_dispdec` expose clock-control and spare offsets for two HPO DP link encoders.
  - `dcn_dc_hpo_dp_dphy_sym320_dispdec` and `dcn_dc_hpo_dp_dphy_sym321_dispdec` expose DP DPHY SYM32 control/status, stream allocation table update/rate/VC status, test-pattern, error, symbol override, and CRC offsets.
- Defines one PHY control offset for five DPCS RDPCSPIPE instances: `regRDPCSPIPE{0..4}_RDPCSPIPE_PHY_CNTL6`, with base addresses stepping from `0x0` through `0xd80`.
- Defines HDA/Azalia direct register offsets for controller, endpoint/root immediate command windows, and output stream descriptors:
  - Controller CORB/RIRB/ICB/RIRB/DMA position and wall-clock alias registers.
  - `AZSTREAM0` through `AZSTREAM7` output stream descriptor control/status, link position, cyclic buffer length, last valid index, FIFO size/format, BDL lower/upper addresses, and link-position alias registers.
- Defines legacy VGA indexed offsets for sequencer, CRT controller, graphics controller, and attribute controller index spaces.
- Defines Azalia F2 codec indexed tables for endpoint codec controls, audio descriptors, sink info, input/output CRC result channels, input endpoint codec controls, and root/function parameters.
- Defines `AZF0STREAM0` through `AZF0STREAM15` indexed stream telemetry offsets for FIFO size, latency counter control, worst-case latency count, cumulative latency count, and cumulative request count.
- Defines `AZF0ENDPOINT0` through `AZF0ENDPOINT7` output endpoint indexed codec tables. Each repeated endpoint block includes converter controls/parameters, pin parameters, unsolicited and pin-sense responses, widget/channel controls, audio descriptors, multichannel/LIPSYNC/HBR controls, sink info slots, hotplug/config defaults, channel-status override words, LPIB snapshot registers, coding/format-change controls, wireless/keepalive, and audio enable/interrupt status offsets.
- Defines `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` input endpoint indexed codec tables. These are smaller repeated blocks covering converter format/channel/digital controls, supported stream/rate parameters, pin capabilities, unsolicited/input-pin-sense/widget controls, multichannel/HBR/channel allocation/hotplug/config defaults, LPIB snapshot, input status, and infoframe offsets.
- Defines `C20_PHY_CR0` through `C20_PHY_CR4` indexed PHY offsets. Each block has lane 0-3 VGA status offsets, raw lane 0-3 TX/RX IRQ mask offsets, and LANEX broadcast-style VGA/TX/RX offsets.

## Control Flow

There is no local control flow. The chunk contributes compile-time constants that other AMDGPU DC code expands when addressing DCN 3.2 display hardware.

The implicit runtime flow is external:

- ASIC setup selects the DCN 3.2 register map.
- Register accessor macros use `reg...` offsets and `_BASE_IDX` values to form MMIO addresses for direct register reads/writes.
- Indexed-register helpers use `ix...` constants as register indices inside indirect register spaces such as VGA, Azalia codec/function nodes, stream telemetry, endpoint nodes, and C20 PHY control/status windows.
- DisplayPort programming paths use HPO DP symbol encoder, link encoder, and DPHY offsets to configure video stream metadata, secondary data packets, stream allocation, test patterns, CRC, and link status/control.
- Audio programming paths use Azalia/HDA controller, stream descriptor, endpoint, input endpoint, codec, sink-info, and CRC offsets to configure HDMI/DP audio streams and observe audio status.
- PHY diagnostic or interrupt setup paths use RDPCSPIPE and C20 PHY indexed offsets to observe adaptation status and mask TX/RX lane interrupts.

## State And Data Effects

- This chunk declares no storage and mutates no C state.
- The constants indirectly target hardware state when consumed by MMIO or indirect-register access helpers. A wrong offset can compile cleanly while reading or writing the wrong register.
- `_BASE_IDX` values are part of the addressing contract. In this chunk, HPO DP, DPCS, and most display direct registers use base index `2`; HDA/Azalia controller and stream descriptor blocks use base index `0`; alias registers such as `WALL_CLOCK_COUNTER_ALIAS` and stream link-position aliases use base index `1`.
- Several names intentionally alias the same numeric offset because different fields or views share one register address. Examples visible here include controller CORB/RIRB register groups, immediate command data/index fields, stream FIFO size/format pairs, and endpoint command interface data/index pairs.
- Repeated endpoint, input endpoint, stream, and C20 PHY blocks are structurally synchronized. Their instance suffixes are part of the API and should not be collapsed unless a higher-level accessor already models the indexing.
- Indexed `ix...` values are not global MMIO byte addresses by themselves; they depend on the correct indirect address/data window and block selection outside this chunk.

## Dependencies

- Depends on the file guard `_dcn_3_2_0_OFFSET_HEADER` opened earlier in this header and closed by the `#endif` at line 14737.
- Depends on companion generated DCN 3.2 mask/shift headers for bit-field layout. This offset header names registers and indexed entries only; it does not define masks, shifts, widths, access types, or legal enumerations.
- Depends on AMDGPU/DC register access helpers that understand `reg` offsets, `_BASE_IDX` selectors, and `ix` indirect indices.
- Depends on generated naming conventions from the ASIC register database:
  - Direct offsets: `reg<BLOCK_INSTANCE>_<REGISTER>`.
  - Base selectors: `reg<BLOCK_INSTANCE>_<REGISTER>_BASE_IDX`.
  - Indexed offsets: `ix<INDEX_SPACE>_<REGISTER_OR_NODE_FIELD>`.
- Depends on hardware documentation or generated metadata outside this chunk to distinguish read-only status, write-one-clear status, power-control, interrupt-mask, and normal read/write registers.
- Relates to other DCN offset headers for earlier/later ASIC versions. The same Azalia endpoint/input endpoint patterns appear in other versioned generated headers, so consumers may share macro-list patterns across DCN versions but must include the correct version header.

## Risks And Invariants

- Manual edits are high risk because these macros form part of the hardware ABI used by the display driver. Offset typos, swapped instance suffixes, or wrong base indices can cause silent hardware misprogramming.
- Every direct `reg...` offset in this chunk should keep its matching `_BASE_IDX` where generated. Missing or mismatched pairs break common accessor macro patterns.
- Numeric aliases must not be "deduplicated" casually. Shared offsets often represent documented subfields or alternate register views, not accidental duplication.
- The HDA/Azalia stream descriptor blocks show fixed per-stream spacing and matching alias spacing. Breaking this regularity can corrupt stream descriptor setup or link-position reads.
- Endpoint and input-endpoint repeated blocks must remain instance-consistent. A copied offset with the wrong `AZF0ENDPOINTn` or `AZF0INPUTENDPOINTn` prefix would compile but address the wrong logical node.
- C20 PHY CR blocks repeat identical indexed offsets for different CR instances. Callers must choose the correct indirect CR block before using the shared lane indices.
- The final `#endif` means this chunk closes the full header. Any generated-content insertion after line 14737 would be outside the include guard unless the guard is adjusted.

## Unresolved Cross-Chunk References

- Lines before 12831 contain the beginning of the `VPG9` block; this chunk only covers its trailing generic packet, status, memory-power, ISRC, and MPEG info offsets.
- Earlier chunks likely define `DP_SYM32_ENC0` through `DP_SYM32_ENC2`, other HPO DP link encoders/DPHY instances, and the full surrounding display register map needed to understand instance coverage.
- Companion bit-field mask/shift definitions for all named registers are outside this chunk, likely in generated `*_sh_mask.h` headers.
- The call sites that program HPO DP, HDA/Azalia, VGA indexed, endpoint, input endpoint, stream telemetry, RDPCSPIPE, and C20 PHY registers are outside this header.
- Legal values for stream formats, audio descriptors, pin control, SDP/GSP controls, DPHY test patterns, CRC controls, power states, and interrupt masks are not defined here.
- The generated source database that explains access type, reset value, and register side effects is not present in this chunk.

