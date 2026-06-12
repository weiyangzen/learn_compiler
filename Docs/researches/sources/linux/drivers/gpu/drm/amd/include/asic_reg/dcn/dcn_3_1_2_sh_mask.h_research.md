# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d7b2ee6fe037_0001: lines 1-2467
- chunk_07d1486caadc_0002: lines 2468-4752
- chunk_8aede5ec886f_0003: lines 4753-7221
- chunk_ab74892cd841_0004: lines 7222-9890
- chunk_8aa6842baf78_0005: lines 9891-12405
- chunk_42add36f2898_0006: lines 12406-14933
- chunk_e5393c4c91a1_0007: lines 14934-17446
- chunk_3b7c020ed295_0008: lines 17447-19958
- chunk_1c1c7fe9d7fd_0009: lines 19959-22467
- chunk_858ca6ababb8_0010: lines 22468-24989
- chunk_823001fd0893_0011: lines 24990-27516
- chunk_d3b3fb169cb7_0012: lines 27517-30083
- chunk_26de9abab4f1_0013: lines 30084-32552
- chunk_2f13364443b7_0014: lines 32553-34987
- chunk_3e4facec7674_0015: lines 34988-37388
- chunk_1764bf9b62a6_0016: lines 37389-39778
- chunk_c216d60921b8_0017: lines 39779-42195
- chunk_f4ef2c0db61c_0018: lines 42196-44550
- chunk_387b6971314a_0019: lines 44551-47061
- chunk_0aebfdec1623_0020: lines 47062-49492
- chunk_08a45b7075ef_0021: lines 49493-51888
- chunk_9f4b7fd6f2da_0022: lines 51889-54498
- chunk_841f58b05c0c_0023: lines 54499-56868
- chunk_26d3385b39d4_0024: lines 56869-59215
- chunk_28d1bdce242a_0025: lines 59216-60782

## Synthesized Findings

### chunk_d7b2ee6fe037_0001 lines 1-2467

# Chunk Research: chunk_d7b2ee6fe037_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 1-2467

## Scope

This chunk is the opening slice of the generated DCN 3.1.2 shift/mask header. It contains the AMD MIT-style license, opens the `_dcn_3_1_2_SH_MASK_HEADER` include guard, and then defines C preprocessor constants for hardware register bitfields.

The range is data-only preprocessor content. It contains no structs, functions, enums, inline helpers, storage definitions, or executable statements. Each register field is represented by a `__SHIFT` macro and usually a matching `_MASK` macro. Within this chunk there are 2,150 visible `#define` lines: the include guard, 1,076 field shift definitions, and 1,073 complete field mask definitions. The shift/mask count mismatch is expected for this chunk because it ends in the middle of `DMCU_PERFMON_INTERRUPT_STATUS3`.

Major address blocks visible in this range are:

- `dce_dc_hda_azcontroller_azdec`, `dce_dc_hda_azendpoint_azdec`, and `dce_dc_hda_azinputendpoint_azdec` for Azalia/HDA controller and endpoint command, response, DMA, CORB, RIRB, stream, interrupt, and wall-clock fields.
- `dce_dc_mmhubbub_vga_dispdec` for legacy VGA memory-page, CRTC, sequencer, graphics, attribute, DAC, and general status/control fields.
- `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec` for display clock generation, DTO programming, pixel-rate control, clock gating, soft reset, symbol clocks, audio DTOs, VSYNC counters, and related performance controls.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec` for two repeated DC performance monitor register layouts.
- `dce_dc_dmu_dmcu_dispdec` for DMCU control/status, firmware addresses/checksums, RAM access, internal interrupts, static-screen interrupts, host/uC routing masks, scratch/communication registers, and the start of DMCU perfmon interrupt status fields.

## APIs And Data Defined

The public API is a generated set of macro names consumed by token-pasting register access code. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.

Important visible register families include:

- HDA/Azalia controller fields for global capabilities/control/status, stream interrupt enable/status bits for streams 0-15, stream synchronization, CORB/RIRB base pointers and DMA enables, immediate command interfaces, DMA position buffer addresses, and endpoint immediate command indexes.
- VGA fields for read/write page addresses, indexed CRTC/SEQ/GRPH data ports, DAC indexes/data, general mode/status bits, attribute data/index fields, and mirrored `_1` aliases for a second subset.
- DCCG fields for PHY PLL pixel-clock resync controls, DP/DTB/DSC/DPP/HDMI/audio DTO phase and modulo values, clock source selection, clock enable/disable controls, reference-clock and DPPCLK clock-gating delay fields, DISPCLK ramp/error controls, GTC and display-stream clock controls, VSYNC latch/counter/interrupt controls, and DCCG soft reset bits.
- DC perfmon fields for counter event selection, counted-value source/type, increment mode, hardware start/stop controls, interrupt enable/status/ack bits, per-counter state fields, high/low value reads, and control-selection fields. The perfmon0 and perfmon1 blocks repeat the same shape with different prefixes.
- DMCU fields for uC reset/enable/gating, firmware program-counter/start/end/ISR addresses, firmware checksum registers, ERAM/IRAM host access controls, software/internal interrupt triggering, internal interrupt status bits, static-screen interrupt status/clear bits, broad display/DCPG/VBLANK interrupt status and routing masks, master/slave mailbox byte fields, communication interrupt controls, and DMCU perfmon interrupt status bits.

These macros pair with the sibling offset header `dcn_3_1_2_offset.h`. The offset header identifies which MMIO register to access; this file identifies which bits inside that register are manipulated or decoded.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly through register helper macros and register tables in consuming C files.

The usual consuming flow is:

1. DCN 3.1 code includes `yellow_carp_offset.h`, `dcn/dcn_3_1_2_offset.h`, and this shift/mask header.
2. A register list or helper macro token-pastes a register/field symbol into these macro names.
3. Register helpers use the shift and mask values to read, write, update, or decode a bitfield in an MMIO register.
4. The hardware-visible result controls display clocking, audio command rings, interrupts, DMCU firmware control, perfmon counters, VGA compatibility paths, and related display state.

Because the file is only macro data, branch decisions and polling loops live outside this chunk. A wrong macro here can still redirect those external flows by setting, clearing, testing, or acknowledging the wrong hardware bit.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes by itself. Its constants describe hardware state layout.

State affected by consumers includes:

- HDA controller state such as command transport rings, response buffers, stream interrupts, DMA position buffers, and unsolicited-response enablement.
- Legacy VGA register state and aliases used by compatibility display paths.
- DCCG clock state including DISPCLK/DPPCLK/DSCCLK DTOs, DP DTOs, symbol clock controls, pixel-clock resync, root clock gates, and soft resets.
- DCCG and DC perfmon counter setup, run/stop behavior, interrupt status/acknowledge state, and high/low counter reads.
- DMCU execution and firmware state, including reset/enable bits, firmware address/checksum fields, ERAM/IRAM host access, uC/internal interrupt status, static-screen interrupts, DCPG and VBLANK routing, mailbox communication bytes, and perfmon interrupt aggregation.

Many status and clear fields intentionally share the same bit position and mask, for example `*_INT_OCCURRED` and `*_INT_CLEAR` or perfmon `*_INTERRUPT` and `*_INTERRUPT_CLEAR` definitions. Consumers must know whether a field is read-only status, write-one-to-clear, an enable bit, or a data field from the hardware specification and surrounding driver code.

## Dependencies

Visible direct in-tree consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes this header alongside `dcn_3_1_2_offset.h` for DCN31 resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, which includes this header for interrupt source/status programming.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, which includes this header and builds DMUB DCN31 register address tables with offset/base macros.

Other dependencies are implied by the generated register stack:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the corresponding `mm...` register offsets and `*_BASE_IDX` selectors.
- `yellow_carp_offset.h` supplies ASIC base-address information used with these DCN 3.1.2 registers.
- Register helper code such as `reg_helper.h`, `dmub_reg.h`, and DC/DAL MMIO read-modify-write helpers supply the operations that apply these masks and shifts.
- Hardware naming and layout are generated from AMD ASIC register descriptions; the generator/source database is not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect shift or mask can make callers program a wrong bitfield while still compiling cleanly.
- Shift and mask macros must remain paired by exact token spelling. Token-pasting call sites depend on names like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Some fields intentionally alias the same bit for status and clear semantics. Automated duplicate-mask checks must not classify all aliases as errors.
- Several blocks are repeated by instance or unit number: HDA controller 0/1, OTG0-3 pixel-rate controls, DP/DTB DTO0-3, DSCCLK/DPPCLK channels, perfmon0/1, HUBP/DPP interrupt groups, and DMCU display-domain interrupts. Copy/paste or generator drift between instances would be hard to notice in compile tests.
- The header opens an include guard in this chunk, but the guard closes far later in the file. This range is not a standalone compilable header.
- This chunk ends before all masks for `DMCU_PERFMON_INTERRUPT_STATUS3` are visible, so chunk-local pair-count validation must account for the cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines after 2467 contain the remaining `DMCU_PERFMON_INTERRUPT_STATUS3` masks, starting with `DMCU_PERFMON_INTERRUPT_STATUS3__DPP6_PERFMON_COUNTER_INT_CLEAR_MASK` and `DPP7` masks, then `DMCU_PERFMON_INTERRUPT_STATUS4` and later register blocks.
- The closing `#endif` for `_dcn_3_1_2_SH_MASK_HEADER` is outside this chunk.
- Full file-level coverage is needed to verify that every shifted field in this header has a matching mask and that every register in `dcn_3_1_2_offset.h` has all expected field definitions.
- Field access semantics, polling behavior, and interrupt clear ordering are in consumers outside this generated header, especially DCN31 resource, IRQ, DCCG, DMUB/DMCU, audio, and perfmon code.
- Absolute MMIO addresses cannot be resolved from this chunk alone; they require `dcn_3_1_2_offset.h`, base-address headers, and the `BASE(...)`/register-helper machinery used by the callers.


### chunk_07d1486caadc_0002 lines 2468-4752

# Chunk Research: chunk_07d1486caadc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 2468-4752

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register field header slice. It contains only C preprocessor constants: register-field bit shifts named `...__SHIFT` and corresponding bit masks named `..._MASK`. There are no functions, structs, enums, storage definitions, or executable statements in the visible range.

The range starts in the tail of `DMCU_PERFMON_INTERRUPT_STATUS3`, immediately after earlier DPP performance monitor status fields from the prior chunk. It then covers DMCU performance interrupt status/routing, DPRX interrupt status/routing, DMCU continuation interrupt registers, RBBMIF timeout/control fields, DC perfmon2 control/state/value fields, GPU timer read/start-position fields, a long display interrupt status continuation chain, and the beginning of interrupt destination routing fields. The range ends inside the first three `DCPG_INTERRUPT_DEST` shift macros; the rest of that register and following destination registers continue in the next chunk.

## APIs and Macro Surface

The public API surface of this chunk is the set of `#define` names consumed by AMDGPU display code through register accessor macros such as field update/read helpers. The chunk contributes 2,194 `#define` lines over 80 visible register blocks. Each field is represented as a compile-time constant pair or partial pair: a bit position and a bit mask for composing MMIO register values.

Major macro families in this line range include:

- `DMCU_PERFMON_INTERRUPT_STATUS3` tail plus `DMCU_PERFMON_INTERRUPT_STATUS4` and `DMCU_PERFMON_INTERRUPT_STATUS5`: interrupt occurred/clear bits for DPP6-DPP7, WB0-WB2, DCCG perfmon2, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC0-DSC5 performance monitor counters.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`: enable bits deciding which perfmon counter interrupts are forwarded to the DMCU/uC path for DMU, DIO, DCCG, HPO, HUBP0-HUBP7, HUBBUB, DPP0-DPP7, WB0-WB2, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC0-DSC5.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`: routing selector bits for the same perfmon interrupt groups, selecting XIRQ versus IRQ style delivery.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`: status/clear, uC-enable, and XIRQ/IRQ selection fields for DPRX stream, PHY, AUX, I2C, CPU, and message timeout interrupts.
- `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE`, `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_TO_UC_EN_MASK_2`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2`: continuation registers for DCPG domain power-up/down interrupts, DCCG vsync count interrupts, ABM interrupts, and DCIO DPCS TX error interrupts.
- `DMCU_INT_CNT_CONTINUE`, `DMCU_INT_CNT_CONT2`, and `DMCU_INT_CNT_CONT3`: ABM ready/backlight update interrupt counters.
- `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`: RBBM interface secure mode, timeout delay/hold, timeout decode/status, timeout acknowledgement, per-client timeout-disable bits for clients 0-38, and invalid-access diagnostics.
- `DC_PERFMON2_PERFCOUNTER_*` and `DC_PERFMON2_PERFMON_*`: second DC performance monitor control fields, counted value type, hardware stop selection, state selection for counters 0-7, run/clock/interrupt controls, counter interrupt status/ack bits, and low/high value readout fields.
- `DC_GPU_TIMER_START_POSITION_*`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`: GPU timer read selection and per-pipe start-position events for v-update, vstartup, vready, flip, flip-away, and v-update-no-lock signals.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE25`: a chained display interrupt status map covering OTG/OPTC events, DIG link events, HPD/AUX/I2C, RBBMIF, DMCU, ABM, MCIF/DWB/CWB, perfmon counters, DCPG power domains, HUBP/HUBBUB events, OPP/OPTC/MMHUBBUB, audio endpoint state changes, CPU SS/v-update/GSL/vstartup/vready events, DOUT hardware I2C, DMCUB mailbox/timer/general-data events, DSC input/core/perfmon events, HPO perfmon, MMHUBBUB warmup, and ABM2-ABM5 ready/update events.
- `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, and `DMU_INTERRUPT_DEST2`: interrupt destination bits for DCCG vsync/perfmon events, DMCUB timer/GPINT/inbox/outbox/undefined-address events, DMU perfmon, ABM0-ABM5 events, RBBMIF timeout, and DMCU internal/SCP events.
- `DCPG_INTERRUPT_DEST`: only the first three shift macros are inside this chunk; the block continues after line 4752.

## Control Flow

There is no runtime control flow in the chunk. The effective flow is declarative and follows hardware register layout order. Downstream code uses these constants with register address macros from neighboring `*_offset.h`/`*_sh_mask.h` headers and local AMDGPU register access helpers to build read-modify-write sequences, decode interrupt status registers, clear latched status bits, enable or disable interrupt forwarding, and route interrupts to selected destinations.

The status blocks have a repeated semantic pattern: an `*_OCCURRED` bit and an `*_CLEAR` bit share the same shift and mask. Driver code typically reads the occurred bit and writes the clear bit back to acknowledge the hardware condition. The uC enable and XIRQ/IRQ selector blocks mirror status field ordering so that policy code can use consistent field names when deciding which interrupt classes the DMCU/DMCUB firmware path should receive.

The display interrupt status chain encodes continuation bits such as `DISP_INTERRUPT_STATUS_CONTINUE`, `DISP_INTERRUPT_STATUS_CONTINUE2`, and so on. Those bits are a hardware-level linked bitmap: software must inspect the base status register and follow continuation registers when the continuation bit is set. This chunk defines the middle and late continuation registers up to `DISP_INTERRUPT_STATUS_CONTINUE25`.

## State and Data Semantics

The state represented here is hardware-visible MMIO register state for the DCN 3.1.2 display engine. The macros do not store state themselves, but they name the exact bit positions used by driver state machines when interacting with display interrupts, firmware-facing interrupt routing, timeout reporting, and performance monitoring.

Important state groups include:

- DMCU/DMCUB interrupt state: timer, GPINT, inbox/outbox, general data, undefined address fault, internal DMCU, SCP, and ABM ready/backlight events.
- Display pipe and link interrupt state: OTG/OPTC underflow, snapshot, force-vsync, trigger, vertical interrupt, DRR timing/vtotal, HPD/RX, AUX software/hardware done, DIG fast training and stream disable, DOUT I2C, and DCIO DPCS error signals.
- Power and hub state: DCPG power-up/down events for multiple domains, HUBP vblank/vline/flip/timeout/perfmon events, HUBBUB perfmon/vm fault/timeout/compbuf events, and MMHUBBUB perfmon/warmup events.
- Performance monitor state: DCCG, DMU, DIO, HPO, HUBP, HUBBUB, DPP, WB, MPC, OPP, OPTC, HDA, DSC, and DC perfmon2 counter status, control, interrupt, and count-value selection.
- RBBMIF state: timeout client decode, timeout acknowledgement, read/write status, per-client timeout disable bits, FIFO state, invalid access flag/type/address, and secure block controls.

The bit values are hardware ABI. For example, `DISP_INTERRUPT_STATUS_CONTINUE24` assigns DSC perfmon bits to low positions, DMCUB mailbox/timer/general-data faults to the middle positions, HPO perfmon to bits 28-29, MMHUBBUB warmup to bit 30, and the next continuation flag to bit 31. Any mismatch between these constants and the ASIC register specification changes which interrupt a driver believes it is handling.

## Dependencies

This header depends on the generated AMD register naming convention used across `drivers/gpu/drm/amd/include/asic_reg`. The source path places it in the DCN 3.1.2 register definition set, so it is paired with DCN 3.1.2 register offset headers and with display driver code that selects the matching ASIC register table.

The constants are intended for inclusion by AMDGPU display manager and DC resource code rather than direct standalone compilation. Typical consumers depend on:

- C preprocessor inclusion order that makes the matching register address macros and these shift/mask macros visible together.
- AMD display register helper macros that expect names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware blocks named by the macros: DMCU/DMCUB, DPRX, DCCG, DMU, DCPG, RBBMIF, DC_PERFMON2, HUBP/HUBBUB/MMHUBBUB, DPP, OPP, OPTC, DSC, WB, DIG/AUX/HPD/I2C, HPO, MPC, and audio/AZ endpoints.
- Firmware or interrupt-controller behavior that interprets uC enable bits, XIRQ/IRQ selectors, and destination bits consistently with these hardware field definitions.

A repository search shows many same-named macro families in other ASIC headers such as DCE variants, which means the display code often shares field concepts while selecting ASIC-specific shift/mask values through the included header. This chunk therefore participates in a cross-generation hardware abstraction contract.

## Risks and Edge Cases

- The range starts mid-register. Lines 2468-2470 are only the final `DMCU_PERFMON_INTERRUPT_STATUS3` masks for DPP6-DPP7; the corresponding shifts and earlier fields are in the preceding chunk.
- The range ends mid-register. Lines 4749-4752 begin `DCPG_INTERRUPT_DEST`, but most of its shift/mask definitions continue after this chunk. A merged report must not treat this chunk as the complete destination map.
- Occurred and clear bits intentionally share bit positions in status registers. Automated deduplication that treats identical mask values as redundant would break interrupt acknowledgement definitions.
- The `DISP_INTERRUPT_STATUS*` continuation chain relies on bit 31 continuation flags in many registers. Missing a continuation bit can cause interrupt walkers to stop early and drop later status classes.
- Similar field names recur across status, enable, selector, and destination registers. Confusing `*_STATUS*`, `*_TO_UC_EN_MASK*`, `*_XIRQ_IRQ_SEL*`, and `*_DEST*` macros would route or clear the wrong hardware condition.
- The generated header has no type safety. Consumers that pass a mask from one register block to another may compile successfully while manipulating unrelated hardware bits.
- Several bit ranges encode sparse fields, such as destination/perfmon fields starting at bit 12 or DMCUB/HPO/MMHUBBUB events occupying high bits. Assumptions that fields are dense from bit 0 would be incorrect.
- RBBMIF timeout disable spans two registers (`RBBMIF_TIMEOUT_DIS` and `_DIS_2`) for clients 0-38. Code that only handles the first 32-bit register misses clients 32-38.
- This header is likely generated from ASIC register database content. Manual edits risk drifting from the authoritative hardware specification and from sibling offset/header files.

## Unresolved Cross-Chunk References

- The preceding chunk is required to complete `DMCU_PERFMON_INTERRUPT_STATUS3` and likely earlier perfmon status families.
- The following chunk is required to complete `DCPG_INTERRUPT_DEST`, including the remaining domain 3-7 power-up shifts, domain 0-7 power-down shifts, and all masks visible just after this range.
- Register address macros are not in this slice. The merged per-file report should connect these shift/mask definitions to the corresponding DCN 3.1.2 register offset header.
- Implementations that consume these macros are outside this chunk. Driver interrupt handling, RBBMIF timeout logic, perfmon programming, GPU timer reads, and firmware interrupt routing need source-code chunks from AMDGPU display modules to explain runtime behavior.
- Sibling ASIC headers are needed to determine which field layouts are unique to DCN 3.1.2 and which are inherited or renamed from DCE/DCN generations.


### chunk_8aede5ec886f_0003 lines 4753-7221

# Chunk Research: chunk_8aede5ec886f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 4753-7221

## Scope

This chunk is a macro-only portion of the DCN 3.1.2 shift/mask header. It defines C preprocessor constants for hardware register bit positions and masks. There are no functions, structs, enums, storage definitions, include directives, or executable statements in this range.

The chunk starts inside the `DCPG_INTERRUPT_DEST` register definition: domain 0-2 power-up shifts are before line 4753, while the remaining domain 3-7 shifts, power-down shifts, and all visible masks are in this chunk. It ends at the first `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT` macro; the rest of `VGA_STATUS` is in the next chunk.

## APIs And Data Defined

- The public API is the generated macro namespace. Each field is represented as `<REGISTER>__<FIELD>__SHIFT` and/or `<REGISTER>__<FIELD>_MASK`, intended for register pack/unpack helpers in AMDGPU display code.
- Interrupt destination macros cover DCPG power domains, MMHUBBUB, writeback, DCHUB/HUBP vblank/vline/timeout/perf counters, DPP perf counters, MPC/OPP/OPTC/OTG, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO interrupt routing.
- `dce_dc_dmu_dmu_misc_dispdec` macros define display microcontroller and power-management fields such as `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, DMCU/SMU interrupt controls, Z-state controls, deep-sleep force controls, and ZSC/fence status.
- `dce_dc_dmu_dc_pg_dispdec` macros define power-gating configuration/status for domains 0-3 and 16-18, plus DCPG interrupt status and mask/clear controls for those domains.
- `dce_dc_dmu_dmcub_dispdec` macros define DMCUB region offsets, top addresses, code-window base/top/offset registers, interrupt enable/ack/status/type registers, external interrupt metadata, fault-address registers, security/reset controls, inbox/outbox base/size/read/write pointers, timers, scratch registers 0-15, GPINT data, memory power, processor ID, and soft reset.
- `dce_dc_wb0_dispdec_dwb_top_dispdec` macros define DWB enable/clock/memory power, frame-capture mode and crop geometry, update lock/pending state, CRC control/value/masks, output format/range, MMHUBBUB backpressure counting, host read rate, overflow status/counter, soft reset, and debug selection.
- `dce_dc_wb0_dispdec_dwbcp_dispdec` macros define DWB color-processing controls: HDR multiplier, gamut-remap modes/coefficient format, gamut-remap matrix A/B coefficient registers, output gamma control/LUT access, RAM A and RAM B start/end/offset controls, and paired exponential-region LUT offset/segment fields for regions 0-33.
- `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` macros define DC perf counter and perf monitor controls for WB perfmon instance 3, including event selection, counted value selection, run/stop controls, counter state selectors, report count, interrupt status/ack fields, current value high/low fields, and read selection.
- `dce_dc_mmhubbub_vga_dispdec` begins VGA-related macros: render/blink controls, sequencer reset behavior for D1-D6, VGA mode controls, surface pitch/height, base addresses, HDP/cache controls, D1/D2 VGA mode controls, and the first `VGA_STATUS` shift.

## Control Flow

There is no C control flow in this chunk. Runtime control flow is indirect: driver code that includes this header chooses these masks and shifts while reading, writing, polling, acknowledging, or routing hardware registers.

The implied hardware control paths are:

- Interrupt-routing fields select destinations for display, audio, AUX, DSC, DMCUB, writeback, HUBP, and power-domain events.
- Power-gating paths use domain config/status macros to force domains on, request gating, inspect desired power state, and inspect PGFSM status.
- DCPG interrupt paths use occurred/status macros with mask and clear fields to suppress or acknowledge power-up/power-down events.
- DMCUB boot and communication paths program memory regions, code windows, inbox/outbox rings, scratch registers, timers, GPINT payloads, fault clears, security reset, and interrupt type/status/ack fields.
- DWB capture paths configure frame capture, cropping, first-pixel delay, update locking, CRC capture, output format/range, overflow interrupt handling, and soft reset.
- DWB color-processing paths configure gamut-remap matrices and OGAM LUT/RAM region segmentation.
- Perfmon paths configure event selection, counter run conditions, counter state selection, interrupt generation/acknowledgement, and counter value reads.
- VGA paths configure legacy VGA rendering, reset blanking/sync suppression, memory aperture, surface addressing, HDP/cache behavior, and D1/D2 VGA output controls.

## State And Data Effects

- The chunk itself creates no runtime state and has no side effects beyond defining preprocessor names.
- The macros describe mutable MMIO register state. Writes through consumers can affect interrupt delivery, display power gating, DMCUB firmware boot/IPC, writeback capture, color conversion/gamma output, perf counter collection, and legacy VGA behavior.
- Several fields are status/readback-like by name: interrupt status/occurred bits, power-gating status, clock-on bits, ZSC/fence status, DMCUB interrupt/fault/status fields, DWB update pending/current mode/overflow status, perf counter active/state/status bits, and VGA access/status fields.
- Several fields are command/ack/clear-like by name: DCPG interrupt clear bits, DMCUB interrupt ack and fault clear bits, DWB overflow ack, perf counter ack, soft reset bits, and cache invalidate bits. These should be treated as action fields rather than ordinary persistent configuration.
- Many registers pack unrelated controls into one 32-bit word. Callers must preserve reserved and unrelated bits during read-modify-write operations.

## Dependencies

- This file only provides masks and shifts. Register addresses for the same DCN 3.1.2 blocks are expected in companion `*_offset.h`/register headers outside this chunk.
- Consumers depend on AMDGPU/DC register access helpers that combine a field value with the corresponding mask and shift before MMIO access.
- The generated naming convention is part of the dependency surface: prefixes such as `DCPG`, `DMCUB`, `DWB`, `DC_PERFMON3`, and `VGA` identify hardware blocks, while repeated suffixes encode instances, domains, counters, windows, or color regions.
- Correct interpretation depends on the surrounding ASIC register specification. This chunk does not define legal enum values for multi-bit fields such as clock selectors, interrupt types, perf event selectors, memory power states, output formats, or VGA modes.
- Cross-file display code must pair these field macros with the correct register instance. For example, this chunk's DWB/DC_PERFMON3 macros are scoped to WB0-related address blocks, not a generic all-WB alias by themselves.

## Risks And Invariants

- Boundary risk: line 4753 starts after the first three `DCPG_INTERRUPT_DEST` power-up shift macros. Any complete register-level summary must merge this chunk with the previous one.
- Boundary risk: line 7221 only includes the first `VGA_STATUS` shift. The remainder of `VGA_STATUS` shifts and masks are in the next chunk.
- Macro names are ABI-like for in-tree users. Renaming, deleting, or changing generated spelling breaks callers that refer to exact field names.
- Mask/shift pairs must remain numerically consistent. A correct name with an incorrect bit position can silently corrupt display hardware programming.
- Repeated field families are high-risk for copy/paste mistakes: DCPG domains 0-3 and 16-18, HUBP instances 0-7, OTG instances 0-5, DMCUB code windows 0-7, scratch registers 0-15, DWB OGAM regions 0-33, and perf counters 0-7 all depend on exact numeric sequencing.
- Full-width masks such as `0xFFFFFFFFL` represent whole-register payloads or addresses. Callers should not assume these are narrow fields that can be safely combined with other fields in the same register.
- Action/status fields sharing one register require careful write semantics. Clearing an interrupt or fault bit while updating masks or type fields can acknowledge events unintentionally.
- Power, reset, clock-gating, DMCUB memory, DWB output, and VGA memory fields can disrupt display operation if programmed out of sequence.
- Multi-bit fields without enum definitions in this chunk are under-specified; wrong values may be syntactically valid C but invalid for the hardware.

## Unresolved Cross-Chunk References

- The first part of `DCPG_INTERRUPT_DEST` is before line 4753, including the comment header and domain 0-2 power-up shift macros.
- The rest of `VGA_STATUS` follows line 7221, including additional shifts and masks for VGA register/display switch/auto-trigger status.
- Earlier address blocks in this file likely define additional interrupt destination groups and surrounding DCN registers needed for a full file-level map.
- Companion offset/address headers are required to bind these field macros to actual MMIO register addresses.
- Runtime users and sequencing rules are outside this macro-only chunk; the chunk does not show which fields AMDGPU programs during DMCUB boot, DWB setup, power gating, interrupt handling, perfmon setup, or VGA transitions.


### chunk_ab74892cd841_0004 lines 7222-9890

# Chunk Research: chunk_ab74892cd841_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 7222-9890

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 shift/mask register header. It defines preprocessor constants for bit shifts and bit masks in display MMIO registers. There are no functions, structs, enums, global variables, include directives, or executable statements in this range.

The range contains 2,063 `#define` lines. The exported API surface is entirely macro-based:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for that field.

The chunk starts inside the `VGA_STATUS` field definitions, continues through MCIF writeback, MMHUBBUB, Azalia audio, DCHUBBUB, SDPIF, return path, VM request interface, and ends inside the `DC_PERFMON6` performance monitor block.

## APIs And Data Defined

Major register families covered in this chunk:

- VGA and legacy display selection fields: `VGA_STATUS`, `VGA_INTERRUPT_CONTROL`, `VGA_STATUS_CLEAR`, `VGA_INTERRUPT_STATUS`, `VGA_MAIN_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`, `D3VGA_CONTROL` through `D6VGA_CONTROL`, and `VGA_SOURCE_SELECT`. These expose status, interrupt mask/clear/status bits, VGA readback source selection, timeout/test controls, QoS fields, and per-pipe VGA mode/timing/rotation controls.
- `dce_dc_mmhubbub_vgaif_dispdec`: `MCIF_CONTROL`, write-combine timeout, and phase outstanding counters. These fields describe memory-controller latency-counter controls and outstanding request counters.
- `dce_dc_mmhubbub_mcif_wb0_dispdec`: MCIF writeback buffer-manager fields for enable, software interrupt enable/ack, slice/overrun interrupt enable, software lock, address-fence enable, current/next buffer status, active/locked/overflow/disable/mode fields for buffers 1-4, Y/C buffer addresses, high address bits, pitches, luma/chroma sizes, resolutions, VCE handoff controls, P-state and SCLK-change behavior, clock gating, self-refresh, VMID control, and minimum time-to-open fields.
- `dce_dc_mmhubbub_mmhubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON4` control, count-value selection, counter state, perfmon state, counter-off interrupt configuration/status/ack, and counted-value low/high fields.
- `dce_dc_mmhubbub_mmhubbub_dispdec`: MMHUBBUB watermarks, warmup address/control/status, writeback watermark controls, outstanding counters, VGA source split, memory power status/control, clock control, soft reset, DMU interface error status, client unit ID, and warmup VMID control.
- Azalia HDA controller/root/misc fields: controller clock gating, audio DTO programming, SOCCLK control, underflow filler samples, DMA controls, RIRB/DP/CORB controls, cyclic buffer sync/position, payload capability, stream arbitration, CRC controls/results, memory power controls/status, codec root vendor/revision/channel/resync/function capability fields, power/reset/subsystem/converter synchronization controls, audio port connectivity, GTC group offsets, and `AZ_CLOCK_CNTL`.
- `dce_dc_hda_az_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5` mirrors the same perf-counter/perfmon field schema used by `DC_PERFMON4`, but associated with the HDA/Azalia block.
- Azalia stream and endpoint windows: `AZF0STREAM0` through `AZF0STREAM15` index/data fields, `AZF0ENDPOINT0` through `AZF0ENDPOINT7` index/data fields, and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` index/data fields. These define indexed access windows, not the endpoint payload layout itself.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, QoS, DRAM/P-state/self-refresh/Z8 watermark sets A-D, fractional urgent bandwidth fields, HostVM control, watermark-change controls, timeout enable, global timer, surface-check addresses, VTG controls, soft reset, clock controls, DCFCLK control, performance-measurement controls, vline snapshot, timeout detection/interrupt status, FMON control, and debug index/data fields.
- `dce_dc_dchubbubl_hubbub_sdpif_dispdec`: SDPIF configuration fields, VM physical request fields, forced IO status fields, framebuffer/AGP/HBM address-window fields, local HBM lock control, and SDPIF memory power control/status.
- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return-path DCC configuration fields for pipes 0-7, memory power control/status, CRC controls and CRC value readbacks, DCC statistic controls/results, compbuf controls, DET controls, memory power mode controls/status, and compbuf reserved-space accounting.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` page-table control, base, start, and end logical page fields, plus default address, VM fault control/status, and VM fault address fields.
- `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec`: beginning of the `DC_PERFMON6` perf-counter/perfmon field schema. This chunk includes `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL`; the next `PERFMON_CNTL2` register starts after the requested range.

## Control Flow

There is no runtime control flow in this header slice. The preprocessor content is also unconditional within the requested range: no `#if`, `#ifdef`, `#include`, or `#undef` appears here.

The only ordering is the generated register-map ordering. Consumer code supplies runtime behavior by combining these shift/mask macros with matching offset macros from `dcn_3_1_2_offset.h` and register helper macros such as `REG_GET`, `REG_UPDATE`, `SF`, `SR`, `SRI`, and related AMD display register table helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, acquire locks, or mutate driver state.

The macros indirectly affect hardware programming wherever they are used by AMDGPU display code:

- VGA status and interrupt fields gate legacy VGA access detection, status clearing, source selection, test behavior, and QoS programming.
- MCIF writeback fields control display writeback buffer ownership, active buffer selection, address fencing, luma/chroma address programming, interrupt delivery, and power/clock behavior.
- MMHUBBUB and DCHUBBUB fields control display memory arbitration, urgent watermarks, self-refresh and DRAM clock-change permission, HostVM behavior, timeout/error detection, warmup accesses, and memory power states.
- Azalia fields control display audio clocking, DMA, ring-buffer windows, payload capacity, codec-function parameters, indexed stream/endpoint access, CRC checking, and memory power state.
- VM request fields describe per-VMID page table configuration, address ranges, default/fault addresses, fault status, and fault interrupt behavior.
- Perfmon fields expose programmable event selection, counter state, counted-value type, counter-off interrupt handling, and low/high counter value access for the MMHUBBUB/HDA/DCHUBBUB performance monitors.

Incorrect constants here would not fail locally at compile time if names still exist, but would cause consumer register helpers to read, preserve, clear, or set the wrong hardware bits.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies matching register offsets and base indices for the register names whose fields are defined here.
- DCN 3.1 display code includes this header from `display/dmub/src/dmub_dcn31.c`, `display/dc/irq/dcn31/irq_service_dcn31.c`, and `display/dc/resource/dcn31/dcn31_resource.c`.
- DCHUBBUB field names in this range are consumed by hubbub register tables and methods, especially DCN 3.1 code and shared hubbub paths for DRAM-state forcing, self-refresh/P-state policy, and VM fault reporting.
- MCIF writeback fields match MCIF/DWB register tables and methods in display writeback code. The field layout must stay aligned with the per-instance MCIF writeback offsets.
- The `DCN_VM_CONTEXTn_*` pattern depends on consumers selecting the correct VMID/context index and programming the matching high/low base, start, and end address registers consistently.
- The generated macro namespace is global after inclusion. It assumes the build does not include incompatible ASIC shift/mask headers with conflicting register names in the same translation unit.
- Hardware register database generation is an external dependency. This source slice records generated constants; it does not contain enough information to verify them against silicon documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 7222, inside `VGA_STATUS`. The `//VGA_STATUS` comment and `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT` are immediately before the range, so this chunk alone shows three of four shifts but all four masks.
- Boundary risk: the chunk ends at line 9890 with the last `DC_PERFMON6_PERFMON_CNTL` mask. `DC_PERFMON6_PERFMON_CNTL2` and subsequent `DC_PERFMON6` counter-value/interrupt fields begin after the requested range.
- Shift/mask pairs must remain synchronized. A field's `__SHIFT` and `_MASK` are both required by AMD display register helper macros; changing only one side creates silent bitfield corruption.
- Repeated instance families are easy to damage mechanically: VGA pipe controls `D3`-`D6`, MCIF buffers 1-4, Azalia streams 0-15, endpoints 0-7, input endpoints 0-7, DCHUBBUB watermark sets A-D, return-path DCC configs 0-7, and VM contexts 0-15 differ mostly by numeric suffix.
- Several fields are write-one-to-clear or acknowledge-like by name, including VGA status clear, MCIF software interrupt ack, perfmon interrupt ack, timeout interrupt ack, and VM fault clear. Consumer code must preserve the intended write semantics; this header only exposes bit positions.
- Address fields are split into high/low or MSB/LSB registers. VM page-table bases, logical-page ranges, fault/default addresses, buffer addresses, surface-check addresses, HBM/AGP/framebuffer windows, and DCC/CRC data depend on consumers combining halves in the correct order and width.
- Power-management and clocking fields are global or shared at block scope. Mistakes in MMHUBBUB/DCHUBBUB/Azalia memory power, clock gating, self-refresh, DRAM clock-change, or DCFCLK controls can affect multiple display paths.
- Performance-monitor blocks share a common schema across `DC_PERFMON4`, `DC_PERFMON5`, and `DC_PERFMON6`; copy or generation mistakes can make a monitor count the wrong event, use the wrong run-enable source, or report/ack interrupts incorrectly.
- The header provides field layout only, not sequencing rules. Required delays, polling loops, lock ordering, and safe programming points live in consumer code or hardware documentation.

## Unresolved Cross-Chunk References

- The earlier part of the VGA block is outside this range, including `D2VGA_CONTROL`, the `//VGA_STATUS` marker, and `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT`.
- The matching register offset macros for all fields are in `dcn_3_1_2_offset.h`, not this file.
- Later `DC_PERFMON6` fields after `DC_PERFMON6_PERFMON_CNTL` are outside this chunk, beginning with `DC_PERFMON6_PERFMON_CNTL2`.
- File-level license, include guard, earlier register blocks, later register blocks, and final `#endif` are outside this range.
- Runtime register sequencing for MCIF writeback, hubbub arbitration/watermarks, Azalia audio, VM faults, and perfmon programming is resolved only by the C source files that consume these macros.


### chunk_8aa6842baf78_0005 lines 9891-12405

# Chunk Research: chunk_8aa6842baf78_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 9891-12405

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, or executable control flow. The visible range contributes 2,107 `#define` macros: 1,055 `__SHIFT` constants and 1,052 `_MASK` constants.

The chunk starts at the complete `DC_PERFMON6_PERFMON_CNTL2` group after earlier `DC_PERFMON6` counter-control/state definitions. It then contains complete HUBP/HUBPREQ/HUBPRET/cursor/perfmon groups for pipe instances 0 and 1, complete HUBP2 and most of HUBPREQ2, and ends inside `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` after the first three state shifts.

## APIs And Data Defined

The "API" in this range is the generated C preprocessor namespace for MMIO bit fields. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the 32-bit field mask.

Visible address blocks are:

- Tail of the preceding DC perfmon block: `DC_PERFMON6_PERFMON_CNTL2`, `DC_PERFMON6_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON6_PERFMON_CVALUE_LOW`, `DC_PERFMON6_PERFMON_HI`, and `DC_PERFMON6_PERFMON_LOW`.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: `HUBP0_DCSURF_*`, `HUBP0_DCHUBP_*`, `HUBP0_HUBP_CLK_CNTL`, HUBPREQ debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: `HUBPREQ0_*` surface pitch/address/meta-address, surface control, flip, in-use, TTU/QoS, DMDATA VM, VM aperture/TLB, prefetch, vblank/flip/nominal delivery, cursor request, and HUBPREQ memory power fields.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: `HUBPRET0_*` retiming, DET/DMROB/PIXCDC memory power, read-line, and interrupt fields.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: `CURSOR0_0_*` cursor control/address/size/position/hot spot/stereo/memory-power and DMDATA fields.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON7_*` counter and monitor fields.
- Equivalent complete `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON8` families for pipe/instance 1.
- Equivalent `HUBP2` and partial `HUBPREQ2` families for pipe/instance 2, through the first three `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` shifts.

The constants encode bit layouts for display pipe programming: surface format and tiling, primary/secondary viewport geometry, request sizing, blank/reset/status controls, VM/TLB and aperture behavior, secure TMZ/DCC surface attributes, flip scheduling, TTU/QoS timing, cursor programming, dynamic metadata, memory power gating, line/vblank interrupts, and perfmon counting.

## Control Flow

There is no direct runtime control flow in this slice. Runtime behavior appears only after display code includes this header and combines these constants with register offsets and helper macros.

Known DCN 3.1.2 consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes `dcn_3_1_2_offset.h` and this header, then initializes HUBP shift/mask tables with `HUBP_MASK_SH_LIST_DCN31(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN31(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, which includes the same generated offset and mask headers for interrupt field programming.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, which also includes the DCN 3.1.2 generated headers for DMUB-side register access.

At runtime, HUBP code calls register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_UPDATE_4`, `REG_UPDATE_6`, `REG_UPDATE_8`, `REG_GET`, `REG_READ`, and `REG_WAIT`. Those helpers depend on:

- MMIO addresses from the matching `dcn_3_1_2_offset.h` register lists.
- Bit shifts and masks from this header.
- Shared field-list macros such as `HUBP_MASK_SH_LIST_DCN31`.
- Plane, cursor, VM, DCC, timing, QoS, and interrupt state supplied by display-core code.

Although this chunk exposes instance-specific names such as `HUBP1_*`, `HUBPREQ2_*`, and `CURSOR0_1_*`, the shared HUBP mask/shift initializers mainly use instance-0 token names and rely on equivalent field layout across instances. The other instance-specific macros remain part of the generated public header surface and may be used by direct register code, IRQ/DMUB paths, diagnostics, or future table construction.

## State And Data Effects

This chunk defines no storage and mutates no state by itself. Its constants indirectly affect hardware state when included by code that reads, writes, waits on, or clears MMIO fields.

Important state surfaces represented here include:

- HUBP pipe state: blank enable, no-outstanding-request status, soft reset, in-blank status, VTG selection, vready/vsync relationship, VM stop-data behavior, unbounded request mode, segment allocation error status, TTU controls, timeout status/threshold/clear/interrupt enable, underflow status/clear, clock gating, and measurement-window selection.
- Surface and viewport state: pixel format, rotation, horizontal mirror, alpha plane enable, address/tiling configuration, primary/secondary luma and chroma viewport starts/dimensions, pitch/meta pitch, primary/secondary luma/chroma addresses, meta-surface addresses, surface in-use and earliest-in-use addresses.
- Compression and security state: primary/secondary TMZ bits for luma, chroma, and metadata; DCC enable bits; DCC independent block fields for primary and secondary surfaces.
- Flip/update state: update lock, flip type, vupdate skip count, pending/status bits, stereosync mode, stereo select controls, pending delay/min-time, GSL enable/mask, triple buffer enable, and flip/flip-away interrupt mask/type/clear/occurred/status fields.
- Request scheduling state: DRQ/CRQ/MRQ/PRQ expansion modes, TTU QoS watermarks, global TTU controls, per-surface and per-cursor request delivery timing, blanking offsets, destination timing, prefetch ratio, vblank/flip/nominal PTE/meta/VM timing parameters, per-line delivery, reference-to-pixel frequency, and DRQ limit.
- VM state: VMID, DMDATA VM enable/fault/underflow/late/done/status/clear fields, VM system aperture low/high address, L1 TLB enable, system access mode, unmapped aperture access, and advanced driver model enable.
- Cursor and DMDATA state: cursor enable/mode/request mode/pitch/size/position/hot spot/stereo/destination offset, cursor TMZ, cursor memory power, DMDATA addresses, update/repeat/mode/size controls, QoS controls, status/underflow clear, and software DMDATA control/data.
- HUBPRET state: DET buffer base address, 3-to-2 pack disable, pixel crossbar source selects, spare bits, DET/DMROB/PIXCDC memory power controls/status, read-line controls/values/status, and line/vblank interrupt mask/type/clear/occurred/status fields.
- Perfmon state: counter event selection, increment source/mode, interrupt selection/status/ack, threshold values, counter state selectors, monitor state/report count/count-off interrupt controls, current value high/low, high/low counter read values, and read selector fields.

Because these are bit layout constants, incorrect values generally cause wrong hardware programming rather than local C type errors. For example, a bad `DCSURF_SURFACE_CONTROL` mask could program an unrelated DCC/TMZ bit, and a bad `DCHUBP_CNTL` shift could poll or clear the wrong blanking, timeout, or underflow status.

## Dependencies

- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, which supplies MMIO register addresses and base indices. This chunk only supplies field positions inside those registers.
- DCN31 resource construction in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header and populates `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask` style tables via `HUBP_MASK_SH_LIST_DCN31`.
- The field-list macros are defined under `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/`, especially `dcn10_hubp.h`, `dcn20_hubp.h`, `dcn30_hubp.h`, and `dcn31_hubp.h`. They use token concatenation through `HUBP_SF(reg_name, field_name, post_fix)`.
- Runtime HUBP implementations in `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/` consume the generated tables through register helper macros from `reg_helper.h`.
- IRQ and DMUB users include this same header for DCN31-family interrupt and firmware-assisted register programming.
- Semantic values come from broader display-core structures and calculations: plane surface format/tiling/address metadata, DCC/TMZ state, cursor attributes, timing generator selection, VM aperture setup, watermarks, QoS timing, flip policy, and interrupt handling.

## Risks And Invariants

- The requested range is not standalone at both ends. It starts after earlier `DC_PERFMON6` groups and ends inside `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, before the `REQ_PDE_MEM_PWR_STATE` shift and all status masks.
- Shift/mask pairs must remain aligned: every mask must match the bit offset and width implied by its corresponding shift. The compiler only sees integer constants and will not detect a semantically wrong bit layout.
- Instance families must remain layout-compatible where shared DCN31 code uses instance-0 masks/shifts for all HUBP instances. Divergence between `HUBP0`, `HUBP1`, and `HUBP2` field positions would break that assumption unless resource construction changes.
- Token names are a compile-time contract between generated ASIC headers and shared display code. Renaming a macro can break `HUBP_SF()` concatenation even if the numeric value is unchanged.
- Several fields are status or write-one-to-clear controls: HUBP timeout/underflow clear, surface flip clear, DMDATA fault/underflow clear, HUBPRET line/vblank interrupt clear, and perfmon interrupt ack fields. Wrong masks can clear unrelated hardware state.
- Address programming is split across low/high, primary/secondary, luma/chroma `_C`, and meta-surface registers. Mixing related macro families can silently produce invalid surface, cursor, or metadata addresses.
- Numeric masks use `L`-suffixed 32-bit literals, including high-bit masks such as `0x80000000L`, `0xE0000000L`, `0xF0000000L`, and `0xFF000000L`. Mechanical conversions must preserve the intended unsigned bit patterns.
- Some visible fields are generated but may be unused by the main DCN31 HUBP table. They may still be used by IRQ, DMUB, diagnostic, or future code, so unused-looking macros are not necessarily dead interface.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier `DC_PERFMON6` counter groups that lead into this chunk's `DC_PERFMON6_PERFMON_CNTL2` and value/read groups.
- The following chunk contains the rest of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, including `REQ_PDE_MEM_PWR_STATE__SHIFT` and the status masks, plus later `HUBPREQ2`/`HUBPRET2`/cursor/perfmon or subsequent pipe blocks.
- Register addresses and base-index macros are outside this file in `dcn_3_1_2_offset.h`.
- The exact subset of these generated fields used for normal HUBP construction is controlled by `HUBP_MASK_SH_LIST_DCN31` and ancestor list macros, not by this generated header.
- Allowed enum values, reset values, write timing, and hardware side effects are not documented here. They must be inferred from DCN31 programming code, the register generator source, or ASIC documentation.


### chunk_42add36f2898_0006 lines 12406-14933

# Chunk Research: chunk_42add36f2898_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 12406-14933

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for bit shifts and bit masks used by AMDGPU display code when packing and unpacking hardware register fields. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The requested range contains 2,110 `#define` lines: 1,054 `__SHIFT` macros and 1,056 `_MASK` macros. The two-extra mask count is explained by chunk boundaries: the first visible lines are the tail of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, where three sibling shifts are before the chunk, and the final line cuts off before the matching `CM0_CM_BLNDGAM_RAMA_REGION_18_19__CM_BLNDGAM_RAMA_EXP_REGION19_NUM_SEGMENTS_MASK`.

The chunk starts in the tail of the `HUBPREQ2` block, covers `HUBPRET2`, `CURSOR0_2`, `DC_PERFMON9`, most of the instance-3 HUBP/HUBPREQ/HUBPRET/cursor/perfmon block, then moves into DPP0 conversion, cursor conversion, scaler, and color-management blocks. It ends mid-way through the `CM0_CM_BLNDGAM_RAMA_REGION_*` generated sequence.

## APIs And Data Defined

The exported API surface is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field, usually already positioned at its target bit offset.

Major macro families visible in this chunk:

- `HUBPREQ2_*` tail: request-memory power status for DPTE/MPTE/META/PDE state, plus vblank and flip timing parameters such as VM group/request refcycle fields and chroma PTE/meta flip refcycle fields.
- `HUBPRET2_*`: hub return controls for DET buffer plane base, 3-to-2 packing disable, channel crossbar selection, DMROB/PIXCDC memory power controls and status, read-line interval/window registers, vblank/read-line interrupt mask/type/clear/status bits, and read-line value/status snapshots.
- `CURSOR0_2_*`: cursor enable/mode/TMZ/pitch/chunk controls, cursor surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power controls/status, and DMDATA address/control/QoS/status/software data registers.
- `DC_PERFMON9_*`: display performance monitor counter control, second-stage control, per-counter state selection for counters 0-7, perfmon run/count-off control, interrupt/status/ack bits, and high/low counter-value readback fields.
- `HUBP3_*`: surface configuration, address/tiling configuration, primary/secondary luma and chroma viewport starts/dimensions, request-size configuration for luma/chroma swath/PTE/chunk/meta chunk sizes, hubp blank/reset/timeout/underflow controls, clock gating/status controls, VMPG config, debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ3_*`: surface pitch, VMID, primary/secondary luma/chroma surface and meta-surface addresses, TMZ/DCC surface controls, flip controls and interrupts, current/earliest in-use address readbacks, request expansion modes, TTU/QoS timing controls for surfaces and cursors, system aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal delivery timing fields, per-line delivery, cursor settings, reference-frequency conversion, memory power controls/status, and extra vblank/flip refcycle parameters.
- `HUBPRET3_*`, `CURSOR0_3_*`, and `DC_PERFMON10_*`: instance-3 equivalents of the HUBPRET2, CURSOR0_2, and DC_PERFMON9 field definitions.
- `CNVC_CFG0_*`: surface pixel format, alpha plane enable, format expansion/conversion/bypass/crossbar controls, floating-point bias/scale fields per RGB channel, color-keyer thresholds for ARGB channels, alpha 2-bit LUT, pre-dealpha/realpha, pre-CSC mode and matrix coefficients for normal and B paths, coefficient format, and pre-degamma selection.
- `CNVC_CUR0_*`: converted cursor control fields, cursor colors, and cursor floating-point scale/bias fields.
- `DSCL0_*`: scaler coefficient RAM tap select/data, scaler mode, tap counts, 2-tap controls, manual replicate control, horizontal/vertical scale ratios and initial phases for luma/chroma, black color, update/autocal control, overscan/blanking/recout/MPC sizes, line-buffer format/memory control/status, DSCL memory power controls/status, output-buffer control, and OBUF memory power control.
- `CM0_*`: color-management control, post-CSC matrices, gamut remap matrices, bias fields, GAMCOR PWL/LUT controls and RAM A/B region descriptors, and the beginning of BLNDGAM PWL/LUT RAM A descriptors.

## Control Flow

There is no runtime control flow in this chunk. The only visible ordering is the hardware-register database order:

1. Finish an already-open `HUBPREQ2` subsection.
2. Define instance-2 hub return, cursor, and perfmon fields.
3. Define instance-3 HUBP request/return, cursor, and perfmon fields.
4. Define DPP0 conversion, cursor conversion, scaler, and color-management fields.
5. Continue generated region tables for color PWL RAMs until the chunk boundary cuts off in the blend-gamma RAMA region sequence.

Runtime sequencing, polling, locking, interrupt handling, and register access live in consumer driver code. This header only supplies constants used by helpers that compose register writes or extract register-read fields.

## State And Data Effects

The chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate kernel state, or define mutable data.

The constants indirectly affect hardware state wherever consumer code uses them with AMD display register helpers. Errors in this chunk could affect:

- HUBP/HUBPREQ surface fetch setup, DCC/TMZ/security attributes, VM aperture/TLB behavior, TTU/QoS delivery timing, flip pending/interrupt semantics, and request memory power control.
- HUBPRET read-line/vblank interrupt programming and return-path memory power management.
- Cursor image addressing, sizing, placement, stereo offsets, cursor DMDATA programming, and cursor memory power behavior.
- DC performance counter setup, state selection, interrupt status/ack handling, and high/low counter readback.
- DPP0 pixel conversion, pre-CSC/pre-degamma/alpha handling, cursor conversion, scaler coefficients/ratios/line-buffer state, and color-management LUT/PWL programming.

Because this is a shift/mask header, correctness depends on matching offsets from `dcn_3_1_2_offset.h` and on the consumer using the right ASIC-family register tables for DCN 3.1.2.

## Dependencies

Visible and inferred dependencies:

- The paired register offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the MMIO register offsets corresponding to these field definitions.
- AMD display code includes generated ASIC register headers through DCN register-list structures and register-access helpers; those consumers expect the macro names here to match their `REG_FIELD`, `FD`, or generated table entries exactly.
- SOC15/AMDGPU register access helpers supply the actual read/modify/write behavior; this file provides only masks and shifts.
- The definitions are derived from an external AMD hardware register database. Local source inspection can verify naming and internal pattern consistency, but not the silicon truth of any bit assignment.
- Instance naming links separate chunks: `HUBPREQ2`/`HUBPRET2`/`CURSOR0_2` are continuations from earlier instance-2 blocks, while instance-3 definitions must align with adjacent chunks that define other instance-3 or DPP0 fields.

## Risks And Invariants

- Boundary risk: line 12406 begins after the first three `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS` shift macros. The masks for DPTE, MPTE, and META are visible in this chunk, but their shifts are immediately before it.
- Boundary risk: line 14933 ends before the final mask for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`, and the remaining BLNDGAM RAMA/RAMB region macros continue after this chunk.
- Shift/mask pairs must remain synchronized. A correct mask with a wrong shift, or vice versa, will corrupt read/modify/write field packing.
- Several macros describe write-clear or status-style interrupt fields, such as HUBPRET read-line/vblank interrupts, HUBPREQ surface-flip interrupts, DC_PERFMON interrupt ack/status fields, and DSCL/CM update-pending fields. The header does not encode access semantics, so consumers must know whether fields are read-only, write-one-to-clear, latched, or shadowed.
- The blocks are highly repetitive across instances 2 and 3 and across RGB/RAMA/RAMB region tables. Generation or merge errors are easy to miss because most symbols differ only by instance number, channel letter, RAM bank, or region index.
- Many fields use high-bit masks such as `0x80000000L` or full-width `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations to avoid signed-extension or truncation problems in local calculations.
- Color-management region macros encode packed pairs of LUT offset and segment count fields. Incorrect region indexing can produce broken gamma/blend-gamma PWL programming even when individual masks look structurally valid.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family headers in one translation unit can cause duplicate names or accidentally use a DCN 3.1.2 field layout with a different generation's register offset.

## Unresolved Cross-Chunk References

- The start of `HUBPREQ2_HUBPREQ_MEM_PWR_STATUS`, including `REQ_DPTE_MEM_PWR_STATE__SHIFT`, `REQ_MPTE_MEM_PWR_STATE__SHIFT`, and `REQ_META_MEM_PWR_STATE__SHIFT`, is before this chunk.
- Earlier `HUBPREQ2` surface, TTU/QoS, VM, prefetch, nominal, and memory-power-control fields are outside this range.
- The rest of `CM0_CM_BLNDGAM_RAMA_REGION_18_19` and subsequent BLNDGAM RAMA/RAMB region tables continue after line 14933.
- File-level include guards, license text, earlier register blocks, later register blocks, and the final `#endif` are outside this chunk.
- Runtime consumers that program these fields are not visible here; sequencing requirements, shadow-update rules, delay/poll loops, IRQ routing, and lock ordering must be recovered from the display driver code and hardware documentation.
- Offset-to-field alignment with `dcn_3_1_2_offset.h` is unresolved in this chunk-only view and must be checked during the final per-file merge or broader file research.


### chunk_e5393c4c91a1_0007 lines 14934-17446

# Chunk Research: chunk_e5393c4c91a1_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 14934-17446

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header segment. It contains 2,114 `#define` constants for bit-field shifts and masks, plus register-group comments and address-block markers. There are no function bodies, structs, runtime branches, or storage definitions in this range.

The range begins in the final mask macro for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`, then covers the tail of DPP0 color-management masks, DPP0 top/perfmon masks, DPP1 converter/scaler masks, and a large portion of DPP1 color-management masks. It ends after the three shift macros of `CM1_CM_COEF_FORMAT`; that register's mask macros continue immediately after this chunk.

## APIs And Data Contract

The public API is preprocessor symbols consumed by AMD display driver register-access helpers. Each field is represented by a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used to shift raw field values into or out of a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to preserve or isolate the same field.

The visible macro namespaces and register blocks are:

- `CM0_CM_BLNDGAM_*`: end of DPP0 blend-gamma RAM A region layout and all RAM B start/end/offset/region layout fields.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_*`, `CM0_CM_DEALPHA`, `CM0_CM_COEF_FORMAT`, `CM0_CM_SHAPER_*`, `CM0_CM_3DLUT_*`, and `CM0_CM_TEST_DEBUG_*`: DPP0 color-management multiplier, memory power, dealpha, coefficient-format, shaper LUT/RAM, 3D LUT, and debug fields.
- `DPP_TOP0_*`: DPP0 top-level clock gate, soft reset, CRC, and host-read-control fields.
- `DC_PERFMON11_*`: DPP0 perfmon counter control/state/value fields.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 format converter, pre-CSC, color keyer, alpha LUT, pre-dealpha/degamma/realpha, and cursor fields.
- `DSCL1_*`: DPP1 scaler coefficient RAM, scaler mode/taps, recout/MPC sizing, overscan, line-buffer, scaler memory power, OBUF, and timing-related fields.
- `CM1_CM_*`: DPP1 color-management control, post-CSC, gamut remap, bias, gamcor LUT/RAM A/B, blend-gamma LUT/RAM A/B, HDR multiplier, memory power, dealpha, and the start of coefficient-format fields.

The header uses generated naming conventions to tie these masks to corresponding address macros from sibling ASIC register headers. The constants are not useful alone: callers need the matching register address definitions and helper macros/functions that combine address, shift, mask, and value.

## Control Flow

There is no executable control flow in this chunk. Compile-time inclusion is the only local flow: source files that include this header gain these preprocessor constants, and omitted inclusion removes the names from compilation.

Runtime control flow exists in consumers outside this chunk. Typical driver flow is:

1. Choose a DPP instance and register address from a companion register-offset header.
2. Use these `__SHIFT` and `_MASK` macros through AMD register helpers to pack a desired field value.
3. Perform MMIO reads/writes to program DPP color management, scaler, converter, cursor, CRC, perfmon, memory power, or debug hardware.
4. For status fields, read the register and mask/shift the field back into a software value.

Several field names show hardware double-buffering or update semantics even though the actual sequencing is outside this file: `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, `SCL_UPDATE_PENDING`, CRC one-shot pending, and memory-power state fields.

## State And Semantics

The chunk defines immutable compile-time register metadata. It does not allocate state, but it describes mutable hardware state in the DPP register file.

Important visible hardware-state categories include:

- Color LUT/RAM state: `GAMCOR`, `BLNDGAM`, and `SHAPER` use LUT index/data/control registers, RAM A/B region descriptors, start/end values, slopes, bases, offsets, and per-channel fields. Region descriptor macros consistently pack even and odd regions into one 32-bit register: LUT offset at bits `0:8` or `16:24`, segment count at bits `12:14` or `28:30`.
- Color-matrix state: `CM1_CM_POST_CSC_*` and `CM1_CM_GAMUT_REMAP_*` define 16-bit coefficient pairs for main and B coefficient banks, plus current-mode fields.
- Format-converter state: `CNVC_CFG1_FORMAT_CONTROL` controls expansion, 16-bit conversion, alpha enable, bypass, clamping, update pending, and RGB crossbar fields. `CNVC_CFG1_PRE_CSC_*` and `_B_*` mirror the coefficient-pair pattern for pre-CSC banks.
- Scaler state: `DSCL1_SCL_*` defines coefficient RAM tap select/data, mode, tap control, scaling ratios, initial phases, black color, autocal, recout/MPC geometry, line-buffer format/memory, and vertical counters.
- Power/debug state: `CM0_CM_MEM_PWR_CTRL*`, `CM1_CM_MEM_PWR_CTRL`, `DSCL1_DSCL_MEM_PWR_CTRL`, and `DSCL1_OBUF_MEM_PWR_CTRL` expose force/disable/mode bits and matching status/state fields. `CM0_CM_TEST_DEBUG_*` exposes index/write-enable/data fields.
- Top/perfmon state: `DPP_TOP0_DPP_CONTROL` controls DPP clock enables/gates; `DPP_TOP0_DPP_SOFT_RESET` resets CNVC, DSCL, CM, and OBUF; CRC registers expose sampled RGBA CRC values and source/format controls; `DC_PERFMON11_*` defines event selection, run/stop controls, interrupt controls, counter states, and 64-bit value halves.

## Dependencies

This chunk depends on the broader AMD DC register header ecosystem:

- Companion offset/address headers for `dcn_3_1_2` provide the actual MMIO register addresses for the register names used here.
- AMD display driver register helpers, commonly using mask/shift tables or `REG_SET`, `REG_UPDATE`, and related macros, consume these names to write/read fields.
- Hardware generation conventions provide semantic meaning for names like DPP0/DPP1, CM0/CM1, CNVC, DSCL, OBUF, GAMCOR, BLNDGAM, SHAPER, 3DLUT, and PERFMON.
- Adjacent chunks in this same header complete split register groups. This chunk starts after earlier `CM0_CM_BLNDGAM_RAMA_REGION_*` definitions and stops before the masks and following registers after `CM1_CM_COEF_FORMAT`.

No local include directives or preprocessor conditionals are introduced in this range. Any include guards, license text, generator provenance, or conditional compilation are outside the requested lines.

## Risks And Edge Cases

- The chunk boundaries are not semantic boundaries. Line 14934 is only the final mask for `CM0_CM_BLNDGAM_RAMA_REGION_18_19`; the matching shifts and other masks are before the range. Lines 17444-17446 define only `CM1_CM_COEF_FORMAT` shifts; its masks are after the range.
- The macros are generated and highly repetitive. Manual edits risk silent bit-field corruption, especially in RAM region sequences where one off-by-one region number or bank prefix would compile cleanly but program the wrong hardware field.
- Several high-bit masks use signed-looking 32-bit constants with an `L` suffix, such as `0xFFFF0000L`, `0xE0000000L`, and `0x80000000L`. Consumers must treat them as bit masks with appropriate unsigned register types to avoid sign-extension surprises in ad hoc code.
- Field pairs must remain internally consistent. A shift/mask mismatch can cause values to be truncated, overlap other fields, or fail to clear stale bits during read-modify-write sequences.
- Memory power, soft reset, clock gate, LUT write-enable, CRC, perfmon interrupt, and update-pending fields affect hardware sequencing. The header does not encode ordering constraints; caller code must ensure safe programming order, polling, and synchronization.
- DPP instance numbering is mixed across the range: DPP0 top/perfmon appears between DPP0 CM and DPP1 CNVC/DSCL/CM blocks. Any merged documentation should avoid assuming a single DPP instance for the whole chunk.

## Unresolved Cross-Chunk References

- The full `CM0_CM_BLNDGAM_RAMA_REGION_18_19` definition is in the previous chunk.
- `CM0_CM_BLNDGAM_RAMA_REGION_0_1` through `18_19` start before this range; this chunk only completes regions `20_21` through `32_33`.
- The masks for `CM1_CM_COEF_FORMAT` and the following `CM1_CM_SHAPER_*` register definitions continue after line 17446.
- The actual register addresses, any generated register lists, and the C code that programs these fields are outside this chunk.
- Hardware reset values, legal enum values for mode/select fields, and required programming sequences are not present in this generated mask header and must be resolved from other headers, driver code, or hardware documentation.


### chunk_3b7c020ed295_0008 lines 17447-19958

# Chunk Research: chunk_3b7c020ed295_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 17447-19958

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for bit-field shifts and bit masks, not executable code. There are no functions, structs, enums, storage objects, conditional compilation blocks, or include-guard logic in this range.

The range contains 2,115 `#define` lines: 1,058 `__SHIFT` definitions and 1,057 `_MASK` definitions. It starts with the final three mask definitions for `CM1_CM_COEF_FORMAT`, continues through the end of the DPP1 color-management tail, covers DPP1 top/perfmon blocks, covers DPP2 CNVC, cursor, scaler, and color-management blocks, and ends partway through `CM2_CM_SHAPER_RAMB_REGION_12_13`.

## APIs And Data Defined

The exported API is the macro naming convention used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field inside a 32-bit MMIO register value.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field before or after shifting.

Major visible register families:

- `CM1_CM_*` tail: shaper control, shaper offsets/scales, shaper LUT index/data/write selection, shaper RAM A/B region programming for regions 0-33, shaper and HDR 3DLUT memory power control/status, 3DLUT mode/index/data/read-write controls, 3DLUT output normalization/offset/scale, and CM test/debug index/data.
- `DPP_TOP1_*`: DPP1 clock enables/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, CRC value readback/control fields, and host-read rate control.
- `DC_PERFMON12_*`: DPP1 perfmon counter control, run/stop/count-off selection, per-counter state fields for counters 0-7, perfmon global control, counter interrupt status/ack bits, and high/low counter readback fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 converter surface format, format expansion/bypass/crossbar/update-pending controls, FP bias/scale, color keyer low/high channels, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrix A/B coefficients, pre-degam, cursor enable/mode/update-pending/color/scale-bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM tap/data access, scaler mode/taps/2-tap sharpness, manual replicate factors, horizontal/vertical luma/chroma scale ratios and initial phases, black color, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer data/memory status, scaler memory power controls/status, and OBUF controls/memory power.
- `CM2_CM_*`: DPP2 color-management control; post-CSC and gamut-remap matrix A/B coefficient fields; bias fields; gamma correction (`GAMCOR`) and blend gamma (`BLNDGAM`) controls, LUT access, RAM A/B start/slope/base/end/offset/region programming for regions 0-33; HDR multiplier; memory power status/control; dealpha; coefficient format; and shaper controls, LUT access, RAM A regions 0-33, and partial RAM B regions 0-13.

The repeated LUT region registers use a consistent packed layout. Region pair registers store even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. Start/end control registers are repeated per color channel `B`, `G`, and `R`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated register-map order:

1. Finish an already-open `CM1_CM_COEF_FORMAT` register definition.
2. Define the remaining DPP1 CM shaper, shaper memory power, 3DLUT, and test/debug field macros.
3. Enter DPP1 top and perfmon address blocks.
4. Enter DPP2 CNVC config, cursor, DSCL, and CM address blocks.
5. Define DPP2 CM matrix, LUT, memory-power, dealpha, coefficient-format, and shaper fields.
6. Stop in the middle of the DPP2 CM shaper RAMB region definitions.

Runtime sequencing, polling, double-buffering behavior, and lock ordering are all in consumers that include this header and pair these field constants with register offsets.

## State And Data Effects

This header slice has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, or synchronize with locks.

The constants indirectly affect hardware when used by register read/modify/write helpers. Incorrect values in this chunk would alter bit packing for:

- DPP1/DPP2 color pipeline programming, including CSC matrices, gamut remap, bias, gamma correction, blend gamma, shaper LUTs, 3DLUT, HDR multiplier, dealpha, and coefficient format.
- DPP2 format conversion, cursor formatting, scaling, line-buffer partitioning, overscan, blanking/recout geometry, and OBUF behavior.
- DPP1 DPP top clock gating, resets, CRC capture, host-read throttling, and perfmon counter/interrupt operation.
- Memory power controls and status interpretation for CM, shaper, 3DLUT, DSCL LUT/LB, and OBUF memories.

Because this is a shift/mask header, it depends on matching offset definitions elsewhere. A correct mask applied to the wrong register offset, or a correct offset paired with a wrong mask, would still produce invalid hardware programming.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the corresponding MMIO register offset macros for the register names in this file.
- AMD display register helper macros consume the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming scheme to build bitfield operations.
- DCN 3.1.2 display code and generated register tables include this header with matching offsets to program DPP, CNVC, DSCL, CM, and perfmon blocks.
- The repeated instance prefixes matter: `CM1`/`DPP_TOP1`/`DC_PERFMON12` refer to DPP instance 1 surfaces, while `CNVC_CFG2`/`CNVC_CUR2`/`DSCL2`/`CM2` refer to DPP instance 2 surfaces.
- Hardware register database generation is an external dependency. The source tree shows the generated constants, but this chunk alone cannot prove that fields match silicon documentation.

## Risks And Invariants

- Boundary risk: lines 17447-17449 are only the mask half of `CM1_CM_COEF_FORMAT`; the matching `__SHIFT` definitions are immediately before this chunk.
- Boundary risk: line 19958 ends after `CM2_CM_SHAPER_RAMB_REGION_12_13__CM_SHAPER_RAMB_EXP_REGION13_NUM_SEGMENTS__SHIFT`; the four matching masks for `CM2_CM_SHAPER_RAMB_REGION_12_13` and later RAMB region definitions are after this chunk.
- The one-to-one pairing between each `__SHIFT` and its `_MASK` is a generated-header invariant. The total count is off by one in this range because both edges split register definitions.
- Many field groups are highly repetitive across RAM A/B, color channels, region pairs, and DPP instances. Copy or generation errors can be hard to spot because names and masks differ only by instance, channel, RAM bank, or region number.
- Several registers expose pending/current state fields, such as CM mode current fields, update-pending bits, perfmon active/status bits, and memory power status fields. Consumers must preserve read-only/status semantics; the header does not encode access type.
- Memory power force/disable fields and soft-reset fields can affect hardware availability. Wrong masks or shifts could power down memories, misread power state, or reset unrelated DPP subblocks.
- LUT programming fields include index/data/write-enable/color-select/host-select controls. Wrong field packing can corrupt gamma, blend, shaper, or 3DLUT contents rather than failing obviously.
- Matrix and bias fields are packed 16-bit or 19-bit fixed-point values. Consumers must use the correct coefficient format fields; this header does not describe signedness, fixed-point interpretation, or legal value ranges.
- Macro namespace is global after inclusion. Including mismatched ASIC-family shift/mask headers with the same register macro names can produce duplicate definitions or silently use the wrong field layout.

## Unresolved Cross-Chunk References

- The beginning of `CM1_CM_COEF_FORMAT`, including `CM_BIAS_FORMAT__SHIFT`, `CM_POST_CSC_COEF_FORMAT__SHIFT`, and `CM_GAMUT_REMAP_COEF_FORMAT__SHIFT`, is before this chunk.
- Earlier DPP1 CM definitions before `CM1_CM_COEF_FORMAT` are outside this range, including the preceding CM1 post-CSC, gamut-remap, gamma, and blend-gamma blocks.
- The rest of `CM2_CM_SHAPER_RAMB_REGION_12_13` follows this chunk, beginning with masks for regions 12 and 13, followed by later RAMB region pairs.
- File-level license text, include guard, earlier address blocks, later address blocks, and final `#endif` are outside the requested range.
- Register offsets and base-index selection for every visible register name must be resolved through the matching DCN 3.1.2 offset header.
- Access type, reset values, legal enum values, polling requirements, and sequencing constraints are not represented in this macro-only slice and require consumer code or hardware documentation.


### chunk_1c1c7fe9d7fd_0009 lines 19959-22467

# Chunk Research: chunk_1c1c7fe9d7fd_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 19959-22467

## Scope

This chunk is a generated-style slice of the DCN 3.1.2 register shift/mask header. It defines bit-position and bit-mask macros for display pipeline registers. There are no functions, structs, enums, storage objects, includes, or executable statements in this range.

The range contains 2,118 `#define` lines. All visible definitions follow the generated field API shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit shift for a named field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The chunk begins inside the `CM2_CM_SHAPER_RAMB_REGION_12_13` register, after its shift macros and with only mask macros visible, continues through the tail of DPP instance 2 color-management/perfmon fields, then covers most of DPP instance 3 converter, cursor, scaler, color-management, DPP top, and perfmon fields. It ends inside the `DC_PERFMON14_PERFMON_CNTL` register before the rest of the perfmon14 block.

## APIs And Data Defined

This header exports preprocessor constants consumed by AMD display register helper code. The macros do not perform reads or writes themselves; they describe field layout for registers whose addresses are supplied by the matching DCN 3.1.2 offset header.

Major register groups visible in this range:

- Partial `CM2` shaper and 3D LUT tail: `CM2_CM_SHAPER_RAMB_REGION_12_13` mask tail, `CM2_CM_SHAPER_RAMB_REGION_14_15` through `32_33`, `CM2_CM_MEM_PWR_CTRL2`, `CM2_CM_MEM_PWR_STATUS2`, `CM2_CM_3DLUT_*`, 3D LUT output normalization/offset/scale registers, and `CM2_CM_TEST_DEBUG_*`.
- `DPP_TOP2` top-level control and diagnostics: DPP clock/gate controls, soft reset fields for CNVC/DSCL/CM/OBUF, CRC value and CRC control fields, and host-read rate control.
- `DC_PERFMON13`: performance-counter control, counter-state selection for counters 0-7, perfmon state/rpt-count/control-off interrupt fields, current-value interrupt/ack/status fields, and low/high counter readout masks.
- `CNVC_CFG3`: DPP3 converter fields for surface pixel format, format expansion/conversion, alpha handling, bypass and clamp controls, floating-point bias/scale, color keyer thresholds, 2-bit alpha LUT, pre-dealpha, pre-CSC mode and coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR3`: cursor0 enable/type/mode, expansion, clamping, source selection, degamma, alpha, color, and floating-point scale/bias fields.
- `DSCL3`: scaler coefficient RAM selection/data, scaler mode and tap controls, DSCL control, 2-tap/alpha controls, manual replication, horizontal and vertical luma/chroma scale ratios and initial phases, black color, update/autocal controls, overscan, OTG blanking, recout/MPC size, line-buffer data format and memory control/status, DSCL memory power control/status, and output-buffer control/power fields.
- `CM3` color-management block: CM bypass/update, post-CSC controls and coefficients, gamut remap controls and coefficients, bias, gamma correction, blend gamma, HDR multiplier, memory power controls/status, dealpha and coefficient format controls, shaper control/LUT/configuration, 3D LUT mode/index/data/read-write/output normalization/output offset-scale fields, and test/debug fields.
- `DPP_TOP3`: instance-3 DPP clock/gate controls, soft reset, CRC readout/control, and host-read rate control.
- Partial `DC_PERFMON14`: performance-counter control, secondary counter control, counter state/select fields for counters 0-7, and the beginning of `PERFMON_CNTL`.

The `CM3` sections are highly regular. Gamma correction, blend gamma, and shaper registers each expose RAM A/RAM B start, end, offset, LUT index/data/control, and region mapping fields. The region registers generally pack two exponential regions per 32-bit register with low-region fields at shifts `0x0` and `0xc`, and high-region fields at shifts `0x10` and `0x1c`; the masks use the corresponding low/high bit ranges.

## Control Flow

There is no runtime control flow. The preprocessor also has no visible conditionals in this slice.

The only ordering is generated register-map order:

1. Finish the visible tail of DPP2 `CM2` shaper/3D-LUT/debug definitions.
2. Define DPP2 top-level and perfmon13 field layouts.
3. Define DPP3 converter, cursor, scaler, and color-management field layouts.
4. Define DPP3 top-level field layouts.
5. Start DPP3 perfmon14 field layouts.

Runtime sequencing, such as when to program LUTs, wait for update-pending bits, poll memory power status, acknowledge perf-counter interrupts, or reset subblocks, lives in driver code and hardware programming documentation rather than in this header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, mutate driver state, access MMIO, take locks, or perform synchronization.

The constants indirectly affect hardware state when included by code that uses them with register access helpers. Incorrect values in this chunk could cause consumer code to set, clear, poll, or acknowledge the wrong bits for:

- DPP2/DPP3 clock gating, soft resets, CRC capture, and host-read pacing.
- CNVC3 pixel format conversion, alpha handling, pre-CSC/pre-degamma, color keying, cursor, and floating-point scale/bias behavior.
- DSCL3 filter coefficient selection/programming, luma/chroma scaling, line-buffer setup, overscan, output geometry, and DSCL/OBUF memory power.
- CM3 post-CSC, gamut remap, gamma correction, blend gamma, shaper LUT, 3D LUT, memory power, HDR multiplier, and debug/test controls.
- DC_PERFMON13 and DC_PERFMON14 counter event selection, run/stop behavior, current-value interrupts, counter state selection, and interrupt acknowledgement.

Several visible fields are status or handshake-like fields by name, such as `*_UPDATE_PENDING`, `*_CURRENT`, `*_MEM_PWR_STATE`, `PERFCOUNTER_ACTIVE`, `*_INT_STATUS`, and `*_INT_ACK`. This header does not identify access type, reset value, write-one-to-clear behavior, or required polling order.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` supplies the matching register address macros. This chunk supplies only bit layouts.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` include both `dcn_3_1_2_offset.h` and `dcn_3_1_2_sh_mask.h`.
- AMD display register helper macros depend on the generated naming convention to pair offsets with field masks/shifts in register tables and MMIO read/write helpers.
- The hardware register database or generator is an external dependency. Local source alone cannot prove that a mask/shift matches DCN 3.1.2 silicon behavior.
- Adjacent ASIC-family headers, such as other `dcn_*_sh_mask.h` files, expose similarly named registers. Consumers must include the DCN 3.1.2 header that matches the selected offset table and hardware generation.

## Risks And Invariants

- Boundary risk: line 19959 starts with mask definitions for `CM2_CM_SHAPER_RAMB_REGION_12_13`; the corresponding comment and shift macros for this register are before the requested range.
- Boundary risk: line 22467 ends after `DC_PERFMON14_PERFMON_CNTL__PERFMON_RPT_COUNT_MASK`; the remaining masks for `DC_PERFMON14_PERFMON_CNTL` and subsequent `DC_PERFMON14_PERFMON_CNTL2`, current-value interrupt, and counter readout registers are after this chunk.
- For every complete field visible in this chunk, shift and mask values must stay paired. A correct mask with an incorrect shift, or vice versa, will silently corrupt field programming through generated helpers.
- Many registers are repeated per DPP instance and differ only by instance number prefixes such as `CM2` versus `CM3`, `DPP_TOP2` versus `DPP_TOP3`, and `DC_PERFMON13` versus `DC_PERFMON14`. Copy/generation errors can be hard to spot because the bit layouts are intentionally similar.
- Region-pair registers pack two logical LUT regions into one 32-bit register. Consumers must not treat low-region and high-region masks as independent registers.
- LUT programming fields (`*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, RAM A/B select, 30-bit enable, write-enable masks) likely have sequencing requirements not represented here. Wrong bit definitions can corrupt color pipelines rather than fail at compile time.
- Memory power force/disable/state fields must match the power-management code's expectations. Mismatched masks can leave DSCL, OBUF, shaper, or 3D-LUT memories in an unintended state.
- Perfmon status and ack masks must preserve write semantics. Treating a status bit like an ack bit, or using an ack mask on the wrong bit, can lose performance-counter interrupts or leave them asserted.
- Macro namespace is global after inclusion. Including incompatible ASIC-generation headers in one translation unit can produce redefinition hazards or bind register tables to the wrong field layout.

## Unresolved Cross-Chunk References

- The start of `CM2_CM_SHAPER_RAMB_REGION_12_13`, including its comment and all visible `__SHIFT` definitions, is before this chunk.
- Earlier DPP2 CM shaper setup, including `CM2_CM_SHAPER_RAMB_REGION_0_1` through `10_11` and the surrounding shaper control/LUT definitions, is before this chunk.
- The rest of `DC_PERFMON14_PERFMON_CNTL` follows this chunk, including masks for `PERFMON_CNTOFF_AND_OR`, `PERFMON_CNTOFF_INT_EN`, `PERFMON_CNTOFF_INT_STATUS`, and `PERFMON_CNTOFF_INT_ACK`.
- The remainder of the `DC_PERFMON14` block follows this chunk, including `PERFMON_CNTL2`, current-value interrupt/status/ack fields, and counter low/high value registers.
- File-level license text, include guard, previous DPP0-DPP2 register groups, later DPP3/perfmon continuation, and final `#endif` are outside this range.
- Access semantics, legal values, reset defaults, and programming order for these fields require consumer code and hardware documentation; this macro-only chunk exposes names and bit positions only.


### chunk_858ca6ababb8_0010 lines 22468-24989

# Chunk Research: chunk_858ca6ababb8_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 22468-24989

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header segment. It contains C preprocessor constants only; there are no functions, structs, runtime branches, or local data objects. The constants describe bit offsets (`__SHIFT`) and bit masks (`_MASK`) for DC performance-monitor registers, MPC/MPCC compositor control registers, MPC CRC/update-lock/status registers, and MPCC output gamma/gamut-remap register blocks.

The chunk starts in the middle of `DC_PERFMON14_PERFMON_CNTL`, after the `PERFMON_STATE` and `PERFMON_RPT_COUNT` mask definitions in the previous chunk. It ends in the middle of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, after only the first two shift fields for region 18/19 are visible.

## APIs and Constants

The exposed API surface is the generated macro set consumed by AMDGPU/DCN register access helpers. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` for zero-based bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask, usually with a 32-bit hexadecimal value and `L` suffix.

Major macro groups in this chunk:

- `DC_PERFMON14` tail:
  - Finishes high-bit count-off interrupt masks from `PERFMON_CNTL`.
  - Defines `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
  - Covers count-off interrupt type, clock enable, run-enable start/stop selectors, eight interrupt status/ack bits, counter-value high/low fields, and read selector bits.

- `MPCC0` through `MPCC3` under `dce_dc_mpc_mpcc<N>_dispdec`:
  - Top/bottom input selection and OPP routing: `MPCC_TOP_SEL`, `MPCC_BOT_SEL`, `MPCC_OPP_ID`.
  - Blending and background control: `MPCC_MODE`, alpha blend mode, alpha premultiplication mode, active-overlap-only, background BPC, bottom gain mode, global alpha, and global gain.
  - stereo/SM control: enable, mode, frame/field alternation, forced next-frame/top polarity, and current frame polarity.
  - Update locking, top/bottom gain, background RGB/YCbCr component values, OGAM memory power controls, and MPCC idle/busy/disabled status.

- MPC global configuration under `dce_dc_mpc_mpc_cfg_dispdec`:
  - `MPC_CLOCK_CONTROL` display clock gate/test clock fields.
  - `MPC_SOFT_RESET` bits for MPCC0..3, SFR0..3, SFT0..3, and whole-MPC reset.
  - `MPC_CRC_CTRL`, `MPC_CRC_SEL_CONTROL`, and CRC result registers for alpha/red, green/blue, and C components.
  - `MPC_PERFMON_EVENT_CTRL`, bypass background color registers, host read rate control, DPP pending-status bits, miscellaneous OPP/MPCC/DWB pending-status bits, vupdate lock-set bits for sets 0..3, and `MPC_DWB0_MUX`.

- Complete `DC_PERFMON15` block under `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`:
  - `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, and `PERFCOUNTER_STATE` cover event selection, counted value selection, increment mode, hardware stop/count-off/run/interrupt controls, active status, selector fields, and per-counter state for counters 0..7.
  - `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` mirror the perfmon control/readback pattern also seen for `DC_PERFMON14`.

- `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` under `dce_dc_mpc_mpcc_ogam<N>_dispdec`:
  - OGAM control: mode, LUT bank/select, PWL disable, and current mode/select readback.
  - LUT programming: 9-bit index, 18-bit data, color write mask, read color select/debug, host select, and config mode.
  - RAMA and RAMB piecewise-linear region programming for B/G/R channels:
    - start control, start slope, start base, end base, end/slope pairs, per-channel offsets, and region-pair registers `0_1` through `32_33`.
    - Region-pair fields use a repeated layout: low-region LUT offset, low-region segment count, high-region LUT offset, high-region segment count.
  - Gamut remap controls:
    - coefficient format, remap mode, and matrix coefficient pairs `C11_C12` through `C33_C34` for coefficient banks A and B.

- Partial `MPCC_OGAM3` block:
  - Complete control, LUT index/data/control, RAMA start/slope/base/end/offset, and RAMA region-pair definitions through `RAMA_REGION_16_17`.
  - Starts `RAMA_REGION_18_19` but only includes `REGION18_LUT_OFFSET__SHIFT` and `REGION18_NUM_SEGMENTS__SHIFT` before the chunk boundary.

## Control Flow

There is no executable control flow in this chunk. The file order is generated declaration order:

1. Complete the visible tail of `DC_PERFMON14` perfmon read/control fields.
2. Define four repeated MPCC compositor blocks for MPCC0 through MPCC3.
3. Define global MPC control, reset, CRC, pending-status, update-lock, and DWB mux fields.
4. Define a complete `DC_PERFMON15` performance-monitor block.
5. Define repeated OGAM/gamut-remap blocks for MPCC OGAM instances 0, 1, and 2.
6. Begin the same OGAM pattern for instance 3 and stop partway through RAMA region-pair definitions.

Runtime behavior is indirect. Driver code includes this header and uses the masks/shifts with register address macros and register read/write helpers to pack fields into MMIO or indirect register values.

## State Model

The macros describe hardware register state rather than software-owned state.

- `DC_PERFMON14` and `DC_PERFMON15` define performance counter configuration, start/stop conditions, interrupt status/ack bits, counter high/low readback fields, and per-counter state selectors.
- `MPCC0..3` define compositor pipeline state: selected top/bottom sources, target OPP, blend mode, alpha/gain values, background color, stereo/multiplane state machine fields, update lock source/status, OGAM memory power controls, and busy/idle/disabled status.
- MPC global registers define clock gating/test clock state, reset request bits, CRC capture enable/source/result state, background bypass color, pending update status for DPP/OPP/MPCC/DWB units, and vupdate lock-set state.
- `MPCC_OGAM0..3` define output gamma state: active/configured OGAM mode, LUT addressing/data, RAMA/RAMB PWL segment topology, per-channel start/end/slope/base/offset coefficients, and gamut remap matrix coefficients for banks A/B.

This header does not allocate, cache, validate, or mutate these states. It only provides bit-level constants for other code that owns sequencing and hardware access.

## Dependencies

Visible dependencies are generated-header conventions and matching register definitions elsewhere:

- Consumers need companion offset/address macros for the same register names, likely from the corresponding DCN 3.1.2 offset header.
- AMD display code uses generated `SF(...)`-style register-field tables in MPC implementations; the macros in this chunk are the field metadata half of that API.
- The address block comments (`dce_dc_mpc_mpcc0_dispdec`, `dce_dc_mpc_mpc_cfg_dispdec`, `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, `dce_dc_mpc_mpcc_ogam<N>_dispdec`) identify hardware blocks but are comments only.
- Repeated MPCC and OGAM instances are represented by macro-name replication, not C arrays, loops, or typed structures in this file.

There are no local includes, function calls, type references, or helper macro definitions in this line range.

## Risks and Invariants

- Boundary incompleteness: the first visible lines are only the final masks of `DC_PERFMON14_PERFMON_CNTL`; its field shifts and low masks are in the previous chunk. The final visible register, `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, is incomplete and must be continued in the next chunk.
- Mask/shift pairs are a hardware ABI. Any numeric drift changes register packing and can break display composition, color programming, CRC capture, or performance monitoring.
- The repeated MPCC and OGAM blocks depend on copy-generation consistency across instance numbers. `MPCC0..3` and `MPCC_OGAM0..2` appear structurally identical within their families, while `MPCC_OGAM3` is only partially present here.
- Several fields intentionally produce names ending in `MASK_MASK`, such as `MPC_CRC_SEL_CONTROL__MPC_CRC_MASK_MASK` and `MPCC_OGAM<N>_MPCC_OGAM_LUT_CONTROL__MPCC_OGAM_LUT_WRITE_COLOR_MASK_MASK`, because the hardware field itself is named `...MASK`.
- High-bit masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFF0000L` rely on normal Linux register-mask handling; manual consumers should avoid signed arithmetic assumptions.
- Reset, interrupt-ack, lock, and memory-power fields likely have side effects when written. This chunk cannot distinguish read-only, write-one-to-clear, latch, or self-clearing behavior; that is determined by hardware documentation and driver access sequences outside the header.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DC_PERFMON14_PERFMON_CNTL` and likely the earlier `DC_PERFMON14_PERFCOUNTER_*` definitions in the same address block.
- Next chunk: needed to complete `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19`, the remaining `MPCC_OGAM3` RAMA/RAMB region definitions, and its gamut-remap fields.
- Companion offset/address headers are required to map these field masks to actual register offsets and base indices.
- Driver-side MPC/MPCC/OGAM and perfmon users are outside this generated segment, so active usage, sequencing constraints, reset timing, lock ordering, and read/write permissions remain cross-file questions.


### chunk_823001fd0893_0011 lines 24990-27516

# Chunk Research: chunk_823001fd0893_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 24990-27516

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 shift/mask register-field header. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in display color-processing and adaptive-backlight hardware blocks. There are no functions, structs, enums, statements, or include-guard boundaries in this range.

The slice starts inside the `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` field group, covers the rest of the visible MPCC OGAM3 RAMA/RAMB region definitions, MPCC OGAM3 gamut-remap fields, MPC output mux/denorm/output CSC fields, MPC RMU global plus RMU0/RMU1 shaper and 3D LUT fields, and ABM0 through the first part of ABM2 fields. It ends after the five `__SHIFT` definitions for `ABM2_DC_ABM1_LS_SAMPLE_RATE`; that register's corresponding `_MASK` definitions continue after this chunk.

## APIs And Data Defined

- The public API surface is a set of C preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This line range has 2,107 `#define` lines: 1,055 shift constants and 1,052 mask constants. The count is intentionally unbalanced because the requested range starts and ends in the middle of register groups.
- MPCC OGAM3 fields define per-channel output gamma piecewise-linear table controls. Visible fields include RAMA regions 18-33, full RAMB start/end/offset/regions 0-33, and gamut-remap coefficient fields.
- MPC output fields cover `MPC_OUT0` through `MPC_OUT3`: output mux selection/status, rate/flow-control fields, denormalization mode and clamp limits, shared output CSC coefficient format, per-output CSC mode, and A/B matrix coefficients.
- MPC RMU fields cover global RMU control and memory power state, plus RMU0 and RMU1 shaper LUT programming, shaper RAMA/RAMB region layouts, 3D LUT mode/index/data/read-write control, output normalization factor, and RGB output offsets.
- ABM fields cover three adaptive backlight instances in this chunk: complete ABM0 and ABM1 field sets, and ABM2 from PWM level/control through the start of `DC_ABM1_LS_SAMPLE_RATE`.
- Common bit layouts repeat across instances. Examples include LUT region pairs with low-region fields at shifts `0x0` and `0xc`, high-region fields at `0x10` and `0x1c`, coefficient pairs split at `0x0` and `0x10`, lock bits at `0x1f`, and pending/readback/update controls in high bits.

## Control Flow

There is no runtime control flow in this chunk. The data influences control flow indirectly through token-pasting register tables and field update helpers:

1. DCN31 resource code includes `dcn_3_1_2_offset.h` and this matching `dcn_3_1_2_sh_mask.h`.
2. Register-list macros bind offsets from the offset header, while mask/shift-list macros paste register and field names from this header into shift/mask structs.
3. Runtime code calls register helpers such as `REG_SET`, `REG_UPDATE`, indexed LUT programming, and MMIO readback helpers using those prebuilt offsets, shifts, and masks.
4. The helper layer shifts field values into position and masks off affected bits before MMIO writes, or masks and shifts read values after MMIO reads.

For MPC, the visible fields are consumed through DCN MPC register definitions and constructors in the DCN31 resource path. For ABM, `dcn31_resource.c` builds `abm_regs[]`, `abm_shift`, and `abm_mask`, then creates per-pipe ABM objects via `dmub_abm_create()`.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Consumers use these constants to update hardware register state for color processing, LUT memory programming, output compositor routing, CSC/denorm behavior, RMU memory power, ABM PWM/backlight control, luma statistics, histogram collection, ACE parameters, and double-buffered update/lock control.
- MPCC OGAM3 state represented here includes RAM bank A/B region metadata, start/end slopes and bases, RGB offsets, and gamut-remap coefficients. These fields affect post-blend/output gamma and per-MPCC color remapping.
- MPC OUT state represented here selects output mux sources, enables or disables rate/flow-control behavior, controls denormalization clamp ranges, and programs output color-space-conversion matrices.
- RMU0/RMU1 state represented here controls shaper LUT index/data writes, region segmentation, 3D LUT addressing and read/write mode, output normalization, RGB offsets, and memory-power control/status.
- ABM state represented here includes current/target/user PWM levels, duty-cycle limits, ABM enable/bypass controls, sample-rate counters, per-frame update locks, IPCSC coefficient selection, ACE thresholds/slopes, HGLS read-progress/missed-frame bits, luma statistics, histogram bin controls, and histogram results.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this file and uses it to initialize DCN31 `mpc_shift`, `mpc_mask`, `abm_shift`, and `abm_mask`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` is the paired offset header. This chunk supplies bit positions and masks, but not MMIO offsets or base indices.
- MPC consumers rely on register/mask-list macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h`; the visible field names must match those token-pasting lists where used.
- ABM consumers rely on `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`, which defines `ABM_DCN302_REG_LIST`, `ABM_MASK_SH_LIST_DCN30`, `struct dce_abm_shift`, and `struct dce_abm_mask`.
- Runtime MMIO semantics depend on the generic AMD display register helpers and on hardware/firmware sequencing outside this header, including DMUB ABM control paths and MPC color-management programming paths.
- Sibling generated headers for nearby ASICs, such as `dcn_3_1_5_sh_mask.h`, carry similar blocks; they are useful for pattern comparison but are not interchangeable with this DCN 3.1.2 contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A single wrong shift or mask can silently program the wrong bits in a hardware register while still compiling cleanly.
- Shift/mask pairs must agree. For example, a field shifted to bit `0x10` must have a mask covering the same bit window; mismatches would corrupt adjacent fields.
- Token-pasted macro names are API names. Renaming a register prefix, field name, instance number, or suffix breaks consumers even if the numeric value is unchanged.
- Repeated instance blocks must stay instance-consistent. ABM0, ABM1, and ABM2 use parallel field layouts; copying fields between instances with the wrong prefix can direct a per-pipe operation to the wrong ABM block.
- Some generated field names are historically named by block rather than instance, such as `ABM2_DC_ABM1_*`; this is expected and should not be normalized manually.
- Lock, update-pending, readback, and missed-frame clear bits share high register bits in several ABM registers. Incorrect masks here can cause timing-sensitive update behavior, stale readbacks, or unintended clearing of status bits.
- RMU and MPCC LUT region definitions have dense repeated patterns for regions 0-33. Region-pair ordering and RAMA/RAMB bank distinction are essential for LUT programming.
- This chunk is not a standalone parse unit. It begins after earlier `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` shift definitions and ends before the `ABM2_DC_ABM1_LS_SAMPLE_RATE` mask definitions.

## Unresolved Cross-Chunk References

- Lines before 24990 contain the beginning of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_18_19` and earlier MPCC OGAM3 control, LUT, RAMA start/end/offset, and region definitions.
- Lines after 27516 contain the `_MASK` half of `ABM2_DC_ABM1_LS_SAMPLE_RATE`, the remaining ABM2 histogram/bin/result fields, likely further ABM instances or later display blocks, and the closing part of the generated header.
- The paired offset definitions for every register in this chunk are outside this file in `dcn_3_1_2_offset.h`; absolute MMIO addresses cannot be resolved from this chunk alone.
- The field lists used by actual consumers are outside the chunk. Some fields visible here may exist for generated completeness even if current DCN31 code initializes only a subset into runtime structs.
- Hardware semantics such as valid enum values, required write ordering, latch timing, and LUT programming protocol are not encoded in this header and must be recovered from MPC/ABM implementation code or ASIC documentation.


### chunk_d3b3fb169cb7_0012 lines 27517-30083

# Chunk Research: chunk_d3b3fb169cb7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 27517-30083

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor `#define` constants and generated register/address-block comments only; there are no C functions, structs, enums, executable statements, or local conditionals in this range.

The slice starts in the tail of the `ABM2_DC_ABM1_LS_SAMPLE_RATE` mask set, completes the rest of the visible ABM2 histogram result fields, covers the full `dce_dc_opp_abm3_dispdec` ABM3 block, covers repeated OPP output-pipe blocks for instances 0 through 3, covers DSCRM, OPP top, DC performance monitor, and ODM0 through ODM3 input blocks, then enters `dce_dc_optc_otg0_dispdec`. It ends inside `OTG0_OTG_DRR_TIMING_INT_STATUS`, after several shift macros and before that register's remaining shift and all mask definitions.

## APIs And Exports

The exported interface is macro-only. Each hardware register field is represented by a bit-position macro and a pre-shifted mask macro using the generated form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros have no linkage, storage, type safety, or access semantics beyond the C preprocessor. They are consumed by AMDGPU Display Core register tables and helper macros that combine register address definitions with shift/mask definitions for MMIO read-modify-write operations, status extraction, interrupt clearing, and polling.

The chunk defines 2,119 `#define` lines across 386 visible register/comment anchors. The constants are only meaningful with the companion DCN 3.1.2 register address headers and the display register accessor framework.

## Register Groups

The opening ABM2 tail contains histogram and luma-statistics fields:

- The first visible lines finish `ABM2_DC_ABM1_LS_SAMPLE_RATE` masks for sample-rate enable/reset/frame-count/initial-count and `ABM1_HGLS_REG_LOCK`.
- `ABM2_DC_ABM1_HG_BIN_*` fields define full-width histogram bin shift-flag and shift-index registers.
- `ABM2_DC_ABM1_HG_RESULT_1` through `ABM2_DC_ABM1_HG_RESULT_24` expose full-width histogram result readback fields.
- `ABM2_DC_ABM1_BL_MASTER_LOCK` exposes the high-bit backlight master lock.

The `dce_dc_opp_abm3_dispdec` block repeats the adaptive backlight management layout for ABM3:

- Backlight PWM level registers cover ambient/user/target/current/final/minimum duty values, each using 17-bit payload masks.
- `ABM3_BL1_PWM_ABM_CNTL`, `BL_UPDATE_SAMPLE_RATE`, and `GRP2_REG_LOCK` define ABM enable, ambient-level selection, automatic current/final duty-cycle update, sample-rate counters, frame-start double-buffer update controls, readback selection, and master-lock bypass.
- `ABM3_DC_ABM1_CNTL`, `IPCSC_COEFF_SEL`, ACE slope/offset/threshold/control registers, and HGLS read-progress registers define ABM processing enable/bypass, color coefficient selection, ambient contrast enhancement tables, and histogram/luma-statistics read-progress/status bits.
- `ABM3_DC_ABM1_LS_*`, `HG_SAMPLE_RATE`, `LS_SAMPLE_RATE`, `HG_BIN_*`, and `HG_RESULT_1` through `HG_RESULT_24` mirror the ABM luma statistics and histogram collection/readback interface.
- `ABM3_DC_ABM1_BL_MASTER_LOCK` closes the ABM3 block with the high-bit master lock field.

The OPP instance blocks repeat for `0` through `3`:

- `DPG*` display pattern generator fields cover enable, mode, dynamic range, bit depth, resolution selectors, field polarity, ramp offsets/increments, active dimensions, two color values per channel, horizontal offset/segment width, and double-buffer pending status.
- `FMT*` formatter fields cover RGB clamp lower/upper bounds, dynamic expansion, source selection, pixel encoding, subsampling mode/order, 4:2:0 phase-lock status/clear, bit-depth truncation, spatial and temporal dithering, random seed values, clamp control, stereo side-by-side override, 4:2:0 memory mode, and 4:2:2 output control.
- `OPPBUF*` output-buffer fields cover format, alpha/keyer controls, clamp bypass and format metadata, 3D view combiner controls, memory power-force settings, and power-state/status fields.
- `OPP_PIPE*` pipe control fields cover output pipe enable, reset, underflow status/clear, and clamp/dynamic-expansion CRC mode.
- `OPP_PIPE_CRC*` fields define CRC enable/mode, CRC source selection, continuous/update/window controls, CRC result select/status, masking, and three CRC result registers.

The DSCRM and OPP top blocks define cross-pipe output controls:

- `DSCRM0`, `DSCRM1`, and `DSCRM2` each expose DSC forward enable, forward source select, and DSC slice-width field definitions.
- `OPP_TOP_CLK_CONTROL` exposes OPP/DSCRM/FMT/ABM clock gate disable and force-on fields plus clock-on status.
- `OPP_ABM_CONTROL` selects ABM data source and destination pipes.

The `DC_PERFMON16` block defines display performance monitor fields:

- Counter control selects events and counted values, enables increment, start/stop/restart behavior, interrupt enables, and counter clock source.
- Counter state fields expose per-counter state values.
- Performance monitor control/state fields cover monitor enable, mode, repeat count, run status, overflow/counter-off interrupts, interrupt mask/type/ack fields, and 64-bit-ish counter value readback split across low/high registers.

The ODM input blocks repeat for `ODM0` through `ODM3`:

- Input global control fields cover enable, memory power mode, memory power force, output selection, stereo select, and memory power state.
- Data source select and data format fields cover segment/source selection, pixel component mapping, pixel expand mode, test pattern data enable, and pixel-per-cycle/bytes-per-pixel/width values.
- Input clock control, memory config, and spare registers expose clock gate disable, memory mode, and full-width spare fields.

The `dce_dc_optc_otg0_dispdec` block begins the first output timing generator:

- Timing geometry registers define horizontal/vertical totals, blanking intervals, sync A start/end/polarity/mode, and horizontal timing division.
- Dynamic refresh and v-total fields define min/max/mid v-total selection, event active periods, set-v-total-min masks, set-v-total-min interrupt status/ack/mask/type, and nominal vsync status/clear.
- Trigger and flow-control fields cover TRIGA/TRIGB source/pipe/polarity/status/edge/frequency/delay/clear, manual trigger bits, force-count-now modes, flow control source/polarity/granularity, and stereo force-next-eye.
- Core OTG state fields cover master enable, enable/immediate disable/disable-point, vertical count increment behavior, blank data color fields, underflow/status/counting flags, frame/VF/HV counters, count reset, force-vsync-next-line, vertical sync control, interlace status/control, stereo status/control, and 3D structure controls.
- Snapshot and interrupt fields cover snapshot trigger/status position/frame readback, general vertical/event interrupt enable/type/status/clear fields, update lock, double-buffer update mode/pending fields, vertical interrupt 0/1/2 position/control, and CRC controls/windows/data/masks.
- Synchronization and global update fields cover static-screen detection, GSL vsync gap measurement/control, master update mode/lock, clock enable/gate/reset/busy status, vstartup/vupdate/vready parameters, global sync status, GSL control/window, vupdate keepout, global update lock controls, manual flow control, and the beginning of DRR timing interrupt status.

## Control Flow

There is no local executable control flow. Runtime behavior is created by code that includes this header and uses these constants in register programming sequences:

1. A caller selects a generated register address and one or more field constants.
2. Helper macros or inline accessors shift values by `__SHIFT`, apply `_MASK`, and write the resulting value to a memory-mapped display register.
3. Status paths read a register, mask and shift the desired field, then branch or poll in driver code outside this header.
4. Interrupt and event paths use the status, clear, ack, mask, type, and enable fields to arm, observe, and acknowledge hardware events.

The visible hardware flows implied by this chunk include ABM luma/histogram collection, backlight PWM update sequencing, OPP formatter and pattern-generator programming, OPP CRC capture, DSC remap forwarding, OPP/ODM clock and memory-power management, performance counter programming, OTG timing generation, trigger handling, global update locking, vertical interrupt handling, CRC diagnostics, global sync/GSL coordination, and DRR event reporting.

## State

This chunk stores no software state. It describes bit layout for hardware-backed state in DCN MMIO registers.

State represented by the fields includes:

- Configuration state: ABM enables and ACE tables, PWM duty-cycle controls, pattern generator mode/dimensions/colors, formatter clamp/dither/pixel-format controls, OPP buffer formats, DSC forwarding, ODM source/data-format selection, OTG timing geometry, trigger routing, GSL windows, update-lock modes, and CRC capture modes.
- Status/readback state: ABM histogram and luma-statistics results, PWM current/final levels, DPG double-buffer pending, OPP pipe underflow, OPPBUF memory power state, DC perfmon state/counter values, ODM memory power state, OTG busy/underflow/count/frame/position/stereo/interlace/snapshot/CRC values, global sync status, GSL gap status, and DRR event status.
- Event and interrupt state: v-total-min events, vsync nominal clear, snapshot interrupts, vertical interrupt 0/1/2 events, vstartup/vupdate/vready events, update-pending bits, and the visible part of DRR timing/v-total-reach event fields.
- Locking and double-buffer state: ABM HGLS/ACE/backlight master locks, PWM group locks, OPP and OTG double-buffer pending/update modes, OTG update/master/global update locks, vupdate keepout, and GSL-mediated update lock behavior.

The macro names sometimes reveal likely access direction, such as `*_STATUS`, `*_PENDING`, `*_BUSY`, `*_CLEAR`, `*_ACK`, `*_MSK`, and `*_EN`, but the header does not encode read-only, write-one-to-clear, sticky, self-clearing, or volatile semantics. Those rules live in hardware documentation and in consuming driver code.

## Dependencies

This file depends on its generated context: include guards, earlier/later chunks, and companion DCN 3.1.2 register address definitions. A shift/mask macro is not independently useful without the corresponding `mm...` register address macro and AMD display register access helpers.

Visible downstream dependency patterns include:

- OPP formatter code, for example `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_opp.h`, consumes `FMT0_*` field names such as dynamic expansion, bit-depth, dither, clamp, pixel-encoding, and subsampling fields through `OPP_SF(...)` style field tables.
- OPTC/OTG code, for example `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.h`, consumes `OTG0_*` field names through `SF(...)` tables for timing, vstartup/vupdate/vready, update lock, global control, double-buffer control, and related OTG operations.
- IRQ service code refers to OTG interrupt source IDs and relies on the OTG global-sync and interrupt status fields defined by generated ASIC headers to mask, clear, and inspect hardware events.
- ABM, DPG, OPPBUF, OPP pipe CRC, DSCRM, OPP top, DC perfmon, and ODM consumers are outside this chunk but require the same generated naming and layout consistency.

Hardware dependencies are DCN 3.1.2 display register layout compatibility for the named `dce_dc_opp_*` and `dce_dc_optc_*` address blocks. These constants should not be mixed with another ASIC generation unless the consumer explicitly selects matching register tables.

## Risks And Invariants

- **Boundary incompleteness:** The chunk starts with only mask definitions for `ABM2_DC_ABM1_LS_SAMPLE_RATE`; its shift macros and comment anchor are in the previous chunk. It ends inside `OTG0_OTG_DRR_TIMING_INT_STATUS`, before the remaining DRR shift fields and all masks.
- **Generated-header fragility:** A wrong shift or mask can silently corrupt MMIO programming. Failure modes include bad backlight behavior, incorrect formatter output, bad CRC diagnostics, broken update-lock timing, missed interrupts, or unstable variable-refresh behavior.
- **Repeated-instance drift:** DPG/FMT/OPPBUF/OPP pipe/CRC and ODM blocks repeat across instances. A single divergent macro in one instance can break only that pipe and be hard to spot manually.
- **Status versus control ambiguity:** The macros do not prevent writing status-only fields or reading write-only clear/ack fields. Correct handling of event-clear, ack, interrupt-mask, and status bits must come from the hardware contract.
- **Lock sequencing risk:** ABM locks, PWM group locks, OPP/OTG double-buffer update locks, GSL update controls, and vupdate keepout fields imply ordering constraints. The header exposes bit positions but cannot enforce safe update sequencing.
- **Full-width and high-bit masks:** Many fields use `0xFFFFFFFFL`, `0xFFFF0000L`, or `0x80000000L`. Consumers should preserve 32-bit unsigned register semantics and avoid signed-long assumptions when manipulating masks.
- **Name stability:** Downstream register tables depend on exact generated macro names. Renaming or removing one definition is a compile-time API break; changing values is a runtime hardware-programming change.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the start of `ABM2_DC_ABM1_LS_SAMPLE_RATE`, including its comment anchor and shift macros, plus the earlier ABM2 luma-statistics field groups.
- The next chunk is needed for the rest of `OTG0_OTG_DRR_TIMING_INT_STATUS`, the following DRR registers such as reach range/change/trigger/control, and the rest of the `OTG0` block.
- Companion register address headers for DCN 3.1.2 are outside this slice and are required to map these masks to MMIO offsets.
- The generated register database or script that guarantees parity across OPP and ODM instances is not visible here.
- Driver code that defines the actual ABM, OPP, ODM, OPTC/OTG, IRQ, CRC, and perfmon programming sequences is outside the chunk; this slice only exposes the bit layout those flows consume.


### chunk_26de9abab4f1_0013 lines 30084-32552

# Chunk Research: chunk_26de9abab4f1_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 30084-32552

## Scope

This chunk is part of the generated DCN 3.1.2 register shift/mask header for AMD display hardware. It contains preprocessor constants only: `#define` entries for field shifts and bit masks, grouped by register comments and address-block comments. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The slice starts in the tail of the `dce_dc_optc_otg0_dispdec` block, immediately after the first half of `OTG0_OTG_DRR_TIMING_INT_STATUS`. It then covers the full `dce_dc_optc_otg1_dispdec` and `dce_dc_optc_otg2_dispdec` address blocks, and most of `dce_dc_optc_otg3_dispdec`, ending at the first four macros for `OTG3_OTG_DRR_CONTROL`. The next line after the chunk continues the `OTG3` tail with `OTG3_OTG_M_CONST_DTO0`, `OTG3_OTG_M_CONST_DTO1`, request/DSC/pipe-update/spare registers, then moves into the `dce_dc_optc_optc_misc_dispdec` block.

Visible counts in this chunk:

- 2,141 `#define` constants.
- 320 register groups.
- 46 visible `OTG0_*` tail constants.
- 706 `OTG1_*` constants.
- 706 `OTG2_*` constants.
- 683 `OTG3_*` constants.

## API Surface

The exported API is the macro namespace consumed by DC display register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.
- Register names are instance-qualified, for example `OTG1_OTG_H_TOTAL`, `OTG2_OTG_CRC_CNTL`, and `OTG3_OTG_GLOBAL_SYNC_STATUS`.

The chunk provides field metadata for output timing generator instances 0-3, especially:

- Timing geometry: `OTG*_OTG_H_TOTAL`, `OTG*_OTG_H_BLANK_START_END`, `OTG*_OTG_H_SYNC_A`, `OTG*_OTG_V_TOTAL`, `OTG*_OTG_V_TOTAL_MIN`, `OTG*_OTG_V_TOTAL_MAX`, `OTG*_OTG_V_TOTAL_MID`, `OTG*_OTG_V_BLANK_START_END`, `OTG*_OTG_V_SYNC_A`.
- Timing control and dynamic refresh: `OTG*_OTG_H_TIMING_CNTL`, `OTG*_OTG_V_TOTAL_CONTROL`, `OTG*_OTG_V_TOTAL_INT_STATUS`, `OTG*_OTG_DRR_TIMING_INT_STATUS`, `OTG*_OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG*_OTG_DRR_V_TOTAL_CHANGE`, `OTG*_OTG_DRR_TRIGGER_WINDOW`, `OTG*_OTG_DRR_CONTROL`.
- Triggering and forced counters: `OTG*_OTG_TRIGA_CNTL`, `OTG*_OTG_TRIGB_CNTL`, manual trigger registers, `OTG*_OTG_FORCE_COUNT_NOW_CNTL`, `OTG*_OTG_COUNT_CONTROL`, `OTG*_OTG_COUNT_RESET`.
- Output control and status: `OTG*_OTG_CONTROL`, `OTG*_OTG_STATUS`, `OTG*_OTG_STATUS_POSITION`, frame/VF/HV count status, nominal vertical position, master enable, update lock, double-buffer control, and pipe-update status.
- Interrupt placement and enable/status: `OTG*_OTG_INTERRUPT_CONTROL`, `OTG*_OTG_VERTICAL_INTERRUPT0_*`, `OTG*_OTG_VERTICAL_INTERRUPT1_*`, `OTG*_OTG_VERTICAL_INTERRUPT2_*`, `OTG*_OTG_GLOBAL_SYNC_STATUS`.
- CRC capture: `OTG*_OTG_CRC_CNTL`, `OTG*_OTG_CRC_CNTL2`, CRC window controls, CRC data registers, and CRC signal masks.
- Stereo and 3D: `OTG*_OTG_STEREO_STATUS`, `OTG*_OTG_STEREO_CONTROL`, `OTG*_OTG_STEREO_FORCE_NEXT_EYE`, `OTG*_OTG_3D_STRUCTURE_CONTROL`.
- Global sync/update-locking: `OTG*_OTG_VSTARTUP_PARAM`, `OTG*_OTG_VUPDATE_PARAM`, `OTG*_OTG_VREADY_PARAM`, `OTG*_OTG_MASTER_UPDATE_LOCK`, `OTG*_OTG_GSL_CONTROL`, `OTG*_OTG_GSL_WINDOW_X`, `OTG*_OTG_GSL_WINDOW_Y`, `OTG*_OTG_VUPDATE_KEEPOUT`, `OTG*_OTG_GLOBAL_CONTROL0` through `OTG*_OTG_GLOBAL_CONTROL4`.
- Display stream compression and miscellaneous tail registers: `OTG*_OTG_DSC_START_POSITION`, `OTG*_OTG_REQUEST_CONTROL`, `OTG*_OTG_M_CONST_DTO0`, `OTG*_OTG_M_CONST_DTO1`, and spare register groups where visible.

The constants are included by DCN 3.1 code through `dcn/dcn_3_1_2_sh_mask.h`. Observed include sites include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`

The main visible consumer pattern is the resource initializer in `dcn31_resource.c`, where `OPTC_COMMON_MASK_SH_LIST_DCN3_1(__SHIFT)` and `OPTC_COMMON_MASK_SH_LIST_DCN3_1(_MASK)` populate `struct dcn_optc_shift` and `struct dcn_optc_mask`. Those list macros come from `display/dc/optc/dcn31/dcn31_optc.h` and expand through the `SF(register, field, suffix)` helper to these generated names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Complete the visible tail of the `OTG0` dynamic refresh and pipe-update/spare definitions.
2. Declare all visible `OTG1` shift/mask constants in register order.
3. Declare all visible `OTG2` shift/mask constants in the same register order and mostly the same field layout as `OTG1`.
4. Begin `OTG3` and proceed through timing, status, interrupt, CRC, global sync, and DRR registers.
5. Stop mid-`OTG3_OTG_DRR_CONTROL`.

At compile time, register-helper macros use token concatenation to select these definitions. Runtime display control code then reads/writes hardware registers using compiled tables of register addresses, shifts, and masks. A missing or incorrect definition here would normally surface as a build failure if the name is absent, or as incorrect hardware bit manipulation if the name exists but the value is wrong.

## State and Data Model

The chunk models hardware state layout, not software-owned state. Each pair of shift and mask macros describes how to encode or decode a field inside a memory-mapped display controller register.

Common field-width patterns visible in the chunk:

- 15-bit timing coordinates and totals use masks such as `0x00007FFFL` or upper-half variants such as `0x7FFF0000L`.
- 10-bit or 16-bit update-window offsets use masks such as `0x000003FFL`, `0x0000FFFFL`, and combined high-field masks.
- Single-bit enables/status/clear fields use one-hot masks, often at bit 0, 4, 8, 12, 16, or 31 depending on register semantics.
- Full-width DTO, readback, CRC data, and spare fields use `0xFFFFFFFFL`.

The repeated `OTG1`, `OTG2`, and `OTG3` blocks encode per-instance display pipeline state. Driver code treats these as separate hardware instances, while the field names remain structurally parallel so the same OPTC code can operate on multiple timing generators by indexing register tables.

## Dependencies

This chunk depends on the surrounding generated register-header contract:

- Include guard and license are defined near the top of the file, outside this chunk.
- Address offsets and base-index macros live in `dcn_3_1_2_offset.h`; this chunk only supplies field-level shifts and masks.
- The `reg_helper.h` macros and display resource code use `FD_SHIFT`, `FD_MASK`, `SF`, `SRI`, and related token-pasting helpers to combine offset and mask/shift definitions.
- `dcn31_optc.h` defines the OPTC register and field lists that select a subset of these macros for `struct dcn_optc_registers`, `struct dcn_optc_shift`, and `struct dcn_optc_mask`.
- IRQ handling in `irq_service_dcn31.c` depends on corresponding interrupt register definitions and source IDs, with this header supplying the field-level mask/shift values for DCN 3.1.2.
- DMUB support in `dmub_dcn31.c` includes the same generated header for DMUB register field access, although the OTG fields in this chunk are primarily display/OPTC-oriented.

## Risks

- Because this is generated hardware metadata, semantic correctness depends on the ASIC register database. A typo in a mask or shift can compile cleanly while causing writes to target the wrong hardware bits.
- The chunk boundary cuts through `OTG0_OTG_DRR_TIMING_INT_STATUS` at the start and `OTG3_OTG_DRR_CONTROL` at the end. Any per-register audit must combine adjacent chunks before declaring those registers complete.
- The repeated per-instance blocks invite copy/paste or generator skew. `OTG1`, `OTG2`, and `OTG3` are expected to be mostly parallel, so one-off value differences should be checked against hardware specification rather than normalized manually.
- Field naming must remain aligned with list macros in `dcn31_optc.h`. Removing or renaming a generated macro breaks token-pasted table initialization; changing only the value can introduce runtime display timing, interrupt, CRC, vblank, DRR, or update-lock bugs.
- Some field names overlap with logical concepts used by higher-level display code, such as vblank/vupdate, master update lock, GSL, CRC, stereo, and dynamic refresh rate. Mismatched masks in those areas are likely to create subtle mode-setting or interrupt-timing failures rather than local compile errors.

## Unresolved Cross-Chunk References

- The chunk starts after the first `OTG0_OTG_DRR_TIMING_INT_STATUS` field declarations. The earlier part of that register, along with the complete `OTG0` timing/control/CRC/global-sync block, must be read from the previous chunk.
- The chunk ends before the rest of `OTG3` tail registers: `OTG3_OTG_M_CONST_DTO0`, `OTG3_OTG_M_CONST_DTO1`, `OTG3_OTG_REQUEST_CONTROL`, `OTG3_OTG_DSC_START_POSITION`, `OTG3_OTG_PIPE_UPDATE_STATUS`, and `OTG3_OTG_SPARE_REGISTER` continue in the following lines.
- The following chunk also begins the `dce_dc_optc_optc_misc_dispdec` block, including `DWB_SOURCE_SELECT`, which is referenced by the DCN 3.1 OPTC register list and is adjacent to this OTG series.
- The macro list that maps all this data into runtime tables is outside this source file, chiefly in `display/dc/optc/dcn31/dcn31_optc.h` and `display/dc/resource/dcn31/dcn31_resource.c`; this chunk alone cannot determine which fields are actively used by each runtime path.
- Address offsets for the same registers are not present here and must be paired from `dcn_3_1_2_offset.h` for a complete register-access map.


### chunk_2f13364443b7_0014 lines 32553-34987

# Chunk Research: chunk_2f13364443b7_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 32553-34987

## Scope

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register/address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct hardware accesses in this range.

The visible API surface is the generated macro namespace consumed by AMDGPU display code through token-pasted register helper macros. In this repository, `dcn_3_1_2_sh_mask.h` is included by `display/dc/resource/dcn31/dcn31_resource.c`, `display/dc/irq/dcn31/irq_service_dcn31.c`, and `display/dmub/src/dmub_dcn31.c`.

This range contains 2,165 `#define` lines, 250 comment lines, and 20 blank lines. It starts inside `OTG3_OTG_DRR_CONTROL`, after the first shift definition for that register, and ends inside `DP1_DP_SEC_CNTL2`, before that register's final masks and later DP1 secondary-data controls.

## APIs And Register Blocks

### OTG3 tail

Lines 32553-32581 finish the visible tail of the OTG3 timing-generator block:

- `OTG3_OTG_DRR_CONTROL`: dynamic refresh rate average-frame and last-used vertical-total fields, though the `OTG_DRR_AVERAGE_FRAME__SHIFT` line is immediately before this chunk.
- `OTG3_OTG_M_CONST_DTO0` and `OTG3_OTG_M_CONST_DTO1`: full-width phase and modulo fields for the M constant DTO.
- `OTG3_OTG_REQUEST_CONTROL`: horizontal duplicate request mode field.
- `OTG3_OTG_DSC_START_POSITION`: DSC start X and line-number fields.
- `OTG3_OTG_PIPE_UPDATE_STATUS`: flip, DC register update, cursor update, and vupdate keepout status bits.
- `OTG3_OTG_SPARE_REGISTER`: full-width spare register field.

The start of the OTG3 DRR/update-control area is outside this chunk.

### OPTC misc

Lines 32584-32664 cover `dce_dc_optc_optc_misc_dispdec`:

- `DWB_SOURCE_SELECT`: source selectors for DWB0-DWB2.
- `GSL_SOURCE_SELECT`: GSL ready-source and timing-sync source selectors.
- `OPTC_CLOCK_CONTROL`: DISPCLK gating/clock-on and OPTC test clock select fields.
- `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, and `ODM_MEM_PWR_STATUS`: per-ODM memory power force/disable/status fields and unassigned/vblank power modes.
- `OPTC_MISC_SPARE_REGISTER`: small spare field.

These macros support display writeback, global-swap-lock readiness, OPTC clock control, and ODM memory power programming. `ODM_MEM_PWR_CTRL3` is visibly consumed by DCN31 resource/hwseq mask-shift tables.

### DC_PERFMON17

Lines 32668-32802 cover `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` for performance monitor instance 17:

- `DC_PERFMON17_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE`: event selection, counted-value type, increment/run/control modes, hardware stop/count-off selection, restart/interrupt/active bits, and per-counter state selectors.
- `DC_PERFMON17_PERFMON_CNTL` and `CNTL2`: perfmon state, repeat/count-off interrupt handling, counter selection, start/stop/clear mode controls, and interrupt mask/type fields.
- `DC_PERFMON17_PERFMON_CVALUE_INT_MISC`: per-counter value-reached status, clear, interrupt mask, and interrupt type fields for counters 0-7.
- `DC_PERFMON17_PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: low/high counter value and comparison value fields.

The macros expose perf counter configuration and status bits only; event meanings and sampling policy live in perfmon users outside this header.

### HPD0 through HPD4

Lines 32806-33040 define five repeated hot-plug-detect address blocks: `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`.

Each HPD instance provides the same register field API:

- `DC_HPD_INT_STATUS`: HPD interrupt status, sense, delayed sense, RX interrupt status, and connect/disconnect toggle filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt acknowledge and enable bits for HPD and HPD RX.
- `DC_HPD_CONTROL`: HPD enable and connection status.
- `DC_HPD_FAST_TRAIN_CNTL`: fast-train enable, delay, and status.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect toggle timer controls.

The DCN31 IRQ service uses these names through `IRQ_REG_ENTRY(HPD, reg_num, ...)` and `SRI(DC_HPD_INT_STATUS, HPD, reg_num)` style token pasting, so the generated `HPD<n>_...__FIELD_MASK` symbols are part of interrupt registration.

### DP0

Lines 33046-33834 cover a complete visible `dce_dc_dio_dp0_dispdec` block. It defines field layouts for:

- Link and stream setup: `DP0_DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_MSA_COLORIMETRY`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_MSA_MISC`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_LINK_FRAMING_CNTL`, `DP_HBR2_EYE_PATTERN`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
- DP PHY control and diagnostics: `DP_DPHY_CNTL`, `DP_DPHY_TRAINING_PATTERN_SEL`, `DP_DPHY_SYM0` through `SYM2`, `DP_DPHY_8B10B_CNTL`, `DP_DPHY_PRBS_CNTL`, `DP_DPHY_SCRAM_CNTL`, `DP_DPHY_CRC_EN`, `DP_DPHY_CRC_CNTL`, `DP_DPHY_CRC_RESULT`, `DP_DPHY_CRC_MST_CNTL`, `DP_DPHY_CRC_MST_STATUS`, `DP_DPHY_FAST_TRAINING`, `DP_DPHY_FAST_TRAINING_STATUS`, `DP_DPHY_BS_SR_SWAP_CNTL`, and `DP_DPHY_HBR2_PATTERN_CONTROL`.
- Secondary-data and audio packet control: `DP_SEC_CNTL`, `DP_SEC_CNTL1` through `DP_SEC_CNTL7`, `DP_SEC_FRAMING1` through `FRAMING4`, `DP_SEC_AUD_N`, `DP_SEC_AUD_M`, readback registers, `DP_SEC_TIMESTAMP`, `DP_SEC_PACKET_CNTL`, `DP_SEC_METADATA_TRANSMISSION`, and GSP8-GSP11 controls/status.
- MST/MSA/MSO/DSC support: `DP_MSE_RATE_CNTL`, `DP_MSE_RATE_UPDATE`, `DP_MSE_SAT0` through `SAT2` and status registers, `DP_MSE_LINK_TIMING`, `DP_MSE_MISC_CNTL`, `DP_MSA_TIMING_PARAM1` through `PARAM4`, `DP_MSO_CNTL`, `DP_MSO_CNTL1`, `DP_DSC_CNTL`, `DP_DSC_BYTES_PER_PIXEL`, `DP_ALPM_CNTL`, `DP_DB_CNTL`, and `DP_MSA_VBID_MISC`.

These macros are used by link-encoder and stream-encoder abstractions to program DP link training, video timing, MSA, MST allocation, DSC, ALPM, secondary data packets, GSP packets, and packet double-buffer behavior.

### DIG0, HDMI, and TMDS

Lines 33835-34447 cover `dce_dc_dio_dig0_dispdec`, including:

- DIG front/back-end and diagnostics: `DIG0_DIG_FE_CNTL`, `DIG_OUTPUT_CRC_CNTL`, `DIG_OUTPUT_CRC_RESULT`, `DIG_CLOCK_PATTERN`, `DIG_TEST_PATTERN`, `DIG_RANDOM_PATTERN_SEED`, `DIG_FIFO_STATUS`, `DIG_BE_CNTL`, `DIG_BE_EN_CNTL`, `DIG_VERSION`, and `FORCE_DIG_DISABLE`.
- HDMI control/status and packet controls: `HDMI_METADATA_PACKET_CONTROL`, `HDMI_CONTROL`, `HDMI_STATUS`, `HDMI_AUDIO_PACKET_CONTROL`, `HDMI_ACR_PACKET_CONTROL`, `HDMI_VBI_PACKET_CONTROL`, `HDMI_INFOFRAME_CONTROL0`, `HDMI_INFOFRAME_CONTROL1`, `HDMI_GENERIC_PACKET_CONTROL0` through `CONTROL10`, `HDMI_DB_CONTROL`, ACR N/CTS values for 32/44/48 kHz families, and ACR sent-value status registers.
- Audio formatter and TMDS: `AFMT_CNTL`, `TMDS_CNTL`, `TMDS_CONTROL_CHAR`, `TMDS_CONTROL0_FEEDBACK`, `TMDS_STEREOSYNC_CTL_SEL`, sync character patterns, `TMDS_CTL_BITS`, `TMDS_DCBALANCER_CONTROL`, `TMDS_SYNC_DCBALANCE_CHAR`, and generated TMDS control-symbol registers.

Stream encoder headers in adjacent DCN generations map many of these fields with `SE_SF(...)`, especially `DIG0_HDMI_CONTROL` and HDMI packet controls. This chunk defines the DCN 3.1.2 bit positions and masks that make those generic stream-encoder fields concrete.

### DP1 start

Lines 34448-34987 begin `dce_dc_dio_dp1_dispdec`. The visible DP1 block mirrors the earlier DP0 layout through the start of `DP1_DP_SEC_CNTL2`:

- Complete visible link, stream, MSA, DPHY, CRC, fast-training, secondary-data base controls, MSE, MSA timing, MSO, and DSC registers through `DP1_DP_DSC_CNTL`.
- `DP1_DP_SEC_CNTL2` is partially visible. The chunk includes GSP1-GSP7 send, pending, deadline-missed, and any-line shifts; the `DP_SEC_GSP11_PPS` shift; and masks through `DP_SEC_GSP7_SEND_DEADLINE_MISSED_MASK`.

The final masks for `DP1_DP_SEC_CNTL2` and all following DP1 secondary-data line-number/status controls are outside this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, pairs these shift/mask macros with matching register offset macros, and uses register helpers such as `REG_SET`, `REG_GET`, `SE_SF`, `LE_SF`, `HWS_SF`, and IRQ registration macros.

The implicit hardware flows represented by field names include:

- OTG/OPTC update and timing flow: DRR state, DSC start placement, pending pipe updates, global swap lock source selection, DWB source selection, and memory power transitions.
- Perfmon flow: select events, configure counters, start/stop/clear counters, arm interrupts, inspect active/state bits, and compare counted values against thresholds.
- HPD interrupt flow: sense HPD state, filter connect/disconnect toggles, acknowledge HPD or HPD RX interrupts, and enable fast train.
- DP link flow: configure link status/training, pixel format, video stream timing, M/N, MSA/VBID, PHY training patterns, scrambler/PRBS/CRC, fast training, MST allocation, MSO, DSC, ALPM, and secondary-data packet emission.
- HDMI/TMDS flow: configure DIG source/output mode, HDMI deep color/scrambling/packet timing, generic packets, ACR values, double-buffered packet updates, audio formatter enable, TMDS symbols, and FIFO/error status.

Ordering constraints, polling loops, write-one-to-clear semantics, self-clearing bits, and hardware side effects are not encoded in this generated header.

## State

This chunk defines immutable compile-time constants. The runtime state represented by the constants falls into several groups:

- Configuration state: clock gates, source selectors, memory power force/disable modes, interrupt enables, HPD filters, DP/HDMI stream enables, pixel format, MSA timing, PHY training, DSC/MSO/MST setup, packet enables, line numbers, and double-buffer selection.
- Live status state: HPD sense/status, fast-train status, perfmon active/counter states, FIFO status, HDMI status, DP link status, DPHY CRC/MST status, send-pending bits, deadline-missed bits, ALPM status, and GSP enable double-buffer status.
- Interrupt/ack state: HPD and HPD RX ack bits, perfmon value/count-off interrupt fields, DP video stream disable interrupt fields, fast-training completion/error acknowledgements, FIFO overflow/underflow acknowledgements, and generic packet deadline status.
- Data/value windows: perfmon high/low counter values, HDMI ACR values/readbacks, DP audio M/N values/readbacks, MSE slot allocation tables, CRC results, TMDS generated control values, and GSP payload byte fields.

The macros are untyped preprocessor constants, so consumers must pair each `*_SHIFT` and `*_MASK` with the correct register and ASIC generation.

## Dependencies

- Depends on matching DCN 3.1.2 register offset headers, especially `dcn/dcn_3_1_2_offset.h`, for register addresses and base indices.
- Depends on AMDGPU display register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Depends on DCN31 resource, IRQ, DMUB, DIO/link encoder, stream encoder, HPD, and hwseq code to impose sequencing and interpret hardware semantics.
- Depends on generated hardware register specifications for DCN 3.1.2. The repeated HPD and DP channel patterns indicate this file should be regenerated from authoritative ASIC data rather than hand-edited.
- Depends on adjacent chunks for complete boundary registers: the first line is not the start of `OTG3_OTG_DRR_CONTROL`, and the final line is not the end of `DP1_DP_SEC_CNTL2`.

## Risks

- Partial boundary registers are easy to misinterpret. `OTG3_OTG_DRR_CONTROL__OTG_DRR_AVERAGE_FRAME__SHIFT` is just before this chunk, and `DP1_DP_SEC_CNTL2` continues just after this chunk.
- Repeated channel blocks create copy/generation risk. HPD0-HPD4 and DP0/DP1 are structurally similar, so a single bad mask can affect only one connector/link while compiling normally.
- Generated fields named `*_MASK` produce macro names ending in `_MASK_MASK`, such as interrupt-mask fields. Consumers must distinguish the generated suffix from the hardware field's semantic name.
- High-bit masks such as `0x80000000L`, full-width masks such as `0xFFFFFFFFL`, and high-nibble packet masks rely on unsigned-style register operations; signed arithmetic or ad hoc bit handling could introduce sign-extension or truncation bugs.
- Ack, clear, reset, send, and pending bits likely have hardware side effects that are invisible here. This header cannot enforce required write ordering, polling, or write-one-to-clear behavior.
- Packet timing fields are sensitive. Incorrect HDMI/DP secondary-data, GSP, ACR, MSA, MST, DSC, or MSO field values can manifest as intermittent display, audio, packet, or link-training failures rather than immediate build errors.
- Manual edits to this generated header are risky because related offset/default/mask headers and cross-generation channel tables must remain synchronized.

## Unresolved Cross-Chunk References

- The preceding OTG3 block starts before line 32553. In particular, `OTG3_OTG_DRR_CONTROL__OTG_DRR_AVERAGE_FRAME__SHIFT` is outside this chunk at line 32552, and earlier DRR trigger/window/update controls are also outside this range.
- Later `DP1_DP_SEC_CNTL2` definitions are outside this chunk: `DP_SEC_GSP7_SEND_ANY_LINE_MASK` and `DP_SEC_GSP11_PPS_MASK` follow immediately after line 34987.
- DP1 secondary-data line-number and double-buffer disable/status registers, including `DP1_DP_SEC_CNTL3` and later controls, continue after this chunk.
- DP instances beyond DP1, additional DIG/HPD instances, AUX blocks, VPG/AFMT blocks, and other DCN 3.1.2 register sections are outside this chunk.
- Exact runtime sequencing for HPD interrupts, DP link training, HDMI/TMDS packet programming, perfmon sampling, ODM memory power, and OTG update handling must be resolved in AMDGPU display source files that consume these generated macros.


### chunk_3e4facec7674_0015 lines 34988-37388

# Chunk Research: chunk_3e4facec7674_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 34988-37388

## Scope Notes

This chunk is a generated AMD DCN 3.1.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, local variables, or runtime branches.

The requested line range starts inside the `DP1_DP_SEC_CNTL2` mask list, then covers the tail of the DP1 DisplayPort secondary-packet block, a full `DIG1` HDMI/TMDS digital block, a full `DP2` DisplayPort block, a full `DIG2` HDMI/TMDS digital block, and the beginning of the `DP3` DisplayPort block. It ends after the shift fields for `DP3_DP_DPHY_8B10B_CNTL`, before that register's masks. Within the range there are 2171 `#define` lines: 1086 `__SHIFT` macros and 1085 `_MASK` macros. The mismatch is caused by the chunk ending in the middle of `DP3_DP_DPHY_8B10B_CNTL`.

## APIs And Register Field Constants

The API surface exported by this chunk is the macro namespace for DCN 3.1.2 MMIO register fields. Consumers combine these field constants with register-offset macros from `dcn_3_1_2_offset.h` and AMD display register helper macros.

The generated convention is consistent across the slice:

- `REGISTER__FIELD__SHIFT` gives the bit offset for packing or decoding a field value.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field in the 32-bit register.

Major visible macro groups:

- `DP1` secondary-packet tail:
  - The first two lines are masks for `DP1_DP_SEC_CNTL2`, covering `DP_SEC_GSP7_SEND_ANY_LINE` and `DP_SEC_GSP11_PPS`; their register comment and matching shifts are before this range.
  - `DP1_DP_SEC_CNTL3` through `DP1_DP_SEC_CNTL6` define generic secondary packet line-number fields and per-GSP double-buffer disable bits.
  - `DP1_DP_SEC_CNTL7` defines send-active and send-in-idle status/control bits for GSP0 through GSP7.
  - `DP1_DP_DB_CNTL`, `DP1_DP_MSA_VBID_MISC`, `DP1_DP_SEC_METADATA_TRANSMISSION`, `DP1_DP_DSC_BYTES_PER_PIXEL`, `DP1_DP_ALPM_CNTL`, `DP1_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DP1_DP_GSP_EN_DB_STATUS` cover double-buffering, MSA/VBID overrides, metadata packets, DSC bytes-per-pixel, ALPM link sleep/standby, and GSP8-GSP11 packet status.
- `DIG1` digital/HDMI/TMDS block under `dce_dc_dio_dig1_dispdec`:
  - `DIG1_DIG_FE_CNTL` exposes front-end source selection, DP/HDMI mode enables, symbol clock controls, FE power gating, display BLANK and reset fields, and stream routing fields.
  - CRC/test-pattern groups include `DIG1_DIG_OUTPUT_CRC_CNTL`, `DIG1_DIG_OUTPUT_CRC_RESULT`, `DIG1_DIG_CLOCK_PATTERN`, `DIG1_DIG_TEST_PATTERN`, `DIG1_DIG_RANDOM_PATTERN_SEED`, and `DIG1_DIG_FIFO_STATUS`.
  - HDMI control groups include metadata packet control, HDMI mode/color/deep-color controls, status, audio/ACR/VBI packet controls, infoframe controls, generic packet controls 0-10, general-control packet fields, generic packet double-buffer status, and ACR value/status registers.
  - Backend/TMDS groups include `DIG1_AFMT_CNTL`, `DIG1_DIG_BE_CNTL`, `DIG1_DIG_BE_EN_CNTL`, `DIG1_TMDS_CNTL`, control characters, feedback, stereo sync selection, sync char patterns, control bits, DC balancer controls, TMDS generated-control registers, version, and force-disable bits.
- `DP2` DisplayPort block under `dce_dc_dio_dp2_dispdec`:
  - Link/stream setup is represented by `DP2_DP_LINK_CNTL`, pixel format, MSA colorimetry/misc/timing, lane config, stream enable/status, steering FIFO/TU overflow fields, video timing, video M/N, framing, HBR2 eye pattern, VBID/MSA location, and video interrupt controls.
  - PHY/training/test groups include DPHY internal control, DPHY control, training-pattern selection, symbol pattern registers, 8b/10b control, PRBS, scrambler, CRC enable/control/result, MST CRC control/status, fast training, bit-swap, and HBR2 pattern control.
  - Secondary data/audio groups include `DP2_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, secondary framing registers, audio N/M and readbacks, timestamp, packet count, metadata transmission, and generic secondary packet GSP8-GSP11 controls.
  - MST/MSO/DSC groups include MSE rate/update/SAT/link timing/status registers, MSE misc control, `DP2_DP_MSO_CNTL`, `DP2_DP_MSO_CNTL1`, `DP2_DP_DSC_CNTL`, and `DP2_DP_DSC_BYTES_PER_PIXEL`.
  - Link power and update-state groups include `DP2_DP_ALPM_CNTL`, `DP2_DP_DB_CNTL`, and `DP2_DP_GSP_EN_DB_STATUS`.
- `DIG2` digital/HDMI/TMDS block under `dce_dc_dio_dig2_dispdec`:
  - This is the instance-2 analog of the `DIG1` block in this same chunk, with the same field families under `DIG2_` prefixes.
  - It covers front-end selection and mode fields, CRC/test/FIFO state, HDMI audio/metadata/infoframe/generic-packet controls, HDMI GC/ACR fields, backend enable controls, TMDS control/sync/DC-balancer fields, version, and force-disable.
- `DP3` DisplayPort block beginning under `dce_dc_dio_dp3_dispdec`:
  - The visible portion covers link control, pixel format, MSA colorimetry/config/misc, stream control, steering FIFO/TU overflow, DPHY internal control, video timing and M/N values, framing, HBR2 eye pattern, VBID/MSA placement, video interrupt controls, DPHY control, training-pattern selection, symbol pattern registers, and `DP3_DP_DPHY_8B10B_CNTL` shifts.
  - The masks for `DP3_DP_DPHY_8B10B_CNTL` and later DP3 PHY/secondary/MST/MSO/DSC fields are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants during preprocessing and compilation.

The implied external control flow is:

1. Select a register-offset macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, such as `regDP1_DP_SEC_CNTL2`, `regDIG1_DIG_FE_CNTL`, `regDP2_DP_LINK_CNTL`, `regDIG2_DIG_FE_CNTL`, `regDP3_DP_LINK_CNTL`, or `regDP3_DP_DPHY_8B10B_CNTL`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the 32-bit MMIO register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode field payloads.
4. Rely on higher-level driver sequencing for HDMI packet setup, TMDS enablement, DisplayPort stream setup, link training, secondary data packet scheduling, audio/metadata transport, MST/MSO/DSC setup, ALPM transitions, and double-buffer commits.

The constants do not encode legal enum values, reset values, access type, write-one-to-clear behavior, ordering requirements, lock/unlock protocol, polling timeouts, or hardware errata.

## State And Data Model

This chunk creates no software storage. It describes hardware register state and bit layouts.

Important visible state shapes:

- DisplayPort secondary packet state is split across packet enable, send, send-pending, send-active, deadline-missed, line-reference, line-number, send-in-idle, PPS, and double-buffer disable/status fields.
- DisplayPort stream state includes link-training completion/status, embedded-panel mode, pixel encoding/depth/combine, lane configuration, stream enable/status/deferred disable, MSA/VBID metadata, video timing, video M/N values, framing, FIFO/TU overflow, and stream-disable interrupts.
- DisplayPort PHY/training state includes FEC enable/ready/active status, scrambler selection/disable/advance/count/K-code, DPHY bypass/skew bypass, training pattern selection, symbol pattern values, 8b/10b reset/disparity fields, PRBS seed/selection, CRC result/status, MST CRC controls, and fast-training fields.
- MST/MSO/DSC state for DP2 includes MSE stream allocation table entries/status, rate control/update state, MSO stream slice controls, DSC enable/mode/slice fields, DSC bytes-per-pixel, and metadata packet transmission.
- HDMI/DIG state includes frontend source selection, DP/HDMI path enables, symbol clock source, front-end power gating, stream routing, CRC/test-pattern/FIFO state, HDMI mode and deep-color settings, audio/ACR/VBI/infoframe/generic packet control, generic packet line numbers and double-buffer pending state, AVMUTE/GC fields, and ACR readback.
- TMDS state includes backend enable, lane enable, TMDS enable, control characters, feedback path, stereo sync selection, sync character patterns, control-bit generation, data delay/invert/modulation, DC balancing, generated control outputs, version, and force-disable.

Because masks are already shifted into position, callers should clear/isolate with `*_MASK` and pack payloads by shifting values by `__SHIFT`. Treating a mask as an unshifted width mask, or shifting it again, targets the wrong bits.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_1_2_sh_mask.h` for the file-level license, include guard, earlier generated definitions, and later generated definitions split away by the requested range.

The direct address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`. Representative paired offsets visible there include:

- `regDP1_DP_SEC_CNTL2` at `0x2253`, base index `2`.
- `regDIG1_DIG_FE_CNTL` at `0x218b`, base index `2`.
- `regDP2_DP_LINK_CNTL` at `0x2308`, base index `2`.
- `regDIG2_DIG_FE_CNTL` at `0x228b`, base index `2`.
- `regDP3_DP_LINK_CNTL` at `0x2408`, base index `2`.
- `regDP3_DP_DPHY_8B10B_CNTL` at `0x241c`, base index `2`.

Repository include sites for this generated DCN 3.1.2 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`

Operational semantics are supplied by AMD display driver code and hardware register documentation, not by this header. Expected users are stream-encoder, link-encoder, IRQ, DMUB, resource, link-training, audio/packet, MST/MSO/DSC, and display power-management paths that compose generated offset and mask tables with register helper macros.

## Risks And Edge Cases

- The chunk is not self-contained at either boundary. It starts with two `DP1_DP_SEC_CNTL2` masks whose comment, shifts, and earlier masks are before line 34988, and it ends with three `DP3_DP_DPHY_8B10B_CNTL` shifts whose masks are after line 37388.
- `*_MASK` constants are positioned masks. Double-shifting them or using them as unpositioned width masks can silently corrupt unrelated fields.
- Many fields are status, pending, ACK, interrupt, deadline-missed, reset, lock, or hardware handshake bits. Blind read-modify-write sequences can clear, trigger, or miss hardware events depending on the unshown access semantics.
- HDMI generic packet controls are spread across many registers: send/continuous send, line reference, line number, update lock disable, immediate send, pending status, and double-buffer state. Programming only one family of fields can leave packet transmission inconsistent.
- DP secondary packet, audio, metadata, PPS, DSC, and ALPM fields interact with stream timing and double-buffer update state that this header does not describe.
- DP2 and DP3 field families are nearly identical by prefix. Instance mixups compile cleanly but program the wrong DisplayPort link.
- DIG1 and DIG2 HDMI/TMDS families are also repeated by prefix. Using the wrong instance can affect the wrong encoder path, connector, packet stream, or backend.
- Link training, FEC, scrambler, 8b/10b, PRBS, CRC, MST CRC, fast-training, MST/MSO, and DSC fields are dense and timing-sensitive. A mask typo or stale generated value can cause link bring-up, stream allocation, audio, metadata, or compression failures.
- Constants use C long literals with an `L` suffix even though the register fields are 32-bit. Consumers should keep using the established AMD register-helper width model instead of inferring host `long` semantics.
- This file appears generated from hardware metadata. Manual edits or cross-family deduplication are high risk unless checked against the authoritative generated source for DCN 3.1.2.

## Unresolved Cross-Chunk References

- The complete `DP1_DP_SEC_CNTL2` group begins before line 34988. This chunk only includes `DP_SEC_GSP7_SEND_ANY_LINE_MASK` and `DP_SEC_GSP11_PPS_MASK`.
- Earlier DP1 groups before `DP1_DP_SEC_CNTL2` are outside this chunk and are needed for the full DP1 link, stream, PHY, secondary, MST/MSO, and DSC context.
- The rest of `DP3_DP_DPHY_8B10B_CNTL` is after line 37388, including masks for the three shifts visible here.
- Later DP3 DPHY PRBS/scrambler/CRC, fast-training, secondary packet, MSE/MSO/DSC, ALPM, GSP, and double-buffer status groups are outside this chunk.
- Register offsets and base indices are not defined in this shift/mask header; they live in `dcn_3_1_2_offset.h`.
- The file's include guard, license, and surrounding generated DCN 3.1.2 register definitions are outside the requested slice.
- Actual behavioral sequencing lives in AMDGPU/DC consumers of these macros, including DMUB DCN 3.1 code, DCN 3.1 resource construction, IRQ service setup, stream encoder setup, DisplayPort link training, HDMI/DP packet programming, audio/metadata transport, and MST/MSO/DSC programming paths.


### chunk_1764bf9b62a6_0016 lines 37389-39778

# Chunk Research: chunk_1764bf9b62a6_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 37389-39778

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 register shift/mask header. It contains C preprocessor constants for AMD display hardware bitfields, not executable code. The range starts inside `DP3_DP_DPHY_8B10B_CNTL`, after the `__SHIFT` definitions for that register and at the corresponding `*_MASK` definitions, then covers the remainder of the visible `DP3` DisplayPort block, all of a `DIG3` HDMI/TMDS block, all of a `DP4` DisplayPort block, and the beginning of a `DIG4` HDMI block. It ends inside `DIG4_HDMI_GC`, after the `HDMI_PACKING_PHASE__SHIFT` macro and before the rest of that register's shift/mask definitions.

The chunk has 2,390 physical lines and 2,175 visible `#define` lines. It is generated register metadata: every API exposed here is a macro whose name encodes a hardware register and field, and whose value is either a bit shift or a mask literal.

## APIs And Data Defined

- The public API surface consists of `#define` macros named in the pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros provide bit positions, usually as small hexadecimal integer literals such as `0x0`, `0x4`, `0x8`, `0x10`, or `0x18`.
- `_MASK` macros provide the bit mask for the same field, usually with an `L` suffix, such as `0x00000001L`, `0x0000FFFFL`, or `0xFFFF0000L`.
- The first three lines define only masks for `DP3_DP_DPHY_8B10B_CNTL` fields: reset, external disparity, and current disparity. Their shift macros are in the previous chunk.
- The `DP3` section defines DisplayPort physical layer, secondary-data packet, multi-stream, MSA timing, MSO, DSC, double-buffering, ALPM, and GSP packet fields from `DP3_DP_DPHY_PRBS_CNTL` through `DP3_DP_GSP_EN_DB_STATUS`.
- The `DIG3` address block begins at `// addressBlock: dce_dc_dio_dig3_dispdec` and defines front-end digital control, output CRC, generated patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, ACR N/CTS values and status, AFMT, back-end enable/control, TMDS controls, digital version, and forced-disable fields.
- The `DP4` address block begins at `// addressBlock: dce_dc_dio_dp4_dispdec` and defines the same broad DisplayPort field families for DP link instance 4: link control, pixel format, MSA colorimetry/misc/timing/VBID, video stream and timing controls, DPHY setup/training/CRC/scrambler/fast-training, secondary data, MST/MSE slot allocation and status, MSO, DSC, DB, metadata, ALPM, and GSP8-GSP11 controls.
- The `DIG4` address block begins at `// addressBlock: dce_dc_dio_dig4_dispdec` and defines the first part of the digital/HDMI field set for DIG instance 4, through the first four shift macros in `DIG4_HDMI_GC`.

Major register groups visible in the chunk include:

- DP DPHY test/training fields: PRBS enable/select/seed, scrambler disable/advance/BS count/K-code, CRC enable/control/result, MST CRC phase status and acknowledgement, fast-training state and completion acknowledgement.
- DP secondary-data packet fields: ASP/ATP/AIP/ACM/GSP/MPG/ISRC enables, packet framing, audio N/M values and readbacks, timestamp mode, ASP coding type/priority/version, GSP send/pending/deadline/line-number fields, GSP enable double-buffer status, and metadata packet controls.
- DP MST/MSO/DSC fields: MSE rate X/Y, slot allocation tables and update bits, link timing, blank-code/timestamp/zero-encoder controls, SAT status readbacks, MSA timing values, MSO secondary-stream enables, DSC mode, slice width, and bytes-per-pixel.
- DP update and low-power fields: `DP*_DB_CNTL` pending/taken/lock/disable fields, VBID override fields, and `DP*_ALPM_CNTL` sleep/standby send/pending/immediate/line-number fields.
- HDMI and DIG fields: source selection, stereo sync, start, digital bypass, pixel selection, Dolby Vision status, output CRC, clock/test/random patterns, FIFO calibration/error fields, HDMI scramble/deep-color/error handling, audio/ACR/VBI/infoframe/generic packet send controls, immediate-send pending status, GC AVMUTE and packing-phase fields, ACR values/status, AFMT, DIG back-end state, TMDS control characters, DC balancer fields, and digital version/disable bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor macros are compile-time data used by AMD display driver code that programs MMIO registers.

Typical consuming flow is indirect:

1. DCN 3.1.2 display code includes this shift/mask header together with the matching offset header.
2. Register-list or field-list macros paste register and field names into the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` names defined here.
3. Register access helpers read a 32-bit MMIO value, clear the mask, shift a field value into position, and write the updated register, or read and unshift masked fields for status.
4. Higher-level DisplayPort and HDMI control paths use these helpers while enabling links, training PHYs, configuring secondary packets, programming MST/MSO/DSC state, sending infoframes or generic packets, handling CRC/status interrupts, and managing double-buffered updates.

Because this chunk is pure macro data, its only control-flow effect is through consumers. Incorrect masks or shifts can make otherwise-correct driver logic branch on the wrong status bit, fail to acknowledge hardware state, or write an intended field into neighboring bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe mutable hardware state in DP3, DP4, DIG3, and the visible beginning of DIG4.
- Status-style fields expose hardware state to consumers, including CRC result validity, MST CRC phase lock/error, fast-training completion, GSP send pending/active/deadline missed, double-buffer pending/taken, metadata packet missed, HDMI error status, FIFO errors/calibration, ACR status, DIG back-end state, TMDS CRC status, and force-disable status.
- Control-style fields are used by consumers to mutate hardware state, including DP scrambler/PRBS/CRC configuration, fast training, secondary-data packet scheduling, MSE slot allocation, MSA timing, MSO secondary packet enables, DSC controls, ALPM sleep/standby signaling, HDMI scrambling/deep color, infoframe/generic-packet sending, AVMUTE, TMDS control generation, and digital front/back-end enablement.
- Many register blocks repeat by instance. `DP3_*` and `DP4_*` share a nearly identical field layout with different instance prefixes; `DIG3_*` and `DIG4_*` also share HDMI/DIG field layouts. Consumers depend on the prefix selecting the intended hardware instance.

## Dependencies

- This header depends on the matching generated offset header for DCN 3.1.2, which supplies the register addresses that pair with these field masks and shifts.
- The macro naming convention is a dependency: generated register tables and helper macros rely on exact token-pasting names such as `DP4_DP_SEC_CNTL__DP_SEC_STREAM_ENABLE_MASK`.
- Consumer code is expected under AMDGPU display/DCN modules, especially DisplayPort link programming, DIO/DIG, HDMI, AFMT/audio/infoframe, MST/MSO/DSC, and register-access helper paths.
- Hardware meaning comes from the DCN 3.1.2 ASIC register database. This chunk provides field positions and masks only; it does not define enumerated values, legal value ranges beyond mask width, sequencing rules, or reset defaults.
- Adjacent generated blocks in this same file provide the missing beginning and ending context for partial registers at the chunk boundaries.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a mask or shift can silently target the wrong hardware field.
- Shift/mask pairs must remain consistent. For a field at shift `n`, the corresponding mask must cover the intended width at bit `n`; consumers often assume both macros are correct and do not validate them.
- The requested range starts mid-register. The three visible `DP3_DP_DPHY_8B10B_CNTL` masks depend on `DP3_DP_DPHY_8B10B_CNTL__DPHY_8B10B_RESET__SHIFT`, `...EXT_DISP__SHIFT`, and `...CUR_DISP__SHIFT` from the previous chunk.
- The requested range ends mid-register. `DIG4_HDMI_GC__HDMI_PACKING_PHASE_OVERRIDE__SHIFT` and all `DIG4_HDMI_GC` masks are in the next chunk, so local pair-completeness checks will report this chunk as incomplete.
- Repeated DP3/DP4 and DIG3/DIG4 layouts are intentionally similar. Copy/paste or generator alignment errors could compile cleanly while binding a field name to the wrong instance prefix.
- Some fields are write-one-to-acknowledge, pending/status, or double-buffer control bits by naming convention, but the access semantics are not encoded in this header. Consumers must know which fields are safe to write, poll, or clear.
- Full-width and high-bit masks such as `0x80000000L` require care in code that treats values as signed integers. The macros use `L`, and consumers should preserve expected unsigned register behavior.
- Generated headers are brittle API surfaces: renaming fields, normalizing comments, or manually reformatting names can break token-pasting users even when C syntax remains valid.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `DP3_DP_DPHY_8B10B_CNTL`, including its register comment and three shift macros at lines 37385-37388.
- Previous chunks: earlier DP3 registers before `DP3_DP_DPHY_8B10B_CNTL`, including DP3 link, pixel-format, MSA, video stream, steering FIFO, link framing, DPHY control, symbol, and training-pattern definitions.
- Next chunk: the remainder of `DIG4_HDMI_GC`, all following DIG4 HDMI generic packet line controls, ACR values/status, AFMT, DIG back-end, TMDS, version, and force-disable definitions.
- External matching files: the DCN 3.1.2 offset header and any register-list headers that bind these field macros to concrete MMIO addresses.
- External driver code: link training, MST/MSO/DSC setup, HDMI packet programming, audio/AFMT handling, CRC/status interrupt code, and double-buffer update paths that determine the operational sequencing for these fields.
- External hardware specification or generator database: required to confirm reset values, read/write permissions, write-one-to-clear behavior, timing constraints, and legal encoded values for multi-bit fields.


### chunk_c216d60921b8_0017 lines 39779-42195

# Chunk Research: chunk_c216d60921b8_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

Line range: 39779-42195

## Scope

This chunk is part of a generated AMD DCN 3.1.2 register shift/mask header. It does not define functions, structs, or executable control flow. Its public surface is a large set of C preprocessor constants used by AMD display code to pack, extract, and test hardware register bitfields.

The slice contains 2,164 `#define` constants. Naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the raw register mask.

Consumers combine these macros with the matching register address definitions from `dcn_3_1_2_offset.h`, usually through AMD display register helper macros.

## API Surface

The first visible block continues `DIG4_HDMI_GC`. The chunk starts at `DIG4_HDMI_GC__HDMI_PACKING_PHASE_OVERRIDE__SHIFT`, while the earlier `DIG4_HDMI_GC` shift definitions for AVMUTE/default phase/packing phase are in the preceding chunk. Visible `DIG4` HDMI/TMDS/DIG backend definitions include:

- `DIG4_HDMI_GC`, generic-packet line selectors, double-buffer control, ACR programmed/status CTS and N fields, and AFMT audio clock control.
- `DIG4_DIG_BE_CNTL`, `DIG4_DIG_BE_EN_CNTL`, `DIG4_DIG_VERSION`, and `DIG4_FORCE_DIG_DISABLE`.
- `DIG4_TMDS_*` controls for TMDS sync phase, control-character output, feedback selection/delay, stereo sync selection, sync character patterns, control bits, DC balancer, and generated control patterns.

The chunk then defines repeated AFMT audio formatter bitfields for `AFMT0` through `AFMT4`, each under address blocks such as `dce_dc_dio_dig0_afmt_afmt_dispdec`. Each AFMT instance has the same register families:

- VBI and audio packet controls.
- audio info words `AFMT_AUDIO_INFO0/1`.
- IEC 60958 channel status words `AFMT_60958_0/1/2`.
- audio CRC control/result and status bits.
- ramp control words.
- infoframe control and interrupt status.
- audio source control and memory power state bits.

The chunk also defines `DME0` through `DME4` metadata engine registers:

- `DME*_DME_CONTROL` includes enable, stream type, field select, MTP keepout, metadata hub request, request priority, memory select, frame capture, line number, and clock select fields.
- `DME*_DME_MEMORY_CONTROL` includes power-down select, light-sleep disable/force, and power-state fields.

For video packet generation, the chunk defines repeated `VPG0` through `VPG4` register fields:

- `VPG*_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG*_VPG_GENERIC_PACKET_DATA` expose indexed access to generic packet bytes.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL` expose update and pending bits for generic packets 0-14. Each block has 60 macros: 15 shift macros for requests, 15 shift macros for pending bits, and matching masks.
- `VPG*_VPG_GENERIC_STATUS` reports generic-packet lock/conflict state and clears conflict.
- `VPG*_VPG_MEM_PWR` exposes GSP memory light-sleep and power-state fields.
- `VPG*_VPG_ISRC1_2_ACCESS_CTRL`, `VPG*_VPG_ISRC1_2_DATA`, `VPG*_VPG_MPEG_INFO0`, and `VPG*_VPG_MPEG_INFO1` expose indexed ISRC and MPEG info packet payload fields.

The last visible family begins `DP_AUX0`, covering the first DisplayPort AUX channel:

- `DP_AUX0_AUX_CONTROL` exposes transaction command, address-only flag, length, delay, timeout, HPD select, and reset fields.
- `DP_AUX0_AUX_SW_CONTROL`, `DP_AUX0_AUX_ARB_CONTROL`, and `DP_AUX0_AUX_INTERRUPT_CONTROL` expose software/hardware AUX mode, arbitration request/grant, and interrupt enable/status/ack fields.
- `DP_AUX0_AUX_SW_STATUS` and `DP_AUX0_AUX_LS_STATUS` expose completion, request, timeout, overflow, HPD disconnect, partial-byte, non-AUX mode, invalid framing, receive detect, reply byte count, arbitration, CP IRQ, and update/ack status fields.
- `DP_AUX0_AUX_SW_DATA` and `DP_AUX0_AUX_LS_DATA` expose indexed AUX data payload bytes.
- `DP_AUX0_AUX_DPHY_*` expose TX/RX physical timing, receive windows, thresholds, TX/RX state, and measured half-symbol period fields.
- `DP_AUX0_AUX_GTC_SYNC_*` begins GTC sync control, error threshold, and controller status fields. The chunk ends before the full `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` mask set and before the following `DP_AUX0_AUX_GTC_SYNC_STATUS` register.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. DCN 3.1 code includes this generated mask header.
2. Register helper macros or inline accessors reference a register address macro and one or more `__SHIFT`/`_MASK` constants.
3. The C preprocessor substitutes the constants, allowing the compiled driver to read or write individual hardware fields.

The repeated instance numbering (`DIG4`, `AFMT0`-`AFMT4`, `DME0`-`DME4`, `VPG0`-`VPG4`, `DP_AUX0`) implies downstream control paths select a physical display block or pipe instance elsewhere. This chunk only supplies field encodings for those paths.

## State Model

The state represented here is hardware register state, not C memory state. Important state categories visible in this slice include:

- HDMI/TMDS state for DIG4, including AVMUTE, packing phase, ACR audio clock regeneration values, double-buffer lock/pending/taken bits, TMDS control symbols, and DC-balancer controls.
- AFMT per-instance audio formatter state, including packet enable/update state, IEC 60958 channel status metadata, CRC generation/checking, ramp generation, source selection, interrupt state, and memory power state.
- DME per-instance metadata engine state, including enable/source selection, hub request behavior, memory selection, frame capture behavior, and memory power state.
- VPG per-instance generic packet state, including indexed packet data storage, frame or immediate update requests, pending flags, lock/conflict status, ISRC payload, MPEG info payload, and GSP memory power state.
- DP AUX0 transaction, arbitration, interrupt, link-service, software status, data buffer, DPHY timing, and GTC sync controller state.

Status and pending fields are especially important because many are write-clear or handshake-style fields in hardware access paths. The header itself does not say which bits are read-only, write-one-to-clear, or sticky; that semantic must come from register documentation or caller behavior in adjacent driver code.

## Dependencies

This header depends on the include guard declared earlier in the file and on the broader generated register model:

- Matching address/register macros are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`.
- The chunk is included by DCN 3.1 display code found in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`.
- The macro naming and value layout must match generated register lists for DCN 3.1.2 silicon. It also implicitly depends on AMD display helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming convention.

The visible values are plain integer constants, many with an `L` suffix for masks. They require no runtime library dependency.

## Risks

- Because this is generated hardware ABI data, any wrong shift or mask silently targets the wrong register bits. That can affect display bring-up, audio packet programming, infoframe transmission, AUX transactions, or power-management behavior.
- The chunk contains highly repetitive per-instance blocks. Copy-generation errors can be hard to notice because `AFMT0`-`AFMT4`, `DME0`-`DME4`, and `VPG0`-`VPG4` are intentionally near-identical while still mapping to different physical blocks.
- The slice starts and ends inside register families. A chunk-only reader could miss required companion macros for `DIG4_HDMI_GC` before line 39779 and `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` after line 42195.
- Status/ack/pending fields such as AUX interrupt acknowledgements, VPG update pending bits, HDMI DB taken/clear bits, and GTC sync error acknowledgements may have side-effect semantics in hardware. The mask header does not encode access direction or clear behavior.
- Several blocks expose indexed data windows (`VPG*_GENERIC_PACKET_DATA`, `VPG*_ISRC1_2_DATA`, `DP_AUX0_AUX_*_DATA`). Caller code must coordinate index fields and data fields correctly; these macros alone do not enforce ordering.
- The values are not type-safe. Accidentally mixing macros from different instances or register families can compile if the helper layer does not validate register/field pairing.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the earlier `DIG4_HDMI_GC` shift macros and all of `DIG4_HDMI_GENERIC_PACKET_CONTROL5`; this chunk only sees the tail of `DIG4_HDMI_GC`.
- The chunk likely sits after earlier `DIG0`-`DIG3` HDMI/TMDS blocks. Whole-file synthesis should compare `DIG4` with those earlier instances to detect intentional instance-specific differences.
- The chunk ends before `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS__AUX_GTC_SYNC_MAX_DEFINITE_ERR_REACHED_ACK_MASK`, `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS__AUX_GTC_SYNC_CTRL_STATE_MASK`, and the following `DP_AUX0_AUX_GTC_SYNC_STATUS` block. Those companion definitions are required for a complete DP AUX0 GTC sync picture.
- Later chunks likely contain `DP_AUX1` or additional AUX/channel instances, depending on the generated file layout. The final merged report should reconcile whether this file defines all AUX channels and whether instance patterns remain consistent.


### chunk_f4ef2c0db61c_0018 lines 42196-44550

# Chunk Research: chunk_f4ef2c0db61c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 42196-44550

## Scope

This chunk is a generated DCN 3.1.2 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable logic. The range starts in the tail of the `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` mask set, then covers complete or near-complete register-mask families for DP AUX1 through DP AUX4, DC I2C/DDC control, DIO miscellaneous control, DC performance monitor 18, and the beginning of DCIO/UNIPHY routing masks.

The visible range contains 2,183 `#define` lines: 1,092 `__SHIFT` definitions and 1,091 `_MASK` definitions. The one-extra shift/mask imbalance is due to the first two lines being continuation masks from a register whose shift definitions are in the previous chunk.

## APIs And Data Defined

The exported interface is the generated hardware-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, generally as a 32-bit literal with an `L` suffix.

The first visible lines finish `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS`, then define `DP_AUX0_AUX_GTC_SYNC_STATUS` and `DP_AUX0_AUX_PHY_WAKE_CNTL`. These expose AUX0 GTC sync completion/request/error status bits and PHY wake handshake bits.

The `dce_dc_dio_dp_aux1_dispdec` through `dce_dc_dio_dp_aux4_dispdec` blocks are repeated per-AUX-channel definitions. For each of AUX1, AUX2, AUX3, and AUX4, this chunk defines:

- `AUX_CONTROL` enable, reset, low-speed read, HPD-disconnect ignore, mode-detect, HPD selection, impedance-calibration request, test-mode, deglitch, and spare bits.
- `AUX_SW_CONTROL` software transaction launch, low-speed read trigger, start delay, and write-byte count fields.
- `AUX_ARB_CONTROL` priority, register-control status, no-queued-go bits, and software/DMCU register ownership request/done bits. Some request and pending-request names intentionally alias the same shift and mask.
- `AUX_INTERRUPT_CONTROL` software done, low-speed done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS` done/request bits plus timeout, overflow, HPD disconnect, partial byte, non-AUX mode, receive framing/sync errors, reply byte count, arbitration status, CP IRQ, update, and update-ack bits.
- `AUX_SW_DATA` and `AUX_LS_DATA` byte-buffer data and index fields, including software data read/write and auto-increment-disable control.
- `AUX_DPHY_*` TX reference, TX timing, RX timing, TX status, and RX status fields for AUX physical-layer timing, rate, symbol period, detection windows, thresholds, and state readback.
- `AUX_GTC_SYNC_*` control, error threshold, controller status, transaction status, and PHY wake fields for global-time-code synchronization over AUX.

The `dce_dc_dio_dout_i2c_dispdec` block defines DC I2C/DDC control macros. It covers global I2C command/reset/DDC selection/transaction-count control, software vs DMCU arbitration, interrupts for software done and DDC1-DDC6/DDCVGA hardware done, software transfer status, per-DDC hardware EDID-detect state, DDC1-DDC5 speed/setup timing and enable fields, four transaction descriptors, data-buffer indexing, EDID detect control, and DDC read-request interrupt status/ack/mask bits.

The `dce_dc_dio_dio_misc_dispdec` block defines miscellaneous DIO state and control fields: scratch registers 0-7, memory power status/control for I2C and DP link memories, DIO and DIG clock gate controls, power-management reset/busy bits, DIG frontend/backend soft resets for DIGA-DIGG, AFMT/TMDS/SYMCLK gating controls, HDMI RX status timer control, generic interrupt message/clear fields, and DIO link A-F encoder-type/HPO HDMI/HPO DP selection fields.

The `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` block defines `DC_PERFMON18_*` masks for one display performance-monitor instance: counter event selection, current-value selection, increment/run/interrupt/clear modes, state selection for eight counters, global perfmon control, run-enable start/stop selection, interrupt status/ack for eight counters, high/low current-value fields, and high/low threshold/readback fields.

The final `dce_dc_dcio_dcio_dispdec` portion begins DCIO-level definitions. It includes generic clock-output selectors `DC_GENERICA` and `DC_GENERICB`, DCIO/ref-clock control, and UNIPHY A/B/C link control and channel crossbar routing fields. The `UNIPHYC_CHANNEL_XBAR_CNTL` group is cut off by the end of the requested range.

## Control Flow

There is no direct runtime control flow. The chunk supplies compile-time constants that downstream AMD display code expands through register access helpers.

The implied consumer flow is:

1. DCN 3.1.2 display code includes this generated shift/mask header with the matching register-offset header.
2. Register list macros or hand-written register helpers bind address, shift, and mask names into register-access structs.
3. Runtime code uses helper operations such as register read, write, update, get, set, poll, interrupt-ack, and field extraction.
4. These constants determine which bits are written, read, masked, shifted, or acknowledged in memory-mapped display hardware registers.

For AUX and I2C/DDC paths, the implied runtime sequence is hardware transaction programming: select ownership/arbitration, write control/data/transaction fields, trigger a go bit, poll done/error/status fields, and acknowledge interrupts. For DIO clocks, resets, link routing, and memory-power fields, runtime code uses these masks as low-level control points during display link bring-up, teardown, power management, and diagnostics. For perfmon fields, the consumer configures counter events, run modes, interrupts, and reads counter values.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. State effects occur only when external driver code uses them against hardware registers.

The visible constants describe hardware state for:

- AUX channel enable/reset, transaction launch, register arbitration, low-speed updates, data FIFO/index access, PHY timing/status, GTC sync lock/error status, and PHY wake handshakes.
- AUX error and status accounting for timeouts, overflows, HPD disconnects, invalid receive framing, invalid sync/start/stop symbols, NACKs, reply byte counts, CP IRQs, and update acknowledgements.
- I2C/DDC software and hardware transactions, EDID detection, read-request interrupts, NACK reporting, abort/timeout/overflow status, per-DDC timing/setup, and DDC source selection.
- DIO scratch state, memory light-sleep controls, clock-gating overrides, DIG soft resets, HDMI status timer interrupts, generic interrupt messaging, and link-to-encoder routing.
- DC performance monitor event selection, counter run state, interrupt status/ack, and counter/threshold data registers.
- DCIO generic output routing, reference clock selection, and initial UNIPHY link lane invert/crossbar fields.

If a constant is wrong, the header itself will still compile. The failure would appear as incorrect hardware programming: wrong AUX/I2C transaction status checks, missed or spurious interrupts, stuck acknowledgements, broken EDID/DDC reads, invalid link encoder routing, incorrect clock/reset control, bad power-management behavior, or corrupted performance-monitor readings.

## Dependencies

This chunk depends on the rest of the generated header and companion register-offset headers:

- The include guard, generation metadata, and earlier DP_AUX0 definitions are outside this range.
- Register address macros are not defined here; this file only supplies field shifts and masks.
- AMD display code depends on exact generated macro names. Register-list and field-list macros combine these names with offsets to initialize per-IP register structs.
- The field meanings, reset values, access types, and side effects are defined by the ASIC register database or hardware specification, not by this header slice.
- Consumers must use the matching DCN 3.1.2 offset/mask pair. Similar macro names exist in other DCN generations but may have different register availability or bit layouts.

No functions, structs, enums, inline helpers, or linkable symbols are introduced in this range. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- Boundary risk: the chunk starts inside `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` and ends inside `UNIPHYC_CHANNEL_XBAR_CNTL`, so neither boundary register group is complete in this report.
- Mask/shift alignment is the main invariant. Each mask must cover the bit field implied by its shift and width; the generated header provides no runtime validation.
- Repeated AUX1-AUX4 blocks are mechanically similar. Copy/generation drift in a single instance could compile cleanly while only one physical AUX channel misbehaves.
- Some field aliases are intentional, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` sharing the same bit, and the corresponding DMCU aliases. Consumers may treat those aliases as semantic states for the same hardware bit.
- Interrupt/status/ack/mask naming is dense. Misusing an `_ACK_MASK`, `_INT_MASK`, or `_MASK_MASK` field could clear the wrong event, leave an event latched, or mask a required interrupt.
- AUX and I2C/DDC fields interact with physical link discovery and display identification. Incorrect bit positions can cause EDID read failures, AUX timeout handling errors, HPD disconnect handling errors, or link-training failures that are hard to trace back to a macro mismatch.
- Clock-gate, reset, light-sleep, and UNIPHY routing fields are low-level bring-up controls. Wrong values may affect multiple display links or produce generation-specific regressions.
- Full-width scratch/data/counter masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require consumers to preserve intended integer widths and avoid signed-shift assumptions.

## Unresolved Cross-Chunk References

- Lines before 42196 contain the start of `DP_AUX0_AUX_GTC_SYNC_CONTROLLER_STATUS` and likely the rest of the AUX0 register family.
- Lines after 44550 continue `UNIPHYC_CHANNEL_XBAR_CNTL` and the remaining DCIO/UNIPHY register definitions.
- The matching DCN 3.1.2 register offset header is required to map these masks and shifts to hardware addresses.
- Runtime users in AMD display link encoder, AUX, GPIO/DDC, I2C, interrupt, resource, power-management, and performance-monitor code are outside this chunk.
- The hardware register database or generator that proves field widths, access semantics, reset values, and side effects is not visible in the requested range.


### chunk_387b6971314a_0019 lines 44551-47061

# Chunk Research: chunk_387b6971314a_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 44551-47061

## Scope

This chunk is a generated-style AMD DCN 3.1.2 register field header slice. It contains preprocessor constants for register bit shifts and masks only. There are no C functions, structs, enums, variables, conditionals, or executable statements in this range.

The slice starts in the tail of `UNIPHYC_CHANNEL_XBAR_CNTL` definitions and ends in the middle of `DC_PERFMON19_PERFCOUNTER_STATE`. Complete visible areas include DCIO link/GPIO definitions, large repeated UNIPHY reserved-register blocks, two panel power sequencer instances, DSC compressor and DSC interface fields, DSC top control/debug fields, and the beginning of DC perfmon counter 19 fields.

## APIs And Data Defined

The exposed API is a set of `#define` names consumed by AMD display register helper code. Each hardware field generally has a `...__FIELD__SHIFT` constant and a matching `...__FIELD_MASK` constant. Masks are 32-bit register bit patterns with `L` suffixes; full-register reserved/status fields use `0xFFFFFFFFL`.

Major register families visible in this chunk:

- Tail of DCIO UNIPHY link routing: `UNIPHYC_CHANNEL_XBAR_CNTL`, complete `UNIPHYD_LINK_CNTL`, `UNIPHYD_CHANNEL_XBAR_CNTL`, `UNIPHYE_LINK_CNTL`, and `UNIPHYE_CHANNEL_XBAR_CNTL` fields for channel inversion, power-sequencer selection, and lane crossbar sources.
- DCIO chip-level controls: `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_BL_PWM_FRAME_START_DISP_SEL`, genlock/swaplock pad controls, and `DCIO_SOFT_RESET` bits for UNIPHY, DSYNC, and PWRSEQ reset lines.
- GPIO register fields in address block `dce_dc_dcio_dcio_chip_dispdec`: generic GPIO A-G masks/data/enables, DDC1-DDC5 and DDCVGA mask/data/enable/readback fields, genlock and swaplock GPIO fields, HPD1-HPD6 fields, PWRSEQ GPIO enables, pad strength controls, AUX pad controls, AUX/I2C/HPD slew/spiker/comparator/bias controls, RX enable and pull-up enable groups, and `AUXI2C_PAD_ALL_PWR_OK`.
- UNIPHY macro reserved banks: `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `...57`, similarly complete `UNIPHY2`, `UNIPHY3`, and `UNIPHY4` reserved banks, each defining a full-width `UNIPHY_MACRO_CNTL_RESERVED` field.
- Panel power sequencers: complete `PWRSEQ0_*` and `PWRSEQ1_*` field sets for GPIO enable/control/mask/A/Y, panel power sequence control/state/delays/reference dividers, backlight PWM control, PWM period, group register locking, and spare full-register fields.
- DSC compressor core in `dce_dc_dsc0_dispdec_dscc_dispdec`: `DSCC0_DSCC_CONFIG0/1`, status, interrupt control/status, PPS configuration registers `0` through `22`, memory power control, squared-error accumulators, max absolute error registers, rate-buffer fullness registers, rate-control-buffer fullness registers, and debug bus rotation.
- DSC input interface and top registers: `DSCCIF0_DSCCIF_CONFIG0/1`, `DSC_TOP0_DSC_TOP_CONTROL`, and duplicated `DSC_TOP0_DSC_DEBUG_CONTROL` definitions.
- Perfmon start: `DC_PERFMON19_PERFCOUNTER_CNTL`, `DC_PERFMON19_PERFCOUNTER_CNTL2`, and the beginning of `DC_PERFMON19_PERFCOUNTER_STATE`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time effect is macro substitution when another source file includes this header.

The implied external flow is register access code selecting a register address from a companion address header, then using these `_MASK` and `_SHIFT` constants to compose writes, extract readback fields, poll status bits, or enable interrupts. Examples implied by field names include setting lane crossbar sources, toggling soft reset bits, configuring GPIO/HPD/DDC/AUX pads, sequencing panel power and backlight PWM, programming DSC PPS values, checking DSC buffer underflow/overflow state, and configuring perf counters.

## State And Data Effects

The header itself owns no storage and mutates no state. It describes fields in mutable display hardware registers:

- DCIO transport and pad state: UNIPHY channel routing/inversion, DSYNC/UNIPHY/PWRSEQ reset bits, pinstrap readback, intercept state, DDC/HPD/AUX/genlock/swaplock GPIO configuration, pad strength, receiver enable, pull-up enable, and pad power-good status.
- Panel state: PWRSEQ GPIO routing for `VARY_BL`, `DIGON`, and `BLON`; panel enable/target-state/sync/digon/blon control; state readback; power-up/down timing; PWM reference dividers; active PWM count, period, update locking, frame-start update behavior, and spare power sequencer register bits.
- DSC state: compressor slice count, rate-control model size, double-buffer update pending, overflow/underflow interrupt status and enables, PPS payload fields, DSC memory power state, error measurement readback, rate buffer fullness, and debug bus rotation.
- Perfmon state: performance counter event selection, increment/run/interrupt/restart controls, count value type, hardware stop selections, counter-off selection, and visible state selector fields for counters 0 through part of counter 1 at the chunk end.

Correctness of these constants directly affects MMIO field encoding and decoding in consumers. A wrong mask or shift may compile cleanly while programming the wrong hardware bit.

## Dependencies

This chunk depends on surrounding generated AMD DCN register infrastructure:

- Companion `dcn_3_1_2` register address headers provide register offsets or indices. This `_sh_mask` header only defines field positions.
- AMD display register helper macros/functions combine register addresses with these field masks and shifts for read-modify-write operations.
- Hardware naming and address-block comments tie these constants to DCIO, PWRSEQ, DSC, DSCCIF, DSC top, and DC perfmon blocks for DCN 3.1.2 ASICs.
- Consumers must use integer types appropriate for 32-bit register bit operations, especially for masks with bit 31 set or full-width `0xFFFFFFFFL`.

No local include directives, conditional compilation, or generated helper macros are visible inside the requested line range.

## Risks And Invariants

- The chunk boundaries split logical register groups. It starts after earlier `UNIPHYC_CHANNEL_XBAR_CNTL` shifts and ends before the rest of `DC_PERFMON19_PERFCOUNTER_STATE` masks.
- Repeated hardware schemas must remain aligned across instances. `PWRSEQ0_*` and `PWRSEQ1_*` are structurally identical in this range; UNIPHY reserved banks 1-4 repeat the same reserved full-register pattern; DDC1-DDC5 largely repeat mask/A/EN/Y layouts.
- Shift/mask pairs are the central invariant. For example, fields at shift `0x1f` use `0x80000000L`, 16-bit upper-half fields use `0xFFFF0000L`, and full-width reserved/error/spare fields use `0xFFFFFFFFL`.
- Many names differ only by endpoint/index number, such as `DC_GPIO_DDC3_*` versus `DC_GPIO_DDC4_*` or `DCIO_UNIPHY2_*` versus `DCIO_UNIPHY3_*`. Manual edits can silently target the wrong hardware field.
- The duplicated `DSC_TOP0_DSC_DEBUG_CONTROL` block appears verbatim twice in this slice. If generated intentionally it is harmless because the values match, but divergent duplicate definitions in future regeneration would create preprocessor redefinition risk.
- Reserved UNIPHY macro registers expose full-width writable-looking masks without semantic field names. Consumers need external hardware guidance before writing them.
- Signedness can matter in downstream code if `L`-suffixed high-bit masks are used in signed arithmetic instead of unsigned register operations.

## Unresolved Cross-Chunk References

- The beginning of the `UNIPHYC_CHANNEL_XBAR_CNTL` block appears before line 44551, so the full `UNIPHYC` definition set is outside this chunk.
- The chunk includes only `UNIPHYD` and `UNIPHYE` link/xbar groups here; neighboring chunks are needed to confirm all UNIPHY link instances and any `UNIPHYF/G` definitions.
- `dce_dc_dcio_dcio_uniphy0_dispdec` is named immediately before the `UNIPHY1` block, but no `UNIPHY0` reserved fields are visible in this range.
- The complete `DC_PERFMON19_PERFCOUNTER_STATE` register continues after line 47061, including remaining masks and any later perfmon counter 19 registers.
- Actual register addresses, register access ordering, locking, polling timeouts, and hardware side effects are in companion headers and driver source outside this header slice.
- The DSC PPS fields in this chunk define bit layouts but not the algorithm that computes PPS values; that logic must be inspected in DSC programming code outside this chunk.


### chunk_0aebfdec1623_0020 lines 47062-49492

# Chunk Research: chunk_0aebfdec1623_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 47062-49492

## Scope

This chunk is a middle slice of the generated DCN 3.1.2 shift/mask header for AMD display hardware registers. It contains C preprocessor `#define` constants only: every visible API item is a bitfield shift macro named `...__SHIFT` or a corresponding bit mask macro named `..._MASK`.

The range starts inside the `DC_PERFMON19_PERFCOUNTER_STATE` field list and ends inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`. Within those boundaries it covers complete or mostly complete field definitions for DSC encoder instances 1 and 2, DC performance monitors 19-22, HPO top/stream mapper blocks, HDMI and DisplayPort audio/metadata/video packet generator blocks, DP stream encoder 0, APG0, DME5/DME6, VPG5/VPG6, and the beginning of the DP SYM32 encoder 0 SDP generic stream packet control bank.

The chunk has no include guards, structs, enums, functions, inline helpers, or executable statements. It contributes about 2,147 `#define` lines across 227 visible register prefixes.

## APIs And Data Defined

- `DC_PERFMON19` through `DC_PERFMON22` field macros define common performance counter controls: counter event selection, active/off state, interrupt enable/status/ack, run-enable start/stop selectors, counted value readback, high/low counter value fields, and per-counter state fields. `DC_PERFMON19_PERFCOUNTER_STATE` is only partially visible because the chunk begins after its first fields.
- `DSCC1` and `DSCC2` macros describe DSC compressor configuration and status fields. Each instance includes slice geometry, alternate ICH encoding, rate-control buffer model sizing, double-buffer update status, overflow/underflow interrupt status and enable bits, DSC PPS configuration registers 0-22, memory power controls, squared/max error counters, rate buffer fullness counters, and debug bus rotation fields.
- `DSCCIF1` and `DSCCIF2` macros define DSC compressor input-interface fields: input pixel format, bits per component, underflow recovery/status/interrupt enable, double-buffer update pending, and picture width/height.
- `DSC_TOP1` and `DSC_TOP2` macros expose top-level DSC clock and debug fields: DSC clock enable, DISPCLK/DSCCLK register-gate disable, debug enable, and test clock mux selection.
- `HPO_TOP` and `DP_STREAM_MAPPER` macros cover high-performance output clock gating and link mapping. Visible fields include HPO clock gate controls for DISPCLK, SOCCLK, DP stream clock, HDMI stream/char clocks, SYMCLK32 LE/SE, test clock selection, HPO IO enable, and four stream mapper link-target registers.
- `AFMT5` macros define HDMI audio formatter fields for VBI packet limits, audio packet layout/channel enable/stream ID, infoframe payload/checksum fields, IEC 60958 channel-status fields, audio CRC controls/result, ramp generator controls, FIFO/status bits, source select, and memory power state.
- `DME5` and `DME6` macros define metadata engine control and memory power fields: engine enable, stream type, HUBP requestor ID, double-buffer pending/taken/clear/disable status, transmission missed status/clear, and DME memory low-power controls.
- `VPG5` and `VPG6` macros define video packet generator access/data registers, GSP frame and immediate update controls for generic packets 0-14, conflict/lock status, memory power controls, ISRC data access, and MPEG infoframe payload/update fields.
- `DP_STREAM_ENC0` macros define DP stream encoder clock, input mux, audio source mux, FIFO status/control, and spare fields.
- `APG0` macros define DP audio packet generator reset/status, stream ID/channel count override, debug generator controls, audio packet source, CRC controls/result, FIFO/audio enable status, memory power, and spare fields.
- `DP_SYM32_ENC0` macros define SYM32 encoder control/reset, video FIFO control, MSA and pixel-format double-buffer controls, pixel format fields, MSA data registers 0-8, HBLANK minimum symbol width, and SDP/GSP controls 0-14. GSP controls 0-13 are complete in this chunk; `GSP_CONTROL14` is incomplete at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants used by display driver code and register-table construction macros.

The typical consuming flow is:

1. DCN 3.1.2 code includes this header together with the matching register offset header.
2. Register lists paste a register prefix and field name into macros such as `REG__FIELD__SHIFT` and `REG__FIELD_MASK`.
3. MMIO helper macros use the shift and mask to encode, update, or decode fields in hardware registers.
4. Driver paths for DSC programming, performance counter setup, HPO stream routing, HDMI/DP audio packet generation, metadata packets, VPG generic packets, and DP SYM32 stream encoding indirectly depend on these constants.

Because this is a generated field-definition header, it changes control flow only indirectly: an incorrect mask or shift causes later register writes to set the wrong bits, potentially changing hardware state, status polling, interrupt behavior, or packet generation.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that determine how consumers pack and unpack 32-bit hardware register fields.
- Visible hardware state controlled by consumers includes DSC PPS and rate-control configuration, DSC input underflow handling, DSC memory low-power state, DC performance counter run/interrupt state, HPO clock gating, HPO stream-to-link mapping, HDMI/DP audio packet metadata, audio CRC/ramp/debug generation, metadata engine double-buffering, VPG generic packet update triggers, DP stream encoder FIFO/reset/clock state, and SYM32 encoder video/SDP packet state.
- Status and acknowledgement fields are mixed with control fields in several registers. Examples include perfmon interrupt status/ack bits, DSCC overflow/underflow status plus interrupt enables, AFMT/APG FIFO overflow status/clear bits, DME missed/taken clear bits, and VPG/SYM32 pending or deadline-missed bits.
- Repeated instances are state-isolated by prefix (`DSCC1` versus `DSCC2`, `VPG5` versus `VPG6`, `DME5` versus `DME6`, `DC_PERFMON20` versus `DC_PERFMON21`), even when their field layouts are intentionally identical.

## Dependencies

- The matching offset header for address locations is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Consumers depend on AMD display register helper macros that combine offset, mask, and shift definitions for MMIO reads/writes and register updates.
- The field names and layouts are tied to DCN 3.1.2 ASIC register specifications. Neighbor generated headers for other DCN revisions may look similar but are separate hardware contracts.
- DSC-related consumers also depend on Display Stream Compression PPS packing logic and resource code that decides slice geometry, bits per pixel/component, chunk size, rate-control thresholds, and range parameters.
- HPO/DP/HDMI consumers depend on stream encoder, audio formatter/APG, VPG, DME, and link-mapper code outside this header to decide when to program update, pending, reset, clock, and packet fields.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting register access code will fail to compile if a register prefix, field name, `__SHIFT`, or `_MASK` suffix changes.
- Shift/mask pairs must remain consistent. A mask that no longer matches its shift, width, or register field silently corrupts MMIO field updates.
- The generated layouts use repeated register families. Copy/paste or generator errors between `DSCC1`/`DSCC2`, `VPG5`/`VPG6`, `DME5`/`DME6`, and `DC_PERFMON20`/`21`/`22` would compile but program the wrong instance semantics.
- Some fields represent write-one-to-clear, pending, or status behavior rather than plain configuration. Generic update helpers must preserve the documented access semantics; this header does not encode read/write/clear policy.
- Multi-field registers require preserving unrelated bits. For example DSC PPS registers pack several DSC parameters into one 32-bit word, and GSP controls pack enable, trigger, pending, payload-size, SOF-reference, and line-number fields together.
- Chunk-local validation is incomplete at both ends. The first register is already in progress at line 47062, and the last register continues after line 49492.
- Manual edits are high risk because this file is generated-style ASIC data. Correctness should be checked against the authoritative register database or regenerated output, not inferred from neighboring-looking blocks alone.

## Unresolved Cross-Chunk References

- Lines before 47062 contain the beginning of `DC_PERFMON19_PERFCOUNTER_STATE` and earlier `DC_PERFMON19` definitions, including the comments and shift/mask pairs that make the visible tail complete.
- Lines after 49492 contain the remaining `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` masks and likely later SYM32 encoder registers, so this chunk cannot validate the full GSP control bank.
- The actual register offsets, base indexes, and address-block structure are in the matching offset header, outside this chunk.
- The runtime code that programs these fields is outside this range. Field semantics such as reset ordering, double-buffer commit timing, interrupt acknowledgement, and low-power programming policy must be resolved in the relevant DCN 3.1.2 display implementation files.
- The generator or source register database is not visible here, so repeated values, reserved gaps, and field availability differences cannot be proven from this chunk alone.


### chunk_08a45b7075ef_0021 lines 49493-51888

# Chunk Research: chunk_08a45b7075ef_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 49493-51888

## Scope

This chunk is a generated-style DCN 3.1.2 register bitfield mask/shift section for AMD display HPO DisplayPort stream, packet, metadata, and SYM32 encoders. It contains only C preprocessor `#define` constants plus generated register/address-block comments. There are no functions, structs, enums, include directives, runtime branches, or writable software objects in this range.

The range starts inside `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`: the register comment and the first two shift definitions are immediately before line 49493, while this chunk contains the remaining shifts and masks. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9`: only the first eight shift definitions are visible, and the remaining shifts plus all masks continue after line 51888.

## APIs And Macro Surface

The public API surface is a large set of bitfield macros following the AMD generated register-header convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these field macros with register offsets from `dcn_3_1_2_offset.h` and register-helper macros such as `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, and `REG_UPDATE`. This chunk contains 2,140 visible `#define` lines and 226 generated comment lines.

Major visible register families:

- Tail of `DP_SYM32_ENC0`: completion of `SDP_GSP_CONTROL14`, followed by SDP stream control, audio SDP control, metadata packet control, MSA/VBID/video stream control, panel replay tunneling optimization, video CRC controls/results/status, memory power control, and spare bits.
- Complete HPO stream encoder instance 1 groups: `DP_STREAM_ENC1_*`, `APG1_*`, `DME7_*`, `VPG7_*`, and `DP_SYM32_ENC1_*`.
- Complete HPO stream encoder instance 2 groups: `DP_STREAM_ENC2_*`, `APG2_*`, `DME8_*`, `VPG8_*`, and `DP_SYM32_ENC2_*`.
- HPO stream encoder instance 3 groups through the requested end: complete `DP_STREAM_ENC3_*`, `APG3_*`, `DME9_*`, `VPG9_*`, and the start of `DP_SYM32_ENC3_*` through partial `SDP_GSP_CONTROL9`.

Repeated patterns dominate the chunk. `DP_STREAM_ENC<n>` defines clock enables, pixel/audio stream mux selectors, FIFO reset/status/calibration fields, and spare bits. `APG<n>` defines audio packet generator reset, enable, stream ID, CRC, status, FIFO overflow, memory power, and spare fields. `DME7`/`DME8`/`DME9` define metadata requestor, enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and memory-power fields. `VPG7`/`VPG8`/`VPG9` define generic packet data access, frame/immediate update bits and pending bits for generic packets 0-14, conflict status/clear, memory power, ISRC data access, and MPEG info fields. `DP_SYM32_ENC<n>` defines enable/reset/status, pixel-to-symbol FIFO state, MSA and pixel-format double-buffering, MSA data words, HBlank minimum width, GSP packet controls 0-14, SDP/audio/metadata controls, VBID/MSA/video stream controls, panel replay, CRC, memory power, and spare bits.

## Control Flow

There is no direct runtime control flow in this chunk. The control behavior is indirect and hardware-facing:

1. A DCN 3.1 source file includes `yellow_carp_offset.h`, `dcn_3_1_2_offset.h`, and this `dcn_3_1_2_sh_mask.h` header.
2. Register-table or helper macros paste a symbolic register and field name into the generated `reg...`, `..._MASK`, and `...__SHIFT` macro names.
3. Register helpers combine offsets, base-index data, masks, and shifts to read, write, or update hardware MMIO registers.
4. Hardware state machines then react to programmed fields such as encoder reset, stream enable, FIFO reset, double-buffer update, packet one-shot trigger, CRC enable, metadata DB clear, audio FIFO overflow clear, or memory-power force/disable.

Several fields imply sequencing requirements even though no sequencing code is present here. Examples include reset/reset-done pairs, enable/status pairs, double-buffer enable/pending/taken bits, update/pending bits, clear-on-write status bits, one-shot send triggers, and FIFO calibration/status bits.

## State Modeled By The Macros

The chunk models hardware register state, not software-owned state. Important state categories include:

- HPO DP stream encoder state: clock enable/clock-on status, pixel and audio source mux selection, FIFO enable/reset/read level/read clock, FIFO active/error/reset-done status, and FIFO calibration values.
- Audio packet generator state: APG reset, enable, DP audio stream ID, channel-count override, audio-info source, CRC channel/count/result, audio/HBR enable status, FIFO overflow status/clear, output active, and APG memory power state.
- Metadata engine state: metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power policy.
- Video packet generator state: indexed generic packet data bytes, ISRC data bytes, per-generic-packet frame/immediate update requests and pending status, generic lock/conflict state, MPEG info bytes, update bit, and VPG memory power state.
- SYM32 encoder state: encoder enable/reset/done, pixel-to-symbol FIFO enable/reset/done/overflow, pixel encoding/depth, MSA words, HBlank minimum symbol width, GSP scheduling and payload controls, SDP stream/audio/metadata controls, VBID compressed-stream flag timing, video stream enable/status/deferred disable, panel replay tunneling optimization, video CRC results/valid bit, and memory power state.

The constants themselves are immutable compile-time data. Their state effect occurs only when in-tree or generated consumers use them to construct masks and shifts for MMIO access.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h` provides the corresponding `reg...` register offsets and `reg..._BASE_IDX` values. For example, `regDP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, `regDME7_DME_CONTROL`, and `regDP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` are defined there.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c` include this header alongside the DCN 3.1.2 offset header.
- `reg_helper.h` and DC register helper infrastructure provide the token-pasting and MMIO access macros that turn these constants into field reads/writes.
- ASIC base definitions from `yellow_carp_offset.h` and related generated base macros are needed to resolve absolute addresses. This chunk only defines bit positions within registers.
- Closely related generated headers for other ASIC versions, such as DCN 3.2.x, 3.5.1, and 4.x, expose similar field layouts but are separate hardware contracts.

## Risks And Invariants

- Exact generated-map fidelity is the primary invariant. A wrong mask or shift can silently program the wrong bitfield while still compiling.
- Boundary-split records must not be validated as complete in isolation. `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14` is missing its comment and first two shifts in this chunk; `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` is missing later shifts and all masks.
- The macro names are part of the exported API. Token-pasting consumers depend on the exact register prefix, instance number, double-underscore convention, and `_MASK`/`__SHIFT` suffixes.
- Repeated instance blocks are easy to corrupt by copy/paste or generation mistakes. Instance numbers map across multiple naming domains: stream encoders 1-3, APG1-3, DME7-9, VPG7-9, and SYM32 encoders 1-3.
- Many fields use paired or status/control semantics. Setting a value bit without its enable bit, clearing a status bit unintentionally, or ignoring a pending bit can change hardware sequencing.
- Several masks occupy high bits such as `0x80000000L` or broad fields such as `0xFFFF0000L`; downstream arithmetic should operate on unsigned register values and field-width-limited inputs.
- The `L`-suffixed hexadecimal constants and generated alignment should be preserved by formatters or regeneration tooling.

## Unresolved Cross-Chunk References

- Lines before 49493 contain the start of `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL14`, including `GSP_VIDEO_CONTINUOUS_TRANSMISSION_ENABLE__SHIFT` and `GSP_IDLE_CONTINUOUS_TRANSMISSION_ENABLE__SHIFT`.
- Lines after 51888 complete `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` and continue with later `DP_SYM32_ENC3` GSP controls and the rest of the header.
- Register offset/base-index definitions are outside this chunk in `dcn_3_1_2_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Field encoding meanings beyond bit position and mask, such as enumerated pixel encoding values, FIFO error encodings, power-state encodings, payload-size values, and metadata stream type values, are not documented in this range.
- The runtime code that orders reset, enable, double-buffer, CRC, packet update, and memory-power operations is outside this header.


### chunk_9f4b7fd6f2da_0022 lines 51889-54498

# Chunk Research: chunk_9f4b7fd6f2da_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 51889-54498

## Scope

This chunk is a generated-style hardware register field map for AMD DCN 3.1.2 display, link, legacy VGA, and Azalia/HDA audio blocks. It contains only comments and C preprocessor `#define` constants for register bit shifts and masks. There are no functions, structs, storage definitions, executable statements, or conditional compilation directives in the requested range.

The range starts inside the `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` definition group and ends inside the `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` group. Within the requested lines there are 2070 `#define` directives: 1032 `_SHIFT` constants and 1038 `_MASK` constants.

## APIs And Data Defined

The exposed API is a flat namespace of preprocessor symbols consumed by AMD display driver register helper code. Each register field is normally represented by a pair:

- `...__FIELD__SHIFT`: bit position used to right-shift or left-shift field values.
- `...__FIELD_MASK`: bit mask used to isolate or compose field values.

The visible register groups cover:

- Tail and continuation of `DP_SYM32_ENC3_*`: secondary data packet GSP controls 9-14, SDP stream/audio/metadata controls, video MSA/VBID/stream/panel replay/CRC controls, memory power control, and spare fields.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*`: HPO DP link encoder clock enable/status and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*`: HPO DP 32-symbol DPHY control/status, stream VC rate controls, SAT VC programming and status, training-pattern configuration, PRBS seeds, custom training-pattern payloads, error status, symbol override, and CRC configuration/status/count fields.
- `DCHVM_*`: host VM/display virtualization controls, clock gating controls, memory retention controls, RIOMMU prefetch controls, and RIOMMU status fields.
- Legacy VGA indexed blocks: sequencer registers `SEQ00`-`SEQ04`, CRT controller registers including `CRT00`-`CRT18`, `CRT1E`, `CRT1F`, and `CRT22`, graphics controller registers `GRA00`-`GRA08`, and attribute controller registers `ATTR00`-`ATTR14`.
- `AZALIA_F2_*`: function-2 output converter, pin control, pin parameter, sink descriptor, sink info, input/output CRC result, input converter/pin, and root/function codec register fields.
- `AZF0STREAM0_*` through `AZF0STREAM15_*`: repeated stream-indirect FIFO sizing, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count fields.
- Beginning of `AZF0ENDPOINT0_*`: function-0 endpoint 0 converter capabilities/control, stream format/rate support, GTC embedding and delta counters, and pin audio widget capabilities.

Most masks are 32-bit register masks with an `L` suffix. The VGA legacy blocks use narrower-looking byte masks such as `0xFFL`, while full-register fields use `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The comments partition the generated symbol stream into address blocks and register names; the preprocessor substitutes constants at compile time.

The implied external flow is:

1. Driver code includes this `_sh_mask` header with a companion register-address header.
2. Register accessor macros select a hardware register by address/index.
3. Callers use the visible `_SHIFT` and `_MASK` symbols to encode writes, decode reads, poll status bits, or update only selected fields.

The chunk itself does not enforce sequencing. Sequencing requirements for actions such as enabling DP DPHY blocks, updating SAT VC rates, resetting CRC counters, programming Azalia stream IDs, or touching VGA indexed registers must come from the consuming driver code and hardware documentation.

## State And Data Effects

No C state is allocated or mutated by this header slice. The constants describe hardware state in several register domains:

- DP symbol encoder state: SDP/GSP packet transmission enablement, one-shot triggers, double buffering, payload sizing, metadata packet timing, audio SDP fields, video stream timing/control, CRC controls/results/status, and encoder memory power/spare fields.
- HPO DP link and DPHY state: link encoder clocks, DPHY enable/reset/mode/lane count, current mode/status, VC rate numerators/denominators, SAT slot routing, training pattern selection, PRBS seeds, custom training symbols, error latches, symbol overrides, and CRC capture controls.
- DCHVM state: initialization request, display/DCF clock gating, request/response clock-request modes, GPU VM retention power request/status, RIOMMU activity, and host VM prefetch status.
- VGA state: legacy sequencer, CRT timing/cursor/display-start, graphics controller, and attribute palette/mode fields. These fields are byte-oriented and indexed rather than normal 32-bit MMIO-looking register groups.
- Azalia/HDA state: converter sample format, channel and stream ID, digital converter status bits, audio widget capabilities, pin capabilities and configuration defaults, speaker/channel allocation, audio descriptors, multichannel enable/mute/channel maps, IEC 60958 channel-status overrides, LPIB snapshots, format-change status, sink info, CRC results, root codec parameters, function power/reset/subsystem ID, and per-stream latency counters.

Correctness of these constants directly affects external register programming. A wrong mask or shift can silently program the wrong hardware bit even though this file has no executable behavior.

## Dependencies

This chunk depends on external files and conventions for meaning:

- Companion DCN 3.1.2 register offset/address headers provide the addresses or indirect indices for the register names represented here. This file only defines field positions and masks.
- AMD display register helper macros use the naming convention that pairs an address macro with `__FIELD__SHIFT` and `__FIELD_MASK` symbols.
- Address-block comments such as `dce_dc_hpo_dp_dphy_sym320_dispdec`, `vga_vgacrtind`, `azendpoint_f2codecind`, and `azf0stream*_streamind` indicate register-access domains, but the accessor mechanics are outside this chunk.
- The repeated `DP_DPHY_SYM320` and `DP_DPHY_SYM321` layouts depend on hardware symmetry across HPO DP DPHY instances.
- The repeated `AZF0STREAM0` through `AZF0STREAM15` layouts depend on hardware symmetry across Azalia stream-indirect instances.
- The Azalia/HDA fields depend on codec, pin widget, converter, IEC 60958, HDMI/DP audio, LPIB, and unsolicited-response semantics not defined in this header.

No local includes or macro generators are visible in the requested range.

## Risks And Invariants

- Chunk boundaries split register groups. Line 51889 starts after the first several `GSP_CONTROL9` shift definitions, and line 54498 stops after only two shift definitions for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`.
- Shift/mask pairs must remain aligned. For example, high-bit fields use masks such as `0x80000000L`, full-register counters use `0xFFFFFFFFL`, and narrow VGA fields use byte-sized masks even though they are still expressed as long literals.
- The generated names are highly repetitive. Mistyping an instance number such as `SYM320` versus `SYM321`, `STREAM10` versus `STREAM1`, or `AZALIA_F2` versus `AZF0ENDPOINT0` would still compile if a different macro exists, but would target a different hardware field.
- Repeated schemas are an important invariant: the two DP DPHY instances mirror each other, the 16 Azalia stream blocks mirror each other, and many audio converter/pin fields repeat between function-2 and function-0 endpoint definitions. Divergence should be treated as hardware-specific unless verified.
- Some aliases intentionally share the same bit position and mask, such as `STREAM_TYPE` and `STREAM_TYPE_R` in `AZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.
- Manual edits are risky because this is register ABI data. Reordering lines is usually harmless to the preprocessor, but changing literal values, suffixes, or macro names can break driver field updates across the codebase.
- `0xFFFFFFFFL` and top-bit masks rely on consumers treating values as register bit patterns. Signed arithmetic on `long` masks would be a portability hazard.

## Unresolved Cross-Chunk References

- The beginning of `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL9` is before this chunk, including the comment header and earlier shift definitions for video/idle continuous transmission, one-shot trigger, double buffering, payload size, SOF reference, and deadline-missed fields.
- The rest of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` continues after this chunk, including remaining capability shifts and all masks.
- Earlier chunks are needed to confirm the complete `DP_SYM32_ENC3` packet/control layout before `GSP_CONTROL9`.
- Later chunks are needed for the remainder of `AZF0ENDPOINT0` and any additional endpoint/input endpoint repetitions.
- Companion address headers and runtime accessor code are outside this chunk, so actual MMIO addresses, indirect index selection, locking, polling loops, and side effects are unresolved here.


### chunk_841f58b05c0c_0023 lines 54499-56868

# Chunk Research: chunk_841f58b05c0c_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 54499-56868

## Scope

This chunk is a generated-style section of the DCN 3.1.2 register shift/mask header. It defines preprocessor constants for High Definition Audio/Azalia codec endpoint register fields, using paired bit-position (`__SHIFT`) and field-mask (`_MASK`) macros consumed by AMDGPU display/audio register access code.

There are no functions, structs, enums, storage definitions, branches, includes, or compile-time conditionals in this range. The range contains 2,050 `#define` lines: 1,024 shift definitions and 1,026 mask definitions. The imbalance is explained by chunk boundaries: line 54499 starts after two endpoint 0 pin-capability shift macros already appeared in the previous chunk, while line 56868 ends after a complete endpoint 4 `SINK_INFO2` shift/mask pair and before later endpoint 4 sink/control registers.

The range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`, completes the remainder of endpoint 0, covers full endpoint blocks for endpoints 1, 2, and 3, and begins endpoint 4 through `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO2`.

## APIs And Data Defined

The public API exposed here is the macro naming convention:

- `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a memory-mapped Azalia endpoint register.
- `AZF0ENDPOINT<N>_<REGISTER>__<FIELD>_MASK`: mask for the same field before extraction or insertion.

Endpoint coverage in this chunk:

- `AZF0ENDPOINT0`: partial endpoint 0 pin capability tail and the remaining endpoint 0 control/status macros.
- `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, `AZF0ENDPOINT3`: complete repeated endpoint blocks.
- `AZF0ENDPOINT4`: beginning of the endpoint 4 block through `CODEC_PIN_CONTROL_SINK_INFO2`.

Major register families visible for the endpoint blocks:

- Converter audio widget capabilities: channel capability, input/output amplifier presence, amplifier override, stripe support, processing widget, unsolicited response capability, connection list, digital flag, power control, left/right swap, delay, and widget type.
- Converter format/control fields: sample base rate, channel count, bits per sample, divisor/multiplier, stream ID, channel ID, digital converter enable/V/AES flags, content protection, category code, pre-emphasis, copyright, professional mode, non-audio, keep-alive, and V-bit forced value.
- Converter supported stream metadata: PCM support, supported size/rates, stripe control, ramp rate, GTC embedding, GTC delta, minimum, and maximum counters.
- Pin widget capabilities and pin capabilities: audio channel capabilities, amplifier features, unsolicited response, connection list, digital/power/LR swap/type metadata, impedance sense, trigger requirement, jack detection, headphone drive, output/input capabilities, balanced pins, HDMI/DP flags, VREF control, and EAPD capability.
- Pin control fields: unsolicited response tag/enable, pin sense impedance, widget output enable, speaker/channel allocation, HDMI/DP connection flags, extra connection info, LFE playback level, level shift, and down-mix inhibit.
- Audio descriptor tables 0-13: max channels, supported frequencies, descriptor byte 2, and, for descriptor 0, stereo-supported frequencies.
- Multichannel controls: enable/mute/channel-id groups for channel pairs 01, 23, 45, and 67, plus the second multichannel enable register for 89, 1011, 1213, and 1415.
- Sink and timing metadata: video/audio lip-sync values, HBR capability/enable, sink manufacturer/product IDs, sink description length, port IDs, and packed sink description bytes.
- Endpoint hotplug, unsolicited-response force, default configuration, channel-status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed flag, wireless display identification, remote keepalive, audio-enable status, and enabled/disabled/format-changed interrupt status fields for endpoints completed in this chunk.

The endpoint blocks are highly regular. Endpoint 1, 2, and 3 each contribute 470 macro definitions in this range. Endpoint 0 contributes 352 macros because the chunk starts after part of its pin capability table. Endpoint 4 contributes 288 macros because the chunk stops before its sink-description tail and later endpoint control/status registers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish endpoint 0 pin capability metadata.
2. Define endpoint 0 pin controls, descriptors, multichannel controls, sink/hotplug/configuration/status, channel status override, LPIB, format, wireless display, keepalive, and interrupt status fields.
3. Repeat the full converter, pin, descriptor, multichannel, sink, hotplug, configuration, override, LPIB, format, keepalive, and interrupt-status set for endpoints 1, 2, and 3.
4. Start endpoint 4 with converter and pin metadata/control fields, descriptors, multichannel controls, lip-sync, HBR, and sink info 0-2.

Actual sequencing, polling, locking, interrupt handling, codec verb behavior, and MMIO read/modify/write operations live in consumer code that includes this generated header. This chunk only provides bit layout constants.

## State And Data Effects

This chunk has no direct side effects. It does not access MMIO, allocate memory, mutate driver state, or interact with locks.

The macros indirectly affect hardware state when used by register helper code. A wrong shift or mask would cause consumers to program or read the wrong field in Azalia endpoint registers. The state surface includes:

- HDMI/DP audio endpoint capability reporting.
- Converter stream format, stream/channel IDs, digital converter settings, content protection, category code, V-bit/AES metadata, and keep-alive behavior.
- Pin output enablement, speaker/channel allocation, endpoint connection type, HBR enablement, and sink metadata exposure.
- Multichannel enable/mute/channel mapping for up to eight or sixteen audio channels depending on register family.
- Hot-plug audio-enabled state and unsolicited response generation.
- Channel-status override bytes used to populate IEC/AES channel-status information.
- LPIB snapshot state, audio coding type, format-change state, wireless display identification, remote keepalive, and endpoint interrupt status/ack fields.

Several fields are state-sensitive even though the header does not encode access type:

- Interrupt status/ack fields may be sticky or write-one-to-clear in hardware.
- Hotplug and audio-enabled fields can affect endpoint availability observed by the audio stack.
- Stream ID, channel ID, multichannel mapping, and format fields must match the active audio stream programmed elsewhere.
- Sink description, manufacturer/product ID, and port ID fields represent external display/audio sink metadata and must be packed consistently with EDID/ELD-style consumer logic.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`, supplies register addresses for these field definitions. This shift/mask header is not sufficient for MMIO access on its own.
- AMDGPU display and audio register helper macros depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names when building field descriptors or doing `REG_GET`/`REG_UPDATE` style operations.
- DCN 3.1.2 display audio code depends on these endpoint-specific names matching the corresponding Azalia endpoint address blocks.
- The Linux HDA/HDMI audio integration indirectly depends on this register layout through AMDGPU's display audio programming, especially converter format, channel allocation, ELD/sink metadata, and unsolicited/hotplug state.
- Hardware register database generation is an external dependency. This file shows generated constants but not the source schema, access permissions, reset values, or silicon errata.

## Risks And Invariants

- Boundary risk: the range starts at line 54499 inside `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES`. The `IMPEDANCE_SENSE_CAPABLE__SHIFT` and `TRIGGER_REQUIRED__SHIFT` lines for endpoint 0 are before this chunk, while the corresponding masks are inside this chunk.
- Boundary risk: the range ends at `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO2`. Endpoint 4 sink info 3-8, hotplug control, unsolicited response force, default configuration, multichannel mode, channel-status override, LPIB, format, wireless display, keepalive, and interrupt-status fields continue after this chunk.
- For complete field definitions, each `__SHIFT` should have a matching `_MASK` with the same register and field stem. The observed chunk-level shift/mask imbalance is expected from the split endpoint 0 table, not necessarily a defect.
- Masks must stay aligned with shifts. Multi-bit fields such as sample format, stream/channel IDs, descriptor bytes, channel allocation, speaker allocation, sink description bytes, port IDs, and channel-status override bytes are particularly sensitive to width or offset mistakes.
- The endpoint blocks are repeated and visually similar. A copy or generation defect could affect only one endpoint while the others remain correct.
- The macro namespace is global after inclusion. Mixing incompatible ASIC register headers or offset tables can bind correct-looking field names to the wrong register layout.
- This header does not identify read-only, write-only, self-clearing, or write-one-to-clear fields. Consumer code must derive access semantics from hardware documentation or existing driver conventions.
- Audio endpoint programming is coupled to display-link state. Correct masks here can still be unsafe if consumer code programs the fields before link/sink discovery is stable or after an endpoint is powered down.

## Unresolved Cross-Chunk References

- File-level license, include guards, earlier register families, and the beginning of endpoint 0 are before this range.
- The first part of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_CAPABILITIES` is in the previous chunk, including at least the first two shift definitions for endpoint 0 pin capabilities.
- Endpoint 4 continues after this range with the rest of the sink information and the later control/status registers.
- Endpoint blocks outside 0-4 are outside this range; this chunk alone cannot confirm how many total Azalia endpoint instances exist in the file or whether later endpoint layouts remain identical.
- Offset definitions for all visible registers are in the matching DCN 3.1.2 offset header, not in this chunk.
- Actual register programming flows, interrupt handlers, hotplug sequencing, ELD/sink-info population, stream allocation, locking, and error handling are implemented in consumer driver code and hardware documentation, not in this macro-only slice.


### chunk_26d3385b39d4_0024 lines 56869-59215

# Chunk Research: chunk_26d3385b39d4_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`  
Line range: 56869-59215

## Scope And Role

This chunk is part of a generated AMD DCN 3.1.2 ASIC register shift/mask header. It contains C preprocessor constants for Azalia/HDA audio endpoint register fields, not executable code. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) used by driver code to pack, clear, update, and decode hardware register fields for display audio output endpoints and input endpoints.

The range starts inside the `AZF0ENDPOINT4` block, covers complete `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` output endpoint blocks, then covers `AZF0INPUTENDPOINT0` and the beginning of `AZF0INPUTENDPOINT1`. The line range ends after the first `INPUT_STATUS_CONTROL` shift macro for input endpoint 1, so the final input status register definition is incomplete in this chunk.

## APIs And Entry Points

- Output endpoint 4 tail macros: sink description registers, hot-plug/audio enable control, unsolicited response force, default configuration response, multichannel mode/enable, IEC 60958 channel-status override fields, association/digital-output/LPIB/coding/format-change/wireless-display/remote-keepalive fields, and audio enable/disable/format-change interrupt status fields.
- Complete output endpoint blocks for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`. Each block exposes the same register-field API pattern for:
  - converter capabilities and controls: widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max;
  - pin capabilities and controls: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget output enable, channel/speaker allocation, audio descriptor registers 0-13, multichannel enables, lipsync response, HBR response, sink info registers 0-8, hot-plug control, default config response, channel-status overrides, association info, output status, LPIB snapshots, coding type, format change, wireless display identification, remote keepalive, and endpoint audio interrupt status.
- Input endpoint 0 macros: input converter capability/control fields, input pin capability/control fields, multichannel enable fields, HBR/channel allocation/hot-plug/unsolicited response/default config/LPIB fields, input status control fields, and infoframe fields.
- Input endpoint 1 macros begin with the same input converter and input pin structure as input endpoint 0, but the chunk stops before the full `INPUT_STATUS_CONTROL` register and before any subsequent `INFOFRAME` fields.

These macros are the public API surface of this header section. Callers usually combine them with register access helpers elsewhere in the AMDGPU/DCN codebase, for example by shifting values with `__SHIFT` and masking with `_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is structural and generated:

- Comment lines name each hardware register or address block.
- For each register, one or more `#define` macros assign bit offsets for fields using the `__FIELD__SHIFT` naming form.
- Corresponding `__FIELD_MASK` or `_MASK` macros define the field masks in the 32-bit register value.
- Output endpoints 5, 6, and 7 repeat a nearly identical sequence, allowing endpoint-indexed driver code or generated tables to reference endpoint-specific symbols.
- Input endpoints use a separate `AZF0INPUTENDPOINT*` namespace and mirror a smaller input-specific subset: input converter setup, input pin setup, multichannel input state, HBR, channel allocation, hot plug, LPIB, status, and infoframe handling.

Because this is a macro header, any actual branch behavior, polling, interrupts, or register write sequencing is implemented by consumers outside this line range.

## State And Invariants

- No C objects, functions, mutable variables, or persistent runtime state are declared here. Hardware state is represented indirectly by named bit fields in MMIO or indirect endpoint registers.
- Each field is represented by a shift/mask pair. The invariant is that masks must match shifts and field widths exactly; downstream register helpers rely on these constants being mechanically correct.
- Register values are 32-bit-wide in practice. Many full-register fields use `0xFFFFFFFFL`; single-bit flags use masks such as `0x00000001L`, `0x00000010L`, `0x10000000L`, or `0x80000000L`.
- Repeated endpoint blocks are expected to remain field-compatible. The endpoint number changes in the macro prefix, but field names and mask values are generally identical across output endpoints 5-7.
- Output multichannel fields use both paired-channel naming (`MULTICHANNEL01`, `23`, `45`, `67`) and odd-channel secondary enables (`MULTICHANNEL1`, `3`, `5`, `7`) depending on the register. Input multichannel fields enumerate channels 0-3 in `MULTICHANNEL_ENABLE` and 4-7 in `MULTICHANNEL_ENABLE2`.
- Interrupt status registers follow the same field layout for enable, disable, and format-change events: flag at bit 0, mask bit at bit 4, and type at bit 8.

## Dependencies

- This header depends on the wider generated ASIC register header set for actual register addresses and register access metadata. The current file supplies shifts and masks only.
- Driver code elsewhere in `drivers/gpu/drm/amd` must include this file through the AMDGPU/DCN register header stack and pair these macros with address macros from related files.
- Semantic meaning comes from Azalia/HDA, HDMI/DP audio, IEC 60958 channel status, HBR audio, lipsync, EDID/sink info, LPIB, and AMD DCN endpoint register contracts.
- The `addressBlock` comments identify generated register address blocks such as `azf0endpoint5_endpointind`, `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, `azf0inputendpoint0_inputendpointind`, and `azf0inputendpoint1_inputendpointind`; address definitions for those blocks are outside this chunk.
- The macros use only the C preprocessor and integer constants. There are no local includes, types, or helper functions in this span.

## Risks And Edge Cases

- The chunk starts at `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO3`, so endpoint 4 converter controls, pin capabilities, audio descriptors, and sink info registers 0-2 are in an earlier chunk. Any endpoint 4 summary must merge with that prior range.
- The chunk ends after `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_ACTIVITY__SHIFT`; its remaining shift fields, masks, and likely `INFOFRAME` definitions are in the next chunk. Consumers must not infer the full register layout from this chunk alone.
- Generated macro names are long and similar. Copying an endpoint 5 macro into endpoint 6 or 7 code would compile if the symbol exists but would target the wrong register namespace.
- The `L` suffix on masks means constants have type `long`; this is conventional in these headers, but callers should still use unsigned or register-width-safe operations when composing 32-bit MMIO values.
- Full-register masks such as `0xFFFFFFFFL` can be sign-extended on platforms where `long` is 32-bit if used carelessly in signed expressions. Kernel code usually handles register values as unsigned 32-bit values, but ad hoc arithmetic could be brittle.
- Several status/control registers include force or interrupt mask bits (`UNSOLICITED_RESPONSE_FORCE`, `AUDIO_*_INT_STATUS`, `FORMAT_CHANGED`, input status unsolicited-response enables). Misusing masks as write-one-to-clear or simple RW fields would be a hardware-semantics bug; this chunk does not encode access type.
- Audio descriptor and sink-info registers pack byte fields. Endianness and byte ordering are implicit in the documented register layout and are not explained by the macros.
- Endpoint blocks are highly repetitive; a generator error would propagate across endpoints and be hard to detect by local inspection because the repeated layouts look intentional.

## Unresolved Cross-Chunk References

- Register address macros, base addresses, access methods, and any `REG_SET`, `REG_GET`, or indirect endpoint access helpers are outside this chunk.
- The beginning of the `AZF0ENDPOINT4` block is before line 56869 and is needed to understand endpoint 4 as a complete output endpoint.
- The completion of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` and likely input endpoint 1 infoframe macros are after line 59215.
- The driver routines that program display audio, handle hot plug, parse sink capabilities, process audio interrupts, and manage input audio status are outside this header range.
- Hardware access semantics such as read-only, write-only, sticky status, write-one-to-clear, and reset values are not represented here and must come from register documentation or generated metadata outside the shift/mask header.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.


### chunk_28d1bdce242a_0025 lines 59216-60782

# Chunk Research: chunk_28d1bdce242a_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 59216-60782

## Scope

This chunk is the final macro-only section of the DCN 3.1.2 shift/mask header. It defines generated C preprocessor constants for Azalia F0 codec input endpoint register fields. There are no functions, structs, enums, variables, include directives, or executable statements in this range.

The chunk starts in the middle of the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` register field definitions. It then completes endpoint 1's input status/infoframe field macros, defines the full repeated field set for input endpoints 2 through 7, and closes the file with `#endif`.

## APIs And Data Defined

- The public API is the generated macro namespace. Each field is exposed as `AZF0INPUTENDPOINT<N>_<REGISTER>__<FIELD>__SHIFT` and/or `AZF0INPUTENDPOINT<N>_<REGISTER>__<FIELD>_MASK`.
- Endpoint 1 coverage is partial in this chunk: the visible lines include `CHANNEL_LAYOUT`, unsolicited-response enable bits for input activity and channel-status/infoframe changes, the corresponding masks, and the `INPUT_PIN_CONTROL_INFOFRAME` fields `CHANNEL_COUNT`, `CHANNEL_ALLOCATION`, `INFOFRAME_BYTE_5`, and `INFOFRAME_VALID`.
- Endpoints 2 through 7 each define the same generated register-field families for `azf0inputendpoint<N>_inputendpointind`:
  - Input converter audio widget capability fields: channel capability, amplifier presence/override, format override, stripe, processing widget, unsolicited response capability, connection list, digital, power control, LR swap, widget delay, and widget type.
  - Input converter format/control fields: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, digital converter bits, channel status bits, and keepalive.
  - Input converter capability fields for supported stream formats and supported sample sizes/rates.
  - Input pin audio widget and pin capability fields: impedance sense, trigger requirement, jack detect, headphone drive, output/input capability, balanced I/O, HDMI, VREF control, EAPD, and DP capability.
  - Input pin control fields for unsolicited response configuration, pin sense response, widget input enable, multichannel enable/mute/channel IDs for channels 0-7, HBR capability/enable, channel allocation, hot-plug clock/audio control, forced unsolicited response payload, configuration default, LPIB snapshot/control, LPIB value, LPIB timer snapshot, input status control, and audio infoframe fields.
- The chunk contains 1,407 visible `#define` entries: 15 for endpoint 1 and 232 each for endpoints 2 through 7.

## Control Flow

There is no C control flow in this chunk. Runtime control flow is indirect: AMDGPU display/audio code includes this header and chooses these masks and shifts when composing MMIO register values, extracting status fields, or acknowledging/forcing hardware events.

The implied hardware control paths are:

- Audio input stream setup uses converter format fields to select channel count, sample size, base rate, divisor/multiple, and stream type, then maps channel and stream IDs.
- Digital converter setup uses `DIGEN`, validity/configuration, pre-emphasis/copy/non-audio/professional/level/channel-status bits, and `KEEPALIVE`.
- Capability discovery paths read widget, pin, stream-format, and size/rate capability fields to determine what each Azalia input endpoint advertises.
- Pin-control paths enable input widgets, configure unsolicited responses, inspect pin sense and presence state, set or force unsolicited response payloads, and control hot-plug/audio gating state.
- Multichannel paths pack enable, mute, and channel ID fields for channels 0-3 in `MULTICHANNEL_ENABLE` and channels 4-7 in `MULTICHANNEL_ENABLE2`.
- HBR, channel-allocation, configuration-default, status-control, and infoframe paths expose HDMI/DP audio metadata and status visible through the codec input pin controls.
- LPIB paths expose snapshot lock, cyclic wrap count, current LPIB, and timer snapshot fields used for audio buffer position tracking.

## State And Data Effects

- The chunk itself creates no runtime state and has no side effects beyond defining preprocessor names.
- The macros describe mutable MMIO register state for Azalia F0 codec input endpoints. Writes through consumers can enable inputs, configure stream format and channel mapping, toggle digital converter behavior, set unsolicited response behavior, adjust hot-plug/audio enable state, program multichannel layout, and force unsolicited responses.
- Several fields are status/readback-like by name: audio/pin/widget capability fields, supported formats/rates, pin sense `IMPEDANCE_SENSE` and `PRESENCE_DETECT`, HBR capability, hot-plug `CLOCK_ON_STATE`/`AUDIO_ENABLED`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, input activity, channel layout, and infoframe validity.
- Several fields are command/configuration-like by name: unsolicited response enable/tag, widget `IN_ENABLE`, multichannel enable/mute/channel IDs, HBR enable, channel allocation, hot-plug clock gating disable, forced unsolicited response payload/force bit, LPIB snapshot lock, and digital converter enable/configuration bits.
- Many registers pack multiple unrelated fields into a 32-bit word. Consumers must preserve unrelated or reserved bits during read-modify-write operations.
- Full-width masks such as `STREAM_FORMATS_MASK`, `LPIB_MASK`, and `LPIB_TIMER_SNAPSHOT_MASK` cover all 32 bits and should be treated as whole-register values rather than subfields that can be combined with adjacent fields.

## Dependencies

- This file only supplies field positions and masks. Register addresses and address-block instance mappings are expected in companion generated DCN 3.1.2 register offset/header files.
- Consumers depend on AMDGPU/DC register helpers that combine values with the matching `SHIFT` and `MASK` constants before MMIO reads/writes.
- Correct use depends on preserving the endpoint instance in the macro prefix. Endpoint 2 through 7 definitions are structurally identical but refer to different Azalia input endpoint address blocks.
- Legal values for multi-bit fields are not defined here. Fields such as `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `CHANNEL_ALLOCATION`, `VREF_CONTROL`, `TYPE`, `CONNECTION_TYPE`, `DEFAULT_DEVICE`, `LOCATION`, and `PORT_CONNECTIVITY` require the Azalia/HDA and ASIC register specifications or higher-level driver enums.
- Hardware sequencing is outside this chunk. The header does not state when software may safely toggle stream format, hot-plug/audio enable, unsolicited response force, LPIB snapshot lock, or multichannel enable fields.

## Risks And Invariants

- Boundary risk: line 59216 starts after `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_ACTIVITY__SHIFT` and after all earlier endpoint 1 register groups. A complete endpoint 1 summary must merge this chunk with the preceding chunk.
- Endpoint repetition is high-risk for generated copy/paste or merge mistakes. Endpoints 2 through 7 must keep identical field names, shifts, and masks except for the endpoint number in the prefix.
- Mask/shift pairs must remain numerically consistent. A correct-looking macro name with an incorrect bit position can silently corrupt audio stream setup, pin status handling, hot-plug behavior, or channel layout reporting.
- Action-like fields in shared registers require careful write semantics. For example, forcing unsolicited responses or taking LPIB snapshots should not accidentally change adjacent payload, wrap-count, or enable bits.
- Status fields can be stale or latched depending on hardware semantics not visible here. Consumers should not infer polling or clear behavior from the mask names alone.
- Full-width masks and high-bit masks use `L` suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`; callers should use unsigned-compatible register types to avoid sign-extension surprises in local arithmetic.
- The chunk ends with the file's `#endif`; accidental insertion after this line would fall outside the include guard.

## Unresolved Cross-Chunk References

- The beginning of endpoint 1's `INPUT_STATUS_CONTROL` register and all earlier endpoint 1 converter/pin control definitions are in the previous chunk.
- Companion offset/address headers are required to bind the `AZF0INPUTENDPOINT<N>` field macros to actual MMIO register addresses.
- Runtime users are outside this macro-only chunk; this range does not show which driver paths program endpoints 2 through 7, how endpoint availability is discovered, or how HDMI/DP audio routing maps display links to these endpoint instances.
- The file-level include guard name and all earlier DCN 3.1.2 register-field families are outside this range, though the final `#endif` confirms this is the file tail.

