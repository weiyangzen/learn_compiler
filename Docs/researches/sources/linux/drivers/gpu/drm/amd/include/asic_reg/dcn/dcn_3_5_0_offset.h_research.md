# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c0c364b584ca_0001: lines 1-2739
- chunk_119b661cfe98_0002: lines 2740-5276
- chunk_ef2393e703f4_0003: lines 5277-7889
- chunk_deeb19afcea4_0004: lines 7890-10417
- chunk_cef23968343d_0005: lines 10418-13010
- chunk_485531f8eafc_0006: lines 13011-15279

## Synthesized Findings

### chunk_c0c364b584ca_0001 lines 1-2739

# Chunk Research: chunk_c0c364b584ca_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`  
Line range: 1-2739

## Scope

This chunk is the opening slice of the generated AMD DCN 3.5.0 register-offset header. It contains the MIT license, opens the `_dcn_3_5_0_OFFSET_HEADER` include guard, and defines preprocessor constants for display/audio register offsets, indirect-index values, and companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no C functions, structs, enums, inline helpers, or runtime statements. Visible address blocks cover HDA/Azalia controller, stream, endpoint, codec, and display-decoder aliases; DCCG clocking and perfmon blocks; DMU/DMCUB/IHC/FGSEC/RBBMIF blocks; MMHUBBUB/MCIF writeback blocks; and the beginning of DCHUBBUB SDPIF and return-path registers. The chunk ends mid-block at `regDCHUBBUB_DCC_STAT2`, before its `regDCHUBBUB_DCC_STAT2_BASE_IDX` on the next line.

## APIs And Data Defined

- The public API surface is a set of `#define` constants used by token-pasting register-table macros in DCN 3.5 code.
- `reg<REGISTER>` constants provide MMIO register offsets, while `reg<REGISTER>_BASE_IDX` constants select the base segment used by address-construction helpers.
- `ix<NAME>` constants provide indirect-register indices for Azalia sink info, CRC result, stream, endpoint, codec root, codec endpoint, and input-endpoint indexed views.
- Lines 1-2739 contain 2,328 `#define` directives: 657 `reg*` offset macros, 656 `*_BASE_IDX` macros, 1,014 `ix*` indirect-index macros, and the include-guard definition. The visible `reg*`/base-index mismatch is caused by the chunk ending after `regDCHUBBUB_DCC_STAT2` and before its base-index partner.
- Base-index values visible here are mostly `2` for display/DC blocks and `3` for the early Azalia controller aliases rooted at base address `0x1300000`. Indirect `ix*` entries do not have `*_BASE_IDX` partners in this header slice.
- Several symbolic names intentionally share the same offset. HDA/Azalia command/status fields, immediate command/data/index views, stream payload capability aliases, and endpoint/control views map multiple names onto the same register location.

Major visible register families include:

- HDA/Azalia controller: global capabilities, version, payload capability, global control/status, wake/status, interrupts, wall clock, CORB/RIRB DMA and pointer registers, immediate command/response interfaces, DMA position, and wall-clock alias registers.
- Azalia indirect tables: sink description and port identity, input/output CRC result channels, stream FIFO/latency counters for streams 0-15, endpoint converter/pin/control state for endpoints 0-7, input endpoint controls, and codec root/function/endpoint descriptors.
- Display-decoder HDA aliases: stream index/data pairs for streams 0-15, endpoint and input-endpoint index/data pairs, AZ controller/root registers, audio DTO/clock/power controls, and AZ perfmon registers.
- DCCG: display/DPP/DSC/reference clock control, DTO phase/modulo controls, DP/HDMI/symbol clock controls, soft reset, gate-disable controls, FIFO error status, global FEC-ready control, DCCG status, and two DCCG perfmon blocks.
- DMU/DMCUB/IHC: DC power-gating controls, DMU/ABM controls, DMCUB control/status/region/window/inbox/outbox/timer/scratch/diagnostic registers, interrupt status/mask/select/ack/state registers, firmware security and RBBMIF controls.
- MMHUBBUB/MCIF/DCHUBBUB: MCIF writeback memory controls and watermarks, MMHUBBUB clock/reset/debug/perfmon controls, DCHUBBUB SDPIF security/aperture/rate-limit/memory-power registers, and the start of DCHUBBUB return-path memory-power, CRC, and DCC-stat registers.

## Control Flow

There is no runtime control flow in this chunk. It affects execution only through macro expansion in consumers:

1. A DCN 3.5 implementation includes this offset header with the matching `dcn_3_5_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helpers such as `BASE(reg<name>_BASE_IDX) + reg<name>` combine the selected base segment from `ctx->dcn_reg_offsets` with the generated offset.
4. The resulting addresses populate register tables or IRQ/DMUB register descriptors used by MMIO read, write, update, and field-access helpers.

Incorrect constants in this chunk can therefore redirect later initialization, clock programming, interrupt setup, DMUB/DMCUB service access, display audio setup, MMHUBBUB writeback programming, or DCHUBBUB VM/return-path access to the wrong hardware register while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive addresses for mutable hardware state.
- Hardware state reached by consumers includes audio stream/endpoint state, clock and DTO state, DC power-gating state, DMCUB firmware/mailbox/interrupt state, MMHUBBUB writeback memory state, DCHUBBUB SDPIF/VM aperture state, return-path CRC/DCC statistics, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric register offset can refer to a different physical register when paired with a different base segment.
- The `ix*` constants are indices into indirect register windows rather than direct MMIO offsets, so consumers must use the correct index/data access path.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` includes this header and `dcn_3_5_0_sh_mask.h`; `dmub_srv_dcn35_regs_init()` uses `REG_OFFSET_EXP(reg_name) BASE(reg##reg_name##_BASE_IDX) + reg##reg_name` to populate `dmub_srv_dcn35_regs`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header with `reg_helper.h`; its `SR`, `SRI`, array, audio, hubbub, DCCG, power, and hardware-sequencer register-list macros consume the `reg*` and `*_BASE_IDX` names.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c` includes this header and the matching mask header for DCN 3.5 IRQ register descriptors, including DMCUB outbox interrupt registers.
- The matching bitfield dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`; this offset header does not define field shifts or masks.
- Absolute address construction depends on `ctx->dcn_reg_offsets[]`, local `BASE(...)`/`BASE_INNER(...)` macros, and AMD display register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, `FD_MASK`, and `FD_SHIFT`.
- Neighbor DCN revisions, especially `dcn_3_5_1_offset.h`, are external comparison points for generated register-map evolution but are not substitutes for this DCN 3.5.0 contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-value offset or base-index change can silently retarget MMIO access.
- Every direct `reg*` offset intended for token-pasting access normally needs a matching `reg*_BASE_IDX`; this chunk has a boundary exception because line 2739 defines `regDCHUBBUB_DCC_STAT2` and line 2740, outside the requested range, defines its base index.
- Duplicate offsets are not automatically errors. Many visible aliases represent different semantic views of the same HDA/Azalia register address or indexed register window.
- `ix*` indirect indices and `reg*` direct offsets must not be mixed. Treating an indirect index as an MMIO offset would address the wrong register path.
- Instance numbers encode hardware topology. Confusing stream, endpoint, input-endpoint, perfmon, or DCHUBBUB block names can compile but target the wrong unit.
- The include guard opens in this chunk and closes near the end of the full 15,279-line file, so lines 1-2739 are not a standalone complete header.
- This file appears generated; manual edits are brittle and can be overwritten by regeneration from AMD's register database or by syncing neighboring generated headers.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_5_0_offset.h` after line 2739 contains the missing `regDCHUBBUB_DCC_STAT2_BASE_IDX`, the remainder of the DCHUBBUB return path, DCHUBBUB core and VM request blocks, HUBP/HUBPREQ/HUBPRET/cursor blocks, DPP/OPP/OPTC/DIO/DCIO/DSC/HPO/MPC/ABM/DLPC/DPIA blocks, and the closing `#endif`.
- Field-level semantics require `dcn_3_5_0_sh_mask.h`, which is outside this chunk.
- Runtime behavior is implemented in DCN 3.5 resource, IRQ, DMUB, DCCG, DCHUBBUB, MMHUBBUB, audio, and hardware-sequencer code; this chunk only supplies register-address inputs.
- The generator source or hardware register database explaining address-block ordering, aliasing, base-index selection, and gaps is not visible in this chunk.


### chunk_119b661cfe98_0002 lines 2740-5276

# Chunk Research: chunk_119b661cfe98_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 2740-5276

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 register-offset header. It contains C preprocessor register constants using the `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` naming convention. The visible range starts at `regDCHUBBUB_DCC_STAT2_BASE_IDX`, which is the base-index partner for a register offset defined before this chunk, then continues through DCHUBBUB, VM request, HUBP0-HUBP3, DPP0-DPP1, and the beginning of DPP2 CNVC config registers.

The content is data-only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range. The chunk has 1,194 complete register-offset macros and 1,195 visible `_BASE_IDX` macros; the one-count surplus comes from the chunk starting with a cross-boundary `_BASE_IDX` macro.

## APIs And Data Defined

The public API surface is a large set of macro constants consumed by AMD display register-table code:

- `reg<REGISTER>` macros define register offsets, for example `regDCHUBBUB_ARB_DF_REQ_OUTSTAND 0x04f9`, `regDCN_VM_CONTEXT0_CNTL 0x0559`, `regHUBP0_DCSURF_SURFACE_CONFIG 0x05e5`, `regCM0_CM_CONTROL 0x0d20`, and `regDPP_TOP2_DPP_CONTROL 0x0f9b`.
- `reg<REGISTER>_BASE_IDX` macros define the base segment index paired with each offset. In this chunk the visible value is consistently `2`.
- Address-block comments preserve the generated hardware block grouping and per-instance base address, such as HUBP1 at base `0x370`, HUBP2 at `0x6e0`, HUBP3 at `0xa50`, DPP1 at `0x5ac`, and DPP2 at `0xb58`.

Major visible macro groups include:

- End of DCHUBBUB return-path definitions: compression buffer, DET controls, memory power controls/status, and debug control.
- DCHUBBUB hubbub core registers: arbitration limits, QoS force, DRAM state control, user retraining, watermark sets A-D, self-refresh/Z8 entry and exit watermarks, UCLK/FCLK p-state watermarks, fractional urgent bandwidth, host VM, MALL, timeout, global timer, surface-check address registers, VTG0-VTG3 control, soft reset, clocks, performance measurement, vline snapshot, timeout interrupt status, FMON, and test debug index/data.
- DCHUBBUB perf monitor `DC_PERFMON6`.
- VM request interface: `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` controls, page-table base addresses, start/end addresses, protection fault defaults, bank controls, retry fault controls, fault status/address/client registers, and VM invalidation engine registers.
- HUBP0-HUBP3 repeated instance blocks: `HUBP*_DCSURF_*`, blank/status/clock/reset/MALL controls, `HUBPREQ*_DCSURF_*` request and tiling metadata, VMID and flip controls, cursor request fields, DCC metadata controls, DMDATA controls, urgency/watermark levels, no-outstanding controls, flip status, power-gating counters, and request status registers.
- HUBPRET0-HUBPRET3 return-path blocks: control, CRC, memory power, read line config/control/status, and debug controls.
- Cursor blocks `CURSOR0_0` through `CURSOR0_3`: cursor control, position, hotspot, color registers, surface addresses, size, settings, update, secondary surface, DCC control, and DMDATA.
- HUBP perf monitors `DC_PERFMON7` through `DC_PERFMON10`.
- DPP0-DPP1 top, CNVC config, CNVC cursor, DSCL, CM, and DPP perf monitor blocks.
- Start of DPP2 top and CNVC config definitions, ending after `regCNVC_CFG2_FCNV_FP_SCALE_G_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence executable paths indirectly through compile-time register-list construction:

1. DCN 3.5 display code includes this offset header together with the matching mask/shift header.
2. Register-table macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Register access helpers combine the offset with the selected base segment to form an MMIO address.
4. Driver code reads, writes, or updates the resulting hardware registers during display initialization, plane programming, VM setup, cursor updates, scaling/color programming, watermark programming, power management, performance monitoring, and debug paths.

A wrong macro value does not change C branch structure directly, but it changes which hardware register later read/write code reaches, which can alter display behavior, hangs, power transitions, VM fault handling, cursor state, or color/scaler programming.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data used to address mutable display hardware state.

Consumer-visible state affected by these offsets includes:

- DCHUBBUB arbitration and watermark state, including self-refresh, Z8, UCLK/FCLK p-state, urgent bandwidth, host VM, MALL, timeout, and clock/reset controls.
- VM context and fault state for contexts 0-15, invalidation engines, page-table bases, address ranges, protection defaults, retry fault behavior, and fault reporting.
- HUBP plane state for four instances, including surface layout, tiling, DCC metadata, viewport/flip/cursor request metadata, VMID selection, blanking, MALL/cache status, urgent levels, and request diagnostics.
- HUBPRET return-path state, including CRC capture, memory power, and read-line status.
- Cursor state for four pipe instances, including position, hotspot, color, surface addresses, size, DCC, and DMDATA.
- DPP top, converter, cursor, scaler, and color-management state for DPP0 and DPP1, plus the beginning of DPP2 converter state.
- DC performance-monitor counter/control state for DCHUBBUB, HUBP0-HUBP3, and DPP0-DPP1.

Because every visible `_BASE_IDX` is `2`, this chunk assumes these DCN 3.5 display registers are addressed through the same generated base-segment index. The numeric offsets still vary by block and instance and must remain paired with their exact register names.

## Dependencies

- The matching bitfield definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`; this offset chunk alone cannot describe field widths, masks, shifts, or legal values.
- Absolute MMIO addresses depend on generated base-address data and register access macros outside this file, commonly through `BASE(...)`, `DCE_BASE`, or equivalent display register helper infrastructure.
- Consumers are AMDGPU display/DCN source files that build DCN 3.5 register tables for DCHUBBUB, HUBP, DPP, DSCL, CM, cursor, perfmon, and VM handling.
- The chunk depends on the generated naming contract shared with the rest of the DCN headers: token-pasting users require exact `reg` prefixes, instance numbers, suffixes, and `_BASE_IDX` partner names.
- Adjacent chunks of the same file provide the opening include guard, earlier offset partners, later DPP2/DPP3 and remaining display blocks, and the closing `#endif`.

## Risks And Invariants

- Register-map fidelity is the main invariant. Any manual change to a numeric offset or base index can silently redirect MMIO to the wrong hardware register while still compiling.
- Offset and `_BASE_IDX` macros must stay paired by exact name. This chunk starts with `regDCHUBBUB_DCC_STAT2_BASE_IDX` whose offset macro is in the previous chunk, so local pair-count checks must account for that boundary.
- Repeated instance blocks have similar names but different offsets. HUBP0-HUBP3, HUBPREQ0-HUBPREQ3, HUBPRET0-HUBPRET3, cursor instances, DPP0-DPP2, CM0-CM1, DSCL0-DSCL1, and perfmon instances must not be collapsed or copied across instance numbers.
- Address-block base comments are documentation for the generated map and help explain the instance strides. They should remain aligned with the following macro group even though the C preprocessor ignores them.
- Many register families have sequential-looking offsets, but gaps are normal in generated hardware maps. Gap filling or duplicate/gap "cleanup" would be unsafe without the upstream register database.
- The DPP color-management blocks are large and regular, especially gamma correction RAM A/B registers and region pairs. Off-by-one errors in these names can compile but program the wrong color channel or RAM bank.
- The chunk ends mid-address-block inside DPP2 CNVC config, so any standalone analysis will report DPP2 CNVC as incomplete by construction.

## Unresolved Cross-Chunk References

- The offset macro paired with the first visible line, `regDCHUBBUB_DCC_STAT2`, is defined before line 2740.
- The DCHUBBUB return-path address-block header and earlier return-path CRC/DCC/stat registers are before this range.
- The rest of DPP2 CNVC config after `regCNVC_CFG2_FCNV_FP_SCALE_G_BASE_IDX` continues after line 5276, including at least the remaining scale/color-key/pre-CSC style registers visible in the next lines.
- Later chunks are needed for the remaining DPP2 blocks, later DPP/HUBP instances if present, other display blocks, and the file's closing guard.
- Field-level meaning, reset values, access permissions, and legal programming sequences require the matching `dcn_3_5_0_sh_mask.h`, generated register database, and consuming DCN 3.5 driver code.
- Absolute register addresses cannot be reconstructed from this chunk alone because the base segment table and register access macros are outside the requested range.


### chunk_ef2393e703f4_0003 lines 5277-7889

# Chunk Research: chunk_ef2393e703f4_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 5277-7889

## Scope

This chunk is a generated register-offset header slice for AMD DCN 3.5 display hardware. It contains only C preprocessor constants: each hardware register appears as a `#define reg... <offset>` plus a matching `#define reg..._BASE_IDX <segment-index>`. There are no functions, structs, enums, or executable statements in this range.

The requested range starts inside the `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec` address block. The block header is just before the chunk at lines 5261-5262, and its first registers are also in the previous chunk. This chunk ends inside `dce_dc_dio_dp_aux4_dispdec`; the rest of that AUX4 block continues after line 7889.

## Macro API Surface

The public API exposed by this chunk is the macro namespace used by DC/DMUB register-list code:

- `reg<REGISTER_NAME>` gives the register's per-segment offset.
- `reg<REGISTER_NAME>_BASE_IDX` gives the index into the DCN register-base table.
- Consumer code combines the two with macros such as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.

Visible consumer pattern:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` includes `dcn/dcn_3_5_0_offset.h` and defines `REG_OFFSET_EXP(reg_name)` as `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.
- Resource and hardware block initialization code elsewhere in `drivers/gpu/drm/amd/display` uses the same token-pasting convention to populate register offset tables.
- Field masks and shifts are not in this file; consumers pair these offsets with `dcn_3_5_0_sh_mask.h`.

## Address Blocks Covered

Main block families in this chunk:

- Lines 5277-5324: tail of `CNVC_CFG2`, with floating-point blue scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha registers for DPP2.
- Lines 5327-5654: DPP2 cursor, scaler, color-management, and DPP perfmon registers. This includes `CNVC_CUR2`, `DSCL2`, `CM2`, and `DC_PERFMON13`.
- Lines 5657-6066: DPP3 top, converter config, cursor, scaler, color-management, and DPP perfmon registers. This mirrors the DPP2 coverage with `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, `CM3`, and `DC_PERFMON14`.
- Lines 6069-6447: OPP instances 0-3 plus OPP top, DSC remap/forwarding, pipe CRC, buffer, DPG, formatter, and `DC_PERFMON16`.
- Lines 6450-7503: OPTC/OTG/ODM timing-generator area for ODM0-3, OTG0-3, OPTC miscellaneous, and `DC_PERFMON17`.
- Lines 7506-7705: DIO shared I2C, DIO miscellaneous/link control, HPD0-4 hotplug-detect blocks, and `DC_PERFMON18`.
- Lines 7708-7889: DP AUX0-4 register blocks. AUX0-3 are complete in this chunk; AUX4 is partial and stops at `regDP_AUX4_AUX_LS_STATUS_BASE_IDX`.

All macros in this slice use `_BASE_IDX 2`, indicating they resolve through the same DCN display-register base segment table entry, even though address-block comments list different local base addresses.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time expansion:

1. A DCN 3.5 consumer includes this offset header.
2. The consumer invokes a register-list macro containing logical register names.
3. Token-pasting constructs `reg...` and `reg..._BASE_IDX` names.
4. The consumer adds the offset to `ctx->dcn_reg_offsets[base_idx]` or an equivalent base table entry.
5. Later register read/write helpers use the resolved numeric MMIO address.

Because there is no C logic here, behavior depends entirely on consistency between these offset macros, the matching field-mask header, and the consumer register lists.

## State Represented

The file itself is stateless. The constants map mutable hardware state in these blocks:

- DPP2/DPP3 plane-processing state: format conversion, color keying, cursor colors, scaler coefficients, line-buffer power, gamut remap, gamma/degamma, and debug data.
- OPP state: output formatter clamp/dither/randomization, dynamic pixel generation, OPP buffer control, OPP pipe control, and pipe CRC capture/result registers.
- OPTC state: ODM input selection and OTG timing, blanking, sync, vertical update, vready, CRC, stereo, test pattern, double-buffer, global swap lock, and trigger registers.
- DIO state: DC I2C transaction/status registers, DIO link control/status, hotplug-detect interrupt/filter/timer registers, and DP AUX software/link-service/DPHY/GTC-sync state.
- Perfmon state: DC performance counter controls, counter values, and status for DPP2, DPP3, OPP, OPTC, and DIO domains.

## Dependencies

Direct dependencies are implicit through naming conventions rather than C declarations:

- The base index value depends on the platform-populated DCN register-base array, e.g. `ctx->dcn_reg_offsets[2]` in DMUB/DC consumers.
- Field-level access requires matching `reg...__FIELD` masks and shifts from `dcn_3_5_0_sh_mask.h`.
- Register-list macros in DC/DMUB source must name registers exactly as this header defines them. A typo or missing generated macro becomes a compile-time failure.
- Runtime correctness depends on the ASIC's actual DCN 3.5 register map matching these generated offsets.

## Risks

- The chunk boundaries are not semantic. The first visible line is a continuation of `CNVC_CFG2`, and the last visible block `DP_AUX4` is incomplete.
- The repeated instance families are easy to miscompare by eye. DPP2/DPP3, OPP0-3, OTG0-3, HPD0-4, and DP_AUX0-4 differ mainly by instance number and offset progression.
- Every register needs both the offset macro and `_BASE_IDX` macro. Missing one side breaks token-pasted consumers.
- Address gaps are present and likely correspond to reserved or absent registers; consumers must not assume dense offset ranges from this header.
- The address-block `base address` comments are documentation only. The compiled offsets come from the macro values plus `BASE_IDX`.
- Hand edits would be high risk because this file is generated and must stay synchronized with field masks, register-list macros, and hardware specifications.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`, including its address-block comment and the first `CNVC_CFG2` registers before `regCNVC_CFG2_FCNV_FP_SCALE_B`.
- Next chunk: owns the remainder of `dce_dc_dio_dp_aux4_dispdec`, including AUX4 DPHY, GTC-sync, and wake-control registers visible after line 7889.
- Other generated headers: field definitions for the registers in this chunk are in `dcn_3_5_0_sh_mask.h`, not in this offset header.
- Consumer code: the actual register access behavior is determined by DC/DMUB register tables and helpers outside this chunk, especially code that expands `reg...` and `reg..._BASE_IDX` into absolute MMIO addresses.


### chunk_deeb19afcea4_0004 lines 7890-10417

# Chunk Research: chunk_deeb19afcea4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 7890-10417

## Scope

This chunk is part of a generated AMD DCN 3.5 register-offset header. It contains preprocessor constants only: each hardware register is exposed as a `#define` for its register offset plus a matching `*_BASE_IDX` macro, almost always set to `2`. There are no C functions, types, conditionals, loops, or direct register accesses in this line range.

The slice contains 2,395 `#define` lines. It starts mid-block at `regDP_AUX4_AUX_SW_DATA` / `0x1fc6` and ends mid-block at `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL` / `0x2f11`.

## APIs and Register Macro Surface

The API surface is the macro namespace consumed by AMDGPU/DC display code and register-access helper tables. The visible families are:

- Tail of `DP_AUX4`: AUX software data, low-speed data, DPHY TX/RX control/status, GTC sync control/status, and PHY wake control.
- `VPG0` through `VPG4`: generic packet access/data, generic secondary packet frame/immediate update controls, status, memory power, ISRC access/data, and MPEG info registers.
- `AFMT0` through `AFMT4`: audio/video packet formatter registers for ACP, VBI, audio packet controls, audio info, IEC 60958 channel status, CRC, ramp controls, status, infoframe control, interrupt status, audio source control, and memory power.
- `DME0` through `DME4`: `DME_CONTROL` and `DME_MEMORY_CONTROL`.
- `DIG0` through `DIG4`: digital front-end/back-end, output CRC, test patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, TMDS controls, and DIG version registers.
- `DP0` through `DP4`: DisplayPort link, stream, DPHY, training, CRC, secondary data packet, audio M/N, MST/MSE, MSA timing, MSO, DSC, metadata, ALPM, GSP, auxless ALPM, and symbol-count registers.
- DCIO global/chip registers: generic DC registers, clock/ref-clock controls, UNIPHY link/channel crossbar controls, pinstraps, pattern generation, genlock/swaplock pads, soft reset, GPIO/DDC/HPD/GENLK groups, drive-strength and misc chip-level GPIO/control registers.
- `DCIO_UNIPHY0` through `DCIO_UNIPHY4`: reserved UNIPHY macro control ranges. `UNIPHY0` is visible only as an empty address-block marker in this chunk; `UNIPHY1` through `UNIPHY4` define contiguous `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` ranges.
- Start of `PWRSEQ0`: panel/power-sequencer GPIO enable and control macros.

Address-block comments visible in the chunk:

- `dce_dc_dio_dig0_vpg_vpg_dispdec`, base `0x154a0`
- `dce_dc_dio_dig0_afmt_afmt_dispdec`, base `0x154cc`
- `dce_dc_dio_dig0_dme_dme_dispdec`, base `0x15544`
- `dce_dc_dio_dig0_dispdec`, base `0x0`
- `dce_dc_dio_dp0_dispdec`, base `0x0`
- `dce_dc_dio_dig1_vpg_vpg_dispdec`, base `0x15930`
- `dce_dc_dio_dig1_afmt_afmt_dispdec`, base `0x1595c`
- `dce_dc_dio_dig1_dme_dme_dispdec`, base `0x159d4`
- `dce_dc_dio_dig1_dispdec`, base `0x490`
- `dce_dc_dio_dp1_dispdec`, base `0x490`
- `dce_dc_dio_dig2_vpg_vpg_dispdec`, base `0x15dc0`
- `dce_dc_dio_dig2_afmt_afmt_dispdec`, base `0x15dec`
- `dce_dc_dio_dig2_dme_dme_dispdec`, base `0x15e64`
- `dce_dc_dio_dig2_dispdec`, base `0x920`
- `dce_dc_dio_dp2_dispdec`, base `0x920`
- `dce_dc_dio_dig3_vpg_vpg_dispdec`, base `0x16250`
- `dce_dc_dio_dig3_afmt_afmt_dispdec`, base `0x1627c`
- `dce_dc_dio_dig3_dme_dme_dispdec`, base `0x162f4`
- `dce_dc_dio_dig3_dispdec`, base `0xdb0`
- `dce_dc_dio_dp3_dispdec`, base `0xdb0`
- `dce_dc_dio_dig4_vpg_vpg_dispdec`, base `0x166e0`
- `dce_dc_dio_dig4_afmt_afmt_dispdec`, base `0x1670c`
- `dce_dc_dio_dig4_dme_dme_dispdec`, base `0x16784`
- `dce_dc_dio_dig4_dispdec`, base `0x1240`
- `dce_dc_dio_dp4_dispdec`, base `0x1240`
- `dce_dc_dcio_dcio_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_chip_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_uniphy0_dispdec`, base `0x0`
- `dce_dc_dcio_dcio_uniphy1_dispdec`, base `0x360`
- `dce_dc_dcio_dcio_uniphy2_dispdec`, base `0x6c0`
- `dce_dc_dcio_dcio_uniphy3_dispdec`, base `0xa20`
- `dce_dc_dcio_dcio_uniphy4_dispdec`, base `0xd80`
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`, base `0x0`

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, grouped by generated `// addressBlock` comments.

The repeated DIG/DP/VPG/AFMT/DME layout shows the hardware-instance progression for display links 0-4. Within each instance, the generated offsets are mostly contiguous but include intentional gaps, for example between HDMI/DIG and TMDS ranges, or inside DP DPHY/MSE/ALPM groups. Consumers should treat these as authoritative literal offsets rather than deriving them arithmetically from visible neighboring macros.

## State and Data Model

The chunk models hardware MMIO state as compile-time constants:

- `reg...` macros are register offsets such as `0x2068`, `0x2242`, or `0x2cc1`.
- `reg..._BASE_IDX` macros provide the register base index for the access layer. In this chunk the visible base index value is consistently `2`.
- Address-block comments carry generated metadata: logical IP block name and base address. The offset macros already include the generated address-space placement used by this header, while the comment base addresses document the source block layout.

No mutable software state is introduced. All real state lives in hardware registers that external driver code reads or writes through these offsets.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Macro naming must match register-list macros, bitfield-mask/shift headers, and AMDGPU/DC access helpers elsewhere in the driver.
- The generated offsets are tied to DCN 3.5 hardware register layout. Changing a value or name can break register programming even if the C compiler still accepts the header.
- The `*_BASE_IDX` value is part of the register access contract. Consumers that combine register offset and base-index arrays require the pair to remain synchronized.

Visible cross-family dependencies include:

- VPG, AFMT, DME, DIG, and DP instance numbers align by link instance. For example, instance 2 uses `VPG2`, `AFMT2`, `DME2`, `DIG2`, and `DP2` blocks with DIG/DP base `0x920`.
- HDMI/TMDS macros are nested under `DIGn`, while DisplayPort link and secondary-data macros are under `DPn`; connector programming code may select one or both families depending on encoder mode.
- DCIO GPIO/DDC/HPD and UNIPHY control macros are shared infrastructure for physical link routing, hotplug, AUX/DDC, and PHY programming that sits below the per-link DIG/DP blocks.

## Risks

- The chunk starts in the middle of the `DP_AUX4` block. The address-block comment and earlier AUX4 macros are outside this range, so a merged report must connect this tail to the preceding chunk.
- The chunk ends immediately after `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`, without its matching `_BASE_IDX` line in the requested range. That pair likely continues in the next chunk and should be reconciled there.
- Generated macro families are highly repetitive. Copy/paste or generator mistakes can be subtle: instance suffix, offset, or base-index mismatches may compile but target the wrong hardware register.
- Some address comments have base `0x0` while macros are nonzero, and several blocks share the same base comment, such as DIG/DP pairs for the same instance. Consumers should not infer absolute addressing from comments alone without the register access layer's base-index semantics.
- `DCIO_UNIPHY0` appears as an address-block marker with no register macros in this line range, while `UNIPHY1` through `UNIPHY4` define reserved ranges. This may be intentional because `UNIPHY0` was defined in an earlier chunk, but it is a cross-chunk boundary risk.
- `UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` names expose reserved hardware control offsets. External code should avoid assigning undocumented semantics from the placeholder names.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DP_AUX4` address block metadata and earlier AUX4 registers before `regDP_AUX4_AUX_SW_DATA`.
- Following chunk: continuation of `PWRSEQ0`, including the expected `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL_BASE_IDX` and additional power-sequencer registers.
- Earlier/later chunks for other instances: this chunk covers links 0-4 for many DIO families, but any instance 5 or additional AUX/DDC/PWRSEQ families must be checked outside this range.
- Bitfield definitions for these offsets are not in this chunk. Field-level behavior should be resolved against the matching DCN 3.5 mask/shift headers and the driver code that uses these macros.


### chunk_cef23968343d_0005 lines 10418-13010

# Chunk Research: chunk_cef23968343d_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 10418-13010

## Scope

This chunk is a generated-style register offset header segment for AMD DCN 3.5 display hardware. It contains only preprocessor constants: register offset macros named `reg...` and paired `reg..._BASE_IDX` macros that identify the register aperture/base index. There are no functions, structs, enums, local variables, or executable C statements in this range.

The slice starts inside the `PWRSEQ0` register block at `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL_BASE_IDX` and continues through the beginning of the `dce_dc_mpc_mpc_cfg_dispdec` block, ending at `regMPC_CRC_RESULT_GB`.

## API Surface

The public surface is the macro namespace exported by this header. In this line range there are 2,377 `#define` lines: 1,189 register offset definitions and 1,188 `_BASE_IDX` companion definitions. The single mismatch is caused by a duplicate `regAPG1_APG_PACKET_CONTROL` definition at lines 11560-11561.

Major macro groups visible in this chunk:

- Power sequencing and panel/backlight PWM: tail of `PWRSEQ0`, full `PWRSEQ1`.
- DSC compressor instances `DSC0` through `DSC3`: top control, DSCCIF config, DSCC config/status/interrupts, PPS config registers `0..22`, memory power, error/stat counters, rate buffer fullness, and debug bus rotation.
- DSC perfmon instances `DC_PERFMON19` through `DC_PERFMON22`.
- Display writeback `DWB` and `FC` blocks: clock/memory power, flow control, source/window size, update control, CRC, output control, backpressure, host read, overflow, soft reset, HDR/gamut remap, OGAM LUT and RAM A/B region controls.
- DCHVM host virtualization/memory/IOMMU control.
- HPO DisplayPort stream encoder instances 0-3: `DP_STREAM_ENC`, `APG`, `DME`, `VPG`, `DP_SYM32_ENC`, link encoder for instances 0-1 in this range, and DPHY SYM32 blocks for instances 0-1.
- MPC composition blocks: `MPCC0` through `MPCC3`, MPCC OGAM instances `0..3`, and the beginning of MPC global config/CRC registers.

All register definitions in the DC display/HPO/DSC/DWB/HVM part use `_BASE_IDX 2`. The MPC/MPCC and MPCC OGAM part switches to `_BASE_IDX 3`, starting at `regMPCC0_MPCC_TOP_SEL_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

- `addressBlock` comments group contiguous macro runs by hardware block and nominal base address.
- Register offsets generally increase monotonically within a block, with gaps where undocumented or unused addresses are omitted.
- Repeated hardware instances use the same register naming pattern with instance-specific prefixes and shifted offset ranges.

Consumers impose control flow externally by including this header and passing these macros into AMDGPU/DC register access helpers, register tables, or generated register-list initializers.

## State Modeled

Although the chunk contains no C state, the macros map to mutable hardware state:

- Panel power, GPIO power-sequence, and backlight PWM control/state.
- DSC state including configuration, PPS payload registers, interrupt/status bits, memory power, compression error metrics, rate buffer fullness, and debug selection.
- Perfmon counter state for DSC and writeback blocks.
- DWB capture/output pipeline state including flow control, CRC, HDR multiplier, gamut-remap matrices, and OGAM LUT/RAM parameters.
- HPO DP output state including stream encoder mux/audio/clock FIFO controls, audio packet generator state, generic packet/VPG state, DME control, symbol encoder MSA/SDP/video/CRC/panel replay/symbol count state, and DPHY training/VC/SAT/CRC/error counters.
- MPC blending/composition state including MPCC input selection, OPP assignment, blend gains, background color, update lock selection, MPCC memory power/status, per-MPCC OGAM LUT/RAM and gamut-remap matrices, and global MPC clock/reset/CRC selection.

## Dependencies

This file depends on generated ASIC register naming conventions used throughout AMD DC headers:

- Consumers expect every non-`_BASE_IDX` register macro to have a same-prefix `_BASE_IDX` macro.
- The numeric offset values are meaningful only with the base index dispatch used by the AMD register access layer. In this chunk, base index `2` and base index `3` must be routed to different register address spaces.
- Field masks/shifts are not defined here. Correct bit-level programming depends on companion mask/shift headers for the same DCN 3.5 ASIC register set.
- The repeated instance layout depends on adjacent chunks for earlier/later instances and for complete block coverage. This chunk begins after the start of `PWRSEQ0` and ends before the full `MPC` config block is listed.

## Risks

- The duplicate `#define regAPG1_APG_PACKET_CONTROL 0x3707` is harmless to the C preprocessor because the replacement text is identical, but it is a risk for parsers, documentation generators, or scripts that assume one macro definition per symbol.
- Chunk boundaries split logical hardware blocks: `PWRSEQ0` is already in progress at line 10418, and `MPC` global config continues after line 13010. A per-file summary must merge across neighboring chunks to avoid treating these as complete local blocks.
- The base index transition from `2` to `3` is operationally important. Using the right offset with the wrong base index would target the wrong MMIO space.
- Register names are highly patterned but not fully uniform across blocks. For example, DME instances are numbered `6..9` while their enclosing HPO stream encoder instances are `0..3`, so code that derives one instance number from the other by string matching can be wrong.
- Offset gaps are intentional in generated register maps. Consumers should not infer absent registers from numeric gaps without checking the authoritative hardware description.

## Unresolved Cross-Chunk References

- The start of `PWRSEQ0` is outside this chunk; earlier lines likely define `regPWRSEQ0_DC_GPIO_PWRSEQ_EN` and `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`.
- The full `MPC` global configuration block continues after line 13010; only clock, reset, CRC control/select, `MPC_CRC_RESULT_AR`, and the first line for `MPC_CRC_RESULT_GB` are visible here.
- Companion mask/shift definitions for these offsets are not in this chunk and must be resolved in the matching `*_mask.h` or related generated headers.
- Runtime use sites are outside this header. The chunk itself does not reveal which DCN 3.5 driver paths program each register, only the macro API they can use.


### chunk_485531f8eafc_0006 lines 13011-15279

# Chunk Research: chunk_485531f8eafc_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 13011-15279

## Scope

This chunk is a generated AMD DCN 3.5 register-offset header slice. It contains only preprocessor constants of the form `reg*_BASE_IDX` and `reg*` offset values, plus address-block comments. There are no C functions, data structures, statements, or runtime control-flow constructs in this range.

The chunk starts in the tail of `dce_dc_mpc_mpc_cfg_dispdec` and runs through the final DIO/DIG register blocks and the file closing `#endif`. Because the first visible line is `regMPC_CRC_RESULT_GB_BASE_IDX`, the associated `regMPC_CRC_RESULT_GB` definition and the address-block comment are in the previous chunk.

## APIs And Provided Symbols

The public surface is a large set of C preprocessor macros consumed by AMDGPU DC display code. Each hardware register normally has:

- `reg<NAME>`: a register offset value.
- `reg<NAME>_BASE_IDX`: a base-index selector used with AMD register access tables/macros.

Visible address blocks and notable macro families:

- Tail of `dce_dc_mpc_mpc_cfg_dispdec`, base `0x0`, visible lines 13011-13067: MPC CRC/perf/status/vupdate-lock and `regMPC_DWB0_MUX`. All visible MPC cfg base indexes are `3`.
- `dce_dc_mpc_mpc_ocsc_dispdec`, base `0x0`, lines 13070-13209: MPC output mux, denorm clamp/control, and per-output CSC coefficient/mode registers for outputs 0-3. Base indexes are `3`.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, base `0x17e1c`, lines 13212-13231: `DC_PERFMON15` counter control/state/value registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_afmt_afmt_dispdec`, base `0x2646c`, lines 13234-13275: `AFMT5` HDMI audio/metadata packet, 60958 channel status, CRC, interrupt/status, source, and memory-power registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`, base `0x264c4`, lines 13278-13299: `VPG5` generic packet access/data, frame/immediate update, status, memory-power, ISRC, and MPEG info registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_dme_dme_dispdec`, base `0x264f0`, lines 13302-13307: `DME5_DME_CONTROL` and memory control. Base indexes are `3`.
- `dce_dc_hpo_hpo_top_dispdec`, base `0x2790c`, lines 13310-13315: HPO top clock and hardware control. Base indexes are `3`.
- `dce_dc_hpo_dp_stream_mapper_dispdec`, base `0x27958`, lines 13318-13327: `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3`. Base indexes are `3`.
- `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`, base `0x1a698`, lines 13330-13349: `DC_PERFMON23` counter control/state/value registers. Base indexes are `3`.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, bases `0x0`, `0x104`, `0x208`, `0x30c`, lines 13353-13846: four ABM instances with matching register layouts for backlight PWM levels, ABM control, ACE offsets/thresholds, histogram/luma statistics, sampling, histogram bins/results 1-24, and master lock. Base indexes are `3`.
- `dce_dc_hpo_hdmi_link_enc0_dispdec`, base `0x2656c`, lines 13849-13854: HDMI link encoder control and clock control. Base indexes are `3`.
- `dce_dc_hpo_hdmi_frl_enc0_dispdec`, base `0x26594`, lines 13857-13866: HDMI FRL config, buffer status, and memory control. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_dispdec`, base `0x2634c`, lines 13869-13880: HDMI stream encoder clock, input mux, and clock-ramp FIFO status/control registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_tb_enc0_dispdec`, base `0x2637c`, lines 13883-13960: HDMI TMDS/transport block encoder control, pixel/packet/ACR/VBI/GC/generic packets, data island buffer, metadata, active/blanking, CRC, encryption, mode, FIFO status, and memory control registers. Base indexes are `3`.
- `dce_dc_mpc_mpcc_mcm0_dispdec` through `dce_dc_mpc_mpcc_mcm3_dispdec`, bases `0x0`, `0x240`, `0x480`, `0x6c0`, lines 13963-15088: four MPCC MCM instances with repeated color-management register layouts. Each includes shaper control/offset/scale/LUT index/data/write mask, shaper RAM A/B start/end/region registers, 3D LUT mode/index/data/read-write/output normalization/offsets, 1D LUT controls/data, 1D LUT RAM A/B curve parameters and regions, and memory power control. Base indexes are `3`.
- `dce_dc_dlpc_dlpc_dispdec`, base `0x0`, lines 15091-15108: DLPC enable, current count, OPTC snapshot, power-up, OTG resync, DCN ZSC/LONO power-up, spare, and counter-init registers. Base indexes are `2`.
- `dce_dpia_dpia_mu0_dpiadec`, base `0x72000`, lines 15111-15178: DPIA MU clock/reset controls for ports 0-3, TPI status/credits, interrupt control/status/ack, RBBMIF timeout/status, microsecond reference, port adapter status, glue control, perf-count controls/index/data, and spare. Base indexes are `3`.
- `dce_dc_hda_azcontroller_azdec`, base `0x0`, lines 15181-15222: HDA AZ controller CORB/RIRB pointers/control/status/size, immediate command/response, DMA position base, and wall-clock alias. Most base indexes are `0`; `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` is `1`.
- `dce_dc_hda_azendpoint_azdec` and `dce_dc_hda_azinputendpoint_azdec`, bases `0x0`, lines 15225-15238: HDA endpoint immediate command output/input interface data and index aliases. Base indexes are `0`.
- `dce_dc_dio_dio_dpia_mux0_dispdec` through mux3, bases `0x14de0`, `0x14de4`, `0x14de8`, `0x14dec`, lines 15241-15262: one `DIO_DPIA_MUX_CONTROL` register per mux. Base indexes are `2`.
- `dce_dc_dio_dig_stream_mapper_dispdec`, base `0x0`, lines 15265-15276: `DIG0_STREAM_MAPPER_CONTROL` through `DIG4_STREAM_MAPPER_CONTROL`. Base indexes are `2`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor simply exposes constants during compilation. Any behavioral sequencing is imposed by consumers elsewhere in the AMDGPU display driver, for example code that programs MPC color processing, ABM, HPO HDMI packet generation, DPIA MU, HDA audio, DIO muxing, or DIG stream mapping.

The only compile-time boundary visible here is the final `#endif`, which closes an include guard opened earlier in the file. This chunk does not show the guard name.

## State Model

The macros name MMIO register offsets and base-index selections. They do not hold mutable software state, but they map to mutable hardware state when used by register read/write helpers.

Important state domains represented here:

- MPC output composition state: mux selection, denormalization, CSC coefficient banks A/B, CRC/performance status, and vupdate lock sets.
- HPO HDMI/DP state: stream mapping, audio formatting, packet/metadata generation, FRL/link encoder configuration, CRC, encryption, FIFO, and memory-power controls.
- ABM state per OPP instance: PWM/backlight target/current/final levels, ACE parameters, luma/histogram statistics, update/sample rates, and lock controls.
- MPCC MCM state per MPCC instance: shaper LUTs, 3D LUTs, 1D LUTs, RAM A/B region definitions, per-channel offsets/scales, and MCM memory power.
- DLPC state: enable/count/snapshot/resync and power-up controls.
- DPIA MU state: port clocks/resets, adapter/TPI status, interrupts, timeouts, microsecond reference, and performance counters.
- HDA AZ audio state: CORB/RIRB command/response ring registers, immediate command interfaces, DMA position, wall-clock alias, and endpoint command data/index aliases.
- DIO/DIG routing state: DPIA mux control and DIG stream mapper controls.

## Dependencies

This header depends on consumers including it together with matching DCN 3.5 shift/mask headers or register-list tables. The constants by themselves do not define fields; field layout is resolved in companion files such as generated `*_sh_mask.h` headers or higher-level register descriptor tables.

The `_BASE_IDX` values are significant dependencies on the AMD register access framework. In this chunk, most DC/MPC/HPO/OPP/DPIA/MPCC symbols use base index `3`; DLPC and DIO/DIG stream mapper symbols use base index `2`; most AZ HDA controller/endpoint symbols use base index `0`; the AZ wall-clock alias uses base index `1`. Consumers must preserve the pairing of offset macro and base-index macro.

The repeated instance families imply array-like consumers elsewhere:

- ABM instances 0-3 have identical logical layouts at successive offset ranges.
- MPCC MCM instances 0-3 have identical logical layouts at larger strides.
- DIO DPIA mux instances 0-3 and DIG stream mapper instances 0-4 are likely indexed by link/engine selectors.

## Risks

- The chunk begins mid-address-block. Any per-block summary must merge with the previous chunk to recover the full `dce_dc_mpc_mpc_cfg_dispdec` block and the missing `regMPC_CRC_RESULT_GB` offset line.
- Register names are extremely repetitive. Manual edits or generated-diff review are prone to off-by-one instance errors, especially across ABM0-3 and MPCC_MCM0-3.
- Offset/base-index pairs must remain aligned. A wrong `_BASE_IDX` can point otherwise correct offsets at the wrong MMIO aperture.
- HDA AZ controller aliases intentionally share offsets: several CORB/RIRB and immediate command macros map to the same numeric offsets with different semantic names. Duplicate offsets are not automatically defects here.
- Some visible address-block comments have base address `0x0` while emitted offsets are nonzero. The comments and offsets should be interpreted through the generator/register-access scheme, not as standalone physical addresses.
- The final `#endif` appears in this chunk. Any automated splitter/merger must avoid treating later chunks as part of the same include guard because this is the end of the source file.

## Unresolved Cross-Chunk References

- The include guard opening and file-level comments are outside this range.
- The start of `dce_dc_mpc_mpc_cfg_dispdec` is outside this range, including `regMPC_CLOCK_CONTROL`, `regMPC_SOFT_RESET`, `regMPC_CRC_CTRL`, `regMPC_CRC_SEL_CONTROL`, `regMPC_CRC_RESULT_AR`, and the missing `regMPC_CRC_RESULT_GB` offset paired with line 13011.
- Companion field shift/mask definitions for all registers are outside this file chunk and are required to understand bit-level behavior.
- Runtime users that program these registers are outside this header. This chunk identifies hardware register API surface but cannot determine ordering, locking, or error handling in consumers.

