# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3c4627a490f4_0001: lines 1-2435
- chunk_4653d863b23a_0002: lines 2436-4814
- chunk_141414f4d74f_0003: lines 4815-7456
- chunk_006499a74d30_0004: lines 7457-9974
- chunk_72fb2b1d629c_0005: lines 9975-12463
- chunk_7054e0f901bd_0006: lines 12464-15002
- chunk_2f826fd86f21_0007: lines 15003-17543
- chunk_0cb504505637_0008: lines 17544-20060
- chunk_868a4b24ccc7_0009: lines 20061-22528
- chunk_381710279379_0010: lines 22529-25003
- chunk_a58ebfe73a2d_0011: lines 25004-27625
- chunk_a4b1672afd95_0012: lines 27626-30099
- chunk_94b43a77fded_0013: lines 30100-32593
- chunk_fa149f329dd3_0014: lines 32594-34999
- chunk_fcc7fd2944a8_0015: lines 35000-37396
- chunk_51c8900304a5_0016: lines 37397-39797
- chunk_4b7a37a7eb9b_0017: lines 39798-42185
- chunk_97c296d49fab_0018: lines 42186-44572
- chunk_204b05e28d01_0019: lines 44573-47071
- chunk_1acdcee5cf12_0020: lines 47072-49514
- chunk_81251687c243_0021: lines 49515-51913
- chunk_e57e656e4f3c_0022: lines 51914-54355
- chunk_833f0cc0d541_0023: lines 54356-56859
- chunk_c834f0dff40a_0024: lines 56860-59229
- chunk_4b250dd83f0a_0025: lines 59230-61515
- chunk_1d0925fd08ed_0026: lines 61516-61940

## Synthesized Findings

### chunk_3c4627a490f4_0001 lines 1-2435

# Chunk Research: chunk_3c4627a490f4_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`  
Line range: 1-2435

## Scope

This chunk is the opening slice of the generated DCN 3.6.0 register shift/mask header. It starts with the AMD MIT-style license, opens the `_dcn_3_6_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for hardware register bit positions and masks.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible address blocks cover HDA/Azalia audio controller and endpoint fields, DCCG display-clock generation fields, DC perfmon instances, DMCUB/RBBMIF/DMU fields, GPU timer fields, and the first part of the display interrupt status chain. The chunk ends in the middle of `DISP_INTERRUPT_STATUS_CONTINUE13`, after the `DCPG_IHC_DOMAIN7_POWER_UP_INTERRUPT__SHIFT` definition and before the remaining shifts and masks for that register.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the low bit position of a field, for example `GLOBAL_CONTROL__CONTROLLER_RESET__SHIFT`, `DENTIST_DISPCLK_CNTL__DENTIST_DISPCLK_WDIVIDER__SHIFT`, and `DISP_INTERRUPT_STATUS__DC_HPD1_INTERRUPT__SHIFT`.
- `_MASK` constants give the already-shifted bit mask for the same field, for example `GLOBAL_CONTROL__CONTROLLER_RESET_MASK`, `DENTIST_DISPCLK_CNTL__DENTIST_DISPCLK_WDIVIDER_MASK`, and `DISP_INTERRUPT_STATUS__DC_HPD1_INTERRUPT_MASK`.
- This chunk has 2,160 visible `#define` lines: one include-guard define, 1,086 shift macros, and 1,073 mask macros. The shift/mask mismatch is expected for this partial range because the chunk ends in a register's shift section before its masks.
- HDA/Azalia definitions include global capabilities, version, payload capability, reset/flush/unsolicited-response control, wake/status, stream interrupt enable/status bits, wall clock, stream synchronization, CORB/RIRB DMA pointers and controls, immediate command/response registers, DMA position buffers, and endpoint/input-endpoint immediate command data/index pairs for controller instances 0 and 1.
- DCCG definitions include display and DPP clock divider/toggle/status fields, PHY PLL pixel clock resync controls for PHY A-E, DP/DTB/DSC/DPP DTO phase/modulo fields, clock-gating delay registers, source-select and enable fields for DP stream clocks, HDMI stream clocks, symbol clocks, DTB clocks, reference clocks, audio DTOs, VSYNC counters/latches/interrupts, soft reset, and root/gate disable controls.
- DC perfmon definitions cover `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2` counter control, control2, state, monitor control, monitor control2, interrupt/value misc, current value low, high/read-select, and low registers.
- DMU/RBBMIF definitions include DMCUB security level/trust/source-id fields, RBBMIF timeout delay and request hold fields, timeout client status bitmaps, interrupt timeout address/op/read-write/ack/mask fields, per-client timeout disable bits for clients 0-38, and RBBMIF state/FIFO/invalid-access status fields.
- IHC/timer/interrupt definitions include GPU timer start-position fields for vupdate/vstartup, GPU timer read/read-select fields, and chained `DISP_INTERRUPT_STATUS*` masks for underflow, OTG snapshots/triggers/vsync events, DP training/stream-disable, HPD/RX, AUX completion, RBBMIF timeout, GTC sync, perfmon, DPP/WB/MPC/MPCC/HUBBUB/DCPG events.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants used by register access helpers and generated register tables elsewhere in the AMD display driver.

The consuming flow is typically:

1. A DCN 3.6.0 implementation file includes this header and the matching offset header.
2. Register field update/read helpers paste register and field tokens into `REG__FIELD__SHIFT` and `REG__FIELD_MASK` macro names.
3. The helper uses the mask and shift to extract, compose, clear, or update fields in a 32-bit or smaller MMIO register value.
4. Hardware state changes happen only when consumer code writes the resulting value through MMIO helpers.

This chunk therefore influences control flow indirectly: incorrect masks or shifts can make later display, audio, interrupt, or clock code test or program the wrong bits, which can alter initialization, interrupt dispatch, clock enablement, timeout handling, and performance counter behavior.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout state for DCN 3.6.0.
- Consumer-visible state includes HDA controller reset, CORB/RIRB DMA state, unsolicited response and stream interrupts, DCCG clock sources/enables/gates, DTO phase/modulo programming, soft reset bits, VSYNC latch/counter state, perfmon counters and interrupts, RBBMIF timeout diagnostics, GPU timer snapshots, and display interrupt status chains.
- Several registers use write/ack or status/mask pairs in the same bit positions, such as perf counter status/ack fields and VSYNC latch interrupt/clear fields. Consumers must know the hardware access semantics; this header only gives bit layout.
- Chained display interrupt fields use `DISP_INTERRUPT_STATUS_CONTINUE*` bits, usually at bit 31, to indicate continuation into the next status register. Correct handling depends on code outside this header walking the chain consistently.

## Dependencies

- The matching offset header for the same ASIC generation is expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; it supplies register addresses while this file supplies field positions and masks.
- Consumers are AMD display/DCN register access code that use generated register lists and helpers to read, write, or update fields by token-pasting these names.
- The constants depend on the generated ASIC register database for DCN 3.6.0. The source generator is not visible in this chunk.
- The visible HDA/Azalia fields depend on controller/endpoint register names that must match offset-table names for `AZCONTROLLER*`, `AZENDPOINT*`, and `AZINPUTENDPOINT*`.
- DCCG, perfmon, RBBMIF, DMU, and IHC definitions depend on corresponding driver code that understands clock, interrupt, timeout, and performance-monitor semantics.

## Risks And Invariants

- The main invariant is exact bitfield fidelity. A single wrong shift or mask can silently corrupt MMIO field extraction or updates.
- Shift and mask macros must stay paired by exact register and field spelling. Token-pasting consumers rely on names, not on a typed schema.
- Some fields intentionally share bit positions with clear/ack aliases, for example interrupt status and clear fields. Duplicate shifts or masks are not automatically errors.
- Some masks use high bits such as `0x80000000L`; consumers must avoid signedness surprises when values are promoted or compared.
- Repeated instance blocks, such as `AZCONTROLLER0`/`AZCONTROLLER1`, `OTG0`-`OTG3`, `SYMCLKA`-`SYMCLKE`, and `DC_PERFMON0`-`DC_PERFMON2`, are structurally similar but not interchangeable. Copying a field prefix or instance number incorrectly would compile if the macro exists but target the wrong hardware field.
- The include guard opens in this chunk but closes much later in the file. This line range is not a standalone compilable header.
- The requested range ends mid-register, so chunk-local validation will report missing masks for `DISP_INTERRUPT_STATUS_CONTINUE13` fields visible at lines 2423-2435 unless it accounts for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2435 contain the rest of `DISP_INTERRUPT_STATUS_CONTINUE13`, including additional HUBP0 fields and the masks for the shifts visible at the end of this chunk.
- Later chunks should contain the continuation of the display interrupt status chain, any remaining address blocks, and the closing `#endif` for `_dcn_3_6_0_SH_MASK_HEADER`.
- The matching `dcn_3_6_0_offset.h` is outside this chunk, so register addresses and base-index mapping cannot be verified here.
- The driver code that consumes these macros is outside this chunk, so read/write/clear semantics for status, ack, mask, and control fields are inferred from names only.
- The generator or authoritative hardware database is outside the repository view provided by this chunk; unusual gaps, aliases, and instance coverage cannot be independently justified here.


### chunk_4653d863b23a_0002 lines 2436-4814

# Chunk Research: chunk_4653d863b23a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 2436-4814

## Scope

This chunk is a generated AMD DCN 3.6.0 shift/mask header slice. It contains only C preprocessor constants for hardware register bitfields: `__SHIFT` macros define bit positions and `_MASK` macros define the corresponding field masks. These macros are consumed by AMD display-core register access code when packing, unpacking, enabling, acknowledging, or routing display interrupts and DMCUB/DMU/DCPG control fields.

The requested range has 2,379 lines, including 1,082 `__SHIFT` definitions and 1,095 `_MASK` definitions. The mismatch is expected at chunk boundaries and because comment/address-block lines are included. The opening line is mid-register: it starts inside `DISP_INTERRUPT_STATUS_CONTINUE13`, whose first HUBBUB and DCPG shift definitions are immediately before this chunk.

## APIs

- The public API is the macro namespace itself. Callers include this header and use constants such as `DISP_INTERRUPT_STATUS_CONTINUE17__HUBP0_IHC_FLIP_INTERRUPT_MASK`, `DMU_INTERRUPT_DEST__DMCUB_IHC_GPINT0_INT_DEST_MASK`, `DCPG_INTERRUPT_CONTROL_1__DCPG_POWER_UP_INT_ENABLE_MASK`, or `DMCUB_CNTL__DMCUB_ENABLE_MASK` with local AMD DC helper macros.
- Lines 2436-3024 define the tail of `DISP_INTERRUPT_STATUS_CONTINUE13` and full `DISP_INTERRUPT_STATUS_CONTINUE14` through `DISP_INTERRUPT_STATUS_CONTINUE25` bitfields. These expose status bits for HUBP perfmon/vblank/vline/timeout/flip events, HUBBUB and MMHUBBUB events, DCPG domain power events, OPP/OPTC/OTG/DCCG/DPP/DSC/DIO/AUX/HDCP/HPD/DCIO/AZ/HPO perfmon and error events, DMCUB mailbox/GPINT/timer/fault events, DPIA, DWB/CWB, and continuation-chain bits.
- Lines 2822-2881 define `DC_GPU_TIMER_START_POSITION_*` fields for VREADY, FLIP, V_UPDATE_NO_LOCK, and FLIP_AWAY timer start positions. These are compact per-display fields, usually three bits wide at four-bit spacing for D1-D6 or D1-D8 depending on the event.
- Lines 3025-3914 define `*_INTERRUPT_DEST` routing fields for major display blocks: DCCG, DMU/DMCUB, DCPG domains, MMHUBBUB, WB, DCHUB, DCHUB perf counters, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO/HPD, AZ audio, AUX, DSC, and HPO. These macros model interrupt destination selection/status bits for the IH/IHC path.
- Lines 3917-4010 enter address block `dce_dc_dmu_dmu_misc_dispdec` and define DMU miscellaneous controls: pipe disable and DMCUB enable fields, DMU clock gating/status fields, DMCUB-to-SMU interrupt message fields, SMU interrupt control, Z-state/SOC access controls and status, display/SOC clock CGTT delay fields, and ZPR ungate delay.
- Lines 4013-4290 enter address block `dce_dc_dmu_dc_pg_dispdec` and define DCPG power-gating state for domains 0-3, 16-19, and 22-25, plus DCPG interrupt status/control fields and request controls. Domain config fields expose force-on and gate bits; domain status fields expose desired state and PGFSM power status.
- Lines 4292-4814 enter address block `dce_dc_dmu_dmcub_dispdec` and define DMCUB memory region/window fields, DMCUB interrupt enable/ack/status/type fields, external interrupt status/context/ack fields, fault address fields, security and memory QoS controls, inbox/outbox ring base/size/read/write pointers, timer trigger/window fields, scratch registers 0-18, `DMCUB_CNTL`, and the first `DMCUB_GPINT_DATAIN0` field.

## Control Flow

There is no runtime control flow in this chunk. All behavior is compile-time preprocessor substitution from symbolic bitfield names to integer literals.

The structural flow is generated register order. The chunk starts in an interrupt status continuation chain: each `DISP_INTERRUPT_STATUS_CONTINUE*` group has a high-bit `DISP_INTERRUPT_STATUS_CONTINUE<N+1>` field when another status register follows. After status definitions, the file moves to interrupt destination routing macros, then DMU miscellaneous controls, DCPG power-gating controls, and finally DMCUB register fields.

For normal driver usage, control flow lives outside this header: code reads or writes a register through AMD DC register helpers, applies a `_MASK`, and shifts values according to the matching `__SHIFT`. The exact sequencing for enabling interrupts, acknowledging DMCUB events, or polling power-gate status is not visible here.

## State

- The header stores no runtime state. It encodes static bit positions and masks for DCN 3.6.0 display hardware registers.
- Status state represented here includes latched/pending interrupt bits for display pipes, HUBP/HUBBUB/MMHUBBUB, timing generators, audio/AUX/HPD, DSC/HPO, DMCUB mailbox and GPINT events, perfmon counters, error interrupts, warmup events, and chained continuation status.
- Configuration state represented here includes interrupt destination routing bits, interrupt enable/ack/type bits, DMU clock-gating and low-power fields, DCPG domain force/gate/status fields, DMCUB region/window top/base/offset fields, DMCUB security/fault controls, memory QoS, mailbox ring pointers, timers, scratch registers, and DMCUB enable/trace/light-sleep fields.
- Repeated state is encoded in macro names rather than C arrays. Examples include per-domain `DOMAIN*_PG_CONFIG`/`DOMAIN*_PG_STATUS`, per-OTG destination registers `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, per-DSC interrupt fields `DSC0` through `DSC5`, and DMCUB region/window names.

## Dependencies

- These definitions depend on sibling generated offset headers for register addresses. This file gives field layout only; it does not define the MMIO offsets for `DISP_INTERRUPT_STATUS_CONTINUE*`, `DMCUB_CNTL`, `DCPG_INTERRUPT_CONTROL_*`, or other registers.
- Consumers depend on AMD DC register helper macros that combine register offsets with `*_MASK` and `__SHIFT` constants. Those helpers and call sites are outside this chunk.
- The semantic meaning and access rules of each field come from AMD DCN 3.6.0 hardware metadata/documentation. This chunk does not state reset values, read/write permissions, side effects, write-one-to-clear behavior, or required ordering.
- Adjacent chunks are required for complete register groups: `DISP_INTERRUPT_STATUS_CONTINUE13` begins before line 2436, and `DMCUB_GPINT_DATAIN0` is the last complete register in this slice with later DMCUB GPINT/fault/power/debug fields continuing after line 4814.

## Risks

- Manual edits are high risk because these constants directly control hardware bit packing. A wrong shift or mask can route interrupts incorrectly, fail to acknowledge an event, corrupt DMCUB mailbox state, or misprogram power/clock controls.
- Many groups are repetitive and easy to misread. HUBP instances, OTG instances, DCPG domains, DSC instances, and DMCUB inbox/outbox registers differ mostly by suffix and bit position, so copy/paste mistakes may compile cleanly while breaking one hardware instance.
- Some fields occupy sparse or nonuniform positions. For example, continuation bits often use bit 31, perfmon fields may sit at high bit positions, DCPG domain groups skip domain numbers, and DMCUB interrupt bits mix timers, mailbox events, GPINTs, and fault/status signals. Do not infer compact arrays without checking the generated data.
- The header lacks access-mode metadata. A `_MASK` alone does not indicate whether the field is status-only, write-one-to-clear, sticky, destructive-on-read, or safe to modify with read/modify/write.
- Interrupt destination and enable/status/ack macros are closely related but not interchangeable. Using a destination mask in an enable/status/ack register, or vice versa, may target the wrong bit layout despite similar event names.

## Unresolved Cross-Chunk References

- Lines before 2436 contain the beginning of `DISP_INTERRUPT_STATUS_CONTINUE13`, including `HUBBUB_*` and DCPG domain shift macros that pair with masks visible at the start of this chunk.
- Lines after 4814 continue the DMCUB register field set with `DMCUB_GPINT_DATAIN1`, `DMCUB_GPINT_DATAOUT`, undefined-address fault, low-sleep wake interrupt, memory power, debug bus, processor ID, control 2, and additional GPINT data fields.
- Sibling offset/base-index reports are needed to connect these field masks to concrete MMIO addresses.
- Driver source outside this chunk is needed to know which fields are used on active DCN 3.6.0 paths, which interrupts are enabled by default, how continuation status registers are walked, and what ordering is required for DMCUB mailbox, power-gating, and security/fault operations.


### chunk_141414f4d74f_0003 lines 4815-7456

# Chunk Research: chunk_141414f4d74f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 4815-7456

## Scope

This chunk is a generated-style slice of the DCN 3.6 shift/mask header. It defines register field bit positions and bit masks for AMD display hardware blocks. There are no functions, structs, enums, storage objects, preprocessor conditionals, or executable statements in this range.

The range contains 2,087 `#define` lines. Each normal field appears as a `REGISTER__FIELD__SHIFT` macro and/or a matching `REGISTER__FIELD_MASK` macro. The chunk begins in the tail of DMCUB register fields, covers complete DWB/writeback, MCIF writeback, MMHUBBUB, Azalia audio, and most of a DCHUBBUB arbitration block, then stops partway through `DCHUBBUB_SDPIF_CFG0`.

## APIs And Data Defined

The exported API is preprocessor metadata consumed by DC register access helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `FD_SHIFT`, and `FD_MASK`. The visible naming convention is:

- `REGISTER__FIELD__SHIFT`: bit offset used to pack or extract `FIELD`.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

Major register families in this range:

- DMCUB tail fields: GPINT data input/output registers, undefined-address fault address, light-sleep wake interrupt enable, memory power control, timer current, processor ID, soft reset, region 3 AXI space, and scratch registers 19-23.
- DWB top block, `dce_dc_wb0_dispdec_dwb_top_dispdec`: display writeback enable/clock gating, memory power, frame capture mode/rate/crop/source/window sizing, DWB update lock/pending, CRC control and RGBA CRC masks/results, output format/range, MMHUBBUB backpressure counters, host read rate, overflow status/counter, and soft reset.
- DWB color-processing block, `dce_dc_wb0_dispdec_dwbcp_dispdec`: HDR multiplier, gamut remap mode/format and A/B 3x4 coefficient banks, output gamma control, LUT index/data/control, and two complete OGAM RAM banks (`RAMA` and `RAMB`) with start/end control, base/slope, offsets, and region controls 0-33.
- DC performance monitor instances: `DC_PERFMON3`, `DC_PERFMON4`, and `DC_PERFMON5` counter control, state, monitor control, current-value interrupt/misc, high/low result registers.
- MCIF writeback block, `dce_dc_mmhubbub_mcif_wb0_dispdec`: buffer-manager control/status, pitch, four buffer status/status2 groups, arbitration, SCLK/self-refresh/clock-gater controls, buffer Y/C addresses and high-address parts, buffer luma/chroma sizes, per-buffer resolutions, VMID/security, QoS, p-state duration, and minimum time-to-overflow.
- MMHUBBUB block, `dce_dc_mmhubbub_mmhubbub_dispdec`: writeback p-state and client watermarks, warmup configuration/control/base/region/VMID, WBIF/phase counters, memory power status/control, clock control, soft reset, DMU error status, and client unit ID.
- Azalia/HDA controller and codec blocks: controller clocking, DTO, DMA controls, payload capacities, stream arbiter, CRC controls/results, memory power control/status, root codec parameters and controls, port connectivity, GTC offsets, global audio clock/memory power request, stream index/data registers 0-15, output endpoint index/data registers 0-7, and input endpoint index/data registers 0-7.
- DCHUBBUB global block, `dce_dc_dchubbubl_hubbub_dispdec`: DF outstanding request limits, saturation/QoS force, DRAM-state control, USR retraining control, watermark sets A-D for urgency, retraining, refcyc trip-to-memory, SR enter/exit including Z8, UCLK/FCLK p-state changes, fractional urgent bandwidth nominal/flip, HostVM controls, watermark change control, MALL state, timeout/global timer, surface-check addresses 0-3, VTG controls 0-3, soft reset, DCHUBBUB/DCFCLK clock controls, performance counters, vline snapshot, timeout interrupt/status, and `FMON_CTRL`.
- Start of DCHUBBUB SDPIF block: only the first seven `DCHUBBUB_SDPIF_CFG0` shift definitions are inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The file order follows the generated hardware register database:

1. Finish DMCUB field definitions started in an earlier chunk.
2. Define DWB front-end, DWB color-processing, and writeback perfmon fields.
3. Define MCIF writeback and MMHUBBUB writeback memory-interface fields.
4. Define Azalia controller/root/misc/perfmon/stream/endpoint fields.
5. Define DCHUBBUB arbitration, timing, timeout, and monitor fields.
6. Start the DCHUBBUB SDPIF configuration block.

Runtime sequencing is implemented by consumers that include this header, build register descriptors, and use the shift/mask values to program hardware.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, take locks, or change driver state.

The macros indirectly affect hardware state through consumers:

- `dmub/src/dmub_dcn36.c` includes `dcn_3_6_0_sh_mask.h` and uses `FD_MASK`/`FD_SHIFT` to initialize the DCN 3.6 DMUB register field tables, including DMCUB fields visible at the start of this chunk.
- `dc/resource/dcn36/dcn36_resource.c` initializes DCN 3.6 resource shift/mask tables from inherited DCN 3.5 lists; DCHUBBUB fields visible here are part of the hubbub table surface used by hubbub programming code.
- DWB and MCIF writeback fields feed the display writeback path: frame capture setup, output formatting, gamma/remap programming, buffer address/pitch/size setup, watermark programming, interrupt/status handling, and overflow recovery.
- Azalia fields are used by audio code to expose HDA/codec parameters, stream and endpoint access, CRC testing, DMA controls, DTO setup, and memory-power behavior.
- DCHUBBUB fields govern shared display memory arbitration, p-state/self-refresh/MALL policy, HostVM behavior, timeouts, performance measurement, and surface-in-use checks.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` supplies the paired register offsets and base indices. This chunk only supplies field positions and masks.
- `dmub/src/dmub_dcn36.c` includes both the DCN 3.6 offset and shift/mask headers, then initializes DMUB-facing register offset, mask, and shift tables through `DMUB_DCN35_REGS()`, `DMCUB_INTERNAL_REGS()`, and `DMUB_DCN35_FIELDS()`.
- `dc/resource/dcn36/dcn36_resource.c` includes this generated header and populates DCN 3.6 resource masks/shifts with macros inherited from DCN 3.5 components, including `HUBBUB_MASK_SH_LIST_DCN35`.
- DWB/MCIF consumers are in the DC writeback stack, especially `dc/mmhubbub/dcn32/dcn32_mmhubbub.[ch]` for MCIF writeback register lists and field lists, plus `dc/core/dc_stream.c` and writeback-facing DM code for stream writeback lifecycle.
- Azalia consumers are in `dc/dce/dce_audio.[ch]`, which uses endpoint index/data and codec function parameter fields through the common register helper layer.
- DCHUBBUB consumers are in hubbub implementations such as `dc/hubbub/dcn32`, `dc/hubbub/dcn35`, and inherited DCN 3.6 resource tables. These code paths program watermarks, request limits, clocks, timeouts, SDPIF, and state-readback fields.
- The low-level AMD display register helper macros depend on exact spelling of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; generated `SF`/`HUBBUB_SF`/similar macros concatenate names against this header.

## Risks And Invariants

- Boundary risk: the chunk starts after `DMCUB_CNTL` and `DMCUB_GPINT_DATAIN0`; DMCUB definitions here are not a complete DMCUB block.
- Boundary risk: line 7456 stops partway through `DCHUBBUB_SDPIF_CFG0`. The remaining shift fields and all masks for this register are after the chunk, so this slice alone cannot fully initialize or validate that register's field metadata.
- Shift/mask pairs must remain synchronized. A correct shift with a stale mask, or vice versa, can silently corrupt adjacent hardware fields during `REG_UPDATE`-style read-modify-write operations.
- The DWB OGAM RAMA/RAMB region controls are highly repetitive. Generation or merge mistakes are hard to spot because names differ only by bank, color, or region number.
- MCIF writeback buffer registers repeat across four buffers. Misindexed buffer status/address/size fields could write captured frames to the wrong buffer, fail to fence addresses, or hide overrun/new-content status.
- DCHUBBUB watermark fields are power/performance critical. Incorrect masks for urgency, self-refresh, Z8, UCLK/FCLK p-state, or fractional bandwidth fields can cause underflow, excessive latency, or blocked low-power transitions.
- HostVM, VMID, security/TMZ, MALL, and surface-check fields affect memory translation and protection behavior. Bad field definitions can turn into data corruption or isolation bugs rather than simple display failures.
- Azalia DMA, stream, endpoint, and memory-power fields are shared with audio functionality. Incorrect masks can break HDMI/DP audio, stream enumeration, CRC diagnostics, or power transitions.
- `*_CURRENT`, status, interrupt-clear, ACK, and power-state fields may have read-only or write-one-to-clear semantics in hardware. This header encodes positions, not access policy; consumers must know which fields are safe to write.
- Macro namespace is global. Including incompatible ASIC-family `*_sh_mask.h` headers in one translation unit can collide on register names and route consumers to the wrong field layout.

## Unresolved Cross-Chunk References

- Earlier chunks contain the file header, include guard, many preceding DCN 3.6 blocks, and the start of DMCUB definitions including `DMCUB_CNTL`, `DMCUB_GPINT_DATAIN0`, and scratch registers before 19.
- Later chunks contain the rest of `DCHUBBUB_SDPIF_CFG0`, `DCHUBBUB_SDPIF_CFG1/CFG2`, later DCHUBBUB/VM/debug/register blocks, and the file-level closing guard.
- The paired offset/base-index macros in `dcn_3_6_0_offset.h` are outside this chunk and are required to turn these fields into actual MMIO accesses.
- The enum values and semantic meanings for many multi-bit fields, such as DWB output format, frame capture rate, Azalia stream formats, HostVM modes, MALL states, and FMON modes, are not defined in this chunk.
- The register programming order, lock/update protocol, interrupt handling, polling delays, and hardware access restrictions live in consumer driver code and hardware documentation, not in this macro-only slice.


### chunk_006499a74d30_0004 lines 7457-9974

# Chunk Research: chunk_006499a74d30_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 7457-9974

## Overview

This chunk is a generated DCN 3.6.0 ASIC register shift/mask header fragment. It contains only preprocessor constants and address-block comments; there are no functions, types, includes, or conditional compilation blocks in the visible range.

The visible range starts inside the `DCHUBBUB_SDPIF_CFG0` field list and ends inside `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`, so both boundaries depend on adjacent chunks for complete register definitions. Within the range, the file maps hardware register fields to `__SHIFT` bit positions and `__MASK` bit masks for DCHUBBUB, DCN VM, DC perfmon, HUBP/HUBPREQ pipe 0 and pipe 1, HUBPRET0, and CURSOR0 register blocks.

## APIs

The exported interface is the macro namespace consumed by AMD display register helpers:

- Each hardware field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Values are integer constants, mostly 32-bit masks with an `L` suffix and hexadecimal shift positions.
- Address-block comments group the macros by generated hardware block, for example `dce_dc_dchubbubl_hubbub_ret_path_dispdec`, `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`, `dce_dc_dcbubp0_dispdec_hubp_dispdec`, and corresponding `hubpreq`, `hubpret`, `cursor0`, and perfmon blocks.

Main API surfaces visible in this chunk:

- `DCHUBBUB_SDPIF_*`, `DCHUBBUB_FORCE_IO_STATUS_*`, `DCN_VM_FB_*`, `DCN_VM_AGP_*`, `DCN_VM_LOCAL_HBM_*`, and `DCHUBBUB_SDPIF_PIPE_*` expose SDPIF credit/status, host VM security level, framebuffer/AGP aperture, local HBM range, pipe security/noalloc, and SDPIF memory power fields.
- `DCHUBBUB_RET_PATH_*`, `DCHUBBUB_CRC*`, `DCHUBBUB_DCC_STAT*`, `DCHUBBUB_COMPBUF_CTRL`, `DCHUBBUB_DET[0-3]_CTRL`, `DCHUBBUB_MEM_PWR_*`, `COMPBUF_MEM_PWR_*`, `COMPBUF_RESERVED_SPACE`, and `DCHUBBUB_DEBUG_CTRL_0` expose return-path memory power, CRC capture, DCC statistics, compbuf/DET sizing, memory power gating, reserved compbuf partitions, and debug state.
- `DCN_VM_CONTEXT[0-15]_*`, `DCN_VM_DEFAULT_ADDR_*`, `DCN_VM_FAULT_*`, and `DCN_VM_FAULT_ADDR_*` expose VM context page-table control/base/start/end, default fault address, fault control, fault status, and fault address fields.
- `DC_PERFMON6_*` and `DC_PERFMON7_*` expose performance counter control, counter state, perfmon control, and value registers.
- `HUBP0_*` and `HUBP1_*` expose surface pixel format, tiling, viewport, request size, hubp control, clock control, VM page config, MALL config/status, debug, and clock measurement fields for two hubp instances.
- `HUBPREQ0_*` and `HUBPREQ1_*` expose surface pitch, VMID, primary/secondary and metadata surface addresses, DCC/TMZ surface control, flip control/interrupt/inuse state, TTU/QoS, system aperture, L1 TLB control, blanking/timing, prefetch, vblank/flip/nominal delivery parameters, cursor settings, UCLK p-state force, request memory power, and status fields. The `HUBPREQ1` section is incomplete in this chunk.
- `HUBPRET0_*` exposes return/read-line control, memory power, interrupt, value, and status fields.
- `CURSOR0_0_*` exposes cursor enable/mode/pitch/size/position/hot spot, cursor surface address, stereo control, destination offset, memory power, DMDATA address/control/QoS/status/software access fields.

No callable C API is implemented here. Consumers typically use these constants through register macros such as `FD_MASK`, `FD_SHIFT`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated `*_SF(...)` field-list macros in display code.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor expansion is the only ordering concern:

- For a register-field pair, consumers can form the shift/mask symbol names mechanically.
- `dcn36_resource.c` and `dmub_dcn36.c` include this header with `dcn_3_6_0_offset.h`, then populate register tables using helper macros.
- Hubp, hubbub, VMID, cursor, and perfmon code reference the logical field names via macro lists; the actual bit positions and masks resolve through this generated header.

The apparent sequence of definitions mirrors the hardware register map rather than an execution path: hubbub SDPIF/VM/ret-path definitions are followed by DC perfmon 6, HUBP/HUBPREQ/HUBPRET/CURSOR pipe 0, DC perfmon 7, and the beginning of HUBP/HUBPREQ pipe 1.

## State

This chunk defines static compile-time state: bit layouts for MMIO register fields. The state is not mutable at runtime, but mistakes here alter how driver code reads and writes hardware registers.

Important state groups:

- Memory fabric and VM state: SDPIF credits/status, physical request switches, framebuffer/AGP/local HBM apertures, 16 VM contexts, default/fault addresses, and per-HUBPREQ L1 TLB controls.
- Display surface state: pixel format, rotation, mirroring, alpha plane, tiling, viewport coordinates/dimensions, surface pitches, primary/secondary luma/chroma addresses, metadata addresses, VMIDs, DCC enable/independent-block fields, and TMZ protection bits.
- Flip and timing state: update locks, flip pending/interrupt/status, stereo flip controls, triple buffering, GSL, prefetch, vblank/flip/nominal delivery parameters, TTU/QoS levels, and UCLK p-state force controls.
- Buffer and power state: DET sizes/current sizes, compbuf size/error/read-state, reserved compbuf partitions for hubp/otg/mall/compbuf, hubbub/hubpreq/hubpret/cursor memory power controls and status.
- Diagnostics: DCHUBBUB CRC values, DCC statistics, perfmon counter values/states, debug fields, FORCE_IO status, HUBPREQ status registers, HUBP MALL status, and cursor DMDATA status.

Instance duplication is semantically significant. `HUBP0`/`HUBPREQ0` and `HUBP1`/`HUBPREQ1` mostly repeat the same field layout for different display pipes, while `CURSOR0_0` is the cursor sub-block for pipe 0 only in this range.

## Dependencies

This header fragment depends on the rest of `dcn_3_6_0_sh_mask.h` for the include guard and adjacent field definitions. It also depends on the matching generated offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, because mask/shift macros are only useful with register offsets.

Visible downstream dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, which includes this file for DCN36 resource register setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, which includes this file and initializes DMUB register masks/shifts with `FD_MASK` and `FD_SHIFT`.
- Hubp and hubbub field-list headers such as `dcn31_hubp.h`, `dcn32_hubp.h`, `dcn31_hubbub.h`, and `dcn35_hubbub.h`, whose `*_SF(...)` entries resolve to these generated constants for shared DCN generations.
- VMID setup code uses the `DCN_VM_CONTEXT0_*` shape as the base VM context field contract.
- Cursor state save/restore and DMUB command structures use `CURSOR0_0_*` and `HUBPREQ0_CURSOR_SETTINGS` field names that align with this chunk's cursor and HUBPREQ definitions.

The file is generated hardware-description material. Neighbor DCN ASIC headers contain similar macro families, but the numeric values here are the DCN 3.6.0 contract and should not be inferred from another generation.

## Risks

- The chunk starts at line 7457 after earlier `DCHUBBUB_SDPIF_CFG0` shifts. Any standalone analysis that omits lines 7450-7456 will miss part of that register's field list.
- The chunk ends at line 9974 before the remaining `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` shifts/masks and subsequent `HUBPREQ1` timing registers. Consumers need the next chunk for a complete `HUBPREQ1` register block.
- These macros directly control MMIO bit extraction and composition. An incorrect mask, shift, or field name can silently program the wrong hardware bits, affecting memory protection, DCC, page tables, flips, power gating, QoS, or cursor state.
- Repeated pipe instances create copy/paste risk. `HUBP0` and `HUBP1`, and `HUBPREQ0` and `HUBPREQ1`, must remain numerically consistent where the hardware layout is intended to match.
- Several fields are security- or protection-relevant, including TMZ, VMID, host VM security level, aperture ranges, page table base/start/end, fault handling, and system aperture unmapped access. Bad definitions can cause access faults or weaken isolation.
- Power and timing fields are sensitive to sequencing in driver code. Although this chunk has no logic, wrong field layouts can break waits, memory power transitions, flip completion detection, QoS programming, or underflow diagnostics.
- Some names encode historical or hardware-specific spellings and casing, for example `QoS_LEVEL_*`, `DMDATA`, `HUBPREQ`, and `HUBPRET`. Mechanical renaming for style would break macro-generation users.

## Unresolved Cross-Chunk References

- The complete `DCHUBBUB_SDPIF_CFG0` definition begins before line 7457.
- The complete `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` definition and later `HUBPREQ1` registers continue after line 9974.
- Earlier chunks define the file guard, global generated-header context, earlier address blocks, and likely additional DCHUBBUB/HUBBUB register families used with this range.
- Later chunks are needed for the remaining pipe 1 timing/status registers and additional pipe instances beyond `HUBP1`/`HUBPREQ1`.
- Correct runtime behavior depends on matching offset macros, register helper definitions, and the specific DCN36 resource/DMUB/hubp/hubbub code paths that combine offsets with these masks and shifts.


### chunk_72fb2b1d629c_0005 lines 9975-12463

# Chunk Research: chunk_72fb2b1d629c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 9975-12463

## Scope

This chunk is a generated-style slice of the DCN 3.6.0 shift/mask header. It defines preprocessor constants for register bit positions and bit masks; it has no functions, structs, enums, storage, or executable statements.

The range contains 2,121 `#define` lines. The exported API is the register-field macro convention:

- `<REGISTER>__<FIELD>__SHIFT`: low-bit position for a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The chunk starts inside the `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` field list, then covers the rest of the pipe-1 HUBPREQ timing/status area, pipe-1 HUBPRET, pipe-1 cursor and DMDATA fields, and pipe-1 `DC_PERFMON8`. It then covers pipe 2 from `HUBP2` through `DC_PERFMON9`, and pipe 3 from `HUBP3` through the first half of `HUBPRET3_HUBPRET_INTERRUPT`.

## APIs And Data Defined

Major macro families in this range:

- `HUBPREQ1_*`: tail of pipe-1 VM/TLB, blanking, destination, prefetch, vblank, flip, nominal delivery, per-line delivery, cursor delivery, memory-power, UCLK p-state, and status register field definitions.
- `HUBPRET1_*`: pipe-1 return path control, memory-power, read-line windows, read-line interrupt/status, and read-line value fields.
- `CURSOR0_1_*`: pipe-1 cursor control, surface address, size, position, hot spot, stereo, destination offset, cursor memory-power, DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON8_*`: pipe-1 HUBP performance counter and monitor control, state, counter value, high/low, overflow, interrupt, and accumulator field definitions.
- `HUBP2_*`: pipe-2 surface format, rotation, tiling, primary/secondary viewport, request-size, HUBP control/status, clock gating/status, VM page config, MALL config/status, debug, and measurement-window fields.
- `HUBPREQ2_*`: pipe-2 surface pitch, VMID, primary/secondary surface and meta addresses, surface control, flip control and interrupts, in-use and earliest-in-use addresses, expansion mode, TTU/QoS, VM aperture and TLB control, delivery timing, memory-power, UCLK p-state, and status fields.
- `HUBPRET2_*`, `CURSOR0_2_*`, and `DC_PERFMON9_*`: pipe-2 equivalents of the pipe-1 return path, cursor/DMDATA, and performance monitor blocks.
- `HUBP3_*`: pipe-3 equivalents for HUBP surface setup, request sizing, control, clocks, VM page config, MALL, debug, and measurement/status fields.
- `HUBPREQ3_*`: pipe-3 equivalents for HUBPREQ surface, address, flip, TTU/QoS, VM/TLB, delivery timing, memory-power, UCLK p-state, and status fields.
- `HUBPRET3_*`: starts pipe-3 HUBPRET control, memory-power, read-line controls/windows, and the shift half of `HUBPRET3_HUBPRET_INTERRUPT`.

Many field sets are exact per-pipe replicas. For example, pipe 2 and pipe 3 both define `DCSURF_SURFACE_CONFIG` fields for `SURFACE_PIXEL_FORMAT`, `ROTATION_ANGLE`, `H_MIRROR_EN`, and `ALPHA_PLANE_EN`, and both define `HUBPREQ*_HUBPREQ_STATUS_REG2` fields for self-refresh, p-state allowance, vblank, enable, recovery/flush, and flip-active status.

## Control Flow

There is no runtime control flow in this chunk. There are also no preprocessor conditionals in the requested range.

The only ordering is register-map order:

1. Finish the already-open pipe-1 HUBPREQ block.
2. Define pipe-1 HUBPRET, cursor/DMDATA, and HUBP perfmon masks.
3. Define complete pipe-2 HUBP, HUBPREQ, HUBPRET, cursor/DMDATA, and HUBP perfmon masks.
4. Define pipe-3 HUBP and HUBPREQ masks.
5. Start pipe-3 HUBPRET masks and stop inside its interrupt register.

Runtime sequencing, polling, locking, interrupt handling, and register programming decisions live in the AMD display driver consumers that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver state, or take locks.

The constants indirectly control hardware state when paired with register offsets and used by register helper macros. Relevant hardware state surfaces include:

- Surface layout and fetch setup: pixel format, rotation, mirroring, tiling, viewport, pitch, meta pitch, DCC, TMZ, VMID, surface addresses, meta-surface addresses, and in-use address readback.
- Flip and update state: update locks, flip type, pending delay/min time, GSL, triple buffering, flip interrupt masks/types/clears/status, and stereo sync selection.
- Memory-request timing: blank offsets, prefetch ratios, vblank/flip/nominal PTE/meta/VM timing, per-line delivery, cursor request timing, and ref-clock-to-pixel-clock conversion.
- Virtual memory and memory power: system aperture bounds, L1 TLB control, DPTE/MPTE/meta/PDE memory-power control/status, VM page group sizing, and UCLK p-state force bits.
- Pipeline health and power behavior: no-outstanding-request flags, soft reset, blanking state, VTG selection, timeout and underflow status/clear, self-refresh and p-state allowance status, MALL usage, and sub-viewport MALL activity.
- Cursor and DMDATA: cursor enable/mode/pitch/position/address/hot spot/stereo behavior, cursor memory-power, DMDATA VM timing/status, software data, QoS, and address fields.
- HUBPRET read-line interrupts: read-line windows, vblank/read-line interrupt masks/types/clear/status, and current/snapshot read-line values.
- Performance monitoring: counter event selection, run/stop/restart/interrupt control, counter state, overflow, elapsed counters, accumulated values, and high/low counter reads for `DC_PERFMON8` and `DC_PERFMON9`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` supplies the matching `reg*` register offsets and `_BASE_IDX` macros, such as `regHUBP2_DCSURF_SURFACE_CONFIG`, `regHUBPREQ2_DCSURF_SURFACE_PITCH`, `regHUBP3_DCSURF_SURFACE_CONFIG`, and `regHUBPREQ3_DCSURF_SURFACE_PITCH`.
- DCN 3.6 display code includes this header from `display/dc/resource/dcn36/dcn36_resource.c`, `display/dc/irq/dcn36/irq_service_dcn36.c`, and `display/dmub/src/dmub_dcn36.c`.
- AMD display register helper macros depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern to construct register writes and reads from generated register lists.
- Runtime users also need hardware semantics outside this file: which fields are read-only, write-one-to-clear, latched, double-buffered, reserved, or constrained by sequencing.
- The repeated pipe instances must remain synchronized with the hardware register database and corresponding offset header. This header only describes bit positions inside registers, not register addresses.

## Risks And Invariants

- Boundary risk: the first lines are the tail of `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`; earlier fields such as the register comment and initial shift definitions are before line 9975.
- Boundary risk: the chunk ends at `HUBPRET3_HUBPRET_INTERRUPT__PIPE_READ_LINE1_INT_STATUS__SHIFT`; the corresponding `*_MASK` definitions for this same register start immediately after line 12463.
- The shift/mask pairs are intended to be used together. A field with only a visible shift or only a visible mask at a chunk boundary is incomplete for code generation or verification.
- Pipe 1, pipe 2, and pipe 3 blocks are highly repetitive. Copy or generator mistakes are easy to miss because most differences are instance numbers and register names.
- Some field names themselves include `MASK`, producing macros like `*_INT_MASK_MASK` or `SURFACE_GSL_MASK_MASK`. These are normal generated names and should not be simplified by hand.
- Several fields look like status or clear bits by name, for example `*_STATUS`, `*_CLEAR`, `*_UNDERFLOW_CLEAR`, and `*_INT_STATUS`. The mask header does not encode access type; treating them as ordinary read/write fields without hardware docs or consumer context can create interrupt or status handling bugs.
- Surface address high fields expose only low 16 bits, while VMID fields occupy high nibbles in related readback registers. Consumers must combine low/high/mode fields exactly as expected by the hardware.
- The generated spelling `SURFACE_INUSE_RAED_NO_LATCH` appears in pipe 2 and pipe 3 flip-control fields. It should be treated as an externally generated ABI name unless the hardware database changes.
- Global C macro namespace means incompatible ASIC shift/mask headers should not be included together without guarding against duplicate register-field macro names.

## Unresolved Cross-Chunk References

- The beginning of the pipe-1 HUBPREQ block, including the comment and first fields for `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`, is before this chunk.
- Complete pipe-0 and earlier pipe-1 definitions are outside this range; this chunk cannot prove whether pipe 1 mirrors earlier instances exactly.
- The mask half of `HUBPRET3_HUBPRET_INTERRUPT` and the rest of pipe-3 HUBPRET read-line status/value fields continue after line 12463.
- Pipe-3 cursor/DMDATA and perfmon definitions are not in this chunk; they likely follow the rest of pipe-3 HUBPRET in later lines.
- Register offsets and base indices are in `dcn_3_6_0_offset.h`, not in this shift/mask chunk.
- Actual register access ordering, interrupt source mapping, and field access permissions are defined by consumer code and hardware documentation, not by this macro-only slice.


### chunk_7054e0f901bd_0006 lines 12464-15002

# Chunk Research: chunk_7054e0f901bd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 12464-15002

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the tail of the `HUBPRET3_HUBPRET_INTERRUPT` field masks, then defines the remaining HUBPRET3 read-line fields. It continues through the cursor and HUBP performance monitor fields for DCBUBP3, complete DPP0 blocks for CNVC, cursor conversion, DSCL, CM, DPP top, and DPP perfmon, and then the analogous opening DPP1 CNVC/CNVC_CUR/DSCL/CM fields. The chunk ends in the middle of `CM1_CM_GAMCOR_RAMB_REGION_20_21`: its `__SHIFT` macros are visible, but the corresponding masks are on following lines outside this requested range.

## APIs And Data Defined

- The public surface is 2,113 `#define` constants with names shaped as `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.
- The chunk has 1,051 visible shift definitions and 1,062 visible mask definitions. The imbalance is expected because the chunk begins after the `HUBPRET3_HUBPRET_INTERRUPT` shifts and ends before several `CM1_CM_GAMCOR_RAMB_REGION_20_21` masks.
- `HUBPRET3` fields define pipe vblank/read-line interrupt mask/type/clear/status bits, the current and snapshot read-line values, and read-line/vblank status booleans.
- `CURSOR0_3` fields cover cursor enable/mode/pitch/TMZ, surface address low/high, size, position, hot spot, stereo offsets, destination X offset, cursor memory power control/status, and display metadata (`DMDATA`) address, QoS, update/repeat/size, done/underflow, software control, and software data payload.
- `DC_PERFMON10` and `DC_PERFMON11` expose common DC perf-counter programming fields: event select, counted value select/type, increment mode, hardware stop/control selection, run enable, counter off/restart/interrupt control, counter state selectors, perfmon global enable/clear/start/stop, window and overflow interrupt flags, counter low/high values, and cvalue snapshot fields.
- `CNVC_CFG0` and `CNVC_CFG1` define converter input format and color processing fields: surface pixel format, alpha enable/mode, truncation, dithering, expanded color, format expansion mode, floating-point bias/scale per channel, color keyer color/alpha fields, alpha 2-bit LUT, pre-dealpha, pre-CSC mode and matrix coefficients for normal and B coefficient banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0` and `CNVC_CUR1` define cursor-composition converter fields: cursor color enable, expansion mode, clip mode, mode, monochrome color entries, and floating-point scale/bias.
- `DSCL0` and `DSCL1` define scaler and line-buffer fields: coefficient RAM tap select/data, scaler mode, tap counts, 2-tap settings, manual replication, horizontal/vertical luma and chroma ratios/init phases, black color, update and autocal controls, overscan, OTG blanking, recout and MPC sizes, LB data format, LB memory control/status, vertical counter, DSCL memory power control/status, output buffer control, and OBUF memory power control.
- `CM0` is complete in this range. It defines color-module control, post-CSC matrices, gamut-remap matrices, bias controls, gamma-correction control/LUT access, full RAM A and RAM B gamma-region descriptors for regions 0-33, HDR multiplier, memory power control/status, dealpha, coefficient format, test debug index/data, and DPP CRC values.
- `CM1` is partially visible. It includes control, post-CSC, gamut remap, bias, gamma-correction control/LUT access, complete RAM A region descriptors through 32-33, and RAM B descriptors from start controls through the visible part of region 20-21.
- `DPP_TOP0` defines top-level DPP control, soft reset, CRC control, and host read control fields.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time constants consumed by AMD display code through generated register tables and bitfield helper macros.

The typical consuming flow is:

1. A DCN 3.6.0 source file includes the matching offset and shift/mask headers.
2. Register-table macros identify a register by token-pasting the symbolic register name.
3. Field update helpers combine a value with the `__SHIFT` and `_MASK` constants to clear and set the correct bits in an MMIO register value.
4. The resulting value is written to hardware through display-core MMIO helpers.

Because these macros describe bit layout rather than algorithms, they affect control flow indirectly. A wrong shift or mask can cause later scaler setup, cursor programming, color conversion, gamma programming, memory power control, CRC, or perf-counter logic to branch on or program incorrect hardware state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumer-visible state is hardware MMIO state: HUBPRET3 interrupt/status latches, cursor and DMDATA registers for pipe 3, DPP0/DPP1 converter/scaler/color-module registers, DPP top controls, line-buffer and memory-power controls, and DC performance counter state.
- Many fields are write-control bits (`*_EN`, `*_MODE`, `*_SEL`, `*_CLEAR`, `*_UPDATE`, power-control force/disable fields); others are read/status bits (`*_STATUS`, `*_STATE`, `*_DONE`, `*_UNDERFLOW`, perf counter active/overflow flags).
- Matrix and LUT-related fields encode signed or fixed-point coefficient payloads. Their masks are intentionally wide and often paired within one 32-bit register, for example CSC/gamut coefficient pairs and gamma RAM region offset/segment fields.
- Gamma correction uses two RAM banks (`RAMA` and `RAMB`) with repeated B/G/R channel start, slope, base, end, offset, and region-count fields. Consumer code likely depends on bank symmetry when staging or switching LUT updates.
- Instance prefixes are semantically meaningful: `CNVC_CFG0`/`DSCL0`/`CM0` belong to DPP0, while `CNVC_CFG1`/`DSCL1`/`CM1` belong to DPP1. The identical field layout is not interchangeable without changing the target hardware instance.

## Dependencies

- This header depends on the matching DCN 3.6.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, for register addresses. This chunk supplies field positions and masks only.
- Register access depends on AMD display-core MMIO helpers and generated register-list macros that paste register and field tokens into the names defined here.
- The field constants are coupled to DCN 3.6.0 hardware documentation or generator input. The source database is not present in this chunk, so numeric correctness must be validated against the generated source rather than inferred from neighboring ASICs.
- DPP programming code outside this chunk supplies the values written into CNVC, DSCL, CM, DPP top, cursor, and perfmon fields. This file does not define allowed enum values or value ranges beyond bit width.
- The repeated `DC_PERFMON10` and `DC_PERFMON11` shapes depend on external event-number definitions and perfmon users to interpret `PERFCOUNTER_EVENT_SEL`, cvalue selection, and counter state meanings.

## Risks And Invariants

- Exact macro names are an ABI for token-pasting consumers. Changing prefixes, field names, or suffix conventions breaks compilation or silently selects the wrong field.
- Shift and mask values must agree. A mask with the right field name but the wrong bit range can clear unrelated bits or fail to update the intended field.
- Instance duplication is high risk. DPP0 and DPP1 blocks have near-identical layouts; a copy/regeneration error that mixes `0` and `1` prefixes would compile but target the wrong display pipe.
- Chunk-local completeness checks need boundary awareness. The range starts with `HUBPRET3_HUBPRET_INTERRUPT` masks whose shifts are above line 12464, and ends before `CM1_CM_GAMCOR_RAMB_REGION_20_21` masks at lines 15003-15006.
- Some status/clear fields share registers with control bits. Consumers must preserve unrelated bits during read-modify-write operations, especially interrupt, underflow-clear, update, and memory-power fields.
- Gamma RAM region definitions are repetitive and easy to mis-index. Region pairs encode even and odd regions in different halves of the same register; off-by-one region names can produce visually incorrect gamma ramps without obvious compile-time failure.
- Several full-register masks use `0xFFFFFFFFL`; consumers must still respect whether the underlying field is data, address, coefficient, or counter payload.

## Unresolved Cross-Chunk References

- The `HUBPRET3_HUBPRET_INTERRUPT__*__SHIFT` definitions are before this chunk; only the masks for that register are visible here.
- The masks for `CM1_CM_GAMCOR_RAMB_REGION_20_21` and the later CM1 RAMB regions continue after line 15002.
- The rest of the DCN 3.6.0 shift/mask header contains additional DPP1 CM fields after the visible gamma RAMB section and later hardware blocks not covered by this chunk.
- The matching offset macros and base-index data are outside this chunk, so absolute MMIO addresses cannot be derived from this report alone.
- Consumer code that defines allowed enum values for modes, formats, taps, coefficient formats, perfmon events, and memory-power states is outside this generated header.


### chunk_2f826fd86f21_0007 lines 15003-17543

# Chunk Research: chunk_2f826fd86f21_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 15003-17543

## Scope

This chunk is a generated AMD DCN 3.6.0 register shift/mask header fragment. It contains preprocessor constants only: no C functions, structs, enums, storage, or executable control flow. The visible API is the set of `#define` names for register field shifts (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display code to pack, update, and read hardware register fields.

The chunk contains 2115 `#define` entries and 402 comment/header lines. It starts in the middle of the `CM1_CM_GAMCOR_RAMB_REGION_20_21` field block and ends in the middle of the `CM3_CM_GAMCOR_RAMB_REGION_16_17` field block.

## API Surface

The macro naming convention is consistent across the chunk:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for the field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for the field.
- Register prefixes identify display pipe/instance families, such as `CM1`, `DPP_TOP1`, `DC_PERFMON12`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, `DPP_TOP2`, `DC_PERFMON13`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3`.

The chunk covers these visible register domains:

- Tail of `CM1` color management gamma correction RAM B region metadata, then CM1 HDR multiplier, memory power, dealpha, coefficient format, test/debug, and DPP CRC value registers.
- `DPP_TOP1` control, soft reset, CRC control, and host read rate fields for DPP instance 1.
- `DC_PERFMON12` performance counter and performance monitor control/value fields for DPP instance 1 perf monitoring.
- Full visible `CNVC_CFG2` format conversion controls, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix, coefficient format, pre-degamma, and pre-realpha fields.
- `CNVC_CUR2` cursor0 control/color/FP scale-bias fields.
- `DSCL2` scaler/filter, viewport/output sizing, line buffer, memory power, output buffer, and timing/overscan related fields.
- Large `CM2` color management block including post-CSC matrices, gamut remap matrices, bias, gamma correction LUT control/data, RAMA/RAMB endpoints, offsets, region descriptors, HDR multiplier, memory power, dealpha, coefficient format, test/debug, and CRC values.
- `DPP_TOP2` and `DC_PERFMON13` equivalents for DPP instance 2.
- `CNVC_CFG3`, `CNVC_CUR3`, and `DSCL3` equivalents for DPP instance 3.
- Beginning of `CM3` color management, through part of gamma correction RAMB region descriptors.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by other display driver code. Effective control flow is indirect: callers combine these masks and shifts with register write/read helpers, usually to perform read-modify-write operations, set indexed LUT state, poll update-pending/status fields, or program hardware blocks in a sequence defined outside this header.

Important sequencing implied by field names but not implemented here:

- `*_UPDATE_PENDING` fields appear for CNVC, DSCL, and CM blocks and likely participate in hardware programming synchronization.
- `*_MEM_PWR_CTRL` and `*_MEM_PWR_STATUS` fields imply force/disable/status sequences for gamma correction, DSCL LUT/LB groups, and OBUF memories.
- `*_LUT_INDEX`, `*_LUT_DATA`, and `*_LUT_CONTROL` fields imply indexed gamma LUT programming sequences.
- Perfmon interrupt/status/ack fields imply interrupt clear and counter lifecycle handling outside this file.

## State Represented

The constants describe hardware register state for display pipeline instances rather than software state.

Major state categories visible in this chunk:

- Color management state: post-CSC and gamut-remap coefficient matrices, matrix B variants, bias registers, HDR multiplier, coefficient format selection, dealpha, gamma correction mode, gamma LUT access, RAMA/RAMB region metadata, offsets, start/end base/slope fields, and CM CRC values.
- Converter state: surface pixel format, alpha plane enable, format expansion/conversion/bypass, clamp behavior, channel crossbar, floating-point scale/bias, color key ranges, alpha lookup values, pre-dealpha, pre-CSC, pre-degamma, and pre-realpha.
- Cursor state: cursor enable, expansion, pixel inversion, ROM enable, mode, pixel alpha modulation, update-pending, two cursor color registers, and FP scale/bias.
- Scaler state: coefficient RAM tap select/data, scaler mode, tap counts, 2-tap hardcode/sharp controls, manual replication, horizontal/vertical luma and chroma scale ratios/initial phases, black color, update/autocal state, overscan, OTG blanking, recout/MPC sizes, line-buffer format/memory partitioning/counters, DSCL memory power, and output buffer control/power.
- Top-level DPP state: clock enables/gating disables, soft resets for CNVC/DSCL/CM/OBUF, CRC source/format/stereo/interlace controls, and host read rate control.
- Perfmon state: event selection, counted value mode, run/stop/counter-off behavior, active/status bits, interrupt status/ack bits, high/low value reads, read select fields, and monitor state.

## Dependencies

This header fragment depends on the generated register naming contract shared by AMD display code:

- Matching register address definitions are expected in companion generated headers, commonly `dcn_3_6_0_offset.h` or related address headers. This chunk provides bit positions and masks, not register addresses.
- Consumers likely use AMDGPU/DC register helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming scheme.
- The instance suffixes must line up with per-pipe register address macros from neighboring generated files. For example, `CM2_*` masks are only meaningful when paired with `CM2_*` addresses; `DC_PERFMON13_*` belongs with the corresponding perfmon address block.
- Correct behavior also depends on field value encodings from hardware documentation or generated enum headers; this chunk gives bit ranges but not semantic enum values.

## Risks

- Because this is generated hardware metadata, manual edits are high risk. A one-bit mask or shift error would silently program the wrong hardware field.
- Several masks occupy high bits, including interrupt/status/ack fields and full-width value fields. Callers must use unsigned 32-bit arithmetic and avoid sign-extension assumptions.
- Many register families are repeated across instances with near-identical layouts. Copy/paste or generated-prefix mistakes can compile cleanly while targeting the wrong display pipe.
- The chunk boundaries split two register blocks. Any analysis or tooling that treats the chunk as standalone must account for missing adjacent shift/mask partners.
- `_CURRENT`, `_RD`, `_STATUS`, and `_ACK` fields may have read-only, write-one-to-clear, or hardware-latched behavior, but access semantics are not encoded here.
- Region descriptors for `GAMCOR_RAMA` and `GAMCOR_RAMB` use repeated LUT offset and segment-count fields. Incorrect region counts or offsets can corrupt gamma programming while still matching the mask shape.

## Unresolved Cross-Chunk References

- Lines 15003-15006 are the mask half of `CM1_CM_GAMCOR_RAMB_REGION_20_21`; its comment and `__SHIFT` definitions are before this chunk.
- The earlier `CM1_CM_GAMCOR_RAMB_REGION_0_1` through `18_19` definitions, RAMB start/end/offset definitions, and likely RAMA definitions are outside this chunk and are needed to understand the complete CM1 gamma correction table layout.
- Lines 17540-17543 start `CM3_CM_GAMCOR_RAMB_REGION_16_17` but include only three `__SHIFT` entries. The remaining shift for region 17 segment count and all masks for regions 16 and 17 are in the next chunk.
- The remainder of the `CM3_CM_GAMCOR_RAMB_REGION_*` series after region `16_17`, plus CM3 HDR/memory/dealpha/test/debug/CRC tail registers, are expected after this chunk.
- Register address macros, reset values, access permissions, and enum encodings are outside this file fragment and must be resolved from companion generated headers or hardware documentation.


### chunk_0cb504505637_0008 lines 17544-20060

# Chunk Research: chunk_0cb504505637_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 17544-20060

## Scope

This chunk is a generated-style AMD DCN 3.6.0 register shift/mask header slice. It contains only C preprocessor constants for register bit-field shifts and masks. There are no functions, structs, enums, executable statements, or local data objects.

The chunk starts in the middle of `CM3_CM_GAMCOR_RAMB_REGION_16_17` and ends in the middle of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29`, so both boundary registers are partial in this chunk.

## APIs and Register Surfaces

The exposed API is the macro namespace used by AMDGPU/DCN register access code. Field definitions follow the regular generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups visible in this range:

- CM3 color-management tail: gamma-correction RAM B region descriptors for regions 16-33, HDR multiplier, gamma-correction memory power control/status, dealpha enable/blend control, coefficient format selection, CM test debug index/data, and CM3 DPP CRC R/G/B/A value registers.
- DPP3 top-level controls: DPP clock enables/gating controls, soft resets for CNVC/DSCL/CM/OBUF, DPP CRC control fields, and host read rate control.
- DPP3 performance monitor 14: perf counter control, secondary counter control, state, perfmon control/control2, interrupt/current-value misc fields, current value low, high counter, and low counter fields.
- MPCC0 through MPCC3 blender blocks: top/bottom stream selection, OPP selection, MPCC control bits, sideband/stereo/mode control, update-lock selection, top and bottom gains, movable CM location, background color components, memory power controls, and status fields.
- MPC global configuration: MPC clock controls, broad per-subblock soft reset controls, CRC controls and source selection, perfmon event control, bypass background color, host read control, DPP pending status, pending-status misc, vupdate lock set registers for sets 0-3, CRC results, and DWB0 mux selection.
- MPC performance monitor 15: the MPC-level counterpart to the DPP perfmon group, with perf counter control/state, perfmon control/control2, current-value interrupt misc, and low/high counter value fields.
- MPCC_OGAM0 and MPCC_OGAM1 output-gamma blocks: OGAM control, LUT index/data/control, RAM A and RAM B start/end/slope/base/offset controls for B/G/R channels, RAM A/B region descriptors for regions 0-33, gamut remap coefficient format/mode, and gamut remap coefficient pairs for matrices A and B.
- MPCC_OGAM2 output-gamma block: begins the same OGAM surface as instances 0 and 1, including control, LUT, RAM A regions 0-33, RAM B setup, RAM B regions 0-27, and the first field of RAM B region 28. The remainder of OGAM2 is outside this chunk.

## Control Flow

There is no executable control flow in this header range. The only ordering is textual grouping by generated register comments and `addressBlock` comments.

Runtime control flow is created by downstream C code that includes this header and uses these macros with register helpers. The implicit usage pattern is:

- Select a register field macro pair for a hardware block and instance.
- Shift a value using the `__SHIFT` macro.
- Mask or extract the value using the `_MASK` macro.
- Read, write, or update the actual MMIO register through AMDGPU/DCN register helper code and companion register offset definitions.

Writes to fields that look like reset, lock, power, CRC, LUT, or status/ack controls can have hardware side effects, but those side effects are not implemented in this chunk.

## State Model

This chunk describes hardware register layout rather than software-owned state.

- CM3 state covers gamma-correction RAM B segment layout, HDR multiplier format, memory power state, alpha handling, coefficient encoding, debug index/data access, and CRC readback values.
- DPP3 state covers clock gating, soft reset state, CRC collection configuration, host read pacing, and DPP perf counter/perfmon state.
- MPCC0-3 state covers blend tree routing, OPP association, alpha/mode behavior, sideband/stereo controls, update locking, gain values, movable color-management placement, background color, memory power state, and status.
- MPC global state covers display-pipe reset domains, CRC routing/results, pending update status, vupdate lock masks/sets, host read rate, DWB mux routing, and MPC-level performance monitoring.
- MPCC_OGAM state covers output gamma enable/mode, LUT addressing and write sequencing, RAM A/B piecewise curve descriptors, per-channel start/end/offset parameters, and gamut remap coefficient programming.

Repeated instance prefixes (`MPCC0`-`MPCC3`, `MPCC_OGAM0`-`MPCC_OGAM2`) indicate parallel hardware instances with nearly identical fields. Consumers usually map these macros through generated register tables or token-concatenating helper macros.

## Dependencies

Direct dependencies are preprocessor-level only:

- Register addresses are not present here; consumers need companion generated offset headers for DCN 3.6.0.
- The macro names must stay synchronized with AMDGPU/DCN register helper code that refers to register and field tokens by name.
- Numeric field meanings depend on AMD DCN hardware documentation and generated register specifications. This chunk provides bit positions and masks, not reset values or legal value enums.
- Runtime behavior depends on AMDGPU display code that includes this header and uses helpers such as register read/modify/write macros.

Visible address blocks in this chunk are:

- `dce_dc_dpp3_dispdec_dpp_top_dispdec`
- `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mpc_mpcc0_dispdec`
- `dce_dc_mpc_mpcc1_dispdec`
- `dce_dc_mpc_mpcc2_dispdec`
- `dce_dc_mpc_mpcc3_dispdec`
- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mpc_mpcc_ogam0_dispdec`
- `dce_dc_mpc_mpcc_ogam1_dispdec`
- `dce_dc_mpc_mpcc_ogam2_dispdec`

## Risks and Edge Cases

- The chunk begins after the comment and first shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_16_17`; local analysis only sees the final shift/mask fields for region 17 and masks for regions 16-17.
- The chunk ends after only `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29__MPCC_OGAM_RAMB_EXP_REGION28_LUT_OFFSET__SHIFT`, so the rest of that register and subsequent OGAM2 gamut-remap fields are unresolved here.
- The macros are highly regular and generated. Manual changes can break token-concatenation users even if a replacement value looks numerically valid.
- Many masks describe control fields with direct display hardware impact: soft resets, clock gating, memory power force/disable, update locks, LUT control, CRC controls, and pending/status fields. Downstream misuse can change live display behavior.
- RAM A/B region descriptors encode two regions per register with repeated offsets: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`. Off-by-one table mappings are easy when moving between region pairs.
- Per-channel OGAM registers repeat B/G/R fields with matching masks; copy/paste mistakes can route blue, green, or red channel programming to the wrong register.
- Perfmon fields include event selection, increment/run-enable modes, interrupt enables/status-like state, and counter values. Correct interpretation requires the perfmon programming model outside this header.

## Unresolved Cross-Chunk References

- Earlier `CM3_CM_GAMCOR_RAMB_REGION_*` RAM B regions, RAM A definitions, CM3 register comments, and the beginning of `CM3_CM_GAMCOR_RAMB_REGION_16_17` are in previous chunks.
- Register address definitions for all fields in this range must be resolved from companion DCN 3.6.0 offset headers.
- Runtime users of DPP3, MPC, MPCC, and MPCC_OGAM macros are outside this chunk; this slice does not show how instances are selected or programmed.
- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` continues after line 20060, and OGAM2 regions 30-33 plus OGAM2 gamut remap coefficient format/mode and coefficient matrices are outside this chunk.
- Additional MPCC_OGAM instances, if present after OGAM2, are outside this range and cannot be confirmed from this chunk alone.


### chunk_868a4b24ccc7_0009 lines 20061-22528

# Chunk Research: chunk_868a4b24ccc7_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 20061-22528

## Scope and Role

This chunk is a generated DCN 3.6.0 register shift/mask header segment. It contains no C functions, types, executable statements, or runtime branches. Its API surface is 2,078 preprocessor constants: 1,039 `__SHIFT` definitions and 1,039 `_MASK` definitions for AMD display MPC/MPCC color pipeline registers.

The requested range starts in the middle of the `MPCC_OGAM2` output-gamma RAMB region macros, covers all visible `MPCC_OGAM3`, covers the complete `dce_dc_mpc_mpcc_mcm0_dispdec` address block, and ends at the first macro of `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`. The next chunk is required to finish that final register and the rest of the `MPCC_MCM1` block.

## APIs and Macro Families

The macro API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a register field.
- `<REGISTER>__<FIELD>_MASK`: already-positioned mask for the same field.

Visible macro prefixes and counts:

- `MPCC_OGAM2`: 77 definitions, finishing RAMB regions 28-33 and gamut remap format/mode/coefficient fields.
- `MPCC_OGAM3`: 444 definitions, a full output-gamma instance for MPCC OGAM3.
- `MPCC_MCM0`: 794 definitions, a complete MPCC MCM0 block.
- `MPCC_MCM1`: 763 definitions, most of MPCC MCM1 through the start of 1D LUT RAMB region 32-33.

Major register families in this chunk:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_*`: tail of output gamma RAMB piecewise-linear region descriptors. Each register packs two regions with `LUT_OFFSET` at shifts 0/16 and `NUM_SEGMENTS` at shifts 12/28, using masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- `MPCC_OGAM2_MPC_GAMUT_REMAP_*`: two coefficient banks, A and B, for gamut remap matrix coefficients `C11` through `C34`. Each register carries two 16-bit coefficients.
- `MPCC_OGAM3_MPCC_OGAM_*`: output gamma control, LUT host/index/data/control registers, RAMA/RAMB start/end/slope/base/offset registers, RAMA/RAMB region descriptors for regions 0-33, and gamut remap controls/coefficient banks.
- `MPCC_MCM0_MPCC_MCM_SHAPER_*` and `MPCC_MCM1_MPCC_MCM_SHAPER_*`: shaper LUT controls, channel offsets/scales, 8-bit LUT index, 24-bit LUT data, write enables, RAMA/RAMB start/end controls, and region descriptors for regions 0-33.
- `MPCC_MCM0/1_MPCC_MCM_3DLUT_*`: 3D LUT mode, index, 16-bit-pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale fields.
- `MPCC_MCM0/1_MPCC_MCM_1DLUT_*`: 1D LUT control, LUT index/data/control, RAMA/RAMB start/end/slope/base/offset registers, and region descriptors.
- `MPCC_MCM0_MPCC_MCM_MEM_PWR_CTRL`: memory power force/disable/low-power/state fields for shaper, 3DLUT, and 1DLUT memories. The equivalent `MPCC_MCM1` memory power control is outside this chunk.

## Control Flow

There is no executable control flow in the chunk. The only practical "flow" is compile-time macro expansion by consumers that include this header and request masks/shifts for a named register field.

The direct DCN36 consumer pattern is visible in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`: it includes `dcn_3_6_0_offset.h` and this mask header, then expands `DMUB_DCN35_REGS()` and `DMUB_DCN35_FIELDS()` to populate offset, mask, and shift tables. IRQ and resource code also include this header with the matching offset header.

## State and Data Semantics

This chunk has no mutable software state. It describes hardware state layouts for MPCC color-management blocks:

- OGAM state: output gamma mode/select/PWL-disable fields, current mode/select readback fields, LUT index/data path, RAMA/RAMB PWL regions, per-channel start/end slope/base/offset fields, and gamut remap matrix format/mode/coefficient banks.
- MCM shaper state: shaper LUT mode/current mode, offsets/scales for RGB, LUT index/data/write-selection fields, and RAMA/RAMB region segmentation.
- MCM 3D LUT state: 3DLUT mode/current mode, size, index, RAM selection, write-enable masks, 30-bit enable/data format, read select, normalization factor, and output offset/scale fields.
- MCM 1D LUT state: 1DLUT mode/select/PWL-disable/current fields, LUT host/read/write controls, and RAMA/RAMB PWL region layout matching the OGAM-style LUT region encoding.
- MCM memory power state: only complete for MCM0 in this chunk, with 2-bit force and state fields plus disable/low-power mode bits for shaper, 3DLUT, and 1DLUT memories.

The masks are already shifted into register position and carry `L` suffixes. Consumers must use the matching helper convention; treating masks as unshifted field widths would produce wrong MMIO values.

## Dependencies and Integration Points

The direct dependency is the C preprocessor. This file is not sufficient for register access by itself; it must be paired with DCN36 register offsets, base indices, and register access helpers.

Known integration points in this repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes `dcn_3_6_0_offset.h` and this mask header to initialize DMUB DCN36 register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes the same pair for DCN36 IRQ register handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes the same pair for DCN36 resource construction and register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` provides related MPCC MCM enum values, including 3DLUT size/mode/RAM selection, gamma LUT mode/select, LUT configuration, segment count, color read select, and memory power state values.

## Risks

- This is generated hardware-description data. Manual edits can silently corrupt MMIO field programming; a one-bit shift or mask error may affect unrelated hardware fields.
- The chunk begins and ends on partial register families. `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` is missing its first `LUT_OFFSET__SHIFT` line from this chunk, and `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33` has only its first shift line here.
- Repeated RAMA/RAMB region descriptors are visually repetitive. Generation drift or copy/paste mistakes are hard to spot without scripted comparison against offsets/specs.
- `MPCC_MCM0` and `MPCC_MCM1` are near duplicates but not both complete in this chunk, so local comparison alone cannot validate all instance symmetry.
- Field names such as `*_CURRENT`, `*_MEM_PWR_STATE`, and LUT host/read/write controls imply readback or side-effect-sensitive hardware behavior, but access rules are not encoded in this header.
- The macros are globally named preprocessor symbols. Including conflicting ASIC generation mask headers in the same translation unit can create collisions or wrong field bindings.

## Unresolved Cross-Chunk References

- Previous chunk lines are needed for the start of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` and earlier OGAM2 RAMB/RAMA definitions.
- Next chunk lines are needed for the rest of `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`, the `MPCC_MCM1_MPCC_MCM_MEM_PWR_CTRL` register, and likely subsequent MCM instances.
- Whole-file research should validate this chunk against `dcn_3_6_0_offset.h` to ensure every register family has matching offset/base-index macros.
- Higher-level DCN36 color-management code is needed to determine which of these OGAM/MCM fields are actively programmed versus simply exposed by the generated header.


### chunk_381710279379_0010 lines 22529-25003

# Chunk Research: chunk_381710279379_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 22529-25003

## Scope

This chunk is a generated-style C preprocessor header slice for AMD DCN 3.6 display register field encodings. It contains only `#define` constants for bit shifts and pre-shifted masks; it declares no functions, structs, enums, storage, or executable code. The chunk covers 2,475 source lines and 2,093 macro definitions.

The slice begins in the middle of the `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33` register group, includes full `MPCC_MCM2` and `MPCC_MCM3` multipurpose color-management register blocks, includes the `dce_dc_mpc_mpc_ocsc_dispdec` output mux/denorm/output-CSC block, and ends in the middle of `ABM0_DC_ABM1_HG_MISC_CTRL`.

## API Surface

The public API is the macro namespace consumed by AMDGPU DCN register access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for that field.

Register families visible in this chunk:

- `MPCC_MCM1_*`: tail of 1D LUT RAMB region 32/33 and `MPCC_MCM_MEM_PWR_CTRL` memory power-control fields for shaper, 3D LUT, and 1D LUT memories.
- `MPCC_MCM2_*`: complete address block `dce_dc_mpc_mpcc_mcm2_dispdec`, including shaper setup, shaper LUT host/index/data access, RAM A/B region tables, 3D LUT mode/index/data/read-write controls, 3D LUT output norm/offset/scale fields, 1D LUT controls, 1D LUT RAM A/B region tables, and MCM memory power control.
- `MPCC_MCM3_*`: complete address block `dce_dc_mpc_mpcc_mcm3_dispdec`, mirroring the `MPCC_MCM2` shaper, 3D LUT, 1D LUT, RAM A/B, and memory-power layout for instance 3.
- `MPC_OUT0_*` through `MPC_OUT3_*`: output mux selection, rate-control status/ack/disable/control, flow-control mode/count, denorm clamp controls for R/Cr, G/Y, and B/Cb, plus output CSC mode and coefficient registers.
- `MPC_OUT_CSC_COEF_FORMAT`: per-output coefficient-format selector bits for OCSC0 through OCSC3.
- `ABM0_*`: beginning of address block `dce_dc_opp_abm0_dispdec`, including BL1 PWM ambient/user/target/current/final/minimum duty fields, PWM ABM controls, PWM sample-rate and group-lock fields, ABM enable/bypass, IPCSC coefficient selection, ACE offset/slope and threshold fields, ACE missed-frame status/clear, HGLS read-progress/missed-frame status, and most of `ABM0_DC_ABM1_HG_MISC_CTRL`.

Common field layouts:

- Region-pair tables use two regions per register, with LUT offset fields at bits 0 and 16 and segment-count fields at bits 12 and 28. Typical masks are `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- RGB channel programming is split across repeated `_R`, `_G`, and `_B` register names for offsets, start/end controls, slopes, bases, and scales.
- Two 16-bit values packed into one register commonly use shifts `0x0` and `0x10` with masks `0x0000FFFFL` and `0xFFFF0000L`.
- Lock/update/status bits frequently occupy upper bits such as `0x1c` through `0x1f`, with high-bit masks including `0x10000000L`, `0x20000000L`, `0x40000000L`, and `0x80000000L`.

## Control Flow

There is no runtime control flow in this chunk. The effective control path is compile-time substitution:

1. DCN driver code includes this header through the generated ASIC register include stack.
2. Register helper macros/functions use a field's `__SHIFT` and `_MASK` to compose or decode bitfields.
3. The resulting values are written to or read from MMIO display registers whose offsets are defined outside this `_sh_mask` header.

Hardware programming order is implied by the register groups but not implemented here. For example, the MCM LUT definitions expose host index/data/write-enable controls and RAM A/B selection fields, but the safe sequence for programming shaper, 1D LUT, or 3D LUT memory is handled by consumer code. Similarly, ABM lock/update-pending fields imply double-buffered frame-boundary update behavior, but this header does not enforce any ordering.

## State Model

The header itself stores no C state. It names bitfields that project onto hardware state:

- MPCC MCM color pipeline state: shaper mode/current mode, channel offsets/scales, shaper LUT payload/index/write selection, 3D LUT mode/current mode/size, 3D LUT RAM selection and 30-bit access, output normalization/offset/scale, 1D LUT mode/current mode/select/current select, PWL disable, LUT host/read/write color selection, and RAM A/B region geometry.
- MPCC MCM memory state: force, disable, low-power-mode, and power-state fields for shaper, 3D LUT, and 1D LUT memories for instances 1, 2, and 3 as visible in this chunk.
- MPC output state: mux source selection, rate-control overflow/error acknowledgement, flow-control count, denormalization clamp ranges, output CSC coefficient format, output CSC mode/current mode, and packed matrix coefficients for outputs 0 through 3.
- ABM/PWM state: ambient light level, user backlight level, target/current ABM level, final/minimum PWM duty cycle, automatic ABM/current-level/final-duty update controls, PWM sample-rate counters, and group-2 register lock/update state.
- ABM ACE/HGLS state: ABM enable/bypass, per-channel IPCSC coefficient selection, ACE slopes/offsets/thresholds, ACE lock and update-pending controls, HGLS read-in-progress/missed-frame status and clear bits, histogram configuration, frame-start update selection, and HGLS register locking.

Because these fields are backed by display-engine registers, the mutable state lives in hardware. The macros are symbolic constants used by driver code to access that hardware state consistently.

## Dependencies

Direct compile-time dependencies are minimal: this chunk depends only on the C preprocessor and on consumers using the exact generated macro names. The important semantic dependencies are outside the chunk:

- Corresponding register-address headers define the actual MMIO offsets for the register names used here.
- DCN register helper macros/functions pair these `__SHIFT` and `_MASK` definitions when building register values.
- MPC/MPCC/MCM color-management code depends on the MPCC MCM shaper, 1D LUT, 3D LUT, and memory-power field names.
- MPC output and output-CSC programming code depends on the `MPC_OUT*` mux, denorm, coefficient-format, mode, and matrix coefficient fields.
- ABM implementation code depends on the `ABM0_*` PWM, ACE, HGLS, lock, missed-frame, and histogram-control fields.
- Hardware register-generation data or AMD display documentation is the source of truth for whether repeated instance layouts are intentionally identical.

No Linux kernel functions, local C symbols, standard-library functions, or runtime helper APIs are invoked directly by this chunk.

## Risks

- Boundary incompleteness: line 22529 starts after the first shift for `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`, and line 25003 ends before the final masks for `ABM0_DC_ABM1_HG_MISC_CTRL`. Adjacent chunks are required for complete per-register macro groups.
- Generated repetition risk: `MPCC_MCM2` and `MPCC_MCM3` contain large repeated layouts, and `MPC_OUT0` through `MPC_OUT3` repeat output programming fields. A single incorrect generated mask or shift can silently misprogram one hardware instance while the surrounding text appears regular.
- Register-pair packing risk: many registers pack two fields into one 32-bit value. Consumers must combine `_MASK` clearing with the matching `__SHIFT`; using an unshifted width mask or mismatched instance/channel macro would corrupt neighboring fields.
- High-bit signedness risk: masks use an `L` suffix and include high-bit values such as `0x80000000L` and full-width-style masks elsewhere in the file. Consumer expressions should use unsigned register types to avoid signed conversion surprises.
- Synchronization risk: fields named `*_REG_LOCK`, `*_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_READBACK_DB_REG_VALUE_EN`, and missed-frame clear bits imply hardware double-buffering and frame-boundary synchronization. This chunk exposes the bits but not the sequencing required to avoid stale reads, missed updates, or frame-timing races.
- Naming consistency risk: some ABM0 PWM fields refer to `ABM1_HGLS_REG_LOCK` within an `ABM0_*` register name. That may be an intentional hardware field name inherited from the block design, but downstream code must use the generated spelling exactly.

## Unresolved Cross-Chunk References

- Previous chunk must provide the missing leading field/comment context for `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`, especially the region 32 LUT-offset shift before line 22529 and the earlier `MPCC_MCM1` shaper/3D LUT/1D LUT context.
- Next chunk must provide `ABM0_DC_ABM1_HG_MISC_CTRL__ABM1_DBUF_HGLS_REG_UPDATE_PENDING_MASK`, `ABM0_DC_ABM1_HG_MISC_CTRL__ABM1_HGLS_REG_LOCK_MASK`, and the rest of the `ABM0` luma/statistics/histogram/backlight block after line 25003.
- Whole-file analysis should correlate these field encodings with the corresponding address-definition header because this chunk contains masks/shifts but not register offsets.
- Consumer behavior for programming MPCC MCM LUT RAMs, MPC output CSC/denorm, and ABM PWM/ACE/HGLS update sequencing is not visible in this header and must be resolved in DCN implementation source files.


### chunk_a58ebfe73a2d_0011 lines 25004-27625

# Chunk Research: chunk_a58ebfe73a2d_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 25004-27625

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks, not executable code. The visible range contains 2,101 `#define` lines across 34 visible address-block markers and 419 register comment markers.

The range starts in the middle of `ABM0_DC_ABM1_HG_MISC_CTRL`, after that register's shift definitions and first masks, then covers the rest of ABM0 adaptive backlight histogram/luma state. It continues through complete ABM1, ABM2, and ABM3 display backlight/histogram/luma blocks, OPP display generator/pixel formatter/buffer/pipe CRC blocks for instances 0-3, DSCRM forwarding blocks, OPP top clock control, a DC perfmon block, ODM0-ODM3 OPTC input blocks, and the beginning of OTG0 timing. It ends in the middle of `OTG0_OTG_TRIGA_CNTL`, after `OTG_TRIGA_SOURCE_SELECT_MASK`; the remaining masks for that register are outside this chunk.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants encode bit positions and masks for MMIO register fields. They are paired with offset macros from the matching `dcn_3_6_0_offset.h` header by AMD display register-table and update macros.
- ABM-related definitions include PWM ambient/user/target/current/final/minimum level fields, ABM enable and automatic update controls, grouped register locks, ACE coefficient/threshold controls, HGLS read-progress flags, histogram/luma statistics, sample-rate counters, histogram result registers 1-24, and master locks.
- OPP definitions cover DPG ramp/test-pattern controls, dimensions and color fields, OPP pipe CRC result registers, FMT clamp/dynamic expansion/control/bit-depth/dither seed/map420/422 fields, OPPBUF memory and 3D parameters, OPP pipe enable/status fields, and OPP pipe CRC control/mask fields.
- DSCRM definitions expose DSC forward configuration fields for instances 0-3.
- `OPP_TOP_CLK_CONTROL` exposes clock gate/enable/on/status style fields for OPP top-level clocking.
- `DC_PERFMON16_*` definitions expose counter enable/reset/start/stop/clear controls, counter source selectors, state, value-mask, threshold, occurrence/clear/ack/mask flags, mode, and low/high counter values.
- ODM0-ODM3 `OPTC_*` definitions expose soft reset, underflow interrupt/status/clear/current flags, double-buffer pending, segment source selection, data format and DSC mode, DSC bytes per pixel, segment/slice width, input clock controls, memory selection/status, spare register bits, and underflow threshold fields.
- OTG0 definitions visible here expose horizontal and vertical total/blank/sync timing fields, sync polarity/mode controls, dynamic refresh/vtotal event controls, vtotal interrupt flags, nominal vsync interrupt clear, and the initial part of trigger A control.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time metadata consumed by display driver code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. DCN 3.6.0 code includes this header with the matching offset header.
2. Register-list macros paste a register and field name into `*_SHIFT` and `*_MASK` macro names.
3. MMIO helper macros use the mask and shift to compose field values, extract readback fields, or perform read-modify-write updates.
4. Hardware state changes happen only when external C code uses these constants against the corresponding register offsets.

Because this file is data-only, this chunk influences behavior indirectly. Incorrect masks or shifts would make otherwise valid control paths program the wrong bitfields for backlight, histogram collection, output pixel formatting, DSC forwarding, ODM routing, perf counters, or OTG timing.

## State And Data Effects

- The chunk itself has no mutable state, functions, storage duration objects, or side effects.
- The constants describe hardware state fields for several display pipeline components.
- ABM state includes backlight PWM levels, automatic brightness controls, lock/update-pending bits, ambient/user/target/current/final duty-cycle data, luma statistics, histogram bins/results, and sampled-frame counters.
- OPP/FMT/DPG/OPPBUF state includes test pattern generation, output formatting, clamp and dithering controls, CRC controls/results, output pipe enable/status, buffer configuration, 3D formatting parameters, and clocking status.
- DSCRM and ODM state includes DSC forwarding, segment routing, DSC data formatting, input clock enable/status, memory selection/status, and underflow status/interrupt handling.
- OTG0 state visible here includes timing totals and blank/sync windows, vertical-total min/max/mid behavior used for dynamic refresh, interrupt status/clear bits, and trigger-A source/polarity/status configuration.

## Dependencies

- This header depends on C preprocessor inclusion only; it has no direct `#include` or type dependency in this chunk.
- It is intended to be used with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, which supplies the corresponding register offsets.
- Consumers are AMDGPU DCN display code that builds register tables and calls register access helpers for ABM, OPP, FMT, OPPBUF, OPP pipe CRC, DSCRM, OPP top clock, DC perfmon, ODM/OPTC, and OTG programming.
- The numeric field contracts depend on the ASIC register specification or generator that produced `dcn_3_6_0_sh_mask.h`; that generator/source database is not visible in this chunk.
- Token-pasting consumers depend on exact macro spelling, including instance prefixes such as `ABM1`, `DPG2`, `FMT3`, `ODM0`, and `OTG0`, and field suffixes such as `__SHIFT` and `_MASK`.

## Risks And Invariants

- The main invariant is exact hardware register-map fidelity. A one-bit error in a shift or mask can silently program or read the wrong hardware field.
- Shift/mask pairs must remain consistent. For example, multi-bit fields such as frame counts, segment selectors, FMT bit-depth controls, ODM segment source selectors, and OTG timing values require masks that align with their shift positions.
- Instance-numbered blocks are intentionally repetitive. ABM1-ABM3, DPG/FMT/OPPBUF/OPP pipe/CRC instances 0-3, DSCRM0-3, and ODM0-3 share common field layouts but must keep distinct register prefixes.
- Full-width masks such as `0xFFFFFFFFL` are valid for result, spare, counter, or value fields and should not be treated as suspicious just because they cover the whole register.
- Lock, update-pending, clear, ack, and interrupt-mask fields often occupy high bits. Consumers may depend on write-one-to-clear or double-buffer behavior defined by hardware, so mechanical renaming or field merging is risky.
- This requested range is not standalone: it starts and ends mid-register. Any chunk-local validation must account for missing companion shift/mask definitions at both boundaries.
- The file appears generated. Manual edits risk drifting from the authoritative ASIC register source and can break many token-pasting register tables at compile time.

## Unresolved Cross-Chunk References

- Lines before 25004 contain the beginning of `ABM0_DC_ABM1_HG_MISC_CTRL`, including its comment, shift definitions, and earlier masks. This chunk only includes the final two masks for that register.
- Lines after 27625 contain the remaining masks for `OTG0_OTG_TRIGA_CNTL`, followed by `OTG0_OTG_TRIGA_MANUAL_TRIG`, `OTG0_OTG_TRIGB_CNTL`, and the rest of the OTG0 register field definitions.
- The matching offset definitions in `dcn_3_6_0_offset.h` are outside this chunk, so absolute MMIO register addresses cannot be derived here.
- The consuming C files and register table macros are outside this range; this chunk does not show which fields are actively used by the driver for DCN 3.6.0.
- Hardware semantics such as reset values, read-only versus write-only fields, write-one-to-clear behavior, and timing constraints are not encoded in these shift/mask macros and must be resolved from adjacent driver code or the ASIC register specification.


### chunk_a4b1672afd95_0012 lines 27626-30099

# Chunk Research: chunk_a4b1672afd95_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 27626-30099

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 register field shift/mask header. It contains C preprocessor constants for OPTC/OTG timing-generator register bitfields, mostly for OTG0, OTG1, and OTG2, plus the opening few OTG3 timing fields.

The range is data-only. It has no structs, enums, functions, inline helpers, or executable statements. It starts inside the `OTG0_OTG_TRIGA_CNTL` field block, after several `OTG_TRIGA_*__SHIFT` definitions and the first `OTG_TRIGA_SOURCE_SELECT_MASK` line have already appeared. It then completes the remainder of the OTG0 block, covers full repeated `dce_dc_optc_otg1_dispdec` and `dce_dc_optc_otg2_dispdec` address blocks, and ends after the two visible `OTG3_OTG_H_SYNC_A` shift definitions.

## APIs And Data Defined

- The public surface is generated `#define` constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `*_SHIFT` values provide the low bit position of a field inside a 32-bit MMIO register.
- `*_MASK` values provide the bit mask for extracting or updating the field.
- This chunk contains 2,135 visible `#define` directives: 1,063 shift macros and 1,072 mask macros across 331 visible register names.
- Visible macro distribution by OTG instance is 651 `OTG0_*` defines, 738 `OTG1_*` defines, 738 `OTG2_*` defines, and 8 `OTG3_*` defines. The lower OTG0 count is expected because the chunk begins mid-OTG0 block; the small OTG3 count is expected because the chunk ends at the start of OTG3.

Major visible register families include:

- OTG trigger and manual trigger controls: `OTG_TRIGA_CNTL`, `OTG_TRIGB_CNTL`, and `OTG_TRIG*_MANUAL_TRIG` fields for source selection, pipe selection, polarity, edge detection, frequency, delay, occurred status, clear bits, and manual trigger bits.
- Timing generator enable/control/status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_STATUS`, position/count registers, frame/VF/HV counters, force-count-now controls, vertical sync force controls, and count reset/count-control fields.
- Horizontal and vertical timing fields for OTG1 and OTG2: totals, blank start/end, sync start/end, sync polarity/mode, timing division controls, and variable vertical total controls.
- Interlace, stereo, 3D, DLPC, snapshot, and pixel readback fields, including current/next field state, stereo eye state, stereo sync output, snapshot position/frame, and readback color components.
- Interrupt fields: generic `OTG_INTERRUPT_CONTROL`, vertical interrupt 0/1/2 positions and enables, global sync status events, VSTARTUP/VUPDATE/VREADY status and clear bits, no-lock update status, and DRR timing interrupt status.
- CRC support: CRC enable/control/select fields, per-window X/Y ranges, CRC data fields for channels 0-3, signature masks, control masks, and readback window fields.
- Static-screen, global swap lock/update lock, double-buffer, global control, GSL windows, VUPDATE keepout, and master update lock fields.
- Dynamic refresh rate and DSC-related fields: DRR range/change/trigger/control registers, M constant DTO phase/modulo, request control, DSC start position, pipe update pending status, and spare registers.

## Control Flow

There is no runtime control flow in this header chunk. The constants are consumed by macro expansion in AMD display code.

The typical consuming flow is:

1. DCN 3.6 code includes `dcn_3_6_0_offset.h` and this matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros use `SF(register, field, __SHIFT)` or `SF(register, field, _MASK)` to paste generated names from this header.
3. The pasted constants initialize field metadata tables such as `struct dcn_optc_shift` and `struct dcn_optc_mask`, or DMUB register masks/shifts.
4. Runtime helpers use those tables in `REG_GET`, `REG_SET`, `REG_UPDATE`, `FD_SHIFT`, and `FD_MASK` style accessors to read, extract, compose, and write MMIO register fields.

This chunk therefore changes behavior indirectly. A wrong shift or mask can make otherwise-correct register access read the wrong status bit, write the wrong control field, fail to clear an interrupt, program the wrong timing count, or corrupt neighboring fields in an OTG register.

## State And Data Effects

- The chunk itself has no mutable state and performs no MMIO reads or writes.
- Its constants become compile-time data used to manipulate hardware state in OTG/OPTC timing generator instances.
- Hardware state affected through consumers includes trigger routing, timing generator master enable, h/v timing, vertical totals and DRR, update locking, global swap lock, GSL timing windows, vertical interrupt delivery, CRC capture, stereo/interlace/3D state, clock gating/status, DSC start timing, and pipe update pending status.
- Status fields and write-one/clear-style fields share the same generated form as ordinary control fields, so consumers must know from the register semantics whether a field is read-only, write-clear, or programmable.
- The repeated OTG0/OTG1/OTG2 shape encodes instance-specific hardware state. The field layouts are mostly identical across instances, but the instance prefix is still part of the API used by token-pasting register table macros.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and builds DCN 3.6 resource register tables. Its `OPTC_COMMON_MASK_SH_LIST_DCN3_6(__SHIFT)` and `OPTC_COMMON_MASK_SH_LIST_DCN3_6(_MASK)` initializers depend on matching macros in this file.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and initializes DMUB mask/shift tables with `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header with the matching offset header for DCN 3.6 interrupt source setup.
- The paired address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk only supplies bitfield positions and masks, not register offsets.
- OPTC/OTG field consumers are primarily in the shared timing-generator implementation and headers under `sources/linux/drivers/gpu/drm/amd/display/dc/optc/`, especially the DCN 3.x OPTC register-list patterns that reference many `OTG0_*` field names.
- Low-level register manipulation depends on AMD display register helper macros from `reg_helper.h` and related MMIO helper code; those helpers interpret these masks and shifts.

## Risks And Invariants

- Exact numeric fidelity is the core invariant. A one-bit shift or mask error can preserve compilation while silently programming the wrong hardware bits.
- Each usable field normally requires a matching shift/mask pair. This requested range intentionally violates that locally at both boundaries: it begins after several `OTG0_OTG_TRIGA_CNTL` shift definitions and after `OTG_TRIGA_SOURCE_SELECT_MASK`, and it ends before the `OTG3_OTG_H_SYNC_A` masks.
- Token-pasting consumers depend on exact generated names. Renaming `OTG_DRR_CONTOL2` to the correctly spelled `CONTROL2`, changing `OTG_TRIGA`/`OTG_TRIGB`, or altering instance prefixes would break or misdirect consumers even if the numeric constants were unchanged.
- The same field layout is repeated across OTG instances. Copy/paste or generator drift between `OTG0`, `OTG1`, and `OTG2` could compile but make one timing generator behave differently from the others.
- Not all field semantics can be inferred from names. Fields named `CLEAR`, `ACK`, `EVENT_CLEAR`, `INT_STATUS`, and `OCCURRED` likely have side-effect or status semantics in hardware; generic read/modify/write use must preserve neighboring bits and respect hardware clearing rules.
- Masks with wide ranges such as `0xFFFFFFFFL`, `0x7FFF0000L`, and `0x80000000L` must remain 32-bit-register masks. Width/sign assumptions in consumers should not reinterpret the trailing `L` constants as signed field values.
- This is a generated ASIC contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 27626 contain the start of `OTG0_OTG_TRIGA_CNTL`, including its register comment, all visible shift definitions, and `OTG_TRIGA_SOURCE_SELECT_MASK`. Full local pairing for that register requires the previous chunk.
- Lines after 30099 contain the missing `OTG3_OTG_H_SYNC_A` masks and the rest of the `dce_dc_optc_otg3_dispdec` block. The OTG3 section is only opened here.
- The beginning of the full header, include guard, earlier DCN register families, and any generator metadata are outside this chunk.
- The matching offset header is outside this chunk, so absolute MMIO addresses for these field masks cannot be resolved here.
- Runtime field usage is outside this chunk in DCN 3.6 resource, IRQ, DMUB, OPTC/timing-generator, CRC, DRR, and update-lock code. This report can identify the available bitfield constants but cannot prove every field is consumed.


### chunk_94b43a77fded_0013 lines 30100-32593

# Chunk Research: chunk_94b43a77fded_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 30100-32593

## Scope

This chunk is a generated-style hardware register bitfield header segment. It defines C preprocessor macros for DCN 3.6.0 register field shifts and masks, primarily for OTG3 timing/output control, OTG CRC readback blocks, OPTC misc/performance monitor fields, HPD0-HPD4 hotplug fields, DP0 DisplayPort fields, and the beginning of DIG0 front-end fields. There are no functions, structs, enums, or executable statements in the chunk.

The API surface is the set of `#define` names ending in `__SHIFT` and `_MASK`. Driver code elsewhere is expected to combine these with companion register address definitions and MMIO helper macros.

## APIs And Register Groups

- `OTG3_*` macros dominate lines 30100-30943. They describe timing generator and output pipeline fields for horizontal/vertical sync, vertical total min/max/mid, DRR, trigger A/B, force-count-now, stereo, interlace, pixel readback, status counters, snapshots, interrupts, update locks, double-buffering, CRC windows/data, static screen detection, 3D structure, global sync lock, master update lock, GSL windows, vupdate keepout, global control, M constant DTO, request mode, DSC start position, pipe update status, and spare register.
- `OTG_CRC320_*` through `OTG_CRC323_*` lines 30944-31159 expose four CRC320/321/322/323 address blocks. Each block has 32-bit CRC data fields for CRC0-CRC3 color channels, with CRC0 also including `DATA_AES`.
- `GSL_SOURCE_SELECT`, `OPTC_DLPC_CONTROL`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER` lines 31160-31241 cover OPTC misc selection, display logic power control, clock gating/status, ODM memory power control and status.
- `DC_PERFMON17_*` lines 31242-31379 define a DC performance monitor instance with counter control, counter-state, perfmon control, interrupt configuration, counter high/low, and compare-value fields.
- `HPD0_*` through `HPD4_*` lines 31380-31619 define hot-plug-detect interrupt status/control, HPD control, fast train control, and toggle filter fields for five HPD instances.
- `DP0_*` lines 31620-32551 define the DisplayPort link-encoder block for DP0. Covered areas include link status, pixel format, MSA colorimetry/misc/timing, video stream enable/status, steer FIFO overflow protocol, DPHY/FEC/scrambler/training/CRC/PRBS controls, secondary data packet controls, audio M/N readback, timestamp, MSE/SAT, HBR2 pattern, CP encryption placeholder, MSO/DSC controls, secondary metadata and GSP8-GSP11 controls, ALPM/auxless ALPM controls, double-buffer status, and stream/link symbol counters.
- `DIG0_*` begins at line 32552. This chunk includes `DIG0_DIG_FE_CNTL`, `DIG0_DIG_FE_CLK_CNTL`, `DIG0_DIG_FE_EN_CNTL`, and the first fields of `DIG0_DIG_OUTPUT_CRC_CNTL`.

## Control Flow And Protocols

The chunk has no software control flow, but the register fields encode hardware sequencing protocols:

- OTG3 timing control exposes the usual programming flow: write timing and sync fields, select vertical-total min/max/mid behavior, enable or disable master output through `OTG3_OTG_CONTROL__OTG_MASTER_EN`, and observe status through `OTG3_OTG_STATUS*`, frame counters, and pipe update pending bits.
- Interrupt/status fields use repeated hardware handshakes: event/interrupt status, mask/type, and ack/clear bits appear in `OTG3_OTG_V_TOTAL_INT_STATUS`, `OTG3_OTG_INTERRUPT_CONTROL`, `OTG3_OTG_GLOBAL_SYNC_STATUS`, `OTG3_OTG_DRR_TIMING_INT_STATUS`, HPD interrupt registers, DP steer FIFO, DP video interrupt, DP DPHY CRC status, and ALPM wakeup interrupt fields.
- Double-buffer and update-lock sequencing is visible in OTG3 `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL*`, `VUPDATE_KEEPOUT`, `PIPE_UPDATE_STATUS`, DP0 `DP_DB_CNTL`, and GSP enable DB status fields. Consumers need to observe pending/taken/status bits before assuming an update reached hardware.
- DP0 link bring-up is represented by link training status, lane count, pixel format, video stream enable/status, M/N generation, DPHY training pattern/scrambler/FEC fields, and stream/link symbol counters. Secondary packet sending uses enable/send/pending/active/deadline-missed fields.
- HPD instances expose interrupt event handling and filter timing: status bits report plug/unplug/rx events, control bits mask/ack them, and fast-train/toggle filter fields tune detection timing.

## State

State represented by this chunk is hardware state, not C-owned memory. Notable state categories:

- Timing state: OTG3 horizontal/vertical sync, blanking, vtotal, frame/vcount/hcount counters, DRR ranges, trigger windows, stereo/interlace state, GSL windows, and DSC start position.
- Update state: OTG update locks, double-buffer pending/taken bits, master update locks, global update lock state, and vupdate keepout status.
- Interrupt state: OTG, HPD, DP video, DP DPHY CRC, GSL/global sync, DRR, and ALPM event occurrence/status/clear fields.
- CRC/readback state: OTG CRC windows and data, CRC320-323 data registers, DP DPHY CRC results, DIG output CRC control beginning, and pixel-data readback fields.
- Link/transport state: DP0 link training completion/status, DPHY FEC/scrambler/training/PRBS state, secondary packet state, MSE SAT state, ALPM state, symbol counters, and GSP send state.
- Power/clock state: OPTC clock control/status and ODM memory power control/status fields.

## Dependencies

- These definitions depend on matching register-address macros from the same generated DCN 3.6.0 ASIC register set. A `*_MASK` or `__SHIFT` macro alone does not identify an MMIO address.
- Consumers must use field names exactly as generated. Typos or historical names become ABI-like dependencies; for example `OTG3_OTG_DRR_CONTOL2` is spelled `CONTOL2` in this chunk and must be referenced that way if the generated register is used.
- The chunk assumes the AMD display driver bitfield helper convention where a field value is shifted by `__SHIFT` and masked by `_MASK`, or helper macros derive the same from the generated names.
- DP0, HPD, OTG3, OPTC, and DIG0 blocks are pipeline/instance-specific. Cross-instance code must map these names to the correct pipe/link/hpd instance rather than treating them as generic fields.

## Risks

- The chunk begins mid-register: only `OTG3_OTG_H_SYNC_A` mask macros are visible at lines 30100-30101; its comment and shift macros are outside this line range. A merged report must not infer the whole register solely from this chunk.
- The chunk ends mid-register: `DIG0_DIG_OUTPUT_CRC_CNTL` includes shifts and two masks through line 32593, but the visible `DIG_OUTPUT_CRC_DATA_SEL` field lacks its mask in this chunk.
- This file is generated hardware ABI data. Manual edits to masks, shifts, spelling, or instance prefixes can silently break register programming while still compiling.
- Many one-bit fields are named `*_MASK`, `*_ACK`, `*_CLEAR`, `*_STATUS`, or `*_PENDING`; using write-one-to-clear fields as ordinary read/write state is a likely integration bug if consumer code does not follow hardware semantics.
- Several fields are full-width `0xFFFFFFFFL` masks. Consumers must preserve unsigned width and avoid sign-extension or narrowing issues when building values.
- Repeated register templates across OTG, HPD, GSP, CRC, and DP blocks make copy/paste mistakes easy, especially mixing instance prefixes such as `OTG3`, `DP0`, `HPD4`, or `DIG0`.

## Unresolved Cross-Chunk References

- `OTG3_OTG_H_SYNC_A` is split at the chunk start; shifts and register comment are expected just before line 30100.
- `DIG0_DIG_OUTPUT_CRC_CNTL__DIG_OUTPUT_CRC_DATA_SEL_MASK` and any following DIG0 fields are expected after line 32593.
- DP0 GSP enable DB status references pending bits for `DP_SEC_GSP0` through `DP_SEC_GSP11`, but this chunk only includes explicit GSP control registers for GSP8-GSP11. GSP0-GSP7 control definitions must be resolved in adjacent chunks.
- This chunk includes HPD0-HPD4 but no HPD5 block. Whether that is absent by design or located elsewhere must be resolved outside this chunk.
- The chunk contains per-instance blocks (`OTG3`, `DP0`, `DIG0`, `HPD0-4`) whose companion address offsets and parallel instance definitions are outside this report's scope.


### chunk_fa149f329dd3_0014 lines 32594-34999

# Chunk Research: chunk_fa149f329dd3_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 32594-34999

## Scope

This chunk is a generated AMD DCN 3.6.0 register shift/mask header slice. It contains C preprocessor constants for DIG/HDMI/TMDS/DP bitfields, not executable driver logic.

The range starts at the last mask macro for `DIG0_DIG_OUTPUT_CRC_CNTL`, then completes most of the `DIG0` HDMI/TMDS backend field definitions, covers the full visible `DP1` DisplayPort field block, covers most of `DIG1`, and begins the `DP2` DisplayPort block through the first two `DP2_DP_DPHY_FAST_TRAINING_STATUS` shift definitions. The chunk is not a standalone syntactic or semantic unit because both boundaries split register groups.

## APIs And Data Defined

- Public API surface is 2,169 `#define` macros using the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,085 shift definitions and 1,084 mask definitions. The one-count mismatch is caused by the chunk ending before the `DP2_DP_DPHY_FAST_TRAINING_STATUS` mask macros.
- Register comments identify 231 register groups or address-block markers in this range.
- `DIG0_*` fields describe digital output front/back-end, HDMI, AFMT audio clock, TMDS, FIFO, CRC, test pattern, generic packet, ACR, DB, and metadata controls. This chunk starts after the `DIG0_DIG_OUTPUT_CRC_CNTL` shift and earlier mask fields, so that first group is only partially visible.
- `DP1_*` fields cover a full DisplayPort instance for link status/configuration, pixel format, MSA timing and colorimetry, video stream enable/status, steer FIFO, DPHY training/scrambler/CRC/PRBS/8b10b/FEC/fast-training controls, secondary-data packet controls, MSE/MST slot-allocation tables, MSO controls, DSC mode, metadata transmission, ALPM/auxless ALPM controls, GSP8-GSP11 controls, DB state, and stream/link symbol counters.
- `DIG1_*` mirrors the visible `DIG0` family for digital output instance 1, including FE/BE clock and enable controls, output CRC, test pattern, FIFO, HDMI packet and metadata controls, ACR, AFMT, TMDS sync/control/data-balance generation, and a `DIG1_DIG_VERSION` field. `DIG1_DIG_DEBUG` appears only as a comment with no visible field macros in this chunk.
- `DP2_*` begins the DisplayPort instance 2 block and mirrors the early `DP1` DPHY/link/video fields through `DP2_DP_DPHY_FAST_TRAINING_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata used by AMD display code when building MMIO read/write/update operations.

The typical consuming flow is:

1. DCN 3.6 code includes `dcn_3_6_0_offset.h` for register offsets and this header for field shifts/masks.
2. Register table macros or field update helpers token-paste register and field names to obtain the matching `__SHIFT` and `_MASK` constants.
3. Callers use those constants to pack, mask, read, or update hardware register fields through display MMIO helpers.

This chunk affects runtime behavior indirectly. Incorrect field positions or masks can cause consumers to enable the wrong HDMI packet bit, misprogram DP link training/FEC/scrambling, acknowledge the wrong interrupt/status bit, set the wrong line number, or corrupt MST/MSO/GSP/ALPM configuration.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time hardware state layout for DCN 3.6.0 DIO display output blocks.
- State affected by consumers includes HDMI metadata and generic packet scheduling, audio clock regeneration values, AVMUTE/general-control packet state, double-buffer pending/taken bits, TMDS control character/test pattern/DC-balance state, DIG FE/BE clock and enable state, DP video-stream enable/status, DP DPHY training/FEC/scrambler/CRC/PRBS state, DP secondary packet/GSP state, MST slot allocation, MSO secondary stream packet enables, DSC mode, DP metadata packets, ALPM low-power transitions, and stream/link symbol counters.
- The repeated `DIG0`/`DIG1` and `DP1`/`DP2` patterns are instance-specific compile-time data; identical field names and masks across instances are expected, but the prefix selects which hardware instance a consumer targets.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` include this DCN 3.6.0 mask header together with `dcn_3_6_0_offset.h`.
- The matching offset header supplies `mm...` register addresses. This chunk supplies only field masks and shifts.
- Consumers depend on AMD display register helper macros that combine offsets, masks, and shifts for read/modify/write operations. The helper definitions and the code paths choosing field values are outside this chunk.
- Semantics are tied to the generated ASIC register database for DCN 3.6.0. Neighbor ASIC headers contain similar names but are not interchangeable contracts.

## Risks And Invariants

- Exact generated values are the core invariant. A one-bit shift or mask error can compile cleanly while programming an unrelated hardware field.
- Shift/mask pairs must stay aligned. Most fields in this chunk appear as a `__SHIFT` macro followed by a corresponding `_MASK` macro; split chunk boundaries create apparent mismatches that are not necessarily real file-level defects.
- Token-pasted macro names are API. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break consumers even when numeric values are unchanged.
- Repeated instance blocks must remain instance-consistent. Copying `DIG0` values into `DIG1` with the wrong prefix, or mixing `DP1` and `DP2` names, would direct updates to the wrong register instance.
- Some field names include `MASK` as part of the hardware field, producing macro names such as `..._MASK_MASK`. These are intentional generated names and should not be normalized away.
- Status/ack/pending bits in DP, HDMI DB, GSP, ALPM, and CRC groups are easy to confuse because adjacent bits often mean different actions. Consumers may rely on write-one-clear or hardware-latched semantics not visible in this header.
- This is generated header data. Manual edits risk divergence from the ASIC source database and from related offset headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the beginning of `DIG0_DIG_OUTPUT_CRC_CNTL`, including `DIG_OUTPUT_CRC_EN`, `DIG_OUTPUT_CRC_LINK_SEL`, and `DIG_OUTPUT_CRC_DATA_SEL` shifts plus the first two masks. This chunk only includes `DIG_OUTPUT_CRC_DATA_SEL_MASK`.
- Lines after this chunk complete `DP2_DP_DPHY_FAST_TRAINING_STATUS` with `COMPLETE_MASK` and `COMPLETE_ACK` shifts and all status masks, then continue the remaining `DP2` secondary-data, MSE/MSO, metadata, ALPM, GSP, and counter groups.
- Offset definitions for all visible registers are in `dcn_3_6_0_offset.h`, outside this chunk.
- The code that assigns values to these fields and sequences programming of HDMI, TMDS, DP link training, MST/MSO, DSC, metadata, and ALPM is outside this generated header.
- The ASIC register generator and source database are not visible here, so the authoritative reason for gaps such as the comment-only `DIG1_DIG_DEBUG` marker cannot be determined from this chunk alone.


### chunk_fcc7fd2944a8_0015 lines 35000-37396

# Chunk Research: chunk_fcc7fd2944a8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 35000-37396

## Scope

This chunk is a middle slice of the generated DCN 3.6.0 shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to access fields in DisplayPort and DIG/HDMI display-engine registers.

The range is data-only preprocessor content. It has no functions, structs, enums, inline helpers, loops, branches, or direct MMIO reads/writes. It contains 2,172 visible `#define` lines across 217 visible register names. The chunk starts inside the `DP2_DP_DPHY_FAST_TRAINING_STATUS` field group, covers the tail of the DP2 DisplayPort encoder block, all visible DIG2 front-end/HDMI/TMDS definitions, all visible DP3 DisplayPort encoder definitions, and then begins the DIG3 front-end block. It ends mid-register at `DIG3_HDMI_METADATA_PACKET_CONTROL`, before that register's remaining shifts and masks.

Visible address-block comments divide the content into:

- Continuation of `dce_dc_dio_dp2_dispdec`, from DP2 fast-training status through DP2 link-symbol count controls.
- `dce_dc_dio_dig2_dispdec`, covering DIG2 front-end, FIFO, HDMI packet/audio/generic packet, AFMT, back-end, TMDS, and version registers.
- `dce_dc_dio_dp3_dispdec`, covering DP3 link, video stream, DPHY, secondary-data packet, MST/MSE, ALPM, GSP, and symbol-count registers.
- Start of `dce_dc_dio_dig3_dispdec`, covering DIG3 front-end/FIFO/test-pattern fields and the first two HDMI metadata packet control shifts.

## APIs And Data Defined

- The public API is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the low bit used when packing or extracting a field. Examples visible in this chunk include `DP2_DP_SEC_CNTL__DP_SEC_STREAM_ENABLE__SHIFT`, `DIG2_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH__SHIFT`, and `DP3_DP_DPHY_FAST_TRAINING_STATUS__DPHY_FAST_TRAINING_STATE__SHIFT`.
- `_MASK` constants define the field's bit coverage in a 32-bit register. Examples include `DP2_DP_MSE_RATE_CNTL__DP_MSE_RATE_Y_MASK`, `DIG2_TMDS_DCBALANCER_CONTROL__TMDS_DCBALANCER_EN_MASK`, and `DP3_DP_AUXLESS_ALPM_CNTL5__DP_ALPM_WAKEUP_INTERRUPT_LINE_NUM_MASK`.
- Field widths vary from single-bit enables/status flags through packed counters and line numbers to full-register results such as `DP2_DP_DPHY_CRC_RESULT2__DPHY_CRC_RESULT_MASK 0xFFFFFFFFL` and DP3 CRC result equivalents.
- Register families repeated across DP2 and DP3 preserve the same field layout for per-instance programming. Examples include `DP*_DP_SEC_CNTL*`, `DP*_DP_MSE_*`, `DP*_DP_ALPM_CNTL`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_AUXLESS_ALPM_CNTL*`.
- DIG2 and the beginning of DIG3 expose similar front-end field layouts for source selection, clock/reset control, output CRC, test pattern generation, random pattern seed, and FIFO calibration/status.
- DIG2-specific HDMI/TMDS fields cover HDMI control/status, metadata, audio/ACR packets, VBI and infoframe controls, generic packet payload controls, deep-color/general-control fields, ACR N/CTS values and readback status, AFMT enable, back-end clock/output control, TMDS control characters, sync patterns, control-bit generation, and DC balancing.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through callers that token-paste register and field names into register-access helpers.

The typical consuming flow is:

1. DCN 3.6.0 code includes `dcn_3_6_0_offset.h` and this `dcn_3_6_0_sh_mask.h` header.
2. Register-list macros or hand-written helpers name a register and field.
3. Helper macros such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, `SR(...)`, `SRI(...)`, and related register-table builders expand those names into offset, mask, and shift constants.
4. Runtime display code uses the resulting tables to update MMIO fields for DisplayPort link setup, secondary-data packets, HDMI packet generation, FIFO reset/calibration, audio timing, interrupt acknowledgement, or status polling.

Because the content is compile-time data, a bad mask or shift does not create a branch locally; it causes consuming code to read, write, poll, clear, or acknowledge the wrong register bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no side effects.
- Its constants describe mutable hardware state in DP2, DP3, DIG2, and the beginning of DIG3 display blocks.
- DP2/DP3 DisplayPort state represented here includes link/framing status, video stream timing, DPHY training and CRC state, secondary-data packet enable/send/pending/deadline state, audio M/N values, MST/MSE slot-allocation tables, DSC enable, double-buffer status, VBID metadata, ALPM/auxless ALPM sleep and wake timing, GSP packet controls, and stream/link symbol counters.
- DIG2/DIG3 display front-end state represented here includes source selection, clock enable and soft reset, output CRC controls/results, test-pattern generation, random pattern seed, FIFO enable/reset/error and calibration values, and metadata packet timing.
- DIG2 HDMI/TMDS state represented here includes scrambling/deep-color controls, HDMI error and status flags, audio/ACR packet control, generic packet enable/send/status/deadline fields, ACR N/CTS programming and readback, AFMT mode, back-end enable/reset, TMDS control characters, sync character patterns, generated control bits, and DC balancer controls.
- Several fields are event or handshake style state (`*_PENDING`, `*_MISSED`, `*_ACK`, `*_CLEAR`, `*_STATUS`, `*_OCCURRED`). Consumers must use the matching mask/shift with the hardware's expected write-one-to-clear or acknowledgement behavior from the register specification.

## Dependencies

- Direct include users for this exact generated header include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk supplies field positions and masks, while the offset header supplies register addresses and base indexes.
- `reg_helper.h` and local register-list macros consume these definitions through token pasting. In `dmub_dcn36.c`, `DMUB_SF(reg, field)` expands into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`. In `irq_service_dcn36.c`, `IRQ_REG_ENTRY` style macros paste block, instance, register, and field names into mask constants.
- Runtime modules that program DCN stream encoders, audio/AFMT, HDMI packets, DP link training, MST/MSE, ALPM, IRQ, and DMUB register tables depend on these macros through resource-constructed register tables rather than necessarily referencing every macro literally.
- Adjacent generated headers for nearby ASICs, such as DCN 3.2 and DCN 3.5 variants, have similar naming patterns but not necessarily identical fields. The DCN 3.6.0 values in this chunk are the ASIC-specific contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any shift or mask change can silently corrupt MMIO field access while still compiling.
- Mask and shift pairs must agree. A mask that does not match the documented shift/width will mis-pack writes or misread status fields.
- Token-pasting consumers require exact macro names. Renaming a register prefix, field component, `_MASK` suffix, or `__SHIFT` suffix breaks builds or register-table initialization.
- Per-instance prefixes are semantically important. DP2 and DP3, and DIG2 and DIG3, intentionally duplicate many field layouts with different register names; copying a field under the wrong instance prefix can target the wrong encoder path.
- Some fields encode hardware handshakes or status latches, such as packet send pending/deadline missed, ALPM interrupt clear/status, fast-training completion acknowledgement, and GSP double-buffer pending bits. Incorrect masks can cause missed interrupts, stuck polling, or unintended acknowledgement of hardware events.
- Packed multi-bit controls require preserving reserved holes. Examples include MSE rates, SAT slot counts, HDMI generic packet lines, ALPM timing intervals, FIFO levels, and TMDS generated control fields.
- This requested line range is not a complete standalone header. It starts after the first two `DP2_DP_DPHY_FAST_TRAINING_STATUS` shifts and ends before the rest of `DIG3_HDMI_METADATA_PACKET_CONTROL`.
- The file is generated-style hardware definition data; manual cleanup, sorting, or deduplication would be risky because apparent repetition is often required by instance-specific register tables.

## Unresolved Cross-Chunk References

- Lines before 35000 contain the beginning of `DP2_DP_DPHY_FAST_TRAINING_STATUS`, including `DPHY_FAST_TRAINING_STATE__SHIFT` and `DPHY_FAST_TRAINING_COMPLETE_OCCURRED__SHIFT`, plus the immediately preceding DP2 DPHY CRC and fast-training control groups.
- Lines after 37396 contain the rest of `DIG3_HDMI_METADATA_PACKET_CONTROL`, including `HDMI_METADATA_PACKET_MISSED`, `HDMI_METADATA_PACKET_LINE`, and the corresponding masks, followed by the rest of DIG3 HDMI/TMDS definitions.
- Offsets and base indexes for all visible registers are outside this chunk in `dcn_3_6_0_offset.h`; absolute MMIO addresses cannot be resolved from this shift/mask chunk alone.
- Register-list definitions that decide which of these fields are actually loaded into DCN 3.6 runtime tables are in other source and header files, especially DCN resource, stream encoder, AFMT/audio, IRQ, and DMUB code.
- Hardware semantics for reserved bits, write-one-to-clear fields, valid enumerated values, and reset defaults are not present in this generated mask header and must come from the ASIC register specification or consuming driver logic.


### chunk_51c8900304a5_0016 lines 37397-39797

# Chunk Research: chunk_51c8900304a5_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 37397-39797

## Scope

This chunk is a middle slice of the generated AMD DCN 3.6.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, conditionals, includes, or executable statements are visible in the requested range.

The range starts inside `DIG3_HDMI_METADATA_PACKET_CONTROL`, covers the rest of the DIG3 HDMI/TMDS backend field definitions, the complete `dce_dc_dio_dp4_dispdec` DP4 display-port field block, the start and most of the `dce_dc_dio_dig4_dispdec` DIG4 HDMI/TMDS field block, the full visible AFMT0 audio-format block, and the beginning of the AFMT1 audio-format block. It ends inside `AFMT1_AFMT_RAMP_CONTROL2`, whose mask is on the following line outside this chunk.

The visible slice has 2,169 `#define` entries: 1,084 `__SHIFT` constants and 1,085 `_MASK` constants. The one extra mask is explained by the chunk starting after two `DIG3_HDMI_METADATA_PACKET_CONTROL` shift definitions that belong to the same register.

## APIs And Macro Families

The API surface is the standard generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask literal for the same field.

Major visible groups:

- Lines 37397-37942: DIG3 display encoder backend fields, including HDMI metadata/control/status, audio packet delay, ACR packet control and ACR N/CTS values for 32/44/48 kHz families, VBI/infoframe/generic packet controls, data-block control, AFMT enable, backend clock/control enables, TMDS control characters, feedback, stereo sync, sync character patterns, DC balancer controls, generated CTL fields, and `DIG3_DIG_VERSION`.
- Lines 37943-38873: DP4 display-port fields under `dce_dc_dio_dp4_dispdec`, including link control, pixel format, MSA colorimetry/misc/timing, stream control, steering FIFO, DP PHY internals, training patterns, symbols, 8b10b/scrambler/PRBS/CRC/fast training state, secondary-data packet controls, audio N/M and readbacks, MST/MSE slot-allocation tables and status, MSO controls, DSC control, GSP packet controls 8-11, ALPM and AUX-less ALPM controls, metadata transmission, stream/link symbol counters, and debug spare fields.
- Lines 38874-39522: DIG4 frontend/backend and HDMI/TMDS fields. This mirrors the DIG3 HDMI/TMDS backend groups and additionally includes DIG4 frontend control, frontend clock control, output CRC control/result, clock/test/random patterns, and FIFO controls before the HDMI metadata/control groups.
- Lines 39523-39694: AFMT0 audio-format fields for ACP packets, VBI packet behavior, audio layout/channel/stream/HBR overrides, HDMI audio infoframe fields, IEC 60958 channel-status fields, audio CRC control/result, test ramp controls, AFMT status, audio packet control, infoframe update/source, audio source selection, and memory power.
- Lines 39695-39797: beginning of AFMT1 audio-format fields, covering ACP, VBI packet behavior, audio packet control2, audio infoframe fields, IEC 60958 fields 0 and 1, audio CRC control, ramp control0/1, and the shift for ramp control2.

## Control Flow

There is no runtime control flow in this chunk. Consumers use these constants through compile-time macro expansion and token-pasting.

The typical consuming path is:

1. DCN 3.6.0 code includes `dcn_3_6_0_offset.h` for register addresses and this `dcn_3_6_0_sh_mask.h` for field positions.
2. Register-list or field-list macros paste register and field names into `__SHIFT` and `_MASK` macro names.
3. Register helpers combine offset, mask, shift, and a value to read, write, or read-modify-write MMIO fields.
4. Hardware state changes in DIG3/DIG4 HDMI/TMDS, DP4 link/stream/secondary-data, or AFMT audio blocks according to the selected register.

Ordering, locking, polling, interrupt acknowledgement, packet scheduling, training sequencing, and firmware interactions are not represented here; those live in the display driver consumers.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. It defines compile-time data that constrains later hardware register accesses.

State represented by the visible field names includes:

- HDMI packet generation state for DIG3 and DIG4: metadata packet enable/line/missed status, Dolby Vision enable/missed status, AVMUTE, audio/VBI packet error status, ACR send/continuous/source/auto-send/N-multiple controls, generic packet send/continuous/line/update-lock controls for packet slots 0-31, data-block enable and double-buffer controls, and infoframe scheduling lines.
- TMDS and backend encoder state: deep-color settings, scrambler control, pixel/color format bits, TMDS character patterns, DC balance controls, stereo sync selection, backend clock/control enables, and generated control-bit patterns.
- DP4 link and stream state: pixel format, MSA fields, VBID, PHY training and CRC generation, scrambling/8b10b/PRBS controls, secondary data/audio packet generation, MST/MSE slot allocation, MSO/DSC controls, ALPM timing and AUX-less ALPM parameters, generic SDP controls, metadata transmission, and stream/link symbol counting.
- AFMT audio state for instances 0 and 1: ACP packet payload fields, audio layout and channel enable maps, DP audio stream ID, HBR and IEC 60958 overrides, HDMI audio infoframe fields, CRC generation/results, test ramp generation, FIFO overflow and audio-enable-change acknowledgement, audio source selection, and AFMT memory power state.

Many definitions are single-bit flags, but the chunk also contains dense multi-bit fields such as line numbers, channel masks, stream IDs, timestamps, MSE slot-allocation tables, ALPM counters, IEC 60958 channel-status nibbles, CRC counts/results, and generic-packet horizontal/vertical active fields. Masks are already shifted, so callers must use helper APIs that expect the AMD `_MASK` convention rather than raw field widths.

## Dependencies

- Direct repository includes found for this exact header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk defines field masks and shifts only.
- Consumers depend on AMD display register-helper conventions such as token-pasted field names and offset/mask/shift tables. The header is not self-sufficient for MMIO access without the offset header and the register helper layer.
- Related generated ASIC headers, such as DCN 3.5.x and later DCN 4.x shift/mask headers, may contain homologous register families, but this file is the DCN 3.6.0-specific contract.

## Risks And Invariants

- Generated-register fidelity is the key invariant. A changed bit value, suffix, instance number, or field spelling can compile cleanly while causing wrong MMIO programming.
- Shift/mask pairs must stay aligned. This chunk has one more mask than shift because it starts mid-register at `DIG3_HDMI_METADATA_PACKET_CONTROL`; validators should include adjacent lines for whole-register checks.
- Token-pasting consumers require exact names. Renaming a macro without changing its value can still break compile-time field lookup.
- Repeated DIG3/DIG4 groups and repeated AFMT0/AFMT1 groups are visually similar but instance-specific. Review should avoid assuming two groups are interchangeable without checking both prefix and target offset table.
- DP4 definitions include many protocol-timing and packet-control fields. Incorrect masks in training, CRC, secondary-packet, MST/MSE, MSO, DSC, or ALPM fields could create display link failures that appear far from the macro definition.
- Some fields likely represent sticky status, write-one-to-clear acknowledgement, readback, or hardware-generated status, but the mask header does not encode access semantics. Those rules must come from register documentation or consuming driver code.
- The `L` suffix and hexadecimal formatting are part of the generated style and should be preserved to avoid churn in this large generated header.

## Unresolved Cross-Chunk References

- `DIG3_HDMI_METADATA_PACKET_CONTROL__HDMI_METADATA_PACKET_ENABLE__SHIFT` and `...LINE_REFERENCE__SHIFT` are on lines 37395-37396 before this chunk; this chunk starts with the remaining shifts and masks for that register.
- `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT_MASK` is on line 39798 after this chunk, so the final visible `AFMT1_AFMT_RAMP_CONTROL2` shift is incomplete inside the requested range.
- AFMT1 continues after this chunk with `AFMT1_AFMT_RAMP_CONTROL3`, `AFMT1_AFMT_60958_2`, CRC result/status, audio packet control, infoframe control, audio source control, memory power, and likely later AFMT instances.
- File-level include guard, earlier register families, later register families, and the closing `#endif` are outside this slice.
- Register addresses, base indices, and instance mapping are outside this chunk in `dcn_3_6_0_offset.h`.
- Runtime programming order and access semantics for HDMI, DP, TMDS, AFMT, ALPM, MST/MSE, DSC, and IRQ/status fields require the consuming DCN 3.6.0 driver code or hardware register specification.


### chunk_4b7a37a7eb9b_0017 lines 39798-42185

# Chunk Research: chunk_4b7a37a7eb9b_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 39798-42185

## Scope

This chunk is a generated-style slice of the DCN 3.6.0 register shift/mask header. It defines bit-field position macros for display audio formatter, metadata engine, video packet generator, and DisplayPort AUX register blocks. There are no C functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The range contains 2,173 `#define` lines: 1,090 `__SHIFT` macros and 1,083 mask macros across 168 visible register names. The apparent shift/mask mismatch is caused by chunk boundaries: the range begins on the mask half of `AFMT1_AFMT_RAMP_CONTROL2` and ends inside `DP_AUX2_AUX_INTERRUPT_CONTROL` before that register's mask definitions.

## APIs And Data Defined

The exported API is a set of preprocessor constants named as:

- `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<INSTANCE>_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- Partial `AFMT1` tail: ramp decrement, IEC 60958 channel numbers, audio CRC result/status, audio packet control, infoframe control, audio source select, and AFMT memory power fields.
- Complete `AFMT2`, `AFMT3`, and `AFMT4` audio formatter blocks for `dce_dc_dio_dig2_afmt_afmt_dispdec`, `dig3`, and `dig4`. Each defines ACP/VBI packet control, audio layout/channel/stream-id controls, audio infoframe words, IEC 60958 channel-status fields, CRC control/result, ramp/test controls, runtime status, packet control, audio source selection, and memory power fields.
- `DME0` through `DME4` blocks: `DME_CONTROL` fields for metadata engine enablement, HUBP requestor selection, stream type, double-buffer pending/taken/disable flags, missed-transmission status and clear; plus `DME_MEMORY_CONTROL` memory power fields.
- `VPG0` through `VPG4` blocks: generic packet indexed access/data fields, frame-update and immediate-update bits for generic packet slots 0-14 plus pending bits, generic lock/conflict status, VPG memory power, ISRC indexed data, and MPEG infoframe fields.
- Complete `DP_AUX0` and `DP_AUX1` blocks: AUX control, software transaction control/status/data, link-service status/data, arbitration control, interrupt controls, DPHY TX/RX controls and status, GTC sync control/error/controller/status, and PHY wake controls.
- Start of `DP_AUX2`: control, software control, arbitration control, and the beginning of interrupt-control shift definitions.

The macro values are literal hex constants with a trailing `L`, matching the style of AMD ASIC register headers and intended for use by register-field helper macros in the display driver.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is register database order:

1. Finish the previously-open `AFMT1` block.
2. Define `AFMT2`, `AFMT3`, and `AFMT4`.
3. Alternate `DMEn` and `VPGn` blocks for DIG instances 0-4.
4. Define `DP_AUX0` and `DP_AUX1`.
5. Start `DP_AUX2`.

Runtime sequencing is implicit in the field names rather than expressed here. Consumers are expected to program fields such as enable bits, double-buffer update bits, interrupt ack/mask bits, AUX software-go bits, reset/reset-done bits, and status polling fields in the correct hardware order.

## State And Data Effects

This header has no direct state effects. It does not read or write registers by itself.

When included by AMDGPU display code, these constants describe hardware state fields that can be read, written, polled, or acknowledged:

- AFMT state includes audio enable/HBR status, FIFO overflow, audio-enable-change status, channel layout, IEC 60958 metadata, audio CRC, ramp-test values, and AFMT memory power state.
- DME state includes metadata engine enablement, requestor routing to HUBP, double-buffer state, missed metadata transmission, and DME memory power state.
- VPG state includes indexed packet payload storage, generic packet update/pending bits, conflict/lock status, ISRC/MPEG payload bytes, and VPG memory power state.
- DP AUX state includes transaction ownership/arbitration, software and link-service request/done/error status, hot-plug disconnect/error conditions, reply byte counts, DPHY timing/calibration/status, GTC sync lock/error status, interrupt mask/ack bits, and PHY wake handshakes.

Incorrect constants here would not fail at compile time if names still match, but could cause consumer register helpers to update the wrong bits within otherwise correct MMIO addresses.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `dcn_3_6_0_offset.h`, supplies register addresses for the register names whose fields are defined here.
- AMD display register helper macros consume paired `__SHIFT` and `_MASK` definitions to build field updates and extracts.
- DCN 3.6 display code depends on the instance naming convention (`AFMTn`, `DMEn`, `VPGn`, `DP_AUXn`) to select the correct per-link/per-DIG register set.
- Hardware register generation data is an external dependency. This file alone does not prove that a field is writable, read-only, write-one-to-clear, reserved, or safe to modify outside prescribed sequencing.
- Related driver code and hardware documentation define timing and ordering requirements for AUX transactions, interrupt acking, metadata double-buffering, VPG packet updates, and AFMT audio packet programming.

## Risks And Invariants

- Boundary risk: line 39798 is only `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT_MASK`; its matching shift macro and register comment are before this chunk.
- Boundary risk: the chunk ends after `DP_AUX2_AUX_INTERRUPT_CONTROL__AUX_GTC_SYNC_LOCK_DONE_ACK__SHIFT`; the remaining interrupt-control shifts and all masks for this register are after this range.
- The one-to-one shift/mask pairing is an important generated-header invariant. Most registers in the middle of the chunk have paired definitions, but the first and last visible registers are incomplete because of the requested line boundaries.
- Instance blocks are highly repetitive. A generation error in one instance, such as `AFMT3` or `VPG4`, can be hard to see because only the instance prefix changes while field layouts remain nearly identical.
- `AUX_ARB_CONTROL` deliberately has aliases where request and pending fields share the same shift and mask, for example `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`. A naive duplicate-field detector may report these as errors even though they appear intentional in the generated map.
- Several fields are status/ack/control pairs with similar names, such as `*_INT`, `*_ACK`, and `*_MASK`. Confusing these in consuming code can leave interrupts stuck, clear status unexpectedly, or mask needed events.
- AFMT, DME, and VPG update fields include pending/double-buffer semantics. Incorrect use of a shift/mask may lead to stale packet metadata, missed metadata transmissions, or packet updates at the wrong frame boundary.
- DP AUX status registers contain many protocol error bits. Incorrect masks can make driver polling misclassify timeouts, HPD disconnects, partial bytes, invalid starts/stops, NACKs, or reply byte counts.
- `SPARE_0` and `SPARE_1` are exposed in AUX control blocks but should be treated cautiously by consumers unless hardware documentation says they are meaningful for DCN 3.6.

## Unresolved Cross-Chunk References

- Earlier `AFMT1` definitions are before this range, including the start of `dce_dc_dio_dig1_afmt_afmt_dispdec` and the missing shift for `AFMT1_AFMT_RAMP_CONTROL2__AFMT_RAMP_INC_COUNT`.
- Later `DP_AUX2` definitions are after this range, including the rest of `DP_AUX2_AUX_INTERRUPT_CONTROL`, status/data/DPHY/GTC/PHY wake registers, and likely subsequent AUX instances.
- File-level license text, include guards, earlier address blocks, later address blocks, and the final `#endif` are outside this chunk.
- Offset values for all named registers must be resolved from the companion offset header; this chunk only supplies bit positions and masks.
- Actual behavior of writable, read-only, sticky, write-one-to-clear, and reserved fields must be resolved from consumer code or hardware documentation, not from this macro-only slice.


### chunk_97c296d49fab_0018 lines 42186-44572

# Chunk Research: chunk_97c296d49fab_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: `42186-44572`

## Scope

This chunk is a generated DCN 3.6 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, runtime branches, or storage definitions. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for Display Core DIO/DCIO, DP AUX, DDC/I2C, perfmon, UNIPHY, stream mapper, and GPIO register fields.

The line range starts in the middle of `DP_AUX2_AUX_INTERRUPT_CONTROL` and ends in the middle of `DC_GPIO_GENLK_MASK`, so both boundary register groups have unresolved fields in adjacent chunks.

## APIs And Exports

The public surface is the set of `#define` macros consumed by AMDGPU/DC register access helpers. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the fully shifted 32-bit field mask.
- Some field names already end in `MASK`, yielding generated names such as `AUX_SW_DONE_MASK_MASK` and `PERFCOUNTER_OFF_MASK_MASK`; these are literal field names, not accidental duplicate suffixes.

Major exported register families in this chunk:

- Partial `DP_AUX2` definitions: interrupt-control tail, software and link-service status/data, DPHY TX/RX control/status, GTC sync control/error/status, and PHY wake control.
- Full `DP_AUX3` and `DP_AUX4` blocks for the same AUX control surface: `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, DPHY controls/status, GTC sync controls/status, and PHY wake control.
- `DIO_DPIA_MUX0..3_DIO_DPIA_MUX_CONTROL` selectors for DPIA data-link routing.
- `DC_I2C_*` definitions for I2C control, arbitration, interrupts, software status, DDC1-DDC5 hardware status/speed/setup, transaction descriptors 0-3, data, EDID detect, and read-request interrupt control.
- DIO miscellaneous registers: DCN status, scratch registers, DP ALPM wake interrupt state, memory power status/control, DIO clock gates, power management, HDMI RX status timer, PSP interrupt status/clear, DIO enable status, and link A-F encoder selection.
- `DIG0..4_STREAM_MAPPER_CONTROL` link target fields.
- `DC_PERFMON18_*` perf counter and perfmon control/status/value fields.
- DCIO core registers: generic outputs, clock/ref clock controls, UNIPHY lane inversion/crossbar controls, write-command delay, pinstraps, spare/intercept/pattern-generator controls, GSL genlock/swaplock pad controls, and soft reset controls.
- DCIO chip GPIO registers: generic GPIO mask/A/EN/Y, DDC1-DDC5 mask/A/EN/Y, DDCVGA mask/A/EN/Y, and the first part of GENLK mask fields.

## Control Flow

There is no executable control flow. The effective flow is compile-time symbol expansion in downstream C code:

1. A consumer includes this header, normally together with a matching address header for DCN 3.6 registers.
2. Register helper macros or functions select a register name and one or more field macros from this file.
3. The `__SHIFT` and `_MASK` constants are used to pack, update, extract, poll, or acknowledge MMIO bitfields.

The file order mirrors hardware address blocks. Repeated instance blocks (`DP_AUX3`/`DP_AUX4`, DDC1-DDC5, DIO links A-F, DIG0-DIG4, UNIPHY A-E) imply table-driven or instance-indexed consumers elsewhere, but this chunk itself only exposes per-instance macro names.

## State Model

The macros describe hardware state rather than software-owned state:

- AUX state includes enable/reset bits, HPD selection, arbitration ownership between software and DMCU, software/link-service request and done bits, RX timeout/overflow/protocol-error status, reply byte counts, CP IRQ/update bits, DPHY timing/status fields, GTC sync lock/error state, and PHY wake handshake bits.
- I2C/DDC state includes transfer start/reset/transaction count, arbitration/abort flags, interrupt/ack/mask bits for software and hardware DDC engines, per-DDC EDID detect status, bus speed prescale/setup timing, transaction read/write/start/stop/count fields, data byte access, and read-request interrupt status.
- DIO/DCIO state includes clock gating, power/reset status, memory power controls, HDMI timer interrupts, PSP interrupt payload/status, encoder/link target routing, stream-to-link mapping, UNIPHY lane inversion/crossbar output enables, pinstrap-derived capabilities, generated output controls, and soft-reset controls.
- GPIO state includes mask, output value (`_A`), output enable (`_EN`), and readback (`_Y`) registers for generic, DDC, VGA DDC, and partial GENLK/swaplock pads. DDC mask registers also expose AUX pad mode/polarity, hardware pull-down allowance, receive state, and drive-strength fields.
- Perfmon18 state includes event selection, counted value selection, increment/run/interrupt modes, counter state selectors, high/low value reads, interrupt status/ack bits for counters 0-7, and perfmon control/status fields.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Matching register address definitions are expected in a sibling DCN 3.6 address header; this file only supplies field positions and masks.
- Downstream AMD display code likely uses common register helpers such as field pack/update/read macros that assume each `__SHIFT` has a matching `_MASK`.
- Hardware semantics come from the DCN 3.6 register specification. The header does not encode access type, reset values, write-one-to-clear behavior, or valid enumerations beyond bit widths.
- The repeated block structure depends on consistent generator naming across AUX, DDC, DIG, DIO, DCIO, UNIPHY, GPIO, and perfmon instances.

No local includes, typedefs, functions, or data symbols are introduced in this line range.

## Risks And Edge Cases

- Boundary risk: line `42186` starts after earlier `DP_AUX2_AUX_INTERRUPT_CONTROL` shifts, so a reader of only this chunk sees a partial register definition. The missing leading fields are in the previous chunk.
- Boundary risk: line `44572` stops before the remaining `DC_GPIO_GENLK_MASK` masks and before the related `DC_GPIO_GENLK_A/EN/Y` registers, so GENLK/swaplock GPIO coverage is incomplete here.
- Generated duplicate-looking names such as `*_MASK_MASK` and aliases such as `AUX_SW_USE_AUX_REG_REQ`/`AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same shift/mask are easy to misread during manual edits. They should be treated as hardware field aliases unless verified against the generator/spec.
- Several register families are repeated with only an instance number or link letter changed. Manual modifications would be high-risk because a single mismatched shift or mask can silently corrupt unrelated hardware fields.
- Masks are 32-bit `L` suffixed constants. Consumers must avoid assumptions about signedness on unusual host ABIs, though kernel builds normally provide the expected 32-bit register handling.
- This header does not define field value enums. Callers must know valid encodings for selectors such as HPD select, AUX arbitration priority/status, stream link targets, encoder type, UNIPHY crossbar source, perfmon selections, and DDC timing fields.
- Interrupt and acknowledge fields appear side by side for AUX, I2C, perfmon, PSP, ALPM, and HDMI timer state. Correct write semantics cannot be inferred from masks alone and must come from hardware docs or existing driver access patterns.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `DP_AUX2_AUX_INTERRUPT_CONTROL` and the preceding `DP_AUX2_AUX_CONTROL`, `AUX_SW_CONTROL`, and `AUX_ARB_CONTROL` context.
- Next chunk: needed for the rest of `DC_GPIO_GENLK_MASK`, plus subsequent GENLK GPIO value/enable/readback definitions and any following GPIO/register blocks.
- Whole-file context: required to confirm include guards, generator provenance comments, address-header pairing, and whether every `__SHIFT` in this chunk has the expected corresponding `_MASK` across chunk boundaries.
- Driver usage context: required to identify which macros are actively used by DC AUX, DDC/I2C, link encoder, GPIO, perfmon, and power-management code paths.


### chunk_204b05e28d01_0019 lines 44573-47071

# Chunk Research: chunk_204b05e28d01_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 44573-47071

## Scope

This chunk is a generated-style slice of the DCN 3.6 register shift/mask header. It defines preprocessor constants for bit positions and bit masks in display GPIO, UNIPHY reserved control, panel power sequencing, Display Stream Compression (DSC/DSCC), DSCCIF, DSC top, and DSC performance-monitor registers.

There are no functions, structs, enums, storage objects, inline helpers, conditionals, or executable statements in this range. The visible API is entirely macro definitions consumed by AMDGPU display code through register helper macros.

The requested range contains 2,094 `#define` lines: 1,044 `__SHIFT` macros and 1,050 `_MASK` macros. The imbalance is caused by chunk boundaries and by fields whose register definitions are split across adjacent chunks.

## APIs And Data Defined

The macros follow the generated field naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset of a field inside a 32-bit hardware register.
- `<REGISTER>__<FIELD>_MASK`: 32-bit mask for that field, with constants written as `L` suffixed hexadecimal values.

Major register groups visible in this chunk:

- Tail of `DC_GPIO_GENLK_MASK`, followed by complete `DC_GPIO_GENLK_A`, `DC_GPIO_GENLK_EN`, and `DC_GPIO_GENLK_Y` fields for genlock clock, genlock vsync, and swaplock A/B pins.
- `DC_GPIO_HPD_MASK`, `DC_GPIO_HPD_A`, `DC_GPIO_HPD_EN`, and `DC_GPIO_HPD_Y` fields for HPD1-HPD6 pad mask, pull-down disable, receive state, output value, enable, Schmitt/input conditioning, spare bits, and HPD select bits.
- GPIO drive and pad controls: `DC_GPIO_DRIVE_STRENGTH_S0`, `DC_GPIO_DRIVE_STRENGTH_S1`, `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_DRIVE_TXIMPSEL`, `DC_GPIO_TX12_EN`, `DC_GPIO_RXEN`, and `DC_GPIO_PULLUPEN`.
- `DC_GPIO_PWRSEQ0_EN` and `DC_GPIO_PWRSEQ1_EN` fields that bind backlight and panel power-sequence GPIO behavior to OTG vsync or generic GPIO sources.
- AUX and pad-power controls: `DC_GPIO_AUX_CTRL_0` through `DC_GPIO_AUX_CTRL_5` and `AUXI2C_PAD_ALL_PWR_OK`.
- Address blocks `dce_dc_dcio_dcio_uniphy1_dispdec` through `dce_dc_dcio_dcio_uniphy4_dispdec`, each defining `DCIO_UNIPHY<n>_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` as full-width `UNIPHY_MACRO_CNTL_RESERVED` fields.
- Address blocks `dce_dc_pwrseq0_dispdec_pwrseq_dispdec` and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, defining power-sequencer GPIO enable/control/mask/value, panel power sequence control/state/delay/ref-divider, backlight PWM control/period/lock, and spare fields for two PWRSEQ instances.
- Address block `dce_dc_dsc0_dispdec_dscc_dispdec`, covering `DSCC0_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config registers 0-22, memory power control, squared-error counters, max absolute-error counters, rate-buffer fullness registers, rate-control-buffer fullness registers, and test debug bus rotation.
- Address block `dce_dc_dsc0_dispdec_dsccif_dispdec`, defining `DSCCIF0_DSCCIF_CONFIG0/1`.
- Address block `dce_dc_dsc0_dispdec_dsc_top_dispdec`, defining `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL`.
- Address block `dce_dc_dsc0_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`, defining `DC_PERFMON19_*` counter, control, state, capture, and value fields.
- Start of address block `dce_dc_dsc1_dispdec_dscc_dispdec`, covering `DSCC1_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config registers 0-22, and the beginning of `DSCC1_DSCC_MEM_POWER_CONTROL`.

The DSCC PPS fields expose DSC picture parameter state such as DSC version, PPS identifier, line buffer depth, bits per component/pixel, RGB and native 4:2:0/4:2:2 modes, chunk size, picture and slice dimensions, initial transmit/decode delays, rate-control model parameters, rate-control buffer thresholds, and range min/max QP plus BPG offsets.

## Control Flow

There is no runtime control flow in this chunk. There is also no local preprocessor branching. The only sequencing is the generated register-database order:

1. Finish an already-open GPIO genlock mask block.
2. Define GPIO genlock, HPD, drive-strength, pad-strength, power-sequence, AUX, RX-enable, and pull-up-enable field macros.
3. Define full-width reserved-field macros for UNIPHY instances 1-4.
4. Define panel/backlight power-sequencer fields for PWRSEQ0 and PWRSEQ1.
5. Define DSC compressor block 0 fields, including DSCC, DSCCIF, DSC top, and perfmon fields.
6. Begin DSC compressor block 1 fields and stop inside `DSCC1_DSCC_MEM_POWER_CONTROL`.

Runtime behavior is supplied by consumers that include this header and use the macros with offset macros from `dcn_3_6_0_offset.h`. For example, `dmub_dcn36.c` expands DCN35-style register and field lists into DMUB register offsets, masks, and shifts; `irq_service_dcn36.c` builds interrupt descriptors from register offsets and masks; and `dcn36_resource.c` initializes DCN36 hardware object register tables.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, synchronize, or mutate driver data.

The constants indirectly control hardware state when used by register helpers. Incorrect values in this chunk can cause consumers to set, clear, read, or acknowledge the wrong bits in:

- HPD and GPIO pad routing, receives, enables, pull-up/pull-down, and drive strength.
- Genlock and swaplock pad control.
- AUX pad control, TX impedance selection, RX enable, and AUX/I2C pad power-good handling.
- UNIPHY reserved control registers, which are full-register fields and therefore especially sensitive to accidental writes.
- Panel power sequence timing, power gating, backlight PWM, power-sequence state, and register locks.
- DSC/DSCC compressor enable/configuration, PPS programming, interrupt status/enables, memory power state, error counters, buffer fullness status, and debug/performance monitoring.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h` provides the matching `reg<REGISTER>` offsets and `_BASE_IDX` values. Example visible matches outside this chunk include `regDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0`, `regPWRSEQ0_PANEL_PWRSEQ_CNTL`, and `regDSCC1_DSCC_MEM_POWER_CONTROL`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and expands `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` into DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header and uses generated mask macros while building DCN36 IRQ source descriptors.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and uses the generated macros through register-list expansion helpers such as `SR`, `SRI`, `SRI_ARR`, and related field macros.
- Register helper infrastructure such as `reg_helper.h` depends on the naming convention to concatenate register and field names into macro identifiers.
- The values are generated hardware metadata and must remain synchronized with DCN 3.6 silicon documentation, the companion offset header, and higher-level DCN object register lists.

## Risks And Invariants

- Boundary risk: the chunk starts in the middle of `DC_GPIO_GENLK_MASK`. Lines 44573-44580 contain only the tail mask definitions for swaplock A/B fields; the corresponding `__SHIFT` macros and earlier mask fields are before this chunk.
- Boundary risk: the chunk ends inside `DSCC1_DSCC_MEM_POWER_CONTROL`. Only `DSCC_DEFAULT_MEM_LOW_POWER_STATE__SHIFT` and `DSCC_MEM_PWR_FORCE__SHIFT` are visible at lines 47070-47071; the remaining shifts and all masks for that register are in the next chunk.
- Generated-header invariant: every field should generally have both a `__SHIFT` and a `_MASK`, but that pairing cannot be validated from this chunk alone because of split boundary registers.
- Register-name namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create duplicate macro names or bind field macros to the wrong offset table.
- Full-width `0xFFFFFFFFL` reserved UNIPHY fields are risky because a consumer write using those masks can affect the entire register. Source comments do not document which reserved bits are safe to program.
- Many fields are repeated across instances (`PWRSEQ0/1`, `DSCC0/1`, `DCIO_UNIPHY1-4`). Generation or copy errors are difficult to spot because only instance numbers and base offsets differ.
- DSC PPS and rate-control fields have protocol-level meaning. A wrong shift or mask can produce invalid DSC parameters even when register access succeeds.
- Interrupt control/status fields in `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS` and `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` combine status, acknowledge, and enable-style names. Consumer code must know whether a bit is read-only, write-one-to-clear, or enable; this header only gives positions and masks.
- Field widths must match the data types and range checks in higher-level code. This chunk does not encode signedness, units, reset defaults, legal values, or sequencing requirements.

## Unresolved Cross-Chunk References

- The start of `DC_GPIO_GENLK_MASK`, including `DC_GPIO_GENLK_CLK`, `DC_GPIO_GENLK_VSYNC`, and the shift definitions for visible swaplock mask fields, is before line 44573.
- Earlier GPIO DDC and VGA pad definitions precede this range and may be part of the same DCIO chip register block.
- The continuation of `DSCC1_DSCC_MEM_POWER_CONTROL`, plus subsequent DSCC1 error counter, buffer fullness, rate-control, and debug fields, follows line 47071.
- Additional DSC instances or later DSC-related address blocks, if present in this oversized file, are outside this chunk.
- Include guard, file-level license, generated provenance, earlier register blocks, later register blocks, and final `#endif` are outside this chunk.
- Actual register offsets and base indices are unresolved here and must be read from `dcn_3_6_0_offset.h`.
- Reset/default values are not present in this shift/mask slice; if they exist, they are likely in a companion default header or hardware register database.
- Runtime ordering, locking, polling, and register access semantics live in display driver consumers and hardware documentation, not in this macro-only slice.


### chunk_1acdcee5cf12_0020 lines 47072-49514

# Chunk Research: chunk_1acdcee5cf12_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 47072-49514

## Scope

This chunk is a generated AMD DCN 3.6 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields, following the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention. There are no functions, structs, enums, includes, storage definitions, or executable statements in this range.

The visible range contains 2,145 `#define` statements: 1,072 shift constants and 1,073 mask constants. The imbalance comes from chunk boundaries. The range starts inside `DSCC1_DSCC_MEM_POWER_CONTROL`, after two earlier shift definitions, and ends at the first shift definition for `HDMI_TB_ENC_ENCRYPTION_CONTROL`.

The chunk covers the tail of DSC instance 1, complete DSC instances 2 and 3, HPO top and mapper controls, HPO HDMI link/FRL/stream/audio/video packet generator blocks, DME5, VPG5, and most of the HDMI TMDS/transport block encoder register fields up to the beginning of encryption control.

## APIs And Exports

The exported API surface is the macro namespace in this generated header. Driver code combines these masks and shifts with companion register-address macros from `dcn_3_6_0_offset.h` and AMD display register helper macros to compose, update, and decode 32-bit MMIO register values.

Important register-field groups visible in this chunk:

- `DSCC1_*` tail fields define memory power control, squared-error counters, maximum absolute-error counters, rate-buffer maximum fullness readbacks, rate-control buffer fullness readbacks, and debug-bus rotate fields for DSC compressor instance 1.
- `DSCCIF1_*` and `DSC_TOP1_*` expose DSC1 input interface configuration, picture width/height, top-level clock/gating controls, and debug clock selection.
- `DC_PERFMON20_*` defines DSC1 perfmon control fields: event selection, counted-value type, hardware stop/control selection, per-counter state, perfmon state, count-off controls, interrupt enable/status/ack, current value, and high/low counter readback.
- `DSCC2_*` and `DSCC3_*` are full repeated compressor blocks for DSC instances 2 and 3. They include `CONFIG0/1`, `STATUS`, `INTERRUPT_CONTROL_STATUS`, `PPS_CONFIG0` through `PPS_CONFIG22`, memory power, error statistics, rate-buffer fullness, rate-control fullness, and debug-bus rotate fields.
- `DSCCIF2/3_*`, `DSC_TOP2/3_*`, and `DC_PERFMON21/22_*` mirror the input interface, top control/debug, and perfmon surfaces for DSC instances 2 and 3.
- `HPO_TOP_*` defines HPO clock controls for stream encoder clocks, APG clocks, HPO-DP stream clocks, ODM clocks, memory power control, clock gating, and hardware control.
- `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` provide stream-source selection fields for four HPO DP stream mapper outputs.
- `DC_PERFMON23_*` defines perfmon fields associated with the HPO top address block, using the same counter-control/state/value API shape as the DSC perfmon blocks.
- `HDMI_LINK_ENC_*`, `HDMI_FRL_ENC_*`, and `HDMI_STREAM_ENC_*` define HPO HDMI link encoder control/reset/clock fields, FRL encoder config/status/memory control fields, and HDMI stream encoder clock, mux, and clock-ramp FIFO status fields.
- `AFMT5_*` exposes HDMI audio formatter controls, including ACP/VBI/audio packet controls, audio infoframe payload fields, IEC 60958 channel-status words, audio CRC controls/results, ramp controls, status, source selection, infoframe control, and memory power fields.
- `DME5_*` defines data-mapper enable/reset/status, metadata mode, source selection, and memory power controls.
- `VPG5_*` defines video packet generator packet access/data fields, frame-update and immediate-update control bits for generic packets 0-14, generic status, memory power, ISRC access/data fields, and MPEG infoframe payload fields.
- `HDMI_TB_ENC_*` defines TMDS/transport block encoder control, pixel format, packet/ACR/VBI/GC controls, generic packet send/continue/line/immediate controls, double-buffer status, ACR N/CTS fields, buffer and memory controls, metadata packet control, active/blank timing, CRC control/result, and the first encryption-control shift field.

## Control Flow

There is no executable control flow in this chunk. The only order is generated declaration order: address-block comments group register families, and each register lists shift constants before mask constants.

The field names imply external programming flows implemented elsewhere:

1. DSC setup code enables top clocks, programs DSCCIF picture/interface parameters, loads DSCC PPS fields and rate-control thresholds, monitors double-buffer update status, and handles DSCC overflow/underflow interrupts.
2. Perfmon users select events and counter modes, arm counters, observe active/state bits, read high/low values, and acknowledge counter interrupts.
3. HPO bring-up code controls top-level HPO clocks, maps pixel streams, and configures HDMI link, FRL, and stream encoder clock/FIFO behavior.
4. HDMI audio and metadata paths program AFMT5, DME5, VPG5, and HDMI_TB_ENC packet controls to emit audio packets, generic packets, infoframes, metadata, ISRC, MPEG, and ACR packets at selected lines or immediately.
5. Diagnostics read CRC/error/status fields such as DSC error counters, FIFO error/status bits, HDMI CRC results, AFMT audio CRC results, and VPG generic status.

Runtime ordering, locking, polling delays, double-buffer commit timing, interrupt handling, and read/modify/write policy are not encoded in this header.

## State And Data Semantics

The macros do not allocate or mutate C state. They describe bit positions in hardware-visible 32-bit registers.

State represented by the fields includes:

- DSC compressor configuration and status: slice geometry, PPS protocol fields, rate-control model fields, memory low-power state, overflow/underflow latched status, interrupt enables/acks, and diagnostic error counters.
- Repeated per-instance state: DSC instances 1-3, perfmon instances 20-23, and packet generators for generic packet slots 0-14. The instance number is part of the macro prefix and is semantically significant.
- Clock and power state: DSC top clocks, HPO top clocks, HDMI link/stream clocks, FRL memory power, AFMT memory power, DME memory power, VPG memory power, and HDMI borrow-buffer memory power fields.
- Packet scheduling state: send, continue, line-reference, line-number, immediate-send, immediate-send-pending, double-buffer pending, and packet missed/status fields for HDMI generic packets, VBI, GC, ACR, metadata, ISRC, MPEG, and audio infoframes.
- Counter and readback state: perfmon low/high counter values, DSC squared-error lower/upper words, maximum absolute-error fields, rate-buffer fullness fields, CRC result tribytes, ACR status N/CTS fields, and FIFO status/error fields.

Common packing patterns include single-bit control/status masks, 2-bit and 3-bit mode selectors, 5-bit DSC QP fields, 6-bit DSC BPG offset fields, 8-bit packet-control slots, 15-bit line-number fields with an adjacent EMP bit, 16-bit packed data/result fields, and full-width `0xFFFFFFFFL` read/write data fields.

## Dependencies And Integration

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, which provides the corresponding MMIO register addresses.
- Direct include sites found in the repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`.
- The generated names depend on the DCN 3.6 ASIC register-map address blocks, including `dce_dc_dsc*_dispdec_*`, `dce_dc_hpo_*`, `dce_dc_hpo_hdmi_*`, and `dce_dc_hpo_hdmi_stream_enc0_*` sub-blocks.
- Field encodings are only partially expressed here. Related enum values for HDMI TB encoder modes, packet controls, CRC sources, deep color, metadata enable, ACR behavior, and similar fields are defined outside this chunk, for example in AMD display enum headers.
- Actual register-table construction, macro expansion, volatile MMIO accessors, synchronization, IRQ routing, and hardware sequencing live in DCN 3.6 display implementation code outside this header slice.

## Risks And Invariants

- Generated register headers are high-impact data. A one-bit shift or mask error compiles cleanly but can program or decode the wrong hardware field.
- The chunk is not a standalone syntactic or semantic register group. It starts mid-register in `DSCC1_DSCC_MEM_POWER_CONTROL` and ends after only `HDMI_TB_ENC_ENCRYPTION_CONTROL__HDMI_EESS_ENABLE__SHIFT`.
- The DSC2 and DSC3 blocks are nearly mechanical repeats. Differences between instances should be validated against the ASIC register source rather than normalized by hand.
- Many registers contain status, pending, interrupt, ack, and clear-style fields next to ordinary control fields. Consumers must know which fields are read-only, write-one-to-clear, double-buffered, or frame-latched.
- DSC PPS fields are compact protocol data. Incorrect bit packing for bits-per-pixel, chunk size, RC thresholds, BPG offsets, QP ranges, native 4:2:0/4:2:2 flags, or slice geometry can cause display corruption without an obvious software fault.
- HDMI packet scheduling fields can interact with vblank timing and double buffering. Misusing line-reference, immediate-send, pending, EMP, or missed fields can drop or duplicate infoframes/metadata.
- Full-width and high-bit masks use the `L` suffix, including `0xFFFFFFFFL` and `0x80000000L`. Consumers should avoid signed arithmetic assumptions when combining masks.
- Memory power and clock gating fields are hardware-sensitive. Writing them out of sequence can affect register accessibility, packet generation, FIFO state, or DSC/HPO operation.

## Unresolved Cross-Chunk References

- Lines before 47072 contain the start of `DSCC1_DSCC_MEM_POWER_CONTROL`, including `DSCC_DEFAULT_MEM_LOW_POWER_STATE__SHIFT` and `DSCC_MEM_PWR_FORCE__SHIFT`, plus earlier DSC1 PPS definitions.
- Lines after 49514 contain the rest of `HDMI_TB_ENC_ENCRYPTION_CONTROL`, `HDMI_TB_ENC_MODE`, input FIFO status, `HDMI_TB_ENC_CRC_RESULT_1`, and following HPO DP stream encoder/APG blocks.
- Base register offsets for every macro in this chunk are outside the range in `dcn_3_6_0_offset.h`.
- Runtime users of individual fields are outside this generated header. The visible include sites identify DCN 3.6 DMUB, IRQ, and resource code as consumers, but this chunk does not show which fields are active in each path.
- Enum meanings, legal field values, access permissions, reset values, and write side effects must be resolved from hardware specs, generated enum headers, or the surrounding driver code.
- The final per-file analysis should reconcile this chunk with adjacent chunks to describe the complete repeated DSC/HPO/HDMI stream encoder register coverage for `dcn_3_6_0_sh_mask.h`.


### chunk_81251687c243_0021 lines 49515-51913

# Chunk Research: chunk_81251687c243_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 49515-51913

## Scope

This chunk is a generated-style AMD DCN 3.6 register shift/mask header segment. It contains only C preprocessor constants for packed hardware register fields: no functions, structs, storage definitions, executable statements, loops, or branches.

The range starts inside `HDMI_TB_ENC_ENCRYPTION_CONTROL` at the `HDMI_EESS_WHEN_AVMUTE` shift and then covers the tail of the HDMI tribyte encoder block. It continues through HPO DisplayPort stream encoder instance 0 and instance 1 groups, then begins instance 2. The range ends inside `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11`, after only two shift definitions for that register.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible register-family surface includes:

- HDMI tribyte encoder tail fields for EESS encryption enable/AVMUTE behavior, borrow/skip mode, input FIFO error status, and CRC tribyte result.
- `DP_STREAM_ENC0`, `DP_STREAM_ENC1`, and the start of `DP_STREAM_ENC2` stream encoder controls for clock enables/source-on bits, pixel/audio stream input muxing, clock-ramp-adjuster FIFO status/control, and spare full-width fields.
- `APG0`, `APG1`, and `APG2` audio packet generator controls for reset, enable, DP audio stream ID, ASP channel-count override, debug audio generation, ACP/audio-info source selection, audio CRC setup/result, status bits, memory power, and spare fields.
- `DME6`, `DME7`, and `DME8` display metadata engine controls for metadata HUBP requestor ID, enable, stream type, double-buffer pending/taken/clear/disable state, missed-transmission status/clear, and DME memory power state.
- `VPG6`, `VPG7`, and `VPG8` video packet generator controls for generic packet indexed data access, frame-update and immediate-update triggers/pending status for generic packets 0-14, generic conflict/lock status, memory power, ISRC indexed data, and MPEG info bytes/update.
- Complete `DP_SYM32_ENC0` and `DP_SYM32_ENC1` symbol encoder field sets for enable/reset, video FIFO, MSA and pixel-format double buffering, pixel format, MSA payload words, hblank control, generic SDP packet controls 0-14, SDP stream/audio/metadata control, video MSA/VBID/stream/panel replay controls, video CRC controls/results/status, symbol count, memory power, spare, and extended CRC results.
- Partial `DP_SYM32_ENC2` symbol encoder fields through video MSA registers, pixel format, hblank control, and generic SDP packet controls 0-10 plus the first two shift definitions for control 11.

## Control Flow

There is no software control flow in this chunk. Runtime control flow exists only in driver code that includes this header and uses the macros with register read/modify/write helpers.

The implied hardware programming flow is:

1. Select the HPO DP stream/APG/DME/VPG/SYM32 encoder instance and register offset from the matching DCN 3.6 offset header.
2. Compose field values using these `__SHIFT` and `_MASK` definitions, usually through generated AMDGPU register-helper macros.
3. Write or read the hardware register through the DCN display engine access layer.
4. For status and pending fields, poll or clear according to the hardware sequence implemented outside this header.

The repeated instance layout suggests a mechanical hardware pipeline: stream encoder routes pixel/audio streams and clocks, APG emits audio packets, DME supplies metadata packets, VPG manages generic/ISRC/MPEG sideband packets, and DP SYM32 encoders serialize video, MSA, SDP, audio, metadata, CRC, and symbol-count state for each HPO DP stream.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with constants.

When used by consumers, the fields represent hardware state such as:

- Clock enable and active-clock-source status for stream encoders.
- Stream input mux selections for pixel and audio sources.
- FIFO enable/reset/read level/calibration/error state in the clock-ramp-adjuster path.
- APG reset/enable, stream ID, debug audio generation, packet source selection, CRC progress/results, audio/HBR enable status, FIFO overflow status/clear, and memory power state.
- DME metadata request ownership, enablement, double-buffer handshake state, missed-transmission state, and memory power state.
- VPG generic-packet indexed payload bytes, frame/immediate update requests and pending bits, generic-packet lock/conflict status/clear, sideband packet memory power, ISRC payload bytes, and MPEG info update state.
- DP SYM32 encoder reset/enable status, pixel-to-symbol FIFO state, MSA and pixel-format double-buffer state, pixel encoding/depth, MSA data words, generic SDP trigger/pending/deadline/line-number state, audio SDP controls, metadata-packet transmission settings, video stream/VBID/panel replay state, CRC capture, symbol count, memory power, and spare full-width fields.

Many fields are narrow bit ranges inside 32-bit registers. Others are full-width `0xFFFFFFFFL` fields, such as spare registers, MSA data words, CRC results, and selected counters. Consumers must preserve unrelated bits when performing read-modify-write operations.

## Dependencies

This header depends on the matching DCN 3.6 offset/address header for the actual register addresses. The mask file only defines bit layout, not register offsets, access types, reset values, or sequencing rules.

Runtime consumers depend on AMDGPU display-core register helper infrastructure, typically macros/functions that combine register offsets with `__SHIFT` and `_MASK` constants. Correct use also depends on hardware-specific DCN/HPO DP programming sequences outside this chunk.

The semantic source of truth for legal enumerations, read-only/write-only behavior, write-one-to-clear bits, polling requirements, power-domain dependencies, and double-buffer sequencing is not present in this file. Those details must come from the register specification or from the DCN code paths that program HPO DP streams, APG, DME, VPG, and SYM32 encoders.

## Risks And Invariants

- Boundary incompleteness: line 49515 starts after the first `HDMI_TB_ENC_ENCRYPTION_CONTROL` shift definition, and line 51913 ends before most of `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11`.
- Generated-header fragility: a wrong shift or mask will still compile but can silently corrupt hardware programming.
- Shift/mask pairing is mandatory. Similarly named instance macros such as `DP_STREAM_ENC0`, `DP_STREAM_ENC1`, `DP_STREAM_ENC2`, `APG0`, `APG1`, `APG2`, `VPG6`, `VPG7`, `VPG8`, and `DP_SYM32_ENC0..2` are easy to mix if code derives names mechanically.
- Repetition across instances is intentional. Instance 0 and 1 are complete and closely mirrored; instance 2 starts the same pattern but is incomplete in this chunk.
- GSP controls 0-14 repeat the same bit layout: continuous transmission enables, one-shot trigger/position, double buffering, payload size, SOF reference, missed-deadline/pending state, and transmission line number. Mechanical updates must preserve this repeated shape unless checked against the hardware register database.
- Status, pending, reset-done, overflow, conflict, missed-transmission, and clear bits may have access semantics that are not encoded by the macro names alone.
- High-bit and full-width masks use `L` constants such as `0xFFFFFFFFL`; consumers should avoid signedness assumptions outside the established register helper macros.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of the HDMI tribyte encoder block, including the missing `HDMI_TB_ENC_ENCRYPTION_CONTROL__HDMI_EESS_ENABLE__SHIFT` line and earlier CRC control/result context.
- Subsequent chunk is needed for the remainder of `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` and the rest of the instance 2 SYM32 encoder block.
- The matching DCN 3.6 offset header is required to map these field masks to concrete register offsets.
- Driver code outside this source range is required to determine which encoder instances are valid for a given ASIC, how stream/APG/DME/VPG/SYM32 blocks are sequenced, and which status bits require polling or explicit clearing.


### chunk_e57e656e4f3c_0022 lines 51914-54355

# Chunk Research: chunk_e57e656e4f3c_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 51914-54355

## Scope

This chunk is a generated-style AMD DCN 3.6.0 register shift/mask header section. It contains 2,113 `#define` entries for hardware register bit fields, almost entirely paired `__SHIFT` and `_MASK` constants. There are no C functions, structs, enums, conditionals, or executable statements in this line range.

The API surface is the preprocessor namespace consumed by AMD display register-access helpers. Callers name registers and fields through token-concatenating helpers, and those helpers resolve to symbols of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

The chunk starts inside the `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` group and ends inside the `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` group, so both boundaries require adjacent chunks for complete field coverage.

## APIs and Macro Surface

- `DP_SYM32_ENC2` definitions at lines 51914-52115 cover the tail of HPO DP symbol32 stream encoder 2. The visible fields include `SDP_GSP_CONTROL11-14`, SDP stream control, audio SDP control, metadata packet control, video MSA/VBID/stream/panel replay controls, video CRC control/results/status, symbol count control/status, memory power control, spare, and CRC result registers 2/3.
- `DP_STREAM_ENC3` at lines 52117-52170 defines stream encoder 3 clock gating/status, input mux, audio enable/source, clock-ramp FIFO status/control thresholds, FIFO overflow/status/clear fields, and a full-width spare register.
- `APG3` at lines 52172-52242 defines audio packet generator 3 controls: audio enable/channel count, compressed audio stream handling, debug packet generation, packet enable, audio CRC control/result/status fields, memory power state, and spare bits.
- `DME9` at lines 52244-52273 defines Display Micro Engine control/status fields and memory control fields, including soft reset/ready flags, clock enable/on indicators, halt/status bits, and memory low-power controls.
- `VPG9` at lines 52275-52454 defines video packet generator 9 generic packet access/data, GSP frame and immediate update control bitmaps, generic status, memory power, ISRC access/data, and MPEG info payload fields.
- `DP_SYM32_ENC3` at lines 52456-52977 mirrors a complete HPO DP symbol32 stream encoder instance. It includes control, FIFO, double-buffer, pixel format, MSA registers 0-8, hblank, GSP controls 0-14, SDP/audio/metadata controls, video timing/stream/panel replay controls, CRC control/results/status, symbol counting, memory power, spare, and additional CRC result registers.
- `DP_LINK_ENC0` and `DP_LINK_ENC1` at lines 52979-52988 and 53268-53277 define link encoder clock enable/status and full-width spare fields for two link encoder instances.
- `DP_DPHY_SYM320` and `DP_DPHY_SYM321` at lines 52990-53266 and 53279-53555 define two repeated DP DPHY symbol32 blocks. Each covers link/stream enable, lane enable count, encoder mode, status, SAT update and VC rate/count/status registers, training pattern configuration, PRBS/custom pattern registers, error status, symbol override, symbol count status/control, CRC config/status/count, and related interrupt or clear fields.
- `DCHVM` at lines 53557-53596 defines host-VM control, clock, memory, RIOMMU control, and RIOMMU status fields.
- `DLPC` at lines 53598-53641 defines display low-power controller enable/mode, current count, OPTC snapshot selection, power-up/resync controls, ZSC low-noise power-up, spare, and counter-init fields.
- `DPIA_MU` and DPIA glue/perf fields at lines 53643-53980 define global and per-port DPIA clock/reset controls, per-port TPI credit/status reporting, max credit count, interrupt status/control/ack, RBBMIF timeout and invalid-access diagnostics, microsecond reference controls, port adapter status, IO enable, debug control, six performance counter controls, perf counter index/data, and spare fields.
- `AZALIA_F2` codec endpoint fields at lines 53984-54355 define converter format/channel/digital controls, audio widget capability and stream-format parameters, pin response/configuration/status controls, speaker/channel allocation, downmix and ACP data windows, audio descriptors, multichannel enable/mute/channel IDs, lip-sync, HBR, sink info, IEC 60958 channel-status override fields, LPIB snapshot/data/timer, format change reporting, wireless display identification, remote keepalive, and the beginning of pin audio-widget capability masks.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The data flow is compile-time and indirect:

1. Display driver code selects a register and field through AMD register helper macros.
2. Those helpers concatenate tokens to form this header's `__SHIFT` and `_MASK` macro names.
3. The shift/mask pair is used to encode writes into, or decode reads from, memory-mapped hardware registers.

Most fields appear in strict pairs: one `__SHIFT` macro and one `_MASK` macro. Repeated hardware instances use numeric suffixes in the register prefix, such as `DP_SYM32_ENC2/3`, `DP_DPHY_SYM320/321`, `DP_LINK_ENC0/1`, `DPIA_PORT0-3`, and `DPIA_PERF_COUNT_CONTROL0-5`. This repetition is part of the API contract because downstream helper macros depend on exact token spelling.

## State Represented

The represented state is hardware register state, not local software state:

- DP stream and symbol32 encoder state covers clocking, stream muxing, audio enable/source, SDP/GSP packet scheduling, video stream enable/status, MSA/VBID timing, metadata packet timing, CRC generation/readback, symbol counters, and memory power state.
- APG/VPG/DME state covers audio/video packet generation, generic packet staging, CRC diagnostics, packet-update timing, memory low-power controls, DME readiness, and DME halt/status bits.
- DPHY state covers lane/link/stream enables, encoder mode, VC rate accounting, SAT status, training pattern and PRBS/custom symbol generation, error status, symbol override/counting, and CRC measurement.
- DCHVM/DLPC state covers display host-VM and low-power controller controls, clock/memory policy, RIOMMU diagnostics, power-up sequencing, and counter/snapshot controls.
- DPIA state covers per-port clock/reset readiness, TPI credit flow, interrupt/status/ack bits, RBBMIF timeout/invalid access reporting, microsecond reference setup, port adapter status, IO enable, and performance counter controls/results.
- AZALIA codec endpoint state covers converter stream format, channel stream IDs, digital converter flags, audio widget capabilities, pin response/configuration fields, HDMI/DP speaker/channel allocation, audio descriptor data, multichannel routing/mute, channel-status overrides, LPIB snapshots, coding type, format-change status, and keepalive capability.

## Dependencies

This `_sh_mask` header section depends on matching DCN 3.6.0 register address definitions and generated register lists elsewhere in the AMD display stack. The constants are useful only when paired with MMIO address macros and register access helpers that know how to map each block instance to the correct hardware address.

The chunk also depends on the naming convention used throughout AMD DC register code: register helpers assume exact macro suffixes for shifts and masks. A consumer may compile successfully against these definitions while still programming hardware incorrectly if a mask or shift is numerically wrong.

## Risks

- Boundary incompleteness: the first two shift fields for `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` are outside this chunk, while the final `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` mask set continues after this chunk.
- Generated macro drift: these constants must match the silicon register specification and companion address header. Manual edits are high risk because the C compiler cannot validate hardware bit semantics.
- Pairing assumptions: register helpers generally require both a `__SHIFT` and `_MASK` symbol for a field. Missing, misspelled, or split boundary pairs can break token concatenation or lead to incorrect register programming.
- Repeated-instance consistency: `DP_SYM32_ENC2/3`, `DP_DPHY_SYM320/321`, `DPIA_PORT0-3`, and `DPIA_PERF_COUNT_CONTROL0-5` are highly repetitive. A generation error in only one instance could produce pipe-specific or port-specific display failures.
- Status/clear semantics: many fields are status, pending, acknowledge, reset-done, overflow-clear, or invalid-access-clear bits. Treating these as ordinary configuration bits may lose events, clear diagnostics, or miss synchronization with frame boundaries.
- Wide and high-bit masks: fields such as full-width data/result masks (`0xFFFFFFFFL`) and bit 31 masks (`0x80000000L`) require callers to avoid signed-width assumptions when shifting, comparing, or storing values.

## Unresolved Cross-Chunk References

- `DP_SYM32_ENC2_DP_SYM32_ENC_SDP_GSP_CONTROL11` begins before line 51914. The `GSP_VIDEO_CONTINUOUS_TRANSMISSION_ENABLE` and `GSP_IDLE_CONTINUOUS_TRANSMISSION_ENABLE` shift fields are in the previous chunk.
- Earlier `DP_SYM32_ENC2` register groups, including the start of the encoder 2 block and GSP controls 0-10, are outside this chunk.
- `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` continues after line 54355. Its remaining masks, including output amplifier, amplifier override, stripe, processing widget, unsolicited response, connection list, digital, power, LR swap, delay, and type masks, are in the next chunk.
- Later `AZALIA_F2_CODEC_PIN_PARAMETER_*` groups continue beyond this chunk and are needed for complete pin capability reporting.
- Address definitions for every register named here are outside this `_sh_mask` line range and must be resolved from companion DCN 3.6.0 ASIC register headers.


### chunk_833f0cc0d541_0023 lines 54356-56859

# Chunk Research: chunk_833f0cc0d541_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 54356-56859

## Scope

This chunk is a generated-style slice of the AMD DCN 3.6.0 register shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, storage definitions, includes, conditionals, branches, loops, or executable statements are present.

The range starts in the middle of `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, after that register's shift definitions and first two mask definitions. It covers generic Azalia F2 codec descriptor/sink-info/input/root groups, CRC result groups, stream latency groups for streams 0-15, complete output endpoint 0 and endpoint 1 field layouts, and the beginning of output endpoint 2. The range ends inside `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` after only `DESCRIPTION0__SHIFT`; the remaining shifts and masks for that register continue after this chunk.

The visible range contains 2,038 `#define` lines: 1,014 `__SHIFT` definitions and 1,024 `_MASK` definitions. The ten-extra-mask imbalance is explained by the chunk boundaries: eleven mask definitions for the opening audio-widget-capabilities register have matching shifts before line 54356, while the final `SINK_INFO4__DESCRIPTION0__SHIFT` has its matching mask after line 56859.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: pre-shifted mask for that field.

Visible macro families include:

- Generic Azalia F2 pin/audio descriptor fields: tail masks for `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, full `AZALIA_F2_CODEC_PIN_PARAMETER_CAPABILITIES`, `CONNECTION_LIST_LENGTH`, and `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`.
- Generic sink-info fields: manufacturer ID, product ID, sink-description length, two 32-bit port ID values, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte-packed description registers.
- Controller CRC result fields: `AZALIA_INPUT_CRC0_CHANNEL0..7`, `AZALIA_INPUT_CRC1_CHANNEL0..7`, `AZALIA_CRC0_CHANNEL0..7`, and `AZALIA_CRC1_CHANNEL0..7`, each exposing full-width CRC values.
- Input F2 codec fields: input converter format, channel/stream ID, digital converter status/control bits, input converter capabilities, supported size/rates, stream formats, input pin widget/unsolicited/pin-sense/default-configuration fields, multichannel enables, HBR, LPIB snapshots, input status control, infoframe, channel status, and input pin capabilities.
- Root/function F2 codec fields: vendor/device ID, revision ID, subordinate node count, power state, subsystem ID response words, converter synchronization, function reset, group type, supported rates/formats, and supported power states.
- Stream instance fields for `AZF0STREAM0` through `AZF0STREAM15`: FIFO size, latency counter enable/clear/status, worst-case latency, cumulative latency, and cumulative request counters.
- Output endpoint 0 and endpoint 1 complete visible layouts: converter widget capabilities, converter format, channel/stream ID, digital converter fields, stream formats, supported size/rates, stripe control, ramp-rate control, GTC embedding and counter deltas, pin widget and pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable registers, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, default configuration, multichannel mode, IEC 60958 channel-status override registers, association info, digital output status, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Output endpoint 2 partial layout: converter and pin fields through `SINK_INFO3`, plus only the first shift macro for `SINK_INFO4`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated register-map order:

1. Finish generic F2 pin capability metadata and endpoint descriptor/sink-info indirect blocks.
2. Define Azalia controller CRC result windows.
3. Define F2 input codec and F2 root/function codec field layouts.
4. Define repeated stream telemetry blocks for streams 0-15.
5. Define repeated output endpoint layouts for endpoint 0, endpoint 1, and the visible beginning of endpoint 2.
6. Stop inside endpoint 2 sink-description byte packing.

Runtime sequencing is implemented by consumers that include this header, pair these field constants with register indices from the matching offset header, and perform MMIO or indexed endpoint register reads and writes.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or take locks.

When used by display/audio driver code, these constants describe hardware state such as audio converter format, stream/channel IDs, HDMI/DP pin capabilities, unsolicited response behavior, pin sense, speaker allocation, audio descriptor payloads, sink manufacturer/product/description data, LPIB snapshots, CRC results, latency counters, GTC timestamps, format-change status, keepalive, and audio enable/disable interrupt status.

Several fields are full 32-bit values (`0xFFFFFFFFL`), including CRC channels, LPIB values, timer snapshots, GTC deltas, port IDs, stream formats, and latency counters. Many others are byte-, nibble-, or single-bit fields packed into shared registers. Consumer code must preserve unrelated bits during read-modify-write operations and must know from hardware docs or driver logic whether status fields are read-only, sticky, self-clearing, or write-one-to-clear.

## Dependencies

- The matching register/index header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`. Examples visible there include `ixAZALIA_F2_CODEC_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM15_AZALIA_FIFO_SIZE_CONTROL`, and `ixAZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`.
- AMDGPU display register helpers and generated register tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Azalia endpoint access depends on the surrounding indirect endpoint/controller register model: this header supplies field layout only, not endpoint selection, indexed access mechanics, valid values, or programming order.
- Semantic details such as reset values, access permissions, interrupt clear behavior, legal stream formats, and valid HDMI/DP audio descriptor encodings are external to this macro-only header.

## Risks And Invariants

- Generated-header fidelity is the main invariant. A wrong bit number, mask width, endpoint prefix, stream number, or field suffix can compile successfully while causing incorrect hardware programming.
- Shift/mask pairing must be preserved across chunk boundaries. The local shift/mask count mismatch is expected from the opening and closing split registers, but internal unpaired definitions would be a register database or generation defect.
- Endpoint layouts are highly repetitive. Endpoint 0 and endpoint 1 are complete in this range; endpoint 2 is partial and must not be treated as complete by a chunk-local audit.
- Similar names across generic `AZALIA_F2_*`, `AZF0ENDPOINTN_*`, `AZF0STREAMN_*`, and `AZALIA_INPUT_CRC*` groups are not interchangeable. Consumers must pair field macros with the matching register index from the offset header.
- High-bit masks such as `0x80000000L` and full-width masks rely on 32-bit register semantics. Callers should avoid signedness surprises in wider C expressions.
- The macros do not encode hardware access type or ordering constraints. Interrupt/status fields, hot-plug controls, LPIB snapshot locks, GTC embedding, and clock-gating repeat-disable bits need consumer-side sequencing and polling rules.

## Unresolved Cross-Chunk References

- Lines before 54356 contain the comment, all shift definitions, and first two mask definitions for `AZALIA_F2_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`.
- Lines after 56859 contain the remaining `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` fields, later endpoint 2 sink-info/tail fields, and likely subsequent endpoint instances.
- File-level license text, include guard, earlier generated register families, later generated register families, and closing preprocessor directives are outside this range.
- `dcn_3_6_0_offset.h` is required to map these field constants to actual register indices and address spaces.
- Driver code outside this slice is required to determine endpoint selection, locking, register programming order, valid field values, polling, and interrupt clear behavior.


### chunk_c834f0dff40a_0024 lines 56860-59229

# Chunk Research: chunk_c834f0dff40a_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 56860-59229

## Scope

This chunk is a generated DCN 3.6.0 shift/mask header slice for Azalia function-0 endpoint indirect register fields. It starts in the middle of the `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4` block, covers the rest of endpoint 2, complete endpoint 3 and endpoint 4 blocks, a complete endpoint 5 block, and the beginning of endpoint 6 through `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`.

The range is preprocessor data only. It contains no functions, structs, enums, inline helpers, executable statements, or direct MMIO access. The visible API consists of 2,051 `#define` directives that expose bit positions and masks for generated register-field names.

## APIs And Data Defined

- The public API is the generated macro naming contract `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>__SHIFT` and `AZF0ENDPOINT<n>_<REGISTER>__<FIELD>_MASK`.
- All visible macros define compile-time constants: shift counts such as `0x0`, `0x8`, `0x10`, `0x18`, and bit masks such as `0x00000001L`, `0x000000FFL`, `0x0000FF00L`, `0xFFFFFFFFL`, and `0x80000000L`.
- Endpoint 2 coverage is a tail fragment: sink description bytes, hot-plug/audio-enable control, unsolicited-response forcing, configuration-default response fields, multichannel controls, IEC 60958 channel-status override fields, association info, digital output status, LPIB snapshot/state fields, coding type, format-change status, wireless-display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Endpoint 3 and endpoint 4 each expose the same broad register-field groups: converter audio widget capabilities, converter format and channel/stream controls, digital converter controls, supported stream formats and sample sizes/rates, stripe/ramp/GTC controls, pin widget capabilities, unsolicited-response and pin-sense fields, widget and speaker mapping controls, ACP packet fields, audio descriptor slots 0-13, multichannel enable/mute/channel-id fields, lipsync and HBR fields, sink identity/description/port-id fields, hot-plug/audio-enable state, configuration-default fields, channel-status overrides 0-8, association info, output-active state, LPIB fields, coding type, format-change fields, wireless display identification, remote keepalive, audio interrupt status, and endpoint clock-gating repeat disable.
- Endpoint 5 mirrors the endpoint 3/4 layout but includes an extra visible `AZF0ENDPOINT5_AZALIA_F0_CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` block. That block defines `GTC_OFFSET_DEBUG` at shift `0x0` with mask `0xFFFFFFFFL`.
- Endpoint 6 coverage starts at its address-block marker and continues through converter fields, pin fields, audio descriptors, multichannel and sink fields, hot-plug/configuration fields, and the first five IEC 60958 channel-status override blocks. The chunk ends at `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_CGMS_A_VALID_MASK`; `CODEC_CS_OVERRIDE_5` and later endpoint 6 fields are outside this range.
- Address-block comments mark endpoint transitions at lines 57075, 57635, 58195, and 58756 for `azf0endpoint3_endpointind` through `azf0endpoint6_endpointind`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated field-definition table consumed through macro expansion.

The typical consuming flow is:

1. DCN36 code includes `dcn_3_6_0_offset.h` and this matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros or field helper macros paste a register token and field token into `REG__FIELD_MASK` or `REG__FIELD__SHIFT` names.
3. Helpers use the shift and mask constants to construct, extract, or update bitfields in values read from or written to MMIO registers.
4. The actual control decisions occur in consumer code, while this header supplies the bit layout contract.

Incorrect constants in this chunk can indirectly change control flow in consumers by causing field extraction tests to read the wrong bit, or by causing update helpers to set/clear the wrong hardware field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants describe hardware state fields in Azalia endpoint converter and codec pin registers.
- Hardware state represented here includes stream format/channel binding, digital converter state, GTC timing metadata, pin sense and unsolicited response state, channel/speaker allocation, ACP data bytes, audio descriptor bytes, multichannel enable/mute/channel IDs, display-audio lipsync, high bit-rate audio capability/enablement, sink identity and text description bytes, hot-plug and audio-enabled state, default pin configuration, IEC 60958 channel-status override values, association metadata, LPIB snapshot and timer values, coding type, format-change status, wireless-display identification, remote keepalive, interrupt status, and endpoint clock-gating repeat-disable state.
- Endpoint instance number is part of the data contract. The same field spelling under `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, or `AZF0ENDPOINT6` refers to a different hardware endpoint.
- Many 8-bit byte lanes use the repeated mask pattern `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`; consumers depend on the matching shift/mask pair rather than deriving it dynamically.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header with `dcn_3_6_0_offset.h` and then includes `reg_helper.h`, making these field macros available to DCN36 resource/register-table setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and uses `FD_MASK(reg, field)` / `FD_SHIFT(reg, field)` style expansion when building DMUB register metadata.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header alongside the offset header for interrupt-service register access.
- The companion offset definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`; this chunk only supplies field positions and masks, not register addresses or base indices.
- Runtime read/modify/write behavior depends on AMD display register helpers such as `BASE(...)`, `REG_OFFSET_EXP(...)`, `FD_MASK(...)`, `FD_SHIFT(...)`, and the wider DC/DCE audio, AFMT, DIO, IRQ, and DMUB infrastructure.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift still compiles but can silently update or test the wrong hardware bit.
- Shift/mask pairs must remain consistent. For example, byte-lane fields with shift `0x8` must pair with `0x0000FF00L`, and high-bit controls such as `AUDIO_ENABLED` at shift `0x1f` must pair with `0x80000000L`.
- The generated endpoint repetition is intentional. Bulk refactors that deduplicate endpoint 3/4/5/6 names would break token-pasting consumers that require exact macro identifiers.
- The endpoint 5-only `CODEC_CONVERTER_CONTROL_GTC_OFFSET_DEBUG` block is a visible asymmetry in this chunk. Validators should not assume identical register-block counts for every endpoint without checking the generated register database.
- The chunk begins and ends inside register blocks. Line 56860 starts after the first `SINK_INFO4` shift line for endpoint 2, and line 59229 ends before the endpoint 6 `CODEC_CS_OVERRIDE_5` block. Chunk-local analysis must account for these boundary splits.
- All macros use unsuffixed integer-looking hex constants with an `L` suffix for masks. Changing suffixes or widths can alter type behavior in preprocessor expressions on some build targets.
- Because this is generated hardware-description material, manual edits are high risk unless they come from a documented hardware database correction.

## Unresolved Cross-Chunk References

- Lines before 56860 contain the start of endpoint 2 and the earlier fields of `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO4`, including `DESCRIPTION0__SHIFT`.
- Lines after 59229 contain the remainder of endpoint 6, starting with `AZF0ENDPOINT6_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_5`, and likely continue through the rest of the endpoint 6 pin/status fields and later header content.
- Register addresses and endpoint indirect indices are outside this chunk and require `dcn_3_6_0_offset.h`.
- Exact runtime users of each Azalia audio field are outside this chunk; the visible dependencies only show that DCN36 resource, DMUB, and IRQ code include the header.
- Hardware meaning for field values, reset values, access permissions, and whether each field is read-only, write-only, or write-1-clear is not encoded in this shift/mask header.


### chunk_4b250dd83f0a_0025 lines 59230-61515

# Chunk Research: chunk_4b250dd83f0a_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 59230-61515

## Scope

This chunk is a generated register field shift/mask section for DCN 3.6 Azalia audio codec endpoint registers. It contains 2026 preprocessor definitions and no executable C functions, structs, enums, include directives, or inline helpers. The exposed API surface is a set of `#define` constants consumed by other AMDGPU DCN display/audio code when constructing, masking, or decoding register values.

The chunk starts in the middle of the `AZF0ENDPOINT6` output endpoint register group, covers the complete `AZF0ENDPOINT7` output endpoint group, covers complete input endpoint groups `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT5`, and ends in the middle of the `AZF0INPUTENDPOINT6` group.

## APIs and Register Macro Surface

Every definition follows the generated naming pattern:

`<REGISTER_OR_BLOCK>__<FIELD>__SHIFT`

or:

`<REGISTER_OR_BLOCK>__<FIELD>_MASK`

The `_SHIFT` macros provide bit offsets and the `_MASK` macros provide bit masks with an `L` suffix. Callers are expected to combine these with the matching register address definitions from neighboring DCN 3.6 ASIC register headers and with AMDGPU register access helpers/macros outside this chunk.

Visible register groups include:

- `AZF0ENDPOINT6_AZALIA_F0_*`: trailing output endpoint 6 pin/control/status fields beginning at `PIN_CONTROL_CODEC_CS_OVERRIDE_5`, including channel-status override words, association info, digital output status, LPIB snapshots, coding type, format-change state, wireless display identification, remote keepalive, audio enable/disable/format-change interrupt status, and endpoint fine-grain clock-gating repeat disable.
- `AZF0ENDPOINT7_AZALIA_F0_*`: a full output endpoint 7 register field set. It includes converter capabilities and format control, stream/channel IDs, digital converter control, stream format and supported size/rate parameters, stripe/ramp/GTC controls, pin capabilities, unsolicited response control, pin sense, widget control, speaker/channel controls, ACP data, audio descriptors 0-13, multichannel enable banks, lipsync and HBR response, sink info registers, hot-plug control, configuration defaults, IEC 60958 channel-status overrides, association info, LPIB snapshots, output status, format-change handling, wireless display identification, remote keepalive, audio interrupt status, and endpoint FGCG repeat disable.
- `AZF0INPUTENDPOINT0_AZALIA_F0_*` through `AZF0INPUTENDPOINT5_AZALIA_F0_*`: repeated full input endpoint field sets. Each includes input converter capabilities and format control, stream/channel ID, digital converter control, stream format capabilities, supported size/rate fields, input pin capabilities, pin control, multichannel enable banks, HBR response, channel allocation, hot-plug control, unsolicited response force, configuration default fields, LPIB snapshot fields, input status control, and HDMI/DP-style audio infoframe fields.
- `AZF0INPUTENDPOINT6_AZALIA_F0_*`: beginning of input endpoint 6. This chunk covers the input converter fields and starts `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, but the mask definitions for that pin-capability block continue past the chunk end.

Important field families visible in this chunk:

- Audio format fields: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, stream/channel IDs, supported stream formats, supported rate and bit-depth capabilities.
- Digital converter fields: `DIGEN`, validity/configuration bits, pre-emphasis, copyright/non-audio/professional flags, channel status category code (`CC`), and keepalive.
- Endpoint/pin presence and capability fields: connection-list, digital, power-control, latency/delay, pin-capabilities, `PRESENCE_DETECT_CAPABILITY`, ELD-valid, DP/HBR, HDMI, channel allocation, and configuration default bitfields.
- Multichannel routing fields: enable, mute, and channel ID fields for channels 0-7 split across two multichannel enable registers.
- Runtime status/interrupt fields: output/input activity, format-change notification, audio enabled/disabled/format changed flags and masks, unsolicited response force/payload, hot-plug audio enable, and LPIB snapshot state.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the tail of output endpoint 6.
2. Introduce `addressBlock: azf0endpoint7_endpointind`.
3. Emit all output endpoint 7 field constants in register order.
4. Introduce input endpoint address blocks 0 through 6.
5. Emit repeated input endpoint field constants for each block in endpoint order.

Any behavior comes from external code that includes this header and uses the masks/shifts to program hardware registers. This chunk itself performs no branching, reads, writes, initialization, validation, or locking.

## State and Data Model

The state modeled here is hardware register bit layout, not software-owned state. Each register field is represented by a pair of immutable preprocessor constants:

- A shift constant giving the least significant bit position.
- A mask constant giving the occupied bits in the register value.

The macros are compile-time constants and do not store data. Their correctness depends on alignment with the DCN 3.6 hardware specification and with the matching register address definitions elsewhere in the ASIC register headers.

The repeated endpoint structure is a notable data-model signal: output endpoints 6 and 7 and input endpoints 0-6 expose mostly parallel codec/converter/pin-control concepts, but with output-specific additions such as sink info, ACP data, audio descriptors, and IEC 60958 channel-status override fields.

## Dependencies and Integration

This header chunk depends on generated naming consistency across the AMDGPU ASIC register headers:

- Register address/offset definitions for the same `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` names are expected in companion DCN 3.6 register definition headers.
- Driver code typically depends on matching `_SHIFT` and `_MASK` symbols by name when using common bitfield helpers.
- The values are hardware ABI data: other chunks in this same file define adjacent endpoints and field blocks, and source files under the AMD display/audio driver tree likely include this header indirectly through generated DCN register include stacks.

There are no local includes or explicit type dependencies in this line range.

## Risks

- Generated macro correctness is critical. A wrong mask or shift silently programs or decodes the wrong hardware bits and would not be caught by C type checking.
- The file contains many near-identical endpoint blocks. Copy/generation drift between endpoints could be hard to detect by review, especially for fields whose names differ only by endpoint number.
- Some field names include repeated tokens such as `AUDIO_ENABLED_MASK_MASK`, where the first `MASK` is part of the field name and the second is the macro suffix. This is valid but can confuse search scripts or simplistic macro-name parsers.
- Masks use long integer constants with an `L` suffix. Consumers must avoid assumptions about signedness or width outside the usual register helper conventions.
- This chunk begins and ends inside larger endpoint definitions. A chunk-only reader must not infer that endpoint 6 or endpoint 6 input definitions are complete from this report.
- Because this is a generated hardware header, manual edits are high risk unless synchronized with the generator and hardware register source data.

## Unresolved Cross-Chunk References

- Lines before 59230 contain earlier `AZF0ENDPOINT6` output endpoint fields, including the beginning of the IEC 60958 channel-status override sequence. This chunk only sees override registers 5-8 and the following endpoint 6 tail.
- Lines after 61515 continue `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; this chunk stops after the first mask in that block, so the rest of the masks and the remaining input endpoint 6 registers are unresolved here.
- The matching register address definitions are not visible in this chunk. Validation of whether every mask/shift pair has a corresponding register offset must be performed against companion generated headers or other chunks.
- Uses of these macros by AMDGPU display/audio implementation code are outside this chunk. This report cannot identify which fields are actively programmed, read-only, write-only, or unused by the driver without cross-referencing consumers.


### chunk_1d0925fd08ed_0026 lines 61516-61940

# Chunk Research: chunk_1d0925fd08ed_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`  
Line range: 61516-61940

## Scope

This chunk is the tail of the generated DCN 3.6.0 ASIC register shift/mask header. It contains only preprocessor constants: no functions, structs, enums, executable statements, or storage definitions are introduced. The visible API surface is a set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for Azalia F0 codec input endpoint register fields.

The chunk starts in the middle of the `AZF0INPUTENDPOINT6` input-pin audio-widget-capability block, completes the rest of endpoint 6 input-pin register field macros, defines the full visible `AZF0INPUTENDPOINT7` input converter/input pin field mask set, and closes the file's include guard with `#endif`.

## APIs And Constants

All exported names are C preprocessor macros consumed by other AMDGPU/DCN code that builds register values or extracts fields. Naming follows the generated register convention:

- `AZF0INPUTENDPOINT<n>_<REGISTER>__FIELD__SHIFT` gives the field lsb position.
- `AZF0INPUTENDPOINT<n>_<REGISTER>__FIELD_MASK` gives the field mask as a long integer literal.

Endpoint 6 content in this chunk:

- Completes `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` masks for input/output amplifier presence, amplifier override, stripe, processing-widget, unsolicited response capability, connection list, digital, power control, LR swap, delay, and type.
- Defines endpoint 6 input-pin parameter capability fields: impedance sense, trigger required, jack detection, headphone drive, output/input capable, balanced I/O pins, HDMI, VREF control, EAPD capable, and DP.
- Defines endpoint 6 input-pin controls for unsolicited response, input pin sense, widget input enable, multichannel enable groups 0-3 and 4-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response, default configuration response, LPIB snapshot/position/timer snapshot, input status, and infoframe state.

Endpoint 7 content in this chunk begins at the `azf0inputendpoint7_inputendpointind` address block and includes:

- Input converter audio widget capabilities, including format override in addition to the common widget capability bits.
- Input converter format selection fields: number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Converter channel/stream ID fields.
- Digital converter control bits: `DIGEN`, validity/configuration/pre-emphasis/copy/non-audio/professional/level fields, channel status `CC`, and keepalive.
- Stream format and supported size/rate parameter masks.
- Input pin audio widget capabilities and pin capabilities.
- Input pin control fields mirroring endpoint 6 for unsolicited responses, pin sense, widget control, multichannel routing, HBR, channel allocation, hot-plug/audio enable, forced unsolicited responses, default configuration, LPIB, input status, and infoframe data.

The final `#endif` closes the include guard opened earlier in the file.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow effect is the closing preprocessor directive at line 61940. All other lines are unconditional macro definitions within the header's surrounding include guard.

Consumers supply control flow externally by using these constants with register read/write helpers, bitfield packing helpers, or direct masking/shifting. This chunk does not define those helper APIs.

## State And Data Model

The represented state is hardware register bit layout, not C-owned memory:

- Endpoint 6 and endpoint 7 model separate Azalia F0 codec input endpoints.
- Each register field is represented by a pair of constants for extraction or construction.
- Multichannel enable registers pack four channels per register. `MULTICHANNEL_ENABLE` covers channels 0-3 and `MULTICHANNEL_ENABLE2` covers channels 4-7, with enable, mute, and 4-bit channel-id fields repeated every byte.
- Several masks intentionally cover full 32-bit values, such as stream formats, LPIB, and LPIB timer snapshots.
- High-bit fields such as presence detect, audio enabled, and infoframe valid use `0x80000000L`, so users must preserve unsigned/width expectations when performing arithmetic or comparisons.

No mutable state, initialization order, locking, or lifetime rules exist in this header chunk.

## Dependencies

Visible dependencies are implicit:

- The macros depend on the register-address and register-name definitions in other generated ASIC headers, likely neighboring `dcn_3_6_0_*` files and earlier sections of this same header.
- The naming contract depends on AMDGPU/DCN register access code that knows how to combine register addresses with these mask/shift constants.
- The values are hardware-spec generated constants for DCN 3.6.0 Azalia audio input endpoint blocks; correctness depends on the upstream register database rather than local handwritten logic.

This chunk itself includes no headers and refers to no C symbols outside its macro names.

## Risks

- Because this is generated register metadata, a single incorrect mask or shift silently corrupts hardware register programming or field decoding. There is no type checking around the macros.
- The chunk starts mid-block for endpoint 6, so endpoint 6 audio-widget-capability shifts and the first mask in that block are defined in the previous chunk. A merged report must join those definitions before treating endpoint 6 coverage as complete.
- The endpoint 6 and endpoint 7 blocks are highly repetitive. Copy/paste or generator drift can create endpoint-specific mismatches that are hard to notice by review.
- The `L` suffix and masks touching bit 31 can have signedness-sensitive behavior if consumers use signed `long` or compare after integer promotion on unusual ABIs. Kernel code normally uses fixed-width or unsigned register types, but the macro literals themselves do not enforce that.
- The closing `#endif` means any generated append after this chunk would be outside the include guard unless the guard structure is intentionally reopened elsewhere.

## Unresolved Cross-Chunk References

- The include guard name and opening preprocessor directives are outside this chunk.
- Endpoint 6 input converter definitions and the opening part of `AZF0INPUTENDPOINT6_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are in earlier chunks.
- Register address macros corresponding to these shift/mask macros are outside this chunk, probably earlier in this file or in a companion offset/header file.
- Actual call sites that read/write these Azalia endpoint registers are outside this header and are needed to determine which fields are actively used by the driver.

