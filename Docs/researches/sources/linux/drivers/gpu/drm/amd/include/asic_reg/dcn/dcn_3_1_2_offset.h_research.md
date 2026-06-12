# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cb1ae34a41b2_0001: lines 1-2663
- chunk_7480fe139022_0002: lines 2664-5187
- chunk_c3dc8ed59f62_0003: lines 5188-7673
- chunk_1225db0f57eb_0004: lines 7674-10252
- chunk_8a271dc69751_0005: lines 10253-12821
- chunk_0847bff1438f_0006: lines 12822-15089

## Synthesized Findings

### chunk_cb1ae34a41b2_0001 lines 1-2663

# Chunk Research: chunk_cb1ae34a41b2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 1-2663

## Scope

This chunk is the opening slice of the generated DCN 3.1.2 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_1_2_OFFSET_HEADER` include guard, and defines C preprocessor constants for display-core register offsets plus companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia controller and endpoint aliases, legacy VGA/MMHUBBUB access, DCCG clocking, DC perfmon blocks, DMU/DMCU/DMCUB, interrupt routing, display writeback, MMHUBBUB/MCIF, HDA stream and codec blocks, DCHUBBUB/SDPIF/return-path/VM request registers, and the beginning of HUBP0/HUBPREQ0. The chunk ends immediately after `regHUBPREQ0_VBLANK_PARAMETERS_1`; its `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX` appears on the next source line outside this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- `reg<REGISTER>` constants hold register offsets or generated absolute-looking offsets, while `reg<REGISTER>_BASE_IDX` constants select the generated base segment used by register-address construction macros.
- Lines 1-2663 contain 2,357 `#define` directives: 1,180 offset-style macros and 1,177 visible `*_BASE_IDX` macros. The count difference is caused by the include-guard macro, the legacy `regGENENB` alias without a visible base-index partner, and the chunk ending before the base-index line for `regHUBPREQ0_VBLANK_PARAMETERS_1`.
- Base-index values visible in this chunk are mostly `2` for DC display blocks, with `0`, `1`, and `3` used by legacy or alternate address spaces. For example, early Azalia controller aliases at base address `0x1300000` use base index `3`, VGA memory page registers use base index `0`, legacy VGA indexed/data registers use base index `1`, and most DCCG/DMU/DCHUBBUB/HUBP registers use base index `2`.
- Several register names intentionally share offsets. HDA command/status views alias on the same addresses, and legacy VGA indexed/data names such as `regCRTC8_IDX`/`regCRTC8_DATA`, `regATTRDW`/`regATTRX`/`regATTRDR`, and `regGENMO_WT`/`regGENS0`/`regGENENB` map multiple symbolic names onto one register location.

Major visible register families include:

- HDA/Azalia: controller capability/control/status registers, CORB/RIRB pointers and DMA addresses, immediate command/response interfaces, wall-clock aliases, stream registers 0-15, endpoint/input-endpoint command interfaces 0-7, codec root parameters, CRC controls, and audio power/clock controls.
- VGA/MMHUBBUB: VGA memory page registers, legacy indexed/data ports, render/sequencer/mode/memory controls, VGA source selection, MCIF write-combine controls, writeback buffer manager state, buffer addresses/sizes, watermarks, warmup, memory power, and clock/reset controls.
- DCCG: DISPCLK/DPPCLK/DSCCLK/DTBCLK DTO parameters, DP DTO phase/modulo registers, PHY pixel-rate resync controls, HDMI and symbol-clock controls, soft reset, gate-disable controls, VSYNC latch/counter registers, audio DTO source/phase/module, and DCCG perfmon blocks.
- DMU/DMCU/DMCUB: microcontroller control/status, firmware/RAM access, interrupt status/mask/select registers, master/slave communication registers, power-gating domains, secure RBBMIF, RBBMIF timeout/status, DMCUB memory regions, inbox/outbox, scratch, timer, GPINT, and diagnostic/fault registers.
- Interrupt handling: GPU timer snapshot positions, `regDISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- DCHUBBUB and VM: arbitration/watermark controls, SDPIF aperture/location controls, return-path DCC/CRC/statistics and compbuf registers, 16 VM context page-table register groups, default/fault address registers, and DCHUBBUB perfmon block 6.
- HUBP0/HUBPREQ0 start: surface format/address/tiling, viewport dimensions, request sizing, HUBP clock/debug/measurement registers, primary/secondary luma/chroma/meta surface addresses, flip/surface-in-use state, TTU/QoS controls, VM aperture controls, destination geometry, prefetch settings, and the first VBLANK parameter register.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C files through macro expansion.

The typical consuming flow is:

1. A DCN 3.1/3.1.2 implementation file includes `dcn_3_1_2_offset.h` and the matching `dcn_3_1_2_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros combine the selected base segment with the offset, commonly through patterns such as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses are stored in register tables or passed to MMIO read/write/update helpers.

This chunk therefore affects control flow indirectly. Incorrect constants can route later initialization, interrupt setup, DMUB service access, memory hub programming, display timing, audio programming, or surface/VM setup to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes display clocks and DTOs, microcontroller firmware/control paths, interrupt status and routing, writeback buffers, VGA compatibility paths, HDA/Azalia audio state, DCHUBBUB arbitration and VM translation state, DCC/DCHUBBUB return-path state, HUBP0 surface addresses and flip state, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset may target a different register space if paired with the wrong base segment.
- The file's generated naming convention is part of its API. Token-pasting users depend on exact prefixes, instance numbers, and suffixes rather than on manually referenced C symbols.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header with `yellow_carp_offset.h` and `dcn_3_1_2_sh_mask.h` for DCN 3.1 resource/register-table setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c` includes this header and builds DMUB register addresses using `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c` includes this header with the matching mask header for interrupt-source mapping and register access.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`; this chunk only provides offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on generated base macros from `yellow_carp_offset.h` and local helper macros such as `BASE(...)`, along with AMD display register helpers in `reg_helper.h` and related DC/DMUB infrastructure.
- Neighbor generated headers for other DCN revisions are external comparison points, but this file is the specific DCN 3.1.2 register contract used by the visible DCN 3.1 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO reads/writes while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for token-pasting consumers. This chunk-local range has an expected dangling pair at the final line because `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX` is outside the chunk.
- `regGENENB` at line 148 is a visible legacy VGA alias without a visible local `regGENENB_BASE_IDX` partner; consumers or validators must handle this generated exception rather than assuming every alias has a pair in this range.
- Duplicate offsets are not automatically bugs. Many HDA and VGA names are semantic aliases for different views of the same indexed/data or command/status register.
- Instance and block prefixes encode hardware topology. Confusing `AZCONTROLLER0` with `AZCONTROLLER1`, stream/endpoint instance numbers, `DC_PERFMON` instances, VM context numbers, or HUBP/HUBPREQ instance prefixes can compile but address the wrong hardware unit.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2663 are not a standalone complete header.
- Manual edits are high risk because the file is generated and broad. Regenerating from the authoritative register database is safer than hand-adjusting offsets unless a downstream patch explicitly documents the hardware correction.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_1_2_offset.h` after line 2663 contains the missing `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX`, the rest of HUBPREQ0, later HUBP/HUBPREQ/HUBPRET/cursor/perfmon instances, additional display blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require `dcn_3_1_2_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require the generated base segment definitions from `yellow_carp_offset.h` and the `BASE(...)` helper context used by each consumer.
- Runtime behavior is implemented outside this header in DCN resource, DMUB, IRQ, HUBP, DCHUBBUB, DCCG, DMCUB, writeback, audio, and VM code; this chunk only supplies register-address inputs to those paths.
- The generator source or hardware register database that explains gaps, aliases, base-index differences, and block ordering is not visible in this chunk.


### chunk_7480fe139022_0002 lines 2664-5187

# Chunk Research: chunk_7480fe139022_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`  
Line range: 2664-5187

## Scope

This chunk is part of a generated AMD DCN 3.1.2 register offset header. It contains only preprocessor register-address macros and address-block comments; it defines no C functions, structs, enums, or executable logic.

The line range starts in the middle of the `dce_dc_dcbubp0_dispdec_hubpreq_dispdec` block and ends in the middle of the `dce_dc_dpp2_dispdec_dscl_dispdec` block. Within the requested range there are 2,392 `#define` lines: 1,196 register offset macros and 1,196 matching `_BASE_IDX` macros. All visible `_BASE_IDX` values are `2`, so consumers combine these offsets with DCN segment 2 through macros such as `BASE(reg..._BASE_IDX) + reg...`.

## APIs

The API surface is the set of `reg*` macro pairs consumed by AMD display code through token-pasting register-list helpers. For every visible register macro, the header also provides a same-named `_BASE_IDX` macro.

Visible DCBUBP/HUBP families:

- Continuation of `HUBPREQ0`: vblank, flip, nominal timing, per-line delivery, cursor settings, pixel/reference frequency, DRQ limit, and HUBPREQ memory power status/control offsets from `regHUBPREQ0_VBLANK_PARAMETERS_2` through `regHUBPREQ0_FLIP_PARAMETERS_6`.
- `HUBPRET0` through `HUBPRET3`: HUBPRET control, memory power, read-line control/value/status, and interrupt registers.
- `CURSOR0_0` through `CURSOR0_3`: cursor control, surface address high/low, size, position, hot spot, stereo control, destination offset, cursor memory power, and DMDATA address/control/QOS/status/software access registers.
- `DC_PERFMON7` through `DC_PERFMON10`: perf counter control/state, perfmon control, current value, high, and low registers for the HUBP-side perf monitors.
- Full repeated `HUBP1`, `HUBP2`, and `HUBP3` blocks: surface config, address/tiling config, primary/secondary viewport dimensions including chroma variants, request-size config, HUBP control/clock, VMPG config, debug registers, and DCFCLK/DPPCLK measure-window controls.
- Full repeated `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` blocks: surface pitch, VMID, primary/secondary and metadata surface addresses including chroma variants, surface/flip control, stereo and mirror, blank color, DCN VM aperture/context/page-table/fault settings, PTE control, TTU/QOS controls, DMDATA VM, destination/prefetch/vblank/flip/nominal timing registers, line delivery, cursor settings, DRQ limits, and memory power registers.

Visible DPP families:

- `CNVC_CFG0`, `CNVC_CFG1`, and `CNVC_CFG2`: surface pixel format, format control, floating-point conversion bias/scale, color keyer channels, alpha LUT, pre-dealpha, pre-CSC mode and matrix coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0`, `CNVC_CUR1`, and `CNVC_CUR2`: cursor color conversion/control offsets for cursor 0.
- Complete `DSCL0` and `DSCL1` blocks: coefficient RAM tap select/data, scaler mode and tap control, DSCL control/update/autocal, horizontal and vertical filter ratios/initial phases including chroma and bottom-field variants, black color, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/counter, memory power, and OBUF control/power.
- Partial `DSCL2` block: begins at coefficient RAM/scaler setup and reaches `regDSCL2_DSCL_UPDATE` at the chunk boundary; the remaining DSCL2 registers continue after this range.
- Complete `CM0` and `CM1` blocks: color-management control, post-CSC matrix, gamut remap mode and coefficients, output CSC matrix, output gamma control, LUT index/data/control, memory power, gamut RAM index/data, denormal/clamp/dither controls, output CSC mode, debug bits, gamut RAM and shaper RAM region tables, 3D LUT mode/index/data/read-write/normalization/offset registers, and CM test debug registers.
- `DPP_TOP0` and `DPP_TOP1`: DPP control, soft reset, CRC values/control, and host read control.
- `DC_PERFMON11` and `DC_PERFMON12`: DPP-side perf monitor counter/control/value registers.

## Control Flow

There is no runtime control flow in this chunk. The only meaningful ordering is the generated register-map ordering:

1. Address-block comments identify hardware blocks and their base addresses.
2. Each register offset macro is immediately followed by its `_BASE_IDX` macro.
3. Channelized hardware instances repeat the same logical register families with different numeric prefixes and offsets, for example `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3`, or `CNVC_CFG0`, `CNVC_CFG1`, and `CNVC_CFG2`.

Consumers supply control flow elsewhere. Resource and DMUB code includes this header and expands register-list macros into concrete numeric addresses by adding `BASE(reg..._BASE_IDX)` to `reg...`.

## State

The chunk has no mutable state. It describes static hardware register metadata:

- Register offsets are compile-time integer constants.
- `_BASE_IDX` macros select a base segment index; every visible pair uses segment `2`.
- Address-block comments list logical block base addresses such as `0x0`, `0x370`, `0x6e0`, `0xa50`, `0x5ac`, `0xb58`, and perf monitor bases such as `0x1a74`, `0x1de4`, `0x2154`, `0x24c4`, `0x3890`, and `0x3e3c`.

The hardware state represented by these offsets is broad: HUBP surface fetch configuration, cursor and DMDATA fetch, VM/TTU/QOS programming, scaler setup, color conversion/management LUTs, CRC/debug, memory power controls, and performance counters. Actual reads, writes, locking, update sequencing, and power-state transitions are implemented outside this header.

## Dependencies

This header depends on no local declarations in this chunk, but it is useful only with surrounding AMD display register infrastructure:

- `dcn31_resource.c` includes `dcn/dcn_3_1_2_offset.h` together with `dcn_3_1_2_sh_mask.h` and defines helpers such as `SR`, `SRI`, `SRII`, and related token-pasting macros that produce register-address tables.
- `dmub_dcn31.c` includes this header and uses `REG_OFFSET_EXP(reg_name)` to compute DMUB-visible register offsets.
- The `BASE(...)` macro and generated `DCN_BASE__INST0_SEG*` constants come from ASIC-specific base headers such as `yellow_carp_offset.h`.
- Field masks and shifts for the registers named here are not in this file; consumers pair these offsets with `dcn_3_1_2_sh_mask.h`.
- Register names in this chunk must match register-list macros in display component headers; the preprocessor forms references by concatenating `reg`, block names, instance IDs, register names, and `_BASE_IDX`.

## Risks

- The chunk boundaries are not semantic boundaries. Line 2664 is already inside `HUBPREQ0`, and line 5187 leaves `DSCL2` incomplete.
- Because consumers use token pasting, a spelling change in any macro name is a compile-time API break even if the numeric value is unchanged.
- Offset and `_BASE_IDX` pairs must stay synchronized. A wrong base index would direct otherwise plausible offsets into the wrong DCN segment.
- The repeated instance blocks are highly regular but not fully identical in numeric spacing; automated edits or manual audits can miss holes and reserved offsets.
- DPP top blocks appear after the larger CM blocks while their numeric offsets are lower than adjacent CM/perfmon ranges. Consumers should rely on names and generated values, not textual order.
- CM0 and CM1 expose large indexed LUT and RAM programming surfaces. Their offset macros alone do not encode sequencing, busy/status polling, or double-buffering requirements.
- Memory-power, VM fault, QOS, TTU, cursor, and DMDATA registers can affect live display fetch behavior; safe programming rules are outside this offset header.

## Unresolved Cross-Chunk References

- The start of the `HUBPREQ0` block, including surface address, VM, TTU, prefetch, and `VBLANK_PARAMETERS_0/1`, is before this line range.
- The rest of `DSCL2`, the following `CM2` block, and later DPP instances are after this line range.
- The header guard, license, earlier global DCN blocks, and later closing `#endif` are outside this chunk.
- Field-level definitions for all visible registers are in the companion `dcn_3_1_2_sh_mask.h`, not in this offset chunk.
- Runtime users that decide when and how to program these offsets are in AMD display resource, HUBP, DPP, scaler, color-management, cursor, interrupt, and DMUB code outside this generated header.


### chunk_c3dc8ed59f62_0003 lines 5188-7673

# Chunk Research: chunk_c3dc8ed59f62_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 5188-7673

## Scope

This chunk is a generated-style AMD DCN 3.1.2 ASIC register-offset header slice. It contains preprocessor constants only: each hardware register is represented by a `#define reg... <offset>` macro plus a paired `#define reg..._BASE_IDX <segment-index>` macro. There are no functions, structs, enums, runtime branches, or direct side effects in this range.

The chunk begins mid-block at the tail of DPP2 DSCL register definitions, continues through DPP2 and DPP3 display pipe processor blocks, and then covers a large part of the MPC block. It ends at the first register of `MPC_RMU1`, so the RMU1 shaper and later file content are cross-chunk continuations.

## APIs And Exports

The exported API surface is the macro namespace consumed by AMD display code and register helper macros. Representative public macro families visible here include:

- `regDSCL2_*`: tail of DPP2 scaler, line buffer, output buffer, and DSCL memory power offsets.
- `regCM2_*` and `regCM3_*`: DPP2/DPP3 color management register offsets for post-CSC, gamut remap, biases, gamma correction LUTs, shaper LUTs, 3D LUTs, blend alpha, memory power, and test debug registers.
- `regDPP_TOP2_*` and `regDPP_TOP3_*`: DPP top-level control, soft reset, CRC, and host read control offsets.
- `regDC_PERFMON13_*`, `regDC_PERFMON14_*`, and `regDC_PERFMON15_*`: display performance counter and perfmon offsets for DPP2, DPP3, and MPC perfmon blocks.
- `regCNVC_CFG3_*` and `regCNVC_CUR3_*`: DPP3 converter configuration and cursor-related offsets.
- `regDSCL3_*`: DPP3 scaler, tap control, filter ratios/init values, viewport, overscan, recout, MPC size, line buffer, DSCL memory, and output buffer offsets.
- `regMPCC0_*` through `regMPCC3_*`: four MPCC instance offsets for top/bottom selection, OPP routing, MPCC control/state, update-lock selection, gains, background color, memory power, and status.
- `regMPC_*`, `regADR_*`, `regCFG_*`, and `regCUR_*`: MPC global control, reset, CRC, perfmon event control, bypass background, host read, pending status, vupdate lock sets, DWB mux, output CSC, and RMU registers.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*`: MPCC output gamma RAM A/B/LUT programming offsets for each of four MPCC output gamma instances.

The paired `_BASE_IDX` macros in this chunk are part of the public contract. Values are predominantly `2` for DPP display pipe blocks and `3` for MPC blocks. Consumers generally combine them with the corresponding offset macro, for example through local helper patterns equivalent to `BASE(regFOO_BASE_IDX) + regFOO`.

## Address Blocks

Visible address-block comments partition the macro stream:

- Lines 5188-5220: tail of the preceding DPP2 DSCL block; the block header is outside this chunk.
- Lines 5221-5724: `dce_dc_dpp2_dispdec_cm_dispdec`, base address `0xb58`, `regCM2_*`.
- Lines 5725-5740: `dce_dc_dpp2_dispdec_dpp_top_dispdec`, base address `0xb58`, `regDPP_TOP2_*`.
- Lines 5741-5762: `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x43e8`, `regDC_PERFMON13_*`.
- Lines 5763-5828: `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, base address `0x1104`, `regCNVC_CFG3_*`.
- Lines 5829-5840: `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, base address `0x1104`, `regCNVC_CUR3_*`.
- Lines 5841-5912: `dce_dc_dpp3_dispdec_dscl_dispdec`, base address `0x1104`, `regDSCL3_*`.
- Lines 5913-6416: `dce_dc_dpp3_dispdec_cm_dispdec`, base address `0x1104`, `regCM3_*`.
- Lines 6417-6432: `dce_dc_dpp3_dispdec_dpp_top_dispdec`, base address `0x1104`, `regDPP_TOP3_*`.
- Lines 6433-6454: `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, base address `0x4994`, `regDC_PERFMON14_*`.
- Lines 6455-6582: `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`, instance base addresses `0x0`, `0x80`, `0x100`, and `0x180`, `regMPCC[0-3]_*`.
- Lines 6583-6654: `dce_dc_mpc_mpc_cfg_dispdec`, base address `0x0`, MPC global/control/update-lock offsets.
- Lines 6655-6676: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, base address `0x1901c`, `regDC_PERFMON15_*`.
- Lines 6677-7396: `dce_dc_mpc_mpcc_ogam0_dispdec` through `dce_dc_mpc_mpcc_ogam3_dispdec`, base addresses `0x0`, `0x200`, `0x400`, and `0x600`, output gamma programming for four MPCC OGAM instances.
- Lines 7397-7538: `dce_dc_mpc_mpc_ocsc_dispdec`, base address `0x0`, MPC output mux, denorm clamp, and output CSC coefficient offsets.
- Lines 7539-7673: start of `dce_dc_mpc_mpc_rmu_dispdec`, base address `0x0`, RMU control and RMU0 shaper/3DLUT offsets, ending at `regMPC_RMU1_SHAPER_CONTROL`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time macro expansion:

1. A consumer includes this header along with the matching DCN 3.1.2 shift/mask header.
2. Consumer-side register tables or access helpers reference a symbolic `reg...` name.
3. Preprocessor expansion supplies the register offset and the corresponding base-index macro.
4. Register helper code combines base segment and offset to address hardware registers.

The ordering in the file is meaningful as a hardware block map, not as executable order. Repeated instance families, such as MPCC0-3 and MPCC_OGAM0-3, expose a regular offset stride pattern that higher-level code may rely on indirectly through generated register lists.

## State

No C storage or runtime state is declared. The state represented here is hardware-address metadata:

- Register offsets such as `0x0ff6`, `0x1110`, `0x0500`, and `0x06b9`.
- Base index selectors, mostly `2` for DPP segments and `3` for MPC segments.
- Instance identity encoded in macro names, such as `CM2` versus `CM3`, `MPCC0` through `MPCC3`, and `MPCC_OGAM0` through `MPCC_OGAM3`.
- Hardware feature groupings encoded by prefixes: color management, conversion, scaler, perfmon, multipipe composition, output gamma, output CSC, and RMU shaper/3DLUT.

Since these macros are constants, any wrong value becomes a runtime hardware access bug in consumers rather than a local failure in this header.

## Dependencies

This chunk depends on the broader generated register-header convention used by AMD GPU display code:

- It is included directly by DCN31 resource, IRQ, and DMUB code alongside `yellow_carp_offset.h` and `dcn/dcn_3_1_2_sh_mask.h`.
- It must match the shift/mask definitions in `dcn_3_1_2_sh_mask.h`; offsets alone are insufficient for field-level access.
- It depends on consumer helper macros such as `BASE(...)`, `REG_OFFSET_EXP(...)`, register table initializers, and low-level read/write wrappers to interpret `_BASE_IDX` values.
- It is parallel to neighboring ASIC offset headers for other DCN revisions, so shared macro names like `regCM2_CM_CONTROL`, `regMPCC0_MPCC_CONTROL`, and `regMPC_OUT0_CSC_MODE` may have revision-specific offsets.

No standard-library or kernel APIs are used directly in this range.

## Risks

- Offset/base-index mismatch risk: each register macro must stay paired with the correct `_BASE_IDX`; a wrong base index can redirect access to the wrong MMIO segment even if the offset value looks valid.
- Revision drift risk: this file shares many macro names with other DCN offset headers, but offsets differ across revisions. Accidentally including the wrong ASIC header can compile cleanly and fail only as incorrect hardware programming.
- Chunk-boundary risk: line 5188 starts after the DPP2 DSCL block header and line 7673 ends after only the first RMU1 macro. A merged report must join surrounding chunks before describing full DSCL2 or RMU1 coverage.
- Generated-file maintenance risk: manual edits to individual offsets can break regular instance stride patterns for MPCC, OGAM, OCSC, or RMU blocks.
- Testability risk: compile tests only validate macro existence. Functional validation requires register access paths or hardware/ASIC-specific tests that exercise display color, scaler, composition, perfmon, and RMU programming.

## Unresolved Cross-Chunk References

- The address-block header for the `regDSCL2_*` tail at lines 5188-5220 is above this chunk, along with earlier DSCL2 scaler definitions.
- Any file-level include guards, license text, generator comments, and earlier DCN 3.1.2 register blocks are outside this chunk.
- The `dce_dc_mpc_mpc_rmu_dispdec` block continues after line 7673 with `MPC_RMU1` shaper/LUT/3DLUT definitions and likely additional RMU instances or related registers.
- Field definitions for these offsets live in the matching `dcn_3_1_2_sh_mask.h` file and are not visible in this chunk.
- The actual register-list initializers that decide which of these macros are used for DPP, MPC, MPCC, OCSC, OGAM, and RMU programming are in AMD display source files outside this header.


### chunk_1225db0f57eb_0004 lines 7674-10252

# Chunk Research: chunk_1225db0f57eb_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 7674-10252

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register offset header segment. It defines preprocessor macros for MMIO register offsets and paired `_BASE_IDX` selector values. There are no C functions, structs, enums, executable statements, or local include directives in this span.

The chunk contains 1193 value macros and 1194 `_BASE_IDX` macros. The one extra base-index macro is because line 7674 is the `_BASE_IDX` half of `regMPC_RMU1_SHAPER_CONTROL`, whose value macro is immediately before the chunk at line 7673.

## APIs And Macro Surface

The exported API is entirely macro-based. Consumers include this header and pass names such as `regOTG0_OTG_H_TOTAL` or `regDP0_DP_LINK_CNTL` into AMD display register access tables/helpers. Each register usually appears as:

- `reg<block>_<register>`: a numeric register offset, typically hexadecimal.
- `reg<block>_<register>_BASE_IDX`: a register aperture/base selector used with the offset.

Macro families visible in this range:

- `MPC`: tail of RMU1 shaper/3DLUT programming, base index `3`, offsets around `0x06c3..0x0701` plus the starting `_BASE_IDX` for `regMPC_RMU1_SHAPER_CONTROL`.
- `ABM0` through `ABM3`: backlight/panel ambient-light and PWM registers, 60 value macros per instance, offsets `0x0e7a..0x0f79`, base index `2`.
- `DPG0` through `DPG3`: display pipe generator controls/status, 8 value macros per instance, base index `2`.
- `FMT0` through `FMT3`: output formatter clamp, bit-depth, dithering, CRC, and 4:2:2 controls, 13 value macros per instance, base index `2`.
- `OPPBUF0` through `OPPBUF3`: output pixel processor buffer controls, 4 value macros per instance, base index `2`.
- `OPP`: pipe controls, pipe CRC registers, top clock/ABM controls, 26 value macros total across pipe instances and top-level controls, base index `2`.
- `DSCRM0` through `DSCRM2`: DSC forward config single-register instances, base index `2`.
- `DC`: performance monitor 16 and 17 counter/control registers, base index `2`.
- `ODM0` through `ODM3`: OPTC input/global/mux controls, 8 value macros per instance, base index `2`.
- `OTG0` through `OTG3`: timing generator controls and status, 105 value macros per instance, base index `2`.
- `DWB`, `GSL`, `OPTC`, `ODM`: OPTC miscellaneous source select, clock, memory power, and spare registers, base index `2`.
- `HPD0` through `HPD4`: hot-plug-detect interrupt/status/filter controls, 5 value macros per instance, base index `2`.
- `DP0` and `DP1`: DisplayPort link, stream, MSA, secondary data packet, MST, debug, and GSP status registers, 78 value macros per instance, base index `2`.
- `DIG0` and partial `DIG1`: digital encoder front-end, HDMI, AFMT, TMDS, and version registers. `DIG0` has 52 value macros in this chunk; `DIG1` has 51 value macros because its final `FORCE_DIG_DISABLE` pair begins just after the chunk.

## Address Blocks

The chunk is organized by generated `addressBlock` comments. The main blocks are:

- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, with base addresses `0x0`, `0x104`, `0x208`, and `0x30c`.
- Per-pipe OPP blocks for `dpg`, `fmt`, `oppbuf`, `opp_pipe`, and `opp_pipe_crc` instances 0-3, with instance base strides `0x0`, `0x168`, `0x2d0`, and `0x438`.
- `dce_dc_opp_dscrm0_dispdec` through `dce_dc_opp_dscrm2_dispdec`, with small base offsets `0x0`, `0x4`, and `0x8`.
- `dce_dc_opp_opp_top_dispdec` and `dce_dc_opp_opp_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_optc_odm0_dispdec` through `dce_dc_optc_odm3_dispdec`, with base addresses `0x0`, `0x40`, `0x80`, and `0xc0`.
- `dce_dc_optc_otg0_dispdec` through `dce_dc_optc_otg3_dispdec`, with base addresses `0x0`, `0x200`, `0x400`, and `0x600`.
- `dce_dc_optc_optc_misc_dispdec` and `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`, with base addresses `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`.
- `dce_dc_dio_dp0_dispdec` and `dce_dc_dio_dp1_dispdec`, with base addresses `0x0` and `0x400`.
- `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dig1_dispdec`, with base addresses `0x0` and `0x400`.

## Control Flow

There is no runtime control flow. Compile-time behavior is simple textual substitution by the C preprocessor. Higher-level display code determines control flow by selecting macro names for a specific DCN version and hardware instance.

The only sequencing inside the chunk is declarative ordering:

- Register offset macros are paired with `_BASE_IDX` macros.
- Hardware instances are emitted in repeated address-block groups.
- Multi-instance blocks generally preserve instance stride and field ordering, making table-style use possible in companion headers or source files.

## State Model

The chunk does not own mutable software state. It describes hardware register state locations. Runtime state lives in the display engine hardware and in drivers that read/write these offsets.

Important state categories represented by these offsets include:

- MPC RMU1 shaper LUT, RAM region, and 3DLUT programming state.
- ABM ambient light, PWM, current target, debug, coefficient, backlight, and master-lock state.
- OPP pipeline control, CRC generation/results, formatter clamp/dither/bit-depth, buffer, and DSC forward configuration state.
- OPTC/ODM/OTG timing state including totals, blanks, syncs, vertical counts, triggers, stereo, CRC, vupdate/vready, memory power, source select, and performance counters.
- HPD interrupt/status/filter state for connector hot-plug handling.
- DP link/video stream/MSA/MST/secondary-data/debug/GSP state.
- DIG HDMI/audio/infoframe/generic-packet/AFMT/TMDS encoder state.

## Dependencies And Integration

This header is included by at least these AMD display components in this repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`

The macros in this chunk are expected to line up with companion mask/shift headers for DCN 3.1.2 and with register-list macros in the DCN 3.1 display code. Register access helpers likely combine `<offset, base_idx, mask, shift>` metadata to perform MMIO reads/writes.

The values also have cross-version parallels in neighboring generated headers such as `dcn_3_1_5_offset.h`, `dcn_3_1_6_offset.h`, `dcn_3_2_0_offset.h`, and later DCN families. Those headers should not be assumed interchangeable: some DP offsets differ across versions even when macro names match.

## Risks

- This is generated hardware contract data. A wrong value or `_BASE_IDX` can silently redirect MMIO access to the wrong register aperture.
- The chunk boundary splits register pairs: line 7674 contains `regMPC_RMU1_SHAPER_CONTROL_BASE_IDX` without the matching value macro, and line 10252 ends before `regDIG1_FORCE_DIG_DISABLE`. Chunk-level tools must preserve adjacent context when validating pairs.
- Repeated instance blocks invite copy/paste or generator drift. Instance stride consistency should be validated against the authoritative hardware register database, not inferred only from this file.
- Most macros use base index `2`, while MPC RMU1 uses base index `3`. Treating the whole chunk as one aperture would break MPC register accesses.
- `DIG0` and `DIG1` are parallel but not fully symmetrical inside this chunk because `DIG1_FORCE_DIG_DISABLE` is in the next chunk.
- Offset ordering is mostly monotonic within address blocks, but global order is grouped by hardware blocks rather than strictly sorted by numeric address. Consumers should not infer a contiguous register range from adjacent lines.

## Unresolved Cross-Chunk References

- Previous chunk: `regMPC_RMU1_SHAPER_CONTROL` at line 7673 pairs with `regMPC_RMU1_SHAPER_CONTROL_BASE_IDX` at line 7674 in this chunk.
- Previous chunk: the RMU0 shaper and 3DLUT block immediately precedes this range; whole-file research should compare RMU0 and RMU1 symmetry.
- Next chunk: `regDIG1_FORCE_DIG_DISABLE` and its `_BASE_IDX` at lines 10253-10254 complete the `DIG1` block started in this chunk.
- Next chunk: `dce_dc_dio_dp2_dispdec` starts at line 10257, so DP/DIG instance coverage continues beyond this chunk for additional link/encoder instances.
- Companion headers outside this chunk are needed to resolve bit fields, masks, shifts, register-list aggregation macros, and actual read/write helper usage.


### chunk_8a271dc69751_0005 lines 10253-12821

# Chunk Research: chunk_8a271dc69751_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 10253-12821

## Scope

This chunk is a generated AMD DCN 3.1.2 register-offset header slice. It contains preprocessor constants only: register offset macros and matching `_BASE_IDX` macros used by AMDGPU display code to address MMIO registers.

There are no functions, structs, enums, storage objects, branches, loops, or executable statements in this range. The visible API is a large set of `#define` symbols named by hardware block and register. The chunk contains 2,385 `#define reg...` lines: 1,193 register offset macros and 1,192 visible `_BASE_IDX` macros. Every visible `_BASE_IDX` value in this range is `2`.

The requested range starts at the tail of the `DIG1` block, covers complete `DP2`/`DIG2`, `DP3`/`DIG3`, and `DP4`/`DIG4` display output blocks, then AFMT/DME/VPG instances 0-4, AUX instances 0-4, I2C and DIO/DCIO global blocks, UNIPHY instances 1-4, PWRSEQ instances 0-1, DSC instances 0-1, and the beginning of DSC instance 2. It ends on the offset macro for `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL`; the matching `_BASE_IDX` and the rest of DSC2 are after the chunk.

## APIs And Data Defined

The exported API surface is the generated macro convention:

- `reg<REGISTER>` gives the register offset used by SOC15/DC register access helpers.
- `reg<REGISTER>_BASE_IDX` gives the register base selector paired with that offset.
- Address-block comments group related registers by generated hardware block and base address, but they are comments only.

Major register families visible in this chunk:

- Tail of `DIG1`: `regDIG1_FORCE_DIG_DISABLE` and its base index are visible, while the containing `dce_dc_dio_dig1_dispdec` block header and earlier DIG1 registers are before this chunk.
- `DP2`, `DP3`, and `DP4`: DisplayPort link and stream registers for link control, pixel format, MSA colorimetry/timing/VBID, video stream control, DPHY training/symbol/scrambler/CRC, fast training status, secondary packet controls, audio M/N, MST/MSE rate and slot allocation, HBR2 pattern controls, MSO, DSC, metadata transmission, ALPM, GSP8-GSP11, and double-buffer status.
- `DIG2`, `DIG3`, and `DIG4`: digital encoder/front-end registers for output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/GC/infoframe/generic packet registers, AFMT state, back-end enable/control, TMDS controls, version, and forced disable.
- `AFMT0` through `AFMT4`: audio format/infoframe registers including VBI packet control, audio packet controls, audio info, IEC 60958 channel-status words, audio CRC, ramp controls, AFMT status, source control, and memory power.
- `DME0` through `DME4` and `VPG0` through `VPG4`: dynamic metadata and video packet generator controls/data/status, generic packet access/data, GSP frame/immediate update, ISRC access/data, MPEG info, and memory power.
- `DP_AUX0` through `DP_AUX4`: AUX channel control, software control/status/data, arbitration, interrupt control, LS data/status, DPHY TX/RX controls/status, GTC sync controls/status, and AUX PHY wake control.
- `DC_I2C`: DDC/I2C control, arbitration, interrupt/status, DDC1-DDC5 speed/setup/status, transaction slots, data, EDID detect control, and read-request interrupt.
- `DIO` global registers: scratch registers, memory power control/status, clock/power management controls, soft reset, generic interrupt message/clear, link A-D controls, stream encoder source selection, AUX selection, embedded panel control, audio clock gating, and secure-display control.
- `DC_PERFMON18`: display I/O performance counter control/state/current value and high/low counter registers.
- `DCIO` and `DCIO_CHIP`: DCIO reference clock/debug, PHY/reference clock controls, GPIO and mask/data/enables, DDC pads, link encoder routing, DP alt mode, HPD selection, DPHY bypass/debug, and PHY I2C control.
- `DCIO_UNIPHY1` through `DCIO_UNIPHY4`: generated reserved UNIPHY macro-control register ranges. These are exposed as numbered reserved offsets and should be treated as hardware ABI data even though field semantics are not described here.
- `PWRSEQ0` and `PWRSEQ1`: panel power sequencing controls, state/debug/timer registers, GPIO controls, reference divider, BLON/PANELON controls, static screen and physical-layer control, I2C control, and memory power control.
- `DSC0` and `DSC1`: DSC controller (`DSCC`), DSC controller interface (`DSCCIF`), DSC top, and DSC-local perfmon registers. The DSCC blocks include config/status/interrupt, PPS config 0-22, memory power, squared/max error readbacks, rate-buffer fullness, rate-control-buffer fullness, and debug-bus rotate registers.
- Start of `DSC2`: visible through `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL` at line 12821; later DSCC2 registers and subblocks are outside the requested range.

The repeated instance offsets follow regular generated patterns. Examples include `regDP2_DP_LINK_CNTL` at `0x2308`, `regDP3_DP_LINK_CNTL` at `0x2408`, and `regDP4_DP_LINK_CNTL` at `0x2508`; similarly, AFMT/DME/VPG/DIG instance offsets advance by display-instance stride.

## Control Flow

There is no local runtime control flow or preprocessor conditional flow inside this range. The only ordering is generated register-map order:

1. Finish the already-open DIG1 block.
2. Define repeated DP/DIG instance blocks for display outputs 2-4.
3. Define AFMT, DME, and VPG instances 0-4.
4. Define AUX, I2C, DIO, DCIO, DCIO chip, and UNIPHY blocks.
5. Define panel power-sequencer blocks.
6. Define DSC0, DSC1, and the first part of DSC2.

Runtime control flow lives in consumers that include this header, select a DCN 3.1.2 register map, and pass these constants into register read/write helpers.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate C objects, take locks, call helpers, or touch hardware.

The constants indirectly affect display hardware state when consumer code uses them for MMIO access. Offsets in this chunk participate in:

- DP link bring-up, link training, stream enablement, MST/MSE allocation, DSC-over-DP configuration, secondary packet transmission, audio timing, and link diagnostics.
- HDMI/DVI-style DIG programming, including TMDS controls, HDMI packets, generic packets, audio packets, CRC/test pattern handling, and encoder disable/enable paths.
- AUX and DDC/I2C transactions used for EDID, DPCD, sink control, and hotplug-related flows.
- Global DIO/DCIO state, including clocks, resets, GPIO/DDC/HPD routing, PHY controls, and UNIPHY register access.
- Panel power sequencing and backlight/panel timing through PWRSEQ blocks.
- DSC compression setup, PPS register programming, DSC status/error readback, and DSC performance monitoring.

Because these are offset macros rather than field masks, correct operation also depends on matching field definitions in the companion shift/mask header. A correct field mask applied to the wrong offset is still a hardware programming bug.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h` supplies bit shift/mask definitions for registers whose offsets are declared here.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c` include `dcn/dcn_3_1_2_offset.h` directly.
- AMDGPU/DC register access macros depend on the `reg...` and `_BASE_IDX` pairing to form register descriptors and select the proper SOC15 base segment.
- SOC/IP base address data outside this header supplies the actual base selected by `_BASE_IDX`; this chunk only supplies per-register offsets and the numeric base index.
- Hardware register database generation is an external dependency. The source tree does not prove that a generated offset matches silicon documentation.

## Risks And Invariants

- This is hardware ABI metadata. Manual edits can compile cleanly while causing writes or reads to target the wrong register.
- The generated one-to-one pairing between `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` is a key invariant. This chunk has one visible boundary split at the end: `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL` appears without its `_BASE_IDX` because the pair continues on line 12822.
- All visible `_BASE_IDX` values are `2`. Changing an individual base index would redirect a register access to a different base segment even if the offset value were unchanged.
- Repeated DP/DIG/AFMT/DME/VPG/AUX/UNIPHY/DSC instance blocks are highly similar. Instance-number or stride mistakes are easy to miss in review and can route operations to the wrong encoder, AUX channel, PHY, packet generator, or DSC engine.
- Global DIO/DCIO registers are not isolated to one display pipe. Wrong offsets in clock, reset, GPIO, DDC, HPD, PHY, or routing controls could affect multiple outputs.
- AUX and I2C registers are used for sink discovery and link management. Incorrect offsets can break EDID/DPCD transactions, hotplug handling, or link training support.
- DSC PPS, rate-control, and error/status registers must remain synchronized with DSC programming code and the matching masks. Bad offsets can produce invalid compressed streams or misleading diagnostics.
- `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names do not describe field-level semantics. Their reserved naming increases the risk that consumers need undocumented hardware knowledge or companion masks to use them safely.
- Macro namespace is global after inclusion. Including incompatible ASIC-family offset headers in the same translation unit can cause duplicate definitions or accidental use of the wrong ASIC's offsets.

## Unresolved Cross-Chunk References

- The containing `dce_dc_dio_dig1_dispdec` block for `regDIG1_FORCE_DIG_DISABLE` begins before line 10253; earlier DIG1 HDMI/TMDS/DIG registers are outside this chunk.
- The first complete address-block comment inside the range is `dce_dc_dio_dp2_dispdec` at line 10257, so any block-level summary for the initial DIG1 tail needs the prior chunk.
- `regDSCC2_DSCC_RATE_CONTROL_BUFFER1_MAX_FULLNESS_LEVEL_BASE_IDX` is immediately after the requested range at line 12822, followed by the rest of the DSCC2 block, DSCCIF2, DSC_TOP2, DC_PERFMON21, and later HPO blocks.
- File-level context such as the include guard, license header, earlier register families, later register families, and final `#endif` are outside this chunk.
- Field widths, access semantics, write-one-clear behavior, status-only fields, and reserved-bit rules require `dcn_3_1_2_sh_mask.h` and hardware documentation.
- Actual sequencing, polling, delays, locking, and error handling for DP, HDMI/DIG, AUX/I2C, DCIO, PWRSEQ, and DSC programming live in consumer driver code, not in this offset-only header slice.


### chunk_0847bff1438f_0006 lines 12822-15089

# Chunk Research: chunk_0847bff1438f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, lines 12822-15089.

## Scope

This chunk is the final generated-style register offset section of the DCN 3.1.2 offset header. It contains only preprocessor constants and address-block comments; there are no functions, structs, enums, local variables, executable statements, or include directives in this range.

The range starts in the middle of the `dce_dc_dsc2_dispdec_dscc_dispdec` block: lines 12822-12828 finish the `regDSCC2_*` Display Stream Compression compressor offsets that began before this chunk. The range ends with `#endif` on line 15089, closing a header guard opened earlier in the file.

Within the requested range there are 1,950 `#define` lines: 1,509 register/index offset symbols plus 441 paired `_BASE_IDX` symbols for memory-mapped `reg*` entries.

## APIs And Macro Surface

The public surface is a set of C preprocessor register-address constants using two conventions:

- `reg...` macros define MMIO register offsets, usually followed by a matching `reg..._BASE_IDX` macro that selects the register base array/index used by AMD display register access helpers.
- `ix...` macros define indirect register indices. These appear for VGA and Azalia/HDA-style indexed blocks and do not have `_BASE_IDX` companions in this chunk.

Major macro groups visible in this chunk:

- DSC2 tail and DSC interface/top/perfmon blocks: `regDSCC2_*`, `regDSCCIF2_*`, `regDSC_TOP2_*`, and `regDC_PERFMON21_*` cover remaining DSC compressor rate-buffer/debug offsets, DSC interface config, top-level DSC control/debug, and DSC perf counters.
- HPO top, stream mapper, and perfmon blocks: `regHPO_TOP_*`, `regDP_STREAM_MAPPER_CONTROL0..3`, and `regDC_PERFMON22_*` define top-level high-performance output control and counters.
- HPO HDMI stream encoder 0 side blocks: `regAFMT5_*`, `regDME5_*`, and `regVPG5_*` cover audio formatter, data-mapper memory/control, and generic video packet generator registers.
- HPO DP stream encoders 0-3: repeated `regDP_STREAM_ENC{0..3}_*`, `regAPG{0..3}_*`, `regDME{6..9}_*`, `regVPG{6..9}_*`, and `regDP_SYM32_ENC{0..3}_*` blocks expose stream-clock/input/audio controls, audio packet generators, DME blocks, VPG packet controls, 32-symbol encoder video MSA/pixel-format/SDP/audio/metadata/CRC/debug registers.
- HPO DP link/PHY blocks: `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`, `regDP_DPHY_SYM320_*`, and `regDP_DPHY_SYM321_*` cover link encoder control and DP PHY 32-symbol training-pattern, DPCD, debug, FIFO, control-character, MST, SDP, and clock-ramp/FEC-related offsets.
- DCHVM and legacy VGA indexed blocks: `regDCHVM_*`, `ixSEQ*`, `ixCRT*`, `ixGRA*`, and `ixATTR*` define display HVM control/status and VGA sequencer/CRT/graphics/attribute register indices.
- Azalia endpoint/controller/root indirect blocks: `ixAZALIA_F0_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZ_F0_CODEC_*`, and CRC result index blocks define HDA codec, audio descriptor, sink information, and CRC result indices.
- Azalia stream and endpoint replicas: `ixAZF0STREAM0..15_*`, `ixAZF0ENDPOINT0..7_*`, and `ixAZF0INPUTENDPOINT0..7_*` repeat stream descriptor, output endpoint, and input endpoint codec/pin-control indices for multiple stream or endpoint instances.

Representative complete address blocks:

- `dce_dc_hpo_dp_sym32_enc0_dispdec`, lines 13059-13150, and matching encoders 1-3 at lines 13225-13316, 13391-13482, and 13557-13648: each has 88 defines for DP 32-symbol stream encoder control, video MSA, SDP, audio, metadata, CRC, double-buffer, debug, and FIFO-register offsets.
- `dce_dc_hpo_dp_dphy_sym320_dispdec`, lines 13657-13736, and `dce_dc_hpo_dp_dphy_sym321_dispdec`, lines 13745-13824: each has 76 defines for PHY/link training, DPCD, debug, FIFO, control-symbol, MST, SDP, clock-ramp, and FEC-ready offsets.
- `azf0endpoint0_endpointind` through `azf0endpoint7_endpointind`, lines 14273-14872: each endpoint has 71 indirect codec indices for converter parameters, converter controls, pin controls, unsolicited response, channel allocation, ELD/data island packet fields, AC timing, LPIB snapshot/status, and DP audio controls.
- `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`, lines 14873-15086: each input endpoint has 23 indirect codec and input pin-control indices.

## Control Flow

There is no direct software control flow. These definitions are compile-time constants consumed by driver code that performs register reads and writes through DCN register accessor macros and indirect-indexed register mechanisms.

The indirect control implications are hardware-oriented:

- Display stream setup code can select HPO stream mapping, route DP stream encoder inputs, program DP MSA/pixel format/SDP metadata/audio packets, and control APG/DME/VPG sideband packet generation by using these offsets.
- DP link-training and PHY code can address training-pattern, DPCD, FIFO, MST, FEC, and clock-ramp registers for the two visible HPO DP link/PHY instances.
- Audio code can traverse HDA/Azalia codec nodes, stream indices, endpoint pins, ELD/data-island packet state, CRC results, and LPIB snapshots using the `ix...` indirect index constants.
- Perfmon consumers can program counter control/state/value registers for DSC and HPO perfmon blocks.

Any sequencing, locking, polling, or read-modify-write behavior is outside this header. This chunk only supplies numeric addresses and indices.

## State Modeled By The Macros

The chunk models hardware register-address state rather than C runtime state. Important hardware state categories include:

- DSC state: remaining DSCC2 rate-control buffer fullness thresholds, debug-bus rotation, DSCCIF config, DSC top-level control/debug, and DSC perf counter values.
- HPO display state: HPO clock/hardware control, DP stream mapper controls, DP stream encoder clock/input/audio state, FIFO status/control, video MSA and pixel-format programming, horizontal blanking, SDP/GSP controls, audio SDP controls, metadata packet controls, CRC, debug, and double-buffer controls.
- Packet/audio sideband state: HDMI AFMT audio/infoframe/CRC/ramp/status controls; DP APG packet/audio CRC/status/memory power; DME memory/control; VPG generic packet, ISRC, MPEG, and memory-power controls.
- DP link and PHY state: link encoder controls, PHY pattern/DPCD/debug/FIFO/control-character/MST/SDP/FEC-ready and stream-clock ramp controls.
- DCHVM and VGA indexed state: display HVM control/status and legacy VGA sequencer, CRT, graphics, and attribute indices.
- Azalia/HDA audio state: codec root/function parameters, audio descriptors, sink information, stream buffer/cyclic-position registers, endpoint converter and pin controls, ELD/data island packet contents, DP audio control, CRC results, and input endpoint pin sensing/status.

## Dependencies

Useful interpretation depends on adjacent and companion headers:

- Bit masks and field shifts for these offsets are not in this offset header; they are expected in companion DCN 3.1.2 mask/shift headers.
- Higher-level register lists and access macros in AMD DC code use the `reg...` and `_BASE_IDX` pairs to bind these raw offsets to instance tables and register-access helpers.
- The `ix...` constants require the relevant indirect register access path for VGA/Azalia blocks; they are indices, not normal MMIO offsets.
- Address-block comments and base addresses are generated metadata. For `reg*` entries, the exported numeric offset and `_BASE_IDX` are the C-visible API, while the human-readable base address comments help validate instance grouping.
- The header guard opening and earlier macro families are outside this chunk; line 15089 only shows the final closing `#endif`.

## Risks And Edge Cases

- Manual edits are high risk because this is generated address data. A single incorrect hex offset, suffix, or `_BASE_IDX` can make driver code program the wrong hardware register.
- The first visible `regDSCC2_*` entries are a continuation from the previous chunk. Treating this range as a complete DSCC2 block would omit earlier PPS/error/rate-buffer offsets.
- Repeated encoder and endpoint blocks are structurally similar but use different suffixes and offset ranges. Copy/paste or generation mismatches between `ENC0..3`, `APG0..3`, `VPG5..9`, `DME5..9`, `AZF0STREAM0..15`, and `AZF0ENDPOINT0..7` would be easy to miss in review.
- `reg*` and `ix*` constants are not interchangeable. Using an indirect `ixAZ...` or VGA index with a direct MMIO accessor, or using a `reg...` offset through an indirect accessor, would target the wrong address space.
- `_BASE_IDX` values vary: many HPO top/HDMI-side blocks use base index `3`, while many DP stream/SYM32/link blocks use base index `2`. Consumers must preserve these base indices when constructing register tables.
- Several blocks expose status/debug/CRC/FIFO registers alongside control registers. Driver code must know from mask/shift documentation and hardware specs which offsets are read-only, write-one-to-clear, latched, or double-buffered; this chunk does not encode access semantics.
- The final `#endif` is part of the file structure. Any generated split/merge process must avoid duplicating or dropping the guard terminator.

## Unresolved Cross-Chunk References

- Lines before 12822 contain the start of the `dce_dc_dsc2_dispdec_dscc_dispdec` block. This chunk only includes the final DSCC2 fullness/debug entries from that block.
- Field-level definitions for all registers named here are outside this chunk, likely in DCN 3.1.2 mask/shift companion headers.
- Driver call sites that consume these constants are outside this header. The exact accessors, instance mapping, and sequencing for HPO, DSC, DP, VGA, and Azalia programming remain unresolved here.
- Any `reg*` blocks earlier in the file that correspond to non-HPO encoders, additional DSC instances, or other DCN units are outside the requested range and are needed for a full per-file map.
- The opening header guard and generated-file provenance comments are outside this chunk; this range only confirms that the file closes at line 15089.

