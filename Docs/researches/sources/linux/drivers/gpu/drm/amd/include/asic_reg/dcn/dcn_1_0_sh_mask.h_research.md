# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_45ef9798676e_0001: lines 1-2534
- chunk_22e8daf6fd5d_0002: lines 2535-4919
- chunk_6f0a7ca398a3_0003: lines 4920-7311
- chunk_63d6926c06ff_0004: lines 7312-9959
- chunk_c0bf6c3e5639_0005: lines 9960-12476
- chunk_d362cac8ff11_0006: lines 12477-15007
- chunk_02c4b75e91df_0007: lines 15008-17522
- chunk_6cbbfa0a2327_0008: lines 17523-20055
- chunk_3d971344ef54_0009: lines 20056-22612
- chunk_62f271b5469d_0010: lines 22613-25084
- chunk_722e883cddba_0011: lines 25085-27524
- chunk_e2c76546ecc7_0012: lines 27525-29892
- chunk_c5b9dc741e9b_0013: lines 29893-32319
- chunk_64e12685f0d1_0014: lines 32320-34766
- chunk_71d78fa2c8b8_0015: lines 34767-37209
- chunk_c3a2c7242bff_0016: lines 37210-39655
- chunk_becaaf83a23e_0017: lines 39656-42105
- chunk_0082847f9246_0018: lines 42106-44722
- chunk_96bb2369a429_0019: lines 44723-47413
- chunk_60b76e4d4897_0020: lines 47414-49861
- chunk_d0265d3c832c_0021: lines 49862-52234
- chunk_583bd55c4473_0022: lines 52235-54345

## Synthesized Findings

### chunk_45ef9798676e_0001 lines 1-2534

# Chunk Research: chunk_45ef9798676e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 1-2534

## Scope

This chunk is the opening slice of the DCN 1.0 register shift/mask header. It contains the AMD copyright/license block, opens the `_dcn_1_0_SH_MASK_HEADER` include guard, and then defines generated preprocessor constants for hardware register fields.

The content is data-like C preprocessor API, not executable logic. Each hardware register field is represented by paired macros:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned bit mask.

The requested range contains 2,061 `#define` lines. It starts at the top of the header and ends exactly at the last `DCCG_VSYNC_CNT_INT_CTRL` mask definition; the next register group, `DCCG_TEST_CLK_SEL`, begins at line 2535 outside this chunk.

## APIs And Data Defined

The chunk exposes macro constants for these visible hardware blocks:

- `dce_dc_hda_azcontroller_azdec`: HDA/AZ controller capability, version, payload, global control/status, wake/status, interrupt control/status, wall-clock, stream synchronization, CORB/RIRB DMA rings, immediate command/response interfaces, and DMA position buffer fields. The first pass uses `AZCONTROLLER0_` register-name prefixes.
- `dce_dc_hda_azendpoint_azdec`, `dce_dc_hda_azinputendpoint_azdec`, and `dce_dc_hda_azroot_azdec`: endpoint/root immediate command interface data/index fields, first with `AZENDPOINT0_`, `AZINPUTENDPOINT0_`, and `AZROOT0_` prefixes.
- `dce_dc_hda_azstream0_azdec` through `dce_dc_hda_azstream7_azdec`: output stream descriptor fields for streams 0 through 7. Each stream has the same descriptor register shape: control/status bits, link position, cyclic buffer length, last valid index, FIFO size, stream format, BDL lower/upper base address, and link-position alias. The first set uses `AZSTREAM<n>_0_` register-name prefixes.
- `dce_dc_mmhubbub_vga_dispdec[72..76]` and `[948..986]`: legacy VGA page-address and indexed VGA register fields such as CRTC, attribute controller, general status/control, sequencer, DAC, and graphics controller accessors.
- A second HDA/AZ controller/endpoint/root/stream set: mostly unprefixed controller/root/endpoint registers plus `AZSTREAM<n>_1_` stream descriptor fields. This mirrors the earlier HDA fields and appears to describe another generated register-name namespace or instance.
- `dce_dc_mmhubbub_vga_dispdec`: main VGA control/status fields, including render control, sequencer reset control, mode control, surface/base address, HDP/cache control, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, interrupt/status/clear registers, QoS, source select, and related timing/status controls.
- `dce_dc_dccg_dccg_dispdec`: display clock generator fields for PHY PLL pixel-clock resync, DP DTO enable/phase/modulo, clock-gating turn-on/off delays, REF/MIPI/SYM/DISP/SOC/DPP clocks, DCCG deep-sleep and GTC DTOs, AV sync counters, millisecond/microsecond time bases, DISPCLK frequency ramping, performance monitor controls, gate-disable controls, OTG pixel-rate controls 0 through 5, soft resets, DVO clock skew controls, audio DTO source/phase/module registers, VSYNC latch values for OTG0 through OTG5, and `DCCG_VSYNC_CNT_CTRL` / `DCCG_VSYNC_CNT_INT_CTRL`.

There are no C types, functions, enums, static variables, or inline helpers in this chunk. The macros are the API surface consumed by AMD display code through register access helper macros that paste register and field names into concrete `_SHIFT` and `_MASK` identifiers.

## Control Flow

There is no runtime control flow in the chunk. The only preprocessor flow is the include guard opened at the top:

- `#ifndef _dcn_1_0_SH_MASK_HEADER`
- `#define _dcn_1_0_SH_MASK_HEADER`

Consumer control flow exists outside this file. Driver code includes this header alongside register offset headers, then uses generated field names in read/modify/write paths, interrupt setup paths, clock programming, HDA/audio setup, VGA programming, and DCCG timing/clock configuration. In those call sites, these macros determine how values are shifted into MMIO registers and how fields are masked out after register reads.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its effects are compile-time substitutions that influence later register access:

- Write paths depend on `_SHIFT` and `_MASK` values to place field values in the intended bit lanes.
- Read paths depend on masks and shifts to extract hardware state such as interrupt status, FIFO readiness, VGA status, clock enable state, DTO counters, and VSYNC latch interrupts.
- Control/status fields with the same bit for status and clear are represented independently, for example `DCCG_VSYNC_CNT_INT_CTRL__DCCG_VSYNC_CNT_OTG<n>_LATCH_INTERRUPT__SHIFT` and `..._CLEAR__SHIFT` share the same positions. That reflects hardware semantics where writing a bit may clear a latched status.
- Many DCCG and VGA fields directly affect display clocks, resets, gating, timing sources, and interrupt delivery when used by consumer code.

## Dependencies

This header depends on C preprocessor inclusion only. It has no include directives in this chunk and does not depend on local types.

External dependencies are generated-name conventions and companion headers:

- Register offset/address headers for DCN 1.0 provide the corresponding register addresses. This file provides only field positions and masks.
- AMD display register helper macros such as local `FN(reg_name, field_name)` patterns, `REG_SET`, `REG_UPDATE`, `REG_GET`, and related table initializers depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming scheme.
- The chunk is included by DCN 1.0 display components such as IRQ service, GPIO translation/factory code, and DC resource setup. Other ASIC generations have similarly named `_sh_mask.h` headers with overlapping fields, so per-generation include selection matters.
- Hardware documentation or the generator that produced the header is an implicit dependency for validating field positions.

## Risks And Invariants

- This is generated hardware ABI data. A one-bit change can silently redirect writes to reserved or unrelated hardware fields, break status polling, or corrupt clock/reset programming.
- The shift and mask for each field must stay consistent: `((value << SHIFT) & MASK)` is the expected consumer model. If a mask is not aligned with its shift, helper macros can produce truncated or misplaced field values.
- Repeated stream and OTG blocks must remain instance-consistent. The visible `AZSTREAM0..7` and `OTG0..5` groups intentionally duplicate field layouts with only the instance number changed.
- Some register namespaces are duplicated, first with `AZCONTROLLER0_`/`AZSTREAM<n>_0_` prefixes and later with unprefixed or `AZSTREAM<n>_1_` names. Consumers may depend on the distinction between these generated aliases; collapsing or deduplicating them would be risky.
- Mask literals use an `L` suffix and include full-width values such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`. Porting or formatting tools must preserve the intended unsigned bit pattern despite the signedness of `long` varying by architecture.
- Interrupt clear/status aliases that share a bit position are intentional. Automated duplicate-detection should not remove one name just because the numeric shift/mask matches another field.
- The include guard is opened here but closed outside this range; this chunk alone is not a complete header.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- The immediately following `DCCG_TEST_CLK_SEL` register field group begins at line 2535 and is outside the requested range.
- The `dce_dc_dccg_dccg_dfs_dispdec` block, including `DENTIST_DISPCLK_CNTL`, starts after this range and is needed for the rest of DCCG/DFS clock programming coverage.
- Companion DCN 1.0 register address headers are outside this chunk; without them this range cannot map fields to MMIO offsets.
- Consumer register tables and helper macros that paste these names into field descriptors are outside this chunk.
- The generator or hardware source of truth for these field definitions is not visible here, so this chunk cannot independently verify that the masks match the ASIC specification.


### chunk_22e8daf6fd5d_0002 lines 2535-4919

# Chunk Research: chunk_22e8daf6fd5d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 2535-4919

## Scope

This chunk is part of a generated AMD DCN 1.0 register shift/mask header. It exports preprocessor constants only: each visible register field has a `__SHIFT` macro giving the bit offset and a matching `__MASK` macro giving the encoded bit mask. There are no functions, structs, inline helpers, runtime branches, or local storage in this range.

The visible register families cover DCCG test/clock/perfmon fields, DMU/RBBMIF timeout and power-gating fields, DMCU control/RAM/interrupt/communication/perfmon/DPRX fields, and the beginning of the DMU IHC GPU timer start-position fields.

## APIs and Exported Macros

- `DCCG_TEST_CLK_SEL` defines generic test clock A/B select and invert fields.
- `DENTIST_DISPCLK_CNTL` defines DISPCLK and DPREFCLK divider/change handshake fields, including write divider, read divider, change mode, change toggle, done toggle, and change-done bits.
- `DC_PERFMON0_*`, `DC_PERFMON1_*`, and `DC_PERFMON2_*` repeat a common perfmon register API: counter event selection, counted value selection/type, increment mode, run/stop control, counter state per counter 0-7, perfmon state/report count, count-off interrupt fields, high/low counter value access, and read selectors.
- `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41` expose full-width reserved masks for PLL macro control slots.
- `RBBMIF_*` exposes timeout delay/status/interrupt/disable/status-flag fields for the DMU register bus interface. `RBBMIF_TIMEOUT_DIS` gives one disable bit per client 0-29.
- `DOMAIN0_PG_CONFIG`/`STATUS` through `DOMAIN15_PG_CONFIG`/`STATUS` expose per-domain power force-on, gate, desired power state, and power-gating FSM status fields.
- `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_CONTROL_1`, and `DCPG_INTERRUPT_CONTROL_2` expose power-up/down interrupt status, masks, and clears for domains 0-15.
- `DC_IP_REQUEST_CNTL` exposes `IP_REQUEST_EN`; `DC_PGCNTL_STATUS_REG` is named by comment only in this chunk and has no visible field definitions here.
- `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, `DMCU_SMU_INTERRUPT_CNTL`, and `SMU_INTERRUPT_CONTROL` expose DMU pipe disable, clock gate/test select, DMCU ERAM/IRAM memory power, DMCU-to-SMU static-screen interrupt, and DC-to-SMU interrupt fields.
- `DMCU_CTRL`, `DMCU_STATUS`, firmware address/checksum registers, RAM access registers, `DMCU_EVENT_TRIGGER`, and `DMCU_UC_INTERNAL_INT_STATUS` define the DMCU microcontroller reset/enable/interrupt/RAM/firmware-control bitfields.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`, `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK_1`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_1`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE` define DMCU interrupt status/clear, host mask, UC enable, and IRQ-vs-XIRQ routing masks.
- `MASTER_COMM_*` and `SLAVE_COMM_*` registers define byte-addressed command/data mailbox fields plus interrupt/in-progress control bits for host/DMCU communication.
- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`, and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5` expose DMCU routing for perfmon counter interrupts from DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, WB0-1, DCCG perfmon2, MMHUBBUB, MPC, OPP, OPTC, and HDA.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` define status/clear, UC enable, and IRQ-vs-XIRQ routing for DPRX stream, DPHY error, AUX, I2C, CPU, and message timeout interrupts on visible stream/port fields.
- `DMCU_INT_CNT` and `DMCU_INT_CNT_CONTINUE` expose 8-bit interrupt counters for ABM1 and ABM0 ready/update events.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE` is complete in this chunk for D1-D6 update start-position fields; `DC_GPU_TIMER_START_POSITION_VSTARTUP` begins at the chunk end and continues beyond line 4919.

## Control Flow

There is no executable control flow. The effective usage pattern is compile-time substitution into register access helpers elsewhere in the AMDGPU/DC driver. Consumers are expected to combine a field's `__MASK` and `__SHIFT` with register read/modify/write macros or field extraction macros from other headers.

The only visible organization is declarative:

1. Address-block comments group registers by hardware block.
2. Register comments identify a hardware register.
3. Each field is represented by one `__SHIFT` definition and one `__MASK` definition.
4. Repeated hardware instances are expanded as numbered macro families, such as `DC_PERFMON0/1/2`, `DOMAIN0..15`, `DPP0..7`, and `HUBP0..7`.

## State and Side Effects

This chunk does not create software state. It describes hardware state encoded in MMIO registers:

- Clock/divider state for DCCG/DENTIST display clocks.
- Perfmon counter configuration, active state, interrupt state, and counter values.
- RBBMIF timeout state, timeout sources, interrupt ack/mask bits, and invalid access metadata.
- Power-gating request/status state for 16 display power domains.
- DMCU reset/enable/wait/stop state, firmware address/checksum registers, ERAM/IRAM host access, microcontroller internal interrupt status, and mailbox bytes.
- DMCU interrupt latches, clear bits, enable masks, and interrupt route selectors.
- DPRX interrupt latches for stream events, DPHY link errors, AUX/I2C/CPU interrupts, and timeout events.

Several status and clear names intentionally share the same bit positions and masks, for example many `*_INT_OCCURRED` and `*_INT_CLEAR` pairs. That reflects common write-one-to-clear register semantics, but the exact access semantics are defined by hardware and consuming driver code outside this chunk.

## Dependencies

The macros depend on the C preprocessor and on downstream code including this generated header. They also depend on companion DCN register-address and register-list headers that provide register offsets and on generic AMDGPU register helpers that know how to apply `SHIFT`/`MASK` pairs.

Semantic dependencies visible by naming include:

- DCCG and DENTIST display-clock programming code.
- DC perfmon setup/readout code for DCCG and DMU perfmon blocks.
- DMU/DMCU management code for microcontroller control, firmware loading, RAM access, mailboxes, and interrupts.
- Display power-gating logic for domains 0-15.
- DPRX interrupt handling and DMCU interrupt routing code.
- IHC/GPU timer programming code, which begins at the end of the chunk.

The chunk does not include include guards or higher-level macro constructors; those are cross-chunk dependencies from earlier or later parts of the file.

## Risks and Edge Cases

- Because this is generated register metadata, a single incorrect mask or shift silently corrupts hardware programming. The highest-risk areas are repeated families where off-by-one numbering is easy: `DOMAIN0..15`, DCPG interrupt control split across `_1` and `_2`, perfmon status/masks split across numbered registers, and DMCU continue registers.
- Several fields use identical masks for status and clear aliases. Generic code must not assume aliases with different names are independent bits.
- Some macro names end in duplicated suffixes such as `PERFCOUNTER_OFF_MASK_MASK` and interrupt-mask fields like `*_MASK_MASK`. These are generated from field names that already include `MASK`; consumers must use the exact generated names.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned/register-helper handling to avoid signedness surprises on compilers where `long` is 32-bit.
- Reserved PLL macro registers expose full-width writable-looking masks. Driver code must still respect hardware documentation and should not treat these as safe arbitrary write targets.
- The visible `DC_PGCNTL_STATUS_REG` comment has no following macros in this chunk, which may be intentional if the register has no fields or may be defined in an adjacent chunk.
- `DC_GPU_TIMER_START_POSITION_VSTARTUP` is truncated by the line-range boundary, so any analysis of that register requires the next chunk.

## Unresolved Cross-Chunk References

- The beginning of the file likely contains header guards, base register definitions, and earlier DCCG/DIO/DCN field families needed to understand the full generated contract.
- `DCCG_TEST_CLK_SEL` starts immediately at line 2535 without an address-block header in this chunk, so its address-block context likely appears in the previous chunk.
- `DC_PGCNTL_STATUS_REG` is only a comment here; field definitions, if any, are absent from this line range.
- `DC_GPU_TIMER_START_POSITION_VSTARTUP` starts at lines 4913-4919 and continues in the next chunk; its masks and possibly additional display instances are unresolved here.
- Address offsets for all named registers are not present in this `_sh_mask` chunk and must be paired with the matching DCN 1.0 offset/header definitions elsewhere.


### chunk_6f0a7ca398a3_0003 lines 4920-7311

# Chunk Research: chunk_6f0a7ca398a3_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 4920-7311

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header region. It exposes C preprocessor constants only: each register field has a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, runtime branches, or direct register accesses in this slice. The practical API is the macro namespace consumed by AMDGPU/DC register access helpers elsewhere.

## APIs and Register Groups

- `DC_GPU_TIMER_*` at lines 4920-4939 and 5799-5860:
  - The chunk begins inside `DC_GPU_TIMER_START_POSITION_VSTARTUP`, defining later display pipe fields and masks for D5/D6 plus D1-D6 masks.
  - `DC_GPU_TIMER_READ` exposes a full 32-bit timer read field.
  - `DC_GPU_TIMER_READ_CNTL` exposes `DC_GPU_TIMER_READ_SELECT` plus per-pipe D1-D6 `VSYNC_NOM` start-position fields.
  - Later timer-position registers define D1-D6 or D1-D8 packed 3-bit fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.

- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE22` at lines 4944-5798:
  - Defines a chained interrupt status bitmap API. The first status register reports OPTC/OTG1 events, DIGA DisplayPort events, HPD1/AUX1, DACA autodetect, RBBMIF timeout, DC I2C, DMCU, and ABM1 events.
  - Most `DISP_INTERRUPT_STATUS_CONTINUE*` registers reserve bit 31 as the link to the next continuation register, using fields such as `DISP_INTERRUPT_STATUS_CONTINUE2`.
  - Continue registers cover OPTC/OTG2-6, DIGB-DIGF, HPD/AUX2-6, external timing sync, vertical interrupts, WBSCL host conflict/data overflow, MCIF CWB/DWB IHIF, AUX GTC sync, DCCG/DMU/ODM/DWB/HUBP/HUBBUB/MMHUBBUB/AZ perfmon interrupts, HUBP flip-away, DCIO DPCS errors, DCPG power up/down domains, AZ audio endpoint changes, DIGG/DIGH, OTG CPU SS/V_UPDATE/GSL/VSTARTUP/VREADY, DOUT/DDC I2C completion/read requests, ABM0, and OTG V_UPDATE_NO_LOCK.

- `CNV0_*` and `CNV1_*` writeback converter blocks at lines 5861-6045 and 6324-6508:
  - `WB_ENABLE`, `WB_SOFT_RESET`, and `WB_EC_CONFIG` control enable/reset, clock gating, test clock selection, line-buffer/LUT low-power controls, and memory power-state fields.
  - `CNV_MODE` controls frame-capture rate/enable, crop enable, stereo/interlace modes, eye selection, field order, split mode, and new-content indication.
  - Window/source size registers pack X/Y, width/height, and source dimensions.
  - `CNV_UPDATE` provides pending/taken/lock fields.
  - CSC registers define bypass, matrix coefficients C11-C34, round offsets, and per-channel clamp upper/lower fields.
  - Test registers expose CRC enable/continuous/data-enable-only controls plus RGB CRC mask/signature fields.
  - Input selection chooses source and pipe.
  - Warm-up mode fields cover width, height, GMC warm-up enable, data value, and mode.

- `WBSCL0_*` and `WBSCL1_*` writeback scaler blocks at lines 6046-6185 and 6509-6648:
  - Coefficient RAM selection/data macros expose tap-pair index, phase, filter type, even/odd tap coefficients, and coefficient enable bits.
  - Mode/tap/destination/scale/init macros configure scaler mode, Y/RGB and CbCr tap counts, output size, horizontal/vertical ratios, and fractional/integer filter initialization.
  - Round, clamp, and outside-pixel strategy macros define output bounds and black-color substitution.
  - Overflow and coefficient RAM conflict status fields follow a flag/ack/mask/int-status/int-type pattern.
  - CRC test registers and MCIF backpressure counters are also exposed.
  - `WBSCL*_RAM_SHUTDOWN` selects scaler RAM shutdown behavior.

- `DC_PERFMON3_*` and `DC_PERFMON4_*` at lines 6186-6323 and 6649-6786:
  - Performance counter control fields select events, counted value source/type, increment mode, hardware control, run-enable mode, counter-off behavior, restart, interrupt enable, active status, and counter selector.
  - Counter state registers pack state/selector pairs for counters 0-7.
  - Perfmon control fields define perfmon state, report count, counter-off logic, interrupt enable/status/ack/type, clock enable, and run-enable start/stop selectors.
  - Value and readout macros expose low/high counter values and read selector fields.

- `MCIF_WB0_*` and partial `MCIF_WB1_*` at lines 6787-7311:
  - `MCIF_WB0_MCIF_WB_BUFMGR_SW_CONTROL` exposes buffer-manager enable, dual-size request, SW interrupt enable/ack, slice/overrun interrupt enables, SW lock, VMID, and address-fence enable.
  - Buffer-manager status exposes VCE/SW interrupt status, overrun status, current/next buffer, dual-size status, buftag, and current line fields.
  - Four buffer status pairs expose active, SW/VCE locked, overflow, disable, mode, buftag, next buffer, field, current line, long/short line error, frame-length error, new-content, color-depth, and Y/C overrun fields.
  - Address registers expose full 32-bit Y/C buffer addresses and 18-bit Y/C offsets for buffers 1-4 in WB0.
  - VCE control, NB pstate watermark/control, MCIF watermark, clock-gater override, warm-up pitch, self-refresh, multi-level QoS, luma size, and chroma size fields are defined for WB0.
  - WB1 starts with the same buffer-manager, pitch, buffer status, arbitration, SCLK-change, and buffer 1 address pattern; the chunk ends immediately after the `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y` comment, before its field macros.

## Control Flow

There is no executable control flow. The only control-flow-like structure is the interrupt continuation chain: bit 31 in `DISP_INTERRUPT_STATUS` and many `DISP_INTERRUPT_STATUS_CONTINUE*` registers indicates that another continuation status register should be consulted. Consumers must follow this hardware bitmap chain externally.

Update/ack idioms are visible but not implemented here:

- `CNV*_CNV_UPDATE` uses pending/taken/lock fields.
- WBSCL overflow/conflict status uses flag/ack/mask/int-status/int-type fields.
- Perfmon interrupt fields use status/ack bits.
- MCIF buffer-manager and VCE control expose interrupt enable/ack/status fields.

## State Model

The chunk models hardware state for display timing, interrupt status, writeback conversion/scaling, performance monitoring, and MCIF writeback memory buffers. State is encoded as packed bitfields in 32-bit registers. Repeated blocks use instance suffixes (`0`, `1`, `3`, `4`) and pipe/channel suffixes (`D1`-`D8`, `OTG1`-`OTG6`, `DIGA`-`DIGH`, `HPD1`-`HPD6`, `AUX1`-`AUX6`) rather than C types.

Important state categories include enable/reset bits, clock/power-gating fields, crop/source/destination geometry, CSC coefficients/clamps, CRC signatures, scaler coefficients and ratios, interrupt flags/acks/masks, performance counter state and values, buffer ownership/locks, current line counters, buffer addresses, memory pstate/self-refresh policy, and QoS/watermark values.

## Dependencies

This chunk depends on surrounding generated register headers for the actual register addresses and for adjacent fields not present in the line range. The macros here are intended to be paired with AMDGPU/DC register access helpers that combine a register address, field shift, and field mask. The visible address block comments identify hardware address spaces such as:

- `dce_dc_wb0_dispdec_cnv_dispdec`
- `dce_dc_wb0_dispdec_wbscl_dispdec`
- `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_wb1_dispdec_cnv_dispdec`
- `dce_dc_wb1_dispdec_wbscl_dispdec`
- `dce_dc_wb1_dispdec_wb_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_mmhubbub_mcif_wb0_dispdec`
- `dce_dc_mmhubbub_mcif_wb1_dispdec`

## Risks

- The chunk starts and ends mid-register family. A report or generator that treats this chunk as a complete register map would miss the beginning of `DC_GPU_TIMER_START_POSITION_VSTARTUP` and the rest of `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y`.
- The macros are dense and mechanically named; typo-like names appear to be part of the generated hardware contract, such as `GENERITE`, `OCCURED`, and `REUEST`. Consumers may rely on these exact spellings.
- Several fields use names ending in `_MASK` as the field name itself, producing macro names like `...__MCIF_WB_CLI_WATERMARK_MASK_MASK`; this is expected in this style but easy to mishandle in text-based tooling.
- Interrupt continuation handling is external. If a consumer ignores bit 31 continuation fields, it can miss interrupts in later continuation registers.
- Repeated CNV/WBSCL/MCIF instances must keep instance-specific prefixes intact. Accidentally mixing `CNV0` with `CNV1`, `WBSCL0` with `WBSCL1`, or `MCIF_WB0` with `MCIF_WB1` would target the wrong hardware block.

## Unresolved Cross-Chunk References

- Lines 4920-4925 are a continuation of `DC_GPU_TIMER_START_POSITION_VSTARTUP`; its comment header and earlier D1-D4 shift definitions are outside this chunk.
- The source likely defines register address macros outside this chunk; only field shifts and masks are visible here.
- `DISP_INTERRUPT_STATUS` may have related enable/ack/status-clear registers elsewhere; this chunk only exposes status bit positions and masks.
- The `DC_PERFMON3` and `DC_PERFMON4` blocks imply perfmon instances 0-2 and possibly later instances in other chunks.
- The `CNV0/CNV1`, `WBSCL0/WBSCL1`, and `MCIF_WB0/MCIF_WB1` blocks are paired with writeback hardware behavior that is not defined here.
- Line 7311 introduces `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y`, but its shift/mask macros and the rest of WB1 buffer address/control fields continue into the next chunk.


### chunk_63d6926c06ff_0004 lines 7312-9959

# Chunk Research: chunk_63d6926c06ff_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 7312-9959

## Scope

This chunk is part of a generated AMD DCN 1.0 register shift/mask header. It exports preprocessor constants only: each visible register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no C functions, structs, enums, runtime branches, or direct register accesses in this range.

The chunk contains 2,070 `#define` entries covering these visible register families:

- `MCIF_WB1_*` writeback buffer address, VCE buffer-manager, NB p-state, watermark, warmup, self-refresh, QoS, and buffer size fields.
- `WBIF0_*`, `WBIF1_*`, `MCIF_*`, `MMHUBBUB_*`, and `VGA_*` MMHUBBUB/VGAIF control, outstanding-counter, power, clock, and reset fields.
- `DC_PERFMON5_*`, `DC_PERFMON6_*`, `DC_PERFMON7_*`, and the beginning of `DC_PERFMON8_*` display performance monitor counter fields.
- `AZF0STREAM0..15_*`, `AZF0ENDPOINT0..7_*`, `AZF0INPUTENDPOINT0..7_*`, and `AZALIA_*` HDA/Azalia stream, endpoint, controller, codec root, CRC, DMA, payload, DTO, and memory-power fields.
- `DCHUBBUB_*`, including SDPIF aperture/AGP/FB/MARC/MMIO/security controls, return-path DCC and CRC fields, arbiter watermark sets A-D, global timing, surface-check, VTG, clock, reset, and performance-measurement fields.
- `HUBP0_*`, `HUBPREQ0_*`, and `HUBPRET0_*` primary plane hubp, request, return, viewport, tiling, surface-address, flip, VM, TTU/QoS, blanking, prefetch, delivery, memory-power, read-line, and interrupt fields.
- `CURSOR0_*` cursor control, surface address, size, position, hot spot, stereo, destination offset, and cursor memory-power fields.

## API Surface

The API exposed by this chunk is a large macro namespace consumed by AMD display code through register helper patterns such as read/modify/write, bitfield update, and generated register tables. The naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for the same field.

Most single-field registers expose one shift at `0x0` and a width-specific mask, for example full 32-bit address fields use `0xFFFFFFFFL`, high-address fragments use smaller masks, and offset/size fields use masks such as `0x0003FFFFL` or `0x000FFFFFL`. Multi-field control registers expose multiple shifts followed by matching masks.

Important register groups visible in this range:

- MCIF writeback buffer state starts mid-series with buffer 2 and continues through buffers 3 and 4, including Y/C base-address and offset fields.
- MMHUBBUB fields define display-memory interface behavior: write-combine timeouts, SMU watermark-change handshake bits, memory power state/control, clock gating, and soft reset bits for VGAIF/WBIF blocks.
- Azalia/HDA fields define indirect stream/endpoint index/data windows, controller DMA controls, cyclic buffer sync, capabilities, CRC generators, codec root parameters, function power/reset controls, audio port connectivity, and per-block memory power state/control.
- DCHUBBUB fields define address translation/apertures, MMIO control, SDPIF security and MARC relocation windows, return-path DCC and memory-power controls, CRC capture, hubbub arbiter watermarks and QoS forcing, VTG selection, DCF clock control, and measurement counters.
- HUBP/HUBPREQ/HUBPRET fields define plane surface layout, tiling, viewport, request sizing, clock control, surface pitch/address/meta-address, flip synchronization and interrupts, VM aperture/context/protection-fault fields, TTU/QoS controls, prefetch/delivery timing parameters, memory power, line-read triggers, and vblank/read-line interrupts.
- Cursor fields define enable/mode/snoop/system/pitch/chunk settings, performance latency measurement selectors, surface address, size, position, hot spot, stereo offsets, destination offset, and cursor RAM power state/control.

## Control Flow

There is no executable control flow in this chunk. The practical control flow is deferred to external driver code that includes this header and combines these constants with register offsets from companion headers. In that external flow, callers typically:

1. Choose a register by symbolic name from a register-address header.
2. Compose field values using the `__SHIFT` and `_MASK` constants from this header.
3. Perform MMIO read/modify/write operations or table-driven initialization.
4. Poll or service status/interrupt bits represented by the same macro naming convention.

The chunk therefore controls behavior only indirectly: changing a shift or mask changes how external code encodes or decodes hardware register fields.

## State Represented

The macros describe persistent or sampled hardware state rather than in-memory software state. Major state classes visible here include:

- Writeback buffer addresses, offsets, luma/chroma sizes, watermark thresholds, p-state and self-refresh controls for MCIF writeback instance 1.
- MMHUBBUB/VGAIF/WBIF memory power states, forced power modes, clock-gating disables, soft resets, and outstanding transaction counters.
- Display perfmon counter configuration, counter state, counted-value selection, interrupt/ack/status bits, high/low counter values, and counter-value threshold/mask registers.
- HDA/Azalia stream and codec endpoint indirect register access state, controller DMA and ring-buffer controls, DTO parameters, payload capacities, CRC configuration/results, function power state, reset, subsystem ID response, and audio port connectivity.
- DCHUBBUB physical/virtual memory aperture boundaries, MARC base/relocation/length windows, pipe security levels, DCC configuration, CRC selection/results, arbiter watermarks, DRAM/self-refresh clock-change permissions, VTG controls, DCFCLK gating/control, and performance measurement windows.
- HUBP/HUBPREQ/HUBPRET surface geometry, tiling, viewport dimensions, physical/meta surface addresses, flip and frame-pacing state, current/earliest surface in-use addresses, VM context configuration and fault reporting, TTU/QoS timings, blanking and prefetch parameters, per-line delivery timings, memory-power state, read-line thresholds, vblank/read-line status and interrupt control.
- Cursor enable/mode, memory addressing, dimensions, location, stereo offsets, memory power, and latency-measurement state.

## Dependencies

This header chunk depends on external generated context not present in the range:

- Register address definitions with the same register names, usually from a companion `*_offset.h` or generated register header.
- Field helper macros or functions in AMD display code that accept `__SHIFT` and `_MASK` constants.
- Hardware documentation or generation scripts that define the authoritative bit layout for DCN 1.0 registers.
- Neighboring chunks of this same header for complete register families, especially where this range begins and ends inside multi-register groups.

There are no include directives or local type dependencies inside this chunk.

## Risks

- Because this is a hardware ABI surface, an incorrect shift or mask can silently program the wrong hardware bits, corrupt address programming, break power management, mis-handle interrupts, or report misleading status.
- Many fields are repeated with numeric suffixes, such as Azalia stream/endpoint instances, DCHUBBUB MARC windows, watermark sets A-D, VTG0-VTG5, and surface-check registers. Copy-generation drift in one instance would be difficult to notice by inspection.
- Several fields represent write-one-to-clear or handshake semantics by name, such as interrupt clear/ack/status and SMU watermark change request/ack fields. The macros do not encode access semantics, so external code must know whether a bit is read-only, write-one-to-clear, latched, or self-clearing.
- Address fields are split into low/high or LSB/MSB registers. Mis-pairing these constants with the wrong address register could create invalid GPU/physical addresses.
- The chunk includes power, clock, and reset controls. Accidental writes through a bad mask can disable required memories/clocks or reset active blocks.
- This range ends in the middle of the `DC_PERFMON8_PERFMON_CNTL` register definition, so any analysis limited to this chunk cannot validate that register's full shift/mask pair set.

## Unresolved Cross-Chunk References

- The first visible lines are `MCIF_WB1_MCIF_WB_BUF_2_ADDR_Y` macros without the preceding comment header in this chunk. Earlier lines likely contain the start of the MCIF_WB1 buffer-address series, including buffers 0-1 and possibly the comment for buffer 2.
- The MCIF writeback block is already in progress at line 7312 and should be merged with prior chunk context for the full MCIF_WB1 register family.
- The perfmon family continues across chunk boundaries. This chunk contains complete `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7` groups, then starts `DC_PERFMON8` but stops after `DC_PERFMON8_PERFMON_CNTL__PERFMON_CNTOFF_INT_ACK__SHIFT` at line 9959 before the matching masks and subsequent registers.
- Repeated generated structures imply similar later chunks for `HUBP1+`, `HUBPREQ1+`, `HUBPRET1+`, `CURSOR1+`, or later DC perfmon instances, but only instance 0 and the start of perfmon 8 are visible here.


### chunk_c0bf6c3e5639_0005 lines 9960-12476

# Chunk Research: chunk_c0bf6c3e5639_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 9960-12476

## Scope

This chunk is a contiguous slice of AMD DCN 1.0 generated register field metadata. It is not executable C; its API is a large set of preprocessor constants that name register bit positions and bit masks:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The chunk starts in the middle of the `DC_PERFMON8_PERFMON_CNTL` field-mask group, then covers most of the generated display hub pipe metadata for instances 1, 2, and 3: `HUBP*`, `HUBPREQ*`, `HUBPRET*`, `CURSOR*`, and per-pipe `DC_PERFMON*` blocks. It ends in the middle of `CURSOR3_CURSOR_CONTROL`.

## APIs And Data Contracts

- `DC_PERFMON8`, `DC_PERFMON9`, and `DC_PERFMON10` macros define performance-counter/event-selection fields, counter state fields for counters 0-7, perfmon run/clock/interrupt controls, latched high/low counter values, and counter overflow/status/ack fields. `DC_PERFMON8` is only partial in this chunk; `DC_PERFMON9` and `DC_PERFMON10` are complete visible perfmon blocks.
- `HUBP1`, `HUBP2`, and `HUBP3` macros define hub pipe surface format/configuration fields: pixel format, rotation, horizontal mirroring, address tiling geometry, viewport starts/dimensions for luma/chroma and primary/secondary surfaces, request sizing, blank/disable/underflow state, clock controls, VMPG/debug, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` macros define request-side plane programming fields: pitches, primary/secondary luma/chroma surface addresses, meta-surface addresses, TMZ/VMID/stereo surface control, flip control/status/interrupts, frame pacing, current and earliest in-use addresses, DCC/expansion modes, TTU/QoS parameters, VM aperture/context registers, destination geometry, prefetch/vblank/nominal timing parameters, per-line delivery timing, cursor request timing, ref-to-pixel frequency ratio, and request memory power control/status.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` macros define return-side DET buffer packing/crossbar fields, DET memory power state, read-line control windows, read-line interrupt mask/type/clear/status fields, current/snapshot read line values, and read-line/vblank inside/outside status bits.
- `CURSOR1` and `CURSOR2` macros define complete cursor control blocks: enable/mode/snoop/system/pitch/rotation-mirror bypass/lines-per-chunk/perfmon latency fields, surface address high/low, size, position, hot spot, stereo offsets, destination offset, and cursor memory power control/status. `CURSOR3` starts here but only includes `CURSOR_CONTROL` through `CURSOR_LINES_PER_CHUNK_MASK`.

These constants are consumed as register access metadata. DCN hubp code maps instance registers with macros such as `HUBP_REG_LIST_DCN10(id)` and maps shifts/masks with `HUBP_MASK_SH_LIST_DCN10(__SHIFT)` / `HUBP_MASK_SH_LIST_DCN10(_MASK)`, then register helpers use those tables in `REG_UPDATE`, `REG_GET`, and related operations.

## Control Flow And Structure

There is no runtime control flow in this header. Structure is generated and block ordered:

- Lines 9960-10020 finish the visible tail of the `dce_dc_dcbubp0...dcperfmon`-style `DC_PERFMON8` data from the previous chunk.
- Lines 10023-10763 describe hub pipe 1: `HUBP1` core surface/register controls, `HUBPREQ1` request/VM/timing controls, `HUBPRET1` return/read-line controls, and `CURSOR1`.
- Lines 10764-10899 describe the hub pipe 1 performance monitor as `DC_PERFMON9`.
- Lines 10902-11642 repeat the same `HUBP2`/`HUBPREQ2`/`HUBPRET2`/`CURSOR2` shape for pipe 2.
- Lines 11643-11778 describe the pipe 2 performance monitor as `DC_PERFMON10`.
- Lines 11781-12458 repeat the same core/request/return shape for pipe 3, ending just before the full cursor3 block.
- Lines 12459-12476 begin `CURSOR3_CURSOR_CONTROL` and stop before the remaining cursor3 address/size/position/power macros.

The repeated instance pattern is the important control-flow substitute: higher-level DC code can use common hubp logic while selecting different per-instance register addresses and identical field names.

## State And Invariants

- Every hardware field normally appears as a pair: one `__SHIFT` value and one `_MASK` value. This pairing is complete for most register groups in the chunk, but the chunk boundaries split `DC_PERFMON8_PERFMON_CNTL` at the start and `CURSOR3_CURSOR_CONTROL` at the end.
- Masks are 32-bit literal values with an `L` suffix. Shift values are hexadecimal bit offsets. The field width is implied by the mask, not by a separate width constant.
- Register families are instance-specialized by numeric prefixes/suffixes. For example, `HUBPREQ1_DCSURF_FLIP_CONTROL__SURFACE_FLIP_PENDING_MASK`, `HUBPREQ2_...`, and `HUBPREQ3_...` carry the same semantic field for different hardware pipes.
- Surface-address programming splits 64-bit GPU addresses into low and high register fields. Luma/chroma and primary/secondary surfaces each have separate surface and meta-surface address definitions.
- VM state in each `HUBPREQ*` block centers on context 0: system aperture bounds/default address, protection fault default/fault addresses, page-table base/start/end, fault/status bits, and L1 TLB control.
- Power-related state is represented in several places: hub pipe clock gating controls, request-side DPTE/MPTE/meta memory power controls/status, return-side DET memory power controls/status, and cursor ROB memory power controls/status.
- Interrupt and acknowledgement fields are explicit stateful hardware interfaces: flip interrupts, perf counter interrupts, read-line/vblank interrupts, status bits, clear bits, and ack bits must be written/read with the semantics expected by the register helper code.

## Dependencies

- This header depends on the matching DCN 1.0 register-address header (`dcn_1_0_offset.h`) and on generated register naming consistency. The shift/mask constants are only useful when paired with the corresponding register offsets.
- It is included by DCN 1.0 display resource and interrupt code, including `dcn10_resource.c` and `irq_service_dcn10.c`. The hub pipe data is used through `dcn10_hubp.h` field-list macros and `dcn10_hubp.c` register operations.
- The common hubp abstraction in `display/dc/inc/hw/hubp.h` supplies the functional contract that these fields support: surface setup, viewport programming, surface flip/address programming, VM programming, cursor programming, blanking, and disconnect/reset behavior.
- Hardware-specific semantic dependencies are external to this chunk: pixel-format enumerations, tiling/swizzle meanings, VMID/TMZ policy, DCC/meta-surface layout, TTU/QoS calculations, and interrupt source routing all live in other display code or hardware documentation.
- The generated masks must stay aligned with the corresponding `_SHIFT` values used to populate `struct dcn_hubp_shift` and `struct dcn_hubp_mask`; a mismatch silently corrupts register read-modify-write behavior.

## Risks

- Chunk-boundary risk: the chunk starts after the `DC_PERFMON8_PERFMON_CNTL` shift definitions and ends before completing `CURSOR3_CURSOR_CONTROL`; a reader cannot validate those split register groups from this chunk alone.
- Generated-header drift risk: these constants are hardware ABI data. Manual edits or regeneration from a mismatched register database can compile cleanly while programming incorrect bits.
- Instance-copy risk: `HUBP1/2/3`, `HUBPREQ1/2/3`, `HUBPRET1/2/3`, and `CURSOR1/2/3` are nearly identical. Copy/paste or generator errors can be hard to spot because names differ only by instance number.
- Register-helper risk: callers often pass semantic field names to macros that use these shift/mask tables. A wrong mask can affect adjacent fields in the same register, especially dense controls such as `DCSURF_FLIP_CONTROL`, `HUBPREQ_MEM_PWR_CTRL`, `HUBPRET_INTERRUPT`, and `CURSOR_CONTROL`.
- State sequencing risk: many fields represent hardware state machines or event latches. Flip pending/clear/status, underflow clear/status, perfmon ack/status, VM fault status, and read-line interrupt clear/status fields require correct ordering outside this header.
- Address-programming risk: low/high address fields, meta/non-meta surfaces, and luma/chroma variants must be updated consistently. Partial updates could point a plane at stale or mismatched memory.
- Naming typo risk: several generated register comments use `SETTINS` rather than `SETTINGS`; consumers must use the exact generated macro names.

## Unresolved Cross-Chunk References

- The beginning of the `DC_PERFMON8` block, including `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and the `DC_PERFMON8_PERFMON_CNTL` shift definitions, is in the previous chunk.
- The rest of `CURSOR3`, including the remaining `CURSOR3_CURSOR_CONTROL` perfmon latency masks and surface address, size, position, hot spot, stereo, destination offset, and cursor memory power registers, is in the following chunk.
- The following `DC_PERFMON11` block for pipe 3 perfmon starts after the cursor3 block and is outside this range.
- The register offset definitions, enum values for fields such as pixel format/rotation/tiling, and the generated source database for this header are not visible in this chunk.
- Runtime behavior for programming these fields is in hubp/resource/interrupt implementation files rather than this generated header; this chunk only exposes the bitfield contract.


### chunk_d362cac8ff11_0006 lines 12477-15007

# Chunk Research: chunk_d362cac8ff11_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 12477-15007

## Scope

This chunk is a generated DCN 1.0 shift/mask header range. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for hardware register fields. There are no functions, structs, enums, local variables, or executable statements.

The range starts at the tail of the `CURSOR3_CURSOR_CONTROL` field masks, then covers the rest of cursor 3 surface/size/position fields, HUBP/DPP perfmon field definitions, all DPP0 top/CNVC/DSCL/CM field definitions, and DPP1 top/CNVC/DSCL plus the first part of DPP1 CM through `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B`.

Approximate macro families visible in this slice:

- `CURSOR3`: cursor 3 surface address, size, position, hotspot, stereo, destination offset, and cursor memory power fields.
- `DC_PERFMON11` and `DC_PERFMON12`: perf counter control, state, interrupt/status, high/low counter-value fields.
- `DPP_TOP0` and `DPP_TOP1`: DPP clock/reset, CRC, and host-read fields for DPP instances 0 and 1.
- `CNVC_CFG0/1` and `CNVC_CUR0/1`: pixel format conversion, denorm/color-key/cursor conversion fields.
- `DSCL0/1`: scaler coefficient RAM, mode, taps, ratios, init values, overscan, line-buffer, output-buffer, and DSCL memory power fields.
- `CM0`: complete DPP0 color-management field set in this chunk, including matrices, IGAM/DGAM/RGAM LUT programming, gamut remap, clamp/denorm/output controls, memory power, and debug.
- `CM1`: matching DPP1 color-management field set begins here and continues past the line-range boundary.

## APIs And Register Field Surface

This file's public API is the macro naming contract consumed by AMD display register tables. A field such as `DSCL0_SCL_MODE__DSCL_MODE__SHIFT` and `DSCL0_SCL_MODE__DSCL_MODE_MASK` gives downstream code the bit position and bitmask used by field access helpers. The companion address header supplies the `mm...` register address, while this `_sh_mask.h` file supplies per-field packing/unpacking metadata.

The DPP field table pattern is visible in downstream headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn10/dcn10_dpp.h`, where macros like `TF_SF(DSCL0_SCL_MODE, DSCL_MODE, mask_sh)` expect exactly these generated names. That makes the macro spelling and instance numbering part of the ABI between generated register headers and display pipeline code.

Important register groups in this chunk:

- Cursor 3 fields: low/high surface address fields split into 32-bit and 16-bit portions; height/width fields; X/Y position and hotspot fields; stereo enable and primary/secondary offsets; destination X offset; cursor memory power force/disable/light-sleep mode and state.
- Perfmon 11/12 fields: event select, counter value select, increment mode, hardware control, run-enable mode, count-off gating, restart, interrupt enable/status/ack, active state, counter select, counter state lanes 0-7, global perfmon state, clock enable, and high/low counter readback.
- DPP top fields: DPP clock enable, several DPP/DISPCLK gate-disable controls, test clock selection, soft reset/reset status, CRC channel values, CRC enable/continuous-selection/window configuration, and host read selection.
- CNVC fields: surface pixel format, format expansion/conversion, alpha enable, bypass and update-pending status, floating-point scale/bias, denormal mode, color-keyer enable/selection, and per-channel color-key values.
- CNVC cursor fields: cursor enable/mode, expansion mode, alpha enable, valid/write flags, and cursor color/FP scale-bias fields.
- DSCL fields: coefficient RAM tap select/data, scaler operating mode and coefficient RAM bank selection, tap counts, 2-tap sharpening controls, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black offsets, update/autocal controls, overscan, OTG blanking, recout/MPC geometry, line-buffer data format/memory controls, DSCL memory power control/status, and output-buffer controls.
- CM0/CM1 color fields: color output matrices A/B, input CSC, gamut-remap, output CSC, bias/scale values, IGAM indexed LUT and PWL access, DGAM/RGAM LUT index/data/write enables, RAM A/B start/slope/end/region definitions, HDR multiplier, range clamp, denorm, CM output controls, random seeds, memory power, and test debug index/data. CM1 is incomplete in this chunk because the range stops during `CM1_CM_DGAM_RAMB_*`.

## Control Flow

There is no runtime control flow in this header range. All logic is deferred to code that includes these macros and passes them into register access wrappers or generated field-table initializers.

Downstream control flow typically selects a DPP instance, scaler path, cursor path, color pipeline stage, or perfmon counter; uses a register address macro from a companion `_d.h` header; then uses the matching `__SHIFT`/`_MASK` macros from this file to compose or extract bitfields. Hardware sequencing, such as programming scaler coefficients, updating color LUT RAMs, polling memory-power state, reading perfmon counters, or enabling CRC capture, is not expressed in this chunk.

The only visible preprocessor organization is comment-delimited address blocks and register names. The include guard and surrounding preprocessor structure are outside the requested line range.

## State And Data Effects

The chunk directly stores no state and mutates nothing at compile time beyond defining macros. Its constants describe hardware state that other code can read or write:

- Cursor state: framebuffer address, dimensions, screen position, stereo offsets, cursor memory power state, and latency perfmon selection.
- Perfmon state: selected events, counting modes, active/idle state bits, interrupt status/ack bits, and counter value readback.
- DPP top state: clock gates, soft reset, CRC capture configuration/readback, and host read routing.
- CNVC state: pixel format conversion, alpha handling, denormalization, keying, cursor conversion, and cursor color values.
- DSCL state: scaler coefficient RAM contents, mode/bank selection, tap/ratio/init programming, recout/MPC geometry, line-buffer/output-buffer modes, and DSCL memory power state.
- CM state: color matrices, degamma/regamma LUT programming, transfer-function region tables, gamut remap/output CSC, clamp/denorm controls, CM output format/mode controls, memory power, and debug data.

Because these are untyped integer macros, invalid field combinations are not rejected here. Correctness depends on downstream code using the right field for the right register and respecting DCN 1.0 hardware programming order.

## Dependencies

- Companion register-address definitions are required for actual MMIO access. This `_sh_mask.h` file only provides shifts and masks.
- The AMD display code depends on the generated naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Macros such as `TF_SF`/`IPP_SF` construct field tables by token pasting against these names.
- Instance suffixes are significant. `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, and `CM0` define instance 0 fields; `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, and `CM1` mirror the same pipeline for instance 1. Callers rely on address tables to pair these fields with the matching instance.
- The visible address block comments identify generated hardware blocks: `dce_dc_dcbubp3...dc_perfmon`, `dce_dc_dpp0...`, and `dce_dc_dpp1...`. Those block names tie the macro surface to DCN display hardware, not to Linux software modules.
- Field semantics beyond names, bit positions, and masks depend on AMD hardware documentation or the register database that generated this file. This chunk alone does not define enumerated meanings for mode values.

## Risks And Invariants

- The chunk begins mid-register: the first visible lines are the final masks for `CURSOR3_CURSOR_CONTROL`; the corresponding shifts and earlier masks are before line 12477. A merged report should avoid treating cursor control as fully covered here.
- The chunk ends mid-register family. It includes `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B` but stops before the rest of CM1 DGAM RAMB slope/end/region fields and later CM1 RGAM/output/debug fields.
- Shift/mask pairs must stay consistent. A bad shift with a correct mask, or vice versa, compiles cleanly but causes incorrect MMIO bitfield writes.
- Instance 0 and instance 1 families should remain structurally parallel where hardware supports it. Divergence between `DSCL0` and `DSCL1`, or between `CM0` and `CM1`, may be real hardware variation but should be treated cautiously unless confirmed by generated source data.
- LUT and coefficient RAM fields are sequencing-sensitive downstream. Index/data/write-enable fields for IGAM, DGAM, RGAM, and DSCL coefficient RAM can corrupt color/scaler state if call sites use the right masks in the wrong order.
- Memory power fields have force/disable/state bits. Incorrect use can leave DSCL, cursor, or CM RAM unavailable when later programming expects it to be powered.
- Perfmon interrupt status and acknowledge fields share registers with readback/counter metadata. Misusing masks can either fail to clear interrupts or clear the wrong status bit.
- `0xFFFFFFFFL` masks and high-bit masks use `L` suffixes. On host build environments where `long` width differs, macro arithmetic should still be handled through the kernel's established register helpers; ad hoc signed arithmetic would be risky.
- The file is generated; manual edits are high risk because downstream token-pasting macros offer little type safety and may fail only at compile time or, worse, at hardware runtime.

## Unresolved Cross-Chunk References

- Lines before 12477 define the start of `CURSOR3_CURSOR_CONTROL`, including its shift constants and earlier field masks.
- The address macros for all registers in this chunk are in companion generated address headers, outside this requested slice.
- The include guard, file banner, generation metadata, and earlier DCN register families are outside this range.
- DPP0/DPP1 register-address tables and field-table users such as `dcn10_dpp.h`, `dcn10_ipp.h`, and related source files determine which subset of these fields is actually programmed in each display path.
- Enumerated values for fields such as `DSCL_MODE`, pixel formats, LUT modes, CSC modes, coefficient RAM selection, and memory power states are not defined in this chunk.
- The continuation of CM1 after `CM1_CM_DGAM_RAMB_SLOPE_CNTL_B` is in a later chunk and is needed to describe the full DPP1 color-management field surface.


### chunk_02c4b75e91df_0007 lines 15008-17522

# Chunk Research: chunk_02c4b75e91df_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 15008-17522

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains only preprocessor constants, grouped by register comments and `addressBlock` comments. There are no functions, structs, enums, conditionals, or runtime statements in this range. The macros encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for Display Pipe Processor and color-management registers for DPP instances 1, 2, and the beginning of DPP instance 3.

The chunk starts mid-register at `CM1_CM_DGAM_RAMB_START_CNTL_R` with mask macros whose matching shift macros are in an earlier chunk. It ends mid-register at `DSCL3_SCL_BLACK_OFFSET` after two shift macros, with the corresponding masks in the next chunk.

## APIs And Exports

The exported surface is a set of C preprocessor symbols intended for register access helpers elsewhere in the AMDGPU DC code. Naming follows:

- `<REGISTER>__<FIELD>__SHIFT` for a field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk covers these major groups:

- `CM1_*` color-management macros, continuing DPP1 color-management output/gamma state. This includes degamma RAM B region/end/slope macros, regamma control/LUT/RAM A/RAM B region macros, HDR multiplier, range clamp, denorm, CMOUT, random seed, and CM memory power control/status fields.
- `DC_PERFMON13_*` performance monitor counter, threshold, state, interrupt/status/ack, and read-value macros for DPP1 perf monitor instance 13.
- `DPP_TOP2_*`, `CNVC_CFG2_*`, `CNVC_CUR2_*`, `DSCL2_*`, and `CM2_*` macros for DPP2 top control, converter config, cursor color controls, scaler/line-buffer/output-buffer controls, and color-management blocks.
- `DC_PERFMON14_*` macros for DPP2 perf monitor instance 14.
- `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, and the beginning of `DSCL3_*` macros for DPP3.

Representative register families and exported fields include:

- DPP top: clock enable/gating, rate control, soft reset, CRC value/control, and host read rate.
- CNVC config: surface pixel format, format expansion/conversion, alpha, bypass, floating-point scale/bias, denormalization, and color-keyer low/high thresholds.
- CNVC cursor: cursor enable, expansion/inversion/mode, update pending, min/max, colors, and cursor FP scale/bias.
- DSCL scaler: coefficient RAM select/data, scaler mode, tap control, boundary/two-tap behavior, manual replication, horizontal/vertical scale ratios and initial phases, overscan, OTG blanking, recout/MPC sizes, line-buffer format and partitioning, memory power control/status, and OBUF control.
- CM color pipeline: matrix coefficients, input gamma LUT read/write/autofill, input/output CSC, gamut remap, bias/scale values, degamma/regamma LUT controls and RAM region maps, HDR multiplier, range clamps, denorm, CMOUT controls, random seeds, and memory power control/status.
- DC perfmon: counter selector, enable/clear/control fields, threshold and interrupt mode fields, test debug index, counter state for eight counters, high/low compare values, status/ack bits, and high/low readback fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

- Macros are grouped under comments naming registers.
- Register groups are grouped under `addressBlock` comments.
- For each register, shift macros usually precede mask macros.
- Repeated hardware instances use the same field layout with instance-numbered prefixes such as `CM1`, `CM2`, `DPP_TOP2`, `DPP_TOP3`, `DSCL2`, `DSCL3`, `DC_PERFMON13`, and `DC_PERFMON14`.

Runtime control flow is external. Driver code that includes this header can combine these constants with register addresses from related `*_offset.h`/`*_sh_mask.h` headers and access helpers to pack, unpack, read, write, or poll hardware fields.

## State Model

The macros describe hardware state, not software-owned storage. State represented by this chunk includes:

- Gamma LUT configuration and RAM contents for degamma/regamma paths, including RAM A/RAM B region starts, slopes, ends, bases, LUT offsets, and segment counts.
- Color matrix and remap coefficients for input CSC, output CSC, gamut remap, and color output matrices.
- DPP2 and partial DPP3 pipeline control state for clocks, resets, CRC, converter format, cursor format/color, scaler taps/ratios/phases, line-buffer configuration, and memory power gating.
- Perfmon13/perfmon14 counter programming, interrupt status/ack bits, and sampled counter values.

Most values are single-register bitfields. Masks show field width and placement; shifts show how values should be aligned. Several registers pack paired fields, commonly low/high halves at shift `0x0` and `0x10`, or instance-paired region descriptors with LUT offsets and segment counts at `0x0`, `0xc`, `0x10`, and `0x1c`.

## Dependencies

Direct dependencies are implicit include-time dependencies:

- C/C++ preprocessor support for `#define`.
- Consumers must include this header before using the generated macro names.
- Consumers need companion register-address definitions, likely in nearby DCN 1.0 generated headers, because this chunk provides masks and shifts only, not MMIO addresses.
- Consumers need the AMDGPU/DC register access helpers that apply masks and shifts correctly.

There are no local includes or type dependencies in this range. The constants depend on the hardware register specification used to generate `dcn_1_0_sh_mask.h`; correctness cannot be validated from this chunk alone.

## Risks And Fragility

- Boundary incompleteness: line 15008 starts with masks for `CM1_CM_DGAM_RAMB_START_CNTL_R`, while the corresponding register comment and shift macros are outside this chunk. Line 17522 ends before `DSCL3_SCL_BLACK_OFFSET` masks.
- Generated repetition: DPP1/DPP2/DPP3 register layouts are highly repetitive. Copy-generation mistakes in one instance can silently affect only that hardware pipe while looking syntactically valid.
- Mask/shift coupling: consumer code assumes every field mask matches the matching shift. A wrong mask width, missing suffix, or mismatched shift can corrupt adjacent hardware fields.
- Width/sign assumptions: masks use `L` suffix constants, including high-bit masks such as `0x80000000L` and full masks such as `0xFFFFFFFFL`. Consumer code should treat them as unsigned register masks to avoid signedness surprises on platforms where `long` width/sign behavior matters.
- Read/write side effects: status, pending, ack, memory power, and LUT write-enable fields may have hardware side effects. The header does not encode whether a field is read-only, write-one-to-clear, latched, or timing-sensitive.
- Cross-instance assumptions: equivalent-looking fields across `CM1`, `CM2`, `DPP_TOP2`, `DPP_TOP3`, `DSCL2`, and `DSCL3` should not be manually substituted without verifying the matching register address instance.

## Unresolved Cross-Chunk References

- Previous chunk: the start of `CM1_CM_DGAM_RAMB_START_CNTL_R` is outside this range, including its comment and at least the shift macros for `CM_DGAM_RAMB_EXP_REGION_START_R` and `CM_DGAM_RAMB_EXP_REGION_START_SEGMENT_R`.
- Previous chunk: earlier `CM1_CM_DGAM_RAMA_*` definitions precede this slice and provide context for the RAM A/RAM B symmetry continued here.
- Next chunk: `DSCL3_SCL_BLACK_OFFSET` is incomplete in this range; the masks for `SCL_BLACK_OFFSET_RGB_Y` and `SCL_BLACK_OFFSET_CBCR`, plus subsequent DSCL3 registers, are expected after line 17522.
- Whole-file context: include guards, file provenance comments, and companion macro conventions appear outside this chunk.
- External context: actual register offsets, reset values, access policies, and generated-field provenance are not present in this `sh_mask` slice.


### chunk_6cbbfa0a2327_0008 lines 17523-20055

# Chunk Research: chunk_6cbbfa0a2327_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 17523-20055

## Scope

This chunk is a generated-style AMD DCN 1.0 register field header segment. It contains C preprocessor constants for register bit-field shifts and masks only; there are no functions, structs, enums, executable statements, or direct includes in this line range.

The line range starts in the middle of the `DSCL3_SCL_BLACK_OFFSET` register definition, continues through multiple display-controller register blocks, and ends at the `//ABM1_DC_ABM1_HG_RESULT_1` marker before that register's field macros are defined.

## APIs and Defined Surface

The exported surface is the set of `#define` symbols following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for low-level register access helpers that compose, write, read, or decode memory-mapped display hardware registers. This chunk provides field metadata, not register addresses. The corresponding register-address macros must be resolved from adjacent DCN 1.0 address headers or other chunks of this same oversized header family.

Major macro groups in this chunk:

- `DSCL3_*`: tail of display scaler instance 3 masks for update/autocal, external overscan, OTG blanking, recout/MPC sizes, line-buffer format and memory control/status, DSCL memory power, and output-buffer control/power.
- `CM3_*`: color management block for DPP3, including color matrices, input/output color-space conversion, gamut remap, input/degamma/regamma LUT programming, piecewise-linear RAM A/B region controls, range clamp, denorm, CM output controls, random seeds, and CM memory power state.
- `DC_PERFMON15_*`: DPP3 display-decoder performance monitor field masks.
- `MPCC0_*` through `MPCC3_*`: MPC MPCC instance masks for top/bottom selections, OPP id, alpha/blending control, state-machine control, update locks, offsets, background color, stall status, and status readback.
- `MPC_*`, `ADR_*`, and `CUR*_*`: MPC global configuration, clock/reset, CRC, performance event routing, output muxing, stall window, and vertical-update lock set masks for address and cursor update paths.
- `DC_PERFMON16_*`: MPC performance monitor field masks.
- `ABM0_*`: complete visible ABM0 backlight/ambient-light/adaptive-contrast/histogram/luma-statistics field masks through `ABM0_DC_ABM1_BL_MASTER_LOCK`.
- `ABM1_*`: beginning of ABM1 backlight and ABM control masks through the histogram shift-index registers; the chunk stops just before the `ABM1_DC_ABM1_HG_RESULT_1` fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration ordering:

- Register comments precede the macros for that register.
- Most registers define all `__SHIFT` macros first and then all corresponding `_MASK` macros.
- Repeated hardware instances use the same field layout with different prefixes, such as `MPCC0`-`MPCC3`, `ABM0`/`ABM1`, and `DC_PERFMON15`/`DC_PERFMON16`.

Any operational sequencing is implied by register semantics rather than implemented here. Examples visible in field names include update-pending bits, lock bits, frame-start update selection, missed-frame clear bits, memory-power force/status fields, and LUT read/write controls.

## State and Data Model

The represented state is hardware register state encoded into 32-bit bitfields. Common state categories include:

- Geometry and timing: DSCL overscan, OTG blanking, recout start/size, MPC size, MPCC offsets, and MPC mux/output controls.
- Pixel format and buffering: DSCL line-buffer data format, memory partition settings, OBUF behavior, scaler memory power states.
- Color pipeline configuration: CM3 matrix coefficients, LUT indices/data, degamma/regamma RAM regions, gamut remap, range clamp, denorm, and output conversion controls.
- Synchronization and double-buffering: update-pending, update-at-frame-start, register-lock, readback double-buffer value enable, ignore-master-lock, and update-lock selection fields.
- Performance counters: perfmon counter control, state, interrupt/misc control, high/low value readbacks for DC perfmon instances 15 and 16.
- MPC composition state: MPCC blend mode/alpha/multiplied-alpha flags, state-machine controls, stall status, idle/busy status, muxing, CRC source/control, and global soft reset controls.
- ABM/backlight and statistics state: PWM levels, ABM enable/source, ambient/user/current/final/minimum duty-cycle fields, ACE slope/offset thresholds, histogram/luma summary and min/max counters, sampling rate, bin shift flags/indexes, and lock/read-progress bits.

The masks use `L`-suffixed integer constants, frequently covering full 32-bit fields (`0xFFFFFFFFL`) or upper bits such as `0x80000000L`. Consumers should treat these as unsigned register values even though the suffix is signed-long in C syntax on some platforms.

## Dependencies

Visible dependencies are naming and layout contracts rather than C symbol dependencies:

- These macros depend on the corresponding register names existing in address headers, normally with the same register prefix but without field suffixes.
- Register access code elsewhere must pair each `*_MASK` with its matching `*__SHIFT` to extract or encode field values.
- The chunk is part of a larger generated header. Adjacent chunks define incomplete register groups that begin or end inside this line range.
- Hardware-instance naming must match the rest of the DCN 1.0 register map: `DSCL3`, `CM3`, `DC_PERFMON15`, `MPCC0`-`MPCC3`, `MPC`, `DC_PERFMON16`, `ABM0`, and `ABM1`.

Likely consumers include AMDGPU DC register helper macros and per-block resource code that use generated shift/mask headers to program display scaler, color management, MPC, perfmon, and ABM hardware registers.

## Risks and Edge Cases

- Boundary truncation: line 17523 starts after the `DSCL3_SCL_BLACK_OFFSET` comment and likely after its `__SHIFT` definitions. A per-file report must merge this with the previous chunk to avoid treating the register as mask-only.
- Boundary truncation: line 20055 is only the `//ABM1_DC_ABM1_HG_RESULT_1` marker. Its actual field macros are expected in the next chunk.
- Generated macro consistency is critical. A one-bit shift or mask error would silently misprogram display hardware because there is no type checking around these preprocessor constants.
- Repeated blocks invite copy/paste drift. `MPCC0`-`MPCC3`, `ABM0`/`ABM1`, and perfmon 15/16 should remain layout-identical except where hardware intentionally differs.
- Several fields expose synchronization-sensitive hardware state, such as update-pending, register-lock, missed-frame clear, read-progress, and memory-power status bits. Incorrect sequencing by consumers can cause stale reads, missed updates, or frame-boundary races.
- Full-width masks using `0xFFFFFFFFL` and high-bit masks using `0x80000000L` can be problematic if downstream code stores them in signed types or shifts signed values. Register access helpers should use unsigned 32-bit arithmetic.
- Some masks encode status/clear semantics in adjacent fields, for example missed-frame and missed-frame-clear pairs. Consumers need to know whether clear bits are write-one-to-clear or have other hardware-specific behavior from register documentation outside this chunk.

## Unresolved Cross-Chunk References

- The start of `DSCL3_SCL_BLACK_OFFSET` is outside this chunk; its comment and `__SHIFT` definitions should be checked in the previous chunk.
- Earlier DSCL3 scaler/filter/LUT registers likely precede this range and provide context for the DSCL3 tail fields shown here.
- The `CM3` block begins cleanly at line 17667, but related DPP0-DPP2 or DPP4+ CM blocks are outside this chunk and may be needed to confirm instance layout consistency.
- The `ABM1_DC_ABM1_HG_RESULT_1` register begins at line 20055 but has no field definitions in this chunk; the next chunk must cover the ABM1 histogram result macros and any remaining ABM1 registers.
- Register address definitions, reset values, access permissions, and semantic descriptions are not present here. They must be sourced from matching AMD DCN address headers, generated register databases, or driver code that consumes these macros.


### chunk_3d971344ef54_0009 lines 20056-22612

# Chunk Research: chunk_3d971344ef54_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 20056-22612

## Scope

This chunk is part of a generated AMD DCN 1.0 ASIC register shift/mask header. It does not define C functions, structs, or runtime control flow. Its API surface is a large set of preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these macros with register read/modify/write helpers elsewhere in the DRM AMD display driver to pack and extract bitfields for DCN display hardware registers. The chunk contains 1062 shift/mask `#define` lines.

## Register API Groups

### ABM1 histogram result tail

Lines 20056-20129 finish the `ABM1_DC_ABM1_*` register block:

- `ABM1_DC_ABM1_HG_RESULT_1` through `ABM1_DC_ABM1_HG_RESULT_24` each expose one 32-bit field at shift 0 with mask `0xFFFFFFFFL`.
- `ABM1_DC_ABM1_BL_MASTER_LOCK` exposes a single lock bit at bit 31 with mask `0x80000000L`.

This is a cross-chunk continuation from earlier ABM1 histogram-bin definitions. The chunk starts immediately after the `ABM1_DC_ABM1_HG_RESULT_1` comment on line 20055, so the register comment for the first result belongs to the previous chunk.

### OPP formatter instances 0-5

Lines 20132-21129 define six near-identical OPP formatter (`FMT0` through `FMT5`) register groups. Each instance includes masks and shifts for:

- Component clamp lower/upper bounds for R/G/B.
- Dynamic expansion enable and mode.
- Main formatter control fields: stereosync override, spatial dither frame counter, pixel encoding, subsampling mode/order, CB/CR bit-reduction bypass, and double-buffer update pending.
- Bit-depth control fields for truncation, spatial dithering, frame/RGB/high-pass randomization, temporal dithering, temporal reset, and FRC selectors.
- Dither random seeds and per-channel offsets.
- Clamp enable/color format.
- Side-by-side stereo active width.
- `FMT_MAP420_MEMORY_CONTROL` memory power force/disable/state fields for 4:2:0 mapping memory.

The field layout is repeated with the instance prefix changed only by the numeric suffix. This repetition is important: higher-level code can use per-instance register tables while relying on equivalent bit layouts across pipes.

### OPP buffer, pipe, and pipe CRC instances 0-5

Lines 20237-21204 define repeated OPP output buffer and pipe-control blocks for instances 0-5:

- `OPPBUF*_OPPBUF_CONTROL` exposes active width, display segmentation, overlap pixels, pixel repetition, and a double-buffer pending bit.
- `OPPBUF*_OPPBUF_3D_PARAMETERS_0/1` exposes 3D active-space sizes and dummy RGB data.
- `OPP_PIPE*_OPP_PIPE_CONTROL` exposes pipe clock enable/on status and digital bypass.
- `OPP_PIPE_CRC*_OPP_PIPE_CRC_CONTROL` exposes CRC enable, continuous enable, stereo/interlace modes and enables, pixel/source select, and one-shot pending.
- CRC mask and result registers expose 16-bit CRC components split across result words.

The OPP pipe CRC blocks use `OPP_PIPE_CRC0` through `OPP_PIPE_CRC5` prefixes rather than embedding the pipe number after `OPP_PIPE`. This naming must match generated register address macros in adjacent headers.

### OPP top and perfmon

Lines 21206-21355 define shared OPP top/performance-monitor fields:

- `OPP_TOP_CLK_CONTROL` gates OPP clocks, selects a test clock, and reports `OPP_ABM0_CLOCK_ON` / `OPP_ABM1_CLOCK_ON`.
- `DC_PERFMON17_*` defines performance counter control, counter state selectors for counters 0-7, perfmon state, run/stop trigger selectors, interrupt status/ack bits, and high/low counter-value readout fields.

These macros depend on the larger perfmon framework elsewhere in the file and driver. The `17` instance number implies this block is one of many generated DC perfmon instances, so consumers must use matching address definitions from the companion register header.

### ODM input instances 0-5

Lines 21358-21529 define `ODM0` through `ODM5` OPTC input blocks:

- `OPTC_INPUT_GLOBAL_CONTROL` includes soft reset, underflow interrupt enable/type/status, occurred status, and clear bit.
- `OPTC_DATA_SOURCE_SELECT` exposes `OPTC_SRC_SEL`.
- `OPTC_INPUT_CLOCK_CONTROL` exposes clock gate disable, clock enable, and clock-on status.
- `OPTC_INPUT_SPARE_REGISTER` is a full 32-bit spare field.

The six instances share identical bit layouts. Driver code that maps ODM pipes to display controllers can use these masks consistently across instances.

### OTG0 timing generator

Lines 21532-22344 define the complete visible `OTG0` timing-generator mask block. It includes:

- Basic horizontal and vertical timing: totals, blank start/end, sync start/end, sync polarity, and timing-control fields.
- Dynamic vertical-total control: min/max/mid totals, min/max selection, frame timing, vertical-count init, mode, double-buffer enable, and double-buffer pending.
- V-total and vsync nominal interrupt status/clear fields.
- Trigger A/B controls, manual triggers, force-count-now control, flow control, stereo force-next-eye, and AV sync counter.
- Master enable/control, blanking control, pipe abort, interlace control/status, field indication, pixel data readback, scanout status, position, frame count, VF count, HV count, counter control/reset, and manual vsync forcing.
- Stereo status/control, snapshot status/control/position/frame, interrupt control, update lock, double-buffer control, test pattern control/parameters/color, blank/black color registers, vertical interrupt positions and controls, CRC control/windows/results/masks, static screen control, 3D structure control, GSL and global-sync controls/status, master update lock/mode, clock control, vstartup/vupdate/vready parameters, global control registers, manual trigger/flow control, range timing interrupt status, DRR control, request control, and spare register.

This is the densest state surface in the chunk. Although the header has no logic, these masks describe timing-generator state machines that other code drives carefully around vertical blank, double-buffer updates, interrupts, CRC capture, stereo/3D mode, and global sync lock.

### OTG1 timing generator start

Lines 22346-22612 begin the corresponding `OTG1` timing-generator block. The visible portion covers:

- Horizontal/vertical timing totals and sync controls.
- V-total min/max/mid and v-total control.
- V-total and vsync nominal interrupt status.
- V blank and V sync A fields.
- Trigger A/B controls and manual trigger bits.
- Force-count-now control, flow control, stereo force-next-eye, AV sync counter.
- Master enable/control, blank control, pipe abort, interlace control/status, field indication, pixel data readback, live timing status, position/count readbacks, counter control/reset, manual vsync forcing, and the start of vertical sync control.

The line range ends before the complete `OTG1_OTG_VERT_SYNC_CONTROL` definition. The shift for `OTG_AUTO_FORCE_VSYNC_MODE` is present at line 22610, and masks for occurred/clear are present at lines 22611-22612, but the matching `OTG_AUTO_FORCE_VSYNC_MODE_MASK` is outside this chunk on line 22613.

## Control Flow and State

There is no executable control flow in this chunk. The effective control flow is imposed by downstream register programming sequences that include this header:

- Shift macros define where values are packed into 32-bit MMIO registers.
- Mask macros define what bits are updated or extracted.
- Pending/status/clear fields imply write-one-to-clear or status polling patterns in driver code, but those semantics are not implemented here.
- Double-buffer, update-lock, vblank, CRC one-shot, trigger, underflow, and interrupt fields represent hardware state transitions controlled by other DCN modules.

Important hardware state surfaces visible in this chunk include:

- ABM histogram readout and backlight master lock.
- OPP formatter color conversion, dithering, clamping, stereo, memory power, and CRC state.
- OPP and ODM clock/reset/underflow state.
- DC perfmon counter configuration, active state, interrupt status/ack, and readout state.
- OTG scan timing, interrupts, CRC windows/results, stereo/3D, global sync, DRR, update locks, and test-pattern state.

## Dependencies

This header depends on external generated register address headers for the actual MMIO register offsets. The macros here are only field encodings.

Expected consumers include AMD display driver code that uses generated macros through register helper layers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent DCN register-access helpers. Those helpers usually combine a register address macro with the shift/mask names from this file.

The chunk also depends on consistent naming with adjacent generated headers:

- Register address definitions must use matching prefixes such as `FMT0_`, `OPPBUF0_`, `OPP_PIPE_CRC0_`, `ODM0_`, `OTG0_`, and `OTG1_`.
- Earlier chunks define preceding ABM1 histogram fields and likely other HUBP/CNVC/OPP instances.
- Later chunks continue `OTG1` and likely define additional OTG instances and downstream OPTC fields.

## Risks

- Manual edits are high risk. This is generated hardware register data, and a one-bit shift or mask error can corrupt display timing, CRC capture, interrupt handling, clock gating, color formatting, or power state programming.
- The repeated instance layout invites copy/paste drift. `FMT0`-`FMT5`, `OPPBUF0`-`OPPBUF5`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC5`, and `ODM0`-`ODM5` should remain layout-identical unless the hardware spec explicitly differs.
- Status and clear bits share nearby names. Fields such as `*_STATUS`, `*_INT_STATUS`, `*_CLEAR`, `*_ACK`, and `*_PENDING` must not be interchanged by consumers.
- Some full-register masks use `0xFFFFFFFFL`; code must preserve unsigned 32-bit behavior when these constants are used in expressions on different host ABIs.
- The chunk boundary splits a register definition at `OTG1_OTG_VERT_SYNC_CONTROL`, so any generated validation that operates per chunk must account for macros completed in the next chunk.
- The header names include hardware spelling as generated, including unusual forms like `OPP_PIPE_CRC*_...`; changing names for style would break consumers.

## Unresolved Cross-Chunk References

- The first visible macro, `ABM1_DC_ABM1_HG_RESULT_1__...`, belongs to a register comment on line 20055, just before this chunk. Earlier ABM1 histogram bin and configuration context is outside this range.
- `OTG1_OTG_VERT_SYNC_CONTROL__OTG_AUTO_FORCE_VSYNC_MODE_MASK` is immediately after the chunk on line 22613. This chunk has the shift but not the corresponding mask.
- `OTG1_OTG_STEREO_STATUS` and the rest of the `OTG1` register block begin after line 22613 and must be covered by the next chunk.
- The companion register address macros and the driver code that reads/writes these masks are outside this file chunk, so exact call sites and sequencing rules must be resolved from other source files.


### chunk_62f271b5469d_0010 lines 22613-25084

# Chunk Research: chunk_62f271b5469d_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 22613-25084

## Scope

This chunk is a generated-style C preprocessor register-field table for AMD DCN 1.0 display timing generator blocks. It contains `#define` constants for field shifts and bit masks, not executable functions or types. The visible API surface is the macro namespace used by lower-level AMDGPU/DC display code to pack, unpack, set, clear, and poll hardware register fields.

The chunk starts in the middle of `OTG1_OTG_VERT_SYNC_CONTROL`: line 22613 defines only `OTG1_OTG_VERT_SYNC_CONTROL__OTG_AUTO_FORCE_VSYNC_MODE_MASK`, while the related `__SHIFT` macros and earlier masks are in the previous chunk. It then covers the tail of the `OTG1` block, complete `OTG2` and `OTG3` mask/shift blocks, and the beginning of `OTG4`, ending inside `OTG4_OTG_STEREO_CONTROL`.

## API Surface

The exported macros follow the pattern:

- `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT`
- `<INSTANCE>_<REGISTER>__<FIELD>_MASK`

The chunk contains 2140 `#define` entries. The instance prefixes visible here are `OTG1`, `OTG2`, `OTG3`, and `OTG4`; the source comments also identify address blocks for `dce_dc_optc_otg2_dispdec`, `dce_dc_optc_otg3_dispdec`, and `dce_dc_optc_otg4_dispdec`.

Major register groups covered:

- Timing geometry: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Trigger and flow control: `TRIGA_CNTL`, `TRIGB_CNTL`, manual trigger registers, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- OTG enable/status/counting: `CONTROL`, `MASTER_EN`, `BLANK_CONTROL`, `PIPE_ABORT_CONTROL`, `INTERLACE_CONTROL`, `INTERLACE_STATUS`, `FIELD_INDICATION_CONTROL`, pixel readback, status position/frame/count registers, count reset, and vertical sync force control.
- Stereo and 3D fields: `STEREO_FORCE_NEXT_EYE`, `STEREO_STATUS`, `STEREO_CONTROL`, and `3D_STRUCTURE_CONTROL`.
- Snapshot and interrupt fields: `SNAPSHOT_STATUS`, `SNAPSHOT_CONTROL`, `SNAPSHOT_POSITION`, `SNAPSHOT_FRAME`, `INTERRUPT_CONTROL`, `VERTICAL_INTERRUPT0/1/2_*`, `V_TOTAL_INT_STATUS`, `VSYNC_NOM_INT_STATUS`, `RANGE_TIMING_INT_STATUS`, and `GLOBAL_SYNC_STATUS`.
- Update, lock, and synchronization: `UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `MASTER_UPDATE_MODE`, `GLOBAL_CONTROL0..3`, `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `VUPDATE_KEEPOUT`, `GSL_CONTROL`, `GSL_WINDOW_X/Y`, and `GSL_VSYNC_GAP`.
- Test, color, CRC, and static screen support: test pattern controls/parameters/color, blank and black data color registers, CRC control/window/data/signature mask registers, and static-screen interrupt/status/override fields.
- DRR and spare fields: `DRR_CONTROL`, `REQUEST_CONTROL`, and `SPARE_REGISTER` appear for the completed OTG instance blocks.

## Control Flow

There is no C control flow in this chunk. Runtime behavior is implicit in how clients use these macros with AMD register access helpers:

- Writers combine a value with the matching `__SHIFT` and `MASK` to update a specific bit field in a memory-mapped hardware register.
- Readers mask and shift register values to derive hardware state such as current blanking, frame count, CRC data, update pending bits, interrupt status, stereo eye state, or clock/busy state.
- Clear/acknowledge fields such as `*_CLEAR`, `*_ACK`, and `*_EVENT_CLEAR` imply write-to-clear or write-to-ack hardware actions, but the exact semantics are defined by the DCN register programming model and caller code outside this header.
- Update-lock and double-buffer fields imply sequencing constraints: caller code can lock updates, stage timing or 3D/blanking changes, poll pending/status bits, and release or force updates at synchronized positions.

## State

The macros describe hardware register state, not software-owned state. Visible state categories include:

- Timing counters and geometry, including horizontal/vertical totals, blanking windows, sync windows, nominal vertical position, frame count, vertical field count, and combined HV count.
- Interrupt/event state with enable, mask, type, occurred, pending, status, clear, and ack bits.
- Synchronization state for VSTARTUP, VUPDATE, VREADY, global sync lock, global swap lock windows, and master update locks.
- Display output state such as master enable, current blank state, interlace field state, stereo current eye, stereo sync output, static screen status, and clock/reset/busy state.
- Diagnostic state for CRC windows/data/signatures, pixel readback, test patterns, snapshots, and spare registers.

## Dependencies

This chunk depends on surrounding generated register metadata:

- Register address macros are not present here; callers need companion offset/address headers to pair these field masks with actual register addresses.
- Include guards, file-level naming conventions, and earlier/later instance sections live outside this chunk.
- Downstream AMD DC/DM register helpers likely expect the exact macro spelling and suffix conventions. The visible macros are data definitions consumed by preprocessor metaprogramming and register-field helper macros rather than by direct function calls.

## Risks

- The chunk boundaries split logical registers. `OTG1_OTG_VERT_SYNC_CONTROL` begins before this chunk, and `OTG4_OTG_STEREO_CONTROL` continues after it. Any per-chunk consumer must merge adjacent chunks before treating these register definitions as complete.
- The data is highly repetitive across OTG instances. Manual edits are risky because a one-bit mask or shift mismatch across `OTG2`, `OTG3`, and `OTG4` would be hard to notice in review and could corrupt hardware programming.
- Field names are part of a generated ABI-like interface for driver code. Renaming or normalizing apparent typos such as `OCCURED` in `*_EVENT_OCCURED*` would break existing references if callers use the generated spelling.
- Several masks cover high bits, including `0x80000000L` and full-width `0xFFFFFFFFL`. Callers must use unsigned-width-safe register operations to avoid signed overflow or sign-extension surprises in intermediate expressions.
- Some fields have action semantics suggested by names (`CLEAR`, `ACK`, `RESET`, `SOFT_RESET`, `PIPE_ABORT`, `FORCE_*`). Incorrect read-modify-write behavior in callers can accidentally clear latched events or trigger hardware actions.

## Unresolved Cross-Chunk References

- Lines before 22613 contain the earlier `OTG1_OTG_VERT_SYNC_CONTROL` fields needed to complete the register started before this chunk.
- Lines after 25084 contain the remaining `OTG4_OTG_STEREO_CONTROL` fields, including at least the final stereo enable mask, and likely continue the rest of the `OTG4` register family.
- Whole-file synthesis should compare the repeated OTG instance layouts against adjacent chunks to confirm whether `OTG1`, `OTG2`, `OTG3`, and `OTG4` are intentionally identical or whether instance-specific omissions are caused only by chunk boundaries.
- Register address definitions and consumers are outside this file chunk; the final merged report should connect these masks to the companion DCN 1.0 address headers and the AMD display register access call sites.


### chunk_722e883cddba_0011 lines 25085-27524

# Chunk Research: chunk_722e883cddba_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`, lines 25085-27524.

## Scope

This chunk is a generated-style AMD DCN 1.0 register bitfield header segment. It contains C preprocessor constants only: `*_SHIFT` values and `*_MASK` values for hardware register fields. There are no functions, structs, enums, executable statements, or local data definitions in this line range.

The chunk begins mid-register at `OTG4_OTG_STEREO_CONTROL__OTG_STEREO_EN_MASK`, so the matching register comment and shift definitions are outside this chunk. It ends mid-register at `DIO_CLK_CNTL__DISPCLK_G_DIGF_GATE_DIS_MASK`, so the remaining `DIO_CLK_CNTL` mask definitions continue outside this chunk.

## APIs And Register Surface

The API surface is the set of preprocessor symbols consumed by AMD display register access code. Each symbol follows the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the bit mask.

Visible register groups include:

- Tail of `OTG4_OTG_STEREO_CONTROL`.
- `OTG4` timing generator and output timing generator controls: snapshot status/control/position/frame, interrupt control, update lock, double-buffer control, test pattern setup, master enable, blank/black colors, vertical interrupt positions and controls, CRC controls/windows/data/signature masks, static screen control, 3D structure control, GSL vsync gap, master update mode, clock control, vstartup/vupdate/vready parameters, global sync status, master update lock, GSL control/window registers, vupdate keepout, global controls, manual trigger/flow control, range timing interrupt status, DRR control, request control, spare register.
- Full `OTG5` output timing generator block, starting at address block `dce_dc_optc_otg5_dispdec`, including horizontal/vertical timing, trigger A/B, force count, flow, stereo, snapshot, interrupts, double buffering, test patterns, colors, vertical interrupts, CRC, static screen, GSL, global sync, DRR, and spare controls.
- OPTC miscellaneous block `dce_dc_optc_optc_misc_dispdec`: `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, and `OPTC_MISC_SPARE_REGISTER`.
- OPTC perfmon block `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON18_*` counter, state, control, compare/int, and value registers.
- DIO DAC block `dce_dc_dio_dac_dispdec`: DAC enable/source, CRC, sync tristate, stereosync, autodetect controls/status/interrupts, forced output/data, powerdown/control/comparator/power/fifo/DFT registers.
- DIO I2C/DDC block `dce_dc_dio_dout_i2c_dispdec`: `DC_I2C_CONTROL`, arbitration, interrupt control, software status, DDC1-DDC6/VGA hardware status, speed/setup, transaction slots, data, EDID detect, and read-request interrupt.
- Generic I2C block `dce_dc_dio_generic_i2c_dispdec`: generic control, interrupt, status, speed, setup, transaction, data, and pin selection registers.
- DIO misc block `dce_dc_dio_dio_misc_dispdec`: scratch registers, `DCE_VCE_CONTROL`, DIO memory power status/control, memory power control 2, and the start of `DIO_CLK_CNTL`.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is indirect: driver code elsewhere includes this header and uses these constants to compose register reads/writes. The apparent hardware flow encoded by the field names is:

- OTG4/OTG5 setup and synchronization fields coordinate timing updates, vertical interrupts, global swap lock, dynamic refresh rate, snapshot capture, CRC capture, stereo/3D state, static screen detection, and test pattern generation.
- DAC fields encode analog output enablement, source selection, CRC/autodetect behavior, forced output values, comparator state, power state, and FIFO status.
- DC I2C and generic I2C fields encode transaction start/reset/selection, arbitration and interrupt state, hardware DDC status, EDID detection timing, transaction descriptors, FIFO/data index access, speed/prescale setup, and pin muxing.
- DIO misc fields encode scratch storage, VCE audio stream select, memory light-sleep/power state controls, and clock gate controls.

## State

This header does not allocate state. It names hardware state packed into memory-mapped registers:

- Boolean control/status bits such as enable, reset, pending, interrupt, clear, mask, acknowledge, done, timeout, NACK, power disable, and clock gate disable fields.
- Multi-bit selectors such as source select, DDC select, CRC select, field mode, trigger select, global sync source, memory power force/state, speed prescale, and transaction count fields.
- Counter/window/value fields such as frame counts, vertical/horizontal positions, CRC data, perfmon values, I2C byte counts, EDID retry counts, and timing windows.
- Full-width scratch fields in `DIO_SCRATCH0` through `DIO_SCRATCH7`.

Several fields describe write-one style or latch-clearing interactions by name (`*_CLEAR`, `*_ACK`, `*_RESET`, `*_SEND_RESET`, `*_SW_STATUS_RESET`, `*_MANUAL_TRIGGER`), but this chunk does not define access semantics beyond bit positions and masks.

## Dependencies

This file depends only on the C preprocessor and the surrounding AMD register-definition convention. The constants are expected to align with:

- Register address definitions in companion `*_offset.h` files.
- Register field lists or accessor tables in AMD display code that combine register address, mask, and shift symbols.
- Hardware documentation for DCN 1.0 OPTC/OTG, DIO, DAC, I2C, and perfmon blocks.

The chunk itself includes no header guards or includes; those are outside the requested range.

## Risks

- Because these are hardware bit definitions, an incorrect mask or shift can silently write the wrong hardware field. The highest-risk areas are dense multi-purpose registers such as `OTG4_OTG_INTERRUPT_CONTROL`, `OTG4/OTG5_OTG_GLOBAL_SYNC_STATUS`, `DC_I2C_INTERRUPT_CONTROL`, `DC_I2C_READ_REQUEST_INTERRUPT`, `DIO_MEM_PWR_CTRL`, and `DIO_CLK_CNTL`.
- The chunk starts and ends inside logical register definitions. Any consumer trying to reason from this chunk alone will miss `OTG4_OTG_STEREO_CONTROL` context before line 25085 and the remainder of `DIO_CLK_CNTL` after line 27524.
- Many groups are replicated across OTG4 and OTG5. Manual edits would be prone to copy/paste skew between instances; this file appears generated and should be regenerated from the authoritative register database rather than hand-edited.
- Some fields expose interrupt clear/ack/mask/type bits and I2C transaction control bits. Misuse by callers can cause stuck interrupts, missed DDC/EDID events, bus timeouts, or unintended transaction aborts.
- Memory power and clock gating fields in the DIO misc block affect shared display output resources; incorrect programming can cause link bring-up failures or power-management regressions.

## Unresolved Cross-Chunk References

- `OTG4_OTG_STEREO_CONTROL`: line 25085 contains only `OTG_STEREO_EN_MASK`; the corresponding register heading and other stereo-control fields are in the previous chunk.
- `OTG4` timing basics before snapshot/status controls are not visible here. Earlier OTG4 horizontal/vertical timing, trigger, stereo status, and base status fields likely precede this chunk.
- `DIO_CLK_CNTL`: lines 27503-27524 include shifts and masks through `DISPCLK_G_DIGF_GATE_DIS_MASK`; the expected `DISPCLK_G_DIGG_GATE_DIS_MASK` and any following fields are outside the chunk.
- Consumer code that maps these masks to register offsets is outside this chunk; this chunk alone cannot confirm which ASIC register addresses pair with each mask/shift symbol.


### chunk_e2c76546ecc7_0012 lines 27525-29892

# Chunk Research: chunk_e2c76546ecc7_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 27525-29892

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains only preprocessor `#define` constants and address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice starts in the DIO global register section immediately after the last `DIO_CLK_CNTL` mask, then covers:

- DIO global power, stereo sync, reset, memory power status, clock gating, HDMI RX status timer, PSP interrupt, and generic interrupt fields.
- HPD0 through HPD5 hot-plug-detect register fields.
- DC_PERFMON19 performance counter and performance monitor fields.
- DP_AUX0 through DP_AUX4 complete AUX channel field sets.
- DP_AUX5 field sets through the start of `DP_AUX5_AUX_GTC_SYNC_STATUS`; the chunk ends after the first three shift definitions for that register, before its remaining shift and mask definitions.

## APIs And Exports

This chunk exports C preprocessor symbols for hardware register field positions and masks. The public surface is macro-only and follows the generated naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

No symbols have linkage, storage duration, type checking, or namespace scoping beyond normal preprocessor behavior. Consumers include AMD display code that builds register-field tables with macros such as `AUX_SF(...)` and `LE_SF(...)`; for example, DCN AUX and link-encoder headers refer to `DP_AUX0_AUX_CONTROL`, `DP_AUX0_AUX_SW_STATUS`, `DP_AUX0_AUX_SW_DATA`, `DP_AUX0_AUX_INTERRUPT_CONTROL`, and `HPD0_DC_HPD_CONTROL` field names that are defined in this slice.

## Register Groups

The DIO global section defines bit fields for coarse block management:

- `DIO_POWER_MANAGEMENT_CNTL`: reset assertion and all-busy-off status/control bits.
- `DIO_STEREOSYNC_SEL`: generic stereo sync source selection fields.
- `DIO_SOFT_RESET` and `DIG_SOFT_RESET`: reset bits for DACA/audio/SPDIF/DB clock/DVO and DIG A-G front-end/back-end blocks.
- `DIO_MEM_PWR_STATUS1`: AFMT0-AFMT5 memory power state bits.
- `DIO_CLK_CNTL2` and `DIO_CLK_CNTL3`: DIO test clock selection plus SOCCLK/SYMCLK clock gate disable bits for AFMT and TMDS paths.
- HDMI RX status timer, PSP interrupt status/clear, and generic interrupt message/clear fields.

The HPD sections are repeated for `HPD0` through `HPD5`. Each HPD instance defines identical field layout for:

- `DC_HPD_INT_STATUS`: interrupt status, live/delayed sense, RX interrupt status, and connect/disconnect filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt ack, polarity, enable, RX ack, and RX enable.
- `DC_HPD_CONTROL`: connection timer, RX interrupt timer, and HPD enable.
- `DC_HPD_FAST_TRAIN_CNTL`: fast-training connect delays and enable bits.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect interrupt filter delays.

The `DC_PERFMON19` section defines a single DIO display performance monitor block. It covers counter event selection, counted-value selection, increment/run/restart/interrupt controls, eight counter state fields, performance monitor state and repeat count, counter-off interrupt status/ack bits, clock/run-enable selection, and low/high counter value fields.

The DP AUX sections are repeated for `DP_AUX0` through `DP_AUX5`, with `DP_AUX5` incomplete at the line-range boundary. Each complete AUX instance covers:

- `AUX_CONTROL`: enable, reset, reset-done, LS read/update, HPD-disconnect handling, mode detection, HPD select, impedance calibration request, test/deglitch, and spare bits.
- `AUX_SW_CONTROL`: software transaction trigger, LS read trigger, start delay, and write byte count.
- `AUX_ARB_CONTROL`: arbitration priority, register access status, queued-go controls, software/DMCU request and done bits. Some request and pending aliases intentionally share the same shift and mask.
- `AUX_INTERRUPT_CONTROL`: SW done, LS done, GTC sync lock done, and GTC sync error interrupt/ack/mask bits.
- `AUX_SW_STATUS`, `AUX_LS_STATUS`, and `AUX_GTC_SYNC_STATUS`: done/request flags, timeout state, timeout/overflow/HPD-disconnect and protocol receive error indicators, reply byte count, and channel-specific status bits such as arbitration status, CP IRQ, LS updated/ack, GTC NACK, and GTC master request.
- `AUX_SW_DATA` and `AUX_LS_DATA`: byte data, index, read/write, and autoincrement controls.
- AUX DPHY TX/RX reference, control, and status fields for timing, receive windows, precharge, phase detection, timeout, thresholds, and measured half-symbol periods.
- `AUX_GTC_SYNC_ERROR_CONTROL` and `AUX_GTC_SYNC_CONTROLLER_STATUS`: thresholds, lock acquisition timeout/retry controls, lock/error status, ack bits, and controller state.

## Control Flow

There is no local control flow. Runtime behavior is created by consumers that use these constants to pack and unpack MMIO register fields:

1. A caller selects a DCN/DCE register address and field metadata table.
2. The relevant `__SHIFT` and `_MASK` constants are compiled into register-field descriptors or used directly in bit operations.
3. Driver code reads or writes an MMIO register, masks the target bits, shifts values into or out of the field, and then polls or acknowledges status when required.

The most visible downstream flows implied by this chunk are HPD interrupt handling, AUX software transactions, AUX arbitration between software and DMCU, link-service status reads, GTC sync lock/error interrupt handling, DIO reset/clock/power management, and DC performance counter programming.

## State

This chunk itself stores no runtime state. It describes hardware-backed state that lives in DCN MMIO registers.

Important state modeled by the macros includes:

- Sticky or transient interrupt status and acknowledge bits for HPD, AUX, GTC sync, PSP, generic DIO interrupts, and performance counters.
- Enable/reset fields that change whether hardware blocks are active, held in reset, or clock gated.
- Timer, delay, threshold, byte count, index, and reply-count fields that determine transaction timing and data interpretation.
- Read-only or status-like fields such as `AUX_RESET_DONE`, HPD sense, AUX done/request, DPHY active/state, LS updated, and performance monitor active/counter state.
- Aliased AUX arbitration fields where "use request" and "pending request" share identical masks, so access direction and hardware semantics must come from the register specification and consuming code rather than the macro names alone.

## Dependencies

Direct dependencies are the paired address header and generated register tables that supply the corresponding register address macros. The shift/mask header is not sufficient by itself; consumers need the `mm...` register addresses and the display register accessor framework.

Driver dependencies visible from nearby AMD display code include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`, whose AUX field-list macros consume the DP_AUX0 field names from this slice.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h`, whose link encoder field lists consume DP_AUX0 and HPD0 field names from this slice.
- IRQ service code that references HPD interrupt status/control definitions, although some HPD masks are also locally duplicated there.

Hardware dependencies include DCN 1.0 DIO, HPD, DC_PERFMON, and DP AUX register layout compatibility. These constants are only correct for ASIC/register blocks matching this generated header.

## Risks

- **Generated-header integrity:** A wrong shift or mask silently corrupts MMIO field operations and can manifest as bad HPD detection, broken AUX/I2C-over-AUX transactions, failed link training, incorrect interrupt acknowledgement, or misleading performance counters.
- **Boundary incompleteness:** The chunk ends inside `DP_AUX5_AUX_GTC_SYNC_STATUS`. Research or regeneration must include the next chunk to document the remaining DP_AUX5 status fields and masks.
- **Instance repetition drift:** HPD0-HPD5 and AUX0-AUX5 mostly repeat the same field layout with different prefixes. A single divergent generated macro would be easy to miss in manual review and could break only one connector/AUX channel.
- **Ack/status semantics:** Many fields are status, ack, mask, or enable bits. The macros do not encode whether a field is read-only, write-one-to-clear, write-one-to-ack, sticky, or self-clearing; incorrect consumers can lose interrupts or poll stale state.
- **Alias ambiguity:** AUX arbitration request and pending-request names share the same bit position and mask. Generic code that treats every macro name as an independent field can double-count or misunderstand these aliases.
- **Preprocessor namespace collision:** All definitions are unscoped global macros. Including multiple ASIC generations with incompatible names in one translation unit would require careful include ordering and guard discipline.
- **Literal width assumptions:** Masks use `L` suffixes, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should use unsigned 32-bit register operations to avoid signed-long surprises on unusual build targets.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the `DIO_CLK_CNTL` register field set; this chunk starts with only `DIO_CLK_CNTL__DISPCLK_G_DIGG_GATE_DIS_MASK`.
- The following chunk is needed for the rest of `DP_AUX5_AUX_GTC_SYNC_STATUS`, the closing of the DP_AUX5 block, and the next `dce_dc_dio_dp_aux6_dispdec` address block.
- The paired DCN 1.0 register address header is outside this slice and is required to map these field masks to MMIO offsets.
- The generated-header provenance and any script/source database that produced these values are not visible in this chunk.
- Full behavior of HPD IRQ handling, AUX transaction sequencing, DIO power/reset sequencing, and performance monitor programming is implemented in other driver files; this chunk only exposes the bit layout used by those flows.


### chunk_c5b9dc741e9b_0013 lines 29893-32319

# Chunk Research: chunk_c5b9dc741e9b_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

Line range: 29893-32319

## Scope

This chunk is a generated-style register bitfield header segment for AMD DCN 1.0 display hardware. It contains only preprocessor constants: `#define` entries for field `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, storage definitions, inline helpers, or executable statements in this line range.

Within the requested range, there are 2165 `#define` lines: 1085 shift-like macros and 1080 mask-like macros. The small mismatch is because the chunk starts and ends in the middle of register definitions, so some matching mask or shift counterparts are outside this slice.

## API Surface

The API exposed by this chunk is the macro namespace used by AMDGPU display code to address register fields through generic register helpers and generated register tables. Each macro follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually with an `L` suffix.
- Fields whose hardware name already ends in `MASK` produce names such as `...__AUX_SW_DONE_MASK_MASK` and shift names such as `...__AUX_SW_DONE_MASK__SHIFT`.

Major register groups visible in this chunk:

- `DP_AUX5_AUX_GTC_SYNC_STATUS` tail fields at lines 29893-29927.
- Full `DP_AUX6_*` AUX-channel block at lines 29930-30232, including software AUX transactions, link-service reads, arbitration, interrupts, PHY TX/RX control/status, and GTC sync status/error fields.
- `DIG0_*` encoder block at lines 30234-31022, covering digital front end, HDMI packet/status/control fields, audio formatter fields, TMDS fields, lane enable, and generic infoframe/VBI packet update controls.
- `DP0_*` DisplayPort block at lines 31023-31590, covering DP link, pixel format, MSA, stream control, PHY training/scrambling/CRC, secondary-data packets, MST/MSE/MSO controls, DSC control, and DB/update controls.
- `DIG1_*` encoder block at lines 31591-32319, mirroring the DIG0 HDMI/AFMT/TMDS/front-end/back-end macro set through the beginning of `DIG1_AFMT_VBI_PACKET_CONTROL1`.

Representative register-field areas:

- AUX6 control state: `AUX_EN`, `AUX_RESET`, `AUX_RESET_DONE`, HPD selection, low-speed read, deglitch, and mode-detect fields.
- AUX6 transaction state: `AUX_SW_GO`, write byte count, start delay, SW/LS done/request status, timeout states, overflow, HPD disconnect, invalid start/stop/sync, reply byte count, and arbitration status.
- AUX6 ownership/arbitration state: SW and DMCU request/done bits, including aliases where `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask.
- HDMI/DIG audio-video packet state for DIG0/DIG1: HDMI enable/status, audio packet enable, ACR packet controls and status, VBI/infoframe/generic packet controls, guard-band and deep-color control, AFMT audio packet controls, ISRC/MPEG/generic payload words, IEC 60958 channel-status words, ramp/test/audio CRC controls, and AFMT clock state.
- DP0 stream/link state: link enable, link training pattern, lane count, enhanced framing, stream enable, DP pixel encoding/component depth, MSA timing and misc fields, VBID fields, DP SEC/GSP packet controls, MST MSE allocation slots, MST status, MSO controls, and DSC enable.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time expansion:

1. Driver C files include `dcn_1_0_offset.h` and this `dcn_1_0_sh_mask.h`.
2. Register table macros in DCN/DCE display code combine register offsets with the shift/mask constants from this file.
3. Generic helpers such as register read/modify/write code use the shift/mask constants to pack, unpack, set, poll, or clear hardware fields.

Because the constants are purely declarative, any behavioral effect is downstream in consumers that write or read the named hardware registers.

## State Model

The chunk describes hardware state rather than C state. Notable state categories include:

- AUX transaction state: software/low-speed request and done bits, reply byte counts, timeout/error indicators, HPD disconnect status, GTC sync lock/error status, and PHY TX/RX calibration/status fields.
- AUX ownership state: arbitration priority, queued request suppression, and SW/DMCU use/done register ownership bits.
- HDMI and AFMT packet state: packet enable/update/pending bits, generic packet conflict/lock fields, audio infoframe/MPEG/ISRC payload bytes, ACR N/CTS values and readbacks, and audio CRC/ramp/test controls.
- DIG/TMDS encoder state: front-end source selection, digital mode, output enable/status, CRC controls/results, FIFO overflow/underflow, TMDS control character generation, DC balancer, lane enables, and back-end enable/symclk state.
- DisplayPort stream state: DP link and PHY configuration, stream timing, MSA/VBID fields, training/scrambling/CRC status, secondary-data packet controls, MST/MSE/MSO allocation and status, DSC control, and double-buffer update controls.

Many fields are write-one-to-clear or update-trigger style by naming convention, such as `*_ACK`, `*_CLEAR`, `*_UPDATE`, `*_FRAME_UPDATE`, and `*_IMMEDIATE_UPDATE`; the header only supplies bit positions and masks, so exact side effects must be confirmed in consuming code or hardware docs.

## Dependencies

Direct dependencies are preprocessor-level:

- Consumers must include this header with the matching `dcn_1_0_offset.h` register-address header. The shift/mask macros are useful only when paired with the corresponding `mm...` address macros.
- The macro names are part of the generated AMD ASIC register contract; code generally depends on exact spelling, including duplicated/generated forms such as `_MASK_MASK`.
- Include users visible elsewhere in the repository include DCN 1.0 IRQ, GPIO translation/factory, and resource setup code under `sources/linux/drivers/gpu/drm/amd/display/dc/...`. These files include both `dcn/dcn_1_0_offset.h` and `dcn/dcn_1_0_sh_mask.h`.
- Higher-level dependencies are display subsystems that program AUX/DDC, HDMI, DisplayPort, stream encoder, audio formatter, MST/MSO, and TMDS state through register-helper macros.

The chunk itself has no include directives and no internal dependency ordering beyond macro availability at compile time.

## Risks

- Bit position or mask drift is high impact: a wrong value silently redirects writes/reads to the wrong hardware bit and can break link training, AUX transactions, HDMI/DP packets, audio formatting, interrupt handling, or display bring-up.
- Chunk boundaries split register definitions. `DP_AUX5_AUX_GTC_SYNC_STATUS` starts before this range, and `DIG1_AFMT_VBI_PACKET_CONTROL1` continues after this range; validating completeness requires adjacent chunks.
- Generated alias fields intentionally share bit positions and masks, for example pending/use request aliases in AUX arbitration. Cleanup or deduplication tools could incorrectly remove aliases that are semantically meaningful to consumers.
- Fields whose names include `MASK` create macros ending in `_MASK_MASK`; style-based linters or mechanical transformations may misinterpret these as duplicates or typo artifacts.
- Many blocks are repeated for instances (`DIG0` and `DIG1`; DP/AUX instance numbering). Bulk edits risk changing one instance but not its mirror, causing asymmetric behavior across display engines.
- The macro values use 32-bit masks with an `L` suffix. Consumers should avoid assumptions about signedness or width when composing values, especially for high-bit masks such as `0x80000000L`.
- Because this is generated hardware metadata, ordinary unit tests may not catch value regressions. Compile-only checks catch missing names, but not wrong numeric constants.

## Unresolved Cross-Chunk References

- The chunk begins with only the tail of `DP_AUX5_AUX_GTC_SYNC_STATUS`; earlier shift definitions for fields such as done/request/timeout-state are outside this range.
- The chunk ends inside `DIG1_AFMT_VBI_PACKET_CONTROL1`; remaining shift fields and the matching masks for this register are expected in the next chunk.
- This range only contains shift/mask macros. Corresponding register address macros are in `dcn_1_0_offset.h`, not in this source slice.
- Whole-file structure, include guards, copyright/license text, and any generator provenance are outside this chunk.
- Downstream behavior for write-one-to-clear, update-pending, lock, and double-buffer fields must be resolved from consumers or hardware documentation; names in this chunk make those semantics visible but do not define them.


### chunk_64e12685f0d1_0014 lines 32320-34766

# Chunk Research: chunk_64e12685f0d1_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 32320-34766

## Scope

This chunk is part of a generated AMD DCN 1.0 ASIC register shift/mask header. It contains only preprocessor constants, not executable functions. The visible API is a large set of `#define` symbols naming bit shifts and masks for display engine registers in the DIO/DIG/DP blocks.

The chunk starts in the middle of `DIG1_AFMT_VBI_PACKET_CONTROL1`, covers the complete `dce_dc_dio_dp1_dispdec` block, the complete visible `dce_dc_dio_dig2_dispdec` block, the complete `dce_dc_dio_dp2_dispdec` block, and begins the `dce_dc_dio_dig3_dispdec` block through the shift fields of `DIG3_AFMT_60958_0`. It ends before the corresponding `DIG3_AFMT_60958_0` mask fields.

## APIs Defined In This Chunk

The API surface is C preprocessor symbols of the form:

- `<REGISTER>__<FIELD>__SHIFT`, giving the field start bit.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned field mask.

There are 2162 visible `#define` lines in this line range, grouped by display instance prefix:

- `DIG1`: 56 defines, all from the tail of `DIG1_AFMT_VBI_PACKET_CONTROL1`.
- `DP1`: 496 defines for `dce_dc_dio_dp1_dispdec`.
- `DIG2`: 702 defines for `dce_dc_dio_dig2_dispdec`.
- `DP2`: 496 defines for `dce_dc_dio_dp2_dispdec`.
- `DIG3`: 412 defines for the beginning of `dce_dc_dio_dig3_dispdec`.

### `DIG1_AFMT_VBI_PACKET_CONTROL1` tail

The first lines expose the remaining generic packet update fields for DIG1 AFMT VBI packet control. For generic packets 2 through 7, each packet has frame-update, frame-update-pending, immediate-update, and immediate-update-pending shifts. The chunk also includes masks for generic packets 0 through 7. The missing beginning of this register, including the comment header and generic 0/1 shift fields, is immediately before the chunk.

### DP1 DisplayPort block

The `dce_dc_dio_dp1_dispdec` block defines DP1 register fields for link setup, video stream setup, PHY training, secondary-data transport, multi-stream transport, and miscellaneous DisplayPort features.

Major covered register groups include:

- Link and stream control: `DP1_DP_LINK_CNTL`, `DP1_DP_PIXEL_FORMAT`, `DP1_DP_MSA_COLORIMETRY`, `DP1_DP_CONFIG`, `DP1_DP_VID_STREAM_CNTL`, `DP1_DP_LINK_FRAMING_CNTL`, `DP1_DP_VID_MSA_VBID`, `DP1_DP_VID_INTERRUPT_CNTL`, `DP1_DP_MSA_VBID_MISC`.
- Timing and M/N programming: `DP1_DP_VID_TIMING`, `DP1_DP_VID_N`, `DP1_DP_VID_M`, and `DP1_DP_MSA_TIMING_PARAM1` through `PARAM4`.
- PHY and training controls: `DP1_DP_DPHY_CNTL`, `DP1_DP_DPHY_TRAINING_PATTERN_SEL`, `DP1_DP_DPHY_SYM0` through `SYM2`, `DP1_DP_DPHY_8B10B_CNTL`, `DP1_DP_DPHY_PRBS_CNTL`, `DP1_DP_DPHY_SCRAM_CNTL`, `DP1_DP_DPHY_FAST_TRAINING`, `DP1_DP_DPHY_FAST_TRAINING_STATUS`, `DP1_DP_DPHY_BS_SR_SWAP_CNTL`, and `DP1_DP_DPHY_HBR2_PATTERN_CONTROL`.
- CRC and status: `DP1_DP_STEER_FIFO`, `DP1_DP_DPHY_CRC_EN`, `DP1_DP_DPHY_CRC_CNTL`, `DP1_DP_DPHY_CRC_RESULT`, `DP1_DP_DPHY_CRC_MST_CNTL`, and `DP1_DP_DPHY_CRC_MST_STATUS`.
- Secondary-data/audio packet controls: `DP1_DP_SEC_CNTL`, `DP1_DP_SEC_CNTL1` through `CNTL7`, `DP1_DP_SEC_FRAMING1` through `FRAMING4`, `DP1_DP_SEC_AUD_N`, `DP1_DP_SEC_AUD_M`, readback variants, `DP1_DP_SEC_TIMESTAMP`, and `DP1_DP_SEC_PACKET_CNTL`.
- Multi-stream transport and slice allocation: `DP1_DP_MSE_RATE_CNTL`, `DP1_DP_MSE_RATE_UPDATE`, `DP1_DP_MSE_SAT0` through `SAT2`, status variants, `DP1_DP_MSE_SAT_UPDATE`, `DP1_DP_MSE_LINK_TIMING`, `DP1_DP_MSE_MISC_CNTL`, `DP1_DP_MSO_CNTL`, and `DP1_DP_MSO_CNTL1`.
- Compression and double-buffer control: `DP1_DP_DSC_CNTL` and `DP1_DP_DB_CNTL`.

### DIG2 HDMI/AFMT/TMDS block

The `dce_dc_dio_dig2_dispdec` block defines the second digital encoder's front-end, HDMI, audio formatter, and TMDS fields.

Major covered register groups include:

- DIG front/back end and diagnostics: `DIG2_DIG_FE_CNTL`, `DIG2_DIG_OUTPUT_CRC_CNTL`, `DIG2_DIG_OUTPUT_CRC_RESULT`, `DIG2_DIG_CLOCK_PATTERN`, `DIG2_DIG_TEST_PATTERN`, `DIG2_DIG_RANDOM_PATTERN_SEED`, `DIG2_DIG_FIFO_STATUS`, `DIG2_DIG_BE_CNTL`, `DIG2_DIG_BE_EN_CNTL`, `DIG2_DIG_VERSION`, and `DIG2_DIG_LANE_ENABLE`.
- HDMI control and packet scheduling: `DIG2_HDMI_CONTROL`, `DIG2_HDMI_STATUS`, `DIG2_HDMI_AUDIO_PACKET_CONTROL`, `DIG2_HDMI_ACR_PACKET_CONTROL`, `DIG2_HDMI_VBI_PACKET_CONTROL`, `DIG2_HDMI_INFOFRAME_CONTROL0/1`, `DIG2_HDMI_GENERIC_PACKET_CONTROL0/1/2/3`, `DIG2_HDMI_DB_CONTROL`, and `DIG2_HDMI_GC`.
- Audio clock regeneration and status: `DIG2_HDMI_ACR_32_0/1`, `DIG2_HDMI_ACR_44_0/1`, `DIG2_HDMI_ACR_48_0/1`, and `DIG2_HDMI_ACR_STATUS_0/1`.
- Audio formatter payloads: `DIG2_AFMT_MPEG_INFO0/1`, `DIG2_AFMT_GENERIC_HDR`, `DIG2_AFMT_GENERIC_0` through `GENERIC_7`, `DIG2_AFMT_AUDIO_INFO0/1`, `DIG2_AFMT_60958_0/1/2`, `DIG2_AFMT_AUDIO_PACKET_CONTROL`, `DIG2_AFMT_AUDIO_PACKET_CONTROL2`, `DIG2_AFMT_AUDIO_SRC_CONTROL`, and `DIG2_AFMT_CNTL`.
- ISRC and CRC: `DIG2_AFMT_ISRC1_0` through `ISRC1_4`, `DIG2_AFMT_ISRC2_0` through `ISRC2_3`, `DIG2_AFMT_AUDIO_CRC_CONTROL`, and `DIG2_AFMT_AUDIO_CRC_RESULT`.
- AFMT packet status/control: `DIG2_AFMT_INTERRUPT_STATUS`, `DIG2_AFMT_STATUS`, `DIG2_AFMT_VBI_PACKET_CONTROL`, `DIG2_AFMT_VBI_PACKET_CONTROL1`, and `DIG2_AFMT_INFOFRAME_CONTROL0`.
- TMDS: `DIG2_TMDS_CNTL`, `DIG2_TMDS_CONTROL_CHAR`, `DIG2_TMDS_CONTROL0_FEEDBACK`, `DIG2_TMDS_STEREOSYNC_CTL_SEL`, `DIG2_TMDS_SYNC_CHAR_PATTERN_0_1`, `DIG2_TMDS_SYNC_CHAR_PATTERN_2_3`, `DIG2_TMDS_CTL_BITS`, `DIG2_TMDS_DCBALANCER_CONTROL`, `DIG2_TMDS_CTL0_1_GEN_CNTL`, and `DIG2_TMDS_CTL2_3_GEN_CNTL`.

### DP2 DisplayPort block

The `dce_dc_dio_dp2_dispdec` block mirrors the DP1 register groups with `DP2_` prefixes. It defines the same categories of link, stream, PHY, CRC, secondary-data, MST/MSO, DSC, double-buffer, and MSA/VBID fields for the second DisplayPort display instance.

The field names and bit positions are structurally parallel to DP1 in this chunk. Consumers that generate per-instance tables or macros can treat DP1 and DP2 as repeated hardware instances, while still using the prefix-specific symbol names emitted by this header.

### DIG3 HDMI/AFMT beginning

The `dce_dc_dio_dig3_dispdec` block begins near the end of the chunk and mirrors the earlier DIG2 groups for the third digital encoder. The visible portion covers:

- DIG front-end and diagnostics: `DIG3_DIG_FE_CNTL`, `DIG3_DIG_OUTPUT_CRC_CNTL`, `DIG3_DIG_OUTPUT_CRC_RESULT`, `DIG3_DIG_CLOCK_PATTERN`, `DIG3_DIG_TEST_PATTERN`, `DIG3_DIG_RANDOM_PATTERN_SEED`, and `DIG3_DIG_FIFO_STATUS`.
- HDMI control and packet scheduling: `DIG3_HDMI_CONTROL`, `DIG3_HDMI_STATUS`, `DIG3_HDMI_AUDIO_PACKET_CONTROL`, `DIG3_HDMI_ACR_PACKET_CONTROL`, `DIG3_HDMI_VBI_PACKET_CONTROL`, `DIG3_HDMI_INFOFRAME_CONTROL0/1`, `DIG3_HDMI_GENERIC_PACKET_CONTROL0/1/2/3`, `DIG3_HDMI_DB_CONTROL`, and `DIG3_HDMI_GC`.
- Audio formatter packet payloads through `DIG3_AFMT_AUDIO_INFO1`: MPEG info, generic header/data bytes, ISRC groups, ACR constants/status, and audio-info fields.
- The chunk ends inside `DIG3_AFMT_60958_0` after defining IEC 60958 channel-status shift constants.

## Control Flow

There is no runtime control flow. The only ordering is preprocessor declaration order:

- Comment lines introduce hardware address blocks and register names.
- For each register, `_SHIFT` constants appear first, followed by corresponding `_MASK` constants.
- Repeated hardware instances are emitted as repeated macro groups with different prefixes, for example `DP1_` versus `DP2_`, and `DIG2_` versus `DIG3_`.

Driver code that includes this header supplies the actual control flow by selecting register-address macros from companion headers and combining them with these shift/mask constants for read-modify-write operations.

## State And Data Effects

This header chunk has no direct state effects. It defines compile-time constants only.

The represented hardware state includes display link and packet-programming state:

- DP stream enable/status, lane count, pixel format, link framing, M/N timing, MSA/VBID placement, and interrupt bits.
- DPHY training patterns, PRBS/scrambling, CRC enable/status, fast training, lane symbol selection, and HBR2-related pattern controls.
- DP secondary-data and audio timestamp/N/M packet controls.
- MST/MSO allocation, timing, and status controls.
- HDMI packet transmission, infoframe, generic packet, audio packet, ACR, GC, VBI, and double-buffer controls.
- AFMT audio metadata, IEC 60958 channel status, MPEG/generic payload bytes, ISRC payloads, CRC control/status, and VBI packet update controls.
- TMDS serializer/control-symbol and DC balancer settings for DIG2.

Because these constants map directly to memory-mapped hardware registers, incorrect values can change hardware behavior even though the chunk itself is declarative.

## Dependencies

This chunk depends on the broader generated ASIC register header family:

- Companion address headers provide register offsets. This file only provides field shifts and masks.
- Driver helper macros/functions elsewhere are expected to combine `_SHIFT` and `_MASK` values when preparing register values.
- The naming convention ties this file to AMD DCN 1.0 display hardware blocks: DIO, DIG, DP, HDMI, AFMT, TMDS, MST/MSO, and DSC.
- The line range relies on neighboring chunks for complete register definitions at both boundaries.

No local C types, structs, functions, or external libraries are declared in this chunk.

## Risks

- The chunk is generated-style data. Manual edits risk mismatching silicon documentation or diverging from generated companion headers.
- Field masks are already shifted into register position. Treating them as unshifted widths would corrupt read-modify-write logic.
- Several fields are status, pending, interrupt, or acknowledge bits. Callers must know from hardware documentation whether a bit is read-only, write-one-to-clear, sticky, or ordinary read/write; this header does not encode access semantics.
- Repeated instances are nearly identical but prefix-specific. Copying a `DP1_` or `DIG2_` symbol into `DP2_` or `DIG3_` code can silently target the wrong register instance at compile time if the address macro also differs.
- The report line range starts and ends inside register groups, so merged per-file documentation must not infer that the visible boundary definitions are complete.

## Unresolved Cross-Chunk References

- `DIG1_AFMT_VBI_PACKET_CONTROL1` begins before line 32320. Lines 32312-32319 contain the missing generic 0/1 shift fields and line 32311 contains the register comment. This chunk includes the rest of that register's shifts and all visible masks.
- `DIG3_AFMT_60958_0` continues after line 34766. Lines 34767-34776 contain the corresponding masks for the shift fields visible at the end of this chunk.
- The remainder of the `DIG3` block, including later AFMT CRC/status/control, TMDS, lane, and VBI packet-control registers, is outside this chunk.
- Address definitions for the named registers are not in this line range and must be resolved from companion register offset headers or adjacent file sections.


### chunk_71d78fa2c8b8_0015 lines 34767-37209

# Chunk Research: chunk_71d78fa2c8b8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 34767-37209

## Scope

This chunk is a generated register bitfield macro slice from the AMD DCN 1.0 ASIC register header. It defines `__SHIFT` and `_MASK` constants for portions of the DIG3, DP3, DIG4, DP4, and DIG5 display output blocks. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The chunk begins in the middle of the `DIG3_AFMT_60958_0` register definition: lines before 34767 contain the corresponding `__SHIFT` constants, while the visible first lines contain only the `_MASK` constants for that same register. It ends in the middle of `DIG5_AFMT_ISRC1_1`: only the shifts and first two masks are visible, and the remaining masks continue after line 37209.

## APIs And Data Defined

The public surface of this chunk is preprocessor constants consumed by AMDGPU display code through register-access macros. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit field mask, using `L`-suffixed integer literals.
- The repeated register prefixes map hardware instance numbers, for example `DIG3_*`, `DP3_*`, `DIG4_*`, `DP4_*`, and `DIG5_*`.

Visible DIG3 coverage includes AFMT channel-status/audio fields, audio CRC, test ramp controls, AFMT status and packet controls, generic VBI packet update bits, back-end control, lane enable, and TMDS generator controls. DIG3 then transitions into the DP3 address block at line 35088.

Visible DP3 coverage is a complete DisplayPort register field block from `DP3_DP_LINK_CNTL` through `DP3_DP_MSA_VBID_MISC`. It includes link status and lane configuration, pixel format/MSA timing, video stream control, DPHY training and CRC controls, secondary data packet framing/audio timing, MST MSE SAT/rate controls, MSO controls, DSC enable, dynamic metadata/security packet controls, debug controls, and VBID overrides.

Visible DIG4 coverage starts at the `dce_dc_dio_dig4_dispdec` address block on line 35656 and includes the front-end, output CRC, test pattern, FIFO status, HDMI packet/control/status fields, AFMT infoframe/audio/ISRC/generic packet fields, HDMI ACR fields, AFMT 60958 channel status, AFMT/BE/TMDS controls, and generic VBI update controls.

Visible DP4 coverage starts at the `dce_dc_dio_dp4_dispdec` address block on line 36443 and mirrors the DP3 block's field families for the next DisplayPort instance. The DP4 block also appears complete through `DP4_DP_MSA_VBID_MISC` before the DIG5 block starts at line 37011.

Visible DIG5 coverage begins at `dce_dc_dio_dig5_dispdec` and covers the early DIG/HDMI/AFMT subset: front-end control, output CRC, test pattern, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet control, HDMI GC, AFMT audio packet control 2, and the beginning of AFMT ISRC1 registers.

## Control Flow

There is no direct control flow in this chunk. Its constants influence control flow indirectly when display driver code composes register values, masks register reads, polls status bits, or acknowledges interrupt/status fields.

Typical downstream usage is expected to follow this pattern:

1. Select an instance-specific register address from a paired register-offset header or register list.
2. Use the `*_MASK` and `*__SHIFT` macros to pack a field value into a 32-bit register word or extract a field from a readback value.
3. Write control bits such as enable, reset, update, or ack fields, then poll status bits such as FIFO errors, CRC done, training status, stream status, generic update pending, or HDMI error interrupt.
4. Use parallel instance prefixes (`DIG3`/`DIG4`/`DIG5`, `DP3`/`DP4`) so common display code can drive multiple physical encoders through macro indirection tables.

Because this is only the mask/shift header, the actual sequencing constraints for link training, HDMI packet programming, audio enable, MST allocation, or DSC enable are outside this chunk.

## State And Data Effects

All state represented here is hardware register state, not C storage state. The macros are compile-time constants and do not allocate memory, mutate variables, acquire locks, or perform I/O by themselves.

The fields describe several classes of hardware state:

- Audio/AFMT state: HDMI/DP audio layout, channel enable, IEC 60958 channel-status fields, audio CRC generation/results, ramp test controls, valid bits, source selection, and HBR/OSF overrides.
- Packet state: HDMI audio/ACR/VBI/infoframe/generic packet send/continue/line fields, AFMT generic packet payload/header fields, MPEG/audio infoframe bytes, ISRC payload bytes, and generic update pending bits.
- Link/display state: DIG source selection, FE/BE enable, lane enable, TMDS control-pattern generation, DP link status, stream enable/status, MSA timing, VBID override, MSO, MST MSE SAT, DSC, and secondary data packet controls.
- Debug/test state: output CRC, DPHY CRC, PRBS/scramble controls, fast training, FIFO calibration/status, test/random/static patterns, debug controls, and swap controls.

Correctness depends on exact alignment between each field's shift and mask. For example, multi-bit fields such as `DP*_DP_SEC_CNTL2`, `DP*_DP_MSO_CNTL`, `DIG*_AFMT_VBI_PACKET_CONTROL1`, and HDMI generic packet line fields rely on masks that match the documented bit widths. A mismatch would silently corrupt adjacent hardware fields during read-modify-write operations.

## Dependencies

This chunk depends on the broader generated register-header ecosystem in the AMDGPU DCN driver:

- Paired register address headers define the actual register offsets that correspond to these mask/shift names.
- AMD display register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent generated-table accessors depend on this naming convention to combine register addresses with field masks and shifts.
- Instance tables elsewhere in the DCN codebase likely map logical encoder/link instances onto the `DIG3`/`DIG4`/`DIG5` and `DP3`/`DP4` macro families.
- Hardware programming code outside this header supplies semantic values for DP link training, HDMI/DP audio packet control, MST allocation, DSC enable, infoframes, ISRC payloads, and CRC/test modes.

The chunk itself includes no header guards or includes in the visible range; those belong to other chunks of the same file.

## Risks

- The chunk is generated-looking but not self-validating. A single wrong literal can compile cleanly while causing incorrect register programming or status extraction.
- The chunk starts and ends inside register definitions. Local-only review cannot verify the complete `DIG3_AFMT_60958_0` or `DIG5_AFMT_ISRC1_1` field sets.
- Repeated instance blocks are vulnerable to copy/paste or generation skew. DP3 and DP4 should normally have identical field layouts; DIG4 and DIG5 share many early register layouts. Any unintended difference should be checked against hardware XML/spec sources.
- Many fields are write-one-to-ack, pending, status, or enable controls. Incorrect masks can acknowledge the wrong condition, leave pending bits uncleared, or flip unrelated control bits during read-modify-write.
- Some masks use high bits such as `0x80000000L`. On platforms where plain `long` width differs, these are still preprocessor constants, but downstream casts should treat register words as unsigned 32-bit values to avoid sign-extension surprises.
- This header exposes raw hardware definitions without semantic constraints. Valid value ranges, required ordering, polling timeouts, and instance availability must be enforced by consumers.

## Unresolved Cross-Chunk References

- `DIG3_AFMT_60958_0` shifts and earlier DIG3 AFMT audio info fields precede line 34767.
- The remaining `DIG5_AFMT_ISRC1_1` masks and later DIG5 AFMT/HDMI/TMDS/DP blocks continue after line 37209.
- Header guards, include context, register offset definitions, and generated provenance are outside this chunk.
- Consumers that bind these macros into register tables and perform actual hardware access are outside this file range.
- Whole-file comparison is needed to confirm that all repeated DIG and DP instance blocks remain structurally synchronized across DIG0-DIG5 and DP0-DP5.


### chunk_c3a2c7242bff_0016 lines 37210-39655

# Chunk Research: chunk_c3a2c7242bff_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`  
Line range: 37210-39655

## Scope Notes

This chunk is a generated DCN 1.0 register shift/mask header slice for the display I/O blocks around DIG5/DP5 and DIG6/DP6. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or initialization code.

The requested range begins inside the `DIG5_AFMT_ISRC1_1` field group, continues through the rest of the DIG5 HDMI/audio formatter and TMDS mask definitions, covers the `dce_dc_dio_dp5_dispdec` address block, covers most of the `dce_dc_dio_dig6_dispdec` address block, starts the `dce_dc_dio_dp6_dispdec` address block, and ends inside the `DP6_DP_SEC_CNTL2` mask group. Within the range there are 2162 `#define` lines: 1082 shift macros and 1080 mask macros, with the mismatch caused by the partial first and last register groups.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 1.0 bitfield positions and masks. Consumers pair these names with register addresses from `dcn_1_0_offset.h` and with AMDGPU/DC register read/write helpers.

Major visible macro groups:

- DIG5 audio formatter and HDMI packet fields:
  - `DIG5_AFMT_ISRC1_1` tail masks, then complete `DIG5_AFMT_ISRC1_2` through `DIG5_AFMT_ISRC2_3` UPC/EAN/ISRC byte packing fields.
  - `DIG5_HDMI_GENERIC_PACKET_CONTROL1/2/3` send, continuous-send, and line-number controls for generic HDMI packets.
  - `DIG5_HDMI_DB_CONTROL` double-buffer state/control bits: pending, taken, clear, lock, and disable.
  - `DIG5_AFMT_MPEG_INFO*`, `DIG5_AFMT_GENERIC_HDR`, and `DIG5_AFMT_GENERIC_0` through `DIG5_AFMT_GENERIC_7` byte fields for HDMI/audio formatter infoframe payload storage.
  - `DIG5_HDMI_ACR_*` and `DIG5_HDMI_ACR_STATUS_*` fields for HDMI audio clock regeneration N/CTS values and sent status.
  - `DIG5_AFMT_AUDIO_INFO*`, `DIG5_AFMT_60958_*`, CRC, ramp, status, audio packet, VBI packet, infoframe, and audio source controls.
  - `DIG5_DIG_BE_*`, `DIG5_TMDS_*`, `DIG5_DIG_VERSION`, `DIG5_DIG_LANE_ENABLE`, `DIG5_AFMT_CNTL`, and `DIG5_AFMT_VBI_PACKET_CONTROL1`.
- DP5 DisplayPort block under visible address-block comment `dce_dc_dio_dp5_dispdec`:
  - Link and stream setup: `DP5_DP_LINK_CNTL`, `DP5_DP_PIXEL_FORMAT`, `DP5_DP_MSA_COLORIMETRY`, `DP5_DP_CONFIG`, `DP5_DP_VID_STREAM_CNTL`, `DP5_DP_STEER_FIFO`, `DP5_DP_MSA_MISC`, `DP5_DP_VID_TIMING`, `DP5_DP_VID_N`, `DP5_DP_VID_M`, `DP5_DP_LINK_FRAMING_CNTL`, `DP5_DP_HBR2_EYE_PATTERN`, `DP5_DP_VID_MSA_VBID`, and interrupt controls.
  - Physical/link training and CRC: `DP5_DP_DPHY_CNTL`, training-pattern select, symbol registers, 8b/10b control, PRBS, scramble, CRC enable/control/result/MST status, fast training, bit-swap/load controls, and HBR2 pattern control.
  - Secondary data packets and audio: `DP5_DP_SEC_CNTL`, `DP5_DP_SEC_CNTL1`, `DP5_DP_SEC_FRAMING1` through `4`, audio N/M and readback registers, timestamp, packet control, and generic secondary packet controls `DP5_DP_SEC_CNTL2` through `7`.
  - MST/MSO/DSC: `DP5_DP_MSE_RATE_*`, `DP5_DP_MSE_SAT*`, SAT update/status, link timing, misc control, `DP5_DP_MSO_CNTL`, `DP5_DP_MSO_CNTL1`, and `DP5_DP_DSC_CNTL`.
  - `DP5_DP_DB_CNTL` and `DP5_DP_MSA_VBID_MISC` close the visible DP5 block.
- DIG6 digital frontend, HDMI/audio formatter, and TMDS groups:
  - `DIG6_DIG_FE_CNTL`, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/audio/ACR/VBI/infoframe/generic packet controls, and AFMT interrupt status.
  - DIG6 repeats the same broad audio formatter and TMDS field model as DIG5: ISRC, MPEG info, generic packet bytes, HDMI ACR, audio info, IEC 60958 channel status, CRC/ramp/status, packet controls, backend controls, lane enable, and AFMT VBI packet controls.
- DP6 DisplayPort block under visible address-block comment `dce_dc_dio_dp6_dispdec`:
  - Link, stream, MSA, DPHY, CRC, fast training, secondary packet, audio, MSE/MST, MSO, and DSC groups matching the DP5 layout.
  - The range includes the start of `DP6_DP_SEC_CNTL2` through `DP6_DP_SEC_GSP7_SEND_MASK`; remaining `DP6_DP_SEC_CNTL2` masks and later `DP6_DP_SEC_CNTL3+` definitions are outside this chunk.

All field macros use the generated convention `REGISTER__FIELD__SHIFT` for the bit offset and `REGISTER__FIELD_MASK` for the already-positioned bit mask. Common patterns include 8-bit byte lanes at shifts `0x0`, `0x8`, `0x10`, and `0x18`; single-bit control/status flags; 2- to 4-bit packed selectors; and 16-bit timing or line-number halves.

## Control Flow

There is no runtime control flow. At preprocessing/compile time, this header contributes constants that other C files compile into register-access code.

The implied external control flow is:

1. Select a register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`, such as `mmDIG5_AFMT_ISRC1_2`, `mmDP5_DP_LINK_CNTL`, `mmDIG6_DIG_FE_CNTL`, or `mmDP6_DP_SEC_CNTL2`.
2. Read, compose, or modify a 32-bit display hardware register through AMDGPU/DC register helpers.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate or encode a field.
4. Write the resulting register value back, or poll/read status bits where the field represents hardware state.

The chunk itself does not enforce sequencing. Hardware sequencing requirements, locks, waits, and read/modify/write discipline live in the display driver code that includes this header.

## State And Data Model

The state represented here is hardware register state, not C memory state. Each macro describes one field inside a memory-mapped display register for DCN 1.0 display I/O instances 5 and 6.

Important data-shape patterns visible in this range:

- Byte-packed packet payload registers use four 8-bit fields per 32-bit register. Examples include the ISRC payload bytes, generic packet header/body bytes, MPEG info bytes, and IEC 60958 channel-status bytes.
- HDMI and DP packet controls use send, continuation, pending, deadline-missed, any-line, line-number, and enable fields. These can represent both software commands and hardware-generated status.
- DP MSA timing fields pack vertical and horizontal values into low/high 16-bit halves, while sync width and polarity share the same 32-bit register in `DP*_DP_MSA_TIMING_PARAM3`.
- DP MSE/SAT and MSO groups model MST/MSO stream allocation: source IDs, slot counts, update triggers, status mirrors, and secondary-stream enable bitmaps.
- DPHY and CRC fields expose link-training and validation state: lane count, training pattern, symbol patterns, PRBS control, scrambling, CRC enables/results, fast-training status, and HBR2 pattern controls.
- HDMI ACR, audio info, and audio CRC/ramp/status groups model audio transport state for the HDMI/audio formatter path.

Because these are macros only, including the header allocates no objects and mutates no state. State changes happen only when external code uses these constants to read or write the underlying registers.

## Dependencies

This chunk depends structurally on the rest of `dcn_1_0_sh_mask.h` for the file-level include guard and for adjacent register groups that are split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`. Sample paired offsets observed in that file include:

- `mmDIG5_AFMT_ISRC1_2` at `0x257f`, base index `2`.
- `mmDP5_DP_LINK_CNTL` at `0x2608`, base index `2`.
- `mmDIG6_DIG_FE_CNTL` at `0x2668`, base index `2`.
- `mmDP6_DP_SEC_CNTL2` at `0x2753`, base index `2`.

Repository include sites for this generated header include DCN 1.0 resource setup, IRQ service, and GPIO factory/translation code, for example:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn10/irq_service_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c`

Equivalent or near-equivalent field names appear in neighboring generated ASIC headers such as `dce_12_0_sh_mask.h`, `dcn_2_0_0_sh_mask.h`, and `dcn_3_0_0_sh_mask.h`. That duplication indicates this is generated hardware-description data shared across display generations, not hand-authored driver logic.

## Risks And Edge Cases

- The chunk starts with only the final two masks from `DIG5_AFMT_ISRC1_1`; its corresponding shifts and earlier masks are before line 37210.
- The chunk ends inside `DP6_DP_SEC_CNTL2`. It includes all `DP_SEC_GSP*` shifts and masks only through `DP_SEC_GSP7_SEND_MASK`; pending, deadline-missed, any-line, and PPS masks for GSP7 are after line 39655.
- The `*_MASK` constants are already shifted into register position. Callers that shift the mask again, or use unshifted values without pairing with `*__SHIFT`, will encode fields incorrectly.
- Many fields are status or handshake bits, such as pending, taken, send-active, CRC-done, training status, FIFO empty/full, and link status. Writing masks as if every bit is a simple configuration field can clear or disturb hardware state.
- Several control families have tight timing or packet scheduling semantics: HDMI DB control, HDMI/DP generic packet send controls, DP secondary data packet deadlines, MSE SAT update controls, and DPHY training controls. This header does not document ordering, required waits, or legal value transitions.
- The DIG5/DP5 and DIG6/DP6 groups are almost parallel but not interchangeable. Instance-number mistakes can program the wrong display engine while still compiling cleanly because the macros are plain constants.
- Constants use C long literals with `L` suffix while the underlying registers are 32-bit hardware registers. Code should preserve the driver's expected register width and not infer host `long` width semantics from the suffix.
- These generated values are hardware contract data. Manual edits or deduplication across similar blocks risk silent display, audio, HDMI infoframe, DP link, MST, or DSC regressions.

## Unresolved Cross-Chunk References

- `DIG5_AFMT_ISRC1_1` is incomplete in this chunk. Lines before 37210 contain its comment marker, shifts, and masks for `AFMT_UPC_EAN_ISRC0` and `AFMT_UPC_EAN_ISRC1`.
- Earlier DIG5 frontend, HDMI base control/status, and audio packet control groups are before this chunk and are needed for the complete DIG5 register model.
- Later `DP6_DP_SEC_CNTL2` masks and subsequent `DP6_DP_SEC_CNTL3`, `DP6_DP_SEC_CNTL4`, `DP6_DP_SEC_CNTL5`, `DP6_DP_SEC_CNTL6`, `DP6_DP_SEC_CNTL7`, and any following DP6 groups are after line 39655.
- The file's include guard, license, and earlier DCN 1.0 register definitions are outside this range.
- Register address macros, base indices, and address-block base comments are in `dcn_1_0_offset.h`, not in this shift/mask chunk.
- Actual users define the operational behavior: register helper macros, polling loops, packet programming sequences, audio/stream encoder setup, link training, MST/MSO allocation, and IRQ handling are implemented elsewhere in AMDGPU/DC source.


### chunk_becaaf83a23e_0017 lines 39656-42105

# Chunk Research: chunk_becaaf83a23e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 39656-42105

## Scope

This chunk is a generated-style AMD DCN 1.0 register field mask/shift header slice. It begins inside the `DP6_DP_SEC_CNTL2` field list, covers the tail of DisplayPort 6 secondary-data controls, then spans DCIO display decoder, GPIO, DAC, and the start of UNIPHY0 reserved macro-control field definitions. It ends halfway through `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157`, with only its shift macro visible in this chunk.

There are no functions, structs, enums, or executable statements here. The source surface is entirely `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Shape

The chunk exports C preprocessor constants used by AMD display register access helpers. The practical API contract is:

- For each hardware register field, a `__SHIFT` macro gives the low bit position.
- A paired `_MASK` macro gives the bit mask to isolate or update that field.
- Callers usually combine these definitions with register address macros from the matching `dcn_1_0_offset.h` header and helper macros such as `FD(reg__field)` or mask/shift table initializers in the AMD display code.

Major register groups visible in this line range include:

- `DP6_DP_SEC_CNTL2` through `DP6_DP_SEC_CNTL7`, `DP6_DP_DB_CNTL`, and `DP6_DP_MSA_VBID_MISC`: DisplayPort 6 secondary packet, double-buffer, MSA, and VBID fields.
- `DC_GENERICA`, `DC_GENERICB`, `DC_REF_CLK_CNTL`, and `DC_GPIO_DEBUG`: generic clock/debug selection fields under `dce_dc_dcio_dcio_dispdec`.
- `UNIPHYA` through `UNIPHYG` link and channel crossbar controls: repeated per-link lane inversion, pixel-valid reset, lane stagger, HPD mask, channel source, and link-enable fields.
- `LVTMA_*` and `BL_PWM_*`: panel power sequencing and backlight PWM control fields.
- `DCIO_*`: GSL pad controls, clock control, OTG external VSYNC, soft reset, DPHY selection, impedance calibration, DPCS interrupt, semaphores, USB-C flip enable selection, and related fields.
- `DC_GPIO_*`: large GPIO field sets for generic pins, DVO data, DDC1-DDC6, DDCVGA, SYNCA, GENLK, HPD, power sequence, pad strength, AUX, I2C pad, I2S/SPDIF, TX enable, RX enable, and pullup enable.
- `DAC_MACRO_CNTL_RESERVED0` through `RESERVED3`: full-width reserved DAC macro-control fields.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through the first macro of `RESERVED157`: full-width reserved UNIPHY0 macro-control fields.

## Control Flow

There is no runtime control flow in this chunk. At compile time, including this header makes the macros available to code that performs register reads, writes, and field updates.

The downstream control flow is supplied by AMD display driver code. Typical use is:

1. A DCN 1.0 component includes `dcn/dcn_1_0_offset.h` and `dcn/dcn_1_0_sh_mask.h`.
2. Component-specific code builds register, shift, and mask tables or calls register helper macros.
3. The helper reads or writes a memory-mapped register address from the offset header.
4. The relevant field value is shifted by the `__SHIFT` constant and constrained by the `_MASK` constant from this header.

## State And Invariants

This chunk defines immutable compile-time metadata, not mutable state. Important invariants visible in the slice:

- Most field definitions occur in pairs: all field shifts for a register are listed first, followed by all field masks for that register.
- Repeated UNIPHY link groups `A` through `G` have the same field layout for `*_LINK_CNTL` and `*_CHANNEL_XBAR_CNTL`, which implies consumers may share logic across physical links while substituting register names.
- GPIO groups repeat a mask/input/output-enable/output-value pattern: `*_MASK`, `*_A`, `*_EN`, and `*_Y`, with additional strength/control registers for some pin families.
- Reserved DAC and UNIPHY0 macro-control registers expose a single full-width field named `*_RESERVED`, shifted by `0x0` and usually masked with `0xFFFFFFFFL`.
- The chunk transitions address blocks at line 39721 (`dce_dc_dcio_dcio_dispdec`), line 40486 (`dce_dc_dcio_dcio_chip_dispdec`), line 41617 (`dce_dc_dcio_dcio_dac_dispdec`), and line 41632 (`dce_dc_dcio_dcio_uniphy0_dispdec`).

## Dependencies

Direct dependencies are minimal because this is a header of preprocessor constants. The file-level guard and copyright/license text are outside the chunk.

Meaningful consumers and companion files include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_offset.h`, which provides matching register addresses and base indices.
- DCN 1.0 display code such as `display/dc/irq/dcn10/irq_service_dcn10.c`, `display/dc/resource/dcn10/dcn10_resource.c`, and GPIO translator/factory code under `display/dc/gpio/dcn10` and `display/dc/gpio/dcn20`, which include this mask/shift header.
- AMD display register helper macros that expect `reg__field` mask/shift names to exist and be mechanically consistent.
- Hardware register specifications for DCN 1.0/DCIO, which are the source of truth for the bit positions and masks represented here.

## Risks And Edge Cases

- The chunk starts mid-register: only the final `DP6_DP_SEC_CNTL2` GSP7 pending/deadline/any-line/PPS masks are visible, while the corresponding shifts and earlier masks are in the previous chunk.
- The chunk ends mid-register: `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157__...__SHIFT` is visible, but its paired `_MASK` macro is at line 42106 in the next chunk.
- Because consumers pair masks and shifts by macro name, a typo in either suffix, register prefix, or field name can create compile failures or incorrect bit programming.
- Many groups are repeated with only link or pin-number changes. Bulk edits or generated-regeneration diffs can silently transpose a field between links, DDC pins, HPD pins, or AUX controls.
- Full-width reserved fields (`0xFFFFFFFFL`) should not be treated as permission to write arbitrary values unless the corresponding hardware programming sequence explicitly allows it.
- Some literal constants use the `L` suffix and high-bit masks such as `0x80000000L`; portability depends on the kernel's expected integer model and existing register-helper casting behavior.
- GPIO, HPD, AUX, DDC, and power-sequencing fields affect physical display I/O behavior. Incorrect mask/shift values can cause hotplug detection, I2C/AUX transactions, panel power sequencing, or link training failures that are difficult to diagnose from software alone.

## Unresolved Cross-Chunk References

- The complete `DP6_DP_SEC_CNTL2` field list begins before line 39656, including the GSP7 send mask at line 39655 and the shifts for all `DP_SEC_GSP*` fields.
- The header guard, license, and earlier address blocks are outside this chunk.
- Matching register address definitions are in `dcn_1_0_offset.h`, not in this source chunk.
- Consumers that convert these macros into register field tables or direct read/write operations are outside this header slice.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED157` is incomplete in this chunk; its `_MASK` macro and subsequent reserved UNIPHY0 entries continue after line 42105.
- Later chunks are needed to determine where the UNIPHY0 reserved block ends and whether additional UNIPHY, PHY, or DCIO address blocks follow.


### chunk_0082847f9246_0018 lines 42106-44722

# Chunk Research: chunk_0082847f9246_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 42106-44722

## Scope

This chunk is a generated-style AMD DCN 1.0 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts at the tail of the `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED*` run, covering reserved entries 157-159. It then covers complete visible COMBOPHY common, TX, and PLL field masks for PHY instances 0 and 1, full reserved `DCIO_UNIPHY1` and `DCIO_UNIPHY2` runs, complete COMBOPHY common blocks for PHY instance 2, and most of the COMBOPHYTXREGS2 lane 0-3 block. The chunk ends inside `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3`, after the `gang_mode` mask; the remaining masks for that register are in the next chunk.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,010 macros across 578 visible register names. The definitions describe bit positions and bit masks for 32-bit hardware registers in these address blocks:

- `dce_dc_combophy_dc_combophycmregs0_dispdec`
- `dce_dc_combophy_dc_combophytxregs0_dispdec`
- `dce_dc_combophy_dc_combophypllregs0_dispdec`
- `dce_dc_dcio_dcio_uniphy1_dispdec`
- `dce_dc_combophy_dc_combophycmregs1_dispdec`
- `dce_dc_combophy_dc_combophytxregs1_dispdec`
- `dce_dc_combophy_dc_combophypllregs1_dispdec`
- `dce_dc_dcio_dcio_uniphy2_dispdec`
- `dce_dc_combophy_dc_combophycmregs2_dispdec`
- `dce_dc_combophy_dc_combophytxregs2_dispdec`

The common COMBOPHY blocks for instances 0, 1, and 2 expose fuse and analog/display-control fields: `COMMON_FUSE1/2/3`, nominal margin/de-emphasis, lane power management, TX control, lane resets, Z calibration override values, and display RFU registers. Fuse fields include RON/RTT override and control values, refresh calibration, TX FIFO pointer, electrical-idle detection threshold, CDR safe value and frequency lock timer, calibration step size, current mirror ratio, and spare/unpopulated fields.

The TX COMBOPHY blocks for instances 0 and 1 are complete for lanes 0-3. Instance 2 is complete for lanes 0-2 and partial for lane 3. Each lane pattern contains `CMD_BUS_TX_CONTROL`, `MARGIN_DEEMPH`, `CMD_BUS_GLOBAL_FOR_TX`, and `TX_DISP_RFU0` through `TX_DISP_RFU12`. Fields cover TX power state, power-gating enable, TX ready, margin and de-emphasis selection, link speed, gang mode, max link rate, PCS frequency/clocks, PLL always-on, read-clock divide-by-2, TX boost adjustment/enabling, and binary RON code offset.

The PLL COMBOPHY blocks for instances 0 and 1 are complete. They define frequency control words, denominator/slew fields, reference/VCO dividers, fractional-N and spread-spectrum enables, bandwidth coarse/fine loop coefficients, calibration controls, loop controls, voltage-regulator configuration, observation/debug selectors, DFT output, and PLL wrapper control fields for power state, pixel divider, PLL ready/update, reference-value change, clock gating, and DSM selection.

`DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159` and `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159` each expose a single full-width `UNIPHY_MACRO_CNTL_RESERVED` field. The chunk also includes the last three `DCIO_UNIPHY0` reserved entries, so the full `UNIPHY0` context must be taken from prior chunks.

## Control Flow

There is no software control flow in this chunk. Runtime control flow appears only in C code that includes this header and passes these constants to register access helpers.

The implied hardware programming flow is:

1. Select the matching DCN 1.0 register offset from the companion offset header.
2. Use the `__SHIFT` and `_MASK` macros from this header to pack or extract a field value.
3. Read, write, or read-modify-write the 32-bit register through AMDGPU display register helpers.
4. For lane and PHY programming, apply the same field layout across repeated COMBOPHY instances and lanes while selecting the correct instance-specific register name.

The repeated block order is important: common PHY controls precede TX lane controls, PLL controls follow TX for instances 0 and 1, and UNIPHY reserved banks separate instance groups. Instance 2 begins the same pattern but the chunk boundary interrupts its TX lane 3 global-control register before the full register definition is visible.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with constants.

When consumed by driver code, the fields represent hardware state including:

- PHY fuse-derived calibration and override controls for RON, RTT, CDR, electrical-idle detection, and TX FIFO behavior.
- Lane reset and lane power-management state, including per-lane reset bits, power-gating delay/mask, and voltage-protection enable.
- TX lane readiness, power state, margin, de-emphasis, link speed, PCS clocking, gang mode, PLL always-on, TX boost, and RON offset.
- PLL frequency-programming state, fractional and integer frequency control words, reference and VCO division, spread-spectrum/frequency-jump control, loop bandwidth parameters, calibration controls, lock-detection observation, debug/DFT outputs, and wrapper-level power/update/ready state.
- Full-width reserved/RFU registers whose values may be opaque hardware straps, debug space, or register-database placeholders.

Many registers are packed fields inside a 32-bit word. Consumers must preserve unrelated bits for read-modify-write operations unless the hardware programming sequence says a full write is valid. Full-width masks such as `0xFFFFFFFFL` are intentional for reserved/RFU/debug payload fields.

## Dependencies

This header depends on the matching DCN 1.0 offset/address header for register addresses and instance layout. The macro names here provide field positions and masks but do not provide MMIO addresses, reset values, access permissions, or write semantics.

Runtime consumers are AMDGPU DCN display code and helper macros that know how to combine a field value with a mask and shift, typically through `REG_SET_FIELD`-style read/modify/write helpers or generated register-access wrappers. The address-block comments indicate that these constants belong to DCIO/COMBOPHY display PHY programming, so the meaningful call sites are likely PHY/link encoder bring-up, link training, power management, PLL configuration, and diagnostics.

The chunk is generated data rather than handwritten logic. The semantic source of truth for legal values, lane/PHY sequencing, polling requirements, and reserved-bit handling must come from the hardware register database/specification or the surrounding DCN driver code.

## Risks And Invariants

- Boundary incompleteness: the chunk starts mid-`UNIPHY0` reserved run and ends mid-register in `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3`.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must be taken from the same register instance and lane; similarly named COMBOPHYREGS0/1/2 and lane 0/1/2/3 macros are easy to mix up.
- Repetition is intentional. COMBOPHY common/TX/PLL layouts mirror across instances, and TX lane layouts mirror across lanes. Mechanical edits should preserve those patterns unless checked against the register database.
- Generated-header errors compile cleanly. A wrong bit position or mask would silently alter PHY, PLL, or link-training behavior at runtime.
- Reserved and RFU macros expose full-width masks. Their presence does not imply callers may freely write arbitrary values; reserved-bit rules are outside this header.
- `0xFFFFFFFFL`, `0xFFFF0000L`, and other high-bit masks rely on 32-bit register semantics. Consumers should avoid signedness or widening surprises when composing values.
- Field names include apparent inherited spelling, such as `ovveride` and `ovrride` in PLL wrapper controls. These names are API identifiers and should not be normalized locally without updating all consumers.
- This header does not encode read-only, write-only, write-one-to-clear, lock, polling, power-domain, or delay requirements.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of the `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED*` block and for the broader ordering before reserved entries 157-159.
- Next chunk is needed for the remaining masks of `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3`, including fields after `gang_mode`.
- Later chunks are needed to see the rest of COMBOPHYTXREGS2 lane 3 RFU registers and any following PLL/address blocks for PHY instance 2.
- Earlier and later chunks are needed for file-level include guards, license/header context, and any generated aliases outside this line window.
- The companion DCN 1.0 offset header is required to map these field definitions to actual register addresses.
- Driver call sites outside this header are required to determine which fields are actively programmed, which are diagnostic-only, and which require specific sequencing or polling.


### chunk_96bb2369a429_0019 lines 44723-47413

# Chunk Research: chunk_96bb2369a429_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 44723-47413

## Scope and Role

This chunk is a generated AMD DCN 1.0 register field mask header slice. It contains preprocessor constants only: every visible hardware register field is represented by a `__SHIFT` macro, a `MASK` macro, or both. There are no C types, functions, storage definitions, inline helpers, or executable statements in this line range.

The range starts inside the tail of `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3`, where only mask macros are visible, then covers multiple complete generated address blocks: COMBOPHY PLL instance 2, UNIPHY3 reserved controls, COMBOPHY common/TX/PLL instance 3, ZCAL, legacy VGA indexed registers, Azalia HDMI/DP audio endpoint metadata, audio descriptor and sink-info blocks, output/input CRC result registers, and the beginning of the Azalia F2 input endpoint block. The range ends mid-register after two shift macros for `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL5_ENABLE`.

## Visible APIs and Register Surfaces

The API surface is the macro namespace exported by this header to AMDGPU display code. Visible macro families include:

- `DC_COMBOPHYTXREGS2_*_LANE3` tail definitions for lane 3 global TX masks and RFU display registers `TX_DISP_RFU0_LANE3` through `TX_DISP_RFU12_LANE3`.
- `DC_COMBOPHYPLLREGS2_*` for PLL instance 2 frequency words, bandwidth controls, calibration controls, loop controls, regulator configuration, observe/debug selectors, DFT output, and PLL wrapper controls.
- `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`, each exposing a full 32-bit reserved payload field.
- `DC_COMBOPHYCMREGS3_*` for ComboPHY common instance 3 fuse fields, margin/de-emphasis nominal settings, lane power management, TX control, TMDP, lane reset controls, ZCAL code override, and common RFU registers.
- `DC_COMBOPHYTXREGS3_*_LANE0` through `...LANE3` for per-lane TX power, power-gate, ready status, margin/de-emphasis, link speed, gang mode, PCS clocking, PLL always-on, boost, binary RON offset, and RFU display fields.
- `DC_COMBOPHYPLLREGS3_*`, structurally parallel to the PLL instance 2 block, for PLL instance 3.
- `ZCAL_MACRO_CNTL_RESERVED0` through `...RESERVED4`, plus `COMP_EN_CTL`, `COMP_EN_DFX`, and `ZCAL_FUSES`, exposing impedance/compensation enable, DFX bypass, fuse, override, and calibration state fields.
- Legacy VGA indexed register masks for sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00`-`CRT22` subset), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14` subset).
- `AZALIA_F2_CODEC_*` output endpoint converter/pin-control metadata, including converter format, stream/channel IDs, digital converter flags, stripe/ramp/GTC fields, widget capability parameters, supported rates, stream formats, pin sense/configuration defaults, speaker and channel allocation, audio descriptors, multichannel/HBR controls, channel status override words, LPIB snapshot state, coding/format change flags, wireless display ID, keepalive, and pin capabilities.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` with SAD-style format/channel/rate/bitrate fields.
- Sink info fields for manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia input/output CRC result fields: `AZALIA_INPUT_CRC0_CHANNEL0` through `CHANNEL7`, `AZALIA_INPUT_CRC1_CHANNEL0` through `CHANNEL7`, `AZALIA_CRC0_CHANNEL0` through `CHANNEL7`, and `AZALIA_CRC1_CHANNEL0` through `CHANNEL7`.
- `AZALIA_F2_CODEC_INPUT_*` input endpoint converter and pin-control fields through the beginning of `MULTICHANNEL5_ENABLE`.

## Control Flow

There is no local control flow. The file contributes compile-time constants that external driver code includes and uses when composing or decoding memory-mapped register values.

Runtime behavior is indirect: call sites choose a register address from companion generated address headers, then use the `__SHIFT` and `MASK` macros in this header to pack fields into a 32-bit value, preserve unrelated bits during read-modify-write operations, or extract hardware status. Sequencing for PHY bring-up, PLL programming, VGA compatibility, ZCAL calibration, audio endpoint setup, CRC capture, or unsolicited Azalia status reporting is not encoded in this chunk.

## State and Data Model

All represented state is hardware register state. The chunk itself creates no RAM-backed variables and has no initialization side effects.

Each `__SHIFT` value is the least-significant bit position for a field. Each `MASK` value identifies the occupied bit range in a 32-bit register word. Full-register payloads use masks such as `0xFFFFFFFFL`; many single-bit controls use one-bit masks; wider fields encode counters, IDs, rates, capabilities, fuse values, PLL coefficients, descriptor bytes, and channel-status words.

Important visible hardware state groups are:

- PHY state: COMBOPHY TX power/readiness, link speed, lane resets, power gating, boost, margin/de-emphasis, RFU payloads, PLL frequency control words, fractional/SSC enable, calibration, loop/observe/debug settings, regulator controls, and PLL wrapper controls.
- Calibration state: ZCAL compensation enable, calibration wait, no-comparison modes, debug/DFX controls, fuse-derived ZCAL values, and override enable/value fields.
- Display compatibility state: VGA sequencer, CRT, graphics, and attribute controller bit layouts for legacy indexed register emulation or access.
- Audio state: Azalia converter stream format, channel mapping, digital audio flags, pin sense/configuration, speaker/channel allocation, multichannel/HBR controls, channel status overrides, audio descriptor tables, sink identification, LPIB snapshot/timer state, keepalive, wireless-display identification, and CRC result storage.

The COMBOPHY instance 3 TX fields are repeated for lanes 0-3 with the same field structure. PLL instance 2 and PLL instance 3 are also structurally parallel. This mirroring is part of the generated naming contract relied on by register table code.

## Dependencies

The visible lines have no direct C dependencies beyond the preprocessor. Their practical dependencies are generated-header contracts:

- Macro names must match register offset definitions in companion DCN 1.0 address headers.
- AMDGPU display helpers elsewhere depend on these exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when using generated register-access tables or `REG_GET`/`REG_UPDATE` style macros.
- Numeric values depend on the ASIC register database for DCN 1.0. This chunk does not provide access permissions, reset values, enumerated meanings, or register offsets.
- Conceptual dependencies include DisplayPort/HDMI PHY programming, PLL/link-clock rules, VGA register semantics, Azalia/HDA codec verbs and widget capabilities, HDMI/DP audio descriptors, channel status bits, and CRC result interpretation.

## Risks and Invariants

- This is hardware ABI metadata. A one-bit error in a shift or mask can silently program the wrong hardware field or read a wrong status bit.
- `__SHIFT` and `MASK` pairs must remain consistent. For example, a field shifted to bit 16 must have a mask covering the same field width starting at bit 16.
- Generated macro names are API. Renaming a macro can break consumers even when the numeric value is unchanged.
- Mirrored blocks should stay structurally parallel unless the ASIC database intentionally differs. Relevant mirrored groups in this chunk include PLLREGS2/PLLREGS3, COMBOPHYTXREGS3 lane 0-3, repeated RFU full-word registers, Azalia channel CRC registers, and multichannel enable fields.
- Reserved/RFU fields are exposed as masks but should not be inferred to be safe software controls. They may be read-only, write-ignored, fuse/debug-only, or require undocumented sequencing.
- PHY and PLL controls are hardware-sensitive. Incorrect writes to power, reset, boost, fractional-N, SSC, calibration, loop, regulator, or wrapper fields can destabilize display link bring-up.
- Azalia control/status fields mix capabilities, configuration, status, and snapshot/CRC values. External users must preserve documented read-only and write-one-to-clear behavior, which is not visible in this `_sh_mask` slice.
- The chunk contains partial register groups at both ends, so validating field completeness or duplicate/missing masks requires neighboring chunks.

## Unresolved Cross-Chunk References

- `DC_COMBOPHYTXREGS2_CMD_BUS_GLOBAL_FOR_TX_LANE3` begins before line 44723. This chunk only includes its final mask definitions, not the earlier shift definitions or first masks.
- The surrounding `dce_dc_combophy_dc_combophytxregs2_dispdec` address block begins before this range, along with lane 2 and most lane 3 TX controls.
- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL5_ENABLE` continues after line 47413 with at least its remaining `CHANNEL_ID` shift and matching masks.
- Later input endpoint fields after `MULTICHANNEL5_ENABLE`, such as likely remaining odd multichannel controls, LPIB/input status, infoframe, and channel-status blocks, are outside this chunk.
- Register offsets, access modes, reset values, enumerated field values, and legal programming sequences are not present here; they must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.


### chunk_60b76e4d4897_0020 lines 47414-49861

# Chunk Research: chunk_60b76e4d4897_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 47414-49861

## Scope

This chunk is a generated-style AMD DCN 1.0 register bitfield header slice. It contains only preprocessor constants: each hardware register field is exported as a `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro pair. There are no C functions, structs, static objects, executable statements, or local include directives in this line range.

The visible range covers display audio/Azalia register definitions:

- The tail of `AZALIA_F2_CODEC_INPUT_PIN_*` definitions from multichannel pin controls through input status, infoframe, channel status, audio widget capabilities, and pin capabilities.
- `addressBlock: azroot_f2codecind`, covering root/function codec parameters and controls such as vendor/device ID, revision ID, node counts, power state, subsystem ID response bytes, converter synchronization, reset, supported rates, stream formats, and power states.
- `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`, defining identical FIFO and latency counter fields for streams 0 through 15.
- `addressBlock: azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and `azf0endpoint2_endpointind`, each defining a complete endpoint audio converter/pin macro block.
- The beginning of `addressBlock: azf0endpoint3_endpointind`, from converter audio widget capability through `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` masks; this endpoint continues beyond the chunk.

## APIs And Exports

The public surface is the macro namespace consumed by DCN 1.0 display code and shared register helper macros. Important exported macro groups include:

- `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_*`: input-pin multichannel control, LPIB snapshot/control, input activity/status, channel layout, channel-status words, and infoframe fields. These expose bit locations for audio input pin state and HDMI/DP audio metadata.
- `AZALIA_F2_CODEC_ROOT_PARAMETER_*` and `AZALIA_F2_CODEC_FUNCTION_*`: codec root/function register fields. These include power-state request/actual bits, clock-stop capability, reset, subordinate node counts, function group type, supported size/rate fields, stream-format fields, and power-state support fields.
- `AZF0STREAM<N>_AZALIA_*` for `N = 0..15`: per-stream FIFO sizing and latency accounting fields. Each stream block exports `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, `MAX_LATENCY_SUPPORT`, latency-counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- `AZF0ENDPOINT<N>_AZALIA_F0_CODEC_CONVERTER_*` for `N = 0..3` in this chunk, though endpoint 3 is partial. Converter fields include audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC delta min/max counters.
- `AZF0ENDPOINT<N>_AZALIA_F0_CODEC_PIN_*` for endpoints 0 through 2 and the first part of endpoint 3. Pin fields include audio widget capabilities, pin capabilities, unsolicited response setup, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0 through 13, multichannel enables, lip-sync response, HBR response, sink info, hot-plug control, configuration default, channel-status override bytes, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, audio enable status, and audio interrupt-status fields.

The file-level API contract is numeric and compile-time only: downstream code uses these masks and shifts to compose values, extract fields from MMIO reads, or populate register description tables. The macros do not enforce types, ranges, or register access ordering.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declaration order, grouped by generated comments naming hardware address blocks and registers. Consumers supply runtime control flow elsewhere by including this header and passing the macro values to register read/write helpers.

The logical hardware flow implied by the macro groups is:

1. Root/function codec state identifies codec capabilities and power/reset state through `AZALIA_F2_CODEC_*` fields.
2. Stream blocks expose FIFO capacity and latency counters for each Azalia stream index.
3. Endpoint blocks describe per-display-audio endpoint capabilities and controls, from converter format/stream binding to pin capabilities, sink metadata, multichannel layout, LPIB snapshots, and interrupt status.

Because the line range is declarative, any sequencing requirements such as resetting counters before reading latency counts, locking LPIB snapshots before reading LPIB/timer values, acknowledging format-change status, or handling audio enable/disable interrupts must be implemented by consumers outside this chunk.

## State And Data Semantics

The macros describe bit-level state in 32-bit hardware registers. Common patterns visible in this chunk:

- Single-bit enable/status fields use masks such as `0x00000001L`, `0x00000010L`, or high-bit masks such as `0x80000000L`.
- Multi-bit fields are packed on nibble/byte boundaries for channel IDs, sample rates, channel allocation, speaker allocation, configuration defaults, sink description bytes, and IEC 60958 channel-status override data.
- Full-register fields use `0xFFFFFFFFL`, for example LPIB, timer snapshots, vendor/device IDs, stream formats, GTC counter deltas, and latency counters.
- Stream blocks 0 through 15 are structurally identical, so the stream number in the macro prefix is the only visible differentiator.
- Endpoint blocks 0 through 2 are structurally identical in this range, suggesting table-driven or generated consumers may map endpoint index to register prefix. Endpoint 3 follows the same structure until the chunk boundary, but its remaining fields are not visible here.
- Audio descriptor registers 0 through 13 have repeated fields for `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and descriptor byte data. Descriptor 0 additionally exposes `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel pin control is split into packed even-channel pairs (`MULTICHANNEL01`, `23`, `45`, `67`) and an `ENABLE2` variant for odd channel IDs on complete endpoint blocks.

No mutable C state is declared. The real mutable state is in the hardware registers whose field layouts are represented by these constants.

## Dependencies And Integration

This header is part of `drivers/gpu/drm/amd/include/asic_reg/dcn/` and is included by several DCN 1.0 display implementation files, including DC IRQ, GPIO, translation, and resource code. This chunk has no local textual include dependencies, but it depends conceptually on companion generated address/register definition headers that provide the base register offsets corresponding to these mask/shift names.

The macro naming follows the broader AMDGPU ASIC register convention:

- Register offset headers define register addresses.
- `_sh_mask.h` headers define field shifts and masks.
- Register helper code combines address, mask, and shift constants to read, write, update, and decode fields.

The visible macro names also mirror similar generated blocks in other ASIC generation headers, so downstream code may rely on name stability across DCN/DCE variants.

## Risks

- Header-only generated data is brittle: a single incorrect mask or shift compiles cleanly but can program the wrong hardware bits at runtime.
- Repeated endpoint and stream blocks create copy/paste or generator drift risk. Endpoint 0 through 2 appear complete in this chunk, while endpoint 3 is cut off at the chunk boundary; validation must compare endpoint 3 against its continuation.
- Many fields are not self-validating. For example, packed sample rates, channel IDs, speaker allocations, sink info bytes, and IEC 60958 status override fields require consumer-side range discipline.
- `MASK` constants use an `L` suffix. Their signedness/width depends on C implementation details for `long`, though Linux builds on supported architectures normally handle these as intended. Consumers should still avoid assuming signed arithmetic semantics.
- Because no access policy is encoded here, fields that likely have write-one-to-clear, lock/snapshot, interrupt-mask, or hardware-owned semantics can be misused if consumer code treats all masks as ordinary read/write bits.
- This chunk contains audio and display-link-adjacent state, so regressions can surface as HDMI/DP audio format issues, missing hotplug audio state, incorrect channel layout, broken HBR/non-audio signaling, or latency accounting errors rather than compile failures.

## Unresolved Cross-Chunk References

- The chunk begins immediately after earlier `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL*` and HBR definitions. The full input-pin multichannel sequence and any preceding address-block context are in the previous chunk.
- The `AZF0ENDPOINT3_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` block is only partially visible through its masks at line 49861. Endpoint 3 fields after this point, including likely lip-sync, HBR, sink info, hot-plug, configuration, LPIB, format-change, and audio interrupt status registers, must be resolved in the next chunk.
- Base register offsets for every macro in this chunk are not present here. They should be in companion generated register headers for DCN 1.0 and are required to understand actual MMIO addresses.
- Runtime consumers are outside this chunk. Inclusion sites show this header is used by DCN 1.0 IRQ/GPIO/resource code, but the specific audio endpoint users and register access order are not visible in this line range.
- Other chunks of this same file define unrelated DCN mask/shift surfaces and may share naming patterns or helper assumptions used when synthesizing the final per-file report.


### chunk_d0265d3c832c_0021 lines 49862-52234

# Chunk Research: chunk_d0265d3c832c_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 49862-52234

## Scope

This chunk is a generated AMD DCN 1.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for bit-field shifts and masks in Azalia function-0 endpoint register blocks. There are no functions, structs, executable statements, inline helpers, or conditional preprocessor branches in the requested range.

The range starts in the middle of endpoint3 pin-control definitions and continues through full endpoint4, endpoint5, endpoint6 blocks, then into endpoint7. It ends at `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT__LPIB_TIMER_SNAPSHOT__SHIFT`, before that endpoint block completes.

## APIs And Data Defined

The public API of this chunk is a large set of preprocessor names used by AMD display/audio register access code. Each register field is represented as a pair of constants:

- `...__FIELD__SHIFT` gives the bit offset.
- `...__FIELD_MASK` gives the unshifted 32-bit register mask with an `L` suffix.

The visible definitions are grouped by endpoint prefix:

- `AZF0ENDPOINT3_`: 204 definitions, beginning with the tail of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` and covering sink info, hot-plug, unsolicited response force, configuration default, multichannel mode/enable2, IEC 60958 channel-status override registers, LPIB/status fields, coding type, format change, wireless-display identification, remote keepalive, and audio interrupt status.
- `AZF0ENDPOINT4_`, `AZF0ENDPOINT5_`, `AZF0ENDPOINT6_`: 470 definitions each, each containing the same full register pattern for converter parameters/controls, pin parameters/controls, audio descriptors 0-13, multichannel controls, sink metadata, hot-plug and unsolicited-response controls, channel-status overrides, LPIB/status fields, remote keepalive, and audio enable/interrupt status.
- `AZF0ENDPOINT7_`: 433 definitions, covering the full converter and pin-control pattern through `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`, with later endpoint7 status/control definitions continuing after this chunk.

Important register groups visible in the chunk include:

- Converter capability/control fields: audio widget capabilities, converter format, stream/channel IDs, digital converter status, supported stream formats, size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin capability/control fields: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, audio descriptors, multichannel enable modes, lipsync, HBR, sink info, hot-plug control, configuration default, and digital output status.
- HDMI/DP audio metadata fields: manufacturer/product IDs, sink descriptions, port IDs, IEC 60958 channel-status override fields, coding type, format-change reason/response, wireless display identification, and remote keepalive.
- Runtime status/interrupt fields: audio enable status, enabled/disabled/format-changed interrupt flags, interrupt masks, and interrupt type fields.

## Control Flow

There is no local control flow. These macros are consumed by other code at compile time when building register values or decoding MMIO/register-indirect reads.

The implied runtime flow is outside this chunk:

1. Driver code selects an Azalia endpoint index/data MMIO pair, using offset macros from sibling generated headers.
2. It reads or writes an indexed Azalia codec register for endpoint3 through endpoint7.
3. It applies the `__SHIFT` and `_MASK` constants from this file through register helper macros or manual bit operations.
4. The hardware register value controls or reports display audio capabilities, sink metadata, stream format, interrupt state, or channel-status override behavior.

## State And Data Effects

The chunk itself owns no storage and mutates no state. Its values affect hardware state indirectly when included by code that writes Azalia endpoint registers.

State represented by these constants includes:

- Audio stream/converter configuration: format, stream/channel IDs, digital converter enable/status bits, GTC embedding, and timing deltas.
- Pin and sink state: presence/pin sense, widget control, speaker/channel layout, ELD-like sink info fields, lipsync values, HBR capability/enable bits, hot-plug audio enable state, and configuration-default pin metadata.
- Channel mapping and IEC 60958 channel-status state: multichannel pair/single-channel enable and mute bits, channel IDs, sampling frequency, word length, clock accuracy, CGMS-A, MPEG surround, and per-channel numbers.
- Interrupt/status state: audio enabled, disabled, and format-changed flags, masks, and type fields.
- LPIB state: snapshot lock, cyclic buffer wrap count, LPIB value, and timer snapshot value.

## Dependencies

This file depends on standard C preprocessor inclusion only. It is a generated companion to other AMD ASIC register headers, especially:

- Offset/address headers that define `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX`, `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_DATA`, and `ixAZF0ENDPOINT*_...` indexed register IDs.
- Register helper macros elsewhere in the AMD DRM tree that combine `SHIFT` and `MASK` constants for field packing/unpacking.
- Higher-level DCN/DCE audio code that knows which endpoint maps to a given display link, stream, or connector.

No include directives or type dependencies are visible in this range.

## Risks And Invariants

- Boundary integrity matters. Line 49862 starts inside endpoint3 `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, whose first shifts and the audio descriptor context are above this chunk. Line 52234 is inside endpoint7 `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`; the mask and the remaining endpoint7 definitions are below this chunk.
- These macros are positional generated hardware contracts. A wrong shift or mask may silently program the wrong bit field, decode status incorrectly, or disturb reserved bits in hardware registers.
- Many endpoint4, endpoint5, endpoint6, and endpoint7 blocks are near duplicates with only the endpoint number changed. Copy/generation drift between endpoints would be hard to catch by compiler diagnostics because all names remain valid macros.
- Several fields occupy high bits, including masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers should treat register values as unsigned-width hardware words to avoid sign-extension surprises on unusual build assumptions.
- The chunk defines only shifts and masks, not valid enumerated values. Callers must still know legal encodings for formats, sample rates, connection types, pin defaults, interrupt types, and channel-status values.
- Register names imply indexed Azalia endpoint access. Using these field masks with the wrong endpoint index/data pair or with non-DCN 1.0 offset headers can target the wrong hardware register despite matching field layouts.

## Unresolved Cross-Chunk References

- The beginning of endpoint3 register definitions, including the start of `CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, is in the previous chunk.
- The completion of endpoint7 `CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` and later endpoint7 definitions are in the next chunk.
- The corresponding address/offset macros for these register names are not in this file range.
- The driver call sites that read/write these fields, and any helper macros that pack or unpack fields, are outside this chunk.
- The generator or canonical hardware register database for `dcn_1_0_sh_mask.h` is not visible here, so the source of truth for validating individual bit positions is outside the requested range.


### chunk_583bd55c4473_0022 lines 52235-54345

# Chunk Research: chunk_583bd55c4473_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`
Line range: 52235-54345

## Scope

This chunk is the tail of a generated AMD DCN 1.0 register shift/mask header. It contains only preprocessor constants: no functions, structs, executable statements, or runtime branches. The public surface is the macro namespace exported to C code that programs or decodes DCN Azalia audio codec registers.

The first visible line is the final mask macro for `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`, so the chunk starts in the middle of the preceding `AZF0ENDPOINT7` output/pin endpoint section. It then defines the remaining `AZF0ENDPOINT7` audio status macros, all `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` input endpoint mask/shift macros, and ends the include guard with `#endif`.

## APIs and Macro Surface

The API provided by this chunk is a large set of `#define` constants following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible `AZF0ENDPOINT7` tail covers:

- `CODEC_PIN_CONTROL_CODING_TYPE`: `CODING_TYPE`.
- `CODEC_PIN_CONTROL_FORMAT_CHANGED`: format change flag, ack/UR enable, reason, and response.
- `CODEC_PIN_CONTROL_WIRELESS_DISPLAY_IDENTIFICATION`: wireless display identification field.
- `CODEC_PIN_CONTROL_REMOTE_KEEPALIVE`: keepalive enable and capability.
- `AUDIO_ENABLE_STATUS`: audio enable status.
- `AUDIO_ENABLED_INT_STATUS`, `AUDIO_DISABLED_INT_STATUS`, `AUDIO_FORMAT_CHANGED_INT_STATUS`: flag, mask, and type fields for audio enable/disable/format-change interrupts.

The primary body repeats the same register families for each input endpoint block:

- Address blocks: `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint7_inputendpointind`.
- Converter parameter/control registers:
  - `CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `CODEC_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`
  - `CODEC_INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`
  - `CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
  - `CODEC_INPUT_CONVERTER_PARAMETER_STREAM_FORMATS`
  - `CODEC_INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`
- Input pin parameter/control registers:
  - `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`
  - `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`
  - `CODEC_INPUT_PIN_CONTROL_WIDGET_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE`
  - `CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_HBR`
  - `CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`
  - `CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`
  - `CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`
  - `CODEC_INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_LPIB`
  - `CODEC_INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`
  - `CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`
  - `CODEC_INPUT_PIN_CONTROL_INFOFRAME`

Representative fields include audio widget capability bits (`DIGITAL`, `POWER_CONTROL`, `CONNECTION_LIST`, `TYPE`), converter format fields (`NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, sample base rate/multiple/divisor, `STREAM_TYPE`), digital converter status bits (`DIGEN`, validity/configuration flags, copy/non-audio/professional flags, category code, keepalive), pin capabilities (`HDMI`, `DP`, jack/presence/impedance capabilities), per-channel multichannel enable/mute/channel-id fields for channels 0-7, hot-plug/audio-enabled status, unsolicited response forcing, configuration-default topology fields, LPIB snapshot values, input activity/status, and HDMI/DP audio infoframe fields.

## Control Flow

There is no runtime control flow. The only structural flow is textual generation order:

1. Finish the visible tail of `AZF0ENDPOINT7` pin/audio status definitions.
2. Emit eight nearly identical `AZF0INPUTENDPOINT<n>` address-block sections.
3. Close the header guard with `#endif` at line 54345.

Any behavioral meaning comes from downstream register accessor code that combines these masks and shifts with MMIO reads/writes. This chunk itself performs no reads, writes, validation, or dispatch.

## State and Data Model

The state model is hardware register state encoded as bitfields. The macros define bit positions and masks for 32-bit register values. The chunk does not store state, but it documents how callers can extract or set state in:

- Audio stream format and stream/channel IDs.
- Digital converter enable/status and keepalive fields.
- Input pin presence, impedance, widget enablement, and hot-plug/audio-enable state.
- Multichannel routing state for channel slots 0-7.
- LPIB position/timer snapshots and cyclic-buffer wrap count.
- Input activity and channel-layout infoframe status.

Most fields use one-bit masks, small contiguous nibble/byte masks, or full-register masks such as `0xFFFFFFFFL` for `STREAM_FORMATS`, `LPIB`, and `LPIB_TIMER_SNAPSHOT`.

## Dependencies

This header depends on the surrounding generated DCN register ecosystem:

- The corresponding address/offset header is needed to map each register name to an MMIO or indexed-register address. This file only provides shift and mask values.
- Downstream AMD DRM/DCN audio code must use matching register names and field names. These macros are not useful without the register access helpers that apply masks and shifts.
- The include guard opened earlier in the file is closed by this chunk's final `#endif`; this chunk therefore depends on prior chunks for the guard start and earlier register definitions.
- The macro naming implies DCN 1.0 Azalia audio codec hardware semantics; consumers must not mix these masks with a different ASIC generation unless the generated register contract is known to match.

## Risks

- Because this is generated, manual edits are high risk. A single wrong shift or mask silently corrupts hardware register programming or decoding.
- The sections for input endpoints 0-7 are intentionally repetitive. Copy/paste or generation drift between endpoint instances would be hard to notice in review and could affect only one connector/input path.
- Some masks use the `L` suffix and include high-bit values such as `0x80000000L` and `0xF0000000L`. Downstream code should use unsigned-width-aware operations to avoid sign-extension surprises on platforms where `long` width or signed promotion matters.
- The chunk boundary starts mid-register group at line 52235. Any report or tool that treats this chunk as self-contained would miss the corresponding `LPIB_TIMER_SNAPSHOT__SHIFT` line and earlier `AZF0ENDPOINT7` context.
- The header ends at line 54345. Appending additional generated macros after this line would require moving the include-guard close.

## Unresolved Cross-Chunk References

- The beginning of the `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_LPIB_TIMER_SNAPSHOT` group is in the previous chunk; only its mask line is visible here.
- The include guard name and all earlier global/common register sections are outside this chunk.
- The address definitions for every register named here are outside this file or in earlier/later generated headers, so this chunk cannot identify concrete register offsets.
- Runtime users of these masks are not visible in this slice. Cross-reference with AMD DCN Azalia audio programming code is needed to determine which fields are read-only status, writeable control, write-one-to-clear interrupt flags, or hardware-latched snapshots.

