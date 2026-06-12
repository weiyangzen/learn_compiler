# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_36cdb280f96f_0001: lines 1-2612
- chunk_17cc24e27c38_0002: lines 2613-4393

## Synthesized Findings

### chunk_36cdb280f96f_0001 lines 1-2612

# Chunk Research: chunk_36cdb280f96f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`
Line range: 1-2612

## Scope

This chunk is the opening slice of the generated AMD VPE 6.1.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_vpe_6_1_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It covers the full `vpe_vpedec` address block, including VPEC global control/status registers and all queue 0-7 bitfield layouts, then enters display pipeline blocks for `VPCNVC`, `VPDSCL`, and the start of `VPCM`. The requested range ends at `VPCM_GAMUT_REMAP_C13_C14`; the rest of the VPCM gamut-remap matrix and later VPCM gamma/color controls are outside this chunk.

Lines 1-2612 contain 2,115 `#define` directives and four visible address-block comments. Every exported constant follows the generated field pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants used by AMDGPU register-field helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
- Shift constants provide the bit position of a named register field, for example `VPEC_CNTL__TRAP_ENABLE__SHIFT`, `VPEC_QUEUE0_RB_CNTL__RB_SIZE__SHIFT`, `VPCNVC_FORMAT_CONTROL__ALPHA_EN__SHIFT`, and `VPDSCL_MODE__VPDSCL_MODE__SHIFT`.
- Mask constants provide the corresponding bit mask, for example `VPEC_CNTL__RB_PREEMPT_INT_ENABLE_MASK`, `VPEC_QUEUE0_RB_CNTL__RB_VMID_MASK`, `VPCNVC_FORMAT_CONTROL__VPCNVC_UPDATE_PENDING_MASK`, and `VPCM_POST_CSC_CONTROL__VPCM_POST_CSC_MODE_MASK`.
- This file does not define register offsets. Those are supplied by the matching `vpe_6_1_0_offset.h` header through `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` macros.

Major visible register families include:

- VPEC decoder and firmware control: `VPEC_DEC_START`, `VPEC_UCODE_ADDR`, `VPEC_UCODE_DATA`, `VPEC_F32_CNTL`, `VPEC_UCODE_VERSION`, `VPEC_UCODE_CHECKSUM`, and `VPEC_UCODE1_CHECKSUM`.
- VPEC clock, reset, power, and global control: `VPEC_VPEP_CTRL`, `VPEC_CLK_CTRL`, `VPEC_PG_CNTL`, `VPEC_POWER_CNTL`, `VPEC_CNTL`, `VPEC_CNTL1`, `VPEC_CNTL2`, `VPEC_CLOCK_GATING_STATUS`, and `VPEC_VERSION`.
- Scheduling, preemption, and queue policy: process quantum registers, context-switch thresholds, global quantum, watchdog, atomic control, queue reset request, queue status, queue hang status, freeze/preempt fields, and interrupt-enable bits.
- Memory and command transport: memory-request burst control, timestamp capture/data registers, CE control/busy state, relaxed ordering LUT, MC credit control, scratch RAM, ring-buffer fetch offsets, IB/CMDIB fetch offsets, atomic pre-op data, and hole address fields.
- Performance and diagnostics: perf-counter configuration/result/misc/lo/hi registers, CRC control/data, public dummy registers, error/int/status registers, and detailed `VPEC_STATUS*` fields.
- Queue 0-7 repeated blocks: ring-buffer control/schedule/base/read/write pointers, read-pointer writeback address, AQL control, minor pointer update, command-dispatch info, ring preempt, skip count, doorbell and doorbell offset, dummy registers, IB and CMDIB controls/pointers/base/size, CSA address, context status, IB sub-remain, and IB preempt.
- VPCNVC input color/format conversion: surface pixel format, format control, FP bias/scale for RGB channels, color-key control and per-channel ranges, alpha LUT, pre-dealpha, pre-CSC mode/matrix/format, pre-degamma, and pre-realpha.
- VPDSCL scaler and line-buffer controls: coefficient RAM tap select/data, scaler mode, tap counts, boundary and two-tap controls, manual replication factors, horizontal/vertical luma/chroma scale ratios and init phases, overscan, blanking, recout geometry, MPC size, line-buffer format/memory/counter state, and scaler memory power control/status.
- VPCM post-color management start: bypass/update control, post-CSC mode and 3x4 coefficient registers, gamut-remap mode, and the first two gamut-remap coefficient-pair registers.

## Control Flow

There is no runtime control flow in this chunk. Its macros participate in control flow indirectly when C code expands register-field helper macros.

The typical consuming flow is:

1. A VPE 6.1 source file includes `vpe_6_1_0_offset.h` and this shift/mask header.
2. The source computes an MMIO register address from an offset macro such as `regVPEC_QUEUE0_RB_CNTL`.
3. A field helper token-pastes the register and field names to find `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
4. The helper clears, shifts, masks, or extracts the field in a 32-bit register value.
5. The caller writes the updated value to hardware or interprets a read-back/status value.

In the visible direct consumer, `sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c` includes this header and uses `VPEC_QUEUE0_RB_CNTL` fields to program ring-buffer size, privilege, VMID, read-pointer writeback, and ring enable for queue instances. The repeated queue masks in this chunk make that code able to address queue instances by offset while reusing the queue-0 field layout.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data that determine how 32-bit VPE MMIO register values are packed and unpacked.
- Hardware state affected by consumers includes VPE firmware/F32 execution state, clock and power gating, command scheduling, preemption/freeze state, queue enablement, ring/IB/CMDIB pointers, doorbell enable/capture, read-pointer writeback, context save/status, interrupts, performance counters, scaler configuration, color conversion, CSC/gamut state, and memory power controls.
- The repeated queue layouts imply a shared field schema across queues 0-7. Consumers may safely reuse `VPEC_QUEUE0_*` field macros for different queue offsets only when the hardware register layouts are intentionally identical.
- Multiword address and pointer registers are represented as separate low/high fields in adjacent registers, so consumers must combine the offset header and these masks correctly to program 64-bit ring, IB, CMDIB, CSA, and writeback addresses.
- Many status and update-pending masks represent hardware-owned bits. Consumers must distinguish writable control fields from read-only or latch/status fields using external register documentation or existing driver code; this header does not encode access mode.

## Dependencies

- Direct source consumer found in this tree: `sources/linux/drivers/gpu/drm/amd/amdgpu/vpe_v6_1.c`, which includes both `vpe/vpe_6_1_0_offset.h` and this header.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_offset.h`; it supplies register offsets such as `regVPEC_QUEUE0_RB_CNTL`, `regVPCNVC_FORMAT_CONTROL`, `regVPDSCL_MODE`, and `regVPCM_POST_CSC_CONTROL`.
- Register access depends on AMDGPU MMIO helpers such as `RREG32`, `WREG32`, and local VPE address helpers such as `vpe_get_reg_offset`.
- Field manipulation depends on AMDGPU token-pasting macros such as `REG_SET_FIELD`, which require the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names in this file.
- Runtime semantics also depend on firmware, queue-management code, ring-buffer allocation/writeback memory, doorbell setup, and hardware documentation outside this generated header.
- Later chunks of this same header define the remainder of VPCM and additional VPE display pipeline blocks; consumers configuring those blocks need the whole file, not just this range.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can silently corrupt MMIO register programming while still compiling.
- Field names are part of the macro API. Renaming, changing capitalization, or changing suffix form can break token-pasting helper macros.
- Masks and shifts must match each other. A mask whose low set bit does not equal the shift value can cause `REG_SET_FIELD`/`REG_GET_FIELD` style helpers to write or read the wrong value.
- Reserved fields are explicitly listed in several registers. Driver code should preserve reserved bits when doing read-modify-write operations unless hardware documentation says otherwise.
- Repeated queue register blocks must remain layout-identical where the driver reuses queue-0 field macros with different queue offsets. Any future per-queue layout divergence would require consumer updates, not just generated header changes.
- Some fields have alignment encoded by shifts and masks, such as doorbell offsets shifted by 2, IB base low addresses shifted by 5, and read-pointer writeback low addresses shifted by 2. Consumers must pass already-normalized values expected by the field helper, not raw byte addresses unless the helper call is designed for that.
- Status, control, interrupt, and write-one/clear-like fields are not distinguished by type in this header. Incorrect consumers can accidentally write status/latch bits or fail to preserve hardware-owned state.
- The include guard opens in this chunk but closes at the end of the full file, so lines 1-2612 are not a standalone complete header.
- This is a generated ASIC register contract. Manual edits are high risk unless backed by a matching hardware-register database change or a documented downstream fix.

## Unresolved Cross-Chunk References

- The requested range ends before `VPCM_GAMUT_REMAP_C21_C22`, the rest of the gamut-remap matrix, VPCM bias and gamma-correction LUT controls, VPDPP top registers, VPMPC/VPMPCC blocks, VPOPP blocks, VPEP global controls, performance monitor blocks, and the closing `#endif`.
- Absolute register addresses cannot be resolved from this chunk alone; they require `vpe_6_1_0_offset.h` and the base/index logic used by VPE consumers.
- Access permissions, reset values, side effects, and field enumerations are not present here. They require hardware documentation, generated register databases, or driver usage patterns.
- `vpe_v6_1.c` only demonstrates direct use of a small subset of VPEC queue fields in this chunk. Uses for VPCNVC, VPDSCL, and VPCM fields may be in other driver paths, generated tables, firmware-facing code, or future consumers outside the searched source range.
- Queue and context scheduling semantics depend on ring/IB management code and firmware behavior outside this header; this chunk only names the bit positions used to program those mechanisms.


### chunk_17cc24e27c38_0002 lines 2613-4393

# Chunk Research: chunk_17cc24e27c38_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`
Line range: 2613-4393

## Scope

This chunk is the final segment of a generated AMD VPE 6.1.0 ASIC register shift/mask header. It contains only C preprocessor `#define` constants for hardware register bitfields. There are no functions, structs, enums, storage definitions, inline helpers, or runtime statements in this range.

The range starts in the middle of the `vpe_vpep_vpdpp0_dispdec_vpcm_dispdec` address block, beginning with later `VPCM_GAMUT_REMAP` coefficient fields, then covers VPCM gamma/color-management controls, VPDPP top controls, VPMPCC/VPMPC composition and color-management blocks, VPOPP output formatter and CRC blocks, VPCDC frontend/backend controls, and DC perfmon fields. The chunk ends by closing the header include guard at line 4393.

## APIs And Exported Surface

- The exported API is the macro namespace itself. Each visible field is represented as a generated pair: a bit offset ending in `__SHIFT` and a bit mask ending in `_MASK`.
- Consumers use these constants to compose, isolate, or decode MMIO register fields for VPE 6.1.0 hardware. This `_sh_mask.h` file supplies field layout only; register addresses are expected from the companion VPE 6.1.0 offset header.
- The chunk exports field macros for these address blocks: `vpe_vpep_vpdpp0_dispdec_vpcm_dispdec`, `vpe_vpep_vpdpp0_dispdec_vpdpp_top_dispdec`, `vpe_vpep_vpmpc_vpmpcc0_dispdec`, `vpe_vpep_vpmpc_vpmpc_cfg_dispdec`, `vpe_vpep_vpmpc_vpmpcc_ogam0_dispdec`, `vpe_vpep_vpmpc_vpmpcc_mcm0_dispdec`, `vpe_vpep_vpmpc_vpmpc_ocsc_dispdec`, `vpe_vpep_vpopp_vpfmt0_dispdec`, `vpe_vpep_vpopp_vpopp_pipe0_dispdec`, `vpe_vpep_vpopp_vpopp_pipe_crc0_dispdec`, `vpe_vpep_vpopp_vpopp_top_dispdec`, `vpe_vpep_vpcdc_cdc_dispdec`, and `vpe_vpep_vpcdc_vpcdc_dcperfmon_dc_perfmon_dispdec`.
- Many fields are color-pipeline programming surfaces: gamut remap matrices, bias coefficients, gamma correction LUT and segmented RAM controls, output gamma controls, shaper LUT controls, 3D LUT controls, 1D LUT controls, CSC matrices, denormal clamps, formatter clamps, dynamic expansion, truncation, and dithering.
- Other exported fields describe clock gates, soft reset bits, memory power control/status bits, CRC control/result registers, viewport geometry, pixel format, crossbar selection, global sync timing, timeout status, and performance counter control/status.

## Register Families In This Chunk

- Lines 2613-2632 finish the VPCM gamut-remap coefficient matrix with packed pairs for `C21/C22`, `C23/C24`, `C31/C32`, and `C33/C34`. The earlier VPCM control and first coefficient fields are outside this chunk.
- Lines 2633-2640 define VPCM bias registers for `CR/R`, `Y/G`, and `CB/B`, using 16-bit lanes where two components share one register.
- Lines 2641-2666 define VPCM gamma-correction control and direct LUT programming fields: mode/current selection, PWL disable, LUT index, LUT data, write color mask, read color select, debug read, host select, and config mode.
- Lines 2667-2885 define the VPCM gamma-correction RAM A segmented curve layout. This includes per-channel start point, start slope, start base, end base, end and end slope, per-channel offsets, and repeated region-pair registers from region `0_1` through `32_33`. The repeated region fields consistently encode LUT offset and number of segments for two regions per register.
- Lines 2886-2918 complete VPCM with HDR multiplier coefficient, gamma-correction memory power force/disable/status, dealpha controls, coefficient format selectors, and test-debug index/data registers.
- Lines 2919-2977 define VPDPP top-level controls: clock enable and gate-disable bits, soft resets for VPCNVC/VPDSCL/VPCM/VPOBUF, CRC values and CRC controls, and host read rate control.
- Lines 2978-3045 define VPMPCC0 composition controls: top/bottom source selection, VPOPP id, alpha/keyer/overlap/inside-gain/mem-power controls, per-plane gains, movable color-management location, background color components, and status/double-buffer pending fields.
- Lines 3046-3111 define VPMPC configuration fields for clock control, soft reset, CRC source/mask/mode, CRC result registers, bypass background colors, host-read control, and pending status.
- Lines 3112-3397 define VPMPCC output gamma (`OGAM`) controls. The structure mirrors the VPCM gamma model: control, LUT index/data/control, per-channel RAM A start/end/offset fields, repeated region-pair registers through `32_33`, gamut remap coefficient format/mode, and six packed gamut remap coefficient registers.
- Lines 3398-3943 define VPMPCC MCM controls. This includes shaper LUT mode/offset/scale/index/data/write-enable fields, shaper RAM A region tables, 3D LUT mode/index/data/read-write/output normalization and offsets, 1D LUT control/index/data/write control, 1D LUT segmented RAM A tables, combined memory power controls for shaper/3D LUT/1D LUT memories, and MCM test-debug index/data.
- Lines 3944-4007 define output CSC (`VPMPC_OUT0_*`) fields: output mux, float and denormal controls, denormal clamps, coefficient format, CSC mode, and packed 3x4 output CSC matrix coefficients.
- Lines 4008-4078 define output formatter fields: per-channel clamp lower/upper bounds, dynamic expansion controls, frame counter/double-buffer status, bit-depth truncation and spatial dithering controls, dither random seeds and offsets, and clamp enable/color format.
- Lines 4079-4116 define VPOPP pipe and pipe CRC controls: pipe clock/digital-bypass/alpha, pipe CRC enable/continuous mode/pixel select/one-shot pending, CRC mask, and packed CRC result registers.
- Lines 4117-4124 define VPOPP top clock-gate disable fields for VPE clock R/G domains.
- Lines 4125-4254 define VPCDC control fields: VPEP module clock-gate disable, SOCCLK/VPECLK soft reset, FE0 surface format/rotation/mirror/linear flags, FE0 crossbar source selection, luma/chroma viewport geometry, BE0 pipe-to-backend crossbar and format selection, backend global-sync timing, global sync trigger, vready status, global memory power request disable, FE/BE memory power force/mode/state/disable fields, RBBMIF timeout delay/hold/status/ack/mask fields, and per-client timeout disable bits.
- Lines 4256-4391 define DC perfmon fields: per-counter event selection, counted value source, increment mode, hardware control selection, run-enable/off/int/active bits, counted value type, hardware stop select, count-off select, state readout for counters 0-7, perfmon state/report count/count-off interrupt bits, run-enable start/stop selectors, per-counter interrupt status/ack bits, low/high counter value access, and read select fields.
- Line 4393 closes the file include guard.

## Control Flow

There is no runtime control flow. The only behavior is compile-time macro substitution by the C preprocessor.

The visible ordering is generated register order. Related hardware registers are grouped by address-block comments and prefix. Repeated groups have mechanically consistent layouts, especially the `*_RAMA_REGION_0_1` through `*_RAMA_REGION_32_33` families, packed two-component coefficient registers, and per-counter perfmon status fields.

Any sequencing required by hardware is external to this header. For example, programming LUT index/data/control registers, selecting current versus pending gamma tables, using soft-reset bits, acknowledging timeout or perfmon interrupts, or reading CRC/perfmon values must be orchestrated by driver code elsewhere.

## State And Data Effects

- This chunk defines no C storage and performs no I/O by itself.
- The constants describe bit layouts for hardware state in the VPE display-processing pipeline.
- Color-management state represented here includes coefficient matrices, gamma/PWL/segmented curve tables, LUT indexes and data windows, shaper and 1D/3D LUT settings, bias values, HDR multiplier, denormal clamps, dithering controls, and formatter clamps.
- Composition and pipe state represented here includes source selection, alpha/keyer controls, overlap mode, background color, viewport position/size, pixel format, rotation/mirror/linear-surface flags, crossbar routing, pipe alpha, and digital bypass.
- Control and observability state represented here includes clock enable/gate-disable bits, soft-reset bits, memory power force/mode/state/disable bits, CRC enable/results, host-read throttling, global sync timing/triggers, RBBMIF timeout status/disable bits, and perfmon event/counter/interrupt state.
- Several fields span an entire 32-bit register or nearly so, such as LUT data, test-debug data, CRC result components packed as 16-bit lanes, perfmon low values, and full-width pixel/format/debug data windows.

## Dependencies

- The chunk depends syntactically only on the C preprocessor, but its semantic correctness depends on the VPE 6.1.0 hardware register specification or generator.
- Actual MMIO access requires matching register address definitions from the companion VPE 6.1.0 offset header; this file contains masks and shifts but no addresses.
- Downstream AMDGPU code is expected to combine these constants with register read/write helpers and standard mask/shift operations.
- The macro naming convention is a dependency for consumers and generated tooling: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` must remain consistent with the companion offset names.
- This chunk assumes the include guard opened earlier in the file remains active. The only visible guard directive here is the final `#endif`.

## Risks And Failure Modes

- Manual edits are high risk. A wrong shift or mask can silently program the wrong hardware bits in display color processing, clocking, reset, memory power, CRC, timeout, or perfmon paths.
- The range starts mid-address-block and mid-register family. A per-file merge needs the preceding chunk to recover the full VPCM block, especially `VPCM_CONTROL`, post-CSC fields, gamut-remap control, and earlier gamut-remap coefficient registers.
- Many fields contain `MASK` as part of the hardware field name and also receive the generated `_MASK` suffix, producing identifiers such as `VPDPP_CRC_CTRL__VPDPP_CRC_MASK_MASK` and `PERFCOUNTER_CNTL__PERFCOUNTER_OFF_MASK_MASK`. Consumers must distinguish the field name from the generated mask suffix.
- Packed component fields are easy to misuse. Many registers pack two 16-bit lanes or several small selectors into one word, so using the wrong component suffix can compile cleanly while affecting the wrong color channel or selector.
- Repeated RAM A region tables are mechanically similar across VPCM, OGAM, MCM shaper, and MCM 1D LUT blocks. Copy/paste errors between prefixes or region numbers would be difficult to detect at compile time.
- Access semantics are not encoded. The macros do not say whether fields are read-only, write-one-to-clear, sticky, double-buffered, destructive-on-read, or subject to hardware timing restrictions.
- LUT index/data/control registers imply ordering constraints that are invisible here. Driver code must select the correct host/config/current mode, write indexes/data, and handle current/pending table selection outside this header.
- Clock gate, soft reset, and memory power bits can destabilize active hardware if used without higher-level sequencing. The masks expose the bits but not the safe state transitions.
- CRC, timeout, and perfmon status/ack fields may require specific read/ack sequences. This chunk exposes status and ack masks but not the protocol for clearing or sampling them.
- Reserved or implementation-specific bits are mostly absent in this chunk, but some fields select clocks, muxes, memory power modes, and hardware-control sources whose legal values are not documented by the masks alone.

## Unresolved Cross-Chunk References

- Lines before 2613 are needed to complete the VPCM block and understand the preceding post-CSC and initial gamut-remap definitions.
- The matching offset header is outside this chunk and is required to map these field masks to concrete MMIO register addresses.
- Higher-level call sites that program VPE 6.1.0 color management, composition, CRC, timeout, reset, clock-gating, memory-power, and perfmon behavior are outside this header.
- Hardware access rules, legal enum values, reset defaults, double-buffer timing, interrupt clear semantics, and LUT programming sequences are not visible in this generated mask header.
- The file ends in this chunk at line 4393, so there are no later source lines for additional VPE 6.1.0 mask definitions after `PERFMON_LOW`.

