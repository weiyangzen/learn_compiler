# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8fb03ae69f99_0001: lines 1-2666
- chunk_f8bc4f97923b_0002: lines 2667-5205
- chunk_5a0546838b59_0003: lines 5206-7721
- chunk_8f22448753a6_0004: lines 7722-10378
- chunk_48f3a38b6364_0005: lines 10379-12954
- chunk_9884e8348fbc_0006: lines 12955-15507
- chunk_9112040c8f17_0007: lines 15508-18022

## Synthesized Findings

### chunk_8fb03ae69f99_0001 lines 1-2666

# Chunk Research: chunk_8fb03ae69f99_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 1-2666

## Scope

This chunk is the opening slice of a generated AMD DCN 3.0.0 register offset header. It starts with the SPDX tag and include guard, then defines preprocessor constants for DCN display register offsets and their `*_BASE_IDX` aperture selectors. It does not contain executable C, structs, enums, functions, or inline helpers.

The visible register blocks cover legacy VGA/display decode, DCCG clocks, DC/DMU power and interrupt plumbing, DMCU/DMCUB firmware interfaces, MMHUBBUB and DCHUBBUB memory hub registers, HDA/Azalia audio registers, VM context registers, and the first two HUBP instances through part of HUBP1 perfmon.

## APIs And Data Defined

- Header guard API: `_dcn_3_0_0_OFFSET_HEADER` is opened in this chunk but not closed here.
- Register macro API: each visible register is exported as `#define <name> <hex_offset>`, commonly paired with `#define <name>_BASE_IDX <index>`.
- Base index values in this chunk are primarily `1` for early VGA/DCCG display decode registers and `2` for most DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP registers. The early `mmVGA_MEM_WRITE_PAGE_ADDR`/`mmVGA_MEM_READ_PAGE_ADDR` macros use base index `0`.
- Address block comments provide the hardware grouping and local base address used by the generated register database. Representative visible blocks include:
  - `dce_dc_mmhubbub_vga_dispdec` for VGA page, render, sequencer, memory, DAC, and source selection registers.
  - `dce_dc_dccg_dccg_dispdec` and `dce_dc_dccg_dccg_dfs_dispdec` for pixel/ref/display clock control, DTOs, resync, gate disable, soft reset, VSYNC latch, audio DTO, and Dentist display clock control.
  - `dce_dc_dmu_*` blocks for display power gating domains, DMCU/DMCUB firmware memory windows, mailboxes, interrupts, timers, scratch registers, RBBMIF, and IHC display interrupt status.
  - `dce_dc_mmhubbub_*` blocks for MCIF writeback buffers, MMHUBBUB warmup, VGAIF, memory power, and perfmon registers.
  - `dce_dc_hda_*` blocks for Azalia stream index/data pairs, codec endpoints, controller registers, CRC, payload, memory power, and root codec parameters.
  - `dce_dc_dchubbub_*` blocks for SDPIF VM aperture registers, return-path DCC/CRC registers, hub arbitration/watermarks, VM contexts 0-15, and VM fault reporting.
  - `dce_dc_dcbubp0_*` and `dce_dc_dcbubp1_*` blocks for HUBP surface configuration, HUBPREQ surface addresses/pitch/flip/prefetch/timing, HUBPRET read-line state, cursor/DMDATA, and per-HUBP perfmon.
- Repeated indexed families are visible: `OTG0..5`, `DP_DTO0..5`, `DPPCLK0..5`, `DSCCLK0..5`, `SYMCLK[A-F]`, `DOMAIN0..11` and `DOMAIN16..21`, DMCUB scratch `0..15`, HDA streams `0..15`, output endpoints `0..7`, input endpoints `0..7`, VM contexts `0..15`, and HUBP/HUBPREQ/HUBPRET/CURSOR instances `0` and `1`.
- Several macros intentionally alias the same offset for different hardware access names, such as VGA indexed I/O aliases, `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL`, and `mmFMON_CTRL` and `mmFMON_CTRL_1`.

## Control Flow

There is no runtime control flow in this chunk. Its only compile-time behavior is normal C preprocessor substitution after consumers include the header.

Runtime access flow is implied by naming conventions rather than implemented here:

1. Driver code includes this header alongside matching mask/shift headers.
2. Register-access helpers in the AMDGPU/DC stack use an `mm*` macro as the register offset and the paired `*_BASE_IDX` macro to choose the MMIO aperture/base address.
3. Higher-level display code sequences reads/writes through those helpers to configure clocks, power gates, firmware mailboxes, memory hub behavior, audio, VM apertures, surface addresses, cursor state, flips, prefetch, and perf counters.

The sequencing constraints for those operations are outside this range; this header only supplies numeric addresses.

## State And Data Effects

- The chunk defines compile-time constants only. It allocates no storage and mutates no state by itself.
- Consumers use these constants to access hardware state. A wrong value can redirect an MMIO read/write to a different display register.
- State domains represented by the constants include:
  - Clock and timing state: DCCG DTOs, pixel rate controls, display/ref/symbol clock gates, VSYNC counters, and VTG controls.
  - Power and reset state: DMU display power-gating domains, memory power control/status registers, DCCG/DCHUBBUB/MMHUBBUB soft resets, and DMCUB low-power wake controls.
  - Firmware communication state: DMCU/DMCUB firmware start/end/ISR addresses, RAM access controls, inbox/outbox ring pointers, GPINT data, scratch registers, and interrupt enables/status.
  - Memory and VM state: framebuffer/AGP/HBM aperture registers, DCN VM context page table addresses, default/fault addresses, HUBPREQ surface/meta addresses, VMID settings, and MX L1 TLB controls.
  - Display fetch and composition state: HUBP surface/viewports, pitch, tiling, DCC return path config, prefetch, TTU/QoS, flip/vblank/nominal timing parameters, cursor position/surface/DMDATA, and arbitration watermarks.
  - Audio state: Azalia stream, endpoint, controller, DTO, CRC, payload, DMA, and codec parameter registers.

## Dependencies

- The file is part of the AMDGPU Linux DRM source tree under `drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- Consumers depend on this header being synchronized with the corresponding DCN 3.0.0 mask/shift headers and generated register lists. This chunk only gives offsets and base indices, not bitfield layouts.
- Register access depends on AMDGPU/DC helper layers that understand `mm` offsets and `BASE_IDX` values. Those helpers are not visible in this header.
- Hardware meaning depends on AMD DCN 3.0 display IP. The comments expose generated address block names, but no register semantics beyond names are defined here.
- The chunk assumes preprocessor inclusion under C/C++ compilation. It has no standalone build target.

## Risks And Invariants

- This is generated hardware definition data. Manual edits are high risk because small numeric changes can silently misprogram hardware.
- Offset/base-index pairs must remain aligned. If an `mm*` macro is updated without the matching `*_BASE_IDX`, register helpers may access the right offset through the wrong aperture.
- Repeated instance blocks must preserve stride and naming consistency. HUBP0/HUBP1, HUBPREQ0/HUBPREQ1, cursor instances, HDA streams/endpoints, and VM contexts are mechanically patterned; a single shifted or missing macro can break per-instance table initializers in consuming code.
- Aliased offsets are intentional but fragile for de-duplication tools. For example, multiple VGA names share offsets, and both `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL` name `0x004a` with base index `2`.
- `mmVGA_MEM_WRITE_PAGE_ADDR` is defined twice at the top of the file with the same value before its base-index macro. Because the values match, it is not a conflicting redefinition, but linters or regeneration checks may still flag it.
- The chunk begins the include guard but does not contain the closing `#endif`; treating this slice as a standalone header would be syntactically incomplete.
- The line range ends in the middle of the `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec` block. It includes `mmDC_PERFMON7_PERFMON_CNTL` but not that macro's `_BASE_IDX` or the rest of the perfmon register family.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_0_0_offset.h` after line 2666 is needed for the closing include guard and all later DCN 3.0.0 register blocks.
- The trailing HUBP1 perfmon block continues in the next chunk with the missing `mmDC_PERFMON7_PERFMON_CNTL_BASE_IDX` and subsequent perfmon registers.
- Later chunks likely define additional HUBP instances and other display pipe blocks that should be checked for stride consistency with the HUBP0/HUBP1 patterns visible here.
- Matching mask/shift definitions for these offsets are outside this chunk and must be consulted to understand bitfields and valid values.
- The AMDGPU/DC register lists or structs that consume these macro names are outside this header; this chunk cannot confirm which visible macros are actively used.
- Hardware programming order, locking, polling, timeout handling, and error recovery are all implemented in driver source outside this macro-only range.


### chunk_f8bc4f97923b_0002 lines 2667-5205

# Chunk Research: chunk_f8bc4f97923b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 2667-5205

## Scope

This chunk is a generated DCN 3.0.0 register-offset header segment. It defines C preprocessor macros for MMIO register offsets and their `_BASE_IDX` selector values. There are no functions, structs, enums, or executable statements in this range; the "API" exposed by the chunk is the set of `mm...` symbols consumed by AMD display register-list macros and low-level register access helpers.

The range starts in the tail of a previous `DC_PERFMON7` block and ends in the middle of the `CM1` color-management block. Most macros in this chunk have the shape:

```c
#define mm<block/register> 0x....
#define mm<block/register>_BASE_IDX 2
```

The `_BASE_IDX` value is consistently `2` in this chunk, so consumers must combine these offsets with the correct display IP base segment rather than treating them as standalone CPU physical addresses.

## Register Blocks Covered

The chunk covers these address blocks and macro families:

- Lines 2667-2677: tail of `DC_PERFMON7`, including `PERFMON_CNTL2`, counter current-value, high, and low registers. The start of this perfmon block is outside this chunk.
- Lines 2680-2950: HUBP instance 2 blocks at base `0x6e0`: `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8`.
- Lines 2974-3265: HUBP instance 3 blocks at base `0xa50`: `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9`.
- Lines 3268-3559: HUBP instance 4 blocks at base `0xdc0`: `HUBP4`, `HUBPREQ4`, `HUBPRET4`, `CURSOR0_4`, and `DC_PERFMON10`.
- Lines 3562-3853: HUBP instance 5 blocks at base `0x1130`: `HUBP5`, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, and `DC_PERFMON11`.
- Lines 3856-4545: DPP instance 0 blocks: `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, and `DC_PERFMON12`.
- Lines 4548-5205: DPP instance 1 blocks: `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and the first part of `CM1` through `CM1_CM_3DLUT_OUT_NORM_FACTOR`.

The repeated HUBP blocks define surface layout, viewport, request sizing, VM, timing/prefetch, cursor, and performance counter registers for hardware pipes 2-5. The DPP blocks define top-level DPP control/CRC, converter config, cursor color conversion, scaler, line buffer, overscan, color-management matrix/LUT/gamma/shaper, memory power, 3D LUT, and perfmon registers for DPP pipes 0-1.

## APIs and Consumers

The public API is macro-based. Important families include:

- `mmHUBP{2..5}_...`: hub pipe viewport, tiling, request size, clock, VMPG, debug, and measurement registers.
- `mmHUBPREQ{2..5}_...`: surface pitch/address/meta-address, flip control/status, TTU/QoS, VM aperture/TLB, vblank/flip/nominal timing, delivery, cursor request, and memory power registers.
- `mmHUBPRET{2..5}_...`: return/read-line control, interrupt, value, and status registers.
- `mmCURSOR0_{2..5}_...`: cursor surface address, size, position, hot spot, stereo, destination offset, memory power, and DMDATA registers.
- `mmDPP_TOP{0,1}_...`: DPP control, reset, CRC, and host read registers.
- `mmCNVC_CFG{0,1}_...` and `mmCNVC_CUR{0,1}_...`: format conversion, alpha/color keyer, pre-CSC, pre-degamma/realpha, cursor colors, and FP scale/bias.
- `mmDSCL{0,1}_...`: scaler coefficient RAM, modes, taps, ratios, init values, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line buffer, and memory power.
- `mmCM{0,1}_...`: post-CSC, gamut remap, bias, gamma correction, blending gamma, shaper LUT, 3D LUT, HDR multiplier, memory power, and debug registers.
- `mmDC_PERFMON{7..12}_...`: display performance counter setup and value registers.

Observed consumers include DCN30/302 display code that includes both `dcn_3_0_0_offset.h` and the paired `dcn_3_0_0_sh_mask.h`. Resource setup builds register arrays with macros such as `DPP_REG_LIST_DCN30(id)` and `HUBP_REG_LIST_DCN30(id)`, which expand via `SRI(...)`-style helpers into these `mm...` symbols and matching `_BASE_IDX` values. Runtime DPP and HUBP code then uses those arrays through `REG_SET`, `REG_UPDATE`, and related register helper macros.

## Control Flow

There is no direct control flow in this chunk. The effective runtime flow is indirect:

1. DCN resource initialization instantiates register tables for each supported pipe instance.
2. Register-list macros select instance-specific symbols such as `mmHUBPREQ3_DCSURF_PRIMARY_SURFACE_ADDRESS` or `mmCM1_CM_GAMCOR_LUT_DATA`.
3. Hardware programming paths call register helpers with abstract register names.
4. The helpers use the generated offset and base index to access MMIO.

Because all behavior is indirect, correctness depends on macro naming consistency with the consumer register-list macros.

## State

The macros represent hardware state, not C-owned state. Main state categories visible in this range are:

- Plane surface state: tiling, pitch, primary/secondary luma/chroma addresses, metadata addresses, in-use and earliest-in-use tracking.
- Flip and timing state: flip controls, flip/vblank/nominal timing parameters, destination dimensions, per-line delivery, reference-to-pixel frequency ratios, DRQ limits.
- VM/QoS state: VMID settings, system aperture low/high, L1 TLB control, DMDATA VM control, TTU/QoS registers.
- Cursor state: cursor address, size, position, hot spot, stereo, DMDATA, colors, and FP scaling/bias.
- DPP/scaler state: pixel format, converter controls, pre-CSC, scaler coefficients and ratios, line buffer format, overscan, recout, MPC sizing.
- Color pipeline state: post-CSC, gamut remap, gamma correction RAM A/B regions, blending gamma RAM A/B regions, shaper LUT/RAM, 3D LUT, HDR multiplier, dealpha, and coefficient format.
- Power/debug/performance state: memory power controls/status for HUBPREQ/HUBPRET/cursor/DSCL/CM, debug index/data, CRC, host read, and perfmon counters.

## Dependencies

This chunk depends on:

- The include guard and file-level context defined before this range.
- Adjacent register-offset chunks for incomplete blocks at the start and end of the requested range.
- The paired shift/mask header `dcn_3_0_0_sh_mask.h`, which defines bit fields for these register offsets.
- Display IP base definitions outside this file, since `_BASE_IDX` alone does not encode the full MMIO address.
- AMD display resource and hardware block code that expects exact generated macro names, especially `dcn30_resource.c`, `dcn30_dpp.h`, HUBP register-list definitions, and register helper macros.

## Risks

- This is generated hardware-definition data. A single wrong offset or `_BASE_IDX` can silently program the wrong MMIO register and cause display corruption, hangs, bad memory fetches, or power-management failures.
- The repeated instance patterns make copy/paste or generator drift hard to spot. HUBP2-5 and DPP0-1 have mostly parallel names with different offsets; an instance suffix mismatch would compile but target another pipe.
- The chunk boundary is mid-block at both ends. Any per-chunk analysis or transformation that assumes complete blocks would miss the beginning of `DC_PERFMON7` and the remainder of `CM1`.
- Some register families have paired luma/chroma or RAM A/RAM B variants. Dropping one variant would likely affect YUV/planar formats, stereo/cursor paths, gamma programming, or LUT double-buffering.
- DPP color-management macros are very dense. Consumer code often programs only selected LUT region endpoints rather than every region macro, so apparent unused macros may still be required for future or alternative paths.
- All offsets in this range use `_BASE_IDX 2`; changing that mechanically without checking the display IP base map would be high risk.

## Unresolved Cross-Chunk References

- `DC_PERFMON7` starts before line 2667. The earlier registers for `PERFCOUNTER_CNTL`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL` are outside this chunk.
- HUBP instances 0-1 are outside this chunk, likely in earlier chunks. They are needed to confirm the full six-pipe pattern used by `hubp_regs(0)` through `hubp_regs(5)`.
- DPP instance 1 `CM1` continues after line 5205 with remaining 3D LUT output offsets/debug registers and then `DC_PERFMON13`; those are outside this chunk.
- DPP instances 2-5, OPP, MPC, DCCG, DSC, DMUB, IRQ, and GPIO-related offsets are outside this range but share the same header and consumers.
- Bitfield meanings are not defined here; they must be resolved through `dcn_3_0_0_sh_mask.h` and the relevant hardware programming code.


### chunk_5a0546838b59_0003 lines 5206-7721

# Chunk Research: chunk_5a0546838b59_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, lines 5206-7721

## Scope

This chunk is part of a generated AMD DCN 3.0.0 register-offset header. It contains preprocessor constants only: every hardware register symbol is expressed as a `#define mm... <offset>` paired with a `#define mm..._BASE_IDX 2`. There are no functions, structs, declarations with storage, or executable statements in this range.

The line range starts inside the tail of the DPP1 color-management block and then covers most of the replicated DPP2, DPP3, DPP4, and beginning of DPP5 display pipe register map:

- Lines 5206-5214: tail of `CM1` 3D LUT output/test-debug offsets.
- Lines 5218-5236: `DC_PERFMON13` performance-counter offsets for DPP1.
- Lines 5240-5905: DPP2 blocks for DPP top, CNVC config/cursor, DSCL scaler, color management, and `DC_PERFMON14`.
- Lines 5931-6597: equivalent DPP3 blocks and `DC_PERFMON15`.
- Lines 6623-7289: equivalent DPP4 blocks and `DC_PERFMON16`.
- Lines 7315-7721: DPP5 blocks through the early `CM5_CM_BLNDGAM_RAMA_*` registers; the DPP5 color-management block continues after this chunk.

## APIs And Register Contracts

The exported API surface is the macro namespace included by DCN display code. Consumers use these names as stable symbolic register identifiers, usually combined with generated shift/mask headers and register access wrappers.

Main macro families visible in this chunk:

- `mmDPP_TOP{2,3,4,5}_*`: per-DPP top-level control, soft reset, CRC, and host-read control registers.
- `mmCNVC_CFG{2,3,4,5}_*`: converter/input-format controls, floating-point bias/scale controls, color-key registers, alpha LUT/de-alpha controls, pre-CSC coefficient registers, pre-degamma, and pre-realpha controls.
- `mmCNVC_CUR{2,3,4,5}_*`: cursor0 control, two cursor colors, and cursor floating-point scale/bias.
- `mmDSCL{2,3,4,5}_*`: scaler coefficient RAM access, scaler mode/taps/filter ratios/init values, black color, update/autocal/overscan timing, recout/MPC sizing, line-buffer format/memory controls, DSCL memory power controls/status, and output-buffer controls.
- `mmCM{2,3,4}_*` and partial `mmCM5_*`: color-management pipeline registers for control, post-CSC, gamut remap, bias, gamcor LUTs, blend-gamma LUTs, degamma/shaper LUTs, memory power controls, 3D LUTs, and test-debug index/data.
- `mmDC_PERFMON{13,14,15,16}_*`: per-block performance monitor counter control, state, current value, high/low counter, and interrupt/misc registers.

All complete block entries in this chunk use base index `2`. That is part of the generated register-address contract: code that expands these macros expects the offset and `_BASE_IDX` pair to identify the correct MMIO register space/address block.

## Control Flow

There is no runtime control flow. Compile-time behavior is plain macro substitution after the include guard opened earlier in the file.

The only structural flow is the generated ordering of address blocks:

1. Finish the DPP1 `CM1` block.
2. Emit DPP1 perfmon registers.
3. Emit DPP2 top/config/cursor/scaler/color/perfmon blocks.
4. Repeat the same DPP sequence for DPP3 and DPP4.
5. Begin the same sequence for DPP5, ending mid-color-management block.

The register offsets are mostly monotonically increasing within this chunk, from `mmCM1_CM_3DLUT_OUT_OFFSET_R` at `0x0f81` to `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` at `0x14ae`. Address-block comments provide hardware base addresses, but the macro values themselves are the generated offsets consumed by driver register tables.

## State And Invariants

- This chunk defines immutable compile-time constants; it does not allocate runtime state.
- Each register macro is expected to have a matching `_BASE_IDX` macro. In this chunk there are 1,211 register-offset macros and 1,210 `_BASE_IDX` macros because the final register's base-index line is just after the requested range.
- All complete `_BASE_IDX` values inside the range are `2`.
- DPP2, DPP3, and DPP4 are highly regular copies of the same logical blocks with different numeric offsets. DPP5 follows the same pattern until the line-range cutoff.
- CM blocks have dense LUT programming register sets. Index/data/control registers such as `CM_GAMCOR_LUT_INDEX`, `CM_GAMCOR_LUT_DATA`, `CM_BLNDGAM_LUT_INDEX`, `CM_SHAPER_LUT_INDEX`, `CM_3DLUT_INDEX`, and related RAM A/B region controls imply sequenced register programming by higher-level color-management code.
- DSCL blocks expose explicit update, autocal, line-buffer, and memory-power controls. Correct runtime programming likely depends on ordering and synchronization implemented outside this header.

## Dependencies

- The file-level include guard and SPDX/header context are outside this chunk.
- Downstream display code includes this header together with `dcn_3_0_0_sh_mask.h`; observed include sites include DCN30/302 DMUB, IRQ, clock-manager, GPIO, and resource code under `sources/linux/drivers/gpu/drm/amd/display/`.
- Register access is not defined here. Consumers normally pass these macros through AMD display register helper layers/macros that combine register offsets, base indices, shifts, and masks.
- The semantic meaning of individual bitfields is external to this file and comes from the matching generated shift/mask header plus hardware documentation.
- Similar macro names appear in adjacent ASIC offset headers such as DCN 2.x and DCN 3.0.1/3.0.2. Some offsets differ across generations, so this file is tied specifically to the DCN 3.0.0 register layout.

## Risks

- Because the file is generated-style hardware data, a wrong numeric offset or base index can compile cleanly while causing reads/writes to hit the wrong MMIO register at runtime.
- Repeated DPP block structure makes copy/paste or generator drift hard to spot by visual inspection, especially for dense CM LUT regions.
- The chunk begins and ends inside logical color-management blocks. A chunk-local review cannot prove the surrounding CM1 and CM5 register families are complete or paired correctly.
- Partial final pairing is visible: `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` is inside this chunk, while its `_BASE_IDX` is immediately after the chunk. Any validator that checks only this range would report an apparent missing pair that is resolved cross-chunk.
- Bitfield-level safety cannot be assessed from this offset header alone. Misuse risks such as programming LUT index/data registers out of order, toggling memory power before idle, or applying scaler updates at the wrong time live in the consuming driver code.

## Unresolved Cross-Chunk References

- The `CM1` block begins before line 5206; this chunk only includes its final 3D LUT output offsets and test-debug registers.
- The `_BASE_IDX` for `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G` is on the next line after this chunk, and the rest of the DPP5 blend-gamma RAMA/RAMB region continues beyond line 7721.
- Earlier chunks contain DPP0/DPP1 top, CNVC, DSCL, and most CM1 definitions needed to compare all pipe instances.
- Later chunks are needed for the rest of DPP5 color management and any subsequent DCN blocks in this generated header.
- Runtime consumers, register table assembly, and field masks are outside this chunk, primarily in AMD display DCN30/302 code and the companion `dcn_3_0_0_sh_mask.h`.


### chunk_8f22448753a6_0004 lines 7722-10378

# Chunk Research: chunk_8f22448753a6_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 7722-10378

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.0.0 display hardware. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable statements.

The requested range starts inside the `dce_dc_dpp5_dispdec_cm_dispdec` address block, whose block comment and base address (`0x1c5c`) appear before this chunk. It ends inside the `dce_dc_dio_dp_aux2_dispdec` address block before that AUX block's final `AUX_PHY_WAKE_CNTL` register, which is outside this chunk.

Within the requested lines there are 2,397 `#define` lines: 1,198 visible register-offset macros, 1,199 visible `_BASE_IDX` macros, and one leading `_BASE_IDX` macro whose paired register-offset macro is in the previous chunk. Every visible `_BASE_IDX` value in this range is `2`.

## APIs And Data Defined

- The chunk contributes public preprocessor macro names for register addressing. Each normal macro has the form `mm<unit>_<register>` and expands to a hexadecimal register offset; each companion macro has the form `mm<unit>_<register>_BASE_IDX` and expands to the register base-index selector.
- Line 7722 is the trailing base-index define for `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G`, whose offset definition is before the requested range.
- The first complete register-offset macro visible in this chunk is `mmCM5_CM_BLNDGAM_RAMA_END_CNTL1_R` at offset `0x14af`; the last complete register-offset macro visible is `mmDP_AUX2_AUX_GTC_SYNC_STATUS` at offset `0x1f99`.
- The macro families covered here are:
  - DPP5 color-management registers (`mmCM5_*`) for blend gamma RAM A/B tail entries, HDR multiplier coefficient, memory power control/status, dealpha/coefficient format, shaper LUT/RAM A/B tables, 3D LUT mode/data/read-write controls, output normalization/offset, and test/debug index/data.
  - DPP5 performance monitor `mmDC_PERFMON17_*`.
  - OPP/FMT pipeline instances 0-5 (`mmFMT0_*` through `mmFMT5_*`) for clamp components, dynamic expansion, bit depth, dither seeds, clamp control, side-by-side stereo, 4:2:0 memory mapping, and 4:2:2 control.
  - Display pattern generator instances 0-5 (`mmDPG0_*` through `mmDPG5_*`) for pattern control, ramp control, dimensions, RGB/YUV color values, offset segment, and status.
  - OPP buffer instances 0-5 (`mmOPPBUF0_*` through `mmOPPBUF5_*`), OPP pipe control instances 0-5, and OPP pipe CRC instances 0-5.
  - OPP top-level controls (`mmOPP_TOP_CLK_CONTROL`, `mmOPP_ABM_CONTROL`) and DSC forward-routing macros (`mmDSCRM0_*` through `mmDSCRM5_*`).
  - OPP performance monitor `mmDC_PERFMON18_*`.
  - OPTC input/ODM instances 0-5 (`mmODM0_*` through `mmODM5_*`) for input global control, data source/format, bytes per pixel, width, input clock, memory config, and spare register.
  - OTG timing generator instances 0-5 (`mmOTG0_*` through `mmOTG5_*`) for horizontal/vertical timing, triggers, flow, stereo, counters, snapshots, interrupts, update locks, blank data, CRC windows/results, static screen, 3D structure, global sync lock, master update, DRR timing, DTO constants, request control, DSC start position, pipe update status, and spare register.
  - OPTC miscellaneous globals for DWB/GSL source select, OPTC/ODM clock and memory power controls/status, and spare register.
  - OPTC performance monitor `mmDC_PERFMON19_*`.
  - DIO I2C/DDC controller registers (`mmDC_I2C_*`) for control, arbitration, interrupts/status, DDC1-DDC6 hardware status, per-DDC speed/setup, transaction slots, data, EDID detect, and read-request interrupt.
  - DIO miscellaneous registers (`mmDIO_*`, `mmDIG_SOFT_RESET`) for scratch registers, memory power, clock control, power management, soft reset, HDMI RX status timer, and generic interrupt message/clear.
  - HPD instances 0-5 (`mmHPD0_*` through `mmHPD5_*`) for HPD interrupt status/control, HPD control, fast training, and toggle filtering.
  - DIO performance monitor `mmDC_PERFMON20_*`.
  - DP AUX instances 0-2, with AUX0 and AUX1 complete in this chunk and AUX2 partial.

## Control Flow

There is no runtime control flow in this chunk. The "flow" is compile-time textual substitution:

- C source files include this offset header, either directly or through generated register-list headers.
- Driver register tables or accessor macros refer to names such as `mmOTG0_OTG_CONTROL` and the paired `mmOTG0_OTG_CONTROL_BASE_IDX`.
- The compiler replaces those names with numeric offsets/base indices; runtime MMIO read/write helpers then use the resulting address data.

The repeated instance layout is an important structural pattern. FMT/DPG/OPPBUF/OPP pipe/CRC, ODM, OTG, HPD, and AUX blocks are emitted as per-instance macro sets with predictable offset progressions. Consuming code can rely on generated per-instance tables, but this header itself does not compute instance offsets.

## State And Data Effects

- The header has no writable state and performs no hardware access by itself.
- The constants map driver operations to hardware register locations. Incorrect values would affect display state indirectly through consumers that program color management, output formatting, timing generation, DisplayPort AUX/I2C/HPD handling, memory power, performance counters, CRC capture, or clock/power controls.
- The visible register families correspond to mutable hardware state: LUT contents and indices, power-control/status registers, timing generator counters/status, interrupt controls, CRC results, DDC/AUX transaction state, HPD status, and performance counter values.
- All visible base-index macros use base index `2`, so this chunk is consistently within the same register-base selector domain used by these DCN display blocks.

## Dependencies

- This file depends on C preprocessor inclusion order and its header guard from the top of `dcn_3_0_0_offset.h`; those guard lines are outside the requested range.
- Semantic interpretation of bit fields is not in this file. The corresponding mask/shift definitions are expected in sibling generated headers for DCN 3.0.0 register masks/shifts.
- Runtime use depends on AMDGPU/DC register access helpers and generated register-list structures that pair `mm...` offset macros with `_BASE_IDX` macros.
- The macro naming and address-block comments encode dependencies on the hardware register specification used to generate this file. Manual edits would need to preserve alignment with that source specification and with other generated DCN 3.0.0 headers.

## Risks And Invariants

- The chunk boundaries split address blocks. The opening DPP5 CM block begins before line 7722, and the DP AUX2 block continues after line 10378. Treating this chunk as an independently compilable C fragment would be wrong.
- Line 7722 is a dangling `_BASE_IDX` line without its paired offset macro in this range. Similarly, `mmDP_AUX2_AUX_GTC_SYNC_STATUS_BASE_IDX` is visible at the end, but the following `mmDP_AUX2_AUX_PHY_WAKE_CNTL` pair is outside the range.
- Positional and naming consistency are critical. Many consumers generate per-instance register tables by name pattern; changing `0`-through-`5` instance names or only one member of an offset/base-index pair can silently misaddress hardware.
- Offsets are dense but not always strictly contiguous. For example, some blocks skip reserved offsets. Validation should compare against the hardware-generated source rather than infer missing registers from arithmetic alone.
- Duplicate-looking performance monitor register shapes (`PERFCOUNTER_CNTL`, `PERFMON_CNTL`, `CVALUE_LOW`, `HI`, `LOW`) appear under different monitor numbers. These are distinct hardware blocks, not accidental duplicate definitions.
- Because this is an offset header, the numeric values have high blast radius: a single wrong macro can route an MMIO write to an unrelated display register.

## Unresolved Cross-Chunk References

- The start of the `dce_dc_dpp5_dispdec_cm_dispdec` block and the paired offset for the leading `mmCM5_CM_BLNDGAM_RAMA_END_CNTL2_G_BASE_IDX` line are before this chunk.
- Earlier DPP5 CM registers for post-CSC, gamut remap/correction, and the beginning of blend gamma RAM A are outside this range.
- Later DP AUX2 registers, including `mmDP_AUX2_AUX_PHY_WAKE_CNTL`, plus AUX3-AUX5 and later DIO/DIG/VPG/AFMT blocks, are outside this range.
- Bit-field masks, shifts, reset values, and access permissions for all registers named here are in other generated files or hardware documentation, not in this offset chunk.
- Actual call sites that use these macros to build register tables or perform MMIO accesses are outside this header slice.


### chunk_48f3a38b6364_0005 lines 10379-12954

# Chunk Research: chunk_48f3a38b6364_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`  
Line range: 10379-12954

## Scope

This chunk is part of a generated AMD DCN 3.0 register offset header. It contains C preprocessor constants for display hardware register offsets and their register-base segment indices. There are no functions, structs, enums, executable statements, or inline algorithms in this line range.

The range begins at the tail of the `dce_dc_dio_dp_aux2_dispdec` address block, starting with `mmDP_AUX2_AUX_PHY_WAKE_CNTL`, then covers complete blocks for DP AUX3-AUX5, DIO/DIG/DP stream encoder instances 0-5, DCIO control and chip-level blocks, complete DSC0 blocks, and the beginning of DSC1 DSCC PPS configuration registers. The range ends mid-pair at `mmDSCC1_DSCC_PPS_CONFIG14`; its `_BASE_IDX` define is on the next line outside this chunk.

Within the requested lines there are 2,411 `#define` directives: 1,206 register offset macros and 1,205 `_BASE_IDX` macros. The offset values span `0x1f9e` through `0x3078`, and all `_BASE_IDX` macros visible in this chunk use base index `2`.

## APIs And Data Surface

The exposed "API" is a macro namespace consumed by AMD display resource construction code. Each hardware register is represented by a pair:

- `mm<REGISTER_NAME>` gives a register offset.
- `mm<REGISTER_NAME>_BASE_IDX` selects a DCN base segment used by consumers to build absolute MMIO addresses.

Important macro families visible here include:

- DP AUX channel register offsets: tail of `DP_AUX2`, then complete `DP_AUX3`, `DP_AUX4`, and `DP_AUX5` blocks. These define AUX control, software control/status/data, low-speed status/data, DPHY TX/RX controls and status, GTC sync controls/status, and PHY wake control.
- Per-DIG video/audio packet generator blocks for instances 0-5: `VPGn_VPG_GENERIC_PACKET_ACCESS_CTRL`, `VPG_GENERIC_PACKET_DATA`, frame/immediate update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- Per-DIG AFMT blocks for instances 0-5: VBI/audio packet controls, audio info registers, IEC 60958 channel status registers, CRC/ramp/status/audio source controls, infoframe controls, interrupt status, and memory power.
- Per-DIG DME blocks for instances 0-5: `DMEn_DME_CONTROL` and `DMEn_DME_MEMORY_CONTROL`.
- Per-DIG stream encoder blocks for instances 0-5: `DIGn_*` registers for FE control, CRC, FIFO status, BE enable, source selection, HDMI/DP control/status, audio and VBI packet controls, test/debug controls, memory power, and formatter state.
- Per-DP stream/link blocks for instances 0-5: `DPn_*` registers for DP VID/audio stream control, Main Stream Attribute values, VBID, SEC/audio packet control, CRC, MSE rate/update controls, DP debug, MST timing, DPHY/PHY pattern registers, and legacy PHY-control aliases.
- DCIO/global link-control groups: `DCIO_*`, `DC_GPIO_*`, `PHY_*`, `UNIPHY[A-F]_*`, `LVTMA_*`, `BL1_*`, `BL_PWM_*`, and AUX/I2C pad control/status registers.
- DSC register offsets: complete DSC0 top, DSCCIF0, DSCC0, and DC_PERFMON21 blocks; DSC1 top and DSCCIF1; and DSCC1 through `DSCC_PPS_CONFIG14`.

The main external macro consumers are the AMD display resource macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c`. That code includes this header and combines values through macros like `SR`, `SRI`, and `SRI2`, which expand roughly to `BASE(mm..._BASE_IDX) + mm...`. For example, `VPG_DCN3_REG_LIST(id)`, `AFMT_DCN3_REG_LIST(id)`, `DCN2_AUX_REG_LIST(id)`, and `DSC_REG_LIST_DCN20(id)` all rely on macro names defined in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor substitution.

The logical flow is generated-data ordering:

1. Finish the DP AUX2 address block with its PHY wake register.
2. Emit repeated DP AUX blocks for AUX3-AUX5.
3. For each DIO digital instance 0-5, emit VPG, AFMT, DME, DIG, and DP register offset groups.
4. Emit shared DCIO/DCIO-chip register groups for link clocks, GPIO, PHY/UNIPHY, backlight, and AUX/I2C pads.
5. Emit DSC0 top/interface/compressor/performance-monitor groups.
6. Begin DSC1 top/interface/compressor groups and stop inside the DSCC1 PPS register sequence.

Runtime read/write ordering is determined elsewhere by the display driver. This header only provides register addresses that those routines use when programming hardware.

## State And Ownership

The chunk defines immutable compile-time constants. It owns no memory, no objects, no locks, and no hardware state by itself.

The hardware state represented by these offsets is grouped by display instances:

- DIO/DIG/DP/AUX/VPG/AFMT/DME instances are indexed per output path, with instance numbers encoded directly in macro names such as `DIG3`, `DP3`, `VPG3`, and `AFMT3`.
- DCIO, PHY, UNIPHY, LVTMA, backlight, and GPIO macros represent shared or link-level control surfaces rather than stream-local state.
- DSC0 and DSC1 macros represent display stream compression engines. DSC0 is complete in this chunk; DSC1 is partial and continues in the next chunk.

Every visible base-index macro maps to base index `2`, so consumers depend on `DCN_BASE__INST0_SEG2` being the correct base segment when they add these offsets. The offset-only macro and its `_BASE_IDX` companion must remain aligned; generated pairs are the unit of correctness.

## Dependencies

Direct dependencies are preprocessor-level rather than include-level within the chunk:

- The header guard and SPDX/license context are outside this chunk at the top of the file.
- Consumers need the DCN base macros, especially `DCN_BASE__INST0_SEG2`, from ASIC/IP base-offset headers included by resource code.
- Consumers also need `dcn_3_0_0_sh_mask.h` for field masks/shifts matching these register names.
- Resource setup in `dcn30_resource.c` uses this header to populate static register tables for VPG, AFMT, stream encoders, AUX, link encoders, DSC, DIO, and related components.
- Component headers such as `dcn30_vpg.h`, `dcn30_afmt.h`, DIO/link-encoder headers, AUX headers, and `dsc/dcn20/dcn20_dsc.h` define register-list macros and structs whose field names must match these generated `mm...` constants.

The macro names are also mirrored across nearby ASIC-version headers, including DCN 2.x and DCN 3.0.x offset headers. Similar names do not imply identical availability or values across versions.

## Risks And Edge Cases

- The chunk boundaries split logical register groups. The first two lines belong to the previous AUX2 block; the final line starts a DSCC1 register pair whose `_BASE_IDX` is outside the requested range.
- Any manual change to an offset or base index can silently redirect MMIO access to the wrong register. The generated format gives little local validation beyond compilation.
- Missing or mismatched `_BASE_IDX` companions are high risk because resource macros assume paired names. This chunk has one fewer `_BASE_IDX` than offset macro only because the requested range stops before `mmDSCC1_DSCC_PPS_CONFIG14_BASE_IDX`.
- Many blocks are repeated per instance with predictable offsets. Copy/paste or generator defects could compile while mapping one instance to another's register space.
- The `dce_dc_dio_dig4_afmt_afmt_dispdec` address-block comment appears without an adjacent `// base address:` comment in this chunk, unlike neighboring AFMT blocks. This may be a generator/comment irregularity rather than a behavioral issue, but merged research should compare surrounding chunks or the source generator if documenting address-block metadata.
- Field masks and shifts are not in this file. A register offset can be present here while field-level programming still depends on matching definitions in the corresponding `_sh_mask.h` header.
- The visible register set includes aliases and legacy-looking names such as `DP_DPHY_*`, `UNIPHY*`, `LVTMA_*`, and backlight/PWM controls; consumers must use the correct block-specific list macros rather than infer semantics from name prefixes alone.

## Unresolved Cross-Chunk References

- The full `dce_dc_dio_dp_aux2_dispdec` block starts before line 10379; only `mmDP_AUX2_AUX_PHY_WAKE_CNTL` and its base index are visible here.
- The DSC1 DSCC block continues after line 12954 with `mmDSCC1_DSCC_PPS_CONFIG14_BASE_IDX`, later PPS registers, memory power, error/status counters, and debug registers.
- The top-level include guard, license, and earliest address blocks are outside this chunk.
- Field masks and shifts for all register names are in `dcn_3_0_0_sh_mask.h`, outside this source file and outside this chunk.
- The actual runtime behavior of AUX transactions, AFMT audio setup, VPG packet programming, DP stream programming, DCIO control, and DSC setup is implemented in AMD display driver `.c` files. This chunk only provides the numeric address constants those routines consume.


### chunk_9884e8348fbc_0006 lines 12955-15507

# Chunk Research: chunk_9884e8348fbc_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 12955-15507

## Scope

This chunk is a generated-style AMD DCN 3.0.0 register offset header segment. It contains C preprocessor constants only: `mm...` memory-mapped register offset macros and their paired `..._BASE_IDX` macros. There are no functions, structs, enums, storage definitions, or executable statements in the range.

The range starts inside the `DSCC1` Display Stream Compression Controller block, continues through DSC instances 2-5, writeback 0, MPC MPCC/OGAM instances 0-5, MPC global config/output CSC blocks, and ends inside the MPC RMU shaper block.

## APIs And Data Defined

- The chunk defines 2,414 macros: 1,207 register offset constants and 1,207 companion `..._BASE_IDX` constants.
- Visible base-index values split by register island: DSC and DWB registers use `_BASE_IDX 2`, while MPC/MPCC/RMU registers use `_BASE_IDX 3`.
- The first visible macros complete the tail of the `mmDSCC1_DSCC_*` block: PPS config registers 14-22, memory power control, squared-error accumulators, max absolute error registers, rate-buffer fullness counters, rate-control-buffer fullness counters, and test debug index/data registers.
- DSC instance blocks 2-5 define repeated per-instance surfaces:
  - `mmDSC_TOP{2..5}_DSC_TOP_CONTROL` and `DSC_DEBUG_CONTROL`.
  - `mmDSCCIF{2..5}_DSCCIF_CONFIG0/1`.
  - `mmDSCC{2..5}_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config 0-22, memory power, error counters, fullness counters, and debug index/data registers.
  - `mmDC_PERFMON23` through `mmDC_PERFMON26` counters for DSC2 through DSC5.
- The DSC1 perfmon tail is represented by `mmDC_PERFMON22_*` after the chunk-start DSCC1 tail.
- Writeback 0 defines `mmDWB_*` and `mmFC_*` controls for DWB clock/memory, flow-control windowing, update, CRC, output, MMHUBBUB backpressure, host-read, overflow, and soft reset.
- Writeback 0 color-processing registers define HDR multiply, gamut remap matrix A/B coefficients, output gamma control/LUT access, and RAMA/RAMB piecewise region controls through region 32-33. Its perfmon surface is `mmDC_PERFMON27_*`.
- MPCC instances 0-5 define repeated top-level composition registers: top selection, BOT selection, opp/id-lut selection, control, status, alpha multiplier, background color, pre-multiplied alpha, and SM control.
- MPCC OGAM instances 0-5 define repeated output-gamma and gamut-remap surfaces: OGAM control/LUT access, RAMA/RAMB start/slope/base/end/offset/region controls, gamut remap coefficient format/mode, and A/B gamut-remap matrices.
- MPC config defines global clock, soft reset, CRC control/results, perfmon event control, bypass background, host read, DPP/pending status, per-plane vupdate lock sets 0-5, and `mmMPC_DWB0_MUX`.
- MPC output CSC defines output mux and denorm controls for outputs 0-5, shared CSC coefficient format, and per-output CSC mode and A/B matrix coefficients for outputs 0-5.
- The final visible RMU block defines global RMU control/memory power and the start of `mmMPC_RMU0_SHAPER_*`: shaper control, offsets, scales, LUT access, write-enable mask, RAMA start/end controls, and RAMA region entries through `REGION_10_11`.

## Control Flow

There is no direct control flow in this chunk. All content is compile-time register-address data consumed by AMDGPU display code through macros that paste register names and compute addresses from `BASE_IDX` plus offset.

Runtime control flow reaches these constants indirectly when DCN 3.0 display code configures DSC compression, writeback capture, MPC composition, MPCC output gamma/gamut remapping, output CSC, RMU shaper state, performance counters, CRCs, soft resets, and related power/clock controls. The sequencing, validation, polling, and interrupt handling logic lives in consuming driver modules, not in this header.

## State And Data Effects

- The header segment allocates no runtime storage and mutates no state by itself.
- The constants are state-critical indirectly: incorrect offsets or base indices can route MMIO reads/writes to the wrong DCN hardware block.
- `_BASE_IDX 2` appears on DSC/DWB/perfmon display-decode blocks in this range; `_BASE_IDX 3` appears on MPC/MPCC/RMU blocks. Consumers rely on this split when translating offsets to SOC register addresses.
- Instance symmetry is a major data invariant. DSC2-5, MPCC0-5, MPCC_OGAM0-5, and MPC_OUT0-5 are laid out as parallel macro families, and consumer code may assume those families can be selected mechanically by instance number.
- LUT/index/data register pairs expose indirect stateful programming surfaces. For OGAM, DWB OGAM, and RMU shaper programming, consumers must drive index/data/control registers in the required hardware order.
- Perfmon registers expose counter state but do not define event IDs or sampling policy in this chunk.

## Dependencies

- This file depends on the surrounding include guard and the rest of `dcn_3_0_0_offset.h` for adjacent address blocks not fully visible here.
- Field-level meaning depends on the matching DCN 3.0.0 shift/mask header, normally `dcn_3_0_0_sh_mask.h`; this offset header provides addresses only.
- Address computation depends on AMDGPU/DC register helper macros such as register-list initializers and `BASE(...)`/`SR(...)`-style accessors outside this chunk.
- Hardware base-address segment tables outside this file interpret `_BASE_IDX 2` and `_BASE_IDX 3`.
- Functional dependencies are spread across AMD display subsystems: DSC encoder/control code, writeback code, MPC/MPCC programming, color pipeline/gamma/gamut code, CRC/perfmon helpers, and power/reset paths.
- The numeric values are implicitly generated from an ASIC register database. Manual edits require synchronization with the generator or hardware specification.

## Risks And Invariants

- The chunk begins in the middle of a DSCC1 block. The `mmDSCC1_DSCC_PPS_CONFIG14` offset itself is immediately before the requested range, while its `_BASE_IDX` macro is the first visible line. A per-file merge must join this with the previous chunk before treating the DSCC1 block as complete.
- The chunk ends in the middle of the RMU shaper block. Later `mmMPC_RMU0_SHAPER_RAMA_*`, RAMB, and any additional RMU shaper registers are outside this range.
- Offset/base-index pairs must remain paired exactly. Generated register accessors often refer to both names mechanically, so a missing `_BASE_IDX` or wrong base index can cause compile failures or misaddressed MMIO.
- Repeated instance families must remain symmetrical unless the hardware spec explicitly differs. Editing only one of DSC2-5, MPCC0-5, MPCC_OGAM0-5, or MPC_OUT0-5 risks breaking a single pipe or output while other instances continue to work.
- Apparent gaps are hardware-defined. For example, perfmon blocks and MPC config ranges are not purely dense after every register; consumers should not infer missing registers by filling gaps.
- This header does not encode access semantics such as read-only, write-one-to-clear, polling requirements, double-buffering, or lock/update ordering. Those rules must come from masks/specs and consuming code.

## Unresolved Cross-Chunk References

- The earlier part of `dce_dc_dsc1_dispdec_dscc_dispdec`, including the block comment and `mmDSCC1_DSCC_PPS_CONFIG14`, is before line 12955.
- The remainder of `dce_dc_mpc_mpc_rmu_dispdec` is after line 15507.
- Field masks, shifts, and bit definitions for all registers are outside this chunk.
- Register consumers that map these macros into structs, register lists, and hardware programming sequences are outside this chunk.
- The exact generated-source metadata and ASIC database used to produce these offsets is not visible in this source slice.


### chunk_9112040c8f17_0007 lines 15508-18022

# Chunk Research: chunk_9112040c8f17_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 15508-18022

## Scope

This chunk is the final slice of the DCN 3.0.0 register offset header. It contains only preprocessor definitions and address block comments; there are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts mid-block in the `MPC_RMU0` register-offset family, continues through `MPC_RMU1` and `MPC_RMU2` shaper/3DLUT offsets, then covers DC perfmon, HPO top, ABM, HDA/Azalia, VGA indirect, stream, endpoint, and input endpoint indirect register names. It ends with the file-level `#endif`.

## APIs And Data Defined

- The chunk defines 2,280 preprocessor constants consumed as hardware register offsets or indirect indices.
- `mm*` macros name memory-mapped register offsets, usually paired with `<name>_BASE_IDX` macros. In this range, most display-controller `mm*` base-index values are `3`; HDA/Azalia controller registers use base index `1`; Azalia endpoint immediate command interface registers use base index `0`.
- `ix*` macros name indexed/indirect register offsets for VGA sequencer/CRT/graphics/attribute spaces and Azalia codec, descriptor, sink-info, CRC, stream, endpoint, and input endpoint spaces.
- The first 343 visible definitions are a continuation of an earlier MPC RMU address block. The visible part finishes `MPC_RMU0` shaper RAM A/B regions and 3DLUT registers, then defines the same shaper, RAM region, and 3DLUT families for `MPC_RMU1` and `MPC_RMU2`.
- The first complete address block in this chunk is `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON28`, `DME4`, `DME5`, and `DME6` counters/control/memory-control offsets at base address comment `0x264f0`.
- `dce_dc_hpo_hpo_top_dispdec` defines HPO top clock, reset, PHY/link MUX, debug, and `DC_PERFMON29` offsets at base address comment `0x1a698`.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm5_dispdec` define six repeated ABM instances. Each block has 120 macros covering backlight PWM levels/duty cycle/update rate/register locks, ABM control and IPCSC coefficient selection, ACE slopes/thresholds/misc controls, luma statistic counters, histogram sample and result registers, and `BL_MASTER_LOCK`.
- `dce_dc_hda_azcontroller_azdec` defines HDA/Azalia controller registers such as CORB/RIRB pointers and controls, wall-clock counter aliases, wake control/status, global capabilities/control/status, stream sync, interrupt control/status, and debug controls.
- Azalia endpoint/input endpoint top-level blocks define immediate command interface data/index registers for output and input endpoints.
- VGA indirect blocks define classic `ixSEQ00`-`ixSEQ04`, `ixCRT00`-`ixCRT22`, `ixGRA00`-`ixGRA08`, and `ixATTR00`-`ixATTR14` index values.
- Azalia codec-related indirect blocks define F2 codec converter, pin, audio descriptor, sink information, CRC result, root/function parameter, stream latency, output endpoint, and input endpoint register indices.
- `azf0stream0_streamind` through `azf0stream15_streamind` are 16 repeated stream blocks, each defining FIFO size, latency counter control, worst-case latency, cumulative latency, and cumulative request count indices.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind` are 8 repeated output endpoint blocks, each defining 71 codec converter/pin/audio descriptor/sink/audio-status indices from `0x0001` through `0x006e` with gaps matching the hardware index map.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind` are 8 repeated input endpoint blocks, each defining 23 input converter and input pin/control indices from `0x0001` through `0x0068`.

## Control Flow

There is no runtime control flow in this chunk. The file is a generated-style offset map included by AMDGPU/DC display code and compiled through macro expansion.

Runtime behavior occurs in consumers outside this file when register access helpers combine a macro such as `mmABM0_DC_ABM1_CNTL` or `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL` with the correct access path. `mm*` offsets are used for direct MMIO register reads/writes, while `ix*` offsets are used with the relevant indirect-index/data mechanisms for VGA or Azalia codec spaces.

## State And Data Effects

- This header directly mutates no state and allocates no storage.
- Its constants are compile-time state shared across the display driver. If an offset is used by a register access macro, the value determines which hardware register or indirect index is read or written.
- Hardware-visible state affected by consumers includes MPC RMU shaper and 3DLUT programming, display performance counters, HPO control/debug registers, ABM/backlight behavior, HDA/Azalia audio controller and codec state, VGA indexed registers, stream latency counters, endpoint pin controls, sink information, CRC results, and input endpoint status/infoframe registers.
- The repeated ABM, endpoint, input endpoint, and stream blocks rely on instance-numbered macro names rather than arrays or tables in this header.

## Dependencies

- The chunk depends on the file-level include guard and earlier header context outside the requested range. The closing `#endif` at line 18022 terminates that guard or conditional.
- Consumers must include the matching register mask/shift header, typically a sibling generated header, to interpret fields within these offsets.
- `mm*` macros depend on AMD display register access infrastructure that understands base-index values and address spaces. The base-index suffixes are not meaningful by themselves without those accessors.
- `ix*` macros depend on indirect access pathways for VGA and HDA/Azalia endpoint spaces; their numeric values are local indices, not normal MMIO offsets.
- The visible address block comments encode hardware block grouping and base address hints, but they are comments only. Any tooling that reconstructs register maps must parse them separately from the `#define` constants.

## Risks And Invariants

- The chunk starts in the middle of the `MPC_RMU0` family. A standalone parser must not assume line 15508 begins a complete address block or complete macro family.
- The final `#endif` is visible here, but its opening directive is outside this chunk. Removing or duplicating it would break the whole header, not just this range.
- Macro names are part of the driver ABI at source level. Renaming a define can break consumers even if the numeric value remains correct.
- Numeric offsets must remain aligned with the exact DCN 3.0.0 hardware register map. A one-line insertion, deletion, or copy/paste drift in repeated generated blocks could route reads or writes to the wrong hardware register.
- Base-index values are as important as offsets for direct `mm*` registers. Using an offset with the wrong base index can address the wrong register aperture.
- Repeated blocks intentionally reuse the same indirect numeric indices for different endpoint or stream instances. They differ by macro prefix and by the selected indirect target, not by the literal index value.
- Some register-number sequences have gaps, such as Azalia codec endpoint indices. Those gaps appear intentional and should not be compacted by automated normalization.
- Because this is a generated hardware header, manual edits are high risk unless validated against the generator or authoritative register database.

## Unresolved Cross-Chunk References

- The beginning of the file, include guard, licensing/header context, and earlier address blocks are outside this chunk.
- The `MPC_RMU0` address block begins before line 15508, so the exact addressBlock comment and base address for the first visible continuation are unresolved here.
- Field masks, bit shifts, reset values, and semantic descriptions for these registers are not in this offset header slice.
- All code that reads or writes these macros is outside the requested range. Cross-checking actual access patterns requires searching AMDGPU/DC display, audio, ABM, MPC, HPO, and Azalia code.
- The source or generator that produced the repeated ABM, endpoint, stream, and input endpoint blocks is not visible in this chunk.

