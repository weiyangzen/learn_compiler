# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8e1633556ea6_0001: lines 1-2678
- chunk_12775b9658da_0002: lines 2679-5220
- chunk_84ba146f46f8_0003: lines 5221-7837
- chunk_16b4251737c1_0004: lines 7838-10387
- chunk_4993b0a134ad_0005: lines 10388-12978
- chunk_02a0319ad4c6_0006: lines 12979-15574
- chunk_2ce0f9429ef9_0007: lines 15575-16273

## Synthesized Findings

### chunk_8e1633556ea6_0001 lines 1-2678

# Chunk Research: chunk_8e1633556ea6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 1-2678

## Scope

This chunk is the opening slice of the generated DCN 3.0.2 register-offset header. It starts with the AMD MIT-style license, opens the `_dcn_3_0_2_OFFSET_HEADER` include guard, and then defines preprocessor constants for display-core register offsets and their `*_BASE_IDX` segment selectors.

The range is data-only C preprocessor content. It contains no structs, functions, inline helpers, enums, or executable statements. The visible address blocks cover early display register groups: VGA/MMHUBBUB, DCCG clocking, DMU/DMCU/DMCUB, interrupt handling, writeback/MMHUBBUB, HDA/Azalia audio, DCHUBBUB, VM request, HUBP0, HUBP1, and the beginning of HUBP2. The chunk ends mid-pair at `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C`; that macro's corresponding `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C_BASE_IDX` is outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants hold register offsets, for example `mmDCCG_AUDIO_DTO0_PHASE 0x00ac`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x0509`, and `mmHUBP0_DCSURF_PRI_VIEWPORT_START 0x05e9`.
- `mm<REGISTER>_BASE_IDX` constants hold the segment index used by register-construction macros in display code. In this chunk the most visible values are `0`, `1`, and `2`; most DCN display blocks use base index `2`, while earlier VGA/DCCG definitions also use indexes `0` or `1`.
- The chunk has 2,380 visible `#define` lines including the include guard. Excluding the guard, it contains 1,190 non-`BASE_IDX` offset-style macros and 1,189 visible `BASE_IDX` macros; the one-count difference is caused by the chunk ending immediately after an offset macro.
- Several register names intentionally share the same offset, especially legacy VGA indexed/data aliases such as `mmCRTC8_IDX`/`mmCRTC8_DATA`, `mmATTRDW`/`mmATTRX`/`mmATTRDR`, and `mmGENMO_WT`/`mmGENS0`/`mmGENENB`.

Major visible register families include:

- VGA and legacy indexed register aliases: `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, `mmCRTC8_*`, `mmSEQ8_*`, `mmDAC_*`, `mmGEN*`.
- DCCG display clocking and DTO controls: PHY PLL pixel-rate resync, DP DTO phase/modulo registers, DISPCLK/DPPCLK/DSCCLK DTO controls, audio DTO, VSYNC latch/counter registers, soft reset, and SYMCLK clock enable/disable controls.
- DC perf monitors: `mmDC_PERFMON0_*` through `mmDC_PERFMON7_*` appear in repeated address blocks with the same counter/control/status shape.
- DMU/DMCU/DMCUB firmware and mailbox registers: power-gating domains, DMCU firmware/RAM access, interrupt masks, master/slave communication registers, DMCUB memory regions, inbox/outbox registers, scratch registers, timer registers, and fault/status registers.
- Interrupt handling and destinations: `mmDISP_INTERRUPT_STATUS*`, GPU timer snapshot positions, block-specific interrupt destination registers, and DMCU interrupt routing.
- MMHUBBUB/MCIF writeback and VGA interface: MCIF writeback buffer manager, buffer addresses and sizes, watermarks, warmup configuration, memory power/clock/reset controls, and outstanding counters.
- HDA/Azalia audio: stream index/data pairs for streams 0-15, output endpoint pairs 0-7, input endpoint pairs 0-7, controller registers, root codec verbs/responses, wall clock, FIFO, and performance monitor block.
- DCHUBBUB and VM: SDPIF address/aperture registers, return-path DCC/CRC controls, arbitration/watermark registers, VTG controls, timeout/debug/performance controls, VM context 0-15 page table registers, default/fault address registers.
- HUBP instances: complete HUBP0 and HUBP1 hubp/hubpreq/hubpret/cursor/perfmon register groups and the start of HUBP2 hubp registers.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code that constructs MMIO register addresses at compile time or initialization time.

The typical consuming flow is:

1. A DCN 3.0.2 source file includes `dcn_3_0_2_offset.h` and the matching `dcn_3_0_2_sh_mask.h`.
2. Register-list macros paste a symbolic register name into `mm<name>` and `mm<name>_BASE_IDX`.
3. Helper macros combine the offset with a base segment, commonly using expressions shaped like `BASE(mm<name>_BASE_IDX) + mm<name>` or `DCE_BASE.instance[0].segment[mm<name>_BASE_IDX] + mm<name>`.
4. The resulting addresses are stored in register tables or passed to MMIO read/write/update helpers.

This chunk therefore influences control flow only indirectly: a bad offset or base index sends later register access to the wrong hardware address, which can change display initialization, clock programming, memory request scheduling, VM setup, cursor behavior, audio setup, or interrupt handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO addresses.
- State affected by consumers includes display clocks and DTOs, power-gated domains, DMCU/DMCUB firmware control, DCHUBBUB arbitration and watermarks, VM context programming, MCIF writeback buffers, HDA/Azalia audio registers, HUBP surface/cursor/request state, and DC performance counters.
- The paired `*_BASE_IDX` values are part of the address calculation state: the same offset value can mean a different absolute register if paired with the wrong segment index.
- Because this is a generated header, ordering is not itself an executable invariant, but consistent naming and paired macro presence are required by token-pasting consumers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header for the DCN 3.0.2 resource implementation.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`; it supplies masks and shifts for many of the registers whose offsets are defined here.
- Base-address data comes from generated SoC base structures/macros such as `DCE_BASE`, `BASE(...)`, or related per-IP base macros. This header only supplies the segment index, not the segment address table.
- Register access depends on AMD display helpers such as `dm_read_reg_func`, `dm_write_reg_func`, `generic_reg_update_ex`, and register-table initialization macros in the DC code.
- Neighbor generated offset headers such as `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, and `dcn_3_0_3_offset.h` define closely related register maps; many offsets in this chunk match those variants, but DCN 3.0.2 must still be treated as its own ASIC contract.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing one numeric offset or base index can silently redirect MMIO to the wrong register.
- Offset/base pairs must remain paired. This requested range ends before the base-index macro for `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, so chunk-local checks will falsely report an unmatched offset unless they account for cross-chunk continuation.
- Token-pasting consumers require exact macro names. Renaming a macro, changing an instance number, or changing suffix order can break compilation even if the numeric value remains correct.
- Shared offsets are sometimes intentional aliases, especially in VGA and indexed/data blocks. A duplicate-value detector must not assume every repeated offset is an error.
- Some repeated blocks are instance-strided, such as HUBP0 at base address `0x0`, HUBP1 at `0x370`, and HUBP2 beginning at `0x6e0`. Copying one instance's names or base indexes into another instance incorrectly would compile but target the wrong plane.
- Performance monitor blocks repeat a common register shape with different prefixes and base addresses. Consumers may depend on that regularity when building register tables.
- The include guard opens in this chunk but closes far later in the file. This range is not a syntactically complete standalone header.
- Manual formatting or regeneration must preserve the `mm` prefix and `_BASE_IDX` suffix convention because those are part of the macro API, not decoration.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_0_2_offset.h` after line 2678 contains the missing `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C_BASE_IDX`, the remainder of HUBP2, later HUBP instances, additional display blocks, and the closing `#endif`.
- The matching `dcn_3_0_2_sh_mask.h` bit definitions are outside this chunk; field-level semantics cannot be verified from offsets alone.
- Absolute register addresses cannot be resolved without the generated base-address structures and `BASE(...)`/`DCE_BASE` definitions used by consumers.
- The code paths that actually program these registers are outside the chunk, primarily in DCN 3.0.2 resource, HUBP, DCHUBBUB, DCCG, DMCUB, IRQ, clock, and audio implementation files.
- The generator or source database for this ASIC register map is not visible here, so the authoritative reason for gaps, aliases, and block-specific base index choices remains external.


### chunk_12775b9658da_0002 lines 2679-5220

# Chunk Research: chunk_12775b9658da_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 2679-5220

## Scope

This chunk is a middle slice of the AMD DCN 3.0.2 generated register-offset header. It contains only preprocessor constants: `mm...` register-address macros and their matching `..._BASE_IDX` macros. There are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts inside the HUBP2 block that began before line 2679 and ends inside the DPP2 `CNVC_CFG` block that continues after line 5220. Most complete content in this slice covers display pipe instances 2 through 5 for HUBP/HUBPREQ/HUBPRET/cursor/perfmon registers, then DPP instances 0 and 1, plus the start of DPP instance 2.

## APIs And Data Defined

- The chunk exports compile-time macro names that act as the register-address API for DCN302 resource construction and lower-level register helpers.
- Each usable register has two related macros: an address macro such as `mmHUBPREQ2_DCSURF_SURFACE_PITCH` and a base-index macro such as `mmHUBPREQ2_DCSURF_SURFACE_PITCH_BASE_IDX`.
- The visible base-index values are `2` for all macros in this chunk, except the chunk starts with a continuation line from a previous block whose base address comment is outside the range.
- Address block comments group the macros by hardware unit and instance. Visible complete or partial groups include:
  - HUBP2 continuation: request-size, control, clock, VMPG, debug, and measure-window macros at lines 2679-2693.
  - HUBPREQ2, HUBPRET2, CURSOR0_2, and DC_PERFMON8 at lines 2698-2943.
  - HUBP3, HUBPREQ3, HUBPRET3, CURSOR0_3, and DC_PERFMON9 at lines 2948-3237.
  - HUBP4, HUBPREQ4, HUBPRET4, CURSOR0_4, and DC_PERFMON10 at lines 3242-3531.
  - HUBP5, HUBPREQ5, HUBPRET5, and CURSOR0_5 at lines 3536-3803.
  - DPP0 top, CNVC config/current cursor, DSCL scaler, CM color-management, and DC_PERFMON11 at lines 3807-4494.
  - DPP1 top, CNVC config/current cursor, DSCL scaler, CM color-management, and DC_PERFMON12 at lines 4499-5186.
  - DPP2 top and the beginning of CNVC_CFG2 at lines 5191-5220.
- The largest groups in this chunk are the `CM0_*` and `CM1_*` color-management sections, each with 500 macro lines. These include gamut remap, post CSC, gamma correction RAM A/B regions, blend gamma, shaper LUT/RAM, 3D LUT, memory power, and debug index/data registers.
- HUBPREQ instance groups each contain 162 macro lines and define surface pitch/address/meta-address, flip control/status, TTU/QoS, VM aperture/TLB, blanking, destination, prefetch, vblank, flip, nominal, delivery, cursor, and memory-power registers.

## Control Flow

This range has no direct runtime control flow. Its control effect is compile-time macro expansion:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` and uses register-list macros to populate static register tables for DCN302 hardware blocks.
- The HUBP path uses `HUBP_REG_LIST_DCN30(id)` through `hubp_regs(id)` to construct per-instance `struct dcn_hubp2_registers` entries. For `id` values visible here, `SRI(..., HUBPREQ, id)` and related macros resolve to names such as `mmHUBPREQ2_DCN_DMDATA_VM_CNTL` and their base-index companions.
- The DPP path uses `DPP_REG_LIST_DCN30(id)` through `dpp_regs(id)` to construct `struct dcn3_dpp_registers` entries. For instances visible here, `SRI(..., CM, id)`, `SRI(..., CNVC_CFG, id)`, `SRI(..., DSCL, id)`, `SRI(..., DPP_TOP, id)`, and `SRI(..., CNVC_CUR, id)` resolve to macros such as `mmCM1_CM_CONTROL`, `mmCNVC_CFG1_PRE_DEGAM`, and `mmDPP_TOP2_DPP_CONTROL`.
- At runtime, DC register helper code reads or writes the addresses embedded in those static tables. The sequencing, validation, masking, and field updates are outside this chunk.

## State And Data Effects

- The chunk defines no storage and mutates no state by itself.
- It contributes constant register addresses and base-index selectors that become part of static register-table initializers in compiled driver code.
- Incorrect values here would affect hardware state indirectly by making register helper calls target the wrong MMIO offset or wrong base-address space.
- The macro naming encodes instance identity. For example, `HUBPREQ2`, `HUBPREQ3`, `HUBPREQ4`, and `HUBPREQ5` are separate display-pipe register sets with repeated field families and different numeric offsets.
- The repeated blocks establish positional and naming invariants used by generic per-instance register-list macros. A missing or renamed macro can become a compile-time failure; a wrong numeric literal can compile successfully but direct runtime MMIO to the wrong register.

## Dependencies

- The file-level include guard and license header are outside this line range but apply to the whole header.
- The direct DCN302 consumer found in this subset is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which includes this offset header alongside `dcn_3_0_2_sh_mask.h`.
- Register-list macro definitions are outside this file, especially `HUBP_REG_LIST_DCN30` in `display/dc/hubp/dcn30/dcn30_hubp.h` and `DPP_REG_LIST_DCN30` in `display/dc/dpp/dcn30/dcn30_dpp.h`.
- Field shift/mask dependencies live in the sibling generated header `dcn_3_0_2_sh_mask.h`. The address macros in this chunk are useful only when matched with compatible field masks.
- The macro names follow AMD display naming conventions consumed by helper macros such as `SRI`, `HUBP_SF`, and `TF_SF`; those helper definitions and the target register structs are outside this chunk.
- Many offsets mirror nearby DCN generation headers, but this chunk must be treated as DCN 3.0.2-specific because some numeric offsets differ across versions.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 2679 is a continuation of the preceding HUBP2 block, and line 5220 is inside the `CNVC_CFG2` block; a merge step must combine this with neighboring chunk reports to understand the complete file.
- The header is generated-style data. Manual edits are risky because the visible macros must stay synchronized with hardware register specifications, the sibling shift/mask header, and the register-list macros that reference them.
- Address/base-index pairs are an invariant. Every visible address macro should retain a matching `_BASE_IDX` macro; dropping either side breaks `SRI`-style initializers.
- Instance repetition is an invariant. HUBP/HUBPREQ/HUBPRET/CURSOR/PERFMON blocks repeat across instances with predictable but not always trivially computed offsets. Automated refactors should not assume every instance can be generated by adding a fixed stride without checking the hardware tables.
- CM color-management blocks are dense and high impact. Errors in gamma, gamut, shaper, blend, or 3D LUT offsets may only appear as display color corruption, power-management faults, or difficult-to-diagnose hardware programming failures.
- DPP2 is partial in this chunk. Any local analysis that says DPP2 lacks later CNVC, DSCL, or CM registers would be a chunk-boundary artifact, not a file-level fact.

## Unresolved Cross-Chunk References

- The beginning of the HUBP2 block, including its `addressBlock` comment and earlier surface/viewport macros, is before line 2679.
- The remainder of `CNVC_CFG2` and later DPP2/DPP3/DPP4 blocks are after line 5220.
- The file-level include guard closing, later register families, and any final macro coverage are outside this chunk.
- The sibling `dcn_3_0_2_sh_mask.h` must be checked separately to verify that all field masks and shifts align with these register addresses.
- Runtime behavior of the register tables is in DCN302 resource creation and block implementation files outside this header; this chunk only exposes the offset constants those implementations consume.


### chunk_84ba146f46f8_0003 lines 5221-7837

# Chunk Research: chunk_84ba146f46f8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 5221-7837

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header slice. It contains preprocessor `#define` constants for memory-mapped display registers and their `*_BASE_IDX` segment selectors. It has no C declarations, functions, structs, enums, or executable code.

The range starts inside the `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` address block and ends inside the first `dce_dc_optc_otg0_dispdec` address block. The visible register span runs from `mmCNVC_CFG2_FCNV_FP_SCALE_B` at offset `0x0fac` through `mmOTG0_OTG_H_BLANK_START_END` at offset `0x1b2b`.

## APIs And Data Defined

- The chunk exposes macro constants consumed by the AMD display driver register-access layer. For each visible register, the normal pattern is one `mm...` offset macro plus one `mm..._BASE_IDX` macro.
- The visible range contains about 1,202 register offset macros and 1,201 complete base-index macros. The mismatch is because the chunk ends at `mmOTG0_OTG_H_BLANK_START_END`; its `_BASE_IDX` pair appears on the next source line outside this chunk.
- DPP instance coverage includes the tail of DPP2 color conversion setup, then complete/mostly complete DPP2, DPP3, and DPP4 blocks:
  - `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON13`
  - `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON14`
  - `DPP_TOP4`, `CNVC_CFG4`, `CNVC_CUR4`, `DSCL4`, `CM4`, and `DC_PERFMON15`
- OPP and output-side coverage includes FMT, DPG, OPPBUF, OPP pipe, and OPP pipe CRC blocks for OPP instances 0 through 4, plus shared OPP top, DSCRM0 through DSCRM4 DSC-forward config registers, `DC_PERFMON16`, ODM0 through ODM4 input registers, and the first OTG0 horizontal timing registers.
- The large `CM2`, `CM3`, and `CM4` sections define color-management register offsets for post-CSC matrices, gamut-remap matrices, bias controls, gamma correction controls, prescale controls, 1D/3D LUT index/data/control paths, output CSC controls, and denormalization/clamp controls.

## Control Flow

There is no direct control flow in this chunk. At compile time, including this header makes the macros available to DCN 3.0.2 driver code. At runtime, the control flow is indirect:

- DCN 3.0.2 resource code includes this header together with `dcn_3_0_2_sh_mask.h`.
- Register helper macros in the display driver concatenate register names and compute MMIO addresses from `DCE_BASE.instance[0].segment[mm..._BASE_IDX] + mm...`, sometimes with an instance offset.
- Higher-level display code then reads, writes, waits on, or updates register fields through helpers such as `dm_read_reg_soc15`, `dm_write_reg_soc15`, `generic_reg_update_soc15`, and block-specific register-list construction macros.

The chunk therefore contributes constants to many possible display paths, but it does not itself decide when CNVC, DSCL, CM, FMT, ODM, OTG, performance-counter, CRC, or DSC-forward registers are accessed.

## State And Data Effects

- The macros have no storage and no runtime state by themselves.
- Their values affect hardware state whenever consuming code writes registers through the computed MMIO addresses.
- `*_BASE_IDX` is part of the address identity, not metadata. Most visible macros use base index `2`, while some earlier VGA-style blocks outside this chunk use other base indices. A correct base index is required to select the correct `DCE_BASE` segment before adding the register offset.
- DPP2/DPP3/DPP4 register groups are instance-specific. Their numeric offsets encode per-pipe register layout, so consumers normally select the right macro family by compile-time block/id macros rather than by a runtime array in this header.
- OPP/FMT/DPG/ODM/DSCRM visible groups follow repeated instance spacing in the offset values, making positional consistency across instances important for multi-pipe display configuration and diagnostics.

## Dependencies

- The file-level include guard and license are outside this chunk; this range depends on the enclosing `#ifndef _dcn_3_0_2_OFFSET_HEADER` region that starts near the top of the file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header and the paired `dcn_3_0_2_sh_mask.h` header for DCN 3.0.2 register offsets and field masks.
- Field-level dependencies live in `dcn_3_0_2_sh_mask.h`; this chunk only names register addresses, not bit shifts or masks.
- Address calculation depends on display core base-address data such as `DCE_BASE.instance[0].segment[]`, used by SOC15 register helper macros.
- Comparable DCN offset headers (`dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, `dcn_3_0_3_offset.h`, and older DCN/DCE headers) contain matching macro families. These are useful for cross-ASIC comparison but are not included by this file.

## Risks And Invariants

- Generated-header drift is the main risk. Any wrong numeric offset or base index can redirect a register read/write to the wrong display register or segment with little compile-time warning.
- Offset and `_BASE_IDX` pairs must stay together. This chunk visibly violates pair completeness only because of the artificial chunk boundary at line 7837; the next line supplies `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX`.
- Macro names are part of token-pasting APIs. Renaming `mmCNVC_CFG2_*`, `mmDSCL3_*`, `mmCM4_*`, `mmFMT0_*`, `mmODM4_*`, or similar identifiers can break register-list macros even if the numeric value is unchanged.
- Instance-family consistency matters. DPP2, DPP3, and DPP4 define nearly parallel CNVC/DSCL/CM/perfmon blocks; OPP0 through OPP4 and ODM0 through ODM4 repeat with fixed-looking spacing. A missing or shifted entry in one instance can break only that display pipe and be hard to catch in non-exhaustive tests.
- This chunk starts after the beginning of the `CNVC_CFG2` block, so local analysis cannot prove that the visible CNVC_CFG2 section is complete or aligned from its first register.
- The header has no type checking. All consumers see raw integer-like macros, so swapped offsets, copied base indices, or stale generated data may compile cleanly.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` is before line 5221; earlier CNVC_CFG2 pixel-format, format-control, bias, and scale registers are outside this chunk.
- The `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX` macro and the rest of OTG0 timing/control/status registers continue after line 7837.
- The file-level include guard, the first address blocks, and the final `#endif` are outside this chunk.
- Paired field masks and shifts for all visible registers are in `dcn_3_0_2_sh_mask.h`, not in this chunk.
- The concrete register-list tables and call sites that choose these macros for DPP, OPP, ODM, OTG, DSCRM, and performance-counter programming are outside this header.
- The generator or authoritative register database used to produce this offset header is not visible in this source range.


### chunk_16b4251737c1_0004 lines 7838-10387

# Chunk Research: chunk_16b4251737c1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 7838-10387

## Scope

This chunk is a generated-style register offset slice for AMD DCN 3.0.2 display hardware. It contains preprocessor constants only: every hardware register has a `mm...` offset macro and usually a paired `mm..._BASE_IDX` macro. The chunk does not contain functions, structs, enums, include guards, or field masks.

The requested line range starts inside the `OTG0` address block: `mmOTG0_OTG_H_TOTAL` and its base index are just before the chunk at lines 7835-7836, while line 7838 begins at `mmOTG0_OTG_H_BLANK_START_END_BASE_IDX`. The range ends inside the `DP2` address block at `mmDP2_DP_GSP10_CNTL_BASE_IDX`; the final `DP2` entries `GSP11_CNTL` and `GSP_EN_DB_STATUS` continue immediately after the chunk.

Within the requested range there are 2,417 `#define` lines, 1,209 visible `_BASE_IDX` definitions, and 34 visible `addressBlock` comments. All visible `_BASE_IDX` constants are `2`, indicating these offsets are added through DCN base segment index 2 by consuming register-list macros.

## APIs And Data Defined

The public surface of this chunk is its macro namespace. Consumers include this header and use token-pasting helpers such as `SR`, `SRI`, and `SRII` in `dcn302_resource.c` to compute absolute register addresses as `BASE(mm..._BASE_IDX) + mm...`.

Visible register families include:

- Partial `OTG0` timing-generator offsets for horizontal/vertical timing, trigger controls, flow control, stereo, snapshots, interrupts, CRC windows/data, global sync, dynamic refresh rate, DTO, DSC start position, pipe update status, and spare register.
- Complete `OTG1` through `OTG4` blocks. Each is a repeated timing-generator instance with the same logical register names as `OTG0`, but with instance-specific offsets. The block comments show base address increments of `0x200`, `0x400`, `0x600`, and `0x800` for `OTG1` through `OTG4`.
- OPTC miscellaneous registers such as `OPTC_INPUT_GLOBAL_CONTROL`, `OPTC_DATA_SOURCE_SELECT`, `OPTC_INPUT_CLK_CONTROL`, and stereo-control aliases, plus `ODM_MEM_PWR_CTRL` and GSL source selection.
- DC perf monitor blocks for OPTC and DIO, exposing performance counter control, state, current value, high, and low registers.
- DIO I2C/DDC registers for setup, speed, transaction slots, data, EDID detect, and read-request interrupt handling.
- DIO misc registers including scratch registers, memory power controls/status, clock controls, soft reset, HDMI RX status timer, and generic interrupt message/clear registers.
- HPD0 through HPD4 hot-plug-detect blocks, each exposing interrupt status/control, HPD control, fast training control, and toggle filter control.
- DP AUX0 through AUX4 blocks for AUX control, software control/status/data, arbitration, interrupts, low-speed status/data, DPHY TX/RX control/status, GTC sync, and PHY wake control.
- DIG0 through DIG2 encoder-related blocks, each split into VPG packet registers, AFMT audio packet/register controls, DME controls, DIG/HDMI/TMDS frontend-backend controls, and DP link registers.
- DP0 and DP1 complete visible link blocks, and a partial DP2 link block. These define link control, pixel format, MSA, video timing, DPHY training/CRC, secondary data packets, MST/MSE allocation, MSO, DSC, metadata, ALPM, and GSP controls.

## Control Flow

There is no runtime control flow in this range. The chunk is declarative preprocessor data.

Compile-time control happens indirectly through macro expansion in the DCN 3.0.2 resource layer:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` together with the matching `dcn_3_0_2_sh_mask.h`.
- Register-list macros paste names such as `mmOTG3_OTG_CONTROL_BASE_IDX` and `mmOTG3_OTG_CONTROL` into initializer expressions.
- `BASE(seg)` expands a base-index macro into `DCN_BASE__INST0_SEG...`, then adds the visible offset macro to produce an address stored in driver register tables.
- Higher-level DC code later uses those tables for MMIO reads/writes. This chunk does not perform the reads/writes itself and does not encode sequencing constraints beyond preserving register identity and address arithmetic.

## State And Data Effects

The chunk creates no runtime storage and mutates no state by itself. Its state impact is indirect: any driver object initialized from these macros will use these constants as the hardware MMIO addresses for DCN 3.0.2 display timing, link, AUX, HPD, I2C, audio packet, and performance monitor operations.

The paired offset/base-index convention is the main data invariant. A register macro such as `mmDP2_DP_LINK_CNTL` gives the per-segment offset (`0x2308` in this chunk), while `mmDP2_DP_LINK_CNTL_BASE_IDX` selects the DCN base segment (`2`). Both values must match the same physical register; if either half is wrong, resource initialization can silently point a register-table slot at the wrong MMIO address.

Repeated instance blocks are also positional state. OTG, HPD, AUX, VPG/AFMT/DME/DIG, and DP blocks follow regular per-instance naming and offset spacing. Consumers generally select an instance by macro name construction rather than by iterating over this file, so a missing or inconsistently named macro fails compilation, while a wrong value compiles and becomes a hardware-addressing bug.

## Dependencies

The direct dependency is the AMDGPU/DCN register infrastructure:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header.
- The same resource file defines `BASE_INNER`, `BASE`, `SR`, `SRI`, and `SRII`, which consume the `_BASE_IDX` and offset macros visible here.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`; this offset header supplies addresses, while the shift/mask header supplies register field positions and masks.
- DCN base-address macros such as `DCN_BASE__INST0_SEG2` must be available from the included SoC/IP offset headers used by the same resource layer.
- Many names mirror adjacent ASIC offset headers (`dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, `dcn_3_0_3_offset.h`, and older DCN/DCE headers), so generated consistency across chip variants is an implicit dependency for common resource code.

## Risks And Invariants

- The chunk boundaries are not semantic boundaries. The beginning omits the first `OTG0` offset pair, and the end omits the last two `DP2` offset pairs. A merger must combine neighboring chunks before making whole-block conclusions.
- This file appears generated or register-database-derived. Manual edits are risky because the names, offsets, base indices, and block comments must remain synchronized with hardware documentation and the matching shift/mask header.
- Most errors will not be caught by type checking. A typo in a macro name may compile-fail if consumed, but an incorrect numeric address or `_BASE_IDX` can compile and cause incorrect MMIO access at runtime.
- Instance regularity is important. OTG1-OTG4, AUX0-AUX4, HPD0-HPD4, and DIG/DP0-DIG/DP2 blocks use predictable offset strides; a single out-of-pattern value should be treated as suspicious unless confirmed by the ASIC register source.
- Register names encode hardware behavior but this chunk does not define valid programming order. For example, timing, DRR, DSC, DP training, AUX, HPD, HDMI, audio, and power-control registers all need sequencing rules from driver code and hardware specs outside this chunk.
- All visible `_BASE_IDX` values are `2`. If a future generator changes only some base indices, consuming `BASE(...)` arithmetic must be checked carefully because the resource macros assume the base-index macro names are trustworthy.

## Unresolved Cross-Chunk References

- The full `OTG0` block starts before line 7838; `mmOTG0_OTG_H_TOTAL`, `mmOTG0_OTG_H_TOTAL_BASE_IDX`, and the non-base `mmOTG0_OTG_H_BLANK_START_END` are outside this chunk.
- The `DP2` block continues after line 10387 with `mmDP2_DP_GSP11_CNTL`, `mmDP2_DP_GSP11_CNTL_BASE_IDX`, `mmDP2_DP_GSP_EN_DB_STATUS`, and `mmDP2_DP_GSP_EN_DB_STATUS_BASE_IDX`.
- DIG3 and later related VPG/AFMT/DME/DIG/DP instance blocks begin after this chunk, so this range covers only DIG0-DIG2 and DP0-DP2 portions of the repeated encoder/link pattern.
- Register field masks, shifts, and semantic bit meanings are in `dcn_3_0_2_sh_mask.h`, not in this chunk.
- Runtime sequencing and error handling for these registers are in AMD display resource, link, timing-generator, AUX, HPD, and encoder code outside this header.
- The generator or authoritative register database for `dcn_3_0_2_offset.h` is not visible in the requested range, so this chunk cannot independently verify whether the numeric offsets are complete or correct.


### chunk_4993b0a134ad_0005 lines 10388-12978

# Chunk Research: chunk_4993b0a134ad_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 10388-12978

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header segment. It contains C preprocessor macros only: each hardware register has an `mm...` offset macro and, normally, a matching `mm..._BASE_IDX` macro naming the register aperture/base index used by AMDGPU display register helpers. There are no functions, structs, branches, or runtime statements in this chunk.

The line range starts in the tail of the `DP2` DisplayPort block at `mmDP2_DP_GSP11_CNTL`/`mmDP2_DP_GSP_EN_DB_STATUS`, then covers address blocks for DIO instance 3 through 5, DCIO/GPIO, DSC instance 0 through 4, DWB/writeback, MPC MPCC instance 0 through 4, all of `MPCC_OGAM0`, and the beginning of `MPCC_OGAM1`. It ends at `mmMPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17`, before that macro's `_BASE_IDX` pair and before the rest of `MPCC_OGAM1`.

Within the requested lines there are 2407 `#define mm...` entries: 1204 register-offset defines and 1203 `_BASE_IDX` defines. The one visible unpaired register define is the final boundary macro, whose `_BASE_IDX` appears after line 12978.

## APIs And Register Families

The public interface of this chunk is the set of preprocessor symbols consumed by AMDGPU display code and register-list macros. Main families visible in this range:

- `DP2` tail: `mmDP2_DP_GSP11_CNTL` and `mmDP2_DP_GSP_EN_DB_STATUS`, continuing a DP generic stream packet/control family that began before the chunk.
- `VPG3`, `VPG4`, `VPG5`: video packet generator registers for generic packet access/data, GSP frame/immediate update control, generic status, memory power, ISRC access/data, and MPEG infoframe words.
- `AFMT3`, `AFMT4`, `AFMT5`: audio format and infoframe registers, including VBI/audio packet controls, audio info, IEC 60958 words, audio CRC, ramp controls, status, interrupt status, audio source control, and memory power.
- `DME3`, `DME4`: display micro-engine control and memory-control pairs. There is no `DME5` block in this line range.
- `DIG3`, `DIG4`, `DIG5`: digital front/back-end, HDMI, TMDS, test pattern, FIFO status, CRC, lane-enable, and force-disable registers.
- `DP3`, `DP4`, `DP5`: DisplayPort link, MSA, video stream, secondary data packet, MST, test/debug, PHY/link training, DSC, ALPM, GSP, and GSP double-buffer status registers.
- `DC` and `DCIO`: generic DCIO, GPIO mask/A/Y/en, PHY aux control, UNIPHY power-down, LVTMA power-down, AUX I2C power, and reset/status registers.
- `DSC_TOP0` through `DSC_TOP4`, `DSCCIF0` through `DSCCIF4`, and `DSCC0` through `DSCC4`: display stream compression top, client interface, encoder rate-control, PPS, slice, picture dimension, debug, and memory-power offsets.
- `DC_PERFMON19` through `DC_PERFMON24`: perf counter control/state/high/low registers associated with DSC and DWB blocks.
- `DWB`: display writeback top and DWB color-processing registers, including clock/enable/reset, mux, scaler status, HDR multiplier, gamut remap, degamma/OGAM LUT and region controls.
- `MPCC0` through `MPCC4`: multi-plane composition component top select, control, alpha/multiplier, background color, bottom gain, output size, status, and CRC registers.
- `MPCC_OGAM0` and start of `MPCC_OGAM1`: MPCC output-gamma LUT control/data plus RAM A/RAM B per-channel start, slope, base, end, offset, region tables, and gamut remap coefficient registers. `MPCC_OGAM1` continues past the chunk boundary.

## Control Flow

There is no direct control flow in the source text. The effective control flow happens at C preprocessing and compile time:

- `dcn302_resource.c` includes `dcn/dcn_3_0_2_offset.h` together with the matching `dcn_3_0_2_sh_mask.h`, so DCN 3.0.2 resource construction compiles with these ASIC-specific register numbers.
- Display component headers and C files use macros such as `SR`, `SRI`, `REG`, and block-specific register-list macros to concatenate logical register names into the `mm...` symbols defined here.
- Register helper code later uses the emitted offsets and base indexes to perform MMIO reads/writes through AMDGPU display register abstractions.

The only sequencing requirement inside the chunk is declarative consistency: related register offsets are listed by address block and instance, and most register macros must be immediately paired with the corresponding `_BASE_IDX` macro used by generated register tables.

## State And Data

The chunk encodes static hardware-address data:

- Base-index `2` dominates DIO/DCIO/DSC/DWB register groups in this range; base-index `3` is used by MPC/MPCC and MPCC OGAM blocks.
- Address-block comments record generated hardware blocks and base addresses. Examples include `dce_dc_dio_dig3_vpg_vpg_dispdec` at `0x160a0`, `dce_dc_dio_dp3_dispdec` at `0xc00`, `dce_dc_wb0_dispdec_dwbcp_dispdec` at `0x0`, and `dce_dc_mpc_mpcc_ogam1_dispdec` at `0x200`.
- Repeated instances preserve regular offset families: `DIG3`/`DIG4`/`DIG5` and `DP3`/`DP4`/`DP5` advance by instance ranges, DSC blocks repeat at base addresses `0x0`, `0x170`, `0x2e0`, `0x450`, and `0x5c0`, and MPCC instances repeat at `0x0`, `0x80`, `0x100`, `0x180`, and `0x200`.
- The DWB color pipeline data includes paired RAM A/RAM B region tables for degamma and OGAM, plus gamut remap coefficient registers. These are stateful hardware register definitions, but this header stores only numeric offsets.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which directly includes this offset header for DCN 3.0.2 resources.
- The matching shift/mask header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`, required by the same register-list machinery to address fields within these offsets.
- AMD display register-helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/`, especially `REG`, `SR`, and `SRI` patterns that expand logical register lists into these `mm...` and `mm..._BASE_IDX` names.
- Common DCN component register lists for DIO, AFMT, VPG, DSC, DWB, and MPC/MPCC components, which can reuse the same symbolic register names across ASIC versions while selecting offsets from this ASIC-specific header.
- Neighboring ASIC offset headers such as `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, and `dcn_3_0_3_offset.h`, which expose related macro names with version-specific numeric offsets.

## Risks

- Offset and `_BASE_IDX` pairs must stay synchronized. A wrong base index can route an otherwise-correct offset through the wrong MMIO base aperture.
- Repeated instance blocks invite copy/paste or generator drift errors. A single misnumbered `DIG4`, `DP5`, `DSCC3`, or `MPCC4` macro can affect only one pipe/link/compressor/compositor instance and be hard to diagnose.
- The chunk includes partial address blocks at both boundaries. The leading `DP2` macros depend on context before line 10388, and the trailing `MPCC_OGAM1` region is incomplete in this chunk.
- `AFMT4` has an address-block comment but no visible `// base address:` comment in this range, unlike adjacent AFMT blocks. This may be intentional generator output, but consumers relying on comments for documentation would see an incomplete annotation.
- The DWB and MPCC OGAM register tables are dense color-pipeline programming surfaces. Incorrect offsets here risk visible color/HDR/gamma defects rather than simple feature-disable failures.
- These names are preprocessor APIs. Renaming or removing a macro can break register-list compilation even if no ordinary C symbol references it directly.

## Unresolved Cross-Chunk References

- The `DP2` address block starts before line 10388; this report sees only `DP2_DP_GSP11_CNTL` and `DP2_DP_GSP_EN_DB_STATUS`.
- The `MPCC_OGAM1` block continues after line 12978. The `_BASE_IDX` for `mmMPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17` and all later RAM A/RAM B/gamut-remap entries are outside this chunk.
- Header guard opening, file-level provenance, and all earlier DCN 3.0.2 register blocks are outside this line range.
- Exact field semantics are not present in offset headers and must be resolved from `dcn_3_0_2_sh_mask.h`, component register-list definitions, hardware documentation, or generated register databases.
- Runtime behavior of reads/writes through `REG`, `SR`, `SRI`, and `dm_read_reg`/`dm_write_reg` helpers is outside this chunk.


### chunk_02a0319ad4c6_0006 lines 12979-15574

# Chunk Research: chunk_02a0319ad4c6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 12979-15574

## Scope

This chunk is a generated AMD DCN 3.0.2 register-offset header slice. It contains preprocessor constants for memory-mapped and indirect register addresses, plus `_BASE_IDX` selector constants for many MMIO registers. It is not executable C.

The range starts in the middle of the `MPCC_OGAM1` register table: line 12979 is only the `_BASE_IDX` partner for `MPCC_OGAM_RAMA_REGION_16_17`, whose address macro is immediately before the chunk. It ends in the middle of `azf0endpoint1_endpointind`, after `ixAZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`; the rest of endpoint 1 continues after the chunk.

## APIs And Data Defined

- Defines 2,399 macros total: 1,413 address/index macros and 986 `_BASE_IDX` macros.
- Continues partial `mmMPCC_OGAM1_*` output-gamma definitions for RAMA region entries, complete RAMB start/slope/base/end/offset/region entries, gamut remap mode/format, and A/B gamut remap coefficient registers.
- Defines complete `dce_dc_mpc_mpcc_ogam2_dispdec`, `ogam3`, and `ogam4` blocks. Each has 176 macros covering OGAM control, LUT index/data/control, RAMA and RAMB piecewise region programming, gamut remap mode/format, and matrix coefficient registers. Their base-address comments are `0x400`, `0x600`, and `0x800`; the emitted register offsets use the `0x0200`, `0x0300`, and `0x0400` ranges with base index `3`.
- Defines `dce_dc_mpc_mpc_cfg_dispdec` offsets for MPC clock control, soft reset, CRC control/results, perfmon event control, bypass background color, host read control, DPP/pending status, five VUPDATE lock-set groups for address/config/cursor state, and `MPC_DWB0_MUX`.
- Defines `dce_dc_mpc_mpc_ocsc_dispdec` offsets for output mux and denormalization controls on outputs 0-4, output CSC coefficient format, CSC mode, and A/B CSC coefficient matrix registers for outputs 0-4.
- Defines `dce_dc_mpc_mpc_rmu_dispdec` offsets for RMU control and memory power, repeated RMU0/RMU1/RMU2 shaper LUT programming, RAMA/RAMB shaper region tables, 3D LUT mode/index/data/read-write control, output normalization, and RGB output offsets.
- Defines `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` offsets for `DC_PERFMON25` counter control/state/current-value/hi/low registers, then a small `DME5` control and memory-control pair under a new base-address comment.
- Includes an empty visible address block marker for `dce_dc_hpo_hdmi_stream_enc0_hdcp2_hdcp2_dispdec`, followed by `dce_dc_hpo_hpo_top_dispdec` with `HPO_TOP_CLOCK_CONTROL` and another base-address comment with no visible defines in this slice.
- Defines five complete OPP ABM blocks, `ABM0` through `ABM4`, each with 120 macros for PWM ambient/user/target/current/final/minimum levels, ABM control, update sample rate, lock, ACE slope/threshold/misc controls, histogram/luma statistics, sample rates, histogram-bin shift registers, 24 histogram result registers, and backlight master lock.
- Defines HDA/Azalia controller MMIO offsets for CORB/RIRB pointers, control/status/size registers, immediate command/response interfaces, DMA position buffer addresses, and wall-clock alias. Several logical registers intentionally share the same address offset and differ by field interpretation in companion mask headers.
- Defines Azalia endpoint and input-endpoint immediate command aliases, legacy VGA sequencer/CRT/graphics/attribute indirect indexes, F2 codec endpoint indexes, audio descriptor indexes, sink-info indexes, input/output CRC result indexes, F2 input endpoint codec indexes, root codec indexes, stream0-stream15 latency/FIFO counter indexes, full endpoint0 F0 codec indexes, and the first part of endpoint1 F0 codec indexes.

## Control Flow

There is no local control flow. Runtime behavior comes from other AMDGPU DC code expanding these constants in register access macros.

The implicit programming flow is:

- ASIC-specific DCN 3.0.2 tables include this header to resolve register addresses for hardware blocks.
- Register helpers combine an address macro with its `_BASE_IDX` to select the correct register aperture, or use `ix*` values as indirect indexes through an indexed register interface.
- Display color-management paths program MPCC OGAM LUTs, RAMA/RAMB piecewise regions, gamut remap matrices, MPC output CSC, RMU shaper LUTs, and RMU 3D LUTs.
- Display output and diagnostics paths use MPC clock/reset/CRC/perfmon/pending/VUPDATE/DWB/HPO registers.
- Backlight and adaptive brightness paths use ABM PWM, ACE, luma-statistics, histogram, and lock registers.
- Audio paths use HDA/Azalia CORB/RIRB, immediate command, endpoint, descriptor, sink-info, CRC, stream, and codec-node indexes.

## State And Data Effects

- This chunk declares no storage and directly mutates no C state.
- The macros indirectly control hardware MMIO or indexed-register state when consumed by register reads/writes elsewhere.
- `_BASE_IDX` is part of the register address contract. Most display MMIO registers in this chunk use base index `3`, HDA controller/endpoint MMIO mostly uses base index `0`, and `WALL_CLOCK_COUNTER_ALIAS` uses base index `1`.
- Many repeated blocks are instance-sensitive: OGAM1-4, MPC output 0-4, RMU0-2, ABM0-4, stream0-15, and endpoint0/endpoint1 use similar names but distinct hardware instances or indirect windows.
- Several aliases intentionally share the same numeric address, especially HDA CORB/RIRB/immediate command registers. Correct consumers need companion field masks and the access path, not just the numeric offset.

## Dependencies

- Depends on companion generated DCN 3.0.2 mask/shift headers for field layout and legal bit packing.
- Depends on AMDGPU DC register access helpers that understand `mm*` direct MMIO offsets, `ix*` indirect indexes, and `_BASE_IDX` base-selection values.
- Depends on generated register-list structs and block translation tables in the AMD display driver that map these macros into per-ASIC register tables.
- Depends on hardware documentation or generated databases for access semantics: read-only status, write-one-clear, indexed access windows, LUT write protocols, and valid enum values are not encoded here.
- Depends on adjacent chunks for complete `MPCC_OGAM1` and `azf0endpoint1_endpointind` coverage.

## Risks And Invariants

- This is hardware ABI data. A one-character macro-name or numeric-offset error can compile cleanly while programming the wrong register.
- Every direct `mm*` address macro that has a `_BASE_IDX` partner must keep the pair synchronized. Dropping or changing a `_BASE_IDX` changes the target aperture even when the offset value remains unchanged.
- Repeated generated instances must remain structurally aligned unless the hardware database intentionally diverges them. OGAM2-4 and ABM0-4 are especially repetitive in this slice.
- LUT and region-register ordering matters for color correctness. RAMA/RAMB region, shaper LUT, 3D LUT, OGAM LUT, gamut remap, and CSC coefficient registers are typically programmed in ordered sequences by higher-level color-management code.
- Shared HDA/Azalia offsets are not duplicates to remove. They represent different views or fields at the same register address.
- Legacy VGA and Azalia `ix*` entries are indirect indexes, not direct MMIO addresses; using them through a direct MMIO path would target the wrong hardware.
- The HPO HDCP2 block marker has no visible defines in this chunk, and later base-address comments appear without address-block names. Report merging should preserve these generated comments rather than treating them as malformed hand-written code.

## Unresolved Cross-Chunk References

- The `MPCC_OGAM1_MPCC_OGAM_RAMA_REGION_16_17` address macro and earlier OGAM1 control/RAMA definitions are before line 12979.
- The remainder of `azf0endpoint1_endpointind`, including later sink-info, hot-plug, codec status, LPIB, coding type, remote keepalive, and audio interrupt indexes, continues after line 15574.
- Companion mask/shift definitions for all registers are outside this chunk, so field widths, write-clear behavior, and legal values are unresolved here.
- Call sites that sequence OGAM/RMU/CSC/ABM/HDA programming are outside this generated header, so this chunk alone cannot prove timing, locking, or update-order requirements.
- Other generated offset chunks likely contain neighboring HPO/HDCP2 definitions and later Azalia endpoints; those must be merged to reconstruct the complete per-file map.


### chunk_2ce0f9429ef9_0007 lines 15575-16273

# Chunk Research: chunk_2ce0f9429ef9_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 15575-16273

## Scope

This chunk is the final slice of the generated DCN 3.0.2 register offset/index header. It contains Azalia F0 codec endpoint indirect-register index macros and the closing `#endif` for the header guard. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The range starts in the tail of output endpoint 1, at `ixAZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO5`, then covers complete output endpoint blocks 2 through 7, complete input endpoint blocks 0 through 7, and ends with the file-level include-guard close at line 16273.

## APIs And Data Defined

The exposed API is a set of preprocessor constants whose names encode an Azalia/HDA function 0 endpoint register and whose values are indirect register indices relative to the address block comments' base address `0x0`.

- `ixAZF0ENDPOINT1_*`: tail of output endpoint 1 pin-control/audio-status index definitions, from sink information bytes 5-8 through hot-plug, unsolicited response force, default configuration, multichannel mode, IEC 60958 channel-status override words 0-8, association/digital-output status, LPIB snapshots, coding/format status, wireless display identification, remote keepalive, audio enable status, and audio interrupt status.
- `ixAZF0ENDPOINT2_*` through `ixAZF0ENDPOINT7_*`: complete repeated output endpoint schemas. Each block defines converter capability/control indices `0x0001`-`0x0009` and `0x000c`-`0x000e`, pin capability/control indices beginning at `0x0020`, audio descriptor indices `0x0028`-`0x0035`, sink info indices `0x003a`-`0x0042`, hot-plug/configuration/multichannel/channel-status override indices `0x0054`-`0x0062`, LPIB/coding/format/keepalive indices `0x0064`-`0x006a`, and audio enable/interrupt status indices `0x006b`-`0x006e`.
- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: complete repeated input endpoint schemas. Each block defines input converter capability/control indices `0x0001`-`0x0006`, input pin capability/control indices `0x0020`-`0x0024`, multichannel/HBR indices `0x0036`-`0x0038`, channel allocation and hot-plug/configuration indices `0x0053`-`0x0056`, LPIB snapshot indices `0x0064`-`0x0066`, and input status/infoframe indices `0x0067`-`0x0068`.

These are offset/index constants only. Field-level shifts and masks for the same register names are expected in companion `_sh_mask.h` headers.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time macro substitution.

At runtime, external AMD display/audio code selects an Azalia endpoint, writes one of these `ix...` values to the corresponding indirect index/address register, and reads or writes the matching data register. The driver control flow that sequences stream format programming, pin control, hot-plug handling, LPIB snapshots, and interrupt/status processing is outside this header.

## State And Data Effects

The chunk itself has no storage and mutates no software or hardware state. Its constants describe hardware-accessible Azalia F0 endpoint state:

- Output converter state: widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats and size/rate capabilities, stripe/ramp controls, and GTC embedding/counter delta registers.
- Output pin state: pin capabilities, unsolicited response control, pin sense, widget/output control, speaker/channel allocation, audio descriptors, multichannel mapping, lipsync/HBR response, sink info bytes, hot-plug control, default configuration, channel-status overrides, association and digital-output status, LPIB snapshots, codec coding type, format-change status, wireless display identification, keepalive, and audio enable/interrupt status.
- Input converter and pin state: input converter format/stream controls, input pin capabilities/sense/widget control, multichannel and HBR response, channel allocation, hot-plug and forced unsolicited response, default configuration, LPIB snapshots, input status control, and infoframe state.

Wrong values here would redirect indirect register accesses to the wrong hardware register even if masks, shifts, and caller logic are otherwise correct.

## Dependencies

- The chunk depends on the file-level include guard whose opening is before this range and whose closing `#endif` is at line 16273.
- The address-block comments (`azf0endpoint*_endpointind` and `azf0inputendpoint*_inputendpointind`) imply endpoint-specific indirect addressing windows; the MMIO registers or helper macros that select those windows are defined elsewhere.
- Consumers depend on matching DCN 3.0.2 shift/mask definitions for bitfield extraction and update. This header supplies register indices, not bit layouts.
- Register-access helper macros in AMD DC code conventionally combine generated address/index constants with generated field masks and shifts; those helpers and register tables are outside this chunk.
- The naming and numeric layout depend on the DCN 3.0.2 ASIC register database and HD Audio/HDMI/DP audio semantics for converter widgets, pin widgets, sink info, HBR, LPIB, channel status, and unsolicited responses.

## Risks And Invariants

- The chunk begins mid-block. Lines before 15575 are required to reconstruct the full output endpoint 1 register-index set.
- Endpoint repetitions are highly regular. A typo in an endpoint number or register-family name would still compile but could make a caller target a different endpoint or an unrelated indirect index.
- Numeric index stability is the main invariant. Reordering, deleting, or changing any `0x....` literal can break hardware access because consumers use these macros as ABI-like register identifiers for the ASIC.
- Output and input endpoint schemas intentionally differ. Output endpoints include audio descriptors, sink info, channel-status override words, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/interrupt status; input endpoints use a smaller input-specific schema with channel allocation, input status control, and infoframe indices.
- Several index ranges have intentional gaps, such as output converter indices skipping `0x000a`-`0x000b`, output pin controls jumping from `0x0042` to `0x0054`, and input pin controls jumping from `0x0038` to `0x0053`. Tools should not renumber or infer contiguous allocation.
- The closing `#endif` belongs to the whole header. Removing or duplicating it would affect every translation unit that includes this generated file.
- Manual edits are risky because this file is generated-style hardware data; validation should compare against the DCN 3.0.2 register source or known-good generated headers.

## Unresolved Cross-Chunk References

- The beginning of output endpoint 1, including its converter definitions and early pin-control indices, is before this chunk.
- Earlier output endpoint blocks 0 and most of 1 are outside the range and are needed to confirm complete symmetry across all output endpoints.
- The include guard opening, license, and earlier address blocks are outside this chunk.
- The matching `_sh_mask.h` field definitions for these `ix...` register indices are outside this file and are required to understand bit-level semantics.
- Runtime users that perform indirect register reads/writes, endpoint selection, locking, and sequencing are outside this header.
- The generated register schema or hardware specification that proves the endpoint counts and index values for DCN 3.0.2 is not visible in this chunk.

