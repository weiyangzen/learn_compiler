# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b40c2a18ac64_0001: lines 1-2509
- chunk_3fa684cc7fb9_0002: lines 2510-4800
- chunk_92a6c20ba552_0003: lines 4801-7216
- chunk_58edc216d1a4_0004: lines 7217-9832
- chunk_2f668b893d9c_0005: lines 9833-12387
- chunk_3322f66c17cd_0006: lines 12388-14904
- chunk_9d88fdd538c7_0007: lines 14905-17426
- chunk_2c0bb0959ea2_0008: lines 17427-19938
- chunk_63a6d1acf8ed_0009: lines 19939-22457
- chunk_496cd299283c_0010: lines 22458-24963
- chunk_f26766729287_0011: lines 24964-27475
- chunk_9dece9f82e2e_0012: lines 27476-30074
- chunk_7349bd996a48_0013: lines 30075-32549
- chunk_a355dcdbd454_0014: lines 32550-34977
- chunk_a3e0b94085d8_0015: lines 34978-37387
- chunk_93b4cc72f3d2_0016: lines 37388-39785
- chunk_b889a27d7b60_0017: lines 39786-42196
- chunk_86c1c69df6f4_0018: lines 42197-44542
- chunk_973b2d807e68_0019: lines 44543-46962
- chunk_50a754e44429_0020: lines 46963-49539
- chunk_cac34aef98ca_0021: lines 49540-51950
- chunk_5c252dc90f98_0022: lines 51951-54369
- chunk_f400b9594eff_0023: lines 54370-56975
- chunk_ab8b12dd0dca_0024: lines 56976-59352
- chunk_a9f0c305cffb_0025: lines 59353-61674
- chunk_992bfbecab79_0026: lines 61675-62727

## Synthesized Findings

### chunk_b40c2a18ac64_0001 lines 1-2509

# Chunk Research: chunk_b40c2a18ac64_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 1-2509

## Scope

This chunk is the opening portion of the generated DCN 3.1.6 shift/mask header. It starts the include guard `_dcn_3_1_6_SH_MASK_HEADER` and defines preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no C functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range. The file provides compile-time bitfield metadata consumed together with the matching offset header, especially through `FD_MASK`, `FD_SHIFT`, and register-table macros in AMD display code.

## APIs And Exposed Constants

The visible "API" is a set of generated macros for DCN316 hardware register fields. Major groups covered in this chunk are:

- Header/license and include guard setup at lines 1-27.
- HDA/Azalia controller 0 register fields at lines 29-279, including global capabilities/version, payload capability, controller reset and flush controls, interrupt control/status, wall clock, stream synchronization, CORB/RIRB DMA rings, immediate command/response registers, DMA position buffer base address, and wall-clock alias.
- HDA endpoint, input endpoint, and root immediate command interface fields for instance 0 at lines 281-305.
- Legacy VGA/mmhubbub VGA decode fields at lines 308-425, including VGA memory read/write page addresses, indexed CRTC/SEQ/GRPH/DAC registers, general feature/control/status fields, attribute registers, and mirrored `_1` VGA decode definitions.
- HDA/Azalia controller 1 and endpoint/root fields at lines 428-541. This mostly mirrors the controller 0 CORB/RIRB, immediate command, DMA position, and alias fields, but begins at the controller ring and immediate-command subset rather than repeating all global capability/version fields.
- HDA output stream descriptor fields for streams `AZSTREAM0_1` through `AZSTREAM7_1` at lines 544-1037. Each stream exposes the same descriptor layout: control/status bits, link position, cyclic buffer length, last valid index, FIFO size, audio format fields, BDL lower/upper base addresses, and link-position alias.
- DCCG/DFS display clock fields beginning at line 1040, including `DENTIST_DISPCLK_CNTL` divider/change handshake fields.
- DCCG clock, DTO, gate, reset, and timing fields at lines 1064-2040. Covered registers include PHY PLL pixel clock resync controls for PHY A-G, DP/HDMI stream clock controls, DP reference clock controls, gate-disable registers 1-4, display/SOC/ref/sym clock CGTT delay controls, DCCG perf controls, DS/GTC/DSC/DPP/DTB/audio DTO phase/modulo controls, OTG0-OTG3 pixel-rate controls, SYMCLK controls, DCCG soft reset, vsync counter/latch controls, test clock selection, and DIO FIFO error fields.
- DCCG display performance monitor instances `DC_PERFMON0` and `DC_PERFMON1` at lines 2043-2316. Each instance exposes perf counter control, secondary control, state, perfmon control, interrupt/misc/high/low value fields.
- DMCU/DMU microcontroller register fields at lines 2319-2509. This includes DMCU reset/enable/status, firmware start/end/ISR/checksum address fields, ERAM/IRAM host access controls and data windows, event trigger fields, internal interrupt status fields, static-screen interrupt controls, and the beginning of `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The closest control-related semantics are hardware control bits encoded as masks and shifts:

- HDA controller control flow is represented by fields such as controller reset, flush control/status, CORB/RIRB DMA enable, command busy/result valid, response interrupt, stream run/reset, FIFO ready/error, and descriptor error bits.
- DCCG clock control sequencing is represented by divider change toggles/done bits, ramp done, DTO enable/status bits, gate-disable bits, soft-reset bits, and vsync latch interrupt/clear bits.
- DMCU firmware/interrupt sequencing is represented by reset/enable/status bits, host RAM access enable and auto-increment bits, software interrupt trigger bits, and interrupt occurred/clear/status bits.

Actual ordering, polling, locking, and MMIO access logic lives outside this generated header in AMD display and DMUB code.

## State

This chunk declares no software state. It describes hardware-visible state through bit positions in MMIO registers:

- HDA audio state: controller capabilities, ring buffer pointers, DMA base addresses, stream descriptor state, immediate command status, and interrupt status.
- VGA compatibility state: indexed VGA register data/status fields and memory page address fields.
- DCCG state: clock source selections, dividers, DTO phase/modulo values, clock gate disables, reset state, perfmon state, vsync latch values, and error/status counters.
- DMCU state: microcontroller reset/wait/stop status, firmware address/checksum values, ERAM/IRAM access windows, internal interrupt lines, static-screen interrupt status, and interrupt clear bits.

Because these are macros, the state is only meaningful when paired with the matching register offsets and used by MMIO read/modify/write helpers.

## Dependencies

Direct dependencies are minimal:

- The include guard prevents duplicate macro definitions.
- The macros depend on the generated DCN316 register naming contract and on callers including the matching `dcn_3_1_6_offset.h` for register addresses/base indices.
- Direct include sites found in this repo include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- `dmub_dcn316.c` includes this header with the offset header, then populates `dmub_srv_dcn316_regs` using `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` over DCN31/DMUB register field lists.
- `dcn316_resource.c` includes this header before `reg_helper.h`, allowing local register construction macros to bind DCN316 addresses and fields into DC resource objects.

There are no local includes inside this header. Its consumers provide the macro machinery that concatenates register and field names.

## Risks

- This is generated hardware metadata. A one-bit error in a `_SHIFT` or `_MASK` can silently corrupt MMIO read/modify/write behavior, clock programming, interrupt clearing, audio DMA setup, or DMCU access.
- Several fields share the same bit for status and clear/ack semantics, for example DCCG vsync latch interrupt/clear and DMCU interrupt occurred/clear fields. Callers must know whether a register is read-only, write-one-to-clear, or read/write from hardware documentation or adjacent driver code; this header only exposes bit positions.
- Many repeated register families differ only by instance suffix, such as `AZSTREAM0_1` through `AZSTREAM7_1`, PHY A-G, OTG0-OTG3, and perfmon0/1. Copy/paste or generator drift can create instance-specific mismatches that are hard to spot in review.
- Macro names are globally visible after include. Reusing generic register names such as `DMCU_CTRL`, `DCCG_GATE_DISABLE_CNTL`, or `DENTIST_DISPCLK_CNTL` across ASIC headers can collide if incompatible ASIC mask headers are included in the same translation unit.
- Some mask constants use high-bit values with `L` suffix, such as `0x80000000L`. On platforms where `long` width/sign handling differs, consumers should keep values in the unsigned MMIO helper path. Linux kernel builds normally account for this, but ad hoc tooling may not.
- The line range ends in the middle of the `DMCU_INTERRUPT_STATUS` register definition, so any consumer/research summary for that register must join with the next chunk to see the remaining fields and masks.

## Unresolved Cross-Chunk References

- The matching address constants are in `dcn_3_1_6_offset.h`, not this chunk. Any full API map needs both files.
- `DMCU_INTERRUPT_STATUS` begins at line 2490 but is incomplete at line 2509; subsequent fields and all masks after the visible `DCPG_IHC_DOMAIN2_POWER_UP_INT_OCCURRED` line are in the next chunk.
- The remainder of `dcn_3_1_6_sh_mask.h` likely continues DMCU and many other DCN316 register blocks. This chunk does not cover later HUBP/DPP/OPP/MPC/OTG/resource-specific fields if present later in the file.
- Actual register use is indirect through macro expansion in DCN316 resource, DMUB, DCCG, audio, and panel-control code. This chunk alone cannot determine all call paths that program each field.


### chunk_3fa684cc7fb9_0002 lines 2510-4800

# Chunk Research: chunk_3fa684cc7fb9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`  
Line range: 2510-4800

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header segment. It contains only C preprocessor constants for hardware register bit fields: 2,192 visible `#define` lines, with 1,088 `__SHIFT` constants and 1,104 `_MASK` constants. The range starts in the middle of the `DMCU_INTERRUPT_STATUS` register group and ends just after the first three shift constants of `DISP_INTERRUPT_STATUS_CONTINUE18`, so both boundaries split logical register definitions.

The macro naming convention is `REGISTER__FIELD__SHIFT` for bit positions and `REGISTER__FIELD_MASK` for already-positioned masks. Consumers use these names through AMDGPU/DC register helper macros to pack field values, clear fields, decode MMIO reads, and build ASIC-specific register field tables.

## APIs And Visible Macro Surface

The visible API is the generated macro namespace, not callable functions. Major macro families in this chunk are:

- DMCU interrupt status, enable, route, count, and XIRQ selection registers: `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_HOST_EN_MASK`, `DMCU_INTERRUPT_TO_UC_EN_MASK*`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*`, and `DMCU_INT_CNT*`.
- DMCU master/slave communication and scratch registers: `DC_DMCU_SCRATCH`, `MASTER_COMM_DATA_REG1/2/3`, `MASTER_COMM_CMD_REG`, `MASTER_COMM_CNTL_REG`, `SLAVE_COMM_DATA_REG1/2/3`, `SLAVE_COMM_CMD_REG`, and `SLAVE_COMM_CNTL_REG`.
- DMCU performance-monitor interrupt registers: `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, plus matching `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `5` and `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `5`.
- DisplayPort receiver interrupt registers: `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`, covering AUX, HPD, link-loss, CRC, symbol-lock, and decode-error style sources for DPRX0 through DPRX5.
- DMU security and RBBM interface registers under `dce_dc_dmu_fgsec_dispdec` and `dce_dc_dmu_rbbmif_dispdec`: `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`.
- DC performance monitor registers under `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON2_PERFCOUNTER_CNTL`, `DC_PERFMON2_PERFCOUNTER_CNTL2`, `DC_PERFMON2_PERFCOUNTER_STATE`, `DC_PERFMON2_PERFMON_CNTL`, `DC_PERFMON2_PERFMON_CNTL2`, `DC_PERFMON2_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON2_PERFMON_CVALUE_LOW`, `DC_PERFMON2_PERFMON_HI`, and `DC_PERFMON2_PERFMON_LOW`.
- IHC/GPU timer and display interrupt fanout registers under `dce_dc_dmu_ihc_dispdec`: `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, `DC_GPU_TIMER_READ_CNTL`, `DISP_INTERRUPT_STATUS`, and `DISP_INTERRUPT_STATUS_CONTINUE` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE18`.

The direct ASIC-specific include sites found for this header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`. Those files include the matching `dcn_3_1_6_offset.h` beside this shift/mask header, then use generated helper conventions such as field-mask and field-shift extraction.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is external and compile-time:

1. DCN 3.1.6 display code includes `dcn_3_1_6_offset.h` for register addresses and this `dcn_3_1_6_sh_mask.h` file for field layout.
2. Register helper macros token-paste register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` definitions in this file.
3. Driver code performs reads, writes, and read-modify-write operations using the derived masks and shifts.

Interrupt-related macro groups imply several hardware control paths outside this file: status bits report pending conditions, clear/ack fields clear latched hardware status, enable-mask fields route interrupt sources to the host or DMCU microcontroller, and XIRQ selector fields choose microcontroller interrupt lines. The actual sequencing, locking, polling, interrupt acknowledgement, and error handling are implemented by AMDGPU display/DC/DMUB code outside this generated header.

## State And Data Model

The state represented here is hardware register state, not C variables. Important state categories visible in this chunk include:

- DMCU interrupt state for ABM, MCP/SCP, external software interrupts, microcontroller internal/time-out interrupts, DCPG domain power-up/down interrupts, VBLANK interrupts, OTG range timing updates, and generic DMCU interrupts.
- Host and microcontroller interrupt routing state through `DMCU_INTERRUPT_TO_HOST_EN_MASK` and `DMCU_INTERRUPT_TO_UC_EN_MASK*`.
- DMCU interrupt-count latches in `DMCU_INT_CNT`, `DMCU_INT_CNT_CONTINUE`, `DMCU_INT_CNT_CONT2`, and `DMCU_INT_CNT_CONT3`.
- DMCU firmware/clock/communication state, including scratch storage, firmware checksum sample byte position, UC clock-gating control, and master/slave command/data/flag registers.
- Performance-monitor interrupt state for DWB, AZ, DCFE, HUBP, DPP, OPP, OPTC, DCCG, HUBBUB, DCHUBBUB, DSC, DIO, HPO, DCCG audio, DMU, MMHUBBUB, and DWB subcomponents.
- RBBMIF timeout and security state: timeout delay, request hold, timed-out client bitmaps, timeout address/op/read-write/ack/mask fields, timeout-disable bitmaps for clients 0-38, and invalid-access status fields.
- DC performance-monitor configuration/state: event selection, counted value selection, increment/run modes, counter state per counter 0-7, report counts, counter-off interrupt enable/status/ack/type fields, read selectors, and low/high counter values.
- Display interrupt fanout state for OTG vertical interrupts, DPP/DWB/DSC/DIO/DCCG/HPO/HUBBUB/HUBP/DCPG/perfmon sources, and chained continue bits linking one display interrupt status register to the next.

Most status/clear pairs share the same bit position and mask. For example, occurred/status and clear/ack fields often alias intentionally because hardware commonly uses the same bit position for read status and write-one-to-clear behavior.

## Dependencies

This chunk structurally depends on the rest of `dcn_3_1_6_sh_mask.h` for the file-level include guard and for adjacent register groups that are split by the requested range. It also depends on companion generated address headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`, because this file provides field layouts but not MMIO offsets.

Runtime consumers depend on AMDGPU display register helpers that understand the generated naming convention and combine offsets, base indices, shifts, and masks. The observed direct consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`, which builds DCN 3.1 DMUB register, mask, and shift tables for the DCN 3.1.6 ASIC variant.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes this header during DCN 3.1.6 resource setup.

Related dependencies outside this chunk include IRQ source description headers such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, where logical interrupt source IDs refer to display interrupt register/field names such as `DISP_INTERRUPT_STATUS_CONTINUE17` and HUBP flip/perfmon fields. Those headers provide source identity and trigger semantics; this chunk provides only bit layout.

## Risks And Edge Cases

- The requested range splits `DMCU_INTERRUPT_STATUS` at the beginning and `DISP_INTERRUPT_STATUS_CONTINUE18` at the end. Any per-register analysis must merge adjacent chunks before claiming complete coverage for those registers.
- The macros are untyped preprocessor constants. Including the wrong ASIC-generation header or pairing a field macro with the wrong register offset can compile cleanly while programming the wrong hardware bits.
- Shift/mask consistency is critical. Each `__SHIFT` must correspond to the low set bit of the matching `_MASK`, and mask width must match the hardware field width. A generator error or manual edit could silently corrupt read-modify-write behavior.
- Several field names intentionally contain suffixes such as `_MASK_MASK` because the hardware field itself is named `..._MASK`. These are awkward but valid generated names; cleanup attempts can break token-pasted helper macros.
- Interrupt status, clear, and ack fields often share the same bit. Treating a write-one-to-clear bit as a normal writable state bit can accidentally drop interrupts.
- Chained `DISP_INTERRUPT_STATUS_CONTINUE*` fields use bit 31 as the next-register indicator. Consumers that scan display interrupts must preserve the chain semantics across the full register sequence, including continuation registers outside this chunk.
- `RBBMIF_TIMEOUT_DIS` spans clients 0-31 and `RBBMIF_TIMEOUT_DIS_2` spans clients 32-38. Code that assumes a single 32-bit bitmap will miss high-numbered clients.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on consumers treating these as 32-bit register values despite the C literal suffix being `L`.
- Display interrupt groups reference per-instance hardware blocks up to HUBP7, DPP5, DWB3, DSC3, HPO3, and DCPG domains 0-7. Consumers must still check actual ASIC resource counts before enabling or servicing fields.

## Unresolved Cross-Chunk References

- Lines before 2510 contain the start of `DMCU_INTERRUPT_STATUS`, including the first shift definitions for ABM1, MCP/SCP, external software, UC internal, UC register read timeout, and DCPG/VBLANK fields. This report sees only the continuation of that register plus its masks.
- Lines after 4800 contain the remainder of `DISP_INTERRUPT_STATUS_CONTINUE18`, including additional DCIO DPCS error masks, DCPG power-down masks, and the chain to `DISP_INTERRUPT_STATUS_CONTINUE19`.
- The file-level include guard and earlier address blocks are outside this chunk.
- Register offsets and base indices for the visible register names are outside this file in companion offset headers.
- The code that interprets DMCU, DMUB, RBBMIF, performance-monitor, GPU timer, and display interrupt fields is outside this chunk in AMDGPU display/DC/DMUB source files and IRQ metadata headers.
- Hardware behavior details such as whether a bit is level, pulse, sticky, write-one-to-clear, or masked-by-enable are only inferable from field names here; authoritative semantics require adjacent generated documentation, IRQ source headers, or the consuming driver code.


### chunk_92a6c20ba552_0003 lines 4801-7216

# Chunk Research: chunk_92a6c20ba552_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 4801-7216

## Scope

This chunk is a generated-style slice of the DCN 3.1.6 register shift/mask header. It defines preprocessor constants for bit positions and bit masks in display-core registers. There are no functions, structs, enums, storage objects, runtime branches, or direct hardware accesses in this range.

The range contains 2,168 `#define` lines. The API surface is entirely macro based: each register field normally appears as a pair of constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants through AMD display register helper macros to pack, unpack, update, or test specific fields in MMIO registers whose offsets are defined in the matching `dcn_3_1_6_offset.h`.

The chunk starts in the middle of `DISP_INTERRUPT_STATUS_CONTINUE18`, covers the continuation interrupt-status and interrupt-destination register groups, then covers DMU/DCPG/DMCUB/DWB field definitions. It ends after the shift macro for `DWB_OGAM_RAMA_OFFSET_B`; that register's mask and the remaining DWB OGAM region fields continue after this chunk.

## APIs And Data Defined

The defined macros can be grouped into these visible register families:

- Interrupt status continuation registers `DISP_INTERRUPT_STATUS_CONTINUE18` through `DISP_INTERRUPT_STATUS_CONTINUE25`. These expose status bits for AZ audio/perfmon, DCIO DPCS TX/RX errors, DCPG power events, OTG vblank/update/startup/ready events, I2C/DDC and VGA read requests, DIG DP fast-training and stream-disable events, DWB events, DPIA/DMUB/DSC/HPO/MMHUBBUB events, and continuation-chain bits at bit 31.
- GPU timer start-position registers: `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. These provide packed per-display-pipe fields for choosing timer start positions for D1-D8 or D1-D6 depending on the register.
- Interrupt destination registers: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- DMU miscellaneous block `dce_dc_dmu_dmu_misc_dispdec`: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, `DMCU_SMU_INTERRUPT_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, and `ZSC_STATUS`.
- DCPG power-gating block `dce_dc_dmu_dc_pg_dispdec`: `DOMAIN0/1/2/3/16/17/18_PG_CONFIG`, matching `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, `DCPG_INTERRUPT_CONTROL_1`, `DCPG_INTERRUPT_CONTROL_3`, and `DC_IP_REQUEST_CNTL`.
- DMCUB block `dce_dc_dmu_dmcub_dispdec`: region offset/high/top address fields for regions 0, 1, 2, 4, 5, 6, and 7; cache-window region 3 base/top/offset fields for CW0-CW7; interrupt enable/ack/status/type fields; external interrupt status/context/ack; instruction/data/undefined fault addresses; security and memory controls; inbox/outbox base/size/read/write pointers; timers; scratch registers 0-15; `DMCUB_CNTL`, GPINT data registers, light-sleep wake interrupt enable, memory power control, timer current, processor ID, and `DMCUB_CNTL2`.
- DWB top block `dce_dc_wb0_dispdec_dwb_top_dispdec`: DWB clock/memory power controls, frame-capture mode/flow/window/source sizing, update control, CRC control/masks/values, output format/denorm/min/max, MMHUBBUB backpressure count controls, host read rate control, overflow status/counter, soft reset, and debug control.
- DWB color-processing block `dce_dc_wb0_dispdec_dwbcp_dispdec`: HDR multiplier, gamut remap mode and coefficient format, gamut remap matrix coefficients for A and B matrices, output gamma control and LUT access fields, and the beginning of OGAM RAMA start/end/offset configuration.

These definitions are not callable APIs, but they form a compile-time ABI between generated register metadata and driver code. A typical consumer combines `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` with register access helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, or structure-initializer macros that capture mask/shift pairs.

## Control Flow

There is no runtime control flow in this chunk. There are no preprocessor conditionals inside the requested range either; the only ordering is the generated register-map order.

The visible logical flow is:

1. Finish the already-open interrupt status continuation register 18.
2. Define complete continuation status registers 19-25 and GPU timer start-position packing fields.
3. Define interrupt-destination bitfields for display subsystems.
4. Enter the DMU miscellaneous address block, then the DCPG power-gating block.
5. Enter the DMCUB address block and enumerate region, interrupt, mailbox, timer, scratch, control, and fault-address fields.
6. Enter the DWB top and DWB color-processing address blocks, ending mid-register in `DWB_OGAM_RAMA_OFFSET_B`.

Runtime sequencing is external. Consumer code decides when to read interrupt status, route interrupts, mask/ack DMCUB events, program DMU/DCPG power state, configure DMCUB memory/mailbox windows, or program DWB capture/color processing.

## State And Data Effects

This chunk has no direct state effects. It does not read or write MMIO registers, allocate memory, mutate driver state, take locks, sleep, or perform validation.

The constants indirectly describe hardware state when used by consumers:

- `DISP_INTERRUPT_STATUS_CONTINUE*` masks identify latched or live interrupt status bits and continuation-chain bits in display interrupt status registers.
- `*_INTERRUPT_DEST` masks select where interrupt events are routed, so incorrect fields can misroute IH/IHC delivery for display, DMUB, DCPG, DSC, AUX, HPD, audio, DWB, OTG, DCHUB, and performance-counter events.
- DMU and DCPG fields affect display pipe enablement, DMCUB enablement, clock gating/status, memory power modes, SMU interrupt messaging, Z-state control, force-DS behavior, power-gating requests/status, and power-event interrupt masking/clearing.
- DMCUB fields affect firmware-visible memory layout, cache-window regions, DMCUB interrupt lifecycle, fault reporting, security control, inbox/outbox mailboxes, timers, scratch communication, GPINT payloads, memory power, processor identity, and light-sleep wake behavior.
- DWB fields affect writeback enablement, capture window geometry, CRC calculation, output quantization/format, overflow detection/ack/masking, host read throttling, backpressure accounting, soft reset, debug muxing, HDR/gamut remap, and output gamma LUT programming.

The file does not encode access type. A `_MASK` macro can refer to a write-one-to-clear bit, status bit, writable configuration field, read-only current-state field, or interrupt mask bit; that behavior must be inferred from hardware documentation and consumer code.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the matching register address macros. This chunk supplies only bit layout.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this exact header and uses DCN 3.1.6 DMCUB register definitions for DMUB/DMCUB programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this exact header for DCN 3.1.6 resource/register initialization.
- Shared display component headers and sources define the register table and field table helper macros that consume these names, including DMCUB/DMUB support, DWB support, interrupt service code, DCPG/power code, and resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb.h` and `dcn30_dwb_cm.c` use DWB field names such as `DWB_HDR_MULT_COEF` and DWB gamut/OGAM fields via reusable DWB macros; DCN 3.1.6 provides this ASIC-specific mask set.
- Interrupt source ID headers, such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, document source IDs and symbolic status-field names that overlap with this interrupt status chain, but this chunk does not define source IDs.
- ASIC register generation is an external dependency. The local source shows generated constants, not the underlying silicon specification or generation rules.

## Risks And Invariants

- Boundary risk: line 4801 starts after the first `DISP_INTERRUPT_STATUS_CONTINUE18` shift macros. `AZ_PERFMON_COUNTER0_INTERRUPT`, `AZ_PERFMON_COUNTER1_INTERRUPT`, and `DCIO_DPCS_TXA_IHC_ERROR_INTERRUPT` shifts are before this chunk, while their masks are visible in this chunk.
- Boundary risk: line 7216 contains only `DWB_OGAM_RAMA_OFFSET_B__DWB_OGAM_RAMA_OFFSET_B__SHIFT`; its mask and the rest of the OGAM RAMA offset/region fields are after this range.
- Most fields rely on an exact shift/mask pair. A missing, mismatched, or cross-chunk pair can break helper macros that expect both definitions to exist under the same field name.
- Continuation bits at bit 31 in `DISP_INTERRUPT_STATUS_CONTINUE18` through `CONTINUE24` are part of a chained interrupt-status traversal. Treating a continuation bit as a normal event, or dropping it from traversal, can hide later status registers.
- Many interrupt status and destination registers use dense repeated naming across instances. Copy/paste or generation errors can be hard to spot because the only differences are instance number, block name, and bit position.
- DMCUB mailbox and region fields are firmware contract surfaces. Incorrect masks for offsets, top addresses, inbox/outbox pointers, or scratch/GPINT payloads can corrupt host-firmware communication even if the driver compiles cleanly.
- DMCUB interrupt enable/ack/status/type fields have similar names but different semantics. Confusing enable, ack, status, or type masks can lead to stuck interrupts, lost DMUB messages, or unhandled fault conditions.
- DCPG power-gating fields include force-on, gate request, desired state, FSM status, interrupt masks, and clear bits. Wrong use can leave display domains powered unexpectedly, gated while active, or with stale interrupt status.
- DWB programming fields include packed geometry, CRC, overflow, color-conversion, and LUT fields. Incorrect masks can cause bad writeback captures, wrong output color, stale CRC results, or unacknowledged overflow interrupts.
- Some mask names naturally duplicate suffixes, for example fields named `*_MASK` also produce macros ending in `_MASK_MASK`. This is expected generated-header naming, but it is easy for hand-written code or scripts to strip the wrong suffix.
- Macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit risks redefinition or selecting the wrong hardware layout.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE18` is before this chunk, including at least the comment marker and the first shift definitions for AZ perfmon and DCIO TXA.
- `DISP_INTERRUPT_STATUS_CONTINUE17` before this chunk contains the bit-31 continuation into `CONTINUE18`.
- The field mask for `DWB_OGAM_RAMA_OFFSET_B` and subsequent `DWB_OGAM_RAMA_OFFSET_G/R` and OGAM RAMA region registers are after this chunk.
- The file-level include guard, license header, earlier DCN 3.1.6 register families, later DWB fields, and final `#endif` are outside this range.
- Register offsets, base indices, and instance tables are not in this chunk; consumers need the matching offset header and DCN 3.1.6 resource tables.
- Runtime access ordering, required delays, polling loops, interrupt clear semantics, firmware mailbox protocol, and power-management sequencing are implemented in other driver code and/or specified by hardware documentation, not by this macro-only slice.


### chunk_58edc216d1a4_0004 lines 7217-9832

# Chunk Research: chunk_58edc216d1a4_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 7217-9832

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants only: `#define` macros for hardware register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts in the DWB output-gamma RAM A area, immediately after the `DWB_OGAM_RAMA_OFFSET_B` comment and `__SHIFT` macro from the previous chunk. It ends at `DCN_VM_LOCAL_HBM_ADDRESS_START`, before the related `DCN_VM_LOCAL_HBM_ADDRESS_END`, HBM lock-control, and later SDPIF security-level fields that continue in the next chunk.

Visible address blocks and families include DWB OGAM RAM A/B region descriptors, DC performance monitor blocks 3-5, legacy VGA/MMHUBBUB and MCIF writeback controls, MMHUBBUB memory/clock/power controls, HDA/Azalia controller/root/stream/endpoint fields, DCHUBBUB arbitration/watermark/timeout/performance fields, and the beginning of DCHUBBUB SDPIF/VM aperture fields.

## APIs And Data Defined

- The public API surface is a set of macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,095 visible `#define` lines: 1,047 shift macros and 1,048 mask macros across 390 visible register groups. The one extra mask is caused by the chunk starting at `DWB_OGAM_RAMA_OFFSET_B__DWB_OGAM_RAMA_OFFSET_B_MASK` after its matching shift macro.
- Field positions are encoded as small hexadecimal shift constants, for example `DCHUBBUB_ARB_HOSTVM_CNTL__DCHVM_ERROR_STATUS__SHIFT`.
- Field widths and bit positions are encoded as hexadecimal masks with `L` suffixes, for example `DCHUBBUB_ARB_HOSTVM_CNTL__DCHVM_ERROR_STATUS_MASK`.
- DWB OGAM RAM A/B fields define per-channel start, base, slope, end, offset, and region table fields. Region pairs `0_1` through `32_33` use repeated `LUT_OFFSET` and `NUM_SEGMENTS` fields.
- DC perfmon blocks `DC_PERFMON3_*`, `DC_PERFMON4_*`, and `DC_PERFMON5_*` expose repeated counter control, counter state, perfmon control, counter value, high, and low fields.
- VGA/MMHUBBUB fields cover render control, sequencer reset, mode control, surface pitch/base-address, cache/HDP controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, status/interrupt registers, source selection, and QoS.
- MCIF writeback fields cover software buffer-manager control/status, buffer pitch, four buffer status/status2 groups, Y/C buffer addresses and high address halves, luma/chroma sizes, buffer resolutions, SCLK/P-state controls, VMID/min-TTO, and VCE/QoS control.
- MMHUBBUB fields cover writeback watermarks, warmup configuration/control/status and address range fields, memory power control/status, clock control, soft reset, DMU interface errors, client unit ID, and warmup VMID control.
- Azalia/HDA fields cover controller clock gating, DTOs, DMA controls, CRC controls/results, memory power status/control, codec root parameters, function power/reset/response controls, port connectivity, GTC group offsets, stream index/data pairs for streams 0-15, endpoint index/data pairs for output endpoints 0-7, and input endpoint index/data pairs 0-7.
- DCHUBBUB fields cover arbitration outstanding request limits, saturation/QoS forcing, DRAM state control, four watermark sets A-D, host VM error control/status, watermark change control, timeout enable/status/interrupts, global timer, surface-check address pairs, VTG controls, soft reset, clock/DCFCLK gating, latency/performance measurement, FMON, debug index/data, SDPIF credit/error/force-snoop/security controls, force-IO status, framebuffer/AGP aperture fields, and local HBM address start.

## Control Flow

There is no direct runtime control flow in this chunk. The macros are compile-time constants consumed by AMD display driver code through generated register tables and token-pasting access helpers.

The typical consuming flow is:

1. DCN 3.1.6 display code includes this header together with the matching offset header.
2. Register-table macros paste a symbolic register and field name into the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` macro names.
3. Read/modify/write helpers use the shift and mask to place, extract, update, or test bitfields in MMIO register values.
4. Those helpers then read from or write to the register offsets defined in the companion `dcn_3_1_6_offset.h` header.

This chunk affects control flow only indirectly. For example, a wrong status mask can make polling code miss a hardware condition, a wrong clear bit can fail to acknowledge an interrupt or sticky status, and a wrong enable bit can change later hardware behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by the display, writeback, audio, hubbub, memory-interface, VM, and performance-monitor blocks.
- DWB OGAM macros affect how consumers program gamma RAM region layouts and per-channel piecewise-expansion parameters.
- Perfmon and FMON fields affect measurement control and readback state, including counter selection, enable/status, overflow/state bits, frame-window settings, and latency FIFO-level readback.
- VGA, MCIF, MMHUBBUB, and DCHUBBUB fields affect display memory fetch/writeback behavior, outstanding request limits, watermarks, self-refresh/DRAM-clock-change permissions, memory power state, reset/clock gating, timeout detection, VM aperture interpretation, and debug/status clear flows.
- Azalia/HDA fields affect display audio DMA, stream and endpoint programming, codec/root control state, CRC generation/checking, and memory power gating.
- Several macros represent sticky status or write-one-to-clear style fields by name, such as `*_STATUS_CLEAR`, `*_INT_CLEAR`, `*_OVERFLOW_CLEAR`, `*_ERROR_STATUS_CLEAR`, and `*_STATUS_STICKY`; the exact side effects are in hardware/consumer code, not in this header.

## Dependencies

- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the register offsets and base indexes for these shift/mask names.
- Consumers depend on exact macro spellings because AMD display register access code commonly uses token pasting to build `REG__FIELD__SHIFT` and `REG__FIELD_MASK` identifiers.
- Register access depends on DC helper code outside this chunk, including MMIO read/write/update helpers and generated register-list structs in the AMD display driver.
- The macros are tied to the DCN 3.1.6 ASIC register contract. Neighboring generated headers for nearby DCN versions may look similar but are not authoritative for this ASIC.
- Hardware semantics for fields such as watermarks, VM apertures, SDPIF credits, Azalia codec verbs, and DCHUBBUB timeout/status bits are external to this header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a shift or mask can silently corrupt MMIO bitfield access while still compiling.
- Shift and mask pairs must stay synchronized. A mask copied from another field with a different shift can cause read/modify/write helpers to preserve the wrong bits or overwrite unrelated fields.
- Macro names are part of the API. Renaming fields, changing prefixes, or normalizing apparent oddities can break token-pasting consumers.
- Repeated register shapes are intentional. The DC perfmon 3/4/5 blocks, stream 0-15 blocks, endpoint 0-7 blocks, MCIF buffer 1-4 blocks, DWB region pairs, watermark sets A-D, VTG instances, and surface-check pairs all rely on consistent repeated naming and bit layouts.
- Some fields describe status, clear, reset, force, power, or clock-gating controls. Bad constants in these groups can cause persistent interrupts, uncleared error status, unintended reset, disabled clocks, or incorrect memory power behavior.
- The requested range is not syntactically or semantically standalone. It starts after the shift half of `DWB_OGAM_RAMA_OFFSET_B` and ends before the rest of the local-HBM/SDPIF VM-security sequence.
- Because this is a generated header, manual edits are high risk unless regenerated from the same register database and checked against the matching offset header and users.

## Unresolved Cross-Chunk References

- The beginning of the DWB OGAM RAM A field group is before this chunk, including the `DWB_OGAM_RAMA_OFFSET_B` comment and shift macro that pair with the first visible mask.
- The next chunk continues the VM/HBM/SDPIF sequence after `DCN_VM_LOCAL_HBM_ADDRESS_START`, including at least `DCN_VM_LOCAL_HBM_ADDRESS_END`, local HBM address lock control, and pipe security-level fields visible just beyond the boundary.
- The matching offsets, base indexes, and include guard are outside this chunk in the broader generated header set.
- The C code that decides when to program DWB gamma, MCIF writeback, MMHUBBUB/DCHUBBUB watermarks, Azalia audio, VM apertures, and performance monitors is outside this range.
- Hardware reset values, write-one-to-clear behavior, read-only versus writable status, and field enumerations are not encoded here; they must be resolved from hardware documentation, generated register metadata, or consuming driver code.


### chunk_2f668b893d9c_0005 lines 9833-12387

# Chunk Research: chunk_2f668b893d9c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 9833-12387

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header segment. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for display-core hardware registers. It defines no C types, functions, storage, or executable statements.

The range starts inside the DCHUBBUB VM/local-memory and SDPIF section, then covers DCHUBBUB return-path, VM request, and perfmon register fields. It then covers HUBP, HUBPREQ, HUBPRET, cursor, and per-pipe perfmon fields for pipe 0 and most of the matching pipe 1 block. The chunk ends partway through `CURSOR0_1_DMDATA_STATUS`, before the corresponding mask constants and following cursor/perfmon blocks.

## APIs And Data Defined

- The public API surface is the macro namespace exported by this header. Consumers include other AMD display driver headers and C files that build register descriptors, compose register writes, decode status values, or use generated `REG_FIELD`/`SHIFT`/`MASK` style helpers.
- Initial lines finish prior VM/SDPIF definitions: `DCN_VM_LOCAL_HBM_ADDRESS_END`, `DCN_VM_LOCAL_HBM_ADDRESS_LOCK_CNTL`, `DCHUBBUB_SDPIF_PIPE_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_DMDATA_SEC_LVL`, `DCHUBBUB_SDPIF_MEM_PWR_CTRL`, and `DCHUBBUB_SDPIF_MEM_PWR_STATUS`.
- The DCHUBBUB return-path block defines DCC config constants `DCHUBBUB_RET_PATH_DCC_CFG*`, return-path memory power control/status, CRC control and CRC value registers, DCC statistic control/counters, compbuf and DET sizing controls, DCHUBBUB memory power modes/status, and reserved compbuf space.
- The VM request interface block defines 16 repeated DCN VM context groups, `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`. Each context has enable/page-table-depth fields and page-table base/start/end address high/low fields. The block also defines default address, fault control/status, and fault address macros.
- The DC perfmon block for DCHUBBUB defines `DC_PERFMON6_*` perf counter control, counter state, perfmon control, interrupt/misc, compare value, high, and low fields.
- The pipe 0 HUBP block defines `HUBP0_*` surface format, address tiling, primary/secondary viewport dimensions, request-size configuration, HUBP control/status bits, clock control, VMPG, debug, and measurement-window fields.
- The pipe 0 HUBPREQ block defines `HUBPREQ0_*` pitch, VMID, surface/meta address pairs, flip control and interrupt status, surface in-use addresses, expansion mode, TTU/QoS controls for surfaces and cursors, DMDATA VM control, system aperture and TLB controls, blank/destination geometry, prefetch, vblank, flip, nominal, per-line delivery, cursor settings, reference-frequency conversion, DRQ limit, and memory power control/status fields.
- The pipe 0 HUBPRET block defines `HUBPRET0_*` return-path control, memory power control/status, read-line controls, interrupt masks/types/clear/status fields, read-line values, and read-line status bits.
- The pipe 0 cursor block defines `CURSOR0_0_*` cursor enable/mode/address/size/position/hot-spot/stereo/destination-offset fields, cursor memory power fields, and DMDATA address/control/QoS/status/software-data fields.
- The pipe 0 perfmon block defines `DC_PERFMON7_*` fields with the same shape as `DC_PERFMON6_*`.
- The pipe 1 HUBP, HUBPREQ, and HUBPRET blocks define the corresponding `HUBP1_*`, `HUBPREQ1_*`, and `HUBPRET1_*` fields. Their structure mirrors pipe 0, with macro prefixes changed from `0` to `1`.
- The pipe 1 cursor block begins at `CURSOR0_1_*` and reaches the shift constants for `CURSOR0_1_DMDATA_STATUS` inside this range.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is indirect and happens in consumers that include this header:

1. Driver code selects a register by address from companion generated address headers or register tables.
2. It uses these `__SHIFT` and `__MASK` macros to pack bitfield values into a 32-bit register write, usually through AMD display register helper macros.
3. It reads status registers and decodes fields using the same mask/shift pairs.
4. Hardware-side state machines then execute the requested behavior: VM translation, page-table walking, DCC statistics, CRC collection, flip sequencing, TTU/prefetch decisions, HUBP blank/reset/underflow handling, cursor fetch and DMDATA handling, memory power transitions, interrupt assertion/clear, or perfmon counting.

Repeated pipe blocks imply table-driven or macro-expanded consumer code. Pipe 0 and pipe 1 register fields are intentionally parallel so shared HUBP/HUBPREQ/HUBPRET/cursor routines can bind to different per-instance register lists.

## State And Data Effects

- These macros have no storage and mutate no software state by themselves.
- When used for register writes, they affect hardware state in several domains:
  - VM translation state: context enable, page-table depth, base/start/end bounds, default address, system aperture, TLB controls, and DMDATA VM attributes.
  - Display fetch state: surface format, tiling, pitch, viewport, address/meta-address, flip timing, in-use tracking, TTU/QoS, prefetch, vblank, nominal, and per-line delivery programming.
  - Pipe/HUBP state: blanking, outstanding-request status, soft reset, VTG selection, timeout and underflow reporting/clearing, clock gating, and measurement windows.
  - Return-path state: DCC configuration, CRC source and values, DCC counters, read-line interrupts/status, and return-path crossbar/buffer settings.
  - Power state: DCHUBBUB, SDPIF, compbuf, DET, HUBPREQ, HUBPRET, cursor/CROB, DMROB, and PIXCDC memory power force/disable/low-power/status fields.
  - Diagnostics: perfmon counter control/state/value fields, debug fields, fault status/address fields, CRC readbacks, and interrupt status bits.
- Several fields are write-one-to-clear or status/clear pairs by naming convention, including underflow clear, timeout clear, flip interrupt clear, read-line interrupt clear, DMDATA underflow clear, and fault status clear fields. Correct read-modify-write behavior is determined by external code and hardware semantics, not by this header.

## Dependencies

- This header depends on companion generated DCN 3.1.6 register address headers for actual register offsets. The macros here only describe bit positions within registers.
- It depends on AMD display driver register helper conventions that expect macro names in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Higher-level dependencies are the DCN DCHUBBUB, VM request, HUBP, HUBPREQ, HUBPRET, cursor, and DC perfmon hardware blocks. The macro names are tightly coupled to those hardware register specifications.
- Pipe 0 and pipe 1 blocks depend on adjacent chunks for the complete multi-pipe family. This chunk starts after earlier global DCHUBBUB fields and ends before later pipe 1 completion and pipe 2 blocks.
- Consumers must use integer types wide enough for masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and high-bit masks such as `0x80000000L`.

## Risks And Invariants

- The main invariant is exact hardware-spec alignment. A wrong bit shift or mask silently produces incorrect MMIO programming or incorrect status decoding.
- Mask/shift pairs must stay paired. Many fields are adjacent packed fields; for example viewport coordinates, address high/low parts, TTU parameters, perfmon controls, memory power modes, and interrupt status groups rely on non-overlapping masks matching their shifts.
- Repeated pipe blocks must remain structurally parallel. Divergence between `HUBP0` and `HUBP1`, `HUBPREQ0` and `HUBPREQ1`, or `HUBPRET0` and `HUBPRET1` may be intentional hardware variation, but accidental edits would be difficult to detect from C syntax alone.
- Address and mask chunks are separate. A correct mask with a wrong companion register address, or vice versa, would still compile but target the wrong hardware field.
- Status and clear fields are risky in read-modify-write paths. Accidentally preserving or writing a clear bit can acknowledge an interrupt, clear a fault, or clear an underflow/status condition.
- Power-control fields can affect clock/memory gating and low-power transitions. Bad values may cause hangs, underflows, missed wakeups, or invalid status polling.
- VM and address fields are security- and stability-sensitive. Incorrect VMID, page-table, TMZ, aperture, or DMDATA VM fields can cause faults, display corruption, or inappropriate memory access.
- The chunk boundaries are not semantic boundaries. The first definitions continue a section begun before line 9833, and the final `CURSOR0_1_DMDATA_STATUS` register is incomplete inside the requested range.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier DCHUBBUB VM, force-IO, local HBM start, and address-block context leading into line 9833.
- The following chunk contains the remaining `CURSOR0_1_DMDATA_STATUS` mask constants, `CURSOR0_1_DMDATA_SW_*` definitions, `DC_PERFMON8_*`, and later pipe blocks beginning with HUBP2.
- Companion register-offset definitions for all names in this chunk are outside this file or outside this requested slice, so this report cannot verify the numeric MMIO addresses.
- The actual C users that program these fields are outside the range. This chunk does not reveal which fields are read-only, write-only, sticky, write-one-to-clear, or protected by sequencing requirements beyond what the field names imply.
- Hardware reset values, legal enumerated values for multi-bit fields, and programming-order constraints are not encoded in these mask macros.


### chunk_3322f66c17cd_0006 lines 12388-14904

# Chunk Research: chunk_3322f66c17cd_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 12388-14904

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, storage definitions, or executable statements. The API surface is the macro namespace consumed by AMDGPU DC register programming code.

The range starts in the tail of the `CURSOR0_1` DMDATA definitions, immediately after the `DMDATA_STATUS` shifts that were defined before this chunk. It then covers DC perfmon instance 8, full HUBP/HUBPREQ/HUBPRET/cursor/perfmon blocks for pipe instances 2 and 3, and the beginning of DPP0 conversion, cursor conversion, scaler, and color-management definitions. It ends inside `CM0_CM_POST_CSC_C13_C14`, before the final mask for that register appears in a later chunk.

## APIs And Data Defined

- Defines 2,114 `#define` macros in this line range: 1,056 `__SHIFT` macros and 1,058 `_MASK` macros. The mismatch is caused by chunk boundaries: leading `CURSOR0_1_DMDATA_STATUS` masks are included without their shifts, and the ending `CM0_CM_POST_CSC_C13_C14` register is not complete in this chunk.
- Provides 358 visible register comment sections and 15 address-block comments.
- Continues `CURSOR0_1` DMDATA status/software-control/data fields, including `DMDATA_DONE`, `DMDATA_UNDERFLOW`, `DMDATA_UNDERFLOW_CLEAR`, software update/repeat/size, and software data payload masks.
- Defines `DC_PERFMON8`, `DC_PERFMON9`, and `DC_PERFMON10` fields for perfcounter event selection, counted value selection/type, increment/run-enable modes, hardware stop/count-off selection, interrupt enable/status/ack fields, counter active state, perfmon state/report count, current-value high/low reads, and read selector fields.
- Defines complete repeated `HUBP2` and `HUBP3` hub pipe configuration fields for surface format, rotation, mirroring, alpha plane enable, address and tiling config, primary/secondary viewport start/dimension registers, request-size configuration, hubp control, clock control, VMPG config, debug registers, and DCFCLK/DPPCLK measurement windows.
- Defines complete repeated `HUBPREQ2` and `HUBPREQ3` request-side fields for surface pitch, VMID, primary/secondary luma/chroma addresses, metadata addresses, surface control, flip control, flip interrupts, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, DMDATA VM control, VM aperture and L1 TLB control, blank offsets, destination/prefetch/vblank/flip/nominal timing, per-line delivery, cursor request settings, frequency conversion, DRQ limits, and memory power control/status.
- Defines `HUBPRET2` and `HUBPRET3` return-side fields for DET enable/size, crossbar source, swap pending, memory power control/status, read-line controls, read-line values, and vblank/read-line interrupt status/clear/enable bits.
- Defines `CURSOR0_2` and `CURSOR0_3` fields for cursor enable/control, mode, 2x magnification, pitch, line-per-chunk, surface address, size, position, hot spot, stereo behavior, destination offset, cursor memory power, DMDATA address/control/QoS/status, and DMDATA software injection.
- Defines `CNVC_CFG0` fields for surface pixel format, format expansion/conversion, clamping, alpha and crossbar control, fixed-point conversion bias/scale, color keyer control/components, alpha LUT, pre-dealpha, pre-CSC modes and coefficients, coefficient format, pre-degamma, and pre-realpha.
- Defines `CNVC_CUR0` cursor conversion fields for cursor format/mode/expansion/clamp control, cursor color entries, and floating-point scale/bias.
- Defines `DSCL0` scaler and line-buffer fields for coefficient RAM selection/data, scaler mode and taps, DSCL control, 2-tap control, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black color, update pending, autocal, overscan, OTG blanking, recout/MPC dimensions, line-buffer data format, memory partitioning, vertical counters, scaler memory power/status, output buffer control, and output buffer memory power state.
- Starts `CM0` color-management fields for bypass/update pending, post-CSC mode/current mode, and the first post-CSC coefficient pair registers.

## Control Flow

There is no direct control flow in this chunk. All behavior is implicit through macro expansion in other driver code.

At runtime, AMD display code typically selects DCN 3.1.6 register tables for the ASIC, combines companion register-offset macros with these shift/mask constants, and uses register access helpers to pack values into MMIO writes or extract values from MMIO reads. Surface programming paths use the HUBP/HUBPREQ/HUBPRET macros for fetch, timing, VM, flip, and return behavior. Cursor and DMDATA paths use the cursor macros for address, position, format, QoS, metadata, and software data programming. Diagnostics and performance paths use perfmon fields to select events, start or stop counters, read values, and acknowledge interrupts. DPP paths use CNVC/DSCL/CM macros for format conversion, scaling, line-buffer configuration, and color transforms.

## State And Data Effects

- The chunk declares no memory and mutates no C state by itself.
- The constants indirectly control hardware state when consumed by register accessors. Incorrect shifts or masks can redirect a write to the wrong bit field or decode stale/wrong status from hardware.
- Many fields are stateful hardware controls or status bits: flip pending/interrupt fields, DMDATA done/fault/underflow fields, perfmon active/interrupt/ack fields, memory power force/disable/status fields, update-pending fields, read-line/vblank interrupt fields, and scaler/color-management update fields.
- Address-related fields are split across low/high registers and luma/chroma or primary/secondary variants. Consumers must pair the correct low/high and plane-specific registers.
- Repeated instance numbering is semantically important. `HUBP2` and `HUBP3`, `HUBPREQ2` and `HUBPREQ3`, `CURSOR0_2` and `CURSOR0_3`, and `DC_PERFMON9` and `DC_PERFMON10` have parallel layouts but refer to distinct hardware instances.
- Several masks cover full 32-bit data words or high-order register bits. Callers need unsigned-width-safe packing and readback logic.

## Dependencies

- Depends on companion DCN 3.1.6 register offset headers for the actual MMIO addresses matching these register names.
- Depends on AMDGPU DC register helper macros and generated register lists that expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Depends on the hardware register database that generated this file. This header does not encode access permissions, legal enumerations, reset values, write-one-clear behavior, or sequencing requirements.
- Depends on higher-level DC code for legal values for fields such as pixel format, rotation, tiling mode, VMID, QoS mode, flip mode, expansion mode, cursor mode, coefficient format, scaler mode, and CSC mode.
- The visible address-block comments tie these constants to hub pipe, hub request, hub return, cursor, perfmon, converter, scaler, and color-management hardware domains.

## Risks And Invariants

- This file is hardware ABI data; manual edits are high risk because bad constants can compile successfully while causing display corruption, VM faults, missed interrupts, power-state errors, or broken diagnostics.
- Within complete register sections, every field should have both a shift and mask. The apparent mismatch in this chunk is a line-range artifact, not necessarily a file-level defect.
- Parallel instance blocks should remain synchronized unless the hardware database intentionally differs by instance. The visible HUBP2/HUBP3, HUBPREQ2/HUBPREQ3, HUBPRET2/HUBPRET3, and cursor/perfmon blocks are structurally repeated.
- Fields named `STATUS`, `CLEAR`, `ACK`, `INT`, `PENDING`, `FORCE`, `DIS`, and `MEM_PWR` are behaviorally sensitive. Misuse can clear pending events, fail to clear interrupts, disable clock or memory domains, or misreport power state.
- Surface and metadata address fields must not be mixed between primary/secondary, luma/chroma, current/in-use, and earliest-in-use variants.
- Scaler and color-conversion fields represent fixed-point ratios, coefficients, phases, and packed color components. Incorrect widths or shifts can cause subtle image quality failures rather than obvious compile-time errors.
- The chunk begins and ends inside logical generated blocks, so isolated validation cannot prove completeness of `CURSOR0_1_DMDATA_STATUS` or `CM0_CM_POST_CSC_C13_C14`.

## Unresolved Cross-Chunk References

- Lines before 12388 contain the start of `CURSOR0_1_DMDATA_STATUS`, including the matching shifts for the masks visible at the beginning of this chunk.
- Lines after 14904 contain the remainder of `CM0_CM_POST_CSC_C13_C14` and likely subsequent `CM0` post-CSC coefficient definitions.
- Companion register address definitions are outside this chunk and must be resolved from the matching DCN 3.1.6 offset headers.
- Driver call sites that use these masks and shifts are outside this chunk, so exact programming sequences for flips, VM/TLB setup, DMDATA handling, cursor updates, perfmon sampling, scaler setup, CNVC conversion, and CM post-CSC updates remain cross-file dependencies.
- Legal enum values and hardware sequencing rules are not visible here and must be obtained from AMD DC code, generated register metadata, or hardware documentation.


### chunk_9d88fdd538c7_0007 lines 14905-17426

# Chunk Research: chunk_9d88fdd538c7_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 14905-17426

## Scope

This chunk is a generated-style AMD DCN 3.1.6 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no function bodies, type declarations, structs, enums, inline helpers, or direct MMIO operations in the requested range.

The range begins inside the `dce_dc_dpp0_dispdec_cm_dispdec` address block, at the final mask for `CM0_CM_POST_CSC_C13_C14`, then continues through most of the DPP0 color-management field map. It crosses into DPP0 top-level control/CRC and DPP0 performance-monitor fields, then covers DPP1 CNVC configuration, DPP1 cursor, DPP1 scaler, and the beginning of DPP1 color-management fields. It ends inside `CM1_CM_GAMCOR_RAMA_REGION_20_21`, after the first mask for region 20.

## APIs And Data Contract

The exported API surface is a large set of C preprocessor symbols named in the AMD generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that field.

The visible register groups include:

- `CM0_*` color-management registers for DPP0: post-CSC and gamut-remap matrices, bias, gamma correction (`GAMCOR`), blending gamma (`BLNDGAM`), HDR multiplier, coefficient formats, shaper LUTs, 3D LUTs, memory-power controls/status, and test/debug index/data.
- `DPP_TOP0_*` top-level DPP0 controls: clock enables/gating, soft reset for CNVC/DSCL/CM/OBUF, CRC result and CRC control fields, and host read throttling.
- `DC_PERFMON11_*` DPP0 performance counter and performance monitor fields: event selection, counter state, run/stop gating, interrupt status/ack bits, counter high/low values, and read selectors.
- `CNVC_CFG1_*` DPP1 converter configuration: surface pixel format, format expansion/conversion/crossbar, floating-point bias/scale, color key ranges, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrix/bias registers, pre-degamma selection, and coefficient format.
- `CNVC_CUR1_*` DPP1 cursor fields: cursor enable/mode/update pending, ROM/pixel-alpha options, 24-bit cursor colors, and cursor floating-point scale/bias.
- `DSCL1_*` DPP1 scaler fields: coefficient RAM selection/data, scaler mode and tap control, 2-tap sharpening, manual replication, horizontal/vertical luma and chroma ratios/init phases, black color, update/autocal controls, overscan, OTG blanking windows, recout/MPC sizes, line-buffer format/partitioning, memory-power controls/status, and output-buffer controls.
- `CM1_*` initial DPP1 color-management fields: CM bypass/update status, post-CSC matrix/bias, gamut remap matrix/bias, gamma correction control/LUT access, and `GAMCOR_RAMA` region start/end/offset/region fields through part of regions 20/21.

Most matrix and paired-value registers use low/high 16-bit halves with shifts `0x0` and `0x10` and masks `0x0000FFFFL`/`0xFFFF0000L`. Region descriptors commonly pack two regions per register with LUT offsets at bits 0 and 16 and segment counts at bits 12 and 28, using masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

## Control Flow

There is no local runtime control flow. Runtime behavior is created when other display driver code includes this header, builds register-field tables from these symbols, and passes them to AMD DC MMIO helper macros/functions.

The implied control flow for consumers is:

1. A DCN 3.1.6 DPP instance selects a register address from the matching `*_offset.h` header.
2. The driver selects one or more field symbols from this `*_sh_mask.h` header.
3. Register helper code shifts input values by the `__SHIFT` value, masks them with the matching `_MASK`, and writes or reads the MMIO register.
4. Hardware state then controls color conversion, LUT access, scaler setup, cursor format, performance counters, CRC, clock gating, reset, or memory-power behavior.

Several fields expose hardware pending/current state, such as `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, `*_COEF_RAM_SELECT_CURRENT`, memory-power state fields, CRC pending/status bits, and performance-counter active/state bits. These are not updated by code in this chunk; they are read or written through hardware registers by consumers.

## State And Semantics

The chunk defines immutable compile-time metadata for mutable hardware state. The stateful entities represented by the macros are hardware registers, not C variables.

Key state categories visible in this chunk:

- DPP0 color pipeline state: post-CSC/gamut-remap matrices, gamma and blending gamma LUT RAM A/B region tables, shaper LUT RAM A/B region tables, 3D LUT indexing/data, output normalization/offset/scale, and memory-power controls.
- DPP0 top/perf state: clock gating, soft reset, CRC capture settings/results, host-read pacing, performance counter selection/mode/state, interrupt status/ack, and counter values.
- DPP1 input conversion state: pixel format, alpha handling, color key thresholds, pre-CSC/pre-degamma, cursor mode/colors, and floating-point conversion scale/bias.
- DPP1 scaler state: coefficient RAM contents, mode, tap counts, filter ratios and initial phases for luma/chroma, output rectangles, line-buffer partitioning, and memory/OBUF power state.
- DPP1 color state begins here and continues beyond the chunk, including CM bypass, post-CSC, gamut-remap, bias, and gamma correction RAM A setup.

The register naming encodes pipeline instance. `CM0`, `DPP_TOP0`, and `DC_PERFMON11` belong to DPP0-related address blocks in this file, while `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, and `CM1` belong to DPP1-related blocks. Correct consumers must use instance-matched register offsets and field masks together.

## Dependencies

Visible and nearby dependencies include:

- The matching register offset/header definitions for DCN 3.1.6. This file gives bit layout, not MMIO addresses.
- AMD display register helper macros that consume generated `__SHIFT` and `_MASK` names, such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and register field table macros used in DCN DPP code.
- DPP color-management code that programs CSC, gamut remap, gamma correction, blending gamma, shaper LUT, and 3D LUT registers.
- DPP scaler and converter code that programs CNVC, cursor, DSCL, line-buffer, and OBUF registers.
- DPP diagnostics and control paths that use CRC, perfmon, clock-gating, soft-reset, host-read, and memory-power fields.
- Adjacent generated chunks of this same header for complete register groups, especially because this chunk starts and ends inside logical register definitions.
- Hardware documentation or the generator database that produced these field positions; the semantic range and legal enum values for many fields are not present in this header.

## Risks And Edge Cases

- The chunk is not self-contained. Line 14905 is only the last mask for `CM0_CM_POST_CSC_C13_C14`; the comment, shifts, and first mask are immediately before the requested range. Line 17426 is only the first mask for `CM1_CM_GAMCOR_RAMA_REGION_20_21`; the remaining masks are immediately after the range.
- Many fields are repeated across DPP instances with nearly identical names but different numeric instance prefixes. Mixing `CM0` masks with `CM1` offsets, or DPP0 top fields with DPP1 blocks, can silently program the wrong hardware lane.
- Some names intentionally contain doubled suffix words, for example `*_MASK_MASK`, where the field itself is named `*_MASK`. String-based tooling that strips `_MASK` naively can misidentify the field.
- Field values are masks, not widths. Consumers must combine each mask with its paired shift; treating the mask as an unshifted width mask would corrupt nonzero-offset fields.
- Hardware status and acknowledge fields share registers with control fields in the perfmon/CRC areas. Read-modify-write helpers must preserve unrelated status bits and use the documented write-one-to-clear semantics where applicable; those semantics are not visible in this chunk.
- Memory-power and reset fields can affect live display blocks. Incorrect writes may power down LUT/line-buffer/OBUF memories or reset CNVC/DSCL/CM while a pipe is active.
- Generated numeric constants have little local redundancy beyond shift/mask pairing. Manual edits are high risk and should be validated against the generated source or hardware register specification.

## Unresolved Cross-Chunk References

- The `dce_dc_dpp0_dispdec_cm_dispdec` address block starts before this range, including `CM0_CM_CONTROL`, `CM0_CM_POST_CSC_CONTROL`, `CM0_CM_POST_CSC_C11_C12`, and most of `CM0_CM_POST_CSC_C13_C14`.
- The `CM1_CM_GAMCOR_RAMA_REGION_20_21` definition completes after line 17426, and subsequent `CM1_CM_GAMCOR_RAMA` regions plus the rest of `CM1` color management are outside this chunk.
- The matching address-offset definitions and register list macros are not visible here, so exact MMIO addresses and instance wiring require other generated headers.
- Consumer code paths that decide legal values, sequencing, locking, update timing, and polling behavior are outside this chunk.
- Hardware enum meanings for fields such as pixel formats, CSC/gamut/gamma modes, perfmon event selectors, scaler modes, coefficient RAM selectors, and memory-power modes are not encoded in the shift/mask file.


### chunk_2c0bb0959ea2_0008 lines 17427-19938

# Chunk Research: chunk_2c0bb0959ea2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 17427-19938

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It contains preprocessor constants only: `#define` macros for register bitfield `__SHIFT` values and `_MASK` values. There are no functions, structs, enums, includes, executable statements, or local mutable objects in this range.

The chunk starts inside the `CM1_CM_GAMCOR_RAMA_REGION_20_21` table and continues through DPP1 color-management tail fields, DPP1 top/perfmon blocks, and DPP2 converter/scaler/color-management blocks. It ends inside `CM2_CM_BLNDGAM_LUT_CONTROL`, so both boundaries are cross-chunk continuations.

Visible address-block transitions are:

- DPP1 CM tail: `CM1_CM_GAMCOR_RAMA_REGION_20_21` through `CM1_CM_TEST_DEBUG_DATA`.
- `dce_dc_dpp1_dispdec_dpp_top_dispdec`: `DPP_TOP1_*` control, reset, CRC, and host-read fields.
- `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON12_*` counter/control/state/value fields.
- `dce_dc_dpp2_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG2_*` surface format, conversion, color-key, alpha, pre-CSC, degamma, and realpha fields.
- `dce_dc_dpp2_dispdec_cnvc_cur_dispdec`: `CNVC_CUR2_*` cursor control, color, and floating-point scale/bias fields.
- `dce_dc_dpp2_dispdec_dscl_dispdec`: `DSCL2_*` scaler, line-buffer, memory-power, output-buffer, blanking, overscan, and recout fields.
- `dce_dc_dpp2_dispdec_cm_dispdec`: `CM2_CM_*` color-management fields through the start of blend-gamma LUT control.

## APIs And Data Defined

- The public API surface in this chunk is 2,115 generated macros: 1,056 `__SHIFT` constants and 1,059 `_MASK` constants.
- Macros follow the generated naming convention `<REGISTER>__<FIELD>__SHIFT` for bit positions and `<REGISTER>__<FIELD>_MASK` for field masks.
- Numeric values are compile-time hexadecimal constants. Common repeated values include bit positions such as `0x0`, `0xc`, `0x10`, `0x1c`, and masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Prefix distribution in this range is `CM1` heavy, then `CM2`, with additional `DSCL2`, `CNVC`, `DC`, and `DPP` register families.

Major visible register families:

- `CM1_CM_GAMCOR_RAMA_REGION_*` and `CM1_CM_GAMCOR_RAMB_*`: DPP1 gamma-correction RAM A/B region tables and RAM B start/end/offset fields. The chunk starts after the first field of region pair `20_21`, so the full region pair begins in the previous chunk.
- `CM1_CM_BLNDGAM_*`: DPP1 blend-gamma control, LUT index/data/control, RAM A/B start/end/offset fields, and two-region LUT segment tables.
- `CM1_CM_HDR_MULT_COEF`, `CM1_CM_DEALPHA`, and `CM1_CM_COEF_FORMAT`: DPP1 HDR multiplier, alpha handling, and coefficient-format selectors.
- `CM1_CM_SHAPER_*`: DPP1 shaper control, offsets/scales, LUT access, write-enable mask, RAM A/B start/end controls, and region tables.
- `CM1_CM_MEM_PWR_CTRL*` and `CM1_CM_MEM_PWR_STATUS*`: DPP1 color-management memory power force/disable/status fields for gamma, blend gamma, shaper, and HDR 3D LUT memories.
- `CM1_CM_3DLUT_*` and `CM1_CM_TEST_DEBUG_*`: DPP1 3D LUT mode/index/data/read-write-control/output normalization and offset fields, plus CM test debug index/data.
- `DPP_TOP1_*`: DPP1 top-level clock control, soft reset, CRC values/control, and host read rate fields.
- `DC_PERFMON12_*`: DPP1 performance-counter selection, mode, state, interrupt/ack/status, report count, and high/low value fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 format converter and cursor fields, including surface pixel format, expansion mode, truncation/rounding, color keying, alpha LUT, pre-CSC matrices, pre-degamma/re-alpha, cursor enable/mode/pitch/2x magnification, cursor colors, and cursor floating-point scale/bias.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaler mode, tap control, two-tap sharpening, manual replication, horizontal/vertical scale ratios and inits, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format/partitioning/counters, DSCL memory power, output-buffer control, and output-buffer memory power.
- `CM2_CM_*`: DPP2 color-management control, post-CSC and gamut-remap matrices, bias fields, gamma-correction control/LUT/RAM A/B region tables, and the beginning of blend-gamma control/LUT fields.

## Control Flow

There is no direct runtime control flow in this chunk. It is declarative register metadata used by AMD display driver code that performs MMIO register packing, updates, and reads.

The typical consuming flow is:

1. A DCN 3.1.6 source file includes this header together with the matching offset header.
2. Register-list macros or register helper calls refer to symbolic field names directly or through token-pasting.
3. Helper macros use the `__SHIFT` and `_MASK` pair to pack, update, clear, or extract one field in a 32-bit register.
4. The resulting MMIO operation programs DPP1/DPP2 color management, scaler, converter, cursor, perfmon, reset, CRC, or memory-power state.

Because this chunk only supplies field layout data, it can affect runtime behavior without containing branches itself. An incorrect mask or shift compiles cleanly but can make a consuming control path touch adjacent fields, misread status, or program a different hardware feature than intended.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these macros to mutate or inspect DPP1 and DPP2 display-pipe hardware state.
- Visible color state includes gamma-correction RAMs, blend-gamma RAMs, shaper RAMs, 3D LUTs, post-CSC matrices, gamut-remap matrices, per-channel biases, HDR multiplier, dealpha controls, and coefficient-format selectors.
- Visible converter/cursor/scaler state includes input pixel format, format expansion/round/truncation, color keying, pre-CSC matrices, cursor control and colors, scaler ratios and phases, tap selections, coefficient RAM access, output sizes, overscan, blanking, and line-buffer/output-buffer controls.
- Visible power/debug state includes CM/DSCL/line-buffer/output-buffer memory power force/disable/status bits, DPP soft reset bits, clock gate controls, CRC controls and values, host read throttling, CM test-debug access, and perfmon counters/interrupts.
- Many LUT region tables use repeated two-region packing: the even-numbered region uses low bits for LUT offset and segment count, while the odd-numbered region uses high bits. This repeated layout appears across gamma, blend-gamma, and shaper RAM A/B blocks.

## Dependencies

- This header is protected by the file-level `_dcn_3_1_6_SH_MASK_HEADER` include guard opened before this chunk and closed after later chunks.
- In-tree include sites found for this generated header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`
- The companion offset header, `dcn_3_1_6_offset.h`, supplies register addresses and base indices. This chunk supplies only bit layouts.
- Field macros are normally consumed by AMD display register-helper patterns such as `REG_FIELD`, `REG_UPDATE`, `REG_SET`, `REG_GET`, generated register lists, and DCN resource/DMUB setup code.
- Hardware semantics depend on the DCN 3.1.6 ASIC register database that generated this header. The generator and source database are not visible in this chunk.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Manual edits to any shift or mask can silently corrupt MMIO field packing.
- Shift/mask pairs must remain consistent: each mask must cover the bit range implied by its shift and field width. The chunk has many dense repeated patterns where copy/paste mistakes are difficult to review manually.
- Macro names are part of the API. Token-pasting consumers depend on exact register and field spellings, including instance suffixes such as `CM1`, `DPP_TOP1`, `DC_PERFMON12`, `CNVC_CFG2`, `DSCL2`, and `CM2`.
- Instance numbering is easy to confuse. This chunk moves from DPP1 color-management/top/perfmon fields into DPP2 converter/scaler/color-management fields; substituting a `1`, `2`, or perfmon instance suffix incorrectly could compile but target the wrong pipe.
- LUT and region-table fields are dense and recurrent. A wrong mask in one repeated region entry can misalign LUT offsets or segment counts without obvious compile-time failure.
- Memory-power fields are adjacent and stateful. Mispacked force/disable/status fields can leave blocks powered unexpectedly, unavailable during programming, or reporting the wrong state.
- Perfmon and CRC/debug fields include clear, acknowledge, status, and interrupt-related bits. Wrong field packing can lose diagnostic data or create spurious status handling.
- The line range starts and ends inside register families, so chunk-local completeness checks must account for definitions that begin before line 17427 and continue after line 19938.

## Unresolved Cross-Chunk References

- Lines before 17427 contain the include guard, earlier DCN 3.1.6 register field families, and the beginning of `CM1_CM_GAMCOR_RAMA_REGION_20_21`; line 17427 starts with remaining masks for that existing region-pair block.
- Lines after 19938 contain the rest of `CM2_CM_BLNDGAM_LUT_CONTROL`, later `CM2_CM_BLNDGAM_RAMA/RAMB` fields, subsequent DCN 3.1.6 register field families, and the final `#endif`.
- The matching offset macros and register base addresses are outside this chunk, so absolute MMIO addresses cannot be derived from this report alone.
- The C code paths that consume these macros are outside the chunk. Field intent here is inferred from generated names and address-block comments, not from direct executable behavior in this slice.
- The authoritative generated-register source is not present, so this report cannot validate whether repeated masks, reserved gaps, and field widths are hardware-intentional beyond local consistency.


### chunk_63a6d1acf8ed_0009 lines 19939-22457

# Chunk Research: chunk_63a6d1acf8ed_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 19939-22457

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It contains only preprocessor definitions and address-block comments: no functions, structs, enums, storage definitions, or executable C logic are present.

The range starts at the beginning of `CM2_CM_BLNDGAM_RAMA_START_CNTL_B`, after the `CM2_CM_BLNDGAM_CONTROL`, `CM2_CM_BLNDGAM_LUT_INDEX`, `CM2_CM_BLNDGAM_LUT_DATA`, and `CM2_CM_BLNDGAM_LUT_CONTROL` register field definitions that immediately precede this chunk. It then completes the tail of DPP2 color-management mask definitions, covers DPP2 top-level and performance-monitor masks, covers DPP3 converter/scaler masks, and enters DPP3 color-management masks. The range ends inside the `CM3_CM_BLNDGAM_RAMB_REGION_4_5` register group, after the region-5 LUT offset mask but before the region-5 segment-count mask.

## APIs And Data Defined

- The chunk defines generated `#define` constants in the canonical `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` form. The values are bit positions and hexadecimal masks, generally for 32-bit MMIO register fields.
- The first large group continues `CM2` DPP2 color-management blend-gamma definitions:
  - `CM2_CM_BLNDGAM_RAMA_*` and `CM2_CM_BLNDGAM_RAMB_*` define channel-specific blue/green/red start, start-segment, start-slope, start-base, end-base, end, end-slope, offset, and piecewise-linear region table fields for RAM A and RAM B.
  - Region registers are paired as `REGION_0_1` through `REGION_32_33`; each pair carries low-region and high-region LUT offset fields plus segment-count fields. The repeated mask pattern is `0x000001FFL` and `0x01FF0000L` for LUT offsets, plus `0x00007000L` and `0x70000000L` for segment counts.
- The chunk then defines other `CM2` color-management and LUT blocks:
  - `CM2_CM_HDR_MULT_COEF`, `CM2_CM_DEALPHA`, and `CM2_CM_COEF_FORMAT`.
  - `CM2_CM_MEM_PWR_CTRL`, `CM2_CM_MEM_PWR_STATUS`, `CM2_CM_MEM_PWR_CTRL2`, and `CM2_CM_MEM_PWR_STATUS2` for GAMCOR, BLNDGAM, SHAPER, and HDR 3D LUT memory power control/status.
  - `CM2_CM_SHAPER_*` for shaper LUT mode/current mode, per-channel offsets/scales, LUT index/data/write-enable controls, RAM A/B start/end and 34-region PWL table definitions.
  - `CM2_CM_3DLUT_*` for 3D LUT mode/size/current mode, index, 16-bit pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale.
  - `CM2_CM_TEST_DEBUG_INDEX` and `CM2_CM_TEST_DEBUG_DATA` for color-management test/debug access.
- The `addressBlock: dce_dc_dpp2_dispdec_dpp_top_dispdec` section defines DPP2 top-level control fields:
  - `DPP_TOP2_DPP_CONTROL` exposes clock enable, clock-gating disable bits, display clock gating, and test clock selection.
  - `DPP_TOP2_DPP_SOFT_RESET` exposes soft-reset bits for CNVC, DSCL, CM, and OBUF subblocks.
  - `DPP_TOP2_DPP_CRC_VAL_R_G`, `DPP_TOP2_DPP_CRC_VAL_B_A`, and `DPP_TOP2_DPP_CRC_CTRL` define DPP CRC values, enable modes, source/pixel/cursor/interlace/stereo selections, one-shot status, and mask fields.
  - `DPP_TOP2_HOST_READ_CONTROL` defines host-read rate control.
- The `addressBlock: dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` section defines DPP2 performance-monitor fields:
  - `DC_PERFMON13_PERFCOUNTER_CNTL`, `CNTL2`, and `STATE` select events, counted value sources, increment modes, hardware control/stop/start selections, run/interrupt behavior, active status, and state selectors for counters 0-7.
  - `DC_PERFMON13_PERFMON_CNTL`, `CNTL2`, `CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW` define report state/count, count-off interrupt configuration/status/ack fields, clock/run controls, high/low counter value fields, and interrupt bits/acks for counters.
- The `addressBlock: dce_dc_dpp3_dispdec_cnvc_cfg_dispdec` section defines DPP3 converter configuration fields:
  - `CNVC_CFG3_CNVC_SURFACE_PIXEL_FORMAT` and `CNVC_CFG3_FORMAT_CONTROL` cover pixel format, alpha/format expansion, clamp controls, dithering, truncation, bit-depth selection, and output pixel depth.
  - `CNVC_CFG3_FCNV_FP_BIAS_*` and `CNVC_CFG3_FCNV_FP_SCALE_*` expose floating-point conversion bias/scale values for R/G/B.
  - `CNVC_CFG3_COLOR_KEYER_*`, `ALPHA_2BIT_LUT`, `PRE_DEALPHA`, `PRE_DEGAM`, and `PRE_REALPHA` define keyer enable/replace/compare values, alpha lookup fields, and pre-processing alpha/gamma controls.
  - `CNVC_CFG3_PRE_CSC_*` and `CNVC_CFG3_PRE_CSC_B_*` provide main and alternate pre-CSC matrix coefficient fields, while `CNVC_CFG3_CNVC_COEF_FORMAT` selects coefficient format.
- The `addressBlock: dce_dc_dpp3_dispdec_cnvc_cur_dispdec` section defines cursor0 fields for DPP3:
  - `CNVC_CUR3_CURSOR0_CONTROL` includes cursor enable, mode, 2x magnification, pitch, line-per-chunk, and viewport clamp fields.
  - `CNVC_CUR3_CURSOR0_COLOR0`, `COLOR1`, and `FP_SCALE_BIAS` expose cursor palette colors and floating-point scale/bias.
- The `addressBlock: dce_dc_dpp3_dispdec_dscl_dispdec` section defines DPP3 scaler and line-buffer fields:
  - Coefficient RAM controls: `DSCL3_SCL_COEF_RAM_TAP_SELECT` and `DSCL3_SCL_COEF_RAM_TAP_DATA`.
  - Scaler mode/tap/update controls: `DSCL3_SCL_MODE`, `SCL_TAP_CONTROL`, `DSCL_CONTROL`, `DSCL_2TAP_CONTROL`, `SCL_MANUAL_REPLICATE_CONTROL`, `DSCL_UPDATE`, and `DSCL_AUTOCAL`.
  - Horizontal/vertical scale ratios and initial phases for luma and chroma, including bottom-field variants.
  - Black color, extended overscan, OTG blanking, recout start/size, MPC size, line-buffer data format, line-buffer memory configuration, vertical counters, DSCL memory power control/status, and OBUF control/power fields.
- The `addressBlock: dce_dc_dpp3_dispdec_cm_dispdec` section starts DPP3 color management:
  - `CM3_CM_CONTROL` exposes CM bypass and update-pending.
  - `CM3_CM_POST_CSC_*` and `CM3_CM_POST_CSC_B_*` define two banks of post-CSC matrix coefficient fields and mode/current-mode controls.
  - `CM3_CM_GAMUT_REMAP_*` and `CM3_CM_GAMUT_REMAP_B_*` define two banks of gamut-remap matrix coefficient fields and mode/current-mode controls.
  - `CM3_CM_BIAS_CR_R` and `CM3_CM_BIAS_Y_G_CB_B` define bias fields.
  - `CM3_CM_GAMCOR_CONTROL`, LUT index/data/control, RAM A/B start/end/offset, and regions `0_1` through `32_33` mirror the gamma-correction PWL table layout used by earlier CM blocks.
  - `CM3_CM_BLNDGAM_CONTROL`, LUT index/data/control, RAM A regions `0_1` through `32_33`, and RAM B start/end/offset plus initial regions are present. The RAM B region list is incomplete at this chunk boundary.

## Control Flow

There is no local runtime control flow. The effective control flow is external: AMD display-driver code includes this generated header with matching register-address headers and uses these macros in register read/modify/write helpers. The helpers use each `__SHIFT` and `_MASK` pair to pack values into, or extract values from, hardware MMIO registers.

The visible macro order follows hardware address-block/register ordering rather than executable sequencing. It does, however, imply programming domains that runtime code must sequence correctly: color-management LUT programming, memory power transitions, DPP reset/clock/CRC setup, performance-counter control, converter format setup, scaler programming, and DPP3 color-management configuration.

## State And Data Effects

- The chunk itself has no mutable C state and emits no objects into the final binary beyond preprocessor constants.
- When consumed by register-write helpers, the constants can affect hardware state in DPP2 and DPP3 display pipelines.
- `CM2_CM_BLNDGAM_*`, `CM2_CM_SHAPER_*`, `CM2_CM_3DLUT_*`, `CM3_CM_GAMCOR_*`, and `CM3_CM_BLNDGAM_*` fields affect color pipeline behavior, LUT bank selection, PWL segment layout, offsets, slopes, color-channel write masks, and current/active mode reporting.
- CM and DSCL memory power fields indirectly affect hardware SRAM blocks. Incorrect mask/shift use can power down a needed LUT/line-buffer memory or misread its state.
- DPP top fields affect clock gating, soft reset, CRC generation, and host-read throttling.
- Performance-monitor fields affect counter selection, run/stop conditions, interrupt enables/status/acks, and sampled counter values.
- Converter, cursor, scaler, line-buffer, and OBUF fields affect pixel format conversion, pre-CSC/dealpha/degamma/realpha stages, cursor composition, scaling filters/phases, viewport/overscan/recout geometry, line-buffer partitioning, and output buffering.

## Dependencies

- These macros depend on the rest of `dcn_3_1_6_sh_mask.h` for adjacent register groups and for the file-level include guard. The include guard and license/header context are outside this range.
- They are meaningful only when paired with the matching DCN 3.1.6 register address definitions, normally in neighboring `dcn_3_1_6_*` ASIC register headers. This chunk does not define MMIO offsets.
- Consumers depend on AMD display register-helper conventions that expect generated field macro names in this exact shape, typically via `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register-list structures.
- The DPP instance prefixes matter. This range spans DPP2-related `CM2`, `DPP_TOP2`, and `DC_PERFMON13` definitions, then DPP3-related `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` definitions. Cross-instance copy/paste or generator errors would not be caught locally by C type checking.
- The color PWL and LUT macro families implicitly depend on matching driver code understanding bank selection, active/current status fields, LUT index ranges, color-channel write masks, and the packed region-pair layout.
- The generated constants use `L`-suffixed hexadecimal masks, including high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; consumers and tooling must preserve those literal values.

## Risks And Invariants

- Chunk-boundary risk at the start: line 19939 begins after the `CM2_CM_BLNDGAM_*` control/LUT access registers. A reader that only sees this chunk gets the PWL RAM table fields but not the control fields that select blend-gamma mode, active bank, host access, or LUT read/write behavior.
- Chunk-boundary risk at the end: line 22457 stops before `CM3_CM_BLNDGAM_RAMB_REGION_4_5__CM_BLNDGAM_RAMB_EXP_REGION5_NUM_SEGMENTS_MASK` and before RAM B regions `6_7` through `32_33`. The final `CM3_CM_BLNDGAM_RAMB_REGION_4_5` register group is therefore incomplete in this chunk.
- The main invariant is field/mask alignment. Every field mask must correspond to its shift and width. A wrong mask in this header can silently corrupt neighboring hardware fields during read/modify/write sequences.
- The PWL region-pair macros have highly repetitive naming and bit layouts. This is a generation-sensitive area where one off-by-one region number, channel suffix, or RAM A/B prefix would compile cleanly but program the wrong hardware field.
- Start/end PWL controls use different packing layouts across related blocks. Blend-gamma RAM A/B end controls split base into `END_CNTL1_*` and end/slope into `END_CNTL2_*`, while shaper RAM end controls pack end and base in one register. Consumers must not assume one common structure for all PWL tables.
- Many state fields are status or current-mode fields rather than command fields, for example `*_MODE_CURRENT`, memory power state fields, update-pending bits, CRC one-shot pending, performance-counter active/state, and interrupt status bits. Treating status masks as writable controls can cause incorrect register programming.
- Several fields operate on interrupt acknowledgments or power/reset controls. A bad mask or broad write can acknowledge performance interrupts unintentionally, leave a subblock in reset, disable clocks, or force memory power states.
- Macro names are globally visible after inclusion. If multiple ASIC-generation mask headers are included together, duplicate or similar generated names can collide or create ambiguous review surfaces unless the existing build structure keeps generation headers isolated.

## Unresolved Cross-Chunk References

- The preceding `CM2_CM_BLNDGAM_CONTROL`, `CM2_CM_BLNDGAM_LUT_INDEX`, `CM2_CM_BLNDGAM_LUT_DATA`, and `CM2_CM_BLNDGAM_LUT_CONTROL` definitions are outside this chunk but are needed to understand how the opening RAM A/B region data is selected and loaded.
- The continuation of `CM3_CM_BLNDGAM_RAMB_REGION_4_5` and the remaining `CM3_CM_BLNDGAM_RAMB_REGION_*` groups are after this chunk.
- The full DPP2 color-management context before `CM2_CM_BLNDGAM_RAMA_*` is outside the range, including earlier CM2 post-CSC, gamut, bias, and gamma-correction definitions.
- The remaining DPP3 color-management definitions after the partial blend-gamma RAM B group are outside the range, so this chunk cannot describe the complete DPP3 CM register set.
- Matching register address macros and generated register tables are not in this chunk; mapping a field to an actual MMIO offset requires those other generated headers.
- Runtime programming sequences and validation are outside this file. This chunk identifies masks and shifts but cannot prove which fields are read-only, write-one-to-clear, double-buffered, or ordered by hardware requirements.


### chunk_496cd299283c_0010 lines 22458-24963

# Chunk Research: chunk_496cd299283c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 22458-24963

## Scope

This chunk is a contiguous slice of the generated DCN 3.1.6 register shift/mask header. It contains only preprocessor definitions and register-section comments; there are no functions, types, variables, or executable statements in this range.

The first requested line is the final mask macro for `CM3_CM_BLNDGAM_RAMB_REGION_4_5`, so the logical register group starts before this chunk at line 22450. The final requested line is the comment for `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE`; that register's field macros begin immediately after the chunk at line 24964. Those boundaries are important for any merged report or parser.

## APIs And Data Contract

The exported interface is a set of C preprocessor constants named in the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a memory-mapped display register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Consumers combine these definitions with matching register-address macros from `dcn_3_1_6_offset.h` and common AMD display register helpers, such as field read/write macros that take a register, field, shift, and mask pair. This header is included by DCN 3.1.6 resource and DMUB code in `dcn316_resource.c` and `dmub_dcn316.c`.

Major register families visible in this chunk:

- `CM3_CM_BLNDGAM_RAMB_REGION_*`: late blend-gamma RAM B region descriptors for regions 4-33. Each pair register packs two regions with LUT offset and segment count fields.
- `CM3_CM_*`: color-management controls for HDR multiplier, memory power, dealpha, coefficient format, shaper LUT programming, shaper RAM A/B region descriptors, 3D LUT programming, test/debug index/data.
- `DPP_TOP3_*`: DPP instance 3 top-level control, soft reset, CRC, and host-read fields.
- `DC_PERFMON14_*` and `DC_PERFMON15_*`: performance counter and perfmon control/status/value fields for DPP and MPC performance monitor blocks.
- `MPCC0_*` through `MPCC3_*`: MPCC selection, blending/composition control, stereo/mode control, update-lock selection, gains, background color, memory power, and status fields.
- `MPC_*`, `ADR_*`, `CFG_*`, `CUR_*`: MPC clock/reset, CRC, pending status, DWB mux, and vupdate-lock set fields.
- `MPCC_OGAM0_*`: full output-gamma block 0 definitions, including control, LUT index/data/control, RAM A/B start/end/offset/region descriptors, and gamut-remap coefficient registers.
- `MPCC_OGAM1_*`: output-gamma block 1 definitions from control through RAM B region 32/33 plus the coefficient-format register; the gamut-remap mode group is only introduced by comment at the chunk end.

## Control Flow

There is no local control flow. At compile time, the C preprocessor substitutes these constants into display-driver register access code. At runtime, the control flow lives in the DCN 3.1.6 display resource, DMUB, MPC/MPCC, DPP, color-management, gamma, and perfmon code that writes or reads the registers.

The implied runtime pattern is:

1. Driver code selects a register address from the corresponding offset header.
2. It uses this header's `__SHIFT` and `_MASK` constants to pack, update, or decode fields in the register value.
3. Hardware state changes occur through memory-mapped register writes, not through any code in this header.

## State And Semantics

The chunk describes hardware register state rather than storing program state.

Important state surfaces:

- Color pipeline state in `CM3_CM_*`: blend gamma, HDR multiplier, dealpha, coefficient formats, shaper LUT/RAM layout, 3D LUT mode/data/read-write control, normalization, and output offsets.
- Memory power state in `CM3_CM_MEM_PWR_*` and `MPCC*_MPCC_MEM_PWR_CTRL`: force/disable controls and state bits for LUT or MPCC memories.
- DPP instance 3 state in `DPP_TOP3_*`: enable, mode, reset, CRC, and host readback fields.
- Performance monitor state in `DC_PERFMON14_*` and `DC_PERFMON15_*`: counter enable/clear/start mode, counter state, selected events, counter windows, and sampled values.
- MPC/MPCC state: composition routing, alpha/blend mode controls, gains, background color, CRC controls/results, pending/update-lock status, and DWB mux selection.
- MPCC output gamma state in `MPCC_OGAM0_*` and `MPCC_OGAM1_*`: LUT selection/index/data, RAM A/B region geometry, start/end points, offsets, and gamut-remap coefficient register layouts.

Most packed fields repeat a stable generated layout. Region pair registers generally use low-half fields for the even region and high-half fields for the odd region: LUT offset at shift `0x0` or `0x10`, segment count at `0xc` or `0x1c`, masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. Two-value coefficient registers often pack one 16-bit value at shift `0x0` and another at shift `0x10`.

## Dependencies

Visible and nearby dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`: supplies matching register-address macros. This chunk only supplies field encodings.
- Common AMD display register access macros and generated register lists that concatenate register and field names to find `__SHIFT` and `_MASK` definitions.
- DCN 3.1.6 users including `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`, both of which include this header.
- Hardware register documentation or generator input for DCN 3.1.6. The chunk itself does not explain legal values, timing requirements, or field side effects.
- Adjacent chunks of this same generated header for incomplete register groups at both boundaries and for the rest of `MPCC_OGAM1` gamut-remap fields.

## Risks And Edge Cases

- This file is generated-style hardware ABI data. A wrong shift or mask compiles cleanly but can program the wrong hardware bits.
- The chunk begins in the middle of `CM3_CM_BLNDGAM_RAMB_REGION_4_5`; line 22458 is only the `REGION5_NUM_SEGMENTS_MASK`. The associated comment, other fields, and masks are before the requested range.
- The chunk ends on the `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE` comment. Its actual shift and mask definitions are outside the range, so this chunk alone cannot describe that register's field layout.
- Repeated RAM region definitions are easy to mechanically misalign. Region numbers in the register name and field name must stay paired, especially for even/odd packed region registers.
- Several controls expose `*_CURRENT`, status, pending, or power-state fields. Read/write direction and hardware latching behavior are not visible from the masks alone.
- Fields using broad masks such as `0xFFFFFFFFL`, high-bit masks, or signed-looking coefficient fields depend on caller-side type handling. The `L` suffix and target word width should be preserved.

## Unresolved Cross-Chunk References

- The start of `CM3_CM_BLNDGAM_RAMB_REGION_4_5` is before line 22458 and is needed for a complete description of that register.
- Earlier chunks contain the rest of the `CM3_CM_BLNDGAM` control, LUT, RAM A, and early RAM B groups that establish the full blend-gamma programming sequence.
- Lines after 24963 contain the shift/mask macros for `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE` and the remaining `MPCC_OGAM1_MPC_GAMUT_REMAP_*` coefficient fields.
- The paired offset header is required to map these field names to actual register addresses and base indexes.
- Runtime semantics, legal programming order, locking requirements, and side effects are in display driver code and hardware documentation outside this header chunk.


### chunk_f26766729287_0011 lines 24964-27475

# Chunk Research: chunk_f26766729287_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 24964-27475

## Scope

This chunk is a generated AMD DCN 3.1.6 register field header segment. It exports C preprocessor constants for register field bit shifts and masks. There are no functions, structs, runtime branches, loops, or direct hardware accesses in this slice; the functional API is the set of macro names consumed by display driver register helpers.

The chunk starts at the full `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE` definition and the tail of the `MPCC_OGAM1` gamut remap matrix group. It ends inside the beginning of `ABM0_BL1_PWM_GRP2_REG_LOCK`, where only the first shift macro is included at line 27475 and the rest of that register continues after the chunk.

## API Surface

The exported naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible macro groups:

- `MPCC_OGAM1_*`: final gamut remap mode and A/B remap coefficient matrix fields for OGAM instance 1.
- `MPCC_OGAM2_*`: complete MPCC output gamma block for instance 2, including OGAM control, LUT index/data/control, RAM A/B piecewise-linear region programming, and gamut remap controls/matrices.
- `MPCC_OGAM3_*`: same MPCC output gamma and gamut remap field set for instance 3.
- `MPC_OUT0_*` through `MPC_OUT3_*`: MPC output mux, denormalization, clamp, and output color-space-conversion fields for four output pipes.
- `MPC_OCSC_TEST_DEBUG_*`: output CSC debug index and data selector fields.
- `MPC_RMU_CONTROL` and `MPC_RMU_MEM_PWR_CTRL`: remap unit routing/status and memory power fields.
- `MPC_RMU0_*` and `MPC_RMU1_*`: two RMU instances, each with shaper control, shaper LUT, shaper RAM A/B region definitions, 3D LUT mode/index/data/read-write controls, and output normalization/offset/scale fields.
- `ABM0_BL1_PWM_*`: initial adaptive backlight/PWM fields for ambient/user/target/current/final/minimum levels, ABM control, update sample rate, and the first field of group-2 register locking.

These macros are paired with register address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; for example, this chunk's `MPCC_OGAM2_MPCC_OGAM_CONTROL`, `MPC_RMU0_3DLUT_MODE`, and `ABM0_BL1_PWM_ABM_CNTL` fields correspond to `regMPCC_OGAM2_MPCC_OGAM_CONTROL`, `regMPC_RMU0_3DLUT_MODE`, and `regABM0_BL1_PWM_ABM_CNTL` in the offset header.

## Control Flow

There is no software control flow in the chunk. The implied hardware programming flow is:

1. Program MPCC OGAM LUT and PWL region controls for output gamma on MPCC instances 2 and 3, selecting RAM A or RAM B and writing indexed LUT values.
2. Program MPCC gamut remap format, mode, current-mode readback/status, and 3x4 A/B matrix coefficients.
3. Select MPC output mux sources for outputs 0-3, configure rate/flow-control fields, and apply denormalization clamps.
4. Program output CSC coefficient format and A/B coefficient matrices for MPC outputs 0-3.
5. Configure RMU mux routing and memory power behavior, then program RMU shaper LUTs, shaper region layouts, 3D LUT tables, and output normalization/scale/offset for RMU instances 0 and 1.
6. Program ABM/PWM backlight levels and automatic update behavior for ABM0 backlight channel 1.

Callers are expected to compose register values by shifting source values with `__SHIFT`, masking with the matching `_MASK`, and writing through AMDGPU/DCN register access helpers.

## State Represented

The MPCC OGAM state includes mode/select bits, PWL disable, current mode/select status bits, indexed LUT access, color-channel write masks, RAM host selection, RAM A/B start/end/base/slope/offset values, 34 PWL expansion region descriptors per RAM, coefficient format, gamut remap mode/current status, and two banks of gamut remap matrix coefficients.

The MPC output CSC state includes output mux selection, rate-control overflow/error-ack/disable bits, flow-control mode/count, denorm clamp min/max values, denorm mode, shared CSC coefficient format, CSC mode/current status per output, and A/B color-conversion matrix coefficients for outputs 0 through 3.

The RMU state includes RMU0/RMU1 mux selection and status, memory power force/disable/state/low-power fields, shaper bypass mode and current status, per-channel shaper offset/scale fields, shaper LUT index/data/write masks, RAM A/B shaper region start/end descriptors, 34 PWL expansion regions per RAM, 3D LUT mode/size/current status, 3D LUT indexed data in 16-bit pair or 30-bit format, RAM select/read select/write-enable controls, and 3D LUT output normalization plus per-channel offset/scale.

The ABM0 PWM state includes 17-bit ambient, user, target, current, final duty, and minimum duty values; enable bits for ABM, ambient-level use, automatic current-level update, automatic final-duty calculation; a 16-bit update step size; sample-rate counter controls and frame-count fields; an `ABM1_HGLS_REG_LOCK` bit inside the BL1 update sample-rate register; and the start of group-2 lock/update fields.

## Dependencies

This file is a low-level generated register field dependency for AMDGPU DCN 3.1.6 display code. It depends on the corresponding offset header for register addresses and base indices. Driver code depends on exact macro spelling and bit layout stability; higher-level register tables usually combine the offset macros with these shift/mask macros.

The chunk also depends on adjacent chunks for complete context:

- Prior lines define the preceding `MPCC_OGAM1` OGAM RAMB region and gamut-remap coefficient format before this chunk starts at `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE`.
- Later lines complete `ABM0_BL1_PWM_GRP2_REG_LOCK`, including update-pending, frame-start update, display select, readback, ignore-master-lock, and matching mask definitions.

## Risks

- Hardware ABI sensitivity: a wrong mask or shift silently targets the wrong bitfield and can corrupt color processing, mux routing, LUT contents, memory power state, or backlight behavior.
- Repetition risk: `MPCC_OGAM2` and `MPCC_OGAM3`, `MPC_OUT0`-`MPC_OUT3`, and `MPC_RMU0`/`MPC_RMU1` are near-copy register families. Manual edits are vulnerable to wrong instance prefixes or mismatched field names.
- Banked RAM sequencing: OGAM and RMU shaper blocks expose RAM A/B, host selection, LUT indexes, write masks, and current-mode/status bits. Correct sequencing and double-buffer selection are not encoded by the macros.
- Field width constraints: many values are narrow packed fields, such as 9-bit LUT indexes, 18/19-bit PWL start/base/slope/offset values, 12-bit denorm clamp values, 16-bit matrix coefficients, 11-bit 3D LUT indexes, 30-bit LUT data, and 17-bit PWM levels. Callers must validate or clamp source values before packing.
- Control/status ambiguity: fields named `CURRENT`, `STATUS`, `UPDATE_PENDING`, error/ack, and memory power state likely have readback or special write semantics, but this generated header does not document access rules.
- Boundary incompleteness: the final `ABM0_BL1_PWM_GRP2_REG_LOCK` definition is incomplete in this chunk.

## Unresolved Cross-Chunk References

- The surrounding `MPCC_OGAM1` section begins before line 24964; earlier chunks are needed for the complete OGAM1 RAM/LUT register set.
- The `ABM0_BL1_PWM_GRP2_REG_LOCK` masks and remaining fields continue after line 27475.
- Register offsets are unresolved in this file and must be read from `dcn_3_1_6_offset.h`.
- Reset values, legal enum meanings, write ordering, latch/update timing, and read/write/clear semantics are not visible here; they require AMD display driver code or hardware documentation.


### chunk_9dece9f82e2e_0012 lines 27476-30074

# Chunk Research: chunk_9dece9f82e2e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 27476-30074

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants only: every visible API item is a `#define` for a hardware register field's bit shift or bit mask. There are no functions, structs, enums, inline helpers, includes, or executable statements in the requested range.

The range starts inside the `ABM0_BL1_PWM_GRP2_REG_LOCK` register field list, after its comment and first `BL1_PWM_GRP2_REG_LOCK__SHIFT` macro. It then covers the rest of the ABM0 backlight/adaptive-backlight field definitions visible in this file slice, complete ABM1, ABM2, and ABM3 address blocks, four OPP output-pipe instance families, DSC remap controls, OPP top/perfmon fields, and ODM0-ODM2 plus the beginning of ODM3. The requested line range ends cleanly after `ODM3_OPTC_WIDTH_CONTROL`; the next `ODM3_OPTC_INPUT_CLOCK_CONTROL` register block is outside this chunk.

## APIs And Data Defined

- The public surface is 2,105 `#define` directives: 1,052 `__SHIFT` constants and 1,053 `_MASK` constants. The one extra mask is caused by the chunk starting after one shift macro from `ABM0_BL1_PWM_GRP2_REG_LOCK`.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values define the bit position of a field within a 32-bit hardware register. `_MASK` values define the field's 32-bit bitmask, generally with an `L` suffix.
- Register comments and `// addressBlock:` markers group the macros by generated IP/address block. The visible address blocks start at `dce_dc_opp_abm1_dispdec` on line 27748 because this chunk begins in the previous ABM0 block.

Major visible register families include:

- ABM/backlight and adaptive backlight: `ABM0` tail fields and complete `ABM1`, `ABM2`, and `ABM3` blocks. These define PWM ambient/user/target/current/final/minimum duty-cycle fields, ABM enable and automatic update controls, BL update sample rates, double-buffer/lock fields, IPS color-space coefficient selection, ACE slopes/offsets/thresholds, luma statistics, histogram controls, sample-rate controls, histogram bin shift indexes, 24 histogram result registers, and BL master locks.
- DPG test pattern generation for instances 0-3: enable/mode/dynamic-range/bit-depth/resolution controls, ramp offsets and increments, active dimensions, two-color component values, segment offsets, and double-buffer pending status.
- FMT output formatter instances 0-3: clamp lower/upper values for RGB components, dynamic expansion, pixel encoding/subsampling, bit-depth truncation, spatial and temporal dithering, random seeds, clamp color format, side-by-side stereo active width, 4:2:0 memory power controls, and 4:2:2 extra-pixel controls.
- OPP buffer and pipe instances 0-3: active width, display segmentation, overlap, pixel repetition, double-buffer pending status, 3D dummy/spacing parameters, padded pixels, pipe clock enable/status, and digital bypass.
- OPP pipe CRC instances 0-3: CRC enable/continuous/stereo/interlace/pixel/source/one-shot control fields, CRC mask, and A/R/G/B/C result fields.
- DSCRM instances 0-2: DSC forward enable, DSC OPP pipe source, and forward-enable status fields.
- OPP top and performance monitor: OPP clock gating/status, OPP ABM clock enable, and `DC_PERFMON16` counter/perfmon selection, state, mode, event-select, window, accumulator/current-value, and high/low result fields.
- ODM input instances 0-3: soft reset, underflow interrupt/status/clear/current fields, double-buffer pending, input/output segment counts, per-segment source selection, data format/DSC mode, DSC bytes per pixel, and segment/slice width. ODM3 continues beyond the chunk.

## Control Flow

There is no runtime control flow in this chunk. Control flow enters these constants only through macro expansion in DCN display code:

1. A DCN 3.1.6 consumer includes `dcn_3_1_6_offset.h` and this matching `dcn_3_1_6_sh_mask.h`.
2. Register-list macros paste register and field tokens into generated names such as `REG__FIELD_MASK` and `REG__FIELD__SHIFT`.
3. Helper macros such as `FD_MASK`, `FD_SHIFT`, `FD`, `REG_SET`, and `REG_UPDATE` use the constants to pack, update, or extract fields in MMIO register values.
4. Runtime display code then writes or reads hardware registers using addresses from the offset header and field layouts from this mask header.

Bad values in this chunk therefore change runtime behavior indirectly. A wrong shift or mask can make later code set the wrong bitfield while still compiling cleanly.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe hardware state layout for adaptive backlight/PWM, histogram and luma statistics, output formatting, dithering, pipe buffers, pipe CRC, DSC forwarding, OPP clocks, performance counters, and ODM input routing.
- Many fields represent hardware synchronization or status state, including `*_REG_LOCK`, `*_REG_UPDATE_PENDING`, `*_UPDATE_AT_FRAME_START`, `*_READBACK_DB_REG_VALUE_EN`, `*_DOUBLE_BUFFER_PENDING`, missed-frame status/clear bits, underflow status/clear/current bits, and clock-on status bits.
- Some fields are writable controls, some are readback/status fields, and some are write-one-to-clear style status clears. The header does not encode access direction; consumers must know the register semantics.
- Instance prefixes are part of the state contract. The same field name under `FMT0` versus `FMT3`, `OPP_PIPE_CRC0` versus `OPP_PIPE_CRC3`, or `ODM0` versus `ODM3` targets a different hardware instance.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and builds DMUB register tables. It uses `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` through `DMUB_SF` to initialize per-field mask and shift arrays.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header with `dcn_3_1_6_offset.h`, `reg_helper.h`, and many DC block headers for DCN 3.1.6 resource setup.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk supplies bitfield layouts, not register addresses.
- Token-pasting helpers in the AMD display stack depend on exact macro spelling. Examples visible in consumers include `REG_OFFSET_EXP(reg_name)`, `FD_MASK`, `FD_SHIFT`, and field-token based `FD(reg__field)` usage.
- Shared DC block code for ABM, formatter, OPP, DSC, CRC, perfmon, and ODM uses similarly named register/field lists across ASIC generations; this file is the DCN 3.1.6-specific field-layout contract.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can redirect writes to adjacent control/status fields and cause display corruption, backlight errors, missed updates, incorrect CRCs, underflow reporting problems, or invalid ODM routing.
- Each field normally needs both a `__SHIFT` and `_MASK` macro. This chunk intentionally appears unbalanced because it starts at line 27476 after `ABM0_BL1_PWM_GRP2_REG_LOCK__BL1_PWM_GRP2_REG_LOCK__SHIFT` on line 27475.
- Repeated instance blocks must remain structurally aligned. ABM1-3, FMT0-3, OPPBUF0-3, OPP_PIPE0-3, OPP_PIPE_CRC0-3, and ODM0-3 expose repeated layouts where a copied field under the wrong instance prefix can compile but program the wrong hardware unit.
- Lock, pending, readback, and update-at-frame-start fields are especially sensitive because they coordinate double-buffered register updates. Incorrect masks can leave updates pending, force immediate updates, or read stale shadow state.
- Status clear fields such as missed-frame clears, underflow clears, and perfmon resets should not be treated like ordinary persistent configuration bits by consumers.
- This is a generated header. Manual edits are high risk unless they are backed by the ASIC register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- The preceding chunk contains the `ABM0_BL1_PWM_GRP2_REG_LOCK` comment and first shift macro, plus the beginning of the ABM0 address block.
- The following chunk contains the remainder of `dce_dc_optc_odm3_dispdec`, starting with `ODM3_OPTC_INPUT_CLOCK_CONTROL`, then later register blocks and the file's eventual closing guard.
- Field access direction, reset values, and side effects are not represented in this header and require hardware documentation or consuming driver code.
- Absolute register addresses require `dcn_3_1_6_offset.h` and the DCN base segment macros used by each consumer.
- The generator or source register database for DCN 3.1.6 is outside this chunk, so generated ordering, omissions, aliases, and naming exceptions cannot be independently justified here.


### chunk_7349bd996a48_0013 lines 30075-32549

# Chunk Research: chunk_7349bd996a48_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 30075-32549

## Scope

This chunk is part of a generated AMD DCN 3.1.6 ASIC register shift/mask header. It contains no functions, structs, runtime branches, or data objects. Its API surface is the preprocessor macro namespace used by AMD display driver code to compose, extract, and test hardware register bitfields.

The visible range starts with the tail of the `ODM3_OPTC_*` input block, then covers:

- The full `dce_dc_optc_otg0_dispdec` block from `OTG0_OTG_H_TOTAL` through `OTG0_OTG_SPARE_REGISTER`.
- The full `dce_dc_optc_otg1_dispdec` block from `OTG1_OTG_H_TOTAL` through `OTG1_OTG_SPARE_REGISTER`.
- Most of the `dce_dc_optc_otg2_dispdec` block from `OTG2_OTG_H_TOTAL` through `OTG2_OTG_SPARE_REGISTER`.
- The beginning of `dce_dc_optc_otg3_dispdec`, stopping inside `OTG3_OTG_H_SYNC_A_CNTL` after the `OTG_H_SYNC_A_POL` shift definition.

## APIs And Macro Contract

Each register field is exposed as paired macros with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The `_SHIFT` value gives the bit offset of a field within the register. The `_MASK` value gives the already-positioned bit mask, usually with an `L` suffix. Consumers normally combine these with register access helpers elsewhere in the AMDGPU/DC display stack, for example by shifting a field value and masking it before a write, or by masking and shifting a readback value.

The small ODM tail defines:

- `ODM3_OPTC_INPUT_CLOCK_CONTROL` fields for input clock gate disable, enable, and clock-on status.
- `ODM3_OPTC_MEMORY_CONFIG` fields for memory selection and memory selection status.
- `ODM3_OPTC_INPUT_SPARE_REGISTER` as a full 32-bit spare field.

The OTG blocks define a repeated timing-generator contract for multiple display pipes. The visible `OTG0`, `OTG1`, and `OTG2` blocks are structurally equivalent, with the pipe number embedded in every macro name. The start of `OTG3` indicates the same repetition continues into the next chunk.

Major register families in each complete OTG block include:

- Horizontal and vertical timing: `H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `H_SYNC_A_CNTL`, `H_TIMING_CNTL`, `V_TOTAL`, `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `V_BLANK_START_END`, `V_SYNC_A`, and `V_SYNC_A_CNTL`.
- Dynamic refresh and vtotal events: `V_TOTAL_INT_STATUS`, `DRR_TIMING_INT_STATUS`, `DRR_V_TOTAL_REACH_RANGE`, `DRR_V_TOTAL_CHANGE`, `DRR_TRIGGER_WINDOW`, and `DRR_CONTROL`.
- Trigger and flow control: `TRIGA_CNTL`, `TRIGA_MANUAL_TRIG`, `TRIGB_CNTL`, `TRIGB_MANUAL_TRIG`, `FORCE_COUNT_NOW_CNTL`, `FLOW_CONTROL`, `TRIG_MANUAL_CONTROL`, and `MANUAL_FLOW_CONTROL`.
- Main OTG enable/status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_CLOCK_CONTROL`, `OTG_STATUS`, `STATUS_POSITION`, `NOM_VERT_POSITION`, `STATUS_FRAME_COUNT`, `STATUS_VF_COUNT`, `STATUS_HV_COUNT`, `COUNT_CONTROL`, and `COUNT_RESET`.
- Interlace, stereo, and 3D state: `INTERLACE_CONTROL`, `INTERLACE_STATUS`, `STEREO_FORCE_NEXT_EYE`, `STEREO_STATUS`, `STEREO_CONTROL`, and `3D_STRUCTURE_CONTROL`.
- Snapshot and interrupt handling: `SNAPSHOT_STATUS`, `SNAPSHOT_CONTROL`, `SNAPSHOT_POSITION`, `SNAPSHOT_FRAME`, `INTERRUPT_CONTROL`, and vertical interrupt position/control registers 0, 1, and 2.
- CRC capture and readback: `CRC_CNTL`, `CRC_CNTL2`, CRC0/CRC1 window A/B X/Y controls, CRC0-CRC3 data registers, and CRC signature masks.
- Global synchronization and update locking: `VSTARTUP_PARAM`, `VUPDATE_PARAM`, `VREADY_PARAM`, `GLOBAL_SYNC_STATUS`, `MASTER_UPDATE_LOCK`, `GSL_CONTROL`, `GSL_WINDOW_X`, `GSL_WINDOW_Y`, `VUPDATE_KEEPOUT`, and `GLOBAL_CONTROL0` through `GLOBAL_CONTROL4`.
- Display compression and pending update status: `DSC_START_POSITION`, `PIPE_UPDATE_STATUS`, and `REQUEST_CONTROL`.
- Catch-all/debug storage: `SPARE_REGISTER`.

## Control Flow

There is no executable control flow in this chunk. The only sequencing is textual and generated:

1. Finish the `ODM3_OPTC_*` input register masks.
2. Emit one address block comment for OTG0 and all field macros for that OTG instance.
3. Repeat the same logical register layout for OTG1.
4. Repeat the same logical register layout for OTG2.
5. Begin the same logical register layout for OTG3, but stop before that instance is complete.

Downstream control flow is indirect. Driver source that programs an OTG pipe will select a pipe-specific macro set, compute field values from these masks and shifts, then perform register reads/writes through AMD display register helpers. This header does not perform those reads/writes itself.

## State Represented

The macros describe hardware state fields rather than C state. Important state categories visible in this range are:

- Timing geometry: total, blanking, sync start/end, vstartup, vupdate, vready, horizontal division, and DSC start position fields.
- Enable and liveness state: `OTG_MASTER_EN`, current master-enable state, clock enable/gate/reset/on/busy fields, and output mux fields.
- Event and interrupt state: event occurred, interrupt status, clear/ack/mask/type fields for vtotal-min events, nominal vsync, force-vsync-next-line, snapshot, trigger, GSL vsync gap, VSTARTUP/VUPDATE/VREADY, and DRR timing events.
- Pending update state: double-buffer update pending bits for timing, DRR, 3D, vstartup, DSC position, plus pipe update pending bits for flips, DC register updates, cursor updates, and vupdate keepout.
- Synchronization/update-lock state: master update lock, update lock status, GSL enable/master mode/check/force delay, global update lock enable, vupdate keepout, and update selection fields.
- Display readback/diagnostic state: pixel data readback, current counters, frame counters, CRC windows, CRC data, CRC signature masks, static-screen state, and spare registers.
- Stereo/interlace/3D state: field selection, field polarity, stereo enable, current eye, stereo sync output, 3D structure enable, and frame count reset/pending state.

Field widths are implied by the masks. Common widths include 1-bit booleans, 2-bit/3-bit selectors, 10-bit or 15-bit timing coordinates, 16-bit packed halves, 24-bit frame counts, 31-bit counters, and full 32-bit spare/DTO fields.

## Dependencies

This chunk depends on the surrounding generated register ecosystem:

- Address definitions for the corresponding `OTGx_*` and `ODM3_*` registers are expected in related `dcn_3_1_6` offset/header files. This file only supplies shifts and masks, not register addresses.
- Call sites are expected to use AMD DC register access helpers/macros that know how to combine `__SHIFT` and `_MASK` definitions with typed register names.
- The repeated `OTG0`, `OTG1`, `OTG2`, and `OTG3` naming implies an external pipe-selection layer that maps logical timing generators to hardware instances.
- Hardware semantics for each field come from the DCN 3.1.6 register specification; this chunk encodes only bit layout, not legal values, reset values, ordering constraints, or side effects.

## Risks And Invariants

The main correctness risk is silent register corruption from an incorrect shift/mask pair. Because these macros are compile-time constants and usually feed low-level register writes, a one-bit error can affect display timing, interrupts, update locks, CRC capture, or clock/reset behavior without producing a compiler error.

Important invariants visible in this range:

- Every field should have a matching shift and mask macro. Some simple one-field registers have only one pair, while multi-field registers have one pair per field.
- For packed start/end registers, the low field typically starts at bit 0 and the high field at bit 16, with masks such as `0x00007FFF` and `0x7FFF0000`.
- Repeated OTG instances should remain bit-for-bit equivalent unless the hardware intentionally differs by pipe. In this chunk, OTG0, OTG1, and OTG2 largely share the same field layout.
- Status/clear/ack/mask fields are closely named; mistakes such as using a clear mask where an interrupt mask is required would be semantically valid C but wrong for hardware behavior.
- Many top-bit fields use masks such as `0x80000000L`. Code that treats these as signed `long` on 32-bit builds could be sensitive if not routed through the driver's normal unsigned register helpers.
- Names with embedded `MASK` in the field name, such as `OTG_SET_V_TOTAL_MIN_MASK`, produce macro names ending in `_MASK_MASK`. These are intentional generated names but easy to misread in manual audits.

## Unresolved Cross-Chunk References

- The chunk begins mid-file after earlier ODM/OPTC material. The source of the `ODM3` block and any preceding `ODM0`-`ODM2` definitions are outside this range.
- Register address macros for all fields are outside this chunk and must be correlated with companion offset headers or earlier/later sections of this generated header set.
- The `OTG3` block is only partially visible. Its `H_SYNC_A_CNTL` mask definitions and all later OTG3 registers continue in the next chunk.
- Later chunks likely continue the same repetition for additional OTG instances or related DCN blocks; whole-file research should verify that all repeated instances have complete and expected field parity.
- The actual driver call sites that consume these masks are outside this header. Confirming semantic use requires cross-referencing AMD display code that programs OTG timing, global sync lock, DRR, CRC, interrupts, and DSC start positioning.


### chunk_a355dcdbd454_0014 lines 32550-34977

# Chunk Research: chunk_a355dcdbd454_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 32550-34977

## Scope

This chunk is a generated AMD DCN 3.1.6 register field-mask header slice. It contains preprocessor constants only: 2,163 `#define` entries in the requested range, split into 1,091 `__SHIFT` constants and 1,072 `_MASK` constants. There are no C functions, structs, enums, variables, or executable statements.

The chunk starts mid-register at the tail of `OTG3_OTG_H_SYNC_A_CNTL`, covers the remaining `OTG3` timing-generator fields, then moves through OPTC misc, DC perfmon instance 17, HPD0-HPD4, DP0, and the beginning of DIG0/HDMI field definitions. It ends mid-register in `DIG0_HDMI_GENERIC_PACKET_CONTROL5`.

## APIs And Exported Macro Surface

The API surface is the macro namespace used by DCN 3.1.6 display code after including this file with `dcn_3_1_6_offset.h`. Each register field is represented by generated constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

Major exported groups in this chunk are:

- `OTG3_*` timing-generator fields for vertical totals, sync and blank positions, triggers, force-count, flow control, stereo/interlace, status counters, snapshots, interrupts, update locks, vertical interrupts, CRC windows/results, static-screen detection, 3D structure, global sync/update, DRR, DSC start position, pipe update status, and spare register.
- Shared OPTC misc fields for `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON17_*` fields for performance counter control, counter state, perfmon state, interrupt/ack status, and value readback.
- `HPD0_*` through `HPD4_*` hot-plug-detect fields for interrupt status/control, connection timers, fast training delay enables, and toggle filtering.
- `DP0_*` DisplayPort fields for link/video stream state, pixel format, MSA metadata, DPHY training/scrambling/CRC/FEC, secondary-data packet control, MST/MSE allocation/status, MSO/DSC, metadata transmission, ALPM, GSP8-GSP11, and double-buffer state.
- `DIG0_*` digital frontend, output CRC/test-pattern/FIFO, HDMI metadata/control/status/audio/ACR/VBI/infoframe, generic packet send/continuous/line-reference/update-lock, and immediate-send fields through generic packet 4 pending masks.

These macros are normally consumed through helper macros such as `REG()`, `FD_MASK()`, `FD_SHIFT()`, `SF()`, and register/field table initializers rather than by spelling every generated constant directly.

## Control Flow

There is no runtime control flow inside this chunk. Its effective behavior is compile-time macro expansion:

1. DCN316 implementation files include `dcn_3_1_6_offset.h` for register addresses and this header for bit layouts.
2. Register-list and field-list macros concatenate symbolic register and field names.
3. The preprocessor resolves those names to the `__SHIFT` and `_MASK` constants in this file.
4. Runtime MMIO helpers use the resulting constants to read, write, mask, shift, poll, or acknowledge hardware register fields.

The runtime operations enabled by these fields include timing-generator programming, vblank/vline interrupt control, CRC capture, hotplug detection, DisplayPort link and secondary packet programming, MST/MSO allocation, DSC metadata setup, and HDMI packet transmission. This chunk supplies only bit encodings; policy and sequencing live in the display driver sources.

## State Represented

The constants describe hardware state rather than software-owned state. Notable state families are:

- OTG timing and synchronization: vertical total/min/max/mid, blank and sync coordinates, master enable, interlace/stereo state, update locks, global swap lock windows, master update lock, vstartup/vupdate/vready status, DRR events, and DSC start coordinates.
- OTG events and diagnostics: TRIGA/TRIGB occurrence/clear bits, force-count-now state, nominal-vsync and vertical interrupt status, snapshot state, CRC enable/mode/window/data fields, static-screen state, and pipe-update pending flags.
- OPTC and ODM state: DWB/GSL source selection, test clock and clock gate controls, ODM memory power force/disable modes, and memory slice power status.
- Perfmon state: event select, counted value type, increment/run modes, active/off/int bits, eight packed counter states, counter-off interrupt ack/status, run-enable start/stop selectors, and low/high value readbacks.
- HPD state: raw and delayed sense, HPD/RX interrupt status and ack bits, polarity/enable bits, connection and RX timers, fast-train delays, AUX transmit enable, and connect/disconnect filter delays for HPD instances 0-4.
- DP0 link/video state: link training complete/status, embedded-panel mode, pixel encoding/depth/combine, stream enable/deferred disable/status, FIFO overflow and TU overflow, M/N generation, link framing, DPHY FEC/scrambler/training/CRC/PRBS/test symbols, audio N/M values, timestamp/packet counters, MST slot allocation, MSA timing, MSO stream controls, DSC mode/slice width, ALPM, and secondary-data/GSP controls.
- DIG0/HDMI state: frontend enable/depth/sync path, output CRC controls/results, generated test/random patterns, FIFO level/overflow, HDMI metadata and packet controls, audio/ACR/VBI/infoframe sending, and generic packet transmission state.

## Dependencies

This chunk depends on the broader generated header contract:

- The file-level include guard `_dcn_3_1_6_SH_MASK_HEADER` is declared near the top of the file outside this chunk.
- Matching register offsets and base-index macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; masks in this chunk are useful only when paired with those offsets.
- Direct include sites visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`.
- `dmub_dcn316.c` builds `dmub_srv_dcn316_regs` by expanding DCN31 register and field lists through `FD_MASK()` and `FD_SHIFT()`, so generated macro names must remain stable even when usage is hidden behind token concatenation.
- DCN resource construction, stream encoder creation, GPIO/HPD handling, IRQ helpers, and DP/HDMI encoder code in other files rely on the symbolic register model provided by this header plus shared DCN register helpers.

## Risks And Edge Cases

The main risk is silent register-definition drift. A wrong shift or mask can compile cleanly while programming the wrong hardware bit. This is especially risky for status/ack/clear fields such as `*_ACK`, `*_CLEAR`, `*_INT_STATUS`, `*_OCCURRED`, and `*_PENDING`, where access semantics are not encoded in the macro name alone.

The chunk contains highly repetitive generated sections. HPD0-HPD4 share almost identical layouts, and DP secondary packet/GSP controls pack repeated per-packet fields into adjacent bit groups. Copy-generation errors can be hard to distinguish from intentional hardware differences.

Several macro names intentionally contain repeated words because the field name itself ends in `MASK`, for example `PERFCOUNTER_OFF_MASK_MASK` or `DP_SEC_GSP*_SEND_PENDING_MASK`. Consumers must use the exact generated identifiers.

Some fields are packed to the top bit or full register width, such as `0x80000000L` or `0xFFFFFFFFL`. Callers must use unsigned-width-safe operations when composing values; this header does not provide type wrappers.

## Unresolved Cross-Chunk References

The previous chunk contains the beginning of `OTG3_OTG_H_SYNC_A_CNTL`; this chunk starts only with `OTG_COMP_SYNC_A_EN`, `OTG_H_SYNC_A_CUTOFF`, and the masks for that register. A whole-register summary must merge the prior chunk's fields with these tail definitions.

The next chunk continues `DIG0_HDMI_GENERIC_PACKET_CONTROL5` with immediate-send masks for HDMI generic packets 5-14, then proceeds into additional HDMI generic packet line/control registers. This chunk should not be treated as a complete HDMI generic-packet surface by itself.

The file has 26 chunks for `dcn_3_1_6_sh_mask.h`; this is chunk 14. Whole-file interpretation needs earlier audio, HUBP/DPP/OPP, OTG0-OTG2, and earlier OTG3 definitions plus later DIG/PHY/AUX and subsequent register blocks.

Field-level runtime consumers are partly obscured by generated macro tables and token concatenation. A complete usage map requires analyzing the matching offset header, DCN316 resource tables, common DCN encoder/OTG/HPD helpers, and DMUB DCN31 field lists outside this chunk.


### chunk_a3e0b94085d8_0015 lines 34978-37387

# Chunk Research: chunk_a3e0b94085d8_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 34978-37387

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks in AMD display output blocks. The range is data-only: there are no functions, structs, enums, inline helpers, branches, loops, or runtime statements.

The chunk begins inside `DIG0_HDMI_GENERIC_PACKET_CONTROL5`, after the corresponding `__SHIFT` constants and the first generic packet mask pairs were already defined in the previous chunk. It then covers the end of the DIG0 HDMI generic packet controls, DIG0 HDMI/AFMT/DIG backend/TMDS fields, a complete `DP1` DisplayPort register-field span, the opening DIG1 frontend/HDMI/TMDS span, and most of the `DP2` DisplayPort span. The requested range ends immediately after two `DP2_DP_DB_CNTL` shift macros, before the rest of that register's shifts and masks.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,168 visible `#define` lines.
- Shift constants encode the bit offset of a field inside a 32-bit register, for example `DP1_DP_LINK_CNTL__DP_LINK_TRAINING_COMPLETE__SHIFT`.
- Mask constants encode the field's bit mask, for example `DP1_DP_LINK_CNTL__DP_LINK_TRAINING_COMPLETE_MASK`.
- Consumers combine a shift and mask with register offsets from the matching `*_offset.h` headers and MMIO helpers to read, write, or update hardware fields.

Major visible register families include:

- DIG0 HDMI generic packet, guard-band, ACR, double-buffer, backend enable, audio formatter, and TMDS fields.
- DIG0 TMDS control-character, sync-character, DC-balancer, and control-bit generator fields.
- DP1 link, pixel format, MSA, video stream, DPHY, training, CRC, secondary packet, MST/MSE/MSO, DSC, ALPM, GSP8-GSP11, metadata, and double-buffer fields.
- DIG1 frontend, output CRC, test/random pattern, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet fields, backend enable, audio formatter, and TMDS fields.
- DP2 link, pixel format, MSA, video stream, DPHY, training, CRC, secondary packet, MST/MSE/MSO, DSC, and the beginning of double-buffer fields.

The `DP1` and `DP2` groups are largely repeated instance-specific APIs. Their field names and masks are intentionally parallel so shared DisplayPort code can use instance-specific register lists while preserving common field semantics.

## Control Flow

There is no runtime control flow in this chunk. The generated macros affect control flow only indirectly through register programming code that includes this header.

Typical consumer flow:

1. A DCN 3.1.6 display source includes this shift/mask header and a matching register-offset header.
2. Register-table macros select an instance-specific register name such as `DP1_DP_SEC_CNTL` or `DIG1_HDMI_CONTROL`.
3. Field-update helpers use token-pasted `__SHIFT` and `_MASK` constants to pack or extract the desired field value.
4. MMIO read/write helpers apply the updated register value to display hardware.

Incorrect constants in this chunk can redirect later field updates to the wrong bit positions. That can alter HDMI packet scheduling, audio clock recovery, DisplayPort link training, secondary-data-packet transmission, MST slot allocation, DSC setup, or double-buffer handoff behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe mutable hardware state owned by DIG, HDMI, TMDS, AFMT, and DisplayPort encoder blocks.
- HDMI-related state includes generic packet immediate-send bits, line scheduling, enable double-buffer pending bits, AVMUTE/default phase/packing phase fields, audio clock recovery `CTS`/`N` values, and HDMI DB pending/taken/lock/disable flags.
- TMDS-related state includes sync/control character patterns, DC-balancer settings, feedback delay/select fields, stereo sync selection, and generated control-bit timing.
- DP link and PHY state includes link training completion/patterns, lane and enhanced-frame controls, pixel encoding, colorimetry, DPHY lane symbols, 8b/10b, PRBS, scrambling, CRC enable/results, and fast-training fields.
- DP stream and packet state includes video timing, M/N values, VBID/MSA fields, secondary packet enable/send/pending/deadline flags, audio M/N values, timestamps, metadata, and GSP packet controls.
- MST/MSO/MSE state includes stream allocation-table entries, rate controls, timing, status readbacks, number of SST links, and per-secondary-packet enable fields.
- DB control state includes register double-buffer pending/taken/clear/lock/disable and vertical-update DB fields where complete definitions are visible.

## Dependencies

- This file depends on generated AMD ASIC register naming conventions. The `DIG0`, `DIG1`, `DP1`, and `DP2` prefixes are part of the macro API used by token-pasting register-table code.
- The matching offset header for this ASIC supplies register addresses; this chunk supplies only field positions and masks.
- Consumer code must use AMD display MMIO helpers and generated register lists to combine offsets, masks, shifts, and base addresses.
- Numeric field semantics are defined externally by the DCN 3.1.6 hardware register specification or generator input; this chunk only exposes the generated C constants.
- Adjacent instance blocks matter for validation: `DP1` and `DP2` should remain structurally aligned, and `DIG0`/`DIG1` HDMI/TMDS sections use repeated field layouts with instance-specific prefixes.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A single incorrect mask or shift can compile cleanly while causing MMIO updates to touch the wrong hardware field.
- Macro names are API contracts. Renaming, reordering suffixes, or changing instance prefixes can break token-pasting consumers even when values are unchanged.
- Many fields are paired as `__SHIFT` plus `_MASK`; checks must account for this requested chunk beginning and ending in the middle of register definitions.
- Wide fields must preserve their mask width, especially 16-bit line-number fields, 20-bit ACR fields, 13-bit DSC slice width fields, and packed MST/MSO nibble fields.
- Repeated DP1/DP2 blocks are expected but risky: copy/paste or generation errors may leave one instance with a mismatched field, mask, or prefix.
- Pending/taken/clear fields often have hardware side effects when written by consumers. The header does not encode read-only, write-one-to-clear, or timing semantics, so generated constants alone are insufficient for safe behavioral changes.
- Long hexadecimal constants carry an `L` suffix. Removing suffixes or changing literal formatting could affect compiler interpretation on some build paths, even though these are intended as 32-bit field masks.

## Unresolved Cross-Chunk References

- Lines before 34978 contain the `//DIG0_HDMI_GENERIC_PACKET_CONTROL5` section header, all `DIG0_HDMI_GENERIC_PACKET_CONTROL5__...__SHIFT` definitions, and mask definitions for generic packets 0-4. This chunk only contains masks for generic packets 5-14.
- Lines after 37387 contain the rest of `DP2_DP_DB_CNTL`: `DP_DB_TAKEN_CLR`, `DP_DB_LOCK`, `DP_DB_DISABLE`, `DP_VUPDATE_DB_*` shifts, and all masks for that register.
- The remainder of the DP2 block after `DP2_DP_DB_CNTL` is outside this chunk, including later VBID metadata and GSP/ALPM fields that likely mirror the later DP1 definitions.
- Register offsets, base indices, access helper macros, and actual call sites are outside this chunk, so absolute MMIO addresses and runtime programming order cannot be resolved here.
- The generator source or hardware register database is not visible in this line range; authoritative explanations for reserved gaps, field widths, and side-effect semantics remain external.


### chunk_93b4cc72f3d2_0016 lines 37388-39785

# Chunk Research: chunk_93b4cc72f3d2_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`, lines 37388-39785.

## Scope

This chunk is part of a generated AMD DCN 3.1.6 ASIC register shift/mask header. It contains preprocessor constants only: register field `__SHIFT` values and corresponding bit `MASK` values. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range begins in the middle of `DP2_DP_DB_CNTL`, continues through the tail of the DP2 block, complete `DIG2` HDMI/TMDS digital encoder masks, the full visible `DP3` DisplayPort block, complete `DIG3` HDMI/TMDS digital encoder masks, and the head of the `DP4` DisplayPort block. It ends in the middle of `DP4_DP_DPHY_SCRAM_CNTL`.

## API Surface

The exported API is a macro namespace consumed by AMDGPU Display Core register access code. Macro naming follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask within the 32-bit MMIO register.

Major register families visible in this chunk:

- `DP2_*` tail fields: double-buffer control status/clear bits, MSA/VBID override fields, secondary metadata packet scheduling, DSC bytes-per-pixel, ALPM sleep/standby control, GSP slots 8-11, and GSP enable double-buffer pending status.
- `DIG2_*`: digital front-end/back-end selection and enables, output CRC, test/random patterns, FIFO reset/status, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffer controls, ACR CTS/N values and readbacks, AFMT clock control, TMDS control-character and DC-balancer fields, DIG version, and force-disable.
- `DP3_*`: DisplayPort link, pixel format, stream enable/status, steer FIFO, MSA timing and VBID fields, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC fields, secondary-data controls, audio M/N fields, MST/MSE slot allocation, MSO controls, DSC control, metadata transmission, double-buffer control, ALPM, GSP slots 8-11, and GSP enable double-buffer status.
- `DIG3_*`: the same digital encoder, HDMI, AFMT, and TMDS macro surface as `DIG2_*`, mirrored for the DIG3 instance.
- `DP4_*` head fields: link status, pixel format, MSA colorimetry, lane config, stream control, FIFO overflow/status, video timing M/N fields, link framing, HBR2 eye pattern, interrupt control, DPHY control, training pattern selection, DPHY symbols, 8b10b control, PRBS control, and the first two scrambler-control shifts.

## Control Flow

There is no runtime control flow in this header fragment. The implied sequencing belongs to code that includes these macros and performs MMIO register access:

- Field writes are composed by shifting values by `*_SHIFT` and masking with `*_MASK`.
- Status paths poll fields such as `*_PENDING`, `*_TAKEN`, `*_STATUS`, `*_ACTIVE`, `*_RESULT_VALID`, `*_OVERFLOW_FLAG`, `*_DEADLINE_MISSED`, and `*_FEC_ACTIVE_STATUS`.
- Event or state transitions are acknowledged through fields ending in `*_ACK`, `*_CLR`, or clear-oriented names such as `DP_DB_TAKEN_CLR`.
- Double-buffered programming is visible in DP DB controls, HDMI DB controls, and GSP enable DB pending status.
- Packet transmission sequencing is represented by enable, send, send-in-idle, send-any-line, line-reference, line-number, pending, active, and missed-deadline fields for DP metadata/GSP and HDMI generic packets.

## State Model

The macros define bit-level views of hardware state in MMIO registers. Important state categories visible here include:

- DP stream/link state: link training completion/status, embedded panel mode, lane count, stream enable/deferred-disable/status, TU and steer FIFO overflow state, video M/N timing, VBID/MSA placement, and enhanced framing.
- DP DPHY state: FEC enable/ready/active status, scrambler selection and bypass, skew bypass, training pattern selection, 8b10b reset/disparity state, PRBS enable/selector/seed, CRC enable/results/MST phase status, fast-training timing/status, and lane symbol pattern fields.
- DP secondary packet state: SEC stream/source enablement, audio packet generation, timestamps, packet allocation, MST/MSE slot allocation and status, MSO enable timing, DSC enablement, metadata packet scheduling, and GSP 8-11 scheduling.
- DP low-power and double-buffer state: ALPM sleep/standby send and pending bits, immediate/line-number controls, link-training switch during video, DP DB pending/taken/lock/disable state, and GSP enable DB pending bits.
- HDMI/DIG state: DIG source selection, start/bypass/pixel selection, Dolby Vision status, symbol/TMDS clock state, output CRC, test patterns, FIFO min/max/error/reset, HDMI deep-color/control/status, metadata/audio/ACR/VBI/infoframe/generic-packet scheduling, and HDMI packet double-buffer state.
- TMDS state: control-character pattern values, feedback/sync selection, sync-character patterns, CTL bit values, DC balancer enable/test/inversion, sync DC-balance character, and per-control-lane generated data selection/delay/inversion/modulation/feedback/pattern output.

## Dependencies

This file provides field encodings only. Correct use depends on matching DCN 3.1.6 register address definitions from the same generated ASIC register family and on AMDGPU display register helper code that combines addresses, shifts, and masks for reads and writes.

Likely consumers are DCN display link encoder, stream encoder, HDMI/DP packet, audio formatter, MST/MSE, DSC, ALPM, CRC/test-pattern, and diagnostics code. The repeated `DIG2`/`DIG3` and `DP2`/`DP3`/`DP4` macro patterns imply that higher-level code selects an instance-specific register table and then applies common field helper logic.

## Risks

- These constants are generated hardware ABI data. A wrong shift or mask can silently write unrelated MMIO bits or misread hardware status.
- The chunk starts and ends inside register definitions. Local-only review misses the first two `DP2_DP_DB_CNTL` shifts before line 37388 and the remaining `DP4_DP_DPHY_SCRAM_CNTL` fields after line 39785.
- Many names describe status or acknowledgement semantics rather than persistent configuration. Misusing `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, or `*_ACTIVE` fields can drop events or race hardware state transitions.
- Repeated instance and slot patterns are easy to transpose by hand, especially `DIG2` versus `DIG3`, `DP2`/`DP3`/`DP4`, HDMI generic packet slots, GSP slots 8-11, MSE SAT entries, and TMDS CTL lane pairs.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, `0xFFF00000L`, and `0x7FFFFFFFL` need unsigned 32-bit-safe handling in consumers.
- Some masks expose overlapping status/control timing fields in the same register. Consumers must preserve unrelated bits on read-modify-write paths.
- The header does not encode access permissions, reset values, write-one-to-clear behavior, or required ordering around vblank, stream disable, link training, DSC, MST, or ALPM transitions.

## Unresolved Cross-Chunk References

- Lines before 37388 contain the beginning of `DP2_DP_DB_CNTL`, including `DP_DB_PENDING` and `DP_DB_TAKEN` shift definitions.
- Earlier chunks contain the rest of the DP2 register block, including SEC, MSE/MSO, DPHY, and GSP slot 0-7 definitions that contextualize the DP2 tail fields here.
- Lines after 39785 contain the rest of `DP4_DP_DPHY_SCRAM_CNTL` and the remaining DP4 DPHY CRC, secondary packet, MSE/MSO, DSC, metadata, DB, ALPM, and GSP definitions.
- Register address macros are outside this `*_sh_mask.h` chunk and must be paired from the corresponding DCN 3.1.6 address header.
- Runtime semantics for read-only bits, write-one-to-clear bits, DB update timing, packet scheduling deadlines, and ALPM/link-training sequencing must be resolved from driver users or hardware documentation.


### chunk_b889a27d7b60_0017 lines 39786-42196

# Chunk Research: chunk_b889a27d7b60_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 39786-42196

## Scope

This chunk is a generated DCN 3.1.6 register shift/mask header slice. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, structs, enums, executable statements, or include-guard boundaries in this range.

The range starts in the middle of `DP4_DP_DPHY_SCRAM_CNTL`, after that register's comment and first two shift definitions, and then covers the remainder of a large `DP4` DisplayPort encoder block. It continues through the full visible `DIG4` digital/HDMI/TMDS block, repeated `AFMT0` through `AFMT4` audio formatter blocks, `DME0` and `DME1` metadata-engine blocks, the complete visible `VPG0` video packet generator block, and the beginning of the `VPG1` packet generator block. It ends in the middle of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, after `VPG_GENERIC4_FRAME_UPDATE_MASK`.

The chunk has 2,167 visible `#define` lines. The public surface is the generated macro API used by display driver code to encode and decode bitfields in memory-mapped display registers.

## APIs And Data Defined

- Every macro follows the generated `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` convention. Consumers combine these with field helper macros such as `FD(...)`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and register-table macros.
- The `*_SHIFT` constants define least-significant bit positions. The corresponding `*_MASK` constants define the bit coverage in the 32-bit register word, using `L`-suffixed hexadecimal literals.
- The visible `DP4` block exposes fields for DisplayPort PHY scrambler and CRC controls, MST CRC status, fast training, secondary-data-packet enable/framing/audio counters, MSE/SAT/MSO controls, MSA timing and VBID overrides, DSC mode and bytes-per-pixel, double-buffer control, ALPM, metadata packet transmission, and GSP8-GSP11 packet controls/status.
- The `DIG4` block exposes the fourth digital front/back end's source selection, stereo sync, start/bypass/pixel-select controls, Dolby Vision flags, output CRC, FIFO status, HDMI packet controls, generic packet send/continue/line/update-lock fields, HDMI audio clock regeneration values, HDMI double-buffering, AFMT clock gating, back-end enable/mode/HPD selection, and TMDS pattern/control-character/DC-balance controls.
- The `AFMT0` through `AFMT4` blocks are repeated per-DIG audio formatter definitions. Each instance has the same field layout for VBI packet control, audio packet layout/channel/stream selection, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp test controls, AFMT status/ack bits, source selection, and AFMT memory power state.
- The `DME0` and `DME1` blocks define metadata-engine control and memory-power fields: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, memory power force/disable/state, and default low-power state.
- The `VPG0` block defines generic packet data access, 15 generic-stream-packet frame-update bits, 15 immediate-update bits, matching pending bits, generic lock/conflict status, VPG memory power, ISRC data access, and MPEG infoframe payload/update fields.
- The `VPG1` block begins with generic packet access/data fields and the first part of frame-update control for generic packets 0-14. Only the trigger shifts, pending shifts, and masks for generic packets 0-4 are inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants consumed by display code when building register descriptors and read-modify-write operations.

The usual consuming flow is:

1. DCN 3.1.6 display code includes `dcn_3_1_6_sh_mask.h` with the matching offset header.
2. Register-table macros name a register and field, then paste tokens into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. MMIO helper code reads or writes the register address supplied by the offset header and uses the shift/mask constants from this header to preserve or update only the target field.

The chunk can affect runtime behavior only indirectly. If a field mask or shift is wrong, later driver code may program the wrong bits for link training, secondary-data-packet scheduling, audio formatting, HDMI packet generation, metadata handling, or VPG/DME double-buffering.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the `DP4` portion describe state for DisplayPort link/PHY operation, MST slot allocation, secondary data packets, DSC, ALPM, metadata packets, double-buffering, and GSP packet scheduling.
- Constants in the `DIG4` portion describe state for a digital encoder instance: input routing, enable state, FIFO health, output CRC, HDMI packetization, TMDS signaling, ACR N/CTS data, generic-packet double-buffering, and clock/power-visible status bits.
- Constants in the `AFMT0` to `AFMT4` portions describe HDMI/DP audio formatter state: audio channel layout, stream ID, IEC 60958 channel status, infoframe payload bytes, audio sample send/test controls, FIFO overflow acknowledgement, CRC measurement, source selection, and memory power state.
- Constants in the `DME0` and `DME1` portions describe metadata-engine ownership, enablement, stream type, double-buffer handoff, missed-transmission flags, and local memory power.
- Constants in the `VPG0` and visible `VPG1` portions describe packet RAM indexing, packet payload bytes, generic-packet update triggers and pending status, lock/conflict state, ISRC/MPEG info data, and VPG memory power.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this generated mask header for DCN 3.1.6 resource setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` also includes this header for DCN 3.1.6 DMUB-side register definitions.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk provides only bit positions and masks, not register addresses.
- Display helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dm_services.h` define `FD(reg_field)` as the token-pasting bridge from a field name to its `__SHIFT` and `_MASK` macros.
- Instance register maps such as `dcn31_vpg.h`, AFMT, DIG, HDMI, DP, and DME implementation code depend on these generated names remaining exact across ASIC variants and instance prefixes.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. A one-bit shift or mask error can compile cleanly while causing MMIO read-modify-write helpers to touch the wrong hardware bits.
- Shift and mask pairs must stay consistent. For example, fields packed as byte lanes, 16-bit line numbers, 15-entry generic-packet bitsets, and high-bit acknowledgement flags rely on matching positions between `__SHIFT` and `_MASK`.
- Repeated instance blocks must remain numerically identical where the hardware layout is repeated and must retain the correct instance prefix. `AFMT0` through `AFMT4` and `DME0`/`DME1` are especially vulnerable to copy/paste or generation drift that would still compile but bind the wrong instance field.
- Several fields are status/acknowledge or clear-on-write style by naming, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, `*_MISSED`, and `*_DEADLINE_MISSED`. Consumers must preserve the intended write semantics; treating these as ordinary configuration bits can drop events or leave stale status.
- Generic packet update controls use dense bitsets for packets 0-14. Off-by-one errors in these fields would route updates or pending checks to the wrong generic packet slot.
- Some names preserve generated spelling, such as `VPG_GENERIC_CONFLICT_OCCURED`. Correcting spelling would break token-pasting consumers even though the original word is misspelled.
- This chunk is not a standalone header segment. It starts and ends mid-register, so local completeness checks must account for neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 39786 contain the `DP4_DP_DPHY_SCRAM_CNTL` comment plus `DPHY_SCRAMBLER_DIS__SHIFT` and `DPHY_SCRAMBLER_ADVANCE__SHIFT`; this chunk only contains the remaining two shifts and all four visible masks for that register.
- Lines after 42196 contain the rest of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including masks for generic packets 5-14 and frame-update-pending masks, plus the rest of the `VPG1` block.
- The source generator or hardware register database is outside this chunk, so the authoritative reason for any field gaps, reserved bits, and per-ASIC differences cannot be verified here.
- The offset/base definitions needed to turn these fields into absolute MMIO accesses are in the matching offset header and generated base-address tables outside this requested range.
- Runtime semantics for status, clear, pending, double-buffer, and packet-send fields depend on the surrounding DP/DIG/AFMT/DME/VPG driver code and hardware documentation, not on this macro-only chunk.


### chunk_86c1c69df6f4_0018 lines 42197-44542

# Chunk Research: chunk_86c1c69df6f4_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`  
Line range: `42197-44542`

## Scope

This chunk is a middle slice of the generated DCN 3.1.6 ASIC register shift/mask header. It defines C preprocessor constants for AMD display hardware register fields; it does not define executable code, storage, structs, enums, or callable functions.

The range starts inside the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` macro group, after the earlier shift definitions and the first generic frame-update masks, and ends inside the `DP_AUX4_AUX_DPHY_TX_STATUS` group. The next visible lines after the requested range continue with `DP_AUX4_AUX_DPHY_RX_STATUS`, `DP_AUX4_AUX_GTC_SYNC_CONTROL`, `DP_AUX4_AUX_GTC_SYNC_ERROR_CONTROL`, and `DP_AUX4_AUX_GTC_SYNC_CONTROLLER_STATUS`, so the AUX4 block is only partially visible here.

Macros follow the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the mask used to isolate or compose that field.

## APIs And Data Defined

The chunk exports preprocessor constants that downstream AMDGPU display code can include through this header. These constants are hardware ABI-like field names rather than conventional APIs.

Visible register families include:

- `VPG1` tail fields for generic packet frame update, then complete `VPG1` immediate update, generic status, memory power, ISRC data access, ISRC data bytes, and MPEG info fields.
- `DME2`, `DME3`, and `DME4` metadata engine controls and memory power controls under `dce_dc_dio_dig2_dme_dme_dispdec`, `dce_dc_dio_dig3_dme_dme_dispdec`, and `dce_dc_dio_dig4_dme_dme_dispdec`.
- Complete `VPG2`, `VPG3`, and `VPG4` generic packet field groups under their corresponding DIG VPG address blocks.
- `DP_AUX0`, `DP_AUX1`, `DP_AUX2`, and `DP_AUX3` complete AUX register field groups for AUX control, software control, arbitration, interrupts, software and link-service status/data, DPHY TX/RX controls and status, GTC sync controls/status, and PHY wake control.
- `DP_AUX4` AUX control through `DP_AUX4_AUX_DPHY_TX_STATUS`; its later RX status, GTC sync, and PHY wake groups are outside this range.

The VPG blocks define packet payload access and update behavior:

- Generic packet access/data fields select an indexed byte window and pack four data bytes into one register.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and `VPG*_VPG_GSP_IMMEDIATE_UPDATE_CTRL` define `VPG_GENERIC0` through `VPG_GENERIC14` request bits at shifts `0x0-0xe` and matching pending bits at shifts `0x10-0x1e`.
- Generic status exposes lock, conflict occurred, and conflict clear bits.
- Memory power fields expose light-sleep disable/force and memory power state.
- ISRC and MPEG info fields provide indexed ISRC bytes and MPEG metadata bytes/update flags.

The DME blocks define metadata engine state:

- `METADATA_HUBP_REQUESTOR_ID`, engine enable, stream type, doorbell pending/taken/clear/disable, and missed-transmission/clear fields.
- Memory control fields for force, disable, state, and default low-power state.

The AUX blocks define DisplayPort AUX transaction and physical-layer state:

- `AUX_CONTROL` fields cover request action/address, reply and HPD selection, timeout controls, FIFO clear, reset, and sync/error clears.
- `AUX_SW_CONTROL` and `AUX_ARB_CONTROL` fields control software requests, low-speed requests, arbitration status, and ownership handoff between SW and DMCU-style users.
- `AUX_INTERRUPT_CONTROL` defines done interrupts, ACKs, masks, and GTC sync lock/error interrupt control.
- `AUX_SW_STATUS` and `AUX_LS_STATUS` define completion, request, timeout, overflow, HPD disconnect, partial-byte, invalid symbol/start/stop/sync, reply-byte-count, arbitration, CP IRQ, updated, and updated-ACK fields.
- `AUX_SW_DATA` and `AUX_LS_DATA` define byte data, index, read/write, and autoincrement controls.
- DPHY control/status fields define TX reference/rate/divider, precharge timing, output-enable timing, RX windows, detection thresholds, timeout length, TX active/state/half-symbol period, and RX state/period details where fully visible.
- GTC sync groups for AUX0-AUX3 define enable/configuration, error thresholds/retry controls, controller status, sync status/phase/offset/error counters, and PHY wake count control.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor only substitutes constants at compile time.

The implicit consumer flow is:

1. Driver code selects a hardware instance such as `VPG3`, `DME4`, or `DP_AUX2`.
2. It pairs address macros from sibling generated register headers with the shift/mask macros defined here.
3. Register helper macros use the mask and shift to pack values for MMIO writes or extract fields from MMIO reads.
4. The hardware block then observes or changes state: packet update scheduling, metadata engine operation, AUX transactions, interrupt status/acknowledgement, DPHY timing, GTC sync, or low-power memory/PHY behavior.

This header performs no validation, locking, branching, polling, waiting, or MMIO access by itself.

## State And Data Effects

The macros have no direct side effects. They describe bit layout for hardware state manipulated elsewhere.

State represented in this chunk includes:

- VPG generic packet payload bytes, frame/immediate update requests, pending update status, conflict flags, memory power, ISRC bytes, and MPEG info update state for VPG1-VPG4.
- DME metadata stream configuration, HUBP requestor selection, doorbell handshake state, missed-transmission state, and DME memory power state for DME2-DME4.
- AUX0-AUX4 software and low-speed AUX request setup/status, arbitration ownership, interrupt status/mask/ack bits, FIFO/data-window fields, DPHY timing controls, DPHY TX/RX status, and for AUX0-AUX3 complete GTC synchronization and wake counter state.

Correctness depends on each `_MASK` matching the intended field width and each `__SHIFT` matching the mask lsb. The generated header itself has no static assertions to enforce that relationship.

## Dependencies

This chunk depends on the larger generated AMD ASIC register ecosystem:

- File-level include guards, generation metadata, and many related macro groups are outside the requested line range.
- Register address macros for the named registers live in sibling generated headers, not in this `_sh_mask.h` slice.
- AMD display code consumes these names through register-field tables and low-level read/modify/write helpers.
- Exact macro names, instance numbers, field spellings, and value widths are part of the local hardware contract expected by downstream code.
- The authoritative source for these values is the hardware register database or generator that emitted the file; that source is not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It starts after the beginning of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` and ends before the rest of the AUX4 DPHY/GTC/PHY wake definitions.
- Repeated VPG2-VPG4, DME2-DME4, and DP_AUX0-DP_AUX4 macro families are mechanically similar. A one-character instance mismatch can compile cleanly while programming the wrong hardware block.
- `VPG*_VPG_GSP_FRAME_UPDATE_CTRL` and immediate-update groups use two parallel bit ranges: request bits at `0x0-0xe` and pending bits at `0x10-0x1e`. Consumers must not confuse command bits with status/pending bits.
- DME doorbell and missed-transmission clear fields appear beside status fields. Incorrect mask use can acknowledge or clear hardware events unexpectedly.
- AUX interrupt/status groups contain ACK, mask, done, updated, CP IRQ, timeout, invalid-receive, and HPD disconnect fields. Mixing status and ACK masks can lose interrupt state or cause stuck polling loops in consuming code.
- AUX arbitration fields include duplicated request and pending request masks for SW and DMCU users. Consumers must interpret the shared mask values according to register semantics, not assume the names imply independent bits.
- DPHY timing fields affect AUX electrical/protocol behavior. Incorrect shifts or masks for precharge, receive windows, timeout lengths, thresholds, or half-symbol periods can break DisplayPort AUX communication without a compiler-visible failure.
- GTC sync fields for AUX0-AUX3 contain enable, lock, maintenance, error, offset, phase, and counter state. Bad field constants could misreport sync lock or hide synchronization errors.
- Hex constants carry an `L` suffix and are intended as 32-bit register masks in C expressions. Mechanical rewrites should preserve the generated values and suffix style.

## Unresolved Cross-Chunk References

- Lines before `42197` contain the start of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including its register comment, all shift definitions, and the first `VPG_GENERIC0` through `VPG_GENERIC4` frame-update masks.
- Lines after `44542` continue `DP_AUX4_AUX_DPHY_TX_STATUS` with the next AUX4 groups: RX status, GTC sync control/error/controller status/sync status, and likely PHY wake controls.
- Register address definitions for every visible register are outside this chunk and must be matched from sibling ASIC register headers.
- The driver code that sequences VPG packet programming, DME metadata engine programming, and AUX transaction/interrupt/GTC sync handling is outside this generated mask header.
- Hardware documentation or generator inputs are required to independently verify the generated mask/shift values.


### chunk_973b2d807e68_0019 lines 44543-46962

# Chunk Research: chunk_973b2d807e68_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 44543-46962

## Scope

This chunk is a generated DCN 3.1.6 shift/mask header segment. It contains preprocessor definitions for bit-field positions (`__SHIFT`) and bit masks (`_MASK`) only; there are no C functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `DP_AUX4` register-family area with AUX DPHY receive status, AUX GTC synchronization, and AUX PHY wake-control fields. It then covers address blocks for DIO I2C, DIO miscellaneous control/status, DIO perfmon instance 18, general DCIO/UNIPHY link controls, DCIO chip GPIO/pad controls, all `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0-57`, and the beginning of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0-45`. The chunk ends on the `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45__...__SHIFT` definition; the corresponding mask and later UNIPHY1 reserved entries are outside this requested range.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,151 `#define` directives: 1,076 shift definitions and 1,075 mask definitions. The one-definition imbalance is caused by the requested line range ending after the shift definition for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45`.
- Field values are compile-time constants used by AMD display register helper macros to pack, update, read, or test bit fields in MMIO registers whose offsets are supplied by the matching `dcn_3_1_6_offset.h`.
- Major register groups visible in this range:
  - `DP_AUX4_AUX_*`: AUX DPHY receive state/timing, AUX GTC sync control, GTC error thresholds, controller/status bits, reply/error decode bits, and AUX PHY wake request/acknowledge bits.
  - `DC_I2C_*`: software I2C control/arbitration, interrupt control, software and hardware DDC status, DDC1-DDC5 speed/setup timing, transaction descriptors 0-3, data, EDID detect, and read-request interrupts for DDC1-DDC6/DDCVGA.
  - `DIO_*` and `DIG_SOFT_RESET`: scratch registers, memory power status/control, DIO clock controls, DIO power management, per-DIG soft reset bits, HDMI RX status timer control, PSP/generic interrupt status or clear fields, and link A-F control bits.
  - `DC_PERFMON18_*`: perf counter control, counter-state selection, perfmon enable/clear/window/manual trigger fields, counter-value interrupt status/control, and counter high/low value fields.
  - `DC_GENERICA`, `DC_GENERICB`, `DCIO_*`, `DC_REF_CLK_CNTL`, `UNIPHY[A-G]_*`: general DCIO GPIO-style fields, clock/reference control, UNIPHY link enable/mux fields, channel crossbar selectors, write-command delay, pinstrap, intercept-state, genlock/swaplock pad control, and DCIO soft reset bits.
  - `DC_GPIO_*`, `PHY_AUX_CNTL`, `AUXI2C_PAD_ALL_PWR_OK`: generic/DDC/DDCVGA/GENLK/HPD GPIO mask, input, enable, output, power-sequence, pad-strength, AUX control, RX enable, pull-up enable, and AUX/I2C pad power-good fields.
  - `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED*` and `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`: opaque 32-bit reserved macro-control fields using shift `0x0` and mask `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. It affects behavior through macro expansion in consumers that combine register offsets with these shift/mask constants.

The normal consuming flow is:

1. DCN 3.1.6 code includes `dcn_3_1_6_offset.h` and this `dcn_3_1_6_sh_mask.h`.
2. Register-field helper macros token-paste register and field names into the `__SHIFT` and `_MASK` constants defined here.
3. Callers use those constants to compose read-modify-write masks, extract status values, acknowledge interrupts, program timing fields, or update hardware-control fields.

Incorrect constants in this chunk can change later control flow indirectly by causing polling loops, interrupt handling, link setup, AUX/I2C transactions, GPIO programming, reset sequencing, or perfmon logic to observe or modify the wrong bits.

## State And Data Effects

- The header has no mutable software state and performs no reads or writes by itself.
- The constants describe hardware register fields. Mutable state lives in the underlying DCN/DIO/DCIO/AUX/I2C/UNIPHY/GPIO/perfmon hardware registers accessed by consumers.
- Hardware state represented here includes AUX channel 4 receive/GTC sync/wake state, DC I2C transaction and DDC status state, DIO clocks/resets/power/interrupts, DCIO reference and UNIPHY link routing controls, GPIO pad configuration, HPD/DDC/AUX pin controls, and reserved UNIPHY macro-control storage.
- Many definitions are paired by naming convention: a field should generally have both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. This range has a chunk-boundary exception at its final line.
- Reserved UNIPHY macro-control fields deliberately expose all 32 bits as one field (`SHIFT 0`, `MASK 0xFFFFFFFFL`), so consumers should treat their semantics as hardware- or generator-defined rather than infer subfields from this header.

## Dependencies

- Direct repository consumers of this exact header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- The companion offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; this chunk only defines field shifts and masks, not register addresses.
- Token-pasting register helper layers in the AMD display code depend on exact macro spelling, including register names, instance suffixes, field names, and `__SHIFT`/`_MASK` suffix patterns.
- AUX/I2C/DDC behavior depends on higher-level AMD display AUX and DDC code that sequences transactions, interprets status/error bits, and acknowledges interrupt fields.
- GPIO, HPD, GENLK, AUX, DDC, UNIPHY, and DIO reset/power controls are hardware-facing definitions. Their safe ordering and legal values are defined by the DCN 3.1.6 hardware contract and surrounding driver code, not by this header segment.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can compile cleanly while corrupting unrelated bits or failing to update the intended field.
- Shift/mask pairs must stay aligned. A mask with the wrong bit position or width relative to its shift can break `REG_SET`, `REG_UPDATE`, extraction, and polling helpers.
- Repeated instance patterns are easy to mis-edit. DDC1-DDC5 setup/speed/status, DDC1-DDC6/DDCVGA read-request interrupts, DIG reset bits, link A-F controls, UNIPHY A-G controls, and GPIO DDC/HPD/AUX groups must preserve their instance numbering and bit positions.
- Interrupt-like fields often appear as status, ack, and mask bits in the same register. Confusing these fields can leave interrupts unacknowledged or masked unexpectedly.
- Reset, power, clock, and pad-control fields are high-impact because they can affect link bring-up, AUX/DDC access, HPD detection, display timing support, and firmware-visible I/O state.
- The generated reserved UNIPHY definitions should not be interpreted as stable public subfields. They likely reserve opaque register space while keeping generated register tables complete.
- This source is generated. Manual edits have a broad blast radius and should generally be avoided unless synchronized with the authoritative register database or a documented hardware workaround.

## Unresolved Cross-Chunk References

- Lines before 44543 contain earlier `DP_AUX4` definitions and likely the address-block context for the AUX4 register family.
- Lines after 46962 contain the missing `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED45__UNIPHY_MACRO_CNTL_RESERVED_MASK`, the rest of UNIPHY1 reserved entries, later UNIPHY reserved blocks, and the eventual end of the header.
- Register offsets and base indices for all visible fields are defined outside this chunk in `dcn_3_1_6_offset.h`.
- Runtime sequencing and field interpretation are implemented outside this header in DCN 3.1.6 resource setup, DMUB access code, AUX/DDC/I2C paths, GPIO/HPD/link-management code, interrupt handling, and perfmon users.
- The generator source or hardware register database that explains reserved fields, field legality, and block ordering is not visible in this chunk.


### chunk_50a754e44429_0020 lines 46963-49539

# Chunk Research: chunk_50a754e44429_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 46963-49539

## Scope

This chunk is a generated-style AMD DCN 3.1.6 register shift/mask header segment. It contains only C preprocessor constants and address-block comments; there are no functions, structs, variables, executable statements, loops, branches, or preprocessor conditionals in the requested range.

The range starts in the tail of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`, covers complete reserved macro-control banks for `DCIO_UNIPHY2` through `DCIO_UNIPHY6`, covers two panel power sequencing instances (`PWRSEQ0` and `PWRSEQ1`), covers DSC compressor instance 0 and instance 1 including their DSCC, DSCCIF, DSC_TOP, and DC_PERFMON blocks, and then starts DSC compressor instance 2. The chunk ends inside `DSCC2_DSCC_PPS_CONFIG20`: the visible range includes its shift macros but not its corresponding masks.

Within the requested range there are 2,056 `#define` lines: 1,030 `__SHIFT` macros and 1,026 `_MASK` macros. The four-macro imbalance is from the chunk ending before the masks for `DSCC2_DSCC_PPS_CONFIG20`.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The visible address blocks are:

- `dce_dc_dcio_dcio_uniphy2_dispdec` through `dce_dc_dcio_dcio_uniphy6_dispdec`
- `dce_dc_pwrseq0_dispdec_pwrseq_dispdec`
- `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`
- `dce_dc_dsc0_dispdec_dscc_dispdec`
- `dce_dc_dsc0_dispdec_dsccif_dispdec`
- `dce_dc_dsc0_dispdec_dsc_top_dispdec`
- `dce_dc_dsc0_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`
- The equivalent DSC1 blocks, with `DC_PERFMON20`
- The start of `dce_dc_dsc2_dispdec_dscc_dispdec`

The `DCIO_UNIPHY*` portion exports one full-width `UNIPHY_MACRO_CNTL_RESERVED` field for each reserved register. For `UNIPHY2` through `UNIPHY6`, reserved entries 0-57 are complete in this chunk. For `UNIPHY1`, only reserved entries 46-57 are visible because the chunk starts after the beginning of that block.

The `PWRSEQ0` and `PWRSEQ1` blocks expose identical field layouts for panel GPIO and backlight sequencing. Visible registers include GPIO enable/control/mask/readback fields for `VARY_BL`, `DIGON`, and `BLON`; panel power-sequence control and state fields; power-up/power-down delay fields; reference divider fields; backlight PWM count, enable, fractional, period, update, and lock fields; and a full-width spare register.

The `DSCC0`, `DSCC1`, and partial `DSCC2` blocks expose Display Stream Compression compressor fields. Complete instances 0 and 1 include DSCC configuration/status, interrupt status/enables for rate-buffer overflow/underflow and rate-control-model overflow, PPS programming registers 0-22, memory power control, error accumulation counters, max absolute error counters, max fullness-level counters, and debug-bus rotation fields. Instance 2 is visible from `DSCC2_DSCC_CONFIG0` through the shift side of `DSCC2_DSCC_PPS_CONFIG20`.

The `DSCCIF0` and `DSCCIF1` blocks expose input-interface recovery, underflow interrupt/status, input pixel format, bits-per-component, double-buffer pending, picture width, and picture height fields. `DSC_TOP0` and `DSC_TOP1` expose DSC clock-enable, clock-gate-disable, debug-enable, and test-clock mux fields. `DC_PERFMON19` and `DC_PERFMON20` expose performance counter event selection, run/interrupt/restart controls, state selection for counters 0-7, perfmon report/run controls, interrupt status/ack fields, and low/high counter value fields.

## Control Flow

There is no software control flow in this chunk. The ordering is generated register-map order:

1. Finish the visible tail of `DCIO_UNIPHY1` reserved macros.
2. Emit complete `DCIO_UNIPHY2` through `DCIO_UNIPHY6` reserved macro-control banks.
3. Emit complete `PWRSEQ0` then `PWRSEQ1` panel/backlight sequencing field layouts.
4. Emit complete DSC0 compressor, input-interface, top-control, and perfmon fields.
5. Emit complete DSC1 compressor, input-interface, top-control, and perfmon fields.
6. Start DSC2 compressor fields and stop mid-`DSCC2_DSCC_PPS_CONFIG20`.

Runtime control flow is in code that includes this header. The implied consumer flow is to select a register offset from the matching DCN 3.1.6 offset header, use the field's `__SHIFT` and `_MASK` constants to pack or extract a value, and perform the actual MMIO read/write through AMD display register helpers.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only add constants to the C preprocessor namespace.

When consumed by driver code, the fields represent hardware state in several domains:

- UNIPHY reserved macro-control registers: opaque full-width state associated with display PHY instances.
- PWRSEQ panel sequencing: GPIO output enables, pull-up/down and receiver state, panel target state, DIGON/SYNCEN/BLON override and polarity, sequencing done/state readback, power-up/power-down delays, PWM duty/period/fractional enable, frame-synchronized update state, and register-lock/update-pending state.
- DSC compressor programming: slice counts, DSC PPS fields, picture and slice dimensions, delay and scale parameters, BPG offsets, initial/final offsets, RC model size, flatness QP, RC edge and quant limits, buffer thresholds, and per-range min/max QP plus BPG offsets.
- DSC error/diagnostic state: squared-error counters, max absolute error counters, rate-buffer fullness counters, rate-control-buffer fullness counters, debug-bus rotate controls, and rate-buffer interrupt status/enables.
- DSC interface/top state: underflow recovery/status/interrupt, input pixel format, bits per component, double-buffer pending, clock enables, clock-gating controls, and debug clock muxing.
- Perfmon state: selected events, counter value selection, increment/run modes, hardware start/stop gating, interrupt status/ack bits, active/restart state, report count, and 32-bit/extended counter values.

Many registers are packed 32-bit words. Consumers must preserve unrelated fields when performing read-modify-write operations unless the hardware programming sequence explicitly allows full-register writes. Full-width masks such as `0xFFFFFFFFL` indicate a macro exposes the entire register payload; they do not by themselves define safe write semantics.

## Dependencies

This header depends on the matching DCN 3.1.6 offset/address header for actual MMIO offsets and base indices. The shift/mask macros here do not encode register addresses, reset values, access permissions, read-only/write-only behavior, write-one-to-clear rules, required delays, or polling requirements.

Runtime consumers are AMDGPU display code and generated/register-helper macros that combine offsets with these masks and shifts, usually through `REG_SET_FIELD`-style helpers. The meaningful consumers for this chunk are panel power sequencing, backlight PWM control, DSC setup, DSC input-interface configuration, DSC clock/debug control, DSC diagnostics, perfmon setup/readback, and possibly low-level DCIO/PHY code that preserves reserved UNIPHY state.

The repeated instance patterns are dependencies in practice. `PWRSEQ0` and `PWRSEQ1` share a layout but map to different hardware instances. `DSCC0`, `DSCC1`, and `DSCC2` share the DSCC register schema, while only the complete schemas for instances 0 and 1 are visible in this chunk. `DC_PERFMON19` is tied to the DSC0 perfmon block and `DC_PERFMON20` to the DSC1 perfmon block by address-block placement.

## Risks And Invariants

- Boundary incompleteness: line 46963 starts after the beginning of `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`, so this chunk does not show entries 0-45 for that instance.
- Boundary incompleteness: line 49539 stops inside `DSCC2_DSCC_PPS_CONFIG20`, after `RANGE_MAX_QP10__SHIFT`; the `RANGE_BPG_OFFSET10__SHIFT` and all masks for that register are in the next chunk.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must be taken from the same register instance; confusing `PWRSEQ0` with `PWRSEQ1`, `DSCC0` with `DSCC1`/`DSCC2`, or `DC_PERFMON19` with `DC_PERFMON20` would compile but target the wrong hardware field.
- Repetition is intentional. The PWRSEQ and DSCC/DSCCIF/DSC_TOP/PERFMON layouts mirror across instances, so mechanical changes should preserve instance-specific prefixes and field ordering unless checked against the register database.
- Generated-header errors compile cleanly. A wrong bit position or mask would silently corrupt panel sequencing, backlight PWM behavior, DSC PPS programming, interrupt handling, or diagnostics at runtime.
- Reserved UNIPHY macros expose full-width masks. Their presence does not imply callers may freely write arbitrary values; reserved-bit handling is outside this header.
- Several fields are status, interrupt, ack, lock, or update-pending bits by name. This header does not state whether they are read-only, write-one-to-clear, self-clearing, or require polling.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should keep 32-bit register semantics in mind and avoid signedness or widening mistakes when composing field values.
- DSC PPS fields represent packed protocol parameters. Values must be validated by higher-level DSC logic; this header only provides the bit layout.

## Unresolved Cross-Chunk References

- Previous chunk is needed for `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED45` and for any address-block context immediately before line 46963.
- Next chunk is needed for the rest of `DSCC2_DSCC_PPS_CONFIG20`, the remaining `DSCC2` PPS/configuration registers, and any following `DSCCIF2`, `DSC_TOP2`, or DSC2 perfmon blocks.
- Earlier and later chunks are needed for file-level include guards, license/header context, complete generated ordering, and any aliases outside this line window.
- The companion DCN 3.1.6 offset header is required to map these field definitions to actual register offsets.
- Driver call sites outside this header are required to determine legal field values, sequencing, interrupt clear behavior, polling rules, clock/power dependencies, and whether reserved fields are preserved or written.


### chunk_cac34aef98ca_0021 lines 49540-51950

# Chunk Research: chunk_cac34aef98ca_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 49540-51950

## Scope

This chunk is a generated AMD DCN 3.1.6 ASIC register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for register-field shifts and masks. There are no functions, structs, enums, storage objects, include directives, conditionals, or executable statements in the requested range.

The chunk begins in the middle of `DSCC2_DSCC_PPS_CONFIG20`, covers the tail of the DSC compressor 2 register field definitions, then moves through DSCCIF2, DSC_TOP2, DC perfmon blocks, HPO top and stream mapping blocks, HDMI/DP audio/video packet-generation blocks, HPO DP stream encoders 0 and 1, and DP SYM32 encoder 0 plus part of encoder 1. It ends mid-register at `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13__GSP_PAYLOAD_SIZE__SHIFT`; the remaining fields for that register continue after this chunk.

## APIs And Data Defined

The public API exported by this chunk is a set of long-form preprocessor macro names consumed by AMD display driver register helpers. The standard pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK` for the field mask, usually expressed as a hex literal with an `L` suffix.

The register families visible in this line range are:

- `DSCC2_`: DSC compressor 2 PPS range configuration tail, memory power controls, component error counters, rate-buffer fullness counters, and debug-bus rotation.
- `DSCCIF2_`: DSC compressor input-interface configuration, including underflow recovery/status, pixel format, bits-per-component, double-buffer pending state, and picture dimensions.
- `DSC_TOP2_`: DSC top-level clock gate/control and debug-control fields.
- `DC_PERFMON21_` and `DC_PERFMON22_`: performance-counter control, counter-state, monitor-control, counter-value, high, and low register fields for DSC and HPO perfmon blocks.
- `HPO_TOP_`: HPO clock-control and hardware-control fields.
- `DP_STREAM_MAPPER_`: four stream mapper control registers, each exposing a single stream-to-entity mapping field.
- `AFMT5_`: HDMI AFMT audio/video packet and IEC 60958 field definitions for the HPO HDMI stream encoder 0 AFMT block.
- `DME5_`, `DME6_`, and `DME7_`: display metadata engine control and memory-control fields for HDMI stream encoder 0 and DP stream encoders 0/1.
- `VPG5_`, `VPG6_`, and `VPG7_`: video packet generator generic packet access/data, GSP frame/immediate update controls, status, memory power, ISRC data, and MPEG info fields.
- `DP_STREAM_ENC0_` and `DP_STREAM_ENC1_`: HPO DP stream encoder clocking, input mux, audio enable, clock-ramp FIFO status/control, and spare fields.
- `APG0_` and `APG1_`: audio packet generator control, debug, packet, audio CRC, status, memory power, and spare fields for DP stream encoders 0 and 1.
- `DP_SYM32_ENC0_`: full visible DP SYM32 encoder 0 control set, including video FIFO, MSA double-buffering, pixel-format, MSA payload registers, HBLANK, generic SDP/GSP controls 0-14, audio SDP controls, metadata packet controls, video stream/VBID/panel replay/CRC controls, memory power, and spare fields.
- `DP_SYM32_ENC1_`: beginning of DP SYM32 encoder 1, from top-level control through MSA/pixel-format fields and GSP controls 0-13, ending before `GSP_CONTROL13` is complete.

## Register Groups

The DSC/DSCC portion at lines 49540-49682 provides field definitions for DSC compressor instance 2. It finishes PPS range entries for quantization parameter ranges 9-10, defines complete ranges 11-14, then exposes memory-power force/disable/state fields, 64-bit-style lower/upper squared-error components for R/Y, G/Cb, and B/Cr, max absolute error components, rate-buffer and rate-control-buffer maximum fullness counters, debug-bus rotate fields, DSCCIF input status/configuration, and DSC top-level clock/debug controls.

The `DC_PERFMON21_` and `DC_PERFMON22_` blocks define the same perf-counter schema for two hardware blocks. Their fields cover event selection, counted-value selection/type, increment/run/stop/restart/interrupt modes, active/off-mask state, counter state selection for counters 0-7, perfmon enable/clear/state, value selectors, overflow/underflow interrupt masks and acknowledgements, and low/high counter payload registers.

The HPO top and mapper blocks expose clock state/control fields such as functional clock enable, dynamic/soft clock gating, clock-domain disconnect, and PHY link-rate clock enable/status fields. The stream mapper controls provide four independently-addressed stream mapping fields.

The `AFMT5_` block is the HDMI audio formatter surface for HPO HDMI stream encoder 0. It covers VBI/audio packet control, audio infoframe words, IEC 60958 channel-status fields, audio CRC control/result, ramp generation controls, formatter status, audio layout/sample-send controls, infoframe update control, audio source selection, and AFMT memory power state.

The `DME*` and `VPG*` blocks provide packet and metadata programming surfaces. `DME5/6/7` define clock enable, CRC, metadata line-reference/enable, generic-subpacket enable, output MUX, and memory power fields. `VPG5/6/7` define generic-packet indirect access and payload bytes, 30 per-packet frame-update bits, 30 per-packet immediate-update bits, generic packet status/availability flags, memory power control/state, ISRC access/data, and MPEG infoframe bytes.

The DP stream encoder and APG blocks expose HPO DP stream encoder runtime control. `DP_STREAM_ENC0/1` define DP stream encoder clock enable/gating, input stream mux selection, audio enable, and clock-ramp FIFO status/force/reset/clear/max-threshold fields. `APG0/1` define APG enable, audio-system stall control, double-buffer pending/enable, debug generator control, packet control, CRC source/channel/result controls, audio-enabled/status flags, memory power, and spare bits.

The `DP_SYM32_ENC0_` block is complete within this range. It defines encoder clock enable, reset, valid-symbol override, video FIFO reset/status, MSA and pixel-format double-buffering, pixel encoding/colorimetry/depth/dynamic-range fields, MSA payload registers 0-8, HBLANK symbol width, GSP controls 0-14, SDP/audio/metadata controls, MSA/VBID/stream/panel-replay controls, video CRC controls/results/status, encoder memory power, and spare bits.

The `DP_SYM32_ENC1_` block begins at line 51581 and mirrors the early `DP_SYM32_ENC0_` layout through `SDP_GSP_CONTROL12`, then starts `SDP_GSP_CONTROL13`. The chunk includes only the first six shift definitions for control 13: video continuous transmission enable, idle continuous transmission enable, one-shot send, one-shot position, double-buffer enable, and payload size.

## Control Flow

There is no local runtime control flow. The only ordering is the generated declaration order:

1. Finish a register definition that began in the previous chunk.
2. Emit per-register comments and matching shift/mask macros for each hardware register field.
3. Move sequentially through address blocks for DSC, HPO, HDMI AFMT/DME/VPG, DP stream encoders, APG blocks, and DP SYM32 encoders.
4. End in the middle of a DP SYM32 encoder 1 GSP-control register.

The implied runtime flow is outside this header. Driver code includes this file, selects an MMIO/indexed register using address macros from sibling generated headers, and uses these shift/mask constants through register helper macros or manual bit operations to compose writes and decode reads.

## State And Data Effects

This chunk owns no software state and performs no writes by itself. It represents hardware register layout state for 32-bit DCN 3.1.6 display blocks.

The hardware state represented includes:

- DSC compressor state: PPS rate-control range parameters, DSC memory power settings, component error accumulators, maximum absolute error values, rate-buffer fullness counters, and DSCC debug-bus rotation.
- DSC input/top state: input pixel format, bits-per-component, underflow recovery/status, picture width/height, DSC clock enable/gating, and debug mux selection.
- Perfmon state: event selection, run/restart/interrupt modes, counted value selection, counter state, overflow/underflow status, and high/low counter values.
- HPO and stream-mapping state: clock enable/gating/status fields and stream mapper entity selection.
- HDMI/DP packet state: AFMT audio packet/infoframe/channel-status fields, DME metadata enable/mux fields, VPG generic packet payload/update/status bits, ISRC data, and MPEG infoframe payload bytes.
- DP audio state: APG enable/double-buffer/CRC/status/memory power fields and DP stream encoder audio enable.
- DP SYM32 video/link state: encoder reset/clock enable, FIFO status, MSA and pixel-format double-buffering, video stream attributes, GSP/SDP scheduling, audio and metadata packet generation, VBID/panel replay controls, CRC controls/results, and memory power state.

## Dependencies

This file depends only on C preprocessor inclusion in this range, but its names are meaningful only with the surrounding AMD generated register ecosystem:

- Sibling DCN 3.1.6 address/offset headers define the actual register addresses or indexed register IDs corresponding to these shift/mask macros.
- AMDGPU/DC display register helpers combine address, mask, and shift definitions for read/modify/write operations.
- Higher-level display, DSC, HPO, HDMI, DP, audio, packet-generation, and diagnostics code decides legal values and sequencing for these fields.
- The hardware register database or generator that produced `dcn_3_1_6_sh_mask.h` is the authoritative source for validating individual bit positions.

No local type definitions or helper macros are declared here; consumers must provide all field-packing/unpacking logic elsewhere.

## Risks And Invariants

- The range starts inside `DSCC2_DSCC_PPS_CONFIG20`; the first five shift definitions for that register are above this chunk. Treating the visible seven lines as the complete register would omit context for range QP9/QP10 layout.
- The range ends inside `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`; masks and the remaining shifts for SOF reference, deadline missed, pending state, double-buffer pending, and transmission line number are below this chunk.
- The file is a generated hardware ABI. Any incorrect shift/mask can silently program the wrong bit, decode a status bit incorrectly, or clobber reserved fields during read/modify/write.
- Large repeated families differ mainly by instance number, for example `VPG5/6/7`, `DME5/6/7`, `APG0/1`, `DP_STREAM_ENC0/1`, and `DP_SYM32_ENC0/1`. Copy or generation drift is difficult to catch by compilation because all names remain syntactically valid.
- Many masks use high bits or full-register masks such as `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should use the established unsigned register helper types to avoid sign or width surprises around `long` literals.
- These macros define bit positions only, not enumerated value meanings or legal sequencing. Correct programming still depends on external code knowing valid encodings for pixel formats, color depth, audio layouts, packet scheduling, clock-gating controls, and power-state fields.
- Several status-looking fields share registers with write-control fields. Callers must preserve reserved/status bits according to the hardware programming guide rather than blindly writing composed constants.

## Unresolved Cross-Chunk References

- Lines before 49540 contain the beginning of `DSCC2_DSCC_PPS_CONFIG20`, including `RANGE_MIN_QP9`, `RANGE_MAX_QP9`, `RANGE_BPG_OFFSET9`, `RANGE_MIN_QP10`, and `RANGE_MAX_QP10` shift definitions.
- Lines after 51950 contain the rest of `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`, subsequent `DP_SYM32_ENC1_` GSP/audio/metadata/video-control fields, and any later file epilogue.
- Earlier chunks likely contain the prior DSC compressor 2 PPS configuration registers and earlier DCN 3.1.6 register blocks for this header.
- Address/offset definitions matching these shift/mask names are not visible in this slice and must be correlated from sibling generated register headers during final synthesis.
- Driver call sites that consume these macros, plus helper macros for packing and extracting fields, are outside the requested range.


### chunk_5c252dc90f98_0022 lines 51951-54369

# Chunk Research: chunk_5c252dc90f98_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`

Line range: 51951-54369

## Scope

This chunk is a generated register field shift/mask header section for AMD DCN 3.1.6 display hardware. It contains 2,127 preprocessor definitions in the requested range: 1,061 `__SHIFT` constants and 1,066 `_MASK` constants. There are no functions, structs, enums, executable statements, or include directives in this slice.

The chunk covers the tail of one `DP_SYM32_ENC1` register group, full repeated register field maps for HPO DP stream encoder instances 2 and 3, HPO DP link/DPHY instances 0 and 1, and the beginning of the `DCHVM` host-VM block. It starts and ends in the middle of larger register-block continuity.

## Visible API Surface

The API exposed by this chunk is macro-only. Each public macro name encodes:

- Hardware block and instance prefix, such as `DP_STREAM_ENC2`, `APG2`, `DME8`, `VPG8`, `DP_SYM32_ENC2`, `DP_DPHY_SYM320`, and `DCHVM`.
- Register name, separated from the field by `__`.
- Field name plus either `__SHIFT` or `_MASK`.

The macros are intended for register programming helpers elsewhere in the AMD display driver, where callers combine `_MASK` and `__SHIFT` values to read, write, set, clear, or poll hardware bitfields. This file does not define the register addresses themselves; it only defines field layout constants.

Major API families visible in this chunk:

- `DP_SYM32_ENC1_*`: tail of stream encoder 1 SDP/video/memory field definitions, starting inside `DP_SYM32_ENC_SDP_GSP_CONTROL13` and continuing through `GSP_CONTROL14`, SDP audio, metadata packet, video MSA/VBID/stream/panel replay/CRC, memory power, and spare registers.
- `DP_STREAM_ENC2_*` and `DP_STREAM_ENC3_*`: clock control, input mux, audio source select, clock-ramp adjuster FIFO status/control, and spare fields.
- `APG2_*` and `APG3_*`: audio packet generator reset/enable/debug/audio packet source/CRC/status/memory power/spare fields.
- `DME8_*` and `DME9_*`: display metadata engine control and memory power fields.
- `VPG8_*` and `VPG9_*`: generic packet access/data, generic packet frame-update and immediate-update controls, generic status, memory power, ISRC packet access/data, and MPEG info registers.
- `DP_SYM32_ENC2_*` and `DP_SYM32_ENC3_*`: full symmetric symbol encoder field maps for stream control, video FIFO/MSA/pixel format/hblank, generic SDP controls 0-14, SDP audio, metadata packet, video stream, panel replay, video CRC, memory power, and spare registers.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*`: link encoder clock enable and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*`: DisplayPort DPHY/SYM32 control, status, stream allocation table update, virtual-channel rate controls, virtual-channel allocation/status fields, training pattern configuration, PRBS seed, square-pulse/custom test pattern fields, error status, symbol override, and CRC configuration/status/count fields.
- `DCHVM_*`: beginning of host VM control, dummy, clock, memory, RIOMMU control, and partial RIOMMU status definitions.

## Register Blocks and Line Boundaries

Visible address-block markers:

- Lines 52090-52144: `dce_dc_hpo_dp_stream_enc2_dispdec`
- Lines 52145-52218: `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`
- Lines 52219-52249: `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`
- Lines 52250-52430: `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`
- Lines 52431-52939: `dce_dc_hpo_dp_sym32_enc2_dispdec`
- Lines 52940-52994: `dce_dc_hpo_dp_stream_enc3_dispdec`
- Lines 52995-53068: `dce_dc_hpo_dp_stream_enc3_apg_apg_dispdec`
- Lines 53069-53099: `dce_dc_hpo_dp_stream_enc3_dme_dme_dispdec`
- Lines 53100-53280: `dce_dc_hpo_dp_stream_enc3_vpg_vpg_dispdec`
- Lines 53281-53789: `dce_dc_hpo_dp_sym32_enc3_dispdec`
- Lines 53790-53800: `dce_dc_hpo_dp_link_enc0_dispdec`
- Lines 53801-54061: `dce_dc_hpo_dp_dphy_sym320_dispdec`
- Lines 54062-54072: `dce_dc_hpo_dp_link_enc1_dispdec`
- Lines 54073-54333: `dce_dc_hpo_dp_dphy_sym321_dispdec`
- Lines 54334-54369: `dce_dc_dchvm_hvm_dispdec`, partial at the end of the requested chunk

The first visible line is already inside `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13`; the register comment and earlier field shifts are outside this chunk. The last visible line is `DCHVM_RIOMMU_STAT0__RIOMMU_ACTIVE_MASK`; the matching `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` is outside this line range.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" encoded here is hardware state-machine and programming sequencing implied by bitfield names:

- Reset/status pairs exist for APG (`APG_RESET`, `APG_RESET_DONE`), FIFO reset (`FIFO_RESET`, `FIFO_RESET_DONE`), DPHY CRC (`CRC_RESET`, `CRC_DONE`), metadata double buffering (`METADATA_DB_PENDING`, `METADATA_DB_TAKEN`, clear bits), and generic packet update pending fields.
- Enable/status pairs exist across stream encoders, audio packet generators, metadata engines, DPHY links, CRC generators, video streams, and memory power blocks.
- Update-control groups distinguish deferred frame updates from immediate updates for VPG generic packet slots 0-14.
- DPHY fields expose diagnostics and test modes for lane/test-pattern selection, PRBS seeds, custom symbols, symbol override, CRC windows, and error status.

Any actual sequencing, polling, retries, locking, or MMIO access ordering is implemented by driver code outside this header.

## State Represented

The macros describe hardware register state in several categories:

- Clock and routing state: stream encoder clock enable/on bits, pixel and audio input mux source selectors, link encoder clock enable fields.
- FIFO state: clock-ramp adjuster FIFO enable/reset/read-start/read-clock fields, calibrated/min/max/average level fields, active/error/reset-done state.
- Audio packet generator state: APG reset/enable/debug generator fields, audio stream ID, channel overrides, packet sources, audio CRC configuration/result/status, HBR/audio enable status, FIFO overflow status/clear, output active state, memory power state.
- Metadata engine state: hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission missed status/clear, memory power state.
- Video packet generator state: generic packet byte indexing/data access, frame and immediate update requests and pending bits for 15 generic packets, generic enable/status, memory power state, ISRC data access, MPEG info payload fields.
- SYM32 video/SDP state: encoder enable/status, reset/tuning flags, video FIFO controls, MSA double buffering, pixel format/depth/compression, MSA attribute words, hblank control, GSP transmission controls and pending/deadline status, SDP stream/audio control, metadata packet scheduling, MSA/VBID scheduling, stream enable/status, panel replay optimization, video CRC control/results/status, and memory power.
- DPHY state: link enable/mode/stream count, active/hibernate/idle/fec/alt/sat status, stream allocation table update, per-VC rate fields, per-VC stream source/encryption/slot-count fields, training pattern and PRBS/custom pattern fields, error bits, symbol override fields for streams 0-3, and CRC configuration/status/count.
- DCHVM state: host VM init request, clock-gating mode controls, GPUVM retention power request/force/status fields, RIOMMU prefetch and power status fields, and partial RIOMMU status fields.

## Dependencies

This header depends on the larger generated AMDGPU register header convention:

- Register address macros are expected to live in companion `*_dcn_3_1_6_offset.h` or similarly generated files, not in this chunk.
- Consumers likely use generated register access tables and macros in AMD display code to pair register addresses with these shift/mask macros.
- Instance numbering is significant. For example, stream encoder 2 uses `APG2`, `DME8`, `VPG8`, and `DP_SYM32_ENC2`; stream encoder 3 uses `APG3`, `DME9`, `VPG9`, and `DP_SYM32_ENC3`. This mapping is implicit in names, not enforced by this header.
- DPHY/link instance naming is split: `DP_LINK_ENC0` pairs with `DP_DPHY_SYM320`, and `DP_LINK_ENC1` pairs with `DP_DPHY_SYM321`.
- Field widths must be inferred from masks. Multi-bit fields include selectors, line numbers, packet payload bytes, CRC values/counts, clock request modes, and memory power state encodings.

## Risks and Edge Cases

- Boundary incompleteness: this chunk starts after the first field shifts of `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13` and ends before the final mask for `DCHVM_RIOMMU_STAT0`. A per-file summary must merge adjacent chunks before claiming those registers are complete.
- Generated macro duplication by instance is intentional but high-risk for manual edits. `DP_SYM32_ENC2` and `DP_SYM32_ENC3`, plus `APG2/APG3`, `DME8/DME9`, `VPG8/VPG9`, and `DP_DPHY_SYM320/SYM321`, are structurally parallel; a single copy/paste or generation drift would affect only one hardware instance.
- `_SHIFT` and `_MASK` definitions must remain paired. The visible range has slightly more masks than shifts because the chunk begins after some shifts for the first partial register and ends before one mask for the last partial register.
- Several status/clear fields share registers with control fields, such as APG CRC done clear, APG FIFO overflow clear, metadata DB taken clear, and metadata transmission missed clear. Callers must use read-modify-write discipline appropriate to hardware clear semantics; this header does not encode those semantics.
- Wide masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, `0xFF000000L`, and `0xF0000000L` depend on unsigned 32-bit MMIO handling by consumers. The `L` suffix alone does not prevent sign or width mistakes if consumed through the wrong type.
- Pending/status fields, such as GSP transmission pending, generic packet update pending, FIFO reset done, CRC done, and DCHVM prefetch done, may require polling and timeouts in driver code. No timeout or ordering information is represented here.
- DPHY test-pattern, symbol override, PRBS, and CRC fields are diagnostic or link-training sensitive. Misprogramming these fields can disrupt DisplayPort link training or stream symbol generation.
- Memory power fields appear across DP stream encoders, APG, DME, VPG, SYM32, and DCHVM. Coordinated power sequencing must come from external code.

## Unresolved Cross-Chunk References

- Previous chunk needed: the register comment and earlier shifts for `DP_SYM32_ENC1_DP_SYM32_ENC_SDP_GSP_CONTROL13` occur before line 51951. This chunk only contains later shifts and all masks for that register.
- Previous chunks likely contain the earlier `DP_SYM32_ENC1` address-block marker and the complete `GSP_CONTROL0`-`GSP_CONTROL12` sequence; this chunk only shows the tail of encoder instance 1.
- Next chunk needed: `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` appears immediately after line 54369 and is required to complete the visible `DCHVM_RIOMMU_STAT0` field pair.
- Next chunk likely continues into `dc_perfmon_dc_perfmondebugind` beginning with `PERFMON_DEBUG_ID`, which is outside this requested range.
- Semantic validation requires companion offset/address headers and consumer code that uses these generated names; this chunk alone cannot prove register address mapping, access width, polling behavior, clear-on-write behavior, or reset defaults.


### chunk_f400b9594eff_0023 lines 54370-56975

# Chunk Research: chunk_f400b9594eff_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 54370-56975

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains C preprocessor constants and register/address-block comments only. There are no functions, structs, variables, runtime statements, loops, branches, or conditional compilation blocks in this range.

The range starts with the final visible mask for `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK`, then covers display performance monitor debug fields, legacy VGA sequencer/CRT/graphics/attribute indexed registers, a broad set of Azalia/HDA F2 codec endpoint fields, audio descriptor and sink-info blocks, Azalia CRC result blocks, input endpoint and root codec fields, stream latency/debug blocks for streams 0-15, a complete `AZF0ENDPOINT0_*` endpoint block, and the beginning of `AZF0ENDPOINT1_*` through `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2__SUPPORTED_FREQUENCIES_MASK`.

## APIs And Data Defined

The public surface is 2,058 `#define` constants. Macro names encode register block, register, field, and whether the value is a bit shift or bit mask:

- `_SHIFT` constants give the bit position used to pack or extract a hardware register field.
- `_MASK` constants give the field mask as an `L`-suffixed hexadecimal literal.
- Full-register fields use masks such as `0xFFFFFFFFL`; byte and nibble fields use lane masks such as `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, or `0x0000000FL`; high-bit flags use values such as `0x80000000L`.

Major groups in this chunk:

- `dc_perfmon_dc_perfmondebugind`: `PERFMON_DEBUG_ID`, eight low/high performance counter pairs for clocks 0-7, counter event selectors, event start/stop enables, and per-clock/perf-counter off bits.
- `vga_vgaseqind`, `vga_vgacrtind`, `vga_vgagrphind`, and `vga_vgaattrind`: legacy VGA sequencer, CRT controller, graphics controller, and attribute controller fields. These include reset, dot clock/shift, map enable, font select, chain/odd-even mode, horizontal and vertical timing fields, cursor location/control, display pitch/start, line compare, underline, text skew, graphics set/reset, read/write mode, color compare, plane enable, DAC/palette attributes, overscan, pixel panning, and color select fields.
- `azendpoint_f2codecind`: output codec F2 converter and pin fields, including converter format, channel/stream ID, digital converter control, stripe control, ramp rate, GTC embedding, audio widget capabilities, supported rates/formats, pin connection/default configuration, speaker/channel allocation, ACP data, audio descriptor data, multichannel enables, lipsync, HBR, sink-info selectors, IEC 60958 channel-status override bytes, association info, digital output status, LPIB snapshot/counter fields, coding type, format-changed status, wireless display identification, remote keepalive, and pin capability parameters.
- `azendpoint_descriptorind`: `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing max channels, supported frequencies, descriptor byte 2, and for descriptor 0 a stereo-frequency byte lane.
- `azendpoint_sinkinfoind`: manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` byte lanes.
- `azf0controller_azinputcrc0resultind`, `azf0controller_azinputcrc1resultind`, `azf0controller_azcrc0resultind`, and `azf0controller_azcrc1resultind`: CRC result fields for channels 0-7 in each input/output CRC result block.
- `azinputendpoint_f2codecind`: input-side F2 converter/pin fields for converter format, stream/channel IDs, digital converter control, capabilities, rates/formats, input pin controls, multichannel input enables, HBR, LPIB snapshot/counter fields, input status control, infoframe fields, channel status low/high, and input pin capability parameters.
- `azroot_f2codecind`: root/function codec parameters and controls, including vendor/device ID, revision, subordinate node counts, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported rates/formats, and power states.
- `azf0stream0_streamind` through `azf0stream15_streamind`: repeated stream debug fields for FIFO size, latency counter control, worst-case latency, cumulative latency, cumulative request count, and stream debug selection.
- `azf0endpoint0_endpointind`: full endpoint 0 F0 codec converter/pin schema, including converter debug/capabilities, format, stream/channel ID, digital converter controls, supported formats/rates, stripe/ramp/GTC fields, pin capabilities, unsolicited response, pin sense, output enable, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel controls, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, default configuration, channel-status overrides, association info, digital output status, LPIB, coding type, format-change, wireless display ID, remote keepalive, audio enable status, and audio enable/disable/format-change interrupt status fields.
- `azf0endpoint1_endpointind`: beginning of the same F0 endpoint schema for endpoint 1, from converter pin debug through the visible part of audio descriptor 2.

## Control Flow

There is no executable control flow in this header range. The only structure is textual: address-block comments group register families, register comments introduce a register, and subsequent macro definitions enumerate field positions and masks.

The implied external control flow is in AMD display/audio code that includes this header with the matching register offset header, selects an indexed block or MMIO register, reads or writes a 32-bit value, then uses these `_SHIFT` and `_MASK` constants to compose or decode fields. This chunk does not include the accessor macros, indirect-index selection sequence, polling loops, interrupt handlers, or register write ordering.

## State And Data Effects

This chunk allocates no storage and directly mutates no software or hardware state. The macros describe hardware-visible state that consumers may read or program elsewhere:

- Display debug/performance state: per-clock performance counters, event selectors, and counter-disable bits.
- VGA compatibility state: text/graphics mode programming fields, timing fields, cursor fields, display start/pitch fields, palette/attribute fields, and plane/color selection fields.
- Azalia/HDA output state: converter audio format, stream/channel binding, digital converter status/control bits, supported format/rate capability registers, pin presence/capability data, HDMI/DP speaker/channel allocation, ACP and audio descriptor payloads, sink identification bytes, hot-plug/audio enable state, channel-status override bytes, LPIB snapshot counters, coding type, wireless-display ID, keepalive, and endpoint interrupt status.
- Azalia/HDA input state: input converter format and stream binding, input pin status, multichannel input enables, HBR, infoframe fields, channel status, and input capability data.
- Azalia controller diagnostics: CRC results for input and output channel groups, FIFO sizing, latency counters, cumulative request/latency counters, and per-stream debug fields.

Any runtime effects, synchronization requirements, or hardware side effects occur in consumers that use these constants for register operations, not in this file slice itself.

## Dependencies

This chunk depends on generated naming and value consistency across the DCN 3.1.6 ASIC register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` is the companion address/offset source; this `_sh_mask` file supplies only bit positions and masks.
- AMD DC/DM register helper macros are expected to combine address constants from offset headers with `_SHIFT`/`_MASK` constants from this header.
- Address-block comments such as `azendpoint_f2codecind`, `azf0streamN_streamind`, and `azf0endpointN_endpointind` imply indirect register spaces, but the selector/index mechanism is outside the chunk.
- The field layouts reflect external hardware/interface contracts: VGA indexed registers, HDA/Azalia codec verbs/registers, HDMI/DisplayPort audio metadata, ACP packets, IEC 60958 channel status, LPIB counters, and DCN stream/endpoint diagnostics.

No local includes or helper definitions are visible in this chunk.

## Risks And Invariants

- The range starts mid-register: only `DCHVM_RIOMMU_STAT0__HOSTVM_PREFETCH_DONE_MASK` is visible for `DCHVM_RIOMMU_STAT0`; its matching shift and peer fields are before this chunk.
- The range ends mid-register group: `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2` is missing its trailing `DESCRIPTOR_BYTE_2_MASK` inside this range, and later endpoint 1 registers continue after the chunk.
- Shift/mask pairs must remain aligned. A mismatch can compile cleanly while producing incorrect MMIO bit updates.
- Repeated schemas are vulnerable to copy or generation errors in endpoint/stream numbers. `azf0stream0` through `azf0stream15` and `AZF0ENDPOINT0`/`AZF0ENDPOINT1` have near-identical field shapes, so a wrong digit in a consumer macro name would target the wrong logical stream or endpoint.
- Masks with bit 31 set, especially `0x80000000L` and full-register `0xFFFFFFFFL`, should be treated as unsigned 32-bit hardware bit patterns by consumers; signed arithmetic assumptions would be risky on platforms where `long` width/sign behavior matters.
- Some macro names contain repeated suffix words by convention, such as `...__AUDIO_ENABLED_MASK_MASK`, where the field is named `AUDIO_ENABLED_MASK` and the macro suffix is also `_MASK`. Consumers and scripts should parse from the final `__FIELD_...` boundary rather than assuming a single `MASK` token.
- The VGA and HDA/Azalia constants are hardware contract values. Manual edits to names, literal suffixes, masks, shifts, or ordering can silently break register programming while preserving C syntax.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `DCHVM_RIOMMU_STAT0` definition and the preceding DCHVM address block.
- Later chunk context is needed for the rest of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR2`, descriptors 3-13, and the remaining endpoint 1 pin, sink, multichannel, LPIB, format, keepalive, audio-enable, and interrupt fields.
- The matching offset/index constants are outside this chunk, so exact register addresses and indirect indices are unresolved here.
- Runtime users of these macros, including register accessor APIs, locking, sequencing, interrupt handling, polling, and hardware workarounds, are not visible in this generated header slice.


### chunk_ab8b12dd0dca_0024 lines 56976-59352

# Chunk Research: chunk_ab8b12dd0dca_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 56976-59352

## Scope

This chunk is a generated AMD DCN 3.1.6 register shift/mask header slice. It contains only preprocessor constants and register-heading comments; it defines no functions, structs, enums, storage, or executable control flow.

The range is focused on Azalia HDMI/DisplayPort audio codec endpoint indirect registers. It begins at the last mask for endpoint 1 audio descriptor 2, then covers the rest of endpoint 1 pin/audio status fields, complete endpoint 2-4 converter and pin-control field definitions, and the beginning of endpoint 5 through the first two `SINK_INFO7` shifts.

## APIs And Data Defined

The chunk contributes the generated field API used by AMD register helpers:

- `<REGISTER>__<FIELD>__SHIFT` constants describe field bit positions.
- `<REGISTER>__<FIELD>_MASK` constants describe the field bit masks in the 32-bit register value.

The visible register families are:

- Endpoint 1 pin-control tail: audio descriptors 2-13, multichannel enable/mute/channel-id controls, lipsync response, HBR capability/enable, sink manufacturer/product/port/description fields, hot-plug audio enable, forced unsolicited response payload, default pin configuration, IEC 60958 channel-status overrides, association info, digital output status, LPIB snapshot/current/timer, coding type, format-change status/ack/reason/response, wireless display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status.
- Endpoint 2, endpoint 3, and endpoint 4 complete repeated blocks: converter debug, converter widget capabilities, converter format, channel/stream id, digital converter flags, supported stream/rate/size capabilities, stripe and ramp controls, GTC embedding/debug/counter deltas, pin widget/capability parameters, unsolicited response, pin sense, widget control, speaker allocation, ACP data, audio descriptors 0-13, sink info, hot plug, default configuration, channel-status overrides, LPIB, coding, format-change, keepalive, and audio interrupt/status fields.
- Endpoint 5 partial block: converter debug/capabilities/format/digital/GTC fields, pin parameters, unsolicited/pin/widget/channel/ACP/audio descriptor fields, multichannel enable, lipsync/HBR, and sink info 0 through partial sink info 7.

These macros are not a user-facing C API, but they are part of the low-level compile-time API consumed by generated `SF(...)`, `FN(...)`, and register read/write helper tables. The companion offset/header data provides the endpoint index/data registers and indirect register addresses; this file provides only bit layout.

## Control Flow

There is no direct control flow in this slice. Runtime flow is implied by consumers that program Azalia audio:

- Resource construction for DCN 3.1.6 includes this header through `dcn316_resource.c`, builds `audio_regs[]`, `audio_shift`, and `audio_mask`, and constructs audio instances with `dce_audio_create()`.
- Driver audio code selects an audio endpoint instance, writes an Azalia indirect register index, and reads or updates the endpoint data register using the shift/mask pair for the requested field.
- Hardware sequencing outside this header decides when to update converter format, stream/channel ids, digital converter flags, multichannel state, HBR, hot-plug/audio enable, LPIB snapshots, unsolicited responses, and interrupt status/ack fields.

Endpoint 2-4 are complete repeated units in this chunk, so their register programming flows can be understood locally at the field-layout level. Endpoint 1 and endpoint 5 depend on adjacent chunks for the full per-endpoint register set.

## State And Data Effects

The macros are compile-time constants and mutate no C state by themselves. When used by register helpers, they describe hardware state in the Azalia audio endpoint block:

- Converter state: number of channels, bits per sample, sample rate base/divisor/multiple, stream type, stream id, channel id, digital converter enable/status flags, channel count, keepalive, supported formats/rates, stripe capability/control, ramp rate, and GTC presentation time embedding/counter deltas.
- Pin capability and response state: widget capabilities, pin capabilities, unsolicited response tag/enable, pin sense, widget output enable, speaker allocation/channel fields, ACP packet data, audio descriptors, HBR capability/enable, lipsync values, and EDID-like sink identity/description fields.
- Routing and stream metadata state: multichannel enable/mute/channel-id maps, default pin configuration, IEC 60958 channel-status override bytes, coding type, LPIB position/snapshot/timer fields, and wireless display identification.
- Event and status state: hot-plug audio enable, forced unsolicited response payload/trigger, format changed flag/ack/reason/response, remote keepalive capability/enable, audio enable status, and audio enabled/disabled/format-changed interrupt flag/mask/type fields.

Several fields are status, capability, or event/ack bits rather than ordinary configuration bits. Correct behavior depends on driver code using the masks with the appropriate read/write semantics from hardware documentation.

## Dependencies

- The file-level include guard and SPDX header are outside this line range.
- Register offsets and base indices for DCN 3.1.6 live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`.
- DCN 3.1.6 display resource code includes this header in `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`; that file defines audio register arrays for instances 0-6, exposes `num_audio = 5` in resource caps, and creates audio objects via `dce_audio_create()`.
- The actual audio programming logic and common audio register macros are outside this chunk, notably under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`.
- The numeric values are generated hardware contract data. Validation requires the ASIC register specification or the generator source, neither of which is visible in this chunk.

## Risks And Invariants

- The chunk starts and ends mid-register. Line 56976 is only the `DESCRIPTOR_BYTE_2_MASK` for endpoint 1 audio descriptor 2, while line 59352 stops before the remaining endpoint 5 `SINK_INFO7` shifts/masks and `SINK_INFO8`.
- Repetition is high-risk: endpoint 2, 3, 4, and 5 definitions differ mainly by endpoint number, so a single copied endpoint prefix, field name, shift, or mask error can silently target the wrong audio endpoint or bitfield.
- The shift/mask pairs must stay consistent with each other and with the matching indirect register offset names. Mismatches can compile successfully but pack or decode the wrong hardware bits.
- Many fields use tightly packed HDA/Azalia semantics: channel ids are 4-bit nibbles, description bytes are 8-bit lanes, default configuration uses several adjacent 4/6/2-bit fields, and interrupt status fields separate flag, mask, and type bits. Callers must bound values before packing.
- Status/capability fields such as `*_CAPABILITY`, `*_PRESENT`, `*_STATUS`, `PIN_SENSE`, `AUDIO_ENABLE_STATUS`, and interrupt flags should not be treated as freely writable configuration.
- Event/ack fields such as forced unsolicited response, format change acknowledgement, LPIB snapshot lock, and GTC counter clear/change indicators may require specific write-one or ordered read/write behavior outside this header.

## Unresolved Cross-Chunk References

- Endpoint 1 converter fields and the beginning of endpoint 1 audio descriptor 2 are before this chunk.
- Endpoint 5 sink info 7 masks, sink info 8, hot-plug/default/multichannel2/channel-status/LPIB/coding/format/keepalive/audio status fields, and later endpoints are after this chunk.
- The companion offset definitions and endpoint indirect index/data register definitions are outside this chunk.
- The higher-level audio implementation that interprets these fields, handles HDA/Azalia verbs, updates sink information, and sequences interrupt acknowledgements is outside this generated header.
- The generator or hardware register specification needed to prove field semantics and read/write access classes is not present in the requested range.


### chunk_a9f0c305cffb_0025 lines 59353-61674

# Chunk Research: chunk_a9f0c305cffb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 59353-61674

## Scope

This chunk is a data-only slice of the generated DCN 3.1.6 register shift/mask header. It contains C preprocessor constants for Azalia/HDA audio codec endpoint bitfields, mostly under `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` register groups.

The requested range starts inside the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO7` block, covers the tail of endpoint 5, all visible endpoint 6 and endpoint 7 output-codec pin/converter field definitions, and then covers input endpoint 0 through most of input endpoint 3. It ends one line before the final mask for `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`, so the chunk is not a standalone syntactic or semantic unit.

There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range. The visible content is comments naming register blocks plus 2,033 `#define` constants ending in `__SHIFT` or `_MASK`.

## APIs And Data Defined

- The public surface is a large macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the bit position of a hardware register field; each `_MASK` macro gives the already-positioned bit mask used to extract or update that field.
- The visible endpoint prefixes are `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, `AZF0INPUTENDPOINT1`, `AZF0INPUTENDPOINT2`, and `AZF0INPUTENDPOINT3`.
- Endpoint 5 is partial in this chunk. Visible endpoint 5 blocks cover sink description bytes 12-17, hot-plug control, unsolicited-response forcing, configuration defaults, multichannel-enable high lanes, multichannel mode, IEC 60958 channel-status override registers 0-8, association info, digital output status, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status.
- Endpoint 6 and endpoint 7 are complete output endpoint repetitions in this range. Each includes converter debug/capability/format/channel-stream/digital-converter fields, stream format and size-rate capability fields, stripe/ramp/GTC controls, pin widget and pin capability fields, unsolicited response, pin sense, widget control, speaker/channel allocation, ACP data, audio descriptors 0-13, multichannel enable groups, lipsync/HBR response fields, sink info 0-8, hot-plug, unsolicited-response force, configuration defaults, channel-status overrides, association info, digital output state, LPIB, coding type, format-changed, wireless-display, remote-keepalive, and audio interrupt status.
- Input endpoint 0 through input endpoint 2 are complete repeated input endpoint groups in this chunk. They define input converter capability/format/stream/digital-converter fields and input pin capability, unsolicited-response, input pin sense, input widget control, multichannel enable groups, HBR, channel allocation, hot-plug, forced unsolicited response, configuration defaults, LPIB, input status, and infoframe fields.
- Input endpoint 3 begins at its address block and reaches `INPUT_STATUS_CONTROL__INPUT_ACTIVITY_UR_ENABLE_MASK` at the chunk end; its `INPUT_CL_CS_INFOFRAME_CHANGE_UR_ENABLE_MASK` and `INFOFRAME` fields continue after this range.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by DCN register access code and register-list macros.

The typical consumer flow is:

1. A DCN 3.1.6 source file includes `dcn_3_1_6_offset.h` and `dcn_3_1_6_sh_mask.h`.
2. Register helper macros paste a register and field name into the corresponding `__SHIFT` and `_MASK` macro names.
3. Read-modify-write helpers use the mask to clear or isolate a field, then use the shift to place a new value.
4. The resulting register value is written to the Azalia/HDA codec register selected by the matching `ixAZF0...` offset macro.

This chunk therefore affects control flow indirectly. Incorrect shifts or masks can cause later audio setup, hot-plug handling, stream formatting, channel allocation, HBR enablement, GTC embedding, unsolicited-response generation, LPIB snapshotting, or interrupt masking code to observe or program the wrong hardware bit.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state for AMD display audio endpoints.
- Consumer-visible hardware state includes converter format fields (`STREAM_TYPE`, `CHANNEL_COUNT`, `BITS_PER_SAMPLE`, `NUMBER_OF_CHANNELS`), channel/stream IDs, digital converter controls (`DIGITAL_ENABLE`, validity/user/content/copyright bits, non-audio and encoded packet controls), pin capabilities and widget controls, speaker/channel allocation, audio descriptor bytes, sink description bytes, hot-plug/audio enabled bits, forced unsolicited response payloads, configuration default fields, IEC 60958 channel status overrides, LPIB snapshots, coding type, format-change status, remote keepalive state, and endpoint interrupt flags/masks/types.
- Repeated endpoint instances carry the same field layout with different macro prefixes. Consumers rely on that prefix to select endpoint-local state while using a common programming model.
- The masks are pre-shifted register masks. A consumer that treats them as unshifted field-width masks would corrupt fields outside the intended bit range.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` directly includes `dcn/dcn_3_1_6_sh_mask.h` for DCN 3.1.6 DMUB/display register definitions.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`; it provides the `ixAZF0...` indexed-register offsets corresponding to these field definitions.
- The broader register-access stack depends on generated base-address data and AMD display MMIO helpers that combine register offsets, masks, and shifts into reads, writes, and field updates.
- Field semantics mirror long-lived Azalia/HDA audio register layouts also present in neighboring ASIC headers such as `dcn_3_1_4_sh_mask.h`, `dcn_3_2_0_sh_mask.h`, `dcn_3_5_0_sh_mask.h`, and DCE variants. Similarity is useful for comparison, but DCN 3.1.6 remains the contract for this ASIC.
- Hardware interpretation depends on the Azalia/HDA codec endpoint model, including output endpoints, input endpoints, converter widgets, pin widgets, unsolicited responses, IEC 60958 channel status, HBR audio, and HDMI/DP audio infoframes.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a numeric shift or mask can silently make later MMIO field updates target the wrong bits.
- Macro names are part of the API. Token-pasting register helpers require exact endpoint numbers, register names, field names, and suffixes.
- Shift/mask pairs must agree. For example a field at shift `0x1f` must pair with a high-bit mask such as `0x80000000L`; mismatches compile but corrupt bitfield access.
- Repeated endpoint blocks must remain instance-consistent. Copying an endpoint 6 definition under endpoint 7, or an input endpoint definition under an output endpoint prefix, would compile in many cases but select the wrong hardware endpoint.
- Some fields intentionally use full-register masks such as `0xFFFFFFFFL`, while others are sparse single-bit or multi-bit masks. Validation should compare field shape against the register specification rather than assuming uniform widths.
- Chunk-local analysis sees two split register blocks: endpoint 5 sink info starts before this range, and input endpoint 3 input-status/infoframe definitions continue after this range.
- Since this is generated hardware-interface data, manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 59353 contain the start of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_SINK_INFO7` and earlier endpoint 5 register groups.
- Line 61675 contains the missing `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL__INPUT_CL_CS_INFOFRAME_CHANGE_UR_ENABLE_MASK`; subsequent lines contain the endpoint 3 infoframe fields and later input endpoints.
- The include guard, license header, earlier Azalia controller/stream/root-codec definitions, and closing `#endif` are outside this range.
- The matching `ixAZF0...` register offsets are outside this chunk in `dcn_3_1_6_offset.h`; this range cannot by itself prove that every field block has a corresponding address macro.
- Actual read/write call sites and register-table initializers are outside this generated header, so the chunk identifies available field APIs but not every runtime path that consumes them.


### chunk_992bfbecab79_0026 lines 61675-62727

# Chunk Research: chunk_992bfbecab79_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 61675-62727

## Scope

This chunk is the final slice of the generated DCN 3.1.6 shift/mask header. It contains preprocessor constants for Azalia F0 codec input endpoint register fields. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range begins in the tail of `AZF0INPUTENDPOINT3` input status/infoframe definitions, then covers complete repeated field definitions for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7`. It ends with the file-level `#endif`.

## APIs And Data Defined

The exported API surface is a set of `#define` constants named:

- `AZF0INPUTENDPOINTn_<REGISTER>__<FIELD>__SHIFT`
- `AZF0INPUTENDPOINTn_<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 32-bit Azalia/HD Audio codec input endpoint registers. Consumers combine the matching `__SHIFT` and `_MASK` definitions with the register offsets from the paired `dcn_3_1_6_offset.h` file to extract or program individual fields.

Visible register families include:

- Endpoint 3 tail: `INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL` final mask and `INPUT_PIN_CONTROL_INFOFRAME` fields.
- Endpoint 4 through endpoint 7 converter fields: debug, audio widget capabilities, converter format, channel/stream ID, digital converter control, stream format capabilities, and supported size/rate capabilities.
- Endpoint 4 through endpoint 7 pin parameter fields: audio widget capabilities and pin capabilities such as impedance sense, jack detection, HDMI/DP capability, VREF control, and EAPD capability.
- Endpoint 4 through endpoint 7 pin control fields: unsolicited response enable/force, input pin sense, widget input enable, multichannel enable banks, HBR response, channel allocation, hot-plug/audio enable, configuration default, LPIB snapshot/data/timer snapshot, input status, and infoframe fields.

The repeated endpoint blocks use the same field layout with only the endpoint number changed. Common patterns include:

- Audio widget capability fields at low bits for channel capability, amplifier presence, format/stripe/processing capabilities, unsolicited response capability, connection list, digital/power/LR-swap flags, delay bits at `0x10`, and type bits at `0x14`.
- Converter format fields for number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Digital converter fields for `DIGEN`, validity/configuration/pre-emphasis/copyright/non-audio/professional/level flags, channel status `CC`, and `KEEPALIVE`.
- Multichannel enable registers split channels 0-3 and 4-7 into enable, mute, and 4-bit channel-id fields.
- Infoframe fields for channel count, channel allocation, byte 5, and validity.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor range contains no conditional branches except that the final line closes the file's include guard with `#endif`.

The only meaningful ordering is generated register-map order:

1. Finish endpoint 3 input status/infoframe field definitions.
2. Define the `azf0inputendpoint4_inputendpointind` address block.
3. Define the same converter and pin field groups for endpoints 4, 5, 6, and 7.
4. Close the header include guard.

Runtime sequencing, polling, interrupt handling, and register read/write decisions are all in consumers of this header.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, read registers, write registers, take locks, or mutate driver state.

The constants indirectly affect hardware behavior when AMDGPU display/audio code uses them with register access helpers. Incorrect values here could cause code to read or write the wrong bitfields for HDMI/DP audio input endpoints, including stream format reporting, digital converter state, jack/presence status, unsolicited response generation, hot-plug/audio enable state, multichannel mapping, HBR capability, LPIB snapshots, and infoframe status.

Because masks and shifts are separate macros, the core invariant is that every field's mask matches its shift and width. For example, 1-bit flags use single-bit masks at the shifted position, 4-bit channel IDs occupy nibble masks, and full-register payloads such as stream formats or LPIB use `0xFFFFFFFFL`.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h` supplies the matching register address macros for these field definitions.
- AMDGPU DCN display/audio code includes generated ASIC register headers through the DCN 3.1.6 register tables and uses these macros with register read/modify/write helpers.
- Azalia/HD Audio and HDMI/DisplayPort audio programming code supplies the semantic interpretation of fields such as channel allocation, HBR enable, unsolicited response payloads, and LPIB state.
- The file depends on generated-header naming consistency: endpoint number, register name, field name, and `__SHIFT`/`_MASK` suffixes must match consumer macro expansion patterns.
- Hardware register database generation is an external dependency. This source slice alone cannot prove that a mask value matches the ASIC specification.

## Risks And Invariants

- Boundary risk: line 61675 is only the final `_MASK` macro for endpoint 3 `INPUT_STATUS_CONTROL`; the corresponding register comment, earlier shifts, and earlier masks are before this chunk.
- Boundary risk: this chunk starts in endpoint 3 and then moves into endpoint 4, so tools that expect every chunk to begin at a register-group boundary need cross-chunk context.
- The repeated endpoint 4-7 blocks are highly similar. A generation or copy error can be hard to see because only the endpoint number should differ across most lines.
- Mask/shift pairing is critical. A correct mask with a wrong shift, or a correct shift with a wrong mask width, would corrupt field extraction and register programming.
- Some masks span high bits, such as `INFOFRAME_VALID_MASK` and `PRESENCE_DETECT_MASK` at `0x80000000L`; signed or width-sensitive handling in consumers must keep these values as unsigned-style bit masks.
- Multichannel enable fields pack multiple logical channels into one register. Any off-by-nibble mask or shift can remap, mute, or enable the wrong audio channel.
- Hot-plug and unsolicited response fields can affect event delivery. Incorrect values could produce missed audio hot-plug/status notifications or spurious unsolicited responses.
- LPIB and snapshot fields expose position/timer state. Wrong full-width masks or lock/wrap-count masks would break stream-position reporting.
- This header only defines field layouts. Correct behavior still depends on the matching offset header and the consumer code using the correct endpoint instance.

## Unresolved Cross-Chunk References

- The earlier endpoint 3 definitions, including the start of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`, are before this chunk.
- The file license, include guard opening, and all prior register blocks are outside this range.
- Register offsets for all visible fields are in the paired offset header, not in this shift/mask chunk.
- Consumer-side read/write helpers, audio endpoint selection, interrupt routing, polling loops, and hardware sequencing are outside this file.
- The chunk ends at the final `#endif`; there are no later in-file field definitions to resolve after endpoint 7.

