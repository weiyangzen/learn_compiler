# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_31c5c3c74faf_0001: lines 1-2678
- chunk_8e748e4fdaf6_0002: lines 2679-5243
- chunk_b0108ade4f76_0003: lines 5244-7778
- chunk_265ff80d022a_0004: lines 7779-10415
- chunk_4a8729db800f_0005: lines 10416-12945
- chunk_032012de49a2_0006: lines 12946-15544
- chunk_22904f135866_0007: lines 15545-17539

## Synthesized Findings

### chunk_31c5c3c74faf_0001 lines 1-2678

# Chunk Research: chunk_31c5c3c74faf_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 1-2678

## Scope

This chunk covers the beginning of the AMD DCN 2.0.0 ASIC register offset header. It contains the license block, include guard, and the first generated register-offset tables through the start of the HUBP1 request block. The full source file is much larger than this chunk, so this report only describes address blocks and register macros visible in lines 1-2678.

The file is a C preprocessor data header, not executable driver logic. Its exported surface is a large set of `#define` constants used by AMDGPU display, DMUB, interrupt, GPIO, clock, resource, and GMC code to build register access tables for DCN 2.0 hardware.

## APIs And Data Surface

The only API surface in this chunk is macro definitions:

- Header guard `_dcn_2_0_0_OFFSET_HEADER`.
- Register offset macros named mostly `mm<REGISTER_NAME>`, for example `mmVGA_MEM_WRITE_PAGE_ADDR`, `mmDCCG_GTC_CNTL`, `mmHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB`.
- Matching base-index macros named `<register_macro>_BASE_IDX`, with values such as `0`, `1`, or `2`. These select the register aperture/base index used by the generated AMD register access helpers.
- Address-block comments of the form `// addressBlock: ...` and `// base address: ...`, which group the generated macros by hardware block.

Within lines 1-2678 there are 2,380 `#define` directives: 1,191 register-offset macros and 1,189 `_BASE_IDX` companion macros. The count is odd because the chunk ends immediately after `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB` and before its `_BASE_IDX` line.

No functions, structs, enums, typedefs, variables, inline helpers, or include directives are defined in this chunk.

## Address Blocks Covered

Visible address blocks include:

- VGA and legacy display decode: `dce_dc_mmhubbub_vga_dispdec` defines VGA memory, render, sequencer, mode, surface, DAC, CRTC, graphics, attribute, and source-select offsets.
- Display clock generator and clocking: `dce_dc_dccg_dccg_dispdec`, `dce_dc_dccg_dccg_dfs_dispdec`, `dce_dc_dccg_dccg_pll_dispdec`, and DCCG perfmon blocks define PHY PLL pixel clock resync, DP DTO, DSC clock DTO, reference clock, GTC, DISPCLK/DPPCLK/SYMCLK controls, clock gating, and PLL/DENTIST/FMON offsets.
- DMU/DMCU/IHC: `dce_dc_dmu_rbbmif_dispdec`, `dce_dc_dmu_dc_pg_dispdec`, `dce_dc_dmu_dmu_misc_dispdec`, `dce_dc_dmu_dmcu_dispdec`, `dce_dc_dmu_ihc_dispdec`, and a DMU perfmon block define firmware mailbox, power gating, microcontroller, interrupt, slave/master interface, and related debug/status offsets.
- Writeback and MCIF writeback: `dce_dc_wb0_dispdec_cnv_dispdec`, `dce_dc_wb0_dispdec_wbscl_dispdec`, `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`, `dce_dc_mmhubbub_mcif_wb0_dispdec`, and `dce_dc_mmhubbub_mcif_wb1_dispdec` define writeback converter, scaler, arbiter, buffer, watermark, VMID, address, and perfmon offsets.
- MMHUBBUB, VGAIF, and HUBBUB: `dce_dc_mmhubbub_mmhubbub_dispdec`, `dce_dc_mmhubbub_vgaif_dispdec`, `dce_dc_dchubbub_hubbub_sdpif_dispdec`, `dce_dc_dchubbub_hubbub_ret_path_dispdec`, `dce_dc_dchubbub_hubbub_dispdec`, `dce_dc_dchubbub_hubbub_vmrq_if_dispdec`, and their perfmon block define hub control, VM fault/status, watermark, SDP, return path, request queue, VM, timeout, and debug offsets.
- Display audio/HDA: `dce_dc_hda_azf0stream0_dispdec` through `stream15`, endpoint blocks, input endpoint blocks, `azf0controller`, `azf0root`, `az_misc`, and HDA perfmon define AZALIA stream, endpoint, controller, root, converter, pin, wall-clock, interrupt, and audio capability/status offsets.
- HUBP0 pipeline: `dce_dc_dcbubp0_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, `cursor0`, `hubp_dcperfmon`, and `hubpxfc` define surface configuration, viewport, request sizing, VM/page table, flip/in-use tracking, prefetch, cursor, hubp return path, perfmon, and crossbar/XFC offsets for pipe 0.
- HUBP1 pipeline start: `dce_dc_dcbubp1_dispdec_hubp_dispdec` and the first part of `hubpreq` define equivalent pipe-1 surface, viewport, request, flip, TTU, VM, and page-table offsets through line 2678.

The generated block pattern is important: pipe instances repeat the same register families with different offsets and base addresses. For example HUBP0 has base address `0x0`, while HUBP1 blocks visible here use base address `0x370`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro substitution:

1. A C source file includes this offset header for DCN 2.0.0.
2. Higher-level register-list macros or register access helpers combine the `mm...` offset and `mm..._BASE_IDX` constants with field-mask/shift headers and MMIO accessors.
3. Driver code emits reads/writes to hardware registers using the selected ASIC's offsets.

Search-visible users of this header include `display/dmub/src/dmub_dcn20.c`, `amdgpu/gmc_v10_0.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, and `display/dc/resource/dcn20/dcn20_resource.c`. The actual read/write sequencing, locking, register polling, and hardware state transitions live in those consumers, not in this header.

## State And Invariants

The chunk contributes immutable compile-time state:

- Register offset values are hexadecimal register indices within DCN 2.0.0 display register spaces.
- Each complete register entry is expected to have exactly one `_BASE_IDX` companion. Consumers rely on both pieces when constructing `REG_LIST`, `REG_FIELD`, or MMIO helper tables.
- Base-index values are not field values; they select the address aperture/base group. Visible values are `0` for early MMHUBBUB/VGA memory page registers, `1` for many display decode/register blocks, and `2` for DCN hub/HUBP register blocks.
- Repeated instance blocks are expected to preserve a stable per-pipe naming pattern. HUBP0/HUBPREQ0/HUBPRET0/CURSOR0/HUBPXFC0 definitions are followed by corresponding HUBP1/HUBPREQ1 definitions with shifted offsets.
- Comments encode generated address-block names and base addresses. Although comments are not compiled, they are useful for validating that macro names and offsets remain aligned with the hardware register database.
- Some register names intentionally alias the same offset, especially legacy VGA indexed/data aliases such as `mmCRTC8_IDX`/`mmCRTC8_DATA` and DAC/attribute/general-register names. These aliases should not be deduplicated by hand because consumers may reference semantic names.

## Dependencies

Direct dependencies are minimal because the header is self-contained preprocessor data. It depends only on the C preprocessor and on include order that avoids conflicting `mm...` macro names from another ASIC header in the same translation unit.

Semantic dependencies include:

- The corresponding DCN 2.0.0 shift/mask headers in the same ASIC-register tree. Offset constants alone identify register addresses, while field headers identify bit positions and masks.
- AMD display register-access helper macros that expect the `mm<REG>` and `mm<REG>_BASE_IDX` naming convention.
- DCN 2.0 consumer modules that include this header for ASIC-specific register lists, notably DMUB, IRQ service, GPIO factory, clock manager, resource construction, and GMC display-related register setup.
- Related generated offset headers for other ASIC versions, such as `dcn_2_0_1_offset.h`, `dcn_2_1_0_offset.h`, and `dcn_3_0_0_offset.h`, which share many macro names but may carry different availability or offsets.

## Risks

- Manual edits are high risk. A wrong offset or `_BASE_IDX` value can compile cleanly but redirect MMIO reads/writes to the wrong hardware register.
- This header defines common `mm...` macro names that also exist in other ASIC-generation headers. Including multiple incompatible offset headers in one translation unit can cause macro redefinition or silent coupling to the wrong ASIC layout if include guards and local register lists are mishandled.
- Chunk-local validation cannot prove complete pair integrity because the requested range cuts the HUBPREQ1 table in the middle of a register pair.
- Alias offsets are intentional in legacy VGA and indexed-register areas. Mechanical duplicate-removal or sorting by value could break semantic register references.
- Pipe-instance blocks are repetitive. Copy/paste or generator errors are hard to spot visually because HUBP0 and HUBP1 names differ by small instance digits while offsets shift by a fixed hardware layout.
- No compile-time type checking protects the macros. Consumers treat these as raw constants, so semantic correctness depends on the generated register database.

## Unresolved Cross-Chunk References

- Line 2678 defines `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB`, but its matching `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB_BASE_IDX` is on the next line outside this chunk.
- The remainder of `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` continues after the requested range and is needed to complete HUBPREQ1 VM/control/prefetch/debug coverage.
- Later chunks should contain the remaining HUBP instances, DPP, MPC, OPP, OPTC, DIO/DCIO, DSC, DMCUB, XFC, indirect VGA/AZ blocks, and the closing `#endif` for `_dcn_2_0_0_OFFSET_HEADER`.
- Field masks/shifts and consumer register-list definitions are outside this chunk, so this chunk alone cannot identify bit-level meaning or runtime sequencing for any register.


### chunk_8e748e4fdaf6_0002 lines 2679-5243

# Chunk Research: chunk_8e748e4fdaf6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 2679-5243

## Scope

This chunk is a generated-style AMD DCN 2.0 register offset header segment. It contains preprocessor constants only: `#define` names for memory-mapped register offsets and matching `*_BASE_IDX` constants. There are no C declarations, functions, structs, enums, expressions with side effects, or executable statements in this range.

The range starts inside the `HUBPREQ1` block: line 2679 is only `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB_BASE_IDX`, while the corresponding offset define is above this chunk. The range ends inside the `DPP1` color-management block at `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK_BASE_IDX`; later CM1 registers, if any, are outside this chunk.

Within the requested range there are 2,409 `#define mm...` lines: 1,204 register offset macros and 1,205 `*_BASE_IDX` macros. The extra base-index line is caused by the partial register pair at the chunk start. All visible `*_BASE_IDX` values are `2`.

## APIs And Data Defined

This header's API is macro-based. Downstream driver code includes the header and uses these symbols as stable names for register offsets passed to AMDGPU/DC register access helpers and register-list tables. The numeric values are register offsets, not runtime-computed addresses.

Visible macro families:

- `mmHUBPREQ1_*`: trailing portion of HUBP request programming for pipe 1, including VM context control, TLB control, blanking/destination/prefetch/vblank/flip timing parameters, nominal delivery parameters, cursor delivery settings, reference-to-pixel frequency, DRQ limit, and HUBPREQ memory power control/status. The visible offset range is `0x0720..0x073e`, with the first visible line being a dangling base-index macro for the prior `PROTECTION_FAULT_ADDR_LSB` register.
- `mmHUBP2_*` through `mmHUBP5_*`: HUBP surface/viewport/request-size/control/clock/measurement-window offsets for pipes 2-5.
- `mmHUBPREQ2_*` through `mmHUBPREQ5_*`: full HUBPREQ request-side register sets for pipes 2-5. These include surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, flip/queue/pacing/in-use tracking, TTU/QoS controls, VM aperture/page-table/protection-fault registers, destination/vblank/flip/nominal delivery timing, cursor delivery, and memory power control/status.
- `mmHUBPRET1_*` through `mmHUBPRET5_*`: HUBPRET control, memory power, read-line control/value/status, and interrupt offsets.
- `mmCURSOR0_1_*` through `mmCURSOR0_5_*`: cursor plane register offsets for HUBP instances 1-5, including cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, memory power, and DMDATA registers.
- `mmDC_PERFMON8_*` through `mmDC_PERFMON13_*`: DC performance monitor control/state/current-value/high/low offsets. PERFMON8-12 are associated with HUBP blocks; PERFMON13 is associated with DPP0.
- `mmHUBPXFC1_*` through `mmHUBPXFC5_*`: HUBP XFC control, XBUF read base addresses, pitch, delay configuration, underflow status, slave VTG/scaler configuration, and MPC configuration offsets.
- `mmDPP_TOP0_*` and `mmDPP_TOP1_*`: DPP top-level control, soft reset, CRC value/control, and host-read control offsets.
- `mmCNVC_CFG0_*` and `mmCNVC_CFG1_*`: converter surface pixel format, format control, floating-point bias/scale, color keyer, and alpha LUT offsets.
- `mmCNVC_CUR0_*` and `mmCNVC_CUR1_*`: DPP-side cursor color/control/scale-bias offsets.
- `mmDSCL0_*` and `mmDSCL1_*`: scaler coefficient RAM, mode/tap control, manual replication, horizontal/vertical scale ratios and initial phases, recout/viewport start and size, clamp, autocal, debug, and memory power offsets.
- `mmCM0_*`: complete-looking DPP0 color-management register sequence from `CM_CONTROL` through `CM_TEST_DEBUG_DATA`.
- `mmCM1_*`: partial DPP1 color-management register sequence from `CM_CONTROL` through `CM_SHAPER_LUT_WRITE_EN_MASK` at the end of the chunk.

## Address Block Inventory

The chunk enumerates repeated instance blocks. Important visible address-block comments and first/last register offsets are:

- Continued prior block before line 2679: `mmHUBPREQ1_DC_VM_CONTEXT0_CNTL=0x0720` through `mmHUBPREQ1_HUBPREQ_MEM_PWR_STATUS=0x073e`.
- `dce_dc_dcbubp1_dispdec_hubpret_dispdec`, base `0x370`: `mmHUBPRET1_HUBPRET_CONTROL=0x0748` through `mmHUBPRET1_HUBPRET_READ_LINE_STATUS=0x0751`.
- `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, base `0x370`: `mmCURSOR0_1_CURSOR_CONTROL=0x0754` through `mmCURSOR0_1_DMDATA_SW_DATA=0x0764`.
- `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, base `0x1de4`: `mmDC_PERFMON8_PERFCOUNTER_CNTL=0x0779` through `mmDC_PERFMON8_PERFMON_LOW=0x0781`.
- `dce_dc_dcbubp1_dispdec_hubpxfc_dispdec`, base `0x370`: `mmHUBPXFC1_HUBP_XFC_CNTL=0x0785` through `mmHUBPXFC1_HUBP_XFC_MPC_CONFIG=0x0793`.
- DCBUBP instances 2-5 repeat the same HUBP, HUBPREQ, HUBPRET, CURSOR0, PERFMON, and HUBPXFC layout at bases `0x6e0`, `0xa50`, `0xdc0`, and `0x1130`; associated perfmon bases are `0x2154`, `0x24c4`, `0x2834`, and `0x2ba4`.
- `dce_dc_dpp0_dispdec_*` blocks use base `0x0` for DPP top/CNVC/CNVC cursor/DSCL/CM and base `0x3890` for DPP0 perfmon. Visible DPP0 offsets run from `mmDPP_TOP0_DPP_CONTROL=0x0cc5` through `mmDC_PERFMON13_PERFMON_LOW=0x0e2c`.
- `dce_dc_dpp1_dispdec_*` blocks use base `0x5ac` for DPP top/CNVC/CNVC cursor/DSCL/CM. Visible DPP1 offsets run from `mmDPP_TOP1_DPP_CONTROL=0x0e30` through `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK=0x0f1a`.

The visible register offset values are monotonically increasing across the chunk, with intentional gaps between hardware sub-blocks.

## Control Flow

There is no local control flow. The only "flow" is structural ordering of register definitions:

1. The chunk finishes a HUBPREQ1 register sequence.
2. It completes the remaining DCBUBP1 sub-blocks after HUBPREQ1.
3. It defines repeated DCBUBP2-DCBUBP5 register families in a consistent per-instance order: HUBP, HUBPREQ, HUBPRET, CURSOR0, DC perfmon, HUBPXFC.
4. It moves into DPP0 blocks: DPP top, CNVC config, CNVC cursor, DSCL, CM, and DPP perfmon.
5. It starts DPP1 blocks: DPP top, CNVC config, CNVC cursor, DSCL, and part of CM.

Runtime driver control flow is outside this chunk. Consumers select these macro names through register tables, generated `reg` structs, or direct read/write helper calls elsewhere in the AMD display driver.

## State And Data Effects

This chunk mutates no state. The macros have compile-time effects only: they provide symbolic constants that become integer literals after preprocessing.

The hardware state affected by consumers of these macros is broad:

- HUBP/HUBPREQ/HUBPRET macros address display fetch state, VM/page-table state, surface and metadata addresses, flip and pacing state, timing-driven request scheduling, and memory power state.
- CURSOR macros address cursor image location, format/control, placement, stereo behavior, and cursor/DMDATA power or QoS state.
- HUBPXFC macros address XFC buffer reads, delay tuning, underflow status, slave timing/scaler inputs, and MPC interface configuration.
- DPP/CNVC/DSCL/CM macros address pixel format conversion, cursor conversion colors, scaling filter coefficients and viewport geometry, color-space conversion, gamut remap, de-gamma/blend-gamma LUTs, HDR multiplier, shaper LUTs, coefficient format, and DPP memory power.
- PERFMON macros address performance counter configuration and readback state.

Because these are raw offsets, wrong constants can cause driver code to read or write the wrong hardware register with no type-level protection.

## Dependencies

This file depends on the broader AMDGPU DC register-header ecosystem:

- Register field mask/shift headers for DCN 2.0 are required by consumers to interpret bitfields within the offsets defined here.
- AMD display driver register access helpers and generated register-list structures consume `mm...` offset macros and `*_BASE_IDX` macros together.
- The repeated instance naming convention depends on related headers that map block instances to logical pipes and provide corresponding masks/shifts.
- The numeric values depend on the DCN 2.0 ASIC register specification or generator that produced this header.

No standard library or Linux kernel APIs are directly referenced inside the chunk.

## Risks And Invariants

- Chunk boundaries are not semantic C boundaries. Line 2679 is an orphan `*_BASE_IDX` for a register whose offset macro is above the range; the CM1 block continues beyond the range boundary.
- Every complete visible register offset macro is expected to be paired with a `*_BASE_IDX` macro immediately after it. Automated edits must preserve this pairing and the base index value.
- Instance repetition is an invariant. HUBPREQ2-5, HUBPRET1-5, CURSOR0_1-5, HUBPXFC1-5, DSCL0-1, CNVC0-1, DPP_TOP0-1, and CM0-1 should remain aligned by relative register role across instances.
- Offset monotonicity and gaps are meaningful. Gaps separate hardware sub-blocks or reserved addresses; compaction or renumbering would corrupt the hardware map.
- The `mmDC_PERFMON*` numbering does not match the local pipe number one-to-one in an obvious way in this chunk: HUBP1 uses PERFMON8, HUBP2 uses PERFMON9, up through HUBP5 using PERFMON12, while DPP0 uses PERFMON13. Consumers must use the generated names, not derive perfmon IDs ad hoc from pipe numbers.
- CM register sequences contain many channel-specific and RAM-bank-specific LUT controls. Manual changes risk swapping color channels, RAM A/B banks, or region indices.
- Since this is likely generated vendor data, the safest modification path is to update the source register database/generator and regenerate companion offset/mask/shift headers together.

## Unresolved Cross-Chunk References

- The address-block comment and offset macro immediately before line 2679 are outside this chunk; only the trailing base-index macro for `mmHUBPREQ1_DC_VM_CONTEXT0_PROTECTION_FAULT_ADDR_LSB` is visible here.
- Earlier portions of HUBPREQ1, HUBP0/HUBPREQ0/HUBPRET0/CURSOR0_0/HUBPXFC0, and likely DCBUBP0/DC perfmon blocks are outside this range.
- The DPP1 CM block continues after line 5243. This chunk ends at `mmCM1_CM_SHAPER_LUT_WRITE_EN_MASK_BASE_IDX`, so later CM1 registers must be checked in the next chunk before comparing CM1 completeness against CM0.
- Bitfield definitions for all registers are outside this chunk, likely in sibling mask/shift headers.
- Runtime users that build DCN 2.0 register tables or issue register reads/writes are outside this header range.
- The generator or authoritative ASIC register database used to produce these offsets is not visible here.


### chunk_b0108ade4f76_0003 lines 5244-7778

# Chunk Research: chunk_b0108ade4f76_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 5244-7778

## Scope

This chunk is a middle slice of the DCN 2.0 register-offset header for AMDGPU display hardware. It contains preprocessor constants only: one macro for each memory-mapped register offset and, normally, a companion `<register>_BASE_IDX` macro. There are no functions, types, structs, executable statements, or conditional compilation blocks in the requested range.

The range starts inside the `dce_dc_dpp1_dispdec_cm_dispdec` address block, at the CM1 shaper RAM A controls, and ends inside the `dce_dc_mpc_mpcc_ogam6_dispdec` address block, at `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`. Within the visible range there are 2,419 `#define` lines: 1,210 register-offset macros and 1,209 `_BASE_IDX` macros. The off-by-one is caused by the final line defining an offset whose companion `_BASE_IDX` macro falls after this chunk.

## APIs And Data Defined

- The chunk defines C preprocessor names consumed as register identifiers by the AMD display driver register-access layer.
- Each register macro maps a symbolic hardware register name to a 16-bit-style hexadecimal offset such as `0x0f1b` or `0x1550`.
- Companion `_BASE_IDX` macros are all `2` in this range. These identify the register base/index space used by generated register-access helpers.
- The first visible macro is `mmCM1_CM_SHAPER_RAMA_START_CNTL_B` at offset `0x0f1b`.
- The last visible macro is `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25` at offset `0x1550`; its `_BASE_IDX` line is outside the requested range.

Major visible register families are:

- CM1 color-management tail: shaper RAM A/B controls, shaper regions, CM memory power status/control, 3D LUT index/data/control, output offsets, and CM test-debug registers.
- DPP1/DPP2/DPP3 performance monitors: `DC_PERFMON14`, `DC_PERFMON15`, and `DC_PERFMON16` counter control, state, current value, high, and low registers.
- DPP2 and DPP3 top/converter/scaler/color blocks: `DPP_TOP2/3`, `CNVC_CFG2/3`, `CNVC_CUR2/3`, `DSCL2/3`, and `CM2/3`.
- MPC composition blocks: `MPCC0` through `MPCC7`, the shared `MPC` configuration/status/update-lock/output-denorm registers, and output gamma blocks `MPCC_OGAM0` through the visible first half of `MPCC_OGAM6`.

## Address Blocks

The visible address-block comments segment the macros into generated hardware blocks:

- Lines 5244-5361 continue `dce_dc_dpp1_dispdec_cm_dispdec` from a prior chunk and contain 59 visible register offsets.
- Lines 5364-5385: `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x3e3c`, 9 register offsets.
- Lines 5386-5937 cover DPP2 top, CNVC config/cursor, DSCL, CM, and perfmon blocks. The largest part is `dce_dc_dpp2_dispdec_cm_dispdec` with 208 register offsets.
- Lines 5960-6533 repeat the same DPP3 top, CNVC, DSCL, CM, and perfmon structure. `dce_dc_dpp3_dispdec_cm_dispdec` also has 208 register offsets.
- Lines 6534-6805 define `MPCC0` through `MPCC7`; each MPCC instance exposes 15 visible register offsets.
- Lines 6806-6951 define shared MPC configuration/status/output registers, including clock, CRC, output mux/denorm, pending/update status, and vupdate lock sets.
- Lines 6952-7719 define complete `MPCC_OGAM0` through `MPCC_OGAM5` blocks, each with 62 visible register offsets.
- Lines 7720-7778 begin `MPCC_OGAM6`, showing mode, LUT access, RAM A start/slope/end controls, and RAM A regions through `24_25`.

## Control Flow

There is no direct control flow in this chunk. The macros become compile-time constants when included by other AMDGPU DCN code. Runtime control flow appears in consumers that select a DPP, CM, DSCL, MPCC, MPC, or OGAM instance, then pass these symbolic offsets to register read/write/update helpers.

The repeated instance numbering implies the consuming control flow is table-driven or macro-generated elsewhere: code can map a display pipe or MPCC index to the corresponding `mmCM2_*`, `mmCM3_*`, `mmMPCCn_*`, or `mmMPCC_OGAMn_*` constant set. This chunk itself provides only the address constants required for those operations.

## State And Data Effects

- The header defines no storage and mutates no state by itself.
- The constants address stateful display hardware registers. Consumers can use them to configure color conversion, de-gamma/blend-gamma/shaper/3D-LUT paths, scaler behavior, cursor conversion, MPC composition, output denormalization, performance counters, memory power controls, CRCs, and debug/status reads.
- Offsets are mostly monotonically increasing, but intentional gaps appear at address-block boundaries and at reserved or omitted register slots. Examples include the transition from CM1 test-debug data `0x0f55` to `DC_PERFMON14` `0x0f8f`, DPP2 DSCL `0x0fe1` to CM2 `0x0ff0`, and MPC output denorm `0x139c` to OGAM0 `0x13ae`.
- All visible `_BASE_IDX` values are `2`, so cross-base access correctness depends on consumers preserving that base index alongside the offset.

## Dependencies

- This file is a generated ASIC register-offset include under the Linux AMDGPU DRM tree. It depends on matching generated mask/shift headers and driver register lists that use the same symbolic names.
- The names are consumed by DCN 2.0 display code through AMD register-access macros or tables, rather than through normal C symbol linkage.
- Correct use depends on external hardware documentation or generation metadata for the `addressBlock` base addresses and for the meaning of each bit field. This offset header does not define masks, shifts, reset values, or legal field values.
- CM and OGAM register groups depend on paired LUT access protocols outside this chunk: index/data registers, RAM A/B selection, region controls, start/end controls, and memory power controls must be sequenced correctly by consumers.
- Performance monitor and CRC registers depend on external code to arm counters, select events, read latched values, and handle wrap or status semantics.

## Risks And Invariants

- The range is not syntactically or semantically standalone as a hardware block. It starts mid-block in CM1 and ends mid-block in OGAM6.
- Register macro pairs are an important invariant. Every visible offset macro should have a matching `<name>_BASE_IDX` macro with value `2`; the only visible exception is the final offset at line 7778 because the chunk ends before its companion line.
- Positional and naming consistency across replicated instances is critical. DPP2 and DPP3 CM/DSCL/CNVC patterns, `MPCC0` through `MPCC7`, and `MPCC_OGAM0` through `MPCC_OGAM6` are likely generated from repeated hardware instances. A typo or shifted offset in one instance can silently route a register access to the wrong hardware register.
- Intentional address gaps must not be normalized away by tooling. They may represent reserved addresses, registers omitted from this header, or transitions between hardware blocks.
- These constants are low-level hardware ABI. Renaming, deleting, or changing an offset can break compile-time register tables or cause runtime display corruption, incorrect color output, failed cursor/scaler programming, bad composition routing, or invalid perf/debug reads.
- Manual edits are high risk unless regenerated from the authoritative ASIC register source and checked against sibling mask/shift files.

## Unresolved Cross-Chunk References

- The start of `dce_dc_dpp1_dispdec_cm_dispdec` and the CM1 shaper setup immediately before `mmCM1_CM_SHAPER_RAMA_START_CNTL_B` are in the previous chunk.
- The remainder of `dce_dc_mpc_mpcc_ogam6_dispdec`, including the `_BASE_IDX` for `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`, later RAM A regions, RAM B controls, and following OGAM instances, is in the next chunk.
- Bit masks, field shifts, reset values, and field-level semantics for all registers are defined outside this offset header, likely in companion generated include files.
- Runtime users that program CM, DSCL, CNVC, MPC, MPCC, OGAM, perfmon, and CRC registers are outside this chunk and must be inspected to confirm sequencing, locking, and pipe/instance selection.
- The generator or authoritative register database that produced these offsets is not visible in this range.


### chunk_265ff80d022a_0004 lines 7779-10415

# Chunk Research: chunk_265ff80d022a_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`  
Line range: 7779-10415

## Scope

This chunk is a generated AMD DCN 2.0 register-offset header slice. It contains preprocessor constants only: `#define mm... <offset>` register-address macros and their paired `#define mm..._BASE_IDX <base-index>` macros. There are no C functions, structs, enums, variables, branches, loops, or executable statements in the requested range.

Within the requested lines there are 2401 `#define` lines: 1200 register-offset macros and 1201 `_BASE_IDX` macros. The count is intentionally uneven because line 7779 is the `_BASE_IDX` for `mmMPCC_OGAM6_MPCC_OGAM_RAMA_REGION_24_25`, whose offset macro is immediately before this chunk. Every `_BASE_IDX` value visible in this chunk is `2`. The visible register offsets run from `0x1551` through `0x1f17`.

The slice begins in the middle of the `MPCC_OGAM6` output-gamma register set, covers complete `MPCC_OGAM7`, MPC OCSC/perfmon, OPP, ODM, OTG0-OTG5, OPTC misc/perfmon, DIO I2C/misc blocks, and ends in the middle of the `HPD0` block.

## APIs And Data Surface

The public API surface is macro-only and becomes available to any C file including `dcn/dcn_2_0_0_offset.h`, usually through DCN register lists and AMDGPU/DC register-access helpers. These macros name memory-mapped display-engine registers; callers combine the offset macro and `_BASE_IDX` macro with generated field mask/shift headers such as `dcn_2_0_0_sh_mask.h`.

Major macro families visible in this chunk:

- `mmMPCC_OGAM6_*`: tail of MPCC output-gamma RAM A/B region programming for MPCC instance 6. The chunk starts at `RAMA_REGION_24_25_BASE_IDX`, then covers remaining `RAMA_REGION_26_27` through `RAMA_REGION_32_33`, all RAM B start/slope/end controls for B/G/R channels, and RAM B region pairs `0_1` through `32_33`.
- `mmMPCC_OGAM7_*`: complete output-gamma register block for MPCC instance 7, including mode, LUT index/data/RAM control, RAM A and RAM B start/slope/end controls, and RAM A/B region-pair entries.
- `mmMPC_*`: MPC output CSC and global MPC controls, including OCSC test/debug, C11/C12/C33 coefficient groups, denormal clamp, shared MPC clock-gating/control, memory power controls/status, 3D LUT controls, output muxing, output color-format control, and MPC top-level debug/status/spare registers.
- `mmDC_PERFMON17_*`, `mmDC_PERFMON18_*`, and `mmDC_PERFMON19_*`: generated performance-counter control/state/value registers for MPC, OPP, and OPTC performance-monitor address blocks.
- `mmBL1_*` and `mmABM0_*`: ABM/backlight control surface, including PWM controls, current/target pixel luminance, ambient-light controls, histogram bins, backlight output/current values, master enable, pipe selection, debug bus, and BLS control.
- `mmFMT0_*` through `mmFMT5_*`: six OPP formatter blocks. Each instance exposes bit-depth, control, CLAMP/LIMIT/component bit-reduction, dynamic-expansion control, dithering controls, CRC control/signature, and CRC debug registers.
- `mmDPG0_*` through `mmDPG5_*`: six display pattern generator blocks with mode/control, color component, random-seed, test-debug index/data, and audio test registers.
- `mmOPPBUF0_*` through `mmOPPBUF5_*`, `mmOPP_PIPE0_*` through `mmOPP_PIPE5_*`, and `mmOPP_PIPE_CRC0_*` through `mmOPP_PIPE_CRC5_*`: per-pipe buffer, bias, clamp, cursor, and pipe CRC register offsets.
- `mmOPP_*` and `mmDSCRM0_*` through `mmDSCRM5_*`: OPP top-level memory-power controls/status and per-instance DSCRM control.
- `mmODM0_*` through `mmODM5_*`: six output data merger slices with memory power control/status and combine/split control registers.
- `mmOTG0_*` through `mmOTG5_*`: six output timing generator blocks. Each instance includes vertical/horizontal timing, blanking/sync, control/status, vertical update/ready/interrupt controls, stereo, CRC, test-pattern, underflow, blank-data color, static-screen, GSL, keepout, global/manual trigger, DRR, request, DSC start position, pipe-update status, and spare registers.
- `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_CLOCK_CONTROL`, `mmODM_MEM_PWR_*`, and `mmOPTC_MISC_SPARE_REGISTER`: OPTC misc block controls shared across timing/output-data-merger paths.
- `mmDC_I2C_*`: DIO I2C controller and DDC status/speed/setup/transaction/data registers, plus EDID-detect and read-request interrupt registers.
- `mmDIO_*`, `mmDCE_VCE_CONTROL`, and `mmDIG_SOFT_RESET`: DIO scratch, memory-power, clock, power-management, soft-reset, HDMI RX-status timer, PSP interrupt, and generic interrupt message/clear registers.
- `mmHPD0_*`: beginning of hot-plug-detect block 0, through interrupt status/control, HPD control, and fast-train control.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is imposed by consumers:

1. DCN 2.0 driver code includes generated register-offset and mask headers.
2. Per-block register tables or direct register-access macros select an `mm...` offset plus its `_BASE_IDX`.
3. Driver logic reads, writes, or updates hardware registers through MMIO helpers.
4. Field-level interpretation and modification come from companion mask/shift constants outside this chunk.

The repeated instance layout encodes hardware topology rather than software flow. For example, `FMT0` through `FMT5`, `DPG0` through `DPG5`, `ODM0` through `ODM5`, and `OTG0` through `OTG5` expose identical or near-identical register sets at regularly spaced offsets, letting higher-level display code apply the same formatter, pattern-generator, merger, or timing logic to different pipes.

## State

The chunk itself introduces immutable compile-time constants. It does not allocate memory or own runtime state.

The macros describe hardware state that may be read or written by the DCN display driver:

- Color pipeline state: MPCC output-gamma LUTs and regions, MPC output CSC coefficients, OPP formatter/clamp/dither/CRC controls.
- Display timing state: OTG timing, blanking, sync, vertical update, interrupt, CRC, stereo, DRR, DSC start-position, and pipe-update status registers.
- Pipe and merger topology state: OPP pipe controls, OPP buffers, ODM combine/split controls, source-select registers, and output mux/color-format controls.
- Power and clock state: MPC, OPP, ODM, OPTC, and DIO memory-power/status controls plus DIO/OPTC clock controls.
- Diagnostics and counters: DC performance monitors, CRC signatures/debug, pattern generators, debug-bus controls, scratch registers, and spare registers.
- External connector/service state: I2C/DDC transaction/status registers, EDID detect, HPD0 interrupt/control registers, DIO PSP/generic interrupt registers.

Correctness depends on exact macro names, numeric offsets, and `_BASE_IDX` values matching the DCN 2.0 hardware register specification.

## Dependencies

Visible dependencies:

- Header context and guard from earlier in the file: `_dcn_2_0_0_OFFSET_HEADER`.
- Address-block comments in this chunk identify the generated register namespaces and base-address groupings, including `dce_dc_mpc_*`, `dce_dc_opp_*`, `dce_dc_optc_*`, and `dce_dc_dio_*`.
- Companion generated headers in the same ASIC register family are needed for field-level access, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`.
- AMDGPU/DC register-access conventions consume `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` pairs. The names are designed for generated register-list macros and MMIO helpers rather than standalone use.
- Hardware block dependencies are implicit: MPCC/MPC/OPP/ODM/OTG/OPTC/DIO/HPD registers are meaningful only in the DCN 2.0 display pipeline and require the surrounding driver sequencing for clocks, memory power, pipe topology, timing validation, and interrupt handling.

## Risks

- Boundary incompleteness: this chunk starts with a `_BASE_IDX` whose offset macro is outside the requested range, and it ends before the final HPD0 register in the local block. A merged per-file report must not treat this chunk as a complete MPCC_OGAM6 or HPD0 inventory.
- Generated-header typo risk is high. A single wrong digit in an offset can send MMIO access to the wrong register, affecting display timing, clock/power state, color conversion, interrupts, DDC/I2C transactions, or hot-plug handling.
- Macro naming is part of the API. Register-list code may use token-pasting or fixed suffix conventions, so changing prefixes, instance numbers, underscores, or `_BASE_IDX` names can break builds even if numeric offsets are unchanged.
- Instance regularity can hide copy/paste errors. The `FMT`, `DPG`, `OPPBUF`, `OPP_PIPE`, `ODM`, and `OTG` blocks repeat across instances with regular offset strides; a mistaken instance number or offset may compile but target a different pipe.
- Field-header alignment is critical. These offsets must be paired with matching masks/shifts from the DCN 2.0 mask header; mixing DCN versions or related ASIC headers would produce invalid hardware programming.
- Several controls are stability-sensitive: OTG timing/interrupt/DRR/DSC controls, DIO clock/power/reset and I2C/DDC transaction registers, HPD interrupt controls, and memory-power controls can cause blank displays, missed hotplug events, failed EDID reads, or unstable display output if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before 7779 contain the beginning and most of the `MPCC_OGAM6` block, including `RAMA_REGION_24_25`; this chunk only contains that register's `_BASE_IDX` and the tail of the instance.
- Lines before 7779 also define earlier MPCC/MPC register blocks needed to compare instance patterns and verify whether `MPCC_OGAM7` mirrors all prior MPCC output-gamma instances.
- Lines after 10415 continue `dce_dc_dio_hpd0_dispdec` with `mmHPD0_DC_HPD_TOGGLE_FILT_CNTL` and its `_BASE_IDX`, then proceed into HPD1 and later HPD blocks. This chunk only covers the first four HPD0 registers.
- Field-level meanings for every offset in this chunk are outside this file slice and must be joined with `dcn_2_0_0_sh_mask.h` or the upstream register database.
- Runtime sequencing, register-table construction, and actual MMIO access are outside this generated header, in AMDGPU/DC source files that include the generated DCN register headers.


### chunk_4a8729db800f_0005 lines 10416-12945

# Chunk Research: chunk_4a8729db800f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`  
Line range: 10416-12945

## Scope

This chunk is a generated-style register offset section from the AMD DCN 2.0 offset header. It contains only preprocessor constants: one `mm...` register-offset macro plus one matching `..._BASE_IDX` macro for each visible register. There are no C functions, structs, enums, storage objects, inline helpers, or executable statements.

Within the requested range, there are 2,422 `#define` lines: 1,211 register offset macros and 1,211 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so consumers combine these symbolic offsets with the SOC15 display base segment selected by base index 2.

The chunk begins in the tail of the HPD0 block at `mmHPD0_DC_HPD_TOGGLE_FILT_CNTL` and ends in the middle of the DCIO UNIPHY0 reserved macro range at `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED12_BASE_IDX`.

## APIs And Register Constants

The exported API is the macro namespace consumed by DCN 2.0 display code and low-level AMDGPU register access helpers. Each visible register follows this shape:

```c
#define mmREGISTER_NAME       0x....
#define mmREGISTER_NAME_BASE_IDX 2
```

Major address blocks and register families visible in this chunk:

- HPD hot-plug detect blocks: tail of HPD0 plus complete HPD1 through HPD5 blocks. Each complete HPD instance exposes interrupt status/control, HPD control, fast-training control, and toggle-filter control registers. HPD1 starts at offset `0x1f1c`; HPD5 ends at `0x1f40`.
- DC performance monitor instance: `DC_PERFMON20` counter control, counter state, perfmon control, current-value, high, and low registers at offsets `0x1f44` through `0x1f4c`.
- DisplayPort AUX blocks: `DP_AUX0` through `DP_AUX5`, each with 19 registers for AUX control, software control/status/data, line-status data, DPHY TX/RX controls and status, GTC sync control/status, and PHY wake control. The visible AUX offsets run from `0x1f50` through `0x1ff2`.
- DIG encoder blocks: `DIG0` through `DIG5`, each with 88 registers. These include DIG front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/CRC/status registers, TMDS controls, DIG back-end enable/control, DIG version/lane enable, AFMT control, and force-disable. DIG0 spans `0x2068` through `0x20f7`; DIG5 spans `0x2568` through `0x25f7`.
- DisplayPort link blocks: `DP0` through `DP5`, each with 72 registers. These cover DP link control, pixel format, MSA colorimetry/misc/timing parameters, video stream and timing, link framing, DPHY training/scrambling/CRC/MST/fast-training, secondary-data packet/audio controls, MSE/SAT controls and status, MSO, DSC, metadata transmission, bytes-per-pixel, and ALPM. DP0 spans `0x2108` through `0x215d`; DP5 spans `0x2608` through `0x265d`.
- DCIO shared block: generic DC registers, reference clock control, UNIPHY A-F link and channel crossbar controls, write-command delay, pin straps, LVTMA panel power sequence controls, backlight PWM controls, genlock/swaplock pad controls, DCIO clock/soft reset, and AUX impedance calibration, at offsets `0x2868` through `0x28a4`.
- DCIO chip GPIO block: generic GPIO, DDC1-DDC6, DDCVGA, GENLK, HPD, PWRSEQ, pad-strength, AUX, TX/RX enable, pull-up enable, and AUX/I2C pad power registers at offsets `0x28c8` through `0x291e`.
- Start of DCIO UNIPHY0 reserved macro block: `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED12`, offsets `0x2928` through `0x2934`.

The DIG and DP blocks are strongly instance-regular. Instance base comments advance by `0x400` for `DIGn`/`DPn`, while their encoded register offsets advance by `0x100` per instance for the visible offset macros. The AUX comments advance by `0x70` per AUX instance, while the visible offset macros advance by `0x1c` per instance with sparse holes before `AUX_PHY_WAKE_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The file-level include guard is outside the requested lines, and this range contains no preprocessor conditionals.

Compile-time behavior is simple macro substitution:

1. A DCN 2.0 translation unit includes `dcn/dcn_2_0_0_offset.h`.
2. Register-list macros or direct register access code reference symbols such as `mmDP0_DP_LINK_CNTL` and `mmDP0_DP_LINK_CNTL_BASE_IDX`.
3. AMDGPU/DC register helpers combine the base index, ASIC IP base table, and offset to produce the final MMIO address used for reads or writes.
4. The paired `dcn_2_0_0_sh_mask.h` header supplies field shift/mask constants for the same register names when callers need read/modify/write field operations.

Actual sequencing, locking, polling, interrupt acknowledgement, link training, AUX transactions, and GPIO manipulation are performed by external driver code. This header only names numeric addresses.

## State And Data Effects

The header itself has no state effects. It allocates no memory, stores no data, reads no hardware, and writes no hardware.

The constants indirectly describe hardware state surfaces for DCN 2.0:

- HPD registers represent connector hot-plug status, interrupt control, debounce/toggle filtering, and fast-training signaling.
- AUX registers represent DisplayPort sideband transaction control/status/data, AUX PHY controls, wake behavior, and GTC sync state.
- DIG registers represent HDMI/DVI-style encoder state, audio formatting, infoframe/generic packet transmission, TMDS state, CRC/test pattern state, and lane/back-end enablement.
- DP registers represent main-link programming, video stream attributes, link training, secondary packet/audio transport, MST/MSE scheduling, DSC, metadata, MSO, and ALPM.
- DCIO and GPIO registers represent PHY routing, link crossbars, pin straps, clock/reset state, panel power sequencing, backlight PWM, DDC/AUX/HPD pads, and related pad strength/pull-up controls.
- UNIPHY reserved registers expose raw macro-control slots that may be used by low-level bring-up, diagnostics, or generated register dumps even when not directly consumed by common code paths.

Incorrect offset or base-index values would not fail locally in this header; they would route later driver reads/writes to the wrong MMIO register.

## Dependencies

Visible and structural dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h` is the paired field-layout header. It provides `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants for registers whose offsets are named here.
- DCN 2.0 source files include this offset header directly, including `display/dmub/src/dmub_dcn20.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `amdgpu/gmc_v10_0.c`.
- SOC15/AMDGPU register-access infrastructure supplies the actual IP base address tables and read/write helpers. The `_BASE_IDX` values in this chunk are only an index into that larger addressing model.
- Consumer register-list macros depend on exact symbol names. For example, generated or hand-written code can construct register descriptors from `mmDP0_DP_LINK_CNTL` plus `mmDP0_DP_LINK_CNTL_BASE_IDX`; renaming a macro is an API break even if the numeric value is unchanged.
- The address-block comments are metadata for humans and generated-file validation. They are not consumed by the C preprocessor, but they encode the hardware block grouping used to reason about instance patterns.

Related DCE headers contain similarly named registers at different offsets. That makes ASIC-family selection important: mixing `dcn_2_0_0_offset.h` with a different generation's shift/mask or register table can silently address the wrong hardware.

## Risks And Invariants

- Offset/base-index pairing is the core invariant. Every visible `mm...` macro has an adjacent `mm..._BASE_IDX` macro, and in this chunk the base index is consistently `2`. Missing or mismatched pairs would break SOC15 register descriptor construction.
- Instance regularity is important for generated tables. HPD, AUX, DIG, and DP blocks repeat across instances with predictable names and offsets; a single wrong instance suffix or copied offset can redirect link/encoder programming to a sibling connector.
- The chunk starts after the HPD0 block begins. A reader of this chunk alone sees only `HPD0_DC_HPD_TOGGLE_FILT_CNTL`, not HPD0 interrupt/control registers.
- The chunk ends before the UNIPHY0 reserved range is complete. `RESERVED13` and later UNIPHY0 registers are outside the requested lines.
- DP and DIG blocks contain registers used in sensitive display bring-up paths, including link training, stream timing, DSC, metadata packets, audio transport, TMDS, and lane enablement. Wrong offsets can produce blank displays, link-training failures, incorrect audio/infoframes, bad CRC diagnostics, or hard-to-debug power-state issues.
- HPD and GPIO offsets affect interrupt handling and connector/pad routing. Errors here can cause missed hot-plug events, stuck interrupts, broken DDC/AUX communication, or incorrect power-sequence/backlight behavior.
- Reserved UNIPHY macro-control registers are especially risky to hand-edit: their names carry little semantic information, so validation depends almost entirely on generator output or hardware register databases.
- Macro namespace is global after inclusion. The header is protected at the file level, but it cannot protect a translation unit from including incompatible ASIC offset headers that define the same `mm...` names differently.

## Unresolved Cross-Chunk References

- Lines before 10416 contain the file license, include guard, earlier DCN 2.0 register blocks, and most of the HPD0 block. HPD0 is incomplete in this chunk.
- The matching bitfield definitions for visible registers are outside this file in `dcn_2_0_0_sh_mask.h`.
- Lines after 12945 complete the `dce_dc_dcio_dcio_uniphy0_dispdec` block with `RESERVED13` through `RESERVED47`, then continue into additional UNIPHY instances and later DCN 2.0 offset blocks.
- The file's final `#endif` is outside this chunk.
- Runtime behavior for AUX transfers, HPD IRQ processing, DP link training, DIG/HDMI packet programming, GPIO/DDC access, power sequencing, and register polling is defined in DCN 2.0 driver sources, not in this generated offset range.
- Hardware truth for these numeric offsets is not derivable from this chunk alone; it must be validated against AMD's register database or the generator that produced the header.


### chunk_032012de49a2_0006 lines 12946-15544

# Chunk Research: chunk_032012de49a2_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 12946-15544

## Scope

This chunk is a generated DCN 2.0 register-offset header slice. It contains only `#define` constants for memory-mapped display-controller register addresses and their matching `_BASE_IDX` selector constants. There are no functions, structs, inline helpers, or executable statements in the requested range.

The range starts inside the `dce_dc_dcio_dcio_uniphy0_dispdec` block at `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED13` and ends inside the `dce_dc_dpp5_dispdec_dscl_dispdec` block at `mmDSCL5_DSCL_2TAP_CONTROL`, so both boundaries split larger generated register families.

## APIs And Data Defined

- Defines 1,202 visible register offset macros and 1,201 visible `_BASE_IDX` macros, for 2,403 `#define` lines total in this chunk.
- Visible register offsets span `0x2935` through `0x3765`; every visible `_BASE_IDX` value is `2`.
- The public API surface is macro names consumed by AMDGPU DCN register-access code, typically through register lists, address translation helpers, and generated mask/shift headers in the same `asic_reg/dcn` family.
- DCIO UNIPHY coverage includes the tail of `UNIPHY0` reserved macro-control offsets and complete `UNIPHY1` through `UNIPHY6` reserved macro-control offset ranges. These are lane/link PHY related register names under the `mmDCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` pattern.
- DSC coverage includes `DSC_TOP0` through `DSC_TOP5`, `DSCCIF0` through `DSCCIF5`, `DSCC0` through `DSCC5`, and `DC_PERFMON21` through `DC_PERFMON26`. Each DSC instance exposes top/debug controls, DSCCIF config registers, DSCC config/status/interrupt registers, PPS config registers, memory power control, error counters, rate-buffer fullness registers, and debug-bus rotation.
- DMCUB coverage defines firmware-visible display microcontroller registers: region offsets/top addresses, code-window base/top/offset registers, interrupt enable/status/ack/type registers, fault addresses, security/memory control, inbox/outbox ring metadata, timer registers, and scratch registers.
- Writeback/XFC coverage includes `MCIF_WB2_*` memory-client writeback registers, per-pipe `XFCP0` through `XFCP5` XFC buffer address/config/size registers, and global `MMHUBBUB_XFC*`/`XFC_MEM_PWR_CNTL` registers for XFC memory power, surface/write config, GPU base addresses, VM init values, backpressure timers, and monitor counters.
- DPP4 coverage includes DPP top control/soft reset/CRC/host-read macros, CNVC config macros, cursor macros, DSCL scaler and line-buffer macros, CM color-management macros, and `DC_PERFMON27` performance-counter macros.
- DPP5 coverage begins with DPP top, CNVC config, cursor, and the first DSCL5 scaler-control macros. The DSCL5 block continues beyond this chunk.

## Control Flow

There is no local control flow. The macros become compile-time numeric constants used by code outside this header when reading, writing, polling, or programming hardware registers.

The implicit runtime flow is hardware-programming flow in the display driver:

- Display initialization and power-management paths select a DCN register set for the ASIC.
- Register access wrappers combine the `mm...` offset macro with the associated base index to address the correct MMIO aperture.
- Higher-level DC code sequences register writes for PHY/link setup, DSC compression setup, DMCUB firmware communication, writeback/XFC buffer setup, DPP scaling/color programming, cursor setup, and performance monitoring.
- Hardware state then changes outside the C control-flow graph; this header only supplies addresses for those state transitions.

## State And Data Effects

- This chunk mutates no C state and allocates no storage; all symbols are preprocessor macros.
- The constants indirectly affect hardware state wherever included by DCN code. A wrong offset can cause reads/writes to hit the wrong display block, corrupting link PHY setup, DSC compression parameters, DMCUB mailboxes, writeback buffers, XFC state, DPP scaling/color state, cursor state, or perfmon counters.
- `_BASE_IDX` constants are part of the addressing contract. In this range they all resolve to base index `2`; consumers must preserve pairing between each register macro and its `_BASE_IDX` macro.
- Instance numbering is encoded in macro names and address-block comments. Repeated blocks such as `DSCC0..5`, `XFCP0..5`, `DPP4`, and `DPP5` rely on positional and naming consistency for generated register-table consumers.

## Dependencies

- Depends on inclusion by AMDGPU DCN C sources and headers that expect `mm...` register-offset macros for DCN 2.0 ASICs.
- Depends on companion generated headers for bit masks and shifts, since this file provides offsets but not field definitions.
- Depends on register-access infrastructure elsewhere in the AMDGPU driver to interpret `_BASE_IDX` values, compute MMIO addresses, and issue reads/writes.
- The visible address-block comments name hardware IP blocks, not C symbols: DCIO UNIPHY, DSC/DSCC/DSCCIF, DC perfmon, DMU/DMCUB, MMHUBBUB MCIF writeback, XFC/XFCP, DPP top, CNVC, DSCL, and CM.
- Cross-version DCN offset headers, such as nearby `dcn_2_1_0_offset.h` and `dcn_3_0_*_offset.h`, define related but not necessarily identical register maps. Consumers must select the header matching the ASIC generation.

## Risks And Invariants

- The chunk is not syntactically meaningful as an isolated logical register map because it starts in the middle of the UNIPHY0 reserved range and stops in the middle of DSCL5.
- Register macro names and numeric offsets must stay aligned. Renaming, deleting, reordering, or deduplicating generated macros can break downstream register-table expansion even if C compilation still succeeds.
- `_BASE_IDX` macros are as important as the offsets. Dropping a `_BASE_IDX` line can break code that constructs register lists with both macro forms.
- Reserved register names are still part of the ABI-like hardware map. They should not be treated as dead definitions merely because the names contain `RESERVED`.
- Repeated instance blocks must preserve their instance suffixes. For example, `DSCC5_*` and `DSCC4_*` have the same conceptual fields at different offsets; mixing suffixes would silently program the wrong DSC engine.
- Hardware-facing constants have high blast radius. An incorrect DMCUB mailbox, MCIF writeback buffer, or XFC base-address offset could produce firmware communication failures, display corruption, GPU faults, or difficult-to-debug hangs.
- The file appears generated. Manual edits are risky unless regenerated from the authoritative register database and validated against the matching mask/shift headers.

## Unresolved Cross-Chunk References

- Lines before 12946 contain the beginning of the UNIPHY0 address block, including `RESERVED0` through `RESERVED12`.
- Lines after 15544 contain the rest of the DSCL5 scaler/register block and later DPP5 color-management/perfmon blocks.
- Field-level meanings, bit positions, and legal values for these registers are not present in this offset header; they are expected in companion mask/shift headers or hardware documentation.
- Actual call sites that use these macros are outside this chunk, so the exact runtime sequences for link setup, DSC programming, DMCUB messaging, writeback, XFC, DPP scaling, and color management must be resolved in driver source files.
- The generation source for this register map is not visible in the requested range, so authoritative validation of offsets must come from adjacent generated headers or the upstream AMD register database.


### chunk_22904f135866_0007 lines 15545-17539

# Chunk Research: chunk_22904f135866_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`
Line range: 15545-17539

## Scope

This chunk is the final portion of the generated DCN 2.0.0 register offset header. It starts in the middle of the DPP5 scaler block, completes DPP5 display pipe color-management and perfmon offset macros, then defines HDA/Azalia controller, codec, stream, endpoint, input-endpoint, VGA indirect, CRC, descriptor, and sink-info register indices through the header's closing `#endif`.

The content is declarative: every API surface in this chunk is a C preprocessor constant. There are no functions, structs, runtime branches, or direct state mutations here. Driver code includes this header and passes the constants into register access helpers/macros defined elsewhere.

## APIs and Register Constant Families

### DPP5 scaler tail

Lines 15545-15601 finish `dce_dc_dpp5_dispdec_dscl_dispdec`, whose address block begins before this chunk. The visible macros include:

- Manual replicate and filter controls: `mmDSCL5_SCL_MANUAL_REPLICATE_CONTROL`, horizontal and vertical filter scale/init registers, chroma `_C` variants, and bottom-field vertical init variants.
- Output geometry and viewport coupling: `mmDSCL5_SCL_BLACK_OFFSET`, `mmDSCL5_DSCL_UPDATE`, `mmDSCL5_DSCL_AUTOCAL`, overscan left/right and top/bottom, OTG blanking, recout start/size, and MPC size.
- Line buffer and memory power controls: `mmDSCL5_LB_DATA_FORMAT`, `mmDSCL5_LB_MEMORY_CTRL`, `mmDSCL5_LB_V_COUNTER`, `mmDSCL5_DSCL_MEM_PWR_CTRL`, `mmDSCL5_DSCL_MEM_PWR_STATUS`, `mmDSCL5_OBUF_CONTROL`, and `mmDSCL5_OBUF_MEM_PWR_CTRL`.

Each visible DSCL5 register has an accompanying `_BASE_IDX` constant set to `2`, except the first line is only the `_BASE_IDX` half of `mmDSCL5_DSCL_2TAP_CONTROL`, whose address half is in the prior chunk.

### DPP5 color management

Lines 15604-16021 define `dce_dc_dpp5_dispdec_cm_dispdec` at base address `0xa9d8`. This is a large `mmCM5_*` block for the fifth display pipe color-management unit.

Major public macro groups include:

- Control and matrix programming: `mmCM5_CM_CONTROL`, input color-space conversion (`CM_ICSC_*`), gamut remap (`CM_GAMUT_REMAP_*`), and bias registers.
- Degamma and blend-gamma LUT programming: `CM_DGAM_*` and `CM_BLNDGAM_*` families, including LUT index/data/write-enable registers, RAM A/B start/slope/end controls, and region registers.
- Output gamma and shaper programming: `CM_OGAM_*` and `CM_SHAPER_*` families, with RAM A/B controls and region tables.
- Memory, 3D LUT, and debug registers: `CM_MEM_PWR_CTRL2`, `CM_MEM_PWR_STATUS2`, `CM_3DLUT_MODE`, `CM_3DLUT_INDEX`, `CM_3DLUT_DATA`, `CM_3DLUT_DATA_30BIT`, `CM_3DLUT_READ_WRITE_CONTROL`, normalization and per-channel output offsets, plus test debug index/data.

The CM5 section exposes 217 unique register addresses, with paired `_BASE_IDX` definitions set to `2`. The address values run from `0x3790` through `0x3860`.

### DPP5 perfmon

Lines 16024-16043 define `dce_dc_dpp5_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` at base address `0xa9d8`. The visible public macros are the `mmDC_PERFMON28_*` registers for perf counter control, state, monitor control, current-value interrupt/misc state, and high/low counter values. These also use `_BASE_IDX` `2`.

### HDA/Azalia memory-mapped controller aliases

Lines 16046-16287 define `mm*` register offsets for the HDA/Azalia controller and stream descriptors:

- Controller ring and immediate-command interface: CORB write/read pointer, control/status/size; RIRB base addresses, write pointer, response interrupt count, control/status/size; immediate command output/response/status; DMA position base addresses.
- Aliased timing/status registers: `mmWALL_CLOCK_COUNTER_ALIAS` and each stream's `*_LINK_POSITION_IN_CURRENT_BUFFER_ALIAS` use `_BASE_IDX` `1`; most controller and stream descriptor registers use `_BASE_IDX` `0`.
- Endpoint/root/input immediate interfaces: `mmAZENDPOINT_*` and `mmAZROOT_*` immediate command data/index macros reuse offset `0x0006`.
- Output stream descriptors 0-7: each `mmAZSTREAMn_OUTPUT_STREAM_DESCRIPTOR_*` group defines control/status, link position, cyclic buffer length, last valid index, FIFO size, format, BDL lower/upper pointers, and link-position alias.

Several names intentionally share the same numeric register offset where the hardware packs related fields into one register, for example CORB read/write pointer at `0x0000`, CORB control/status/size at `0x0001`, and stream FIFO size/format at the same per-stream offset.

### VGA indirect indices

Lines 16290-16366 define legacy VGA indexed register constants:

- `ixSEQ00` through `ixSEQ04` for sequencer indices.
- `ixCRT00` through selected CRT indices up to `ixCRT22`.
- `ixGRA00` through `ixGRA08` for graphics controller indices.
- `ixATTR00` through `ixATTR14` for attribute controller indices.

These are `ix*` indirect indices, not `mm*` memory-mapped offsets, and they do not have `_BASE_IDX` companions.

### Azalia F2 codec, descriptor, sink, CRC, root, and stream indices

Lines 16369-16678 define multiple indirect Azalia blocks:

- `azendpoint_f2codecind`: `ixAZALIA_F2_CODEC_*` converter, pin, channel allocation, audio descriptor, multichannel, lipsync, HBR, sink-info, channel-status override, digital-output-status, LPIB, coding type, format-change, wireless-display, remote-keepalive, and parameter indices.
- `azendpoint_descriptorind`: `ixAUDIO_DESCRIPTOR0` through `ixAUDIO_DESCRIPTOR13`.
- `azendpoint_sinkinfoind`: manufacturer/product IDs, sink description length, port IDs, and `ixSINK_DESCRIPTION0` through `ixSINK_DESCRIPTION17`.
- `azf0controller_*crc*resultind`: input CRC0/CRC1 and output CRC0/CRC1 channel result indices, each exposing channels 0-7.
- `azinputendpoint_f2codecind`: input converter and input pin-control indices, including input stream format, channel stream ID, digital converter, channel allocation, multichannel enables, HBR, LPIB snapshots, input status, infoframe, and channel status.
- `azroot_f2codecind`: root/function-level vendor/device, revision, subordinate node count, power state, subsystem ID, converter synchronization, reset, group type, supported size/rates, stream formats, and power states.
- `azf0stream0_streamind` through `azf0stream10_streamind` within this visible range, defining FIFO size control and latency/request counters. The stream sequence continues beyond the middle of the file's Azalia section; this chunk contains streams 0-15 by line 16718.

These `ix*` values are used as indices into indirect Azalia register windows and intentionally restart at `0x0000` per address block.

### Azalia F0 stream, endpoint, and input-endpoint indices

Lines 16579-16718 define `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`. Each stream has the same five local indices: FIFO size control, latency counter control, worst-case latency count, cumulative latency count, and cumulative request count.

Lines 16723-17320 define `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind`. Each endpoint block repeats the same 71-register local index layout:

- Converter capabilities and controls: audio widget capabilities, converter format, channel/stream ID, digital converter, supported formats and rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin capabilities and controls: pin widget capabilities, pin caps, unsolicited response, pin sense, widget control, speaker/channel info, audio descriptors 0-13, multichannel enable, lipsync, HBR, sink-info slots, hot-plug control, forced unsolicited response, configuration default, multichannel mode, channel-status override registers 0-8, association info, digital output status, LPIB snapshots, coding type, format changed, wireless display identification, remote keepalive, and audio enable/interrupt status bits.

Lines 17323-17536 define `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`. Each input endpoint repeats a smaller 23-register local layout:

- Input converter capabilities and controls: audio widget capabilities, converter format, channel/stream ID, digital converter, stream formats, and supported size/rates.
- Input pin controls: audio widget and pin capabilities, unsolicited response, input pin sense, widget control, multichannel enable and enable2, HBR response, channel allocation, hot-plug, forced unsolicited response, configuration default, LPIB snapshot/LPIB/timer snapshot, input status control, and infoframe.

The file closes with `#endif` at line 17539.

## Control Flow

There is no executable control flow in this chunk. The only ordering is the generated register-map order:

1. Complete DPP5 scaler offsets that began in the prior chunk.
2. Define DPP5 color-management offsets and their base indices.
3. Define DPP5 perfmon offsets and base indices.
4. Define HDA/Azalia memory-mapped controller and stream descriptor offsets.
5. Define indirect VGA register indices.
6. Define indirect Azalia codec, endpoint, stream, CRC, descriptor, sink, root, and input-endpoint indices.
7. Close the header guard.

Runtime behavior is created by downstream driver code that includes this header, selects a register family for the active ASIC, and passes these constants to AMDGPU/DC register read-write helpers.

## State and Data Model

This chunk contributes immutable compile-time state:

- `mm*` constants are direct memory-mapped register offsets. Many are paired with `_BASE_IDX`, which selects the register base/aperture expected by AMD register access macros.
- `ix*` constants are indirect register indices scoped to a named address block. Repeated numeric values are valid because each block has its own indirect addressing context.
- `_BASE_IDX` values in the DPP5 display block are consistently `2`; HDA/Azalia controller and stream descriptor macros mostly use `0`, with selected aliases using `1`.
- Numeric offsets are ASIC-specific hardware ABI data. They must align with the corresponding DCN 2.0.0 silicon register map and with sibling mask/shift headers.

No variables are written, no memory is allocated, and no hardware register is accessed by this header alone.

## Dependencies and Consumers

This header is included by DCN 2.0-era AMDGPU/DC code such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`

The constants depend on external infrastructure for meaning:

- Register access macros and functions decide how `mm*`, `ix*`, and `_BASE_IDX` values are converted into MMIO or indirect accesses.
- Related `*_mask.h`, `*_sh_mask.h`, and per-block register-list macros provide field masks, shifts, and grouped initialization tables.
- The HDA/Azalia constants assume hardware-specific indirect addressing windows; repeated local indices are only correct when used with the matching address block.
- The DSCL5 and CM5 constants are one instance of replicated display-pipe register families. Neighboring chunks define earlier DPP instances and the start of the DSCL5 block.

## Risks and Edge Cases

- Chunk boundary risk: line 15545 is only `mmDSCL5_DSCL_2TAP_CONTROL_BASE_IDX`; the corresponding address macro is outside this range. Any merged analysis must stitch the DSCL5 block across the previous chunk.
- Generated-header drift: manually changing any offset or `_BASE_IDX` can silently redirect register access to the wrong hardware register. The file should normally be regenerated from the authoritative ASIC register database.
- Shared offsets are intentional in packed HDA/Azalia registers. Treating duplicate numeric offsets as accidental duplicates would be incorrect for CORB/RIRB, immediate command, FIFO/format, and indirect index groups.
- `ix*` values are block-local. A caller using an endpoint index with the wrong indirect aperture can read or write the wrong logical register even though the numeric index looks valid.
- Endpoint and input-endpoint blocks are heavily replicated for endpoints 0-7. A copy/paste or table-generation error in one endpoint would be hard to notice without comparing all instances.
- Many color-management LUT registers require programming sequence discipline in consuming code: index/data/write-enable pairs, RAM A/B tables, region registers, and memory power status are just offsets here, so ordering and readiness checks must be enforced elsewhere.
- The HDA stream descriptor aliases use `_BASE_IDX` `1` while most related stream registers use `0`; generic code that assumes one base index for an entire stream family could access the wrong base.
- The file ends in this chunk. Any missing or malformed `#endif` would affect all include consumers, but the visible range closes the guard normally.

## Unresolved Cross-Chunk References

- The address-block header and address macro for `mmDSCL5_DSCL_2TAP_CONTROL` are in the prior chunk; this chunk begins with its `_BASE_IDX`.
- Earlier chunks define DPP0-DPP4 equivalents and the beginning of DPP5 CNVC/CURSOR/DSCL blocks. Those are needed to compare pipe replication completeness.
- The header guard opening, license text, and any top-level generated-file metadata are outside this range.
- Field masks and shifts for all registers named here live in companion headers, not in this offset header.
- Runtime users that program CM5 LUTs, DSCL5 scaling, HDA streams, and Azalia endpoints are outside this chunk; this report can identify the constants but not verify caller sequencing.

