# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_46d42159a8ae_0001: lines 1-2628
- chunk_0a07e822ea68_0002: lines 2629-5160
- chunk_a895375d0d71_0003: lines 5161-7654
- chunk_2272e8b046f7_0004: lines 7655-10196
- chunk_af474661c936_0005: lines 10197-12828
- chunk_8b6852334a50_0006: lines 12829-14596

## Synthesized Findings

### chunk_46d42159a8ae_0001 lines 1-2628

# Chunk Research: chunk_46d42159a8ae_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 1-2628

## Overview

This chunk is the opening slice of a generated AMD DCN 3.2.1 register-offset header. It contains copyright/license text, the start of the include guard `_dcn_3_2_1_OFFSET_HEADER`, and register address macro definitions grouped by `// addressBlock:` comments. It exposes compile-time constants only; there are no functions, structs, enums, inline helpers, conditionals beyond the include guard, or executable statements in this range.

The local macro API pattern is:

- `reg<REGISTER_NAME>`: register offset within the associated display register aperture/base index.
- `reg<REGISTER_NAME>_BASE_IDX`: numeric base index used by AMD register access macros to choose the MMIO aperture/address base.

Within this chunk there are 2366 `#define` lines: the include guard define, 1183 non-`_BASE_IDX` definitions, and 1182 `_BASE_IDX` definitions. The count is intentionally uneven because line 2628 starts `regCURSOR0_1_DMDATA_CNTL` and its paired `_BASE_IDX` line is outside this chunk.

## Address Blocks Covered

The chunk covers these register groups:

- DCCG/display clock generation: `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec`, including `DENTIST_DISPCLK_CNTL`, PHY PLL pixel resync controls, DP/HDMI/DTB/DSC/DPP DTO parameters, clock gate controls, audio DTOs, vsync latches, soft reset, and symbol-clock controls.
- DMU infrastructure: `dce_dc_dmu_rbbmif_dispdec`, `dce_dc_dmu_ihc_dispdec`, `dce_dc_dmu_dmu_misc_dispdec`, `dce_dc_dmu_dc_pg_dispdec`, and `dce_dc_dmu_dmcub_dispdec`, including timeout/status, interrupt status/destination routing, power-gating domains, DMCUB region/address/top registers, inbox/outbox queues, scratch registers, GPINT, timer, memory/security, and fault registers.
- Display writeback: `dce_dc_wb0_dispdec_dwb_top_dispdec` and `dce_dc_wb0_dispdec_dwbcp_dispdec`, including DWB scaler/format, frame capture, CRC, output/overflow, gamut remap, HDR multiplier, OGAM LUT, and RAM A/B piecewise-gamma region registers.
- Legacy VGA/MMHUBBUB and MCIF writeback: `dce_dc_mmhubbub_vga_dispdec`, `dce_dc_mmhubbub_vgaif_dispdec`, `dce_dc_mmhubbub_mcif_wb0_dispdec`, and `dce_dc_mmhubbub_mmhubbub_dispdec`, including VGA page/control/index/data aliases, MCIF controls, WB buffer manager/status/address/watermark/arbitration registers, and MMHUBBUB clock/status registers.
- HDA/Azalia display audio: `dce_dc_hda_azf0controller_dispdec`, `dce_dc_hda_azf0root_dispdec`, `dce_dc_hda_az_misc_dispdec`, stream blocks `azf0stream0` through `azf0stream15`, endpoint blocks `azf0endpoint0` through `azf0endpoint7`, and input endpoint blocks `azf0inputendpoint0` through `azf0inputendpoint7`.
- HUBBUB memory hub: `dce_dc_dchubbubl_hubbub_dispdec`, `dce_dc_dchubbubl_hubbub_sdpif_dispdec`, `dce_dc_dchubbubl_hubbub_ret_path_dispdec`, and `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`, including arbitration/watermark sets A-D, MALL controls, timeout/status, performance counters, VM context 0-15 page table registers, fault registers, and SDP/return-path/VMRQ registers.
- HUBP pipe instances 0 and 1, partially: `dce_dc_dcbubp0_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, `cursor0`, then `dce_dc_dcbubp1_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, and the start of `cursor0`.

## Control Flow

There is no runtime control flow. Preprocessor flow is limited to:

- `#ifndef _dcn_3_2_1_OFFSET_HEADER`
- `#define _dcn_3_2_1_OFFSET_HEADER`

The corresponding `#endif` is outside this chunk because the full header continues past line 2628. Any source file including this header receives a flat namespace of preprocessor constants.

## State and Data Model

The file models hardware register state indirectly through immutable numeric offsets. It does not store runtime state, but downstream driver code will use these macros to read/write mutable GPU display hardware state through MMIO/register accessor helpers.

Important state families represented in this chunk include:

- Clock and reset state: DCCG, DPPCLK, DSCCLK, DTBCLK, DP/HDMI stream clocks, symbol clocks, audio DTOs, and soft reset registers.
- Interrupt state: DMU/IHC status continuations, interrupt destination registers, DMCUB interrupt enable/ack/status/type, HDA/Azalia stream/endpoint interrupt/status-related registers, DCHUBBUB timeout interrupts, and HUBPRET/CURSOR interrupt registers.
- Power state: DC power-gating domains, DMU deep-sleep allow controls, DMCUB memory power controls, Azalia memory power controls, HUBP/HUBPREQ/HUBPRET/CURSOR memory power controls.
- Memory/addressing state: DMCUB memory regions, inbox/outbox queue pointers, MCIF writeback buffers, HUBBUB VM contexts, HUBP surface/meta/cursor addresses, system aperture, TLB, page tables, and fault addresses.
- Timing/QoS state: DCCG DTOs, GPU timer start/read controls, DCHUBBUB watermarks, HUBPREQ prefetch/nominal/flip/vblank parameters, and per-line delivery settings.
- Color/writeback state: DWB format/scaler/CRC/output, gamut remap coefficients, HDR multiplier, OGAM LUT and RAM region controls.

## Dependencies

This header has no `#include` directives in the chunk. Its dependencies are implicit:

- It depends on the AMD ASIC register-generation convention that emits `reg*` offset macros paired with `reg*_BASE_IDX` macros.
- It is normally consumed by AMDGPU/DC register-list headers and source files that combine these names with field-mask/shift headers and register access helpers.
- Correct interpretation depends on companion headers for bit fields and masks, likely sibling files for DCN 3.2.1 register masks/shifts.
- Correct MMIO behavior depends on downstream code using the matching base index and register offset together; the offset alone is not a complete physical address.

## Risks and Edge Cases

- Macro namespace collision risk is high by design: all constants are global preprocessor names. Include guards only prevent repeated inclusion of this file, not collisions with other generated ASIC headers.
- Some symbolic names intentionally share offsets in legacy indexed VGA space, such as CRTC/SEQ/ATTR/DAC alias registers. Consumers must know whether the register is direct, indexed, read-only alias, or write-only alias.
- Repeated register families are easy to mis-index manually. Examples include stream0-15, endpoint0-7, inputendpoint0-7, VM_CONTEXT0-15, HUBP/HUBPREQ instance 0/1, and watermark sets A-D.
- The chunk includes base indices `0`, `1`, and `2`. Using the wrong `_BASE_IDX` with a valid offset can target the wrong aperture.
- Generated offsets are hardware-contract data. Manual edits are risky because errors compile cleanly but can produce invalid MMIO access, broken display clocking, bad memory programming, or missed interrupts.
- The chunk boundary splits a macro pair at line 2628: `regCURSOR0_1_DMDATA_CNTL` is visible without its `_BASE_IDX` companion inside this range.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closes later in the file.
- `regCURSOR0_1_DMDATA_CNTL` at line 2628 continues into the next chunk, where its `_BASE_IDX` definition and remaining cursor/HUBP1 registers should appear.
- HUBP pipe coverage is partial. Instance 0 is covered through cursor DMDATA registers, instance 1 is only covered through the start of cursor0, and later HUBP instances are outside this range.
- Companion bitfield definitions, mask/shift macros, and accessor tables are not present in this offset header chunk and must be researched in related generated headers or consuming DCN source files.


### chunk_0a07e822ea68_0002 lines 2629-5160

# Chunk Research: chunk_0a07e822ea68_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 2629-5160

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register-offset header. It defines C preprocessor constants for display-core register offsets and their companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. It starts at the `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` line, which is the base-index partner for a cursor macro whose offset appears just before this chunk. It then covers HUBP/HUBPREQ/HUBPRET/cursor instance blocks for HUBP2 and HUBP3, DPP0 through DPP3 blocks, MPC/MPCC blocks, a full MPCC OGAM0 block, and ends at the first offset macro of the MPCC OGAM1 block.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix.
- `reg<REGISTER>` constants hold generated register offsets, for example `regHUBP2_DCSURF_SURFACE_CONFIG 0x079d`, `regCNVC_SURFACE0_PIXEL_FORMAT 0x01e4`, and `regMPCC0_MPCC_CONTROL 0x0000`.
- `reg<REGISTER>_BASE_IDX` constants select the generated base segment used by register-address construction macros. In this chunk, most DC display/HUBP/DPP macros use base index `2`; MPC/MPCC/OGAM macros use base index `3`.
- Lines 2629-5160 contain 2,392 `#define` directives: 1,196 offset-style macros and 1,196 visible `*_BASE_IDX` macros. The balanced count is chunk-local only; the first line is a base-index partner for a previous-chunk offset, and the last line is an offset whose base-index partner is in the next chunk.
- Visible offset values range from `0x0000` through `0x11cf`, with each address block carrying its own base-address comment and base-index namespace.

Major visible register families include:

- Cursor tail from the previous HUBP1 cursor block: `regCURSOR0_1_DMDATA_*` base index and QOS/status/software-data registers.
- HUBP2 and HUBP3: `DCSURF_*` surface format, tiling, primary/secondary viewport geometry, request sizing, HUBP clock/control/debug, MALL/sub-viewport state, and measurement/status registers.
- HUBPREQ2 and HUBPREQ3: surface pitches, VMID settings, primary/secondary luma/chroma surface addresses, metadata addresses, flip controls, surface-in-use and earliest-in-use state, TTU/QoS controls, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal/per-line delivery parameters, cursor parameters, swath timing, FLIP TTU, DMDATA addresses and status, cursor surface addresses, and VREADY/status controls.
- HUBPRET2 and HUBPRET3: DCC control, detile control, cursor settings, CRC controls, and returned address/surface values.
- Cursor0 instance blocks for pipes 2 and 3: cursor control, position, hotspot, color entries, size, surface address, pitch, line-control, destination offset, memory power controls, and DMDATA programming registers.
- DPP0 through DPP3: CNVC surface/pixel/alpha/gamut configuration, cursor CNVC state, DSCL scaler/tap/viewport/recout/manual-ratio/filter-coefficient registers, color management blocks (`CM0`-`CM3`) with degamma, gamut remap, regamma LUT, 3D LUT, shaper LUT, bias/scale, and output CSC controls, plus DPP top-level power/clock/control/status registers.
- MPC/MPCC: MPCC0 through MPCC3 control, status, alpha/multiplier, background color, top/bottom gain, output-size, overlap, memory power, read-mux, and status registers; shared MPC configuration, output muxes, debug/clock/power/reset controls, CRC/result/status registers, lock controls, and DWB mux selection.
- MPCC OGAM0: output gamma control, LUT index/data/control, RAM A/B start/slope/base/end/offset/region registers for RGB channels, gamut remap coefficient format/mode, and gamut remap matrix coefficients for banks A and B.
- MPCC OGAM1 start: only `regMPCC_OGAM1_MPCC_OGAM_CONTROL` is visible at the final line.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed by C macro expansion in DCN 3.2.1 resource construction and lower-level display objects.

The typical consuming flow is:

1. DCN 3.2.1 code includes `dcn_3_2_1_offset.h` and `dcn_3_2_1_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros in `dcn321_resource.c` combine the selected base segment with the offset, using patterns such as `BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name` and instance-aware forms like `reg ## block ## id ## _ ## reg_name`.
4. The resulting absolute register offsets are stored in resource tables for HUBP, DPP, MPC/MPCC, cursor, color, scaler, and related hardware objects.

This chunk affects runtime behavior indirectly. A bad value here can route a later MMIO read/write/update to the wrong register while leaving the C build successful.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes plane surface and flip programming, VM/TLB and surface address state, cursor and DMDATA state, MALL/sub-viewport state, scaler coefficients and geometry, DPP color pipeline state, MPCC blending/composition state, MPC output muxing and locking, DWB muxing, and OGAM/gamut-remap LUT state.
- `*_BASE_IDX` values are part of the address contract. The same small offset can target a different register space depending on whether it is paired with base index `2` or `3`.
- Naming and instance numbering are part of the API. Token-pasting users depend on exact prefixes such as `HUBP2`, `HUBPREQ3`, `DSCL1`, `CM2`, `MPCC3`, and `MPCC_OGAM0`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` includes this header and the matching `dcn_3_2_1_sh_mask.h` to build DCN 3.2.1 register tables.
- The visible `BASE(...)`, `SR(...)`, `SRI(...)`, and array variants in `dcn321_resource.c` depend on these `reg...` and `reg..._BASE_IDX` symbols to calculate addresses from `ctx->dcn_reg_offsets`.
- Matching field masks and shifts are defined outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`.
- Runtime consumers include the DCN 3.2 implementations reused by DCN 3.2.1 resource creation, notably HUBP, DPP, MPC/MPCC, cursor, scaler, color-management, and display writeback construction paths.
- Absolute addresses cannot be inferred from this file alone; the per-segment base offsets come from DCN base data supplied through the display context and resource setup.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing an offset or base index can silently redirect MMIO access to a different hardware register.
- Offset macros and `*_BASE_IDX` macros must stay paired for token-pasting consumers. This range deliberately has a cross-chunk pair at both ends: the first visible macro completes `regCURSOR0_1_DMDATA_CNTL`, while the final `regMPCC_OGAM1_MPCC_OGAM_CONTROL` needs its `_BASE_IDX` from the next chunk.
- Instance prefixes encode hardware topology. Copying a register from HUBP2 to HUBP3, DPP0 to DPP1, CM1 to CM2, or MPCC0 to MPCC1 without changing both the name and offset/base context would compile but program the wrong block.
- Repeated DPP and HUBP blocks are highly regular but not interchangeable without preserving their generated base addresses and offsets.
- Base-index transitions are important. Most HUBP/DPP content in this chunk uses base index `2`, while MPC/MPCC and OGAM content uses base index `3`; validators should not flatten those spaces.
- Duplicate small offsets across different address blocks are expected because base indices and block base addresses disambiguate them.
- Manual edits are high risk because this is generated hardware-register data. Regeneration from the authoritative register database is safer than hand-adjusting individual values unless a hardware erratum explicitly requires it.

## Unresolved Cross-Chunk References

- The preceding chunk contains the offset macro for `regCURSOR0_1_DMDATA_CNTL`; this chunk starts with only its `_BASE_IDX` partner.
- The following chunk contains `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, the rest of MPCC OGAM1 and later register blocks, and eventually the closing include guard.
- Field-level semantics for all visible registers require `dcn_3_2_1_sh_mask.h`, which is outside this chunk.
- The absolute segment-base values behind `ctx->dcn_reg_offsets` and `BASE(...)` are outside this header.
- Runtime behavior is implemented in the DCN 3.2/3.2.1 resource, HUBP, DPP, MPC, color, scaler, cursor, writeback, and hardware-sequencer code; this chunk only supplies register-address inputs to those paths.
- The generator or hardware register database that explains address gaps, repeated structures, and ASIC-specific differences is not visible in this chunk.


### chunk_a895375d0d71_0003 lines 5161-7654

# Chunk Research: chunk_a895375d0d71_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`  
Line range: 5161-7654

## Scope

This chunk is a middle slice of the generated DCN 3.2.1 register-offset header. It contains C preprocessor constants for AMD display-core MMIO register offsets and their paired `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, includes, conditionals, or executable statements. It starts inside the `dce_dc_mpc_mpcc_ogam1_dispdec` block at `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX`, covers MPCC output gamma, MPCC multi-color-management, MPC output CSC, ABM/backlight, and early OPP blocks, and ends inside the `dce_dc_opp_fmt2_dispdec` block at `regFMT2_FMT_CLAMP_COMPONENT_B`.

Visible address-block coverage includes:

- Tail of MPCC OGAM instance 1: `regMPCC_OGAM1_MPCC_OGAM_CONTROL_BASE_IDX` through `regMPCC_OGAM1_MPC_GAMUT_REMAP_C33_C34_B_BASE_IDX`.
- Complete MPCC OGAM instances 2 and 3, with base comments `0x2f0` and `0x468`.
- Complete MPCC MCM instances 0-3, with base comments `0x0`, `0x240`, `0x480`, and `0x6c0`.
- Complete MPC output CSC block `dce_dc_mpc_mpc_ocsc_dispdec`.
- Complete ABM instances 0-3, with base comments `0x0`, `0x104`, `0x208`, and `0x30c`.
- Complete DPG/FMT/OPPBUF/OPP_PIPE/OPP_PIPE_CRC blocks for OPP instances 0 and 1 where present.
- Complete `dce_dc_opp_dpg2_dispdec` and the first three visible `regFMT2_*` offset macros from `dce_dc_opp_fmt2_dispdec`.

## APIs And Data Defined

- The API surface in this line range is 2,402 `#define` lines: 1,201 register-offset macros and 1,201 `*_BASE_IDX` macros. Most offset macros have their matching base-index macro adjacent in this chunk, but the first and last logical pairs are split by chunk boundaries.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regMPCC_OGAM2_MPCC_OGAM_LUT_INDEX 0x0165`, `regMPCC_MCM0_MPCC_MCM_3DLUT_DATA 0x048c`, `regMPC_OUT0_CSC_MODE 0x03f1`, `regABM0_BL1_PWM_USER_LEVEL 0x0e7b`, and `regFMT2_FMT_CLAMP_COMPONENT_B 0x18f2`.
- MPCC/MPC/ABM macros in this range use `*_BASE_IDX` value `3`. OPP-side DPG, FMT, OPPBUF, OPP pipe, and OPP pipe CRC macros use `*_BASE_IDX` value `2`.
- The OGAM families define output-gamma programming offsets for MPCC instances 1-3: OGAM control, LUT index/data/control, RAM A/B piecewise-linear start/end/offset/region registers for B/G/R channels, gamut-remap coefficient format/mode, and matrix coefficient pairs for coefficient banks A and B.
- The MCM families define multi-color-management offsets for MPCC instances 0-3: shaper control, shaper offset/scale, shaper LUT index/data/write-enable mask, shaper RAM A/B regions, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offset, 1D LUT control/index/data/control, 1D LUT RAM A/B curve regions, and `MPCC_MCM_MEM_PWR_CTRL`.
- The MPC OCSC block defines output multiplexer and denormalization offsets for outputs 0-3, plus output CSC coefficient format and per-output CSC mode/matrix coefficient banks A and B.
- The ABM families define backlight and adaptive backlight management offsets for ABM instances 0-3: PWM ambient/user/target/current/final/minimum duty-cycle controls, ABM control, update sample rate, register lock, IPCSC coefficient selection, ACE slopes/threshold/misc control, luma statistics, histogram/gain sample-rate and bin-shift controls, 24 histogram result registers, and `BL_MASTER_LOCK`.
- The OPP-side DPG blocks define display pattern-generator control, ramp control, dimensions, RGB/YCbCr colour registers, offset segment, and status for instances 0-2.
- The OPP-side FMT blocks define formatter clamp components, dynamic expansion control, formatter control, bit-depth/dither seed controls, clamp control, side-by-side stereo control, 4:2:0 memory control, and 4:2:2 control for instances 0-1. Instance 2 is only partially visible in this chunk.
- The OPPBUF, OPP pipe, and OPP pipe CRC blocks define output-buffer controls/3D parameters/control1, pipe control, CRC control/mask, and CRC result registers for instances 0-1.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated declaration order: address-block comments identify a hardware block and base address, followed by alternating register-offset and `*_BASE_IDX` macros.

The typical consuming flow is indirect:

1. DCN 3.2.1 display code includes `dcn_3_2_1_offset.h` and the matching `dcn_3_2_1_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, or `REG(...)` combine the generated offset with the selected register segment/base index.
4. The resolved address is stored in block register tables or passed to AMD display MMIO read/write/update helpers.

This chunk therefore affects behavior only through compile-time address data. Wrong values would not alter C control flow, but they would make later display code access the wrong hardware register.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses for DCN 3.2.1 display blocks.
- MPCC OGAM and MCM consumers use these offsets to program output gamma, shaper LUTs, 1D LUTs, 3D LUTs, gamut remap matrices, per-channel curve regions, and MCM memory-power control.
- MPC OCSC consumers use these offsets to select MPC output sources, configure denormalization clamps, and program output color-space-conversion matrices for outputs 0-3.
- ABM consumers use these offsets to observe luma/histogram state and program adaptive backlight/PWM behavior, including current/target levels, sample rates, ACE controls, histogram bin shifts, and master locking.
- OPP consumers use these offsets to configure test pattern generation, formatter clamp/bit-depth/dither/stereo/420/422 behavior, output buffers, pipe controls, and OPP pipe CRC capture/readback.
- Repeated instance prefixes are semantically significant. For example, `regABM2_DC_ABM1_HG_RESULT_10` and `regABM3_DC_ABM1_HG_RESULT_10` describe the same logical register in different ABM instances, not aliases.
- The paired `*_BASE_IDX` values are part of the address contract. Consumers rely on the exact pasted macro names as well as the numeric offset values.

## Dependencies

- Direct include consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`, which includes both `dcn/dcn_3_2_1_offset.h` and `dcn/dcn_3_2_1_sh_mask.h`.
- DCN 3.2.1 resource construction uses the generated offset constants while creating display resources such as MPC, OPP, timing, link, AUX/I2C, hubbub, and related block objects.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`; this chunk supplies offsets and base indexes only, not bit shifts, masks, or field encodings.
- Enum/value semantics for visible MPCC OGAM and MPCC MCM fields are external to this header. Related enum names are visible in generated SoC enum headers, but this offset chunk does not define those encodings.
- Absolute address construction depends on the AMD display register helper layer and generated base-address data, including token-pasting helpers that expect `reg...` and `reg..._BASE_IDX` names to exist exactly.
- Neighbor DCN offset headers for other ASIC revisions are similar but separate hardware contracts. Similar names in `dcn_3_2_0_offset.h` or other DCN revisions cannot be substituted without validating the target ASIC map.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A single changed offset or base index can silently retarget MMIO for color-management, ABM, or OPP programming.
- Offset and base-index macros must stay paired and named consistently. Token-pasting consumers can fail to build if one side is missing, or worse, access the wrong register if a pasted name resolves to an unintended macro.
- The range starts after `regMPCC_OGAM1_MPCC_OGAM_CONTROL` and includes only its `*_BASE_IDX`; reviewing this chunk alone can make that first pair look malformed.
- The range ends at `regFMT2_FMT_CLAMP_COMPONENT_B` without its `*_BASE_IDX`, so the final FMT2 register pair is incomplete in this slice.
- Repeated instance groups are highly regular but not interchangeable. Copy/paste or regeneration errors in instance digits, base comments, or offset strides would compile cleanly while targeting the wrong MPCC, ABM, DPG, FMT, OPPBUF, or CRC instance.
- Numeric gaps are normal in generated hardware maps. For example, FMT blocks skip some offsets before `FMT_422_CONTROL`; missing numeric values do not by themselves imply missing macros.
- Base-index value changes are as risky as offset changes. The same offset interpreted through segment `2` versus segment `3` would address a different register space.
- Macro spelling is an API. Names such as `DC_ABM1_*` appearing under `regABM0_*` through `regABM3_*` are generated hardware names and should not be normalized by hand.
- Manual edits should preserve ordering and formatting enough for downstream scripts, diff reviews, and generated-register audits to compare this file with hardware source data.

## Unresolved Cross-Chunk References

- Lines before 5161 contain the include guard, earlier DCN 3.2.1 register blocks, the full `dce_dc_mpc_mpcc_ogam0_dispdec` block, the `dce_dc_mpc_mpcc_ogam1_dispdec` address-block comment, and `regMPCC_OGAM1_MPCC_OGAM_CONTROL`.
- Lines after 7654 contain `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX`, the rest of `dce_dc_opp_fmt2_dispdec`, later OPP/OPTC/DIO-related blocks, and the closing part of the generated header.
- Field-level semantics for every visible register require `dcn_3_2_1_sh_mask.h` and any generated enum headers that define field values.
- The code paths that decide when and how to program these registers are outside this chunk, mainly in DCN 3.2.1 resource construction and shared AMD display block implementations for MPC, OPP, ABM, formatter, CRC, and color-management programming.
- The source generator or hardware register database is not visible here, so the authoritative reason for offsets, block ordering, instance strides, and reserved gaps remains external.


### chunk_2272e8b046f7_0004 lines 7655-10196

# Chunk Research: chunk_2272e8b046f7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 7655-10196

## Scope and Role

This chunk is a generated-style AMD DCN 3.2.1 register offset header segment. It contains only C preprocessor constants: register-address macros and paired `_BASE_IDX` macros, all with base index value `2`.

The visible range starts in the middle of the `dce_dc_opp_fmt2_dispdec` block, beginning at `regFMT2_FMT_CLAMP_COMPONENT_B_BASE_IDX`, then covers OPP pipe 2/3 tail blocks, DSCRM, OPP top, ODM/OTG 0-3, OPTC misc, HPD 0-4, DP/DIG 0-3, the full DP4 block, and the start of DIG4. It ends at `regDIG4_HDMI_ACR_48_0`, so the DIG4 HDMI/audio/TMDS register set continues in the next chunk.

This file does not implement executable logic. Its role is to provide stable symbolic MMIO offsets used by AMDGPU display code and register tables for DCN 3.2.1 hardware programming.

## Visible API Surface

- The chunk exposes 2,394 macros: 1,197 register offset macros and 1,197 matching `_BASE_IDX` macros.
- The first partial group is `FMT2`, with the tail of formatter pipe 2 controls: dynamic expansion, formatter control, bit-depth control, dither seeds, clamp control, side-by-side stereo, 4:2:0 map memory, and 4:2:2 control. The block header and first formatter component registers begin before this chunk.
- OPP pipe 2 and 3 groups cover:
  - `OPPBUF2` and `OPPBUF3` buffer controls and 3D parameters.
  - `OPP_PIPE2` and `OPP_PIPE3` pipe-control registers.
  - `OPP_PIPE_CRC2` and `OPP_PIPE_CRC3` CRC control, mask, and result registers.
  - `DPG3` display pattern generator control, ramp, dimensions, color, offset, and status.
  - `FMT3` formatter clamp, dynamic expansion, control, bit depth, dither, stereo, 4:2:0, and 4:2:2 registers.
- `DSCRM0` through `DSCRM3` expose `DSCRM_DSC_FORWARD_CONFIG` offsets for DSC forward routing.
- `OPP_TOP` exposes top-level OPP clock and ABM control offsets.
- `ODM0` through `ODM3` expose identical OPTC input blocks: global control, data source select, data format, bytes per pixel, width, input clock, memory config, and spare register.
- `OTG0` through `OTG3` each expose 104 register offsets for timing generator programming. The repeated set includes horizontal/vertical totals and blank/sync controls, trigger and force-count controls, flow/interlace/stereo controls, pixel readback, status counters, count reset, vertical interrupt positions, CRC windows/results, static screen and 3D structure controls, global sync lock controls, update locks, global controls, DRR controls, DTO constants, request control, DSC start position, pipe update status, and spare register.
- `OPTC_MISC` exposes global sync lock source selection and OPTC miscellaneous spare registers.
- `HPD0` through `HPD4` expose hot-plug detect interrupt status/control, RX interrupt timer, filter control, and toggle filter control.
- `DP0` through `DP4` each expose 83 DisplayPort register offsets. The repeated set includes link control, pixel format, MSA colorimetry/misc/timing, video stream timing and M/N values, link framing, HBR2 patterns, PHY controls/training/symbols/8b10b/PRBS/scrambling, CRC controls/results, fast training, secondary data packets, audio M/N readback, MSE/SAT MST controls and status, DPIA spare, MSO, DSC, double-buffering, metadata transmission, ALPM, GSP8-GSP11, GSP enable double-buffer status, and AUX-less ALPM controls.
- `DIG0` through `DIG3` each expose 53 digital encoder/HDMI/TMDS register offsets. The repeated set includes front-end control, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet/GC/double-buffer/ACR status registers, AFMT, backend enable/control, TMDS controls/patterns/DC balancing, DIG version, and force-disable.
- `DIG4` begins at line 10128 and is partial in this chunk. Visible offsets cover `DIG_FE_CNTL` through `HDMI_ACR_48_0`; the remaining DIG4 HDMI ACR, AFMT, backend, TMDS, version, and force-disable offsets continue after line 10196.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access tables or MMIO read/write expressions.

The implied use pattern is:

1. Select a register macro such as `regOTG0_OTG_CONTROL`, `regDP3_DP_DSC_CNTL`, or `regDIG1_HDMI_CONTROL`.
2. Pair it with its `_BASE_IDX` macro when the AMDGPU register helper expects an address-space/base-index selector.
3. Use a companion shift/mask header to compose or decode field values for the selected register.
4. Read, write, or update the hardware register through AMDGPU display register helper code outside this file.

The only sequencing semantics visible here are encoded by register families and names. For example, OTG timing totals, update locks, vertical interrupts, CRC controls, and DRR controls are related hardware state; DP link, PHY training, secondary packet, DSC, MST, and ALPM registers are related DisplayPort link state; DIG HDMI packet, audio clock regeneration, AFMT, backend, and TMDS registers are related encoder state.

## State Model

- All state represented here is hardware MMIO state, not C storage. The macros define register addresses, not register contents.
- Every visible register offset has a paired `_BASE_IDX` macro with value `2`; consumers rely on this pairing when constructing register lists.
- Repeated display instances are represented by suffixed macro prefixes:
  - OPP/FMT/OPPBUF/CRC instance 2 is partially visible and instance 3 is complete.
  - ODM and OTG instances 0-3 are complete.
  - HPD instances 0-4 are complete in this chunk.
  - DP instances 0-4 are complete in this chunk.
  - DIG instances 0-3 are complete; DIG4 is partial.
- Address-block comments encode generated grouping and base-address metadata. Visible bases include OPP pipe base addresses `0x2d0` and `0x438`, ODM bases `0x0` through `0xc0`, OTG bases `0x0` through `0x600`, HPD bases `0x0` through `0x80`, and DIO DP/DIG bases `0x0` through `0x1000`.
- Register offsets generally increase within each block, but not every address in the range is represented. Gaps are part of the hardware register map and must not be compacted by consumers.

## Dependencies and Integration Points

- This header depends on the broader AMDGPU/DC register access framework that knows how to combine `reg...` offsets and `_BASE_IDX` constants into MMIO addresses.
- Companion DCN 3.2.1 shift/mask headers define the bitfields for the registers named here. This chunk only supplies offsets.
- OPP/FMT/OPPBUF/DPG/DSCRM macros integrate with output-pixel processing, formatter setup, test pattern generation, CRC capture, DSC routing, and ABM/OPP clock control code.
- ODM and OTG macros integrate with stream timing, output timing generation, dynamic refresh rate, update-lock, global sync lock, vertical interrupt, CRC, DSC start-position, and pipe update-status code.
- HPD macros integrate with hot-plug interrupt, debounce/filter, and RX interrupt handling.
- DP macros integrate with DisplayPort link training, PHY programming, MST/MSE, secondary data packets, audio timing, DSC, MSO, metadata, ALPM, GSP, and AUX-less ALPM support.
- DIG macros integrate with digital encoder setup for HDMI/TMDS paths, HDMI packet generation, audio clock regeneration, AFMT, output CRC, backend enablement, and forced disable paths.

## Risks and Invariants

- Register offsets are hardware-contract values. A wrong offset or wrong `_BASE_IDX` can direct MMIO to the wrong register, causing display bring-up failures, link training errors, corrupted timing, missed interrupts, or writes to unrelated hardware state.
- The chunk begins and ends inside register families. Automated research or regeneration must merge with neighboring chunks before treating `FMT2` or `DIG4` as complete families.
- Repeated instance groups must remain structurally aligned. DP0-DP4, DIG0-DIG4, OTG0-OTG3, ODM0-ODM3, and HPD0-HPD4 differ primarily by prefix and offset ranges; a missing or shifted register in one instance can break array/table initialization in consumer code.
- `_BASE_IDX` naming is part of the generated API. Tools must preserve the one-to-one relationship between `regFOO_BAR` and `regFOO_BAR_BASE_IDX`.
- Gaps in offsets are intentional. Consumers or analysis tools should not assume dense register numbering.
- Similar names across DP, DIG, OTG, and OPP domains make copy/paste mistakes hard to catch by inspection. The prefix is semantically significant: for example, `regDP4_DP_DSC_CNTL` and `regDIG4_*` belong to different DIO sub-blocks even though they share base address `0x1000`.

## Unresolved Cross-Chunk References

- Lines before 7655 contain the start of `dce_dc_opp_fmt2_dispdec`, including the block comment and earlier `FMT2` component clamp definitions. This chunk only sees the tail of that block.
- OPP/FMT/DPG instances before pipe 2, plus any earlier OPP top or related common definitions, are outside this chunk.
- The companion shift/mask definitions for all visible registers are outside this file range.
- The source code that consumes these offsets for display programming, interrupt handling, link training, timing generation, DSC, MST, ALPM, HDMI audio/packet setup, and hot-plug handling is outside this chunk.
- The `DIG4` block continues after line 10196 with the rest of HDMI ACR/status, AFMT, backend, TMDS, DIG version, and force-disable offsets.


### chunk_af474661c936_0005 lines 10197-12828

# Chunk Research: chunk_af474661c936_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 10197-12828

## Scope

This chunk is a generated AMD DCN 3.2.1 register offset header slice. It defines preprocessor constants for hardware register offsets and matching register-base selector macros. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range contains 2,369 `#define` lines: 1,184 visible register offset macros and 1,185 visible `_BASE_IDX` macros. The count differs because the first line is a `_BASE_IDX` macro whose paired offset is immediately before the requested range. Most visible base-index values are `2`; the HPO top/stream-mapper and HPO HDMI stream encoder AFMT/DME/VPG macros use base index `3`.

The chunk starts in the tail of the `DIG4` HDMI/TMDS register block, continues through DIO AFMT/DME/VPG/AUX/I2C/misc blocks, global DCIO/GPIO/UNIPHY blocks, panel power sequencing, DSC0-DSC3 blocks, and HPO HDMI/DP stream encoder blocks. It ends inside the `VPG9` HPO DP stream encoder 3 VPG block.

## APIs And Data Defined

The exported API is a set of macros named in the generated register convention:

- `reg<REGISTER>`: register offset within the relevant ASIC register base segment.
- `reg<REGISTER>_BASE_IDX`: base-index selector paired with the offset.

Major register families in this chunk:

- Partial `DIG4` tail: HDMI ACR status, AFMT control, digital back-end enable/control, TMDS control characters, sync/DC balance, generated TMDS control, DIG version, and force-disable registers.
- `AFMT0` through `AFMT4`: audio formatter offsets for VBI packets, audio packets/info, IEC 60958 channel-status words, audio CRC, ramp controls, status, infoframe control, interrupt status, audio source selection, and memory power.
- `DME0` through `DME4` and `VPG0` through `VPG4`: metadata engine control/memory control and generic/video packet generator access, data, frame/immediate update, status, memory power, ISRC, and MPEG info registers.
- `DP_AUX0` through `DP_AUX4`: AUX control, software control/status/data, LS status/data, DPHY TX/RX controls and status, GTC sync control/error/status, and AUX PHY wake control.
- DIO I2C and DIO misc: DC I2C control/arbitration/interrupt/status, DDC1-DDC5 speed/setup/status, transaction/data/read-request registers, DIO scratch registers, ALPM wake interrupt, memory power control/status, and DIO test/debug controls.
- DCIO and DCIO chip GPIO: DCIO clock/link/xbar controls for UNIPHYA-E, write-command delay, pattern generation, backlight PWM frame-start display select, genlock/swaplock pads, soft reset, GPIO generic/DDC/HPD/GENLK/PWRSEQ/AUX controls, drive strength, pullups, RX enable, PHY AUX control, and AUX/I2C pad power status.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: repeated `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` offset ranges for each UNIPHY instance.
- `PWRSEQ0`: panel/power-sequencing GPIO enable/control/mask and backlight/PWM control/status/state-machine register offsets.
- `DSCC0` through `DSCC3`, `DSCCIF0` through `DSCCIF3`, and `DSC_TOP0` through `DSC_TOP3`: DSC configuration/status/interrupt, PPS configuration 0-22, memory power, squared-error and max-absolute-error counters, rate buffer fullness, test/debug data, DSC interface config, and top-level DSC control/debug offsets.
- HPO top and mapper: HPO top clock/hardware control and DP stream mapper control registers.
- HPO HDMI stream encoder 0: `AFMT5`, `DME5`, and `VPG5` offsets using base index `3`.
- HPO DP stream encoders 0-3: `DP_STREAM_ENC0` through `DP_STREAM_ENC3` clock/input/audio/ramp FIFO/spare offsets; `APG0` through `APG3` audio packet generator control, packet, CRC, status, memory power, and spare offsets; `DME6` through `DME9`; `VPG6` through the visible part of `VPG9`; and `DP_SYM32_ENC0` through `DP_SYM32_ENC2` symbol encoder offsets for video FIFO, MSA, pixel format, SDP/GSP controls, audio/metadata packets, VBID, stream/panel replay, CRC, memory power, and spare.

## Control Flow

There is no runtime control flow and no preprocessor conditional flow inside this chunk. The ordering is generated register-map order:

1. Finish the already-open `DIG4` block.
2. Define repeated DIO AFMT, DME, VPG, AUX, I2C, and misc blocks.
3. Define global DCIO, GPIO/chip, UNIPHY, and PWRSEQ register blocks.
4. Define repeated DSC instance blocks.
5. Define HPO top, stream mapper, HDMI stream encoder, and DP stream encoder blocks.
6. Stop inside the HPO DP stream encoder 3 VPG block.

Runtime sequencing is entirely in consumers that include this header and select which DCN 3.2.1 register instance to program.

## State And Data Effects

This chunk declares no storage and has no direct side effects. It does not read or write MMIO by itself.

The constants indirectly affect hardware state when AMDGPU display code passes them to register access helpers. Incorrect values in this chunk could misdirect:

- HDMI/TMDS and AFMT audio/infoframe programming for DIG and HPO HDMI paths.
- AUX/I2C/DDC transactions and AUX PHY wake/status handling.
- GPIO, HPD, panel power, backlight/PWM, genlock/swaplock, and global DCIO reset/link routing.
- UNIPHY macro control access across five physical-output instances.
- DSC configuration, PPS programming, error counters, and memory power.
- HPO DP stream encoder, audio packet generator, metadata engine, video packet generator, and 32-symbol DP encoder programming.

Because these are offsets only, bit semantics depend on the matching shift/mask header and on consumer-side register access wrappers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h` provides companion field masks and shifts for the registers whose offsets are named here.
- AMDGPU DC register helpers depend on the paired `reg...` and `reg..._BASE_IDX` macros to build SOC15-style register addresses.
- SOC/IP base definitions outside this file interpret base index `2` versus `3`; this chunk only supplies per-register offsets and base selectors.
- Driver code in DCN DIO, GPIO, link, DSC, HPO, audio, packet-generation, and resource paths selects these macros by hardware instance.
- The source appears generated from an AMD hardware register database. Local source alone cannot validate that a visible offset matches silicon documentation or access type.

## Risks And Invariants

- Boundary risk: line 10197 defines `regDIG4_HDMI_ACR_48_0_BASE_IDX`, but the paired `regDIG4_HDMI_ACR_48_0` offset is before this chunk.
- Boundary risk: line 12828 ends after `regVPG9_VPG_ISRC1_2_DATA_BASE_IDX`; later `VPG9` registers and the following `DP_SYM32_ENC3` block are outside this range.
- Most `_BASE_IDX` values are `2`, but HPO top/mapper and HPO HDMI encoder `AFMT5`/`DME5`/`VPG5` use `3`. Treating the chunk as one uniform base-index region would be wrong.
- The one-to-one pairing between offset and `_BASE_IDX` macros is a generated-header invariant. This chunk has one extra visible base-index macro because a pair crosses the start boundary.
- Repeated instance blocks are highly regular but not interchangeable. `AFMT0-4`, `VPG0-4`, `DP_AUX0-4`, `DSCC0-3`, `DCIO_UNIPHY0-4`, and HPO encoder instances differ mainly by encoded instance number and offset stride.
- DCIO/GPIO/PWRSEQ registers are global or board-facing controls. Wrong offsets can affect multiple display links, HPD/DDC behavior, panel power, or backlight behavior.
- HPO and DSC offsets are tied to high-bandwidth display paths. Mismatched offset/mask pairs can produce link bring-up failures, malformed secondary data/audio packets, bad DSC PPS programming, or corrupted status reads.
- Macro names live in the C preprocessor namespace. Including incompatible ASIC-family offset headers in the same translation unit risks duplicate definitions or wrong register maps.

## Unresolved Cross-Chunk References

- The earlier part of the `DIG4` block, including `regDIG4_HDMI_ACR_48_0`, is before line 10197.
- The rest of `VPG9`, beginning with `regVPG9_VPG_MPEG_INFO0`, follows line 12828, as does the `dce_dc_hpo_dp_sym32_enc3_dispdec` block.
- File-level license, include guard, earlier register families, later register families, and final `#endif` are outside this chunk.
- Field-level access semantics require `dcn_3_2_1_sh_mask.h`; this offset chunk cannot identify read-only/status bits, write-one-clear bits, reserved fields, or legal enumerations.
- Actual programming sequences, locking, delays, polling, and ASIC feature selection live in AMDGPU display consumer code and hardware documentation, not in this macro-only header slice.


### chunk_8b6852334a50_0006 lines 12829-14596

# Chunk Research: chunk_8b6852334a50_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`  
Line range: 12829-14596

## Scope

This chunk is the final portion of the generated DCN 3.2.1 register offset header. It contains only preprocessor constants and address-block comments: no functions, structs, executable code, or runtime initialization. The visible public API is a large set of symbolic register-offset macros for AMD display hardware blocks.

The range starts inside the `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block, covers the HPO DP stream/link/DPHY tail, then transitions into HDA/Azalia controller, stream, endpoint, and input endpoint register maps. It ends with the file's closing `#endif`.

## APIs And Register Contracts

- Lines 12829-12832 are the tail of the `VPG9` block for HPO DP stream encoder 3, defining `regVPG9_VPG_MPEG_INFO0` and `regVPG9_VPG_MPEG_INFO1` plus their `_BASE_IDX` macros. The block header and earlier VPG packet/status offsets are outside this chunk.
- `dce_dc_hpo_dp_sym32_enc3_dispdec` defines the third HPO DP 32-symbol stream encoder register set. The macros cover stream control, video FIFO, double-buffer controls, pixel format, MSA registers `VID_MSA0` through `VID_MSA8`, hblank control, generic SDP controls `SDP_GSP_CONTROL0` through `14`, audio SDP controls, metadata packet control, VBID/stream/panel replay controls, video CRC control/result/status, memory power control, and spare register. All visible direct `regDP_SYM32_ENC3_*` macros use `_BASE_IDX 2`.
- `dce_dc_hpo_dp_link_enc0_dispdec` and `dce_dc_hpo_dp_link_enc1_dispdec` each expose only `DP_LINK_ENC_CLOCK_CONTROL` and `DP_LINK_ENC_SPARE`, with `_BASE_IDX 2`.
- `dce_dc_hpo_dp_dphy_sym320_dispdec` and `dce_dc_hpo_dp_dphy_sym321_dispdec` define two repeated HPO DP DPHY/SYM32 blocks. Each covers DPHY control/status, SAT update, VC rate control registers `0` through `3`, SAT VC values and status registers, training-pattern configuration, PRBS seeds, square pulse, custom TP registers `0` through `10`, error status, symbol override, CRC config/status/count, and `_BASE_IDX 2`.
- `dce_dc_hda_azcontroller_azdec` defines direct Azalia controller offsets for CORB/RIRB pointers and controls, immediate command output/input/status, DMA position base addresses, and a wall-clock alias. Most of these use `_BASE_IDX 0`; the wall-clock alias uses `_BASE_IDX 1`.
- `dce_dc_hda_azendpoint_azdec`, `dce_dc_hda_azinputendpoint_azdec`, and `dce_dc_hda_azroot_azdec` define direct immediate-command data/index aliases at offset `0x0006` with `_BASE_IDX 0`.
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec` define output stream descriptor registers. Each stream has control/status, link position, cyclic buffer length, last valid index, FIFO size/format, BDL lower/upper base address, and a link-position alias. The stream base-address comments step by `0x20`, while the generated macro values step through the HDA register window and aliases use `_BASE_IDX 1`.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind` define indexed legacy VGA sequencer, CRT controller, graphics controller, and attribute-controller offsets. These use `ix...` names and small index values rather than direct `reg...` plus base-index pairs.
- `azendpoint_f2codecind`, `azinputendpoint_f2codecind`, and `azroot_f2codecind` define Azalia F2 codec indexed verb/register offsets for output endpoint, input endpoint, and root-function codec controls. These include converter format/stream/digital controls, pin widget/unsolicited/pin-sense/configuration controls, audio descriptors, channel allocation, multichannel controls, HBR, sink info, codec channel-status overrides, LPIB snapshots, and root function parameters.
- `azendpoint_descriptorind` and `azendpoint_sinkinfoind` provide secondary indexed tables for audio descriptors and sink information. Descriptor indices run `AUDIO_DESCRIPTOR0` through `13`; sink info includes manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `17`.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind` define channel-indexed CRC result offsets for channels `0` through `7`.
- `azf0stream0_streamind` through `azf0stream15_streamind` define repeated F0 stream indexed latency/FIFO counters: FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count. All stream blocks share the same `0x0000` through `0x0004` offset layout.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` define repeated F0 output endpoint indexed offsets. Each endpoint maps the same converter, pin, audio descriptor, sink-info, multichannel, codec channel-status override, LPIB, coding/format-change, wireless display, remote keepalive, and audio interrupt-status offsets.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` define repeated F0 input endpoint indexed offsets. Each input endpoint maps input converter controls at `0x0001` through `0x0006`, input pin parameters/controls, multichannel enable registers, HBR, channel allocation, hot-plug and unsolicited-response controls, configuration default, LPIB snapshots, input status, and infoframe at `0x0068`.

## Control Flow

There is no runtime control flow. Compilation behavior is limited to C preprocessor macro substitution and the final include-guard close. The direct `reg...` macros are intended to be combined with their `_BASE_IDX` value by AMD display register-list helpers. The indexed `ix...` macros are raw per-index register offsets and depend on caller-side indexed-register access paths.

Address-block and base-address comments are generated metadata for readers and tooling; they do not affect preprocessing.

## State And Invariants

- The chunk defines immutable constants only. It creates no mutable state, lock state, allocation, or initialization order.
- Direct DCN/HDA `reg...` macros appear in value/base-index pairs. Correct absolute register construction depends on external code adding the appropriate `ctx->dcn_reg_offsets[base_idx]` value, as shown by DCN321 resource helper macros elsewhere in the tree.
- HPO DP stream/link/DPHY direct registers in this range consistently use `_BASE_IDX 2`, while HDA controller/stream registers use `_BASE_IDX 0` for the main HDA window and `_BASE_IDX 1` for alias registers.
- Indexed `ix...` Azalia, VGA, endpoint, stream, descriptor, sink-info, and CRC macros do not have `_BASE_IDX` companions. Their small values are local indexes within an indirect register namespace, not globally unique MMIO offsets.
- Repeated endpoint and input endpoint blocks preserve suffix-to-offset invariants across endpoint numbers. For example, each output endpoint has `...HOT_PLUG_CONTROL` at `0x0054` and `...AUDIO_FORMAT_CHANGED_INT_STATUS` at `0x006e`; each input endpoint has `...CHANNEL_STREAM_ID` at `0x0003`, `...HOT_PLUG_CONTROL` at `0x0054`, and `...INFOFRAME` at `0x0068`.
- The final `#endif` closes the include guard opened earlier in `dcn_3_2_1_offset.h`.

## Dependencies

- The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` together with `dcn_3_2_1_sh_mask.h`. That resource code provides register-list macros such as `SR`, `SR_ARR`, `SRI`, and `SRI_ARR` that combine offset macros with base indices.
- Field-level access depends on the companion generated shift/mask header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_sh_mask.h`. This chunk provides offsets only, not bit positions, masks, reset values, access permissions, or side-effect semantics.
- The HPO DP definitions are consumed by display stream encoder, link encoder, and DPHY-related code through DCN register structures initialized from generated offset names. The exact set used at runtime is outside this header.
- The Azalia/HDA definitions depend on AMD display audio infrastructure and HDA/codec command paths to select the correct direct or indexed address space before using these constants.
- Several Azalia enum meanings are represented in other generated headers, such as broader SoC enum headers. This offset chunk only binds symbolic names to numeric locations.

## Risks And Edge Cases

- The range starts mid-block at the `VPG9` MPEG info tail. A merged per-file report must recover the `VPG9` address block comment and preceding packet/status offsets from the prior chunk.
- The same offset values repeat heavily across endpoint, input endpoint, stream, CRC, descriptor, and VGA indexed namespaces. Treating the numeric offset alone as unique would be incorrect.
- Manual edits are high risk because macro names encode block number, endpoint number, register group, and register suffix. A typo in one digit can still compile while silently targeting the wrong generated register constant.
- The HDA controller section intentionally contains multiple symbolic names with the same direct offset, such as CORB/RIRB subregisters and immediate-command aliases. These are field/view aliases rather than duplicate definitions to collapse.
- Output endpoint and input endpoint layouts look similar but are not interchangeable. Output endpoints include audio descriptors, sink info, codec channel-status overrides, wireless display, remote keepalive, and audio interrupt status; input endpoints instead expose input status and infoframe-focused offsets.
- The generated `base address: 0x0` comments on indexed blocks can be misleading if read as absolute MMIO addresses. Correct access requires the selected indexed-register aperture or codec node context.
- Since this is generated hardware metadata, local C compilation will not validate that offsets match silicon documentation. Incorrect values can produce display/audio failures only on affected hardware paths.

## Unresolved Cross-Chunk References

- The beginning of the `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec` block is in the previous chunk, including its address-block comment and non-MPEG VPG offsets.
- The include guard opening, license/header material, and earlier DCN/HPO stream encoder blocks are outside this range.
- Bit-level definitions for all registers in this chunk are external to this offset header, primarily in the matching `dcn_3_2_1_sh_mask.h`.
- Runtime call sites and register-structure declarations that determine which of these generated constants are actively used are outside this chunk.
- There is no following source chunk for this file content visible after line 14596; this chunk closes the header.

