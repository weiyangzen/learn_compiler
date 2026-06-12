# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b3deacb55e6b_0001: lines 1-2954
- chunk_b5e700ff244c_0002: lines 2955-5585
- chunk_8a27607cc62e_0003: lines 5586-8103
- chunk_9389d938ebc8_0004: lines 8104-10761
- chunk_0e824b5ddbf6_0005: lines 10762-13318
- chunk_0bc4b4fc0a2b_0006: lines 13319-15846
- chunk_98402cd01cdf_0007: lines 15847-17880

## Synthesized Findings

### chunk_b3deacb55e6b_0001 lines 1-2954

# Chunk Research: chunk_b3deacb55e6b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 1-2954

## Scope

This chunk is the opening segment of the generated DCN 4.2.0 register offset header. It establishes the include guard `_dcn_4_2_0_OFFSET_HEADER`, then exports preprocessor constants for AMD display hardware register offsets and indirect-index register IDs. Within this range there are 2,285 `#define` entries: 1,888 `ix...` indirect-index constants, 396 `reg...` MMIO register offset constants, and 198 `_BASE_IDX` constants paired with `reg...` offsets.

## APIs and Exports

The public API is entirely macro-based. There are no C functions, structs, enums, or runtime symbols. Consumers include this file and refer to symbolic register names through helper macros such as `SR(reg)`, `REG_OFFSET_EXP(reg)`, and field helpers from the matching `dcn_4_2_0_sh_mask.h` header.

The chunk begins with HDA/Azalia controller MMIO offsets under `dce_dc_hda_azcontroller_azdec`, including CORB/RIRB command ring pointers, immediate command/response interfaces, DMA position base address registers, and a wall-clock alias. These `regAZCONTROLLER0_*` definitions include `_BASE_IDX` values; most early Azalia controller registers use base index `0`, while `regAZCONTROLLER0_WALL_CLOCK_COUNTER_ALIAS` uses base index `1`.

Most of lines 53-2444 are `ix...` constants for indirect address spaces. Visible groups include performance monitor debug registers, MCIF writeback debug, DCHUBBUB key status debug, ODM0-ODM3 debug, RBBMIF/IHC/DMU/DCPG debug buses, DP/DIG debug blocks for instances 0-4, DIO/APG/DCOH debug, DP AUX debug for instances 0-4, HPD0-HPD4 debug, HPO, HDMI FRL/link/stream encoder debug, DP stream/symbol encoder debug, DP link encoder and DPHY symbol debug buses, Azalia sink/CRC/stream/endpoint/input-endpoint indirect registers, DSCC/DSC debug, and DPIA port/main-link/AUX debug blocks.

Lines 2445-2466 add small `reg...` address blocks for Azalia endpoint, input endpoint, and root immediate-command interface data/index registers.

Lines 2469-2627 define output stream descriptor MMIO offsets for `AZSTREAM0` through `AZSTREAM7`. Each instance has control/status, link-position, cyclic-buffer length, last-valid index, FIFO size, format, BDL pointer lower/upper address, and link-position alias definitions. The base-address comments step by `0x20`, while the emitted offsets step by register slots (`0x000e` through `0x004d`) and aliases use the `0x0761` to `0x0799` range with base index `1`.

Lines 2645-2844 define DCCG display clock generation offsets. These cover PHY PLL pixel-clock resync controls, DP/DSC/DPP DTO parameters, clock-gating controls, time-base dividers, pixel-rate controls for OTG0-OTG3, DP DTO phase/modulo values, DCCG status/control registers, SYMCLK enable/PSP controls, audio DTO source/phase/module registers, VSYNC latch/counter registers, and HDMI/DPIA clock controls. This block mixes base index `1` and base index `2`: most DCCG display-decoder offsets use `1`, while HDMI character/stream clock and DPIA clock controls in the same address block use `2`.

Lines 2847-2850 define `regDENTIST_DISPCLK_CNTL` in the DCCG DFS address block with base index `1`.

Lines 2853-2954 begin Azalia F2 codec indirect-node constants. The visible root, endpoint, and input-endpoint codec constants encode HDA verb-like indices for vendor/device ID, revision, power/reset, converter format/channel/digital controls, pin sense/configuration defaults, speaker/channel allocation, ACP/audio descriptor data, multichannel enable/mode, LPIB snapshot/status, coding type, format changed, wireless display identification, and remote keepalive. The chunk ends at `ixAZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL6_ENABLE`, so the `azinputendpoint_f2codecind` block may continue in the next chunk.

## Control Flow

There is no executable control flow beyond C preprocessor inclusion. The include guard prevents duplicate macro definitions in a translation unit. Address-block comments provide grouping but do not affect compilation.

Runtime register access is implemented by downstream display code. For example, DCN 4.2 clock-manager and DMUB code include this header and compute physical offsets as `BASE(reg..._BASE_IDX) + reg...`; IRQ, GPIO, resource, and clock-manager modules also include it together with the matching mask/shift header. This means the observable control-flow dependency is inverted: this header is passive metadata, while consumer macros decide when and how offsets are read or written.

## State and Data Model

The chunk models hardware state as immutable numeric constants:

- `reg...` values are register offsets within a base segment selected by the paired `reg..._BASE_IDX`.
- `_BASE_IDX` values select a DCN base segment table entry used by register access helpers.
- `ix...` values are indirect-register IDs or codec/index-space addresses; they generally do not have `_BASE_IDX` companions in this chunk.
- Repeated instance blocks encode hardware replication in names rather than arrays, for example `DP0` through `DP4`, `DIG0` through `DIG4`, `AZF0STREAM0` through `AZF0STREAM15`, `AZF0ENDPOINT0` through `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`, `DPIA_PORT0` through `DPIA_PORT5`, and `DPIA_PORT_AUX0` through `DPIA_PORT_AUX5`.

Some macros intentionally share the same numeric offset because different fields or aliases reside in the same register slot. Examples visible in this chunk include CORB read/write pointer at `0x0000`, CORB control/status/size at `0x0001`, Azalia immediate command data/index at `0x0006`, stream descriptor FIFO size and format at the same offset per stream, and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` plus `_DATA` both at `0x3776`.

## Dependencies

Primary dependencies are outside this header:

- The generated mask/shift companion `dcn_4_2_0_sh_mask.h` supplies field masks and shifts for the same symbolic register names.
- DCN 4.2 display code defines `BASE(...)` mappings or base segment constants before using `reg..._BASE_IDX`; examples in this tree include `dmub_dcn42.c`, `dcn42_clk_mgr.c`, `irq_service_dcn42.c`, GPIO, and resource code.
- Higher-level register-list macros in DCN 4.2 resource, DCCG, clock, audio, DMUB, GPIO, and IRQ modules select subsets of these offsets for typed register tables.
- Hardware-generation scripts or upstream register databases are an implied dependency; this file is not hand-authored logic and must stay synchronized with ASIC metadata.

## Risks

Incorrect numeric offsets or `_BASE_IDX` values can silently redirect MMIO access to the wrong base segment or wrong register. This is especially risky for DCCG clock, reset, DTO, and audio DTO registers because downstream code writes them during display bring-up and audio timing configuration.

The repeated instance blocks are mechanically similar but not always full-count symmetric. This chunk exposes DP/DIG instances 0-4, HPD0-HPD4, DP stream encoder instances 0-3, DPHY/link encoder instances 0-3, Azalia streams 0-15, Azalia endpoints 0-7, input endpoints 0-7, and DPIA ports 0-5. Consumers must not infer a universal instance count from one family.

Shared offsets under different names are expected for packed registers and aliases. Automated duplicate-value checks could produce false positives unless they understand hardware aliasing.

The chunk boundary cuts through an address block: `azinputendpoint_f2codecind` starts at line 2935 and continues past line 2954. Any whole-block analysis or merged report must reconcile the remainder from the next chunk.

Because this is a generated header, manual edits are fragile. Local fixes should generally be made in the register-generation source or validated against the ASIC register specification before being accepted.

## Unresolved Cross-Chunk References

The include guard opened in this chunk is not closed within lines 1-2954; the closing `#endif` is expected in a later chunk.

The `azinputendpoint_f2codecind` block is incomplete at this chunk boundary and likely continues with more input-pin or input-endpoint codec indices.

Many `reg...` names referenced by DCN 4.2 register-list macros are outside this range. A complete per-file report must merge later chunks to cover the remaining DCN display, DMCUB, interrupt, GPIO, timing, HUBP/DPP, stream encoder, DSC, and related register blocks.

Field-level meanings are intentionally not present here. They must be resolved from `dcn_4_2_0_sh_mask.h` and from the consumer code that pairs offsets with masks and shifts.


### chunk_b5e700ff244c_0002 lines 2955-5585

# Chunk Research: chunk_b5e700ff244c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 2955-5585

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 register-offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range begins inside an Azalia codec input-pin indexed-register block, then covers DC perfmon, DMU/DMCUB, interrupt, MMHUBBUB, HDA/Azalia stream/endpoint/controller, DCHUBBUB, VM request, and HUBP/HUBPREQ instance register offset blocks. It ends inside the `HUBPREQ2` block after `regHUBPREQ2_FLIP_PARAMETERS_6`, with that macro's `_BASE_IDX` partner on line 5586 outside this requested range.

## APIs And Data Defined

- The exported API surface is preprocessor symbols consumed by token-pasting register-table macros.
- Lines 2955-5585 contain 2,371 `#define` directives: 2,357 `reg*` symbols and 14 `ix*` symbols.
- The `reg<REGISTER>` constants define generated register offsets, for example `regDC_PERFMON0_PERFCOUNTER_CNTL 0x0000`, `regDMCUB_CNTL 0x01f6`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x03ff`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS 0x060a`.
- The `reg<REGISTER>_BASE_IDX` constants select the base segment used by address-construction macros. In this whole chunk, every visible `_BASE_IDX` value is `2`.
- The opening `ixAZALIA_F2_CODEC_INPUT_PIN_*` constants are indexed Azalia codec node/register offsets without `_BASE_IDX` companions. They continue a family started before line 2955.

Major visible register families include:

- Azalia codec input-pin controls: HBR, multichannel enables, LPIB snapshot/status, infoframe, channel status, and input-pin parameter registers.
- DC performance monitors: `DC_PERFMON0`, `DC_PERFMON1`, `DC_PERFMON2`, `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7` blocks with repeated counter control, state, current-value, high, and low registers.
- DMU power and microcontroller control: power-gating domain config/status registers, DCPG interrupt controls, IP request controls, ZSC controls/status, clock-gating test controls, DMCUB/SMU interrupt controls, and DMCUB firmware/runtime registers.
- DMCUB register interface: region controls and addresses, inbox/outbox controls, scratch registers, GPINT data, timer, control/status, undefined-address fault address, LS wake interrupt, and memory power controls.
- Display interrupt handling: GPU timer read/start-position registers, `DISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- HDA/Azalia stream and endpoint blocks: output streams 0-15, output endpoints 0-7, input endpoints 0-7, controller registers, codec root command/response registers, FIFO size, wall clock, CRC controls, power controls, and audio clock gates.
- MMHUBBUB and writeback: MCIF writeback buffer-manager control/status, buffer addresses and sizes, watermarks, warmup controls, client arbiter controls, memory power controls, writeback clock/reset controls, and outstanding counters.
- DCHUBBUB/VM request: SDPIF aperture/location registers, return-path DCC/CRC/statistics/compbuf registers, arbitration and watermark registers, VM context 0-15 page-table base/start/end registers, VM fault/default-address registers, debug and perfmon controls.
- HUBP/HUBPREQ/HUBPRET/CURSOR instances: full HUBP0 and HUBP1 hubp, hubpreq, hubpret, cursor, and perfmon groups; HUBP2 hubp group; and most of HUBPREQ2 through `FLIP_PARAMETERS_6`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is through compile-time macro expansion in DCN 4.2.0 display code.

The typical consuming flow is:

1. A DCN 4.2.0 implementation includes `dcn_4_2_0_offset.h` and `dcn_4_2_0_sh_mask.h`.
2. Local register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Address macros compute `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses populate hardware register tables or are used in MMIO read/write/update helpers.

Visible consumers include DCN 4.2 resource setup, IRQ service, GPIO factory/translation, clock manager, and DMUB support. For example, `dcn42_resource.c`, `irq_service_dcn42.c`, `hw_factory_dcn42.c`, `hw_translate_dcn42.c`, `dcn42_clk_mgr.c`, and `dmub_dcn42.c` include this offset header and use `BASE(...) + reg...` patterns.

## State And Data Effects

- The chunk has no mutable C state and performs no direct reads or writes.
- Its constants become compile-time data for MMIO address calculation.
- Hardware state reached through consumers includes display microcontroller state, power-gating domains, interrupt routing, writeback buffers, HDA audio streams, DCHUBBUB memory arbitration and VM tables, HUBP plane fetch state, surface address state, cursor state, and performance counters.
- Offset/base-index pair integrity is part of the state contract. A correct offset with the wrong base index would target a different address segment; in this chunk all visible base-index partners select segment `2`.
- Repeated instance layouts are semantically important. HUBP/HUBPREQ/HUBPRET/CURSOR instance 0 starts around offsets `0x0588`/`0x0608`, instance 1 around `0x06a0`/`0x06e0`, and instance 2 around `0x0770`/`0x07bf`.

## Dependencies

- Matching field masks and shifts live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`; this chunk only defines register locations, not bit meanings.
- Register address construction depends on base-address macros and tables such as `BASE(...)`, `BASE_INNER(...)`, and generated `DCE_BASE`-style segment data supplied by the AMD display code.
- Token-pasting consumers require exact macro names and suffixes. Many macros are referenced indirectly by register-list macros rather than by direct textual name, so local search may under-report usage.
- The opening `ixAZALIA_F2_CODEC_INPUT_PIN_*` constants depend on indexed-register access paths rather than the `reg*`/`_BASE_IDX` address construction pattern.
- Neighbor DCN offset headers define similar ASIC maps, but this file is the DCN 4.2.0 contract and cannot be mechanically replaced by another version without checking offset differences.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Any numeric offset, instance number, or `_BASE_IDX` change can silently route MMIO to the wrong hardware register.
- Offset macros and `_BASE_IDX` macros must remain paired for `reg*` definitions. The visible count is intentionally unbalanced here because the chunk starts after an indexed Azalia family has begun and ends before `regHUBPREQ2_FLIP_PARAMETERS_6_BASE_IDX`.
- All visible `_BASE_IDX` values are `2`; introducing a different value inside this slice would be suspicious unless backed by the generator/source database.
- Gaps in offset sequences are not automatically errors. Examples include VM/TLB and HUBPREQ gaps where reserved or absent registers are likely omitted.
- Some repeated register shapes are intentional and used by instance table construction. A copy/paste or generation error in one instance can compile cleanly while targeting the wrong HUBP plane, cursor, or request path.
- Shared or alias-style names exist in the wider file and HDA/Azalia families; duplicate offset values should be checked against block semantics before being treated as defects.
- This chunk is not independently compilable. It lacks the header prologue/include guard opening and the closing `#endif`, and it contains partial macro families at both boundaries.

## Unresolved Cross-Chunk References

- Lines before 2955 contain the start of the file, include guard, early `reg*` address blocks, and the earlier Azalia codec input-pin macros that this chunk continues.
- Line 5586 contains `regHUBPREQ2_FLIP_PARAMETERS_6_BASE_IDX`; later lines continue `HUBPREQ2`, then `HUBPRET2`, cursor/perfmon blocks, later HUBP instances, and the file closing guard.
- Field-level behavior for every register remains outside this chunk in `dcn_4_2_0_sh_mask.h`.
- Absolute MMIO addresses cannot be resolved from this chunk alone because base segment tables and `BASE(...)` definitions are external.
- The generated source database for DCN 4.2.0 is not present in the chunk, so reserved offsets, omitted registers, and ASIC-version-specific differences must be validated against the generator or authoritative hardware register specification.


### chunk_8a27607cc62e_0003 lines 5586-8103

# Chunk Research: chunk_8a27607cc62e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`  
Line range: 5586-8103

## Scope And Purpose

This chunk is part of the generated DCN 4.2.0 register offset header. It exports C preprocessor constants mapping display hardware register symbolic names to MMIO offsets, plus paired `*_BASE_IDX` constants that select an entry from `ctx->dcn_reg_offsets[]` in consumers. There are no functions, structs, runtime branches, or executable statements in this slice.

The visible register groups cover the tail of DCBUBP/HUBP instance 2, the full DCBUBP/HUBP instance 3 block, and DPP pipe instances 0 through most of 3. Most constants have `*_BASE_IDX 2`, so consumers compute final addresses as `ctx->dcn_reg_offsets[2] + reg...`.

## APIs And Exported Macros

The public API is the macro namespace. Each hardware register is represented by two macros:

- `reg<block>_<register>`: register offset value, such as `regHUBP3_DCSURF_SURFACE_CONFIG 0x0879`, `regDPP_TOP0_DPP_CONTROL 0x0cc5`, or `regCM3_CM_GAMCOR_RAMA_OFFSET_R 0x11cf`.
- `reg<block>_<register>_BASE_IDX`: base-index selector used by address-building macros, consistently `2` in this chunk.

Major visible macro families:

- `regHUBPREQ2_*`, `regHUBPRET2_*`, `regCURSOR0_2_*`, `regDC_PERFMON8_*`: tail of HUBP/DCBUBP instance 2, including p-state/status, read-line control, cursor surface/DMDATA/3DLUT, and perf counter registers.
- `regHUBP3_*`, `regHUBPREQ3_*`, `regHUBPRET3_*`, `regCURSOR0_3_*`, `regDC_PERFMON9_*`: HUBP/DCBUBP instance 3 register offsets for surface layout, viewport, request sizing, memory/MALL/VM, flip/prefetch/timing state, cursor, 3DLUT, and perfmon.
- `regDPP_TOP[0-3]_*`: DPP top-level control, soft reset, CRC result/control, and host read control for DPP instances 0-3.
- `regCNVC_CFG[0-3]_*`: input conversion and pre-processing registers for pixel format, format control, floating-point bias/scale, color/luma keying, alpha LUTs, pre-dealpha, pre-CSC, pre-degamma, and pre-realpha.
- `regCM_CUR[0-3]_*`: cursor color-management registers for cursor mode, colors, FP scale/bias, and cursor matrix coefficients.
- `regDSCL[0-3]_*`: scaler, line-buffer, overscan, RECOUT/MPC sizing, memory power, EASF/ringing/blur-filter, iSharp, and scaler coefficient/control registers.
- `regCM[0-3]_*`: post color-management, gamma-correction, histogram, memory power, debug, de-alpha, coefficient-format, and LUT/region registers. The chunk includes complete `CM0`, `CM1`, and `CM2` sections but stops partway through `CM3`.

The address-block comments preserve generated grouping metadata, for example `dce_dc_dpp0_dispdec_dscl_dispdec` with base address `0x0`, `dce_dc_dpp1_dispdec_dscl_dispdec` with base address `0x5ac`, `dce_dc_dpp2_dispdec_dscl_dispdec` with base address `0xb58`, and `dce_dc_dpp3_dispdec_dscl_dispdec` with base address `0x1104`.

## Control Flow

There is no local control flow. The important downstream flow is macro expansion in DCN 4.2 initialization:

1. `dcn42_resource.c` includes this offset header and defines `BASE(seg)`, `SRI_ARR`, `SR`, and related macros that add `reg...` to `ctx->dcn_reg_offsets[reg..._BASE_IDX]`.
2. `dcn42_resource.h` uses names from this chunk in `DPP_REG_LIST_DCN42_COMMON_RI(id)` and `HUBP_REG_LIST_DCN42_RI(id)`.
3. `dcn42_resource.c` expands those lists into `dpp_regs[4]` and `hubp_regs[4]`, making these offsets part of the runtime register tables used by DPP and HUBP objects.
4. `dcn42_dpp.h` supplies matching shift/mask lists for many DPP-side names in this chunk, including `CM0`, `CNVC_CFG0`, `CM_CUR0`, `DSCL0`, and `DPP_TOP0` fields. The resource macros instantiate instance-specific offsets via the `id` suffix.
5. `dcn42_hubp.h` extends HUBP masks for DCN 4.2 3DLUT registers, including `CURSOR0_0_HUBP_3DLUT_*`; the same pattern applies to instance 2 and 3 offset definitions visible here through `SRI_ARR(..., CURSOR0_, id)`.

## State Model

This chunk does not hold mutable software state. It defines static hardware address metadata used to access mutable display-engine state elsewhere.

Hardware state represented by the offsets includes:

- HUBP surface, viewport, VM, MALL, prefetch, flip, timing, cursor, DMDATA, and 3DLUT state for instances 2 and 3.
- DPP top-level enable/reset/CRC state for pipes 0-3.
- CNVC format conversion, alpha, color keying, pre-CSC, and degamma state for DPP pipes 0-3.
- CM cursor and post color-management state, including gamma LUT programming and histogram state.
- DSCL scaler and line-buffer state, including tap programming, RECOUT/MPC dimensions, overscan, EASF/iSharp tuning, and memory power state.
- Perfmon counter state for HUBP instance 2 and 3 perfmon blocks.

Because all visible `*_BASE_IDX` values are `2`, correctness depends on the DCN 4.2 context initializing base segment index 2 to the correct MMIO aperture for these DCN display blocks.

## Dependencies

Direct include consumers visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`

The most relevant local macro dependencies are:

- `dcn42_resource.c`: `SR`, `SRI`, `SRI_ARR`, and array initialization macros that require exact `reg...` and `reg..._BASE_IDX` token names.
- `dcn42_resource.h`: `DPP_REG_LIST_DCN42_COMMON_RI(id)` and `HUBP_REG_LIST_DCN42_RI(id)` reference DPP/HUBP names defined in this chunk.
- `dcn42_dpp.h`: `DPP_REG_LIST_SH_MASK_DCN42_COMMON(mask_sh)` references corresponding field definitions from `dcn_4_2_0_sh_mask.h`.
- `dcn42_hubp.h`, `dcn35_hubp.h`, and inherited HUBP headers: field masks and HUBP programming functions rely on these offsets lining up with matching shift/mask entries.

The sibling `dcn_4_2_0_sh_mask.h` must define fields matching these register names. If an offset is added, removed, or renamed here without updating shift/mask and register-list macros, compilation will fail or register programming may target the wrong MMIO address.

## Risks And Fragility

- Generated-name fragility: callers synthesize macro names with token pasting, such as `reg##block##id##_##reg_name`. A small spelling drift in `HUBPREQ3`, `CNVC_CFG3`, `CM_CUR3`, or `CURSOR0_3` breaks builds or silently prevents a register from being listed.
- Base-index risk: all visible offsets use base index `2`. If base-index metadata is wrong, every affected DPP/HUBP address is shifted into the wrong segment even when the offset constants themselves are correct.
- Partial instance coverage in this chunk: `HUBPREQ2` and `CM3` are cut by chunk boundaries. Any whole-file analysis must combine adjacent chunks before deciding whether those families are complete.
- Cross-file synchronization: offset values must match `dcn_4_2_0_sh_mask.h` and the DCN 4.2 resource lists. The report only verifies visible references, not hardware specification correctness.
- Repeated register patterns across instances can hide copy/paste or generator bugs. DPP0, DPP1, DPP2, and DPP3 use similar register families with different offset ranges; an incorrect single value could affect one display pipe only.
- Register address gaps are visible in several blocks, such as HUBPREQ flip-control gaps and CM/DSCL reserved regions. These may be intentional hardware holes; consumers must not infer dense address arrays from this header.

## Unresolved Cross-Chunk References

- Lines 5586-5594 start in the middle of `regHUBPREQ2_*`. Earlier `HUBPREQ2` surface, VM, prefetch, and timing macros are outside this chunk.
- The chunk ends at line 8103 with `regCM3_CM_GAMCOR_RAMA_OFFSET_R`; the paired `_BASE_IDX` and remaining `CM3` RAMA/RAMB region, histogram, memory, debug, and later CM registers continue in the next chunk.
- Header guard closure, any later address blocks, and the full file-level export set are outside this range.
- Field-level semantics for all registers are unresolved here and depend on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`.
- Runtime behavior of the register writes is outside this header and must be read in DPP/HUBP implementations such as `dcn10_dpp*.c`, `dcn401_dpp*.c`, `dcn42_dpp.c`, `dcn10_hubp.c`, `dcn35_hubp.c`, and `dcn42_hubp.c`.


### chunk_9389d938ebc8_0004 lines 8104-10761

# Chunk Research: chunk_9389d938ebc8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 8104-10761

## Scope

This chunk is a middle section of the generated AMD DCN 4.2.0 register offset header. It contains only C preprocessor constants: 1,185 register-address macros and 1,185 matching `*_BASE_IDX` macros. There are no functions, structs, enums, inline helpers, storage definitions, or executable statements.

The range starts inside the `dce_dc_dpp3_dispdec_cm_dispdec` address block at the tail of CM3 gamma-correction register definitions and ends immediately after the first `regDIG1_DIG_FE_CNTL` macro in the `dce_dc_dio_dig1_dispdec` block. Every visible macro in this chunk uses base index `2`, indicating the same generated register aperture/index class for these display blocks.

## APIs And Register Families

- CM3 color-management tail: gamma-correction RAM A/B region registers, per-channel start/end/offset controls, HDR multiplier, memory power controls/status, dealpha/coef-format controls, test debug index/data, and histogram configuration, index/data, status, lock, and interrupt control.
- DC performance monitors: `DC_PERFMON13` for DPP3, `DC_PERFMON14` for OPP, `DC_PERFMON15` for OPTC, and `DC_PERFMON16` for DIO. Each family exposes counter control, counter state, perfmon control, current-value/interrupt-misc, high, and low value registers.
- DCOH AUX/HPD and muxing: DP AUX0-AUX4 software/arb/interrupt/status/data/PHY wake registers; HPD0-HPD4 interrupt/status/control/fast-training/toggle-filter registers; DPIA mux0-mux5 control; PHY mux0-mux4 control and port type; and top-level DCOH clock/status/spare registers.
- OPP output-pixel-processing blocks for pipes 0-3: FMT clamp, dynamic expansion, bit-depth, control, dither, debug, memory power, test debug, forced-data, and 4:2:2 control registers; DPG control/VRES/offset/dim/status registers; OPPBUF control registers; OPP pipe control; OPP pipe CRC control/result registers; shared OPP top clock/spare registers; and DSCRM0-DSCRM3 DSC forward config.
- OPTC/ODM/OTG timing blocks: ODM0-ODM3 input global/source control, memory power, and spare registers; OTG0-OTG3 timing generator totals, blanking, sync, control, stereo, vertical interrupt, CRC, test/debug, vertical count, static screen, triple-buffer, global swap lock, lock/status, underflow/watchdog, and spare registers; OPTC misc GSL source select and data-format control; and ODM memory power controls.
- DIO and stream mapping: DIO I2C setup/speed/transaction/data/interrupt/arbitration/debug/memory power registers, scratch registers, clock control, DFT controls, FEC control, stream encoder clock enable, debug select, transmitter control, and DIO status; DIG stream-to-link mapper controls for DIG0-DIG4.
- DIG0/VPG0/APG0/DME0 and DP0: VPG0 generic packet/GSP/ISRC/status/memory power registers; APG0 control/debug/audio CRC/ramp/status/DTO/memory/spare registers; DME0 control and memory control; DIG0 front-end, HDMI metadata/audio/infoframe/generic-packet/CRC/test/debug/memory/version registers; and DP0 link/DPHY/training/payload/audio/secondary-data/MST/MSE/MSA/MSO/ALPM/symbol-count/panel-replay registers.
- DIG1 beginning: VPG1, APG1, and DME1 mirror the DIG0-adjacent VPG/APG/DME register families. The chunk ends at `regDIG1_DIG_FE_CNTL`, so the rest of DIG1 front-end/HDMI registers are outside this range.

## Control Flow

There is no runtime control flow. The header contributes compile-time integer constants used by downstream AMDGPU display code when calculating MMIO register addresses. Runtime sequencing, polling, locking, read-modify-write behavior, and interrupt handling are all supplied by consumers outside this file.

The only visible structure is generated ordering: each address block comment names a hardware block and base address, followed by `reg...` offset macros and matching `reg..._BASE_IDX` macros. Repeated instance families generally appear in monotonically increasing instance order, such as AUX0-AUX4, HPD0-HPD4, FMT/DPG/OPPBUF/OPP_PIPE/CRC for OPP pipes 0-3, ODM0-ODM3, OTG0-OTG3, and DIG0 then DIG1.

## State And Data Effects

The macros directly mutate no software state, allocate no memory, and perform no I/O. They describe hardware state reachable through AMD display MMIO:

- CM3 state covers gamma LUT segmentation, HDR/color-processing coefficients, memory power, debug, and histogram capture/reporting.
- AUX and HPD state covers DisplayPort sideband transactions, AUX arbitration and low-speed data paths, PHY wake, hotplug detection, interrupt control, and filter timing.
- Mux state controls routing between DPIA/PHY resources and display outputs.
- OPP/FMT/DPG/CRC state covers output formatting, clamping, dithering, dynamic expansion, display pattern generation, output buffering, pipe control, CRC generation, memory power, and DSC forwarding.
- OPTC/OTG/ODM state covers timing generator dimensions and syncs, vertical interrupts, CRCs, static-screen detection, stream locks, global swap lock, underflow/watchdog status, ODM input routing, and memory power.
- DIO/DIG/DP/VPG/APG/DME state covers I2C/DDC, stream encoder mapping, HDMI packetization and audio, DisplayPort link training and MST/MSE payload scheduling, secondary data packets, ALPM/panel replay support, video/audio packet generation, metadata engine controls, and debug/status paths.
- Perfmon state exposes hardware counters and sampled values for DPP, OPP, OPTC, and DIO blocks.

Incorrect constants here would silently redirect reads or writes to the wrong display register. Because the file is generated and macro-only, the compiler cannot validate hardware meaning beyond normal macro substitution.

## Dependencies

- This file depends on the include guard and generated-header context defined outside this chunk. The file header identifies it as `dcn_4_2_0_offset.h` with SPDX MIT licensing and AMD copyright.
- Consumers depend on the naming contract `reg<block>_<register>` for register offsets and `reg<block>_<register>_BASE_IDX` for selecting the base-address table used by AMDGPU register access helpers.
- Field masks and shifts are not defined in this offset header. Callers must combine these offsets with companion `dcn_4_2_0_sh_mask.h` definitions, generated register lists, and block-specific register-access macros.
- Runtime semantics depend on AMD DCN display subsystems outside this file: color-management programming, link encoder/AUX/HPD handling, output formatting, timing generator setup, DisplayPort/HDMI stream setup, audio packet generation, and perfmon collection.
- The repeated instance layout depends on cross-chunk definitions before and after this range. For example, CM3 begins before line 8104, and DIG1 continues after line 10761.

## Risks And Invariants

- The chunk starts on `regCM3_CM_GAMCOR_RAMA_OFFSET_R_BASE_IDX` without the paired `regCM3_CM_GAMCOR_RAMA_OFFSET_R` macro, which is on line 8103 just before the requested range. A merger must preserve this split pair.
- The chunk ends on `regDIG1_DIG_FE_CNTL` without its `regDIG1_DIG_FE_CNTL_BASE_IDX`, which follows on line 10762. A merger must not treat DIG1 as complete from this chunk alone.
- Every complete register in the chunk follows the paired invariant: one offset macro and one `_BASE_IDX` macro. Missing or duplicated pairs would break generated register tables and register access macros.
- All visible `_BASE_IDX` values are `2`. Changing one macro to a different base index would likely route that register through a different MMIO base table even if the offset value remains unchanged.
- Many hardware blocks are repeated by instance with similar names and small offset deltas. Instance mix-ups such as `OTG1` versus `OTG2`, `APG0` versus `APG1`, or `DP_AUX3` versus `DP_AUX4` would compile but program the wrong pipe/link.
- Some address blocks declare a local base address of `0x0` while emitted register offsets are nonzero generated offsets. Consumers should use the generated macro/base-index mechanism rather than recomputing offsets from comments.
- Interrupt-like registers appear across HPD, AUX, OTG vertical interrupt, underflow, watchdog, DP IRQ, and audio/status paths. This offset header does not encode write-one-to-clear behavior, ack/mask polarity, ordering constraints, or required polling delays.
- Debug/index/data register pairs appear in CM3, DCOH, FMT, OTG, DIO, DIG, APG, DP, and perfmon families. Callers must serialize indexed access where hardware requires it; the header exposes only addresses.
- Display timing and link-training registers are safety-sensitive for active displays. Wrong offsets can cause link loss, blanking, incorrect timing, underflow, or stale interrupt state.

## Unresolved Cross-Chunk References

- Lines before 8104 contain the start of the CM3 color-management block, including the address-block comment at line 8027 and earlier CM3 controls, CSC coefficients, biases, gamma-control, and the offset macro paired with the first line of this chunk.
- Lines after 10761 contain the rest of the DIG1 front-end/HDMI/packet/debug register family and likely further DIG/DP/VPG/APG/DME instances.
- The include guard closing and any later address blocks are outside this chunk.
- Companion mask/shift definitions, reset values, legal enumerations, and hardware programming order are not visible here and must be resolved from generated `_sh_mask.h` headers, ASIC documentation, or downstream AMDGPU display code.
- Active runtime users are outside this header. Determining which offsets are exercised for a given ASIC path requires inspecting DCN 4.2 register tables and display link, timing, color, audio, and perfmon programming code.


### chunk_0e824b5ddbf6_0005 lines 10762-13318

# Chunk Research: chunk_0e824b5ddbf6_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 10762-13318

## Scope

This chunk is a generated AMD DCN 4.2.0 register-offset header slice. It contains no executable C, no structs, no enums, and no functions. Its API surface is a flat C preprocessor namespace of register offset macros and paired `_BASE_IDX` macros used by DCN42 display code to build MMIO register-address tables.

The requested range starts one line after `regDIG1_DIG_FE_CNTL` in the prior `dce_dc_dio_dig1_dispdec` block. The first visible line is therefore the dangling pair member `regDIG1_DIG_FE_CNTL_BASE_IDX`. The range ends inside `dce_dc_hpo_dp_dphy_sym320_dispdec` after `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0`, before that register's `_BASE_IDX` partner and the remaining DPHY test-pattern registers.

Within the visible range there are 2,386 `#define reg...` lines: 1,193 register offset macros and 1,193 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`.

## APIs And Data Contracts

- Register offset macros use the form `#define reg<block/register> 0x...`.
- Register base-index macros use the form `#define reg<block/register>_BASE_IDX 2`.
- Consumer macros combine both pieces, typically as `BASE(reg..._BASE_IDX) + reg...`, where `BASE()` resolves `ctx->dcn_reg_offsets[seg]` for DCN42.
- Address-block comments provide generated hardware grouping metadata, such as `// addressBlock: dce_dc_dio_dp1_dispdec` and `// base address: 0x490`. These comments are useful for provenance and grouping, but the exported compile-time API remains the macro namespace.
- Offset values are explicit generated constants. Repeated instance families look regular, but the chunk includes gaps, omitted addresses, and per-family spacing; consumers should not derive offsets by arithmetic unless a generated table explicitly does so.

## Visible Register Groups

- Lines 10762-10870: continuation of `dce_dc_dio_dig1_dispdec` from the previous chunk.
  - Contains the base-index for `DIG_FE_CNTL` plus the rest of the DIG1 encoder front-end/backend block.
  - Includes DIG front-end clock/enable controls, output CRC controls/results, test/random/clock patterns, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI deep-color/audio clock regeneration registers, DIG audio/backend controls, TMDS controls, TMDS sync/control character registers, and `DIG_VERSION`.
- Lines 10871-11060: `dce_dc_dio_dp1_dispdec`.
  - Defines DP1 link, pixel format, MSA colorimetry/config/misc, video stream and timing, video M/N, link framing, DPHY training/test/scrambler/CRC, transfer-unit, secondary-data, audio, MST/MSE, MSO, SDP/GSP, ALPM, symbol counter, and panel replay control registers.
- Lines 11061-12153: DIO instances for DIG2 through DIG4 and DP2 through DP4.
  - `VPG2`/`VPG3`/`VPG4` expose generic packet, GSP update/immediate controls, status, memory power, and ISRC access/data registers.
  - `APG2`/`APG3` expose audio packet, AZ endpoint, channel status, infoframe, generic packet, sample, memory power, and speaker allocation registers. `APG4` in this range is much smaller, only audio packet/sample control and memory power.
  - `DME2`/`DME3`/`DME4` expose DME control and memory control pairs.
  - `DIG2`/`DIG3`/`DIG4` mirror the DIG1 HDMI/TMDS/DIG front-end/backend register pattern.
  - `DP2`/`DP3`/`DP4` mirror the DP1 link/video/DPHY/secondary-data/audio/MST/MSO/ALPM/symbol-counter/panel-replay pattern.
- Lines 12154-12795: DSC instances 0 through 3.
  - Each instance has `DSC_TOPn` clock-gating, debug, memory power, force, and scratch registers.
  - Each instance has one `DSCCIFn_DSCCIF_CONFIG0` register.
  - Each instance has a large `DSCCn` compressor-control block covering slice dimensions, picture dimensions, chunk size, RC parameters, PPS identifiers and payload words, output stream/data interface controls, clock controls, memory power, soft reset, status, debug, watchdog, and related compressor state.
- Lines 12298-12817: DSC performance monitor blocks for instances 0 through 3.
  - Each `dsc_dcperfmon` block defines perfmon control, config, counter, high counter, test/debug, and max/min threshold pairs.
- Lines 12818-13069: writeback instance 0.
  - `dce_dc_wb0_dispdec_dwb_top_dispdec` defines DWB clock/memory power, update, CRC, output, backpressure, host read, overflow, reset, and debug registers.
  - `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` defines writeback perfmon control/config/counter/test/debug/threshold registers.
  - `dce_dc_wb0_dispdec_dwbcp_dispdec` defines writeback color-pipeline controls: HDR multiplier, gamut remap coefficients, output gamma LUT controls/data, RAMA/RAMB piecewise start/end/base/slope/offset/region controls, and `DWB_SOURCE_SELECT`.
- Lines 13070-13085: `dce_dc_dchvm_hvm_dispdec`.
  - Exposes DCHVM control, clock, memory, RIOMMU control, and RIOMMU status registers.
- Lines 13086-13318: HPO DisplayPort stream/link/DPHY encoder 0.
  - `dce_dc_hpo_dp_stream_enc0_dispdec` defines stream clock, control/status, software reset, and memory power.
  - HPO APG/DME/VPG sub-blocks define audio packet/sample controls, DME control/memory control, generic packet controls/status/memory power, and ISRC access/data.
  - `dce_dc_hpo_dp_sym32_enc0_dispdec` defines the 32-symbol stream encoder: reset/enable, video FIFO, double-buffer controls, pixel format, MSA words, HBLANK control, SDP/GSP controls, audio SDP controls, metadata packet control, video MSA/VBID/stream/panel replay controls, CRC result/status, symbol counting, ALPM sleep/wake/request/ready/hardware/start/interrupt/status controls, memory power, and spare register.
  - `dce_dc_hpo_dp_link_enc0_dispdec` defines link encoder clock control and spare.
  - `dce_dc_hpo_dp_dphy_sym320_dispdec` begins the 32-symbol DPHY block with control/status, SAT update, VC rate controls, SAT VC registers/statuses, eDP config/ASSR, ALPM sleep/wake/control, test-pattern config, and the first visible PRBS seed register.

## Control Flow

There is no runtime control flow in this header. The effective flow occurs in consumers:

- DCN42 code includes `dcn_4_2_0_offset.h` with the matching `dcn_4_2_0_sh_mask.h`.
- Register-list macros in DCN42 resource code expand names from this header into concrete addresses using `BASE(reg..._BASE_IDX) + reg...`.
- DMUB DCN42 code uses `REG_OFFSET_EXP(reg_name)` with the same base-index pattern.
- Later read/modify/write helpers operate on those assembled addresses and field masks from the paired shift/mask header.

So the chunk contributes compile-time address data. Programming order, polling loops, reset sequences, and error handling are implemented outside this file.

## State Modeled

The chunk models static hardware address state rather than software state:

- DIO encoder and link state for DIG1-DIG4 and DP1-DP4.
- HDMI/TMDS packet, audio, CRC, FIFO, and test-pattern register locations.
- DisplayPort link, video timing/MSA, DPHY training, CRC, secondary-data, MST/MSO, ALPM, symbol counting, and panel replay register locations.
- VPG/APG/DME packet, audio, metadata, and memory-power register locations.
- DSC compressor, DSCIF, DSC top, and DSC performance monitor state for instances 0-3.
- DWB top, writeback perfmon, and writeback color-pipeline state.
- DCHVM and RIOMMU-related register locations.
- HPO DP stream encoder, APG/DME/VPG, Sym32 encoder, link encoder, and DPHY Sym32 register locations.

## Dependencies

- Paired generated field metadata: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`.
- Direct include consumers found in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- DCN42 resource macros depend on `ctx->dcn_reg_offsets[seg]` and the `_BASE_IDX` values in this header.
- Runtime semantics depend on DCN42 component code under DIO, HPO, DCCG, HUBP, HUBBUB, MMHUBBUB, writeback, IRQ, GPIO, and DMUB modules; this chunk only names the registers.
- The register values depend on AMD's generated ASIC register database. Manual edits risk desynchronizing offsets, base indices, and masks.

## Risks And Edge Cases

- Chunk-boundary risk at the start: `regDIG1_DIG_FE_CNTL_BASE_IDX` is visible without its `regDIG1_DIG_FE_CNTL` offset partner, which is on line 10761 outside this range.
- Chunk-boundary risk at the end: `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0` is visible without its `_BASE_IDX` partner, which starts on line 13319 outside this range.
- All visible base indices are `2`, but that should not be generalized to the whole file or other DCN versions.
- Generated repeated blocks are similar but not identical. `APG4` is visibly smaller than `APG2` and `APG3` in this slice, and HPO APG/VPG/DME blocks use separate HPO naming.
- Offset gaps are normal in generated register maps. Validators should not treat non-contiguous offsets as missing data without checking the hardware database.
- The flat macro namespace can compile with the wrong DCN generation if include paths are mixed incorrectly, producing silent MMIO misaddressing rather than a type error.
- `_BASE_IDX` values are as important as offsets. A correct `reg...` value with a wrong base segment would resolve to a wrong final address.
- Field-level behavior cannot be inferred from offsets alone; masks and shifts must be checked in the matching `dcn_4_2_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- The `dce_dc_dio_dig1_dispdec` block marker and `regDIG1_DIG_FE_CNTL` offset are immediately before this range.
- The rest of `dce_dc_hpo_dp_dphy_sym320_dispdec`, including `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0_BASE_IDX` and subsequent PRBS/custom/test-pattern registers, is after this range.
- Earlier chunks are needed for DIG0/DP0, VPG/APG/DME0-1, upstream DIO/DCIO/AUX/HPD context, and any file-level header guard/licensing context.
- Later chunks are needed for remaining HPO DPHY registers, additional HPO instances if present, and the file's closing guard.
- Runtime programming flows for DIO, DSC, DWB, DCHVM, and HPO registers are in DCN42 source files outside this header slice.


### chunk_0bc4b4fc0a2b_0006 lines 13319-15846

# Chunk Research: chunk_0bc4b4fc0a2b_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 13319-15846

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 register-offset header. It contains only C preprocessor `#define` data for register offsets and matching `*_BASE_IDX` segment selectors; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the tail of `dce_dc_hpo_dp_dphy_sym320_dispdec`, then covers HPO DP stream/link/SYM32/DPHY blocks for instances 1, 2, and 3. It then moves into MPC composition and color-management registers: MPCC0-3 top-level composition controls, MPCC OGAM0-3 output gamma blocks, MPC output CSC/mux/debug registers, RMCM0-1 resampling/color-management blocks, DC_PERFMON22, and the beginning of MPCC_MCM0. The final line ends inside MPCC_MCM0 first gamut-remap coefficients.

## APIs And Data Defined

- The API surface is 2,392 visible `#define` lines: 1,196 offset macros and 1,196 `*_BASE_IDX` macros.
- Register offset macros use names such as `regDP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA0`, `regMPCC0_MPCC_TOP_SEL`, `regMPCC_OGAM3_MPCC_OGAM_LUT_DATA`, and `regMPC_RMCM1_MPC_RMCM_3DLUT_DATA`.
- `*_BASE_IDX` macros select the base-address segment used by generated register access tables. In this chunk, HPO DP-related macros use base index `2`, while MPC/MPCC/DC_PERFMON color and composition macros use base index `3`.
- The first visible line is a boundary continuation: `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0_BASE_IDX` pairs with an offset macro immediately before this range.
- The final visible line is also a boundary continuation: `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A` appears without its `BASE_IDX`, which follows after this range.

Major visible register groups:

- HPO DP stream encoder instances 1-3: clock control, input mux, audio control, clock ramp adjuster FIFO status/control, and spare registers.
- APG6-8, DME6-8, and VPG6-8 sideband packet blocks: audio packet generator controls, DME memory/control registers, VPG generic packet access/data, GSP update controls, status, memory power, and ISRC access/data.
- DP SYM32 encoder instances 1-3: video FIFO control, MSA and pixel-format double-buffering, MSA payload registers, HBLANK, SDP/GSP controls, audio SDP controls, metadata packet control, VBID/stream/panel replay, CRC, symbol counters, ALPM controls, SEC generic packet controls, debug, and spare registers.
- DP link encoder instances 1-3: clock control and spare registers.
- DP DPHY SYM32 instances 1-3 plus the tail of instance 0: link/control, clock validation, debug pattern, symbol error counters, VC payload/rate/SAT state, eDP ASSR and ALPM controls, test pattern seeds/custom values, error status, and symbol count controls.
- MPCC0-3 top-level composition blocks: top/bottom selection, alpha and pre-multiplied alpha controls, bias/gain, output selection, opacity, DWB muxing, status, and memory power controls.
- MPCC OGAM0-3 blocks: output gamma control, LUT index/data/read-write controls, RAMA/RAMB start/end/slope/base/offset/region tables, gamut remap control and coefficient registers.
- MPC OCSC block: output mux registers, denormalization controls, gamut remap matrix A/B controls, output CSC coefficient groups for OCSC0-3, output CSC mode, debug control/index/data, and test debug access.
- MPC RMCM0-1 blocks: shaper controls and LUTs, 3DLUT access/data/output normalization and offsets, 1DLUT controls and RAMA/RAMB tables, gamut remap matrices, output CSC controls, MCM/OGAM selection, clock gating, memory power, debug, and test debug registers.
- DC_PERFMON22: performance counter control/config/low/high/status registers for the MPC area.
- MPCC_MCM0 beginning: shaper, 3DLUT, 1DLUT RAMA/RAMB, and first gamut remap setup through part of matrix A.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time inputs to AMD display register-list construction.

The typical consuming flow is:

1. DCN 4.2 code includes `dcn_4_2_0_offset.h` with the matching `dcn_4_2_0_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg...` and `reg..._BASE_IDX` constants.
3. Hardware access helpers combine the offset with the selected base segment to form MMIO addresses.
4. Driver code uses those addresses to initialize or update HPO DP encoders, packet generation, MPC composition, color-management LUTs, CSC/gamut matrices, and performance counters.

Incorrect values in this chunk affect control flow indirectly by sending later MMIO reads/writes to the wrong register or base segment.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers of these constants affect display hardware state: DP stream/link/PHY programming, audio and generic sideband packet generation, video timing metadata, CRC/symbol counter state, ALPM/eDP behavior, MPC blending/composition state, output gamma LUTs, 1D/3D LUTs, gamut remap matrices, output CSC matrices, clock/memory power controls, debug selectors, and performance counter state.
- Offset/base-index pairs are inseparable data. The same numeric offset with a different base index can resolve to a different absolute MMIO address.
- Repeated instance families are intentionally regular. HPO DP instances 1-3 have parallel stream/APG/DME/VPG/SYM32/link/DPHY register shapes at different base addresses, and MPCC/OGAM/RMCM instances repeat similar color-management register layouts with instance-specific prefixes and offsets.

## Dependencies

- Direct include consumers visible in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`; this offset header does not define bit shifts or masks.
- Absolute address calculation depends on the generated AMD display base-address infrastructure used by register macros and MMIO helpers. This chunk supplies offsets and base indexes, not the base segment table itself.
- Semantic consumers are spread across DCN 4.2 display resource setup, IRQ/GPIO/clock code, DMUB support, HPO DP encoder/link/PHY paths, MPC/MPCC composition code, and color-management/LUT programming paths.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A single changed numeric offset or base index can compile cleanly while programming the wrong hardware register.
- Macro names are part of the API. Token-pasting register-table code depends on exact prefixes, instance numbers, and suffixes.
- Offset macros and `*_BASE_IDX` macros must stay paired. This chunk has two boundary exceptions caused solely by the requested line range: one base index without its offset at the start and one offset without its base index at the end.
- Instance numbering is easy to confuse. HPO DP instance labels in this slice include stream/link/SYM32/DPHY instances 1-3, while APG/DME/VPG labels are 6-8 for those same visible stream-encoder groups.
- Base index transitions matter. DP/HPO blocks use base index `2`; MPC/MPCC/DC_PERFMON blocks use base index `3`. Cross-copying definitions between those domains would silently target the wrong segment.
- Repeated OGAM/RMCM/LUT table regions contain long, regular sequences. Mechanical validation should allow intentional gaps and repeated shapes while checking that RAMA/RAMB, color channel, region, and A/B matrix suffixes remain ordered and paired.
- Field-level behavior cannot be inferred safely from offsets alone. Names indicate likely hardware roles, but masks, shifts, access type, reset values, and sequencing requirements are outside this header.

## Unresolved Cross-Chunk References

- Lines before 13319 contain the beginning of `dce_dc_hpo_dp_dphy_sym320_dispdec`, including the missing `regDP_DPHY_SYM320_DP_DPHY_SYM32_TP_PRBS_SEED0` offset and earlier DPHY instance 0 controls.
- Lines after 15846 contain `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A_BASE_IDX`, the rest of MPCC_MCM0, later MCM instances if present, and the closing portion of the generated header.
- The matching `dcn_4_2_0_sh_mask.h` is required for bitfield-level interpretation of all registers listed here.
- Driver call sites that build and use DCN 4.2 register tables are outside this chunk, so this report cannot verify which listed registers are actively accessed on each ASIC/display path.
- The upstream generator or hardware register database is not present in this slice; gaps, reserved offsets, and exact access restrictions remain externally defined.


### chunk_98402cd01cdf_0007 lines 15847-17880

# Chunk Research: chunk_98402cd01cdf_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`  
Line range: 15847-17880

## Scope

This chunk is the final slice of the generated AMD DCN 4.2.0 register offset header. It contains C preprocessor `#define` constants mapping symbolic register names to MMIO register offsets, plus companion `<register>_BASE_IDX` constants. There are no functions, structs, enums, conditionals, or executable statements in this range.

The range starts inside the `MPCC_MCM0` block, at the tail of first/second gamut-remap and fast-load definitions. It then covers complete `MPCC_MCM1`, `MPCC_MCM2`, and `MPCC_MCM3` color-management register offset blocks, MPC configuration offsets, HPO HDMI/DP support offsets, ABM offsets for four OPP instances, DPIA microcontroller/glue offsets, and the second HDA/AZ controller/endpoint/stream offset aliases. The final line is the file-closing `#endif`.

## APIs And Exports

The exported surface is macro-only:

- `reg<NAME>` gives the register offset used by AMDGPU/DC register access code.
- `reg<NAME>_BASE_IDX` gives the generated register base-index selector; every visible `_BASE_IDX` in this chunk is `3`.
- `// addressBlock:` and `// base address:` comments group generated register ranges but do not compile into symbols.

Major exported blocks:

- Lines 15847-15897: continuation of `MPCC_MCM0`, including first gamut-remap matrix tail, second gamut-remap coefficient format/mode and A/B matrices, `MPCC_MCM_MEM_PWR_CTRL`, `MPCC_MCM_3DLUT_FAST_LOAD_SELECT`, and `MPCC_MCM_3DLUT_FAST_LOAD_STATUS`.
- Lines 15900-16238: `dce_dc_mpc_mpcc_mcm1_dispdec`, base `0x2c0`, with 169 register offsets from `regMPCC_MCM1_MPCC_MCM_SHAPER_CONTROL` at `0x0503` through `regMPCC_MCM1_MPCC_MCM_3DLUT_FAST_LOAD_STATUS` at `0x05ab`.
- Lines 16242-16580: `dce_dc_mpc_mpcc_mcm2_dispdec`, base `0x580`, same MCM register shape from `0x05b3` through `0x065b`.
- Lines 16584-16923: `dce_dc_mpc_mpcc_mcm3_dispdec`, base `0x840`, same MCM register shape from `0x0663` through `0x070b`.
- Lines 16926-17013: `dce_dc_mpc_mpc_cfg_dispdec`, including MPC clock/reset, CRC, perfmon event control, bypass background, host-read/pending status, four `*_VUPDATE_LOCK_SET*` groups, `HUBP0-3_3DLUT_FL_*`, and `MPC_DWB0_MUX`.
- Lines 17016-17169: HPO HDMI stream, timing block, APG9, VPG9, DME9, link encoder, and FRL encoder offsets.
- Lines 17172-17211: HPO top, DP stream mapper, and `DC_PERFMON23` offsets.
- Lines 17214-17531: `ABM0` through `ABM3` OPP/ABM offsets for PWM backlight, ABM control, luma statistics, histogram bins, result access, and master lock.
- Lines 17534-17601: `DPIA_MU` and `DPIA` offsets for clock/reset per port, TPI status, interrupts, timeout/status, microsecond reference, glue control, and perf counters.
- Lines 17603-17878: HDA/AZ controller, endpoint/root/input endpoint aliases, and AZ stream descriptor offsets for streams 0-7.

## Control Flow

There is no runtime control flow. The order is declarative and generated:

1. Address-block comments introduce a hardware block and nominal base address.
2. Register offset macros define offsets in increasing hardware-register order, with some gaps where registers are absent or outside the generated view.
3. Each offset macro is paired immediately with a `_BASE_IDX` macro.

Runtime behavior is external. Driver code includes this header, selects the correct `reg...` macro for a DCN 4.2.0 ASIC, and passes it to AMD display register helpers for MMIO reads/writes. Bitfield packing and interpretation must come from companion `*_sh_mask.h` headers and hardware logic.

## State Model

The macros describe hardware-visible register locations rather than software-owned state.

The MPCC MCM blocks expose the location of multi-plane compositor color-management state: shaper LUT control/data and RAM A/B region tables, 3D LUT index/data/read-write controls, 1D LUT control/data/RAM A/B region tables, first and second gamut-remap coefficient format/mode and matrix coefficient registers, memory power control, and 3D LUT fast-load status/select registers. Instances 1-3 are complete in this chunk; instance 0 is only the tail.

The MPC configuration block exposes global MPC state locations for clocks, reset, CRC capture/results, pending status, vertical-update lock sets for up to four groups, per-HUBP 3D LUT fast-load config/bias-scale, and display writeback muxing.

The HPO HDMI/DP blocks expose output pipeline state locations: stream encoder clock/input/audio controls, timing block packet/ACR/VBI/generic packet/metadata/CRC/encryption controls, APG/VPG generic packet and ISRC controls, DME memory/control, link clock/control, FRL config/status/memory control, HPO top clock/control, DP stream mapper controls, and HPO perfmon counters.

The ABM blocks expose adaptive backlight state locations for four OPP instances: PWM ambient/user/target/current/final/minimum levels, ABM enable/control and update rate, ACE/PWL controls, luma statistics, histogram shift/index/result registers, and backlight master lock.

The DPIA block exposes USB-C/DisplayPort-in-USB4 style interface state locations for the DPIA microcontroller block: port clock/reset controls for ports 0-3, per-port TPI status, interrupt status/control/ack, timeout/status, timing reference, aggregate port status, glue control, and indexed perf counters.

The HDA/AZ block exposes HD-audio controller state locations: global capability/version/control/status, payload capability, interrupt control/status, wall clock, stream synchronization, CORB/RIRB DMA/control/status/size, immediate command/response interfaces, DMA position base, endpoint/root aliases, and output stream descriptors for streams 0-7.

## Dependencies

This chunk has no local include dependencies inside the line range. Its practical dependencies are external:

- The top of `dcn_4_2_0_offset.h` provides the include guard opened before this slice and closed by line 17880.
- Companion DCN 4.2.0 shift/mask headers are required to know field positions, masks, enum widths, and side-effect fields for these offsets.
- AMDGPU/DC register access helpers consume these `reg...` and `_BASE_IDX` macros to form MMIO operations.
- Generated hardware register metadata is the source of truth for the `addressBlock` grouping and base-index values.
- Other generated offset headers for neighboring DCN revisions may contain similar names, but offsets are ASIC-generation-specific.

## Risks And Fragility

- Boundary incompleteness: line 15847 starts mid-`MPCC_MCM0`; the block comment, base address, and earlier shaper/3DLUT/1DLUT/gamut-remap offsets for instance 0 are in the previous chunk.
- The MPCC MCM instance blocks are highly repetitive. A consumer or script that substitutes instance numbers manually can silently target the wrong register range: MCM1 starts at `0x0503`, MCM2 at `0x05b3`, and MCM3 at `0x0663`.
- Many HDA/AZ symbolic names intentionally alias the same offset. For example capability/version fields share `0x4b7000`, payload capability aliases share `0x4b7001`, CORB/RIRB subregister names share offsets, endpoint/root immediate-command aliases share `0x4b7018`, and each AZ stream has `FIFO_SIZE` and `FORMAT` at the same offset.
- Base addresses in comments are not used directly by C code in this header. Consumers should rely on the generated `reg...` offset and `_BASE_IDX` pair expected by the AMD register framework rather than recomputing offsets from comments.
- This header encodes offsets only. It does not say whether registers are read-only, write-only, write-one-to-clear, indexed-data windows, latched status, or timing-sensitive.
- Several blocks include indexed data paths (`*_LUT_INDEX`/`*_LUT_DATA`, `VPG_GENERIC_PACKET_ACCESS_CTRL`/`DATA`, `DPIA_PERF_COUNT_INDEX`/`DATA_LO`). Incorrect access ordering in consumers would not be caught by this header.
- The final `#endif` means this is the terminal chunk of the file. Any missing closing structure would be a whole-file generation issue, not something recoverable in a later chunk.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `dce_dc_mpc_mpcc_mcm0_dispdec` is outside this range. This chunk only sees `MPCC_MCM0` from `regMPCC_MCM0_MPC_MCM_FIRST_GAMUT_REMAP_C23_C24_A_BASE_IDX` onward.
- Previous chunk: file prologue, include guard name, license/provenance comments, and earlier register blocks are not visible here.
- Companion files: field masks/shifts for all visible offsets must be resolved in the matching DCN 4.2.0 `*_sh_mask.h` headers.
- External driver code: exact call sites that use these offsets, and the register-helper semantics for `_BASE_IDX == 3`, are not visible in this chunk.
- Hardware documentation: reset values, access permissions, enum meanings, side effects, and timing constraints for MPCC MCM LUTs, ABM statistics, DPIA interrupts, HPO HDMI packet controls, and HDA/AZ command rings are not represented by offset macros.

