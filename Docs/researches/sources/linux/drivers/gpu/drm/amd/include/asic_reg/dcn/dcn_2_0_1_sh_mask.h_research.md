# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ace0299f1b0e_0001: lines 1-2552
- chunk_7f2a43fcbddb_0002: lines 2553-5079
- chunk_1cb02bb02f06_0003: lines 5080-7598
- chunk_0f8080434313_0004: lines 7599-10133
- chunk_2192484a568c_0005: lines 10134-12636
- chunk_22bdd6641693_0006: lines 12637-15150
- chunk_0d42bda0cb60_0007: lines 15151-17568
- chunk_ce3248c0c9a9_0008: lines 17569-20007
- chunk_07ef7cb4e1e6_0009: lines 20008-22091

## Synthesized Findings

### chunk_ace0299f1b0e_0001 lines 1-2552

# Chunk Research: chunk_ace0299f1b0e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 1-2552

## Overview

This chunk is the opening slice of a generated AMD DCN 2.0.1 ASIC register shift/mask header. It contains the file license, include guard, address-block comments, register comments, and preprocessor constants that describe bit positions and bit masks for hardware register fields. There are no C functions, structs, or runtime statements in this range; the exported API is the macro namespace consumed by AMD display driver register helper code.

Within lines 1-2552 the chunk defines 2,092 preprocessor constants: the header guard plus 1,051 `__SHIFT` constants and 1,040 `_MASK` constants across 387 register names. The range starts at the top of the file and ends in the middle of the `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` register field definitions, so some masks for that register fall in the next chunk.

## APIs

- `_dcn_2_0_1_SH_MASK_HEADER` is the include guard for the full generated header.
- Every hardware field is exported as a pair of macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The shift macro gives the least-significant bit index of the field, and the mask macro gives the already-positioned 32-bit mask with an `L` suffix.
- The macro pairs are designed for register helper call sites such as `FD(reg_field)`, which expands to `reg_field ## __SHIFT, reg_field ## _MASK`, and for local `FN(reg_name, field_name)` patterns that copy field shifts and masks into per-block register metadata structures.
- Address-block comments group the constants by display hardware block. This chunk covers the beginning of DCN 2.0.1 display clock/audio/hubbub/hubp state:
  - `dce_dc_dccg_dccg_dispdec`: display clock generation, DTO, gate-disable, perfmon, pixel-rate, audio DTO, and vsync counter fields.
  - `dce_dc_dccg_dccg_dfs_dispdec`: dentist display-clock divider/change status, display interrupt status, and AZ clock control.
  - `dce_dc_hda_*`: Azalia endpoint/controller/root/input endpoint register fields for audio codec access, DMA behavior, power state, stream format capability, and connectivity.
  - `dce_dc_dchubbub_*`: hubbub SDPIF, return-path DCC constants, arbitration watermarks, timeout/status, soft reset, clocks, VTG controls, and surface checker fields.
  - `dce_dc_dcbubp0_*`: HUBP0, HUBPREQ0, HUBPRET0, and cursor0 field definitions for surface setup, viewport dimensions, flip control, TTU/QoS timing, memory power control, read-line interrupts, and cursor metadata.
  - `dce_dc_dcbubp1_*`: matching HUBP1/HUBPREQ1/HUBPRET1/cursor0 field definitions, with some added HUBP measurement-window fields.
  - The range begins `dce_dc_dcbubp2_dispdec_hubp_dispdec` and includes the first HUBP2 surface/viewport/request-size fields.
- Representative register APIs in this chunk include `DCCG_GATE_DISABLE_CNTL__*`, `OTG0_PIXEL_RATE_CNTL__*`, `DENTIST_DISPCLK_CNTL__*`, `DISP_INTERRUPT_STATUS__*`, `DCHUBBUB_ARB_*`, `HUBP0_DCHUBP_CNTL__*`, `HUBPREQ0_DCSURF_SURFACE_CONTROL__*`, `HUBPRET0_HUBPRET_INTERRUPT__*`, and `CURSOR0_0_CURSOR_CONTROL__*`.

## Control Flow

There is no executable control flow in this chunk. Compile-time flow is purely preprocessor substitution: driver sources include this header, pass field names through helper macros, and the compiler receives numeric shift/mask constants.

The effective data flow is:

1. DCN 2.0.1 driver sources include `dcn_2_0_1_offset.h` for register addresses and this `dcn_2_0_1_sh_mask.h` file for bit layouts.
2. Register-list macros in DCN block implementations select field names.
3. Helper macros such as `FD(...)` or block-local `FN(...)` concatenate token names to retrieve the `__SHIFT` and `_MASK` constants from this header.
4. Generic register helpers use the shift and mask values to update, set, poll, or decode hardware register fields.

The comment order is significant for human maintenance but has no semantic effect on the compiler. Registers for repeated instances follow a generated pattern: HUBP0/HUBPREQ0/HUBPRET0/cursor0 are followed by the analogous HUBP1/HUBPREQ1/HUBPRET1/cursor0 definitions, then HUBP2 begins near the end of this range.

## State

- This chunk does not allocate storage or maintain software state.
- It encodes hardware state layout as constants: clock gates, DTO phase/modulo values, interrupt status/clear/mask bits, power state bits, display surface addresses, DCC/TMZ flags, viewport coordinates, flip pending/status bits, QoS and TTU timing fields, watermarks, and cursor metadata fields.
- All visible masks are 32-bit register masks. Several full-register fields use `0xFFFFFFFFL`; high-address fields commonly use `0x0000FFFFL`; status/control bits often use single-bit masks such as `0x00000001L` or high-bit masks such as `0x80000000L`.
- Some field names deliberately encode status-clear aliases at the same shift/mask as status bits, for example interrupt or clear fields that share bit positions. Consumers must preserve the intended write-one-to-clear or status-read behavior from the hardware spec; this header only provides bit locations.
- The chunk boundary leaves `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` partially visible: shifts and the first five masks are included through `META_CHUNK_SIZE_C_MASK`, while the remaining masks appear after line 2552.

## Dependencies

- This header depends on consumers including the matching DCN 2.0.1 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`, when they need register addresses as well as field layouts.
- Known direct consumers include DCN 2.0.1 display files such as `dcn201_clk_mgr.c`, `dcn201_resource.c`, and `irq_service_dcn201.c`, which include both the offset header and this shift/mask header.
- Runtime register access depends on AMD display helper APIs in files such as `dm_services.h` and `reg_helper.h`; for example `FD(reg_field)` assumes every referenced field has exactly the generated `__SHIFT` and `_MASK` names.
- The values are generated from AMD ASIC register descriptions. Correctness depends on this generated file staying synchronized with hardware, the paired offset header, and the higher-level DCN 2.0.1 block-specific register lists.
- The repeated instance naming scheme depends on stable register prefixes (`HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, `HUBP1`, `CURSOR0_1`, etc.) matching the names used by block constructors and field-list macros elsewhere in the display driver.

## Risks

- The file is generated-style hardware contract data. Manual edits to a shift or mask can silently corrupt MMIO writes, status polling, interrupt handling, power gating, surface programming, or cursor programming without producing a compile error.
- Token-concatenating helper macros are brittle: a renamed field, missing `_MASK`, missing `__SHIFT`, or instance prefix mismatch becomes a build failure only where that exact field is referenced.
- Numeric masks include many status, interrupt-clear, and mask-control fields with overlapping shifts. Treating identical bit positions as duplicates rather than distinct hardware semantics could break clear/status/mask operations.
- The line range ends mid-register. Any per-chunk analysis that assumes all visible registers are complete would be wrong for `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`.
- The header exposes constants but no access policy. The same field constants may be used in contexts with different sequencing requirements, such as clock enable/gate changes, underflow clears, flip-control updates, or memory power transitions.
- Because many blocks are repeated with only an instance number changed, copy/paste or generator drift can create subtle per-instance mismatches that look visually correct. Cross-checking against the offset header and generated source of truth is necessary before modifying values.
- Several masks use the sign bit (`0x80000000L`) or full width (`0xFFFFFFFFL`) with a signed long suffix on some architectures. Existing kernel code expects these macros, but new code should keep types explicit when mixing with narrower or signed temporaries.

## Unresolved Cross-Chunk References

- The full header continues after line 2552 with the rest of `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, `HUBP2_DCHUBP_CNTL`, later HUBP2/HUBPREQ2/HUBPRET2/cursor blocks, and additional DCN 2.0.1 register fields.
- The paired offset constants are not in this chunk; register addresses and base-index mappings must be read from `dcn_2_0_1_offset.h`.
- Higher-level block register lists and field-list structures that reference these macros are outside this source file, primarily in the DCN 2.0.1 display implementation under `sources/linux/drivers/gpu/drm/amd/display/dc/`.
- Hardware semantics for each field, including legal values, write ordering, read/clear behavior, and power/clock sequencing, are not represented here and must be inferred from DCN driver code or AMD register specifications.


### chunk_7f2a43fcbddb_0002 lines 2553-5079

# Chunk Research: chunk_7f2a43fcbddb_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`  
Line range: 2553-5079

## Scope

This chunk is a generated-style register bitfield header fragment for AMD DCN 2.0.1 display hardware. It contains only preprocessor constants, not C functions or data objects. The exported API surface is the macro namespace itself: every visible `#define` maps one hardware register field to a bit shift (`__SHIFT`) or bit mask (`_MASK`).

The chunk begins in the middle of the `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` mask definitions and ends in the middle of the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` block. That means both boundary register groups are incomplete inside this chunk and must be reconciled with adjacent chunks before per-file synthesis.

## APIs and Macro Families

The main API pattern is:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the raw register mask for the same field.
- Register prefixes encode display-pipe instances and blocks, for example `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, `HUBP3`, `HUBPREQ3`, `CURSOR0_3`, `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, and `CM0`.

Visible register families include:

- `HUBP2_*` lines 2553-2633: hub pipe 2 control, clock gating/status, debug, and measurement window fields. The first three lines are trailing masks for request-size chroma configuration from the prior chunk.
- `HUBPREQ2_*` lines 2635-2970: hub request 2 surface pitch, primary/secondary surface and meta addresses, DCC/TMZ surface control, flip control and interrupts, in-use/earliest-in-use tracking, TTU/QoS timing, blank/destination/prefetch/vblank/flip/nominal delivery parameters, cursor timing, and memory power controls/status.
- `HUBPRET2_*` lines 2972-3077: hub return 2 control, memory power, read-line controls/values/status, and interrupt flags.
- `CURSOR0_2_*` lines 3079-3189: cursor block 0 on instance 2, including cursor enable/type, addresses, size/position/hotspot, stereo, memory power, and display metadata (`DMDATA`) registers.
- `HUBP3_*`, `HUBPREQ3_*`, `HUBPRET3_*`, and `CURSOR0_3_*` lines 3191-3930: a homologous set for hub pipe/request/return/cursor instance 3, with additional `HUBP3_DCSURF_*` surface configuration, address configuration, tiling, and viewport start/dimension fields at the start of the instance.
- `DPP_TOP0_*` lines 3931-3996: display pipe processor top-level control, soft reset, CRC value/control, and host read control fields.
- `CNVC_CFG0_*` and `CNVC_CUR0_*` lines 3998-4100: converter configuration, pixel format, fixed-point conversion biases/scales, color keying, 2-bit alpha LUT, and cursor color/control fields.
- `DSCL0_*` lines 4102-4337: scaler coefficient RAM, scaler mode/taps/init/ratio, manual replication, black offset, update/autocal, overscan, output timing, recout/MPC sizes, line buffer format/memory status, output buffer control, and memory power fields.
- `CM0_*` lines 4339-5079: color management controls including input color-space conversion matrices, gamut remap matrices, biases, degamma LUT/register RAM A/B definitions, and blend gamma LUT/register RAM A/B definitions.

The chunk also contains `// addressBlock:` comments that group register prefixes by hardware register block, such as `dce_dc_dcbubp2_dispdec_hubpreq_dispdec`, `dce_dc_dcbubp3_dispdec_cursor0_dispdec`, `dce_dc_dpp0_dispdec_dscl_dispdec`, and `dce_dc_dpp0_dispdec_cm_dispdec`. These comments are important source-map hints for matching fields to offset headers and generated register tables.

## Control Flow

There is no executable control flow in this chunk. Compile-time flow is purely macro expansion:

1. A DCN implementation header or source includes this mask header alongside a matching offset header.
2. Register-table macros such as `TF_SF(...)`, `HUBP_SF(...)`, or similar AMD display helpers refer to register and field names.
3. The preprocessor resolves those names to shift/mask constants.
4. Runtime register helpers use the constants to pack, unpack, set, or test bitfields in MMIO registers.

The semantic runtime flows represented by the fields are nevertheless visible:

- Hub pipe/request programming flows configure surface addresses, tiling, viewport, pitch, DCC/TMZ, request sizing, and TTU/QoS timing before scanout.
- Flip-related fields expose lock, flip type, pending, stereo, interrupt, and status/clear bits that must be sequenced with vblank and surface-update logic.
- Memory-power fields expose disable/force/shutdown/light-sleep controls and status readbacks for hub request/return, cursor, scaler, and output buffer memories.
- Scaler and color-management fields support staged programming of coefficient RAMs, LUT indices/data, region start/end/slope/segment definitions, and matrix remap coefficients.

## State

The macros name hardware state rather than storing software state. Major state categories visible in this chunk:

- Enable/disable and gating state: `HUBP_DISABLE`, `HUBP_CLOCK_ENABLE`, DPP clock/gate controls, scaler/output-buffer memory power controls.
- Status and clear state: underflow, timeout, no-outstanding-request, flip pending/interrupt, memory power status, read-line status, DMDATA status, CRC status/control.
- Surface state: primary/secondary surface addresses, meta-surface addresses, pitch, DCC indicators, TMZ bits, in-use and earliest-in-use addresses.
- Timing/QoS state: TTU watermarks, global/surface/cursor TTU controls, vblank parameters, destination dimensions, per-line delivery, reference-to-pixel frequency, and prefetch settings.
- Cursor and metadata state: cursor mode, color, size, position, hotspot, stereo selection, surface address, and display metadata address/QoS/software write fields.
- Pixel-processing state: converter pixel format, color keyer, scaler coefficient RAM and ratios, line-buffer configuration, gamut remap/input CSC matrices, degamma and blend-gamma LUT/RAM region controls.

Because many fields have paired luma/chroma suffixes (`_C`) and primary/secondary variants, consumers must preserve the exact suffix semantics when deriving register field tables.

## Dependencies and Integration

This header fragment depends on matching register offset definitions elsewhere in the ASIC register tree; the masks alone do not identify MMIO addresses. Examples found outside this chunk include offset macros for the same register names in DCN offset headers, such as `mmHUBP2_DCHUBP_CNTL`, `mmHUBPREQ2_DCSURF_SURFACE_PITCH`, `mmDPP_TOP0_DPP_CONTROL`, and `mmCM0_CM_DGAM_RAMA_REGION_0_1`.

The chunk is consumed by AMD display code through generated register-field table macros. Repository search shows `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c` includes `dcn/dcn_2_0_1_sh_mask.h`, and DPP headers use fields from this namespace in `TF_SF(...)` lists, for example `DPP_TOP0_DPP_CONTROL`, `DSCL0_*`, and `CM0_CM_DGAM_RAMA_REGION_0_1` fields. The integration contract is name-based, so renaming a macro or changing a suffix would break compile-time table construction.

The numbered pipe families are structurally parallel. Instance `2` and instance `3` hub/request/return/cursor blocks share many field names with only the numeric prefix changed. This allows higher-level display code to use common register programming templates per pipe, but it also makes copy/paste or generation errors hard to detect by visual review.

## Risks

- Boundary incompleteness: line 2553 starts with trailing `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C` masks whose shifts are in the prior chunk; line 5079 stops before all masks for `CM0_CM_BLNDGAM_RAMB_REGION_16_17` and later region blocks.
- Generated constant drift: a single incorrect mask or shift silently changes MMIO bit packing. The compiler will not detect mismatches if the macro name still exists.
- Instance skew: `HUBP2/HUBPREQ2/HUBPRET2/CURSOR0_2` and `HUBP3/HUBPREQ3/HUBPRET3/CURSOR0_3` blocks are mostly homologous. Differences may be intentional hardware differences or generation errors and require comparison with ASIC specifications or adjacent generated headers.
- Reserved-bit writes: masks define exact writable/readable bit ranges. Runtime helpers that compose values without these masks could corrupt reserved bits; helpers using these masks are safer but still depend on correct constants.
- Status/clear semantics: interrupt and status fields in flip, DMDATA, read-line, timeout, and underflow registers often have write-one-to-clear or sticky behavior. This chunk only exposes bit positions, not behavior, so consumer code must know register semantics elsewhere.
- LUT/region programming risk: degamma and blend-gamma RAM A/B region fields use repeated offset/segment patterns. Partial programming or wrong region ordering can alter color pipeline behavior even if every field write is syntactically correct.

## Unresolved Cross-Chunk References

- Prior chunk must provide the start of `HUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, including its `__SHIFT` definitions and earlier masks for `SWATH_HEIGHT_C`, `PTE_ROW_HEIGHT_LINEAR_C`, `CHUNK_SIZE_C`, `MIN_CHUNK_SIZE_C`, and `META_CHUNK_SIZE_C`.
- Following chunk must complete `CM0_CM_BLNDGAM_RAMB_REGION_16_17` masks and continue the remaining blend-gamma RAM B region definitions.
- Whole-file synthesis should verify that every `__SHIFT` has a corresponding `_MASK` for the same `<REGISTER>__<FIELD>` pair, accounting for the two partial boundary groups.
- Whole-file synthesis should cross-link this mask header with the matching DCN 2.0.1 offset header and the consumer register-field table definitions for `dcn201` display code.


### chunk_1cb02bb02f06_0003 lines 5080-7598

# Chunk Research: chunk_1cb02bb02f06_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 5080-7598

## Scope

This chunk is a middle slice of the generated DCN 2.0.1 AMDGPU display register shift/mask header. It contains preprocessor constants only: `__SHIFT` and `_MASK` definitions for bit fields in memory-mapped DCN display registers. There are no functions, structs, variables, executable statements, or conditional compilation blocks in the requested range.

The range starts inside the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` field group, after that register group's first four shift macros were defined in the previous chunk. It ends immediately after the two visible macros for `DSCL2_SCL_HORZ_FILTER_SCALE_RATIO_C`; the next chunk continues with `DSCL2_SCL_HORZ_FILTER_INIT_C` and the rest of the DSCL2 block. The visible range contains 2,117 `#define` lines.

## APIs And Data Defined

- The chunk defines C preprocessor constants used by AMD display register-access helpers to pack, update, and extract individual register fields.
- Each field normally has a shift macro named `<register>__<field>__SHIFT` and a mask macro named `<register>__<field>_MASK`.
- Masks use long integer hex literals such as `0x00000001L`, `0x0007FFFFL`, `0x07F00000L`, or `0xFFFF0000L`; shifts use compact hex positions such as `0x0`, `0xc`, `0x10`, `0x18`, and `0x1c`.
- The visible macro families cover a tail of DPP0 color-management fields, a complete DPP1 top/CNVC/DSCL/CM field set, and the beginning of DPP2 top/CNVC/DSCL fields.

Major visible register-field surfaces are:

- `CM0_*` tail fields for blend-gamma RAM B regions, HDR multiplier, CM memory power control/status, dealpha enable, coefficient formats, shaper LUT programming, shaper RAM A/B region controls, 3D LUT programming, 3D LUT output normalization/offset/scale, and CM test-debug index/data.
- `DPP_TOP1_*` and `DPP_TOP2_*` fields for DPP clock control, soft reset, CRC values, CRC source/control/mask selection, and host-read rate control.
- `CNVC_CFG1_*` and `CNVC_CFG2_*` fields for surface pixel format, format expansion/conversion/bypass/clamping/update-pending, FP bias/scale channels, color-keyer control/ranges, and 2-bit alpha LUT entries.
- `CNVC_CUR1_*` and `CNVC_CUR2_*` fields for cursor enable/mode/pixel inversion/ROM/update-pending, cursor colors, and cursor FP scale/bias.
- `DSCL1_*` fields for scaler coefficient RAM selection/data, scaler mode, tap counts, boundary mode, 2-tap hardcode/sharp controls, manual replication, horizontal/vertical luma and chroma scale ratios/init values, black offset, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer format/control/counter, DSCL memory power control/status, and OBUF control/power.
- `CM1_*` fields for color-management control, input color-space conversion matrices, gamut-remap matrices, bias registers, de-gamma LUT/RAM A/B programming, blend-gamma LUT/RAM A/B programming, HDR multiplier, memory power, dealpha, coefficient formats, shaper LUT/RAM A/B programming, and 3D LUT programming/output scaling.
- Beginning of `DSCL2_*`, through `DSCL2_SCL_HORZ_FILTER_SCALE_RATIO_C`.

## Address Blocks

The generated comments identify these visible address blocks:

- Lines 5080-5647 continue the DPP0 CM block from an earlier address-block comment, covering the tail of `dce_dc_dpp0_dispdec_cm_dispdec`.
- Lines 5648-5712: `dce_dc_dpp1_dispdec_dpp_top_dispdec`, with DPP1 top-level clock/reset/CRC/host-read fields.
- Lines 5715-5787: `dce_dc_dpp1_dispdec_cnvc_cfg_dispdec`, with DPP1 converter configuration and color-keyer fields.
- Lines 5790-5816: `dce_dc_dpp1_dispdec_cnvc_cur_dispdec`, with DPP1 cursor converter fields.
- Lines 5819-6053: `dce_dc_dpp1_dispdec_dscl_dispdec`, with DPP1 scaler, line-buffer, memory power, and OBUF fields.
- Lines 6056-7356: `dce_dc_dpp1_dispdec_cm_dispdec`, the largest complete block in this chunk, with DPP1 color-management fields.
- Lines 7357-7421: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, beginning the DPP2 instance pattern.
- Lines 7424-7496: `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`.
- Lines 7499-7525: `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`.
- Lines 7528-7598: the start of `dce_dc_dpp2_dispdec_dscl_dispdec`.

## Control Flow

There is no direct control flow in this chunk. The macros become compile-time constants after inclusion by DCN 2.0.1 driver files. Runtime control flow exists in consumers that choose a DPP/CM/CNVC/DSCL instance and pass the matching shift/mask pair to register helper macros.

The repeated `0`, `1`, and `2` instance prefixes imply table-driven or macro-expanded setup elsewhere. For example, DPP resource construction can select DPP1 versus DPP2 register tables while using the same logical field names. Field update helpers then use the mask to preserve unrelated bits and the shift to position a new field value inside the 32-bit hardware register.

Programming flows implied by the fields include:

- CM LUT flows: select LUT/RAM bank, program index/data, enable write masks, poll or read config status, and then switch LUT modes.
- DSCL flows: program coefficient RAM tap selection/data, scaler modes, tap counts, scale ratios, init phases, recout/MPC sizes, memory power, and update/autocal bits.
- CNVC/cursor flows: set pixel formats, expansion/bypass/clamp/alpha behavior, color-key ranges, cursor mode/colors, and update-pending status.
- CRC/debug flows: configure DPP CRC sources and masks, read CRC value registers, or use CM test-debug index/data fields.

## State And Data Effects

- The header itself defines no storage and mutates no software state.
- The constants describe stateful hardware register fields. Consumers can use them to mutate display pipeline state in DPP0, DPP1, and DPP2 blocks.
- Many fields are control bits or small enums: enable/reset, bypass, power force/disable, LUT mode, RAM select, CRC source, pixel format, scaler mode, tap count, and update-pending/status.
- Matrix, bias, scale, LUT, endpoint, slope, and region fields are packed fixed-width numeric values. Common widths visible here include 1-bit enables, 2- to 4-bit selectors, 8-bit LUT/color entries, 14- to 19-bit coefficients or offsets, 24-bit fractional init values, and 27-bit scale ratios.
- Repeated RAM region registers pack two regions per 32-bit word. The first region commonly uses LUT offset bits `0:8` and segment count bits `12:14`; the second uses LUT offset bits `16:24` and segment count bits `28:30`.
- Memory power controls and statuses appear for CM, shaper, 3D LUT, DSCL sub-block memories, coefficient RAM, line buffers, alpha memories, and OBUF memories. Correct runtime sequencing depends on consumers respecting power state before programming dependent RAM-backed LUTs or scalers.

## Dependencies

- This generated mask/shift header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`, which supplies the matching register offsets and `_BASE_IDX` constants.
- Direct include sites visible in this repository include DCN 2.0.1 resource setup, IRQ service, and clock-manager code under `sources/linux/drivers/gpu/drm/amd/display/dc/.../dcn201/`.
- DPP color/scaler consumers commonly aggregate these fields through register-list and mask/shift-list macros in DPP headers, for example `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn20/dcn20_dpp.h`.
- Register helper APIs outside this chunk provide the behavior that combines shifts and masks, such as field setting, field extraction, and read-modify-write updates. This chunk only supplies constants for those helpers.
- Correctness depends on the generated field names staying synchronized with offset headers, register-list macros, and the authoritative ASIC register database. There is no local type checking that a field belongs to the intended register.

## Risks And Invariants

- This chunk is not standalone: it starts mid-register-group and ends mid-address-block. Any merged analysis must account for the missing first half of `CM0_CM_BLNDGAM_RAMB_REGION_16_17` and the continuation of `DSCL2_*` fields after line 7598.
- The essential invariant is pairing: every usable field should have a correct `__SHIFT` and `_MASK` pair. At the chunk start, only the final three masks for `CM0_CM_BLNDGAM_RAMB_REGION_16_17` are visible because the earlier shifts and first mask are in the previous chunk.
- Another invariant is bit compatibility: mask values must correspond to the declared shift and expected field width. A stale mask or shift can silently program unrelated hardware bits.
- Repeated DPP instances must remain structurally aligned. `DPP_TOP1/CNVC_CFG1/CNVC_CUR1/DSCL1/CM1` and `DPP_TOP2/CNVC_CFG2/CNVC_CUR2/DSCL2` repeat earlier DPP0 patterns; accidental changes in one instance can misconfigure only one pipe and be hard to isolate.
- Several fields are status or pending bits, not ordinary writable data. Treating status masks such as `*_CONFIG_STATUS`, `*_UPDATE_PENDING`, memory power state, or current RAM select bits as normal control fields could create incorrect polling or read-modify-write behavior.
- LUT and RAM programming fields are sequencing-sensitive. Incorrect index/data/write-enable ordering, wrong RAM A/B selection, or power-disabled memory can cause bad color output or lost LUT writes.
- The file appears generated. Manual edits are high risk unless regenerated from the authoritative register definitions and compared against sibling offset and mask headers.

## Unresolved Cross-Chunk References

- Lines before 5080 contain the start of the `CM0_CM_BLNDGAM_RAMB_REGION_16_17` group and earlier DPP0 CM fields, including de-gamma, blend-gamma RAM A, and the beginning of blend-gamma RAM B.
- Lines after 7598 contain the rest of the `dce_dc_dpp2_dispdec_dscl_dispdec` block, including `DSCL2_SCL_HORZ_FILTER_INIT_C`, vertical scaler fields, black offset, update/autocal, overscan, blanking, recout/MPC size, line-buffer, memory power, and OBUF fields.
- Later chunks are expected to continue DPP2 CM fields and additional DPP/MPC/OPP-style blocks; those are needed to confirm whether the DPP1 pattern repeats exactly for DPP2.
- Runtime sequencing for CM, CNVC, cursor, DSCL, CRC, memory power, and debug registers is outside this generated header. Consumers must be inspected to confirm lock/update ordering, polling, and instance selection.
- Reset values, legal enum values, and hardware side effects for each field are not present in this chunk. They must come from hardware documentation, generator metadata, or surrounding AMD display driver code.


### chunk_0f8080434313_0004 lines 7599-10133

# Chunk Research: chunk_0f8080434313_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`  
Line range: 7599-10133

## Scope

This chunk is a generated-style slice of the AMD DCN 2.0.1 shift/mask header. It contains only preprocessor constants: every visible `#define` is either a field `__SHIFT` value or the matching field `_MASK` value. There are no functions, structs, enums, variables, conditionals, or executable statements.

The range contains 2,112 visible macro definitions: 1,056 shift macros and 1,056 mask macros. These macros describe bit positions and bit widths for DPP/DSCL/CNVC/CM hardware register fields, and are paired with register address macros from `dcn_2_0_1_offset.h`.

The chunk starts inside the DSCL2 scaler block at `DSCL2_SCL_HORZ_FILTER_INIT_C` and ends inside the CM3 blend-gamma RAMB block at `CM3_CM_BLNDGAM_RAMB_END_CNTL1_R`.

## APIs And Data Defined

The API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this range:

- Tail of `DSCL2`: scaler phase/init fields, vertical and chroma filter ratios, black offsets, update/autocal fields, overscan, OTG blanking, recout/MPC size, line-buffer format and partition counters, DSCL/LB memory power control/status, and output-buffer control/power fields.
- Full `CM2` color-management block for DPP2: CM bypass/update state, input CSC matrices, gamut remap matrices, bias fields, degamma control/LUT programming, degamma RAMA/RAMB region tables, blend-gamma control/LUT programming, blend-gamma RAMA/RAMB region tables, HDR multiplier, memory power status/control, dealpha, coefficient format, shaper LUT programming, shaper RAMA/RAMB region tables, second memory-power bank, and 3D LUT mode/data/read-write/output-normalization controls.
- Full `DPP_TOP3` top block: DPP enable/reset/clock/shutdown-style fields, CRC values/control fields, and host-read control.
- Full `CNVC_CFG3` converter config block: surface pixel format, format-control flags, FP bias/scale fields, color keyer control and color values, and 2-bit alpha LUT entries.
- Full `CNVC_CUR3` cursor block: cursor enable/mode/ROM/pixel-alpha/update fields, cursor color registers, and cursor FP scale/bias.
- Full `DSCL3` scaler block: coefficient RAM tap select/data, scaler mode/tap control, DSCL control/2-tap control/manual replicate, horizontal and vertical luma/chroma ratios and filter init fields, black offsets, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer config/counters, DSCL memory power, and output-buffer control/power fields.
- Start of `CM3` color-management block: CM bypass/update state, input CSC and gamut-remap matrix fields, bias, degamma control/LUT/RAMA/RAMB region tables, blend-gamma control/LUT/RAMA table, and visible beginning of blend-gamma RAMB start/slope/end controls.

Repeated region-register macros use a stable packed format: paired region registers expose two LUT offsets and two segment-count fields, generally at shifts `0x0`, `0xc`, `0x10`, and `0x1c` with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

## Control Flow

There is no direct control flow in this chunk. Runtime flow is external:

1. DCN 2.0.1 resource/setup code includes `dcn_2_0_1_offset.h` and this header.
2. Register-list macros in DPP/color/scaler code bind offset macros and these shift/mask macros into register descriptor tables.
3. `REG_SET`, `REG_UPDATE`, `REG_GET`, and related helper macros use the descriptors to pack field values into MMIO register writes or unpack field values from MMIO reads.
4. DPP scaler code programs DSCL filter coefficients, ratios, taps, recout sizes, and line-buffer settings.
5. DPP color-management code programs CSC, degamma, shaper, blend-gamma, and 3D LUT state, often through indexed LUT RAM writes and bank/status fields.
6. Cursor, converter, CRC, memory-power, and reset/clock control paths use the relevant DPP_TOP/CNVC/DSCL/CM fields during display pipe bring-up, update, validation, and teardown.

Ordering inside the header follows generated register-block order, but C execution order is determined only by consumers.

## State

This chunk does not allocate or mutate software state. It defines compile-time constants that indirectly affect hardware state when used by register access helpers.

The constants cover several classes of hardware state:

- Scaler state: coefficient RAM selection/data, luma/chroma scale ratios, fractional/integer filter starts, bottom-field starts, tap counts, 2-tap sharpness, manual replication, overscan, and recout/MPC dimensions.
- Color pipeline state: CM bypass/update bits, input CSC and gamut-remap matrices for normal and `_B` banks, bias fields, degamma, shaper, blend-gamma, HDR multiplier, 3D LUT mode/data/output offsets, and LUT write-enable/config-status masks.
- Cursor and conversion state: pixel format, alpha/keyer controls, FP scale/bias, cursor enable/mode/colors, and update-pending state.
- Power and clock/reset state: DSCL/OBUF/CM memory power force/disable/mode/status fields, DPP soft reset, DPP clock enable/rate, and shutdown disable fields.
- Debug/status state: CRC values/control, update-pending bits, LUT RAM select/status bits, and memory power states.

Many masks describe signed or fixed-point payload slots, but the header itself does not encode signedness, units, legal enumerants, update sequencing, or reset defaults.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h` provides the register offsets and base indices that must match these field layouts.
- DCN 2.0.1 display code includes this header from `display/dc/resource/dcn201/dcn201_resource.c`, `display/dc/irq/dcn201/irq_service_dcn201.c`, and `display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`.
- `display/dc/dpp/dcn10/dcn10_dpp.h` and related DPP headers define token-pasting register/field descriptor macros such as `SRI`, `TF_SF`, and typed shift/mask structs. Those macros rely on these exact field names.
- `display/dc/dpp/dcn10/dcn10_dpp_dscl.c` consumes DSCL scaler field descriptors for coefficient RAM, filter ratios, filter init, taps, and mode programming.
- `display/dc/dpp/dcn20/dcn20_dpp_cm.c` consumes CM field descriptors for degamma/blend/shaper programming and 3D LUT programming.
- `display/dc/dpp/dcn10/dcn10_dpp.c` and cursor/converter paths consume DPP_TOP and CNVC field descriptors for clocking, control, cursor, and converter setup.
- Register access helpers in `reg_helper.h` rely on the shift/mask pairing to pack field values consistently.
- The hardware register database or generated source of truth is an external dependency; this chunk alone cannot prove that masks match silicon documentation.

## Risks And Invariants

- Boundary risk: line 7599 starts at `DSCL2_SCL_HORZ_FILTER_INIT_C`; preceding DSCL2 horizontal ratio/init and coefficient/tap/mode fields are outside this chunk. A local-only review cannot validate the full DSCL2 field set.
- Boundary risk: line 10133 ends after `CM3_CM_BLNDGAM_RAMB_END_CNTL1_R`; the matching `END_CNTL2_R` fields and remaining RAMB region table continue after this chunk.
- Each field should have exactly one `__SHIFT` and one `_MASK` macro. This chunk preserves that one-to-one invariant for all visible definitions.
- Offset and mask headers must remain synchronized. A correct mask applied to the wrong `mm`/`reg` offset can silently write unrelated hardware fields.
- Macro names are consumed through token pasting. Renaming a register or field macro breaks descriptor construction even when the numeric value is unchanged.
- The color LUT sections are large and repetitive. Generation or merge errors in region index names, channel suffixes (`_B`, `_G`, `_R`), or RAM bank suffixes (`RAMA`, `RAMB`) are easy to miss by visual inspection.
- Indexed LUT programming depends on masks for index, data, write-enable, RAM select, and config-status fields. Incorrect masks can corrupt LUT contents, select the wrong bank, or poll the wrong status bit.
- Power-control fields mix force, disable, mode, and status concepts in nearby bit positions. Misusing a status mask as a control mask, or vice versa, would affect DSCL/OBUF/CM memory power behavior.
- Several fields represent packed dimensions or fixed-point ratios. Consumers must range-check values before packing; the header only clips through bit masks if helpers mask values.
- `L`-suffixed masks are preprocessor integer constants. Consumers should use unsigned register-width types to avoid sign-extension surprises for masks that include high bits such as `0xFFFF0000L` or `0xF0000000L`.
- Generated macro namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in the same translation unit can cause duplicate definitions or wrong field layouts.

## Unresolved Cross-Chunk References

- The beginning of the DSCL2 scaler block, including coefficient RAM, scaler mode, tap control, DSCL control, 2-tap control, manual replicate, horizontal ratio, and non-chroma horizontal init fields, is before line 7599.
- The rest of the CM3 blend-gamma RAMB block follows line 10133, starting with `CM3_CM_BLNDGAM_RAMB_END_CNTL2_R` and continuing through RAMB region registers.
- Later CM3 fields after the blend-gamma RAMB section are outside this chunk, so the complete DPP3 color-management field set cannot be reconstructed from this range alone.
- File-level include guard, license header, earlier DPP0/DPP1/DPP2 blocks, later register blocks, and final `#endif` are outside this chunk.
- Legal value ranges, update sequencing, required waits/polls, locking, and hardware reset defaults live in consumer driver code and hardware documentation, not in this macro-only header slice.


### chunk_2192484a568c_0005 lines 10134-12636

# Chunk Research: chunk_2192484a568c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 10134-12636

## Scope

This chunk is a generated AMD DCN 2.0.1 ASIC register shift/mask header slice. It contains only preprocessor definitions and address-block comments; it has no C declarations, functions, storage definitions, or executable statements. The macros encode bit shifts and masks for register fields consumed by AMDGPU Display Core register helper macros in other files.

The range starts inside the `CM3` color-management block at `CM3_CM_BLNDGAM_RAMB_END_CNTL2_R` and ends inside the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` register. Both boundaries are partial: earlier chunks contain the beginning of the `CM3` BLNDGAM RAMA/RAMB family, and the next chunk continues `MPCC_OGAM2` RAMB regions before moving into later address blocks.

## APIs And Register Macro Surface

The exported surface is a large set of `#define` constants following the generated naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask, generally with an `L` suffix.

Visible register groups include:

- `CM3_CM_BLNDGAM_RAMB_*` tail entries for programmable blend-gamma RAM B regions, including region pairs `0_1` through `32_33`. Each paired region register exposes two LUT offsets and segment counts using the repeated bit layout `offset@0`, `segments@0xc`, `offset@0x10`, `segments@0x1c`.
- `CM3_CM_*` color-management controls after blend gamma: HDR multiplier coefficient, shared/blend-gamma memory power control/status, dealpha enable, coefficient-format selectors, shaper LUT control, shaper offsets/scales, shaper RAMA/RAMB start/end/region tables, shaper/HDR3DLUT memory power state, 3D LUT mode/index/data/read-write controls, output normalization/offset/scale fields, and test-debug index/data fields.
- Address blocks `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc4_dispdec`. Each `MPCCn` block repeats top/bottom selector, OPP id, blend/control fields, stereo-mux control fields, update-lock selector/status, top/bottom gain, background color components, MPCC OGAM memory power state, stall interrupt status, and idle/busy/disabled/data-error status masks.
- Address block `dce_dc_mpc_mpc_cfg_dispdec`, covering global MPC clock gating, soft resets for MPCC0-4 and SFR/SFT units, bypass background color, stall grace window, host-read rate control, vupdate lock-set bit registers for sets 0-3, output mux/rate/flow-control fields for output 0 and 1, and denormalization clamp/mode fields for output 0 and 1.
- Address blocks `dce_dc_mpc_mpcc_ogam0_dispdec`, `dce_dc_mpc_mpcc_ogam1_dispdec`, and the start of `dce_dc_mpc_mpcc_ogam2_dispdec`. These define MPCC output-gamma LUT mode/index/data/RAM-control fields plus RAMA/RAMB segmented exponential-region programming fields for B/G/R channels.

There are no wrapper macros, inline functions, enums, structs, or type definitions in this chunk.

## Control Flow

There is no local control flow. Runtime behavior is created only when other AMD Display Core code includes this header and passes these masks/shifts to register access helpers.

The implied external flow is:

1. Display code selects an ASIC block instance such as CM3, MPCC0-4, MPC output 0/1, or MPCC OGAM0-2.
2. Register helpers read, compose, or write 32-bit MMIO register values using a field macro's mask and shift.
3. Hardware interprets the resulting field values to configure color pipeline LUTs, MPCC blending/output selection, vupdate locking, reset/clock state, memory power state, status clearing, interrupt masking/acknowledgement, and output denormalization.

The chunk itself performs no branching, validation, locking, or MMIO.

## State And Data Effects

The file contributes compile-time constants only. It allocates no memory and maintains no software state.

Hardware state affected by consumers of these macros includes:

- CM3 color-processing state: blend-gamma RAMB region layout, shaper LUT/RAM programming, HDR multiplier, coefficient formats, 3D LUT addressing/data format, and related memory power controls.
- MPCC state for five compositor slices: top/bottom source routing, OPP routing, alpha/blend modes, global alpha/gain, stereo-mux polarity controls, update-lock status selection, background color, OGAM memory power, stall interrupt bits, and status/error flags.
- MPC global state: display-clock gating bit, soft-reset bits for MPCC/SFR/SFT/MPC units, vupdate lock registers, output mux selection, output rate/flow-control status/ack fields, and denormalization clamp ranges.
- MPCC OGAM state: per-instance LUT index/data/RAM bank selection/config status plus RAMA/RAMB piecewise exponential curve programming.

Several visible fields are status or clear/ack controls (`*_STATUS`, `*_CLEAR`, `*_ACK`, `*_INT_MASK`, `*_EXCEPTION_ACK`). Misuse by consumers can clear hardware latches or mask interrupts, but this chunk itself has no side effects.

## Dependencies

This chunk depends on the surrounding generated register-header ecosystem:

- Register address macros for the same register names are expected in nearby generated headers, typically an `*_offset.h` file in the same ASIC register tree. This `*_sh_mask.h` file only gives field layout.
- Display Core code usually consumes these macros through register helper layers that combine `reg`, `mask`, and `shift` tables for a hardware generation.
- Naming and field layouts must stay aligned with DCN 2.0.1 hardware register specifications and with sibling instance blocks outside this chunk.
- The repeated instance families (`MPCC0` through `MPCC4`, `MPCC_OGAM0` through `MPCC_OGAM2`) depend on identical field layouts across instances; instance selection is represented by the macro prefix, not by runtime data here.

No standard-library headers, kernel APIs, or local C symbols are referenced directly in this range.

## Risks And Invariants

- The chunk is generated-style data. Manual edits are high risk because one incorrect mask/shift silently corrupts register programming while still compiling.
- Mask/shift pairs must match exactly. For example, two adjacent 16-bit fields commonly use shifts `0x0` and `0x10` with masks `0x0000FFFFL` and `0xFFFF0000L`; packed 12-bit or 14-bit fields use different masks. Consumers generally trust these constants and do not rederive widths.
- Register instance repetition is an invariant. `MPCC0` through `MPCC4` expose the same field names and masks in this chunk; divergence may indicate either a hardware exception or a generation error requiring source-spec confirmation.
- LUT region macros use positional, repeated layouts for many region pairs. Dropping or renaming one region pair can break table-driven code that expects complete 0-33 region coverage.
- Some fields represent write-one-to-clear or acknowledge semantics in hardware naming (`*_CLEAR`, `*_ACK`, `*_STATUS_CLEAR` in nearby families). Using a mask as if it were a passive status field can cause destructive register writes in consumer code.
- The line range is not syntactically independent C. It starts after earlier `CM3_CM_BLNDGAM_RAMB_*` definitions and ends before completing the `MPCC_OGAM2` RAMB region sequence.

## Unresolved Cross-Chunk References

- The file prologue, include guards, generation metadata, and initial DCN/DCHUB/HUBP register families are outside this chunk.
- The start of the `CM3_CM_BLNDGAM_RAMA/RAMB` family is in the previous chunk; this range only contains the tail of RAMB and later CM3 color-management fields.
- The `MPCC_OGAM2` block is incomplete here. Region pairs after `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` and the subsequent `MPCC_OGAM3` block begin in the next chunk.
- The matching register address/offset definitions and the C files that build AMD Display Core register tables are outside this chunk.
- Hardware semantic details, allowed enumerated values for fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `CM_3DLUT_MODE`, or `MPC_OUT_DENORM_MODE`, and reset defaults are not encoded in this header slice.


### chunk_22bdd6641693_0006 lines 12637-15150

# Chunk Research: chunk_22bdd6641693_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`  
Line range: 12637-15150

## Scope And Shape

This chunk is a generated-style AMD DCN 2.0.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, storage, includes, conditional compilation, or executable statements are visible in this range. The API surface is the set of `#define` names ending in `__SHIFT` and `_MASK`, grouped by register comments and hardware address-block comments.

The chunk starts in the middle of the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` definition group, continues through full `MPCC_OGAM3` and `MPCC_OGAM4` output-gamma blocks, then covers MPC output CSC, OPP formatter/display pattern/buffer/pipe blocks, ODM input blocks, nearly all of the `OTG0` timing generator block, and the beginning of the `OTG1` timing generator block. The final visible line is the mask for `OTG1_OTG_PIXEL_DATA_READBACK0__OTG_PIXEL_DATA_BLUE_CB`, so the `OTG1` readback group and later `OTG1` registers continue outside this chunk.

## Macro API Surface

The macros expose bitfield metadata for register access helpers elsewhere in the AMDGPU display stack. Each field normally has:

- a `REGISTER__FIELD__SHIFT` constant giving the low bit position;
- a `REGISTER__FIELD_MASK` constant giving the field bit mask as a long integer literal;
- grouping comments naming the underlying register, for example `//OTG0_OTG_CONTROL`;
- address-block comments naming the decoded hardware block, for example `// addressBlock: dce_dc_optc_otg0_dispdec`.

Visible API families include:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_22_23` through `REGION_32_33`, plus trailing `REGION_20_21` masks at the chunk start. These define LUT offsets and segment counts for output gamma RAM B regions.
- Full `MPCC_OGAM3_*` and `MPCC_OGAM4_*` families under `dce_dc_mpc_mpcc_ogam3_dispdec` and `dce_dc_mpc_mpcc_ogam4_dispdec`. Each instance defines mode, LUT index/data, LUT RAM control, RAM A/RAM B start/slope/end controls for blue/green/red channels, and paired region descriptors `0_1` through `32_33`.
- `MPC_OUT_CSC_*` macros under `dce_dc_mpc_mpc_ocsc_dispdec`, covering coefficient format and two output CSC instances, `MPC_OUT0` and `MPC_OUT1`. Coefficients are split across `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34`, each with A/B coefficient banks.
- `FMT0_*` and `FMT1_*` macros under OPP formatter address blocks. These define component clamp ranges, dynamic expansion, formatter control, bit depth and dithering controls, dither random seeds, clamp control, side-by-side stereo, 4:2:0 memory, and 4:2:2 control fields.
- `DPG0_*` and `DPG1_*` macros for display pattern generator control, ramp setup, dimensions, RGB/YCbCr colors, offset segments, and status.
- `OPPBUF0_*` and `OPPBUF1_*` macros for OPP buffer control and 3D parameters, plus `OPP_PIPE0_OPP_PIPE_CONTROL`, `OPP_PIPE1_OPP_PIPE_CONTROL`, and `OPP_TOP_CLK_CONTROL`.
- `ODM0_OPTC_*` and `ODM1_OPTC_*` macros for OPTC input global control, data source selection, data format, bytes-per-pixel, width, input clock, and spare registers.
- `OTG0_*` macros for the first output timing generator. This is the largest visible block and includes horizontal/vertical timing, dynamic refresh-rate totals, event/status/interrupt fields, trigger controls, force-count controls, stereo/interlace/blanking controls, readback/status counters, snapshot controls, double-buffer/update locks, color registers, vertical interrupts, CRC controls/data/windows, static-screen detection, 3D structure, global sync lock, master update lock, global sync control, timing range status, DRR request controls, DSC start position, and spare register fields.
- Beginning `OTG1_*` macros for the second timing generator: horizontal/vertical timing, trigger A/B, force count, stereo force next eye, OTG control, blank/interlace status, and the first readback field group.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time symbol resolution:

1. This header is included by DCN 2.0.1 register programming code.
2. Call sites select a register macro namespace, such as `OTG0_OTG_CONTROL`, and a field macro suffix, such as `OTG_MASTER_EN`.
3. Register helper macros/functions use the `_MASK` and `__SHIFT` values to construct writes, extract reads, or clear/set specific hardware fields.

Hardware sequencing is implied by register semantics but not implemented here. For example, update-lock, interrupt-ack, trigger-clear, CRC, LUT write-enable, and status fields are represented only as bit positions and masks. Any ordering constraints must be enforced by source chunks containing the register access code.

## State Modeled By The Constants

The constants describe externally visible hardware register state rather than C program state.

- OGAM state: per-MPCC output gamma mode, LUT index/data, RAM select/write enable/config status, region start/slope/end parameters, and RAM A/RAM B region layout. Region macros encode two regions per 32-bit register with low region fields at shifts `0x0`/`0xc` and high region fields at `0x10`/`0x1c`.
- CSC state: output color-space conversion coefficient format and per-output coefficient banks. The A/B coefficient-bank split suggests double-buffered or alternate coefficient storage, but this chunk only exposes field layout.
- Formatter state: clamp minima/maxima, dynamic expansion mode, dithering depth/mode/random-enable, dither seeds, pixel encoding controls, stereo formatting, and chroma subsampling related controls.
- Pattern/buffer/pipe state: DPG test pattern configuration and colors, OPP buffer size/boundary/3D parameters, pipe enable/status/control fields, and OPP top-level clock controls.
- ODM/OPTC input state: data source, format, bytes per pixel, width, clock control, and global input controls for ODM instances.
- OTG state: active timing totals, blank/sync windows, dynamic vertical total range, event and interrupt state, trigger routing and manual triggers, force-count requests, stereo/interlace state, counters, snapshot state, vertical interrupt positions, CRC capture windows/results, global sync lock state, static screen detection, DRR, and DSC start positioning.

Several visible fields are likely write-one-to-clear or side-effect controls by name, including interrupt acknowledgements/clears, trigger clear bits, force-count clear, CRC continue/clear style fields, update locks, and snapshot controls. The exact access semantics are not defined in this header.

## Dependencies And Integration Points

This chunk depends on matching register address definitions elsewhere, typically sibling generated headers such as offset/address headers for `dcn_2_0_1`. These shift/mask macros are only useful when paired with the correct register address macros and register access helpers.

Expected consumers are AMDGPU DC/DCN display code paths that program:

- MPCC output gamma LUTs and region descriptors;
- MPC output color-space conversion;
- OPP formatter, pattern generator, buffer, and pipe controls;
- ODM/OPTC input routing;
- OPTC/OTG timing, synchronization, interrupt, CRC, and DRR behavior.

The naming convention is itself an integration contract. Consumers often use token-pasting helper macros, so register, field, instance, and suffix spelling must remain exactly aligned with offset headers and register lists.

## Risks And Fragile Points

- Chunk boundary risk: line 12637 starts after the beginning of the `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` group, and line 15150 ends inside `OTG1_OTG_PIXEL_DATA_READBACK0`. A merged report must consult adjacent chunks for complete register groups.
- Generated constant risk: a single wrong shift or mask silently corrupts hardware programming. There is no type checking, range checking, or compile-time relation between a mask and its shift.
- Instance-copy risk: many blocks are near-identical across instances (`OGAM3`/`OGAM4`, `FMT0`/`FMT1`, `DPG0`/`DPG1`, `ODM0`/`ODM1`, `OTG0`/`OTG1`). Copy or generation errors can affect one instance while appearing structurally correct.
- Field-width risk: several fields use packed multi-field masks such as `0xFFFF0000L`, `0x7FFF0000L`, `0x70000000L`, and `0x80000000L`. Callers must not pass unshifted values wider than the mask permits.
- Side-effect field risk: status/ack/clear/update-lock/trigger fields are exposed as plain masks, indistinguishable from passive configuration fields at the macro level. Incorrect read-modify-write behavior in consumers could clear interrupts, trigger events, or hold display updates locked.
- Cross-header alignment risk: these `_MASK` and `__SHIFT` names must match register offsets and field lists in companion headers. A mismatch can compile but program the wrong hardware register or bitfield.
- Hardware documentation dependency: this file does not define legal enum values for mode/source/select fields, only bit positions. Callers must obtain valid values from hardware documentation or higher-level driver definitions.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the complete `MPCC_OGAM2` block, especially `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_20_21` shifts and earlier RAM A/RAM B definitions.
- Earlier chunks likely define `MPCC_OGAM0`, `MPCC_OGAM1`, and earlier `MPCC_OGAM2` mode/LUT/control/start/slope/end fields, needed to compare instance consistency across all MPCC output-gamma blocks.
- Later chunks are needed to finish `OTG1_OTG_PIXEL_DATA_READBACK0`, the rest of the `OTG1` timing generator block, and any following OTG/OPTC instances.
- Companion source chunks outside this header are needed to identify actual helper APIs that consume these macros, the legal field values, and the sequencing requirements for LUT writes, update locks, CRC capture, interrupts, dynamic refresh rate, and global sync lock programming.


### chunk_0d42bda0cb60_0007 lines 15151-17568

# Chunk Research: chunk_0d42bda0cb60_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 15151-17568

## Scope

This chunk is a DCN 2.0.1 register field shift/mask header fragment. It contains preprocessor constants only; there are no functions, types, runtime branches, loops, or call sites. The exported API surface is the set of `#define` names consumed by AMDGPU DC register helpers to pack, mask, and decode MMIO register fields.

The slice starts in the middle of `OTG1_OTG_PIXEL_DATA_READBACK0`, continues through a large `OTG1` timing/status block, crosses several DIO address blocks, and ends inside `DIG0_TMDS_CTL2_3_GEN_CNTL` after defining shifts through `TMDS_CTL3_FB_SYNC_CONT`.

## APIs And Macro Families

- `OTG1_OTG_*` constants dominate the first part of the chunk. They describe OPP timing generator instance 1 fields for status readback, counters, stereo state, snapshots, interrupts, update locking, blank/black colors, vertical interrupt positions, CRC windows/data, static screen detection, 3D structure control, global sync lock, GSL, VUPDATE/VREADY/VSTARTUP, DRR, request control, and DSC start position.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, and `OPTC_CLOCK_CONTROL` appear under `dce_dc_optc_optc_misc_dispdec`. These expose source muxing and OPTC clock enable/gating/reset/status bits.
- `DC_I2C_*` and `DIO_*` appear under `dce_dc_dio_dout_i2c_dispdec`. They cover software/hardware I2C control, arbitration, interrupt state, DDC1/DDC2 speed and setup, transaction descriptors, data FIFOs, scratch registers, DIO memory power state/control, DIO clocks, HDMI RX status timer, and generic interrupt message/clear fields.
- `HPD0_DC_HPD_*` and `HPD1_DC_HPD_*` appear under their respective HPD address blocks. Each instance has interrupt status/control, HPD control, fast-train control, and toggle filter fields.
- `DP_AUX0_AUX_*` and `DP_AUX1_AUX_*` appear under DP AUX0/AUX1 address blocks. The two instances mirror each other: AUX control, SW control, arbitration, interrupt control, software and link-service status/data, DPHY TX/RX controls, and DPHY TX/RX status.
- `DIG0_*` appears under `dce_dc_dio_dig0_dispdec`. This includes front-end and back-end DIG controls, output CRC, clock/test/random pattern generation, FIFO status, HDMI packet/control/status fields, AFMT audio/infoframe/channel-status fields, DME control, and TMDS control fields.

Every register field generally has a pair:

- `REGISTER__FIELD__SHIFT` gives the bit offset.
- `REGISTER__FIELD_MASK` gives the bit mask as a long integer literal with `L` suffix.

## Control Flow

There is no executable control flow in this chunk. The effective compile-time flow is inclusion by C source or other headers, after which register helper macros can combine these constants with register address definitions from sibling headers. Runtime behavior is entirely in consumers that read/write MMIO registers using these symbols.

The visible ordering follows hardware address block order:

1. Continuation of `OTG1` field definitions.
2. OPTC misc display decode fields.
3. DIO I2C and shared DIO fields.
4. HPD0, then HPD1.
5. DP AUX0, then DP AUX1.
6. DIG0 display encoder fields, including HDMI/AFMT/TMDS.

## State Represented

- Timing generator state: vertical/horizontal blank/active/sync bits, current counters, frame counts, stereo eye/3D state, snapshot positions, interrupt enables/status/clear bits, update locks, global sync status, DRR average/last total, and DSC start position.
- Display output colors and CRC: blank/black color components, extended color bits, CRC enable/select/continuous mode, CRC window bounds, CRC result words, and CRC signature masks/control.
- Clock and power state: OTG and OPTC clock enable/gate/reset/busy fields, DIO clock gating, DIO memory power states and force/disable controls for I2C, DP, HDMI, AFMT, SYMCLK, and DPHY-related memories.
- Link sideband and hotplug state: HPD interrupt/status/filter fields, AUX transaction command/address/length/data fields, AUX arbitration, AUX interrupt enables/status, AUX timeout/retry/error/done status, and DPHY calibration/status fields.
- HDMI/audio packet state: HDMI deep color/packing/null/audio/ACR/VBI/infoframe/generic packet controls, ACR N/CTS values and status, AFMT audio packet control, audio infoframe fields, IEC 60958 channel status fields, audio CRC/ramp test fields, and AFMT FIFO/enable/change status.
- TMDS state: TMDS phase, control character enables, feedback select/delay, stereo sync selection, sync/DC-balance character patterns, control-bit output fields, DC balancer controls, and the beginning of control generator fields for TMDS CTL0-3.

## Dependencies

- This header fragment depends on the preprocessor only. It has no local includes in the inspected range and introduces no symbols requiring storage or linkage.
- Consumers need matching register address macros, likely from the corresponding `dcn_2_0_1_offset.h` or related generated ASIC register headers. These masks are not useful alone without the register offsets and the common read/modify/write helpers used by AMDGPU DC code.
- Naming is tightly coupled to generated AMD register naming conventions. Existing driver macros often construct field accessors from `reg`, `field`, `mask`, and `shift` symbol names, so spelling is part of the API.
- Instance-specific names (`OTG1`, `HPD0`, `HPD1`, `DP_AUX0`, `DP_AUX1`, `DIG0`) depend on sibling chunks for other hardware instances and for adjacent definitions that are split by this chunk boundary.

## Risks

- The chunk begins at line 15151 with only `OTG1_OTG_PIXEL_DATA_READBACK0__OTG_PIXEL_DATA_GREEN_Y_MASK`; the matching comment, blue field, and shift definitions for that register are in the previous chunk. Treating this chunk as standalone can make that register appear incomplete.
- The chunk ends at line 17568 partway through `DIG0_TMDS_CTL2_3_GEN_CNTL`. Masks for the visible shifts and later fields such as `TMDS_CTL3_PATTERN_OUT_EN` are expected in the next chunk. A merged report must reconcile this split register.
- All values are raw hardware ABI constants. Any edit to bit positions, masks, suffixes, or names can silently corrupt MMIO programming and break display bring-up, hotplug, AUX/I2C transactions, audio packets, or timing synchronization.
- Several status/control registers include clear/ack bits adjacent to status bits, such as OTG snapshot/range/GSL status, I2C interrupt status, HPD interrupt status, AUX status, HDMI/AFMT FIFO/change acknowledgements. Consumers must know which fields are write-one-to-clear or write-sensitive from hardware docs or driver usage; this header only exposes masks.
- The `DIG0_AFMT_VBI_PACKET_CONTROL` block has blank lines between related shift/mask definitions but no functional separation. Automated parsers that assume each comment block is contiguous nonblank macro text should handle this.
- Repeated instance blocks (`DP_AUX0`/`DP_AUX1`, `HPD0`/`HPD1`) are almost identical but must not be deduplicated mechanically in this generated header because symbol names encode hardware instance identity.

## Unresolved Cross-Chunk References

- Previous chunk: `OTG1_OTG_PIXEL_DATA_READBACK0` starts before line 15151. The report for this file should merge the partial green mask here with earlier shift/mask definitions for the same register.
- Previous chunks likely contain the start of the `OTG1` address block and earlier timing generator registers for OTG1, plus OTG0 or other instance families needed to compare instance consistency.
- Next chunk: `DIG0_TMDS_CTL2_3_GEN_CNTL` continues after line 17568. The visible shifts for CTL2/CTL3 require downstream masks and remaining fields to make the register definition complete.
- Next chunks likely continue the rest of `DIG0` TMDS/DIG definitions and may introduce additional DIG instances (`DIG1`, etc.) that mirror this block.
- Sibling offset/header files are needed to map these mask names to numeric register addresses and to determine which generated macros are included in field-list structures.


### chunk_ce3248c0c9a9_0008 lines 17569-20007

# Chunk Research: chunk_ce3248c0c9a9_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 17569-20007

## Scope

This chunk is a middle slice of a generated AMD DCN 2.0.1 register shift/mask header. It contains only preprocessor definitions for register fields: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no C functions, structs, declarations with storage, or executable statements.

The range starts inside the `DIG0_TMDS_CTL2_3_GEN_CNTL` field list, at `TMDS_CTL3_PATTERN_OUT_EN__SHIFT`, and ends inside the first half of `DC_GPIO_HPD_A`, after the HPD1-HPD4 shift definitions. The missing start and end of those two register groups are cross-chunk dependencies.

## APIs And Data Defined

The visible API is the macro namespace consumed by AMD display register helper tables. Each macro follows:

- `<REGISTER>__<FIELD>__SHIFT` for the field lsb position.
- `<REGISTER>__<FIELD>_MASK` for the full 32-bit field mask.

The chunk covers these functional register families:

- Tail of `DIG0` encoder macros: TMDS control bits, DIG version/lane enable, AFMT audio clock control, AFMT VBI generic update bits, and HDMI generic packet immediate-send bits.
- Complete `DP0` DIO DisplayPort field families for link state, pixel format, MSA fields, stream enable/status, steering FIFO overflow, DPHY training/scrambling/CRC, secondary-data packet controls, MST/MSE slot-allocation controls, DSC enable, metadata transmission, DB control, and bytes-per-pixel.
- Complete `DIG1` stream encoder field families for front-end and back-end DIG control, output CRC, test/random patterns, FIFO status, HDMI metadata/generic/audio/ACR/infoframe controls, AFMT/IEC60958/audio/ISRC/MPEG/generic-header registers, TMDS pattern and control generation, DIG lane enable, and AFMT VBI generic update bits.
- Complete `DP1` DisplayPort field families mirroring the `DP0` groups, with an extra `DP1_DP_DPHY_BS_SR_SWAP_CNTL` group visible.
- DCIO and chip-level GPIO groups: `DC_GENERICA`, `UNIPHYA_*`, `UNIPHYB_*`, `DC_PINSTRAPS`, `DCIO_CLOCK_CNTL`, `DC_GPIO_DDC1_*`, `DC_GPIO_DDC2_*`, `DC_GPIO_HPD_MASK`, and the beginning of `DC_GPIO_HPD_A`.

These macros are not invoked directly in this header. They become compile-time constants for register table initialization through macros such as `SE_COMMON_MASK_SH_LIST_DCN20`, `LINK_ENCODER_MASK_SH_LIST_DCN20`, `DDC_MASK_SH_LIST_COMMON`, and GPIO translation code.

## Control Flow

There is no runtime control flow in this range. Runtime behavior appears when other files include this header and use the generated constants with register-helper macros:

- `dcn201_resource.c` includes this header and builds stream encoder, link encoder, AUX/DDC/HPD, audio, DIO, and other block-specific register shift/mask tables.
- Stream encoder code uses the DIG/HDMI/AFMT/TMDS/DP field constants through `REG_SET`, `REG_UPDATE`, `REG_UPDATE_N`, and `REG_WAIT`-style helpers to program audio/video infoframes, DP secondary packets, link enablement, timing metadata, DSC, and test patterns.
- Link encoder and DIO construction use the UNIPHY and DIO/DCIO fields to configure physical link routing, lane inversion, xbar source selection, and display I/O clock or light-sleep behavior.
- DDC/GPIO/HPD paths use the DDC and HPD field constants to map logical connector operations to bit masks for AUX/DDC pad mode, pull-down enable, receive status, and hot-plug detect pins.

Thus the chunk is compile-time input to hardware access paths, not a self-contained control-flow unit.

## State And Data Effects

The macros themselves create no storage and mutate no state. Their effects are indirect and hardware-facing:

- `_SHIFT` and `_MASK` values determine which bits register helper code reads, writes, clears, polls, or acknowledges in memory-mapped display registers.
- DP/DIG/HDMI/AFMT fields control display stream state, audio packet generation, generic packet update/send scheduling, CRC/test modes, DP training symbols, scrambling, MST/MSE slot allocation, DSC packetization, and metadata transmission.
- UNIPHY and DCIO fields affect physical-link enablement, lane muxing, lane inversion, pixel-valid reset behavior, pinstrap interpretation, and display I/O clock gating.
- DDC and HPD fields affect connector side effects: I2C/AUX pad mode, pull-down settings, receive bits, and hot-plug detect masking/status.

Correctness depends on exact pairing between each visible field's shift and mask, and on matching register offsets from `dcn_2_0_1_offset.h`.

## Dependencies

- The sibling offset header `dcn_2_0_1_offset.h` provides the `mm...` register addresses and base-index macros that pair with these field definitions.
- DCN201 resource, clock, and IRQ code include this header directly: `dcn201_resource.c`, `dcn201_clk_mgr.c`, and `irq_service_dcn201.c`.
- Display helper macros in `reg_helper.h` and block headers expand symbolic field names into the `__SHIFT` and `_MASK` macros in this file.
- DDC and GPIO translation paths depend on specific DC GPIO names from this chunk, notably `DC_GPIO_DDC1_MASK`, `DC_GPIO_DDC2_MASK`, `DC_GPIO_HPD_MASK`, and `DC_GPIO_HPD_A`.
- Similar ASIC-generation headers under `include/asic_reg/dcn/` and `include/asic_reg/dpcs/` provide comparable field layouts for other DCN/DPCS versions; those are useful for validation but are not substitutes for this chip-specific header.

## Risks And Invariants

- This is generated hardware-definition data. Manual edits are high risk because a one-bit shift or mask error can silently program the wrong hardware field.
- The chunk boundaries are not semantic boundaries. The `DIG0_TMDS_CTL2_3_GEN_CNTL` group begins before line 17569, and `DC_GPIO_HPD_A` continues after line 20007.
- The `_SHIFT` and `_MASK` definitions for a field must stay consistent. A matching name with a mismatched bit position can pass compilation while causing incorrect read-modify-write behavior.
- Multi-instance register families must stay instance-aligned. `DIG0`/`DP0` and `DIG1`/`DP1` field layouts are expected to mirror each other where the hardware block is replicated.
- Several fields are status or pending bits, such as generic packet pending, stream status, FIFO overflow, CRC status, and training status. Treating status bits as ordinary writable controls in consumers can cause lost events or ineffective polling.
- GPIO and HPD fields affect connector detection and DDC/AUX operation. Incorrect masks can break display hotplug, EDID reads, or AUX communication.
- Numeric constants use a trailing `L`. Formatting or regeneration must preserve integer-width assumptions expected by the Linux C build and register helper macros.

## Unresolved Cross-Chunk References

- The full `DIG0_TMDS_CTL2_3_GEN_CNTL` shift list begins before this chunk, so the complete TMDS CTL2/CTL3 field map requires the previous chunk.
- The rest of `DC_GPIO_HPD_A`, plus subsequent `DC_GPIO_HPD_EN` and related HPD groups, are after line 20007.
- The include guard, file-level provenance, and other address blocks are outside this range.
- The matching register offsets in `dcn_2_0_1_offset.h` are outside this chunk and must be checked to confirm register-address pairings.
- The actual register programming logic is in display core/resource/link/stream/GPIO files, not in this header.
- Any generator or source database used to produce these masks is not visible here, so field semantics are inferred from names and consumer patterns.


### chunk_07ef7cb4e1e6_0009 lines 20008-22091

# Chunk Research: chunk_07ef7cb4e1e6_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_sh_mask.h`
Line range: 20008-22091

## Scope

This chunk is the final slice of the DCN 2.0.1 generated register shift/mask header. It starts inside the `DC_GPIO_HPD_A` register bitfield definitions, continues through DC GPIO HPD/AUX pad-control fields, then covers the Azalia F0 audio endpoint and input-endpoint register field definitions, and ends with the header guard `#endif`.

The file is pure preprocessor data: every visible symbol is a `#define` for a register field shift or mask, except for address-block comments and the closing include guard. There are no C functions, structs, enums, initializers, or executable statements in this range.

## APIs And Data Defined

- The chunk contributes macros named in the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` style. The suffix values are bit positions and bit masks for 32-bit AMD display/audio hardware registers.
- The opening lines complete `DC_GPIO_HPD_A` for HPD pins 5 and 6 plus HPD1-HPD6 masks. The corresponding comment and HPD1-HPD4 shift definitions are outside the chunk.
- DC GPIO/PHY pad-control groups include `DC_GPIO_HPD_EN`, `DC_GPIO_HPD_Y`, `DC_GPIO_PAD_STRENGTH_1`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_1` through `_5`, and `AUXI2C_PAD_ALL_PWR_OK`. These expose HPD enable/state, pad strength, AUX/DDC wake/enable/powerdown selection, comparator/resistor/bias tuning, DP/DN swap, I2C mode, VOD tuning, and pad power-ok fields.
- `addressBlock: azf0endpoint0_endpointind` and `addressBlock: azf0endpoint1_endpointind` define output/audio endpoint 0 and 1 Azalia F0 codec converter and pin fields. The visible register families cover audio widget capabilities, converter format, stream/channel IDs, digital converter control, stream formats, supported size/rates, stripe/ramp/GTC controls, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable maps, lipsync/HBR response, sink info, hot-plug control, configuration defaults, channel-status override words, association/digital status, LPIB snapshots, coding/format change, wireless display identification, keepalive, audio enable status, and audio interrupt status.
- `addressBlock: azf0inputendpoint0_inputendpointind` appears twice. The first occurrence defines input converter and pin basics, then unexpectedly includes `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_CHANNEL_SPEAKER` and audio descriptor 0-13 macros before returning to an `AZF0INPUTENDPOINT0...MULTICHANNEL_ENABLE` block. The second occurrence repeats the input endpoint 0 converter/pin prefix and continues through multichannel enable2, HBR, channel allocation, hot-plug, unsolicited response force, configuration default, LPIB, input status, and infoframe fields.
- `addressBlock: azf0inputendpoint1_inputendpointind` mirrors the later input endpoint 0 coverage for input endpoint 1, ending at `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME`.
- The chunk closes `_dcn_2_0_1_SH_MASK_HEADER` at line 22091; the guard opening is outside this range.

## Control Flow

There is no local control flow. Runtime code consumes these macros through register-access helpers and register tables in DCN 2.0.1 display code.

The header is included by at least `irq_service_dcn201.c`, `dcn201_clk_mgr.c`, and `dcn201_resource.c`. Those translation units combine this mask header with address headers and local register-list macros so generated field names can be passed to read/modify/write helpers. The effective control flow is therefore outside this chunk: callers choose hardware operations, while this file supplies compile-time constants used to isolate or place bitfield values.

## State And Data Effects

- This chunk has no storage and mutates no software state by itself.
- Its constants affect hardware state indirectly when consumers use masks and shifts to write display, AUX/DDC/HPD, or Azalia audio registers.
- Incorrect HPD/AUX values can change connector hot-plug behavior, pad electrical characteristics, DDC/AUX communication, and wake/powerdown behavior.
- Incorrect Azalia values can affect HDMI/DP audio stream format, channel mapping, audio descriptor reporting, hot-plug/unsolicited response behavior, GTC/lipsync timing, LPIB snapshots, input activity reporting, and audio interrupt status handling.

## Dependencies

- The whole header depends on the include guard that begins before this chunk and ends here.
- These shift/mask macros are meaningful only with the matching DCN 2.0.1 register address definitions in neighboring generated ASIC register headers. The chunk does not define register addresses.
- Consumers depend on AMD display register helper macros that conventionally pair `REG_FIELD__SHIFT` and `REG_FIELD_MASK` definitions with `REG_SET`, `REG_GET`, `REG_UPDATE`, or generated register tables. Those helpers are outside this slice.
- Many symbols duplicate names and layouts from nearby ASIC generations. A representative search shows the same macro families in other `dce`, `dcn`, and `dpcs` sh/mask headers, so generation consistency across ASIC versions is an implicit dependency.
- The Azalia field naming follows HD Audio/HDMI/DP audio concepts such as converter format, stream ID, pin sense, unsolicited responses, channel allocation, ELD/sink info, HBR, and LPIB, but protocol constants and semantic decoding are not present here.

## Risks And Invariants

- Chunk boundary risk: line 20008 begins mid-register. Any per-chunk parser must join this with the prior `DC_GPIO_HPD_A` definitions to understand the full field set.
- Header-boundary risk: line 22091 is the final include-guard close. Removing or duplicating this line would break inclusion behavior for the entire generated header.
- Bitfield integrity is the main invariant. Each mask must match its shift and field width; stale masks can silently corrupt neighboring hardware fields during read/modify/write operations.
- Several fields intentionally skip or reserve bit positions, for example `HPD12_SPARE0` has a shift without a matching mask in `DC_GPIO_HPD_EN`, and `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` is a comment with no visible defines. Consumers or generators must not assume every commented field group has a complete shift/mask pair.
- The duplicated `azf0inputendpoint0_inputendpointind` address-block comment and embedded `AZF0ENDPOINT2...` output-style pin descriptor names inside the input-endpoint area are notable generated-structure anomalies. They may be intentional hardware naming, generator carryover, or a source-data quirk; changing them by hand risks breaking code that expects these exact macro names.
- Macro names are globally visible after inclusion. Because many ASIC headers define identical unprefixed register-field names, the build must include only the intended ASIC mask header in a translation unit or isolate definitions by generated register-list conventions.
- The `L` suffix and 32-bit hexadecimal masks must be preserved. Formatting or type-normalization tools should not reinterpret `0x80000000L` or `0xFFFFFFFFL` in ways that alter preprocessor arithmetic on supported compilers.

## Unresolved Cross-Chunk References

- The beginning of `DC_GPIO_HPD_A` and the preceding DC GPIO/HPD mask context are before this chunk.
- The include guard opening and file-level license are before this chunk; only the closing `#endif` is visible here.
- Matching register address macros for all fields are outside this file or outside this chunk, so this slice alone cannot map fields to MMIO offsets.
- The generated source or schema that produced the duplicate input endpoint 0 block and endpoint2-prefixed descriptor run is not visible.
- Actual use sites for the Azalia endpoint/input endpoint fields are outside this chunk; this report can identify the fields but not the full runtime programming sequence.
- Tests or hardware validation paths that verify these masks against DCN 2.0.1 silicon/register specs are outside the requested range.

