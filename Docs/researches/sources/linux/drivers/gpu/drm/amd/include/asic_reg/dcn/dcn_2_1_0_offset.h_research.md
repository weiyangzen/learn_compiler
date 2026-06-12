# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c4874565dedd_0001: lines 1-2688
- chunk_f6739a59c021_0002: lines 2689-5237
- chunk_31264d7a4824_0003: lines 5238-7886
- chunk_37a98fc1e68e_0004: lines 7887-10419
- chunk_687046943177_0005: lines 10420-13062
- chunk_e11e384de5aa_0006: lines 13063-13875

## Synthesized Findings

### chunk_c4874565dedd_0001 lines 1-2688

# Chunk Research: chunk_c4874565dedd_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 1-2688

## Scope

This chunk is the opening portion of AMD DCN 2.1.0 register offset data for the Linux DRM display driver. It contains the license, include guard start, and generated preprocessor constants for MMIO register offsets and their segment selector indices. The range covers early VGA, DCCG, DMU/DMCU/IHC interrupt, writeback, MCIF writeback, MMHUBBUB, HDA/Azalia audio, DCHUBBUB, and HUBP/HUBPREQ/HUBPRET/CURSOR instances 0 and 1 through `mmCURSOR0_1_DMDATA_SW_CNTL`.

This is not executable logic. Its public surface is a large set of `#define` constants used by display resource, IRQ, GPIO, DMUB, hubbub, hubp, DCCG, DMCU, audio, and writeback code to calculate register addresses.

## APIs And Entry Points

- Header guard API: `_dcn_2_1_0_OFFSET_HEADER` starts at the top of this file and is closed in a later chunk.
- Register offset macros use the pattern `mm<REGISTER_NAME>`, for example `mmVGA_MEM_WRITE_PAGE_ADDR`, `mmDCCG_GATE_DISABLE_CNTL`, `mmDMCU_CTRL`, `mmAZALIA_AUDIO_DTO`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `mmHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `mmCURSOR0_1_CURSOR_CONTROL`.
- Segment selector macros use the paired pattern `mm<REGISTER_NAME>_BASE_IDX`. Consumers combine `BASE(mm..._BASE_IDX) + mm...` to form the final MMIO offset.
- This chunk defines 1,189 value macros and 1,188 `_BASE_IDX` macros. The count is intentionally uneven because line 2688 defines `mmCURSOR0_1_DMDATA_SW_CNTL`, while its paired `_BASE_IDX` is on line 2689 outside this chunk.
- Address block comments group register families by generated hardware block names and base addresses, including `dce_dc_mmhubbub_vga_dispdec`, `dce_dc_dccg_dccg_dispdec`, `dce_dc_dmu_dmcu_dispdec`, `dce_dc_wb0_dispdec_*`, `dce_dc_hda_*`, `dce_dc_dchubbub_*`, and `dce_dc_dcbubp[0..1]_dispdec_*`.

## Register Families Covered

- Lines 26-147: VGA legacy aperture and VGA display decode registers, including page address registers, CRTC/SEQ/DAC/ATTR aliases, render control, mode control, memory base, interrupt/status, pipe VGA controls, and source selection.
- Lines 150-317: DCCG and DCCG DFS offsets for pixel clock resync, DP DTO, reference/disp/soc/sym clock gating, GTC, DSC/DPP clock DTOs, audio DTOs, OTG pixel-rate controls, vsync latch/counter controls, and `DENTIST_DISPCLK_CNTL`.
- Lines 320-550: DC perfmon instances 0, 1, and 2 plus PLL reserved slots, RBBMIF status/timeout registers, display power-gating domain controls, and DMU miscellaneous clock/memory/interrupt controls.
- Lines 568-702: DMCU firmware, RAM, mailbox, event, interrupt, performance-monitor interrupt, DPRX interrupt, and continuation registers.
- Lines 704-826: IHC/GPU timer and display interrupt status/destination registers, including many `DISP_INTERRUPT_STATUS_CONTINUE*` registers and destination routing for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, and OPTC interrupts.
- Lines 828-1062: Writeback converter/scaler/perfmon and MCIF writeback instance 0 offsets, covering CNV mode/viewport/format, WBSCL scaler filters and CRC/debug controls, `DC_PERFMON3`, and `MCIF_WB0` buffer status/address/watermark/security/size registers.
- Lines 1064-1236: MCIF writeback instance 1, MMHUBBUB control/status, VGAIF, and MMHUBBUB perfmon instance 4 offsets.
- Lines 1238-1648: HDA/Azalia stream, endpoint, controller, codec root, additional stream 8-15, and input endpoint offsets. These include stream index/data windows, controller clock/audio DMA/CRC/memory-power controls, codec parameter/control registers, and audio port connectivity registers.
- Lines 1650-2130: DCHUBBUB SDPIF, return path, core hubbub, perfmon instance 6, VMRQ/VM context, default address, and VM fault offsets. This includes framebuffer/AGP/local HBM aperture registers, DCC configuration, watermark controls, arbitration, compressed-buffer, SDP, request limit, VM context 0-15 page table fields, and fault reporting.
- Lines 2132-2688: DCBUBP/HUBP instance 0 and 1 offsets. Instance 0 includes HUBP, HUBPREQ, HUBPRET, cursor, and perfmon 7. Instance 1 includes HUBP, HUBPREQ, HUBPRET, and the start of cursor 0 offsets through `mmCURSOR0_1_DMDATA_SW_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. All behavior occurs during C preprocessing:

1. Consumers include `dcn_2_1_0_offset.h` together with `dcn_2_1_0_sh_mask.h` and `renoir_ip_offset.h`.
2. Consumer macros such as `REG_OFFSET(reg_name)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, `SRII(reg_name, block, id)`, and `REG(reg_name)` paste tokens to refer to `mm...` and `mm..._BASE_IDX`.
3. `BASE()` expands the `_BASE_IDX` segment selector into a Renoir DCN base segment, usually `DMU_BASE__INST0_SEG<idx>`.
4. The final register address is compiled as a constant expression, typically `BASE(mmREGISTER_BASE_IDX) + mmREGISTER`.

Because the data is macro-only, a missing or mismatched offset macro fails at compile time in the consumer that token-pastes the name.

## State And Data Flow

- The main state encoded here is the generated DCN 2.1.0 MMIO map: each `mm...` macro is an offset within a segment, and each `_BASE_IDX` macro selects which segment base to add.
- Base index values visible in this range are primarily `0`, `1`, and `2`.
  - `0` appears on early VGA memory page address registers.
  - `1` appears on VGA/DCCG display decode offsets.
  - `2` dominates DMCU, writeback, MMHUBBUB, audio, DCHUBBUB, and HUBP-family blocks.
- Some generated comments include hardware block base addresses such as `0x0`, `0x30`, `0x100`, `0x370`, `0x8e8`, `0xd48`, `0xde8`, `0x1534`, `0x1a74`, and `0x1de4`. The macro values themselves are normalized offsets used with the segment base index rather than direct standalone physical addresses.
- Register instance families are encoded in macro names rather than arrays. Examples include `DC_PERFMON0` through `DC_PERFMON8` in this chunk, `MCIF_WB0` and `MCIF_WB1`, `AZF0STREAM0` through `AZF0STREAM15`, VM contexts `0` through `15`, and HUBP/HUBPREQ/HUBPRET/CURSOR instances `0` and `1`.
- Bitfield state is not defined here. Field masks and shifts are provided by `dcn_2_1_0_sh_mask.h`; this file only supplies address offsets and segment selectors.

## Dependencies

- Direct sibling dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h` supplies field masks/shifts for the same register names.
- Segment-base dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/renoir_ip_offset.h` supplies `DMU_BASE__INST0_SEG*` definitions consumed by `BASE()` wrappers in DCN 2.1 users.
- Known consumers include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`, which builds `dmub_srv_dcn21_regs` with `REG_OFFSET(reg)`.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`, which constructs resource register tables with `SR`, `SRI`, `SRII`, `DCCG_SRII`, and related token-pasting macros.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`, which includes these offsets alongside interrupt source mappings and masks.
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c` and `hw_translate_dcn21.c`, which translate GPIO/HPD/DDC register names into concrete offsets.
- Higher-level register-list macros in DC display headers depend on these exact names, including DCCG, DMCU, DWB/WBSCL/CNV, MCIF writeback, HUBBUB, HUBP, and cursor register-list families.
- This chunk mirrors patterns from adjacent ASIC-generation offset headers such as `dcn_2_0_0_offset.h`, `dcn_2_0_1_offset.h`, and later `dcn_3_*_offset.h`, so naming consistency across generations is part of the effective API.

## Risks And Edge Cases

- This is generated hardware data. Manual edits are risky because the canonical source is likely an ASIC register database; regeneration may overwrite local changes or reveal drift across related offset/sh-mask headers.
- Register address computation depends on the pair `mmREGISTER` and `mmREGISTER_BASE_IDX`. A correct offset with the wrong base index silently points consumers at the wrong MMIO address.
- Token-pasting consumers provide little type safety. Renaming or deleting a macro generally causes compile failures, but swapping values or base indices can compile and produce display, audio, interrupt, or power-management failures at runtime.
- Duplicate numeric offsets are intentional in legacy VGA indexed/data windows and aliases, for example CRTC/data, sequencer/data, DAC/index, and attribute/general registers share offsets. Treating duplicate values as accidental duplicates would be unsafe.
- Generated address-block comments and macro values use different coordinate systems: comments preserve hardware-block base metadata, while macros are offsets plus base-index selectors. Consumers should not add the comment base address again.
- Several functional areas are safety-sensitive for display operation: VM page table/fault registers, surface addresses and metadata addresses, cursor DMA metadata, interrupt status/destination registers, DMCU/DMCUB communication, and memory power controls.
- This chunk ends in the middle of the `dce_dc_dcbubp1_dispdec_cursor0_dispdec` block. Any automated consumer that processes only this chunk sees an incomplete cursor register family.

## Unresolved Cross-Chunk References

- The `_BASE_IDX` pair for line 2688, `mmCURSOR0_1_DMDATA_SW_CNTL_BASE_IDX`, is on line 2689 in the next chunk. Consumers cannot compute `REG(CURSOR0_1_DMDATA_SW_CNTL)` from this chunk alone.
- `mmCURSOR0_1_DMDATA_SW_DATA` and the following `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec` block begin after this range.
- The header guard closing `#endif` is outside this chunk.
- Additional HUBP/HUBPREQ/HUBPRET/CURSOR instances beyond instance 1, their perfmon blocks, and later DCN display blocks continue in later chunks.
- Field meanings for every register named here are unresolved in this file and must be read from `dcn_2_1_0_sh_mask.h` or higher-level block headers.
- Final behavioral interpretation requires consumer chunks that map these macros into register tables and driver operations, especially `dcn21_resource.c`, `dmub_dcn21.c`, GPIO translation/factory code, IRQ service code, and the relevant hubbub/hubp/dccg/dmcu/writeback headers.


### chunk_f6739a59c021_0002 lines 2689-5237

# Chunk Research: chunk_f6739a59c021_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 2689-5237

## Scope and Format

This chunk is a generated-style AMD DCN 2.1 register offset header segment. It contains C preprocessor constants, not executable code. Each hardware register has a `#define mm...` macro for the register offset and a companion `#define mm..._BASE_IDX` macro selecting the register base aperture. In this range every visible base index is `2`.

The chunk starts inside the previous `CURSOR0_1` address block with only `mmCURSOR0_1_DMDATA_SW_CNTL_BASE_IDX`, `mmCURSOR0_1_DMDATA_SW_DATA`, and `mmCURSOR0_1_DMDATA_SW_DATA_BASE_IDX` visible. It then covers complete HUBP2/HUBP3 blocks, DPP0/DPP1/DPP2 blocks, and the beginning of DPP3. The chunk ends mid-`dce_dc_dpp3_dispdec_cm_dispdec`, after `mmCM3_CM_DGAM_RAMA_END_CNTL2_B_BASE_IDX`; the rest of the CM3 color-management register map continues in the next chunk.

## API Surface

The API surface is the macro namespace exported by this header for AMDGPU display code. Consumers include other DCN register-list headers and C code that uses these symbolic names with register access helpers. The visible macro families are:

- Residual `CURSOR0_1` DMDATA software-control/data offsets from the previous block.
- HUBP performance monitors: `mmDC_PERFMON8_*`, `mmDC_PERFMON9_*`, and `mmDC_PERFMON10_*` for HUBP1, HUBP2, and HUBP3 related perf-counter control, state, counter-value, high, and low registers.
- HUBP2 and HUBP3 surface setup: `mmHUBP2_*` and `mmHUBP3_*` define surface config, address/tiling config, primary and secondary viewport starts/dimensions, request-size config, HUBP control, clock control, VMPG config, debug registers, and DCFCLK/DPPCLK measurement windows.
- HUBPREQ2 and HUBPREQ3 request programming: pitch, VMID, primary/secondary luma and chroma surface addresses, metadata addresses, surface control, flip control, flip interrupt, in-use tracking, earliest-in-use tracking, TTU/QoS registers, VM aperture and L1 TLB control, blank offsets, destination dimensions, prefetch settings, vblank/flip/nominal timing parameters, per-line delivery, cursor settings, reference-to-pixel frequency, DRQ limit, and memory power controls/status.
- HUBPRET2 and HUBPRET3 return/readline registers: control, memory power, read-line controls, interrupt, read-line value, and status.
- `CURSOR0_2` and `CURSOR0_3` cursor registers: cursor control, surface address low/high, size, position, hot spot, stereo, destination offset, cursor memory power, DMDATA address/control/QoS/status, and DMDATA software access.
- DPP top blocks for DPP0 through DPP3: `mmDPP_TOPn_DPP_CONTROL`, soft reset, CRC values/control, and host read control.
- CNVC config blocks for DPP0 through DPP3: surface pixel format, format control, fixed-point conversion bias/scale per color channel, color-keyer control and channel values, and alpha 2-bit LUT.
- CNVC cursor blocks for DPP0 through DPP3: cursor0 control, two cursor colors, and FP scale/bias.
- DSCL scaler blocks for DPP0 through DPP3: coefficient RAM selection/data, scaler mode/taps, DSCL control, 2-tap/manual replication, horizontal/vertical ratios and init values including chroma variants, black offset, update/autocal, overscan, OTG blanking, RECOUT/MPC dimensions, line-buffer format and memory control/status, OBUF control, and OBUF memory power control.
- CM color-management blocks for DPP0 through DPP2, plus the start of DPP3 CM: CSC and gamut-remap matrices, bias registers, degamma LUT and RAM A/B piecewise controls, blend gamma LUT and RAM A/B controls, HDR multiplier, CM memory power controls/status, dealpha and coefficient format, shaper LUT and RAM A/B controls, 3D LUT control/data/output normalization and offsets, and CM debug index/data.
- DPP performance monitors: `mmDC_PERFMON11_*`, `mmDC_PERFMON12_*`, and `mmDC_PERFMON13_*` for DPP0, DPP1, and DPP2.

## Control Flow

There is no runtime control flow in this chunk. Its effective compile-time flow is macro substitution:

1. Driver code includes DCN ASIC register headers.
2. Register-list macros elsewhere refer to symbolic names such as `mmHUBPREQ2_DCSURF_PRIMARY_SURFACE_ADDRESS` or `mmCM1_CM_3DLUT_DATA`.
3. The preprocessor substitutes the numeric offset and companion base index.
4. AMDGPU register access helpers combine the base index and offset with the selected ASIC register aperture.
5. Runtime code performs MMIO reads/writes against the resulting address.

Ordering is still important for maintainability and generation parity. Blocks are laid out by addressBlock comments and repeated hardware instances: HUBP/HUBPREQ/HUBPRET/CURSOR for pipe instances 2 and 3, then DPP sub-blocks for instances 0 through 3. Within each block, offsets generally increase monotonically with deliberate gaps where reserved or absent registers are not defined.

## State and Hardware Contracts

The persistent state encoded here is a hardware register map. Each macro binds a stable symbolic register name to a numeric offset for DCN 2.1. The `_BASE_IDX` companion is part of the same contract; every visible register in this range maps to base index `2`, even when the addressBlock comment reports different logical base addresses.

The HUBP/HUBPREQ/HUBPRET/cursor macros describe per-pipe display memory fetch state: surface addresses, metadata addresses, viewport geometry, tiling, VM aperture/TLB controls, timing and prefetch parameters, flip state, cursor/DMDATA state, and memory power state. These offsets are consumed by plane programming, page flips, cursor updates, watermarks, VM setup, and power-management paths.

The DPP macros describe per-pipe pixel processing state. DPP top controls cover enable/reset/CRC/host-read state. CNVC controls describe format conversion and color keying. DSCL controls describe scaling ratios, taps, overscan, line-buffer, output-buffer, and memory power state. CM controls describe color-space conversion, gamut remap, degamma, blend gamma, shaper LUTs, 3D LUTs, HDR multiplier, debug access, and related memory power state. The repeated DPP0/DPP1/DPP2/DPP3 naming pattern implies that driver tables can index equivalent registers across hardware instances.

Performance-monitor macros expose state for DC perf counters associated with HUBP and DPP blocks. These register names provide counter configuration, current count, state, and high/low value access, but the event meanings and bitfields are not defined in this offset header.

## Dependencies

This header depends on the wider AMDGPU DCN register-header set:

- Matching shift/mask headers define the bitfields for the same register names; this offset file only provides addresses.
- Register-list and block-construction headers in the DCN driver are expected to assemble per-instance tables from these `mm...` names and `_BASE_IDX` companions.
- AMDGPU MMIO helper code depends on the base-index convention to translate these offsets into the correct register aperture.
- The generated addressBlock comments imply an upstream ASIC register database; preserving generated names and ordering is important if the file is regenerated.
- Runtime users depend on display pipeline concepts outside this chunk: HUBP fetch, HUBPREQ request scheduling, HUBPRET return/readline handling, cursor/DMDATA, DPP top, CNVC, DSCL, CM, and DC perfmon.

## Risks

The main risk is silent hardware misprogramming from an incorrect offset or base index. A one-value change can redirect a write from one display register to another, causing visible corruption, failed flips, bad scaling/color output, cursor failures, MMIO readback mismatches, hangs, or power-management regressions.

The repeated instance pattern creates copy/paste and generation risks. HUBP2 and HUBP3, and DPP0 through DPP3, have nearly identical register families with different offsets. Accidentally using the wrong instance suffix or carrying an offset from a neighboring instance would compile cleanly but program the wrong pipe.

Partial chunk boundaries are a documentation and review risk. The range starts after the `CURSOR0_1` block began and ends before the `CM3` block completes. Any whole-block reasoning for those two blocks requires adjacent chunks.

Offset gaps should not be normalized away. The visible numeric sequences intentionally skip addresses in several blocks, likely for reserved or unsupported registers. Tools or manual edits that assume dense sequences may introduce nonexistent register macros.

This file does not expose bit widths, access permissions, reset values, side effects, or required programming order. Those details must be resolved from corresponding mask/shift headers, hardware documentation, or driver code before making behavioral claims.

## Unresolved Cross-Chunk References

Earlier chunks are needed to see the start of `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, including the addressBlock comment and preceding `CURSOR0_1` cursor and DMDATA registers that this chunk only finishes.

Later chunks are needed to finish `dce_dc_dpp3_dispdec_cm_dispdec`. This chunk stops during the `CM3_CM_DGAM_RAMA_*` sequence, before the remaining DGAM RAMA/RAMB regions, blend gamma, shaper, 3D LUT, memory power, debug, and likely DPP3 perfmon definitions.

Whole-file context is required to verify that all repeated instance families are complete across HUBP0/HUBP1 and DPP4/DPP5 or other DCN blocks, and to connect these offsets to the matching shift/mask definitions used by register programming code.


### chunk_31264d7a4824_0003 lines 5238-7886

# Chunk Research: chunk_31264d7a4824_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 5238-7886

## Scope

This chunk is a middle slice of the generated DCN 2.1.0 register-offset header for AMD display hardware. It contains preprocessor definitions only: each hardware register symbol has an offset macro and a paired `_BASE_IDX` macro used by display code to calculate the final MMIO address.

The requested range starts inside the `CM3` color-management register block and ends inside the `ODM3` OPTC input block. It covers 2,398 `#define` lines: 1,199 register-offset macros and 1,199 paired base-index macros. The visible register offset range is `0x1184` through `0x1aff`; all visible `_BASE_IDX` values are `2`.

## APIs And Data Defined

- The chunk defines C preprocessor symbols, not functions or types. There is no standalone C API, but the symbols are consumed as register-table inputs by DCN 2.1 display code.
- `mmCM3_*` continues color-management block 3: degamma RAM A/B tail entries, blend gamma RAM A/B, HDR multiplier, memory power controls/status, shaper LUT/RAM, 3D LUT controls/data, and CM debug index/data.
- `mmDC_PERFMON14_*`, `mmDC_PERFMON15_*`, and `mmDC_PERFMON16_*` define display performance-counter register groups for DPP3, MPC, and OPP-related blocks.
- `mmMPCC0_*` through `mmMPCC7_*` define per-compositor-pipe control, alpha, gain, background, status, and memory-power registers.
- `mmMPC_*`, `mmADR_*`, `mmCFG_*`, and `mmCUR_*` define global MPC clock/reset/CRC/perfmon/vupdate-lock/out-mux/denorm registers.
- `mmMPCC_OGAM0_*` through `mmMPCC_OGAM7_*` define output-gamma register sets for eight MPCC instances, including LUT index/data/control, RAM A/B start/slope/end/region registers, memory power, and test debug.
- `mmMPC_OUT*_CSC_*` and `mmMPC_OUT_CSC_COEF_FORMAT` define MPC output color-space-conversion coefficient and mode registers for outputs 0-3.
- `mmBL1_PWM_*` defines ABM/backlight PWM ambient-light and lock registers for ABM instance 0.
- `mmFMT0_*` through `mmFMT5_*`, `mmDPG0_*` through `mmDPG5_*`, `mmOPPBUF0_*` through `mmOPPBUF5_*`, `mmOPP_PIPE0_*` through `mmOPP_PIPE5_*`, and `mmOPP_PIPE_CRC0_*` through `mmOPP_PIPE_CRC5_*` define output-pixel-processor format, display-pattern-generator, buffer, pipe-control, and CRC registers for six OPP instances.
- `mmOPP_TOP_CLK_CONTROL` defines the OPP top-level clock-control register.
- `mmDSCRM0_*` through `mmDSCRM5_*` define DSC forward-config registers for six OPP-side DSCRM instances.
- `mmODM0_*`, `mmODM1_*`, `mmODM2_*`, and the beginning of `mmODM3_*` define OPTC input/ODM data-source, format, bytes-per-pixel, width, clock, memory-config, and spare-register offsets. The `ODM3` block is incomplete in this chunk.

## Control Flow

There is no executable control flow in this range. Runtime use happens indirectly through macro expansion in display driver code:

- DCN 2.1 resource setup includes this header with `dcn_2_1_0_sh_mask.h`.
- Register-list macros such as `SRI`, `SRII`, and `SR` compute register addresses as `BASE(mm..._BASE_IDX) + mm...`.
- `dcn21_resource.c` instantiates arrays such as OPP register tables with `OPP_REG_LIST_DCN20(id)`, which depends on the visible `FMT*`, `DPG*`, `OPPBUF*`, and `OPP_PIPE*` offset macros.
- MPC code uses register-list macros such as `MPC_REG_LIST_DCN2_0`, `MPC_OUT_MUX_REG_LIST_DCN2_0`, and `MPC_DBG_REG_LIST_DCN2_0`, which depend on visible `MPCC*`, `MPCC_OGAM*`, `MPC_OUT*`, and `MPC_OCSC_TEST_DEBUG_*` definitions.
- At runtime, the initialized register tables guide MMIO reads/writes for color processing, blending/composition, OPP formatting, CRC/performance counters, backlight/ABM, DSC routing, and ODM input configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its macro values become constants embedded into compiled DCN 2.1 display code. If a consumer references one of these macros, the final register address is derived from the offset plus the segment selected by `_BASE_IDX`.
- Hardware state affected by consumers includes color LUT programming, gamma/shaper/3D LUT state, MPCC composition and alpha/gain state, MPC output mux and color conversion, OPP formatter/dither/clamp/420/422 state, test pattern generation, CRC capture, performance counters, ABM PWM state, DSC forwarding, and ODM input configuration.
- All paired base-index values in this chunk are `2`, so consumers assume these registers live in the DCN segment selected by `BASE(2)`/`DMU_BASE__INST0_SEG2` in the DCN 2.1 address calculation path.

## Dependencies

- The header depends on the broader generated register map convention where every `mmREGISTER` offset must have a matching `mmREGISTER_BASE_IDX`.
- Consumers include at least `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`, DCN 2.1 GPIO translation/factory code, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`.
- Bit-field masks and shifts are not defined here; they are provided by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`.
- Address calculation depends on base-address data such as `renoir_ip_offset.h` and the `BASE`, `SRI`, `SRII`, `SRIR`, and related macros in DCN resource/IRQ/DMUB code.
- Higher-level hardware object headers bind these symbols into typed register tables, especially OPP headers under `display/dc/opp/`, MPC headers under `display/dc/mpc/`, and OPTC/ODM-related resource code outside this chunk.

## Risks And Invariants

- The source appears generated. Manual edits are high risk because consumers rely on exact spelling patterns such as `mm` + block + instance + register name + `_BASE_IDX`.
- Register/base-index pairs must remain aligned one-to-one. Missing or mismatched `_BASE_IDX` macros would break macro expansion or compute an address in the wrong segment.
- Instance numbering is structurally important. MPCC and MPCC_OGAM cover instances 0-7, while OPP/FMT/DPG/OPPBUF/pipe/DSCRM cover instances 0-5 in this visible range; changing counts or instance order would desynchronize resource-table construction.
- The chunk contains repeated register families with predictable per-instance offsets. Copy/paste or generator errors in one instance can silently redirect MMIO to the wrong hardware register while still compiling.
- The `MPC_OCSC_TEST_DEBUG_DATA` pair appears in reverse order relative to most pairs: `_BASE_IDX` is defined before the offset macro. This is still valid for preprocessing, but any parser that assumes offset then base-index ordering may mis-handle it.
- Offset values are DCN-version-specific. Similar symbol names exist in other DCN/DCE headers with different offsets or base indices, so including the wrong generation's header would compile but target different hardware.

## Unresolved Cross-Chunk References

- The `CM3` block begins before line 5238; the degamma control, LUT index/data/write-enable, and blue-channel RAM A end entries immediately preceding this chunk are outside the requested range.
- The `ODM3` block continues after line 7886 with `OPTC_MEMORY_CONFIG`, `OPTC_INPUT_SPARE_REGISTER`, and later ODM instances. This chunk therefore does not show the complete ODM register family.
- The bit meanings for all visible registers are unresolved here and must be read from `dcn_2_1_0_sh_mask.h` and hardware object mask/shift lists.
- The final MMIO addresses are not derivable from this chunk alone because the segment base selected by `_BASE_IDX == 2` is defined in IP-offset/base headers and resource macros outside this range.
- Runtime sequencing rules, locking requirements, and valid programming values for CM, MPC/MPCC, OPP, DSCRM, and ODM registers are implemented in display core code outside this generated offset header.


### chunk_37a98fc1e68e_0004 lines 7887-10419

# Chunk Research: chunk_37a98fc1e68e_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 7887-10419

## Scope

This chunk is a generated AMD DCN 2.1 register offset header segment. It contains preprocessor constants only: one `mm...` macro for each MMIO register offset and, normally, a paired `mm..._BASE_IDX` macro selecting the MMIO base segment used by display register access helpers. There are no functions, structs, enums, executable branches, or in-file initialization side effects.

Within this range there are 2,421 `#define` lines: 1,211 register offset macros and 1,210 base-index macros. All base-index values visible in this chunk are `2`. The apparent one-macro imbalance is because the chunk starts at `mmODM3_OPTC_MEMORY_CONFIG`; its preceding ODM3 definitions and one paired context line are in the previous chunk.

## APIs And Exposed Constants

The exposed API is the macro namespace consumed by AMD display code after including `dcn/dcn_2_1_0_offset.h`. Local consumers found in the tree include DCN 2.1 resource, IRQ, GPIO translation/factory, and DMUB code. Register access macros in files such as `drivers/gpu/drm/amd/display/dc/dm_services.h` and `drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c` use these constants by token-pasting register names and adding `DCE_BASE.instance[0].segment[reg##_BASE_IDX]`.

Main macro groups in this chunk:

- Partial ODM3 tail at lines 7887-7890: `mmODM3_OPTC_MEMORY_CONFIG` and `mmODM3_OPTC_INPUT_SPARE_REGISTER`.
- Complete ODM4 and ODM5 OPTC input blocks at lines 7893-7930: data source, data format, bytes per pixel, width, input clock, memory config, and spare register offsets.
- OTG0 through OTG5 timing-generator blocks at lines 7933-9214. Each instance has 105 register offsets with matching suffixes.
- OPTC miscellaneous and perf-monitor blocks at lines 9217-9256: DWB source select, GSL source select, global control/status fields, `OPTC_INPUT_MUX_CONTROL`, spare register, and `DC_PERFMON17_*`.
- DIO I2C and DIO miscellaneous blocks at lines 9259-9364: DDC/I2C control, arbitration, interrupt, status, speed/setup, transactions, scratch registers, memory power, clock, reset, PSP/generic interrupt registers.
- HPD0 through HPD4 blocks at lines 9367-9434. Each has status, control, RX interrupt timer, filter, and toggle filter offsets.
- DIO perf-monitor block at lines 9437-9456: `DC_PERFMON18_*`.
- DP AUX0 through AUX4 blocks at lines 9459-9666. Each has AUX control, software control/status/data, link-service status/data, DPHY TX/RX controls/status, GTC sync controls/status, and PHY wake control.
- DIG0 and DIG1 encoder blocks at lines 9669-9846 and 9999-10176. These include HDMI, AFMT audio/infoframe/generic-packet, TMDS, lane, backend, and disable controls.
- DP0 and DP1 main-link blocks at lines 9849-9996 and 10179-10326. These include link control, pixel format, MSA/MSO, video stream, DPHY training/scrambling/CRC, secondary data packets, MSE/SAT, DSC, metadata, and ALPM registers.
- Partial DIG2 block at lines 10329-10419. This chunk includes its front-end, HDMI packet/control/status, AFMT ISRC/MPEG/generic registers through `mmDIG2_HDMI_GENERIC_PACKET_CONTROL1`; the rest of DIG2 continues in the next chunk.

## Control Flow

There is no runtime control flow in this range. The effective control flow is compile-time symbol resolution:

1. A DCN 2.1 source file includes this header.
2. Higher-level register-list macros or direct `REG_READ`/`REG_WRITE` style helpers reference a macro such as `mmOTG0_OTG_H_TOTAL`.
3. The helper also references the paired base macro such as `mmOTG0_OTG_H_TOTAL_BASE_IDX`.
4. The final MMIO address is calculated by combining the register offset, the display base segment selected by `_BASE_IDX`, and any instance offset required by the caller.

The repeated OTG, AUX, HPD, DIG, and DP blocks imply driver control flow outside this header: call sites select an instance and then use the same register suffix pattern for that instance. This header only supplies the per-instance concrete addresses.

## State Model

The chunk does not allocate or mutate software state. It defines symbolic addresses for hardware state in DCN 2.1 display blocks:

- ODM/OPTC input state for output data muxing and formatting.
- OTG timing state for horizontal/vertical totals, blanking, sync, triggers, stereo, frame counters, update locks, CRC windows/results, global sync lock, dynamic refresh rate, request control, DSC start, pipe update status, and spare state.
- DIO I2C/AUX/HPD state for display detection, DDC/EDID, AUX transactions, interrupts, hotplug filtering, PHY wake, and GTC sync status.
- DIG/HDMI/AFMT/TMDS state for digital encoder setup, HDMI infoframes and audio packets, generic metadata packets, CRC/ramp/audio status, backend enable, lane enable, and forced disable.
- DP main-link state for link framing, training pattern selection, DPHY symbols/scrambling/CRC, MSA timing, multi-stream transport scheduling/allocation, DSC, metadata, and panel self-refresh/ALPM control.
- Perf-monitor state for OPTC and DIO display performance counters.

Because these are MMIO offsets, correctness depends on the matching ASIC generation and the correct base segment array. A macro value is not a self-contained physical address.

## Dependencies

Direct compile-time dependencies are minimal: this header uses only `#define` directives and does not include other files in this chunk.

External dependencies visible from usage patterns:

- AMD display register access infrastructure, especially `DCE_BASE.instance[0].segment[...]` and macros that combine `mm...` with `mm..._BASE_IDX`.
- DCN 2.1-specific drivers that include this file, including resource construction, IRQ service, GPIO translation/factory, and DMUB support.
- Companion generated headers for the same ASIC generation, especially mask/shift headers, which give bitfield meanings for the register offsets defined here.
- Adjacent DCN generation offset headers. Names are often shared across DCN 1.x, 2.x, and 3.x, but offsets and block availability can differ, so consumers must include the generation-correct header.

## Address-Block Inventory

Important address blocks and ranges visible in this chunk:

- `dce_dc_optc_odm4_dispdec`, base `0x100`, lines 7895-7909, 8 registers, `0x1b0a`-`0x1b11`.
- `dce_dc_optc_odm5_dispdec`, base `0x140`, lines 7915-7929, 8 registers, `0x1b1a`-`0x1b21`.
- `dce_dc_optc_otg0_dispdec` through `dce_dc_optc_otg5_dispdec`, bases `0x0`, `0x200`, `0x400`, `0x600`, `0x800`, `0xa00`, each 105 registers.
- `dce_dc_optc_optc_misc_dispdec`, base `0x0`, lines 9219-9233, 8 registers.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`, base `0x79a8`, lines 9239-9255, 9 registers.
- `dce_dc_dio_dout_i2c_dispdec`, base `0x0`, lines 9261-9311, 26 registers.
- `dce_dc_dio_dio_misc_dispdec`, base `0x0`, lines 9317-9363, 24 registers.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`, bases `0x0`, `0x20`, `0x40`, `0x60`, `0x80`, each 5 registers.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`, base `0x7d10`, lines 9439-9455, 9 registers.
- `dce_dc_dio_dp_aux0_dispdec` through `dce_dc_dio_dp_aux4_dispdec`, bases `0x0`, `0x70`, `0xe0`, `0x150`, `0x1c0`, each 19 registers.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec`, bases `0x0` and `0x400`, each 88 registers.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec`, bases `0x0` and `0x400`, each 73 registers.
- `dce_dc_dio_dig2_dispdec`, base `0x800`, starts at line 10329 and is only partially covered here.

## Risks And Maintenance Notes

- Generated-header risk: hand edits to these offsets are high risk because register names, offsets, and `_BASE_IDX` values must remain synchronized with ASIC register definitions and companion mask/shift headers.
- Chunk-boundary risk: this report range starts inside the ODM3 block and ends inside the DIG2 block. Any per-block merged analysis must combine adjacent chunks before making completeness claims about ODM3 or DIG2.
- Pairing risk: most consumers expect every `mm...` offset macro to have a corresponding `mm..._BASE_IDX` macro. Missing, renamed, or mismatched pairs break token-pasted register-access macros at compile time or, worse, direct-address calculations at runtime.
- Instance-pattern risk: OTG, AUX, HPD, DIG, and DP instances are highly repetitive but not interchangeable across all generations. Copying offsets between DCN versions can silently target the wrong register.
- Base-index risk: all visible `_BASE_IDX` values are `2`, but earlier and later portions of the same file use other base indices. Consumers must not assume one global base index for all DCN 2.1 registers.
- Hardware-side-effect risk: many defined registers are control/status MMIO registers for timing, interrupts, AUX/I2C transactions, link training, audio packets, CRC, and power management. The header is inert, but incorrect use of these constants can affect live display hardware.

## Unresolved Cross-Chunk References

- Lines before 7887 contain the beginning of `dce_dc_optc_odm3_dispdec`; only the final two ODM3 registers are visible here.
- Lines after 10419 contain the remainder of `dce_dc_dio_dig2_dispdec`, including DIG2 audio clock regeneration/status and later AFMT/backend/TMDS-style registers.
- Companion mask/shift headers for `dcn_2_1_0` are needed to interpret individual bitfields; this chunk gives offsets only.
- Higher-level register tables in DCN 2.1 display code determine which of these macros are grouped into hardware IP structs and which are unused on a given ASIC configuration.


### chunk_687046943177_0005 lines 10420-13062

# Chunk Research: chunk_687046943177_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`
Line range: 10420-13062

## Scope

This chunk is a generated-style DCN 2.1 register offset header slice. It contains `#define` constants for AMD display hardware register addresses and companion `*_BASE_IDX` values, not executable C logic.

The requested range starts inside the `DIG2` display encoder block with a dangling `mmDIG2_HDMI_GENERIC_PACKET_CONTROL1_BASE_IDX` from a macro defined in the previous chunk. It then covers DisplayPort/DIG instances 2-4, DCIO/GPIO/panel-control offsets, DSC compressor instances 0-5, DMCUB microcontroller offsets, MCIF writeback 2 offsets, DCHVM offsets, indexed VGA registers, Azalia audio codec/index spaces, Azalia stream counters 0-15, and ends after the first two `AZF0ENDPOINT0` endpoint registers.

## APIs And Data Defined

The effective API is the macro namespace consumed by DCN 2.1 display code through register-list expansion macros such as `REG_OFFSET(reg)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, and DMUB helper macros. Each register normally appears as a pair:

- `mm...` or `ix...`: numeric register/index offset.
- `..._BASE_IDX`: register base segment selector, mostly `2` in this chunk, with DCHVM using base index `3`; `ix...` indexed-register constants generally do not have base-index companions here.

Major visible macro groups:

- `mmDIG2_*`, `mmDIG3_*`, `mmDIG4_*`: HDMI/AFMT audio infoframes, ACR values/status, audio CRC/ramp/status/source controls, backend enable/control, TMDS controls, lane enable, and force-disable offsets for display encoder instances 2-4. `DIG2` is only the tail of its block; `DIG3` and `DIG4` are complete in this chunk.
- `mmDP2_*`, `mmDP3_*`, `mmDP4_*`: DisplayPort link, pixel format, MSA, stream, PHY, training, CRC, secondary packet/audio, MST/MSE, VC payload, debug, DPCSTX, test/debug-bus, and stream ID offsets for DP instances 2-4.
- `mmDC_*`, `mmUNIPHY[A-E]_*`, `mmLVTMA_*`, `mmBL_*`, `mmDCIO_*`, `mmPHY_*`, `mmAUXI2C_*`: DCIO control, reference clock, PHY link/channel crossbar, panel power sequencing, backlight PWM, swap/genlock pads, soft reset, GPIO/DDC/HPD/PWRSEQ mask/data/enable/readback registers, AUX pad controls, and pull-up/RX/TX controls.
- `mmDSC_TOP[0-5]_*`, `mmDSCCIF[0-5]_*`, `mmDSCC[0-5]_*`: DSC top/debug, DSC CIF config, DSC compressor config/status/interrupt, PPS config 0-22, memory power, squared/max error counters, rate-buffer fullness counters, rate-control fullness counters, and debug-bus rotate offsets for six DSC instances.
- `mmDC_PERFMON19_*` through `mmDC_PERFMON24_*`: DSC-adjacent performance counter and perfmon control/value registers.
- `mmDMCUB_*`: DMCUB region offsets/top addresses, region 3 code-window base/top/offset pairs, interrupt enable/status/ack/type, external interrupt metadata, fault addresses, security/memory control, inbox/outbox base/size/read/write pointers, timer registers, scratch 0-15, main control, GPINT data, low-power wake interrupt, memory power control, timer current, and processor ID.
- `mmMCIF_WB2_*`: MCIF writeback instance 2 buffer manager control/status, pitch, four-buffer status/address/offset/high-address/resolution sets for luma/chroma planes, arbitration, SCLK-change, debug index/data, VCE control, p-state/watermark, clock gating, warm-up, self-refresh, QoS, and luma/chroma size offsets.
- `mmDCHVM_*`: DCHVM control, clock, memory, and RIOMMU control/status offsets with base index `3`.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: indexed VGA sequencer, CRT controller, graphics controller, and attribute-controller register indices.
- `ixAZALIA_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`: Azalia F2 codec endpoint/root/input converter/pin/function verbs or indexed offsets, audio descriptor slots, sink description bytes, and CRC result channel indices.
- `ixAZF0STREAM[0-15]_*`: repeated Azalia stream FIFO size, latency-counter control, worst-case latency, cumulative latency, and cumulative request counters.
- `ixAZF0ENDPOINT0_*`: only the first two endpoint0 converter constants are visible at the end of the chunk.

No functions, structs, enums, storage objects, or preprocessor conditionals are defined in this line range.

## Control Flow

There is no executable control flow in the chunk. Runtime behavior is indirect:

- DCN 2.1 resource/GPIO/IRQ/DMUB code includes this offset header together with `dcn_2_1_0_sh_mask.h` and SoC base-address headers such as `renoir_ip_offset.h`.
- Register-list macros concatenate logical register names with the `mm` and `_BASE_IDX` tokens to compute absolute MMIO addresses from `BASE(mm..._BASE_IDX) + mm...`.
- Indexed `ix...` constants are used as register-index values for legacy VGA/Azalia indirect address spaces rather than direct MMIO offsets.
- Hardware sequencing, polling, interrupt handling, DSC programming, DMUB boot/mailbox handling, writeback configuration, and audio-codec programming all occur in consumers outside this header.

The chunk's ordering is still important because related instance blocks are generated in hardware order: DIG/DP instance 2, DIG/DP instance 3, DIG/DP instance 4, DCIO, DSC0-5, DMCUB, MCIF_WB2, DCHVM, VGA, and Azalia.

## State And Invariants

The macros are compile-time constants and mutate no state. They define the address state used by later MMIO accessors.

Important invariants visible in this chunk:

- Most direct MMIO register pairs use `*_BASE_IDX 2`; DCHVM registers use `*_BASE_IDX 3`. Mixing these base indices would target a different IP base segment.
- Repeated hardware instances maintain patterned offsets and names. DP2/DP3/DP4 and DIG3/DIG4 differ mainly by instance number and offset range; DSC0-5 repeat the same DSCC/PPS/error/rate/debug layout at per-instance offsets.
- `mmDSCC[0-5]_DSCC_PPS_CONFIG0..22` are a contiguous programming surface for DSC picture parameter data. Positional or numeric corruption would affect DSC configuration even though no bit fields are visible here.
- DMCUB mailbox and scratch registers have paired base/size/read-pointer/write-pointer and scratch index relationships that consumers expect to be stable.
- MCIF_WB2 luma/chroma buffer address registers are grouped by buffer number and low/high address halves; incorrect offsets could redirect writeback memory accesses.
- `ixAZF0STREAM0..15` repeat identical index values per stream namespace. The stream number is encoded in the macro name, not the literal value.

## Dependencies

Direct dependencies are preprocessor-level:

- `dcn_2_1_0_sh_mask.h` supplies matching field masks/shifts for these register names.
- `renoir_ip_offset.h` supplies IP base segments used by `BASE(mm..._BASE_IDX)` in DCN 2.1 consumers.
- Display code such as `display/dmub/src/dmub_dcn21.c`, `display/dc/resource/dcn21/dcn21_resource.c`, `display/dc/gpio/dcn21/*`, and `display/dc/irq/dcn21/*` includes this header to instantiate per-IP register tables.
- Register helper macros outside this file (`REG_OFFSET`, `REG_GET`, `REG_UPDATE`, `SR`, `SRI`, `FD_MASK`, `FD_SHIFT`, and DMUB `DMUB_SR`/`DMUB_SF`) depend on the exact macro spelling conventions.

Hardware dependencies inferred from the macro names include display encoder PHY/link programming, DSC compression blocks, DMCUB firmware control/mailboxes, MCIF writeback, DCHVM/RIOMMU, legacy VGA indexed registers, and HD Audio/Azalia display audio endpoints.

## Risks

- This file is likely generated from hardware register specifications. Manual edits risk silent MMIO misaddressing rather than compile-time errors.
- Renaming a macro can break token-concatenating register-list macros even if the numeric value is unchanged.
- Changing a `*_BASE_IDX` value is as risky as changing the offset because consumers add both pieces to form the final address.
- The chunk starts and ends in the middle of logical address blocks. Standalone extraction can misclassify the first `DIG2` line or treat `AZF0ENDPOINT0` as complete when it is not.
- Similar repeated instance blocks make copy/paste mistakes hard to spot. DP2/DP3/DP4, DSC0-5, perfmon19-24, and AZF0STREAM0-15 differ by small suffix and offset changes.
- Indexed `ix...` constants share literal values across independent index spaces; deduplicating them or converting them to direct MMIO assumptions would be wrong.
- MCIF writeback and DMCUB mailbox/fault/control offsets are high-impact because incorrect addresses can affect DMA/writeback memory targets, firmware communication, interrupt handling, and reset/enable state.
- Bit-field semantics are not present here; any behavioral claim about individual bits must be verified against `dcn_2_1_0_sh_mask.h` and consuming code.

## Unresolved Cross-Chunk References

- The beginning of the `DIG2` block, including the `mmDIG2_HDMI_GENERIC_PACKET_CONTROL1` value whose `_BASE_IDX` appears at line 10420, is in the previous chunk.
- Any DIG0/DIG1, DP0/DP1, earlier DCN core, HUBP/DPP/OPP/OTG, and earlier DCHUBBUB register offsets are outside this range.
- The `AZF0ENDPOINT0` block continues after line 13062; only its first two converter constants are visible here.
- Field masks/shifts for all visible `mm...` registers are in `dcn_2_1_0_sh_mask.h`, outside this chunk.
- The register-list declarations that decide which subset of these macros is instantiated for DCN 2.1 are in display, GPIO, IRQ, DMUB, and resource source files outside this line range.
- Hardware programming order, locking, polling, interrupt acknowledgement, and firmware protocols are not represented in this header and must be researched in consumers.


### chunk_e11e384de5aa_0006 lines 13063-13875

# Chunk Research: chunk_e11e384de5aa_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`  
Line range: 13063-13875

## Scope

This chunk is the final portion of the generated DCN 2.1.0 register offset header. It contains preprocessor constants for Azalia F0 audio endpoint indexed register blocks, then closes the file include guard. There are no C functions, structs, or executable routines here; the visible API is a set of `#define` names mapping hardware register symbolic names to small numeric offsets.

The requested range begins in the middle of the `azf0endpoint0_endpointind` block and then covers complete output endpoint blocks `azf0endpoint1_endpointind` through `azf0endpoint7_endpointind`. It also covers complete input endpoint blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`.

## APIs And Register Contracts

- Output endpoint macros use the form `ixAZF0ENDPOINT<n>_AZALIA_F0_*` for endpoint numbers 0 through 7. Each block has `// base address: 0x0`, so the macro value is the per-block indexed register offset rather than a full MMIO address.
- The output endpoint blocks expose codec converter offsets for audio widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats and rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max. These occupy offsets such as `0x0001` through `0x0009` and `0x000c` through `0x000e`.
- Output endpoint pin-control offsets include audio widget and pin capabilities, unsolicited response control, pin sense, widget control, channel speaker, audio descriptors 0 through 13, multichannel enable state, lipsync response, HBR response, sink info 0 through 8, hot-plug control, configuration defaults, multichannel mode, codec channel-status override registers 0 through 8, association info, digital output status, LPIB snapshot/timer registers, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- The visible output endpoint blocks are intentionally repetitive. Endpoint 1 through endpoint 7 repeat the same offset map as the visible endpoint 0 tail: for example `...CHANNEL_STREAM_ID` is `0x0003`, `...AUDIO_DESCRIPTOR0` is `0x0028`, `...HOT_PLUG_CONTROL` is `0x0054`, and `...AUDIO_FORMAT_CHANGED_INT_STATUS` is `0x006e` for every endpoint.
- Input endpoint macros use the form `ixAZF0INPUTENDPOINT<n>_AZALIA_F0_CODEC_INPUT_*` for input endpoint numbers 0 through 7. Each block also has `// base address: 0x0`.
- Input endpoint converter offsets are a smaller set: audio widget capabilities at `0x0001`, converter format at `0x0002`, channel/stream ID at `0x0003`, digital converter at `0x0004`, stream formats at `0x0005`, and supported size/rates at `0x0006`.
- Input endpoint pin-control offsets include input pin audio widget capabilities, input pin capabilities, unsolicited response, input pin sense, widget control, multichannel enable, multichannel enable2, HBR response, channel allocation, hot-plug control, unsolicited response force, configuration default, LPIB snapshot/timer registers, input status control, and infoframe. These repeat for endpoints 0 through 7 with values from `0x0020` through `0x0068`, with gaps where the input map has no output-only audio descriptor, sink-info, codec override, or audio interrupt-status registers.
- The final `#endif` closes `_dcn_2_1_0_OFFSET_HEADER`, making this chunk responsible for the end of the header's public include contract.

## Control Flow

There is no runtime control flow. The only compile-time behavior in this chunk is macro substitution and the final include-guard close. Consumers include this header and use the `ix...` constants when programming or querying DCN 2.1 Azalia audio endpoint registers through the AMD display register-access helpers.

The address-block comments provide grouping metadata for generated code readers, but they do not affect preprocessing or compilation.

## State And Invariants

- The chunk defines immutable preprocessor constants only. It introduces no storage, no initialization order, and no mutable state.
- Output endpoint 1 through 7 blocks share an invariant register layout: the same suffix maps to the same offset for every endpoint index. The visible tail of endpoint 0 follows the same pattern, but the first two endpoint 0 converter macros are outside this chunk.
- Input endpoint 0 through 7 blocks share an invariant register layout: each input endpoint suffix maps to the same offset for every endpoint index.
- All address blocks in this range report base address `0x0`. Correct access therefore depends on the caller selecting the correct indexed register block or endpoint context outside this header; the macro value alone is not globally unique.
- Macro names encode direction and endpoint number. Output endpoints use `ENDPOINT<n>` and include output-specific pin/audio status registers; input endpoints use `INPUTENDPOINT<n>` and include input-specific channel allocation, input status control, and infoframe offsets.

## Dependencies

- The header guard and license/header material are defined before this chunk. This range relies on the earlier `#ifndef _dcn_2_1_0_OFFSET_HEADER` / `#define _dcn_2_1_0_OFFSET_HEADER` pair and closes it at line 13875.
- This file is included by DCN 2.1 AMD display code, including `dmub_dcn21.c`, DCN21 IRQ service, GPIO factory/translator, and DCN21 resource setup. Those users provide the actual register read/write helpers and decide which symbolic offsets are used.
- Bit-field masks and shifts are not in this offset header. Consumers that need field-level access depend on the companion `dcn_2_1_0_sh_mask.h` or other generated register metadata.
- The `ix` prefix suggests indexed-register constants rather than direct `mm` register addresses. Correct interpretation depends on AMD display infrastructure that knows how to route endpoint indexed accesses.
- Hardware meaning comes from the DCN 2.1 Azalia/HD-audio display block specification. This chunk only names offsets; it does not define reset values, bit layouts, access widths, side effects, or read/write permissions.

## Risks And Edge Cases

- The requested range starts at line 13063, inside `azf0endpoint0_endpointind`. A per-file summary must recover the missing endpoint 0 block header and the missing `PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CONTROL_CONVERTER_FORMAT` lines from the previous chunk.
- Because each endpoint block repeats many nearly identical names and values, manual edits are high risk. A one-digit endpoint-number typo can compile successfully while addressing the wrong endpoint.
- The repeated `base address: 0x0` can be misleading if treated as an absolute address. These constants need the proper indexed register address space selected by caller code.
- Output and input endpoint layouts are similar but not interchangeable. Output endpoints include audio descriptors, sink info, channel-status override, wireless display, remote keepalive, and audio interrupt status; input endpoints instead expose channel allocation, input status control, and infoframe. Code generation or refactoring that assumes one common table would risk invalid register accesses.
- The chunk ends the include guard. Adding generated content after line 13875 would place it outside the guard unless the guard structure is changed.
- No local validation checks detect duplicate values, missing offsets, or mismatched generated names. Correctness depends on the register generator and hardware source data.

## Unresolved Cross-Chunk References

- The beginning of `azf0endpoint0_endpointind` is in the previous chunk, including its address-block comment and first two converter offset macros.
- Earlier chunks define the rest of `dcn_2_1_0_offset.h`, including direct `mm...` register offsets, base-index macros, stream blocks immediately before this endpoint section, and the include-guard opening.
- Field masks and shifts for these registers are outside this chunk, likely in `dcn_2_1_0_sh_mask.h`; this range cannot describe bit-level APIs.
- The call sites that use these endpoint offsets are outside this header. This chunk alone does not show whether every endpoint macro is referenced by DCN21 runtime code or whether some are generated but currently unused.

