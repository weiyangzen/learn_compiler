# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3905e9c0548a_0001: lines 1-2653
- chunk_39901e6aa5eb_0002: lines 2654-5193
- chunk_fad3f21720ce_0003: lines 5194-7670
- chunk_2f5908e16eb3_0004: lines 7671-10258
- chunk_b9c9745e6cb5_0005: lines 10259-12839
- chunk_ff017353a76f_0006: lines 12840-15485

## Synthesized Findings

### chunk_3905e9c0548a_0001 lines 1-2653

# Chunk Research: chunk_3905e9c0548a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 1-2653

## Scope

This chunk is the opening slice of the generated DCN 3.6.0 register-offset header. It contains the AMD MIT license, opens the `_dcn_3_6_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for display-core register offsets plus companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia controller and endpoint aliases, DCCG clocking, DC perfmon blocks, DMU/DMCUB, display writeback, MCIF/MMHUBBUB, HDA streams and codec endpoint windows, DCHUBBUB/SDPIF/return-path/VM request registers, and HUBP0 plus the beginning of HUBP1. The chunk ends after `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK_BASE_IDX`; the next source lines continue the same `dce_dc_dcbubp1_dispdec_hubp_dispdec` block with `regHUBP1_HUBP_MEASURE_WIN_CTRL_DPPCLK` and related symbols.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regDCHUBBUB_GLOBAL_TIMER_CNTL`, `regHUBP0_DCHUBP_CNTL`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- `reg<REGISTER>` constants hold generated register offsets. `reg<REGISTER>_BASE_IDX` constants select the base segment used by token-pasting register construction macros.
- Lines 1-2653 contain 2,367 `#define` directives: one include-guard define plus 1,183 offset-style register macros and 1,183 visible `*_BASE_IDX` macros.
- Base-index values visible in this chunk are `0`, `1`, `2`, and `3`. Most DC display blocks use base index `2`; early HDA/Azalia aliases at base address `0x1300000` use base index `3`; some Azalia alias windows use `0` or `1`; DCCG clocking uses both `1` and `2` depending on the generated register group.
- Several register names intentionally share offsets. Examples include HDA command/status views such as `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` at `0x4b7000`, CORB/RIRB fields sharing controller offsets, and endpoint aliases mapped onto immediate command interface registers.

Major visible register families include:

- HDA/Azalia controller aliases: global capability/control/status, CORB/RIRB pointers, immediate command/response registers, DMA position registers, wall-clock aliases, endpoint command windows, stream index/data pairs 0-15, codec root parameters, endpoint/input-endpoint index/data pairs 0-7, CRC controls, audio DTO, and Azalia memory power controls.
- DCCG clocking: DISPCLK/DPPCLK/DSCCLK/DTBCLK DTO controls, DP DTO phase/modulo registers, PHY pixel-rate resync, HDMI and symbol-clock controls, gate-disable registers, soft reset, VSYNC latch/counter registers, audio DTO source/phase/module registers, and DCCG perfmon blocks 0 and 1.
- DMU/DMCUB and power control: FGSEC/RBBMIF controls, DMU perfmon, interrupt handling controller registers, misc clock/power controls, DC power-gating domain config/status registers, DMCUB memory regions, code windows, interrupts, inbox/outbox, scratch registers, timers, GPINT, security/memory controls, and fault/status addresses.
- Display writeback and MMHUBBUB/MCIF: DWB top and DWBCP registers, MCIF writeback buffer manager controls/status, buffer addresses/sizes/resolutions, arbitration, watermarks, warmup, VMID/security, memory power/clock/reset, and MMHUBBUB perfmon block 4.
- DCHUBBUB and VM: arbitration/watermark controls for A-D watermark sets, host VM and MALL controls, global timer, surface-check addresses, VTG controls, soft reset/clock/status/timeout registers, SDPIF aperture and security controls, return-path DCC/CRC/compbuf/debug registers, and VM context page-table groups.
- HUBP instance 0: HUBP0 surface/viewport/request-size/control/clock/MALL/debug registers, HUBPREQ0 surface pitch/address/meta/flip/in-use/TTU/QoS/VM aperture/prefetch/vblank/flip/nominal delivery registers, HUBPRET0 read-line and interrupt registers, cursor0 registers, and HUBP perfmon block 7.
- HUBP instance 1 start: the chunk includes the first part of the HUBP1 hubp register group through `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. These constants are consumed through macro expansion by DCN 3.6 source files.

The typical consuming flow is:

1. A DCN 3.6 implementation file includes `dcn_3_6_0_offset.h` with the matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste a symbolic register name into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros compute an address with patterns such as `BASE(reg<name>_BASE_IDX) + reg<name>`, where `BASE` resolves through `ctx->dcn_reg_offsets`.
4. The computed addresses are stored in per-block register tables or used by MMIO helper paths.

This chunk affects runtime behavior indirectly. A wrong value can route later display initialization, DMUB service setup, interrupt configuration, memory hub programming, surface/VM setup, cursor programming, audio setup, or performance-counter access to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes display clocks and DTOs, DMU/DMCUB firmware and mailbox state, DC power-gating controls, DWB/MCIF buffers, MMHUBBUB warmup and power controls, Azalia audio, DCHUBBUB arbitration and VM translation, HUBP surface addresses and flip state, cursor state, and DC performance counters.
- The `*_BASE_IDX` values are part of the address contract. Reusing the right offset with the wrong base index can still compile while targeting a different register aperture.
- Naming is part of the API: token-pasting consumers depend on exact `reg` prefix, block prefix, instance number, register name, and `_BASE_IDX` suffix.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and uses helper macros such as `SR`, `SRI`, `SRI_ARR`, and `SRII` to initialize DCN 3.6 register tables from `ctx->dcn_reg_offsets`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and builds DMUB register offsets with `REG_OFFSET_EXP(reg_name)`, using `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header for interrupt register construction, including HUBPREQ page-flip registers and DMCUB outbox interrupt registers.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk only supplies offsets and base selectors, not field masks or shifts.
- Absolute MMIO address construction depends on `ctx->dcn_reg_offsets`, local `BASE(...)` helpers, and AMD display register helpers from surrounding DC/DMUB infrastructure.
- Neighbor DCN offset headers provide comparison points, but this file is the DCN 3.6.0 register contract used by the visible DCN 3.6 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for token-pasting users. This particular chunk has balanced visible register offset/base pairs, but the final address block itself continues into the next chunk.
- Duplicate offsets are not automatically defects. HDA/Azalia command, status, and endpoint views intentionally alias multiple symbolic names onto the same offset.
- Instance prefixes encode hardware topology. Confusing `AZCONTROLLER0` with `AZCONTROLLER1`, stream or endpoint numbers, `DC_PERFMON` instances, VM context numbers, `HUBP0` with `HUBP1`, or `HUBP` with `HUBPREQ` can compile but address the wrong unit.
- Some address blocks have nonzero generated base addresses such as `0x1300000`, `0xca20`, `0xd48`, `0xde8`, `0x1534`, and `0x1a74`; these comments help identify generated block placement but do not replace the `*_BASE_IDX` selector used by code.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2653 are not a standalone complete header.
- Manual edits are high risk because this is a generated register map. Regeneration from the authoritative ASIC register database is safer unless a hardware erratum explicitly requires a local override.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_6_0_offset.h` after line 2653 contains the rest of the HUBP1 hubp block, HUBPREQ1/HUBPRET1/cursor/perfmon blocks, later HUBP instances, additional display blocks, and the closing `#endif`.
- Field-level meaning for visible registers requires `dcn_3_6_0_sh_mask.h`, which is outside this chunk.
- Absolute addresses cannot be resolved from this chunk alone because the base segment table in `ctx->dcn_reg_offsets` and each consumer's `BASE(...)` context are external.
- Runtime behavior is implemented outside this header in DCN resource, DMUB, IRQ, HUBP, DCHUBBUB, DCCG, DMCUB, writeback, audio, VM, and register-helper code.
- The generator or hardware register database that explains gaps, aliases, base-index choices, and block ordering is not present in this source chunk.


### chunk_39901e6aa5eb_0002 lines 2654-5193

# Chunk Research: chunk_39901e6aa5eb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 2654-5193

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register-offset header. It contains only C preprocessor register constants: each visible offset macro is paired with a `*_BASE_IDX` macro, and every `*_BASE_IDX` value in this range is `2`.

The range starts inside the preceding HUBP1 address block with the final HUBP1 measurement/MALL status definitions. It then covers HUBPREQ/HUBPRET/cursor/perfmon blocks for HUBP instances 1-3, followed by DPP display-pipe blocks for instances 0-3. The chunk ends inside the DPP3 perfmon block after `regDC_PERFMON14_PERFMON_HI_BASE_IDX`; `regDC_PERFMON14_PERFMON_LOW` and its base index are on the next lines outside this chunk.

## APIs And Data Defined

- The API surface is 2,388 `#define` directives: 1,194 register-offset macros and 1,194 matching `*_BASE_IDX` macros.
- Register macros use generated names beginning with `reg`, for example `regHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, `regCURSOR0_2_CURSOR_POSITION`, `regDSCL1_SCL_HORZ_FILTER_SCALE_RATIO`, and `regCM3_CM_GAMCOR_RAMB_REGION_32_33`.
- Offset macros provide the register offset value. Companion `*_BASE_IDX` macros select a base segment used by token-pasting register-table builders. In this chunk the selected segment is consistently `2`.
- Visible HUBP/HUBPREQ/HUBPRET families include surface pitch, VMID, primary/secondary luma/chroma/meta surface addresses, surface control, flip control, flip interrupt, in-use and earliest-in-use addresses, TTU/QoS controls, VM aperture/TLB controls, prefetch, VBLANK/FLIP/NOM timing parameters, delivery, cursor settings, memory-power controls, p-state force, read-line controls, and status registers.
- Visible cursor families define cursor control, cursor surface address high/low, size, position, hot spot, stereo control, destination offset, memory-power controls, DMDATA address/control/QoS/status, and software DMDATA registers.
- Visible DC perfmon families define standard perf-counter control/state and perfmon high/low/current-value registers for HUBP perfmon instances 8-10 and DPP perfmon instances 11-14.
- Visible DPP pipe families define CNVC configuration and cursor color controls, DSCL scaler/line-buffer/output-buffer controls, CM color-management matrices and gamma-correction LUT/RAM controls, DPP CRC values, and DPP top control/reset/host-read controls for DPP0-DPP3.

Major address-block boundaries visible in this range:

- Lines 2660-2915: tail of HUBP1 plus `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8`.
- Lines 2918-3223: `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9`.
- Lines 3226-3531: `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10`.
- Lines 3534-3947: DPP0 `CNVC_CFG`, `CNVC_CUR`, `DSCL`, `CM`, `DPP_TOP`, and `DC_PERFMON11`.
- Lines 3950-4363: DPP1 equivalent blocks and `DC_PERFMON12`.
- Lines 4366-4779: DPP2 equivalent blocks and `DC_PERFMON13`.
- Lines 4782-5193: DPP3 equivalent blocks through the partial `DC_PERFMON14` block.

## Control Flow

There is no executable control flow in this chunk. It is compile-time register-map data.

The effective control path is indirect:

1. DCN 3.6 code includes this offset header with `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helpers compute an MMIO address as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The resulting addresses populate resource, IRQ, DMUB, HUBP, DSCL, CM, cursor, and perfmon register tables.

Because these macros are consumed through token pasting, their spelling and instance numbering are part of the API contract even though no C symbols or functions are declared here.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes by itself.
- The constants are compile-time data that determine which hardware registers later MMIO operations access.
- Hardware state indirectly addressed through these definitions includes HUBP surface/metadata addresses, VM and TLB configuration, flip and prefetch timing, cursor plane state, DMDATA state, memory-power state, clock measurement/MALL status, scaler and line-buffer state, color-management matrices/LUTs, DPP CRC/debug state, and DC performance counters.
- The repeated instance layout is a state-mapping invariant: corresponding blocks for instances 1, 2, and 3, or DPP instances 0-3, must remain aligned with their hardware pipe number.
- The `*_BASE_IDX` value is as important as the numeric offset. A correct offset paired with the wrong base index would direct access into the wrong register aperture.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and constructs register-table entries with macros such as `BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name` and `BASE(reg ## block ## id ## _ ## reg_name ## _BASE_IDX) + reg ## block ## id ## _ ## reg_name`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and uses `REG_OFFSET_EXP(reg_name)` to populate DMUB DCN register offsets from `reg<name>` and `reg<name>_BASE_IDX`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header and uses `SRI`/`SRI_DMUB` style macros to build IRQ register addresses from generated offset/base-index pairs.
- The field-level companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk defines offsets and base selectors only, not masks or shifts.
- Absolute address construction depends on runtime/SoC base data exposed as `ctx->dcn_reg_offsets[seg]` through local `BASE_INNER`/`BASE` macros.
- Higher-level behavior depends on AMD display subsystem code that owns HUBP, HUBPREQ/HUBPRET, cursor, DPP CNVC, DSCL, CM, perfmon, IRQ, and DMUB programming. This header supplies register addresses to those implementations.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect offset or base index can compile cleanly while redirecting MMIO to the wrong register.
- Offset/base-index pairs are expected to stay synchronized. This chunk has exact visible pairing internally, but it begins and ends inside larger address-block sequences.
- Instance suffixes are semantically significant. Confusing `HUBPREQ1`, `HUBPREQ2`, `HUBPREQ3`, `CNVC_CFG0`-`CNVC_CFG3`, `DSCL0`-`DSCL3`, `CM0`-`CM3`, or `DC_PERFMON8`-`DC_PERFMON14` would program the wrong display pipe or performance monitor.
- Similar repeated block layouts are not proof of interchangeable offsets. Each generated instance has distinct numeric offsets and sometimes distinct base-address comments.
- Gaps in the numeric offset sequence are visible and should not be normalized by hand; they likely reflect reserved or absent hardware registers.
- This is generated hardware contract data. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 2654 contain the start of the `dce_dc_dcbubp1_dispdec_hubp_dispdec` block. This chunk only sees its final `HUBP1_HUBP_MEASURE_WIN_CTRL_DPPCLK` and `HUBP1_HUBP_MALL_STATUS` pairs.
- Lines 5194-5195 contain the missing tail of the visible `DC_PERFMON14` block: `regDC_PERFMON14_PERFMON_LOW` and `regDC_PERFMON14_PERFMON_LOW_BASE_IDX`.
- Line 5198 starts the next major `dce_dc_mpc_mpcc0_dispdec` address block, outside this chunk.
- Field meanings, access widths, read/write permissions, and bit layouts require the matching `dcn_3_6_0_sh_mask.h` and hardware documentation; they are not present in this offset-only slice.
- The generator source that explains address-block ordering, reserved gaps, and base-index assignment is not visible in this chunk.


### chunk_fad3f21720ce_0003 lines 5194-7670

# Chunk Research: chunk_fad3f21720ce_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 5194-7670

## Scope

This chunk is a macro-only slice of the generated DCN 3.6.0 register offset header. It defines C preprocessor constants for hardware register offsets and their `_BASE_IDX` selectors; it contains no functions, types, structs, enums, storage, or executable statements.

The visible range starts with the final two macros for `DC_PERFMON14_PERFMON_LOW`, then covers MPC/MPCC register blocks for four MPCC instances, MPC configuration/perfmon/output color-space conversion, four repeated MPCC OGAM blocks, four repeated MPCC MCM blocks, two complete ABM instances, and the first offset macro of ABM2.

## APIs And Data Defined

- The public API surface is a set of `#define` constants. Each register normally appears as `reg<NAME>` for the register offset and `reg<NAME>_BASE_IDX` for the address base index.
- `regDC_PERFMON14_PERFMON_LOW` is a partial carry-in from the preceding DC perfmon block and uses base index `2`.
- `regMPCC0_*` through `regMPCC3_*` define the basic MPCC plane-composition controls for four instances: top/bottom input selection, OPP selection, MPCC control/state-machine control, update-lock selection, top/bottom gains, movable color-management location, background color components, memory power control, and status.
- `regMPC_*`, `regADR_*`, `regCFG_*`, and `regCUR_*` in the MPC configuration block define global MPC clock/reset/CRC/perfmon controls, bypass background colors, host-read/pending status, four sets of vertical-update lock registers, CRC results, and `MPC_DWB0_MUX`.
- `regDC_PERFMON15_*` defines a complete perfmon counter/control/status/readback block for the MPC perfmon address block.
- `regMPCC_OGAM0_*` through `regMPCC_OGAM3_*` define four repeated output-gamma/gamut-remap blocks. Each instance exposes OGAM control and LUT index/data/control registers, RAMA/RAMB start/slope/base/end/offset/region registers for RGB channels, and gamut-remap coefficient format, mode, and matrix coefficient registers.
- `regMPCC_MCM0_*` through `regMPCC_MCM3_*` define four repeated MPCC MCM blocks. Each instance exposes shaper control/offset/scale/LUT registers, shaper RAMA/RAMB region definitions, 3D LUT control/index/data/read-write/output-normalization registers, 1D LUT control/LUT/RAMA/RAMB definitions, and MCM memory power control.
- `regMPC_OUT0_*` through `regMPC_OUT3_*` define MPC output mux, denormalization control/clamp, output CSC coefficient format, CSC modes, and A/B matrix coefficient registers for four outputs.
- `regABM0_*` and `regABM1_*` define two complete adaptive backlight management blocks: BL1 PWM ambient/user/target/current/final/minimum duty controls, ABM control and lock registers, ACE slope/threshold/misc controls, histogram/luma statistic controls and status, 24 histogram result registers, and backlight master lock.
- The chunk ends immediately after `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL`; the matching `_BASE_IDX` and the rest of ABM2 are outside this chunk.

## Control Flow

There is no C control flow in this range. Inclusion of the header only makes symbolic register offsets available to code compiled later.

The implied runtime control flow belongs to driver consumers that combine these offsets with AMDGPU/DC register access helpers. Those consumers can program MPCC composition routing, MPC update locks and CRC/perfmon collection, OGAM and MCM LUT loading, output CSC programming, and ABM/PWM backlight behavior by reading or writing the corresponding MMIO registers.

Several register families imply multi-step programming sequences outside this chunk:

- LUT programming uses index/data/control style registers for OGAM, MCM shaper, MCM 1D LUT, and MCM 3D LUT paths.
- Matrix programming uses coefficient-format/mode registers followed by coefficient register writes.
- Update-lock registers group address, configuration, and cursor vertical-update synchronization for sets 0-3.
- ABM programming combines PWM duty targets, ACE parameters, luma/histogram collection controls, histogram readback registers, and lock registers.

## State And Data Effects

- The chunk itself has no mutable C state and no side effects beyond defining macros during preprocessing.
- The macros describe mutable display hardware state. Writes through these offsets can alter MPCC layer selection/blending, OPP routing, background color, MPC reset/clock/CRC/perfmon state, output muxing, denormalization clamps, CSC matrices, gamma/gamut LUT contents, 3D/1D LUT contents, MCM/MPCC memory power, and ABM/PWM backlight policy.
- Status/readback-like registers include MPCC status, MPC pending status, CRC results, perfmon counter values, MCM/OGAM LUT read data paths, ABM current/final duty values, luma statistics, histogram results, and histogram/luma read progress.
- Most visible `_BASE_IDX` values are `3`, tying these offsets to the DC display register base used by the generated register access tables. The only visible exception in this chunk is the incoming `DC_PERFMON14_PERFMON_LOW_BASE_IDX`, which is `2` and belongs to a previous address block.

## Dependencies

- This header is guarded by the include guard opened earlier in the file and depends on consumers including it in C translation units or other generated register headers.
- It is normally paired with DCN 3.6.0 shift/mask headers that define bitfields for these register names. This offset header alone gives register addresses, not field layout.
- Consumers depend on AMDGPU/DC register accessor infrastructure that interprets `reg...` and `reg..._BASE_IDX` macros when building register lists or issuing MMIO reads/writes.
- The address-block comments are generated metadata and document hardware grouping: `dce_dc_mpc_*` for MPC/MPCC/OGAM/MCM/OCSC blocks and `dce_dc_opp_abm*` for output-pipe ABM blocks.
- Repeated instance blocks depend on strict offset spacing: MPCC basic blocks are repeated for instances 0-3, OGAM instances have separate base addresses `0x0`, `0x178`, `0x2f0`, `0x468`, MCM instances use `0x0`, `0x240`, `0x480`, `0x6c0`, and ABM instances begin at `0x0`, `0x104`, and `0x208`.

## Risks And Invariants

- Macro names are the ABI for generated and hand-written driver code. Renaming, removing, or changing capitalization will break consumers even though this file has no executable logic.
- Offset and base-index pairs must stay aligned. A correct offset with the wrong `_BASE_IDX`, or the reverse, can direct MMIO access to the wrong register aperture.
- The chunk has partial boundaries. `DC_PERFMON14` is incomplete at the start, and `ABM2` begins at the final line without its base-index macro or following register family.
- Repeated instance families are easy to corrupt with copy/paste mistakes. Instance suffixes, address increments, and register-order consistency across MPCC0-3, OGAM0-3, MCM0-3, MPC_OUT0-3, and ABM0-1 are important invariants.
- LUT, CSC, gamma, gamut, and ABM registers are often programmed in ordered sequences. This chunk does not encode ordering or locking rules, so consumers must preserve sequencing required by the display hardware.
- Memory power control macros (`MPCC*_MPCC_MEM_PWR_CTRL`, `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL`) and reset/clock macros (`MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`) are high-impact: incorrect writes can disable blocks used by active display pipes.
- Register gaps are intentional. The visible offsets are not always contiguous, so code must use the generated constants rather than deriving addresses by arithmetic unless the hardware block explicitly supports it.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON14` block is before line 5194; only `PERFMON_LOW` is visible here.
- The full ABM2 block starts at line 7668 and continues after line 7670; this chunk only includes its address-block comment, base address comment, and first register offset.
- Bitfield masks/shifts for every register are in companion `*_sh_mask.h` files and are not visible in this offset-only chunk.
- Actual call sites that use these offsets to program DCN 3.6.0 hardware are outside this file range.
- Hardware sequencing requirements for update locks, LUT loads, CSC updates, perfmon reads, memory power transitions, and ABM histogram/backlight operations must be resolved from surrounding driver code or AMD register specifications.


### chunk_2f5908e16eb3_0004 lines 7671-10258

# Chunk Research: chunk_2f5908e16eb3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 7671-10258

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register-offset header. It contains C preprocessor constants for AMD display-core MMIO register offsets and their matching `*_BASE_IDX` segment selectors.

The range is data-only header content. It has no functions, structs, enums, inline helpers, or executable statements. It starts inside the `dce_dc_opp_abm2_dispdec` address block with the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL_BASE_IDX` half of a pair whose offset is just before the requested range, then covers full OPP/OPTC/DIO groups, and ends inside the `dce_dc_dio_dp2_dispdec` block at `regDP2_DP_DPHY_CRC_RESULT2`.

Visible address-block coverage includes:

- Tail of ABM instance 2 and complete ABM instance 3: PWM ambient/user/target/current/final/minimum duty controls, ABM control, adaptive contrast enhancement thresholds/slopes, histogram/luma statistics, and backlight master lock.
- OPP instance groups 0-3: display pattern generator `regDPG*`, formatter `regFMT*`, output buffer `regOPPBUF*`, OPP pipe, OPP pipe CRC, DSC remap `regDSCRM*`, OPP top, and OPP perfmon registers.
- OPTC/ODM groups: ODM input blocks `regODM0_*` through `regODM3_*`, OTG timing-generator blocks `regOTG0_*` through `regOTG3_*`, OTG CRC32 blocks 0-3, OPTC miscellaneous clock/GSL/ODM memory-power controls, and OPTC perfmon registers.
- DIO groups: HPD hotplug blocks `regHPD0_*` through `regHPD4_*`, complete DisplayPort/DIG encoder blocks for DP0/DIG0 and DP1/DIG1, and the beginning of DP2.

## APIs And Data Defined

- The visible API surface is 2,384 `#define` lines: 1,192 register-offset macros and 1,192 `*_BASE_IDX` macros.
- 1,072 visible `*_BASE_IDX` macros have value `2`, covering OPP, OPTC, HPD, DP, and DIG display register segments. 120 visible `*_BASE_IDX` macros have value `3`, covering ABM2/ABM3.
- Register macros use the generated `reg<block><instance>_<REGISTER>` naming convention. Examples include `regABM3_BL1_PWM_USER_LEVEL 0x0f3e`, `regFMT0_FMT_CONTROL 0x1840`, `regODM0_OPTC_DATA_SOURCE_SELECT 0x1aca`, `regOTG0_OTG_H_TOTAL 0x1b2a`, `regHPD0_DC_HPD_INT_STATUS 0x2080`, `regDP0_DP_LINK_CNTL 0x2108`, and `regDIG0_DIG_FE_CNTL 0x215f`.
- Complete repeated families have regular visible instance groupings:
  - OPP DPG/FMT/OPPBUF/OPP pipe/CRC families appear for instances 0-3, with base comments `0x0`, `0x168`, `0x2d0`, and `0x438`.
  - DSCRM instances 0-3 use base comments `0x0`, `0x4`, `0x8`, and `0xc`.
  - ODM input instances 0-3 use base comments `0x0`, `0x40`, `0x80`, and `0xc0`.
  - OTG instances 0-3 use base comments `0x0`, `0x200`, `0x400`, and `0x600`.
  - OTG CRC32 instances 0-3 use base comments `0x0`, `0x50`, `0xa0`, and `0xf0`.
  - HPD instances 0-4 use base comments `0x0`, `0x20`, `0x40`, `0x60`, and `0x80`.
  - DP/DIG instances start with DP0/DIG0 at base `0x0`, DP1/DIG1 at base `0x490`, and DP2 at base `0x920`.
- OTG macros cover timing totals and blank/sync windows, dynamic refresh rate controls, trigger/manual controls, update locks, master enable, interrupt positions, vertical/horizontal counts, CRC windows/results, static screen state, stereo/3D structure, GSL/global sync, DTO constants, DSC start position, pipe update status, and spare registers.
- DP macros cover link control, pixel format, MSA colorimetry/timing/VBID, stream enable, DPHY training/scrambling/CRC/fast training, secondary-data packets, audio M/N, MST/MSE scheduling, HBR2 patterns, MSO, DSC, ALPM, GSP packets, AUX-less ALPM, and stream/link symbol counters.
- DIG macros cover frontend/backend control, clock and enable control, output CRC, test/random patterns, FIFO, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GC/DB controls, AFMT, TMDS controls, stereo sync selection, data-balance controls, and DIG version.

## Control Flow

There is no runtime control flow in this chunk. These definitions are consumed by C code through macro token pasting and compile-time register-table construction.

The typical consuming flow visible in DCN 3.6 code is:

1. A DCN 3.6 implementation includes `dcn_3_6_0_offset.h` and the matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX` tokens.
3. Helper macros such as `BASE(...)`, `SR(...)`, `SRI(...)`, `SR_ARR(...)`, or `REG_OFFSET_EXP(...)` combine `ctx->dcn_reg_offsets[reg*_BASE_IDX]` with the generated offset value.
4. The resolved absolute register address is stored in a block-specific register table or passed to generic MMIO read/write/update helpers.

This chunk therefore changes behavior only indirectly. A wrong offset or base index would send later ABM, OPP, OPTC, HPD, DP, or DIG register access to the wrong hardware address, affecting backlight/ABM behavior, output formatting, timing generation, hotplug handling, DisplayPort link training, HDMI/TMDS packet generation, CRC capture, or perfmon reads.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive absolute MMIO addresses.
- State affected by consumers includes ABM backlight/PWM state, ACE and histogram/luma sampling state, OPP formatter/output-buffer/pattern/CRC state, ODM input selection and memory configuration, OTG timing and update-lock state, HPD interrupt/filter state, DisplayPort stream/link-training state, HDMI/TMDS packet and audio clock-regeneration state, DSC/MSO/ALPM controls, and OPTC/ODM memory-power status.
- The repeated instance prefixes are semantically significant. For example, `regDP1_DP_LINK_CNTL` and `regDP2_DP_LINK_CNTL` name the same logical register in different link instances, not aliases.
- The paired `*_BASE_IDX` macros are part of the address contract. Consumers often construct the paired name mechanically, so offset/base-index pairs must stay synchronized even where the numeric base index is repeated across many registers.

## Dependencies

- Direct include users for this exact header are `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk supplies offsets and base indexes only, not bit shifts or masks.
- Absolute addresses depend on generated base-offset data in `ctx->dcn_reg_offsets[]` and local helper macros such as `BASE(seg)`, `SR(reg_name)`, `SRI(reg_name, block, id)`, `SR_ARR(reg_name, id)`, and `REG_OFFSET_EXP(reg_name)`.
- Register programming depends on the broader AMD display MMIO helper layer and block register-table initializers in resource, IRQ, DMUB, timing-generator, OPP, DIO, HPD, and link-encoder code.
- Neighbor DCN revision headers may contain similar names but represent separate ASIC register contracts and cannot be substituted blindly.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. Editing one numeric offset or one base index can silently retarget MMIO.
- Offset and base-index macros must remain paired for token-pasting consumers. This requested line range itself cuts across pair boundaries, but the complete file should preserve each pair.
- Instance numbering and repeated block shape must stay aligned. Many groups differ only by instance digit and address stride, so copy/paste or generator errors are hard to spot by visual inspection.
- Duplicate-looking logical names across instances are intentional. A duplicate-suffix checker must account for prefixes such as `OTG0`, `OTG1`, `DP0`, `DP1`, and `DIG0`, `DIG1`.
- Numeric gaps are normal in generated hardware maps. Missing offsets inside a sequence do not by themselves imply missing macros.
- Manual formatting must preserve the `reg` prefix, instance digit placement, and `_BASE_IDX` suffix because DCN code constructs these identifiers through preprocessor concatenation.
- The chunk is not a standalone C header fragment. It begins after the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL` offset macro and ends before the matching `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX` macro.

## Unresolved Cross-Chunk References

- Lines before 7671 contain the include guard, earlier generated register blocks, the `dce_dc_opp_abm2_dispdec` address-block comment/base address, and the `regABM2_BL1_PWM_AMBIENT_LIGHT_LEVEL` offset macro paired with the first visible line.
- Lines after 10258 contain `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX`, the rest of the DP2 block, later DIO/DIG/AUX/UNIPHY/RDPCS-related blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require the matching `dcn_3_6_0_sh_mask.h` definitions outside this chunk.
- The code that decides when to program each register is outside the chunk in DCN resource, IRQ, DMUB, timing-generator, OPP, DIO, HPD, and link-encoder implementation files.
- The generator or source database for the DCN 3.6.0 ASIC register map is not visible here, so the authoritative reason for offset gaps, instance strides, and block ordering remains external.


### chunk_b9c9745e6cb5_0005 lines 10259-12839

# Chunk Research: chunk_b9c9745e6cb5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 10259-12839

## Scope

This chunk is a generated AMD DCN 3.6.0 register-offset header slice. It contains only preprocessor `#define` constants for hardware register offsets and their matching `_BASE_IDX` selectors; there are no C functions, structs, variables, or executable statements in the requested range.

The range starts inside the `dce_dc_dio_dp2_dispdec` address block at the `_BASE_IDX` companion for `regDP2_DP_DPHY_CRC_RESULT2`, then covers DIO DIG/DP/audio/packet/AUX/I2C/misc blocks, DCIO and UNIPHY blocks, panel power sequencing, and DSC blocks. It ends inside the beginning of `dce_dc_dsc2_dispdec_dscc_dispdec` at `regDSCC2_DSCC_PPS_CONFIG4`, so both boundaries cut through macro/address-block continuity.

Within the requested lines there are 2,382 `#define` lines: 1,191 register-offset macros and 1,191 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `2`.

## APIs And Data Defined

- The tail of `regDP2_*` defines DisplayPort secondary-data, audio M/N readback, MSE/MST allocation, MSA timing, MSO, DSC, ALPM, GSP, stream/link symbol count, and related DP2 register offsets.
- `regDIG2_*`, `regDIG3_*`, and `regDIG4_*` define DIG front-end/back-end, output CRC, test pattern, FIFO, HDMI packet/control/status, ACR, AFMT link, TMDS, DIG version, and forced-disable offsets for DIG instances 2-4.
- `regDP3_*` and `regDP4_*` define complete DP link-encoder register families for link/video control, VID timing and M/N, DPHY training/scrambling/CRC/PRBS/8b10b, secondary packets, MSE/SAT/MST, MSA/MSO/DSC, ALPM, GSP, AUX-less ALPM, and stream/link symbol counters.
- `regAFMT0_*` through `regAFMT4_*` define audio formatter offsets for ACP/VBI/audio packet controls, audio info, IEC 60958 channel status, audio CRC, ramp control, status, infoframe control, interrupt status, audio source control, and AFMT memory power.
- `regDME0_*` through `regDME4_*` and `regVPG0_*` through `regVPG4_*` define DME control/memory control and video packet generator generic packet, GSP, ISRC, MPEG, status, and memory-power offsets.
- `regDP_AUX0_*` through `regDP_AUX4_*` define AUX-channel offsets for AUX control, software control/status/data, arbitration, interrupts, line-status data, DPHY TX/RX controls and status, GTC sync, and PHY wake control.
- DIO support blocks define DPIA mux controls (`regDIO_DPIA_MUX0_*` through `regDIO_DPIA_MUX3_*`), DOUT I2C/DDC controls (`regDC_I2C_*`), DIO scratch/status/memory-power/clock/power/link controls (`regDIO_*`), DIG stream mapper controls for DIG0-4, and `regDC_PERFMON18_*`.
- DCIO blocks define generic DC/DCIO controls, UNIPHY A-E link/channel crossbar offsets, pin straps, pattern generation, soft reset, GPIO/DDC/HPD/GENLK pad controls, AUX pad controls, `regAUXI2C_PAD_ALL_PWR_OK`, and large reserved register ranges for `regDCIO_UNIPHY1_*` through `regDCIO_UNIPHY4_*`.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` define panel power sequencing, GPIO power-sequence, backlight PWM, reference divider, register lock, and spare offsets.
- DSC-related blocks define complete DSCC0 and DSCC1 register sets, DSCCIF0/1 configs, DSC_TOP0/1 controls, DSC perfmon instances 19/20, and the start of DSCC2 through `DSCC_PPS_CONFIG4`.

These macros are the compile-time register-address API exposed by this header. AMD display code uses them with sibling mask/shift definitions and register access helpers to issue MMIO reads, writes, polls, and register-list initializers.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time control flow is limited to the file-level include guard outside the requested range.

Downstream control flow is indirect: display driver code includes this header, expands a `reg...` name into a numeric register offset, pairs it with the corresponding `reg..._BASE_IDX`, and passes both to AMD DC register access macros or table initializers. All sequencing, polling, error handling, and hardware side effects live in consumers outside this header.

## State And Data Effects

The chunk has no local state and performs no reads or writes. Its constants affect hardware state only when consumers use them:

- DP/DIG/DIO writes can configure link timing, link training, HDMI/TMDS formatting, DSC-on-DP control, secondary data packets, audio timing, MST/MSE allocation, ALPM, GSP, and symbol counting.
- AUX/I2C/GPIO/HPD writes and reads affect DDC/EDID traffic, AUX transactions, hotplug/pad state, and PHY wake behavior.
- DCIO/UNIPHY writes can affect clocking, muxing, pad controls, soft reset, pattern generation, and PHY macro reserved controls.
- PWRSEQ writes affect panel power and backlight sequencing.
- DSC writes program PPS/configuration and memory power; DSC reads expose status, interrupt, error, rate-buffer fullness, and debug/perfmon values.

The primary invariant is one register-offset macro paired with one adjacent `_BASE_IDX` macro. In this slice all visible base-index selectors are `2`, so consumers expect the same register aperture class throughout this chunk.

## Dependencies

- The file-level include guard and earlier portions of the generated offset header are outside this chunk.
- Field-level access depends on sibling mask/shift definitions, normally from `dcn_3_6_0_sh_mask.h`, and AMD display helper macros such as register read/write/update field wrappers.
- The repeated instance naming scheme is a dependency for table-style consumers: DP2-4, DIG2-4, AFMT0-4, DME0-4, VPG0-4, AUX0-4, PWRSEQ0-1, DSCC/DSCCIF/DSC_TOP0-2, DC_PERFMON18-20, and DCIO_UNIPHY1-4 must stay aligned with hardware instance numbering.
- Register meanings, valid bit fields, reset values, timing constraints, and side effects are not described in this offset header. They come from hardware register specifications, mask/shift headers, and the display driver code that uses these names.
- Because this is generated hardware data, address provenance depends on the generator or register database outside the requested range.

## Risks And Invariants

- Boundary risk: line 10259 is only `regDP2_DP_DPHY_CRC_RESULT2_BASE_IDX`; the paired address macro is immediately before the requested chunk. Line 12839 is `regDSCC2_DSCC_PPS_CONFIG4`; its `_BASE_IDX` companion is after the requested chunk.
- Macro-pair correctness is critical. A wrong offset or mismatched `_BASE_IDX` can silently direct a register access to the wrong hardware register or aperture.
- Repeated instance families rely on consistent suffixes and strides. A missing or reordered macro can break register-list construction even if the header still preprocesses.
- All visible base indexes are `2`. Introducing a different base index or normalizing this chunk with blocks from another aperture would be a hardware access bug unless the ASIC register map changed accordingly.
- Reserved and spare macros, especially the large `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` ranges and `*_SPARE` registers, should not be treated as safe scratch space without ASIC-specific documentation.
- AUX/I2C/GPIO/PWRSEQ errors can surface as boot display failures, missing EDID, broken hotplug detection, or panel/backlight sequencing issues rather than compile-time failures.
- DSC register mistakes can cause mode-set failures, compression corruption, link instability, or bad error reporting.
- Manual edits to this generated header are high risk unless checked against the source register database and corresponding mask/shift header.

## Unresolved Cross-Chunk References

- The beginning of the DP2 block, including `regDP2_DP_DPHY_CRC_RESULT2`, is before this chunk.
- The remainder of the DSCC2 block, starting with the `_BASE_IDX` for `regDSCC2_DSCC_PPS_CONFIG4` and continuing through later PPS/error/rate/debug registers, is after this chunk.
- Field masks and shifts for every visible register are outside this offset chunk, primarily in the corresponding DCN 3.6.0 mask/shift header.
- All register-access call sites, register-list macros, instance tables, and sequencing logic live in AMD DC/DIO/DCIO/DSC/PWRSEQ driver sources outside this header.
- Hardware-specific reset values, side effects, reserved-register rules, and address-generation provenance require documentation or generator inputs not visible in the requested lines.


### chunk_ff017353a76f_0006 lines 12840-15485

# Chunk Research: chunk_ff017353a76f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 12840-15485

## Scope

This chunk is a generated AMD DCN 3.6.0 ASIC register offset header segment. It contains C preprocessor constants only: no functions, structs, runtime branches, or executable statements. The range begins in the middle of the `dce_dc_dsc2_dispdec_dscc_dispdec` register family, runs through HPO HDMI/DP display-output register blocks, DCHVM/DLPC/DPIA management registers, Azalia audio codec/index tables, stream tables, endpoint tables, input-endpoint tables, and ends at the file's closing `#endif`.

The chunk defines 2,303 macros in total: 1,289 `reg...` macros for MMIO register offsets plus paired `_BASE_IDX` macros, and 1,014 `ix...` macros for indexed Azalia/audio table offsets. Within this line range, every `_BASE_IDX` macro visible uses either base index `2` or `3`.

## APIs And Register Families

The visible API is the macro namespace exported by this header to AMDGPU display code. Consumers include this header and use symbolic names instead of numeric offsets when building register tables or issuing register reads/writes through generated access helpers.

The chunk starts with the tail of `regDSCC2_DSCC_*` definitions. These include DSC PPS config registers, DSC memory power control, squared-error and max-absolute-error counters, rate-buffer fullness counters, rate-control-buffer fullness counters, and test debug bus rotation. This block is partial because the addressBlock declaration and early `DSCC2` registers are before line 12840.

The next DSC blocks are complete within the chunk:

- `dce_dc_dsc2_dispdec_dsccif_dispdec`, `dce_dc_dsc2_dispdec_dsc_top_dispdec`, and `dce_dc_dsc2_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`.
- `dce_dc_dsc3_dispdec_dscc_dispdec`, including config/status/interrupt/PPS/memory/error/rate/debug registers.
- `dce_dc_dsc3_dispdec_dsccif_dispdec`, `dce_dc_dsc3_dispdec_dsc_top_dispdec`, and `dce_dc_dsc3_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`.

The HPO display-output portion defines:

- Top-level HPO and stream-mapper registers: `regHPO_TOP_*` and `regDP_STREAM_MAPPER_CONTROL0..3`.
- HPO perf monitor `regDC_PERFMON23_*`.
- HDMI link, FRL, stream encoder, AFMT, DME, VPG, and timing/transport block encoder registers for HDMI encoder 0.
- HPO DP stream encoder/APG/DME/VPG/SYM32 register sets for stream encoders 0 through 3.
- DP link encoder and DP DPHY SYM32 register sets for link/PHY instances 0 and 1.

The lower-management MMIO portion defines `regDCHVM_*` virtualization/IOMMU clock/memory/status registers, `regDLPC_*` low-power/controller counters and power-up controls, and `regDPIA_*` microcontroller/USB-C display-port-in-alt-mode management registers. The DPIA block includes per-port clock/reset/TPI status for ports 0 through 3, interrupt controls, RBBMIF timeout/status, microsecond reference control, glue control, and performance counter controls/data.

The Azalia/indexed portion switches from `reg` macros to `ix` macros. It defines HD-audio codec node, descriptor, sink info, controller CRC, stream, endpoint, and input-endpoint register indices:

- `ixAZALIA_F2_CODEC_*`, `ixAUDIO_DESCRIPTOR*`, `ixSINK_DESCRIPTION*`, `ixAZALIA_INPUT_CRC*`, and `ixAZALIA_CRC*`.
- Input codec/root constants such as `ixAZALIA_F2_CODEC_INPUT_*` and `ixAZALIA_F2_CODEC_ROOT_*`.
- `ixAZF0STREAM0..15_*`, each using the same five FIFO/latency/cumulative counter offsets.
- `ixAZF0ENDPOINT0..7_*`, each repeating the same output endpoint codec converter, pin, descriptor, sink-info, hot-plug, channel-status, interrupt-status, and endpoint FGCG disable indices.
- `ixAZF0INPUTENDPOINT0..7_*`, each repeating the same input endpoint converter and input-pin indices.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is declarative and table-like:

1. Commented `addressBlock` and `base address` lines identify a hardware block.
2. A sequence of `#define` macros maps symbolic register/index names to numeric offsets.
3. For MMIO-style `reg...` definitions, nearly every register offset is immediately followed by a matching `<name>_BASE_IDX` macro.
4. Indexed Azalia `ix...` definitions do not have `_BASE_IDX` companions and use local table offsets instead.
5. The file terminates with `#endif` at line 15485, closing a header guard opened before this chunk.

The register instances are patterned rather than algorithmic. For example, DP stream encoder blocks repeat the same stream/APG/DME/VPG/SYM32 register names across instances 0, 1, 2, and 3 with different numeric offsets. Azalia stream and endpoint tables repeat identical local index layouts across stream IDs and endpoint IDs.

## State

This header has no mutable runtime state. Its compile-time state is the set of preprocessor symbols it adds to the translation unit. Important state encoded in the macro values includes:

- Hardware block identity in macro prefixes, such as `DSCC3`, `DP_STREAM_ENC2`, `DP_SYM32_ENC1`, `DP_DPHY_SYM321`, `DPIA_MU`, `AZF0ENDPOINT4`, and `AZF0INPUTENDPOINT7`.
- Register address/index values, usually hexadecimal constants.
- MMIO base index selection. In this chunk, 516 `_BASE_IDX` definitions use `2`, mostly for DC/DSC/DP/HVM/DLPC register blocks, and 129 use `3`, mostly for HPO HDMI and DPIA blocks.
- Repeated local table layouts for Azalia streams/endpoints, where different endpoint prefixes share the same small offsets such as `0x0001`, `0x0020`, `0x0054`, and `0x0068`.

Because these constants are global preprocessor names, a wrong value or duplicate semantic mapping would affect every compiled consumer that uses the symbol.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Earlier lines provide the include guard, file banner, preceding address blocks, and the beginning of the partial `DSCC2` block.
- Register field mask/shift headers elsewhere in the ASIC register tree are needed to interpret individual bits within these offsets; this file only supplies offsets and base indices.
- AMDGPU/DC register access code must know how to combine a `reg...` macro with its `_BASE_IDX` value and the device's register base table.
- Consumers of `ix...` Azalia macros must access the appropriate indexed register aperture or codec verb/index mechanism; these are not direct MMIO `reg...` addresses in this header style.
- Hardware correctness depends on the DCN 3.6.0 register database that generated this file. The comments name address blocks and base addresses, but no validation code is present here.

## Risks And Edge Cases

- The chunk starts at a `_BASE_IDX` line for `regDSCC2_DSCC_PPS_CONFIG4_BASE_IDX`, so standalone analysis of this range misses the corresponding `regDSCC2_DSCC_PPS_CONFIG4` offset and the addressBlock metadata for the beginning of `DSCC2`.
- Numeric offsets are densely patterned but not uniformly contiguous. Some blocks intentionally skip values, such as DSC debug/control gaps, DP SYM32 metadata/MSA gaps, DPHY test-pattern gaps, Azalia endpoint gaps, and HDMI encoder gaps. Code must not infer absent registers by arithmetic unless a higher-level table explicitly permits it.
- Base index `2` versus `3` is semantically important. Accidentally pairing a register offset with the wrong `_BASE_IDX` can address the wrong MMIO aperture even when the offset value looks valid.
- The `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` macros both map to `0x3776`; this may be an intentional alias, but consumers should treat it as a shared hardware index rather than two independent registers.
- Many Azalia endpoint blocks repeat identical local offsets for endpoint instances 0 through 7. Manual edits or generated-database drift could create subtle per-endpoint inconsistencies that are hard to detect from C syntax alone.
- The final `#endif` is visible in this chunk, but the opening guard is outside it. Any merged report should confirm the whole header guard and whether any content follows in generated variants.

## Unresolved Cross-Chunk References

- The opening of the file, include guard name, generation metadata, and earlier register families are outside this chunk.
- The start of the `dce_dc_dsc2_dispdec_dscc_dispdec` address block and the missing `regDSCC2_DSCC_PPS_CONFIG4` offset are in the previous chunk.
- Bitfield mask/shift definitions for the registers named here are not in this offset header chunk and must be researched in neighboring `*_sh_mask.h` or related generated ASIC headers.
- Actual call sites that consume these macros, including register table initializers and read/write helpers in AMDGPU DC code, are outside this chunk.
- The semantic meaning of individual hardware fields, reset values, access permissions, and side effects cannot be derived from these offset-only definitions.

