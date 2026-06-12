# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ecd8a3c8d82b_0001: lines 1-2401
- chunk_92c039e346bd_0002: lines 2402-4864
- chunk_90180a85151e_0003: lines 4865-7531
- chunk_1f33a0407907_0004: lines 7532-10051
- chunk_8129f2e8b843_0005: lines 10052-12582
- chunk_89813829915f_0006: lines 12583-15097
- chunk_eb6a65f90d9e_0007: lines 15098-17607
- chunk_090292f5e00a_0008: lines 17608-20121
- chunk_32c83e061761_0009: lines 20122-22636
- chunk_0537af5eb169_0010: lines 22637-25152
- chunk_cb58b8e17f14_0011: lines 25153-27742
- chunk_c3b2a0d0213f_0012: lines 27743-30221
- chunk_ea415d94f8e2_0013: lines 30222-32647
- chunk_1ebcd573f601_0014: lines 32648-35030
- chunk_3b8395f425ea_0015: lines 35031-37441
- chunk_355eed6b0cc9_0016: lines 37442-39849
- chunk_061effee553b_0017: lines 39850-42196
- chunk_99ade8eed716_0018: lines 42197-44716
- chunk_a96252ea8b93_0019: lines 44717-47169
- chunk_f79bf09cf3c5_0020: lines 47170-49549
- chunk_348c5045c75a_0021: lines 49550-52174
- chunk_4e0bc640b78f_0022: lines 52175-55372
- chunk_1db37fa37188_0023: lines 55373-57744
- chunk_c88ac1061671_0024: lines 57745-60106
- chunk_9578c7460712_0025: lines 60107-62071

## Synthesized Findings

### chunk_ecd8a3c8d82b_0001 lines 1-2401

# Chunk Research: chunk_ecd8a3c8d82b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 1-2401

## Scope

This chunk is the opening slice of a generated AMD DCN 3.1.5 shift/mask header. It contains the MIT-style AMD copyright/license header, the `_dcn_3_1_5_SH_MASK_HEADER` include guard, and generated C preprocessor constants for hardware register fields. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible API is the macro namespace used by AMD display register helpers: `<REGISTER>__<FIELD>__SHIFT` gives a field bit position and `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask. Within lines 1-2401 there are 2,165 `#define` lines: 1 include-guard define, 1,085 `__SHIFT` constants, and 1,079 `_MASK` constants. The six-shift difference is caused by the requested boundary ending inside `DC_PERFMON2_PERFCOUNTER_STATE`, after `PERFCOUNTER_STATE_SEL2__SHIFT` and before the remaining shifts and masks.

## APIs And Data Defined

- DCCG/display clock fields under `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec`: `DENTIST_DISPCLK_CNTL`, PHYPLL pixel-clock resync controls A-E, DP/DTB DTO enable/phase/modulo registers, clock-gating delay controls, DCCG gate-disable controls, DCCG perfmon controls, DCCG deep-sleep/GTC DTO registers, SYMCLK and HDMISTREAM clock controls, DCCG soft-reset, test-clock selection, and audio DTO source/phase/modulo fields.
- OTG pixel-rate programming fields for instances 0-3: `OTG*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, and `OTG*_PHYPLL_PIXEL_RATE_CNTL`. These expose DTO enable/status, DP DTO disable, add/drop pixel, half-rate, pipe DTO source, FIFO error, error count, and DTBCLK DTO divider fields.
- DSC/DPP clock DTO fields: `DSCCLK*_DTO_PARAM`, `DSCCLK_DTO_CTRL`, `DPPCLK*_DTO_PARAM`, and `DPPCLK_DTO_CTRL`, including per-instance enable and double-buffer enable bits.
- VSync counter/latch fields: `DCCG_VSYNC_OTG0_LATCH_VALUE` through `DCCG_VSYNC_OTG5_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, and `DCCG_VSYNC_CNT_INT_CTRL`. These define latch enable, trigger selection, interrupt status/clear, and mask bits for OTG0-OTG5.
- DC perfmon 0 and 1 complete register groups: `DC_PERFMON{0,1}_PERFCOUNTER_CNTL`, `CNTL2`, `STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, current-value interrupt/status/ack fields, and high/low read fields.
- DMCU control, firmware, RAM access, interrupt, communication, and counter fields under `dce_dc_dmu_dmcu_dispdec`: `DMCU_CTRL`, `DMCU_STATUS`, firmware start/end/ISR/checksum registers, ERAM/IRAM access controls and data, software/internal interrupt trigger/status, static-screen interrupts, interrupt-to-host masks, interrupt-to-uC masks, XIRQ/IRQ select registers, DMCU scratch, ABM interrupt counters, microcontroller clock gating, master/slave communication data/command/control registers, perfmon interrupt masks/selectors, DPRX interrupt masks/selectors, and continuation registers.
- DMCUB/RBBMIF security and timeout fields: `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`.
- The chunk starts the `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec` block with full `DC_PERFMON2_PERFCOUNTER_CNTL` and `CNTL2` definitions, then cuts into `DC_PERFMON2_PERFCOUNTER_STATE`.

## Control Flow

There is no local runtime control flow. The effective flow is generated-header expansion:

1. A DCN 3.1.5 consumer includes `dcn_3_1_5_offset.h` and this `dcn_3_1_5_sh_mask.h`.
2. Register table macros such as `SR`, `CLK_SF`, `DCCG_SF`, `DMCU_SF`, or related token-pasting helpers select the register offset from the offset header and the field shift/mask from this header.
3. Runtime driver code uses those composed definitions through `REG_READ`, `REG_WRITE`, `REG_UPDATE`, `REG_GET`, `REG_SET`, `REG_WAIT`, or similar AMD display accessors.
4. Hardware effects occur only at those call sites; this chunk only defines compile-time constants.

Visible cross-file uses confirm the pattern: `dmub/src/dmub_dcn315.c` and `dc/irq/dcn315/irq_service_dcn315.c` include both the DCN 3.1.5 offset header and this shift/mask header. Generic and neighboring DC code also names fields from this range, such as `DENTIST_DISPCLK_CNTL` in clock-manager/DCCG paths, `OTG0_PIXEL_RATE_CNTL` in clock-source and debug-state paths, `DMCU_CTRL` in DMCU helpers, and `RBBMIF_TIMEOUT_DIS` in hardware-sequencer timeout handling.

## State And Data Effects

- The header declares no storage and mutates no C state.
- The constants indirectly define the layout of MMIO hardware state for display clocks, DCCG DTOs, PHYPLL pixel resync, DPP/DSC/DTB/DP/audio DTOs, VSync counters, DC perfmon counters, DMCU firmware/RAM/interrupt/communication state, DMCUB RBBMIF security, and RBBMIF timeout handling.
- Consumer writes using these fields can enable or disable clock paths, select clock sources, program DTO ratios, trigger or mask DMCU/host interrupts, acknowledge latched events, configure firmware-visible communication registers, disable timeout clients, or control performance counters.
- Consumer reads using these fields can decode done/status toggles, enable status, FIFO/error counters, VSync latch state, performance counter state, DMCU internal interrupt status, timeout clients, invalid RBBMIF access state, and communication register bytes.
- Repeated instance naming is stateful even though the macros are static. `OTG0` through `OTG3`, `DP_DTO0` through `DP_DTO3`, `DPPCLK0` through `DPPCLK3`, `DC_PERFMON0` through the partial `DC_PERFMON2`, and many OTG/VBLANK/ABM/DCPG interrupt fields must be paired with the matching register offset instance.

## Dependencies

- Depends on the matching register-offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this file supplies field positions but not MMIO addresses.
- Depends on AMD display register-access macro conventions that paste register and field tokens into `__SHIFT` and `_MASK` macro names.
- Depends on the generated ASIC register database for legal field widths, reset values, access types, write-one-clear behavior, and enumerated field meanings. This header does not encode those semantics beyond names and masks.
- Depends on standard C preprocessor integer constant semantics. Many masks use high bits or full-width `0xFFFFFFFFL`, so consumers need unsigned-width-safe composition and extraction.
- Integration points visible from repository search include `dmub_dcn315.c` for DMUB register tables, `irq_service_dcn315.c` for DCN 3.1.5 interrupt source wiring, generic DCE/DCCG/DMCU/HWSS helpers for shared register families, and debug structures that record fields such as DENTIST and OTG pixel-rate state.

## Risks And Invariants

- Manual edits are high risk. These macros are hardware ABI data; an incorrect shift or mask can compile cleanly while programming the wrong MMIO bits at runtime.
- Shift/mask pairing is an invariant for complete register fields. This chunk intentionally violates local parity only at its end because `DC_PERFMON2_PERFCOUNTER_STATE` continues after line 2401.
- Field names containing `STATUS`, `CLEAR`, `ACK`, `MASK`, `DISABLE`, `FORCE`, `ENABLE`, `RESET`, `TIMEOUT`, and `INT` are behaviorally sensitive. A correct bit position used in the wrong read/modify/write pattern can accidentally clear events, leave interrupts masked, disable clocks, or hide timeout clients.
- Several registers expose full 32-bit values, including DTO phase/modulo, latch values, perfmon low/current values, scratch registers, and RBBMIF status. Access helpers should not treat those as narrow fields or preserve stale bits around full-register writes.
- Repeated register blocks are easy to mis-pair. For example, `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_CONTINUE`, `_2`, and matching XIRQ/IRQ selector variants have similar field names but different semantic windows and bit positions.
- The generated macro names include legacy or hardware-specific spellings such as `DCCG_AUDIO_DTO0_MODULE`/`DCCG_AUDIO_DTO1_MODULE`; consumers must use the generated names exactly rather than inferred spelling variants.
- `RBBMIF_TIMEOUT_DIS` covers clients 0-31 and `RBBMIF_TIMEOUT_DIS_2` covers clients 32-38. Code that assumes only one timeout-disable register can leave higher clients enabled.

## Unresolved Cross-Chunk References

- Lines after 2401 complete `DC_PERFMON2_PERFCOUNTER_STATE` and continue the rest of the DC perfmon/DMCU/DCN 3.1.5 register field map.
- The matching offsets for every register named here are outside this chunk in `dcn_3_1_5_offset.h`.
- Higher-level programming sequences for DCCG clock changes, DTO programming, DMUB/DMCU firmware interaction, interrupt handling, perfmon setup, and timeout management are in driver C files outside this generated header.
- Legal values for source-select, run-enable mode, perfcounter event, interrupt route, DMCU internal interrupt code, RBBMIF security/trust level, and similar multi-bit fields are not defined in this chunk.
- The file-level include guard closes near the end of the full 62,071-line header, far outside this first chunk.


### chunk_92c039e346bd_0002 lines 2402-4864

# Chunk Research: chunk_92c039e346bd_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 2402-4864

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header slice. It contains preprocessor constants only: each hardware register field is represented as paired `__SHIFT` and `MASK` macros. There are no C functions, data structures, inline helpers, or executable statements in this range.

The slice starts inside the `DC_PERFMON2` register group, covers the DMU interrupt handler/controller, DMU misc, display power-gating, DMCUB firmware interface, DWB top and color-processing blocks, and ends inside the `DC_PERFMON3_PERFMON_CNTL2` register group.

## APIs And Register Surface

- Public compile-time API is the macro naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code includes this file and passes these constants into AMD display register helpers to build read-modify-write masks and field values.
- Lines 2402-2493 finish `DC_PERFMON2` fields: counter state selectors, monitor control, control2, counter-value interrupt/status/ack bits, low/high counter value fields, and read selectors.
- Lines 2498-3502 define `dce_dc_dmu_ihc_dispdec` fields: GPU timer start/read controls plus interrupt-destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP perf counters, MPC, OPP, OPTC/OTG0-5, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO.
- Lines 3504-3568 define `dce_dc_dmu_dmu_misc_dispdec` fields: pipe disable, DMU clock gating/status, DMU memory power control, DMCU/SMU interrupt message fields, Z-state/SOC access controls, deep-sleep force controls, and ZSC status bits.
- Lines 3569-3644 define `dce_dc_dmu_dc_pg_dispdec` fields: domain power-gating config/status for domains 0-3 and 16-18, plus `DC_IP_REQUEST_CNTL`.
- Lines 3645-4106 define `dce_dc_dmu_dmcub_dispdec` fields: DMCUB region offsets/top addresses, region3 CW0-CW7 base/top/offset registers, interrupt enable/ack/type, external interrupt context/ack, fault addresses, security controls, memory QoS, inbox/outbox base/size/read/write pointers, timers, scratch registers, main DMCUB control, GPINT data, light-sleep wake interrupt, memory power control, current timer, processor ID, and DMCUB soft reset in `DMCUB_CNTL2`.
- Lines 4107-4240 define `dce_dc_wb0_dispdec_dwb_top_dispdec` fields: DWB enable/clock gating, DWB memory power, frame-capture mode/flow/window/source sizing, update lock/pending, CRC controls/masks/values, output clamp/format, MMHUBBUB backpressure counters, host read rate, overflow status/counter, soft reset, and debug selection.
- Lines 4241-4780 define `dce_dc_wb0_dispdec_dwbcp_dispdec` fields: HDR multiplier, gamut remap mode/coefficient format, two 3x4 gamut remap matrices, output gamma controls, LUT index/data/control, RAM A and RAM B start/end/offset controls for B/G/R channels, and paired region descriptors for regions 0-33.
- Lines 4781-4864 begin `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` for `DC_PERFMON3`, covering counter control, control2, counter states, monitor control, and the first two fields of monitor control2 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. The implied flow is a compile-time register-access flow:

1. A DCN 3.1.5 source file includes `dcn_3_1_5_sh_mask.h` together with matching register-address headers.
2. Local register tables or generated helper macros bind register names to these `SHIFT` and `MASK` constants.
3. Runtime code reads or writes memory-mapped registers, using the mask to isolate a field and the shift to encode or decode the field value.
4. Hardware then interprets the resulting register bits for interrupt routing, firmware mailbox state, power gating, DWB capture/color behavior, or performance monitoring.

This header does not sequence register writes itself; ordering constraints live in the AMD display driver code and in the hardware programming model outside this range.

## State And Invariants

- The state represented here is hardware register layout, not C-owned memory. Correctness depends on every macro matching the DCN 3.1.5 register specification exactly.
- Most fields are paired: every visible `__SHIFT` macro is expected to have a matching `_MASK` macro with the same register/field spelling. Driver helpers rely on that naming symmetry.
- Bit fields are packed into 32-bit register words. Masks use `L` suffix constants such as `0xFFFFFFFFL`, `0x80000000L`, and narrower packed masks.
- Many interrupt-destination registers encode one-bit route selectors per interrupt source. Examples include DMU mailbox/timer/GPINT/fault sources, DCHUB/DPP/MPC/OTG/DIG/HPD/AUX/DSC sources, and perf counter interrupts.
- Repeated domain/register families are intentionally patterned: `DOMAIN*_PG_CONFIG` and `DOMAIN*_PG_STATUS`; DMCUB region `0/1/2/4/5/6/7`; DMCUB region3 `CW0-CW7`; DWB OGAM RAM A/B regions `0_1` through `32_33`.
- The chunk begins and ends mid-family. `DC_PERFMON2_PERFCOUNTER_CNTL` and part of `DC_PERFMON2_PERFCOUNTER_STATE` are defined before line 2402; `DC_PERFMON3_PERFMON_CNTL2` continues after line 4864.

## Dependencies

- Direct consumers in this tree include DCN 3.1.5-specific AMD display code that includes this header, such as `dmub_dcn315.c`, `irq_service_dcn315.c`, GPIO factory/translation code, and `dcn315_resource.c`.
- The macros depend on matching DCN 3.1.5 register address definitions, normally provided by companion `dcn_3_1_5_*` headers. A mask without the matching address macro is not sufficient to access hardware.
- DMCUB fields depend on the display microcontroller firmware protocol: inbox/outbox pointers, GPINT data, scratch registers, fault registers, and security/reset controls must agree with firmware expectations.
- Interrupt-destination fields depend on IRQ service tables and interrupt source IDs elsewhere in the driver. These macros only define destination bits, not the mapping from kernel IRQ handlers to hardware events.
- DWB color/gamma fields depend on display writeback programming code and color-management data structures that compute matrices, LUT regions, offsets, slopes, and format/clamp values.
- Hardware power and clock fields depend on surrounding power-management code and sequencing. The header only exposes force, disable, state, and gate/status bit positions.

## Risks And Edge Cases

- Manual edits are high risk. A one-bit shift or mask error can route interrupts to the wrong destination, miss an ack/status bit, corrupt DMCUB mailbox pointers, or program writeback color/gamma incorrectly.
- The chunk contains many repeated macro families. Copy/paste errors are easy to miss because adjacent masks often differ only by nibble or register index.
- Some registers combine command, status, ack, and interrupt-type fields in one word, especially perfmon, DMCUB interrupt, and DWB overflow registers. Callers must avoid clearing sticky status or ack bits unintentionally during read-modify-write updates.
- Full-width masks such as `0xFFFFFFFFL` represent whole-register payload fields, while high-bit masks such as `0x80000000L` may be signed if handled carelessly outside unsigned register helper paths.
- DMCUB memory-region offset fields are split across low and high registers, with some low offsets shifted by `0x8`. Address programming must preserve alignment and high/low composition outside this header.
- DWB OGAM RAM A/B region tables use compact paired-region descriptors. Incorrect offsets or segment counts can distort the output gamma transfer function for writeback.
- The header is ASIC-specific. Reusing these masks for nearby DCN versions can be wrong even when register names match; nearby headers show similar but not always identical DMCUB control fields.

## Unresolved Cross-Chunk References

- The beginning of `DC_PERFMON2` is in the previous chunk, including earlier counter-control fields required to describe the full perfmon2 API.
- `DC_PERFMON3_PERFMON_CNTL2` is cut off at line 4864; later fields and masks for that register are in the next chunk.
- Register address macros, register-offset tables, and generated `*_MASK_SH_LIST` style aggregations are outside this chunk, so this report cannot verify every consumer binding.
- Runtime programming order for interrupt routing, power-gating, DMCUB boot/mailbox setup, and DWB color programming is implemented in C source outside this generated header.
- The source generator or hardware register database that produced this header is not visible in this slice; provenance and regeneration rules require cross-file or external build-system context.


### chunk_90180a85151e_0003 lines 4865-7531

# Chunk Research: chunk_90180a85151e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 4865-7531

## Scope

This chunk is a generated register bitfield metadata slice from the DCN 3.1.5 shift/mask header. It contains only C preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for hardware registers. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `DC_PERFMON3_PERFMON_CNTL2` register definition: the first two visible lines are `PERFMON_RUN_ENABLE_START_SEL` and `PERFMON_RUN_ENABLE_STOP_SEL` shifts, while the earlier `PERFMON_CNTOFF_INT_TYPE` and `PERFMON_CLK_ENABLE` shifts are just before the chunk. The range ends inside the `DCN_VM_CONTEXT8_*` register family after `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32`; the remaining context-8 page table address macros continue after line 7531.

Major address blocks visible in this chunk:

- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA, VGA register file, palette/DAC, CRTC/SEQ/GRPH indexed ports, display-pipe VGA controls, source selection.
- `dce_dc_mmhubbub_vgaif_dispdec`: MCIF global controls and outstanding counters.
- `dce_dc_mmhubbub_mcif_wb0_dispdec`: writeback MCIF buffer manager, four writeback buffers, buffer addresses/sizes/resolutions, QoS, VMID, P-state/self-refresh controls.
- `dce_dc_mmhubbub_mmhubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON4_*` counter control, state, interrupt, and value fields.
- `dce_dc_mmhubbub_mmhubbub_dispdec`: MMHUBBUB warmup, watermarks, power, clock, reset, source split, client unit, and error status fields.
- `dce_dc_hda_azf0controller_dispdec`, `dce_dc_hda_azf0root_dispdec`, and `dce_dc_hda_az_misc_dispdec`: Azalia/HDA audio controller, codec root, DMA, CRC, stream support, memory power, connectivity, and clock controls.
- `dce_dc_hda_az_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` performance monitor fields for the audio block.
- `dce_dc_hda_azf0stream0_dispdec` through `stream15`, endpoint0 through endpoint7, and inputendpoint0 through inputendpoint7: repeated index/data register pairs for HDA streams and codec endpoints.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, watermarks A-D, host VM, timer, surface checkers, VTG controls, soft reset, clocks, timeout detection, performance measurement, and debug fields.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF configuration, VM physical request, forced IO status, frame buffer/AGP/local HBM address windows, pipe security levels, and SDPIF memory power fields.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return path DCC constants, memory power, CRC, DCC statistics, compression buffer, DET, and memory power mode/status fields.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: VM context page table control/address fields for contexts 0 through the beginning of context 8.

## APIs And Data Model

The effective API is a set of macro names consumed by AMDGPU display code and register helper macros. Each field is represented by two constants:

- `<REGISTER>__<FIELD>__SHIFT`: the low-bit offset used when packing or extracting a field value.
- `<REGISTER>__<FIELD>_MASK`: the already-shifted mask used to isolate or update the field in a 32-bit register value.

All values are integer literals, mostly 32-bit masks with an `L` suffix. Many whole-register payload fields use `0xFFFFFFFFL`, while narrower fields use masks such as `0x0000000FL`, `0x0000FFFFL`, or high-half masks such as `0xFFFF0000L`.

Important repeated API families:

- `DC_PERFMON3`, `DC_PERFMON4`, and `DC_PERFMON5` expose performance counter event selection, counter state, run/stop gating, interrupt status/ack bits, high/low counter value readback, and read selector fields. `DC_PERFMON3` is only a tail fragment in this chunk; `DC_PERFMON4` and `DC_PERFMON5` are complete monitor blocks.
- `VGA_*`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, `CRTC8_*`, `SEQ8_*`, `GRPH8_*`, `ATTR*`, `DAC_*`, `GEN*`, and `VGA_SOURCE_SELECT` provide legacy VGA control, status, indexed access, display-pipe routing, and palette/DAC register metadata.
- `MCIF_WB_*` provides writeback buffer-manager control/status, per-buffer status pairs for buffers 1-4, Y/C addresses and high address bytes, luma/chroma sizes, per-buffer resolutions, arbitration, clock/P-state/self-refresh behavior, VMID, and time-to-urgent fields.
- `MMHUBBUB_*`, `WBIF0_*`, `DCHUBBUB_*`, `COMPBUF_*`, `DET*_CTRL`, and `SURFACE_CHECK*` expose memory hub arbitration, clock/reset/power control, warmup, watermarks, compression buffer sizing, DET sizing, CRC/statistics, and diagnostic fields.
- `AZALIA_*`, `AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `CC_RCU_*`, and `REG_DC_AUDIO_*` expose HDA/Azalia controller, stream, endpoint, codec, CRC, DMA, memory power, connectivity, and timing fields.
- `DCN_VM_*` and `DCN_VM_CONTEXT*` expose VM frame-buffer/AGP/local-HBM address windows plus per-context page table depth, block size, base address, start address, and end address fields.

These macros are not self-contained register addresses. They must be paired with address macros from sibling generated headers, typically the corresponding `dcn_3_1_5_offset.h` or register-list headers, and with driver register access helpers that know how to apply masks and shifts.

## Control Flow

No control flow is implemented in this chunk. The preprocessor exposes constants; runtime behavior occurs in callers that include this header and pass these names to register helper macros.

The implied runtime flow in consumers is:

1. Read or prepare a 32-bit hardware register value using an address macro from another generated header.
2. Isolate fields with the `*_MASK` macros and shift them down with `*_SHIFT`, or pack a field value by shifting it left and applying the corresponding mask.
3. Write updated values back through AMDGPU/DC register access helpers, often as part of display initialization, VGA legacy disable/enable paths, writeback setup, audio programming, hubbub watermark programming, VM setup, diagnostics, or interrupt/status handling.

Some register families imply state-machine interactions even though this chunk only defines bits:

- Perfmon fields include enable, active, count-off, interrupt status, and ack bits; caller ordering matters for starting, stopping, reading, and acknowledging counters.
- VGA status/clear/interrupt fields separate status bits, clear bits, and interrupt masks; callers must use the correct register and write semantics.
- MCIF writeback buffer manager fields include enable, lock, current/next buffer, active/new-content/overflow status, and interrupt ack bits; consumers must coordinate buffer ownership with hardware.
- MMHUBBUB and DCHUBBUB watermark/change-control fields include request, select, and done/interrupt bits; callers likely program watermarks then request a controlled update.
- Power-management fields expose force, disable, state, wake/sleep latency, self-refresh, P-state, and memory power mode controls; caller ordering and polling are external to this chunk.
- VM context fields define page-table depth/block size and base/start/end ranges; actual validation and page table programming are performed elsewhere.

## State And Dependencies

This chunk contributes compile-time preprocessor state only. It does not allocate storage, define mutable state, or change program behavior unless included and referenced by C code.

Dependencies visible from the file context:

- The header guard `_dcn_3_1_5_SH_MASK_HEADER` starts near the top of the file, outside this chunk.
- The macro naming scheme depends on generated AMD ASIC register naming: register, field, and either `__SHIFT` or `_MASK`.
- Correct use depends on matching this shift/mask header to the same ASIC's offset/address definitions. Mixing it with another DCN version can silently target the wrong bit layout.
- Consumer code normally depends on register access helpers that combine register address, field mask, and shift macros.
- Hardware semantics are not encoded here. The comments identify address blocks and register names, but reset values, access type, write-one-to-clear behavior, reserved bits, and sequencing requirements must come from hardware specs or consuming driver code.

## Risks

The main risk is generated-data integrity. A wrong bit offset or mask can compile cleanly but cause hardware misprogramming, including broken display routing, incorrect VGA legacy behavior, writeback buffer corruption, audio DMA/CRC malfunction, incorrect memory hub arbitration, power-management hangs, or invalid VM page table windows.

Chunk boundaries are a concrete review risk:

- Lines 4865-4870 are the tail of `DC_PERFMON3_PERFMON_CNTL2`; a chunk-local parser would see masks for fields whose earliest shift definitions start before the range.
- Lines 7524-7531 begin `DCN_VM_CONTEXT8_CNTL` and `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32`, while the rest of context 8 continues after this chunk.

Repeated register families create copy/paste and generation risks. Examples include `MCIF_WB_BUF_1` through `BUF_4`, `AZF0STREAM0` through `STREAM15`, endpoint/inputendpoint 0-7, `DCHUBBUB_ARB_*_A` through `_D`, and VM contexts 0-8. A single index mismatch in a macro name or field name could be hard to detect by compilation alone.

Several fields have side-effect-like names: `*_ACK`, `*_CLEAR`, `*_SOFT_RESET`, `*_FORCE`, `*_DIS`, `*_LOCK`, `*_ENABLE`, and `*_STATUS`. The macros do not describe whether bits are read-only, write-one-to-clear, sticky, destructive, or require polling. Consumers must not infer access semantics from the mask name alone.

Wide masks with signed-looking `L` suffixes, especially `0x80000000L`, `0xE0000000L`, and `0xFFFFFFFFL`, rely on the target C implementation's integer widths. Kernel builds generally provide compatible assumptions, but static analysis or code generators should preserve the literal values exactly and avoid narrowing through signed intermediates.

Security and isolation fields are present, including TMZ, VMID, pipe security-level, DMDATA security-level, AGP/local HBM address windows, and VM context ranges. Incorrect use can affect protected-buffer handling or address translation rather than merely display formatting.

## Unresolved Cross-Chunk References

- The beginning of `DC_PERFMON3_PERFMON_CNTL2` is before line 4865, including `PERFMON_CNTOFF_INT_TYPE__SHIFT` and `PERFMON_CLK_ENABLE__SHIFT`.
- The preceding `DC_PERFMON3_PERFCOUNTER_*` and `DC_PERFMON3_PERFMON_CNTL` definitions are outside this chunk but complete the `DC_PERFMON3` monitor block.
- The rest of `DCN_VM_CONTEXT8_*` begins after line 7531, including lower base address, start address, and end address macros.
- Later VM context definitions, likely contexts 9 and beyond, are outside this chunk and are needed to understand the complete supported VM context set.
- Register address definitions are not in this `*_sh_mask.h` file; they must be correlated with the matching generated offset/header files.
- Runtime register access helpers and call sites are outside this chunk; this report cannot determine which of these fields are actively used by the driver versus generated but unused.


### chunk_1f33a0407907_0004 lines 7532-10051

# Chunk Research: chunk_1f33a0407907_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 7532-10051

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It does not define functions, structs, or executable control flow. Its public API is a large set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended to be consumed by AMDGPU/DCN register programming helpers that pack, unpack, read, write, poll, or test individual hardware register fields. The chunk spans several hardware blocks:

- Tail of DCN VM context register fields for contexts 8-15, plus default/fault registers.
- DC performance monitor instances 6, 7, and 8.
- HUBP instances 0, 1, and 2, including surface geometry, tiling, request sizing, clock, debug, and measurement controls.
- HUBPREQ instances 0 and 1, plus the start of HUBPREQ2, covering surface addresses, flip control, VM/TLB, TTU/QoS, DLG timing, cursor request settings, and memory power state fields.
- HUBPRET instances 0 and 1, covering DET/crossbar, memory power, read-line, and interrupt state fields.
- Cursor blocks `CURSOR0_0` and `CURSOR0_1`, including cursor image address, geometry, stereo, memory power, and DMDATA fields.

## APIs And Macro Families

The macros in this range provide bit positions and masks only. Each register comment line marks the register name, followed by paired `__SHIFT` and `_MASK` constants for its fields. Drivers can combine a field value with `SHIFT` and `MASK`, or use common register-helper macros, without hard-coding numeric bit positions.

The DCN VM macros at the start cover:

- `DCN_VM_CONTEXT8_*` through `DCN_VM_CONTEXT15_*`: page table base, start, end, page-table depth, and page-table block size fields. Context 8 is partial at this chunk boundary: the chunk starts at `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_LO32`, so the context 8 control and base high-register fields are outside this chunk.
- `DCN_VM_DEFAULT_ADDR_MSB/LSB`: default VM address and attributes such as SPA and snoop bits.
- `DCN_VM_FAULT_CNTL`, `DCN_VM_FAULT_STATUS`, `DCN_VM_FAULT_ADDR_MSB/LSB`: fault clear, status mode, interrupt enable, fault disable, VMID, table-level, pipe, and fault-address fields.

The `DC_PERFMON6`, `DC_PERFMON7`, and `DC_PERFMON8` families repeat the same performance-counter layout for different monitor instances:

- `PERFCOUNTER_CNTL` and `PERFCOUNTER_CNTL2`: counter mode, source selection, clear, state, windowing, and other monitor-control fields.
- `PERFCOUNTER_STATE`: wider status snapshot fields for counter state and trigger/window state.
- `PERFMON_CNTL` and `PERFMON_CNTL2`: global monitor enable, clear, mode, and event-control fields.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: counter value, interrupt, high/low value fields.

The `HUBP0`, `HUBP1`, and `HUBP2` blocks define the plane-side front-end state:

- `DCSURF_SURFACE_CONFIG`, `DCSURF_ADDR_CONFIG`, and `DCSURF_TILING_CONFIG` describe surface format, rotation, swizzle mode, pipe interleave, compressed fragments, packers, meta-linear mode, and alignment fields.
- Primary/secondary viewport start and dimension registers define X/Y start, width, and height for luma and chroma variants.
- `DCHUBP_REQ_SIZE_CONFIG` and `_C` describe swath height, PTE row height, chunk sizing, meta chunk sizing, DPTE group size, and VM group size. Chroma variants omit `VM_GROUP_SIZE`.
- `DCHUBP_CNTL` exposes blanking, soft reset, VTG selection, outstanding request status, stop-data-during-VM behavior, unbounded requests, segment allocation errors, TTU controls, timeout fields, interrupt enable, underflow status, and clear bits.
- `HUBP_CLK_CNTL` controls clock enable/gating and clock-on status for DISPCLK, DPPCLK, and DCFCLK domains.
- `DCHUBP_VMPG_CONFIG`, `HUBPREQ_DEBUG_DB`, `HUBPREQ_DEBUG`, and measurement-window controls provide VM page sizing, debug views, and DCFCLK/DPPCLK performance-window fields.

The `HUBPREQ0` and `HUBPREQ1` blocks are complete repetitions in this chunk. They define:

- Pitch and VMID settings.
- Primary/secondary luma and chroma surface addresses, high address parts, metadata addresses, and high metadata address parts.
- `DCSURF_SURFACE_CONTROL` bits for TMZ and DCC enable/independent-block configuration for primary/secondary and metadata surfaces.
- Flip programming fields in `DCSURF_FLIP_CONTROL`, `DCSURF_FLIP_CONTROL2`, and `DCSURF_SURFACE_FLIP_INTERRUPT`, including update lock, flip type, vupdate skip, pending status, stereo-sync behavior, pending delay, triple buffering, interrupt masks/types/clears/status.
- In-use and earliest-in-use address snapshots, including VMID fields in high-address registers.
- `DCN_EXPANSION_MODE`, `DCN_TTU_QOS_WM`, `DCN_GLOBAL_TTU_CNTL`, per-surface/per-cursor TTU controls, and QoS ramp/fixed-level fields.
- DMDATA VM fields, system aperture low/high, and L1 TLB controls.
- Timing and delivery fields for blank offsets, destination dimensions, prefetch, vblank, flip, nominal PTE/meta timing, per-line delivery, cursor delivery adjustment, reference-to-pixel frequency conversion, and DRQ delta limit.
- HUBPREQ memory power force/disable/status fields for DPTE, MPTE, meta, and PDE memories.

The `HUBPREQ2` block begins near the end and is incomplete in this chunk. Lines 9992-10051 include pitch, VMID, and the primary/secondary luma/chroma surface and metadata address registers through the `SECONDARY_META_SURFACE_ADDRESS_HIGH_C__SHIFT` definition. The matching mask for that field, and all later HUBPREQ2 surface-control/flip/timing fields, are in the next chunk.

The `HUBPRET0` and `HUBPRET1` blocks define the return/read side:

- `HUBPRET_CONTROL` fields for DET buffer plane base, pack conversion disable, and channel crossbar sources for alpha/Y/Cb/Cr.
- Memory power control/status fields for DMROB and PIXCDC memories.
- Read-line control, read-line interval/window registers, current/snapshot read-line value, and inside/outside/vblank status bits.
- Interrupt mask/type/clear/status fields for pipe vblank and read-line 0/1 events.

The cursor blocks `CURSOR0_0` and `CURSOR0_1` repeat the same layout:

- Cursor enable, request mode, 2x magnify, mode, TMZ, pitch, rotation/mirroring bypass, lines-per-chunk, and performance latency measurement fields.
- Cursor surface address low/high, height/width, position, hot spot, stereo offsets, destination offset, and cursor memory power control/status.
- DMDATA address, TMZ, update/repeat/mode/size, QoS, underflow/done status, software DMDATA control, and software data payload fields.

## Control Flow

There is no executable control flow in this chunk. The effective runtime flow is external:

1. DCN driver code selects a register address from the paired register-offset headers or generated register lists.
2. It uses the `__SHIFT` and `_MASK` constants from this header to compose or decode a 32-bit hardware register value.
3. Register writes configure display VM contexts, HUBP/HUBPREQ/HUBPRET pipe state, cursor state, or performance counters.
4. Register reads use these constants to extract status bits such as fault status, no-outstanding-request, flip pending, in-use address snapshots, underflow, timeout, memory-power state, read-line state, and DMDATA completion.

Because the constants are pure preprocessor definitions, compile-time dependencies matter more than call order. Runtime sequencing requirements are imposed by the DCN hardware programming model and the caller-side driver code, not by this file.

## State Represented

The chunk maps many independent hardware state domains:

- VM state: page-table base/start/end per VM context 8-15, default address, VM fault controls/status, fault address, aperture boundaries, and HUBPREQ L1 TLB options.
- Surface memory state: pitch, tiling, address layout, surface and meta addresses, TMZ, DCC, in-use address snapshots, and earliest-in-use snapshots.
- Display timing/request state: viewport, blanking, destination, prefetch, vblank, flip, nominal, per-line delivery, TTU, QoS, swath/chunk/group sizing, and cursor delivery adjustments.
- Pipe control/status: HUBP blanking, soft reset, VTG select, outstanding request status, timeout and underflow status/clears, and stop-data behavior during VM.
- Power state: memory power force/disable/status fields for HUBPREQ, HUBPRET, and cursor memories, plus HUBP clock gates/enables/status bits.
- Event/interrupt state: VM fault interrupts, surface flip interrupts, HUBPRET read-line/vblank interrupts, and performance monitor interrupts/counter states.
- Cursor/DMDATA state: cursor enable/mode/address/geometry/stereo, DMDATA address/control/QoS/status, and DMDATA software path state.

## Dependencies

This file depends on the convention that generated register field names match the corresponding generated register address names elsewhere in the AMD DCN headers. This chunk alone does not include register addresses, enumerated field meanings, or helper functions.

Likely direct consumers are AMD DCN display driver components that include `dcn_3_1_5_sh_mask.h` together with the matching offset/header files and access these constants through macros such as field set/get wrappers. The stable pairing between `_SHIFT` and `_MASK` names is the API contract.

The repeated per-instance macro families depend on identical field layouts across pipe instances. For example, `HUBPREQ0_*` and `HUBPREQ1_*` are structurally identical in this chunk, while `HUBPREQ2_*` begins the same pattern but is cut off by the chunk boundary.

## Risks And Edge Cases

- Chunk-boundary incompleteness: the range starts in the middle of `DCN_VM_CONTEXT8` and ends before the mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`. Any merged report must combine adjacent chunks before claiming complete per-file coverage.
- Generated-copy risk: repeated instances are easy to treat as interchangeable, but a single shifted bit or omitted field in one instance can break a specific display pipe. Consumers should not infer missing `HUBPREQ2` fields from this chunk alone.
- Register-pair risk: high/low address registers expose only the bitfield layout. Correct programming requires external sequencing and address alignment rules not visible here.
- Status/clear risk: many fields are status and clear bits in the same control area, such as VM fault clear, flip interrupt clear, timeout clear, underflow clear, and DMDATA underflow clear. Caller code must respect hardware write-one-to-clear or latch semantics from the register spec; this header only exposes bit positions.
- Security/memory risk: TMZ, VMID, VM aperture, TLB, default address, fault-disable, and system-access fields are security-sensitive. Incorrect masks or caller values could expose wrong memory or suppress fault reporting.
- Timing/QoS risk: TTU, prefetch, vblank, flip, nominal, per-line delivery, and QoS fields influence underflow and latency behavior. The header gives widths but not units or valid ranges.
- Clock/power risk: HUBP clock gates and memory power force/disable fields can affect register visibility and request processing. Sequencing constraints are external.

## Unresolved Cross-Chunk References

- Previous chunk should contain the beginning of the VM context register series, including earlier contexts and likely the missing `DCN_VM_CONTEXT8_CNTL` and `DCN_VM_CONTEXT8_PAGE_TABLE_BASE_ADDR_HI32` fields.
- Next chunk should continue `HUBPREQ2`, beginning with the missing `_MASK` for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C` and then the rest of the HUBPREQ2 surface-control, flip, TTU/QoS, VM, timing, memory-power, HUBPRET2, cursor, and later per-pipe register families.
- Register address definitions, generated include guards, and any aliases are outside this line range and must be reviewed in adjacent chunks or paired headers before determining complete exported API coverage.


### chunk_8129f2e8b843_0005 lines 10052-12582

# Chunk Research: chunk_8129f2e8b843_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 10052-12582

## Scope

This chunk is a generated-style slice of the AMD DCN 3.1.5 register shift/mask header. It defines preprocessor constants for hardware register fields, not executable code. The exported API pattern is:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts in the tail of the `HUBPREQ2` surface-address/control area, covers the rest of the visible HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon metadata for pipe 2 and pipe 3, then enters DPP0 metadata for CNVC, cursor-color, DSCL, and the beginning of CM gamma-correction RAM programming. It ends inside the `CM0_CM_GAMCOR_RAMB_*` section, before the rest of RAM B region tables.

There are no functions, structs, enums, variables, include guards, conditional preprocessor branches, or direct register accesses in this chunk.

## APIs And Data Contracts

- `HUBPREQ2_DCSURF_*` macros define field positions and masks for pipe-2 surface control, flip control, flip interrupts, current and earliest in-use surface addresses, DCC/TMZ flags, stereo flip behavior, and primary/secondary metadata handling. The range begins after the low/high address fields for several primary/secondary surface and metadata address registers.
- `HUBPREQ2_DCN_*`, `HUBPREQ2_*PARAMETERS*`, `HUBPREQ2_PER_LINE_DELIVERY*`, and `HUBPREQ2_CURSOR_SETTINGS` macros describe pipe-2 request expansion, TTU/QoS watermarks, VM aperture/TLB control, destination geometry, prefetch/vblank/flip/nominal timing values, per-line delivery timing, cursor request timing, memory power, and reference-to-pixel-frequency conversion.
- `HUBPRET2_*` macros define pipe-2 return-side hub fields: hubpret control, memory power control/status, read-line controls/readback, interrupt masking/clearing/status, and active read-line status.
- `CURSOR0_2_*` macros define pipe-2 cursor control, surface address, size, position, hot spot, stereo behavior, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON9_*` macros define one display performance-monitor instance: counter select/control fields, counter state/readback, perfmon enable/clear/run/clock controls, compare/cross-trigger fields, interrupt status/ack bits, and high/low counter value fields.
- `HUBP3_*`, `HUBPREQ3_*`, `HUBPRET3_*`, and `CURSOR0_3_*` repeat the same functional surface, request, return, and cursor metadata for pipe 3. The pipe-3 section is more complete within this range, starting at `HUBP3_DCSURF_SURFACE_CONFIG` and running through cursor DMDATA software data.
- `DC_PERFMON10_*` provides the pipe-3-adjacent display performance-monitor metadata with the same counter, state, control, status, and value contracts as `DC_PERFMON9`.
- `CNVC_CFG0_*` and `CNVC_CUR0_*` macros define DPP0 conversion and cursor-color fields: input pixel format, alpha-plane enable, format expansion/conversion/clamp/bypass, floating-point scale/bias by RGB channel, color key controls, alpha LUT values, pre-dealpha, pre-degamma, pre-realpha, coefficient format, and pre-CSC matrix elements for two banks or planes.
- `DSCL0_*` macros define DPP0 scaler and line-buffer fields: coefficient RAM tap selection/data, scaler mode, tap counts, 2-tap controls, manual replicate controls, horizontal/vertical luma and chroma scale ratios and init phases, black color, update/autocal state, overscan, OTG blank windows, recout/MPC geometry, LB data format, LB/DSCL/LUT/OBUF memory power fields, vertical counters, and OBUF controls.
- `CM0_CM_*` macros begin the DPP0 color-management block. Visible fields cover CM control and post-CSC/gamut-remap matrices, bias fields, gamma-correction control/LUT access, RAM A endpoint/slope/base/offset controls, RAM A region tables for regions 0-33, and the start of equivalent RAM B endpoint/slope/base/end/offset controls.

These macros are only the field layout half of the register API. They need matching register offsets from `dcn_3_1_5_offset.h` and runtime register helper code to perform reads or writes.

## Control Flow And Structure

There is no runtime control flow in this header slice. The meaningful control structure is generated register-block ordering:

1. Finish the already-open pipe-2 HUBPREQ surface-control/request-programming block.
2. Define pipe-2 HUBPRET, cursor, and `DC_PERFMON9` field metadata.
3. Define pipe-3 HUBP, HUBPREQ, HUBPRET, cursor, and `DC_PERFMON10` field metadata.
4. Define DPP0 conversion, cursor-color, scaler/line-buffer/output-buffer metadata.
5. Start DPP0 color-management metadata through `CM0_CM_GAMCOR_RAMB_END_CNTL2_G`.

Runtime sequencing is external. Consumers decide when to lock surface updates, program flip/prefetch/QoS values, poll in-use addresses, power memories, update scaler state, write LUT banks, acknowledge interrupts, and read perfmon counters.

## State And Invariants

- Every field should normally have exactly one `__SHIFT` macro and one `_MASK` macro. Chunk boundaries make the requested slice locally incomplete: the first visible line is a trailing mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`, while the chunk ends before the `CM0_CM_GAMCOR_RAMB_END_CNTL2_G` group's following channel/end and RAM B region-table continuation.
- Masks are 32-bit hexadecimal constants with an `L` suffix; shifts are hexadecimal bit positions. Field width is inferred from the mask, not from a C type.
- Pipe-instance naming is encoded in register prefixes. `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON9` belong to the visible pipe-2 group; `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON10` belong to the visible pipe-3 group.
- Surface and metadata addresses are split into low and high registers, and chroma/secondary variants use `_C` suffixes. Consumers must pair low/high, luma/chroma, primary/secondary, and metadata/surface fields consistently.
- Flip state uses a mix of software-owned controls, pending/status bits, interrupt mask/type bits, write-to-clear style clear bits, stereo selection controls, and delay/min-time fields. The macro names expose these categories, but write semantics are not represented by the constants alone.
- HUBPREQ timing fields are mutually dependent: prefetch, vblank, flip, nominal, TTU, QoS, destination geometry, cursor timing, and per-line delivery fields jointly determine memory request scheduling.
- Memory power fields appear in HUBPREQ/HUBPRET/cursor/DSCL/OBUF contexts and include force, disable, shutdown, light sleep, and status/state bits. Runtime code generally must observe status fields after changing power controls.
- `DC_PERFMON9` and `DC_PERFMON10` pack multiple counters and interrupt/status controls into repeated bit lanes. Counter select/state/value macros follow a regular 0-7 pattern.
- CNVC pre-CSC and CM post-CSC/gamut-remap matrices pack two signed or fixed-point coefficients into one register, with `C11_C12`, `C13_C14`, and similar naming. The header exposes bit slices but not numeric interpretation.
- Gamma-correction region tables use a repeated two-region layout: even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. This is visible for `CM0_CM_GAMCOR_RAMA_REGION_0_1` through `CM0_CM_GAMCOR_RAMA_REGION_32_33`.
- Gamma-correction RAM controls are split by bank (`RAMA`, `RAMB`) and color channel (`_B`, `_G`, `_R`), with separate start, start segment, start slope, start base, end base, end value, end slope, and offset fields.

## Dependencies

- The matching address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` is required to map these field macros to MMIO register addresses.
- AMD display register helper infrastructure consumes generated offset, shift, and mask tables through macros such as register-list and shift/mask-list initializers. This chunk by itself cannot perform `REG_SET`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT`.
- HUBP/HUBPREQ/HUBPRET fields are used by DCN hubp and memory-request programming paths for surface flips, VM/TLB setup, DCC/TMZ metadata, cursor fetch, prefetch, vblank/flip timing, and memory power management.
- DPP CNVC, DSCL, and CM fields are used by DPP conversion, scaler, color-management, LUT, and memory-power code. The same generic DPP code can target different pipe instances by selecting instance-prefixed register tables.
- Performance monitor fields depend on DC perfmon code and event-selection enums or hardware documentation that define what each counter-select value means.
- Semantic encodings for pixel formats, alpha modes, CSC/gamut matrix values, scaler taps/modes, QoS levels, VMIDs, DCC indication blocks, TMZ controls, LUT modes, gamma region segment counts, interrupt type bits, and power-state values are external to this generated mask header.
- The file is hardware ABI metadata generated from AMD register databases. Local source inspection can verify naming and bit layout consistency, but not silicon correctness.

## Risks

- Boundary risk: the first line is only the mask for `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C`; its comment and shift macro are immediately before this chunk.
- Boundary risk: the chunk ends in the middle of CM0 RAM B gamma-correction metadata. A merged report must use the next chunk for the remaining `CM0_CM_GAMCOR_RAMB_*` fields and region tables.
- Generated-header drift risk: wrong masks or shifts compile cleanly and can silently program adjacent hardware fields.
- Instance-copy risk: pipe 2 and pipe 3 blocks are highly repetitive. A single prefix, field, or mask mismatch can affect only one display pipe and be hard to spot by visual review.
- Address-pairing risk: low/high address fields, chroma `_C` variants, metadata variants, and current/earliest in-use readbacks must be combined correctly by consumers. A mask can be locally correct but still misused with the wrong companion register.
- Flip/interrupt risk: clear, status, mask, type, pending, and stereo-control fields are packed near each other in flip-related registers. Incorrect read-modify-write handling can clear events, miss pending flips, or break stereo-synchronized flips.
- Timing-programming risk: HUBPREQ prefetch, vblank, flip, TTU, QoS, and per-line delivery fields interact with display timing and memory fabric behavior. A wrong bit slice may cause underflow, missed flips, or unstable display timing instead of an obvious failure.
- Memory-power risk: force/disable/status fields across HUBPREQ, HUBPRET, cursor, DSCL, LB, and OBUF blocks may require strict ordering and polling. Incorrect masks can hang waits or access powered-down hardware memory.
- Scaler and color risk: CNVC, DSCL, CSC, gamut-remap, and gamma LUT masks affect visible image conversion. Errors may appear as color shifts, incorrect alpha handling, scaler artifacts, or corrupted gamma curves.
- Perfmon risk: performance counters and interrupt acknowledgements use dense repeated fields. A mask mismatch can produce misleading diagnostics or inadvertently acknowledge status bits.

## Unresolved Cross-Chunk References

- `HUBPREQ2_DCSURF_SECONDARY_META_SURFACE_ADDRESS_HIGH_C` starts before this range; only its final mask is visible at line 10052.
- Earlier `HUBPREQ2` address, VMID, pitch, tiling, viewport, request-size, clock, and surface-config fields are outside this chunk.
- The rest of `CM0_CM_GAMCOR_RAMB_*`, any following `CM0_CM_BLNDGAM_*`, shaper, 3D LUT, memory-power, debug, DPP1, and later display-pipe blocks are outside this range.
- File-level license text, include guard, earlier generated register blocks, and final `#endif` are outside the requested lines.
- Register addresses, enum value definitions, hardware reset defaults, reserved-bit rules, write-one-to-clear semantics, lock ordering, polling delays, and end-to-end programming sequences must be resolved from adjacent chunks, `dcn_3_1_5_offset.h`, AMD display runtime code, and hardware documentation.


### chunk_89813829915f_0006 lines 12583-15097

# Chunk Research: chunk_89813829915f_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 12583-15097

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header slice. It contains preprocessor constants for hardware register bit fields, not executable C. The public surface is a dense macro API: register comment blocks identify the register, and following `#define`s provide field `__SHIFT` and `_MASK` values used by AMDGPU display register access helpers.

The slice starts mid-register in `CM0_CM_GAMCOR_RAMB_END_CNTL2_G`, with only the `CM_GAMCOR_RAMB_EXP_REGION_END_SLOPE_G_MASK` line visible at the boundary. It then covers the tail of `CM0` gamma-correction RAMB, most of `CM0` blend-gamma and shaper/3DLUT color-management definitions, `DPP_TOP0` and `DC_PERFMON11`, several `DPP1` converter/scaler blocks, and a large part of `CM1` color-management definitions. It ends mid-register-family in `CM1_CM_BLNDGAM_RAMA_REGION_8_9`, after the region-8 LUT-offset mask but before the matching region-8 segment mask and region-9 masks.

## APIs And Data Defined

- Defines 2,114 preprocessor macros in this range, plus generated register/address-block comments. Most macros are paired field shifts and masks; a few names include `MASK` as part of the hardware field name, such as LUT write-color masks and memory-power masks.
- Continues `CM0_CM_GAMCOR_RAMB` definitions for gamma-correction RAM B end-control, per-channel offsets, and paired region descriptors from regions 0-1 through 32-33. Region registers pack two LUT-offset fields and two segment-count fields per register.
- Defines `CM0_CM_BLNDGAM` blend-gamma control, LUT index/data/control, RAM A and RAM B start/end/slope/base/offset registers, and RAM A/RAM B region descriptors through regions 32-33.
- Defines `CM0_CM_HDR_MULT_COEF`, color-management memory power control/status, dealpha, coefficient format, shaper control, shaper LUT index/data/write-enable, shaper RAM A/RAM B start/end and region descriptors, 3DLUT mode/index/data/read-write-control/output normalization and offsets, and test-debug index/data registers.
- Defines `DPP_TOP0` fields for DPP clock enable and clock gating, soft reset of CNVC/DSCL/CM/OBUF sub-blocks, DPP CRC values and CRC control, and host-read rate control.
- Defines `DC_PERFMON11` fields for performance-counter control, counted-value type, hardware stop/count-off selection, eight counter-state selectors, perfmon state/report count, count-off interrupt enable/status/ack, run-enable start/stop selectors, current-value interrupt status/ack bits, and high/low counter reads.
- Defines `CNVC_CFG1` format-converter fields for surface pixel format, alpha plane enable, format expansion/conversion/bypass/clamp/update/crossbar selection, fixed-point bias/scale per color channel, color keyer ranges, alpha 2-bit LUT, pre-dealpha, pre-CSC mode and matrix coefficients including bank B, coefficient format, pre-degamma, and pre-realpha.
- Defines `CNVC_CUR1` cursor fields for cursor enable, expansion, pixel inversion, ROM mode, cursor mode, alpha modulation, update pending status, cursor colors, and cursor fixed-point scale/bias.
- Defines `DSCL1` scaler fields for coefficient RAM tap selection/data, scaler mode and tap counts, DSCL control, 2-tap/edge control, manual replication, horizontal and vertical scale ratios/init values for luma and chroma, black color, update/autocal, overscan, OTG blanking windows, recout/MPC dimensions, line-buffer data format, line-buffer memory configuration, line-buffer vertical counters, DSCL memory power control/status, OBUF control, and OBUF memory power control/status.
- Starts `CM1_CM` color-management definitions: control, post-CSC mode and matrix coefficients including bank B, gamut-remap control and matrix coefficients including bank B, bias registers, gamma-correction control/LUT/RAM A/RAM B definitions through regions 32-33, and blend-gamma control/LUT plus part of blend-gamma RAM A.

## Control Flow

There is no local control flow. The chunk contributes compile-time constants only.

The implicit runtime flow is in external AMDGPU display code:

- ASIC-specific DCN 3.1.5 initialization selects this register mask header and companion address definitions.
- Register helpers combine address macros with these shift/mask macros to pack writes and decode reads for DPP, CNVC, DSCL, CM, 3DLUT, and perfmon hardware.
- Color programming paths use the CM0/CM1 gamma, blend-gamma, shaper, CSC, gamut-remap, 3DLUT, bias, dealpha, realpha, and coefficient-format fields to load transfer functions and color matrices.
- Scaling and composition paths program CNVC format conversion, cursor presentation, DSCL ratios/taps/blanking/output sizes, line-buffer allocation, and OBUF behavior.
- Diagnostics and validation paths use DPP CRC and DC_PERFMON11 fields to collect CRC and performance-counter state.
- Power-management paths use the CM, DSCL, line-buffer, and OBUF memory-power control/status fields, while reset/clock paths use DPP top clock-gating and soft-reset fields.

## State And Data Effects

- This chunk declares no variables, functions, structs, or storage. It cannot mutate C state by itself.
- The constants indirectly control MMIO state through consumers. A wrong mask or shift can silently redirect writes to an adjacent hardware field or decode status incorrectly.
- Many fields represent active hardware state or update synchronization, including `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, memory-power state fields, CRC pending fields, and perfmon interrupt/status/ack bits.
- LUT/RAM fields describe externally programmed state machines: index/data/control macros select LUT entries and channels, while RAM A/RAM B start/end/slope/base/offset/region macros define piecewise transfer-function layout.
- Repeated instance prefixes are semantically important. `CM0_*` and `CM1_*` generally mirror color-management register layouts for different DPP instances; `CNVC_CFG1`, `CNVC_CUR1`, and `DSCL1` are DPP1-side blocks, while `DPP_TOP0` and `DC_PERFMON11` belong to DPP0/perfmon address blocks visible in this chunk.
- Several masks occupy high bits or all 32 bits, for example CSC paired coefficient masks, perfmon high/low values, CRC masks, and RAM end-slope masks. Consumers must preserve unsigned 32-bit behavior when composing field values.

## Dependencies

- Depends on companion DCN 3.1.5 register offset headers that provide addresses for the register names represented here.
- Depends on AMDGPU DC register access helpers that expect the generated naming convention `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>_MASK`.
- Depends on generated register lists and ASIC-specific tables that select the correct DCN version and hardware instance.
- Depends on higher-level DC color, scaler, cursor, perfmon, reset, clock, and memory-power code to provide legal values, sequencing, and read/write semantics.
- Depends on hardware documentation or generated metadata outside this chunk for field access types, legal enumerations, fixed-point formats, LUT sizes, and whether status/ack/clear bits are write-one-clear or read-only.

## Risks And Invariants

- This file is hardware ABI data. Manual edits can compile cleanly but break display programming, color output, scaling, cursor behavior, diagnostics, or memory-power transitions.
- Shift and mask pairs must remain consistent. Some names contain `MASK` as a field name, so automated checks must distinguish `_MASK` suffixes from fields such as `CM_BLNDGAM_LUT_WRITE_COLOR_MASK`.
- Region descriptors are highly repetitive and easy to corrupt mechanically. The invariant pattern is two regions per register: first region fields at low bits and second region fields at high bits, with LUT-offset masks such as `0x000001FFL`/`0x01FF0000L` and segment-count masks such as `0x00007000L`/`0x70000000L`.
- Per-channel B/G/R fields must not be swapped. Gamma, blend-gamma, shaper, bias, fixed-point conversion, CSC, gamut-remap, and color-keyer fields all encode channel-specific hardware behavior.
- Update-pending/current-status fields should be treated as synchronization/status fields by consumers; writing them like ordinary configuration fields may be invalid depending on the register access type.
- Memory-power force/disable/status fields in CM0, DSCL1, LB, and OBUF blocks are sensitive. Incorrect values can power down required memories or make software misread the hardware power state.
- Perfmon interrupt status/ack fields and DPP CRC pending/status fields are behaviorally sensitive; wrong masks can leave events uncleared, acknowledge the wrong counter, or report invalid diagnostics.
- The chunk boundaries split logical generated register groups at both ends, so isolated analysis cannot prove completeness of the surrounding `CM0_CM_GAMCOR_RAMB` and `CM1_CM_BLNDGAM_RAMA` definitions.

## Unresolved Cross-Chunk References

- Lines before 12583 contain the earlier `CM0_CM_GAMCOR_RAMB` definitions, including the register comment and shift/mask lines for `CM0_CM_GAMCOR_RAMB_END_CNTL2_G` that are only partially visible here.
- Lines after 15097 contain the rest of `CM1_CM_BLNDGAM_RAMA_REGION_8_9` and likely the remaining blend-gamma RAM A/RAM B region definitions for `CM1`.
- Companion offset definitions for every register named in this chunk are outside this line range.
- Call sites that use these macros are outside this chunk, so exact sequencing for color updates, LUT loading, scaler programming, cursor updates, memory-power changes, CRC collection, and perfmon setup remains cross-file.
- Legal enum values for pixel formats, cursor modes, CSC/gamut/gamma modes, degamma selections, alpha/dealpha modes, scaler modes, tap counts, autocal modes, interrupt types, perfmon selectors, clock-gate controls, and memory-power modes are not defined here.
- The reason `DC_PERFMON11` appears under a DPP0 address block while adjacent functional blocks shift into DPP1 instances is not explainable from this chunk alone; it must be resolved from the generated register database or companion address-map chunks.


### chunk_eb6a65f90d9e_0007 lines 15098-17607

# Chunk Research: chunk_eb6a65f90d9e_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 15098-17607

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-group comments; there are no functions, structs, enums, storage definitions, includes, conditional compilation blocks, or runtime statements in the visible range.

The range contains 2,115 `#define` lines: 1,056 `__SHIFT` macros and 1,059 `_MASK` macros. The imbalance is from chunk boundaries. The first visible line is a trailing mask inside `CM1_CM_BLNDGAM_RAMA_REGION_8_9`, whose comment, four shifts, and first mask are before this chunk. The final visible line is a trailing mask inside `CM2_CM_BLNDGAM_RAMB_REGION_26_27`, whose final `REGION27_NUM_SEGMENTS_MASK` is after this chunk.

Major visible sections:

- Tail of DPP1 color-management blend-gamma RAM A region metadata, from the last masks for `CM1_CM_BLNDGAM_RAMA_REGION_8_9` through region pair `32_33`.
- DPP1 blend-gamma RAM B start/slope/base/end/offset and region-pair metadata.
- DPP1 color-management tail: HDR multiplier, CM memory power control/status, dealpha, coefficient format, shaper LUT and RAM A/B metadata, 3D LUT access/output normalization/output offsets, and CM test/debug index/data.
- DPP1 top-level and perfmon metadata: `DPP_TOP1_*` controls, CRC, soft reset, host-read control, and `DC_PERFMON12_*` counters/status/control fields.
- DPP2 front-end metadata: `CNVC_CFG2_*`, `CNVC_CUR2_*`, and `DSCL2_*` scaler, line-buffer, memory-power, and output-buffer fields.
- Start and most of DPP2 color-management metadata: `CM2_CM_CONTROL`, post-CSC, gamut remap, bias, gamma-correction RAM A/B, blend-gamma control/LUT/RAM A, and blend-gamma RAM B through partial region pair `26_27`.

## APIs And Data Surface

The exported API surface is macro-only. Each hardware register field is represented by generated constants using the naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing/extracting the field.
- `<REGISTER>__<FIELD>_MASK`: mask for the field in the 32-bit register value.

These macros are intended to pair with matching register offset macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`. Representative companion entries exist for visible registers such as `regCM1_CM_BLNDGAM_RAMA_REGION_8_9`, `regCM1_CM_SHAPER_CONTROL`, `regDC_PERFMON12_PERFCOUNTER_CNTL`, `regCNVC_CFG2_FORMAT_CONTROL`, and `regCM2_CM_BLNDGAM_RAMB_REGION_26_27`, each with a `_BASE_IDX` value.

Important visible macro families:

- `CM1_CM_BLNDGAM_*`: DPP1 blend gamma programming for RAM A and RAM B. RAM A begins partially at region pair `8_9`, continues through `32_33`, and RAM B covers start controls, per-channel slopes/base/end/offsets, and all region pairs `0_1` through `32_33`.
- `CM1_CM_SHAPER_*`: DPP1 shaper controls, offsets/scales, LUT index/data/write-enable fields, RAM A and RAM B start/end controls, and region pairs `0_1` through `32_33`.
- `CM1_CM_3DLUT_*`: DPP1 3D LUT mode, index, data, 30-bit data, read/write control, output normalization factor, and per-channel output offsets.
- `DPP_TOP1_*`: DPP1 top controls for clock gating, enable/output mode, soft reset, CRC values/control, command gating, and host read control.
- `DC_PERFMON12_*`: DPP1 performance counter and perfmon controls, state selectors, interrupt/status/ack fields, and counter-value fields.
- `CNVC_CFG2_*`: DPP2 conversion/configuration fields for surface pixel format, format control, FP conversion bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC matrices for A/B banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR2_*`: DPP2 cursor controls, colors, and FP scale/bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaling mode/tap controls, manual replication, horizontal/vertical filter ratios/init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer data/memory/v-counter, DSCL memory power status/control, and OBUF controls.
- `CM2_CM_*`: DPP2 color-management controls, post-CSC A/B matrices, gamut-remap A/B matrices, bias, gamma-correction LUT and RAM A/B metadata, blend-gamma control/LUT/RAM A, and blend-gamma RAM B up to the partial `26_27` region pair.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the open `CM1_CM_BLNDGAM_RAMA_REGION_8_9` mask group.
2. Complete the rest of DPP1 blend-gamma RAM A and RAM B field metadata.
3. Define the DPP1 CM tail, including shaper, 3D LUT, memory-power, dealpha, coefficient-format, and debug fields.
4. Move into DPP1 top and perfmon blocks.
5. Enter DPP2 converter/cursor/scaler blocks.
6. Enter DPP2 color management and continue through blend-gamma RAM B region metadata until the chunk ends inside `CM2_CM_BLNDGAM_RAMB_REGION_26_27`.

Runtime sequencing is external. Driver code decides when to set update locks, program LUT indices/data, power memories, poll status, reset DPP blocks, configure scalers, collect CRC/perfmon counters, or write matrix coefficients. This header only supplies the field positions and masks used by those operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, acquire locks, or register callbacks.

The constants describe hardware state surfaces that consumers can later program or observe:

- DPP1 and DPP2 color pipeline state: blend/gamma/shaper RAM segment layout, LUT addressing, RAM-bank selection, matrix coefficients, bias fields, dealpha, coefficient formats, HDR multiplier, 3D LUT modes, and output normalization/offsets.
- DPP2 image conversion and cursor state: pixel format, alpha handling, floating-point conversion bias/scale, color keyer values, pre-CSC matrices, pre-degamma/realpha/dealpha, cursor enable/mode/size/pitch/color, and cursor FP scale/bias.
- DPP2 scaler and line-buffer state: coefficient RAM tap selection/data, scaler mode, tap counts, ratios, initial phases, black color, update/autocal flags, overscan, timing blanking, output sizes, line-buffer memory control/status, and OBUF behavior.
- DPP1 top/perfmon state: top-level DPP enable/gating/reset/CRC/host-read fields and performance counter run modes, event selectors, counted values, interrupt status/acknowledge bits, and counter values.

Visible layout invariants:

- Shift definitions normally precede masks within a register group, except where the chunk starts or ends inside a group.
- Two halfword fields commonly use shift `0x0` with mask `0x0000FFFFL` and shift `0x10` with mask `0xFFFF0000L`.
- Region-pair metadata for gamma/blend/shaper RAMs uses a repeated layout: region N LUT offset at shift `0x0`, region N segment count at shift `0xc`, region N+1 LUT offset at shift `0x10`, and region N+1 segment count at shift `0x1c`; masks are `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Instance suffixes identify hardware pipe/block instances. `CM1`, `DPP_TOP1`, and `DC_PERFMON12` belong to DPP1-related surfaces; `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` belong to DPP2-related surfaces.

## Dependencies

Direct syntactic dependency is only the C preprocessor. The semantic dependencies are broader:

- File-level context outside this range supplies the license, include guard, and complete generated register namespace for DCN 3.1.5.
- `dcn_3_1_5_offset.h` supplies the matching `reg...` addresses and `_BASE_IDX` values consumed with these shift/mask macros.
- AMD display register helper macros and tables depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling for token-pasted field access.
- Visible repository include sites for this DCN 3.1.5 header pair include `dmub_dcn315.c`, `irq_service_dcn315.c`, `dcn315_resource.c`, `hw_factory_dcn315.c`, and `hw_translate_dcn315.c`.
- Hardware-generated register metadata defines legal enum values, reserved bits, side-effect behavior, and write-one-to-clear semantics; this chunk exposes bit positions but not those higher-level rules.

There are no local `#include` directives or type dependencies in this line range.

## Risks And Edge Cases

- A wrong shift or mask can compile cleanly while programming the wrong hardware bits. In this chunk that can affect color conversion, gamma/shaper/blend LUTs, 3D LUT access, scaler setup, cursor format, memory power, CRC, and perfmon interrupt behavior.
- Repeated RAM region-pair definitions are dense and highly symmetric across DPP instance, RAM bank, channel, and region number. Generation or copy errors may only corrupt one bank, one color channel, or one region pair.
- Read-modify-write helpers rely on non-overlapping masks. Incorrect masks in packed matrix, LUT-region, scaler, perfmon, or control registers can clear neighboring fields.
- Boundary groups are incomplete in this isolated chunk: `CM1_CM_BLNDGAM_RAMA_REGION_8_9` lacks its comment, all shifts, and first mask, while `CM2_CM_BLNDGAM_RAMB_REGION_26_27` lacks its final segment-count mask. Parsers requiring complete shift/mask sets must merge adjacent chunks.
- Indexed LUT registers are order-sensitive in runtime code. These macros define index, data, control, write-enable, RAM-select, and read/write fields, but not the safe programming sequence.
- Memory power fields are split across CM, DSCL, line-buffer, shaper, 3D LUT, and OBUF surfaces. Treating status bits as controls, or failing to poll status after control writes, is a driver-level risk not encoded here.
- Perfmon interrupt status and acknowledge fields coexist with counter control fields. Consumer code must distinguish status, ack, and configuration masks to avoid losing or sticking interrupts.
- The same conceptual blocks appear across DCN revisions and DPP instances. Names from sibling headers or neighboring chunks are similar but not interchangeable with this DCN 3.1.5 register contract.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `CM1_CM_BLNDGAM_RAMA_REGION_8_9`, including the register comment, all four `__SHIFT` macros, and `CM_BLNDGAM_RAMA_EXP_REGION8_LUT_OFFSET_MASK`.
- Previous chunks: contain earlier DPP1 color-management fields, including CM controls, post-CSC/gamut-remap/bias/gamma-correction blocks, and blend-gamma RAM A regions before `8_9`.
- Next chunk: contains `CM2_CM_BLNDGAM_RAMB_REGION_26_27__CM_BLNDGAM_RAMB_EXP_REGION27_NUM_SEGMENTS_MASK` and later `CM2_CM_BLNDGAM_RAMB_REGION_28_29` through the rest of the DPP2 color-management tail.
- Later chunks are needed for remaining `CM2` shaper, HDR/memory power, 3D LUT, test/debug, and following DPP instances if present.
- Companion offset context is outside this chunk; line-local shift/mask macros must be resolved with `dcn_3_1_5_offset.h` for actual MMIO addresses.
- Runtime programming order, lock/update sequencing, polling rules, legal field values, and side-effect semantics are not available in this macro-only range and must be resolved from AMD display code or hardware documentation.


### chunk_090292f5e00a_0008 lines 17608-20121

# Chunk Research: chunk_090292f5e00a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 17608-20121

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts inside the `CM2_CM_BLNDGAM_RAMB_REGION_*` field table, continues through the tail of DPP2 color-management fields, then covers several DPP2/DPP3 display-pipe blocks. It ends inside `CM3_CM_SHAPER_RAMB_REGION_0_1`, so both the first and last register families are cross-chunk continuations.

Visible address-block transitions are:

- DPP2 CM tail: `CM2_CM_BLNDGAM_RAMB_REGION_28_29` through `CM2_CM_TEST_DEBUG_DATA`.
- `dce_dc_dpp2_dispdec_dpp_top_dispdec`: `DPP_TOP2_*` control, reset, CRC, and host-read fields.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON13_*` counter/control/state fields.
- `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG3_*` pixel-format, conversion, color-key, pre-CSC, degamma, and alpha fields.
- `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`: `CNVC_CUR3_*` cursor control/color/FP scale-bias fields.
- `dce_dc_dpp3_dispdec_dscl_dispdec`: `DSCL3_*` scaler, line-buffer, memory-power, output-buffer, blanking, overscan, and recout fields.
- `dce_dc_dpp3_dispdec_cm_dispdec`: `CM3_CM_*` color-management fields through the start of shaper RAM B region fields.

## APIs And Data Defined

- The public API surface is roughly 2,115 generated `#define` macros.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for field masks.
- Numeric values are compile-time constants, mostly hexadecimal bit positions such as `0x0`, `0xc`, `0x10`, `0x1c`, and hexadecimal masks such as `0x000001FFL`, `0x70000000L`, or block-specific wider fields.
- The most common visible prefixes by count are `CM3`, `CM2`, `DSCL3`, `CNVC`, `DC`, and `DPP`, reflecting DPP color, scaler, conversion, cursor, top-control, and perfmon blocks.

Major visible register families:

- `CM2_CM_BLNDGAM_RAMB_REGION_*`: the final visible blend gamma RAM B region pairs for DPP2. Each pair exposes LUT offset and segment-count shifts/masks for two adjacent regions.
- `CM2_CM_SHAPER_*`: DPP2 shaper LUT control, per-channel offsets/scales, RAM A/RAM B start/end controls, and region segment tables.
- `CM2_CM_3DLUT_*`: DPP2 3D LUT mode, index/data, read/write control, normalization, output offsets, and memory power status/control.
- `DPP_TOP2_*`: DPP2 top-level control flags, reset bits, CRC capture/control fields, and host-read control.
- `DC_PERFMON13_*`: DPP2 performance-counter selection, clear/send/manual-trigger controls, counter-state fields, overflow/interrupt fields, and high/low value registers.
- `CNVC_CFG3_*`: DPP3 input pixel format, expansion/round/truncation control, floating-point conversion bias/scale, color keying, alpha LUT, pre-dealpha, pre-CSC coefficients, coefficient-format, pre-degamma, and pre-realpha controls.
- `CNVC_CUR3_*`: DPP3 cursor enable/mode/2x-magnify/pitch/line-per-chunk fields plus cursor colors and floating-point scale/bias.
- `DSCL3_*`: DPP3 scaler coefficient RAM access, mode and tap controls, manual replication, horizontal/vertical scale ratios and init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format and memory-power fields, output-buffer control, and memory-power control.
- `CM3_CM_*`: DPP3 color-management control, post-CSC and gamut-remap matrix coefficients, bias fields, gamma-correction LUTs and RAM A/B regions, blend-gamma LUTs and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, and shaper LUT/RAM A fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros affect control flow indirectly through generated register-access tables and update helpers elsewhere in the AMD display driver.

The typical consuming flow is:

1. A DCN 3.1.5 implementation source includes this header with the matching offset header.
2. Register-list macros or hand-written register tables refer to symbolic register fields by token pasting or direct macro names.
3. Driver helpers use the `__SHIFT` and `_MASK` pair to pack, update, read, or decode a field in a 32-bit hardware register.
4. The resulting MMIO writes program DPP2/DPP3 color-management, scaler, cursor, converter, perfmon, and memory-power state.

Because this chunk only supplies field layout data, its correctness determines whether later code writes the intended bit range. A bad shift or mask compiles cleanly but can make driver control paths update adjacent fields, fail to clear status bits, misprogram LUT parameters, or read the wrong perfmon status.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to mutate hardware state in DPP2 and DPP3 display-pipe blocks.
- Visible color state includes post-CSC matrices, gamut remap matrices, per-channel bias, gamma-correction LUTs, blend-gamma LUTs, shaper LUTs, 3D LUT state, HDR multiplier, degamma/dealpha/realpha enablement, and coefficient format selection.
- Visible scaler/converter state includes surface pixel format, color keying, pre-CSC coefficients, scaling ratios, tap selection, coefficient RAM programming, recout/MPC dimensions, OTG blanking values, overscan, line-buffer data format, and output-buffer controls.
- Visible power/debug state includes memory power force/disable/status fields for CM, DSCL, line-buffer/output-buffer memories, DPP soft reset fields, CRC fields, host-read control, test-debug index/data, and perfmon state/value/interrupt controls.
- Many LUT region tables use repeated two-region packing: lower-region offset and segment count occupy low bits, while the adjacent region offset and segment count occupy high bits. This repeated pattern is an invariant for both gamma/blend/shaper RAM A and RAM B tables.

## Dependencies

- This header is protected by the file-level `_dcn_3_1_5_SH_MASK_HEADER` include guard opened near the top of the file and closed after later chunks.
- Known in-tree include sites for this generated header include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- The companion offset header, expected to be `dcn_3_1_5_offset.h`, supplies register addresses and base indices. This chunk only supplies bit layouts.
- Field macros are normally consumed by AMD display register helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, `REG_GET`, or generated register-list macros in DCN resource, DPP, DSCL, CM, IRQ, GPIO, and DMUB code.
- Hardware semantics depend on the DCN 3.1.5 ASIC register database that generated this file. The generator/source database is not present in this chunk.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Any manual change to a shift or mask can silently corrupt MMIO field packing.
- Shift/mask pairs must remain consistent: a field mask should cover the bit range implied by its shift and field width. This chunk includes many repeated patterns where copy/paste mistakes would be difficult to spot by review alone.
- Macro names are API, not comments. Token-pasting consumers depend on exact register and field spellings such as `CM3_CM_BLNDGAM_RAMB_REGION_30_31__CM_BLNDGAM_RAMB_EXP_REGION31_NUM_SEGMENTS_MASK`.
- The chunk begins and ends mid-family. Chunk-local completeness checks will see missing earlier `CM2_CM_BLNDGAM_RAMB_REGION_0_1` through `26_27` context and missing later `CM3_CM_SHAPER_RAMB_REGION_0_1` completion.
- Instance numbers matter. `CM2`/`DPP_TOP2`/`DC_PERFMON13` describe DPP2-related fields, while `CNVC_CFG3`/`CNVC_CUR3`/`DSCL3`/`CM3` describe DPP3-related fields. Accidentally substituting instance suffixes could compile but target the wrong display pipe.
- Memory power fields are especially sensitive because force/disable/status bits are adjacent and sometimes multi-bit. Wrong masks can leave memories powered unexpectedly or inaccessible during LUT/scaler programming.
- Perfmon and debug fields include clear, interrupt, and overflow controls. Mispacked fields may lose diagnostic data or create spurious performance-monitor interrupts.
- LUT and region-table fields are dense. The same masks recur across RAM A/RAM B and gamma/blend/shaper blocks; automated comparison against the generated source is safer than hand edits.

## Unresolved Cross-Chunk References

- Lines before 17608 contain the start of the file, the include guard, earlier DCCG/DPP/HUBP-style field definitions, and the earlier portions of `CM2_CM_BLNDGAM_RAMB_REGION_*` that this chunk continues.
- Lines after 20121 contain the rest of `CM3_CM_SHAPER_RAMB_REGION_0_1`, later `CM3_CM_SHAPER_RAMB_REGION_*` entries, subsequent DCN 3.1.5 register field families, and the final `#endif`.
- The matching offset macros for these registers are outside this chunk, so absolute MMIO addresses cannot be derived here.
- The C code paths that use these field macros are outside the chunk. Field-level intent is inferred from generated names and address-block comments, not from direct driver behavior in this slice.
- The authoritative generated-register source is not visible, so this report cannot validate whether repeated masks, reserved gaps, or field widths are hardware-intentional beyond local naming consistency.


### chunk_32c83e061761_0009 lines 20122-22636

# Chunk Research: chunk_32c83e061761_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 20122-22636

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header segment. It contains only preprocessor constants and register-block comments; there are no C functions, types, runtime branches, or direct MMIO operations here. The constants define bit shifts and masks for color management, DPP3 top controls, DC performance monitors, MPC/MPCC composition controls, MPCC output gamma LUT programming, and gamut remap coefficients.

The chunk starts in the middle of `CM3_CM_SHAPER_RAMB_REGION_0_1` and ends in the middle of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7`, so both edge register definitions are partial within this chunk.

## APIs And Data Surface

- Public API shape is macro-only: each register field is exported as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The first section completes most of the `CM3` color-management shaper RAM B region table, including exponential-region LUT offsets and segment counts for regions 0-33, followed by memory power control/status for shaper and HDR 3D LUT RAM.
- `CM3_CM_3DLUT_*` macros expose 3D LUT mode, size, current mode, index, packed 16-bit data words, 30-bit data path, read/write control, output normalization factor, and RGB output offsets.
- `CM3_CM_TEST_DEBUG_INDEX` and `CM3_CM_TEST_DEBUG_DATA` expose debug index/data access fields for the CM3 block.
- `DPP_TOP3_*` macros cover DPP instance 3 top-level control, soft reset, CRC value registers, CRC control, and host-read control.
- `DC_PERFMON14_*` and `DC_PERFMON15_*` define performance counter control/state/value fields for the DPP3 and MPC perfmon address blocks respectively.
- `MPCC0` through `MPCC3` macros expose mixer/compositor per-channel selection and state: top/bottom source selection, OPP ID, alpha/blend/pre-multiplied-alpha/shared-bottom controls, stereo/side-by-side control, update-lock selection, top/bottom gain, background color, memory power control, and busy/idle/status flags.
- `MPC_*` macros expose global MPC controls: clock and soft reset fields, CRC selection/results, perfmon event selection, bypass background color, host read, DPP pending status, pending-status misc fields, VUPDATE lock set fields for sets 0-3, and DWB0 mux selection.
- `MPCC_OGAM0` and `MPCC_OGAM1` are complete in this chunk for output gamma control, indexed LUT access, RAM A/B piecewise region descriptors, gamut-remap coefficient format/mode, and two banks of gamut-remap matrix coefficients.
- `MPCC_OGAM2` starts here and is complete through RAM A plus the early RAM B region descriptors up to the partial `RAMB_REGION_6_7` block.

## Control Flow

There is no executable control flow. Runtime control flow is implied by consumers that include this header and use these masks with register read/modify/write helpers. Typical implied flows visible from the field groups are:

- Program LUT-style blocks by selecting a mode, setting an index, then writing packed data and toggling the relevant write/read enable fields.
- Configure piecewise gamma/shaper curves by programming per-channel start, start-slope, start-base, end, end-slope, offset, and region descriptors across RAM A and RAM B banks.
- Coordinate display update timing by assigning MPCC update locks and MPC VUPDATE lock sets before enabling or changing composition paths.
- Inspect or gate hardware activity by reading busy/status, perfmon counter state/value, pending-status, CRC result, and memory power status fields.
- Reset or clock-control subblocks through DPP and MPC soft reset/clock control masks before or after programming dependent registers.

## State

- State represented here is hardware register state, not in-memory driver state.
- Fields cover persistent programmed display pipeline configuration: DPP top controls, MPCC blend topology, OPP mapping, background color, gamma LUT contents, gamut remap matrices, CRC routing, and perfmon event selection.
- Several fields are status/state readbacks: `*_STATUS`, `*_PENDING_STATUS*`, `*_PERFCOUNTER_STATE`, `*_PERFMON_*VALUE*`, `*_CRC_RESULT*`, `*_CM_3DLUT_MODE_CURRENT`, and memory power state fields.
- Many values are packed fields inside one 32-bit register. Examples include two 16-bit data or coefficient halves per register, two region descriptors per region register, and multi-bit mode/status values sharing a register with single-bit enables.

## Dependencies

- This header depends on matching address definitions elsewhere, normally companion DCN 3.1.5 offset/header files. These macros are only field shifts/masks and do not identify register addresses by themselves.
- Consumers depend on AMD DC register helper macros/functions that combine address, shift, and mask definitions for read/modify/write operations.
- The naming ties this chunk to DCN 3.1.5 display IP blocks: `CM3`, `DPP_TOP3`, `DC_PERFMON14`, `DC_PERFMON15`, `MPC`, `MPCC[0-3]`, and `MPCC_OGAM[0-2]`.
- The repeated MPCC/OGAM register families imply generated hardware schema consistency with adjacent chunks for other MPCC/OGAM instances and the remainder of `MPCC_OGAM2`.

## Risks

- The line range cuts through macro groups. Treating this chunk as a standalone complete register surface would miss the first two fields of `CM3_CM_SHAPER_RAMB_REGION_0_1` and the trailing mask fields plus later RAM B regions for `MPCC_OGAM2`.
- Manual edits are high risk because field names, shifts, and masks must exactly match the hardware register specification. A single incorrect bit position can corrupt display color, blending, reset, lock, or status handling.
- Similar repeated names across MPCC instances and OGAM RAM banks make copy/paste or generated-diff mistakes hard to spot by review alone.
- Some fields are control/status pairs or banked LUT controls; using a mask without the expected sequencing in driver code may cause stale reads, partial LUT programming, or changes landing outside the intended update lock.
- Perfmon and CRC fields are diagnostic but can affect measurement validity if counters are reset, cleared, or selected inconsistently.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the beginning of `CM3_CM_SHAPER_RAMB_REGION_0_1`, including at least the region 0 shift definitions that are not visible here.
- Lines after this chunk continue `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and likely the remaining `MPCC_OGAM2` RAM B regions and gamut-remap fields.
- Address macros for all registers are outside this chunk and must be resolved from companion DCN 3.1.5 register offset headers.
- Driver call sites that use these macros are outside this file; this chunk alone cannot identify which fields are actively used, deprecated, or only generated for completeness.


### chunk_0537af5eb169_0010 lines 22637-25152

# Chunk Research: chunk_0537af5eb169_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 22637-25152

## Scope

This chunk is a data-only slice of the generated DCN 3.1.5 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks used by AMD display code when programming MPC/MPCC color blocks, RMU shaper and 3D LUT blocks, and ABM backlight/luma/histogram blocks.

The range contains no functions, structs, enums, inline helpers, or executable statements. It contains 2,105 `#define` lines: 1,052 `__SHIFT` definitions and 1,053 `_MASK` definitions. The one-mask surplus is caused by chunk boundaries: the slice begins with two trailing masks for `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` whose shift definitions are above the requested range, and it ends before the final `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS__ABM1_BL_REG_READ_MISSED_FRAME_CLEAR_MASK` line.

Visible address-block comments divide the chunk into:

- The tail of `dce_dc_mpc_mpcc_ogam2_dispdec`, covering OGAM2 RAMB region masks and gamut-remap fields.
- All visible `dce_dc_mpc_mpcc_ogam3_dispdec`, covering MPCC OGAM3 control, LUT programming, RAMA/RAMB piecewise-linear regions, and gamut-remap matrix fields.
- `dce_dc_mpc_mpc_ocsc_dispdec`, covering MPC output muxing, denorm/clamp controls, output CSC coefficient formats, and output CSC matrices for outputs 0-3.
- `dce_dc_mpc_mpc_rmu_dispdec`, covering RMU control, memory power state, RMU0/RMU1 shaper LUTs, shaper RAMA/RAMB region descriptors, and RMU0/RMU1 3D LUT controls.
- The start of `dce_dc_opp_abm0_dispdec` and `dce_dc_opp_abm1_dispdec`, covering ABM0 fully through `ABM0_DC_ABM1_BL_MASTER_LOCK`, then ABM1 through most of `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMD DC register-table macros. Each field is represented by a pair shaped like:

- `<REGISTER>__<FIELD>__SHIFT`, holding the bit offset.
- `<REGISTER>__<FIELD>_MASK`, holding the field mask as a `...L` integer literal.

Important macro families in this chunk include:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_*`: continuing OGAM2 RAMB region descriptors for regions 6-33. Each region pair packs two LUT offsets and two segment-count fields with offsets at bits 0/16 and segment counts at bits 12/28.
- `MPCC_OGAM2_MPCC_GAMUT_REMAP_*` and `MPCC_OGAM2_MPC_GAMUT_REMAP_C*_*`: OGAM2 gamut-remap mode, coefficient format, and A/B matrix coefficient fields. Coefficients are 16-bit fields packed two per register.
- `MPCC_OGAM3_MPCC_OGAM_*`: OGAM3 output gamma mode/select/current-status fields, LUT index/data/control fields, per-channel RAMA/RAMB start/end/offset fields, and repeated RAMA/RAMB region descriptors for regions 0-33.
- `MPCC_OGAM3_MPCC_GAMUT_REMAP_*` and `MPCC_OGAM3_MPC_GAMUT_REMAP_C*_*`: OGAM3 gamut-remap control and A/B coefficient matrix fields, mirroring the OGAM2 pattern.
- `MPC_OUT[0-3]_*`: four MPC output instances, each with mux/rate/flow-control fields, denorm min/max clamp fields for R/Cr, G/Y, and B/Cb, CSC mode fields, and A/B output CSC coefficient matrix fields.
- `MPC_OUT_CSC_COEF_FORMAT`: per-output coefficient-format selectors for output CSC blocks 0-3 and current readback fields.
- `MPC_OCSC_TEST_DEBUG_INDEX` and `MPC_OCSC_TEST_DEBUG_DATA`: debug index/data access fields for output CSC testing.
- `MPC_RMU_CONTROL` and `MPC_RMU_MEM_PWR_CTRL`: RMU0/RMU1 mux selection/status and memory power force/disable/state/low-power mode fields.
- `MPC_RMU[0-1]_SHAPER_*`: shaper LUT mode/current-status, offsets, scales, LUT index/data/write-enable, and RAMA/RAMB piecewise-linear region descriptors.
- `MPC_RMU[0-1]_3DLUT_*`: 3D LUT mode, size/current-status, index, 16-bit pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale fields.
- `ABM0_*` and `ABM1_*`: backlight PWM levels and control, grouped register locks, ABM enable/bypass, input CSC coefficient selectors, ACE offset/slope/threshold fields, HGLS read-progress fields, histogram and luma-statistics fields for ABM0, and the beginning of the equivalent ABM1 block.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through token-pasting register access helpers:

1. A DCN 3.1.5 implementation includes `dcn_3_1_5_offset.h` and this matching `dcn_3_1_5_sh_mask.h`.
2. Register-list macros such as `SF(...)` or `ABM_SF(...)` paste register and field tokens into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. The generated shift/mask values are stored in register field tables.
4. Runtime helpers such as register update/get/wait macros use those tables to compose MMIO read-modify-write values.

Because of that pattern, this header does not branch or call anything, but an incorrect bit position or mask changes runtime hardware programming for color transforms, LUT selection, RMU power state, ABM frame-locking, histogram reads, or backlight calculations.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe mutable hardware state controlled elsewhere.

State described by this chunk includes:

- MPCC output gamma state: active/current OGAM modes, LUT indices/data, LUT host/config selections, per-channel RAMA/RAMB PWL endpoints, offsets, and region segmentation.
- Gamut-remap state: coefficient format, active/current remap mode, and A/B 3x4 matrix coefficient banks for OGAM2/OGAM3.
- MPC output state: output mux selection, flow/rate-control error/ack/disable bits, denorm mode and clamp ranges, output CSC coefficient format, output CSC modes, and A/B CSC matrix banks for four outputs.
- RMU state: RMU muxing, memory power state, low-power mode, shaper offsets/scales/LUT RAMs, PWL region descriptors, and 3D LUT index/data/read-write controls.
- ABM state: PWM ambient/user/target/current/final/minimum levels, ABM enable flags, frame-start update locks, HGLS and ACE locks, luma statistics, histogram bin shift metadata, histogram result registers, and master-lock state.

Several fields are status or readback fields rather than simple controls, such as `*_MODE_CURRENT`, `*_MUX_STATUS`, `*_MEM_PWR_STATE`, `*_REG_UPDATE_PENDING`, `*_READ_IN_PROGRESS`, `*_MISSED_FRAME`, and histogram/luma result fields.

## Dependencies

- Direct include users for this ASIC header include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`, and DCN 3.1.5 GPIO factory/translate files.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this chunk only gives bit layout, not MMIO register offsets.
- MPC field-table consumers are visible in headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h`, where `SF(MPC_OUT0_CSC_MODE, MPC_OCSC_MODE, mask_sh)` and RMU `SF(...)` entries paste these generated names.
- RMU runtime users are visible in `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c`, where register helpers read or update `MPC_RMU_CONTROL` and `MPC_RMU_MEM_PWR_CTRL` fields.
- ABM field-table consumers are visible in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`, where `ABM_SF(...)` entries paste ABM register and field names into mask/shift table entries.
- Correct operation also depends on the broader AMD DC register-helper macros that interpret the generated tables, such as `REG_UPDATE`, `REG_GET`, `REG_WAIT`, and related MMIO helpers.

## Risks And Invariants

- Exact generated-name fidelity is the primary invariant. These macros are API tokens for preprocessor concatenation; renaming a register, field, suffix, or instance number can break builds even if the numeric value remains valid.
- Shift and mask pairs must stay consistent. A mask with a mismatched shift can silently write adjacent hardware fields.
- Repeated instance families must remain aligned. `MPC_OUT0` through `MPC_OUT3`, `MPC_RMU0`/`MPC_RMU1`, and ABM0/ABM1 blocks intentionally repeat near-identical layouts; copy/paste drift between instances would compile but program the wrong bits.
- Banked A/B coefficient registers are distinct state. Confusing `_A` and `_B` gamut/CSC matrix fields can update the inactive or wrong coefficient bank.
- Many fields are lock/update/readback controls around frame timing, including `*_REG_LOCK`, `*_UPDATE_AT_FRAME_START`, `*_UPDATE_PENDING`, `*_READBACK_DB_REG_VALUE_EN`, and `*_IGNORE_MASTER_LOCK_EN`. Incorrect masks can cause missed-frame status, stale reads, or updates outside the intended frame boundary.
- Power-state fields in `MPC_RMU_MEM_PWR_CTRL` are especially sensitive because runtime code waits on memory power-state readbacks after forcing/clearing power controls.
- Full-width masks such as histogram result masks (`0xFFFFFFFFL`) are intentional result-register fields, not missing subfield decomposition.
- Chunk-local pair validation must account for boundaries: the chunk begins after part of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and ends before the last mask for `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`.

## Unresolved Cross-Chunk References

- Lines before 22637 contain the first part of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_6_7` and all earlier OGAM2 control, RAMA, and RAMB fields. Those are needed to validate the full OGAM2 block.
- Line 25153, just outside the requested range, contains the final `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS__ABM1_BL_REG_READ_MISSED_FRAME_CLEAR_MASK`; following lines contain `ABM1_DC_ABM1_HG_MISC_CTRL` and the rest of ABM1's luma/histogram block.
- The matching register offsets and base-index information are outside this chunk in `dcn_3_1_5_offset.h`.
- The generated source database for these ASIC register definitions is not present in the chunk, so hardware-authoritative meanings for enum values, legal ranges, and side effects must be resolved externally.
- Runtime sequencing for programming OGAM LUTs, gamut remap, OCSC, RMU shaper/3D LUT, and ABM is implemented in other display modules; this chunk only exposes the bitfield contract those modules consume.


### chunk_cb58b8e17f14_0011 lines 25153-27742

# Chunk Research: chunk_cb58b8e17f14_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 25153-27742

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 shift/mask register-field header. It contains C preprocessor constants only: `__SHIFT` values and `_MASK` values for display pipe register fields. There are no functions, structs, enums, executable statements, or include boundaries in this range.

The slice starts at the last `_MASK` define of `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`, then covers the rest of the ABM1 field groups, complete ABM2 and ABM3 blocks, four OPP/FMT/DPG/OPPBUF/OPP pipe/OPP pipe CRC instance groups, DSCRM0-2 forwarding fields, OPP top/perfmon fields, ODM0-3 fields, and most of the first OTG0 timing-generator block through the first two masks of `OTG0_OTG_CRC_CNTL`. The `_MASK` definitions for the rest of `OTG0_OTG_CRC_CNTL` continue after the requested line range.

## APIs And Data Defined

- The public API surface is a set of macro names following `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range has 2,111 `#define` lines: 1,062 shift constants and 1,049 mask constants. The mismatch is expected because the requested range starts and ends inside register groups.
- ABM fields cover adaptive backlight and luma/histogram control for ABM1, ABM2, and ABM3. Visible data includes PWM levels, duty-cycle limits, ABM enable/control bits, sample-rate counters, group locks, ACE slope/threshold controls, HGLS readback/progress status, luma statistics, histogram bin/index/result registers, and master-lock bits.
- DPG/FMT/OPPBUF/OPP pipe fields repeat for OPP instances 0-3. They define display pattern generator control, ramp/color/dimension/status fields; formatter clamp, dynamic expansion, bit-depth reduction, dithering, stereo, 4:2:0 mapping, and 4:2:2 edge-pixel fields; OPP buffer active width, segmentation, overlap, pixel repetition, and 3D parameters; OPP pipe clock control; and OPP pipe CRC control/result fields.
- DSCRM fields expose DSC forward routing controls for DSCRM0-2, including DSC forward enable, source select, memory power state, and memory power force.
- OPP top and performance monitor fields include OPP clock force/disable/gate controls, ABM mux selection, perf counter enable/reset/selection/state, manual trigger, event trace, overflow, clear, and low/high counter-value registers.
- ODM fields cover ODM0-3 input global control, data-source segment selection, data format/DSC mode, bytes-per-pixel, width/segment width, input clock control, memory config, and spare register fields.
- OTG0 fields visible here define horizontal and vertical timing totals/blank/sync positions, variable refresh and vtotal interrupt status fields, trigger A/B controls, force-count controls, flow control, stereo control/status, interlace control/status, pixel readback, status and counter readback, update/double-buffer controls, master enable, vertical interrupt 0-2 controls, and the beginning of CRC control.

## Control Flow

There is no runtime control flow in this header chunk. Runtime code uses these constants indirectly through register-list and field-list macros:

1. DCN315 resource setup includes `dcn_3_1_5_offset.h` and this matching shift/mask header.
2. Resource code builds per-block register descriptors from the offset header and shift/mask structs from token-pasted macro names in this header.
3. Display code calls MMIO helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_READ`, and related multi-field forms against those descriptors.
4. The helper layer combines a field value with the matching shift and mask before writes, or masks/shifts register values after reads.

Visible consumers in this repository include `dcn315_resource.c`, which initializes `abm_shift`/`abm_mask`, `opp_shift`/`opp_mask`, and `optc_shift`/`optc_mask` from macros that resolve into this header's names. `dmub_abm_create()` receives the ABM tables for each timing generator, `dcn20_opp_construct()` receives the OPP tables for four OPP instances, and timing-generator objects receive the OPTC/OTG/ODM tables through `struct optc`.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- ABM consumers use these constants to manipulate backlight PWM state, ambient/user/target/current ABM levels, duty-cycle calculations, sample-rate counters, HGLS readback locks, luma-statistics readback, histogram collection, and ACE configuration.
- OPP consumers use the FMT, DPG, OPPBUF, OPP pipe, and OPP pipe CRC fields to program output formatting, bit-depth reduction, dithering seeds, clamping, chroma subsampling, test-pattern generation, pipe clocking, buffer segmentation/overlap, and output CRC capture.
- DSCRM and OPP top fields influence DSC forwarding and OPP-level clocking/performance-monitor state.
- ODM/OPTC/OTG consumers use the visible fields to select OPP segment sources, configure ODM combine/DSC data formatting, program stream timing, handle vblank/vupdate/interrupt windows, manage update locks and double-buffer pending status, control stereo/interlace behavior, and configure or read CRC-related state.
- Repeated instance blocks are part of the state model: the same logical fields are replicated for ABM2/ABM3, OPP/FMT/DPG/OPPBUF/CRC instances 0-3, ODM0-3, and OTG0. Consumers rely on the macro prefixes to bind one logical field layout to the correct hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes this header and `dcn_3_1_5_offset.h`, then initializes DCN315 ABM, OPP, and OPTC shift/mask tables from generated macro lists.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` is the paired offset header. This chunk supplies bit positions and masks only, not MMIO addresses.
- ABM field lists and runtime object shapes come from `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h` and the DMUB ABM implementation under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`.
- OPP field lists and runtime operations come from `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h`, and their implementation files. These use `OPP_MASK_SH_LIST_DCN20` and related token-pasting macros against instance-0 names, then pair them with per-instance register offsets.
- OPTC/ODM/OTG consumers are defined in `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.h`, and the corresponding implementation files. `OPTC_COMMON_MASK_SH_LIST_DCN3_1` maps visible ODM0 and OTG0 fields into timing-generator shift/mask structs.
- DCN315 GPIO factory/translate code also includes this header, although the fields in this particular chunk are display pipeline fields rather than the GPIO-focused fields most relevant to that code.

## Risks And Invariants

- Numeric fidelity is the core invariant. Wrong shifts or masks still compile but can silently program the wrong hardware bits.
- Shift and mask pairs must remain aligned. For example, high-bit lock, pending, clear, and status fields often sit near bits `0x1c`-`0x1f`; a one-bit error can turn a status read into an unintended clear or lock operation.
- Macro names are API names. Token-pasting consumers depend on exact register prefixes, field names, and suffixes, so renaming a generated macro breaks builds even if the numeric value is unchanged.
- Instance prefixes must not be normalized by hand. Names such as `ABM2_DC_ABM1_*` reflect generated hardware naming, and consumers expect those exact names.
- Repeated OPP, FMT, DPG, OPPBUF, OPP pipe CRC, ODM, and ABM instance layouts are easy to corrupt with copy/paste changes. A value copied from the wrong instance can direct runtime programming to an unintended pipe or block.
- Many fields represent timing-sensitive update, double-buffer, interrupt, and CRC controls. Incorrect masks around `*_UPDATE_PENDING`, `*_UPDATE_LOCK`, vertical interrupt clear/status, OTG trigger, and CRC control fields can cause stale state, missed interrupts, bad scanout timing, or broken CRC validation.
- This is a generated ASIC register contract. Manual edits are brittle because regeneration can overwrite them and because nearby generated headers for related ASICs are similar but not interchangeable.
- The chunk is not standalone: it begins after the start of the `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS` group and ends before the complete `OTG0_OTG_CRC_CNTL` mask set.

## Unresolved Cross-Chunk References

- Lines before 25153 contain the address-block context for ABM1 and the shift definitions plus most masks for `ABM1_DC_ABM1_HGLS_REG_READ_PROGRESS`; this chunk begins with only the final mask from that register.
- Lines after 27742 contain the remaining masks for `OTG0_OTG_CRC_CNTL`, later OTG CRC/data/window registers, any remaining OPTC/OTG blocks, and the closing part of the generated header.
- Absolute register addresses, base indices, and per-instance address mapping are outside this chunk in `dcn_3_1_5_offset.h`.
- Valid enum values, write sequencing, latch timing, and hardware side effects are not encoded in this header; they must be inferred from OPP, ABM, OPTC, DMUB, and hardware documentation.
- Some defined fields may exist for generated completeness even if the visible DCN315 resource lists initialize only a subset into runtime structs.


### chunk_c3b2a0d0213f_0012 lines 27743-30221

# Chunk Research: chunk_c3b2a0d0213f_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 27743-30221

## Scope

This chunk is part of a generated AMD DCN 3.1.5 ASIC register shift/mask header. It contains C preprocessor `#define` constants only; there are no functions, types, runtime branches, or executable statements in this range. The constants form the bitfield API used by display driver code to pack and unpack 32-bit MMIO register fields for OPTC/OTG display timing blocks.

The range contains 2,138 `#define` entries: 1,066 `__SHIFT` constants and 1,072 `_MASK` constants. It spans the tail of the `OTG0` block, complete `OTG1` and `OTG2` blocks, and the beginning/middle of `OTG3`:

- `OTG0`: partial block, continuing in the middle of `OTG0_OTG_CRC_CNTL` masks and running through `OTG0_OTG_SPARE_REGISTER`.
- `OTG1`: complete `dce_dc_optc_otg1_dispdec` address block from `OTG1_OTG_H_TOTAL` through `OTG1_OTG_SPARE_REGISTER`.
- `OTG2`: complete `dce_dc_optc_otg2_dispdec` address block from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- `OTG3`: partial `dce_dc_optc_otg3_dispdec` address block from `OTG3_OTG_H_TOTAL` through the first mask of `OTG3_OTG_STATIC_SCREEN_CONTROL`.

## APIs and Register Fields

The public surface in this chunk is the macro naming contract:

- `OTG<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `OTG<n>_<REGISTER>__<FIELD>_MASK` gives the aligned bit mask for the same field.
- Register comments such as `//OTG1_OTG_CRC_CNTL` group the field constants, while `// addressBlock: dce_dc_optc_otg1_dispdec` introduces an instance-specific OTG block.

The complete `OTG1` and `OTG2` groups expose the same register families:

- Timing geometry: `OTG_H_TOTAL`, `OTG_H_BLANK_START_END`, `OTG_H_SYNC_A`, `OTG_H_SYNC_A_CNTL`, `OTG_H_TIMING_CNTL`, `OTG_V_TOTAL`, `OTG_V_TOTAL_MIN`, `OTG_V_TOTAL_MAX`, `OTG_V_TOTAL_MID`, `OTG_V_BLANK_START_END`, `OTG_V_SYNC_A`, and `OTG_V_SYNC_A_CNTL`.
- Dynamic refresh and v-total control: `OTG_V_TOTAL_CONTROL`, `OTG_V_TOTAL_INT_STATUS`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_V_TOTAL_CHANGE`, `OTG_DRR_TRIGGER_WINDOW`, and `OTG_DRR_CONTROL`.
- Trigger and force-count controls: `OTG_TRIGA_CNTL`, `OTG_TRIGA_MANUAL_TRIG`, `OTG_TRIGB_CNTL`, `OTG_TRIGB_MANUAL_TRIG`, `OTG_FORCE_COUNT_NOW_CNTL`, `OTG_TRIG_MANUAL_CONTROL`, and `OTG_MANUAL_FLOW_CONTROL`.
- Master/output and scan state: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_MASTER_UPDATE_MODE`, `OTG_MASTER_UPDATE_LOCK`, `OTG_UPDATE_LOCK`, `OTG_DOUBLE_BUFFER_CONTROL`, `OTG_GLOBAL_CONTROL0` through `OTG_GLOBAL_CONTROL4`, `OTG_PIPE_UPDATE_STATUS`, and `OTG_SPARE_REGISTER`.
- Status/readback counters: `OTG_STATUS`, `OTG_STATUS_POSITION`, `OTG_NOM_VERT_POSITION`, `OTG_STATUS_FRAME_COUNT`, `OTG_STATUS_VF_COUNT`, `OTG_STATUS_HV_COUNT`, `OTG_COUNT_CONTROL`, `OTG_COUNT_RESET`, pixel readback registers, snapshot status/control/position/frame registers, and vertical interrupt status/control registers.
- Stereo and interlace: `OTG_STEREO_FORCE_NEXT_EYE`, `OTG_STEREO_STATUS`, `OTG_STEREO_CONTROL`, `OTG_INTERLACE_CONTROL`, `OTG_INTERLACE_STATUS`, and `OTG_3D_STRUCTURE_CONTROL`.
- CRC and validation: `OTG_CRC_CNTL`, `OTG_CRC_CNTL2`, CRC window controls for CRC0/CRC1, CRC data registers for CRC0 through CRC3, and CRC signature masks.
- Static screen, global sync, GSL, DSC, DTO, and request helpers: `OTG_STATIC_SCREEN_CONTROL`, `OTG_GLOBAL_SYNC_STATUS`, `OTG_GSL_CONTROL`, `OTG_GSL_WINDOW_X`, `OTG_GSL_WINDOW_Y`, `OTG_GSL_VSYNC_GAP`, `OTG_VSTARTUP_PARAM`, `OTG_VUPDATE_PARAM`, `OTG_VREADY_PARAM`, `OTG_VUPDATE_KEEPOUT`, `OTG_DSC_START_POSITION`, `OTG_M_CONST_DTO0`, `OTG_M_CONST_DTO1`, and `OTG_REQUEST_CONTROL`.

Most coordinate and timing fields use 15-bit masks such as `0x00007FFFL` or `0x7FFF0000L`. Several vertical update/startup fields use 10-bit or 16-bit masks. Status/control registers use single-bit fields for enable/status/clear semantics and small multi-bit fields for mode, select, polarity, frequency, or pending state. DTO phase/modulo and spare registers use full 32-bit masks.

## Control Flow

There is no C control flow in this chunk. The implicit control flow is in how downstream code combines these constants:

1. Select an OTG instance-specific register field macro, for example `OTG1_OTG_V_TOTAL__OTG_V_TOTAL_MASK`.
2. Shift a raw field value by the matching `__SHIFT` amount.
3. Mask it with the matching `_MASK`.
4. Write or read the backing MMIO register through AMD DC register access helpers defined elsewhere.

Interrupt-like registers in this chunk expose the state machine hooks that runtime code will drive: event occurred, interrupt status, clear/ack, mask, and interrupt type fields appear for v-total, vertical interrupt, global sync, static screen, and DRR timing status. The clear/ack bits are declarative here; actual write-one-to-clear or read-modify-write behavior must be confirmed in users or hardware documentation outside this chunk.

## State and Data Model

The chunk defines static compile-time constants. It does not allocate storage or own mutable state. Runtime state represented by the macros belongs to the hardware OTG blocks:

- Timing state: horizontal/vertical totals, blanking windows, sync positions, startup/update/ready offsets, and DSC start position.
- Synchronization state: vstartup/vupdate/vready events, global update/master update lock, GSL windows, GSL vsync gap, and double-buffer pending fields.
- Scanout status: current horizontal/vertical position, active/blank/sync flags, frame counters, field/eye state, and snapshot positions.
- Event and interrupt state: vertical interrupt lines, v-total min events, static-screen interrupts, DRR timing update/reach events, force-vsync/force-count occurrences, and CRC one-shot pending bits.
- Validation/readback state: pixel data readbacks, CRC data registers, CRC window selection, and signature masks.

`OTG1` and `OTG2` are internally symmetric in this chunk, with 339 shift and 339 mask definitions each. `OTG0` is incomplete at the front of the range, so it shows more masks than shifts in this slice. `OTG3` is incomplete at the end of the range, so it shows more shifts than masks in this slice.

## Dependencies

These macros depend on the generated register naming and bit layout conventions used by the AMD display core. They are intended to be consumed with the corresponding register offset header and the display core register-access helper macros/functions, not used as standalone logic.

Important external dependencies visible by convention but not defined in this chunk:

- Register address definitions for the same OTG instances, likely in a paired `dcn_3_1_5_offset.h` or nearby ASIC register header.
- Driver helpers that pair field masks and shifts for read/modify/write operations.
- Higher-level DCN/OPTC code that maps logical timing generators to OTG0, OTG1, OTG2, and OTG3.
- Hardware specifications defining legal field values and side effects for status, clear, ack, pending, update-lock, CRC, DRR, GSL, stereo, and static-screen controls.

## Risks

- Boundary split risk: the chunk starts after the `OTG0_OTG_CRC_CNTL` shift definitions and after some of its masks. Any generated documentation or validator that assumes every register group in the chunk is complete will misinterpret `OTG0_OTG_CRC_CNTL`.
- Boundary split risk at the end: `OTG3_OTG_STATIC_SCREEN_CONTROL` is only partially present; only its shifts and first mask are in this slice. The remaining masks and following `OTG3` registers are cross-chunk.
- Copy/paste symmetry risk: OTG instance blocks are highly repetitive. A single wrong prefix, shift, or mask would compile cleanly but target the wrong bitfield for one pipeline.
- Mask/shift pairing risk: consumers must use the matching `__SHIFT` and `_MASK` for the same instance/register/field. Mixing `OTG1` masks with `OTG2` register offsets or using an adjacent field's shift would not be caught by the preprocessor.
- Side-effect risk: fields named `CLEAR`, `ACK`, `STATUS`, `PENDING`, and `OCCURRED` imply hardware side effects or latched state. This header does not encode access type, reset value, or write semantics.
- Width/range risk: many fields have non-obvious widths, such as 15-bit coordinate fields, 10-bit vupdate width/DSC line fields, 24-bit frame counts, and full 32-bit DTO fields. Runtime code must validate inputs before shifting.
- Signedness/type risk: constants use an `L` suffix. On unusual compilation targets where `long` width differs, consumers should still treat these as 32-bit register masks through the existing driver types.

## Unresolved Cross-Chunk References

- The opening `OTG0_OTG_CRC_CNTL` register group is incomplete in this chunk. Its comment and its earlier `__SHIFT` definitions, including `OTG_CRC_EN`, `OTG_CRC_DUAL_LINK_EN`, and other leading masks, are in the previous chunk.
- The `OTG0` address-block introduction and its earlier timing/control/status register definitions are in the previous chunk.
- `OTG3_OTG_STATIC_SCREEN_CONTROL` continues in the next chunk with the remaining masks after `OTG_STATIC_SCREEN_EVENT_MASK_MASK`.
- The rest of the `OTG3` address block after static-screen control, including later 3D/GSL/global/DRR/DTO/request/DSC/update/spare register groups, is in the next chunk.
- The paired register offset macros and any higher-level AMD display code that interprets these bitfields are outside this chunk.


### chunk_ea415d94f8e2_0013 lines 30222-32647

# Chunk Research: chunk_ea415d94f8e2_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 30222-32647

## Scope

This chunk is a generated AMD DCN 3.1.5 register-field shift/mask header segment. It exports preprocessor constants only; there are no C functions, structs, runtime branches, or local variables. Within this range there are 2166 `#define` entries: 1080 `__SHIFT` constants and 1086 `_MASK` constants.

The range starts in the middle of `OTG3_OTG_STATIC_SCREEN_CONTROL`, containing only the latter mask macros for that register, and ends in the middle of `DP1_DP_SEC_FRAMING1`, containing only two shift macros for that register.

## APIs And Exported Surface

The API surface is token-concatenation friendly register field metadata:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `REGISTER__FIELD_MASK` gives the aligned bit mask for the same field.
- Register block comments, such as `//DP0_DP_SEC_CNTL`, group related defines but do not affect compilation.

The visible exported register families are:

- `OTG3_*`: timing generator 3 controls, global sync status, master update locking, global swap lock, dynamic refresh rate timing, request control, DSC start position, pipe update status, and spare registers.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, and `OPTC_MISC_SPARE_REGISTER`: OPTC/misc display pipe selection, clock, and memory power control fields.
- `DC_PERFMON17_*`: performance counter and performance monitor control, state, threshold/current-value interrupt, and low/high counter fields.
- `HPD0_*` through `HPD4_*`: hot-plug-detect interrupt status/control, HPD control, fast training, and toggle filter fields for five HPD instances.
- `DP0_*`: a large and mostly complete DisplayPort link/stream/secondary-data-packet block, including link control, pixel format, MSA metadata, stream control, DPHY controls and CRC, fast training, secondary packet controls, MSE/MSO, DSC, DisplayPort audio, metadata, ALPM, and GSP8-GSP11 controls/status.
- `DIG0_*`: digital front-end/back-end, HDMI, AFMT, TMDS, CRC, FIFO, metadata/infoframe/generic packet, ACR, data-bypass, and disable/version fields.
- `DP1_*`: beginning of the second DisplayPort block from link control through `DP_SEC_CNTL1`, plus the first two `DP1_DP_SEC_FRAMING1` shifts.

Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, both including this header with `dcn_3_1_5_offset.h`. Consumers typically use helper macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` to concatenate register and field tokens into these definitions.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

- Driver code selects register addresses from the paired offset header and field metadata from this shift/mask header.
- Register helper macros compose writes, reads, interrupt clears, status tests, and packed field updates using the exported shift/mask constants.
- Hardware-side state changes are implied by field names such as `*_INT_STATUS`, `*_EVENT_CLEAR`, `*_ACK`, `*_PENDING`, `*_STATUS`, and `*_BUSY`, but this chunk does not implement those semantics.

## State Model

The represented state is hardware register state, encoded as immutable C preprocessor constants. Important visible state categories include:

- OTG timing/synchronization state: startup/update/ready event bits, global sync status, update locks, GSL windows, DRR timing events, and static-screen controls.
- Interrupt and event state: HPD interrupt status/control bits, OTG DRR events, DP video interrupt control, DP fast-training completion status, HDMI packet collisions, and perfmon threshold/current-value interrupt fields.
- Link/stream programming state: DP link control, pixel encoding, MSA fields, DPHY training/test/CRC, scrambling, FEC, MSE/MSO stream allocation, DSC control, ALPM, and secondary data packet scheduling.
- HDMI/TMDS/DIG state: HDMI deep color/control/status, audio/ACR/VBI/infoframe/generic packet controls, AFMT enable, DIG FE/BE control, TMDS balancing/control characters, FIFO status, and output CRC.
- Memory/power state: `ODM_MEM_PWR_CTRL*` and `ODM_MEM_PWR_STATUS` fields configure or expose memory power modes for ODM-related resources.

All constants are compile-time literals with `L` suffixes. Any state mutation happens in external register-access code, not here.

## Dependencies

This chunk depends on consistency with:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h` for matching register offsets and base-index macros.
- DCN 3.1.5 register access helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Higher-level AMD display modules that define register lists, field lists, IRQ sources, and DMUB/DC service wrappers.
- Hardware register documentation or generator inputs that define the authoritative field positions.

Several patterns are repeated across instances (`HPD0`-`HPD4`, `DP0` and `DP1`, generic packet slots, GSP slots). Consumers may rely on this regular naming to build per-instance tables.

## Risks

- Boundary risk: the chunk begins after the `OTG3_OTG_STATIC_SCREEN_CONTROL` shift macros and first mask, and ends before the `DP1_DP_SEC_FRAMING1` masks. A merged report must combine neighboring chunks to avoid treating those registers as incomplete.
- Generated-header drift: a wrong bit shift or mask compiles cleanly but can program incorrect hardware bits, causing display timing, link training, interrupt, HDMI packet, or power-state failures.
- Token naming sensitivity: helper macros require exact register and field names. Renaming, case changes, or dropping double underscores would be build-breaking.
- Parser ambiguity: fields whose names contain `MASK` generate symbols like `*_MASK_MASK`; automated analysis must distinguish the field name from the suffix.
- Repeated blocks can hide copy/paste or generator errors. DP0 is mostly complete in this chunk, while DP1 is partial and should not be assumed complete from this chunk alone.
- Many status/clear/ack fields likely have hardware-specific read/clear behavior inferred from names, but this header does not document write-one-to-clear, sticky, or side-effect semantics.

## Unresolved Cross-Chunk References

- Prior chunk needed: full `OTG3_OTG_STATIC_SCREEN_CONTROL` definition, especially all `__SHIFT` macros and `OTG_STATIC_SCREEN_EVENT_MASK_MASK`, appears before line 30222.
- Next chunk needed: `DP1_DP_SEC_FRAMING1` masks and subsequent DP1 secondary-packet/audio/MSE/MSO/DSC fields continue after line 32647.
- Offset/header pairing needed: this chunk names fields but not register addresses; complete understanding requires the matching `dcn_3_1_5_offset.h` entries.
- Consumer mapping needed: this chunk does not show which fields are selected by `DMUB_DCN315_FIELDS()`, IRQ tables, or display-core link/stream code.


### chunk_1ebcd573f601_0014 lines 32648-35030

# Chunk Research: chunk_1ebcd573f601_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 32648-35030

## Scope

This chunk is a generated AMD DCN 3.1.5 register field shift/mask header slice. It contains preprocessor definitions and register/address-block comments only. There are no C functions, structs, executable statements, branches, loops, locks, or direct MMIO operations in this range.

The exported API shape is the generated macro namespace used by AMDGPU Display Core register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk starts inside `DP1_DP_SEC_FRAMING1`: only the two `_MASK` macros for that register are visible here, while its `__SHIFT` definitions and register heading are before line 32648. The chunk ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL4`: only the two `__SHIFT` macros for generic packet lines 6 and 7 are visible here, while the corresponding masks and following DIG2 HDMI/TMDS fields are after line 35030.

## APIs And Macro Families

- DP1 secondary-data and MST tail fields: `DP1_DP_SEC_FRAMING1-4`, audio N/M and readback registers, timestamp mode, ASP packet coding/priority/version override, MSE rate/update/SAT slot allocation tables and status, MSE link timing/miscellaneous controls, DPHY BS/SR swap and HBR2 pattern control, MSA timing parameters, MSO controls, DSC mode/slice width, secondary packet GSP send/line/double-buffer controls, DP double-buffer control, MSA/VBID overrides, metadata packet transmission, DSC bytes-per-pixel, ALPM sleep/standby controls, GSP8-GSP11 controls, and GSP enable double-buffer pending status.
- `dce_dc_dio_dig1_dispdec` DIG1 digital/HDMI/TMDS fields: front-end source/stereo/start/bypass/pixel/Dolby Vision/TMDS format fields; output CRC control/result; clock/test/random pattern generation; FIFO status and calibration controls; HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls; HDMI double-buffer control; ACR CTS/N programming and readback for 32/44/48 kHz families; AFMT clock control; digital back-end enable/mode/HPD/source fields; TMDS sync/control character/pattern/DC-balance/control-bit generation; DIG version; and force-disable.
- `dce_dc_dio_dp2_dispdec` DP2 fields: link status/training, pixel format, MSA colorimetry/config/misc, video stream enable/status, steer FIFO and overflow handling, DPHY internal control, video M/N timing and values, link framing, HBR2 eye pattern, VBID/MSA location, video-disable interrupts, DPHY FEC/scrambler/bypass/skew/test controls, training pattern, DPHY symbol registers, 8b10b/PRBS/scrambler/CRC/fast-training controls and statuses, full secondary-data packet controls, MST MSE/MSO/DSC/metadata/ALPM/GSP controls, and DP double-buffer/update status fields.
- `dce_dc_dio_dig2_dispdec` DIG2 beginning fields: front-end controls, CRC/test-pattern/FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe controls, generic packet send/continuous/line-reference/update-lock controls for packets 0-14, immediate-send and pending bits for packets 0-14, general-control AVMUTE/packing phase bits, and the start of generic packet line-number controls 0-7.

## Control Flow And Programming Model

There is no executable control flow in the header. Runtime behavior is implied by the field names and implemented by AMD display driver code that combines these masks/shifts with companion register offsets.

The visible programming model is register-field packing and polling. Callers write configuration fields by shifting values into the masked bit ranges, often through generated `SF(...)`/register-table helpers, and read status fields by masking and shifting MMIO values.

Several hardware sequences are implied:

- Secondary-data packet programming uses enable/send/continuous/line-reference/line-number fields, then observes `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, collision, and double-buffer pending/status bits.
- MST/DP MSE programming uses rate X/Y fields, SAT slot allocation tables for sources 0-5, update-pending bits, SAT status readback, link timing, and MSE misc timestamp/blank/zero-encoder fields.
- DP2 link/video programming uses link-training status, stream enable/status, M/N generation, link framing, DPHY training/scrambling/FEC/CRC, and interrupt ack/mask/status fields.
- HDMI programming uses control/status registers, metadata packets, ACR packet controls plus CTS/N values, VBI/infoframe/generic packet send controls, immediate-send pending bits, AVMUTE/general-control fields, and HDMI double-buffer locks/taken/pending status.
- DIG front/back-end programming selects source and pixel path, enables DIG start/backend, configures CRC/test/FIFO behavior, and may use TMDS pattern/control/DC-balance generation for HDMI/DVI style output.

## State Represented

The macros are compile-time constants and do not mutate software state. They describe hardware state fields, including:

- DP1 tail state for secondary packet timing, audio clock values, MST slot allocation, MSO/DSC setup, DP double-buffer state, metadata transmission, ALPM link sleep/standby, and extended GSP packet state.
- DIG1 state for digital front-end routing, Dolby Vision metadata status, output CRC capture, test patterns, FIFO level/error/calibration state, HDMI packet generation/error state, ACR values, AFMT audio clock state, digital back-end/HPD/mode state, TMDS sync/control/DC-balance generation, version, and force-disable.
- DP2 state for link training/status, stream enablement, FIFO/overflow interrupts, DPHY FEC/scrambler/training/CRC/PRBS/fast-training state, DP secondary packet state, MST slot allocation, DSC/MSO metadata, ALPM, and GSP double-buffer pending state.
- DIG2 partial state for the same front-end/FIFO/HDMI packet/control/status families as DIG1, plus the first generic packet line-number fields.

## Dependencies And Consumers

This chunk depends on the C preprocessor and the generated AMD register-header naming convention. It must be paired with matching DCN 3.1.5 offset/base-index definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`, to identify the MMIO addresses for these field layouts.

The practical consumers are AMDGPU Display Core code and generated register tables that expect exact register and field names. These consumers supply access ordering, read-modify-write behavior, polling loops, interrupt handling, enum values for multi-bit fields, and hardware-specific sequencing. None of those semantics are encoded directly in this header slice.

## Risks And Invariants

- The chunk is not self-contained at either boundary. `DP1_DP_SEC_FRAMING1` starts before this range, and `DIG2_HDMI_GENERIC_PACKET_CONTROL4` continues after this range.
- Repeated instance families must stay aligned unless the hardware specification intentionally differs. DP1 and DP2 share many secondary/MSE/MSO/GSP layouts, and DIG1/DIG2 share many HDMI/TMDS layouts.
- Status, pending, clear, ack, mask, and enable fields are adjacent in many registers. Callers must preserve unrelated bits and honor write-one-to-clear or hardware-latched semantics from driver code or hardware docs.
- Multi-bit field widths alone do not define valid enum values, units, reset values, or legal programming order. This is important for timing positions, packet line numbers, link training, DPHY controls, DSC slice/bytes-per-pixel fields, source selects, color formats, and ACR values.
- Any generated shift/mask mismatch can silently program the wrong MMIO bits, causing display routing failures, packet timing errors, lost HDMI/DP secondary data, bad audio clock recovery, link-training failures, CRC misreads, or display hangs.
- Immediate-send, double-buffer, pending, and active fields should not be treated as ordinary static configuration fields; they reflect hardware progress and may require polling or ack handling outside this chunk.

## Unresolved Cross-Chunk References

- Lines before 32648 contain the beginning of `DP1_DP_SEC_FRAMING1` and earlier DP1 register families, including DP1 link/video/DPHY and initial secondary packet control fields.
- Lines after 35030 contain the masks for `DIG2_HDMI_GENERIC_PACKET_CONTROL4`, later DIG2 generic packet line controls, DIG2 HDMI DB/ACR/AFMT/backend/TMDS fields, and likely the rest of the DIG2 block.
- Companion offset/base-index headers are required to bind these shift/mask macros to real registers.
- Driver source outside this header is required to resolve enum meanings, update-lock sequencing, interrupt clear behavior, packet scheduling rules, HDMI ACR value calculation, DP link-training order, and DPHY/ALPM power-state constraints.
- The generator input or hardware register specification is not visible in this line range, so numeric correctness of the masks and shifts cannot be independently proven from this chunk alone.


### chunk_3b8395f425ea_0015 lines 35031-37441

# Chunk Research: chunk_3b8395f425ea_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 35031-37441

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 shift/mask header. It contains preprocessor constants for register bit fields, not executable code. The visible range starts inside the `DIG2_HDMI_GENERIC_PACKET_CONTROL4` register definition and ends inside the `DP4_DP_ALPM_CNTL` register definition.

The range covers 2,170 `#define` lines: 1,086 `__SHIFT` constants and 1,084 `_MASK` constants. The major visible blocks are the tail of `DIG2` HDMI/TMDS definitions, all visible `DP3` DisplayPort definitions, all visible `DIG3` frontend/backend HDMI/TMDS definitions, and the beginning-to-middle of the `DP4` DisplayPort block through the first three `DP4_DP_ALPM_CNTL` masks.

## APIs And Data Defined

- The public API surface is macro-only. Macros are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the field's bit position in its 32-bit MMIO register. Each `_MASK` macro gives the corresponding field mask, with values written as long integer literals such as `0x00000001L` or `0xFFFF0000L`.
- `DIG2` definitions in this range include HDMI generic packet line fields, HDMI double-buffer status/control, ACR CTS/N fields for 32/44/48 kHz audio clocks, AFMT audio clock controls, DIG backend enable/source/mode/HPD fields, TMDS control characters, sync patterns, DC balancer controls, CTL generator controls, version, and force-disable fields.
- `DP3` definitions cover DisplayPort link status, pixel format, MSA colorimetry/misc/timing, video timing and stream controls, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N values, MST/MSE allocation and status fields, MSO/DSC controls, generic secondary packet slots `GSP0` through `GSP11`, metadata transmission, bytes-per-pixel, ALPM controls, and `GSP8` through `GSP11` dedicated controls/status.
- `DIG3` definitions cover digital frontend selection, output CRC, generated clock/test/random patterns, FIFO status/error counters, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet/GC/DB/ACR status fields, AFMT audio clocking, backend controls, TMDS sync/control/DC-balancer fields, version, and force-disable.
- `DP4` definitions mirror the `DP3` DisplayPort field families through `DP4_DP_ALPM_CNTL`, but this chunk stops before the full `DP4_DP_ALPM_CNTL` mask set and before `DP4` `GSP8`-plus dedicated controls.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by AMD display driver code at compile time through register access helpers and register-list initializers.

The typical consuming flow is:

1. A DCN 3.1.5 implementation includes `dcn_3_1_5_offset.h` for register offsets and this `dcn_3_1_5_sh_mask.h` header for field positions and masks.
2. Register table macros or direct register helpers paste a symbolic register and field name into the `__SHIFT` and `_MASK` macro names.
3. Update helpers use the mask to clear or isolate a field and the shift to position the new value before MMIO write, or to extract field values after MMIO read.
4. The resulting writes affect HDMI/TMDS/DIG/DP link programming, packet scheduling, audio clock regeneration, MST/MSO/DSC state, ALPM state, and double-buffer handshakes.

## State And Data Effects

- This header has no mutable C state and performs no reads or writes by itself.
- The constants describe hardware register layout. State changes happen only in consumers that use these masks and shifts in MMIO reads, writes, or read-modify-write updates.
- Visible state domains include HDMI generic/infoframe/audio packets, HDMI and DP double-buffer pending/taken/lock bits, audio clock regeneration values, DIG frontend/backend routing, TMDS encoder controls, DP link-training status, DP video stream timing, DPHY training/scrambling/CRC state, DP secondary packet scheduling, MST/MSE allocation slots, MSO stream splitting, DSC enable and bytes-per-pixel, metadata packet scheduling, and ALPM sleep/standby requests.
- Several fields represent status or handshake state rather than ordinary configuration, for example `*_PENDING`, `*_TAKEN`, `*_SEND_ACTIVE`, `*_SEND_DEADLINE_MISSED`, CRC result fields, FIFO overflow/underflow flags, and link-training/status fields.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; consumers need both offsets and shift/mask constants to access fields correctly.
- Direct in-tree includes of the DCN 3.1.5 generated register headers appear in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`.
- Field macros depend on naming conventions used throughout AMD display code, including token-pasting register macros that expect exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` forms.
- The hardware semantics are external to the header: the ASIC register database/generator, DCN display code, DMUB code, IRQ/GPIO/resource initialization, and MMIO helper macros define when and how these fields are used.
- The visible `DIG2`, `DP3`, `DIG3`, and `DP4` instance numbers must align with the corresponding offset-header register instances and hardware DIO/DIG/DP address blocks.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A one-bit shift or mask error can silently write the wrong hardware field while still compiling cleanly.
- Shift/mask pairs must stay synchronized. A consumer usually expects both macros for a field; this chunk's two missing pairs are caused by chunk boundaries, not necessarily by source defects.
- The range is not syntactically or semantically standalone. It begins after the `DIG2_HDMI_GENERIC_PACKET_CONTROL4__HDMI_GENERIC6_LINE__SHIFT` and `DIG2_HDMI_GENERIC_PACKET_CONTROL4__HDMI_GENERIC7_LINE__SHIFT` definitions, and it ends before the remaining `DP4_DP_ALPM_CNTL` masks.
- Repeated DP3/DP4 and DIG2/DIG3 blocks are intentionally similar but instance-specific. Copying fields between instances without preserving prefixes can redirect writes to the wrong display engine.
- Many control groups include write-one-clear, pending/taken, send-active, or deadline-missed fields. Consumers must know which bits are writable commands versus read-only status before using the masks in generic read-modify-write paths.
- Wide line-number fields commonly occupy `0xFFFF0000L`, while single-bit enable/status fields occupy sparse low bits. Validation tools should check mask/shift consistency but should not assume fields are densely packed.
- This generated header should not be hand-edited casually; regeneration or hardware database comparison is the safer validation path.

## Unresolved Cross-Chunk References

- Lines before 35031 contain the start of `DIG2_HDMI_GENERIC_PACKET_CONTROL4`, including the missing shift macros for the two line fields whose masks are visible at the top of this chunk.
- Lines after 37441 contain the rest of `DP4_DP_ALPM_CNTL`, including masks for standby pending, immediate sleep/standby, training-switch-between-video, and sleep/standby line number, followed by later `DP4` packet-control definitions.
- The offset values for every register named here are outside this chunk in `dcn_3_1_5_offset.h`.
- The earlier `DIG2` frontend/HDMI packet-control definitions and later `DP4` `GSP8`-plus definitions are outside this requested range, so this chunk cannot establish complete per-instance coverage.
- The actual MMIO read/write paths, field update helpers, and runtime sequencing rules for HDMI, TMDS, DP, MST, DSC, MSO, metadata, and ALPM programming are outside the header.


### chunk_355eed6b0cc9_0016 lines 37442-39849

# Chunk Research: chunk_355eed6b0cc9_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 37442-39849

## Scope

This chunk is a middle slice of the generated DCN 3.1.5 register shift/mask header. It contains 2,167 preprocessor definitions, all shaped as `#define <REGISTER>__<FIELD>__SHIFT <bit>` or `#define <REGISTER>__<FIELD>_MASK <bitmask>`. There are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The chunk starts mid-register with the final four masks for `DP4_DP_ALPM_CNTL`, then covers complete `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` and `DP4_DP_GSP_EN_DB_STATUS`. It then defines the `DIG4` display encoder/front-end/back-end, HDMI, generic packet, AFMT, and TMDS fields. The later portion covers repeated AFMT audio-format blocks for AFMT0 through AFMT4, DME metadata engine blocks for DME0 through DME3, VPG generic-packet metadata blocks for VPG0 through VPG3, and ends at the first three shift definitions of `DME4_DME_CONTROL`.

## APIs And Data Defined

- The public API surface is macro-only bitfield metadata for DCN 3.1.5 MMIO registers. Consumers combine these definitions with matching register offset macros to read, write, or update fields safely.
- `*_SHIFT` macros define the least-significant bit position of a field. `*_MASK` macros define the full field mask in the 32-bit register word.
- `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` expose DisplayPort secondary generic-stream packet controls: MSO lane enable nibbles, enable/send bits, line reference, idle/send-any-line options, pending/active/deadline status bits, and 16-bit line numbers. `DP4_DP_GSP_EN_DB_STATUS` reports double-buffer pending state for GSP0 through GSP11.
- `DIG4` macros cover the fourth digital encoder path: front-end source select/start/Dolby Vision flags, output CRC controls/results, clock and test patterns, random-pattern seed, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet registers, HDMI double-buffer state, ACR CTS/N fields, backend enable/mode/HPD selection, TMDS control characters, TMDS DC balancing, TMDS control-bit generation, version, and force-disable.
- `AFMT0` through `AFMT4` repeat the same audio formatter register layout for each digital instance. These include HDMI audio packet scheduling, audio layout/channel enable/DP stream ID/HBR override, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp/test pattern controls, audio status, sample-send controls, source select, and AFMT memory power fields.
- `DME0` through `DME3` provide metadata engine field definitions for HUBP requestor selection, engine enable, stream type, metadata double-buffer pending/taken/clear/disable, transmission-missed status/clear, and memory power controls. `DME4_DME_CONTROL` begins in this chunk but only its first three shifts are visible.
- `VPG0` through `VPG3` provide video packet generator definitions for generic packet RAM access/data bytes, frame-update and immediate-update controls for generic packets 0-14 plus their pending bits, generic lock/conflict status, memory power, ISRC data access/data bytes, and MPEG infoframe payload/update fields.

## Control Flow

There is no runtime control flow in this header chunk. The generated macros participate in control flow indirectly through register-access helpers in AMD display code:

1. A DCN 3.1.5 component includes this shift/mask header and the matching offset header.
2. Register tables or token-pasting helper macros select a register and field by name.
3. Generic read/modify/write helpers use the `MASK` and `SHIFT` values to encode a field into a 32-bit MMIO register or decode a field from a register read.
4. Hardware behavior then follows from the programmed field: packet send requests may become pending/active, audio and HDMI packet state may be double-buffered, CRC/test-pattern blocks may start or report results, and metadata/VPG updates may wait for frame or immediate update handshakes.

The visible handshaking patterns are important even though they are not executable here: many groups define command bits alongside `*_PENDING`, `*_ACTIVE`, `*_TAKEN`, `*_CLR`, `*_ERROR`, or `*_MISSED` bits, implying that consumers must sequence writes and polls against hardware status.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Consumers of these macros affect hardware register state in DP4 secondary packet scheduling, DIG4 video encoding, HDMI/AFMT audio packet generation, TMDS test/control generation, DME metadata transmission, and VPG generic/ISRC/MPEG info packet memory.
- Double-buffer state appears in several families: `DP4_DP_GSP_EN_DB_STATUS`, `DIG4_HDMI_DB_CONTROL`, `DIG4_HDMI_GENERIC_PACKET_CONTROL10`, and DME metadata `DB_PENDING`/`DB_TAKEN` fields. These fields represent pending hardware-visible state transitions rather than simple software variables.
- Error/status fields include FIFO level errors, HDMI audio/VBI/error interrupts, Dolby Vision metadata missed, GSP send deadline missed, AFMT audio FIFO overflow and enable-change status, VPG generic conflicts, and DME metadata transmission missed.
- Memory/power state fields appear in AFMT memory power, DME memory control, and VPG memory power registers. Misprogramming these can affect whether packet or metadata RAM is accessible.

## Dependencies

- This file is the shift/mask half of a generated register contract. It depends on the matching DCN 3.1.5 offset definitions for actual register addresses, normally in `dcn_3_1_5_offset.h`.
- Consumers generally come from AMDGPU display DCN code that uses register tables and helper macros to combine `mm<REGISTER>` offsets with `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The logical dependencies are display protocols and hardware blocks: DisplayPort secondary data packets, HDMI infoframes and ACR/audio packets, TMDS encoding, AFMT audio formatter state, DME dynamic metadata, and VPG packet RAM.
- Repeated instance prefixes (`AFMT0`-`AFMT4`, `DME0`-`DME4`, `VPG0`-`VPG3`, `DIG4`, `DP4`) must line up with the corresponding instance offsets and register tables elsewhere. The numeric masks are not self-describing without those offsets.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any changed shift or mask can silently corrupt MMIO field encoding while still compiling.
- Names are part of the API. Token-pasting register macros require exact prefix, register, field, and suffix spelling, including instance numbers and the double-underscore `__SHIFT` convention.
- Shift/mask pairs must remain consistent. For example, fields at shift `0x10` with mask `0xFFFF0000L` encode 16-bit line numbers, while single-bit pending/status fields use one-hot masks at the matching bit position.
- The chunk contains many repeated per-instance blocks. Copy/paste or generator errors that mix `AFMTn`, `DMEn`, or `VPGn` prefixes would compile but drive the wrong hardware instance.
- Several registers expose command/status handshakes. Treating status bits such as `*_PENDING`, `*_ACTIVE`, `*_TAKEN`, `*_ERROR`, or `*_MISSED` as ordinary writable configuration fields can cause missed updates or uncleared hardware conditions.
- Wide masks such as generic packet control fields using high bits through bit 31 must remain unsigned-safe in consumers. The header uses `L` constants, including masks such as `0x80000000L`; downstream code should avoid sign-sensitive assumptions.
- This requested range is not a standalone header. It starts after earlier `DP4_DP_ALPM_CNTL` shifts and masks and ends before the rest of `DME4_DME_CONTROL`, so chunk-local completeness checks will see intentional boundary splits.

## Unresolved Cross-Chunk References

- Lines before 37442 contain the beginning of `DP4_DP_ALPM_CNTL`, including the shifts and earlier masks for the fields whose final masks appear at the start of this chunk.
- Lines after 39849 contain the remainder of `DME4_DME_CONTROL`, its masks, likely `DME4_DME_MEMORY_CONTROL`, and later VPG/DME or other generated register blocks.
- The corresponding `dcn_3_1_5_offset.h` register offsets and base-index data are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The consuming C code that sequences DP GSP sends, HDMI generic packet updates, AFMT audio setup, DME metadata transmission, and VPG packet writes is outside this header. This chunk reveals the field names and handshakes but not the policy for when they are programmed.
- The hardware register generator or ASIC source database is not visible, so reserved bits, reset values, access permissions, and protocol-specific value enumerations cannot be verified from this chunk alone.


### chunk_061effee553b_0017 lines 39850-42196

# Chunk Research: chunk_061effee553b_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 39850-42196

## Scope

This chunk is a late-middle slice of the generated DCN 3.1.5 register shift/mask header. It starts inside the `DME4_DME_CONTROL` field list, then covers all visible field definitions for `DME4_DME_MEMORY_CONTROL`, VPG4 generic-packet registers, DP AUX instances 0 through 4, DC I2C/DDC registers, and the beginning of DIO miscellaneous scratch and memory-power status registers.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, or executable statements. The visible API is 2,183 `#define` constants: 1,090 `__SHIFT` macros and 1,093 `_MASK` macros. The mask count is higher because the range begins after several `DME4_DME_CONTROL` shift definitions that are in the previous chunk but includes their corresponding masks at lines 39856-39864.

## APIs And Data Defined

- The public surface is a set of bitfield constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the starting bit position for a hardware field. Each `_MASK` macro gives the field mask in a 32-bit register value, using hexadecimal constants with the `L` suffix.
- This header is paired with `dcn_3_1_5_offset.h`; the offset header identifies register addresses, while this chunk identifies the bit positions used to pack and unpack values in those registers.

Major visible register groups:

- `DME4_DME_CONTROL` continuation and `DME4_DME_MEMORY_CONTROL`: metadata requestor/enable/status/clear fields and DME memory power force, disable, current state, and default low-power state fields.
- `VPG4_*`: generic packet access/data bytes, generic-stream-packet frame-update and immediate-update bits for packet slots 0-14, conflict/lock status, memory power controls, ISRC 1/2 packet access/data bytes, and MPEG info word bytes.
- `DP_AUX0_*` through `DP_AUX4_*`: five repeated AUX channel blocks. Each block defines AUX enable/reset/control fields, software transfer controls, register arbitration fields, software and link-service interrupt controls, software and link-service transfer status/error bits, indexed data windows, DPHY TX/RX timing controls and status, GTC sync controls/status/errors, and AUX PHY wake request fields.
- `DC_I2C_*`: global I2C control, arbitration, software status, DDC1-DDC5 hardware status, per-DDC speed and setup fields, transaction descriptors 0-3, indexed data access, EDID-detect control, and read-request interrupt status/ack/mask fields for DDC1-DDC6 and DDCVGA.
- `DIO_*`: scratch register masks for `DIO_SCRATCH0` through `DIO_SCRATCH7` and `DIO_MEM_PWR_STATUS` bits for I2C memory and DP[A-G] memory power states.

The DP AUX instance blocks are intentionally regular. For each visible instance 0-4, the chunk repeats the same field layout with only the `DP_AUX<n>` prefix changed. Consumers can therefore build per-instance register tables with token-pasted names, but the generated macro spelling remains the contract.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior is affected indirectly when DCN 3.1.5 display code uses these macros through register update helpers.

The typical consuming flow is:

1. A DCN 3.1.5 implementation file includes `dcn_3_1_5_offset.h` and `dcn_3_1_5_sh_mask.h`.
2. Register-table macros bind a symbolic register name to its offset and bind each field to the corresponding `__SHIFT` and `_MASK` macros.
3. MMIO helpers read, write, or update register fields by clearing the mask and shifting the new value into place.
4. Hardware blocks react to the programmed fields: VPG packet programming affects infoframe/generic packet transmission, DP AUX fields affect AUX transactions and PHY timing, DC I2C fields affect DDC/EDID transactions, and DIO status bits report power state.

The visible status and interrupt fields also feed polling and interrupt-handling control flow in consumers. Examples include AUX software/link-service done bits, RX timeout/error bits, GTC sync lock/error status, I2C done/nack/timeout/arbitration-lost status, and DDC read-request interrupt acknowledge/mask bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants are compile-time data used to construct hardware register values and to decode values read from MMIO registers.
- Consumer writes can change hardware state in several domains: metadata/DME enable and memory power state, VPG packet update timing, DP AUX channel reset/enable/arbitration/interrupt/PHY/GTC-sync behavior, DC I2C transfer sequencing and DDC line setup, EDID detection, and DIO scratch registers.
- Consumer reads use masks in this chunk to observe hardware state: pending/taken/missed metadata flags, VPG lock/conflict status, AUX request completion and detailed receive errors, GTC sync lock/critical-error conditions, I2C transaction status, DDC hardware-line status, read-request interrupts, and memory power state.
- Several fields are write-one-to-clear or acknowledge style by naming convention, such as `*_CLR`, `*_ACK`, and `*_DONE_USING_*`. Incorrect use of those masks can clear latched hardware state rather than merely inspect it.

## Dependencies

- Direct consumers of `dcn_3_1_5_sh_mask.h` visible in the tree include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn315/irq_service_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`.
- The constants depend on AMD display register helper conventions that paste register and field names into `*_MASK` and `*__SHIFT` identifiers.
- Closely related ASIC headers such as `dcn_3_1_4_sh_mask.h`, `dcn_3_1_6_sh_mask.h`, `dcn_3_2_0_sh_mask.h`, and `dcn_3_5_0_sh_mask.h` carry similar field layouts, but this file remains the DCN 3.1.5-specific contract.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A single bad shift or mask can silently program the wrong bit field while still compiling.
- Macro spelling is part of the API. Token-pasting consumers require the register prefix, double-underscore field separator, `__SHIFT` suffix, and `_MASK` suffix to remain exact.
- The chunk starts mid-register. `DME4_DME_CONTROL` masks are visible here, but several corresponding shift macros are in the previous chunk. A local pair-count check will report a mismatch unless it accounts for the boundary.
- Repeated DP AUX instance blocks must stay instance-consistent. Copying a `DP_AUX3` field into the `DP_AUX4` block or changing only one instance would compile in many contexts but misconfigure one physical AUX channel.
- Some fields intentionally alias the same bit position and mask under different names. For example, `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share bit 16, while DMCU request/pending fields share bit 24. Duplicate masks are not automatically errors.
- Status, interrupt, clear, and acknowledge fields are side-effect sensitive. Consumers must distinguish read-only status bits from write-one-to-clear and acknowledge bits by hardware contract; this header only exposes bit positions.
- The I2C/DDC read-request interrupt register packs many per-DDC occurred/int/ack/mask fields into one 32-bit register. Off-by-four field grouping errors would affect the wrong DDC line.
- The DDC setup and speed fields contain timing and delay masks. Incorrect values can cause EDID/DDC transaction failures that are hard to diagnose from software alone.

## Unresolved Cross-Chunk References

- The beginning of `DME4_DME_CONTROL` is before line 39850, including shift definitions for fields whose masks are visible in this chunk.
- The file continues after line 42196 with the rest of the DIO miscellaneous block and the eventual header terminator.
- Field semantics beyond names, such as legal values, reset defaults, and read/write/clear behavior, are not defined in this chunk and must come from hardware documentation or consuming driver code.
- Absolute register addresses are outside this chunk and must be resolved through `dcn_3_1_5_offset.h` and the base-address machinery used by DCN 3.1.5 display code.
- The generated source database for these masks is not visible, so this chunk cannot independently prove that DCN 3.1.5 values match the ASIC register specification.


### chunk_99ade8eed716_0018 lines 42197-44716

# Chunk Research: chunk_99ade8eed716_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 42197-44716

## Scope

This chunk is a generated AMD DCN 3.1.5 register field header slice. It contains C preprocessor `#define` constants for bit shifts and bit masks, grouped by register comments and address-block comments. It does not define executable functions, structs, enums, or storage. Its API surface is the macro namespace consumed by AMDGPU display code to compose, mask, test, and extract MMIO register fields.

The chunk contains 2086 `#define` entries in the requested range. Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

## Public Macro Surface

The first section continues DIO and DIG control fields:

- `DIO_MEM_PWR_CTRL` and `DIO_MEM_PWR_CTRL2` expose light-sleep disable/force bits for I2C and DP links A-G.
- `DIO_CLK_CNTL`, `DIO_CLK_CNTL2`, and `DIO_CLK_CNTL3` expose display, reference, SOCCLK, AFMT, TMDS, and SYMCLK gate-disable fields.
- `DIO_POWER_MANAGEMENT_CNTL` and `DIG_SOFT_RESET` expose DIO power-management reset/busy bits and FE/BE soft reset bits for DIGA-DIGG.
- `DIO_HDMI_RXSTATUS_TIMER_CONTROL`, `DIO_PSP_INTERRUPT_CLEAR`, `DIO_GENERIC_INTERRUPT_MESSAGE`, `DIO_GENERIC_INTERRUPT_CLEAR`, and `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL` expose HDMI status timer, interrupt, and link enable/data-toggle fields.

The `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` address block defines `DC_PERFMON18_*` masks:

- `DC_PERFMON18_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE` define eight performance-counter compare/offset/enable/state fields.
- `DC_PERFMON18_PERFMON_CNTL` and `CNTL2` define perfmon state, report count, counter-off interrupt control, clock enable, and run start/stop selectors.
- `DC_PERFMON18_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW` define interrupt status/ack fields and readback value fields.

The `dce_dc_dcio_dcio_dispdec` address block defines DCIO, generic clock, UNIPHY, GSL, strap, intercept, and soft-reset masks:

- `DC_GENERICA` and `DC_GENERICB` configure generic output enables and UNIPHY clock selector fields.
- `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, and `DCIO_WRCMD_DELAY` expose DCIO test/gate fields, reference output selectors, and UNIPHY write-command delay.
- `UNIPHYA` through `UNIPHYE` link and channel-xbar registers expose per-channel inversion, link power-sequencer selection, and channel source fields.
- `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, and `DCIO_SOFT_RESET` expose strap, intercept, frame-start selection, genlock/swaplock GSL, and UNIPHY/DSYNC/PWRSEQ reset bits.

The `dce_dc_dcio_dcio_chip_dispdec` address block defines GPIO, DDC/AUX, HPD, panel power sequencing glue, and pad-strength masks:

- `DC_GPIO_GENERIC_MASK`, `A`, `EN`, and `Y` cover generic GPIO A-G mask, pull-down-disable, receive, output, enable, and sampled-value fields.
- `DC_GPIO_DDC1` through `DC_GPIO_DDC5`, plus `DC_GPIO_DDCVGA`, expose DDC clock/data mask, receive, pull-down, AUX pad mode/polarity, hardware pull-down allowance, drive strength, output, enable, and sampled-value fields.
- `DC_GPIO_GENLK_*` exposes genlock clock/vsync and swaplock A/B mask, pull, receive, output, enable, and sampled-value fields.
- `DC_GPIO_HPD_*` exposes HPD1-HPD6 mask, pull-down disable, receive, output, enable, pad spare/schmitt/slew controls, and sampled-value fields.
- `DC_GPIO_PWRSEQ0_EN`, `DC_GPIO_PWRSEQ1_EN`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN` expose GPIO routing controls for backlight/panel sequencing, TX12, RX enable, and pull-up enable.
- `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, and `DC_GPIO_AUX_CTRL_0` through `DC_GPIO_AUX_CTRL_5` expose pad drive strength, AUX wake/RX selection, AUX termination, swap, hysteresis, control, voltage/output tuning, and DDC I2C mode/control bits.
- `AUXI2C_PAD_ALL_PWR_OK` exposes all-power-good status bits for AUX/I2C PHY1-PHY6.

The `dce_dc_dcio_dcio_uniphy0_dispdec` through `dce_dc_dcio_dcio_uniphy4_dispdec` address blocks define reserved full-width macro-control windows:

- For each of UNIPHY0, UNIPHY1, UNIPHY2, UNIPHY3, and UNIPHY4, registers `DCIO_UNIPHY<N>_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` are present.
- Each reserved register has a single field `UNIPHY_MACRO_CNTL_RESERVED` with shift `0x0` and mask `0xFFFFFFFFL`.

The `dce_dc_pwrseq0_dispdec_pwrseq_dispdec` address block defines PWRSEQ0 panel and backlight fields:

- `PWRSEQ0_DC_GPIO_PWRSEQ_EN`, `CTRL`, `MASK`, and `A_Y` expose VARY_BL, DIGON, and BLON GPIO enable, TX12/RX/pull-up, drive strength, mask, pull-down, receive, output, and sampled-value fields.
- `PWRSEQ0_PANEL_PWRSEQ_CNTL` and `STATE` expose panel power-sequencer enable, target state, sync/digon/blon controls and overrides, polarity, current state, done, and state code fields.
- `PWRSEQ0_PANEL_PWRSEQ_DELAY1`, `DELAY2`, `REF_DIV1`, `REF_DIV2`, `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`, and `PWRSEQ_SPARE` expose delay timers, reference dividers, PWM active count/period/update/override/lock fields, and a full-width spare field.

The final lines begin the `dce_dc_pwrseq1_dispdec_pwrseq_dispdec` address block with `PWRSEQ1_DC_GPIO_PWRSEQ_EN`. The line range ends before that register group's masks are complete.

## Control Flow

There is no runtime control flow in this chunk. The relevant compile-time flow is header inclusion and macro substitution:

1. A consumer includes this ASIC register mask header, typically together with corresponding register-address headers and AMD display register helper macros.
2. Consumer code references a `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` pair.
3. Register helper macros or inline code use the shift/mask constants to prepare field values, clear field bits, extract field values, or acknowledge/status-test bits.

Because the header is declarative, ordering is mostly organizational. Address-block comments create human-readable group boundaries but have no preprocessor effect.

## State Model

This chunk defines no C objects and stores no state. It describes hardware-visible state by naming MMIO register fields. State represented by these macros includes:

- Clock and memory power gating state for DIO, DIG, AFMT, TMDS, SYMCLK, and DCIO domains.
- Soft-reset state for DIG FE/BE blocks, UNIPHY/DSYNC blocks, and power sequencers.
- Interrupt status/ack/mask state for DIO and DC_PERFMON18.
- Performance-monitor counter configuration and readback state.
- GPIO pad state for generic pins, DDC/AUX pads, HPD pins, genlock/swaplock pins, and panel power-sequence pins.
- UNIPHY reserved macro-control state represented as opaque 32-bit fields.
- Panel power-sequencer, backlight PWM, delay, and register-lock state for PWRSEQ0.

Most masks are single-bit or compact bitfields. Some fields are full-width masks such as `0xFFFFFFFFL`, and some use high bits such as `0x80000000L`; consumers must use unsigned or sufficiently wide arithmetic when combining them.

## Dependencies

This chunk depends on consumers following the naming convention generated for AMD ASIC register headers. It does not include other headers or reference C symbols directly, but it is coupled to:

- Matching register address definitions for the same DCN 3.1.5 blocks, likely in adjacent `*_offset.h` or register header files.
- AMDGPU display register access helpers that expect `__SHIFT` and `_MASK` suffixes.
- Hardware documentation or generated register database that defines the actual field positions and reset semantics.
- Neighboring chunks in this same oversized file for include guards, earlier/later register groups, and completion of the PWRSEQ1 block started at the end of this range.

## Risks And Edge Cases

- The line range starts at a register group boundary but not at the whole file boundary, so include guards, file-level generation provenance, and preceding address blocks are outside this chunk.
- The range ends inside `PWRSEQ1_DC_GPIO_PWRSEQ_EN`; only the beginning of that register group is visible. Any merged report must use following chunks to complete PWRSEQ1.
- Macro names are globally visible after inclusion. Any manual additions with the same generated names would collide at preprocess time.
- High-bit masks such as `0x80000000L` can be signed on ABIs where `long` is 32-bit; Linux code usually handles these constants in unsigned register-sized contexts, but careless signed comparisons or shifts could be brittle.
- Reserved UNIPHY macro-control registers expose full-width writable-looking masks, but the semantic safety of writes is not represented here. Consumers need hardware-specific constraints before using reserved fields.
- The header does not encode access type, reset value, side effects, write-one-to-clear behavior, or required programming sequences. Those semantics must come from register documentation and driver code.
- Repeated structures across DDC1-DDC5, HPD1-HPD6, UNIPHY0-4, and PWRSEQ instances make generator drift or copy/paste mismatch plausible; validation should compare generated masks against the authoritative register database rather than infer correctness from repetition.

## Unresolved Cross-Chunk References

- File-level include guard, license, generation metadata, and earlier address blocks are outside this chunk.
- Consumers of these macros are not visible in this header slice; cross-references to register-access helper usage must be researched in AMDGPU display source files.
- Matching register offsets for all named registers are outside this chunk and must be paired from companion offset/register headers.
- `PWRSEQ1_DC_GPIO_PWRSEQ_EN` begins at line 44714 and continues after line 44716, so PWRSEQ1 analysis is incomplete in this chunk.
- The preceding chunk likely defines earlier DIO/DCIO/DC_PERFMON blocks and may establish whether this chunk is part of a repeated generated sequence.


### chunk_a96252ea8b93_0019 lines 44717-47169

# Chunk Research: chunk_a96252ea8b93_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 44717-47169

## Scope

This chunk is part of a generated AMD DCN 3.1.5 ASIC register shift/mask header. It contains preprocessor constants for register bitfield positions and masks, not executable C logic. The chunk defines 2,143 macros in the requested range: 1,071 `__SHIFT` constants and 1,072 `_MASK` constants. Consumers use these symbols with register access helpers elsewhere in the DRM AMD display driver to encode, decode, and update hardware register fields.

The chunk starts in the middle of the `PWRSEQ1_DC_GPIO_PWRSEQ_EN` register field list and ends in the middle of the `APG0_APG_SPARE` field list.

## APIs And Exposed Constants

The API surface is the macro namespace exposed by the header. Each register field is represented as a pair:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in the 32-bit register.

The main register blocks covered are:

- `PWRSEQ1_*`: panel power sequencing, GPIO power sequence control, panel timing delays, backlight PWM control, PWM grouped register lock/update behavior, reference dividers, and spare bits.
- `DSCC0_*`, `DSCC1_*`, `DSCC2_*`: Display Stream Compression controller fields for DSC slice configuration, PPS payload registers, rate-control thresholds, quantization ranges, memory power control, error counters, fullness counters, and debug bus rotation.
- `DSCCIF0_*`, `DSCCIF1_*`, `DSCCIF2_*`: DSC input interface configuration, underflow recovery/status/interrupt fields, pixel format, bits per component, and picture dimensions.
- `DSC_TOP0_*`, `DSC_TOP1_*`, `DSC_TOP2_*`: DSC top-level clock gating and debug mux controls.
- `DC_PERFMON19_*` through `DC_PERFMON22_*`: performance monitor counter control, stop/count-off selection, counter state, monitor state, report count, interrupts, current value, high/low result registers, and read selectors.
- `HPO_TOP_*`: high-performance output top-level clock gating and IO enable control.
- `DP_STREAM_MAPPER_CONTROL0` through `DP_STREAM_MAPPER_CONTROL3`: stream-to-link target selection.
- `AFMT5_*`: HDMI audio formatter packet control, audio infoframes, IEC 60958 channel status, CRC controls/results, ramp generator controls, status, source control, and memory power control.
- `DME5_*`: HDMI DME metadata packet enable/update, generic data/control, and memory control fields.
- `VPG5_*`: video packet generator generic packet access/data, frame update and immediate update controls for generic packets 0-14, status/conflict reporting, memory power, ISRC data access, and MPEG infoframe fields.
- `DP_STREAM_ENC0_*`: DP stream encoder clock control, pixel/audio input muxes, clock-ramp FIFO status/control, and spare bits.
- `APG0_*`: DP audio packet generator reset/enable, debug generator, packet source selection, audio CRC, status, memory power, and the start of the spare register.

## Control Flow

There is no runtime control flow in this chunk. The only structure is declarative grouping:

1. Comment markers identify hardware address blocks, such as `dce_dc_dsc0_dispdec_dscc_dispdec`.
2. Per-register comments introduce a register symbol group, such as `DSCC0_DSCC_PPS_CONFIG10`.
3. `#define` lines enumerate field shifts first and matching masks second.

Runtime behavior is created by external driver code that includes this header and passes these constants to register read-modify-write helpers. This chunk itself performs no branching, no function calls, and no state mutation.

## State Model

The represented state is hardware register state. Important state categories visible in the chunk include:

- Panel and backlight sequencing: `PWRSEQ1_PANEL_PWRSEQ_*`, `PWRSEQ1_BL_PWM_*`, and GPIO power sequencing fields describe enable bits, override bits, polarity bits, timing delays, divider values, PWM period/duty behavior, and update locks.
- DSC compressor configuration: `DSCC[0-2]_DSCC_CONFIG*` and `DSCC[0-2]_DSCC_PPS_CONFIG*` encode DSC PPS fields including DSC version, bits per component, bits per pixel, chunk size, picture/slice geometry, initial delays, scale intervals, BPG offsets, rate-control model size, buffer thresholds, and QP range tables.
- DSC status and diagnostics: `DSCC[0-2]_DSCC_STATUS`, interrupt status/enables, squared-error accumulators, max absolute error, buffer fullness, and debug bus rotation expose hardware state and test/debug data.
- Clock and power state: DSC top clock controls, HPO clock gates, AFMT/DME/VPG/APG memory power controls, and APG/DP stream encoder clock controls expose low-power and clock-gating state.
- Performance monitoring: `DC_PERFMON19` through `DC_PERFMON22` define counter selection, run conditions, interrupt state/acknowledge fields, current counter values, and read selection.
- Audio/video packet state: `AFMT5`, `VPG5`, and `APG0` fields encode packet scheduling, immediate/frame-synchronous update pending bits, audio channel metadata, CRC state, infoframe contents, and stream IDs.

## Dependencies

This chunk depends on the broader generated register header contract:

- Register address macros are expected elsewhere, likely in the matching `dcn_3_1_5_offset.h` or adjacent generated headers. This file only provides field shifts and masks.
- Driver helper macros/functions elsewhere must know the naming convention and use these constants for bitfield packing/unpacking.
- The duplicated DSC and PERFMON patterns depend on consistent instance numbering: `DSCC0`/`PERFMON19`, `DSCC1`/`PERFMON20`, `DSCC2`/`PERFMON21`, and HPO `PERFMON22`.
- Hardware documentation or generator input is the source of truth for field widths and bit positions; this chunk does not validate semantic ranges beyond the masks.

No local C types, functions, structs, enums, or include dependencies are introduced in this range.

## Risks

- Because this is generated hardware interface data, a single incorrect mask or shift can silently corrupt register programming. The risk is highest for fields that control clocks, power, resets, interrupt acknowledgements, or hardware update timing.
- The repeated DSC instance blocks are mostly parallel but not perfectly identical. For example, `DSCC0_DSCC_CONFIG0` includes `ICH_RESET_AT_END_OF_LINE`, while the visible `DSCC1` and `DSCC2` config blocks in this chunk do not. Consumers must not assume every instance has the same fields.
- Several fields are status/acknowledge style bits, such as performance monitor interrupt acknowledge, VPG conflict clear, APG CRC done clear, and FIFO/reset status fields. Incorrect write semantics in consumers could clear or miss hardware events.
- Grouped update controls in `PWRSEQ1_BL_PWM_GRP1_REG_LOCK`, `VPG5_VPG_GSP_FRAME_UPDATE_CTRL`, and `VPG5_VPG_GSP_IMMEDIATE_UPDATE_CTRL` imply synchronization requirements. Consumers need to respect pending/update bits rather than writing data and control registers in arbitrary order.
- Full-width masks such as `0xFFFFFFFFL` appear for spare or data registers. These are expected for raw 32-bit data fields but can hide accidental writes if used without field-specific validation.

## Unresolved Cross-Chunk References

- The range begins after the start of `PWRSEQ1_DC_GPIO_PWRSEQ_EN`. The visible lines include `PWRSEQ1_DC_GPIO_PWRSEQ_EN__DC_GPIO_BLON_EN__SHIFT` and masks for `DC_GPIO_VARY_BL_EN`, `DC_GPIO_DIGON_EN`, and `DC_GPIO_BLON_EN`, but earlier shift definitions for the first two fields are outside this chunk.
- The range ends at `APG0_APG_SPARE__APG_SPARE__SHIFT`. The matching `APG0_APG_SPARE__APG_SPARE_MASK` is not visible in this chunk and is expected to be in the following chunk if the generated pair pattern continues.
- Register address definitions, inclusion sites, and the actual read/write helpers are outside this chunk. This report can identify field groups and likely hardware semantics, but not every consumer path.


### chunk_f79bf09cf3c5_0020 lines 47170-49549

# Chunk Research: chunk_f79bf09cf3c5_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 47170-49549

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 3.1.5 register header. It contains `#define` constants for field positions (`__SHIFT`) and masks (`_MASK`) used by AMD display code to update DCN HPO DisplayPort stream/audio/metadata registers.

The range is preprocessor data only. It contains no functions, structs, enums, executable statements, or local control flow. It starts with the trailing `APG0_APG_SPARE__APG_SPARE_MASK` from the previous address block, then covers DME6/VPG6 and `DP_SYM32_ENC0` tail blocks, complete repeated blocks for stream encoder/APG/DME/VPG/DP SYM32 instances 1 and 2, and ends inside the `DP_SYM32_ENC2` address block after `DP_SYM32_ENC2_DP_SYM32_ENC_VID_VBID_CONTROL`.

Visible address blocks:

- `dce_dc_hpo_dp_stream_enc0_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc0_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc0_dispdec`
- `dce_dc_hpo_dp_stream_enc1_dispdec`
- `dce_dc_hpo_dp_stream_enc1_apg_apg_dispdec`
- `dce_dc_hpo_dp_stream_enc1_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc1_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc1_dispdec`
- `dce_dc_hpo_dp_stream_enc2_dispdec`
- `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`
- `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`
- `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`
- `dce_dc_hpo_dp_sym32_enc2_dispdec`

## APIs And Data Defined

- Public API surface is generated C macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,147 visible `#define` lines: 1,073 shift macros and 1,074 mask macros. The extra mask is the chunk-opening `APG0_APG_SPARE__APG_SPARE_MASK`, whose matching shift macro is in the previous chunk.
- `DME6`, `DME7`, and `DME8` define metadata engine controls: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission status/clear, and DME memory power force/disable/state/default low-power fields.
- `VPG6`, `VPG7`, and `VPG8` define generic secondary data packet access/data, generic packet frame-update and immediate-update control for packet slots 0-14, generic status/clear fields, memory power state, ISRC access/data bytes, and MPEG info fields.
- `DP_STREAM_ENC1` and `DP_STREAM_ENC2` define stream encoder clock enables/status sources, pixel/audio input mux selection, clock-ramp FIFO controls, FIFO counters/status, and spare register masks.
- `APG1` and `APG2` define audio packet generator control, sample layout/channel controls, debug generation controls, packet controls, audio CRC controls/results/status, memory power controls, and spare masks.
- `DP_SYM32_ENC0`, `DP_SYM32_ENC1`, and `DP_SYM32_ENC2` define 32-bit-symbol DP encoder field masks for encoder enable/status, FIFO control, MSA double-buffering, pixel format programming, MSA payload words, HBLANK, SDP/GSP packet control slots 0-14, SDP stream/audio/metadata controls, MSA/VBID controls, video stream enable/status, panel replay tunneling optimization, CRC controls/results/status, memory power controls, and spare registers. In this requested range, instance 2 is only visible through `VID_VBID_CONTROL`; its subsequent video stream/CRC/memory-power/spare fields continue after the chunk.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by register access helpers and register-table initializers elsewhere in the AMD display driver.

The implied consuming flow is:

1. A DCN 3.1.5 display source includes this `*_sh_mask.h` header together with the matching offset header.
2. Register programming macros token-paste a register and field name to retrieve the shift and mask constants.
3. Read/modify/write helpers clear the field with the mask, shift the new value by `__SHIFT`, and write the resulting register value through MMIO.
4. Hardware state changes in HPO DP stream encoders, audio packet generators, metadata engines, video packet generators, or SYM32 encoders.

The repeated instance layout is important to consumers: stream/APG/DME/VPG/SYM32 instance numbers must remain aligned, for example `DP_STREAM_ENC2`, `APG2`, `DME8`, `VPG8`, and `DP_SYM32_ENC2` all describe parts of the same visible HPO DP stream encoder generation pattern.

## State And Data Effects

- The chunk itself has no mutable state and performs no direct reads or writes.
- Consumers use these constants to program hardware state in DP stream clocks, muxes, FIFOs, audio packet generation, metadata packet transfer, generic SDP packet scheduling, video stream enablement, panel replay tunneling optimization, CRC collection, and SRAM/memory low-power controls.
- Several fields expose status or pending bits, such as metadata double-buffer pending/taken, generic packet update pending, stream/FIFO status, CRC valid, audio mute status, and memory power state. These are read by consumers but not mutated by this header.
- Several fields are clear-on-write style controls by naming convention, including `METADATA_DB_TAKEN_CLR`, `METADATA_TRANSMISSION_MISSED_CLR`, `VPG_GENERIC_CONFLICT_CLR`, and APG CRC clear controls. A wrong mask or shift can clear the wrong status bit.
- Many packet-control fields are repeated over generic slots 0-14. The same bit layout is copied across all slots: continuous video/idle transmission enables, one-shot trigger and position, double-buffer enable/pending, payload size, SOF reference, missed-deadline/pending status, and transmission line number.
- Full-width spare/data masks such as `0xFFFFFFFFL` intentionally expose the whole 32-bit register payload.

## Dependencies

- The matching offset header for register addresses is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this chunk only provides field layout, not register offsets.
- Consumers depend on AMD display register helper macros that combine offsets with masks/shifts, commonly through `REG_GET`, `REG_SET`, `REG_UPDATE`, `REG_UPDATE_2`, field-list macros, and generated register tables.
- HPO DP encoder implementation files under AMD display code are the likely primary consumers for `DP_STREAM_ENC*`, `APG*`, `DME*`, `VPG*`, and `DP_SYM32_ENC*` fields.
- The surrounding generated header provides the include guard, earlier instance-0 fields, later instance-2 tail fields, later HPO DP stream instances, and the closing `#endif`.
- Correct semantics ultimately depend on the ASIC register database used to generate this header; this chunk does not document reset values, access type, or side effects beyond field names and bit positions.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a shift or mask can silently make a register update touch the wrong bits while still compiling cleanly.
- Shift/mask pairs must remain synchronized. The field named before `__SHIFT` must have the same base register and field name as the corresponding `_MASK` macro.
- The chunk starts with a boundary artifact: `APG0_APG_SPARE__APG_SPARE_MASK` appears without the matching `APG0_APG_SPARE__APG_SPARE__SHIFT` in this range.
- The chunk ends before the remainder of the `DP_SYM32_ENC2` register set, so instance-2 completeness cannot be judged from this chunk alone.
- Repeated instance blocks invite copy/paste or generator drift. Fields for `VPG6/7/8`, `DME6/7/8`, `APG1/2`, and `DP_SYM32_ENC0/1/2` should preserve identical layouts where the hardware blocks are repeated.
- Many fields are status, pending, or clear bits. Treating those as normal configuration bits in consuming code can cause missed packet updates, stale metadata state, or unintended status clearing.
- GSP generic packet slots 0-14 have dense one-bit masks and pending masks. Off-by-one slot numbering would schedule or inspect the wrong SDP packet.
- Line-number fields use upper-half masks such as `0xFFFF0000L`; consumers must preserve the lower control bits when updating line numbers.
- Memory power fields expose force/disable/state/default-low-power controls. Incorrect masks here can affect power gating and block availability.

## Unresolved Cross-Chunk References

- The matching shift for the opening `APG0_APG_SPARE__APG_SPARE_MASK` is in the previous chunk.
- The earlier portions of stream encoder 0 and APG0 are outside this range, so instance-0 stream/APG coverage is only partial here.
- The `DP_SYM32_ENC2` block continues after line 49549 with `VID_STREAM_CONTROL`, panel replay, CRC, memory power, and spare registers.
- Later stream encoder instances, beginning with `dce_dc_hpo_dp_stream_enc3_dispdec`, start immediately after this chunk and are needed to verify the full repeated HPO DP pattern.
- Actual register offsets, base indices, register access wrappers, and call sites that program these fields are outside this chunk.


### chunk_348c5045c75a_0021 lines 49550-52174

# Chunk Research: chunk_348c5045c75a_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 49550-52174

## Scope

This chunk is a generated AMD DCN 3.1.5 ASIC register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, storage definitions, include directives, conditionals, or executable statements in the requested range.

The slice starts inside the `dce_dc_hpo_dp_sym32_enc2_dispdec` register family at the `DP_SYM32_ENC2_DP_SYM32_ENC_VID_STREAM_CONTROL` field definitions. It then covers HPO DP stream encoder 3, APG3, DME9, VPG9, DP Sym32 encoder 3, HPO link/DPHY encoders 0 and 1, DCHVM, HDA Azalia controller/streams, RSMU stub blocks, DC perfmon debug, VGA legacy indexed blocks, and debug indexed blocks through the first five `FMT1` debug shift macros. The range ends before `FMT1_FMT_DEBUG4`, so the `fmt1_fmtdebugind` block is incomplete here.

## APIs And Data Defined

The exported API is the macro namespace itself. Consumers include this header and combine these names with address/offset macros from companion generated headers and AMD register access helpers. The dominant pattern is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal.

This chunk contains 2,087 `#define` lines. Major macro groups include:

- `DP_SYM32_ENC2_` tail fields for video stream enable/status, panel replay tunneling optimization, video CRC control/results/status, memory power, and spare.
- `DP_STREAM_ENC3_` fields for stream encoder clocks, pixel/audio input muxing, clock ramp FIFO reset/status/error/calibration, and spare.
- `APG3_` fields for the audio packet generator reset/enable, DP audio stream ID, debug audio generator, packet source selection, audio CRC, status/FIFO overflow, output activity, memory power, and spare.
- `DME9_` fields for metadata hubp requestor selection, metadata engine enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission status/clear, and DME memory power.
- `VPG9_` fields for generic packet indexed access/data bytes, generic SDP frame/immediate update and pending bits for packet slots 0-14, generic lock/conflict status, VPG memory power, ISRC indexed data access, and MPEG info bytes.
- `DP_SYM32_ENC3_` fields for the full Sym32 video/SDP/audio/metadata packet path: encoder enable and muxing, video FIFO/MSA/pixel format, MSA payload registers, HBLANK, generic SDP control slots 0-14, audio SDP control, metadata packet control, MSA/VBID controls, video stream enable/status, panel replay, CRC, memory power, and spare.
- `DP_LINK_ENC0_` and `DP_LINK_ENC1_` clock/spare fields.
- `DP_DPHY_SYM320_` and `DP_DPHY_SYM321_` fields for DPHY control/status, SAT update and VC rate/count/status registers, training pattern configuration and seeds/custom symbols, error status, symbol override, and CRC configuration/status/count.
- `DCHVM_` fields for HVM control, clock control, memory control, and RIOMMU control/status.
- HDA/Azalia fields for CORB/RIRB control/status/base pointers, immediate command interfaces, DMA position base, endpoint/root/input-endpoint immediate command/data/index windows, and output stream descriptors 0-7.
- RSMU DMU/DIO/HDA stub block headers with no field defines visible in this range.
- `PERFMON_DEBUG*`, VGA `SEQ*`, `CRT*`, `GRA*`, `ATTR*`, VGA/VGAIF debug, MCIF writeback debug, DPG0-3 debug, and FMT0/FMT1 debug shift macros.

## Control Flow

There is no local control flow. The declaration order is a generated hardware-register ordering:

1. Finish the DP Sym32 encoder 2 register group started in the previous chunk.
2. Define HPO DP stream encoder 3, its audio packet generator, metadata engine, video packet generator, and Sym32 encoder fields.
3. Define HPO DP link encoder and DPHY Sym32 fields for link instances 0 and 1.
4. Define DCHVM and HDA/Azalia controller, endpoint, root, input endpoint, and stream descriptor fields.
5. Define miscellaneous RSMU block markers, perfmon debug shifts, legacy VGA indexed shifts/masks, and display/writeback debug indexed shifts.
6. Enter `fmt1_fmtdebugind` and stop after `FMT1_FMT_DEBUG3`.

The implied runtime flow is outside this header. Driver code selects a register, packs field values with these shifts/masks, performs MMIO or indexed-register reads/writes, and may poll status or clear bits defined here.

## State And Data Effects

The chunk does not allocate or mutate software state. It describes hardware state layouts that other code can mutate or observe.

Important state represented by the macros includes:

- HPO DP video stream state: stream enable, deferred disable, status, MSA/VBID line-number controls, HBLANK start/end, pixel encoding, component depth, dynamic-range, Y-only, pixel encoding type, and CRC validity/results.
- Sideband packet state: VPG generic packet data bytes, frame-update/immediate-update requests and pending flags, generic lock/conflict status, ISRC data bytes, MPEG info, Sym32 generic SDP slots, audio SDP controls, and metadata packet controls.
- Audio packet state: APG enable/reset, DP audio stream ID, debug audio generation, audio CRC count/result/done/clear, FIFO overflow status/clear, HBR/audio enable status, and output activity.
- Metadata engine state: metadata source requestor, engine enable, pending/taken handshake bits, clear bits, DB disable, missed transmission status/clear, and memory power.
- DPHY/link state: link encoder clocks, DPHY enable/status, SAT stream enable/update and VC payload accounting, training-pattern generator configuration, PRBS seeds, custom symbols, lane error counters, symbol override values/force controls, and CRC capture/count controls.
- HDA state: command/response ring pointers and DMA bases, CORB/RIRB control/status/size, immediate command/status fields, output stream descriptor run/reset/interrupt/FIFO/format fields, BDL pointers, stream IDs, and LPIB aliases.
- Legacy/display debug state: VGA sequencer/CRT/graphics/attribute indexed fields, perfmon debug register selectors, MCIF writeback debug registers, DPG debug selectors, and FMT debug selectors.

Several fields have write-one-clear or clear-control semantics implied by their names, such as `*_CLR`, `*_CLEAR`, `*_DONE_CLEAR`, `*_OVERFLOW_STATUS_CLEAR`, and DPHY error clear fields. Correct handling of those side effects is in consumers, not this header.

## Dependencies

This slice depends only on the C preprocessor locally, but it is meaningful only with the surrounding generated AMD ASIC register headers:

- Companion address/offset headers define the actual register addresses or indexed register IDs for names such as `DP_SYM32_ENC3_*`, `DP_DPHY_SYM320_*`, `AZSTREAM*_OUTPUT_STREAM_DESCRIPTOR_*`, `SEQ*`, `CRT*`, and `FMT*`.
- AMDGPU/DC register helper macros elsewhere combine address, mask, and shift constants for read/modify/write and field extraction.
- HPO DP, DPHY, APG, DME, VPG, HDA/Azalia, VGA, and debug driver code supplies the legal field values, sequencing, polling, and clear semantics.
- The hardware register database or generator that emitted `dcn_3_1_5_sh_mask.h` is the real source of truth for bit positions; this chunk does not contain validation logic.

No local types or helper functions are declared in this range.

## Risks And Invariants

- Boundary context is incomplete. The chunk starts after earlier `DP_SYM32_ENC2` MSA/VBID fields and ends before the rest of `FMT1_FMT_DEBUG*`, so per-file synthesis must merge adjacent chunks for full logical blocks.
- These macros are generated hardware contracts. A wrong shift or mask may compile cleanly while programming the wrong register bits, reading incorrect status, clearing the wrong condition, or corrupting reserved bits.
- Many groups are highly repetitive across instances: DP Sym32 encoder 2/3, DPHY Sym320/Sym321, HDA streams 0-7, DPG0-3, and FMT0/FMT1. Endpoint or instance mix-ups can compile because all macros are valid but address the wrong hardware lane, stream, or block.
- Some registers expose high-bit masks such as `0x80000000L`, `0xFF000000L`, `0xF0000000L`, and full-register masks such as `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid sign or width surprises.
- The header gives masks and shifts but not enumerated meanings. Callers must know valid values for pixel formats, metadata stream type, FIFO error encodings, training pattern modes, VC payload fields, HDA stream formats, VGA mode encodings, and debug index meanings.
- Fields named as status, pending, taken, reset-done, overflow, missed, or error may require polling or explicit clear sequencing. This header only identifies bit positions and does not encode those ordering rules.
- RSMU addressBlock markers in lines 51614-51639 have no visible field macros in this chunk, so a naive block parser may need to handle empty generated address blocks.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `dce_dc_hpo_dp_sym32_enc2_dispdec`, including `DP_SYM32_ENC2` control, FIFO, MSA, pixel-format, SDP, audio, metadata, MSA-control, and VBID-control fields that precede line 49550.
- Later lines contain `FMT1_FMT_DEBUG4` through the rest of the `fmt1_fmtdebugind` block and any subsequent debug blocks or file epilogue.
- Address/register offset macros corresponding to this shift/mask file are outside the requested range and likely live in sibling generated DCN 3.1.5 register headers.
- Runtime users of these fields in AMD display, HPO DP, DPHY, HDA/Azalia, VGA, and debug code are outside this chunk.
- The generator inputs or hardware spec needed to independently verify each mask/shift pair are not visible here.


### chunk_4e0bc640b78f_0022 lines 52175-55372

# Chunk Research: chunk_4e0bc640b78f_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 52175-55372

## Scope

This chunk is a generated-style slice of the DCN 3.1.5 shift/mask register header. It exports preprocessor constants that describe bit positions and masks for display debug, DMCU/RBBMIF/IHC, DisplayPort/DIG/AUX debug, HDMI/DP stream encoder debug, and Azalia/HD-audio codec register fields. There are no functions, structs, enums, storage objects, or executable statements in this range.

The visible range contains 1,983 `#define` lines: 1,447 `__SHIFT` constants and 536 `_MASK` constants across 100 visible `addressBlock` markers. The chunk starts mid-block in `fmt1_fmtdebugind`, covers complete FMT2/FMT3, OPP, ODM, DMCU, RBBMIF, DP/DIG/AUX, DIO/HPO/HDMI/DP stream encoder, and Azalia endpoint/controller/root/stream blocks, and ends inside `azf0endpoint0_endpointind`.

## APIs And Data Defined

The API surface is the generated macro convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset inside a register value.
- `<REGISTER>__<FIELD>_MASK` gives the field mask when the field is not represented only by a shift constant.
- Address block comments group macros by indirect debug or register-map region, but they do not create C symbols.

Major macro families in this chunk:

- FMT/OPP/ODM display debug fields: tail of `FMT1_FMT_DEBUG4` through `FMT1_FMT_DEBUG11`, complete `FMT2` and `FMT3` debug IDs/data registers, `OPPBUF0` through `OPPBUF3`, `OPP_PIPE0` through `OPP_PIPE3`, `OPP_TOP` DSCRMIF debug outputs, and `ODM0` through `ODM3` input debug registers. Most of these expose a single field at shift `0x0`.
- DMCU debug fields: `DMCU_DEBUG_00` through `DMCU_DEBUG_3C` and `DMCU_DEBUG_CONSTANT` cover uC reset/interrupt pins, ABM interrupt paths, internal/MBUS/RBBM interfaces, ERAM/IRAM/SFR memory debug, request-state fields, last-address/data snapshots, uC register state, scratch registers, and debug constants.
- RBBMIF/IHC/DMU/DC power-gating debug: `RBBMIF_DEBUG_0` through `RBBMIF_DEBUG_50`, `IHC_CLIENT_DEBUG_A` through `E`, `DMU_MISC_DEBUG_*`, and `DCPG_CONTROL_DEBUG_BUS*`.
- DP/DIG link debug instances: repeated `DP0` through `DP4` main debug registers, `DP0` through `DP4` front-end debug registers, and `DIG0` through `DIG4` AFMT/VPG debug fields.
- DP AUX and DIO debug: `DP_AUX0` through `DP_AUX4` debug buses A-Q plus `I2C_DEBUG_BUS`, DIO RBBMIF debug buses for DIGA-DIGE, DIGA-DIGE DME debug, and HPD pair debug fields.
- HDMI/DP stream encoder debug: HPO top, HDMI link/FRL debug IDs, HDMI stream encoder HDMI-stream-clock and display-clock debug registers, DP stream encoder debug IDs for encoders 0-3 across dispclk, dpstreamclk, and symclk32 domains, DP sym32 encoder debug IDs, DP link encoder debug buses for link encoders 0-1, and DP DPHY sym32 debug buses 0-18 for two PHY instances.
- APG/DCIO/Azalia blocks: APG socclk/encclk debug, a DCIO debug ID placeholder, Azalia F2 output endpoint codec controls, descriptor and sink-info windows, input/output CRC result registers, Azalia F2 input endpoint codec controls, Azalia F2 root/function controls, Azalia stream instances 0-15, and the beginning of Azalia F0 endpoint0 converter-pin fields.

The Azalia fields are the densest non-debug API surface. They define audio format fields such as channel count, sample size/rate/divisor/multiple, stream type, channel and stream IDs, digital-converter status/control bits, stripe/ramp/GTC embedding controls, audio widget capabilities, supported size/rates, stream formats, pin sense and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel IDs, IEC 60958 channel-status override bytes, LPIB snapshots, HBR, keepalive, codec root IDs, power-state fields, codec reset, and per-stream FIFO/latency counters.

## Control Flow

There is no runtime control flow and no preprocessor branching in this chunk. The only flow is the generated declaration order:

1. Finish the already-open FMT1 debug block, then define FMT2 and FMT3 debug fields.
2. Define OPP buffer, OPP pipe, OPP top, and ODM debug field macros.
3. Define a large DMCU debug field map followed by RBBMIF, IHC, DMU, and DCPG debug maps.
4. Repeat DP/DIG debug maps for display instances and DP AUX channels.
5. Define DIO, HPO, HDMI, DP stream/link/PHY, APG, and DCIO debug field macros.
6. Define Azalia F2 output endpoint, descriptor/sink-info, CRC, input endpoint, root/function, and stream field macros.
7. Enter the next Azalia F0 endpoint0 block and stop inside its audio widget capability field list.

Runtime sequencing, polling, lock ordering, and register access decisions live in consumers that combine these field constants with matching register offsets and AMD display register helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or define inline helper logic.

The constants indirectly affect hardware state when included by AMDGPU DCN 3.1.5 code and used to pack or extract register fields. Incorrect shifts or masks in this range could affect debug visibility, DMCU/ABM interrupt diagnosis, DisplayPort/AUX/DIG debug interpretation, HDMI/DP stream encoder diagnosis, Azalia codec programming, audio stream format selection, channel allocation, latency/FIFO accounting, CRC validation, sink descriptor exposure, LPIB snapshots, HBR/keepalive behavior, and codec power/reset fields.

## Dependencies

Visible and inferred dependencies:

- This file is a companion to `dcn_3_1_5_offset.h`; consumers need offset macros from that file plus these shift/mask macros to address and manipulate fields correctly.
- AMD display register helper macros conventionally consume `__SHIFT` and `_MASK` names to generate read/modify/write operations and field extraction. This chunk supplies constants only; helper definitions are elsewhere.
- Hardware block instance naming must match DCN 3.1.5 register tables used by display code. Repeated families such as `DP0`-`DP4`, `DP_AUX0`-`DP_AUX4`, `DIG0`-`DIG4`, and `AZF0STREAM0`-`AZF0STREAM15` depend on external instance-selection code using the same numbering.
- The Azalia macro families depend on HDA/HDMI/DP audio codec semantics. This header does not define legal field values, timing rules, or which fields are read-only, writeable, sticky, or write-one-to-clear.
- The source appears generated from an ASIC register database. Local source inspection can verify naming and values in this chunk but not whether they match silicon documentation.

## Risks And Invariants

- Boundary risk: line 52175 begins inside `fmt1_fmtdebugind`; the `FMT1_FMT_DEBUG_ID` through `FMT1_FMT_DEBUG3` macros and the address-block marker are before this chunk.
- Boundary risk: line 55372 stops inside `AZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; later fields and masks for that register continue after the requested range.
- Macro pairing is not uniform. Debug registers often expose only `__SHIFT` values, while functional Azalia codec registers usually define both shift and mask constants. Tools must not assume every shift has a visible mask in this header slice.
- Many debug fields are full-register or shift-zero pass-through fields; others are packed state bits. Treating every debug register as a single opaque 32-bit value would lose DMCU, DIO, HPD, and HDMI stream debug subfield semantics.
- DMCU debug macros include internal memory, interrupt, request-state, and clock-enable signals. Mislabeling these fields can mislead low-level display debugging, especially around ABM/DMCU interrupt paths.
- Azalia fields include duplicated or alias-like definitions, such as output converter `STREAM_TYPE` and `STREAM_TYPE_R` sharing the same shift and mask. Consumers and generators need to preserve aliases rather than deduplicate them blindly.
- Repeated instance families are prone to generation or copy errors because names differ only by instance number or clock domain. Instance-count mismatches against DCN 3.1.5 hardware tables would cause missing or wrong debug/audio accessors.
- `_MASK` constants use `L`-suffixed 32-bit literals, including high-bit values such as `0x80000000L`. Consumer code should use unsigned-compatible register types to avoid sign-extension or signed-comparison mistakes.
- Header macro namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create redefinition conflicts or silently select the wrong field layout if include ordering is wrong.

## Unresolved Cross-Chunk References

- The earlier part of `fmt1_fmtdebugind` is outside this chunk; this report only sees the tail of FMT1 debug fields.
- The rest of `azf0endpoint0_endpointind` follows this chunk, beginning with additional audio widget capability fields and masks after `CONNECTION_LIST__SHIFT`.
- File-level include guards, license/header metadata, earlier register blocks, later endpoint blocks, and final `#endif` are outside this line range.
- Actual register offsets for every visible field are unresolved here and must come from `dcn_3_1_5_offset.h` or generated register tables.
- Legal values, side effects, reset values, and access classes for these fields are not encoded in this chunk; they require hardware documentation or consumer code.
- Runtime users that map these macros into register lists, debugfs paths, audio programming paths, or DCN resource tables are outside this chunk.


### chunk_1db37fa37188_0023 lines 55373-57744

# Chunk Research: chunk_1db37fa37188_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 55373-57744

## Scope

This chunk is a generated-style AMD DCN 3.1.5 Azalia/HDA audio register field mask header slice. It contains only preprocessor `#define` constants and register-block comments. There are no C functions, types, global variables, local variables, runtime statements, or conditional compilation blocks in this range.

The range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, covers the rest of endpoint 0, complete repeated output endpoint schemas for endpoints 1, 2, and 3, and then covers the beginning of endpoint 4 through `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_PIN_SENSE`.

## APIs And Data Defined

The exposed "API" is a large set of C preprocessor symbols whose names encode endpoint, register, field, and whether the constant is a shift or mask:

- `AZF0ENDPOINT0_*`: the tail of converter audio-widget capability masks, then converter format, channel/stream ID, digital converter, stream format capability, supported size/rate capability, stripe control, ramp rate, GTC embedding/debug/counter deltas, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel controls, lipsync, HBR, sink info, hot-plug, configuration default, IEC 60958 channel-status overrides, association info, digital output status, LPIB snapshot registers, coding type, format-change status, wireless display identification, remote keepalive, audio-enable status, and audio interrupt status fields.
- `AZF0ENDPOINT1_*`, `AZF0ENDPOINT2_*`, and `AZF0ENDPOINT3_*`: complete repeated output endpoint schemas. Each endpoint starts with `CODEC_CONVERTER_PIN_DEBUG`, then defines the same converter, pin, sink, multichannel, IEC 60958 override, LPIB, format, keepalive, audio enable, and interrupt status field constants.
- `AZF0ENDPOINT4_*`: the beginning of the same repeated endpoint schema, from `CODEC_CONVERTER_PIN_DEBUG` through pin audio-widget capabilities, pin capabilities, unsolicited response, and pin sense.

Most register fields are represented as paired constants:

- `...__FIELD__SHIFT` gives the bit position for extracting or placing the field.
- `...__FIELD_MASK` gives the field mask as an `L`-suffixed hexadecimal literal.

Full-register fields use `0xFFFFFFFFL`, single-bit flags use the matching bit mask, and multi-bit fields use masks such as `0x000000F0L`, `0x00FF0000L`, `0x78000000L`, or `0xC0000000L`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: comments introduce register names, followed by the corresponding shift and mask macro definitions.

The implied external flow is in AMD display/audio register access code that includes this header, reads or writes the relevant Azalia endpoint register, and applies the `_SHIFT` and `_MASK` constants to compose, update, or decode field values. This chunk does not show those accessors, address constants, locking, polling, or ordering rules.

## State And Data Effects

The chunk itself has no storage and mutates no software or hardware state. The constants describe hardware state for Azalia output endpoints:

- Converter state: widget capabilities, converter sample format, channel/stream IDs, digital converter control/status bits, supported stream formats, supported audio rates and bit depths, stripe control, ramp rate, and GTC presentation-time embedding/counter delta fields.
- Pin/output state: pin widget capabilities, HDMI/DP output capabilities, unsolicited response tag/enable, impedance sense, output enable, speaker and channel allocation, ACP packet fields, audio descriptor payload bytes, multichannel enable/mute/channel IDs, lipsync values, HBR capability/enable, sink IDs and sink description bytes, hot-plug clock/audio-enable state, default configuration, IEC 60958 channel-status override bytes, association info, digital output active state, LPIB snapshot values, coding type, format-change status, wireless display identification, remote keepalive, and endpoint audio enable/interrupt status.

Any runtime side effects come from consumers using these constants in MMIO or indirect-register operations outside this header slice.

## Dependencies

This header slice depends on generated register naming consistency and companion files outside the range:

- The matching DCN 3.1.5 address/offset header provides register addresses or indirect indices. This `_sh_mask` header only provides field shifts and masks.
- AMD DC/DM register helper macros or inline functions combine address constants with these field constants.
- The address-block comments, such as `azf0endpoint1_endpointind` through `azf0endpoint4_endpointind`, identify indirect endpoint register blocks but do not define the indirect access mechanism.
- The constants encode DCN 3.1.5 Azalia/HDA, HDMI, DP, ACP, IEC 60958, LPIB, and audio interrupt field layouts.

No local includes, declarations, or helper macros are visible in this chunk.

## Risks And Invariants

- The chunk boundaries are partial. Line 55373 begins after the start of endpoint 0 converter audio-widget capability definitions, and line 57744 stops immediately after endpoint 4 pin-sense mask definitions.
- Endpoint schemas are highly repetitive. A wrong endpoint digit in a macro name would compile cleanly but target the wrong logical register field in consumer code.
- Shift and mask pairs must remain aligned. Examples include `AUDIO_ENABLED` at bit `0x1f` with mask `0x80000000L`, channel IDs in 4-bit nibbles, descriptor bytes in byte lanes, and full-register counters/snapshots with `0xFFFFFFFFL`.
- Endpoint 0 is only partially visible at the start, so symmetry with endpoints 1-3 cannot be proven from this chunk alone for the earliest converter audio-widget fields.
- Endpoint 4 is only partially visible at the end, so its later pin-control, sink, multichannel, LPIB, format, keepalive, and interrupt fields must be confirmed in the next chunk.
- `0x80000000L` and `0xFFFFFFFFL` are bit patterns for 32-bit hardware registers. Consumers should avoid signed-arithmetic assumptions when applying them.
- Generated register headers are brittle under manual edits. Renaming, reordering, changing literal suffixes, or modifying values can silently break hardware programming while still compiling.

## Unresolved Cross-Chunk References

- The start of `AZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` is before this range, so its initial shift definitions are not visible here.
- The rest of `AZF0ENDPOINT4_*` continues after this range, starting after `CODEC_PIN_CONTROL_RESPONSE_PIN_SENSE`.
- Earlier chunks are needed to confirm endpoint 0's complete field list and to see any preceding endpoint/address-block context.
- Later chunks are needed to confirm endpoint 4's full schema and any additional endpoint blocks after endpoint 4.
- Actual register addresses, indirect endpoint selection, accessor APIs, locking, sequencing, interrupt handling, and hardware-side effects are all outside this chunk.


### chunk_c88ac1061671_0024 lines 57745-60106

# Chunk Research: chunk_c88ac1061671_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 57745-60106

## Scope And Role

This chunk is a generated AMD DCN 3.1.5 ASIC register shift/mask header slice for Azalia/HDA display-audio endpoint registers. It contains only preprocessor constants and register/address-block comments. There are no functions, structs, executable statements, or local include dependencies in this span.

The range starts in the tail of the `AZF0ENDPOINT4` output endpoint pin-control block, covers complete `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` output endpoint blocks, then covers all visible `AZF0INPUTENDPOINT0` input endpoint definitions and the beginning of `AZF0INPUTENDPOINT1`. The line range ends on the first shift macro for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, so the input endpoint 1 channel/stream ID register is incomplete in this chunk.

The macros define bit offsets and masks with the standard generated naming shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants with register address definitions and AMDGPU/DCN register helpers elsewhere to compose or decode 32-bit hardware register values.

## APIs And Data Defined

This chunk exposes compile-time register-field APIs for several repeated Azalia endpoint namespaces:

- `AZF0ENDPOINT4` tail: output pin-control fields from `WIDGET_CONTROL` through audio enable/disable/format-change interrupt status. It includes channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel controls, lipsync/HBR response, sink info, hot-plug control, unsolicited response forcing, default configuration response, IEC 60958 channel-status overrides, association info, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and endpoint audio interrupt status.
- `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`: complete output endpoint blocks. Each block defines converter-side fields for debug, audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported sample sizes/rates, stripe control, ramp rate, GTC embedding, GTC offset debug, and GTC counter delta/min/max. Each also defines pin-side capabilities and controls mirroring the endpoint 4 tail plus unsolicited response and pin-sense fields.
- `AZF0INPUTENDPOINT0`: complete visible input endpoint block. It defines input converter debug/capability/control fields, input pin capability/control fields, input multichannel enable fields for channels 0-7, HBR response, channel allocation, hot-plug control, unsolicited response force, default configuration response, LPIB snapshot/value/timer fields, input status-control fields, and audio infoframe fields.
- `AZF0INPUTENDPOINT1` beginning: input converter debug, input converter audio widget capabilities, converter format fields, and the first `CHANNEL_ID` shift for channel/stream ID. The matching `STREAM_ID` shift and masks are outside the chunk.

The exposed data is entirely numeric constants: bit positions such as `0x0`, `0x4`, `0x8`, `0x10`, `0x1f`, and masks such as `0x00000001L`, `0x000000F0L`, `0x00FF0000L`, `0x80000000L`, and `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated structural order:

- Comment lines identify the current register or `addressBlock`.
- Each register heading is followed by shift macros for every field, then mask macros for fields that have masks in this generated header.
- Output endpoint blocks repeat in endpoint-number order: endpoint 4 tail, then full endpoint 5, endpoint 6, and endpoint 7.
- Input endpoint blocks follow the output endpoint blocks and switch to the `AZF0INPUTENDPOINT*` namespace and input-specific pin/control fields.

Runtime behavior such as register read-modify-write operations, hot-plug handling, interrupt servicing, HBR enabling, LPIB polling, GTC timing updates, or infoframe parsing is implemented by consumers outside this header range.

## State And Invariants

- This header slice declares no mutable C state. It describes hardware state indirectly through bit-field constants for endpoint MMIO or indirect registers.
- Most registers are modeled as 32-bit values. Full-register payloads use `0xFFFFFFFFL`; packed byte fields use masks like `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`.
- Shift and mask pairs must remain consistent. For example, channel IDs generally occupy 4-bit fields at shifts 0, 4, 8, 12, 16, 20, 24, or 28, and mask constants match those positions.
- Output endpoints 5-7 are expected to be field-compatible. The endpoint number changes in the macro prefix, but register names, field names, shifts, and masks are mechanically repeated.
- Output pin multichannel controls use paired-channel naming in `MULTICHANNEL_ENABLE` (`MULTICHANNEL01`, `23`, `45`, `67`) and odd-channel naming in `MULTICHANNEL_ENABLE2` (`MULTICHANNEL1`, `3`, `5`, `7`). Input pin multichannel controls instead enumerate individual channels 0-3 in `MULTICHANNEL_ENABLE` and channels 4-7 in `MULTICHANNEL_ENABLE2`.
- Endpoint audio interrupt status registers use a consistent pattern: flag at bit 0, mask-enable at bit 4, and type at bit 8 for enabled, disabled, and format-changed events.
- Input status-control exposes input activity, channel layout, and unsolicited-response enable bits; input infoframe packs channel count, channel allocation, byte 5, and validity into one register.

## Dependencies

- Register address macros and base/index definitions are not in this chunk. They are expected in paired generated offset headers for DCN 3.1.5 and in the broader AMD ASIC register header stack.
- Driver code under AMDGPU/DCN must pair these shift/mask constants with the corresponding register offsets and access helpers. This chunk alone cannot perform register access.
- Semantic interpretation depends on Azalia/HDA codec register layout, HDMI/DisplayPort audio, IEC 60958 channel status, ACP packets, HBR audio, lipsync response data, EDID/sink identity data, LPIB buffer position reporting, and AMD DCN endpoint register contracts.
- `addressBlock` comments name generated register blocks such as `azf0endpoint5_endpointind`, `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, `azf0inputendpoint0_inputendpointind`, and `azf0inputendpoint1_inputendpointind`; their address mapping is outside the line range.
- Access semantics such as read-only, write-only, sticky status, write-one-to-clear, reset value, and side effects are not represented by these macros and must come from generated register metadata or hardware documentation.

## Risks And Edge Cases

- The chunk begins after the start of `AZF0ENDPOINT4`; converter fields, pin capability fields, unsolicited response, and pin-sense definitions for endpoint 4 are in an earlier chunk. A per-endpoint summary for endpoint 4 must merge adjacent chunks.
- The chunk ends in the middle of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`. The `STREAM_ID` shift, channel/stream masks, later digital converter fields, input pin fields, status control, and infoframe fields for input endpoint 1 are not visible here.
- The macro names are long and highly repetitive. A copy/paste mistake between endpoint numbers can still compile if the wrong endpoint macro exists, but it would program or decode the wrong hardware namespace.
- Several masks use the `L` suffix. Kernel register helpers normally operate on unsigned 32-bit values, but ad hoc signed arithmetic with masks such as `0x80000000L` or `0xFFFFFFFFL` can be brittle across C type widths.
- This chunk does not distinguish configuration bits from status bits. Fields such as interrupt flags, format-changed status, hot-plug/audio-enabled status, GTC delta counters, LPIB snapshots, and input activity should not be treated uniformly as simple writable configuration.
- Byte-packed sink description, audio descriptor, ACP, and infoframe fields rely on the register-defined byte order. The macros show positions only; they do not validate descriptor semantics.
- Generated repetition makes local visual review weak at detecting systematic generator errors. If one field width or shift is wrong in the source generator, the same error could be replicated across endpoints 5-7.

## Unresolved Cross-Chunk References

- The beginning of `AZF0ENDPOINT4` is before line 57745 and is needed for a complete endpoint 4 view.
- The remainder of `AZF0INPUTENDPOINT1` begins after line 60106 and is needed for complete input endpoint 1 channel/stream, digital converter, pin-control, status, and infoframe definitions.
- The paired register offset/address file for DCN 3.1.5 is required to map these shift/mask names to actual hardware register addresses.
- Higher-level driver code that consumes these macros for display audio setup, hot plug, sink capability programming, HBR, GTC presentation timing, LPIB tracking, input activity, infoframe handling, and interrupt processing is outside this header slice.
- Hardware access attributes and reset values are not encoded in this shift/mask header and remain unresolved from this chunk alone.
- This is only the requested chunk report; it does not merge per-file findings and does not edit or mark any checklist item.


### chunk_9578c7460712_0025 lines 60107-62071

# Chunk Research: chunk_9578c7460712_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 60107-62071

## Scope

This chunk is the final slice of a generated AMD DCN 3.1.5 register shift/mask header. It contains C preprocessor constants only: 1,682 `#define` entries, all field `__SHIFT` or `__MASK` macros, and the closing `#endif` for the header guard opened earlier in the file.

The visible definitions cover the tail of Azalia function 0 input endpoint 1, complete Azalia input endpoints 2 through 7, and Display Stream Compression debug-indirect address blocks:

- `AZF0INPUTENDPOINT1_*`: continues from the previous chunk at `CONTROL_CHANNEL_STREAM_ID`, then defines digital converter, stream format/rate parameters, input pin capabilities, input pin controls, LPIB snapshots, input status, and infoframe fields.
- `AZF0INPUTENDPOINT2_*` through `AZF0INPUTENDPOINT7_*`: complete repeated field maps for each input endpoint address block.
- `DSCC_DEBUG_*`: shift-only definitions for DSCC debug ID and debug registers 0 through 76.
- `DSCCIF_DEBUG_*`: shift-only definitions for DSCCIF debug ID and debug registers 0 through 4.
- `DSC_TOP_DEBUG_*`: shift-only definitions for DSC top debug ID and debug registers 0 through 4.

## APIs And Exports

There are no functions, types, variables, or runtime APIs in this chunk. The exported surface is the macro namespace consumed by AMDGPU DCN register access code and generated register helper macros elsewhere.

The Azalia endpoint macros follow the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

Major Azalia field groups visible here include:

- Converter format: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`.
- Channel/stream ID: `CHANNEL_ID`, `STREAM_ID`.
- Digital converter control: `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`.
- Stream format and supported size/rates: `STREAM_FORMATS`, `AUDIO_RATE_CAPABILITIES`, `AUDIO_BIT_CAPABILITIES`.
- Audio widget capabilities for converters and pins: channel count/capability, amplifier presence, format override, stripe, processing widget, unsolicited response capability, connection list, digital, power control, left/right swap, delay, and type.
- Pin capabilities: impedance sense, trigger required, jack detection, headphone drive, output/input capability, balanced I/O, HDMI, VREF control, EAPD, and DP.
- Pin controls: unsolicited response, input pin sense, widget input enable, multichannel enable/mute/channel ID fields for channels 0-7, HBR response, channel allocation, hot-plug audio state, forced unsolicited response, configuration default, LPIB control/value/timer snapshot, input activity/status, and infoframe fields.

The DSCC/DSCCIF/DSC_TOP debug blocks expose only shift constants in this slice. `DSCC_DEBUG_8` is the only multi-field DSCC debug register visible here, with four initial transmit delay reached flags for rate buffers 0-3. Most other debug registers have a single full-register field shifted by zero.

## Control Flow

This chunk has no executable control flow. Its only compile-time effect is macro substitution when included by C files or other generated headers.

The structural flow is declarative and repetitive:

1. Finish endpoint 1 definitions that began before line 60107.
2. Emit one complete endpoint section for each of endpoints 2, 3, 4, 5, 6, and 7.
3. Emit DSCC, DSCCIF, and DSC_TOP debug-indirect shift definitions.
4. Close the file-level include guard with `#endif` at line 62071.

Consumers are expected to combine these field masks and shifts with register address macros from the matching generated offset/header files. This chunk does not itself define register addresses or perform reads/writes.

## State And Data Model

The represented state is hardware register layout metadata. No software state is stored or mutated.

For Azalia input endpoints, the macros describe bit-level state for HDMI/DP audio input endpoint configuration and status:

- Audio stream format selection and stream/channel routing.
- Digital converter attributes and keepalive.
- Input pin capabilities and sense/status reporting.
- Multichannel enable/mute/channel mapping split across two registers for channels 0-3 and 4-7.
- Hot-plug audio enable and clock state bits.
- LPIB buffer pointer snapshots and input activity/infoframe status.

For DSC debug blocks, the macros describe debug selector/status fields. Most are single full-register fields with shift `0x0`, indicating consumers likely treat the corresponding debug register value as an opaque debug word. The visible DSCC rate-buffer fullness fields and initial transmit delay flags are narrower named debug signals.

## Dependencies

This chunk depends on context outside the line range for:

- The header guard declaration: `_dcn_3_1_5_SH_MASK_HEADER` is opened near the top of the file and closed at line 62071.
- Earlier definitions for endpoint 1: the chunk starts in the middle of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, so endpoint 1's address block header and earlier converter capability/format fields are in the previous chunk.
- Matching register address and index definitions: these masks are useful only with companion AMD generated headers, typically `dcn_3_1_5_offset.h` and related DCN register include files.
- Register access helper macros/functions in AMDGPU DC/DCN code that apply `SHIFT` and `MASK` constants to read/modify/write register values.

There are no include directives or direct symbol references inside this chunk.

## Risks

- The file is generated-style hardware ABI data. Manual edits to a mask, shift, or macro name can silently break bitfield programming for a specific ASIC revision.
- Repetition across endpoints makes copy/paste or generator drift hard to review. Endpoints 2-7 appear structurally identical, so a single wrong suffix or field value would be easy to miss.
- Endpoint 1 is split across chunk boundaries. Merging per-chunk research must avoid treating endpoint 1 as incomplete in the source file; it is only incomplete in this chunk.
- The final `#endif` belongs to a guard opened outside the chunk. Removing or duplicating it would affect the whole header, not only the visible definitions.
- Many DSCC/DSCCIF/DSC_TOP debug macros provide only shifts and no masks in this slice. This may be intentional for debug-indirect full-word fields, but consumers that expect paired masks need confirmation from adjacent generated headers or earlier/later ASIC versions.
- Numeric constants use `L` suffixes for masks. Code that assumes unsigned 32-bit values should continue using established AMD register helpers to avoid signedness surprises around high-bit masks such as `0x80000000L` and `0xF0000000L`.

## Unresolved Cross-Chunk References

- The complete endpoint 1 block starts before line 60107. Previous chunk research should cover the missing `PIN_DEBUG`, converter audio widget capabilities, and converter format definitions for endpoint 1.
- The source file's license, generation metadata if present, and include guard opening are outside this chunk.
- Register address macros and higher-level register tables are not visible here; resolving actual MMIO offsets requires companion files in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- Call sites that use these masks are outside this header. Whole-file or folder-level research should connect these definitions to AMDGPU audio, DCN, and DSC code paths that program Azalia and DSC debug registers.

