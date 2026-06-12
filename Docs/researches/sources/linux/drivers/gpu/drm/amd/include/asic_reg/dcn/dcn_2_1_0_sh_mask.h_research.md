# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8baa441d23f1_0001: lines 1-2453
- chunk_41b9c2543aad_0002: lines 2454-4728
- chunk_323c591f45e3_0003: lines 4729-7159
- chunk_61e382535de5_0004: lines 7160-9806
- chunk_697950b48fd9_0005: lines 9807-12317
- chunk_01456c2b48de_0006: lines 12318-14832
- chunk_6c4a4d5d0543_0007: lines 14833-17363
- chunk_e40c66bc5f78_0008: lines 17364-19867
- chunk_2277708d6e0f_0009: lines 19868-22391
- chunk_c8bf36cfdddf_0010: lines 22392-24877
- chunk_623f1b917214_0011: lines 24878-27479
- chunk_9e0d6faf7281_0012: lines 27480-29939
- chunk_63dfc1cfd3f7_0013: lines 29940-32397
- chunk_c6d0eb155369_0014: lines 32398-34768
- chunk_c3ba975b9df7_0015: lines 34769-37167
- chunk_ea02f5e9789f_0016: lines 37168-39597
- chunk_d329ceda3e19_0017: lines 39598-42024
- chunk_0eee5a834413_0018: lines 42025-44412
- chunk_a5bd21ac3668_0019: lines 44413-46869
- chunk_1cb2a3ce5789_0020: lines 46870-49443
- chunk_f9ea479ab4bc_0021: lines 49444-51920
- chunk_7a5cc0359c02_0022: lines 51921-54290
- chunk_70b64247f764_0023: lines 54291-56556
- chunk_c5a64fa23ec2_0024: lines 56557-56648

## Synthesized Findings

### chunk_8baa441d23f1_0001 lines 1-2453

# Chunk Research: chunk_8baa441d23f1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 1-2453

## Scope

This chunk is the opening slice of a generated-style AMD DCN 2.1.0 register shift/mask header. It contains the license, include guard start, address-block comments, and 2,157 `#define` constants mapping hardware register fields to bit shifts and masks. There are no functions, structs, enums, storage objects, inline helpers, or executable statements in this range.

The visible API is entirely preprocessor metadata for display hardware register fields. Each register field is represented by paired macros named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk begins with VGA/MMHUBBUB display-decode fields, covers a large DCCG clock/control surface, continues through DCCG/DMU perfmon blocks, RBBMIF timeout fields, display power-gating fields, DMU miscellaneous fields, and the start of DMCU register/interrupt fields. The chunk ends in the middle of the `DMCU_INTERRUPT_TO_UC_EN_MASK` register definition, so the final register in this range is incomplete.

## APIs And Data Defined

The macros export bit positions and masks consumed by AMDGPU/DC register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, and field table builders. The file does not define register offsets; it must be paired with the matching DCN 2.1.0 offset header and register-descriptor tables.

Major visible register families:

- VGA/MMHUBBUB fields: `VGA_MEM_WRITE_PAGE_ADDR`, `VGA_MEM_READ_PAGE_ADDR`, `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_HDP_CONTROL`, `VGA_CACHE_CONTROL`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA status/interrupt/clear registers, `VGA_MAIN_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`, and `VGA_SOURCE_SELECT`.
- DCCG main fields: PHYPLL A-E pixel-clock resync controls, DisplayPort DTO DBUF enables, DPREFCLK/REFCLK controls and CGTT delay fields, DCCG perfmon clock enables, deep-sleep DTO fields, GTC DTO/current fields, DSC/DPP clock DTO parameters, millisecond/microsecond time-base dividers, DISPCLK frequency-change control, global memory power request control, and DCCG gate-disable fields.
- DCCG output timing/clock fields: OTG0-OTG3 pixel-rate controls, DP DTO phase/modulo fields for DTO0-DTO3, OTG PHYPLL pixel-rate controls, DPPCLK DTO controls, DCCG vsync latch values for OTG0-OTG5, vsync counter control/interrupt fields, symbol-clock force-disable and clock-enable fields, DCCG soft reset fields, audio DTO source/phase/module fields, and test clock selection.
- DFS and perfmon fields: `DENTIST_DISPCLK_CNTL` plus complete `DC_PERFMON0` and `DC_PERFMON1` counter/control/value register fields under DCCG, and `DC_PERFMON2` fields under DMU.
- PLL reserved fields: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, each exposing a full 32-bit reserved mask.
- RBBMIF fields: timeout delay/hold, timeout client status words, interrupt status/ack/mask, timeout-disable bits for clients 0-37, and status flags for state/read-timeout/FIFO/invalid-access reporting.
- DC power-gating fields: domain config/status fields for domains 0-7 and 16-18, interrupt status fields for domains 0-21, interrupt control fields for domains 0-21, and `DC_IP_REQUEST_CNTL`.
- DMU miscellaneous fields: pipe disable and DMCUB enable, DMU clock-gating/status, DMU memory power state/control for DMCU ERAM/IRAM, DMCU-SMU/static-screen interrupt fields, SMU interrupt control, and forced deep-sleep allowance.
- DMCU fields: microcontroller reset/enable/status, firmware and program-counter address registers, firmware checksum registers, ERAM/IRAM host access controls/data registers, event trigger fields, UC internal interrupt status, static-screen interrupt status/clear fields, DMCU interrupt status fields, DMCU interrupt status 1 fields, host interrupt-enable masks, and the beginning of interrupt-to-UC enable masks.

Repeated instance patterns are prominent. VGA display pipes are represented as `D1VGA_CONTROL` through `D6VGA_CONTROL`; OTG/DTO fields are replicated for OTG0-OTG5 and DTO0-DTO3; DPP and DSC clocks use numbered DTO fields; DCPG interrupt/control fields group domains across multiple 32-bit registers.

## Control Flow

There is no runtime control flow. The only preprocessor control flow visible is the opening include guard:

- `#ifndef _dcn_2_1_0_SH_MASK_HEADER`
- `#define _dcn_2_1_0_SH_MASK_HEADER`

There are no conditional feature branches inside this chunk. Runtime sequencing is imposed by consumers that include this header and use these macros while programming hardware registers.

The generated ordering follows hardware address blocks:

1. VGA/MMHUBBUB display decode fields.
2. DCCG display clock generator fields.
3. DCCG DFS, perfmon, and PLL-reserved fields.
4. DMU RBBMIF timeout/status fields.
5. DMU DC power-gating fields.
6. DMU perfmon and miscellaneous fields.
7. DMCU control, memory, interrupt, and interrupt-enable fields.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read or write MMIO, manipulate locks, poll status, or update driver objects.

The constants indirectly control hardware state when used by consumer code:

- VGA fields influence legacy VGA aperture paging, display blanking/sync behavior under sequencer reset, cache/page selection, status/interrupt handling, QoS, and source selection.
- DCCG fields influence display/reference/pixel/symbol clocks, DTO programming, clock gating, soft resets, deep-sleep clocks, GTC current counters, audio DTO generation, vsync latch/counter behavior, and perfmon selection.
- DCPG and DMU fields influence display power-domain requests, power-up/down interrupt reporting, DMU clock/memory power state, SMU interrupts, and DMCU firmware/host-memory access.
- DMCU fields influence the display microcontroller reset/enable state, firmware loading addresses/checksums, ERAM/IRAM access, microcontroller interrupt routing, static-screen events, vblank/range-timing update interrupts, and DCPG interrupt forwarding.

Because these macros encode low-level field layout, a wrong shift or mask can make otherwise correct register access code update the wrong bit, lose adjacent fields, fail to clear an interrupt, or poll the wrong status bit.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` is the expected companion offset header; this chunk supplies field positions/masks but not `mm<REGISTER>` offsets.
- DCN 2.1 display code includes this header directly, including `display/dmub/src/dmub_dcn21.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, `display/dc/resource/dcn21/dcn21_resource.c`, `display/dc/gpio/dcn21/hw_translate_dcn21.c`, and `display/dc/gpio/dcn21/hw_factory_dcn21.c`.
- Shared DCE/DMCU helper code refers to registers visible in this chunk, notably `DMCU_INTERRUPT_TO_UC_EN_MASK` through DMCU register tables and update calls in `display/dc/dce/dce_dmcu.c` and `display/dc/dce/dce_dmcu.h`.
- Older AMDGPU paths also use VGA field names such as `VGA_RENDER_CONTROL__VGA_VSTATUS_CNTL_MASK`, so the macro namespace is not purely local to DCN 2.1 display code.
- Register access helper macros depend on exact naming: the register name and field name are combined to locate `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The external hardware register database or ASIC specification is an implicit source of truth. This source chunk alone cannot prove the field values match silicon behavior.

## Risks And Invariants

- The main invariant is that every field has a correct shift/mask pair. A mask must cover the width implied by the hardware field and align with the matching shift.
- Some fields intentionally alias bits for status and clear semantics. Examples include interrupt status/clear pairs in DCCG vsync and DMCU interrupt registers where `*_OCCURRED`, `*_STATUS`, and `*_CLEAR` may share bit positions. Consumers must know whether a bit is read-only, write-one-to-clear, mask, or enable.
- Macro names are global after inclusion. Including incompatible ASIC-family shift/mask headers in one translation unit can cause duplicate names or wrong field layouts if the offset/header pairing is inconsistent.
- The header is highly repetitive. Generation or copy errors are hard to notice because many fields differ only by instance number, domain number, or direction such as power-up versus power-down.
- Clocking and reset fields are high impact. Incorrect DCCG gate-disable, soft-reset, DTO, DISPCLK frequency-change, or PHYPLL pixel-clock masks can cause display bring-up failures, bad link timing, hangs in polling code, or incorrect perfmon readings.
- Power and interrupt fields are stateful even though this header is not. Incorrect DCPG, DMU, or DMCU interrupt masks can leave interrupts stuck, fail to wake/power domains, or route events to the host or microcontroller incorrectly.
- Reserved PLL macro fields expose full 32-bit masks. Consumer code must still avoid interpreting reserved registers without hardware-specific guidance.
- The chunk begins at the start of the file, but it does not include the closing `#endif`; syntax validity of the full header depends on later chunks.

## Unresolved Cross-Chunk References

- The file-level include guard opened in this chunk is closed after line 2453.
- `DMCU_INTERRUPT_TO_UC_EN_MASK` is incomplete at the chunk boundary. This chunk includes only its shift macros through `DCPG_IHC_DOMAIN5_POWER_UP_INT_TO_UC_EN__SHIFT`; its remaining shift macros and mask macros are in the next chunk.
- Later chunks are needed for the rest of the DMCU interrupt-enable surface, any additional DCN 2.1.0 register blocks, and the final header termination.
- Offset definitions for all visible registers are outside this file, likely in the matching `dcn_2_1_0_offset.h` oversized file.
- Runtime register sequencing, delays, lock ordering, polling behavior, and firmware loading logic live in consumer C files and hardware documentation, not in this macro-only header slice.


### chunk_41b9c2543aad_0002 lines 2454-4728

# Chunk Research: chunk_41b9c2543aad_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 2454-4728

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header segment. It contains preprocessor constants only: no functions, types, inline helpers, declarations, or executable statements. The constants describe bit positions and bit masks for DMCU, DMCUB/DPRX, display interrupt, GPU timer, and interrupt destination registers.

The range starts in the middle of the `DMCU_INTERRUPT_TO_UC_EN_MASK` block, at the domain power-down, vblank, static-screen shift definitions and the block's mask definitions. It ends in the middle of `DMU_INTERRUPT_DEST`, after only the first seven destination shift fields. The complete meaning of both boundary blocks depends on adjacent chunks.

## APIs and Data Interfaces

The visible API is a macro interface consumed by AMDGPU/DC register access code. Each register field is represented by one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, giving the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the field's bit mask within a 32-bit register value.

All visible `#define` entries in this range follow that shift/mask pattern. The chunk contains 2,195 macro definitions grouped under comment headers that name the associated register. Major exported macro groups include:

- DMCU interrupt routing: `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, `_2`, `_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, `_CONT2`, and status/count variants.
- DMCU scratch, interrupt count, firmware checksum sample byte positions, microcontroller clock gating, and master/slave communication byte registers.
- DMCU performance-monitor interrupt status, enable, and XIRQ selection registers for DMU, DIO, DCCG, HUBP, HUBBUB, DPP, WB, OPP, OPTC, and related blocks.
- DPRX interrupt status, enable, and XIRQ selection for stream, DPHY, AUX, I2C, CPU, and timeout events.
- Display interrupt status chain registers `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE24`.
- GPU timer start/read fields for `V_UPDATE`, `VSTARTUP`, `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.
- Interrupt destination registers beginning with complete `DCCG_INTERRUPT_DEST` and a partial `DMU_INTERRUPT_DEST`.

These macros are not self-contained register addresses. They depend on companion address and offset headers for `dcn_2_1_0`; consumers combine the address macro with these field masks/shifts through register helper macros elsewhere in the AMD display driver.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated header layout:

1. Complete the previous chunk's `DMCU_INTERRUPT_TO_UC_EN_MASK` register block.
2. Define related DMCU interrupt enable and XIRQ selection blocks.
3. Define DMCU communication and performance-monitor status/routing blocks.
4. Define DPRX interrupt status/routing blocks.
5. Define DMCU continued interrupt status/routing blocks.
6. Enter the `dce_dc_dmu_ihc_dispdec` address block and enumerate GPU timer and display interrupt status chains.
7. Define destination-selection masks for DCCG and begin DMU destination-selection fields.

The display interrupt status chain uses explicit continuation bits, for example `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE_MASK` and later `DISP_INTERRUPT_STATUS_CONTINUE<N>__DISP_INTERRUPT_STATUS_CONTINUE<N+1>_MASK`. Runtime interrupt handlers outside this file must walk or test those continuation registers using the appropriate address definitions.

## State and Invariants

This header encodes hardware register layout state as compile-time constants. Important invariants visible in the chunk:

- Shift and mask values must match the ASIC register specification exactly; a one-bit error changes hardware behavior.
- Many status registers define `*_OCCURRED` and `*_CLEAR` fields at the same shift and mask, indicating write-one-clear or dual-purpose status/clear semantics.
- Several enable and XIRQ-selection registers mirror the same event set as corresponding status registers. Examples include DMCU interrupt status versus `TO_UC_EN_MASK` and `TO_UC_XIRQ_IRQ_SEL` families, and DPRX status versus DPRX enable/XIRQ selection families.
- Continuation fields use bit 31 (`0x80000000L`) to signal that later display interrupt status registers may contain additional events.
- Most register fields are single-bit events or route selectors, but byte communication registers expose four 8-bit fields and GPU timer start-position registers pack multiple 3-bit fields at four-bit intervals.
- The `DC_GPU_TIMER_START_POSITION_FLIP` and `FLIP_AWAY` blocks include D1-D8 fields, while several other timer start-position blocks include only D1-D6 fields.
- Generated naming and spelling are part of the interface, including apparent typos such as `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` and `SET_V_TOTAL_MIN_EVENT_OCCURED_INT`. Consumers may rely on those exact macro names.

## Dependencies

Direct dependencies are preprocessor-level and structural:

- This file is included by AMD display code that targets DCN 2.1 ASIC registers.
- Companion generated headers in the same `asic_reg/dcn` area provide register addresses, offsets, and possibly base index constants; this chunk provides only masks and shifts.
- Register helper macros outside this file likely use these constants with patterns such as read/modify/write, field extraction, and field composition.
- Hardware and firmware interfaces depend on the same event taxonomy: DMCU, DMCUB inbox/outbox, DPRX, DCPG power domains, DCCG, HUBP, DPP, DSC, AUX, HPD, DP training, audio endpoint, and display timing events.

The line range includes an `addressBlock: dce_dc_dmu_ihc_dispdec` comment before the GPU timer and display interrupt status families. That marks a generated grouping boundary, but not a C language scope.

## Risks

- Manual edits are high risk. These values are generated hardware ABI constants, and incorrect masks or shifts can route interrupts incorrectly, fail to clear status bits, or write unintended fields.
- Boundary interpretation is risky because the chunk begins and ends inside register blocks. A merged report should reconcile the missing beginning of `DMCU_INTERRUPT_TO_UC_EN_MASK` and the remaining `DMU_INTERRUPT_DEST` fields.
- Apparent duplicate shifts are intentional in status/clear pairs. Deduplication or "cleanup" would break the semantic mapping.
- Apparent spelling errors in macro names may be generated from register specs and are API-stable for consumers. Renaming them would break builds.
- Display continuation chains are easy to misuse: ignoring the bit-31 continuation fields would make downstream interrupts invisible.
- Some event families include more instances than older code might expect, such as HUBP/DPP indices through 7, DCPG domains through at least 21, display continuations through 24, and DSC/DMCUB events near the end of this range.

## Unresolved Cross-Chunk References

- Lines before 2454 contain the start of `DMCU_INTERRUPT_TO_UC_EN_MASK`, including ABM, MCP, static-screen, external software, and power-up shift fields. This chunk only completes later shifts and the masks.
- Lines after 4728 contain the rest of `DMU_INTERRUPT_DEST`, including additional DMCUB inbox/outbox, perfmon, ABM, GPINT, undefined-address fault, timeout, DMCU internal, SCP destination shifts, and masks.
- `DCPG_INTERRUPT_DEST` begins after the visible range and should be covered by the next chunk.
- Register address definitions and actual call sites that consume these macros are outside this chunk, so runtime interrupt handling behavior is inferred from field names rather than directly visible code.


### chunk_323c591f45e3_0003 lines 4729-7159

# Chunk Research: chunk_323c591f45e3_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 4729-7159

## Chunk Role

This chunk is part of a generated AMD DCN 2.1 ASIC register field header. It exports C preprocessor constants only: every visible API is a `#define` naming a register field's bit shift (`__SHIFT`) or bit mask (`_MASK`). There are no functions, structs, enums, storage definitions, includes, or executable control flow in this range.

The consumer-facing API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: field mask for extracting or composing that field.

These macros are intended to be paired with address macros from the matching DCN 2.1 offset header and with AMD display register helper macros that perform read/modify/write or field extraction.

## Register Blocks and APIs

The chunk starts mid-way through `DMU_INTERRUPT_DEST` at line 4729. The missing first fields are in the previous chunk, but this range provides the remaining shift constants and all visible masks for DMCUB/DMCU mailbox, perfmon, ABM, GPINT2, undefined-address, RBBMIF timeout, internal, and SCP interrupt destination bits.

Interrupt routing field groups dominate lines 4772-5634:

- `DCPG_INTERRUPT_DEST` and `DCPG_INTERRUPT_DEST2` define display clock/power-gating domain power-up and power-down interrupt destination bits for domains 0-21.
- `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST` map many display-core interrupt sources to destination bit positions.
- Repeated indexed blocks encode hardware instances in the macro name, for example `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, AUX1 through AUX6 fields under `AUX_INTERRUPT_DEST`, HPD1 through HPD6 fields under `HPD_INTERRUPT_DEST`, and DSC0 through DSC5 fields under `DSC_INTERRUPT_DEST`.

Writeback/converter/scaler fields begin at address block `dce_dc_wb0_dispdec_cnv_dispdec` on line 5635:

- `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_START`, `CNV_WINDOW_SIZE`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, `CNV_TEST_*`, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `WB_HW_DEBUG`, `WB_SOFT_RESET`, `WB_WARM_UP_MODE_CTL*`, and `CNV_TEST_DEBUG_*` describe writeback enable, clock/memory power gating, capture/conversion mode, crop/source sizes, update lock/pending/taken state, CRC/debug, reset, and warm-up fields.
- `WBSCL_*` fields in address block `dce_dc_wb0_dispdec_wbscl_dispdec` cover writeback scaler coefficient RAM selection/data, mode, tap counts, destination size, horizontal/vertical ratios and initial values, rounding/clamp values, overflow and coefficient-conflict interrupt/status/ack fields, CRC/debug fields, backpressure count, and outside-pixel strategy fields.
- `DC_PERFMON3_*` fields in address block `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` expose perf counter selection, event selection, run/active/restart control, counted-value type, stop/counter-offset selection, per-counter state selection, perfmon state/report count, counter-off interrupt controls, counter interrupt status/ack bits, and low/high counter read values.

MCIF writeback fields for `MCIF_WB0` and `MCIF_WB1` occupy lines 6069-6833:

- Each instance defines buffer manager software control, current-line/status, buffer pitch, four buffer status/status2 groups, arbitration control, SCLK/watermark controls, debug index/data, Y/C buffer addresses and offsets, VCE lock/interrupt controls, P-state latency and control, watermark, clock gating, warm-up, self-refresh, QoS, luma/chroma size, high address bits, and per-buffer resolution fields.
- `MCIF_WB0` additionally includes `MCIF_WB0_MCIF_WB_SECURITY_LEVEL`; in the visible `MCIF_WB1` block there is no corresponding security-level comment before `MCIF_WB1_MCIF_WB_BUF_LUMA_SIZE`.
- Buffer status fields are repeated for buffers 1-4 and encode active, software/VCE lock, overflow, disable, mode, buffer tag, next buffer, field, current line, line/frame error, new-content, color-depth, TMZ, Y/C overrun, and eye flag bits.

MMHUBBUB and VGAIF fields appear at lines 6834-6939:

- `WBIF0_MISC_CTRL`, `WBIF0_SMU_WM_CONTROL`, and `WBIF0_PHASE*_OUTSTANDING_COUNTER` define writeback interface clock/deep-sleep, SMU watermark request/ack/status, and outstanding counter fields.
- `VGA_SRC_SPLIT_CNTL`, `MMHUBBUB_MEM_PWR_STATUS`, `MMHUBBUB_MEM_PWR_CNTL`, `MMHUBBUB_CLOCK_CNTL`, `MMHUBBUB_SOFT_RESET`, `DMU_IF_ERR_STATUS`, and `MMHUBBUB_CLIENT_UNIT_ID` define VGA split selection, memory power state/control for VGA and MCIF DWB0 memories, clock-gate disables, soft resets, DMU interface error status/clear, and client unit IDs.
- `MCIF_CONTROL`, `MCIF_WRITE_COMBINE_CONTROL`, and `MCIF_PHASE*_OUTSTANDING_COUNTER` expose VGAIF MCIF enable, write-combine timeout, and outstanding counters.

`DC_PERFMON4_*` fields at lines 6940-7075 mirror the `DC_PERFMON3_*` shape for the MMHUBBUB perfmon block.

Azalia HDA stream fields begin at line 7078:

- Streams 0-6 each define `AZF0STREAMn_AZALIA_STREAM_INDEX` (`AZALIA_STREAM_REG_INDEX`, `AZALIA_STREAM_REG_WRITE_EN`) and `AZF0STREAMn_AZALIA_STREAM_DATA` (`AZALIA_STREAM_REG_DATA`).
- The chunk ends part-way through stream 7 after `AZF0STREAM7_AZALIA_STREAM_INDEX__AZALIA_STREAM_REG_INDEX_MASK` on line 7159; the stream 7 write-enable mask and data register fields continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only flow implied by the data is register-access sequencing performed by downstream driver code:

- A register helper selects the address from `dcn_2_1_0_offset.h`.
- A caller uses these `_MASK` and `__SHIFT` constants to compose, update, or decode individual bitfields.
- Status/ack pairs such as overflow, conflict, buffer-manager, perf counter, watermark, DMU error, and interrupt destination fields rely on hardware register semantics outside this header.

## State Model

The chunk describes hardware state rather than C state. Important state categories visible here include:

- Interrupt destination/routing bits for DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG, DIG, DIO/DCIO, HPD, Azalia, AUX, and DSC blocks.
- Writeback enablement, update-lock state, frame capture controls, window/source dimensions, scaler coefficients, scaler overflow/conflict status, test CRC values, and debug selectors.
- MCIF writeback buffer manager state for two instances and four buffers per instance, including active/locked/overflow/error/current-line/next-buffer fields.
- Memory power, clock gating, soft reset, P-state/watermark, QoS, security/TMZ, and outstanding-request counters for writeback and hubbub/VGAIF paths.
- Perfmon counter configuration, counter state, interrupt status/ack, and readback fields for perfmon blocks 3 and 4.
- HDA Azalia stream indirect index/data register state for streams 0-7, with stream 7 incomplete in this chunk.

Because these are macros, this file itself owns no mutable state and performs no synchronization.

## Dependencies

Direct compile-time dependencies are implicit:

- Consumers include this header directly in DCN 2.1 display code, including `display/dmub/src/dmub_dcn21.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, GPIO DCN 2.1 files, and `display/dc/resource/dcn21/dcn21_resource.c`.
- The field macros are meaningful only with matching register address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`.
- The macro naming and values are generated from ASIC register specifications and are duplicated or varied across adjacent DCN/DCE generations. Similar names appear in DCN 1.0, 2.0, 3.x, and 4.x headers, but bit positions can differ by generation, especially interrupt destination fields.
- Downstream helper macros in AMD display code commonly assume the `_MASK`/`__SHIFT` naming pattern; renaming or deleting these constants breaks compile-time register field assembly.

## Risks and Review Notes

- Boundary risk: the chunk begins inside `DMU_INTERRUPT_DEST` and ends inside `AZF0STREAM7_AZALIA_STREAM_INDEX`. Any merged report must combine adjacent chunks before treating those register groups as complete.
- Generated-header risk: manual edits to a value can silently redirect interrupt routing, status interpretation, clock/power gating, buffer addressing, or perfmon behavior. There is no local type checking beyond C macro expansion.
- Generation-drift risk: same macro names across ASIC generations can have different shift/mask values. Including a mismatched `*_sh_mask.h` with a different offset header would compile but program the wrong bits.
- Status/ack semantics are not encoded. Macros such as `*_ACK`, `*_STATUS`, `*_CLEAR`, and interrupt enables need hardware-specific read/write ordering not visible here.
- Several fields use full-width masks (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`, `0xE0000000L`); call sites must use unsigned-width-safe operations to avoid sign-extension or truncation on unusual build assumptions.
- Repeated instance blocks invite copy/paste mistakes in consumers: `MCIF_WB0` versus `MCIF_WB1`, buffer 1-4 fields, OTG0-5, AUX1-6, HPD1-6, DSC0-5, and Azalia stream 0-7 are structurally similar but not interchangeable.

## Unresolved Cross-Chunk References

- Previous chunk owns the start of `DMU_INTERRUPT_DEST`, including the comment header and first shift constants for timer, GPINT, and inbox fields before line 4729.
- Next chunk owns the rest of `AZF0STREAM7_AZALIA_STREAM_INDEX` and `AZF0STREAM7_AZALIA_STREAM_DATA`, plus subsequent Azalia miscellaneous registers.
- Whole-file context is needed to confirm header guards, include ordering, generation provenance comments, and whether any aliases or helper macros are defined outside this range.
- Runtime meaning of each bitfield depends on DCN 2.1 register-address definitions and downstream register access helpers, not present in this chunk.


### chunk_61e382535de5_0004 lines 7160-9806

# Chunk Research: chunk_61e382535de5_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 7160-9806

## Scope

This chunk is a generated-style slice of the DCN 2.1 shift/mask register header. It exports preprocessor constants for bit positions and bit masks inside AMD display-controller registers. There are no functions, structs, enums, variables, preprocessor conditionals, or executable statements in this range.

The range contains 2,056 `#define` lines: 1,030 `__SHIFT` macros and 1,026 `_MASK` macros. The mismatch is caused by chunk boundaries: the first visible line is a mask belonging to `AZF0STREAM7_AZALIA_STREAM_INDEX` whose shift definitions are before this range, and the last visible block starts `DC_PERFMON7_PERFCOUNTER_CNTL` but its remaining masks continue after this range.

The chunk begins at the tail of the Azalia stream 7 register fields, covers Azalia audio clocking, perfmon, endpoint, controller, root, stream, and input-endpoint fields, then covers DCHUBBUB memory/VM/arbitration/perf fields, HUBP0/HUBPREQ0/HUBPRET0 display pipe request/return fields, cursor 0 fields, and ends inside the first HUBP DC perfmon 7 register.

## APIs And Data Defined

The public API surface is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit shift for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.
- Consumers combine these macros with the matching register offset macros from `dcn_2_1_0_offset.h` and AMD display register helpers to read, modify, and write hardware fields.

Major register families visible in this chunk:

- Azalia/HDA display audio: tail of `AZF0STREAM7`, `AZ_CLOCK_CNTL`, `DC_PERFMON5`, codec endpoints 0-7, `AZALIA_CONTROLLER_*`, audio DTO, SOCCLK control, DMA controls, RIRB/CORB controls, payload capabilities, output-stream arbiter, CRC0/CRC1 controls/results, memory power control/status, root/function parameters and controls, audio port connectivity, GTC group offsets, streams 8-15, and input endpoints 0-7.
- DCHUBBUB SDPIF and VM location setup: SDPIF request/response/credit status and controls, physical PDE/PTE request selection, force-IO status capture, framebuffer/AGP/HBM aperture location fields, pipe security levels, SDPIF memory power, and SDPIF configuration.
- DCHUBBUB return path and core hubbub: DCC config constants for paths 0-7, return-path memory power, DCHUBBUB CRC controls/values, arbitration outstanding/saturation/QoS/DRAM-state controls, watermark sets A-D, global timer, surface-checker addresses, VTG0-3 control, soft reset, clock/DCFCLK gating, latency/performance measurement, timeout detection/interrupts, debug index/data, fractional urgent bandwidth fields, host-VM arbitration, and `FMON_CTRL`.
- `DC_PERFMON6`: perf-counter control, counted value type, hardware stop/cntoff selectors, per-counter state bits, perfmon state/report-count/cntoff interrupt controls, interrupt status/ack fields, and low/high counter value readout.
- DCHUBBUB VMRQ interface: VM contexts 0-15, each with page-table depth/block-size plus 64-bit base/start/end logical page fields split into high/low registers; default address fields; VM fault control/status and fault-address fields.
- HUBP0 surface/config block: surface pixel format, rotation, mirroring, address/tiling config, primary/secondary luma/chroma viewport start/dimensions, request-size configuration, HUBP control/status/timeout/underflow fields, HUBP clock gating/status, VMPG config, HUBPREQ debug, and measure-window controls for DCFCLK/DPPCLK.
- HUBPREQ0 request block: surface pitch, VMID, primary/secondary luma/chroma surface and meta-surface addresses, surface control including TMZ/DCC fields, flip controls and interrupts, surface-in-use/earliest-in-use readbacks, expansion mode, TTU/QoS watermark/control fields, L1 TLB/system aperture controls, blank/destination/prefetch/vblank/flip/nominal delivery timing parameters, cursor delivery settings, ref-to-pixel frequency, request memory power control/status, and later VM/chroma flip/vblank timing parameters.
- HUBPRET0 return/timing block: underflow/blank/read-line/pending-vready control, memory power control/status, read-line window controls, vblank/read-line interrupt mask/type/clear/status fields, read-line value/snapshot, and read-line status.
- Cursor 0 block: cursor enable/mode/magnify/TMZ/snoop/system/pitch/line-chunk/perfmon fields, surface address high/low, size, position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address/security, DMDATA control/QoS/status/software/data fields.
- Start of `DC_PERFMON7_PERFCOUNTER_CNTL`: visible shifts and masks through `PERFCOUNTER_CNTL_SEL`; subsequent `DC_PERFMON7` registers continue after the chunk.

## Control Flow

There is no runtime control flow in this chunk. The source order is a hardware register-map order grouped by `addressBlock` comments:

1. Finish the prior `AZF0STREAM7` stream-data field.
2. Define Azalia clocking, perfmon 5, codec endpoint, controller/root/stream/input-endpoint fields.
3. Define DCHUBBUB SDPIF, return-path, hubbub, perfmon 6, and VMRQ/VM fields.
4. Define pipe-0 HUBP/HUBPREQ/HUBPRET and cursor-0 fields.
5. Start the pipe-0 HUBP perfmon 7 field definitions.

Runtime sequencing, polling, locking, write-one-to-clear behavior, and field value encoding are all determined by consumer driver code and hardware documentation. This header only supplies bit positions and masks.

## State And Data Effects

This chunk has no direct side effects. It does not allocate memory, read or write MMIO registers, mutate driver state, or synchronize with hardware.

The constants indirectly affect hardware state when included by DCN 2.1 display code. Misdefined fields in this range would impact:

- HDA/Azalia audio routing, stream register indirection, audio DMA, CRC validation, codec power/reset/sync controls, and audio endpoint data access.
- Display memory hub behavior, including SDPIF credit/error handling, VM aperture programming, HBM/AGP/framebuffer address ranges, DCC return path, watermark programming, memory power gating, soft resets, clock gating, timeout detection, and perf/CRC/debug readouts.
- VM translation and fault handling for up to 16 display VM contexts.
- HUBP0 surface fetch setup, tiling/addressing, viewport sizing, request chunking, VM/PTE/meta request timing, flip timing, vblank timing, TTU/QoS behavior, underflow/timeout reporting, and return-path line interrupts.
- Cursor image placement, cursor memory addressing/security attributes, and DMDATA delivery/status.

Because these are field macros, their correctness depends on staying synchronized with the matching `mm<REGISTER>` offsets and `_BASE_IDX` values in `dcn_2_1_0_offset.h`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h` supplies the corresponding register address macros. The shift/mask macros here are not useful for MMIO access without the matching offsets.
- DCN 2.1 display code includes both the offset and shift/mask headers in `display/dc/resource/dcn21/dcn21_resource.c`, `display/dc/irq/dcn21/irq_service_dcn21.c`, `display/dc/gpio/dcn21/hw_factory_dcn21.c`, `display/dc/gpio/dcn21/hw_translate_dcn21.c`, and `display/dmub/src/dmub_dcn21.c`.
- AMD display register helper macros and generated register descriptor tables consume the naming convention to perform field updates.
- Hardware register database generation is an external dependency. The local source shows generated field names, shifts, and masks, but does not independently prove that they match DCN 2.1 silicon documentation.
- Nearby DCN ASIC-family headers define similar macro names with family-specific differences. Translation units must include the correct ASIC header set to avoid using the wrong bit layout.

## Risks And Invariants

- Boundary risk: line 7160 contains only `AZF0STREAM7_AZALIA_STREAM_INDEX__AZALIA_STREAM_REG_WRITE_EN_MASK`; the matching shift and index mask definitions are just before this chunk.
- Boundary risk: line 9806 ends inside `DC_PERFMON7_PERFCOUNTER_CNTL`; later `DC_PERFMON7` registers and fields are outside this chunk.
- The important generated-header invariant is one shift plus one mask per field. Within a whole register block this should be paired, but the requested range has cross-chunk pairs.
- Several fields are write/control/status/clear/ack fields sharing one register, such as Azalia CRC controls, DCHUBBUB timeout interrupt status, HUBPREQ flip interrupts, HUBPRET read-line interrupts, and DMDATA underflow clear. Consumers must use the correct write semantics; masks alone do not encode side effects.
- Repeated VM-context and surface/TTU/timing blocks are highly regular. Generation or manual-edit errors can be hard to spot because instance numbers and luma/chroma suffixes are the main differences.
- Address fields are frequently split into high/low registers with narrow high masks. Incorrect field width assumptions can truncate addresses or fault-address reports.
- Clock, reset, memory-power, TMZ/security, VM fault, and QoS/watermark fields have high blast radius: a wrong mask can disable a block, corrupt display fetch timing, misreport faults, or break protected content/security attributes.
- Macro names live in the global preprocessor namespace after inclusion. Mixing incompatible DCN/DCE shift-mask headers in a single translation unit can create redefinition hazards or select semantically wrong fields.

## Unresolved Cross-Chunk References

- The complete `AZF0STREAM7_AZALIA_STREAM_INDEX` field set starts before line 7160.
- Earlier Azalia stream blocks 0-6 are before this chunk; this chunk only has stream 7 tail plus streams 8-15.
- Later pipe instances for HUBP/HUBPREQ/HUBPRET/CURSOR are not visible here; this chunk covers pipe/cursor instance 0 only.
- `DC_PERFMON7_PERFCOUNTER_CNTL2`, `DC_PERFMON7_PERFCOUNTER_STATE`, and the rest of perfmon 7 continue after line 9806.
- File-level include guard, license header, earlier register families, later register families, and final `#endif` are outside this chunk.
- Actual legal values for fields such as pixel format, tiling mode, TTU mode, QoS levels, VM page-table depth/block size, audio format fields, and interrupt type are not defined here; those encodings must be resolved from driver code, enums, or hardware documentation in other chunks/files.


### chunk_697950b48fd9_0005 lines 9807-12317

# Chunk Research: chunk_697950b48fd9_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 9807-12317

## Scope

This chunk is a generated-style AMD DCN 2.1 register shift/mask header slice. It contains preprocessor constants for bitfield extraction and construction; it does not contain C functions, data objects, structs, enums, or executable statements.

The visible range covers the tail of the `DC_PERFMON7_PERFCOUNTER_CNTL` register field masks, the remainder of the `DC_PERFMON7` performance monitor field definitions, full repeated register-field blocks for HUBP/HUBPREQ/HUBPRET/CURSOR instances 1 and 2, the `DC_PERFMON8` and `DC_PERFMON9` monitor blocks, the HUBP3 block, and most of the HUBPREQ3 block. The range ends inside `HUBPREQ3_CURSOR_SETTINGS`.

## APIs And Data Defined

The API surface is a set of `#define` macros named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. These are intended to be consumed by register access helpers that shift values into hardware bit positions or mask values read from memory-mapped registers. In this line range there are 2,108 `#define` entries: 1,053 shift constants and 1,055 mask constants.

Major visible macro families:

- `DC_PERFMON7_*`, `DC_PERFMON8_*`, and `DC_PERFMON9_*`: performance counter control, counter state, perfmon control, counted-value interrupt/status, low/high counter value, read select, counter stop, counter offset, active, restart, and interrupt fields.
- `HUBP1_*`, `HUBP2_*`, and `HUBP3_*`: hub pipe surface format, tiling, address configuration, primary/secondary viewport start and dimensions, request-size configuration, hub pipe control, clock control, VM page config, debug DB, and measurement-window controls for `DCFCLK` and `DPPCLK`.
- `HUBPREQ1_*`, `HUBPREQ2_*`, and `HUBPREQ3_*`: request-side surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, flip control and flip interrupt fields, in-use and earliest-in-use addresses, expansion mode, TTU/QoS watermarks, VM system aperture and L1 TLB control, blanking, scaler destination timing, prefetch, vblank/flip/nominal request parameters, per-line delivery, cursor timing settings, pixel-frequency conversion, DRQ delta limit, and memory power control/status.
- `HUBPRET1_*` and `HUBPRET2_*`: return-side control, memory power control/status, read-line control/value/status, and interrupt fields.
- `CURSOR0_1_*` and `CURSOR0_2_*`: cursor control, surface address, size, position, hot spot, stereo control, destination offset, memory power, dynamic metadata address/control/QoS/status, and software metadata access fields.

The macros encode 32-bit register layouts with hexadecimal constants ending in `L`. Common patterns include full 32-bit address low masks such as `0xFFFFFFFFL`, high-address masks such as `0x0000FFFFL`, paired 14-bit viewport fields at bit 0 and bit 16, and high-bit selector fields such as `0xE0000000L`.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping:

1. Each register comment names a hardware register.
2. One or more `__SHIFT` macros assign bit positions for that register's fields.
3. Matching `_MASK` macros provide the bit masks for the same fields.
4. `// addressBlock:` comments partition the generated definitions by DCN hardware sub-block instance.

Runtime control flow is introduced only by consumers outside this chunk. Typical users include AMDGPU DC register read/modify/write helpers that pair these masks and shifts with companion register address macros, then program display hub, cursor, memory-request, VM, flip, prefetch, QoS, and performance-monitor hardware state.

## State And Data Effects

This chunk has no storage duration objects and performs no mutation. Its indirect effect is compile-time: any included C source can use these constants to compose values written to memory-mapped display controller registers or to decode status bits read back from those registers.

Hardware state represented by the macros includes:

- Surface memory layout: pixel format, tiling mode, swizzle mode, bank/pipe/interleave parameters, meta-surface addresses, and luma/chroma primary/secondary addresses.
- Display fetch geometry: viewport starts/dimensions, scaler destination positions, pitch, prefetch ratios, vblank/flip/nominal PTE and metadata timing, and per-line delivery timing.
- VM and memory behavior: VMID, system aperture bounds, L1 TLB enable/access mode, unmapped access, advanced driver model enable, memory power force/disable/status fields for request and return paths.
- Synchronization and interrupts: flip immediate/grph-stereo/surface-flip fields, flip occurred/status/clear bits, HUBPRET interrupt mask/type/clear/status bits, perf counter interrupt status/ack bits.
- Instrumentation: perfmon counter state, run enable start/stop selectors, report count, count-off control, counter value low/high reads, and clock measurement windows.

Because these are preprocessor constants, incorrect values would not be detected locally; errors would surface as bad register programming, incorrect status decoding, or hardware feature misconfiguration at call sites.

## Dependencies

This chunk depends on the surrounding generated header context for include guards, naming conventions, and adjacent macro groups. It is not syntactically independent because both chunk boundaries split register groups.

Expected consumers depend on additional headers outside this range:

- Companion DCN register offset/address headers that define the actual register addresses for names such as `HUBP1_DCSURF_SURFACE_CONFIG` and `HUBPREQ2_DCN_VM_MX_L1_TLB_CNTL`.
- AMDGPU DC register helper macros/functions that combine `*_MASK` and `*__SHIFT` definitions during register reads and writes.
- Hardware programming code that knows the legal enumerated values for fields such as pixel format, tiling/swizzle mode, rotation, VM access mode, QoS level, flip mode, interrupt type, cursor mode, and perfmon selector fields.

The repeated instance naming is itself a dependency: instance-specific users must select matching `HUBP1`/`HUBPREQ1`/`HUBPRET1`/`CURSOR0_1` or `HUBP2`/`HUBPREQ2`/`HUBPRET2`/`CURSOR0_2` macro families rather than mixing fields from different hardware instances.

## Risks And Invariants

- The chunk begins in the middle of `DC_PERFMON7_PERFCOUNTER_CNTL`: the shifts and early masks for that register are before line 9807, while this chunk starts at `PERFCOUNTER_RESTART_EN_MASK`.
- The chunk ends in the middle of `HUBPREQ3_CURSOR_SETTINGS`: only three shift macros are visible through line 12317; `CURSOR1_CHUNK_HDL_ADJUST__SHIFT` and all corresponding masks continue after the chunk.
- Shift/mask pairing is the key invariant. For each complete field, the mask must align with the shift and field width. A mismatch will silently corrupt register packing or unpacking.
- These definitions are highly repetitive across instances. Copy/paste or generator errors that substitute the wrong instance prefix could compile cleanly while programming the wrong display pipe.
- Address and high-address fields are split across low/high registers. Consumers must preserve the expected low 32 bits plus high 16 bits convention and must handle chroma `_C` variants separately from luma fields.
- Several fields are write-one-to-clear or status/ack style by naming (`*_CLEAR`, `*_ACK`, `*_STATUS`, `*_OCCURRED`). Generic read-modify-write code must avoid accidentally acknowledging interrupts or clearing latched status.
- Power-control fields include force/disable/status controls for multiple memories. Incorrect programming can affect display fetch reliability or power behavior rather than producing a local compile-time failure.
- Since this file is generated hardware-description material, manual edits are risky unless regenerated and validated against the ASIC register specification.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON7_PERFCOUNTER_CNTL` register definition starts before line 9807.
- The rest of `HUBPREQ3_CURSOR_SETTINGS`, plus subsequent `HUBPREQ3_REF_FREQ_TO_PIX_FREQ`, `HUBPREQ3_DST_Y_DELTA_DRQ_LIMIT`, memory power, HUBPRET3, cursor, and later instance blocks continue after line 12317.
- Register address macros and the helper APIs that consume these shifts and masks are outside this chunk.
- Legal value enumerations for many selector fields are not visible here; this chunk only gives positions and masks.
- Hardware-level semantics such as reset values, read/write permissions, side effects, and timing constraints are not represented in this header slice.


### chunk_01456c2b48de_0006 lines 12318-14832

# Chunk Research: chunk_01456c2b48de_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 12318-14832

## Scope

This chunk is a generated DCN 2.1 register field mask/shift header slice. It contains only preprocessor `#define` constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) of display-controller registers. There are no functions, structs, enums, executable statements, or local storage definitions in the requested range.

The range starts in the tail of the `HUBPREQ3_CURSOR_SETTINGS` field definitions and continues through HUBPRET3, cursor, perfmon, DPP0, CNVC0, DSCL0, CM0, DPP1, CNVC1, and the beginning of DSCL1. It ends inside `DSCL1_SCL_HORZ_FILTER_INIT`, so both the first and last logical register groups are split across chunk boundaries.

## APIs And Data Defined

- Defines 2,122 macros in this slice: 1,060 `__SHIFT` constants and 1,062 `_MASK` constants.
- The exported API surface is the macro naming contract used by AMDGPU DCN register access helpers: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The visible prefixes are `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, `DC_PERFMON10`, `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`, `DC_PERFMON11`, `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, and the first DSCL1 scaler fields.
- HUBPREQ3 coverage includes ref-clock to pixel-clock scaling, DRQ delta limits, request-side memory power controls/status for DPTE, MPTE, META, and PDE memories, vblank VM request timing, flip VM/PTE/META timing, and the tail of cursor delivery settings.
- HUBPRET3 coverage includes hubpret control, DET/DMROB/PIXCDC memory power control/status, read-line programming, read-line value/status reporting, and vblank/read-line interrupt masks, types, clears, and statuses.
- `CURSOR0_3` coverage defines cursor enable/mode/TMZ/snoop/system/pitch/rotation bypass/lines-per-chunk/perfmon fields, cursor surface address high/low fields, size, position, hot spot, stereo control, destination offset, cursor memory power, and DM data address/control/QoS/status/software-data fields.
- `DC_PERFMON10` and `DC_PERFMON11` define performance-counter selector, clear, state, test/debug, overflow, interrupt, high/low counter, and current-value fields for hubp-side and DPP-side perfmon blocks.
- `DPP_TOP0` and `DPP_TOP1` define DPP control bits for DPG enable, alpha mode, cursor enable, dither, channel component mapping, global alpha, soft reset, CRC values/control, and host-read throttling.
- `CNVC_CFG0/1` define surface pixel format, format expansion/conversion, alpha, bypass, clamp, update-pending, floating-point bias/scale for RGB, color-key low/high thresholds, and 2-bit alpha LUT fields.
- `CNVC_CUR0/1` define cursor compositor control, cursor colors, and cursor FP scale/bias fields.
- `DSCL0` defines scaler coefficient RAM selection/data, scaler mode, tap control, two-tap hardcode/sharpness, manual replication, horizontal/vertical luma/chroma scale ratios and inits, black offset, update/autocal, overscan, OTG blanking, recout and MPC dimensions, line-buffer data/memory controls, memory power controls/status, and output-buffer controls.
- `CM0` is the largest visible block. It defines color-management controls for input CSC, gamut remap, degamma LUT/RAM A/RAM B, blend gamma LUT/RAM A/RAM B, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/RAM B, 3D LUT mode/index/data/read-write control/output normalization and offsets, and CM test/debug access.
- `DSCL1` begins with coefficient RAM fields, scaler mode, tap control, two-tap controls, manual replication, horizontal scale ratio, and the first three visible fields of horizontal filter init.

## Control Flow

There is no C control flow in this chunk. The macros are compile-time constants that downstream driver code uses when composing masked register reads and writes.

The implicit runtime flow is hardware programming outside this header:

- DCN resource initialization selects the DCN 2.1 register, mask, and shift tables for the ASIC.
- Register access macros combine the offset definitions from companion headers with these field masks and shifts.
- Display programming paths write fields for hub request/return timing, cursor address and format setup, DPP top configuration, scaler coefficients and viewport geometry, color-management LUTs and matrices, memory power gating, interrupts, and perfmon counters.
- Hardware state changes in MMIO blocks after those external writes; this header only supplies bitfield layout constants.

## State And Data Effects

- This slice directly mutates no C or hardware state; it only defines preprocessor names.
- Indirect state impact is high because these constants define how external code packs and unpacks hardware register fields. A wrong mask or shift can target the wrong bits while still compiling cleanly.
- State represented by the fields includes memory power force/disable/status bits, cursor memory and DM data addresses, interrupt clear/status bits, scaler ratios and filter phases, line-buffer and output-buffer controls, color pipeline matrices/LUT segments, 3D LUT data paths, CRC selection, and perfmon counter state.
- Repeated instance suffixes encode hardware instance identity. For example, `DPP_TOP0` and `DPP_TOP1` expose equivalent conceptual fields for different DPP instances, while `DC_PERFMON10` and `DC_PERFMON11` represent distinct performance-monitor blocks.
- Many fields are paired low/high, start/end, luma/chroma, RGB/channel, RAMA/RAMB, or active/current-status variants. Consumers rely on these pairings when programming multi-register hardware sequences.

## Dependencies

- Depends on C preprocessor inclusion by AMDGPU DCN 2.1 display driver code and generated register-table headers.
- Depends on companion offset headers, especially the matching DCN 2.1 register offset file, because this header supplies field layout but not register addresses.
- Depends on register access helpers elsewhere in the AMDGPU driver that conventionally consume `mask_sh` structs or `REG_FIELD` style macros derived from these names.
- Depends on AMD hardware register documentation or generation inputs for authoritative bit positions, legal field widths, and semantic values; this chunk only exposes numeric masks and shifts.
- Related generated DCN mask/shift headers for other ASIC generations may have similar names but are not interchangeable with this DCN 2.1 file.

## Risks And Invariants

- The header is generated and should be treated as an ABI-like hardware map. Manual edits can break display bring-up, color processing, cursor composition, scaling, power management, interrupts, or performance monitoring.
- Each field needs a consistent `__SHIFT` and `_MASK` pair. Missing, duplicated, or mismatched pairs can make register updates corrupt adjacent fields.
- Multi-bit masks encode field width; external code may not independently validate value ranges before shifting. Incorrect masks can silently truncate or leak bits.
- Write-one-to-clear or status-like fields, such as HUBPRET interrupt clear/status and perfmon overflow/interrupt fields, are particularly sensitive because a wrong field definition can lose interrupts or clear unrelated status.
- Address and size fields for cursor surfaces and DM data affect hardware reads from memory. Incorrect bit definitions can produce bad addresses, corrupted cursor display, or memory fault behavior.
- DSCL scale/init/tap fields and CM LUT/matrix/region fields are precision-sensitive. Small bitfield errors can cause visible scaling artifacts, color errors, or invalid LUT programming without obvious compile-time symptoms.
- The chunk is not logically closed: it begins after the `HUBPREQ3_CURSOR_SETTINGS` shifts and before the matching masks are complete, and it ends before the rest of DSCL1. Any per-block analysis must be merged with adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 12318 contain the earlier `HUBPREQ3_CURSOR_SETTINGS` fields and additional HUBPREQ3 nominal/per-line timing fields that contextualize the visible tail.
- Lines after 14832 contain the rest of `DSCL1_SCL_HORZ_FILTER_INIT` and the remaining DSCL1 scaler, line-buffer, output-buffer, CM1, and later DPP instance definitions.
- Register offsets and base indices are not in this mask/shift header; they must be resolved in the matching DCN 2.1 offset header.
- Legal enumerated values for fields such as cursor mode, DPP alpha mode, scaler mode, CRC source, color-key mode, memory power states, and LUT modes are not defined in this chunk.
- Actual call sites and programming order are outside the chunk, so runtime sequencing for cursor updates, scaler updates, color LUT programming, memory power gating, interrupt handling, and perfmon reads must be resolved in AMDGPU DC source files.


### chunk_6c4a4d5d0543_0007 lines 14833-17363

# Chunk Research: chunk_6c4a4d5d0543_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 14833-17363

## Scope

This chunk is a generated-style register shift/mask segment for AMD DCN 2.1 display hardware. It contains only C preprocessor `#define` constants for register bit fields; there are no functions, structs, enums, storage definitions, executable statements, includes, or conditional preprocessor branches in this range.

The range contains 2,116 `#define` lines: 1,059 `__SHIFT` macros and 1,057 `_MASK` macros. The imbalance is caused by chunk boundaries: line 14833 is the final mask for a `DSCL1_SCL_HORZ_FILTER_INIT` register group that starts in the previous chunk, while line 17363 stops inside the shift half of `CM2_CM_BLNDGAM_RAMA_REGION_8_9`.

Major visible sections:

- Tail of the `DSCL1` scaler block, from horizontal filter init through chroma/vertical filter ratios, black offset, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/v-counter, DSCL memory power, and OBUF controls.
- Full `dce_dc_dpp1_dispdec_cm_dispdec` field metadata for `CM1`, covering color-management control, input CSC, gamut remap, bias, degamma, blend gamma, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT, 3D LUT, and test/debug registers.
- Full `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` field metadata for `DC_PERFMON12`, including perfcounter control/state, perfmon control, counter interrupt/status/ack, and counter value registers.
- Start of DPP instance 2: `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, and a complete `DSCL2` scaler block.
- Start of `dce_dc_dpp2_dispdec_cm_dispdec` field metadata for `CM2`, from color-management control through degamma RAM A/B and into blend-gamma RAM A region definitions.

## APIs And Data Surface

The exported API is macro-only. Each register field is represented by paired constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`: mask for the field within the 32-bit register value.

These names are intended to pair with matching register address macros from `dcn_2_1_0_offset.h` and to be consumed by AMD display register helper macros that token-paste register and field identifiers, such as `FD(reg__field)`, `REG_SET`, `REG_UPDATE`, and related SOC15 register access wrappers.

Important field groups in this chunk:

- `DSCL1` and `DSCL2`: scaler coefficient RAM selection/data, mode/tap counts, 2-tap/sharpness controls, manual replication, horizontal and vertical scale ratios, initial phases, chroma and bottom-field variants, black offset, update pending, autocal, external overscan, OTG blank timing, recout/MPC sizing, line-buffer memory configuration/status, DSCL memory power controls/status, and output-buffer behavior.
- `CM1` and partial `CM2`: color pipeline controls, input CSC matrices, gamut remap matrices, luma/chroma/RGB bias, degamma LUT index/data/write controls, RAM A/B piecewise region start/slope/end/segment metadata, blend-gamma LUT and RAM A/B metadata, shaper LUT and RAM A/B metadata, 3D LUT mode/index/data/read-write/output normalization/offsets, coefficient format, HDR multiplier, dealpha, memory power, and debug access fields.
- `DC_PERFMON12`: performance counter event selection, counted value selection, increment/run/interrupt modes, per-counter state selectors, perfmon report/count-off controls, interrupt status/ack fields, and low/high counter-value fields.
- `DPP_TOP2`: DPP clock gating, enablement, output mode, command gating, CRC controls/values, soft reset, and host-read control fields.
- `CNVC_CFG2`: pixel format, alpha enable/multiplication, format expansion and floating-point conversion bias/scale fields, color-keyer controls, key colors, and alpha 2-bit LUT entries.
- `CNVC_CUR2`: cursor enable/mode/2x magnification/pitch/line-per-chunk/size fields, cursor color entries, and cursor FP scale/bias fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order: finish the open `DSCL1` group, define the full `CM1` block, define `DC_PERFMON12`, then progress through DPP2 top/CNVC/cursor/scaler and into `CM2`.

Runtime sequencing is external. Consumer code decides when to lock updates, program scaler coefficients, write color LUTs, poll status bits, acknowledge perfmon interrupts, reset blocks, or power memories. This header only supplies the bit encodings used by those operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO, allocate memory, take locks, register callbacks, or mutate driver structures.

The constants describe hardware state surfaces that consumers can later affect:

- Scaler and line-buffer state for DPP pipes 1 and 2, including scale ratios, initial phases, output sizes, overscan, memory partitioning, and output buffering.
- Color pipeline state for pipe 1 and the beginning of pipe 2, including CSC/gamut matrices, degamma/blend/shaper LUT programming, 3D LUT access, HDR multiplier, coefficient format, and memory power controls.
- Performance-monitor state for the DPP1 perfmon instance, including counter run modes, event selectors, interrupt status/acknowledge bits, and counter values.
- DPP2 top-level state such as reset, clock gating, CRC collection, host read routing, converter configuration, cursor configuration, and DSCL power/status.

Important invariants visible in the generated layout:

- Shift definitions normally precede mask definitions for each register.
- Packed two-field registers commonly use low/high halfword placement: shift `0x0` with mask `0x0000FFFFL`, and shift `0x10` with mask `0xFFFF0000L`.
- Region-pair LUT metadata uses a repeated pattern: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`.
- Instance suffixes encode hardware pipe identity. `CM1`/`DSCL1` describe DPP pipe 1, while `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` describe pipe 2 surfaces.

## Dependencies

Direct syntactic dependency is only the C preprocessor. Semantic dependencies include:

- The file-level license, include guard, and earlier/later register definitions in `dcn_2_1_0_sh_mask.h`, outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, which provides matching MMIO register offset and base-index macros.
- AMD display register helpers that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling for token-pasted field access.
- Hardware-generated register metadata for DCN 2.1; this chunk alone cannot prove legal enum values, write-one-to-clear behavior, or reserved-bit requirements.

Observed repository consumers of `dcn_2_1_0_sh_mask.h` and its matching offset header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`

## Risks And Edge Cases

- Wrong shifts or masks can silently program the wrong hardware bits. In this chunk that can affect scaler setup, color conversion, gamma/LUT contents, cursor format, DPP resets, memory power, CRC collection, and performance-monitor interrupts.
- Read-modify-write helpers depend on masks that do not overlap neighboring fields. A single incorrect mask in packed matrix, LUT-region, or control registers could clear unrelated fields.
- LUT and RAM region programming is highly repetitive across colors, RAM A/B banks, and region pairs. Copy/generation errors can compile cleanly while corrupting only one channel, one RAM bank, or one segment range.
- `CM*_LUT_WRITE_EN_MASK` and `CM*_3DLUT_READ_WRITE_CONTROL` fields gate indexed LUT writes. Incorrect write-enable or RAM-select masks could write the wrong color component or bank.
- Memory power control/status fields are split across CM, DSCL, line-buffer, shaper, HDR 3D LUT, and OBUF memories. Misprogramming them can cause hangs or readback failures rather than obvious compile-time errors.
- Perfmon interrupt fields pair status and acknowledge bits. Treating ack/status masks as ordinary writable fields can lose interrupts or leave them stuck asserted.
- Instance-number symmetry is important. `DSCL1` and `DSCL2`, plus `CM1` and `CM2`, are similar but not fully co-located in this chunk; consumers often rely on generated tables that must match the same instance numbering in the offset header.
- The chunk is not aligned to register groups, so tools that require complete shift/mask pairs must merge boundary context with neighboring chunks.

## Unresolved Cross-Chunk References

- The chunk starts at `DSCL1_SCL_HORZ_FILTER_INIT__SCL_H_INIT_INT_MASK`; the register comment and both shift definitions, plus the fractional mask, are in the previous chunk.
- Earlier `DSCL1` definitions, including coefficient RAM, mode/tap control, DSCL control, 2-tap control, manual replication, and the start of horizontal filter setup, are before this range.
- The chunk ends after `CM2_CM_BLNDGAM_RAMA_REGION_8_9__CM_BLNDGAM_RAMA_EXP_REGION9_LUT_OFFSET__SHIFT`; the matching region-9 segment shift and all masks for `CM2_CM_BLNDGAM_RAMA_REGION_8_9` are in the next chunk.
- Later `CM2` blend-gamma RAM A region pairs, RAM B definitions, shaper, 3D LUT, memory power, and debug fields are outside this range.
- Matching `mm...` register offsets and `_BASE_IDX` values are not present here; they must be resolved from `dcn_2_1_0_offset.h`.
- Runtime programming order, locking, polling, valid enum values, and side-effect semantics are not encoded in this macro-only chunk and must be resolved from DCN 2.1 display code or hardware documentation.


### chunk_e40c66bc5f78_0008 lines 17364-19867

# Chunk Research: chunk_e40c66bc5f78_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 17364-19867

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The exported surface in this line range is 2,120 `#define` macros split evenly between 1,060 `__SHIFT` constants and 1,060 `_MASK` constants.

The range starts inside `CM2_CM_BLNDGAM_RAMA_REGION_8_9` and ends inside `CM3_CM_SHAPER_RAMB_REGION_12_13`, so both chunk boundaries are partial register definitions. The complete definitions for those two registers require adjacent chunks.

Major visible areas:

- Tail of the DPP2 `CM2` color-management block, covering blend-gamma RAM A/B, HDR multiplier, memory power, dealpha, coefficient format, shaper RAM/LUT programming, 3D LUT programming, output offsets, and test debug fields.
- `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, exposing `DC_PERFMON13_*` performance counter and monitor fields.
- DPP3 top-level, converter configuration, cursor, and scaler/output-buffer fields through `DPP_TOP3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, and `DSCL3_*`.
- The DPP3 `CM3` color-management block through the start of shaper RAM B region descriptors.

## APIs

The API surface is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the bit position for packing or extracting a field.
- `REGISTER__FIELD_MASK` gives the corresponding 32-bit field mask, usually with an `L` integer literal suffix.
- Hardware block ownership is encoded in register prefixes such as `CM2`, `CM3`, `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `DC_PERFMON13`.

Important macro families in this chunk:

- `CM2_CM_BLNDGAM_*`: blend gamma LUT index/data/write-enable masks and RAM A/B start, slope, end, and region descriptors. Region pair registers use a repeated layout: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.
- `CM2_CM_SHAPER_*`: shaper control, per-channel offsets/scales, LUT index/data/write-enable fields, RAM A/B start/end and region descriptors.
- `CM2_CM_3DLUT_*`: 3D LUT mode, index, data, 30-bit data path, read/write control, output normalization factor, and output offsets.
- `CM2_CM_MEM_PWR_*` and `CM2_CM_MEM_PWR_*2`: color-management LUT, 3D LUT, and related RAM memory power force/disable/mode/status bits.
- `DC_PERFMON13_*`: perf counter control, counter state, perfmon control, count-value interrupt/status/ack fields, and high/low counter value selectors.
- `DPP_TOP3_*`: DPP3 top-level clock-gating/control, soft reset, CRC value/control, and host-read control fields.
- `CNVC_CFG3_*` and `CNVC_CUR3_*`: DPP3 pixel-format/converter state, fixed-point scale/bias, color-keying, alpha LUT, cursor control, cursor colors, and cursor scale/bias.
- `DSCL3_*`: DPP3 scaler coefficient RAM, scaler mode/taps, ratios and initial phases, manual replication, overscan/blanking geometry, recout/MPC dimensions, line-buffer format and memory control, DSCL memory power, and output-buffer controls.
- `CM3_CM_*`: DPP3 color-management control, input CSC and alternate CSC matrices, gamut remap and alternate gamut remap matrices, bias, degamma LUT/RAM A/B, blend-gamma LUT/RAM A/B, HDR/memory/dealpha/coefficient-format fields, and shaper LUT/RAM A/B up to `CM3_CM_SHAPER_RAMB_REGION_12_13`.

These macros are intended to be consumed with companion register offset headers and AMDGPU/DC register access helpers. This chunk does not define register addresses, legal enum values, locking rules, or programming sequences.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time flow is:

1. DCN 2.1 display code includes the generated shift/mask header.
2. Register helper macros select a register address from companion offset headers and a matching `__SHIFT`/`_MASK` pair from this file.
3. Runtime driver code combines masks, shifts, and values to read, modify, or write MMIO registers.

The definition order follows hardware block generation order rather than software call order:

1. Finish part of DPP2 `CM2` blend-gamma RAM A, then define blend-gamma RAM B and later `CM2` shaper/3D LUT/debug fields.
2. Define DPP2-associated `DC_PERFMON13` performance monitor fields.
3. Define DPP3 top, CNVC, cursor, and DSCL fields.
4. Define DPP3 `CM3` color-management fields through shaper RAM B region descriptors.

Within each register comment, generated shift macros normally precede matching mask macros. Repeated register families use consistent field packing across channel suffixes (`_R`, `_G`, `_B`) and RAM bank suffixes (`RAMA`, `RAMB`) where the hardware layout matches.

## State

This header represents hardware register state, not mutable C program state. Visible state categories include:

- DPP2 color-management state: blend-gamma and shaper LUT index/data/write masks, RAM A/B piecewise region starts, linear slopes, end values, end slopes/bases, per-region LUT offsets and segment counts, shaper offsets/scales, 3D LUT mode/index/data/read-write controls, output normalization and offsets, memory power controls/status, dealpha, coefficient format, HDR multiplier, and test-debug selection/data.
- DPP2 performance-monitor state: event selection, counted value selection, increment/run mode, hardware start/stop and off controls, restart/clear controls, interrupt enable/status/ack bits, current-value fields, and high/low counter read selectors.
- DPP3 top/converter/cursor state: DPP clock enable and gating controls, soft reset fields, CRC capture controls and values, host-read behavior, surface pixel format, format conversion controls, floating-point bias/scale, color-key values, alpha 2-bit LUT entries, cursor enable/mode/format controls, cursor colors, and cursor floating-point scale/bias.
- DPP3 scaler state: coefficient RAM tap selection/data, scaler mode, luma/chroma tap controls, two-tap hardcoded/sharpen controls, manual replication, horizontal/vertical scale ratios and initial phases, overscan, OTG blank windows, recout and MPC sizes, line-buffer data format, line-buffer memory partitions, vertical counter, DSCL memory power controls/status, and output-buffer memory power/control fields.
- DPP3 color-management state: CM bypass/update state, input CSC and alternate input CSC matrices, gamut remap matrices and alternate path matrices, bias, degamma and blend-gamma LUT/RAM descriptors, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper LUT/RAM descriptors, and shaper per-channel offsets/scales.

Transitions such as reset, update pending, memory power force/disable, LUT write enable, perf counter restart, and interrupt acknowledgement are represented only as bitfields. Their side effects and required sequencing are defined by hardware behavior and driver code outside this chunk.

## Dependencies

- Companion DCN 2.1 register offset/address headers are required to bind these field masks to actual MMIO registers.
- AMDGPU display/DC helper macros depend on the generated naming contract: matching `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols.
- Higher-level driver code supplies register access ordering, pipe-instance selection, locking, double-buffer update protocols, interrupt clearing behavior, and memory power sequencing.
- Hardware documentation or generated metadata is needed for legal values of multi-bit fields such as pixel formats, scaler modes, tap counts, color matrix modes, LUT modes, 3D LUT access modes, memory power states, CRC selections, and perfmon events.
- Adjacent chunks in this same oversized header are needed for the partial first and last register definitions and for the complete surrounding DPP2/DPP3 color-management families.

## Risks And Edge Cases

- The chunk begins at line 17364 after the first three shift macros and the register comment for `CM2_CM_BLNDGAM_RAMA_REGION_8_9`; validating this chunk alone will make that register appear incomplete.
- The chunk ends at line 19867 before the last shift macro and all masks for `CM3_CM_SHAPER_RAMB_REGION_12_13`; the next chunk is needed for the complete register definition.
- The macro names are highly repetitive across `CM2`, `CM3`, `RAMA`, `RAMB`, channel suffixes, and region pairs. Accidentally pairing a field mask with the wrong instance register address can compile cleanly while programming the wrong hardware field.
- Some generated field names intentionally contain repeated terms, including names ending in `_MASK_MASK`, because the hardware field itself is named `MASK`. Renaming them would break generated consumers.
- Masks are untyped integer constants. Callers must preserve the intended 32-bit width and apply the matching shift; this header does not validate enum values or field ranges.
- Similar-looking layouts across DCN generations and DPP instances should not be assumed identical without checking the matching version-specific offset and mask headers.
- Status, ack, reset, and memory-power bits expose bit positions but not read-only/write-one-to-clear semantics or timing requirements.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CM2_CM_BLNDGAM_RAMA_REGION_8_9`, including the register comment and shifts for region 8 and the region 9 LUT offset.
- The following chunk contains the rest of `CM3_CM_SHAPER_RAMB_REGION_12_13`, including the region 13 segment-count shift and all masks, then continues later `CM3` shaper RAM B fields.
- Earlier DPP2 `CM2` definitions for CM control, input CSC, gamut remap, bias, degamma, and the start of blend-gamma RAM A are outside this chunk.
- Later DPP3 `CM3` shaper RAM B region pairs, memory power 2/status 2, 3D LUT, output normalization/offsets, and test-debug fields are outside this chunk.
- Register offsets, valid field value enums, and MMIO programming sequences for these masks are not present in this generated shift/mask segment.


### chunk_2277708d6e0f_0009 lines 19868-22391

# Chunk Research: chunk_2277708d6e0f_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 19868-22391

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains only preprocessor constants, comment-delimited register groups, and addressBlock labels; there are no C functions, structs, declarations, or executable statements in the requested range.

The range starts in the tail of the `CM3_CM_SHAPER_RAMB_REGION_12_13` bitfield group and then covers:

- The end of CM3 shaper RAMB region and CM3 3DLUT/test-debug bitfield definitions.
- `DC_PERFMON14` performance counter and perfmon control/status fields for the DPP3 perfmon address block.
- `MPCC0` through `MPCC7` composition pipe control/status bitfields.
- MPC global configuration, CRC, update pending/taken, update acknowledge, vupdate lock, mux, and denorm clamp fields.
- `MPCC_OGAM0` and `MPCC_OGAM1` output-gamma LUT/register curve fields.
- The beginning of `MPCC_OGAM2`, ending inside its RAMB green end-control group.

## APIs And Data Defined

The visible API surface is a large set of `#define` constants following the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register image.

These constants are consumed by AMDGPU DC register programming helpers and generated register lists elsewhere. They do not allocate storage and do not create symbols in object files.

Notable groups in this chunk:

- `CM3_CM_SHAPER_RAMB_REGION_14_15` through `CM3_CM_SHAPER_RAMB_REGION_32_33` expose paired shaper RAMB region LUT offsets and segment counts. The first visible lines finish `CM3_CM_SHAPER_RAMB_REGION_12_13`, so this chunk is not aligned to a register-group boundary.
- `CM3_CM_MEM_PWR_CTRL2` and `CM3_CM_MEM_PWR_STATUS2` define shaper/HDR 3DLUT memory power force, disable, and state fields.
- `CM3_CM_3DLUT_*` defines mode, index, 16-bit/30-bit data, RAM selection, write enable, config status, normalization, output offsets/scales, and debug access masks.
- `DC_PERFMON14_*` defines event selection, counted value type, threshold/int controls, per-counter state select/status fields, perfmon run/stop gating, interrupt status/ack, and high/low counter readback fields.
- `MPCC0_MPCC_*` through `MPCC7_MPCC_*` define repeated per-MPCC selection, blending, stereo mode, update-lock, gain, background color, OGAM memory power, stall interrupt, and status fields.
- `MPC_*` defines top-level MPC clock/reset/CRC/perfmon event/bypass background/stall/read/update/lock/mux/denorm fields.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, and the beginning of `MPCC_OGAM2_*` define output-gamma LUT mode/index/data/RAM-control fields plus RAMA/RAMB curve start, slope, end, and region descriptors for RGB channels.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow appears only in the code that includes this header and uses these constants for register read/modify/write operations.

The implied register-programming flow for consumers is:

1. Include this header, usually together with matching address and register-list headers for DCN 2.1.
2. Choose a register instance such as `MPCC3_MPCC_CONTROL` or `MPCC_OGAM1_MPCC_OGAM_RAMA_REGION_10_11` from higher-level display code.
3. Shift values by the `__SHIFT` constants and mask with the `_MASK` constants, often through AMDGPU helper macros rather than open-coded bit arithmetic.
4. Write or read the hardware register through MMIO/SR accessor paths.

The repeated MPCC and OGAM blocks imply loopable hardware instances, but no loop is visible here; the repetition is encoded as separate preprocessor names.

## State And Data Effects

The chunk has no local mutable state. Its effects are indirect and compile-time:

- The masks and shifts determine how callers encode and decode DCN display pipeline registers.
- Incorrect CM3 shaper/3DLUT constants can corrupt color-management LUT programming, shaper curve setup, HDR 3DLUT access, or related memory-power state handling.
- Incorrect `DC_PERFMON14` constants can select the wrong perf counter event, threshold, state, interrupt, or readback fields for DPP3 performance monitoring.
- Incorrect `MPCCn` constants can affect composition pipe routing, alpha blending, stereo-mode control, update locking, gains, background color, OGAM memory power, stall interrupts, and idle/busy/disabled status interpretation.
- Incorrect MPC update or lock masks can cause display update sequencing code to wait on, acknowledge, or lock the wrong pipeline component.
- Incorrect MPCC OGAM LUT/curve masks can cause output-gamma RAM writes to target the wrong RAM bank, channel, region, or segment layout.

## Dependencies

This header depends primarily on generated register naming consistency rather than C-level declarations:

- It must stay synchronized with the corresponding DCN 2.1 register address header, typically nearby `dcn_2_1_0_offset.h` or equivalent generated ASIC register offset files.
- It is used with generated register-list/register-field tables and AMDGPU/DC helper macros that expect the `reg__field__SHIFT` and `reg__field_MASK` naming convention.
- The semantic owners are the AMD Display Core DCN color-management, DPP perfmon, MPC/MPCC composition, update-lock, and output-gamma programming paths outside this chunk.
- The `L` suffix on constants is part of the generated C preprocessor form and should remain compatible with callers that treat these as 32-bit masks.

## Risks And Invariants

- The chunk begins and ends in the middle of logical groups. Line 19868 is already inside `CM3_CM_SHAPER_RAMB_REGION_12_13`, and line 22391 stops before the complete `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` group and before later MPCC_OGAM2 RAMB groups.
- Register names, field names, shift values, and masks are positional hardware contracts. Manual edits are high risk unless regenerated from the ASIC register source.
- Repeated MPCC blocks (`MPCC0` through `MPCC7`) should remain structurally identical except for instance numbers. A drift in one instance can create a hard-to-debug hardware programming mismatch for only one pipe.
- Repeated OGAM blocks (`MPCC_OGAM0`, `MPCC_OGAM1`, partial `MPCC_OGAM2`) should also remain structurally aligned across instances and across RAMA/RAMB channels.
- Field widths are encoded only by masks; no compile-time validation in this chunk proves that masks match shifts or hardware documentation.
- Several field names include suffixes such as `MASK_MASK` for write-enable mask fields. This is expected generated naming, but ad hoc search/replace tooling may mis-handle it.
- Values such as full-register masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xE0000000L`) should remain unsigned-safe in callers. Changing suffixes or types could introduce sign/width warnings depending on compiler context.

## Unresolved Cross-Chunk References

- The start of `CM3_CM_SHAPER_RAMB_REGION_12_13` is before this chunk, so the full pair of region 12/13 definitions must be reconstructed from the previous chunk.
- The rest of `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` and later MPCC_OGAM2 RAMB definitions continue after this chunk.
- The matching register address definitions are outside this file slice; this chunk cannot verify that every mask/shift group has a corresponding address macro.
- The generated source or ASIC XML/table that produced these constants is not visible here.
- Runtime consumers in AMDGPU DC color-management, perfmon, MPC, and MPCC code are outside this chunk, so actual access sequencing, locking rules, and register write ordering cannot be validated from this range alone.


### chunk_c8bf36cfdddf_0010 lines 22392-24877

# Chunk Research: chunk_c8bf36cfdddf_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 22392-24877

## Scope

This chunk is part of a generated AMD DCN 2.1 register shift/mask header. It contains preprocessor constants only: no functions, structs, runtime branches, or storage definitions are introduced here. The visible lines define field bit positions (`__SHIFT`) and bit masks (`_MASK`) for parts of the MPC/MPCC color pipeline, especially MPCC output gamma (`MPCC_OGAM*`) and MPC output color-space conversion (`MPC_OUT*_CSC*`).

The chunk starts in the middle of the `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` register definition and ends in the middle of the `MPC_OUT3_CSC_C21_C22_A` register definition. Both boundaries therefore require neighboring chunks for complete register-block coverage.

## APIs and Definitions

The "API" exported by this chunk is a large set of C preprocessor symbols consumed by AMD display register-helper macros. The naming convention is:

- `<register>__<field>__SHIFT` gives the field's starting bit.
- `<register>__<field>_MASK` gives the field's bit mask within a 32-bit register value.
- Comment lines such as `//MPCC_OGAM3_MPCC_OGAM_MODE` identify the hardware register whose field constants follow.
- `// addressBlock: ...` comments delimit generated hardware address blocks but do not define code.

Main register families visible in this chunk:

- Completion of `MPCC_OGAM2_MPCC_OGAM_RAMB_*`: final RAMB end-control and region-pair constants for MPCC OGAM instance 2. Region pair registers cover regions `0_1` through `32_33`, with LUT offset fields at bits `0` and `16`, segment-count fields at bits `12` and `28`, and masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Full `MPCC_OGAM3` through `MPCC_OGAM7` blocks in address blocks `dce_dc_mpc_mpcc_ogam3_dispdec` through `dce_dc_mpc_mpcc_ogam7_dispdec`. Each instance repeats the same generated layout:
  - `MPCC_OGAM_MODE`: 2-bit `MPCC_OGAM_MODE`.
  - `MPCC_OGAM_LUT_INDEX`: 9-bit LUT index mask `0x000001FFL`.
  - `MPCC_OGAM_LUT_DATA`: 19-bit LUT data mask `0x0007FFFFL`.
  - `MPCC_OGAM_LUT_RAM_CONTROL`: write-enable color mask bits `0..2`, RAM select at bit `3`, and config status at bits `4..5`.
  - `RAMA` and `RAMB` start controls for B/G/R channels: region start at bit `0` with mask `0x0003FFFFL`, start segment at bit `20` with mask `0x07F00000L`.
  - `RAMA` and `RAMB` slope controls: linear slope at bit `0` with mask `0x0003FFFFL`.
  - `RAMA` and `RAMB` end controls: `END_CNTL1_*` carries 16-bit end values, while `END_CNTL2_*` carries 16-bit end slope and end base fields split across low/high halves.
  - `RAMA_REGION_*_*` and `RAMB_REGION_*_*`: 17 region-pair registers per RAM bank, covering regions `0..33`.
- Start of address block `dce_dc_mpc_mpc_ocsc_dispdec`:
  - `MPC_OUT_CSC_COEF_FORMAT`: one bit each for OCSC coefficient format on outputs 0 through 3.
  - `MPC_OUT0_CSC_*`, `MPC_OUT1_CSC_*`, `MPC_OUT2_CSC_*`: complete mode and matrix coefficient A/B banks for outputs 0, 1, and 2.
  - `MPC_OUT3_CSC_MODE`, `MPC_OUT3_CSC_C11_C12_A`, `MPC_OUT3_CSC_C13_C14_A`, and part of `MPC_OUT3_CSC_C21_C22_A`: output 3 CSC block begins here but continues past this chunk.

Within the requested range there are 2,095 `#define` lines: 1,047 shift constants and 1,048 mask constants. The one-count imbalance is because the line range begins after two shift definitions for `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` and ends before the matching `MPC_OUT3_CSC_C21_C22_A__MPC_OCSC_C22_A_MASK`.

## Control Flow

There is no executable control flow in this chunk. All behavior is compile-time macro substitution. Runtime control flow appears in consumers that use these constants through register-helper abstractions:

- MPC OGAM programming selects RAM A or RAM B, writes LUT indices/data, programs piecewise-linear region fields, then switches/bypasses output gamma mode.
- MPC output CSC programming writes coefficient format, selects an OCSC mode, and writes matrix coefficient pairs into A or B coefficient-bank registers.

The visible constants encode the bit layout used by those runtime flows but do not themselves choose modes, sequence hardware writes, or validate values.

## State and Data Model

This chunk defines symbolic metadata for memory-mapped hardware registers. The runtime state represented by the fields includes:

- Per-MPCC OGAM mode and LUT programming state for MPCC instances 2 through 7, with full coverage for instances 3 through 7 in this chunk.
- Dual OGAM RAM bank state (`RAMA` and `RAMB`), where each bank carries B/G/R start, slope, end, and exponential-region table metadata.
- Per-output CSC coefficient format and matrix bank state for MPC outputs 0 through 3, with output 3 incomplete at the chunk end.

The macros use 32-bit register masks with an `L` suffix. They do not allocate memory or hold mutable state; mutable state lives in the hardware registers addressed by the matching offset header and in driver-side register tables.

## Dependencies and Consumers

This header depends on the matching DCN 2.1 offset header for register addresses. Files in the DCN 2.1 display stack include both `dcn/dcn_2_1_0_offset.h` and this shift/mask header, for example `dmub/src/dmub_dcn21.c`, `dc/irq/dcn21/irq_service_dcn21.c`, GPIO translation/factory code, and `dc/resource/dcn21/dcn21_resource.c`.

The register abstractions in `display/dc/mpc/dcn20/dcn20_mpc.h` show how these names are consumed:

- `SRII(MPCC_OGAM_RAMA_START_CNTL_B, MPCC_OGAM, inst)` and similar macros build per-instance register address tables for MPCC OGAM.
- `SRII(CSC_MODE, MPC_OUT, inst)` and coefficient-pair entries build per-output CSC register address tables.
- `SF(MPC_OUT0_CSC_MODE, MPC_OCSC_MODE, mask_sh)` and `SF(MPCC_OGAM0_MPCC_OGAM_RAMA_REGION_0_1, ...)` bind generated shift/mask constants into driver mask/shift structs.

Runtime consumers visible elsewhere include:

- `dcn20_program_output_csc()` in `display/dc/hwss/dcn20/dcn20_hwseq.c`, which chooses adjusted or default CSC programming and calls MPC function pointers.
- `mpc3_set_output_csc()` and `mpc3_set_ocsc_default()` in `display/dc/mpc/dcn30/dcn30_mpc.c`, which use `MPC_OCSC_*` masks/shifts to program color matrix registers. These functions are later-generation examples of the same register-helper pattern.
- Output gamma programming through MPC function pointers such as `set_output_gamma`, where the OGAM RAM A/B region and LUT constants are used to program hardware PWL transfer functions.

## Risks and Edge Cases

- Generated-header drift is high impact. Any incorrect shift or mask silently corrupts hardware register programming at compile time; there is no local validation in this header.
- The chunk cuts through register definitions. The starting `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` shifts are outside the chunk, and the ending `MPC_OUT3_CSC_C21_C22_A__MPC_OCSC_C22_A_MASK` is outside the chunk. A merged report must not infer those missing lines solely from this chunk.
- Repetition across MPCC instances creates copy/paste-generation risk. Instances 3 through 7 are expected to be structurally identical; a single inconsistent mask or field name would break only one instance while looking visually similar.
- Older DCN 2.1 OCSC mode masks in this chunk do not include `MPC_OCSC_MODE_CURRENT` fields visible in some later DCN headers. Consumers must use the mask set matching this ASIC generation.
- The `MPCC_OGAM_LUT_RAM_CONTROL` fields have stateful hardware behavior: write-enable masks, RAM selection, and config status must be sequenced correctly by consumers. This header provides only bit layout, not ordering constraints.
- CSC coefficient pairs pack two signed/fixed-point values into low/high 16-bit halves. Consumers must preformat coefficient values correctly before applying these masks.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of the `MPCC_OGAM2_MPCC_OGAM_RAMB_*` block, including earlier RAMB start/slope/end fields and the missing shift lines for `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G`.
- Previous chunk: likely contains complete `MPCC_OGAM0`, `MPCC_OGAM1`, and most of `MPCC_OGAM2`; needed to determine whether all MPCC instances share identical field layouts.
- Next chunk: needed for the rest of the `MPC_OUT3_CSC_*` block, including the missing high-half mask for `C21_C22_A`, the rest of output 3 A/B coefficient registers, and any following MPC OCSC debug or denorm registers.
- Matching offset file `dcn_2_1_0_offset.h`: required to pair these masks/shifts with actual register addresses and base indices.
- MPC construction tables for DCN 2.1 resources: required to confirm the maximum active MPCC/OPP instance count and whether all generated instances in this chunk are instantiated on all Renoir/DCN 2.1 variants.


### chunk_623f1b917214_0011 lines 24878-27479

# Chunk Research: chunk_623f1b917214_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 24878-27479

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains preprocessor constants only: no functions, structs, runtime branches, or direct register reads/writes. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for fields in several display controller register address blocks. In practice these macros are an ABI-like compile-time contract consumed by AMDGPU/DC register programming code together with matching register-offset headers.

The chunk starts in the middle of the `MPC_OUT3_CSC_*` output color space conversion coefficient block, covers full OPP/ABM/ODM-related mask banks, and ends inside the beginning of the `OTG0` timing generator block.

## APIs And Macro Surface

The exported surface is a large set of C preprocessor names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible macro families include:

- `MPC_OUT3_CSC_C23_C24_A` through `MPC_OUT3_CSC_C33_C34_B`, defining 16-bit packed output CSC coefficient fields for MPC output 3. The preceding chunk owns earlier coefficients in this same bank.
- `DC_PERFMON15_*`, defining performance counter control, state, counter value, interrupt status/ack, high/low readback, and run/stop selection fields for an MPC-side perfmon instance.
- `BL1_PWM_*` and `DC_ABM1_*`, defining backlight PWM levels, ABM enable/control bits, grouped/double-buffered register locks, adaptive contrast enhancement coefficients/thresholds, histogram/luma/statistical readback, sample-rate controls, and ABM master lock bits.
- `FMT0_*` through `FMT5_*`, defining six output formatter instances. Each instance has matching clamp, dynamic expansion, control, bit-depth/dither, random seed/offset, clamp control, side-by-side stereo, 4:2:0 memory power, and 4:2:2 edge-control fields.
- `DPG0_*` through `DPG5_*`, defining display pattern generator enable/mode/dynamic range/depth/resolution, ramp, dimensions, colors, segment offsets, and double-buffer status for six output pipes.
- `OPPBUF0_*` through `OPPBUF5_*`, defining active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending, stereo/3D spacing, dummy data, and padded pixel fields.
- `OPP_PIPE0_*` through `OPP_PIPE5_*`, defining pipe clock enable/on and digital bypass fields.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC5_*`, defining OPP pipe CRC enable, continuous/one-shot behavior, stereo/interlace/pixel/source selection, CRC masks, and result fields.
- `OPP_TOP_CLK_CONTROL`, defining top-level OPP clock gate/enable/on fields.
- `DSCRM0_*` through `DSCRM5_*`, defining DSC forward configuration fields for mapping or forwarding compressed-display data paths.
- `DC_PERFMON16_*`, defining a second perfmon bank analogous to `DC_PERFMON15_*`, associated with the OPP-side perfmon address block.
- `ODM0_*` through `ODM5_*`, defining OPTC input/ODM global control, underflow status/interrupt/clear bits, data source segment selection, DSC/data format, bytes-per-pixel, width/slice width, input clock control, memory select, and spare registers.
- The beginning of `OTG0_*`, defining horizontal/vertical totals, blanking, sync A, horizontal timing divide-by-2, dynamic refresh-rate vertical-total controls, vertical-total interrupt status, vsync nominal status, and initial vertical blank/sync fields.

All constants use integer literal masks, typically suffixed with `L`; fields are packed into 32-bit registers with common layouts such as low 16 bits plus high 16 bits, single-bit controls, 13- to 15-bit timing fields, or full 32-bit values.

## Control Flow

There is no executable control flow in this chunk. The relevant logical flow is imposed by users of these symbols:

1. Driver code selects a register offset from a matching generated register header.
2. Driver code composes a value by shifting field values by the `__SHIFT` constants and applying the `_MASK` constants.
3. The composed value is written to DCN hardware registers through AMDGPU display register access helpers.
4. Status/readback fields use the same constants to isolate hardware state, pending updates, interrupt status, CRC results, luma/histogram statistics, or clock state.

Within the chunk, register blocks are ordered by display pipeline hardware hierarchy rather than by C dependency: MPC perfmon, OPP ABM, repeated OPP instances, OPP top/DSC routing, OPP perfmon, ODM inputs, then OTG0 timing. The repeated instance banks (`FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE n`, `OPP_PIPE_CRCn`, `ODMn`) are structurally identical except for the numeric prefix.

## State Model

No C state is declared, but the macros describe hardware state fields:

- Perfmon state: event selection, counted value type, counter states for counters 0-7, run-enable start/stop sources, count-off interrupt controls, interrupt status/ack bits, and high/low counter values.
- Backlight/ABM state: ambient/user/target/current/final/minimum PWM levels, ABM enable bits, update sample rates, grouped register locks, adaptive contrast coefficient and threshold double-buffer controls, luma sums, min/max luma, filtered luma, pixel counts, histogram bin shifts/results, and master locks.
- Formatter state: clamp bounds, dynamic expansion mode, pixel encoding/subsampling, PTI/stereo controls, double-buffer pending status, truncation and spatial/temporal dither configuration, random seeds, color offsets, low-power memory state, and edge pixel handling.
- Pattern-generator state: test pattern enable/mode, active dimensions, ramp/color data, segment offsets, and double-buffer status.
- OPP buffer/pipe/CRC state: segmentation and 3D padding configuration, clock enable/on status, digital bypass, CRC setup, and readback result words.
- ODM/OPTC input state: soft reset, underflow interrupts and latched/current underflow status, segment source selection, data/DSC format, DSC bytes-per-pixel, segment and slice widths, input clock state, and memory/spare configuration.
- OTG0 timing state: horizontal and vertical totals, blanking windows, sync pulse positions/polarity, timing divide mode, vertical total min/max/mid selection for dynamic refresh behavior, and vertical total/vsync interrupt status.

Several state fields are update-synchronized or status-like: `*_DOUBLE_BUFFER_PENDING`, `*_REG_UPDATE_PENDING`, `*_LOCK`, `*_READBACK_DB_REG_VALUE_EN`, `*_INT_STATUS`, `*_ACK`, `*_CLEAR`, and clock `*_ON` bits. Users must preserve the hardware semantics of these fields; the header only exposes bit positions.

## Dependencies

This chunk depends on the rest of `dcn_2_1_0_sh_mask.h` for a complete generated mask namespace. It also depends on matching generated register address headers, usually nearby `dcn_2_1_0_offset.h` or register-list headers, because masks are useful only when paired with the correct MMIO register address.

Downstream users are expected to be AMDGPU display/DC code paths under `drivers/gpu/drm/amd/display` and related ASIC register helper macros. Common dependencies are generated register programming macros that combine register names, field masks, and shifts. Because this is an include file, build dependencies are compile-time C preprocessor inclusion rather than link-time symbol references.

The hardware dependency is DCN 2.1 register layout. These masks must match the ASIC specification and the corresponding offset/header generation source. Any manual edit risks desynchronizing software from hardware.

## Risks

- Incorrect masks or shifts can cause writes to adjacent hardware fields, leading to display timing failures, broken color output, missed interrupts, CRC misreads, ABM/backlight glitches, underflow handling errors, or clock/control misconfiguration.
- Repeated pipe-instance blocks are highly copy/paste-like. A single instance prefix mismatch, such as an `FMT4` mask in an `FMT5` block, would compile cleanly but program the wrong logical field if consumed by generated helper tables.
- Boundary splits are dangerous for chunk research and generated validation: this chunk starts after part of the `MPC_OUT3_CSC_C21_C22_A` block and ends before the rest of `OTG0` trigger/timing definitions, so completeness cannot be judged from this slice alone.
- Many registers have write-one-to-clear, interrupt ack, pending, lock, or readback-select semantics inferred by field names. Mask constants do not encode access type, reset value, or sequencing constraints.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on downstream code using appropriate unsigned/register-width types. Signed-long interpretation varies by architecture, though kernel register helper conventions generally handle these as bit masks.
- The generated-style naming is an implicit API. Renaming, deduplicating, or "simplifying" these macros would break call sites that include the exact hardware field names.

## Unresolved Cross-Chunk References

- The beginning of this chunk continues `MPC_OUT3_CSC_*` definitions from the previous chunk. Earlier `MPC_OUT3_CSC_C11_C12_A`, `C13_C14_A`, and `C21_C22_A` lines are only partially visible or outside this range.
- The `DC_PERFMON15_*` and `DC_PERFMON16_*` banks are individual instances in a larger perfmon namespace. Other perfmon instances and shared event encodings are outside this chunk.
- The OPP pipe families are complete for instances 0-5 inside this chunk, but the matching register offsets and any instance aggregation tables are outside this chunk.
- The `ODM0`-`ODM5` mask banks are visible here, but the surrounding OPTC/ODM timing generator definitions continue beyond this slice.
- The chunk ends at `OTG0_OTG_V_SYNC_A` masks. `OTG0_OTG_V_SYNC_A_CNTL`, trigger controls, additional timing/vertical interrupt registers, and later OTG instances are in the following chunk.
- Access semantics, reset values, legal enum values, and sequencing constraints are not represented in this mask header and must be resolved from hardware documentation or higher-level driver code.


### chunk_9e0d6faf7281_0012 lines 27480-29939

# Chunk Research: chunk_9e0d6faf7281_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 27480-29939

## Scope

This chunk is a generated AMD DCN 2.1.0 ASIC register field header slice. It contains only preprocessor constants for MMIO register bit fields: `<REGISTER>__<FIELD>__SHIFT` bit positions and `<REGISTER>__<FIELD>_MASK` masks. There are no C functions, structs, enums, calls, branches, loops, locks, or direct register accesses in this range.

The requested slice starts in the middle of the OTG0 timing-generator address block at `OTG0_OTG_V_SYNC_A_CNTL`. It then contains the remainder of OTG0, complete OTG1 and OTG2 timing-generator blocks, and the first OTG3 horizontal timing fields. The line range ends at the `//OTG3_OTG_V_TOTAL` comment before the `OTG3_OTG_V_TOTAL` field macros.

## APIs And Exports

The exported API surface is a global C preprocessor macro namespace. These macros are consumed with companion register-offset/base-index headers and AMD display register helper macros to compose, mask, read, write, or poll fields in OPTC/OTG MMIO registers.

Macro families visible in this chunk include:

- Partial `OTG0_*` field macros from vertical sync polarity through `OTG0_OTG_SPARE_REGISTER`.
- Complete `OTG1_*` field macros under `addressBlock: dce_dc_optc_otg1_dispdec`.
- Complete `OTG2_*` field macros under `addressBlock: dce_dc_optc_otg2_dispdec`.
- Partial `OTG3_*` field macros under `addressBlock: dce_dc_optc_otg3_dispdec`, limited to `OTG3_OTG_H_TOTAL`, `OTG3_OTG_H_BLANK_START_END`, `OTG3_OTG_H_SYNC_A`, `OTG3_OTG_H_SYNC_A_CNTL`, and `OTG3_OTG_H_TIMING_CNTL`.

The repeated OTG instances expose the same generated field layout with instance-specific prefixes. A complete OTG instance in this slice covers timing, sync, trigger, flow control, stereo, master enable, blanking, interlace, status counters, snapshot, interrupt, update-lock, double-buffer, color, CRC, static-screen, global sync/update, GSL, dynamic refresh, DSC start, pipe update, and spare register fields.

## Register Groups

The partial OTG0 tail starts after the earlier vertical timing definitions. Visible OTG0 groups include:

- Vertical sync polarity, trigger A/B source routing, polarity, edge detection, delay, occurrence, clear, and manual trigger fields.
- Force-count-now controls, flow-control source/polarity/granularity/status, stereo force/status/control, AV sync frame/line counters, and core `OTG_CONTROL` enable/status fields.
- Blanking, pipe abort, interlace, pixel data readback, live blank/active/sync status, scan-position counters, frame/VF/HV counters, count reset, and forced next-line vsync controls.
- Snapshot status/control/position/frame fields and interrupt controls for vertical interrupt, vline, vupdate, vblank, and VREADY.
- Update lock, double-buffer control, master enable, blank/black color values and extended color bits.
- Vertical interrupt 0/1/2 position and control fields.
- CRC controls, CRC windows A/B for CRC0/CRC1, CRC data readback for CRC0-CRC3, and CRC signature masks.
- Static-screen detection, 3D structure, GSL vsync gap, master update mode, clock control, VSTARTUP/VUPDATE/VREADY parameters, global sync status, master update lock, GSL control/windows, VUPDATE keepout, global control 0-3, manual trigger/flow controls, range timing update interrupt status, DRR control, request control, DSC start position, pipe update status, and spare register.

OTG1 and OTG2 are complete repetitions of the timing-generator register model. Each complete block includes:

- Horizontal timing: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, and `H_TIMING_CNTL`.
- Vertical timing and dynamic refresh: `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_TOTAL_INT_STATUS`, `VSYNC_NOM_INT_STATUS`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Trigger and synchronization inputs: `TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `STEREO_FORCE_NEXT_EYE`, `VERT_SYNC_CONTROL`, GSL controls/windows, global sync status, and manual trigger/flow controls.
- Generator operation and status: `OTG_CONTROL`, `BLANK_CONTROL`, `PIPE_ABORT_CONTROL`, `INTERLACE_CONTROL`, `INTERLACE_STATUS`, pixel readback, live status, nominal/current position, frame counters, count control/reset, stereo status/control, snapshot registers, master enable, update locks, double-buffer controls, and clock control.
- Interrupt and event registers: `INTERRUPT_CONTROL`, vertical interrupt 0-2 position/control pairs, range timing update status, pipe update status, and global sync event/status fields.
- Output data and diagnostics: blank/black color registers, CRC controls/windows/results/masks, static-screen detection, 3D structure control, DRR status, request control, DSC start position, and spare register.

The partial OTG3 section only defines the first horizontal timing fields. `OTG3_OTG_V_TOTAL` is only a comment within the chunk; its actual shift/mask macros start after the requested range.

## Control Flow

There is no executable control flow in this header slice. Runtime control flow is implied by downstream display code that uses these macros with MMIO access helpers:

1. Driver code selects an OTG instance and a register address from the matching offset header.
2. A field value is shifted by the `__SHIFT` macro and masked by the `_MASK` macro, or an MMIO read is masked and shifted back into a scalar value.
3. Programming sequences configure timing totals, blank/sync windows, trigger routing, update locks, interrupts, CRC, DRR, and synchronization controls.
4. Status paths poll or read live state such as blank/active/sync status, current scan position, frame counts, interrupt/event status, update pending/taken status, global sync status, and CRC data.
5. Clear or ack fields such as trigger clear, interrupt clear, update-taken clear, and event clear are written according to hardware semantics supplied by the register specification and driver logic, not by this header.

## State

This chunk stores no software state. It describes hardware-backed state in DCN OPTC/OTG MMIO registers.

Important state categories represented by the macros include:

- Timing geometry: horizontal totals, blank start/end, sync start/end, vertical totals/min/max/mid, vertical blank/sync windows, DSC start coordinates, and vertical interrupt positions.
- Enable and mode state: OTG master enable, blank data enable, interlace enable, clock control, master update lock, global update lock, GSL master mode, DRR mode, flow-control mode, request mode, and H timing divide-by-2.
- Synchronization state: trigger source/pipe/polarity, trigger occurrence, force-count-now occurrence, stereo eye/field flags, AV sync counters, global sync VSTARTUP/VUPDATE/VREADY event state, GSL windows, and VUPDATE keepout.
- Runtime status: current blank/active/sync state, current scan position, frame/VF/HV counters, current master-enable state, pipe abort done, current interlace field, snapshot position/frame, update-lock status, flip/DC/cursor update pending or taken bits, and VUPDATE keepout status.
- Interrupt and event state: v-total event, nominal vsync clear/status, vertical interrupt enables/clears/status, range timing update status, global sync status and event clear bits, and pipe update clear bits.
- Diagnostic and output data: pixel readback, blank/black color values, CRC control/window/result/mask fields, static-screen detection frame counters, and spare-register values.

## Dependencies

This header slice depends on the generated AMD register-header convention and is useful only with companion register address definitions, typically the matching DCN 2.1.0 offset/base-index headers for `OTG0`, `OTG1`, `OTG2`, and `OTG3`.

The actual consumers are AMDGPU Display Core register-access code and block-specific OPTC/OTG logic. Those consumers provide:

- The MMIO addresses corresponding to these field macros.
- Register accessor helpers that preserve unrelated bits while applying masks and shifts.
- Legal values for multi-bit fields such as trigger source, pipe select, polarity select, force-count mode, update-lock select, GSL mode, interrupt type, DRR average frame, and manual flow-control select.
- Ordering rules around enabling timing generators, applying double-buffered updates, handling update locks, programming interrupts, and clearing sticky status bits.
- Hardware generation compatibility checks ensuring these DCN 2.1.0 field layouts are used only with matching ASIC blocks.

## Risks

- The chunk begins mid-OTG0, so a report or tool using only this range would miss OTG0 `H_TOTAL`, horizontal blank/sync, horizontal timing control, vertical total/min/max/mid/control, v-total interrupt, nominal vsync, vertical blank, and vertical sync start/end fields defined before line 27480.
- The chunk ends at an OTG3 register comment. `OTG3_OTG_V_TOTAL` has no macros in this range, and most of OTG3 appears in the following chunk.
- Repeated OTG instance layouts invite accidental instance drift. OTG1 and OTG2 appear structurally identical here, and OTG3 begins with the same horizontal fields, but only a full-file or generated-database comparison can confirm every field across all instances.
- Many fields are status, clear, ack, mask, type, pending, or taken bits. The macros do not encode access semantics such as read-only, write-one-to-clear, self-clearing, sticky, or latch-on-update behavior.
- Incorrect masks or shifts in a generated hardware header can silently corrupt adjacent MMIO fields, causing display timing errors, lost interrupts, broken update-lock sequencing, bad CRC reads, incorrect DRR behavior, or display pipeline hangs.
- Field widths do not document legal values, units, or coordinate bases. Timing totals, interrupt positions, GSL windows, keepout offsets, trigger selections, and update-lock selectors require hardware documentation and consuming driver logic.
- Masks use `L`-suffixed integer literals, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should continue to operate on 32-bit register values and avoid signed-long assumptions.

## Unresolved Cross-Chunk References

- Earlier lines in the same source contain the start of the OTG0 address block and the OTG0 timing fields that precede `OTG0_OTG_V_SYNC_A_CNTL`.
- Later lines contain the `OTG3_OTG_V_TOTAL` shift/mask pair and the rest of the OTG3 timing-generator block.
- Companion DCN 2.1.0 register offset/base-index headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver implementation files outside this generated header are required to resolve field enum values, update ordering, polling loops, interrupt clear behavior, and clock/power prerequisites.
- The generation source for this header is not visible in the chunk, so provenance, reset defaults, access permissions, and hardware-specific errata remain external.


### chunk_63dfc1cfd3f7_0013 lines 29940-32397

# Chunk Research: chunk_63dfc1cfd3f7_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 29940-32397

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice for OPTC/OTG timing-generator registers. It contains only preprocessor constants: no functions, structs, runtime branches, or storage definitions are declared in the chunk.

The visible range starts at `OTG3_OTG_V_TOTAL` after the earlier OTG3 horizontal timing fields, completes the remainder of the `dce_dc_optc_otg3_dispdec` field definitions, covers the full `dce_dc_optc_otg4_dispdec` block, and starts the `dce_dc_optc_otg5_dispdec` block through the first `OTG5_OTG_DSC_START_POSITION` shift macro. The range ends before the remaining `OTG5_OTG_DSC_START_POSITION` macros and before `OTG5_OTG_PIPE_UPDATE_STATUS`.

## APIs And Data Defined

- Public preprocessor API consists of `#define` names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk defines 710 OTG3 macros, 730 OTG4 macros, and 705 OTG5 macros in the requested line range.
- OTG3 coverage starts with vertical total and dynamic refresh controls, then includes vertical blank/sync, trigger A/B controls, force-count, flow-control, stereo, master enable/control, blanking, abort/interlace, readback/status counters, snapshots, interrupts, update locks, double-buffer status, blank/black color, vertical interrupts, CRC controls/data/windows, static screen detection, 3D structure, GSL timing, clock, global sync/update-lock, manual flow, range timing, DRR, request, DSC start, pipe-update status, and spare register masks.
- OTG4 coverage is a complete address block from `OTG4_OTG_H_TOTAL` through `OTG4_OTG_SPARE_REGISTER`, mirroring the same timing-generator field families for pipe 4.
- OTG5 coverage begins with `OTG5_OTG_H_TOTAL` and proceeds through timing, V-total/DRR, trigger, control, status, CRC, static screen, GSL, update-lock, manual flow, range timing, DRR, request, and the first `OTG5_OTG_DSC_START_POSITION__OTG_DSC_START_POSITION_X__SHIFT` macro.
- Common field widths are visible through masks: 15-bit horizontal/vertical positions use `0x00007FFFL` and `0x7FFF0000L`, frame counters use 24-bit or 31-bit masks, 10-bit color components use `0x000003FFL`/`0x000FFC00L`/`0x3FF00000L`, and many control/status fields are single-bit flags at fixed bit positions.

## Control Flow

There is no direct control flow in this header range. Runtime behavior is indirect:

- DCN 2.1 display code includes this file alongside `dcn_2_1_0_offset.h`; the offset header supplies register addresses while this file supplies field positions and masks.
- Register-list and mask-list macros in display code, such as the OPTC timing-generator `SRI(...)` and `SF(..., mask_sh)` patterns, expand these constants into register tables and shift/mask tables.
- Driver functions outside this chunk use those tables with register helper macros to program timing, blanking, interrupts, CRC capture, stereo, GSL synchronization, dynamic refresh, double buffering, and update-lock behavior for individual OTG instances.
- The pipe instance number is encoded in the macro prefix (`OTG3`, `OTG4`, `OTG5`), so the control flow that chooses a timing generator elsewhere determines which prefixed constants are compiled into a given object table.

## State And Data Effects

- The chunk itself has no mutable state. It only affects compilation by making symbolic constants available to C preprocessor expansions.
- Runtime state affected by consumers includes hardware register fields in OTG3, OTG4, and OTG5 timing-generator blocks.
- Fields in this chunk describe state/control for V-total min/max/mid DRR programming, VSTARTUP/VUPDATE/VREADY global sync events, master update locks and keepout windows, GSL lock coordination, interrupt enable/status/clear/type bits, CRC capture configuration and readback data, blank/black color programming, stereo/3D status, and pending update status.
- Several status and clear bits share registers, for example interrupt status/clear fields and trigger occurred/clear fields; consumers must use the masks with read-modify-write helpers that preserve unrelated bits.

## Dependencies

- Header guard and copyright/license context are outside the chunk at the top of `dcn_2_1_0_sh_mask.h`.
- Register address dependencies are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`; this chunk only supplies bit layout.
- Known include sites for this specific DCN 2.1 mask header include `dmub_dcn21.c`, `irq_service_dcn21.c`, `hw_factory_dcn21.c`, `hw_translate_dcn21.c`, and `dcn21_resource.c`.
- Display core OPTC headers define the generic register and mask-shift list contracts that consume these names. The macro naming must match those `SF(register, field, __SHIFT/_MASK)` expansions exactly.
- The definitions are hardware ABI data. Correctness depends on AMD register database generation and on matching the DCN 2.1 ASIC block layout for Renoir-era display hardware.

## Risks And Invariants

- Bit positions and masks must remain paired. A correct `__SHIFT` with a stale `_MASK`, or vice versa, would silently write or read the wrong hardware bits.
- OTG3/OTG4/OTG5 blocks are intentionally repetitive. Bulk edits can easily change one instance but not its siblings, creating per-pipe behavior differences that are hard to detect from normal compilation.
- The chunk ends mid-register: only one `OTG5_OTG_DSC_START_POSITION` shift macro is in range, while the line-number-immediate continuation contains the line-number field and both masks. Any merge or analysis must not treat this chunk as a complete OTG5 block.
- Several fields are write-one-to-clear or event/status style by naming (`*_CLEAR`, `*_ACK`, `*_OCCURRED`, `*_INT_STATUS`). Misusing masks as ordinary writable configuration fields can lose interrupts or clear latched hardware events.
- Integer constants use `L` suffixes and 32-bit mask layouts. Formatting or generation changes must preserve these literal values exactly for C preprocessor arithmetic and register helper initializers.
- The macro namespace is global within a translation unit. Names must stay unique and synchronized with offset-header register names for the `SRI`/`SF` macro layers to compile.

## Unresolved Cross-Chunk References

- OTG3 horizontal timing definitions immediately before line 29940 are outside this chunk.
- The rest of `OTG5_OTG_DSC_START_POSITION` and all later OTG5 fields, beginning with `OTG5_OTG_PIPE_UPDATE_STATUS`, are after line 32397.
- Earlier chunks likely contain OTG0, OTG1, OTG2, and the beginning of OTG3; later chunks likely finish OTG5 and continue to subsequent DCN register blocks.
- The offset companion file that binds these field masks to register addresses is not in this chunk.
- The runtime helpers that program these fields, including OPTC timing, CRC, interrupt, GSL, DRR, and update-lock code, are outside this generated header slice.


### chunk_c6d0eb155369_0014 lines 32398-34768

# Chunk Research: chunk_c6d0eb155369_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 32398-34768

## Scope

This chunk is a generated register-field mask/shift section for AMD DCN 2.1 display hardware. It contains preprocessor constants only: no C functions, no structs, no executable statements, and no local type definitions. The exposed API surface is the set of `#define` names consumed by AMDGPU display code through register helper macros that combine register addresses from adjacent generated headers with these field shifts and masks.

The chunk begins in the middle of `OTG5_OTG_DSC_START_POSITION`, after the `*_X__SHIFT` macro defined just before this range, and ends in the middle of `DP_AUX3_AUX_SW_STATUS`, before the remaining masks and subsequent AUX3 registers. Those partial boundaries are cross-chunk dependencies.

## Register API Blocks

### OTG5 tail

Lines 32398-32424 finish `OTG5_OTG_DSC_START_POSITION` and define `OTG5_OTG_PIPE_UPDATE_STATUS` plus `OTG5_OTG_SPARE_REGISTER`. These macros expose DSC start line/X masks, pipe-update state bits for flip, DC register update, cursor update, clear bits, and vertical-update keepout status. They represent state observed or acknowledged by timing generator 5 logic.

### OPTC misc

Lines 32427-32533 cover `dce_dc_optc_optc_misc_dispdec`:

- `DWB_SOURCE_SELECT` selects OPTC sources for DWB0-DWB2.
- `GSL_SOURCE_SELECT` selects GSL ready sources and timing sync source.
- `OPTC_CLOCK_CONTROL` gates or observes OPTC display clock state and test clock selection.
- `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL2`, `ODM_MEM_PWR_CTRL3`, and `ODM_MEM_PWR_STATUS` define power force/disable/mode/status fields for ODM memories 0-11.
- `OPTC_MISC_SPARE_REGISTER` exposes an 8-bit spare field.

These definitions are likely used by ODM/OPTC setup and power-management paths. No policy is present here; the masks encode hardware field positions used elsewhere.

### OPTC perfmon 17

Lines 32536-32671 define `DC_PERFMON17_*` fields under `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`. The block includes counter control, secondary counter control, per-counter state selectors for counters 0-7, perfmon global control, run-enable control, counter-value interrupt status/ack fields, and low/high readout fields.

The perfmon control macros express a state machine external to this header: event selection, counted value type, hardware stop sources, count-off selection, run-enable start/stop, interrupt enable/status/ack, and read selection. The header only provides bit layout constants.

### DIO I2C/DDC

Lines 32674-33127 define `dce_dc_dio_dout_i2c_dispdec` I2C/DDC field layouts:

- `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, and `DC_I2C_INTERRUPT_CONTROL` cover software/hardware engine enable, reset, arbitration requests/done bits, DMCU register access requests, done/ack/mask interrupt bits, and EDID-detect interrupt bits.
- `DC_I2C_SW_STATUS` and `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC5_HW_STATUS` expose request/done/status, timeout/overflow/invalid-reply conditions, EDID detect status, valid-try count, and detect state.
- `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC5_SPEED` define threshold/filter/start-stop/prescale timing fields.
- `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC5_SETUP` define data/clock drive, reset length, EDID detect enable/mode, bus enable, intra-byte/transaction delay, and time limit fields.
- `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3`, `DC_I2C_DATA`, and `DC_I2C_EDID_DETECT_CTRL` define transaction direction, stop-on-NACK, start/stop flags, byte count, indexed FIFO data access, EDID detect wait/try/reset fields.
- `DC_I2C_READ_REQUEST_INTERRUPT` exposes per-DDC read-request occurred/int/ack/mask groups for DDC1-DDC6 and DDCVGA, plus global ack enable and interrupt type.

This block provides the bit constants needed for DDC/EDID transactions and interrupt handling. Repeated DDC1-DDC5 patterns imply driver loops or table macros can select per-channel register sets from generated address and mask headers.

### DIO common control

Lines 33129-33270 define common DIO control/status fields:

- `DIG_SOFT_RESET` has FE/BE reset bits for DIGA-DIGG.
- `DIO_MEM_PWR_STATUS1` reports DIO memory power states for DTO, SYMCLK FE, DIG, DPSTREAM, DP encoder, AUX, and DPHY SYMCLK memories.
- `DIO_CLK_CNTL2` and `DIO_CLK_CNTL3` provide clock selection, clock-on status, gate-disable, force/enable, PHYASYMCLK root selection, and DPREFCLK source selection fields.
- `DIO_HDMI_RXSTATUS_TIMER_CONTROL` defines HDMI RX status timer compare and source selection.
- `DIO_PSP_INTERRUPT_STATUS`, `DIO_PSP_INTERRUPT_CLEAR`, `DIO_GENERIC_INTERRUPT_MESSAGE`, and `DIO_GENERIC_INTERRUPT_CLEAR` provide narrow PSP/generic interrupt message and clear fields.

These are global DIO controls with high risk if masks are wrong: clock mux and reset fields affect multiple display outputs.

### HPD0-HPD4

Lines 33272-33509 define repeated hot-plug-detect blocks for HPD0 through HPD4. Each instance has:

- `DC_HPD_INT_STATUS`: interrupt status, live/delayed sense, RX interrupt status, connect/disconnect filter timer values.
- `DC_HPD_INT_CONTROL`: interrupt ack, polarity, enable, RX interrupt ack, RX interrupt enable.
- `DC_HPD_CONTROL`: connection timer, RX interrupt timer, HPD enable.
- `DC_HPD_FAST_TRAIN_CNTL`: AUX TX delay, fast-train delay, AUX TX enable, fast-train enable.
- `DC_HPD_TOGGLE_FILT_CNTL`: connect/disconnect interrupt delay fields.

The control flow is implicit: HPD code writes enable/timer/polarity fields, reacts to status bits, and writes ack fields to clear interrupts. This chunk does not define HPD5 or later, so any full HPD table must use adjacent chunks.

### DIO perfmon 18

Lines 33512-33647 define `DC_PERFMON18_*` with the same structural pattern as perfmon 17: counter event/control, counted-value type, hardware stop sources, counter state fields, perfmon state/rpt/count-off interrupt fields, run-enable controls, per-counter interrupt status/ack, counter value high/low, and read selector fields. This instance belongs to the DIO perfmon address block rather than the OPTC perfmon block.

### DP AUX0-AUX2

Lines 33650-34661 define three complete DisplayPort AUX channel blocks: `DP_AUX0_*`, `DP_AUX1_*`, and `DP_AUX2_*`. Each channel repeats the same register-field API:

- `AUX_CONTROL`: channel enable/reset/reset-done, LS read enable/update disable, HPD disconnect ignore, mode detect, HPD selection, impedance calibration request enable, test mode, deglitch enable, and spare bits.
- `AUX_SW_CONTROL`: software go, link-service read trigger, start delay, write byte count.
- `AUX_ARB_CONTROL`: arbitration priority/status, no-queued-go controls, software and DMCU register-use request/pending/done bits. Some fields intentionally alias request and pending at the same shift/mask.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: done/request, timeout state, timeout, overflow, HPD disconnect, partial byte, non-AUX mode, min-count violation, invalid stop/sync/start/receive conditions, reply byte count, arbitration status or CP IRQ/update ack fields.
- `AUX_SW_DATA` and `AUX_LS_DATA`: indexed byte access fields for software and link-service FIFOs.
- `AUX_DPHY_TX_REF_CONTROL`, `AUX_DPHY_TX_CONTROL`, `AUX_DPHY_RX_CONTROL0`, `AUX_DPHY_RX_CONTROL1`, `AUX_DPHY_TX_STATUS`, and `AUX_DPHY_RX_STATUS`: physical-layer timing, transmit precharge, receive windows, thresholds, timeout, and active/state/period readback fields.
- `AUX_GTC_SYNC_CONTROL`, `AUX_GTC_SYNC_ERROR_CONTROL`, `AUX_GTC_SYNC_CONTROLLER_STATUS`, and `AUX_GTC_SYNC_STATUS`: GTC sync enable, impedance calibration, lock acquisition/maintenance timing, retry/error thresholds, lock/timeout/critical-error status and ack bits, protocol error/status bits, NACK, and master request status.
- `AUX_PHY_WAKE_CNTL`: PHY wake go, pending, priority, and ack bits.

These masks are the interface between AUX transaction code and hardware. The repeated channel pattern is important: mistakes in one channel's generated constants can produce per-connector failures that are hard to diagnose because the software logic may be shared.

### DP AUX3 start

Lines 34664-34768 start `dce_dc_dio_dp_aux3_dispdec` and define complete `DP_AUX3_AUX_CONTROL`, `DP_AUX3_AUX_SW_CONTROL`, `DP_AUX3_AUX_ARB_CONTROL`, and `DP_AUX3_AUX_INTERRUPT_CONTROL` blocks, then begin `DP_AUX3_AUX_SW_STATUS`. The range ends after `AUX_SW_RX_TIMEOUT_STATE_MASK`; the remaining `DP_AUX3_AUX_SW_STATUS` masks and later AUX3 registers continue after this chunk.

## Control Flow and State

There is no executable control flow in this chunk. Runtime control flow is created by code that includes this header and uses the constants in register read/modify/write operations. The visible state categories are:

- Sticky or live status bits: update pending/taken, I2C/AUX done/request, HPD sense/status, perfmon active/status, GTC sync lock/error status.
- Write-one/ack/clear style fields: `*_ACK`, `*_CLEAR`, and interrupt ack macros for I2C, HPD, AUX, perfmon, and generic/PSP interrupt handling.
- Configuration fields: source selects, clock gates/selectors, memory power modes, I2C speeds/setup/transactions, HPD timers, AUX timing/PHY/GTC parameters.
- Arbitration and ownership fields: I2C and AUX software/DMCU register-use request, pending, and done bits.

The field naming implies several state machines outside this chunk: OTG pipe update, perfmon counter run/stop, I2C transaction/EDID detect, HPD debounce/interrupt handling, AUX software/link-service transactions, AUX DPHY RX/TX, and AUX GTC synchronization.

## Dependencies

This header depends on generated register address headers and register access helpers elsewhere in AMDGPU DC code. The macros here are useful only when paired with matching register offset macros for DCN 2.1 ASICs. It also depends on naming stability: higher-level register tables typically use token-pasting or initializer macros that expect exact names such as `DP_AUX0_AUX_CONTROL__AUX_EN_MASK`.

The file is likely generated from ASIC register specifications. Manual edits risk diverging from hardware docs and from sibling generated headers such as offset/default headers for the same IP blocks.

## Risks

- Boundary partials: `OTG5_OTG_DSC_START_POSITION` starts before this chunk and `DP_AUX3_AUX_SW_STATUS` continues after this chunk. A merged report must reconcile those with adjacent chunks.
- Aliased fields: AUX arbitration defines `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` at the same shift/mask, likewise DMCU request/pending. Consumers must understand whether these are semantic aliases or read/write views of the same bit.
- Repeated channel blocks: DDC, HPD, and AUX instances repeat nearly identical bit layouts. Copy/generation errors may compile cleanly but misprogram only one connector/channel.
- Interrupt naming ambiguity: fields ending in `_MASK_MASK` are generated from hardware fields named `*_MASK`; access helper code must distinguish the macro suffix from the semantic interrupt mask bit.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned/register-helper treatment. Signed interpretation of `long` constants could be risky on unusual build assumptions, though Linux register helpers generally operate on fixed-width unsigned values.
- Hardware side effects are not visible here. Ack/clear fields may be write-one-to-clear or have ordering requirements defined in driver code or hardware specs, not in this mask header.

## Unresolved Cross-Chunk References

- The `OTG5_OTG_DSC_START_POSITION__OTG_DSC_START_POSITION_X__SHIFT` macro is outside the requested range at line 32397, while its remaining shift/mask definitions are inside this chunk.
- Earlier OTG5 timing, request, DRR, and range interrupt fields precede this slice and are needed for a complete OTG5 section summary.
- DDC6 and DDCVGA appear only in `DC_I2C_READ_REQUEST_INTERRUPT`; matching speed/setup/status blocks are not visible in this chunk and may live elsewhere or not exist for this ASIC.
- HPD5 and any later HPD instances are not present in this range; a whole-file report should check adjacent chunks for the complete HPD population.
- `DP_AUX3_AUX_SW_STATUS` is incomplete in this chunk. Lines after 34768 contain the remaining masks and subsequent AUX3 LS/data/DPHY/GTC/PHY_WAKE blocks.
- Consumers of these macros are not visible in this chunk, so exact call sites, register table wiring, and runtime sequencing must be resolved from AMDGPU DC source files and sibling generated headers.


### chunk_c3ba975b9df7_0015 lines 34769-37167

# Chunk Research: chunk_c3ba975b9df7_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`  
Line range: 34769-37167

## Scope Notes

This chunk is a generated DCN 2.1 register shift/mask header slice for display I/O AUX, DIG, and DP blocks. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or data allocation.

The requested range begins inside the `DP_AUX3_AUX_SW_STATUS` mask group, continues through the remaining `DP_AUX3` low-speed/GTC/PHY wake fields, covers the complete `dce_dc_dio_dp_aux4_dispdec` address block, covers the complete `dce_dc_dio_dig0_dispdec` and `dce_dc_dio_dp0_dispdec` address blocks, starts the `dce_dc_dio_dig1_dispdec` address block, and ends at the first shift define for `DIG1_AFMT_ISRC2_0`. Within the range there are 2170 `#define` lines: 1078 shift macros and 1092 mask macros. The imbalance is expected because the chunk starts in a run of masks and ends in a run of shifts.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 2.1 bit positions and masks. Consumers combine these names with register-address macros from `dcn_2_1_0_offset.h` and AMDGPU/DC register access helpers.

Major visible macro groups:

- `DP_AUX3` tail:
  - The chunk starts with the remaining `DP_AUX3_AUX_SW_STATUS` masks for software AUX receive timeout, overflow, HPD disconnect, invalid framing/sync/start/stop, reply byte count, and arbiter status.
  - `DP_AUX3_AUX_LS_STATUS`, `AUX_SW_DATA`, and `AUX_LS_DATA` define low-speed AUX status and byte/index access fields.
  - `DP_AUX3_AUX_DPHY_*` defines AUX DPHY transmit reference/rate/divider, precharge and output-enable timing, receive windows, timeout lengths, TX/RX state, and measured half-symbol periods.
  - `DP_AUX3_AUX_GTC_SYNC_*` defines GTC sync enable, calibration intervals, lock acquisition/maintenance periods, error thresholds, controller status/acks, sync transaction status, and wake request bits in `AUX_PHY_WAKE_CNTL`.
- Full `DP_AUX4` block under `dce_dc_dio_dp_aux4_dispdec`:
  - Repeats the AUX controller model for instance 4: `AUX_CONTROL`, software/arbiter/interrupt controls, software and low-speed status, software and low-speed data, DPHY TX/RX control and status, GTC sync controls/status, and PHY wake controls.
  - Field families include AUX enable/reset, low-speed enable/clear, software transaction enable/go/start delay/filter lengths, arbitration masks, interrupt masks and acks, receive error classification, reply byte count, and GTC master/sync state.
- Complete `DIG0` block under `dce_dc_dio_dig0_dispdec`:
  - Frontend and test controls: `DIG0_DIG_FE_CNTL`, output CRC controls/result, clock/test/random pattern registers, FIFO status/calibration fields, lane enables, version, audio clock controls, and force-disable.
  - HDMI controls: metadata packet scheduling, generic packet line controls, HDMI main control/status, audio packet controls, ACR controls and values, VBI packet controls, audio/MPEG infoframe controls, generic packet send/continuous/line-reference controls, generic immediate-send controls, general-control AVMUTE fields, and double-buffer controls.
  - AFMT/audio formatter controls: ISRC packet byte storage, MPEG info bytes, generic packet header/body byte registers, HDMI ACR readback/status, audio info bytes, IEC 60958 channel-status bytes, audio CRC/ramp/status, AFMT packet/VBI/infoframe controls, audio source select, and generic packet frame/immediate update pending bits.
  - TMDS/backend controls: backend enable controls, TMDS control characters, sync patterns, control-bit generators, DC balancer, and per-control-lane data selection/delay/invert/modulation/feedback/pattern fields.
- Complete `DP0` block under `dce_dc_dio_dp0_dispdec`:
  - Link and stream setup: link training complete/status, embedded panel mode, pixel encoding/depth/combine, MSA colorimetry and misc bytes, UDI lane count, stream enable/defer/status/keepout, video M/N generation, video N/M values, link framing, HBR2 eye pattern, VBID/MSA placement, stream-disable interrupt controls, and FIFO/TU overflow flags.
  - DPHY/link training and validation: FEC enable/ready/active status, bypass/skew bypass, training-pattern select, symbol pattern registers, 8b/10b state, PRBS, scrambler controls, CRC enable/control/result/MST status, fast training controls/status, bit-swap controls, and HBR2 pattern controls.
  - Secondary data/audio and MST/MSO/DSC: DP secondary packet control groups, audio N/M and readbacks, timestamp, packet counters, MSE rate and SAT source/slot allocation/update/status, link timing, misc controls, MSO stream enables, DSC mode/slice width, metadata transmission, DSC bytes per pixel, and ALPM PHY sleep/standby controls.
  - `DP0_DP_DB_CNTL` and `DP0_DP_MSA_VBID_MISC` expose double-buffer and VBID/MSA override state.
- `DIG1` start under `dce_dc_dio_dig1_dispdec`:
  - The chunk covers the same early DIG/HDMI/AFMT model as DIG0 through `DIG1_AFMT_ISRC1_4`.
  - It ends immediately after `DIG1_AFMT_ISRC2_0__AFMT_UPC_EAN_ISRC16__SHIFT`, so the rest of that register and later DIG1 groups belong to the next chunk.

All macros follow the generated convention `REGISTER__FIELD__SHIFT` for a bit offset and `REGISTER__FIELD_MASK` for the already-positioned field mask. Common shapes include single-bit command/status flags, byte-packed packet payload fields at shifts `0x0`, `0x8`, `0x10`, and `0x18`, 16-bit line/timing halves, 24-bit video/audio counter values, and 2- to 4-bit selectors.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants during preprocessing and compilation.

The implied external control flow is:

1. Select a memory-mapped register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, such as `mmDP_AUX4_AUX_CONTROL`, `mmDIG0_DIG_FE_CNTL`, `mmDP0_DP_LINK_CNTL`, or `mmDIG1_AFMT_ISRC2_0`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the corresponding 32-bit hardware register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode new command/configuration fields.
4. Rely on driver-side sequencing for resets, packet scheduling, AUX transactions, link training, stream enable/disable, double-buffer update, and interrupt acknowledgment.

The chunk itself does not enforce any ordering, locking, timeout, or legal-value constraints. Those semantics are in the display driver code and hardware specifications.

## State And Data Model

The state represented here is hardware register state, not C memory state. Including the header creates no objects and mutates no software state.

Important data-shape patterns visible in this range:

- AUX instances model active software transactions and low-speed/GTC sync transactions with done/request bits, receive timeout/error classifications, reply byte counts, interrupt masks/acks, DPHY timing controls, measured TX/RX status, GTC lock/error state, and PHY wake handshakes.
- HDMI and AFMT packet data is byte-packed into 32-bit registers. ISRC, MPEG info, generic packet header/body, audio info, ACR, and IEC 60958 fields all use repeated byte or halfword packing patterns.
- HDMI/AFMT packet controls distinguish one-shot send bits, continuous-send bits, frame-update requests, immediate-update requests, pending mirrors, line-reference mode, line numbers, and packet missed/error status.
- DIG frontend/backend state includes source selection, start/enable, stereo sync selection/gating, Dolby Vision enable/metadata-missed state, symbol clock state, FIFO calibration and error status, lane enable bits, and force-disable.
- DP link state covers stream enable/status, link training complete/status, lane count, MSA and VBID fields, M/N timing, DPHY FEC/CRC/training/scrambler/PRBS controls, and fast-training status.
- DP MST/MSO state is represented through MSE rate/update registers, SAT stream source and slot allocation fields, status mirrors, MSO stream ID and packet enables, and secondary packet send/active/pending state.
- DP DSC and metadata state appears in `DP0_DP_DSC_CNTL`, `DP0_DP_DSC_BYTES_PER_PIXEL`, and `DP0_DP_SEC_METADATA_TRANSMISSION`.
- ALPM state appears in `DP0_DP_ALPM_CNTL` through PHY sleep/standby send, pending, immediate, line-number, and link-training-switch fields.

Because masks are already shifted into register position, the associated `__SHIFT` values are for encoding/decoding field payloads. The mask constants themselves are not raw field-width masks.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_1_0_sh_mask.h` for the file-level include guard, earlier generated definitions, and adjacent register groups split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`. Sample paired offsets observed there include:

- `mmDP_AUX3_AUX_SW_STATUS` at `0x1fa8`, base index `2`.
- `mmDP_AUX4_AUX_CONTROL` at `0x1fc0`, base index `2`.
- `mmDIG0_DIG_FE_CNTL` at `0x2068`, base index `2`.
- `mmDP0_DP_LINK_CNTL` at `0x2108`, base index `2`.
- `mmDIG1_DIG_FE_CNTL` at `0x2168`, base index `2`.
- `mmDIG1_AFMT_ISRC2_0` at `0x2182`, base index `2`.

Repository include sites for this generated DCN 2.1 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn21/irq_service_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`

Equivalent field families also appear in other generated ASIC headers for nearby display generations. The strong repetition across AUX, DIG, and DP instances indicates this is hardware-description data consumed by common display driver register macros, not hand-authored behavior.

## Risks And Edge Cases

- The chunk starts inside `DP_AUX3_AUX_SW_STATUS`. The comment header, all shifts, and the first masks for `AUX_SW_DONE`, `AUX_SW_REQ`, and `AUX_SW_RX_TIMEOUT_STATE` are before line 34769.
- The chunk ends inside `DIG1_AFMT_ISRC2_0`. Only `AFMT_UPC_EAN_ISRC16__SHIFT` is present; the remaining shifts and all masks for that register are after line 37167.
- `*_MASK` constants are already shifted. Code that shifts these masks again, or treats them as unshifted field-width masks, will program the wrong bits.
- Several fields are status, pending, interrupt, or acknowledge bits rather than ordinary configuration bits. Examples include AUX receive errors, GTC sync acks, HDMI/AFMT pending bits, FIFO/CRC/status bits, DP stream-disable ACKs, MSE/SAT status, and ALPM pending bits. Blind read-modify-write updates can clear or disturb hardware state.
- Packet send/update controls have timing semantics not documented here. HDMI generic packets, AFMT frame/immediate updates, DP secondary data packets, metadata packets, and DSC/PPS-related fields depend on video timing and packet scheduler state.
- AUX DPHY and GTC sync fields expose timing, retry, lock, and error thresholds. Incorrect values can affect AUX transaction reliability and HPD/GTC synchronization.
- DIG0/DIG1 and DP0/AUX3/AUX4 instance prefixes are plain macro names. Instance mixups compile cleanly while targeting the wrong display engine.
- DCN 2.1 adds fields such as Dolby Vision metadata controls, DP FEC/DSC metadata, and ALPM controls in this visible range. Reusing older-generation assumptions against this header can miss required bits or program unsupported layouts.
- Constants use C long literals with an `L` suffix even though the hardware registers are 32-bit fields. Callers should preserve the driver register-helper width model and not infer host `long` semantics.
- The generated file is a hardware contract. Manual deduplication or cleanup across near-identical groups risks silent display, audio, AUX, HDMI, DP, MST/MSO, DSC, or power-management regressions.

## Unresolved Cross-Chunk References

- `DP_AUX3_AUX_SW_STATUS` is incomplete in this chunk. Earlier lines contain its comment marker, shifts, and first masks.
- Earlier `DP_AUX3` control, software control, arbitration control, interrupt control, and the beginning of software status are before line 34769.
- `DIG1_AFMT_ISRC2_0` is incomplete in this chunk. Later lines contain `AFMT_UPC_EAN_ISRC17` through `19`, all masks for bytes 16 through 19, and subsequent `DIG1` HDMI/AFMT/TMDS groups.
- Later `DIG1` and matching `DP1` address blocks are outside this range and are needed to compare instance parity with the complete `DIG0`/`DP0` model.
- The file's include guard, license, and earlier DCN 2.1 register definitions are outside this chunk.
- Register address macros and base indices live in `dcn_2_1_0_offset.h`, not in this shift/mask chunk.
- Actual operational behavior lives in AMDGPU/DC users of these macros: resource construction, IRQ handling, GPIO translation/factory code, DMUB DCN 2.1 code, link training, stream encoder setup, AUX transactions, packet programming, and power-management flows.


### chunk_ea02f5e9789f_0016 lines 37168-39597

# Chunk Research: chunk_ea02f5e9789f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 37168-39597

## Scope

This chunk is a generated AMD DCN 2.1.0 register shift/mask header slice. It contains only preprocessor definitions for display encoder (`DIG*`) and DisplayPort (`DP*`) register bitfields. There are no functions, structs, enums, inline helpers, executable statements, or direct register offsets in this range.

The requested range starts inside `DIG1_AFMT_ISRC2_0`: the first visible line is the `AFMT_UPC_EAN_ISRC17` shift, while the matching `AFMT_UPC_EAN_ISRC16` shift is immediately before this chunk. The range ends inside `DP2_DP_SEC_FRAMING4`: it includes four shift definitions through `DP_SEC_AUDIO_MUTE`, while `DP_SEC_AUDIO_MUTE_STATUS` and all masks for that register follow after the chunk.

## APIs And Register Contracts

- The exported API is a set of macros using the generated forms `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The chunk contains 2,165 visible `#define` entries: 1,084 shift macros and 1,081 mask macros across 257 register-prefix groups. The shift/mask imbalance is caused by the line-range boundaries cutting into the opening and closing register blocks.
- The visible `DIG1` portion covers AFMT ISRC continuation, HDMI generic packet line controls, HDMI double-buffer control, Display Metadata Engine control, MPEG and generic infoframe bytes, HDMI ACR fields, audio info fields, IEC 60958 channel-status fields, audio CRC/ramp/status controls, AFMT packet/infoframe/audio-source controls, backend enable/control fields, TMDS control/pattern/DC-balance fields, lane enable, AFMT VBI packet-control slot programming, and force-disable.
- The `DP1` block begins at the `dce_dc_dio_dp1_dispdec` address-block marker and covers DisplayPort link control, pixel format, MSA colorimetry/misc/timing/VBID fields, stream timing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training fields, secondary-data packet controls, audio M/N and timestamp fields, MST/MSE slot allocation and status fields, MSO controls, DSC controls, DP secondary generic packet controls, metadata transmission, bytes-per-pixel, and ALPM controls.
- The `DIG2` block begins at the `dce_dc_dio_dig2_dispdec` address-block marker and repeats the encoder-side contract for the second DIG instance, including frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI control/status/packet/control blocks, AFMT audio/ISRC/infoframe/channel-status controls, TMDS controls, backend controls, lane enable, VBI packet-control slots, and force-disable.
- The `DP2` block begins at the `dce_dc_dio_dp2_dispdec` address-block marker and covers the first part of the second DisplayPort instance: link/video/MSA controls, DPHY training and CRC blocks, fast training, and secondary-data control/framing fields through the partial `DP2_DP_SEC_FRAMING4` register.

These macros are field-level hardware contracts. Code that includes this header combines each mask and shift with a register value to extract a bitfield or to encode a field before writing an MMIO register through AMD display register-access helpers.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and generator-driven:

- Comment lines identify register names and address-block transitions.
- Each register group lists shift constants and matching mask constants.
- DIG and DP instances repeat the same layout pattern with instance-specific prefixes such as `DIG1_`, `DP1_`, `DIG2_`, and `DP2_`.

Runtime sequencing is supplied by display driver code outside this file. That code decides when to configure HDMI/AFMT/TMDS/DP/DSC/MST state, when to poll status bits, and when to write clear or ack fields such as double-buffer-taken clears, CRC acknowledgements, fast-training acknowledgements, and secondary-data collision acknowledgements.

## State And Data Effects

- The chunk defines preprocessor constants only. It allocates no storage, initializes no objects, and mutates no state by itself.
- The constants indirectly affect display hardware state when included code uses them for register reads, writes, read-modify-write operations, polling, or status acknowledgement.
- The visible field families govern HDMI packet scheduling and audio clock regeneration, AFMT infoframe/audio/channel-status packet contents, metadata double buffering, TMDS character generation and DC balancing, DIG backend/lane enablement, DisplayPort link/video stream setup, DP PHY training/test/CRC features, DP secondary-data packet transmission, MST/MSE allocation, DSC controls, and ALPM behavior.
- Several fields represent hardware status or handshake state rather than ordinary configuration, including pending/taken/taken-clear bits, FIFO underflow/overflow indicators, CRC result-valid bits, fast-training completion bits, MSE update/status bits, and secondary-data send/deadline/collision status.

## Dependencies

- The chunk depends on the file-level include guard and generated header context defined before line 37168.
- It must be used with companion DCN 2.1.0 register offset/base-index definitions, especially `dcn_2_1_0_offset.h`, because this file supplies bit positions but not MMIO addresses.
- Consumers depend on AMD display register helper macros and generated register tables that pair offset macros with these shift/mask macros. The C preprocessor does not enforce that a `DIG2_*` mask is used only with the matching `DIG2_*` register offset.
- The numeric masks use 32-bit register layouts and an `L` suffix. Callers should keep values in unsigned register-sized types or existing helper APIs, especially for high-bit masks such as `0x80000000L`, `0xC0000000L`, and `0xFFFF0000L`.
- Hardware semantics, reset values, read/write permissions, and side effects are not encoded here. They come from the DCN 2.1 display hardware specification and the surrounding AMDGPU/DC driver logic.

## Risks And Edge Cases

- Boundary risk: this chunk is not self-contained. It starts after one `DIG1_AFMT_ISRC2_0` shift definition and ends before one `DP2_DP_SEC_FRAMING4` shift plus all five visible masks for that register.
- Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong display hardware bits, causing HDMI/DP link failures, incorrect packet contents, audio problems, or broken status polling.
- Repeated DIG/DP instance blocks are easy to confuse during manual review. A prefix typo or stale generated copy can silently bind a field layout to the wrong encoder or DP instance.
- The header exposes no type safety or field-width validation. Callers can pass out-of-range values, combine unrelated masks, or use a mask with the wrong register unless higher-level helpers or generated tables prevent it.
- Some fields are command/status handshakes with clear or ack semantics. Incorrect reuse as plain configuration bits can drop events, leave pending state uncleared, or acknowledge hardware conditions unintentionally.
- The macro names are long and similar across HDMI generic packets, AFMT generic bytes, DP GSP controls, MSE slots, and TMDS control patterns. Automated tooling should parse full names rather than relying on short suffix matching.

## Unresolved Cross-Chunk References

- The preceding chunk contains the missing `DIG1_AFMT_ISRC2_0__AFMT_UPC_EAN_ISRC16__SHIFT` line and earlier `DIG1` AFMT ISRC1/ISRC2 context.
- The following chunk contains the rest of `DP2_DP_SEC_FRAMING4`, starting with `DP_SEC_AUDIO_MUTE_STATUS`, and then continues the remaining `DP2` secondary-data, MST/MSE, DSC, metadata, and later register groups if present.
- Register offsets, base indices, and address-block base definitions are outside this chunk, so this report cannot verify that every visible mask/shift pair is paired with the correct MMIO address macro.
- Runtime users are outside this header. This chunk alone cannot determine which fields are actively programmed by DCN 2.1 driver paths and which are generated for completeness but unused in the current source tree.
- Whole-file synthesis should reconcile the repeated `DIG1`/`DIG2` and `DP1`/`DP2` layouts with adjacent chunks to confirm complete field coverage and identify any intentional instance-specific differences.


### chunk_d329ceda3e19_0017 lines 39598-42024

# Chunk Research: chunk_d329ceda3e19_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 39598-42024

## Scope

This chunk is a middle slice of the generated DCN 2.1.0 ASIC register shift/mask header. It contains C preprocessor constants only; there are no functions, structs, enums, executable statements, or local algorithms.

The requested range starts inside the `DP2_DP_SEC_FRAMING4` field definitions, after several shift macros for that register were defined in the previous chunk. It ends inside the `DIG4_AFMT_60958_1` field definitions, before the remaining shift and mask macros for that register appear in the following chunk.

Within the requested line range there are 2,166 visible `#define` lines: 1,082 `__SHIFT` macros and 1,084 `_MASK` macros. The mask count is higher because the range starts with tail masks for `DP2_DP_SEC_FRAMING4`, while the range also ends after two shift macros for `DIG4_AFMT_60958_1`.

## APIs And Data Defined

This chunk exports register bitfield metadata through preprocessor macros. The macro naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for the field least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask, normally using an `L` integer suffix.

The first visible section completes and extends the `DP2_*` DisplayPort instance:

- `DP2_DP_SEC_FRAMING4` tail fields for SST SDP splitting, secondary-data collision status/ack, and audio mute state.
- `DP2_DP_SEC_AUD_N`, `DP2_DP_SEC_AUD_N_READBACK`, `DP2_DP_SEC_AUD_M`, and `DP2_DP_SEC_AUD_M_READBACK` for 24-bit audio clock values.
- `DP2_DP_SEC_TIMESTAMP` and `DP2_DP_SEC_PACKET_CNTL` for secondary packet timestamp mode and audio sample packet metadata such as coding type, priority, version, and channel-count override.
- `DP2_DP_MSE_RATE_CNTL`, `DP2_DP_MSE_RATE_UPDATE`, `DP2_DP_MSE_SAT0` through `DP2_DP_MSE_SAT2`, `DP2_DP_MSE_SAT_UPDATE`, `DP2_DP_MSE_LINK_TIMING`, and `DP2_DP_MSE_MISC_CNTL` for MST/MSE stream allocation, rate, update, link timing, blank code, timestamp mode, and zero-encoder controls.
- `DP2_DP_DPHY_BS_SR_SWAP_CNTL`, `DP2_DP_DPHY_HBR2_PATTERN_CONTROL`, and `DP2_DP_MSE_SAT*_STATUS` for DPHY support and MSE allocation readback/status.
- `DP2_DP_MSA_TIMING_PARAM1` through `DP2_DP_MSA_TIMING_PARAM4` for DisplayPort main-stream timing totals, starts, sync widths/polarities, and active size.
- `DP2_DP_MSO_CNTL`, `DP2_DP_MSO_CNTL1`, `DP2_DP_DSC_CNTL`, and `DP2_DP_DSC_BYTES_PER_PIXEL` for multi-stream output and Display Stream Compression settings.
- `DP2_DP_SEC_CNTL2` through `DP2_DP_SEC_CNTL7` for generic secondary packet send, pending, deadline, any-line, line-number, active, and idle-send fields.
- `DP2_DP_DB_CNTL`, `DP2_DP_MSA_VBID_MISC`, `DP2_DP_SEC_METADATA_TRANSMISSION`, and `DP2_DP_ALPM_CNTL` for double-buffer coordination, VBID/MSA overrides, metadata packet scheduling, and link sleep/standby controls.

The next address block, `dce_dc_dio_dig3_dispdec`, defines `DIG3_*` digital encoder, HDMI, AFMT audio, and TMDS fields:

- Digital frontend/backend and status groups: `DIG3_DIG_FE_CNTL`, `DIG3_DIG_OUTPUT_CRC_CNTL`, `DIG3_DIG_OUTPUT_CRC_RESULT`, `DIG3_DIG_CLOCK_PATTERN`, `DIG3_DIG_TEST_PATTERN`, `DIG3_DIG_RANDOM_PATTERN_SEED`, `DIG3_DIG_FIFO_STATUS`, `DIG3_DIG_BE_CNTL`, `DIG3_DIG_BE_EN_CNTL`, `DIG3_DIG_VERSION`, `DIG3_DIG_LANE_ENABLE`, and `DIG3_FORCE_DIG_DISABLE`.
- HDMI packet and link groups: `DIG3_HDMI_METADATA_PACKET_CONTROL`, `DIG3_HDMI_CONTROL`, `DIG3_HDMI_STATUS`, `DIG3_HDMI_AUDIO_PACKET_CONTROL`, `DIG3_HDMI_ACR_PACKET_CONTROL`, `DIG3_HDMI_VBI_PACKET_CONTROL`, `DIG3_HDMI_INFOFRAME_CONTROL0/1`, `DIG3_HDMI_GENERIC_PACKET_CONTROL0` through `5`, `DIG3_HDMI_GC`, and fixed-rate ACR/status pairs such as `DIG3_HDMI_ACR_32_*`, `44_*`, `48_*`, and `STATUS_*`.
- AFMT payload groups: `DIG3_AFMT_AUDIO_PACKET_CONTROL2`, `DIG3_AFMT_ISRC1_*`, `DIG3_AFMT_ISRC2_*`, `DIG3_AFMT_MPEG_INFO*`, `DIG3_AFMT_GENERIC_HDR`, `DIG3_AFMT_GENERIC_0` through `7`, `DIG3_AFMT_AUDIO_INFO*`, `DIG3_AFMT_60958_*`, `DIG3_AFMT_AUDIO_CRC_*`, `DIG3_AFMT_RAMP_CONTROL*`, `DIG3_AFMT_STATUS`, `DIG3_AFMT_AUDIO_PACKET_CONTROL`, `DIG3_AFMT_VBI_PACKET_CONTROL*`, `DIG3_AFMT_INFOFRAME_CONTROL0`, `DIG3_AFMT_AUDIO_SRC_CONTROL`, and `DIG3_AFMT_CNTL`.
- TMDS groups: `DIG3_TMDS_CNTL`, `DIG3_TMDS_CONTROL_CHAR`, `DIG3_TMDS_CONTROL0_FEEDBACK`, `DIG3_TMDS_STEREOSYNC_CTL_SEL`, `DIG3_TMDS_SYNC_CHAR_PATTERN_*`, `DIG3_TMDS_CTL_BITS`, `DIG3_TMDS_DCBALANCER_CONTROL`, `DIG3_TMDS_SYNC_DCBALANCE_CHAR`, and `DIG3_TMDS_CTL0_1_GEN_CNTL` / `DIG3_TMDS_CTL2_3_GEN_CNTL`.

The following address block, `dce_dc_dio_dp3_dispdec`, mirrors the DisplayPort surface for `DP3_*`:

- Link/video setup groups such as `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_MSA_COLORIMETRY`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_MSA_MISC`, `DP3_DP_VID_TIMING`, `DP3_DP_VID_N`, `DP3_DP_VID_M`, `DP3_DP_LINK_FRAMING_CNTL`, `DP3_DP_HBR2_EYE_PATTERN`, `DP3_DP_VID_MSA_VBID`, and `DP3_DP_VID_INTERRUPT_CNTL`.
- DPHY training, symbol, scrambling, PRBS, CRC, MST CRC, and fast-training groups.
- Secondary packet, MSE/MST, MSA timing, MSO, DSC, DB, metadata, VBID, and ALPM groups equivalent in shape to the visible `DP2_*` groups.

The final visible block starts `dce_dc_dio_dig4_dispdec` and covers the first half of `DIG4_*` HDMI/AFMT definitions:

- Digital frontend, output CRC, clock/test pattern, random pattern, and FIFO status.
- HDMI metadata, control/status, audio, ACR, VBI, infoframe, generic packet, and GCP controls.
- AFMT audio packet layout/channel/stream controls, ISRC payload byte fields, HDMI DB and DME controls, MPEG info, generic packet header/body bytes, generic packet line controls, ACR N/CTS/status registers, audio infoframes, and `DIG4_AFMT_60958_0`.
- The chunk ends after `DIG4_AFMT_60958_1__AFMT_60958_CS_WORD_LENGTH__SHIFT` and `DIG4_AFMT_60958_1__AFMT_60958_CS_ORIGINAL_SAMPLING_FREQUENCY__SHIFT`.

## Control Flow

There is no direct runtime control flow in this chunk. All definitions are compile-time constants.

The implicit consumer flow is:

1. Driver code selects a hardware instance, such as `DP2`, `DIG3`, `DP3`, or `DIG4`.
2. It combines register address macros from sibling generated headers with this chunk's shift and mask macros.
3. Register helper code shifts, masks, writes, or extracts fields from memory-mapped display registers.
4. Hardware side effects then occur in the display engine, such as enabling video streams, programming DisplayPort packet timing, scheduling HDMI/AFMT packets, acknowledging status bits, configuring TMDS patterns, or reading CRC/status values.

Because the chunk itself only declares macros, it performs no branching, no loops, no I/O, no locking, and no validation.

## State And Data Effects

The macros introduce no storage and do not mutate state. Their practical effect appears only when consuming code uses them to access display hardware registers.

The visible fields describe state for:

- DisplayPort stream configuration, link framing, video timing, MSA/VBID fields, secondary packet scheduling, audio N/M values, DSC, MSO, MST/MSE slot allocation, metadata packet line selection, double-buffer status, and ALPM sleep/standby transitions.
- HDMI packet generation, AVMUTE/general-control packets, ACR N/CTS values, audio packet timing, VBI packets, generic packet line selection, infoframes, metadata transmission, error/status bits, and DB update handshakes.
- AFMT audio data, infoframe contents, IEC 60958 channel-status fields, ISRC/UPC/EAN payload bytes, MPEG infoframes, generic packet payload bytes, audio CRC and ramp test controls, source selection, audio clock enable, FIFO overflow/status, and update/acknowledge bits.
- Digital encoder routing and enable state, lane enable state, source selection, stereosync, Dolby Vision enable/missed metadata status, CRC output, FIFO calibration/status, TMDS control characters, feedback, DC balancer, sync pattern, and forced-disable control.

Wrong constants would not be caught locally. They could cause consuming code to program the wrong bit, miss a status flag, acknowledge the wrong interrupt/status condition, corrupt HDMI/DP info packets, misconfigure audio clocks, or break DP link/DSC/MST/MSO behavior.

## Dependencies

This chunk depends on the rest of `dcn_2_1_0_sh_mask.h` for the include guard, surrounding generated context, and adjacent partial register definitions.

External dependencies are mostly generated-header and driver-contract dependencies:

- Register address macros for the same `DP2`, `DIG3`, `DP3`, and `DIG4` registers live in sibling ASIC register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- AMDGPU DCN display code consumes these constants through register-access helpers and generated register-field structures.
- The macro names mirror generated hardware register names. Consumers depend on exact spelling, instance numbering, and field naming.
- The repeated instance blocks rely on hardware-generation consistency. `DP2`/`DP3` and `DIG3`/`DIG4` are intentionally similar, but the authoritative source for correctness is the hardware register database or generator, not this chunk alone.

No local include, type, function, or build-system dependency is introduced in the requested range beyond the C preprocessor.

## Risks And Invariants

- The chunk is not self-contained. It starts after the `DP2_DP_SEC_FRAMING4` comment and several shift definitions, and ends before the rest of `DIG4_AFMT_60958_1`.
- The primary invariant is mask/shift alignment: every complete field should have a mask whose set bits match the shift and field width expected by hardware.
- Single-bit status and acknowledgement fields are high risk despite their small masks. Misaligned `_ACK`, `_CLR`, `_PENDING`, `_MISSED`, `_ERROR`, or `_STATUS` bits can lose or falsely clear hardware events.
- Multi-field packet byte registers use repeated 8-bit layouts. Mechanical mistakes in byte numbering, instance prefixes, or masks could corrupt HDMI/AFMT metadata packets without producing compile errors.
- `DP2_*` and `DP3_*`, as well as `DIG3_*` and `DIG4_*`, are largely mirrored. Copy/paste or regeneration drift between instances should be treated as suspicious unless the hardware spec confirms it.
- Several masks use full high-bit ranges such as `0x80000000L`, `0xFFFF0000L`, or `0xFF000000L`. Signedness assumptions in consuming code should rely on unsigned register helper behavior rather than plain signed arithmetic.
- Generated formatting and macro suffixes are part of the low-level contract. Renaming, reflowing values, or normalizing suffixes can break table-generation assumptions or make diffs harder to audit.

## Unresolved Cross-Chunk References

- Lines before 39598 contain the `//DP2_DP_SEC_FRAMING4` register comment plus `DP_SST_SDP_SPLITTING`, `DP_SEC_COLLISION_STATUS`, `DP_SEC_COLLISION_ACK`, and `DP_SEC_AUDIO_MUTE` shift definitions. This chunk only contains the last visible shift and all masks for that register.
- Lines after 42024 contain the remaining `DIG4_AFMT_60958_1` shift fields, including validity and right-channel channel-number fields, plus all masks for that register.
- The corresponding register address definitions are outside this `_sh_mask.h` range and must be matched in sibling generated DCN 2.1.0 register headers.
- The actual AMDGPU DCN call sites that program or read these fields are outside this chunk, so field usage patterns, ordering requirements, and required polling/acknowledgement sequences are not visible here.
- The generator and hardware register specification that justify these numeric masks and shifts are not present in the range; correctness cannot be independently derived from the macros alone.


### chunk_0eee5a834413_0018 lines 42025-44412

# Chunk Research: chunk_0eee5a834413_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 42025-44412

## Scope

This chunk is a generated DCN 2.1.0 ASIC register shift/mask header slice. It contains C preprocessor constants only, not executable code. The requested range starts inside the `DIG4_AFMT_60958_1` bitfield definitions and ends after `DSCC0_DSCC_STATUS` in the first DSC0 compressor block.

The visible content is organized as comment-delimited register groups followed by paired `__SHIFT` and `_MASK` macros. Within this range there are 2,180 visible `#define` lines: 1,089 shift definitions and 1,091 mask definitions. The two-extra mask count is caused by the chunk boundaries starting and ending in the middle of larger generated register sections rather than on complete logical block boundaries.

## APIs And Data Defined

The chunk exports preprocessor macros with the generated hardware naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that field, usually with an `L` integer suffix.

The first visible region completes and extends the `DIG4` digital encoder surface. It includes AFMT audio channel status and audio test/CRC controls, audio status and packet-control fields, VBI/generic packet fields, infoframe update fields, digital backend routing and enable fields, TMDS control-character generation, TMDS DC balancing, TMDS feedback/stereosync, lane enable, and generic HDMI packet control fields. The chunk starts after the beginning of `DIG4_AFMT_60958_1`, so the complete register group is only recoverable with the prior chunk.

The next major address block is `dce_dc_dio_dp4_dispdec`. `DP4_*` groups define DisplayPort link control, pixel format, MSA colorimetry and timing, video stream control, steering FIFO fields, DPHY training/symbol/scrambler/CRC controls, secondary packet/audio/timestamp controls, MST/MSE slot allocation and timing, MSO and DSC controls, secondary packet metadata, double-buffering, VBID misc fields, DSC bytes-per-pixel, and ALPM fields.

The following `dce_dc_dcio_dcio_dispdec` block covers DCIO-level configuration. It defines generic DC registers, reference-clock control, UNIPHY A-E link and channel crossbar controls, write-command delay, pinstraps, embedded-panel power sequencing, backlight PWM, GSL/genlock/swaplock pad controls, DCIO clock control, and DCIO soft-reset fields.

The `dce_dc_dcio_dcio_chip_dispdec` block defines GPIO and pad-control masks for display pins. It includes generic GPIO A/B/C/D/E/F/G fields, DDC1-DDC5 and DDCVGA data/clock fields, genlock/swaplock fields, HPD1-HPD6 masks/enables/readback, power-sequencing pins, pad strengths, AUX PHY control, TX/RX enable, pullup enable, AUX control registers, DDC I2C pad mode and voltage-control bits, and per-AUX power-good bits.

The final visible portion starts the DSC0 register families: `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*`. It defines DSC clock/debug controls, DSCC input-interface underflow/status/pixel-format fields, picture width/height fields, DSCC slice/ICH configuration, rate-control buffer model size, disable-ICH, and double-buffer update-pending status.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants that become meaningful only when included by AMD display driver source and expanded through register helper macros.

The indirect consumer flow is:

1. A DCN21 display component includes `dcn_2_1_0_sh_mask.h` plus the matching offset header.
2. A register-list or field-list macro expands the generated names into C struct initializers or register helper calls.
3. Runtime code uses those struct fields with helper APIs such as `REG_READ`, `REG_WRITE`, `REG_SET`, `REG_UPDATE`, and `REG_GET`.
4. The helper composes or extracts memory-mapped hardware register values using the masks and shifts defined here.

For example, DCN21 resource code populates DSC shift/mask tables through `DSC_REG_LIST_SH_MASK_DCN20(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN20(_MASK)`, which consume `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` names visible at the end of this chunk. DCN21 GPIO code includes this header and uses `DC_GPIO_*` masks to translate GPIO IDs to offsets and masks. DCN21 DMUB and IRQ code also include the same generated header, though the specific fields they consume may live in other chunks of this file.

## State And Data Effects

The macros allocate no storage and mutate no state by themselves. Their state effect is entirely through downstream register access.

The constants describe hardware state fields for:

- DIG4 HDMI/TMDS/audio packet generation, packet update, CRC/status acknowledgement, backend source selection, lane enable, and force-disable control.
- DP4 link bring-up and video stream state, including DPHY training, CRC readback, scrambling, secondary packets, MST/MSE allocation, DSC transport, metadata, VBID, ALPM, and double-buffer status.
- DCIO clock, pinstrap, UNIPHY routing, soft reset, backlight PWM, panel power sequence, and external synchronization pads.
- GPIO/DDC/HPD/AUX pad state, including input/output enables, readback, pullups, AUX termination, DDC I2C mode, pad voltage controls, and AUX/I2C power-good status.
- DSC0 compressor and compressor-interface configuration, including input format, component depth, dimensions, slice layout, ICH behavior, buffer model size, and update-pending status.

Incorrect constants would not fail locally in this header. They would cause downstream code to set, clear, acknowledge, or poll the wrong hardware bits, potentially affecting display link training, audio metadata, HDMI/DP packet delivery, HPD/DDC/AUX pin behavior, embedded-panel sequencing, backlight PWM, DSC enablement, or underrun/error status handling.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard and file-level generation context are outside the requested range.
- Register address macros are in matching DCN offset headers, while this file provides only shift and mask values.
- AMD display code expects exact generated macro spelling. Register-list macros such as `SRI`, `SR`, `DSC_SF`, `LE_SF`, `HPD_MASK_SH_LIST`, `DDC_MASK_SH_LIST`, and related helpers combine these names with offsets and struct field names.
- DCN21 resource and GPIO code include `dcn/dcn_2_1_0_sh_mask.h` directly, and DSC support reuses DCN20 DSC register-list macros whose field names match the `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` definitions visible here.
- The header is coupled to the ASIC register specification or generator that produced it. The authoritative field meanings and reset semantics are not present in this chunk.

No function, type, enum, or inline API is introduced here. The only language-level dependency is the C preprocessor.

## Risks And Invariants

- The chunk is not syntactically or logically self-contained. It starts inside `DIG4_AFMT_60958_1` and ends immediately after `DSCC0_DSCC_STATUS`, before later DSCC interrupt/PPS fields.
- Macro names are part of a generated hardware contract. Renaming fields can break compile-time expansion in resource, GPIO, DSC, DIO, DMUB, or IRQ code.
- Mask and shift consistency is the core invariant. Each field mask must align with its shift and width; this generated header performs no self-checking.
- Repeated instance blocks are easy to corrupt mechanically. `DIG4`/`DP4` mirror other DIG/DP instances elsewhere in the file, while GPIO groups repeat similar data/clock/A/EN/Y patterns across DDC and HPD pins.
- Many fields are status, pending, clear, or acknowledgement bits. A wrong single-bit mask can acknowledge the wrong hardware event, leave an interrupt/status stuck, or hide a real error.
- Wide fields such as timing dimensions, MSA values, secondary packet line numbers, PWM periods, and DSC picture dimensions depend on exact bit widths. Truncation or shifted masks could produce valid-looking but wrong display programming.
- The DCIO/GPIO/AUX pad controls are board- and PHY-sensitive. Incorrect values can affect physical link behavior, DDC/AUX communication, HPD detection, panel power sequencing, or pad electrical settings.
- Cross-generation reuse is risky. Similar macro names appear in DCN 2.0, 3.x, DPCS, and later headers, but values may differ by ASIC generation.

## Unresolved Cross-Chunk References

- Lines before 42025 contain the start of `DIG4_AFMT_60958_1`, including earlier fields in that register group.
- Lines after 44412 continue the DSCC0 block with interrupt/status, PPS configuration, memory power, debug/error, rate-buffer, and DSCRM-related DSC fields.
- The complete generated header prologue, include guard, and earlier DIG4/HDMI register families are outside this range.
- The matching DCN 2.1.0 offset definitions are outside this chunk and are required to turn these field masks into memory-mapped register addresses.
- Runtime consumers that give these constants behavior are outside this header, including DCN21 resource tables, DCN21 GPIO translation/factory code, DIO/link encoder helpers, DMUB support, IRQ service, and DSC programming code.
- The hardware register database or generator that proves the bit positions and masks is not visible in the repository slice examined here.


### chunk_a5bd21ac3668_0019 lines 44413-46869

# Chunk Research: chunk_a5bd21ac3668_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 44413-46869

## Scope

This chunk is a generated register shift/mask section for AMD DCN 2.1 Display Stream Compression hardware. It contains preprocessor constants only: `*_SHIFT` values and `*_MASK` bitmasks for fields in DSC top, DSCCIF, DSCC, and DC perfmon register blocks. There are no C functions, structs, declarations with storage, or executable statements in the requested range.

The range starts at `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS`, after the earlier `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, and `DSCC0_DSCC_STATUS` fields, and ends after only the `SHIFT` define for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL`. The corresponding mask and later DSCC4 fullness/debug-bus fields are outside this chunk.

## APIs And Register Fields

The API surface is the macro namespace consumed by AMD display register-helper code. Each visible register field has a pair like:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The chunk contains 2,139 `#define` lines. Visible register groups include:

- `DSCC0_*`: tail of the DSC0 DSCC block, from interrupt/status-control fields through PPS config, memory power, error counters, fullness counters, and test debug bus rotate.
- `DC_PERFMON19_*`: DSC0 performance monitor control, counter control, counter state, interrupt/status/ack, low/high counter-value fields, and read-selection fields.
- `DSC_TOP1` through `DSC_TOP4`: top-level DSC clock/debug fields for DSC instances 1-4, including `DSC_CLOCK_EN`, clock-gating disables, `DSC_DBG_EN`, and test clock mux select.
- `DSCCIF1` through `DSCCIF4`: input interface config fields for underflow recovery/status/interrupt enable, input pixel format, bits per component, double-buffer pending status, picture width, and picture height.
- `DSCC1` through most of `DSCC4`: compressor core fields for configuration, status, interrupt enables/status bits, PPS registers 0-22, memory power control, squared-error counters, max absolute error counters, and rate-buffer fullness counters.
- `DC_PERFMON20`, `DC_PERFMON21`, and `DC_PERFMON22`: performance monitor field definitions corresponding to DSC instances 1, 2, and 3.

The DSCC PPS fields map the DRM DSC picture parameter set and rate-control state into hardware registers: DSC version, line buffer depth, bits per component/pixel, RGB/native 4:2:2/native 4:2:0 flags, picture and slice dimensions, chunk size, initial delays, scale intervals, BPG offsets, initial/final offsets, flatness QP bounds, RC model size, RC buffer thresholds 0-13, and RC range parameters 0-14.

## Control Flow

There is no local control flow. Runtime control flow appears in consumers that include this header with the corresponding DCN 2.1 offset header and build register tables.

The relevant DSC flow in the display driver is:

- `dsc2_construct()` stores `dcn20_dsc_registers`, `dcn20_dsc_shift`, and `dcn20_dsc_mask` tables for a DSC instance.
- `dsc2_validate_stream()` and `dsc2_set_config()` call `dsc_prepare_config()` to convert a display DSC config into `struct dsc_reg_values`.
- `dsc_write_to_registers()` uses `REG_SET*` helpers and field names such as `DSCC_PPS_CONFIG1`, `BITS_PER_PIXEL`, and `CHUNK_SIZE`. Those helpers ultimately use the shift/mask values defined here to pack fields into MMIO register writes.
- `dsc2_enable()` and `dsc2_disable()` use `DSC_TOP_CONTROL.DSC_CLOCK_EN`, whose instance-specific definitions are present here for `DSC_TOP1` through `DSC_TOP4` and in adjacent chunks for other instances.
- `dsc2_read_state()` and `dsc2_read_reg_state()` use `REG_GET`/`REG_READ` to unpack PPS and status fields with these masks.

Performance monitor and debug fields in this chunk do not implement control flow themselves; they provide the bit positions for code that programs or reads DC perfmon counters and DSC debug state elsewhere.

## State And Data Effects

This chunk mutates no software state. Its values define how software reads and writes hardware state:

- DSCC interrupt fields track rate-buffer overflow/underflow and rate-control buffer-model overflow events for buffers/models 0-3, plus matching interrupt enable bits.
- DSCCIF fields expose input-interface underflow recovery/status/interrupt enable and input stream format metadata.
- PPS fields program the active compression picture parameter set and rate-control model for each DSCC instance.
- Memory power fields select default low-power state, force/disable memory power behavior, and expose memory power state for DSCC core and native 4:2:2 memory.
- Error and fullness fields expose diagnostic counters: squared error lower/upper words per component, max absolute error per component, rate-buffer max fullness, and rate-control-buffer max fullness.
- Perfmon fields configure event selection, counted-value type, increment/run/stop/start modes, counter state, interrupt status/ack bits, and counter low/high readback.

Correct state interpretation depends on pairing these `*_SHIFT` and `*_MASK` constants with the matching register addresses from `dcn_2_1_0_offset.h`.

## Dependencies

- This header is protected by `_dcn_2_1_0_SH_MASK_HEADER` and is included by DCN 2.1 display code together with `dcn_2_1_0_offset.h`.
- Consumers rely on token-pasting helper macros such as `DSC_SF(reg_name, field_name, post_fix)` in `dcn20_dsc.h`, which resolve names like `DSCC0_DSCC_PPS_CONFIG1__BITS_PER_PIXEL_MASK`.
- Register access helpers from the AMD display stack, including `REG_SET`, `REG_SET_2`, `REG_SET_6`, `REG_GET`, `REG_UPDATE`, and `REG_WAIT`, combine register offsets with these masks/shifts.
- DSC programming depends on structures and helpers outside this chunk: `struct dcn20_dsc`, `struct dsc_reg_values`, `struct drm_dsc_config`, `dsc_prepare_config()`, `calc_rc_params()`, and `dscc_compute_dsc_parameters()`.
- The repeated instance naming scheme depends on matching generated register address names: `DSC_TOPn_*`, `DSCCIFn_*`, `DSCCn_*`, and `DC_PERFMON19..22_*`.

## Risks And Invariants

- The file is generated-style hardware metadata. Manual edits are high risk because a single wrong mask or shift silently corrupts MMIO programming or readback.
- Instance consistency is an invariant. `DSCC1`, `DSCC2`, `DSCC3`, and `DSCC4` mostly repeat the same field layout; divergence must reflect actual hardware, not formatting drift.
- Width constraints are encoded only by masks. For example, `BITS_PER_PIXEL` is 10 bits, picture/slice dimensions are 16 bits, RC range QP fields are 5 bits, BPG offsets are 6 bits, and fullness counters use 18-bit masks. Callers must provide values that fit before packing.
- Some status/ack/control fields share registers. Incorrect write values can clear or enable interrupt conditions unexpectedly, especially in `DSCC*_DSCC_INTERRUPT_CONTROL_STATUS` and `DC_PERFMON*_PERFMON_CVALUE_INT_MISC`.
- This line range is not a syntactically independent semantic unit. It starts after the DSCC0 config/status definitions and ends before the DSCC4 rate-control fullness block is complete.
- `DSCCIF*_CONFIG0__BITS_PER_COMPONENT` has the same field name as `DSCC*_PPS_CONFIG0__BITS_PER_COMPONENT`; consumer code uses special-case token-pasting in some places to avoid duplicate-field-name ambiguity.
- The visible DC perfmon numbering is offset from DSC instance numbering: DSC0 uses `DC_PERFMON19`, DSC1 uses `DC_PERFMON20`, DSC2 uses `DC_PERFMON21`, and DSC3 uses `DC_PERFMON22`; a merged map must preserve that association.

## Unresolved Cross-Chunk References

- The matching `DSCC0_DSCC_CONFIG0`, `DSCC0_DSCC_CONFIG1`, and `DSCC0_DSCC_STATUS` definitions immediately precede this chunk.
- The mask for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and the remaining DSCC4 rate-control fullness/debug-bus definitions immediately follow this chunk.
- DSC0 top-level and DSCCIF0 field definitions are outside this range but are needed for the full DSC0 register table.
- Later DSC instances beyond DSCC4, if present in this file, are outside the range.
- The corresponding register addresses in `dcn_2_1_0_offset.h` are outside this chunk and are required to validate complete MMIO mappings.
- The actual register programming and readback behavior is implemented in display DSC and perfmon code outside this generated mask header.


### chunk_1cb2a3ce5789_0020 lines 46870-49443

# Chunk Research: chunk_1cb2a3ce5789_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 46870-49443

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains C preprocessor constants only: every hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, control statements, or storage definitions in this range.

The range starts inside the tail of the DSC4 compressor block, covers the DSC5 compressor and perfmon blocks, the DMCUB controller register fields, MCIF writeback instance 2, DCHVM and legacy VGA indexed registers, and a large Azalia HDMI/DP audio endpoint section. It ends inside the Azalia input CRC0 result channel list.

## APIs And Data Defined

- The exported API surface is the macro namespace in this header. Consumers include this file together with the corresponding offset header, then use the generated masks and shifts to compose or decode MMIO register values.
- The chunk contains 2,123 `#define` lines for 404 visible register names.
- The first visible register data belongs to `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and following DSCC4 fullness/debug fields; the chunk boundary omits earlier DSCC4 context.
- The DSC5 groups define fields for `DSC_TOP5`, `DSCCIF5`, and `DSCC5`: clock/debug enable bits, input interface underflow status, input pixel format, picture size, slice layout, DSC PPS fields, rate-control buffer thresholds, error counters, memory power control, and debug bus rotation.
- `DC_PERFMON23` and `DC_PERFMON24` define performance counter control, state, interrupt, current value, high/low readback, run-enable, count-off, and counter selection fields for DSC4/DSC5 perfmon address blocks.
- The `DMCUB_*` group defines memory-region offsets and tops, region-3 cache-window base/top/offset fields, interrupt enable/ack/status/type fields, external interrupt metadata, fetch/write fault addresses, security/memory control, inbox/outbox base/size/pointers, timers, scratch registers, enable/reset/light-sleep controls, GPINT data, wake interrupt, memory power, current timer, and processor ID fields.
- `MCIF_WB2_*` defines writeback buffer manager fields for enable/locking/interrupts, current and next buffer status, luma/chroma pitch, per-buffer status and status2 fields for four buffers, buffer addresses and offsets, VCE control, p-state/watermark/QoS controls, clock gating, warm-up/self-refresh, luma/chroma sizes, high address bits, and per-buffer resolutions.
- `DCHVM_*` exposes basic host-VM control, clock, memory, RIOMMU control, and RIOMMU status masks.
- Legacy VGA register groups `SEQxx`, `CRTxx`, `GRAxx`, and `ATTRxx` define indexed VGA sequencer, CRT controller, graphics controller, and attribute controller bitfields.
- The `AZALIA_F2_*` and related audio groups define converter format, stream/channel IDs, digital converter status and channel-status override fields, widget and pin capabilities, speaker/channel allocation, audio descriptors, multichannel enables, HBR, lipsync, sink-info access, LPIB snapshots, format-change reporting, remote keepalive, descriptor tables, sink manufacturer/product/description/port ID fields, and input CRC0 channel results.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is created by code outside this header that reads or writes DCN, DMCUB, MCIF writeback, VGA, or Azalia registers through DRM register accessor macros.

The field definitions imply typical external flows:

- DSC programming code sets DSC top clocks, input interface parameters, DSCC PPS registers, slice geometry, rate-control thresholds, and interrupt enables, then polls double-buffer update and overflow/underflow status fields.
- Perfmon code selects events and counter modes, starts or stops counters, reads low/high value fields, and acknowledges counter interrupts.
- DMCUB initialization/configuration code programs protected memory windows, enables interrupts, exchanges commands through inbox/outbox pointers, handles GPINT and timer interrupts, and clears security/fault status.
- Writeback code configures buffer addresses, dimensions, pitches, buffer manager state, watermarks, QoS, and p-state behavior, then reads buffer status/error fields.
- Audio code programs Azalia converter format/channel status and reads sink capability, descriptor, LPIB, format-change, and CRC fields.

## State And Data Effects

- The macros themselves do not allocate storage or mutate state.
- When used by callers, these constants target hardware-visible state: display stream compression registers, DMCUB firmware interface state, writeback buffer manager state, VGA compatibility registers, and HDMI/DP audio codec endpoint state.
- Several fields represent status or latch/ack behavior, including DSC underflow/overflow bits, perfmon interrupt status/ack bits, DMCUB interrupt ack/status/type bits, DMCUB fault clear bits, MCIF writeback interrupt/error bits, Azalia format-change fields, and input CRC readback fields.
- Some registers are split across low/high or low/right companion fields. Examples include DMCUB region offsets plus `_OFFSET_HIGH`, writeback address low/high fields, perfmon low/high value fields, and MCIF current-line low/right fields.
- The correctness invariant is positional and semantic, not algorithmic: each mask must match its shift and the hardware register specification used by the corresponding offset macros.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`, which supplies the register addresses for the field names defined here.
- Callers usually consume these names through generated AMD display register tables and helper macros that combine `reg`, `mask`, and `shift` entries.
- The register block names depend on the DCN 2.1 ASIC register map: `dce_dc_dsc*_dispdec_*`, `dce_dc_dmu_dmcub_dispdec`, `dce_dc_mmhubbub_mcif_wb2_dispdec`, `dce_dc_dchvm_hvm_dispdec`, VGA indexed blocks, and Azalia endpoint/controller blocks.
- Azalia converter-format field encodings have related enum definitions elsewhere, for example in `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`; this chunk only defines bit placement, not enumerated meanings.
- Hardware programming order, volatile MMIO access, locking, polling, and interrupt handling are all outside this file.

## Risks And Invariants

- The chunk is not a syntactically meaningful standalone header segment. It begins after the shift definition/comment for `DSCC4_DSCC_RATE_CONTROL_BUFFER0_MAX_FULLNESS_LEVEL` and ends before the remaining `AZALIA_INPUT_CRC0_CHANNEL6/7` and subsequent CRC1 definitions.
- Generated register headers are fragile under manual edits. A one-bit mask or shift error can silently misprogram hardware registers.
- Many field names are repeated by instance number, such as `DSCC4` versus `DSCC5`, `DC_PERFMON23` versus `DC_PERFMON24`, and writeback buffers 1 through 4. Copy/paste or generator drift across instances would be hard to detect from this chunk alone.
- Several fields use full-width `0xFFFFFFFFL` masks while others use narrow high-bit masks such as `0x80000000L`; consumers must treat these as unsigned register fields despite the `L` suffix.
- Status and ack fields sharing a register can require write-one-to-clear or hardware-specific read/modify/write behavior. The mask header does not encode those side effects.
- DMCUB and MCIF address fields split address bits across low/high or shifted fields. Consumers must preserve alignment assumptions, for example region offsets shifted by 8 bits and top-address enable bits at bit 31.
- VGA and Azalia compatibility registers have externally specified encodings; the mask values alone do not validate whether a programmed value is legal.

## Unresolved Cross-Chunk References

- The immediately preceding DSCC4 register definitions are outside this chunk, including the start of the rate-buffer/rate-control sequence.
- The remaining Azalia input CRC0 channels and the following CRC1 result block continue after line 49443.
- The corresponding register address definitions in `dcn_2_1_0_offset.h` are outside the requested range.
- The generated register table macros that bind these masks/shifts into driver structs are outside this chunk.
- Actual register access sites, synchronization rules, interrupt service paths, DMCUB firmware protocols, DSC PPS programming logic, and writeback/audio validation are all in other driver source files.
- The generator or source specification used to produce this header is not visible in this range, so field correctness can only be checked against adjacent generated headers or vendor register documentation.


### chunk_f9ea479ab4bc_0021 lines 49444-51920

# Chunk Research: chunk_f9ea479ab4bc_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 49444-51920

## Scope

This chunk is a generated AMD DCN 2.1.0 register shift/mask header segment. It contains only C preprocessor constants, not functions, structs, or executable logic. The constants describe bit positions (`__SHIFT`) and bit masks (`__MASK`) for Azalia/HD-audio controller, codec, stream, and endpoint indexed register fields.

The chunk starts inside the `AZALIA_INPUT_CRC0` result group at channel 6 and ends inside `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, after the `NON_AUDIO_MASK` definition. Both boundaries therefore depend on adjacent chunks for complete register-family coverage.

## APIs and Constants

The exposed API surface is a set of macros consumed by AMDGPU/DCN register access helpers and generated register lists. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset.
- `<REGISTER>__<FIELD>_MASK`: bit mask with an `L` suffix, typically 32-bit wide.

Major macro groups in this chunk:

- CRC result fields:
  - `AZALIA_INPUT_CRC0_CHANNEL6/7__INPUT_CRC_CHANNEL6/7`.
  - `AZALIA_INPUT_CRC1_CHANNEL0..7__INPUT_CRC_CHANNEL0..7`.
  - `AZALIA_CRC0_CHANNEL0..7__CRC_CHANNEL0..7`.
  - `AZALIA_CRC1_CHANNEL0..7__CRC_CHANNEL0..7`.
  - These are full-register 32-bit masks with shift `0x0` and mask `0xFFFFFFFFL`.

- F2 input endpoint codec and pin-control fields under `azinputendpoint_f2codecind`:
  - Converter format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`.
  - Converter stream routing: `CHANNEL_ID`, `STREAM_ID`.
  - Digital converter flags: `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`.
  - Widget and pin capabilities: audio channel capability, amplifier flags, format override, unsolicited response, connection list, digital/power/LR-swap, type, impedance/jack/HDMI/DP capability fields.
  - Pin controls: input enable, unsolicited response tag/enable, pin sense, default configuration fields, channel allocation, HBR, per-channel multichannel enable/mute/channel ID, LPIB snapshot/counter fields, input activity/status/infoframe, channel status.

- F2 root/function codec fields under `azroot_f2codecind`:
  - Vendor/device ID, revision ID, subordinate node count.
  - Power state set/active, clock-stop support, power settings reset.
  - Subsystem ID byte views, converter synchronization, codec reset.
  - Function parameters for group type, supported size/rates, stream formats, and power states.

- Stream indexed fields under `azf0stream0_streamind` through `azf0stream15_streamind`:
  - `AZF0STREAM<N>_AZALIA_FIFO_SIZE_CONTROL`: `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, `MAX_LATENCY_SUPPORT`.
  - `AZF0STREAM<N>_AZALIA_LATENCY_COUNTER_CONTROL`: `AZALIA_LATENCY_COUNTER_RESET`.
  - `AZF0STREAM<N>_AZALIA_WORSTCASE_LATENCY_COUNT`, `CUMULATIVE_LATENCY_COUNT`, and `CUMULATIVE_REQUEST_COUNT`: full-width counters.

- Endpoint indexed fields under `azf0endpoint0_endpointind`, `azf0endpoint1_endpointind`, and `azf0endpoint2_endpointind`:
  - Converter capability, stream format, channel/stream ID, digital converter, supported size/rates.
  - Stripe control, ramp rate, GTC presentation-time embedding, and GTC counter delta/min/max.
  - Pin widget/capability, unsolicited response, pin sense, output widget enable, speaker/channel allocation.
  - Audio descriptor `0..13` layouts for supported frequencies and descriptor bytes.
  - Multichannel enable/control fields, lipsync, HBR, sink information `0..8`, hot-plug control, forced unsolicited response, default pin configuration, multichannel mode.
  - IEC 60958 channel-status override registers `CODEC_CS_OVERRIDE_0..8`.
  - Association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.

- Endpoint 3 begins under `azf0endpoint3_endpointind`:
  - Complete converter audio-widget capability field set.
  - Complete converter format field set.
  - Complete channel/stream ID field set.
  - Partial digital converter field set, ending at `NON_AUDIO_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only structure is generated declaration order:

1. Finish the tail of a previous CRC0 input result group.
2. Define complete CRC1/input CRC, CRC0, and CRC1 result groups.
3. Define F2 input endpoint codec/pin fields.
4. Define F2 root/function codec fields.
5. Repeat a fixed stream register pattern for streams 0 through 15.
6. Repeat a large endpoint register pattern for endpoints 0 through 2.
7. Start endpoint 3 with converter-related fields.

Runtime behavior is indirect: driver code includes this header and uses the masks/shifts with register read-modify-write helpers. Field extraction and insertion rely on the mask/shift pairs being numerically consistent with hardware register layout.

## State Model

The macros describe hardware register state rather than local software state.

- CRC result registers are readback/status state for per-channel Azalia audio CRC values.
- Converter state includes audio stream format, stream ID/channel ID routing, digital converter flags, supported format/rate capability, stripe/ramp/GTC timing configuration, and presentation-time deltas.
- Pin state includes connector presence/sense, pin default configuration, channel allocation, multichannel enable/mute/channel IDs, HBR capability/enable, sink description fields, hot-plug/audio-enabled state, unsolicited response state, channel status override values, LPIB snapshots, and interrupt flags/masks/types.
- Stream state covers FIFO sizing and latency measurement counters per Azalia stream index.
- Function/root state covers codec identity, reset, power states, subordinate node count, group type, and supported audio formats.

These constants do not allocate or mutate state. They define the bit-level contract used by code that reads or writes MMIO/register-indirect state elsewhere.

## Dependencies

Direct dependencies visible in this chunk:

- Naming and layout depend on the broader generated register-header convention used by AMDGPU DCN ASIC headers: register names are paired with `__SHIFT` and `_MASK` macros.
- The address block comments such as `azf0controller_azinputcrc1resultind`, `azinputendpoint_f2codecind`, `azroot_f2codecind`, `azf0stream<N>_streamind`, and `azf0endpoint<N>_endpointind` imply matching address/register offset definitions elsewhere, likely in the corresponding `dcn_2_1_0_offset.h` or adjacent generated headers.
- Consumers need companion register address macros for the same register names. This file only supplies field metadata.
- Endpoint and stream groups are indexed by naming convention, not by C arrays or generated loops in this header.

The chunk has no includes, type dependencies, function calls, or macro expansions that depend on locally defined helper macros.

## Risks and Invariants

- Boundary incompleteness: this chunk starts at `AZALIA_INPUT_CRC0_CHANNEL6`, so `AZALIA_INPUT_CRC0_CHANNEL0..5` are outside the chunk. It also ends before the endpoint 3 digital converter macro group is complete.
- Generated-name correctness is critical. A typo in any register or field macro name would silently break driver code that references the expected generated symbol.
- Mask/shift consistency must be preserved. For example, channel/stream IDs use low nibbles (`0x0000000F`, `0x000000F0`), full counters use `0xFFFFFFFFL`, and high status bits such as presence, infoframe valid, and audio enabled use `0x80000000L`.
- Some field names include double semantic use of `MASK`, such as `AUDIO_ENABLED_MASK_MASK`, because the hardware field itself is named `AUDIO_ENABLED_MASK`. This is expected in generated headers but can look suspicious to manual reviewers.
- The `L` suffix may be signed-width-sensitive on unusual compilation targets, but this is normal for Linux register headers on supported architectures. Consumers should treat values as register masks, usually via unsigned register access paths.
- Repeated endpoint/stream blocks invite copy-generation drift. Endpoints 0, 1, and 2 are structurally identical in this chunk, while endpoint 3 is only partially present here.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to complete `AZALIA_INPUT_CRC0_CHANNEL0..5` and to identify the address block that owns `AZALIA_INPUT_CRC0_CHANNEL6/7`.
- The following chunk is needed to complete `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including masks after `NON_AUDIO_MASK`, and likely the remaining endpoint 3 register pattern.
- Companion offset/address definitions for all register names are outside this chunk. This report can identify field masks but cannot bind them to MMIO offsets by itself.
- Driver-side consumers that read/write these fields are outside this generated header segment. Cross-reference with AMD DCN Azalia/audio code is required to determine which fields are actively used, read-only, write-only, or firmware-owned.


### chunk_7a5cc0359c02_0022 lines 51921-54290

# Chunk Research: chunk_7a5cc0359c02_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 51921-54290

## Scope

This chunk is part of a generated AMD DCN 2.1 register shift/mask header. It contains only preprocessor constants for Azalia F0 audio endpoint register fields: no functions, structs, storage, branches, or runtime logic.

The range begins inside the `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` field group, after several shift definitions and early masks from the previous chunk. It then completes the remainder of endpoint 3, contains full `azf0endpoint4_endpointind`, `azf0endpoint5_endpointind`, and `azf0endpoint6_endpointind` address-block macro families, and starts `azf0endpoint7_endpointind` through the first lines of `AUDIO_DESCRIPTOR10`.

## APIs and Macro Surface

The exposed API is a generated macro namespace of register field constants. Each field is represented by one or both of these forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The endpoint 3 section visible here covers the tail of converter digital control plus the rest of that endpoint's converter, pin, sink, multichannel, channel-status override, LPIB, status, and interrupt field definitions. Because the chunk starts mid-group, endpoint 3's `DIGITAL_CONVERTER` shift macros and the first masks are outside this range.

Endpoints 4, 5, and 6 are complete repeated output endpoint blocks. For each endpoint, the chunk defines field shifts and masks for:

- Converter widget capabilities, format programming, stream/channel IDs, digital converter flags, stream format capabilities, sample-size/rate capabilities, stripe control, ramp rate, and GTC embedding/counter delta registers.
- Pin widget capabilities and pin capabilities, including digital, power-control, connection-list, HDMI/DP, jack/presence-related, and EAPD fields.
- Pin controls for unsolicited responses, pin sense, output enable, speaker/channel allocation, HDMI/DP connection flags, LFE/level/downmix fields, and HBR/lipsync response fields.
- Audio descriptors 0 through 13, with fields for `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and for descriptor 0 also `SUPPORTED_FREQUENCIES_STEREO`.
- Multichannel enable registers for channel pairs 01, 23, 45, and 67, including enable, mute, and channel-id fields. The second multichannel enable register repeats the same layout with `MULTICHANNEL*_ENABLE2`, `MUTE2`, and `CHANNEL_ID2` fields.
- Sink information registers `SINK_INFO0` through `SINK_INFO8`, covering manufacturer/product IDs, device ID bytes, port ID bytes, sink description bytes, and connection list length.
- Hot-plug/audio-enabled control, unsolicited response forcing, configuration default topology fields, multichannel mode, codec channel-status override registers 0 through 8, pin association, digital output status, LPIB snapshot control/value/timer, coding type, format-change response/interrupt fields, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.

The endpoint 7 section starts at line 54032 and follows the same generated layout as endpoints 4-6, but this chunk only includes it from converter widget capabilities through the beginning of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`. The remaining descriptor 10 masks and later endpoint 7 groups are outside this chunk.

## Control Flow

There is no executable control flow in the chunk. The only ordering is generated declaration order:

1. Finish the visible tail of `AZF0ENDPOINT3`.
2. Emit complete endpoint blocks for `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, and `AZF0ENDPOINT6`.
3. Emit the beginning of `AZF0ENDPOINT7` up to a partial audio descriptor group.

Runtime behavior is supplied by downstream AMDGPU/DCN register access code. That code can combine these masks and shifts with MMIO or indexed-register values to encode writes, decode reads, acknowledge interrupt fields, or inspect hardware status. This header performs none of those operations itself.

## State and Data Model

The chunk models hardware register state as 32-bit bitfields. The constants identify where each hardware field lives within a register value. Important state categories visible in this range include:

- Audio stream format state: channel count, bits per sample, sample base divisor/multiple/rate, stream type, stream ID, and channel ID.
- Digital audio converter state: digital enable, validity/configuration, preemphasis/copy/non-audio/professional flags, category code, keepalive, stream format support, supported sample rates, supported bit depths, stripe capability, ramp rate, and GTC presentation-time embedding/counter deltas.
- Pin/output state: widget capabilities, pin capabilities, output enable, pin sense, unsolicited response tag/enable/force, HDMI/DP connection flags, hot-plug/audio-enabled flags, speaker and channel allocation, audio descriptors, high bit-rate support, lipsync values, and default configuration topology.
- Multichannel routing state: enable/mute/channel ID fields for channel pairs 01, 23, 45, and 67, with both primary and secondary enable registers.
- Sink identity and topology state: manufacturer ID, product ID, device ID bytes, port ID bytes, sink description bytes, and connection-list length.
- Position/status/interrupt state: LPIB snapshot control and values, coding type, format-change response and acknowledgements, wireless display identification, remote keepalive, audio enable state, and audio enabled/disabled/format changed interrupt flags/masks/types.

Most fields use one-bit or small contiguous masks. Several full-register fields use `0xFFFFFFFFL`, including stream formats, GTC counter deltas, LPIB, timer snapshots, and some sink-identification byte groups.

## Dependencies

- The corresponding generated DCN 2.1 address/offset headers are required to map these register names to actual hardware addresses or endpoint index spaces. This chunk only defines field layout.
- Downstream AMDGPU display/audio code must use register access helpers that apply the masks and shifts consistently. These macros do not provide read/modify/write helpers.
- The macro namespace depends on the broader generated header for prior endpoint definitions, the include guard, and adjacent partial register groups.
- Semantics depend on the DCN 2.1 Azalia/HD-audio hardware register specification. The field names expose intent, but the chunk does not define access permissions, reset values, side effects, or write-one-to-clear behavior.
- Repeated endpoint layout appears intentionally generated. Consumers may rely on endpoint-number substitution only if the corresponding address macros and hardware instances match this same DCN 2.1 contract.

## Risks

- Manual edits are high risk. A wrong shift or mask can silently corrupt audio hardware programming, sink capability decoding, interrupt handling, or stream/channel routing for only one endpoint.
- The repeated endpoint blocks are easy to misreview. Endpoints 4-6 should remain layout-identical where the hardware block is replicated, while endpoint 3 and endpoint 7 are partial only because of chunk boundaries.
- High-bit masks such as `0x80000000L`, `0xF0000000L`, and full-width `0xFFFFFFFFL` use an `L` suffix. This is conventional in generated AMD register headers, but downstream code should still use fixed-width unsigned register types to avoid signed-promotion surprises.
- Some fields are status, some are controls, and some may be write-one-to-clear interrupt bits. This chunk does not identify access mode, so callers must rely on hardware docs or existing register helper usage.
- The chunk starts and ends inside logical register groups. Treating it as self-contained would miss the beginning of endpoint 3's `DIGITAL_CONVERTER` group and the end of endpoint 7's `AUDIO_DESCRIPTOR10` group.

## Unresolved Cross-Chunk References

- The first part of `AZF0ENDPOINT3_AZALIA_F0_CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` is in the previous chunk, including its comment header, all shift macros, and early masks such as `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, and `NON_AUDIO`.
- The remainder of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` and all later endpoint 7 groups are in the next chunk.
- The address definitions for `AZF0ENDPOINT3` through `AZF0ENDPOINT7` registers are not present in this shift/mask slice.
- Runtime users are not visible here, so this chunk cannot determine which macros are actively used by DCN audio setup, hot-plug handling, infoframe programming, or interrupt paths.
- The generator source or canonical register database is outside the chunk, so the masks cannot be independently verified against the ASIC specification from this range alone.


### chunk_70b64247f764_0023 lines 54291-56556

# Chunk Research: chunk_70b64247f764_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 54291-56556

## Scope

This chunk is a generated-style slice of the DCN 2.1 register shift/mask header. It contains C preprocessor constants for Azalia/HD Audio codec endpoint field shifts (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display/audio register helpers. There are no functions, structs, enums, storage objects, branches, includes, or conditional compilation blocks in this range.

The range contains 2,026 `#define` lines grouped under 224 visible register comments. It starts at the final `_MASK` line for `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`, covers the rest of output codec endpoint 7 pin-control/audio-status field definitions, then covers repeated `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT6` input endpoint blocks and the beginning of `AZF0INPUTENDPOINT7`. It ends inside `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`, after several `__SHIFT` definitions and before the corresponding remaining shifts/masks.

## APIs And Data Defined

The exported API is the macro naming convention consumed by register access layers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a memory-mapped or indexed Azalia codec register.
- `<REGISTER>__<FIELD>_MASK`: field mask used for packing, clearing, or extracting that field.

Major register families visible in this chunk:

- Output endpoint 7 audio descriptor continuation: `AUDIO_DESCRIPTOR11` through `AUDIO_DESCRIPTOR13`, each defining `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2`. The chunk starts with only the final mask for `AUDIO_DESCRIPTOR10`.
- Output endpoint 7 pin-control fields: multichannel enable/mute/channel IDs, lipsync response, HBR capability/enable, sink manufacturer/product/port/description bytes, hot-plug/audio-enabled state, forced unsolicited response payload, configuration default fields, multichannel mode, IEC 60958 channel-status override fields 0-8, association info, digital output status, LPIB snapshot/state/timer, coding type, format-change flags/reason/response, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status fields.
- Input endpoint address blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint6_inputendpointind`, plus the initial part of `azf0inputendpoint7_inputendpointind`.
- For each complete input endpoint block, the chunk defines converter audio widget capabilities; converter format, channel/stream ID, digital converter control, supported stream formats, supported size/rates; input pin audio widget and pin capabilities; unsolicited response control and force payload; input pin sense; widget enable; multichannel enable fields for channels 0-7; HBR response; channel allocation; hot-plug/audio-enabled state; configuration default; LPIB snapshot/current/timer fields; input activity/status controls; and audio infoframe fields.

Most input endpoint blocks are structurally identical except for the endpoint number embedded in the macro prefix. The repeated layout is part of the public macro API because consumer tables and register helpers depend on exact generated names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish output endpoint 7 audio descriptor and pin-control groups.
2. Define output endpoint 7 channel-status override, LPIB, format-change, keepalive, and audio interrupt-status fields.
3. Enter the input endpoint indexed address blocks.
4. Repeat the same converter/pin/control/status/infoframe field layout for input endpoints 0-6.
5. Start the input endpoint 7 block and stop inside its second multichannel-enable register.

Runtime sequencing is implemented elsewhere by AMDGPU display/audio code that includes this header with the matching offset header and passes these field macros into register read/modify/write helpers.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware registers, allocate memory, mutate driver state, or take locks.

The macros indirectly affect hardware state when used by consumers. Incorrect shifts or masks would cause register helper macros to preserve, set, clear, or extract the wrong Azalia codec bits. The affected state surface includes EDID-derived audio descriptors, HDMI/DP sink information, HBR audio enablement, hot-plug audio state, unsolicited response generation, IEC 60958 channel-status metadata, LPIB reporting, audio format-change signaling, input stream/channel routing, pin presence/sense reporting, and audio infoframe fields.

Several visible fields are state-sensitive:

- `AUDIO_ENABLED`, `AUDIO_ENABLE_STATUS`, and audio enabled/disabled/format-changed interrupt fields participate in audio hot-plug and notification state.
- `UNSOLICITED_RESPONSE_*` fields expose hardware event generation; consumers must know enable, tag, payload, and force semantics outside this header.
- `LPIB`, `LPIB_SNAPSHOT_LOCK`, and timer snapshot fields are playback/capture position metadata where stale or incorrectly packed values can break audio position reporting.
- `MULTICHANNEL*_ENABLE`, `MUTE`, and `CHANNEL_ID` fields encode per-channel routing and muting; each four-channel register packs enable/mute/channel ID fields at repeated byte lanes.
- `INFOFRAME` and `CHANNEL_ALLOCATION` fields encode HDMI/DP audio presentation metadata that must match sink capabilities and stream format.

## Dependencies

Visible and inferred dependencies:

- The matching register address/index definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_offset.h`; this shift/mask header is not sufficient for MMIO or indexed register access by itself.
- DCN 2.1 code includes this file alongside the offset header in places such as `display/dmub/src/dmub_dcn21.c`, `display/dc/gpio/dcn21/*`, `display/dc/irq/dcn21/irq_service_dcn21.c`, and `display/dc/resource/dcn21/dcn21_resource.c`.
- AMDGPU register helper macros such as `REG_GET`, `REG_SET_FIELD`, `REG_UPDATE`, indexed-register helpers, and generated register-field tables depend on exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` spelling.
- Audio programming logic outside this chunk maps HDMI/DP audio capabilities and stream state onto Azalia fields such as audio descriptors, lipsync, HBR, channel allocation, channel status, LPIB, and hot-plug audio enablement.
- Hardware register database generation is an external dependency. The local source provides generated constants but does not encode access type, reset value, write-one-to-clear behavior, or validation against silicon documentation.

## Risks And Invariants

- Boundary risk: line 54291 is only `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10__DESCRIPTOR_BYTE_2_MASK`; the register comment and earlier descriptor 10 shift/mask fields are before this chunk.
- Boundary risk: line 56556 stops inside `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`; the remaining `MULTICHANNEL7` shifts and all masks for that register continue after this range.
- The chunk has 1,017 `__SHIFT` definitions and 1,009 `_MASK` definitions. The mismatch is explained by the split boundaries: one leading mask without its shifts and multiple trailing shifts without their masks. Complete registers inside the chunk should still have matching shift/mask pairs.
- Field masks must align with their shifts. Wide fields such as sink IDs, port IDs, LPIB values, timer snapshots, unsolicited response payloads, association info, stream formats, and infoframe payload bytes depend on exact width preservation.
- Repeated endpoint blocks are easy to copy or generate with one-off endpoint-number mistakes. A defect may affect only one input endpoint or one channel lane while the other seven instances appear correct.
- The macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit can create duplicate macro names or bind code to the wrong DCN hardware layout.
- This header does not identify which fields are read-only, write-only, sticky, self-clearing, or write-one-to-clear. Consumers must derive access semantics from driver logic or hardware documentation.
- Audio-descriptor and infoframe fields must remain consistent with HDMI/DP audio capability parsing. The macros only define bit layout, not policy for supported codecs, rates, channel counts, or allocation values.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier Azalia endpoint definitions, and most of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` are before line 54291.
- Output endpoint 7 definitions before this range likely define `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR10`, channel/speaker fields, and earlier pin-control state needed to interpret the endpoint 7 block as a whole.
- The remainder of `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2` and later input endpoint 7 registers continue after line 56556.
- Offset/index definitions for every visible register are in `dcn_2_1_0_offset.h`, outside this chunk.
- Actual register programming sequences, locking, interrupt handling, polling, hot-plug flow, and HDMI/DP audio policy are in consumer driver code and hardware documentation, not in this macro-only slice.


### chunk_c5a64fa23ec2_0024 lines 56557-56648

# Chunk Research: chunk_c5a64fa23ec2_0024

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 56557-56648

## Scope

This chunk is the final block of the DCN 2.1 shift/mask register-definition header. It completes the `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_*` macro family for Azalia/HD-audio input endpoint 7, then defines two `MPC_OCSC_TEST_DEBUG_*` register field groups before the file-level `#endif`.

## APIs and Data Definitions

The chunk exposes C preprocessor constants only. There are no functions, structs, enums, or executable statements.

Visible macro groups:

- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`: shift and mask definitions for multichannel lanes 4-7, including each lane's enable bit, mute bit, and 4-bit channel ID field.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_HBR`: HBR capability and enable fields.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`: 8-bit audio channel-allocation field.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`: clock gating disable, clock-on state, and audio-enabled fields.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`: unsolicited response payload and force bit fields.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`: HD-audio default configuration fields such as sequence, association, misc, color, connection type, default device, location, and port connectivity.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`: LPIB snapshot lock and cyclic-buffer wrap-count fields.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB`: full 32-bit LPIB field.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`: full 32-bit timer snapshot field.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`: input activity, channel layout, and unsolicited-response enable fields.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME`: channel count, channel allocation, byte 5, and validity fields for input infoframe state.
- `MPC_OCSC_TEST_DEBUG_INDEX`: debug index plus write-enable fields for MPC OCSC test debug access.
- `MPC_OCSC_TEST_DEBUG_DATA`: full 32-bit debug data field.

These macros form a register-field API consumed by driver code and generated register-access helpers. The `__SHIFT` values identify field bit positions, while `*_MASK` values identify the corresponding register bits.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control-flow token is the terminal `#endif`, which closes an include guard opened earlier in the same header.

Consumer control flow is external: callers use these constants when packing, unpacking, or updating MMIO register fields for DCN audio endpoint and MPC OCSC debug state.

## State and Side Effects

This chunk does not allocate or mutate state by itself. It names hardware register fields whose values represent or control display/audio hardware state when used by external register I/O code.

Relevant hardware state represented by these definitions includes:

- Multichannel input routing for endpoint 7 channels 4-7.
- HBR-capable and HBR-enable audio state.
- Audio channel allocation and HDMI/DisplayPort infoframe-derived fields.
- Hot-plug-related audio enable and clock gating state.
- Forced unsolicited HD-audio response payloads.
- LPIB and LPIB timer snapshot readback values.
- Input activity and unsolicited response interrupt enables.
- MPC OCSC debug index/data access state.

## Dependencies

This chunk depends on the surrounding header structure:

- The include guard opened before this line range must match the closing `#endif`.
- Register address macros and possibly same-prefix base definitions are expected in earlier portions of this generated header or companion headers.
- Downstream AMDGPU/DC display code depends on exact macro names and bit layouts. The naming convention appears generated and should be treated as ABI-like source compatibility within the driver tree.

No external C library, kernel function, or local symbol is directly referenced here.

## Risks and Edge Cases

- Bitfield correctness is critical. A wrong shift or mask would make external register writes target the wrong hardware field.
- The line range begins inside the `MULTICHANNEL_ENABLE2` macro group; earlier definitions for the group header and some shift macros are in the preceding chunk. Any merged report should reconstruct the full group across the boundary.
- Several masks cover full 32-bit fields and are written with an `L` suffix, such as `0xFFFFFFFFL`. Consumers must use unsigned-safe register helper types so sign extension or width assumptions do not become a problem on unusual compilation targets.
- The final `#endif` is structurally important. Removing or duplicating it would break all translation units that include this generated header.
- Debug index/data macros expose low-level MPC OCSC test debug access. Misuse by consumers could affect hardware diagnostics or test paths, though this header itself only defines constants.

## Unresolved Cross-Chunk References

- The opening include guard and file metadata are outside this chunk.
- The first visible lines are continuations of the endpoint 7 `MULTICHANNEL_ENABLE2` group, whose comment header and some shift definitions start before line 56557.
- Earlier endpoint 7 register groups, endpoint 0-6 equivalents, and register address definitions are outside this chunk and are needed to understand the full generated register map.
- Driver call sites that consume these macros are outside this header; this chunk alone does not show whether fields are read-only, write-only, sticky, or require read-modify-write sequencing.

