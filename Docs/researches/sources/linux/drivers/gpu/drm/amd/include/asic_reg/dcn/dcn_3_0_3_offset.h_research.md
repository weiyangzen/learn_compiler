# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0ff50e927601_0001: lines 1-2681
- chunk_24c00687ef0c_0002: lines 2682-5262
- chunk_2a2db83353f9_0003: lines 5263-7905
- chunk_2015184a0958_0004: lines 7906-8471

## Synthesized Findings

### chunk_0ff50e927601_0001 lines 1-2681

# Chunk Research: chunk_0ff50e927601_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`
Line range: 1-2681

## Scope

This chunk is the opening slice of the generated DCN 3.0.3 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_0_3_OFFSET_HEADER` include guard, and defines preprocessor constants for display-core MMIO register offsets plus their `*_BASE_IDX` base-segment selectors.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. Address blocks visible in this slice cover VGA/MMHUBBUB, DCCG clocking, DMU/DMCU/DMCUB, interrupt routing, MCIF writeback/MMHUBBUB, HDA/Azalia audio, DCHUBBUB, VM request state, HUBP0, HUBP1, and the beginning of DPP0 color-management registers. The chunk ends inside the `dce_dc_dpp0_dispdec_cm_dispdec` address block at `mmCM0_CM_GAMCOR_LUT_CONTROL`.

## APIs And Data Defined

- The public API surface is a large set of macros named `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` macros define register offsets, for example `mmDCCG_AUDIO_DTO0_PHASE 0x00ac`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x0509`, `mmHUBP0_DCSURF_PRI_VIEWPORT_START 0x05e9`, and `mmCM0_CM_GAMCOR_LUT_CONTROL 0x0d40`.
- `mm<REGISTER>_BASE_IDX` macros select the generated base-address segment used with the offset. This chunk uses base indexes `0`, `1`, and `2`; most display DCN blocks in the chunk use base index `2`, while early VGA/DCCG aliases include indexes `0` and `1`.
- The requested range contains 2,390 `#define` lines including the include guard. Excluding the guard, it contains 1,195 visible offset-style macros and 1,194 visible `BASE_IDX` macros. The mismatch is caused by line 2681 defining `mmCM0_CM_GAMCOR_LUT_CONTROL` while its `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX` pair starts at line 2682 outside the requested range.
- Some macros intentionally share the same offset. Legacy VGA indexed/data aliases include examples such as `mmCRTC8_IDX`/`mmCRTC8_DATA`, `mmATTRDW`/`mmATTRX`/`mmATTRDR`, `mmGENMO_WT`/`mmGENS0`/`mmGENENB`, and similar read/write aliases.

Major visible register families include:

- VGA and legacy display aliases: `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, CRTC/SEQ/GRPH indexed ports, DAC ports, and general VGA status/control aliases.
- DCCG clock generation and timing: PHY PLL pixel-clock resync controls, DP DTO phase/modulo registers, DISPCLK/DPPCLK/DSCCLK DTO controls, audio DTO controls, VSYNC latch/counter registers, clock-gating controls, soft reset, and SYMCLK enable/force-disable controls.
- DC performance monitors: repeated `mmDC_PERFMON0_*` through `mmDC_PERFMON6_*` counter, state, control, compare, and value registers appear across DCCG, DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP blocks.
- DMU, DMCU, and DMCUB firmware/control state: clock and memory power controls, firmware start/end/checksum registers, ERAM/IRAM access, interrupt masks and routing, master/slave communication registers, DMCUB memory-region windows, inbox/outbox queues, scratch registers, timers, fault addresses, and GPINT controls.
- Interrupt and timer routing: `mmDISP_INTERRUPT_STATUS*`, GPU timer start/read positions, `*_INTERRUPT_DEST` registers for DCCG/DMU/DCHUB/DPP/MPC/OPP/OPTC/OTG/DIG/I2C/HPD/AZ/AUX/DSC, and DMCU interrupt forwarding registers.
- MMHUBBUB and MCIF writeback: writeback buffer addresses, high addresses, sizes, resolutions, status registers, arbitration, p-state and self-refresh controls, warmup configuration, memory power, clock, reset, and outstanding counters.
- HDA/Azalia audio: stream index/data pairs for streams 0-15, output endpoint index/data pairs 0-7, input endpoint index/data pairs 0-7, controller DMA/CRC/capability/power registers, root codec parameter/control registers, and audio connectivity registers.
- DCHUBBUB and VM request state: SDPIF configuration, framebuffer/AGP/HBM aperture registers, return-path DCC/CRC controls, arbitration watermarks A-D, timeout/debug/performance controls, surface-check addresses, VM context 0-15 page table registers, default addresses, and VM fault status/address registers.
- HUBP instances 0 and 1: surface configuration, tiling, viewport, request-size, surface address and meta-address registers, flip controls, VM/TLB controls, TTU/QoS timing, prefetch/blank/flip/nominal parameters, cursor control and DMDATA registers, hubpret read-line controls, memory power state, and instance-local perf monitors.
- DPP0 front-end registers: DPP top control/CRC/host-read, CNVC format/color-key/pre-CSC controls, cursor color controls, DSCL scaler/filter/viewport/memory controls, and the first part of CM post-CSC, gamut-remap, bias, and gamma-correction LUT controls.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that later C code uses to construct MMIO addresses or register tables.

The typical consuming flow is:

1. DCN 3.0.3 display code includes this offset header together with the matching shift/mask header.
2. Register-list macros paste a symbolic register name into `mm<name>` and `mm<name>_BASE_IDX`.
3. Address helpers combine the selected base segment with the offset, commonly through generated base arrays or `BASE(...)`-style macros.
4. The computed absolute register addresses are stored in per-block register tables or passed to MMIO read, write, and update helpers.

Bad data in this chunk therefore affects control flow indirectly. A wrong offset or base index can route a later register write to the wrong hardware register, changing behavior in display initialization, clock programming, firmware mailbox handling, interrupt routing, memory request scheduling, VM programming, plane fetch, cursor setup, writeback, audio, scaling, or color management.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its macros are compile-time data for hardware register addressing.
- Consumer-visible state includes display clocks and DTOs, VGA compatibility state, DMU/DMCU/DMCUB firmware control, DMCUB inbox/outbox queues, interrupt status/routing, MCIF writeback buffers, HDA/Azalia controller and codec state, DCHUBBUB watermarks and VM context programming, HUBP surface/cursor/request timing state, and DPP0 scaler/color-management state.
- `*_BASE_IDX` values are semantically part of each address. The same numeric offset can resolve to a different absolute MMIO location if paired with a different base segment.
- The generated naming scheme is part of the API. Token-pasting register-table macros depend on exact `mm` prefixes, instance numbers, block prefixes, and `_BASE_IDX` suffixes.

## Dependencies

- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`; it provides masks and shifts for fields inside many registers whose offsets are listed here.
- DCN 3.0.3 display-resource and block implementation files consume these macros when building register tables for DCCG, DCHUBBUB, HUBP, DPP, DMCUB, IRQ, audio, and related display blocks.
- Absolute register addressing depends on generated ASIC base-address data and helper macros in the AMD display stack. This header supplies only offsets and base-index selectors, not the base address arrays themselves.
- MMIO access depends on AMD display register helpers such as read/write/update functions and register-list macro layers that paste symbolic names into this header's macro names.
- Neighbor generated offset headers for other DCN revisions, such as `dcn_3_0_2_offset.h`, are structurally similar but are separate ASIC contracts; this chunk should not be mechanically substituted across ASIC versions without checking generated differences.

## Risks And Invariants

- The main invariant is exact generated register-map fidelity. Any numeric offset or base-index change can compile cleanly while silently targeting the wrong hardware address.
- Offset/base pairs must remain paired. This chunk ends with the offset macro `mmCM0_CM_GAMCOR_LUT_CONTROL` at line 2681; its `_BASE_IDX` pair is outside the range at line 2682.
- Duplicate offsets are not automatically errors. VGA aliases and indexed/data port names intentionally reuse offsets, and some control aliases such as repeated FMON names may also map to the same address.
- Repeated instance blocks must preserve their instance prefixes and strides. HUBP0 and HUBP1 are structurally similar but use different macro names and offsets; accidental cross-instance copying would compile but program the wrong display plane.
- Repeated performance monitor blocks have regular naming and layout. Consumers may rely on that regularity when constructing tables, but the prefix and base address still identify a specific hardware block.
- The include guard opens in this chunk and closes much later in the file, so this line range is not a standalone compilable header.
- Formatting oddities in generated headers should be treated carefully. Alignment whitespace is not semantically important, but macro names, values, and one-to-one pairing are.

## Unresolved Cross-Chunk References

- Line 2682 contains `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX`, the missing pair for the final offset macro in this chunk.
- The rest of the DPP0 CM gamma-correction RAM controls and later DPP/display blocks continue after this range.
- The matching `dcn_3_0_3_sh_mask.h` field masks and shifts are outside this chunk, so field-level behavior cannot be verified from these offsets alone.
- Absolute MMIO addresses cannot be resolved without the generated base-address tables and helper macros used by the AMD display driver.
- Runtime code paths that program these registers are outside the chunk; this report only covers the offset macro definitions visible in lines 1-2681.
- The generator or source register database that produced this file is not visible here, so the authoritative reason for gaps, aliases, and base-index choices remains external.


### chunk_24c00687ef0c_0002 lines 2682-5262

# Chunk Research: chunk_24c00687ef0c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`  
Line range: 2682-5262

## Scope

This chunk is a generated-style AMD DCN 3.0.3 register offset header slice. It contains preprocessor constants only: `mm...` register offset macros and their paired `..._BASE_IDX` segment-selector macros. There are no C functions, structs, enums, storage definitions, executable statements, or inline algorithms in this range.

The range begins mid-pair with `mmCM0_CM_GAMCOR_LUT_CONTROL_BASE_IDX` at line 2682; the matching `mmCM0_CM_GAMCOR_LUT_CONTROL` offset is immediately before the chunk. It then covers the tail of DPP0 color management, DPP0 perfmon, a large DPP1 pipe section, OPP/FMT/DPG/OPPBUF/ODM/OTG display timing blocks for instances 0 and 1, DIO AUX/HPD/global blocks, DIG0 video/audio/DP transmitter blocks, and the beginning of the DIG1 transmitter block. It ends mid-pair at `mmDIG1_AFMT_CNTL` on line 5262; its `_BASE_IDX` companion follows after the requested range.

Within the requested lines there are 2,410 `#define` directives: 1,205 register offset macros and 1,205 `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so this slice maps to the same DCN base segment.

## APIs And Data Surface

The public API surface is the generated macro namespace consumed by AMDGPU display code. Each complete register normally has two macros:

- `mm<REGISTER_NAME>` gives the register offset value.
- `mm<REGISTER_NAME>_BASE_IDX` selects the base segment used by register access helpers.

Important visible macro families include:

- DPP0 color-management tail as `mmCM0_*`: gamma correction RAMA/RAMB programming, blend gamma RAMA/RAMB, degamma RAMA/RAMB, output color-space conversion, shaper control/RAM, memory power, 3D LUT control/index/data/read-write, and test/debug registers.
- DPP0 perfmon as `mmDC_PERFMON7_*`: performance counter control/state/value and high/low count registers.
- DPP1 top/CNVC/DSCL/CM blocks: `mmDPP_TOP1_*`, `mmCNVC_CFG1_*`, `mmCNVC_CUR1_*`, `mmDSCL1_*`, and `mmCM1_*` define conversion, cursor, scaler, line-buffer, color-management, LUT, shaper, memory-power, 3D LUT, and debug offsets for the second DPP instance.
- DPP1 perfmon as `mmDC_PERFMON8_*`, mirroring the DPP0 perfmon layout.
- OPP/output blocks for instances 0 and 1: `mmFMT0/1_*`, `mmDPG0/1_*`, `mmOPPBUF0/1_*`, `mmOPP_PIPE0/1_*`, `mmOPP_PIPE_CRC0/1_*`, `mmDSCRM0/1_*`, and shared `mmOPP_*`, `mmDWB_SOURCE_SELECT`, `mmGSL_SOURCE_SELECT`, `mmOPTC_*`, and `mmODM_*` registers.
- OPTC/OTG timing blocks: `mmODM0/1_*` and `mmOTG0/1_*` cover input global control, OTG totals, sync windows, blanking, 3D structure, vertical interrupt positions, global swap locks, stereo control, CRC, test patterns, timing-control registers, memory power, and spare/status registers.
- OPTC perfmon as `mmDC_PERFMON9_*`.
- DIO common, HPD, and AUX blocks: `mmDIO_*`, `mmHPD0/1_*`, and `mmDP_AUX0/1_*` define scratch, interrupt, power-control, hotplug, AUX software/PHY/GTC sync, and wake-control offsets.
- DIG0 path blocks: `mmVPG0_*`, `mmAFMT0_*`, `mmDME0_*`, `mmDIG0_*`, and `mmDP0_*` define generic packet, audio formatter, DME, HDMI/TMDS/DIG frontend, DisplayPort stream/link, secondary packet, MSA, DSC, MSO, and GSP registers.
- DIG1 path beginning: `mmVPG1_*`, `mmAFMT1_*`, `mmDME1_*`, and the start of `mmDIG1_*` through `mmDIG1_AFMT_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative generated data:

1. Address-block comments identify hardware sub-blocks and base addresses.
2. Offset and `_BASE_IDX` macros are emitted as adjacent pairs for each register.
3. Repeated instances are emitted with numbered prefixes, such as `CM0`/`CM1`, `FMT0`/`FMT1`, `OTG0`/`OTG1`, `HPD0`/`HPD1`, `DP_AUX0`/`DP_AUX1`, and `DIG0`/`DIG1`.

Runtime control flow reaches these constants indirectly through DC register accessors, resource table initializers, and block-specific programming routines. Those consumers decide the actual sequencing for scaler setup, LUT programming, timing generation, HPD/AUX transactions, HDMI/DP packet setup, audio setup, performance monitoring, CRC, memory power, and reset behavior.

## State And Data Effects

The chunk defines immutable compile-time constants and has no side effects when included beyond adding preprocessor definitions.

The constants are hardware-state critical indirectly:

- Color-management macros identify indirect LUT and piecewise RAM programming surfaces for gamma correction, blend gamma, degamma, shaper, and 3D LUT state.
- CNVC/DSCL macros identify DPP1 surface format, cursor, scaler, viewport/recout, line-buffer, OBUF, and memory-power registers.
- OPP/FMT/DPG/OPPBUF/OTG/ODM macros identify output pipe formatting, dynamic power gating, buffer control, timing generation, CRC/test pattern, stereo, vblank/vsync, global swap-lock, and memory-power state.
- DIO/HPD/AUX macros identify link-side control and interrupt state for hotplug detection and AUX transactions.
- VPG/AFMT/DME/DIG/DP macros identify stream packet generation, audio formatter state, HDMI metadata/audio/ACR/infoframe controls, TMDS/DIG frontend controls, DP stream/link attributes, MST/DSC/MSO controls, and secondary data packet state.
- Perfmon macros identify counter configuration and counter-value registers, but the events sampled and policy are outside this header.

The `_BASE_IDX 2` invariant matters because generated access helpers normally combine `BASE(mm..._BASE_IDX)` with the offset macro. A wrong base index or missing paired macro can redirect MMIO access even when the offset literal itself is correct.

## Dependencies

- The surrounding file provides the include guard, license header, earlier/later address blocks, and the macro halves split by the chunk boundaries.
- Field-level meanings, bit masks, and shifts are not in this offset header. Consumers need the matching DCN 3.0.3 shift/mask header, typically `dcn_3_0_3_sh_mask.h`, or equivalent generated field metadata.
- Address computation depends on AMDGPU/DC register helper macros and base-segment definitions outside this chunk. These helpers are responsible for translating `_BASE_IDX 2` plus the offset literal into an MMIO address.
- Functional consumers live in AMD display driver code for DPP, color, scaler, OPP/OTG, DIO/AUX/HPD, stream encoder, AFMT/VPG, DP link, perfmon, CRC, power, and reset programming.
- The values are generated from an ASIC register database. Local manual edits must stay synchronized with the hardware spec and sibling generated headers.

## Risks And Invariants

- The chunk boundaries split register macro pairs. Line 2682 is only the `_BASE_IDX` for `mmCM0_CM_GAMCOR_LUT_CONTROL`, while line 5262 is only the offset for `mmDIG1_AFMT_CNTL`.
- Offset/base-index pairs are the unit of correctness. A missing pair member can break register-list macros at compile time; a wrong value can compile while targeting the wrong hardware register.
- All visible base-index macros are `2`. Any exception introduced in this range would be suspicious and should be checked against generated-source data.
- Repeated instance families are easy to mis-edit. `CM0` and `CM1`, `OTG0` and `OTG1`, `AFMT0` and `AFMT1`, `VPG0` and `VPG1`, and `DP_AUX0` and `DP_AUX1` look parallel but map to different hardware instances and offsets.
- Apparent gaps in offset values are hardware-defined. For example, address blocks change base address, and some register offsets jump within a block; consumers should not synthesize missing offsets by arithmetic.
- LUT/index/data register groups are stateful indirect programming surfaces. This header provides addresses only; required lock/update, index, data-write, and double-buffer sequencing is external.
- Names such as `*_MEM_PWR`, `*_SOFT_RESET`, `*_INTERRUPT_*`, `*_CRC_*`, and `*_STATUS` imply access semantics that this file does not encode. Read-only, write-one-to-clear, polling, or trigger behavior must come from masks/specs and consuming code.
- Similar DCN 3.0.x offset headers may share many macro names, but this file is DCN 3.0.3-specific. Values should not be assumed interchangeable with `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, or `dcn_3_0_2_offset.h`.

## Unresolved Cross-Chunk References

- The complete `dce_dc_dpp0_dispdec_cm_dispdec` block starts before line 2682. This chunk omits earlier `CM0` controls such as post-CSC, gamut-remap, bias, and the offset macro for `mmCM0_CM_GAMCOR_LUT_CONTROL`.
- The following chunk is needed for `mmDIG1_AFMT_CNTL_BASE_IDX` and the rest of `dce_dc_dio_dig1_dispdec`, including later TMDS/DIG control registers after `AFMT_CNTL`.
- Include guard, generation provenance, and any top-of-file metadata are outside this range.
- Field masks and shifts for every register in this chunk are outside this file slice.
- Runtime users that build register tables or program hardware sequencing are outside this chunk; this report cannot confirm access ordering or field semantics from offsets alone.


### chunk_2a2db83353f9_0003 lines 5263-7905

# Chunk Research: chunk_2a2db83353f9_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`  
Line range: 5263-7905

## Scope And Role

This chunk is part of a generated AMD DCN 3.0.3 register offset header. It exports preprocessor constants for memory-mapped (`mm*`) and indirect-indexed (`ix*`) hardware register addresses plus matching `*_BASE_IDX` constants where the register belongs to a memory-mapped base-index aperture. There are no C functions, structs, runtime branches, or mutable variables in this range; its "API" is the macro namespace consumed by AMDGPU display driver code and by paired shift/mask headers.

The visible range starts in the middle of the `DIG1` HDMI/DVI/TMDS encoder register group, then defines the complete `DP1` DisplayPort encoder block, DCIO global/chip GPIO and panel-control registers, DSC0/DSC1 compression blocks and perf counters, DWB writeback blocks, MPC/MPCC/OGAM/compositor blocks, HPO HDMI stream-encoder blocks, ABM0/ABM1 adaptive backlight blocks, HDA controller registers, VGA indirect indexes, Azalia codec/descriptor/sink/CRC/stream indirect tables, and endpoint0-endpoint2 plus the first part of endpoint3 Azalia F0 codec endpoint tables.

## APIs And Exported Macros

- `mmDIG1_*` tail macros expose the end of the DIG1 audio formatter/backend/TMDS/lane-disable register sequence. The chunk begins at `mmDIG1_AFMT_CNTL_BASE_IDX`, so the matching `mmDIG1_AFMT_CNTL` value is just before this range.
- `mmDP1_DP_*` macros cover the DP1 register set for link control, pixel format, MSA colorimetry/timing, video stream control, DPHY training/pattern/CRC/scrambling, secondary data packets, audio M/N timestamps, MST/MSE scheduling, MSO, DSC attachment, generic secondary packets, and DB status. Each visible DP1 `mm` register uses base index `2`.
- `mmDC*`, `mmDCIO*`, `mmUNIPHYA*`, `mmUNIPHYB*`, `mmLVTMA*`, `mmBL*`, and `mmPHY_AUX_CNTL` provide DCIO display-clock, reference-clock, PHY link/channel crossbar, panel power sequencing, backlight PWM, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/power-sequence pad, TX/RX/pull-up, and AUX-control offsets.
- `mmDSC*`, `mmDSCCIF*`, and `mmDSCC0_*` / `mmDSCC1_*` define display stream compressor top, CIF, DSCC, RC model, picture-parameter, debug, slice, memory, and perf-monitor registers for DSC0 and DSC1. DSC0 mostly uses base index `2`; DSC1 and later blocks use base index `3`.
- `mmDWB*` and `mmDC_PERFMON12_*` expose display writeback top, scaler/capture/control, warmup, debug/status, line-buffer, and writeback perf-counter registers.
- `mmMPCC0_*`, `mmMPCC1_*`, `mmMPCC_*`, and `mmMPC_*` define MPC compositor mux, alpha/blend, background, top gain, OGAM RAM/control, mux/status, output CSC, readback/mem power, RMU, and perf-monitor offsets.
- `mmAFMT2_*`, `mmVPG2_*`, `mmDME2_*`, `mmHPO_TOP_CLOCK_CONTROL`, and `mmDC_PERFMON16_*` cover HPO HDMI stream encoder 0 audio formatter, video packet generator, data-mapping engine, HPO top clock, and HPO perf counters.
- `mmABM0_*` and `mmABM1_*` expose adaptive backlight management blocks, including histogram control/readouts, current and target backlight levels, inserted-frame timing, algorithm state, debug, and backlight master-lock registers.
- `mmCORB*`, `mmRIRB*`, `mmIMMEDIATE*`, `mmDMA_POSITION*`, `mmWALL_CLOCK_COUNTER_ALIAS`, and `mmAZENDPOINT_IMMEDIATE_*` expose HDA/Azalia controller and endpoint command/response ring or immediate-command aliases.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*` define VGA sequencer, CRT controller, graphics, and attribute indirect indexes.
- `ixAZALIA_F2_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZF0CONTROLLER_*`, `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*`, and `ixAZF0ENDPOINT[0-3]_*` define Azalia codec, audio descriptor, sink info, CRC result, per-stream latency/FIFO, and per-endpoint F0 codec control indexes.

## Control Flow And Data Model

The header has no executable control flow. Consumers include this file and use macro expansion to turn symbolic register names into numeric offsets for low-level register access helpers. For `mm*` entries, the effective register selection is typically the pair of `mmNAME` and `mmNAME_BASE_IDX`; the value is the register offset while the base index selects the register aperture or address-space table known to the AMDGPU register-access layer.

The generated file is organized by `// addressBlock:` and `// base address:` comments. Within each block, registers are emitted as adjacent `#define` pairs for memory-mapped offsets, or as single `ix*` indirect-index constants. The visible block order is significant for maintainers because adjacent instances share repeated layout patterns: DSC0/DSC1, MPCC0/MPCC1, OGAM0/OGAM1, ABM0/ABM1, sixteen Azalia stream tables, and repeated Azalia endpoint tables.

## State And Invariants

- No runtime state is stored in this chunk. The only state-like information is encoded in immutable macro constants.
- Every complete memory-mapped register in this range should have a matching `*_BASE_IDX` line. The chunk starts with an orphaned `mmDIG1_AFMT_CNTL_BASE_IDX` because the corresponding offset macro is in the previous chunk.
- Indirect `ix*` registers intentionally do not have `*_BASE_IDX` companions. Their numeric values are indexes into an indirect register file rather than direct MMIO offsets.
- Repeated hardware instances preserve consistent relative layouts: DSC0/DSC1 share DSCC/DSCCIF register names with instance numbers and different base offsets; MPCC and OGAM instances similarly repeat with shifted base addresses; Azalia endpoints reuse identical F0 codec index sequences.
- Several HDA controller macros intentionally alias the same numeric offset with different semantic names, such as CORB control/status/size at `0x0001` and RIRB control/status/size at `0x0005`. This reflects indexed bitfield views, not duplicate C definitions.
- Base indexes change across hardware domains: early DIG1/DP1/DCIO/DSC0 entries use base index `2`, many DSC1/DWB/MPC/HPO/ABM display blocks use base index `3`, HDA controller registers use base index `0` or `1`, and indirect `ix*` tables have no base index.

## Dependencies

- Consumers depend on the AMDGPU/DC display register-access helpers that accept `mm*` offset and `*_BASE_IDX` macro pairs.
- Correct bit interpretation depends on the paired shift/mask header for this ASIC generation, especially `dcn_3_0_3_sh_mask.h`.
- The register names mirror hardware address-block metadata for DCN 3.0.3 display IP. Any regeneration must remain synchronized with ASIC register databases and with neighboring DCN offset headers.
- Functional users are outside this header, in DRM/AMDGPU display code configuring DIO/DP/HDMI, DCIO GPIO and PHY routing, DSC, DWB, MPC composition, HPO, ABM, HDA audio, VGA compatibility, and Azalia codec endpoints.

## Risks And Edge Cases

- The chunk boundary at line 5263 splits the `mmDIG1_AFMT_CNTL` pair. A chunk-local parser could incorrectly report a missing offset unless it consults the previous lines.
- The range ends at `ixAZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR4`; the rest of endpoint3 and later endpoints are outside this chunk. Endpoint3 must not be treated as complete from this report alone.
- Because this is generated hardware data, a single incorrect hex value or base index can cause register writes to target the wrong display block. There is no type checking beyond macro names.
- Aliased offsets in the HDA controller block are expected but can look like duplicate-register mistakes to generic duplicate-value linters.
- `mm` and `ix` names follow different access paths. Accidentally using an `ix*` index with MMIO helpers, or ignoring a `*_BASE_IDX` for an `mm*` register, would produce incorrect hardware access.
- Repeated instance layouts invite copy/paste or generation drift. The DSCC0/DSCC1, MPCC0/MPCC1, ABM0/ABM1, stream0-stream15, and endpoint tables should be compared against neighboring instances when validating changes.
- The numeric constants are ASIC-specific. Reusing these macros for other DCN revisions without checking the matching offset header risks silent register-map mismatches.

## Unresolved Cross-Chunk References

- Earlier chunks contain the include guard start, file-level comments, prior address blocks, and the beginning of the DIG1 block including `mmDIG1_AFMT_CNTL`.
- Later lines complete `azf0endpoint3_endpointind`, define endpoint4-endpoint7, define input endpoint0-input endpoint7 tables, and close the include guard.
- Bitfield masks, shifts, and semantic meaning for each register are not in this offset header; they must be resolved from the companion `dcn_3_0_3_sh_mask.h` and from driver code that uses these macros.
- The runtime access patterns, ordering constraints, polling requirements, and hardware programming sequences are not visible here. They are owned by AMDGPU display implementation files that include this generated header.
- This is only a chunk report. It does not merge adjacent chunk reports and does not mark any checklist item complete.


### chunk_2015184a0958_0004 lines 7906-8471

# Chunk Research: chunk_2015184a0958_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`
Line range: 7906-8471

## Scope

This chunk is the final slice of the generated DCN 3.0.3 register offset/index header. It contains Azalia/HDA function 0 endpoint indirect-register index macros and the file-level closing `#endif`. There are no C functions, structs, enums, storage definitions, includes, or executable statements in this range.

The range starts inside the output endpoint 3 block at `ixAZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR5`, after endpoint 3 converter definitions and audio descriptor indices 0-4. It then covers complete output endpoint blocks 4 through 7, complete input endpoint blocks 0 through 7, and ends at the header guard close.

The chunk contains 516 `#define` macros plus address-block comments for `azf0endpoint4_endpointind` through `azf0endpoint7_endpointind` and `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`.

## APIs And Data Surface

The API exposed here is a compile-time macro namespace. Each macro name encodes an Azalia F0 codec endpoint register, and each macro value is an indirect register index relative to the visible address-block comments' `base address: 0x0`. These are register indices, not MMIO helper functions and not bitfield masks.

Visible output endpoint definitions:

- `ixAZF0ENDPOINT3_*`: tail of output endpoint 3 pin-control indices, from audio descriptor 5 through descriptor 13, multichannel/lipsync/HBR response, sink info 0-8, hot-plug and unsolicited-response controls, configuration default, multichannel mode, IEC/channel-status override words 0-8, association and digital-output status, LPIB snapshots, coding/format state, wireless display identification, remote keepalive, audio enable status, and audio interrupt status.
- `ixAZF0ENDPOINT4_*` through `ixAZF0ENDPOINT7_*`: complete repeated output endpoint schemas. Each block defines converter parameter/control indices at `0x0001`-`0x0009` and `0x000c`-`0x000e`, pin parameter/control indices starting at `0x0020`, audio descriptor indices `0x0028`-`0x0035`, sink info indices `0x003a`-`0x0042`, hot-plug/configuration/multichannel/channel-status override indices `0x0054`-`0x0062`, LPIB and coding/format/keepalive indices `0x0064`-`0x006a`, and audio enable/interrupt status indices `0x006b`-`0x006e`.

Visible input endpoint definitions:

- `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*`: complete repeated input endpoint schemas. Each block defines input converter capability/control indices `0x0001`-`0x0006`, input pin parameter/control indices `0x0020`-`0x0024`, multichannel/HBR indices `0x0036`-`0x0038`, channel allocation and hot-plug/configuration indices `0x0053`-`0x0056`, LPIB snapshot indices `0x0064`-`0x0066`, and input status/infoframe indices `0x0067`-`0x0068`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order: the tail of one output endpoint, four complete output endpoint groups, eight complete input endpoint groups, then the file-level include-guard close.

Runtime control flow is external to this header. AMD display/audio code can use these `ix...` constants when accessing Azalia endpoint indirect register windows: select or address an endpoint-specific index, then read or write the corresponding data register. Sequencing for stream setup, pin programming, hot-plug handling, LPIB sampling, HBR/multichannel handling, unsolicited responses, and interrupt/status processing is implemented by consumers outside this file.

## State And Data Effects

The chunk owns no mutable software state and directly changes no hardware state. It describes hardware state addressability for DCN 3.0.3 Azalia endpoint blocks.

State categories named by the output endpoint indices include:

- Converter state: widget capabilities, converter format, channel/stream ID, digital converter control, supported stream formats and rates, stripe/ramp controls, GTC embedding, and GTC counter delta bounds.
- Output pin state: pin capabilities, unsolicited response control, pin sense, widget/output control, speaker/channel allocation, audio descriptors, multichannel enable/mode, lipsync and HBR response, sink info bytes, hot-plug control, default configuration, channel-status overrides, association and digital-output status, LPIB snapshots, coding type, format-change state, wireless display identification, remote keepalive, audio enable state, and audio interrupt status.

State categories named by the input endpoint indices include input converter format/stream controls, input pin capabilities/sense/widget controls, multichannel and HBR response, channel allocation, hot-plug and forced unsolicited response, default configuration, LPIB snapshots, input status control, and infoframe state.

## Dependencies

- The macros depend on the file-level include guard whose opening is outside this chunk and whose closing `#endif` is line 8471.
- The address-block comments imply endpoint-specific indirect addressing windows. The MMIO address/data registers and helper macros used to access those windows are defined elsewhere in the AMDGPU display register ecosystem.
- Bit-level interpretation depends on companion generated shift/mask headers, especially the matching DCN 3.0.3 `_sh_mask.h` definitions for the same `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` register names.
- Consumers are expected to combine these register index constants with AMD DC register access helpers and endpoint-selection logic outside this header.
- The naming and numeric layout depend on generated DCN 3.0.3 ASIC register data and HD Audio/DisplayPort/HDMI audio endpoint semantics.

## Risks And Invariants

- Numeric index stability is the core invariant. Changing a literal such as `0x0065` for an LPIB register or `0x0054` for hot-plug control would redirect indirect hardware access while still compiling cleanly.
- The chunk begins mid-output-endpoint block. Endpoint 3 cannot be evaluated for completeness from this chunk alone.
- Output and input endpoint schemas intentionally differ. Output endpoints carry audio descriptors, sink information, channel-status overrides, coding/format state, wireless display identification, remote keepalive, and audio interrupt status; input endpoints use a smaller input-specific schema with channel allocation, input status control, and infoframe indices.
- Repetition across endpoints 4-7 and input endpoints 0-7 creates copy/paste risk. A wrong endpoint number in a macro name or wrong copied index would likely be caught only by hardware behavior or generated-header comparison.
- Intentional gaps exist in index ranges, such as output converter indices skipping `0x000a`-`0x000b`, output pin controls jumping from `0x0042` to `0x0054`, and input pin controls jumping from `0x0038` to `0x0053`. Tooling must not infer dense ranges.
- The final `#endif` closes the whole header. Removing, duplicating, or moving it would affect every translation unit including this generated file.
- Manual edits are risky because this file is generated-style hardware ABI data; validation should compare against the DCN 3.0.3 register database or known-good generated outputs.

## Unresolved Cross-Chunk References

- The start of output endpoint 3 is before line 7906, including its address-block comment, converter definitions, pin parameters, early pin controls, and audio descriptors 0-4.
- Output endpoint blocks 0-2 and most of endpoint 3 are outside this range and are needed to confirm full output endpoint symmetry.
- The header guard opening, license, earlier MMIO register offsets, and earlier address blocks are outside this chunk.
- The matching shift/mask macros for these register indices are outside this file and are required for bitfield-level semantics.
- Runtime users that perform endpoint indirect reads/writes, locking, sequencing, interrupt acknowledgement, and hot-plug/audio policy are outside this header.
- The generated register source or hardware specification that proves the endpoint count and index values for DCN 3.0.3 is not visible in this chunk.

