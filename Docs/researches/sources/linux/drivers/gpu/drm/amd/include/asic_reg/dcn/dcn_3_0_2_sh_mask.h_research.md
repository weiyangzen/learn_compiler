# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f79960722d09_0001: lines 1-2452
- chunk_179708b92139_0002: lines 2453-4729
- chunk_47c100351997_0003: lines 4730-7205
- chunk_f3221e725403_0004: lines 7206-9818
- chunk_d86e5188bbe0_0005: lines 9819-12330
- chunk_76a92cde88a6_0006: lines 12331-14852
- chunk_d709dd837ab6_0007: lines 14853-17362
- chunk_c1d14ce6c082_0008: lines 17363-19875
- chunk_2b30bbc57e51_0009: lines 19876-22383
- chunk_dc3223d77476_0010: lines 22384-24907
- chunk_b7054b0341a3_0011: lines 24908-27458
- chunk_f375300bc1c5_0012: lines 27459-29928
- chunk_98286c6035ab_0013: lines 29929-32326
- chunk_4fff74fb92ee_0014: lines 32327-34702
- chunk_8ce8e19aedb6_0015: lines 34703-37101
- chunk_e02df4207671_0016: lines 37102-39499
- chunk_432222eecc96_0017: lines 39500-41924
- chunk_e631e774360e_0018: lines 41925-44306
- chunk_45f455bc9036_0019: lines 44307-46782
- chunk_3220df924556_0020: lines 46783-49309
- chunk_5ed88d9f32f3_0021: lines 49310-51818
- chunk_1c2eca21baca_0022: lines 51819-54393
- chunk_e215a312ebb5_0023: lines 54394-56951
- chunk_825f4c6a71cf_0024: lines 56952-59324
- chunk_40acd262ad27_0025: lines 59325-61627
- chunk_a061abb28b11_0026: lines 61628-62433

## Synthesized Findings

### chunk_f79960722d09_0001 lines 1-2452

# Chunk Research: chunk_f79960722d09_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 1-2452

## Scope

This chunk is the opening portion of an AMD DCN 3.0.2 generated register shift/mask header. It contains the license block, include guard start, and 2,164 `#define` constants covering 240 register names through the first part of `DMCU_INTERRUPT_STATUS`.

The file does not define executable code. Its API surface is a set of preprocessor constants named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed by AMDGPU display code to pack, unpack, and modify memory-mapped display-controller register fields.

## APIs And Data Defined

The visible address blocks are:

- `dce_dc_mmhubbub_vga_dispdec` at line 25: legacy VGA memory, rendering, sequencer reset, mode, page, cache, interrupt/status, indexed VGA IO register, and D1-D6 VGA pipe-control field constants.
- `dce_dc_dccg_dccg_dispdec` at line 380: display clock generator controls, PHY pixel-clock resync, DP DTOs, DSCCLK/DPPCLK DTO parameters, reference/display/SOC/SYM clock gating, performance monitor controls, gate disable controls, OTG pixel-rate controls, audio DTOs, vsync counters, and PHY symbol-clock control fields.
- `dce_dc_dccg_dccg_dfs_dispdec` at line 1154: `DENTIST_DISPCLK_CNTL` fields for display-clock divider/change state.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` at line 1178 and `dcperfmon1` at line 1316: performance-counter selection, state, control, current value, high/low latch fields, and RBBM interface timeout/status fields.
- `dce_dc_dmu_dc_pg_dispdec` at line 1570: display power-gating domain config/status fields for domains 0-9 and 16-20, plus power-gating interrupt status/control fields.
- `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec` at line 1995: DMU-side `DC_PERFMON2` counter and value fields.
- `dce_dc_dmu_dmu_misc_dispdec` at line 2133: pipe disable, DMU clock, memory power, SMU interrupt, and deep-sleep force/allow fields.
- `dce_dc_dmu_dmcu_dispdec` at line 2188: DMCU control/status, firmware address/checksum fields, RAM access, ERAM/IRAM read-write controls, software/internal interrupt trigger/status, static-screen interrupt status/clear fields, and the first part of the main DMCU interrupt status register.

Representative register groups include `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MAIN_CONTROL`, `DP_DTO_DBUF_EN`, `DCCG_GATE_DISABLE_CNTL`, `OTG0_PIXEL_RATE_CNTL` through `OTG4_PIXEL_RATE_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_DTO_CTRL`, `DCCG_VSYNC_CNT_CTRL`, `DC_PERFMON[0-2]_*`, `RBBMIF_*`, `DOMAIN*_PG_*`, `DCPG_INTERRUPT_*`, `DMU_*`, and `DMCU_*`.

## Control Flow

There is no runtime control flow in this range. The only compile-time control is the include guard:

- `_dcn_3_0_2_SH_MASK_HEADER` is opened at lines 21-22.
- The matching `#endif` is outside this chunk because the full header continues to line 62,433.

Runtime behavior appears only in consumers outside this chunk. Typical display-driver register helpers use these constants to shift values into fields, mask fields out of register reads, or perform read-modify-write sequences against MMIO registers declared in sibling offset headers.

## State And Data Effects

This chunk mutates no state by itself. The constants describe hardware state surfaces:

- VGA compatibility state: page addresses, text/render modes, VGA cache behavior, pipe selection, interrupt status/clear bits, and indexed VGA data paths.
- Clocking state: DTO phase/modulo values, clock enable/gating, soft reset, DFS divider, PHY resync, pixel-rate source selection, and audio DTO selection.
- Performance-monitor state: counter selection, enable/clear/freeze controls, event selection, current values, and RBBM timeout reporting.
- Power-management state: per-domain power-gate config/status and interrupt clear/mask fields.
- DMU/DMCU state: microcontroller reset/enable/status, firmware memory ranges, RAM access paths, software/internal interrupt causes, static-screen interrupts, vblank interrupts, and DCPG power up/down interrupt reporting.

Several status and clear fields intentionally share bit positions and masks, for example `*_INT_OCCURRED` and `*_INT_CLEAR` aliases in `DCPG_INTERRUPT_STATUS`, `DMCU_SS_INTERRUPT_CNTL_STATUS`, and `DMCU_INTERRUPT_STATUS`. Consumers must treat these as hardware write-one-to-clear or status/clear aliases according to the register semantics, not as independent storage.

## Dependencies

This header depends on matching generated register address headers for the actual MMIO offsets. The constants here only provide bit positions and masks; they are not useful alone without register offset names and read/write helpers.

Likely consumers are AMDGPU DC/DCN display code that uses macro families such as register-field read/write helpers. Those consumers must pair each `_MASK` with the corresponding `_SHIFT` for the same `<REGISTER>__<FIELD>` name.

The values are hardware ABI data. They depend on the DCN 3.0.2 register specification and on the generator that emitted this file. The chunk also depends on the rest of this same header for additional address blocks and for the include guard close.

## Risks And Invariants

- Positional and textual accuracy are the main invariants. Any wrong hex value, shifted bit, renamed field, or mismatched `_SHIFT`/`_MASK` pair can make driver register programming target the wrong hardware bits.
- This is generated data. Manual formatting or deduplication is risky because repeated patterns across pipes, domains, and clocks are intentional hardware mappings.
- Some fields use identical masks for status and clear names. A simple duplicate detector could flag these incorrectly; they are meaningful aliases in interrupt registers.
- Many registers are pipe- or domain-indexed by name rather than by arrays, such as D1-D6 VGA controls, OTG0-OTG4 pixel-rate controls, power domains 0-9 and 16-20, and static-screen/vblank interrupt bits 1-6. Consumers must keep these name-based indexes aligned with the hardware instance being programmed.
- The include guard is opened but not closed in this chunk. Treating this range as a standalone header fragment would be syntactically incomplete.
- The chunk boundary cuts the `DMCU_INTERRUPT_STATUS` register definition before all masks are visible. In this range, `VBLANK3_INT_OCCURRED_MASK` is present at line 2452, but its clear-mask alias and the VBLANK4-VBLANK6 masks continue after the chunk.

## Unresolved Cross-Chunk References

- The remainder of `DMCU_INTERRUPT_STATUS` starts immediately after this range, followed by `DMCU_INTERRUPT_STATUS_1` and many later DCN 3.0.2 register blocks.
- The matching end of the include guard and any later address-block definitions are outside this chunk.
- The sibling register offset/address header for `dcn_3_0_2` is not visible here, so this chunk cannot confirm the numeric MMIO addresses associated with these field constants.
- The driver code that reads, writes, masks, clears interrupts, gates clocks, and controls DMCU/DMU state is outside this range.
- The generator source or hardware XML/register database used to produce this header is not visible, so the constants cannot be independently derived from this chunk alone.


### chunk_179708b92139_0002 lines 2453-4729

# Chunk Research: chunk_179708b92139_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 2453-4729

## Chunk Scope

This chunk is part of a generated AMD DCN 3.0.2 ASIC register shift/mask header. It contains preprocessor constants only; there are no C functions, structs, enums, runtime branches, or storage definitions in this line range. The exported API surface is a large set of `#define` macros named as:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`, giving the already-positioned bit mask for the field.

The chunk starts in the middle of `DMCU_INTERRUPT_STATUS` mask definitions for VBLANK3 through VBLANK6 and ends in the middle of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`, after the D1-D3 shift definitions.

## APIs And Macro Families

The macros in this chunk are consumed as compile-time register metadata by the AMD display driver, especially through `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which includes this header for DCN 3.0.2 resource tables. The direct API is therefore macro expansion rather than callable code.

Major DMCU interrupt/status families covered:

- `DMCU_INTERRUPT_STATUS_1`: OTG0-OTG5 range timing update status/clear bits, generic DMCU interrupt bits, and ABM2-ABM4 high-gain/low-speed/backlight update bits.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK`: host-facing enable bits for ABM0-ABM4, SCP, UC internal, and UC register read timeout interrupts.
- `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, and `_2`: microcontroller-facing enable bits for ABM, MCP, static screen, external software, power domain up/down, VBLANK, OTG range timing, VUPDATE without lock, and DRR V total reach interrupts.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `CONTINUE`, and `CONT2`: XIRQ routing select fields for the same interrupt classes, using two-bit fields packed through the register.
- `DMCU_INTERRUPT_STATUS_CONTINUE` and `DMCU_INTERRUPT_STATUS_2`: additional DMCU status/clear bits for DCPG domains 6-15, ABM5, static screen 7/8, OTG range timing, OTG V update no lock, and OTG DRR V total reach events.
- `DMCU_INT_CNT`, `DMCU_INT_CNT_CONTINUE`, and `DMCU_INT_CNT_CONT2` through `CONT4`: interrupt counters for VBLANK, static screen, ABM, and OTG-related interrupt classes.

DMCU mailbox/control families covered:

- `DC_DMCU_SCRATCH`: a 32-bit scratch register field.
- `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`: firmware checksum byte-position controls.
- `DMCU_UC_CLK_GATING_CNTL`: microcontroller clock gating controls.
- `MASTER_COMM_DATA_REG1` through `REG3`, `MASTER_COMM_CMD_REG`, and `MASTER_COMM_CNTL_REG`: host-to-DMCU communication payload, command, and status/interrupt fields.
- `SLAVE_COMM_DATA_REG1` through `REG3`, `SLAVE_COMM_CMD_REG`, and `SLAVE_COMM_CNTL_REG`: DMCU-to-host communication payload, command, and status/interrupt fields.

Perfmon and DPRX families covered:

- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`: status/clear bits for perfmon counter overflow/underflow/threshold events.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`: UC enable bits for perfmon interrupts.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`: two-bit XIRQ select fields for perfmon interrupts.
- `DMCU_DPRX_INTERRUPT_STATUS1`: status/clear bits for DPRX DPHY, AUX, training, MST allocation, CRC, FEC, PHY test, TPS, and wake events.
- `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1` and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`: UC enable and XIRQ route selection for the same DPRX events.

Display interrupt and timer families covered after the `dce_dc_dmu_ihc_dispdec` address block marker:

- `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `VSTARTUP`, `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and the beginning of `FLIP_AWAY`: packed display-pipe start-position fields, usually three bits per pipe at nibble-spaced shifts. `FLIP` and `FLIP_AWAY` include D1-D8 fields, while several others include D1-D6 in this chunk.
- `DC_GPU_TIMER_READ` and `DC_GPU_TIMER_READ_CNTL`: timer read value, trigger, status, and selector fields.
- `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE` through `CONTINUE22`: interrupt status bits for pipe V update, V startup, V ready, page flip, real-time counter, DMUB command, memory power state, AUX/I2C, DPHY, HPD sense, GSL, stream disable, DCPG domains, ABM0, OTG V update no lock, and DRR V total reach events. Many continuation registers use bit 31 as a `DISP_INTERRUPT_STATUS_CONTINUE<N+1>` chain indicator.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is at compile time:

1. The header guard from the file prologue controls whether the full header is included once.
2. Including translation units receive the macros for constant folding.
3. Register access helper macros elsewhere in the AMD display stack combine these `__SHIFT` and `_MASK` constants to pack or extract fields from MMIO register values.

The status/clear macro pairs imply a hardware interaction flow outside this file: read a status bit, write or set the matching clear bit at the same position, and optionally route/enable the interrupt via host/UC enable and XIRQ select registers. This chunk provides the bit metadata for that flow but does not implement it.

## State Model

No software state is allocated here. The represented state is hardware register state:

- DMCU interrupt occurrence and clear latches.
- Host and microcontroller interrupt enable masks.
- XIRQ interrupt route selectors.
- Interrupt counters for DMCU-visible events.
- DMCU communication mailbox data, command, and control bits.
- Perfmon and DPRX event latches.
- Display interrupt continuation-chain status bits.
- DC GPU timer read/control and per-pipe timer start positions.

Several registers expose paired `OCCURRED`/`CLEAR` or event/enable/select fields with identical shifts or matching two-bit route fields. Correctness depends on those relationships staying synchronized with the hardware register specification.

## Dependencies

This chunk has no local includes and does not depend on types or declarations. Its dependencies are external and generated-spec based:

- The file-level header guard and license are outside this chunk.
- Register address definitions are expected to live in the companion DCN 3.0.2 register-offset header, not in this chunk.
- Higher-level AMD DC register macros are expected to reference these definitions by token names, typically through mask/shift list macros and register field helper macros.
- `dcn302_resource.c` includes this header, making these constants part of the DCN 3.0.2 display resource build.
- The hardware specification is the authoritative dependency for bit positions; this chunk cannot validate them at runtime.

## Risks And Edge Cases

- The chunk starts and ends mid-register family. A merger must combine it with adjacent chunks to avoid treating `DMCU_INTERRUPT_STATUS` and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` as complete in this chunk alone.
- These are generated-style macros. Manual edits risk silent hardware programming errors because names and bit values are consumed by token concatenation and compile-time constants.
- Many status and clear fields intentionally share the same shift and mask. A naive duplicate detector could flag these as suspicious even though the naming indicates read/clear aliases.
- Some continuation registers reserve bit 31 for the next continuation status register. Missing or incorrect continuation bits could break interrupt-walk logic in consumers that follow the chain.
- The macros use `L`-suffixed hexadecimal literals. They should be treated as register-width constants; consumers must avoid sign-extension assumptions on platforms where `long` size differs.
- Several field groups are repeated across pipes, domains, or counters. Off-by-one mistakes in generated names such as OTG0 versus OTG1 or DCPG domain numbering would be hard to detect from this header alone.
- One field name visible in this chunk uses `REUEST` rather than `REQUEST` in `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT`; consumers may depend on the misspelled generated token.

## Unresolved Cross-Chunk References

- Lines before 2453 contain the beginning of `DMCU_INTERRUPT_STATUS`, including shifts and earlier masks for ABM, MCP, external software, SCP, UC, DCPG domain 0-5, and VBLANK1-2 fields. This chunk only finishes the VBLANK3-6 mask tail.
- Lines after 4729 finish `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` masks and define later `DISP_INTERRUPT_STATUS_CONTINUE23+` families. This chunk only includes D1-D3 `FLIP_AWAY` shifts.
- The file-level include guard close and any remaining register families are outside this chunk.
- Companion offset/address macros for the registers named here are outside this file or in adjacent generated headers.
- Runtime use sites for individual macros are not visible in this chunk; only the inclusion relationship to DCN 3.0.2 resource code was confirmed from the wider tree.


### chunk_47c100351997_0003 lines 4730-7205

# Chunk Research: chunk_47c100351997_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 4730-7205

## Scope And Role

This chunk is a generated-style AMD DCN 3.0.2 register shift/mask header slice. It does not define functions, structs, storage, or executable control flow. Its API surface is the set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, used by other AMDGPU display code to pack, unpack, program, acknowledge, and route hardware register fields.

The chunk begins in the middle of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` definitions and then covers interrupt status/destination fields, DMCUB region and mailbox registers, MCIF writeback and MMHUBBUB controls, DC perfmon registers, and Azalia audio stream/endpoint index/data fields. It ends at `AZALIA_AUDIO_DTO__AZALIA_AUDIO_DTO_PHASE__SHIFT`, so the associated masks and remaining audio DTO fields continue in a later chunk.

## APIs And Constants

- GPU timer continuation: the first visible lines finish `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` fields for D1-D8 flip-away start positions, with 3-bit lanes at offsets 0, 4, 8, 12, 16, 20, 24, and 28.
- Display interrupt status continuation registers: `DISP_INTERRUPT_STATUS_CONTINUE23`, `CONTINUE24`, and `CONTINUE25` expose status bits for DCPG power domains 16-21, DSC input underflow/core error/perfmon events, DMCUB timer/mailbox/general-data/fault events, MMHUBBUB warmup, and ABM2-ABM5 ready/backlight update events. `CONTINUE23` and `CONTINUE24` also include continuation bits to the next status register.
- Interrupt destination routing registers: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST` define one-bit routing fields for display, hub, timing, audio, AUX, HPD, DSC, and perfmon interrupts.
- DMCUB memory region programming: `DMCUB_REGION0/1/2/4/5/6/7_OFFSET`, corresponding `_OFFSET_HIGH`, and `_TOP_ADDRESS` registers define 40-bit-like split offsets and top-address fields with enable bits. `DMCUB_REGION3_CW0` through `CW7` add base, top, enable, offset, and high-offset fields for code-window-style subregions.
- DMCUB interrupt and fault interface: `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, and `DMCUB_INTERRUPT_TYPE` provide enable, write-ack, status, and type bits for timers, inbox/outbox readiness/completion, GPINT0-2, undefined address faults, instruction fetch faults, and data write faults. `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, `DMCUB_EXT_INTERRUPT_ACK`, `DMCUB_INST_FETCH_FAULT_ADDR`, `DMCUB_DATA_WRITE_FAULT_ADDR`, and `DMCUB_UNDEFINED_ADDRESS_FAULT_ADDR` expose extended interrupt and fault address payloads.
- DMCUB control and messaging registers: `DMCUB_SEC_CNTL`, `DMCUB_MEM_CNTL`, inbox/outbox base/size/read-pointer/write-pointer registers for channels 0 and 1, timer trigger/current/window registers, `DMCUB_SCRATCH0` through `SCRATCH15`, `DMCUB_CNTL`, `DMCUB_GPINT_DATAIN0/1`, `DMCUB_GPINT_DATAOUT`, `DMCUB_LS_WAKE_INT_ENABLE`, `DMCUB_MEM_PWR_CNTL`, and `DMCUB_PROC_ID`.
- MCIF writeback block: `MCIF_WB_BUFMGR_SW_CONTROL`, `MCIF_WB_BUFMGR_STATUS`, pitch, per-buffer status/status2 for buffers 1-4, arbitration, SCLK change, buffer Y/C base addresses and high-address bytes, VCE buffer-manager control, NB p-state control, clock gating, self-refresh, multi-level QoS, luma/chroma sizes, per-buffer resolution, DRAM speed-change duration, VMID, and minimum time-to-urgent fields.
- MMHUBBUB and VGAIF block: MCIF writeback watermark and p-state latency watermark fields, MMHUBBUB warmup address/config/control/status/VMID fields, SMU watermark request fields, WBIF0 outstanding counters and misc control, VGA split selection, memory power status/control, clock gating, soft reset, DMU interface error status, client unit IDs, VGAIF latency counter control, write-combine timeout, and MCIF outstanding counters.
- DC performance monitor blocks: `DC_PERFMON3_*` for MMHUBBUB perfmon and `DC_PERFMON4_*` for HDA/Azalia perfmon define counter control, counter control 2, counter state selectors for eight counters, perfmon control, run enable start/stop selectors, interrupt status/ack bits, counter value high/low fields, and read selectors.
- Azalia audio blocks: stream index/data windows for streams 0-7, endpoint index/data windows for endpoints 0-7, `AZ_CLOCK_CNTL`, `AZALIA_CONTROLLER_CLOCK_GATING`, and the first visible `AZALIA_AUDIO_DTO` field. Stream index registers include an 8-bit register index and write-enable bit; endpoint index registers expose a 14-bit index; data windows are full 32-bit payload registers.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time substitution: callers include this header and use each `_SHIFT` plus `_MASK` pair with register-access helpers to isolate or write hardware bitfields. Interrupt handling code will likely read status macros, select destination macros, acknowledge via ack macros, and then return to hardware-specific flow defined in other C files.

## State Model

The macros describe hardware-backed state, not C variables. Important state categories visible here are:

- Interrupt pending, enable, acknowledge, destination, and type bits for display, DMCUB, HPD/AUX, DSC, Azalia, and perfmon sources.
- DMCUB memory map, security/reset/fault state, mailbox ring buffer pointers, scratch registers, GPINT data, timers, and processor ID.
- Writeback buffer manager state including active/locked/overflow/disable flags, buffer tags, next/current buffer selection, current line counters, overrun flags, secure/TMZ flags, addresses, dimensions, pitch, and QoS/power behavior.
- MMHUBBUB warmup, watermark, p-state, power, clock-gating, reset, and error state.
- DC perfmon counter configuration, run state, interrupt status/acknowledge, counted values, and read multiplexing.
- Azalia audio stream/endpoint indirect register index/data windows and clock gating.

Most masks are one-bit flags, but this chunk also defines multi-bit fields that encode values such as offsets, addresses, window sizes, QoS levels, VMIDs, unit IDs, line counts, resolutions, performance event selectors, and audio register indices.

## Dependencies And Integration

This header depends only on the C preprocessor. Its consumers depend on exact naming compatibility with AMD register-access conventions and with companion generated headers that provide register addresses and possibly field-list macros. The visible constants are expected to pair with AMDGPU display helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, or similar macros elsewhere in the driver tree.

The chunk is tied to several hardware blocks:

- DC interrupt hierarchy and interrupt handler controller routing.
- DMU/DMCUB firmware control and mailbox communication.
- MMHUBBUB, DCHUB, HUBP, DPP, MPC, OPP, OPTC, OTG, DIG, DIO, HPD, AUX, DSC, WBIF, MCIF writeback, and Azalia audio.
- DC performance monitoring counters for MMHUBBUB and HDA/Azalia.

Because these are generated ASIC register definitions, the primary dependency is the hardware specification. Local C code will be brittle if any field width, shift, or name diverges from the address header or from the silicon register layout.

## Risks

- The chunk starts and ends inside broader register groups, so consumers must not treat this range alone as a complete register-definition unit.
- Generated names containing `MASK_MASK` are intentional for fields whose names already end in `_MASK`, for example watermark mask fields and perfcounter off-mask fields. Naive parsers that strip suffixes may collapse distinct identifiers incorrectly.
- Several fields are full-width `0xFFFFFFFFL`; signedness and literal width assumptions can matter if downstream code stores them in signed `long` or narrower integer types on nonstandard build targets.
- Interrupt status, ack, enable, and destination fields use similar names but have different semantics. Accidentally using a status mask where an ack or destination mask is required would compile cleanly and fail at runtime.
- Many repeated per-instance blocks differ only by instance number, especially OTG0-5, streams/endpoints 0-7, DMCUB code windows 0-7, and MCIF writeback buffers 1-4. Mechanical edits or generated-regeneration diffs can silently introduce off-by-one instance errors.
- Hardware fields controlling reset, security, memory power, clock gating, writeback buffer locks, and fault clearing are operationally sensitive. Incorrect programming could hang display firmware, lose interrupts, or corrupt writeback behavior.

## Unresolved Cross-Chunk References

- Lines before 4730 contain the start of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` and earlier display interrupt status definitions, needed to understand the complete timer/status chain.
- `DISP_INTERRUPT_STATUS_CONTINUE23` and `CONTINUE24` reference continuation bits to later status registers; the wider interrupt status chain spans other chunks.
- This chunk defines many `_DEST` routing masks but not the companion register addresses, interrupt-source enumeration, or handler logic that uses them.
- DMCUB register address definitions and higher-level mailbox/fault-handling code are outside this chunk.
- MCIF writeback, MMHUBBUB, perfmon, and Azalia address macros and programming sequences are outside this chunk.
- The range ends at `AZALIA_AUDIO_DTO__AZALIA_AUDIO_DTO_PHASE__SHIFT`; the remaining `AZALIA_AUDIO_DTO` fields and masks continue after line 7205.


### chunk_f3221e725403_0004 lines 7206-9818

# Chunk Research: chunk_f3221e725403_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 7206-9818

## Scope

This chunk covers 2,613 lines from the generated AMD DCN 3.0.2 register shift/mask header. It contains C preprocessor constants only: no functions, structs, executable statements, includes, or conditional compilation in this range.

The range starts inside the `AZALIA_AUDIO_DTO` register definition: line 7206 contains `AZALIA_AUDIO_DTO__AZALIA_AUDIO_DTO_MODULE__SHIFT`, while the paired phase shift and register comment are just before the chunk. It ends inside `HUBP1_DCSURF_ADDR_CONFIG`: line 9818 contains only the `NUM_PIPES_MASK`, with the remaining masks for `PIPE_INTERLEAVE`, `MAX_COMPRESSED_FRAGS`, and `NUM_PKRS` after the chunk.

The visible chunk contains 2,066 `#define` lines, mostly paired `__SHIFT` and `_MASK` macros.

## APIs And Data Surface

The API exposed by this chunk is a compile-time macro namespace used by AMDGPU display code to encode and decode memory-mapped register bitfields. Macro names follow the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the bit mask.

Major register/address-block groups visible here:

- Azalia/HDA audio controller fields: DTO setup, SOCCLK control, underflow filler sample, DMA snoop/isochronous controls, cyclic buffer sync, global/output/input payload capabilities, CRC control/result registers, and memory power control/status.
- Azalia F0 codec root and stream/endpoint index-data windows: root parameters, function controls, audio port connectivity, GTC group offsets, `AZF0STREAM8` through `AZF0STREAM15`, and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`.
- DCHUBBUB SDPIF and return path: SDPIF configuration/security levels, VM framebuffer/AGP/local HBM aperture registers, memory power state fields, return-path DCC configuration slots, CRC controls/results, and IO status fields.
- DCHUBBUB arbitration and timing: outstanding request limits, saturation/QOS forcing, DRAM state control, watermark sets A-D, global timer, surface check addresses, VTG controls, soft reset, clock control, DCFCLK control, performance measurement, timeout detection/interrupt status, fractional urgent bandwidth, and FMON controls.
- DC performance monitor 5 and 6 register fields: perfcounter control, counted-value type, per-counter state selection, perfmon state/report count, counter-off interrupt controls, interrupt status/ack bits, and high/low counter-value readback selectors.
- DCHUBBUB VM request interface: VM context 0-15 control and page-table base/start/end high/low registers, default address registers, fault control/status, and fault address.
- HUBP0/HUBPREQ0/HUBPRET0/CURSOR0_0 fields: surface format/tiling/viewports, request sizing, HUBP clock/power/measurement controls, surface pitch and addresses, flip controls and interrupts, surface-in-use tracking, TTU/QOS/preload timing, VM/TLB controls, prefetch/vblank/flip/nominal timing parameters, memory power status, return-line control/status, cursor position/size/hotspot/stereo/memory power, and DM data transport/QOS/status/software data fields.
- The start of HUBP1 surface configuration and address configuration fields.

Representative stateful hardware controls in this macro surface include interrupt `STATUS`/`ACK` fields, reset bits, clock enable/disable fields, memory power force/disallow bits, VM fault fields, surface flip pending/status bits, underflow indicators, CRC completion bits, and performance-counter active/status bits.

## Control Flow

There is no runtime control flow in the chunk. The only ordering is generated declaration order grouped by address-block comments. Runtime control flow is external: display driver code includes this header, then uses these constants with register read/modify/write helpers to construct masks, shift values, poll status bits, acknowledge interrupts, or program hardware registers.

The visible declaration sequence moves from the tail of the HDA Azalia controller block into Azalia codec root/stream/input-endpoint windows, then into DCHUBBUB SDPIF/return/arbitration/VM/perfmon blocks, then HUBP0 request/return/cursor blocks, and finally begins HUBP1.

## State And Ownership

This header owns no mutable state. The macros describe hardware register layout for DCN 3.0.2 ASIC blocks. The hardware state they name is owned by the GPU display engine and accessed elsewhere through AMDGPU/DC register access abstractions.

Important state categories represented by bitfields in this chunk:

- Audio engine state: Azalia DTO phase/module, DMA snoop and isochronous settings, payload capabilities, cyclic-buffer position/sync, stream/endpoint indirect index-data registers, CRC status/results, and audio memory power state.
- Memory and VM state: framebuffer/AGP/local HBM windows, VM context page-table addresses, VM default address, fault control/status/address, system aperture limits, and L1 TLB controls.
- Display hub arbitration state: QOS force fields, outstanding request limits, urgent bandwidth fractions, DRAM clock/self-refresh watermarks, timeout detection, performance measurement, and FMON state.
- Plane-fetch state for HUBP0/HUBPREQ0: surface formats, tiling, viewports, surface addresses and metadata addresses, flip sequencing, TTU/QOS deadlines, prefetch/vblank/flip timing parameters, and in-use/earliest-in-use address tracking.
- Cursor and DM data state: cursor enable/mode/format, address, size, position, hotspot, stereo selection, memory power, DM data address/size/repeat/update flags, QOS level, done/underflow status, and software payload data.

## Dependencies

The chunk depends on the generated register-header ecosystem under `drivers/gpu/drm/amd/include/asic_reg/dcn/`. It is meaningful only when paired with matching address-definition headers and driver code that knows the register names, address blocks, and hardware programming sequence.

Likely direct consumers include AMDGPU display core code using macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, field list initializers, or generated register tables. This chunk itself does not include those helpers, but its naming convention is designed for them.

Cross-file dependencies include:

- Register address headers that define the base register names corresponding to these `_SH_MASK` constants.
- DCN 3.0.2-specific resource, hubbub, hubp, cursor, VM, audio, and performance-monitor code that programs these fields.
- Hardware documentation or generator inputs that define the authoritative bit positions and masks.

## Risks And Edge Cases

- The chunk begins and ends on partial register definitions. A per-file merge must combine adjacent chunks before assessing completeness of `AZALIA_AUDIO_DTO` and `HUBP1_DCSURF_ADDR_CONFIG`.
- These constants are generated hardware ABI. Renaming a macro or changing a mask/shift value can silently break register programming even though the C compiler only sees integer constants.
- Many fields are write-one-to-clear or status/ack style, especially interrupt and underflow/fault fields. Incorrect external use can clear diagnostics or leave interrupts asserted.
- Paired high/low address fields, page-table start/end fields, and surface/meta-surface address pairs must be programmed consistently by consumers; this header cannot enforce ordering or atomicity.
- Several families repeat with numeric suffixes, such as VM contexts 0-15, streams 8-15, endpoints 0-7, surfaces/cursors, and watermark sets A-D. Copy/paste mistakes between instances are easy and may compile cleanly.
- Masks with wide values such as `0xFFFFFFFFL` and high-bit masks depend on unsigned-style handling in consuming code. Signed intermediate arithmetic or wrong register width assumptions would be risky.
- The file uses `L` suffixed constants. On Linux targets this is conventional for register headers, but external tooling that assumes plain 32-bit literals may need to normalize them.

## Unresolved Cross-Chunk References

- The `AZALIA_AUDIO_DTO` comment and `AZALIA_AUDIO_DTO_PHASE__SHIFT` macro are before line 7206; this chunk only contains the module shift and both masks.
- The enclosing `dce_dc_hda_azf0controller_dispdec` address-block comment starts before this range, so the first visible Azalia controller macros require previous-chunk context.
- The remaining `HUBP1_DCSURF_ADDR_CONFIG` masks and subsequent HUBP1 tiling/viewport/request fields are after line 9818.
- The actual register addresses, helper macros, and driver call sites are outside this chunk, so this report cannot prove which fields are actively used versus carried as generated definitions.
- The generator source or hardware XML/register database is not visible in this chunk; any discrepancy between mask and shift values must be checked against those upstream inputs or adjacent generated headers.


### chunk_d86e5188bbe0_0005 lines 9819-12330

# Chunk Research: chunk_d86e5188bbe0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 9819-12330

## Scope

This chunk is a generated AMD DCN 3.0.2 register field shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, or executable statements. The visible range contributes 2,107 `#define` macros, split into 1,056 `__SHIFT` constants and 1,051 `_MASK` constants.

The chunk starts inside the `HUBP1_DCSURF_ADDR_CONFIG` register field group, with the `NUM_PIPES` mask and all shifts for that register located before the requested range. It ends inside the `HUBPRET3_HUBPRET_MEM_PWR_CTRL` group, before the remaining masks for that register and subsequent `HUBPRET3` groups.

## APIs And Data Defined

The "API" provided here is a C preprocessor register-field namespace. Each macro follows the generated form:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the 32-bit MMIO register value.

Visible address blocks and register families are:

- Tail of `dce_dc_dcbubp1_dispdec_hubp_dispdec`: `HUBP1_DCSURF_*`, `HUBP1_DCHUBP_*`, `HUBP1_HUBP_CLK_CNTL`, `HUBP1_DCHUBP_VMPG_CONFIG`, and HUBP DCFCLK/DPPCLK measurement-window controls.
- `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`: `HUBPREQ1_*` surface pitch/address/meta-address, surface control, flip control, surface-in-use, expansion mode, TTU/QoS, DMDATA VM control, VM aperture/TLB, blanking, prefetch, vblank/flip/nominal delivery timing, cursor request settings, and HUBPREQ memory power fields.
- `dce_dc_dcbubp1_dispdec_hubpret_dispdec`: `HUBPRET1_*` retiming/control, DET/DMROB/PIXCDC memory power, read-line control/status, and interrupt fields.
- `dce_dc_dcbubp1_dispdec_cursor0_dispdec`: `CURSOR0_1_*` cursor control, address, size, position, hot spot, stereo, destination offset, memory power, and DMDATA fields.
- `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON7_*` performance counter/control/state/current-value fields.
- Equivalent complete `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` macro families for pipe/instance 2.
- Equivalent `HUBP3` and `HUBPREQ3` macro families for pipe/instance 3, plus the start of `HUBPRET3`.

The constants encode fields for several major display-pipe responsibilities: surface format, tiling, viewport, request sizing, hubp enable/blank/reset/underflow status, VM/TLB behavior, secure/TMZ and DCC surface attributes, flip scheduling, TTU/QoS timing, cursor programming, dynamic metadata, memory power gating, line interrupts, and perfmon counting.

## Control Flow

There is no direct control flow in this range. The macros affect runtime behavior only after inclusion by DCN 3.0.2 display code.

`sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header alongside `dcn_3_0_2_offset.h`. That resource file builds `hubp_shift` and `hubp_mask` tables with `HUBP_MASK_SH_LIST_DCN30(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN30(_MASK)`, then passes those tables into `hubp3_construct()`.

Runtime code in the HUBP implementations uses register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_UPDATE_4`, `REG_UPDATE_8`, `REG_GET`, `REG_READ`, and `REG_WAIT`. Those helpers combine:

- register offsets from the matching offset header and resource register lists,
- shift/mask values generated from this header,
- field names from shared `HUBP_MASK_SH_LIST_*` macros,
- caller-supplied state such as plane address, tiling, DCC/TMZ state, cursor metadata, VM aperture settings, and timing/QoS parameters.

Although this chunk shows instance-specific names such as `HUBP1_*`, `HUBPREQ2_*`, or `CURSOR0_2_*`, DCN302's common mask/shift structs are populated from instance-0 field names because the shift/mask layout is expected to be identical across pipe instances. The per-instance macros remain part of the generated public header surface and can be used by other direct register code or diagnostics.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its constants indirectly control MMIO state when consumed by register helper macros.

Important state surfaces represented in this range include:

- HUBP pipe state: blanking, disable/reset, VTG selection, no-outstanding-request status, timeout/underflow status and clear bits, clock gating status, and VM-page configuration.
- Surface state: pixel format, tiling mode, viewport geometry, pitch, primary/secondary luma and chroma base addresses, meta-surface addresses, in-use and earliest-in-use addresses, DCC enable/independent-block fields, and TMZ secure-surface bits.
- Flip/update state: flip type, stereosync behavior, immediate flip, pending status, flip interrupt mask/clear/ack/status, master update lock, GSL, and triple-buffer enable.
- VM and request scheduling state: VMID, system aperture low/high addresses, L1 TLB enable/access mode, DMDATA VM fault/underflow/late/done status, vblank/flip/nominal PTE/meta/VM timing, prefetch ratios, per-line delivery, TTU/QoS watermarks, and DRQ/PRQ/MRQ/CRQ expansion modes.
- Cursor state: enable/mode/pitch/size/position/hot spot/stereo, cursor surface address, cursor memory power, and DMDATA address/control/QoS/status/software-data fields.
- HUBPRET state: DET buffer base, pixel crossbar source selection, 3-to-2 pack disable, DET/DMROB/PIXCDC memory power control/status, read-line windows, and pipe read-line/vblank interrupts.
- Perfmon state: counter event selection, increment/run/interrupt modes, high/low counter values, state, current-value components, and read selectors for `DC_PERFMON7` and `DC_PERFMON8`.

Because these are bit layout constants, the main side effect of an incorrect value is wrong register programming rather than a local C failure. For example, a bad `DCSURF_SURFACE_CONTROL` field mask could program the wrong DCC/TMZ bit; a bad `DCHUBP_CNTL` shift could wait on or clear the wrong hubp status bit.

## Dependencies

- The header is protected by `_dcn_3_0_2_SH_MASK_HEADER` and is paired with `dcn_3_0_2_offset.h`, which supplies the MMIO register addresses/base indices.
- `dcn302_resource.c` includes this file and builds `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask` initializers from shared HUBP mask/shift list macros.
- The shared list macros are defined under `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/`, especially `dcn10_hubp.h`, `dcn20_hubp.h`, `dcn21_hubp.h`, and `dcn30_hubp.h`. They depend on exact token concatenation through `HUBP_SF(reg_name, field_name, post_fix)`.
- Runtime consumers are the DC HUBP implementations, including `dcn10_hubp.c`, `dcn20_hubp.c`, and `dcn30_hubp.c`, which call register helper macros from `reg_helper.h`.
- Semantic inputs come from broader display-core structures: plane format/tiling/address data, cursor state, VM aperture parameters, DCC metadata, timing generator selection, and QoS/watermark calculations.

## Risks And Invariants

- The range is not syntactically or semantically standalone at its boundaries. It begins after part of `HUBP1_DCSURF_ADDR_CONFIG` and ends before the rest of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`.
- Shift/mask pairs must remain consistent: each mask must match the bit width and position implied by its corresponding shift. The C compiler will not validate that relationship.
- Instance families should remain layout-compatible where shared DCN30 code uses instance-0 masks/shifts for all HUBP instances. Divergence between `HUBP0`, `HUBP1`, `HUBP2`, and `HUBP3` field positions would break that assumption unless resource construction is changed.
- Token names are an ABI between generated ASIC headers and shared display code. Renaming a macro, even without changing its value, can break `HUBP_SF()` token concatenation in resource initializers.
- Several fields are status or write-one-to-clear style controls, such as underflow clear, timeout clear, flip interrupt clear, DMDATA fault clear, and HUBPRET interrupt clear. Incorrect masks can clear or poll unrelated hardware status.
- Address fields are split into low/high registers and luma/chroma/meta primary/secondary variants. Mixing a `_C`, `_HIGH`, or meta macro with the wrong register can silently program an invalid surface address.
- Perfmon macro families are repeated by instance number (`DC_PERFMON7`, `DC_PERFMON8` here). Their counter-control masks must align with the matching offset-header register selection for diagnostics and profiling to read meaningful values.
- Numeric literals use `L` suffixes and 32-bit masks. Mechanical conversion should preserve unsigned bit patterns, especially masks using high bits such as `0x80000000L`, `0xE0000000L`, or `0xFF000000L`.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `HUBP1_DCSURF_ADDR_CONFIG`, earlier `HUBP1` groups, and likely the complete `HUBP0`/`HUBPREQ0`/`HUBPRET0`/`CURSOR0_0` definitions that DCN302 resource code uses for common shift/mask tables.
- The following chunk contains the rest of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`, later `HUBPRET3` groups, and likely subsequent pipe instances.
- Register addresses and base indices are outside this file in `dcn_3_0_2_offset.h`; this chunk only names bit positions within those registers.
- The shared `HUBP_MASK_SH_LIST_DCN30` macro uses a selected subset of fields. Some visible generated fields may be unused by normal DCN302 HUBP construction but remain available for lower-level access or future/debug code.
- Hardware field semantics, allowed enum values, reset values, and write timing requirements are not documented in this generated mask file. They must be inferred from display-core programming code, ASIC documentation, or the generator source.


### chunk_76a92cde88a6_0006 lines 12331-14852

# Chunk Research: chunk_76a92cde88a6_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 12331-14852

## Scope

This chunk is a generated AMD DCN 3.0.2 register bitfield header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, executable control flow, or storage definitions. The exported API surface is the macro naming contract consumed by AMD display driver code through register access helpers.

The chunk starts inside the `HUBPRET3_HUBPRET_MEM_PWR_CTRL` mask group and ends inside the `CM0_CM_BLNDGAM_RAMA_REGION_6_7` group, so both boundaries require adjacent chunks to reconstruct complete register groups.

## APIs and Macro Families

- `HUBPRET3_*` continues pipe 3 HUBPRET masks for memory power status, read-line windows, vblank/read-line interrupts, current read-line value, and read-line status. These macros expose fields such as `DET_MEM_PWR_STATE`, `DMROB_MEM_PWR_STATE`, `PIXCDC_MEM_PWR_STATE`, `PIPE_READ_LINE*_START/END`, interrupt mask/type/clear/status bits, and vblank/read-line inside/outside indicators.
- `CURSOR0_3_*` defines cursor plane 0 fields for pipe 3: cursor enable/mode/pitch/2x magnify, TMZ/snoop/system memory attributes, surface address low/high halves, dimensions, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- `DC_PERFMON9_*` exposes display performance monitor 9 controls and counter registers, including event selection, counter source/value selection, increment/run modes, interrupt and active state bits, state vector fields, perfmon enable/mode/clear/status controls, current value interrupt status fields, and high/low counter value words.
- `HUBP4_*` begins the hub pipe 4 register set. It covers surface format/rotation/mirroring/alpha-plane enable, address and tiling layout, primary/secondary viewport start and dimensions for luma and chroma, request-size grouping, hub pipe enable/blanking/underflow/timeout state, clock gating and clock-on status, VM page size, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ4_*` defines pipe 4 request-side surface and VM programming: surface pitch, VMID, primary/secondary luma and chroma surface and metadata addresses, surface control/flip control/flip interrupts, current and earliest in-use addresses, expansion mode, TTU/QoS watermarks, per-surface and per-cursor request delivery timing, DMDATA VM status, system aperture and L1 TLB controls, blank/destination/prefetch timing, vblank/flip/nominal memory timing parameters, per-line delivery timing, cursor request settings, ref-to-pixel frequency ratio, DRQ limit, and request-memory power control/status.
- `HUBPRET4_*` mirrors the pipe 3 HUBPRET read-line and memory-power interface for pipe 4, including crossbar source selection, DET/DMROB/PIXCDC power fields, read-line window programming, vblank/read-line interrupt bits, read-line value, and line status.
- `CURSOR0_4_*` mirrors the pipe 3 cursor/DMDATA macro set for pipe 4.
- `DC_PERFMON10_*` mirrors the perfmon 9 controls for display performance monitor 10.
- `DPP_TOP0_*` defines DPP top-level control for DPP 0: clock enable/gating/test-clock select, soft reset controls for CNVC/DSCL/CM/OBUF blocks, DPP CRC value/control fields, and host-read rate control.
- `CNVC_CFG0_*` covers the DPP 0 converter configuration: input pixel format and alpha plane enable, format expansion/conversion/bypass/crossbar/clamp/update status, floating-point bias/scale fields, color key thresholds for alpha/R/G/B, 2-bit alpha LUT, pre-dealpha, pre-CSC mode and matrix registers for both active banks, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0_*` defines DPP-side cursor conversion fields for cursor 0 control, cursor colors, and cursor floating-point scale/bias.
- `DSCL0_*` defines DPP 0 scaler and line-buffer fields: coefficient RAM tap selection/data, scaler mode and taps, 2-tap sharpness controls, manual replicate factors, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom fields, black color, scaler update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer format/memory partitioning/counters, DSCL memory power/status, and output-buffer control/memory power.
- `CM0_*` defines DPP 0 color-management fields. The covered set includes CM bypass/update state, post-CSC control and matrix banks, gamut remap control and matrix banks, bias fields, gamma-correction control and LUT programming, GAMCOR RAM A/B PWL start/end/slope/base/offset/region layout, blend-gamma control and LUT programming, and the start of BLNDGAM RAM A region layout.

All macros follow the local pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset within a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask, usually with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in consumers that include this header and pass these macros to generated register helper layers, commonly to read, write, mask, shift, poll, or clear hardware register fields. Several macro groups imply operational sequences that must be implemented elsewhere:

- surface programming uses format, tiling, viewport, address, and flip-control fields before flip/in-use status can be trusted;
- request delivery and QoS programming uses TTU, prefetch, vblank, flip, and nominal timing fields together;
- cursor programming uses address, size, position, hot spot, memory attributes, and enable bits together;
- performance monitoring uses counter/perfmon controls before reading high/low value registers or current-value interrupt status;
- DPP color/scaler programming likely stages matrix/LUT/region values, then observes update-current or update-pending fields in surrounding code.

## State and Hardware Semantics

The macros encode hardware state fields but hold no state themselves. Visible state categories include:

- memory-power control and status for HUBPRET, HUBPREQ, cursor, DSCL line-buffer/LUT banks, and OBUF memories;
- pipe read-line and vblank status, including interrupt masks, clear bits, raw status, and latched interrupt status;
- cursor and DMDATA memory addresses with memory attribute bits (`TMZ`, `SNOOP`, `SYSTEM`) and underflow/done flags;
- hub pipe blanking, disable, no-outstanding-request, timeout, and underflow status/clear fields;
- VM and request status for DMDATA VM faults, underflow, late, and done bits;
- scaler update, autocal, geometry, line-buffer partitioning, and output-buffer status fields;
- color-management mode/current-mode fields plus LUT and PWL region programming state.

Many register pairs split 64-bit or composite values into low/high 32-bit registers or luma/chroma variants. Examples include surface addresses, metadata addresses, cursor/DMDATA addresses, primary/secondary viewports, and paired matrix coefficients.

## Dependencies

This chunk depends on the rest of `dcn_3_0_2_sh_mask.h` for surrounding macro groups and for other DCN 3.0.2 blocks not visible here. It also depends on matching address-definition headers for the same ASIC/register generation, because these macros provide only shifts and masks, not register addresses.

Expected consumers are AMD DRM display code under `drivers/gpu/drm/amd/display/`, especially generated or hand-written register translation tables that pair address macros with these `__SHIFT` and `_MASK` constants. The macro names must match the register field names expected by those tables and by helper macros such as field update/read wrappers in the AMD display stack.

The hardware dependencies are AMD DCN 3.0.2 display blocks: HUBP/HUBPREQ/HUBPRET pipes, cursor blocks, DC perfmon counters, DPP top, CNVC, DSCL, OBUF, and CM color-management sub-blocks.

## Risks and Fragility

- Because this is generated hardware metadata, any typo or mismatched mask/shift silently misprograms MMIO fields. The compiler will generally not detect a wrong bit position if the macro name is still valid.
- Register groups often have repeated patterns across pipe instances (`3`, `4`, perfmon `9`, `10`) and color RAM banks (`RAMA`, `RAMB`). Copy-generation errors can be hard to spot by review.
- Several masks occupy high bits, including `0x80000000L` and `0xFFFF0000L`. Consumers must use unsigned or appropriately widened arithmetic when composing values to avoid signedness surprises on platforms where `long` width or signed conversion matters.
- Clear/status fields share registers in multiple places, such as interrupt clear bits, underflow clears, timeout clears, and VM fault clears. Read-modify-write code must preserve unrelated fields and respect write-one-to-clear semantics where the hardware defines them.
- The chunk contains many luma/chroma, primary/secondary, A/B bank, and current/programmed mode pairs. Using the wrong variant can produce display corruption that is hard to trace back to a macro selection mistake.
- The visible region tables for GAMCOR and BLNDGAM PWL programming repeat paired regions with fixed offset and segment masks. Partial or out-of-order programming by consumers can corrupt LUT/curve state.

## Unresolved Cross-Chunk References

- The first eight lines are only the tail of `HUBPRET3_HUBPRET_MEM_PWR_CTRL`; the corresponding `__SHIFT` fields and comment header are in the previous chunk.
- The preceding `HUBPREQ3_*` section and the start of HUBPRET3 are outside this range, so the merged report should connect pipe 3 request-side timing/power fields with the pipe 3 return/read-line fields here.
- The chunk ends at `CM0_CM_BLNDGAM_RAMA_REGION_6_7__CM_BLNDGAM_RAMA_EXP_REGION6_LUT_OFFSET_MASK`; the remaining masks for region 6/7 and later BLNDGAM RAM A/B regions must come from the next chunk.
- Address macros for all registers are not present in this `*_sh_mask.h` chunk. The merged file-level research should reference companion `dcn_3_0_2_offset.h`/register address material if it is in scope elsewhere.
- Semantic enumerations for field values, such as pixel formats, tiling modes, QoS modes, color modes, cursor modes, and perfmon event IDs, are not defined in this visible slice. Consumers or adjacent generated headers provide those meanings.


### chunk_d709dd837ab6_0007 lines 14853-17362

# Chunk Research: chunk_d709dd837ab6_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 14853-17362

## Scope

This chunk is part of the generated DCN 3.0.2 shift/mask header guarded by `_dcn_3_0_2_SH_MASK_HEADER`. It contains preprocessor constants only: no C functions, structs, enums, branches, storage, or executable statements.

The range starts inside the `CM0_CM_BLNDGAM_RAMA_REGION_6_7` field list. Lines 14853-14855 contain only the trailing mask definitions for region 6/7; the register comment and shift definitions are before this chunk. The range ends inside `CM1_CM_BLNDGAM_RAMB_REGION_24_25`: line 17362 defines the region 25 LUT-offset mask, while the region 25 segment-count mask and later blend-gamma RAMB regions continue after this chunk.

The visible content is organized by generated `// addressBlock:` comments and register comments. It covers the tail of DPP0 color-management blend-gamma RAM A, the rest of DPP0 color-management blend-gamma RAM B, DPP0 shaper and 3DLUT fields, DPP0 perfmon block 11, and a large DPP1 section spanning top control, converter/cursor, scaler, and color-management fields.

## APIs And Data Defined

The public API of this chunk is 2,114 `#define` lines with generated names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants encode bit positions and bit masks for AMD display register helpers. Consumers combine them with matching register-offset headers and field-list macros, then use register helper code to compose MMIO values.

Major visible register groups:

- `CM0_CM_BLNDGAM_RAMA_REGION_*`: tail of blend-gamma RAM A region packing for DPP0, covering regions 6/7 masks and complete region pairs 8/9 through 32/33. Each pair packs LUT offset and segment-count fields for two adjacent regions.
- `CM0_CM_BLNDGAM_RAMB_*`: DPP0 blend-gamma RAM B start/end/base/slope/offset fields for B, G, and R channels, plus region pairs 0/1 through 32/33.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_DEALPHA`, and `CM0_CM_COEF_FORMAT`: DPP0 color-management HDR multiplier, memory power control/status, dealpha enable, and coefficient-format fields.
- `CM0_CM_SHAPER_*`: DPP0 shaper control, channel offsets/scales, LUT index/data/write enable, RAM A and RAM B start/end/region descriptors for regions 0/1 through 32/33.
- `CM0_CM_MEM_PWR_CTRL2`, `CM0_CM_MEM_PWR_STATUS2`, `CM0_CM_3DLUT_*`, and `CM0_CM_TEST_DEBUG_*`: DPP0 shaper and HDR 3DLUT memory power fields, 3DLUT mode/index/data/read-write/output normalization/output offset fields, and color-management test debug index/data fields.
- `DC_PERFMON11_*`: performance counter and performance monitor control/status/data fields, including event selection, counted-value type, counter state selectors, run/clock controls, count-off interrupt controls, interrupt status/ack bits, counter low/high readback, and count-value low fields.
- `DPP_TOP1_*`: DPP1 top-level control, soft reset, CRC values/control, and host-read control fields.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 converter and cursor fields for surface pixel format, format control, floating-point conversion bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha, cursor mode/colors, and cursor FP scale/bias.
- `DSCL1_*`: DPP1 scaler fields for coefficient RAM tap selection/data, scaler mode, tap control, DSCL control, 2-tap control, manual replication, horizontal/vertical luma/chroma scale ratios and initial phases, black color, update/autocal, extended overscan, OTG blanking, recout/MPC size, line-buffer format/memory, memory power, output buffer, and memory power state.
- `CM1_CM_*`: DPP1 color-management fields for bypass/update status, post-CSC and gamut-remap matrices for A/B banks, bias, gamma correction control/LUT/RAM A/RAM B, and blend-gamma control/LUT/RAM A/RAM B through the truncated `CM1_CM_BLNDGAM_RAMB_REGION_24_25` group.

The repeated region descriptors follow a consistent layout: lower region `LUT_OFFSET` at shift `0x0` with mask `0x000001FFL`, lower region `NUM_SEGMENTS` at shift `0xc` with mask `0x00007000L`, upper region `LUT_OFFSET` at shift `0x10` with mask `0x01FF0000L`, and upper region `NUM_SEGMENTS` at shift `0x1c` with mask `0x70000000L`. Start/end/base/slope/offset fields use narrower channel-specific masks such as `0x0003FFFFL`, `0x0007FFFFL`, `0x0000FFFFL`, `0x3FFF0000L`, or `0xFFFF0000L` depending on the register.

## Control Flow

There is no local control flow. The file contributes constants to the C preprocessor; any runtime behavior is in consumers.

For DCN 3.0.2, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header together with `dcn_3_0_2_offset.h`. That resource layer instantiates DCN 3.0-era display blocks and register tables. Shared DPP, IPP/CNVC, scaler, color-management, perfmon, and resource code then uses token-pasted register and field names through macros such as `SRI`, `SRI_ARR`, `SF`, `IPP_SF`, and related generation-specific field-list macros.

At runtime, helper APIs such as `REG_SET`, `REG_UPDATE`, `REG_UPDATE_N`, `REG_GET`, and generated mask/shift tables use these constants to place values into fields and extract field values from MMIO reads. This chunk does not sequence hardware programming, poll update-pending bits, serialize LUT writes, validate matrix or LUT data, or acknowledge interrupts by itself.

## State And Data Effects

This chunk defines no mutable software state and has no direct side effects. It allocates no memory, exports no linker symbols, performs no MMIO, and cannot change hardware state on its own.

When consumed by register programming code, the constants indirectly affect:

- DPP0 color-management state: blend-gamma RAM A/B PWL region layout, shaper RAM A/B PWL region layout, HDR multiplier, dealpha, coefficient format, shaper LUT contents, 3DLUT mode/data/output normalization, and CM debug access.
- DPP0 color-management memory state: power force/disable/status fields for gamma-correction, blend-gamma, shaper, and HDR 3DLUT memories.
- DPP0 perfmon state: event selection, counter run/stop behavior, counted-value selection, interrupt enable/status/acknowledge fields, and counter readback packing for `DC_PERFMON11`.
- DPP1 front-end state: top-level enable/control/soft-reset/CRC/host-read behavior.
- DPP1 converter/cursor state: source pixel format, alpha expansion, FP conversion scale/bias, color keying, pre-dealpha/pre-realpha, pre-CSC matrix selection and coefficients, cursor enable/mode/colors, and cursor FP scale/bias.
- DPP1 scaler state: scaler mode, taps, coefficient RAM access, scale ratios, initial phases, overscan, recout/MPC dimensions, line-buffer memory partitioning, update/autocal state, and output-buffer behavior.
- DPP1 color-management state: post-CSC and gamut-remap matrices, bias, gamma correction LUT/PWL RAMs, blend-gamma LUT/PWL RAMs, and associated RAM region metadata.

Downstream callers must ensure runtime values fit the masks and obey hardware sequencing rules. This header does not distinguish writable, read-only, status, write-one-to-clear, double-buffered, or latch-on-update behavior beyond names such as `*_STATUS`, `*_ACK`, `*_CURRENT`, and `*_UPDATE_PENDING`.

## Dependencies

Local dependencies are limited to C preprocessor semantics and the surrounding include guard. The chunk has no local `#include` directives.

External dependencies visible from the repository:

- `dcn302_resource.c` includes this header directly for DCN 3.0.2 ASIC support.
- The matching register address header, `dcn_3_0_2_offset.h`, supplies MMIO register addresses and base indices. This shift/mask header supplies field encodings only; both are needed for usable register access.
- Shared AMD display register helpers and field-list macros depend on exact generated token names. Renaming or removing a macro breaks token-pasted table construction at compile time.
- Runtime users are outside this chunk and include shared DCN DPP/color/scaler/converter/perfmon paths. The file names and type abstractions are not repeated in this generated range, so the report infers use from the included header and naming conventions.
- Similar logical registers exist in sibling generation headers such as DCN 3.0.0 and DCE 12.0, but bit layouts can differ. This chunk is specifically the DCN 3.0.2 contract.

## Risks And Invariants

- This is generated hardware-description data. Manual edits can desynchronize DCN 3.0.2 software from the ASIC register database and the sibling offset header.
- The macro namespace is flat. Wrong prefixes, duplicate names, or missing macros can break broad display-driver builds or bind a field-list macro to an unintended definition.
- Shift and mask constants must remain paired. A correct field name with an incorrect mask or shift can silently overwrite adjacent hardware fields.
- Region descriptor families are highly repetitive and copy/generator errors are easy to miss. The chunk contains many pairs across `BLNDGAM_RAMA`, `BLNDGAM_RAMB`, `SHAPER_RAMA`, `SHAPER_RAMB`, `GAMCOR_RAMA`, `GAMCOR_RAMB`, and `BLNDGAM_RAMA/RAMB`.
- Some field names contain the word `MASK` as part of the hardware field, for example `*_WRITE_EN_MASK` and `PERFCOUNTER_OFF_MASK`. Tools that classify macros by suffix alone must handle names such as `*_WRITE_EN_MASK__SHIFT` and `*_WRITE_EN_MASK_MASK`.
- Status and acknowledge fields appear in perfmon, update, CRC, memory-power, and mode-current groups. The clear or latch semantics are not specified by this chunk and must be checked in programming code or hardware documentation.
- Memory-power fields for CM and DSCL affect LUTs, line buffers, output buffers, and 3DLUT memories. Programming them out of sequence can plausibly corrupt display output or block later LUT/scaler writes.
- Matrix/LUT/color-key/shaper/gamma fields are packed fixed-point hardware fields. This chunk only exposes bit widths; signedness, scaling, clamping, and bank-switching rules are cross-chunk/runtime concerns.
- DPP0 and DPP1 prefixes indicate instance-specific register blocks. Consumers must use matching instance tables and offsets rather than assuming DPP0 and DPP1 addresses are interchangeable.
- The chunk begins and ends mid-register group, so a verifier looking only at this range will see incomplete macro pairs at both boundaries.

## Unresolved Cross-Chunk References

- The `CM0_CM_BLNDGAM_RAMA_REGION_6_7` comment and shift definitions, plus the first mask for region 6 LUT offset, are before line 14853.
- The rest of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`, including `CM1_CM_BLNDGAM_RAMB_EXP_REGION25_NUM_SEGMENTS_MASK`, is after line 17362.
- Later `CM1_CM_BLNDGAM_RAMB_REGION_*` pairs beyond 24/25 continue after this chunk.
- The register offset/base-index definitions for all visible registers are in `dcn_3_0_2_offset.h`, outside the requested source range.
- The field-list macros and register-access functions that consume these constants are outside this generated header.
- Hardware programming order for shaper/gamma/blend LUT banks, 3DLUT host/DMA writes, scaler update sequencing, perfmon interrupt acknowledgement, and memory-power transitions is not encoded in this chunk.


### chunk_c1d14ce6c082_0008 lines 17363-19875

# Chunk Research: chunk_c1d14ce6c082_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 17363-19875

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains preprocessor constants only; there are no functions, types, branches, or executable statements. The visible macros describe bit positions and bit masks for display pipeline processor and color-management registers.

The range starts in the final mask of `CM1_CM_BLNDGAM_RAMB_REGION_24_25` and ends after two shift macros for `CM2_CM_SHAPER_RAMB_END_CNTL_G`, so both boundaries split logical register groups. Within the requested range there are 2,115 `#define` lines: 1,058 `__SHIFT` constants and 1,057 `_MASK` constants across 381 visible register-name groups. The one-count imbalance comes from the chunk ending before the masks for `CM2_CM_SHAPER_RAMB_END_CNTL_G`.

## API Surface

The API exposed by this chunk is the conventional AMD register-field macro contract:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Callers use the `__SHIFT` constants to position field values and `_MASK` constants to isolate or clear fields when composing MMIO register writes. The actual register addresses are not in this file; they are expected to come from companion offset/address headers for the same ASIC.

Major visible macro families are:

- `CM1_*`: tail of DPP1 color-management blend gamma RAM B region definitions, then DPP1 color-management controls for HDR multiplier, memory power, dealpha, coefficient format, shaper LUT, 3D LUT, and debug index/data.
- `DC_PERFMON12_*`: DPP1 performance-monitor counter controls, state fields, interrupt/status/ack fields, and low/high counter value fields.
- `DPP_TOP2_*`: DPP2 top-level clock gating, soft reset, CRC value/control, and host-read rate controls.
- `CNVC_CFG2_*`: DPP2 converter configuration for surface format, format expansion/conversion, color keying, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR2_*`: DPP2 cursor enable/mode/color and cursor floating-point scale/bias fields.
- `DSCL2_*`: DPP2 display scaler coefficient RAM, scaler mode, tap control, filter ratios and phases, overscan, recout/MPC dimensions, line-buffer format and memory partitioning, memory power, output buffer control, and output-buffer memory power.
- `CM2_*`: DPP2 color-management controls, post-CSC and gamut-remap matrices, bias, gamma-correction RAM A/B, blend-gamma RAM A/B, shaper RAM A/B, shaper LUT, 3D LUT-related state, memory power, dealpha, and coefficient-format fields.

Repeated LUT region registers follow a dense packing pattern: paired region registers such as `*_REGION_0_1` through `*_REGION_32_33` encode two regions per 32-bit register. For these, `LUT_OFFSET` fields usually occupy low bits `0x000001FFL` or high bits `0x01FF0000L`, and `NUM_SEGMENTS` fields use masks such as `0x00007000L` and `0x70000000L`.

## Control Flow

There is no local control flow. Runtime behavior is created by driver code that includes this header and passes these macros to register access helpers, commonly using read-modify-write patterns such as:

1. Read or construct a 32-bit register value.
2. Clear a field with the `_MASK` constant.
3. Shift the new field value by the corresponding `__SHIFT`.
4. Mask and write the value through the relevant DCN register-access path.

The field groups imply higher-level programming sequences outside this chunk:

- Color pipeline setup programs DPP2 format conversion, pre-CSC, post-CSC, gamut remap, gamma correction, blend gamma, shaper, 3D LUT, and dealpha/realpha controls.
- LUT programming uses index/data/control registers plus RAM A/RAM B selector fields, with paired region start/end/base/slope/offset/segment descriptors.
- Scaler programming configures coefficient RAM taps, tap counts, scale ratios, initial phases, overscan, recout size, line-buffer memory, and output buffer behavior.
- Performance monitoring configures event selection and counter modes, then reads low/high counter values and handles interrupt status/ack bits.
- Power management code can force, disable, or poll memory power states for color-management memories, scaler memories, line buffers, and output buffers.

## State And Semantics

The macros are immutable compile-time state describing hardware register layouts. Their semantic value is entirely positional: each mask must match the bit position implied by its paired shift. The constants do not validate field values, sequencing, or hardware readiness.

Several state domains are visible:

- Pipeline identity: `CM1` and `DC_PERFMON12` belong to the DPP1 region visible at the beginning of the chunk; `DPP_TOP2`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, and `CM2` describe DPP2.
- Color state: CSC and gamut-remap matrices pack two 16-bit coefficients per register. Bias and HDR multiplier registers expose fixed-width coefficient fields. Gamma, blend-gamma, shaper, and 3D LUT groups expose index/data/configuration and region-descriptor state.
- Double-buffered or banked LUT state: RAM A/RAM B families and current/select fields imply that software can prepare or select banks while hardware consumes another bank, but the exact commit rules are outside this chunk.
- Update/pending state: fields such as `CM_UPDATE_PENDING`, `CNVC_UPDATE_PENDING`, `SCL_UPDATE_PENDING`, and current-mode fields expose synchronization state between software programming and hardware latch points.
- Power state: `*_MEM_PWR_CTRL` and `*_MEM_PWR_STATUS` fields encode force/disable/mode/state controls for SRAM-backed blocks.
- Diagnostics: CRC controls, performance counters, test debug index/data, and host-read controls expose observability or debug paths rather than normal pixel transformation state.

## Dependencies

This header depends on the rest of the DCN 3.0.2 generated register set:

- The file-level include guard and copyright header are above this chunk.
- Register address/offset headers for DCN 3.0.2 are required to pair these shift/mask macros with actual MMIO addresses.
- AMD DC register access helpers and generated macro tables are required to turn these field macros into reads/writes.
- The hardware programming model for DPP, CNVC, DSCL, CM, LUT RAM, performance monitor, CRC, and memory power blocks determines legal values and sequencing.
- Surrounding chunks for the same file define preceding and following fields for split register groups and other DPP instances.

The constants are likely generated from ASIC register descriptions. The generator and source register database are not visible in this chunk.

## Risks And Edge Cases

- The range begins with only the final mask of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`; the shift definitions and first three masks for that register are in the previous chunk.
- The range ends after the two shift definitions for `CM2_CM_SHAPER_RAMB_END_CNTL_G`; the masks for that register and the following `*_END_CNTL_R` group are outside this chunk.
- Generated paired-region LUT macros are highly repetitive. Copying a field from the wrong instance, region number, channel, or RAM bank would compile cleanly but program the wrong hardware bits.
- Some macro names naturally contain the word `MASK` as part of the register or field name, for example `CM*_CM_SHAPER_LUT_WRITE_EN_MASK__CM_SHAPER_LUT_WRITE_EN_MASK_MASK`. Parsers must split on the final `_MASK` suffix and not assume the first `MASK` token marks the suffix.
- Masks are 32-bit constants with an `L` suffix. Consumers should use unsigned-width-safe register types to avoid sign-extension or promotion issues, especially for high-bit masks such as `0x80000000L`, `0xE0000000L`, and `0xFFFF0000L`.
- Shift/mask pairs do not encode value ranges beyond bit width. Driver code must still clamp or validate enumerated modes, LUT indexes, tap counts, segment counts, power modes, and counter selectors.
- Hardware update ordering is not represented here. Writing LUT data, selector fields, update-pending controls, memory-power controls, or reset bits in an unsafe order can cause visual artifacts, stale state reads, or lost programming even if the bit masks are correct.

## Unresolved Cross-Chunk References

- Previous chunks are needed for the start of `CM1_CM_BLNDGAM_RAMB_REGION_24_25`, earlier `CM1` color-management registers, the containing address block header for the DPP1 CM section, and file-level declarations.
- The following chunk is needed to complete `CM2_CM_SHAPER_RAMB_END_CNTL_G`, continue `CM2_CM_SHAPER_RAMB_END_CNTL_R`, and cover the remaining `CM2_CM_SHAPER_RAMB_REGION_*`, 3D LUT, debug, and subsequent DPP blocks.
- Companion DCN 3.0.2 offset/address headers are needed to map these field names to physical register offsets.
- Driver source that includes this header is needed to identify which fields are actively used, what values are legal, and how update/power/reset sequencing is enforced.
- The generated-register source database is outside this chunk, so this report cannot verify the hardware-level correctness of individual mask values beyond visible shift/mask consistency patterns.


### chunk_2b30bbc57e51_0009 lines 19876-22383

# Chunk Research: chunk_2b30bbc57e51_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 19876-22383

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: each `#define` names a hardware register field and gives either the field bit offset through a `__SHIFT` macro or the field bit coverage through a `_MASK` macro. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The chunk starts mid-register at the mask-only tail of `CM2_CM_SHAPER_RAMB_END_CNTL_G`, continues through the rest of the DPP2 color-management shaper/3DLUT/debug field definitions, covers the DPP2 perfmon13 tail, then enters the DPP3 register instance. The DPP3 instance includes top-level DPP control, CNVC format/conversion/cursor fields, DSCL scaler and line-buffer fields, a large CM3 color-management block, and the beginning of DC perfmon14. The range ends inside `DC_PERFMON14_PERFMON_CNTL`, after only the first two shift definitions for that register.

## APIs And Data Defined

- Defines 2,118 visible register-field macros, all intended as compile-time constants for AMD display register accessors.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register grouping comments such as `//CM3_CM_GAMCOR_CONTROL` and address-block comments separating hardware sub-blocks.
- Completes the visible tail of DPP2 CM2 shaper RAM B region metadata: `CM2_CM_SHAPER_RAMB_REGION_0_1` through `CM2_CM_SHAPER_RAMB_REGION_32_33`, with LUT offset and segment-count fields for paired exponential regions. It also defines CM2 shaper/HDR 3DLUT memory power control/status, 3DLUT mode/index/data/read-write/out-normalization/out-offset fields, and CM2 test debug index/data fields.
- Defines `DC_PERFMON13` fields for the DPP2/DC perfmon block: counter control, counter control2, eight-lane counter state selection, perfmon run/report control, current-value interrupt status/acknowledge/mask fields, and high/low counter value registers.
- Defines `DPP_TOP3` control fields for DPP3: DPP clock enable, underflow mode/status/clear, alpha/force controls, soft reset, CRC values and CRC control fields, and host-read control.
- Defines `CNVC_CFG3` conversion fields: surface pixel format, alpha plane enable, expansion modes, gamut/remap and CSC bypass/update controls, output clamp, crossbar selection, fixed-point conversion bias/scale, color keyer controls and channel values, alpha 2-bit LUT, pre-dealpha, pre-CSC matrix A/B coefficients, coefficient format, pre-degamma, and pre-realpha.
- Defines `CNVC_CUR3` cursor fields for cursor0 enable/control, mode, 2x magnification, pitch, line-per-chunk, color constants, and floating-point scale/bias.
- Defines `DSCL3` scaler fields: coefficient RAM tap select/data, scaler mode/tap control, DSCL control and two-tap control, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom, black color, update/autocal, overscan, OTG blanking, recout/MPC dimensions, line-buffer data format, line-buffer memory control/status, v counter, DSCL memory power control/status, OBUF control, and OBUF memory power control.
- Defines the main `CM3` color-management register field surface: control, post-CSC matrices A/B, gamut remap matrices A/B, bias, gamcor controls and LUT access, blend-gamma controls and LUT access, HDR multiplier coefficient, memory power controls/status, dealpha/coefficient format, shaper control/offset/scale/LUT write enable, shaper RAM A/B region programming, 3DLUT programming, and CM3 test debug fields.
- Defines repeated LUT segment metadata for `CM3_CM_GAMCOR_RAMA`, `CM3_CM_GAMCOR_RAMB`, `CM3_CM_BLNDGAM_RAMA`, `CM3_CM_BLNDGAM_RAMB`, `CM3_CM_SHAPER_RAMA`, and `CM3_CM_SHAPER_RAMB`. These use the same paired-region pattern: region pairs `0_1` through `32_33`, each with two LUT offsets and two segment-count fields.
- Starts the DPP3/DC perfmon14 block with `DC_PERFMON14_PERFCOUNTER_CNTL`, `DC_PERFMON14_PERFCOUNTER_CNTL2`, `DC_PERFMON14_PERFCOUNTER_STATE`, and the first two `DC_PERFMON14_PERFMON_CNTL` shift definitions.

## Control Flow

There is no direct control flow in this chunk. The preprocessor constants become part of the compile-time API consumed by AMDGPU display code.

The implied runtime flow is external to this file:

- DCN 3.0.2-specific display code selects matching register address and field headers for the active ASIC.
- Register helper macros or inline accessors combine an offset macro from a companion offset header with the `__SHIFT` and `_MASK` constants from this header.
- Higher-level display paths program DPP3 CNVC, cursor, DSCL, and CM registers during plane setup, color pipeline setup, scaling setup, cursor programming, memory power sequencing, diagnostics, and performance monitoring.
- Read paths use the same masks/shifts to decode status fields such as underflow, memory-power state, current LUT mode, counter active state, CRC values, v counters, and perfmon interrupt status.

## State And Data Effects

- This chunk declares no storage and mutates no software state by itself.
- The constants indirectly control MMIO state when consumed by register programming code. A correct field value must be shifted by its `__SHIFT` value and constrained by its `_MASK`.
- The visible state domains are hardware-facing: DPP3 pixel conversion and cursor controls, scaler ratios/phases and line-buffer power, color-management LUTs and matrix coefficients, CM/shaper/HDR 3DLUT memory power, test debug registers, and perfmon counter state.
- Several registers expose control/status or status/clear pairs. Examples include DPP underflow status/clear fields, DSCL/CM memory power force/disable/status fields, LUT current-mode fields, perfmon active/int/ack fields, and debug write-enable fields.
- Many color fields are split across two packed values in a 32-bit register, such as C11/C12 matrix coefficient pairs, offset/scale pairs, LUT data0/data1 pairs, and paired LUT region offset/segment fields.
- The repeated instance suffixes are semantically important. `CM2_*` and `DC_PERFMON13_*` relate to a DPP2-oriented block visible at the start, while `DPP_TOP3_*`, `CNVC_CFG3_*`, `DSCL3_*`, `CM3_*`, and `DC_PERFMON14_*` are DPP3-oriented blocks.

## Dependencies

- Depends on companion register offset definitions for the same DCN 3.0.2 registers, typically in adjacent generated AMD ASIC register headers. This chunk gives field positions, not MMIO addresses.
- Depends on AMD display register accessor macros that expect paired shift/mask names generated from register and field identifiers.
- Depends on the hardware register database that generated the field names and constants. The header does not encode legal enumerated values, reset values, access permissions, side effects, or sequencing requirements.
- Depends on consumers preserving the generated C preprocessor names exactly. Renaming a macro breaks compile-time register accessor expansion even if the numeric value is unchanged.
- Depends on 32-bit register packing assumptions. Masks such as `0xFFFF0000L`, `0xE0000000L`, and `0xFFFFFFFFL` require consumers to use appropriate unsigned-width handling when composing or extracting fields.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile successfully while programming the wrong register bits at runtime.
- Each complete field should have both a `__SHIFT` macro and a `_MASK` macro. This chunk has intentional boundary exceptions at the start and end because the requested line range cuts through logical register blocks.
- Repeated generated blocks must stay structurally synchronized unless the hardware specification intentionally diverges them. The chunk shows strong repetition across RAM A/RAM B, gamcor/blend/shaper, and region pair groups.
- Packed coefficient, LUT, and region registers are sensitive to field-width mistakes. Wrong masks or shifts can corrupt CSC/gamut matrices, gamma curves, blend gamma, shaper curves, 3DLUT contents, or HDR normalization.
- Memory power and clock/underflow controls are behaviorally sensitive. Incorrect use can leave display sub-block memories disabled, force memory power unexpectedly, mask underflow conditions, or clear diagnostic state unexpectedly.
- Perfmon fields are split between counter selection, count type, run enable, count-off, interrupt, active status, and counter value registers. Misaligned fields can produce misleading diagnostics without a compile-time failure.
- The register comments are part of the generated organization but not C symbols. Callers rely on the `#define` names, not the comments, so comments alone cannot prove field completeness.

## Unresolved Cross-Chunk References

- Lines before 19876 contain the beginning of `CM2_CM_SHAPER_RAMB_END_CNTL_G`; this chunk only sees its final two mask macros and cannot verify the matching shift definitions in isolation.
- Lines before this range also contain earlier CM2, DPP2, and perfmon13 definitions needed to understand the complete DPP2 register instance layout.
- Lines after 22383 contain the rest of `DC_PERFMON14_PERFMON_CNTL` and likely additional perfmon14 current-value, high/low, and interrupt fields. The current chunk stops after `PERFMON_STATE__SHIFT` and `PERFMON_RPT_COUNT__SHIFT`.
- Companion offset headers and the generated register-address definitions for all named registers are outside this chunk.
- Driver call sites that consume these macros are outside this header range, so exact programming sequences for DPP3 color setup, scaler setup, cursor setup, LUT upload, memory power transitions, debug writes, and perfmon use remain cross-file references.
- Legal value meanings for fields such as pixel format, expansion mode, crossbar selection, CSC mode, LUT mode, tap selection, memory power state, counter event selection, and run-enable mode are not defined in this chunk and must be resolved from hardware documentation or higher-level AMD display enum mappings.


### chunk_dc3223d77476_0010 lines 22384-24907

# Chunk Research: chunk_dc3223d77476_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: 22384-24907

## Scope

This chunk is part of AMD DCN 3.0.2 generated register field metadata. It defines C preprocessor constants for bit shifts and masks, using the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, branches, or executable control flow in this slice. Its API is the macro namespace consumed by AMDGPU display code to build and decode MMIO register values for DCN 3.0.2 display blocks.

The chunk starts in the middle of the `DC_PERFMON14_PERFMON_CNTL` register field definitions and ends in the middle of `FMT1_FMT_CLAMP_COMPONENT_G`. Adjacent chunks are required for the full per-file register-map picture.

## APIs And Register Families

### DC_PERFMON14 tail

Lines 22384-22448 finish part of the DPP4 display performance monitor instance `DC_PERFMON14`:

- `DC_PERFMON14_PERFMON_CNTL`: state, report count, count-off boolean mode, interrupt enable/status/ack.
- `DC_PERFMON14_PERFMON_CNTL2`: count-off interrupt type, performance-monitor clock enable, run-enable start/stop selectors.
- `DC_PERFMON14_PERFMON_CVALUE_INT_MISC`: interrupt status and ack bits for counters 0-7 plus high bits of the current counter value.
- `DC_PERFMON14_PERFMON_CVALUE_LOW`, `DC_PERFMON14_PERFMON_HI`, and `DC_PERFMON14_PERFMON_LOW`: low/high counter-value windows and read selector.

The earlier `DC_PERFMON14_PERFCOUNTER_*` definitions are outside this chunk, so the per-counter programming model is only partially visible here.

### DPP4 top block

Lines 22451-22513 describe `addressBlock: dce_dc_dpp4_dispdec_dpp_top_dispdec`.

Exposed registers include:

- `DPP_TOP4_DPP_CONTROL`: DPP clock enable, several DPPCLK/DISPCLK gate-disable controls, and test clock selector.
- `DPP_TOP4_DPP_SOFT_RESET`: reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`.
- `DPP_TOP4_DPP_CRC_VAL_R_G` and `DPP_TOP4_DPP_CRC_VAL_B_A`: 16-bit CRC result fields for color/alpha components.
- `DPP_TOP4_DPP_CRC_CTRL`: CRC enable/continuous/one-shot state, 4:2:0 component selection, source selection, stereo/interlace modes, pixel/cursor format selection, and CRC mask.
- `DPP_TOP4_HOST_READ_CONTROL`: host read rate control.

These macros are a hardware-facing API for controlling the DPP4 pipe top, clocking/reset behavior, and CRC capture.

### CNVC_CFG4 and cursor conversion

Lines 22516-22679 cover `addressBlock: dce_dc_dpp4_dispdec_cnvc_cfg_dispdec`.

Main API surfaces:

- Surface and format setup: `CNVC_CFG4_CNVC_SURFACE_PIXEL_FORMAT`, `CNVC_CFG4_FORMAT_CONTROL`, `CNVC_CFG4_CNVC_COEF_FORMAT`.
- Floating-point conversion coefficients: `CNVC_CFG4_FCNV_FP_BIAS_{R,G,B}` and `CNVC_CFG4_FCNV_FP_SCALE_{R,G,B}`.
- Color keying: `CNVC_CFG4_COLOR_KEYER_CONTROL`, `COLOR_KEYER_ALPHA`, `COLOR_KEYER_RED`, `COLOR_KEYER_GREEN`, `COLOR_KEYER_BLUE`.
- Alpha handling: `CNVC_CFG4_ALPHA_2BIT_LUT`, `CNVC_CFG4_PRE_DEALPHA`, `CNVC_CFG4_PRE_REALPHA`.
- Pre-color-space conversion: mode plus packed coefficient registers `CNVC_CFG4_PRE_CSC_*` and alternate bank `CNVC_CFG4_PRE_CSC_B_*`.
- Degamma enable/mode: `CNVC_CFG4_PRE_DEGAM`.

Lines 22682-22708 then cover `addressBlock: dce_dc_dpp4_dispdec_cnvc_cur_dispdec`:

- `CNVC_CUR4_CURSOR0_CONTROL`: cursor enable/expansion, mode, pitch, line-per-chunk, pattern alpha, and 2x magnification.
- `CNVC_CUR4_CURSOR0_COLOR0` and `COLOR1`: cursor palette/value registers.
- `CNVC_CUR4_CURSOR0_FP_SCALE_BIAS`: cursor floating-point bias/scale fields.

### DSCL4 scaler and line-buffer controls

Lines 22711-22945 define `addressBlock: dce_dc_dpp4_dispdec_dscl_dispdec`.

The visible scaler API includes:

- Coefficient RAM access: `DSCL4_SCL_COEF_RAM_TAP_SELECT` and `DSCL4_SCL_COEF_RAM_TAP_DATA`.
- Scaler mode and taps: `DSCL4_SCL_MODE`, `DSCL4_SCL_TAP_CONTROL`, `DSCL4_DSCL_CONTROL`, `DSCL4_DSCL_2TAP_CONTROL`.
- Manual replication and filter ratios/initial phases for luma and chroma horizontal/vertical paths: `SCL_HORZ_FILTER_*`, `SCL_VERT_FILTER_*`, and `_C` chroma variants.
- Viewport and timing-derived geometry: black color, update, autocal, overscan, OTG blank intervals, recout start/size, and MPC size.
- Line-buffer format and memory: `DSCL4_LB_DATA_FORMAT`, `DSCL4_LB_MEMORY_CTRL`, `DSCL4_LB_V_COUNTER`.
- Power state programming/status: `DSCL4_DSCL_MEM_PWR_CTRL`, `DSCL4_DSCL_MEM_PWR_STATUS`, `DSCL4_OBUF_MEM_PWR_CTRL`, and `DSCL4_OBUF_CONTROL`.

Several memory power control fields are repeated by channel or memory segment, with force, power-disable, power-state, shutdown, light-sleep, and default low-power-state fields. The corresponding status registers expose per-memory power-state bits.

### CM4 color management

Lines 22948-24518 define `addressBlock: dce_dc_dpp4_dispdec_cm_dispdec`.

This is the largest portion of the chunk and exposes color-management register fields for DPP4:

- Basic enable and post-CSC programming: `CM4_CM_CONTROL`, `CM4_CM_POST_CSC_CONTROL`, packed post-CSC coefficient registers, and alternate B-bank coefficient registers.
- Gamut remap: `CM4_CM_GAMUT_REMAP_CONTROL`, packed gamut-remap matrix coefficients, and B-bank variants.
- Bias, dealpha, coefficient format, and HDR multiplier fields.
- Gamma correction (`GAMCOR`) LUT control: enable/mode/region start, LUT index/data/control, RAM A and RAM B start/end/slope/base/offset registers, and 34-region boundary/delta fields packed as `REGION_0_1` through `REGION_32_33`.
- Blend gamma (`BLNDGAM`) LUT control with the same dual-RAM and region-register structure.
- Shaper LUT control: shaper mode, offsets, scales, LUT index/data/write-enable mask, RAM A/B start/end fields, and region definitions.
- Memory power control/status: `CM4_CM_MEM_PWR_CTRL`, `CM4_CM_MEM_PWR_STATUS`, `CM4_CM_MEM_PWR_CTRL2`, `CM4_CM_MEM_PWR_STATUS2`.
- 3D LUT programming: `CM4_CM_3DLUT_MODE`, index/data/data-30bit, read/write control, output normalization, and per-channel output offsets.
- Test/debug indexed access: `CM4_CM_TEST_DEBUG_INDEX` and `CM4_CM_TEST_DEBUG_DATA`.

The CM4 macros define both data-plane state, such as matrices and LUT entries, and control-plane state, such as LUT bank selection, update mode, power gating, and debug index selection.

### DC_PERFMON15

Lines 24521-24656 define `addressBlock: dce_dc_dpp4_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` for `DC_PERFMON15`.

This is a complete local performance monitor family analogous to the `DC_PERFMON14` tail:

- `DC_PERFMON15_PERFCOUNTER_CNTL`: counter mode, event select, enable mode, clear, read/write selector, and high threshold.
- `DC_PERFMON15_PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off selector, and secondary control selector.
- `DC_PERFMON15_PERFCOUNTER_STATE`: state and state-selector fields for counters 0-7.
- `DC_PERFMON15_PERFMON_CNTL` and `PERFMON_CNTL2`: monitor state, report count, count-off interrupt controls, clock enable, and run-enable selectors.
- `DC_PERFMON15_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW`: interrupt status/ack and counter-value readback fields.

### OPP0 formatter, display pattern generator, buffer, pipe, and CRC

Lines 24659-24896 cover several output-pixel-processing block families:

- `FMT0_*`: clamp lower/upper components, dynamic expansion enable/mode, formatter control for stereo sync, spatial dither frame counting, pixel encoding, subsampling mode/order, CbCr bit-reduction bypass, double-buffer pending, bit-depth truncation and spatial/temporal dithering, random seeds, clamp color format, side-by-side stereo width, 4:2:0 map memory power control, and 4:2:2 extra-pixel control.
- `DPG0_*`: display pattern generator enable/mode, dynamic range, bit depth, resolution, field polarity, ramp offsets/increments, active dimensions, colors, x-offset/segment width, and double-buffer pending status.
- `OPPBUF0_*`: active width, segmentation, overlap pixels, pixel repetition, 3D spacing/dummy data, padded pixels, and double-buffer pending state.
- `OPP_PIPE0_OPP_PIPE_CONTROL`: pipe clock enable/on status and digital bypass enable.
- `OPP_PIPE_CRC0_*`: CRC enable/continuous/stereo/interlace/pixel/source/one-shot control, CRC mask, and result registers for A/R/G/B/C channels.

These macros are for the OPP0 instance, whereas the chunk ends after introducing `FMT1`, so later OPP/FMT instances are cross-chunk.

### FMT1 beginning

Lines 24899-24907 begin `addressBlock: dce_dc_opp_fmt1_dispdec`:

- `FMT1_FMT_CLAMP_COMPONENT_R` is complete, defining lower and upper R clamp fields.
- `FMT1_FMT_CLAMP_COMPONENT_G` begins with the shift definitions for lower/upper G fields but its masks and following FMT1 registers are outside this chunk.

## Control Flow And State

There is no runtime control flow in this header slice. The implied control flow exists in consumers:

1. Select the right register address from matching DCN 3.0.2 offset/header files.
2. Compose a value using the `*_MASK` and `*__SHIFT` macros.
3. Read or write MMIO registers through AMDGPU display register helpers.
4. Poll status or pending fields for completion where hardware requires it.

State represented by this chunk includes:

- DPP4 clock/reset state.
- CNVC4 format, alpha, color key, cursor, and pre-CSC state.
- DSCL4 scaler geometry, coefficient RAM, line-buffer format, and memory power state.
- CM4 color matrices, gamma/blend/shaper LUT banks, 3D LUT state, and memory power state.
- DPP4 perfmon instances 14/15 counter state and interrupt state.
- OPP0 formatter/dither/clamp state, display pattern generator state, output buffer state, pipe clock/bypass state, and OPP pipe CRC state.

Several fields explicitly expose hardware-pending or status state, including CRC one-shot pending, double-buffer update pending, memory power status, counter interrupt status/ack, and clock-on status.

## Dependencies

Primary dependencies are generated AMD ASIC register headers and the display driver register-access layer:

- This file is included by DCN 3.0.2 display resource code, visible at `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`.
- Address and base-index definitions must come from companion DCN/DPCS offset headers; this chunk only supplies field shifts and masks.
- Consumers usually combine these macros with register helper macros and block-specific register lists in the AMD display codebase.
- The macro names assume DCN 3.0.2 register naming and instance numbering; using them with another ASIC's offsets can silently program the wrong field.

## Risks

- Generated-header drift: shift/mask values must match the hardware register specification exactly. A one-bit error can corrupt unrelated fields.
- Partial-register writes: consumers must preserve unrelated bits when updating packed registers unless a full-register write is intentional.
- Indexed LUT/debug access: LUT index/data and test-debug index/data pairs require ordered access. Incorrect ordering can write or read the wrong entry.
- Banked LUT programming: `RAMA`/`RAMB` and update/pending fields imply synchronization requirements that are not encoded in these macros.
- Power-control fields can affect multiple internal memories. Incorrect force/disable/default-state programming can cause display corruption or hangs.
- Status and ack fields share registers in perfmon and CRC areas; write semantics must be checked in hardware documentation or existing helper code.
- The chunk begins and ends mid-family, so any automated analysis that treats it as a complete register block will miss surrounding fields.

## Unresolved Cross-Chunk References

- `DC_PERFMON14_PERFMON_CNTL` starts before line 22384; its comment header and initial field definitions are in the previous chunk.
- Earlier `DC_PERFMON14_PERFCOUNTER_*` definitions are outside this chunk.
- `FMT1_FMT_CLAMP_COMPONENT_G` is incomplete at line 24907; masks and the rest of FMT1 continue in the next chunk.
- The source file's include guard, generation metadata, and broader DCN 3.0.2 register taxonomy are outside this line range.
- Register address macros for these field definitions are not present in this chunk and must be resolved from companion offset headers.
- Semantic enumerations for field values, such as formatter pixel encoding modes, scaler modes, LUT modes, and perfmon event selections, are not defined here.


### chunk_b7054b0341a3_0011 lines 24908-27458

# Chunk Research: chunk_b7054b0341a3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 24908-27458

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, runtime branches, or direct MMIO access. The constants define bit positions (`__SHIFT`) and masks (`_MASK`) for display controller fields in OPP, ODM/OPTC input, and OTG timing-generator address blocks.

The range starts mid-register in `FMT1_FMT_CLAMP_COMPONENT_G`, covers the remaining OPP1 fields plus complete repeated OPP2-OPP4 groups, OPP top/DSC/perfmon support, ODM0-ODM4 input groups, the full visible `OTG0` timing/control bank, and ends mid-register inside `OTG1_OTG_STEREO_STATUS`. Within the requested range there are 2,129 `#define` entries: 1,067 shift macros and 1,062 mask macros. The count is intentionally imbalanced because the chunk begins and ends in the middle of generated register-field pairs.

## APIs And Macro Surface

The exported API is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Visible families include:

- `FMT1_*` tail fields and complete `FMT2_*` through `FMT4_*` formatter fields for clamp bounds, dynamic expansion, pixel encoding/subsampling, double-buffer pending status, bit-depth truncation, spatial/temporal dithering, FRC selection, random dither seeds, color offsets, clamp control, side-by-side stereo active width, 4:2:0 memory power state, and 4:2:2 edge pixel count.
- `DPG1_*` through `DPG4_*` display pattern generator fields for enable, mode, dynamic range, bit depth, vertical/horizontal resolution, field polarity, ramp offsets/increments, active dimensions, two-color component values, segment offsets, and double-buffer pending status.
- `OPPBUF1_*` through `OPPBUF4_*` output-pipe buffer fields for active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending status, 3D vertical active spacing, dummy RGB data, and padded segment pixels.
- `OPP_PIPE1_*` through `OPP_PIPE4_*` clock and bypass fields: pipe clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC1_*` through `OPP_PIPE_CRC4_*` OPP pipe CRC controls, masks, and results for enable/continuous modes, stereo/interlace modes, pixel/source selection, one-shot pending status, and A/R/G/B/C result words.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`, exposing top-level OPP clock gating/enable/on fields and an ABM output mux selection.
- `DSCRM0_*` through `DSCRM4_*`, defining DSC forward configuration fields such as enable, source select, slice width, DSC bytes per pixel, and slice height.
- `DC_PERFMON16_*`, an OPP-side performance monitor bank with counter control, event selection, counter state, count-off interrupt controls, counter high/low readback, current-value interrupt status/clear, and run-enable source selection.
- `ODM0_*` through `ODM4_*` OPTC/ODM input fields for soft reset, underflow interrupt/status/clear, data source and segment selection, data format, DSC mode, bytes per pixel, segment/slice width, input clock enable/on, memory selection, and spare registers.
- `OTG0_*`, a large timing-generator block covering horizontal/vertical totals, blanking and sync windows, dynamic refresh-rate vertical-total controls, VTotal/vsync interrupt status, trigger A/B controls, force-count-now, flow control, stereo/interlace state, pixel readback, counters, snapshots, interrupts, double-buffering, master enable, blank color, CRC windows/data/masks, static screen detection, 3D structure control, global sync lock, update-lock/GSL controls, DRR controls, DTO constants, request control, DSC start position, pipe update status, and spare register fields.
- The beginning of `OTG1_*`, covering its basic horizontal/vertical timing, trigger, force-count, flow, master/interlace/status/counter, vertical sync, and partial stereo-status fields.

Most fields are packed into 32-bit register words with recurring layouts: low/high 16-bit value pairs, 13- to 15-bit timing coordinates, single-bit control/status/clear fields, small enum selectors, and high-bit enable or pending flags.

## Control Flow

There is no executable control flow in this header chunk. Runtime behavior is supplied by downstream AMDGPU display/DC code that includes this file and combines these constants with matching register offsets.

The implied consumer flow is:

1. Select the MMIO register address from the corresponding DCN 3.0.2 offset/register-list header.
2. Use the `__SHIFT` macro to position a field value and the `_MASK` macro to isolate or preserve the target field.
3. Write or read the hardware register through AMD display register helper macros.
4. For status, interrupt, CRC, counter, and readback registers, extract fields with the same masks and shifts.

The chunk itself is ordered by generated hardware address blocks, not by C dependency. Repeated per-pipe blocks (`FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE n`, `OPP_PIPE_CRCn`, `ODMn`, and `OTGn`) share field layouts with only the instance number changed.

## State Model

No C storage is declared here, but the macros describe hardware state:

- Formatter state: clamp ranges, color format, dynamic expansion, pixel/subsampling mode, dither/truncate/FRC configuration, random seeds, offsets, low-power 4:2:0 memory state, and double-buffer update pending bits.
- Pattern generator state: test-pattern enable/mode, ramp parameters, active dimensions, colors, output segment location, and pending double-buffer updates.
- OPP buffer/pipe state: segmentation, repetition, 3D dummy data, pipe clock enable/on state, digital bypass, and pipe-level CRC configuration/result state.
- DSC routing state: per-DSCRM forwarding enable, source selection, slice geometry, and compressed stream byte-rate fields.
- Perfmon state: selected events, counted-value selectors, state for counters 0-7, count-off interrupt status/clear controls, high/low counter values, and run-enable gating.
- ODM input state: soft resets, underflow status and interrupt handling, selected OPP/segment sources, data/DSC format, bytes per pixel, slice/segment widths, clock state, and memory selection.
- OTG state: timing totals and windows, sync polarity/mode, dynamic refresh-rate VTotal changes, interrupt/event status and clear bits, trigger inputs, master enable, interlace/stereo status, CRC capture windows/data, snapshot/readback counters, update locking, global sync lock, flow control, and static-screen/3D/DSC positioning state.

Several field names imply hardware access semantics that are not encoded by the mask values alone, including `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, `*_EVENT_OCCURRED`, `*_PENDING`, `*_LOCK`, `*_READBACK_DB_REG_VALUE_EN`, and clock `*_ON` fields.

## Dependencies

This chunk depends on the rest of `dcn_3_0_2_sh_mask.h` for a complete generated macro namespace. It also depends on the paired DCN 3.0.2 register offset/header files, because masks and shifts are only meaningful when used with the correct register addresses.

Downstream consumers are AMDGPU display/DC register programming paths under `drivers/gpu/drm/amd/display` and related generated register helper tables. These users typically depend on exact macro spellings through helper macros that assemble register, mask, and shift names at compile time.

The hardware dependency is the DCN 3.0.2 ASIC register layout. This file is generated hardware-interface data; the legal enum values, reset values, access types, and sequencing constraints must come from hardware documentation or higher-level driver code.

## Risks

- A wrong shift or mask can silently program the wrong hardware field, affecting display timing, color formatting, dithering, DSC routing, OPP clocks, CRC capture, underflow handling, interrupts, global sync lock, or dynamic refresh behavior.
- Repeated instance blocks are vulnerable to prefix drift. An incorrect `FMT3`, `OPP_PIPE_CRC4`, `ODM2`, or `OTG1` prefix would compile but bind a field to the wrong generated namespace.
- The chunk boundaries split registers. Lines 24908-24909 are only the mask half of `FMT1_FMT_CLAMP_COMPONENT_G`, while lines 27452-27458 provide only the shift half of `OTG1_OTG_STEREO_STATUS`; completeness must be checked against adjacent chunks.
- Field names ending in status, pending, clear, or ack imply side effects or read-only/write-one-to-clear behavior, but this header does not express those access rules. Consumers must preserve sequencing in the higher-level register programming code.
- High-bit masks such as `0x80000000L` and full-width-style masks rely on downstream code using the expected register-width types. Treating these as signed arithmetic values would be unsafe outside normal kernel register-helper conventions.
- Generated macro names are part of the build API. Renaming, deduplicating, or normalizing apparent repetitions would break generated `SF`/register-list style consumers.

## Unresolved Cross-Chunk References

- The previous chunk owns the start of the `FMT1_FMT_CLAMP_COMPONENT_G` register and earlier `FMT1_FMT_CLAMP_COMPONENT_R` definitions.
- `FMT0`, `DPG0`, `OPPBUF0`, `OPP_PIPE0`, and `OPP_PIPE_CRC0` are outside this range; this slice starts after those OPP0 definitions.
- The chunk covers OPP/formatter instances only through `4`; any `5` or later instances, if present for this ASIC header, are outside this slice.
- Register offsets, enum meanings, reset values, and access permissions are not present here and must be resolved from paired generated offset/enum headers or display driver code.
- `OTG1_OTG_STEREO_STATUS` is incomplete in this chunk: masks for the visible shift fields and subsequent `OTG1` stereo/snapshot/interrupt/update/CRC/global-control definitions continue after line 27458.
- Higher-level sequencing for update locks, GSL, DRR, CRC one-shot capture, interrupt clearing, and double-buffer programming is outside this header and must be researched in AMD display/DC consumers.


### chunk_f375300bc1c5_0012 lines 27459-29928

# Chunk Research: chunk_f375300bc1c5_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 27459-29928

## Scope

This chunk is a generated AMD DCN 3.0.2 ASIC register shift/mask header segment. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro, with register comment headers such as `//OTG2_OTG_H_TOTAL` grouping fields by hardware register.

The range starts inside the `OTG1_OTG_STEREO_STATUS` register group, after the shift macros and at the first visible mask macro. It then completes the remaining `OTG1` OPTC/OTG field definitions, covers the complete `dce_dc_optc_otg2_dispdec` and `dce_dc_optc_otg3_dispdec` address blocks, and ends inside the beginning of `dce_dc_optc_otg4_dispdec` at `OTG4_OTG_VERT_SYNC_CONTROL`.

Visible prefix counts are approximately 497 `OTG1` defines, 716 `OTG2` defines, 716 `OTG3` defines, and 212 `OTG4` defines. `OTG2` and `OTG3` are complete repeated instances in this chunk; `OTG1` and `OTG4` are partial because of the chunk boundaries.

## APIs And Data Defined

The chunk exposes C preprocessor constants consumed by AMDGPU Display Core register programming code. It does not define functions, types, storage objects, or callable APIs.

Major visible register families include:

- Timing geometry: horizontal/vertical totals, blank intervals, sync A positions and controls, timing division, nominal/current status counters, frame/VF/HV counters, and count reset/repetition controls.
- Dynamic refresh and v-total control: `OTG*_OTG_V_TOTAL_*`, `OTG*_OTG_DRR_*`, set-v-total-min interrupt status, trigger windows, last-used v-total, and average-frame fields.
- Trigger and flow control: `TRIGA`, `TRIGB`, manual trigger bits, force-count-now control, flow-control source/polarity/granularity/status, and manual flow-control registers.
- Stereo and interlace: stereo force-next-eye, stereo status/control, 3D structure control, interlace enable/status/force-next-field, field number, stereo sync, and eye-selection fields.
- Snapshot and interrupts: snapshot status/control/position/frame, general OTG interrupt-control bits, vertical interrupt 0/1/2 position/control, vstartup/vupdate/vready global sync status, and DRR interrupt status.
- CRC and readback: CRC control/select/pending bits, CRC windows, CRC data outputs for channels 0-3, CRC mask registers, static-screen control, and pixel data readback fields.
- Update and synchronization: update lock, double-buffer pending/update mode fields, master update mode/lock, GSL control/windows/vsync gap, vupdate keepout, and global control 0-4.
- Miscellaneous OTG state: master enable, blank data color and extended color fields, clock control, DSC start position, pipe update status, request control, M-constant DTO phase/modulo, and spare register.

Each field macro follows the local naming convention:

- `OTGn_REGISTER__FIELD__SHIFT` gives the bit offset.
- `OTGn_REGISTER__FIELD_MASK` gives the already-shifted bit mask, usually with `L` suffix.

## Control Flow

There is no executable control flow in this range. Runtime behavior is created when other driver code uses these macros with AMD DC register access helpers to compose register values, extract status bits, clear sticky events, or poll hardware state.

The implicit flow visible from the macro groups is hardware-oriented:

1. Timing and DRR fields program the generated scanout counters and variable refresh boundaries.
2. Trigger, force-count, flow-control, GSL, and master-update fields coordinate update timing across OTG instances.
3. Interrupt/status fields expose events such as snapshot, vertical interrupt windows, vstartup/vupdate/vready, force-vsync-next-line, DRR timing updates, and v-total reach.
4. CRC/readback fields support diagnostics or validation by selecting CRC modes/windows and reading accumulated channel CRCs.
5. Stereo/interlace/3D fields alter or report field/eye sequencing.

Because this is a generated mask header, ordering is primarily declarative. The repeated `OTG2` and `OTG3` blocks are structurally aligned hardware instances rather than control-flow branches.

## State And Data Effects

The chunk itself mutates no state. Its constants describe hardware register bit layout and are intended to be used by code that reads or writes memory-mapped display controller registers.

State affected by consumers includes:

- OTG timing generator programming: total/blank/sync intervals, clock/reset/master enable, horizontal count behavior, and DSC start position.
- Display update synchronization: double-buffer pending bits, update locks, global/master update modes, vupdate keepout, GSL timing windows, and manual flow control.
- Event and interrupt state: enable/type/status/clear fields for snapshots, vertical interrupts, vstartup/vupdate/vready, DRR events, vsync nominal, and forced-vsync behavior.
- Diagnostics and validation state: CRC capture modes, selected CRC channels, CRC window bounds, static-screen detection, pixel readback, frame counters, and status counters.
- Mode-specific scanout state: interlace, stereo, 3D structure, field number, eye selection, blank color, and flow-control input state.

Several fields are status or pending bits (`*_STATUS`, `*_OCCURRED`, `*_PENDING`, `*_BUSY`, `*_CLOCK_ON`, `*_CURRENT_*`). Several others are control or clear/ack bits (`*_EN`, `*_CLEAR`, `*_ACK`, `*_MSK`, `*_TYPE`, `*_MODE`, `*_LOCK`). Correct caller behavior depends on the hardware semantics documented elsewhere, not in this generated header.

## Dependencies

This chunk depends on the surrounding generated header for include guards, earlier/later register blocks, and consistency with companion register address headers. The masks here are only useful when paired with register address definitions for the same DCN 3.0.2 ASIC block.

Downstream users are expected to be AMDGPU DC code that includes this file directly or indirectly, commonly through generated register list structures and helper macros that map register names, masks, and shifts into `REG_SET`, `REG_GET`, `REG_UPDATE`, or equivalent register-access operations.

The visible address blocks are:

- Continuing `OTG1` definitions from an earlier `dce_dc_optc_otg1_dispdec` block.
- `dce_dc_optc_otg2_dispdec`, starting at line 28027.
- `dce_dc_optc_otg3_dispdec`, starting at line 28853.
- `dce_dc_optc_otg4_dispdec`, starting at line 29679 and continuing past this chunk.

The repeated block layout implies dependency on a generator or hardware register database that emits the same field layout for each OTG instance with only the `OTGn` prefix changed.

## Risks And Invariants

- Chunk boundaries split register groups. The range begins after the `OTG1_OTG_STEREO_STATUS` shift macros but includes that register's masks; it ends immediately before `OTG4_OTG_STEREO_STATUS`.
- Positional and textual consistency across OTG instances is important. `OTG2` and `OTG3` are complete parallel blocks; `OTG4` should continue with the same sequence after this chunk.
- A mismatch between a `__SHIFT` and `_MASK` pair would cause incorrect field packing or extraction. Many fields use multi-bit masks such as `0x7FFF0000L`, `0x03000000L`, or `0xFFFFFFFFL`, so bit-width changes must be deliberate.
- Several macros encode write-one-to-clear or event-clear semantics by name, but the header cannot enforce access policy. Incorrect consumers may accidentally clear sticky interrupt/event state.
- Status, pending, and busy fields may be read-only in hardware, while neighboring enable/clear/mode fields are writable. The macro layer does not distinguish access type.
- Generated headers are high-risk to manually edit because downstream register structures and driver code often rely on exact names. Renaming one field breaks compile-time references; changing a value silently changes hardware programming.
- The `L` suffix and full-width constants such as `0xFFFFFFFFL` should be preserved to match the generator's expected integer type behavior in C preprocessing contexts.

## Unresolved Cross-Chunk References

- The beginning of `OTG1` is outside this chunk, including the `OTG1_OTG_STEREO_STATUS` comment and shift definitions immediately before line 27459.
- The continuation of `OTG4` is outside this chunk, starting with `OTG4_OTG_STEREO_STATUS` at line 29929.
- Other OTG instances, if present after `OTG4`, are not visible here.
- The companion register address definitions for these mask/shift macros are outside this chunk, likely in another generated `*_offset.h` or related ASIC register header.
- The driver code that consumes these macros and gives semantic meaning to register writes/reads is outside this chunk.
- The hardware register database or generation script that guarantees field layout parity across `OTG1` through `OTG4` is not visible in this source range.


### chunk_98286c6035ab_0013 lines 29929-32326

# Chunk Research: chunk_98286c6035ab_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 29929-32326

## Scope

This chunk is a generated-style AMD DCN 3.0.2 register field header slice. It contains only C preprocessor constants: each hardware register field is represented by a `__SHIFT` macro and a matching `__MASK` macro. There are no functions, structs, enums, executable statements, or local includes in this line range.

The slice starts at `OTG4_OTG_STEREO_STATUS`, after prior OTG4 status/counting definitions, and ends inside the `DP_AUX1_AUX_DPHY_TX_CONTROL` field group. It covers 2170 `#define` lines across several display-controller address blocks.

## APIs and Data Surface

The API surface is macro-only. Consumers combine the register address definitions from sibling `*_offset.h`/`*_d.h` files with these field masks and shifts to construct register reads, writes, and read-modify-write operations.

Main macro families in this chunk:

- `OTG4_*`: output timing generator 4 field definitions for stereo, snapshots, interrupts, update locks, double buffering, blank colors, vertical interrupts, CRC capture, static screen state, 3D structure, global sync lock, DRR timing, DTO, DSC start position, and pipe update status.
- OPTC misc: `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON17_*`: performance counter/control/value fields for the OPTC perfmon block.
- `DC_I2C_*`: DIO I2C software control, arbitration, interrupts, SW status, DDC1-DDC5 hardware status/speed/setup, transaction registers, data, EDID detect, read-request interrupt, scratch registers, DIO memory power, clock gating, resets, HDMI RX status timer, and generic interrupt fields.
- `HPD0_*` through `HPD4_*`: hot-plug-detect interrupt/status/control/timer/filter fields, repeated with per-instance prefixes.
- `DC_PERFMON18_*`: performance counter/control/value fields for the DIO perfmon block.
- `DP_AUX0_*`: complete AUX0 control, software and link-service control/status/data, DPHY TX/RX control/status, GTC sync control/error/status, and AUX PHY wake fields.
- `DP_AUX1_*`: beginning of AUX1, through `DP_AUX1_AUX_DPHY_TX_CONTROL`.

## Control Flow

There is no runtime control flow in this chunk. The logical control flow implied by the fields is hardware sequencing:

- OTG4 update programming uses lock and pending bits such as `OTG_UPDATE_LOCK`, `OTG_MASTER_UPDATE_LOCK`, `UPDATE_LOCK_STATUS`, `OTG_UPDATE_PENDING`, and per-feature double-buffer pending bits. Driver code must typically set/clear locks around timing-related programming and then poll pending/status bits.
- OTG4 interrupt flows pair enable/mask/type/status/clear fields. Examples include vertical interrupt controls, snapshot interrupts, GSL/vsync-gap interrupts, global sync status events, and DRR timing event status.
- OTG4 CRC control fields select continuous versus one-shot capture modes, source selection, stereo/interlace modes, and expose CRC data registers plus channel masks.
- DC I2C and DP AUX flows expose a common hardware transaction pattern: request/control fields start operations; arbitration fields coordinate SW/DMCU access; interrupt fields expose done/ack/mask bits; status fields report completion, timeout, overflow, disconnect, partial-byte, invalid signaling, NACK-like errors, and reply byte counts; data/index fields read or write transaction payload bytes.
- HPD flows expose sense/status bits, polarity/enable/ack control, connection and RX interrupt timing, fast-training delays, and toggle filter delays for each HPD instance.
- Perfmon blocks expose event selection, run/stop selection, counted-value selection, interrupt enable/status/ack, state selection, and low/high result fields.

## State and Register Semantics

Important state exposed by this chunk includes:

- OTG4 stereo and 3D state: current eye, stereo sync output/selection, force-next-eye pending state, current 3D structure state, stereo enable, field-number selection, and 3D frame-count reset/pending fields.
- OTG4 timing/update state: snapshot position/frame counters, vertical interrupt line windows, VSTARTUP/VUPDATE/VREADY parameters, global sync event status/clear bits, update locks, keepout windows, global update lock selection, manual flow/trigger controls, DRR event windows/ranges, and pipe update pending bits.
- OTG4 display data state: blank color channel fields split across base 10-bit components and extension fields, DSC start position, request mode for horizontal duplicate, and static-screen interrupt/override status.
- OPTC/ODM state: DWB and GSL source selection, OPTC clock gating/test clock, ODM memory power force/disable/status for memory banks 0-9, and spare registers.
- DIO state: I2C bus ownership, DDC line setup/speed/status, EDID detect states, transaction slots, scratch registers, DIO/DIG clock gating, DIG FE/BE soft reset, DIO memory power state/control, HDMI RX status timer, and generic interrupt message/clear fields.
- HPD state: raw and delayed HPD sense, HPD RX interrupt state, connect/disconnect debounce timer values, interrupt polarity/enable/ack, connection timers, RX interrupt timers, and fast-train delay enables.
- AUX state: AUX enable/reset/reset-done, HPD selection, impedance calibration request, test/deglitch/spare fields, SW and link-service transaction status, AUX arbitration, interrupt ack/mask/status, payload byte data/indexing, DPHY timing controls, TX/RX state, GTC sync controller state, GTC error thresholds, and PHY wake request/ack state.

## Dependencies

This header slice depends on the surrounding generated register ecosystem:

- Register address macros are not in this chunk. The `mm*`/`reg*` address and base-index definitions live in matching offset/address headers such as `dcn_3_0_2_offset.h` or related generated ASIC register headers.
- Driver-side access helpers are outside this chunk. Typical consumers use macros like `REG_SET`, `REG_UPDATE`, field-list structures, or generated register tables to pair these masks/shifts with MMIO register addresses.
- Semantic meanings of enumerated field values are not defined here. Multi-bit fields such as `AUX_ARB_STATUS`, `OTG_GSL_MASTER_MODE`, `PERFCOUNTER_INC_MODE`, `DC_I2C_DDC_SELECT`, `ODM_MEM*_PWR_FORCE`, and CRC source selectors require external hardware docs or driver constants.
- The repeated HPD, DDC, AUX, DIG, ODM, and perfmon patterns depend on instance mapping elsewhere. This chunk gives per-instance bit layouts but not which physical connector or engine each instance maps to at runtime.

## Risks and Edge Cases

- The file is generated and macro-dense. Manual edits risk desynchronizing field masks from silicon definitions.
- Several macro names include a duplicated `MASK` suffix because the hardware field itself is named `*_MASK`, for example interrupt mask fields such as `AUX_SW_DONE_MASK_MASK` and CRC channel mask fields. Consumers must distinguish the field name from the generated bit-mask suffix.
- Some fields have alias macros sharing the same shift and mask, such as AUX arbitration request/pending aliases (`AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; similarly for DMCU). Code that treats macro names as unique hardware fields should account for aliases.
- Many status/ack/clear fields are write-sensitive hardware controls. Using masks without preserving neighboring bits can acknowledge interrupts, clear events, or trigger resets unintentionally.
- The chunk crosses multiple address blocks. Any automated parser must retain address-block context from comments, but comments are not formal C symbols.
- DP AUX0 and AUX1 are highly parallel, but this slice only includes the beginning of AUX1. Cross-instance comparisons should not assume AUX1 is incomplete in the file, only in this chunk.
- Some field widths differ from older ASIC generations. For example, `DP_AUX*_AUX_SW_STATUS__AUX_ARB_STATUS_MASK` is `0xE0000000L` in this DCN 3.0.2 slice, while older DCE headers may use narrower masks. Cross-generation sharing must use the ASIC-specific header.

## Unresolved Cross-Chunk References

- The line range starts after earlier OTG4 status/counting definitions. Preceding chunk(s) likely define `OTG4_OTG_STATUS`, count/reset, forced-vsync, and related timing fields that complete the OTG4 programming model.
- The line range ends inside `DP_AUX1_AUX_DPHY_TX_CONTROL`; following chunk(s) should contain AUX1 RX control/status, GTC sync, PHY wake, and subsequent AUX instances or DIO blocks.
- Register address/base-index definitions for every macro family are outside this chunk and must be consulted to map fields to MMIO offsets.
- Higher-level driver code using these masks is outside this header. Behavior such as lock ordering, polling timeouts, interrupt acknowledgment policy, and connector-to-HPD/AUX/DDC mapping cannot be proven from this chunk alone.


### chunk_4fff74fb92ee_0014 lines 32327-34702

# Chunk Research: chunk_4fff74fb92ee_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 32327-34702

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks. There are no C functions, structs, type definitions, runtime branches, or storage objects in the requested range.

The API surface is the macro namespace consumed by AMDGPU display code through generated register access tables. The source file is included by DCN 3.0.2 resource code, and related consumers use field-map macros such as `SE_SF(...)` or `LE_SF(...)` to bind register names and field names to these `*_SHIFT` and `*_MASK` constants.

This range contains 2,174 `#define` lines, 187 register/address-block comments, and 15 blank lines. It begins in the middle of the DP AUX1 block at `DP_AUX1_AUX_DPHY_RX_CONTROL0` and ends in the middle of `DP0_DP_SEC_CNTL`, before that register's remaining masks and later DP secondary-data registers.

## Register API Blocks

### DP AUX1 tail

Lines 32327-32468 finish the visible tail of `dce_dc_dio_dp_aux1_dispdec`. The chunk defines field layouts for:

- `DP_AUX1_AUX_DPHY_RX_CONTROL0` and `DP_AUX1_AUX_DPHY_RX_CONTROL1`: receive window, half-symbol detection, transition filtering, below-threshold detection policy, phase-detect length, threshold, precharge skip, and timeout fields.
- `DP_AUX1_AUX_DPHY_TX_STATUS` and `DP_AUX1_AUX_DPHY_RX_STATUS`: transmit/receive active state and measured half-symbol period fields.
- `DP_AUX1_AUX_GTC_SYNC_CONTROL`, `DP_AUX1_AUX_GTC_SYNC_ERROR_CONTROL`, `DP_AUX1_AUX_GTC_SYNC_CONTROLLER_STATUS`, and `DP_AUX1_AUX_GTC_SYNC_STATUS`: GTC sync enable, impedance-calibration, lock acquire/maintain periods, retry/error thresholds, lock/error/status/ack bits, protocol receive errors, reply byte count, NACK, and master-request status.
- `DP_AUX1_AUX_PHY_WAKE_CNTL`: PHY wake go, pending, priority, and ack bits.

The earlier AUX1 control, software transaction, arbitration, interrupt, status, and data-register fields precede this chunk.

### DP AUX2, AUX3, and AUX4

Lines 32472-33482 define complete repeated address blocks for `dce_dc_dio_dp_aux2_dispdec`, `dce_dc_dio_dp_aux3_dispdec`, and `dce_dc_dio_dp_aux4_dispdec`. Each channel exposes the same generated field API:

- `AUX_CONTROL`: channel enable, reset/reset-done, link-service read/update behavior, HPD disconnect handling, mode detect, HPD select, impedance calibration request enable, test mode, deglitch enable, and spare high bits.
- `AUX_SW_CONTROL`: software transaction go bit, link-service read trigger, start delay, and write byte count.
- `AUX_ARB_CONTROL`: AUX arbitration priority/status, no-queued-go controls, software and DMCU register-use request/pending/done bits. The request and pending names intentionally share the same shift/mask for both software and DMCU paths.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/ack/mask fields.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: done/request, timeout state, timeout, overflow, HPD disconnect, partial byte, non-AUX mode, minimum-count violation, invalid stop/sync/start/receive conditions, reply byte count, CP IRQ, arbitration status, update, and update ack fields.
- `AUX_SW_DATA` and `AUX_LS_DATA`: indexed byte access for software and link-service AUX FIFOs.
- `AUX_DPHY_TX_REF_CONTROL`, `AUX_DPHY_TX_CONTROL`, `AUX_DPHY_RX_CONTROL0`, `AUX_DPHY_RX_CONTROL1`, `AUX_DPHY_TX_STATUS`, and `AUX_DPHY_RX_STATUS`: AUX physical-layer timing, transmit precharge, mode-detect delay, receive detection windows/thresholds, timeout length, and TX/RX status fields.
- `AUX_GTC_SYNC_*`: GTC synchronization control, error thresholds, controller status/ack bits, and protocol status.
- `AUX_PHY_WAKE_CNTL`: PHY wake control/status bits.

These macros are the low-level interface used by DP AUX transaction, link-service, GTC sync, HPD interaction, and AUX PHY setup code. The chunk does not encode the sequencing rules, but the field names imply hardware state machines around software transactions, arbitration ownership, interrupt handling, DPHY receive/transmit timing, and GTC synchronization.

### VPG0

Lines 33486-33664 define `dce_dc_dio_dig0_vpg_vpg_dispdec`, the video packet generator field layouts for DIG0:

- `VPG0_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG0_VPG_GENERIC_PACKET_DATA`: indexed generic packet RAM/register access fields.
- `VPG0_VPG_GSP_FRAME_UPDATE_CTRL`: generic stream packet frame-update enable, line-reference, priority, send/pending/deadline status, any-line mode, per-GSP line-reference fields, and line number fields.
- `VPG0_VPG_GSP_IMMEDIATE_UPDATE_CTRL`: immediate-update enable/send/pending/deadline/any-line controls and line-reference/line-number fields for GSP slots.
- `VPG0_VPG_GENERIC_STATUS`: generic status bits, including generic double-buffer update lock.
- `VPG0_VPG_MEM_PWR`: memory power force/disable/status fields.
- `VPG0_VPG_ISRC1_2_ACCESS_CTRL` and `VPG0_VPG_ISRC1_2_DATA`: indexed ISRC packet access.
- `VPG0_VPG_MPEG_INFO0` and `VPG0_VPG_MPEG_INFO1`: MPEG info packet payload byte fields.

These symbols are typically used by stream-encoder paths that program HDMI/DP info packets and generic secondary-data packets.

### AFMT0

Lines 33667-33827 define `dce_dc_dio_dig0_afmt_afmt_dispdec`, the audio formatter field layouts for DIG0:

- `AFMT0_AFMT_VBI_PACKET_CONTROL`, `AFMT0_AFMT_AUDIO_PACKET_CONTROL2`, and `AFMT0_AFMT_AUDIO_PACKET_CONTROL`: audio/VBI packet transmission controls, layout override, send/continue modes, and HBR/audio packet enables.
- `AFMT0_AFMT_AUDIO_INFO0` and `AFMT0_AFMT_AUDIO_INFO1`: channel count, coding type, sample size/frequency, channel allocation, level shift, downmix inhibition, and LFE playback fields.
- `AFMT0_AFMT_60958_0`, `_1`, and `_2`: IEC 60958 channel status, source/category, clock accuracy, copyright, emphasis, CGMS-A, original sampling frequency, word length, and related audio metadata bits.
- `AFMT0_AFMT_AUDIO_CRC_CONTROL` and `AFMT0_AFMT_AUDIO_CRC_RESULT`: CRC enable/continue/result-valid and result byte fields.
- `AFMT0_AFMT_RAMP_CONTROL0` through `_3`: ramp enable and ramp control/data fields.
- `AFMT0_AFMT_STATUS`: audio FIFO overflow/underflow/status and ack bits.
- `AFMT0_AFMT_INFOFRAME_CONTROL0`, `AFMT0_AFMT_AUDIO_SRC_CONTROL`, and `AFMT0_AFMT_MEM_PWR`: infoframe update, audio source select, and AFMT memory power controls.

The visible fields support HDMI/DP audio packet formatting and status reporting, but policy for sample-rate selection, channel layout, and packet cadence is implemented outside this generated header.

### DME0

Lines 33830-33854 define `dce_dc_dio_dig0_dme_dme_dispdec`:

- `DME0_DME_CONTROL`: DME enable/reset, stream source, data source select, and mode select fields.
- `DME0_DME_MEMORY_CONTROL`: DME memory power force/disable/status fields.

The names suggest display metadata engine control and power state configuration. No packet or metadata payload semantics are visible in this chunk.

### DIG0, HDMI, and TMDS

Lines 33857-34477 define `dce_dc_dio_dig0_dispdec`, a broad set of DIG0 front-end/back-end, HDMI, and TMDS register field macros:

- `DIG0_DIG_FE_CNTL`: front-end source select, symclk gating, clock enable, swap, TMDS/DP mode select, DIG start, pixel doubling, stereo sync, and generic DP mode controls.
- `DIG0_DIG_OUTPUT_CRC_CNTL` and `DIG0_DIG_OUTPUT_CRC_RESULT`: output CRC control/result fields.
- `DIG0_DIG_CLOCK_PATTERN`, `DIG0_DIG_TEST_PATTERN`, and `DIG0_DIG_RANDOM_PATTERN_SEED`: test/random pattern controls.
- `DIG0_DIG_FIFO_STATUS`: FIFO error/status, FIFO level, overflow/underflow ack/mask, and stream disable status fields.
- `DIG0_HDMI_METADATA_PACKET_CONTROL`: metadata line, line-reference, send, pending, deadline, and priority fields.
- `DIG0_HDMI_CONTROL` and `DIG0_HDMI_STATUS`: HDMI packet generation version, keepout, deep color enable/depth, scrambling, clock channel rate, HDMI disable, null-packet behavior, clocks-per-character, pixel-data period, and control-period state.
- `DIG0_HDMI_AUDIO_PACKET_CONTROL`, `DIG0_HDMI_ACR_PACKET_CONTROL`, `DIG0_HDMI_VBI_PACKET_CONTROL`, `DIG0_HDMI_INFOFRAME_CONTROL0`, and `DIG0_HDMI_INFOFRAME_CONTROL1`: audio, ACR, VBI, infoframe, and update controls.
- `DIG0_HDMI_GENERIC_PACKET_CONTROL0`, `_5`, `_6`, and `_10`: rich per-packet controls for generic packets 0-3 and 4-7, including send, continue, line, line-reference, priority, send-pending, deadline, and any-line fields.
- `DIG0_HDMI_GENERIC_PACKET_CONTROL1` through `_4` and `_7` through `_9`: generic packet line fields.
- `DIG0_HDMI_DB_CONTROL`: double-buffer selection and update control across ACP, ISRC, VBI, infoframe, generic packets, GCP, ACR, metadata, AMP, and VTEM.
- `DIG0_HDMI_ACR_32_0`, `_32_1`, `_44_0`, `_44_1`, `_48_0`, `_48_1`, `DIG0_HDMI_ACR_STATUS_0`, and `_1`: ACR CTS/N values and sent-value readbacks.
- `DIG0_AFMT_CNTL`, `DIG0_DIG_BE_CNTL`, `DIG0_DIG_BE_EN_CNTL`, `DIG0_TMDS_CNTL`, `DIG0_TMDS_CONTROL_CHAR`, `DIG0_TMDS_CONTROL0_FEEDBACK`, `DIG0_TMDS_STEREOSYNC_CTL_SEL`, `DIG0_TMDS_SYNC_CHAR_PATTERN_*`, `DIG0_TMDS_CTL_BITS`, `DIG0_TMDS_DCBALANCER_CONTROL`, `DIG0_TMDS_SYNC_DCBALANCE_CHAR`, `DIG0_TMDS_CTL0_1_GEN_CNTL`, `DIG0_TMDS_CTL2_3_GEN_CNTL`, `DIG0_DIG_VERSION`, `DIG0_DIG_LANE_ENABLE`, and `DIG0_FORCE_DIG_DISABLE`: DIG back-end enable/source, lane enable, TMDS control characters, data balance, sync characters, generated control symbols, version, and forced disable fields.

Consumer search shows `DIG0_HDMI_CONTROL` and related fields are mapped by stream-encoder headers such as `dce_stream_encoder.h`, `dcn10_stream_encoder.h`, and `dcn32_dio_stream_encoder.h`, indicating these generated macros participate in the generic stream-encoder register abstraction rather than being called directly.

### DP0 start

Lines 34480-34702 begin `dce_dc_dio_dp0_dispdec`:

- `DP0_DP_LINK_CNTL`: DP link training complete, phy enable, active, and stream enable fields.
- `DP0_DP_PIXEL_FORMAT`, `DP0_DP_MSA_COLORIMETRY`, and `DP0_DP_CONFIG`: pixel encoding/depth/format and configuration fields.
- `DP0_DP_VID_STREAM_CNTL`, `DP0_DP_STEER_FIFO`, `DP0_DP_MSA_MISC`, `DP0_DP_VID_TIMING`, `DP0_DP_VID_N`, `DP0_DP_VID_M`, `DP0_DP_LINK_FRAMING_CNTL`, `DP0_DP_HBR2_EYE_PATTERN`, `DP0_DP_VID_MSA_VBID`, and `DP0_DP_VID_INTERRUPT_CNTL`: stream enable/status, MSA timing/color/VBID fields, video M/N generation, link framing, HBR2 eye pattern, steering/TU FIFO overflow status/ack/mask, and stream-disable interrupt handling.
- `DP0_DP_DPHY_CNTL`, `DP0_DP_DPHY_TRAINING_PATTERN_SEL`, `DP0_DP_DPHY_SYM0`, `_SYM1`, `_SYM2`, `DP0_DP_DPHY_8B10B_CNTL`, `DP0_DP_DPHY_PRBS_CNTL`, `DP0_DP_DPHY_SCRAM_CNTL`, `DP0_DP_DPHY_CRC_EN`, `DP0_DP_DPHY_CRC_CNTL`, `DP0_DP_DPHY_CRC_RESULT`, `DP0_DP_DPHY_CRC_MST_CNTL`, `DP0_DP_DPHY_CRC_MST_STATUS`, `DP0_DP_DPHY_FAST_TRAINING`, and `DP0_DP_DPHY_FAST_TRAINING_STATUS`: DP physical-layer control, FEC status, training pattern, symbol injection, 8b/10b, PRBS, scrambler, CRC, MST CRC phase status, and fast-training controls/status.
- `DP0_DP_SEC_CNTL`: the chunk includes the shift definitions through `DP_SEC_GSP4_ENABLE__SHIFT` and the first masks through `DP_SEC_MPG_ENABLE_MASK` at line 34702. Remaining GSP5-GSP7 shift/mask definitions and subsequent DP secondary-data controls continue after this range.

Stream-encoder consumer headers map `DP0_DP_SEC_CNTL` fields for secondary-data packet enables, including stream, ASP, ATP, AIP, ACM, GSP, and MPG enables. This chunk only captures the beginning of that DP0 secondary-data API.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header, selects a generated register instance, and reads or writes fields using the paired shift/mask macros.

The implicit control flows represented by the field names include:

- DP AUX transaction flow: enable/reset channel, arbitrate register ownership, start software transactions, inspect done/request/error/status fields, acknowledge interrupts, and program DPHY/GTC timing.
- VPG/HDMI generic packet flow: program packet RAM/data fields, set frame or immediate update mode, trigger sends, poll/send-pending/deadline status, and coordinate double-buffer updates.
- AFMT audio flow: configure audio info/channel status packets, enable packet generation, monitor FIFO status and CRC result fields.
- DIG/HDMI/TMDS flow: choose front-end source and output mode, enable HDMI/deep color/scrambling/TMDS controls, program ACR and packet controls, and observe FIFO or HDMI state fields.
- DP link flow: enable PHY/link/stream, program video timing/M/N/MSA/framing, configure DPHY training/scrambling/CRC/FEC/fast training, and enable secondary-data packet streams.

All ordering constraints, polling loops, interrupt ack semantics, and hardware side effects are external to this file.

## State

The chunk defines immutable compile-time constants, not runtime state. The state represented by those constants falls into several categories:

- Configuration fields: channel enables, reset bits, HPD select, packet enables, timing windows, source selects, color/depth/format selection, clock/channel-rate controls, DPHY training, PRBS/scrambler/CRC controls, and memory power controls.
- Live status fields: AUX TX/RX state, GTC lock/errors, send-pending, deadline missed, HDMI status, FIFO level/status, link active, FEC active, CRC result-valid, and fast-training state.
- Sticky interrupt or error fields: AUX done/error interrupt fields, FIFO overflow/underflow, stream-disable interrupt, GTC critical/potential/definite error flags, and fast-training complete occurred.
- Ack/clear fields: generated `*_ACK` symbols and status ack bits for AUX, GTC sync, FIFO, stream-disable, CRC MST phase error, and fast-training completion.
- Indexed data windows: AUX software/link-service data, VPG generic packet data, ISRC data, and MPEG/audio payload byte fields.

Because field layouts are exposed as macros, there is no compiler-enforced type checking. Correctness depends on consumers pairing each field macro with the matching register and ASIC generation.

## Dependencies

- Depends on sibling generated address/register headers for DCN 3.0.2. These shift/mask macros are useful only when paired with matching register offset macros and register-access helper code.
- Depends on AMDGPU DC register helper conventions that look up `REG_FIELD__SHIFT` and `REG_FIELD_MASK` names, often via token-pasting in macros such as `SE_SF` and `LE_SF`.
- Depends on source files under AMD display DC/DIO/resource code that include `dcn/dcn_3_0_2_sh_mask.h`; `dcn302_resource.c` includes this file directly.
- Depends on hardware register specifications for DCN 3.0.2. The file appears generated, and its repeated AUX/VPG/DIG/DP patterns should stay synchronized with ASIC XML/header-generation inputs.
- Depends on adjacent chunks for complete register blocks at both boundaries: earlier AUX1 fields before line 32327 and later `DP0_DP_SEC_CNTL`/secondary-data fields after line 34702.

## Risks

- Partial chunk boundaries: the report starts inside AUX1 and ends inside `DP0_DP_SEC_CNTL`, so this chunk alone cannot validate complete per-register field coverage for those boundary blocks.
- Repeated-channel copy/generation risk: AUX2, AUX3, and AUX4 are structurally identical. A one-channel shift or mask mismatch would compile normally but break only a specific connector/AUX channel.
- Semantic aliases: AUX arbitration request and pending fields share identical shift/mask values. This may be intentional read/write naming, but careless consumers could treat them as independent bits.
- `_MASK_MASK` names are generated for hardware fields named `*_MASK`. Driver code must distinguish the macro suffix from the semantic interrupt-mask field name.
- High-bit masks such as `0x80000000L` and full-byte/high-word masks rely on unsigned-style register operations. Misuse in signed arithmetic or nonstandard helper code could cause sign-extension bugs.
- Hardware side effects are invisible. Ack, clear, reset, pending, and send bits may be write-one-to-clear, self-clearing, sticky, or ordered relative to other fields; this header cannot document or enforce those behaviors.
- Packet timing and double-buffer fields are latency/order sensitive. Incorrect masks in HDMI/VPG/AFMT/DP secondary-data paths could manifest as missing infoframes, bad audio metadata, bad ACR values, or intermittent link-training/display issues rather than build failures.
- Manual edits are risky because the file is generated and wide. Regeneration from authoritative hardware data is safer than localized hand changes.

## Unresolved Cross-Chunk References

- Earlier `DP_AUX1_AUX_CONTROL`, `DP_AUX1_AUX_SW_CONTROL`, `DP_AUX1_AUX_ARB_CONTROL`, `DP_AUX1_AUX_INTERRUPT_CONTROL`, `DP_AUX1_AUX_SW_STATUS`, `DP_AUX1_AUX_LS_STATUS`, `DP_AUX1_AUX_SW_DATA`, `DP_AUX1_AUX_LS_DATA`, `DP_AUX1_AUX_DPHY_TX_REF_CONTROL`, and `DP_AUX1_AUX_DPHY_TX_CONTROL` fields are outside this chunk.
- The end of `DP0_DP_SEC_CNTL` is outside this chunk. Lines after 34702 provide at least `DP_SEC_GSP5_ENABLE`, `DP_SEC_GSP6_ENABLE`, and `DP_SEC_GSP7_ENABLE` shift/mask definitions, followed by later DP0 secondary-data control registers.
- Complete DP0 behavior requires later DP secondary-data, MST, link-training, and related DP register blocks not present in this range.
- Exact runtime call sites and sequencing for AUX, VPG, AFMT, HDMI/TMDS, and DP0 programming are outside this generated header and must be resolved in AMDGPU display DIO/link/stream encoder sources.
- Matching DCN 3.0.2 register offset/default headers are outside this chunk; this report cannot prove that every shift/mask macro has a matching register address macro.


### chunk_8ce8e19aedb6_0015 lines 34703-37101

# Chunk Research: chunk_8ce8e19aedb6_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 34703-37101

## Scope

This chunk is a generated-style AMD DCN 3.0.2 ASIC register field shift/mask header segment. It contains preprocessor constants and register-block comments only; it does not define functions, structs, enums, executable statements, storage, or runtime initialization.

The requested range starts inside the `DP0_DP_SEC_CNTL` register, covers the rest of the visible `DP0` DisplayPort secondary-data/audio/MST/DSC/ALPM/GSP definitions, then covers `VPG1`, `AFMT1`, `DME1`, `DIG1`, and most of `DP1`, and ends inside the first `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` mask list.

## APIs And Data Defined

The chunk defines register-field helper macros in two forms:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that field.

The visible API surface is grouped by hardware block comments:

- `DP0_*`: tail of DisplayPort 0 secondary packet control, including SDP enable bits, ISRC/GSP line controls, secondary framing, audio N/M readback, timestamping, ASP packet fields, MST rate/SAT tables and status, DPHY byte-striping/HBR2 controls, MSA timing parameters, MSO controls, DSC enable, double-buffer controls, VBID metadata, ALPM, GSP8-GSP11 controls, and GSP enable double-buffer pending status.
- `VPG1_*`: generic packet indexed access/data bytes, generic packet frame/immediate update bits and pending bits for packet slots 0-14, generic status, memory power controls, ISRC data access, and MPEG infoframe payload words.
- `AFMT1_*`: audio/video infoframe and audio formatter constants for VBI/audio packet controls, channel/speaker/sample info, IEC 60958 status words, CRC control/result/status, ramp generator controls, audio source selection, infoframe control, and AFMT memory power.
- `DME1_*`: dynamic metadata engine control and memory power/status fields.
- `DIG1_*`: DIG front-end/back-end, output CRC, clock/test/random pattern generation, FIFO state, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffering, ACR values/status, AFMT enable, TMDS controls and patterns, DIG version/lane enable, and forced DIG disable.
- `DP1_*`: DisplayPort 1 link, pixel format, MSA/colorimetry/config/video stream/steer FIFO/video timing, link framing, DPHY training/symbol/scrambler/CRC/fast-training, secondary-data/audio/MST/MSO/DSC/ALPM/GSP fields, and GSP enable double-buffer pending status.
- `VPG2_*`: beginning of VPG2 generic packet access/data and frame-update control definitions through `VPG_GENERIC10_FRAME_UPDATE_PENDING_MASK`.

These macros are a compile-time register-field API for MMIO helper code that combines register addresses with masks and shifts to compose read/modify/write values.

## Control Flow

There is no direct control flow in this chunk. The only ordering is textual grouping by generated register comments and address blocks.

The constants imply hardware programming flows in external consumers:

- DisplayPort secondary-data packet programming enables stream/audio/timecode/generic packet classes, configures frame and line timing, asserts send bits, and polls or handles pending/active/deadline-missed status fields.
- MST/MSO flows program rate fractions, stream allocation table entries, SAT update triggers, link timing, and MSO secondary packet enable masks.
- DSC and ALPM flows use enable, bytes-per-pixel, control, debug, powerdown, link-off and auxiliary-wakeup bits around link-state transitions.
- VPG and HDMI generic packet flows write indexed packet data bytes, request frame/immediate updates, and observe pending/double-buffer status.
- AFMT/DIG/TMDS flows program audio packets, CRC/ramp/test patterns, HDMI ACR and generic packet timing, lane enables, and TMDS control symbols.
- DPHY flows program training patterns, symbol generation, scrambling, PRBS, CRC capture, and fast training state.

## State And Data Effects

The chunk itself has no mutable state; every item is a preprocessor constant.

State effects occur only when other code uses the macros for register access:

- `*_ENABLE`, `*_SEND`, `*_UPDATE`, `*_ACK`, `*_RESET`, `*_POWERDOWN`, and `*_FORCE_*` fields can change live display hardware behavior.
- `*_PENDING`, `*_ACTIVE`, `*_STATUS`, `*_READBACK`, `*_RESULT`, and `*_DEADLINE_MISSED` fields expose hardware state, completion, or error conditions.
- Audio, metadata, infoframe, generic packet, and GSP fields affect DisplayPort/HDMI sideband packet transmission.
- DPHY, link-training, scrambling, CRC, lane, and TMDS fields affect the physical or encoded link behavior.
- Memory power fields in `VPG1`, `AFMT1`, and `DME1` affect block-local power state or report power status.

The header does not encode access permissions, reset values, volatile behavior, write-one-to-clear semantics, or sequencing delays.

## Dependencies

This file is protected by `_dcn_3_0_2_SH_MASK_HEADER` and is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides the corresponding register addresses and base indices, such as `mmDP1_DP_LINK_CNTL`.

The macro names and layouts mirror neighboring generated DCN ASIC headers, especially `dcn_3_0_1_sh_mask.h`, and are intended to be consumed by AMD display register-access helper macros/functions that take an address plus field mask/shift definitions. The source tree also contains DCN302 display and DMUB code, but direct inclusion/consumption of this exact mask header is outside the requested chunk and was not visible in the chunk itself.

No external library or kernel API is declared here. Hardware semantics come from the AMD register database and from consuming display-driver code outside this range.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 34703 begins after earlier `DP0_DP_SEC_CNTL` shift definitions, and line 37101 stops before the remaining `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` pending masks.
- Every mask must match its paired shift and field width. A single incorrect bit silently causes wrong MMIO programming.
- Instance prefixes are significant. `DP0` and `DP1`, `VPG1` and `VPG2`, and `DIG1`/`AFMT1`/`DME1` names must not be collapsed even when field layouts repeat.
- This mask header must stay version-matched with `dcn_3_0_2_offset.h`. Combining it with another ASIC version's offset header can target the wrong register or bits.
- Many fields are timing-sensitive or write-sensitive, especially `SEND`, `UPDATE`, `ACK`, `RESET`, power, DPHY training, interrupt/status, and double-buffer pending fields. This header does not document safe programming order.
- Generated all-caps macro names share a global preprocessor namespace, so duplicate names or mixed includes from other ASIC headers can create compile-time conflicts or unintended macro reuse.

## Unresolved Cross-Chunk References

- The start of `DP0_DP_SEC_CNTL` is before this chunk, including the register comment and earlier shift fields for stream/audio/GSP enables.
- The rest of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` continues after this chunk, including pending masks for generic packet slots after 10 and likely subsequent VPG2 registers.
- Register addresses and base indices for all fields are in `dcn_3_0_2_offset.h`, outside this chunk.
- Consumers that sequence DisplayPort, HDMI, AFMT, VPG, DME, DIG, DPHY, and TMDS programming are outside the requested line range.
- Hardware access types, reset values, valid enumerations, interrupt clear semantics, and double-buffer timing rules are not visible in this generated mask segment.


### chunk_e02df4207671_0016 lines 37102-39499

# Chunk Research: chunk_e02df4207671_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 37102-39499

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for display I/O hardware registers. There are no functions, structs, enums, data objects, inline helpers, executable statements, or direct MMIO offsets in this range.

The requested range starts inside the `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` mask list. Lines before this chunk contain the register comment, all frame-update shifts, all frame-update masks, and the pending masks for generic packet slots 0 through 10. The first visible lines are only the pending masks for slots 11 through 14. The range ends inside `DIG3_HDMI_GENERIC_PACKET_CONTROL5`: it includes all immediate-send and pending shifts for generic packet slots 0 through 14, and masks only through `HDMI_GENERIC5_IMMEDIATE_SEND_MASK`; the remaining masks continue after the chunk.

Within those boundaries, the chunk contains 2,171 `#define` entries: 1,093 shift macros and 1,078 mask macros. The imbalance is explained by the partial register groups at both ends.

## APIs And Register Contracts

The exported API is the macro namespace consumed by AMDGPU/DC register access code:

- `...__SHIFT` macros define the least-significant bit position for a hardware field.
- `..._MASK` macros define the field mask in the 32-bit register value, using `L`-suffixed constants.
- Prefixes encode hardware instance and block, for example `VPG2_`, `AFMT2_`, `DME2_`, `DIG2_`, `DP2_`, `VPG3_`, `AFMT3_`, `DME3_`, and `DIG3_`.

The visible `VPG2` tail covers generic-packet GSP immediate update controls, generic status, memory power, ISRC packet data access/data bytes, and MPEG info bytes. The chunk begins with the last pending masks from the preceding `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` register.

The `AFMT2` address block (`dce_dc_dio_dig2_afmt_afmt_dispdec`) covers HDMI/DP audio formatter fields: VBI packet audio scheduling, audio layout/channel enable/DP stream ID overrides, audio infoframe payload bytes, IEC 60958 channel-status fields, audio CRC controls/results, ramp generator controls, formatter status, audio packet controls, infoframe controls, audio source selection, and AFMT memory power gating.

The `DME2` block defines dynamic metadata control and memory-control fields, including DME enable, mode, transmission line, repeat behavior, version, and light/deep sleep or shutdown controls.

The `DIG2` block covers display encoder frontend/backend, HDMI, TMDS, AFMT bridge, lane-enable, and force-disable fields. Notable families include DIG frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI metadata packet control, HDMI control/status, audio and ACR packet controls, VBI/infoframe controls, generic HDMI packet slot controls 0 through 14, generic packet line controls, double-buffer control/status, ACR N/CTS status values, TMDS control and DC-balance fields, digital backend enable/control, lane enable, and force-disable.

The `DP2` address block (`dce_dc_dio_dp2_dispdec`) covers DisplayPort link and stream field macros: link count/rate, pixel format, MSA colorimetry/misc/timing/VBID fields, stream timing and M/N values, link framing, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary-data packet controls and framing, audio M/N and timestamp fields, MST/MSE slot allocation/update/status fields, MSO control, DSC controls, metadata transmission, bytes-per-pixel, ALPM, GSP8-GSP11 controls, and GSP enable double-buffer status.

The `VPG3`, `AFMT3`, and `DME3` blocks repeat the same register contracts for the DIG3 pipeline instance: VPG generic packet access/data/update/status/ISRC/MPEG fields, AFMT audio/infoframe/channel-status/CRC/ramp/status/source/memory fields, and DME metadata/memory fields.

The visible `DIG3` block begins the third display encoder instance. It covers frontend control, output CRC, clock/test/random pattern generation, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe fields, generic HDMI packet control for slots 0 through 14, and the start of immediate generic packet sending through `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.

## Control Flow

There is no runtime control flow in this chunk. The effective ordering is generator and hardware-block ordering:

1. Finish a partial `VPG2` GSP frame-update mask group from the previous chunk.
2. Complete the remaining `VPG2` packet/update/status/power/ISRC/MPEG field groups.
3. Define the `AFMT2`, `DME2`, `DIG2`, and `DP2` register field groups.
4. Define the `VPG3`, `AFMT3`, `DME3`, and partial `DIG3` register field groups.
5. Stop partway through `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.

Runtime sequencing is entirely external. Driver code that includes this header decides when to compose field values, perform MMIO reads or writes, poll status bits, clear sticky status, or acknowledge hardware events.

## State And Data Effects

This chunk allocates no storage and mutates no C state. The represented state lives in hardware registers when downstream code uses these constants with register offsets and access helpers.

Important hardware state categories represented here include:

- VPG packet state: generic packet access index, packet data bytes, per-slot frame/immediate update requests, pending bits, conflict/lock status, memory power state, ISRC data bytes, and MPEG info bytes.
- AFMT audio state: HDMI audio packet scheduling, layout and channel enablement, DP audio stream ID, HBR/60958 overrides, audio infoframe fields, IEC 60958 channel-status fields, CRC state/results, ramp generator settings, source selection, and memory power gating.
- DME metadata state: enablement, mode, repeat scheduling, line selection, version control, and memory power state for dynamic metadata handling.
- DIG/HDMI state: output CRC/test-pattern configuration, FIFO overflow/underflow status, HDMI packing/scrambling/deep-color/error flags, audio/ACR/VBI/infoframe controls, generic packet send/continue/line-reference/update-lock controls, immediate packet-send pending state, double-buffer lock/taken/disable status, ACR N/CTS values, and AVMUTE/general-control fields.
- TMDS state: TMDS control characters, sync character patterns, generated control bits, DC-balancer control, DC-balance characters, stereosync selection, and data-enable/DC-balance generator settings.
- DP state: link and stream format, MSA fields, DPHY training/test/CRC/scrambler controls, fast-training completion/acknowledge state, secondary-data packet enablement and collision/deadline status, audio M/N/timestamp fields, MST/MSE slot allocation, MSO controls, DSC controls, metadata transmission, ALPM controls, and DP generic secondary packet controls.

Some fields are command or handshake bits rather than passive configuration. Examples include `*_PENDING`, `*_CLR`, `*_ACK`, `*_TAKEN`, `*_UPDATE`, `*_DONE`, and collision/status fields. Correct behavior depends on the access semantics supplied by hardware documentation and external driver code.

## Dependencies

- This chunk depends on file-level include guards and generated-header context defined earlier in `dcn_3_0_2_sh_mask.h`.
- These macros must be paired with companion DCN 3.0.2 register offset/base-index definitions, especially the corresponding offset header, because this file provides bit positions and masks but not MMIO addresses.
- Consumers depend on AMD display register helper conventions that combine offset macros, shift macros, and mask macros for extraction, insertion, and read-modify-write operations.
- The preprocessor does not enforce pairing. A `DIG3_*` mask can compile if accidentally used with a `DIG2_*` or unrelated register offset, so correctness relies on generated tables and driver discipline.
- Hardware reset values, read/write permissions, write-one-to-clear behavior, sticky status behavior, reserved bits, and ordering constraints are not encoded in this header.

## Risks And Edge Cases

- Boundary risk: the chunk is not self-contained. It starts after most of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL` and ends before completing `DIG3_HDMI_GENERIC_PACKET_CONTROL5`.
- Generated metadata drift is high impact. A wrong shift or mask compiles cleanly but can program the wrong display hardware bits, causing HDMI/DP link failures, bad packet contents, audio issues, broken metadata delivery, or incorrect status polling.
- Repeated instance blocks are visually similar. `DIG2`/`DIG3`, `VPG2`/`VPG3`, `AFMT2`/`AFMT3`, and slot-indexed generic-packet fields are easy to confuse in manual edits or reviews.
- The `L` suffix on masks such as high-bit fields can interact poorly with signed `long` assumptions on some build targets or ad hoc tooling. Existing driver helpers should keep values in register-width unsigned types.
- Handshake fields such as pending, clear, acknowledge, taken, collision, and update bits may have side effects on write. Treating them as ordinary configuration fields can drop events, leave pending state uncleared, or acknowledge hardware unexpectedly.
- The header supplies no field-width validation. Callers can encode out-of-range values unless helper macros or higher-level code masks and shifts correctly.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `VPG2_VPG_GSP_FRAME_UPDATE_CTRL`, including its register comment, shift macros, frame-update masks, and pending masks for slots 0 through 10.
- The following chunk contains the remainder of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` masks starting after `HDMI_GENERIC5_IMMEDIATE_SEND_MASK`, then likely continues the rest of the `DIG3` HDMI generic packet, GC, ACR, AFMT, TMDS, backend, lane, and force-disable field groups.
- Register offsets, base indices, and address-block base definitions are outside this chunk, so this report cannot verify that each visible mask/shift pair is paired with the correct MMIO address macro.
- Runtime users are outside this header. This chunk alone cannot determine which generated fields are actively used by DCN 3.0.2 driver paths and which are present only for register-spec completeness.
- Whole-file synthesis should reconcile the repeated `DIG2` and `DIG3` plus `VPG`/`AFMT`/`DME` instance layouts with adjacent chunks to confirm whether any apparent differences are intentional or only artifacts of line-range boundaries.


### chunk_432222eecc96_0017 lines 39500-41924

# Chunk Research: chunk_432222eecc96_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 39500-41924

## Scope

This chunk is a middle slice of a generated AMD DCN 3.0.2 register shift/mask header. It contains only C preprocessor constants, not functions, structs, declarations, or executable code. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for display I/O registers used by the AMDGPU display core.

The requested range starts in the middle of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` mask definitions and ends in the middle of `DP4_DP_MSE_SAT2`. Within the complete visible sections, it covers the tail of DIG3 HDMI/TMDS fields, the full DP3 DisplayPort block, several DIG4-side VPG/AFMT/DME/DIG/HDMI/TMDS blocks, and the beginning-to-middle of the DP4 DisplayPort block.

## APIs And Data Defined

- The chunk defines 2,165 preprocessor constants: 1,074 `__SHIFT` constants and 1,091 `_MASK` constants.
- These macros are compile-time register-field metadata. They are consumed by register helper macros elsewhere in the driver to compose, extract, and update hardware register fields.
- The symbols use the generated naming scheme `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- No exported C API is introduced here. Inclusion of this header provides macro names to DCN 3.0.2 display resource and hardware blocks.
- The file is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` together with `dcn_3_0_2_offset.h`, tying these masks to the corresponding DCN 3.0.2 register offsets.

Major address/register groups visible in this chunk:

- DIG3 HDMI and TMDS: generic packet immediate-send/status fields, general control, generic packet line selection, HDMI double-buffer control, ACR N/CTS fields, AFMT clock gating, DIG back-end control, TMDS control characters, TMDS sync patterns, DC balancer control, lane enable, and force-disable fields.
- `dce_dc_dio_dp3_dispdec`: DP3 link control, pixel format, MSA colorimetry/misc/timing, video stream control, DPHY training/scrambling/CRC/fast-training, secondary-data packet controls, audio M/N fields, MST MSE rate/SAT fields, MSO controls, DSC controls, ALPM control, and GSP8-GSP11 controls.
- `dce_dc_dio_dig4_vpg_vpg_dispdec`: VPG4 generic packet access/data, GSP frame-update and immediate-update controls, generic status, memory power, ISRC access/data, and MPEG info registers.
- `dce_dc_dio_dig4_afmt_afmt_dispdec`: AFMT4 VBI/audio packet controls, audio info, IEC 60958 channel-status fields, audio CRC, ramp controls, AFMT status, infoframe control, audio source control, and memory power fields.
- `dce_dc_dio_dig4_dme_dme_dispdec`: DME4 control and memory control fields.
- `dce_dc_dio_dig4_dispdec`: DIG4 front-end control, output CRC, test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI GC/DB/ACR fields, AFMT clock control, DIG back-end controls, and TMDS fields.
- `dce_dc_dio_dp4_dispdec`: DP4 link, pixel, MSA, video, DPHY, CRC, fast-training, secondary-data, framing, audio M/N, packet, and the start of MST MSE SAT fields.

## Control Flow

There is no runtime control flow in this range. The effective control flow is indirect:

- DCN 3.0.2 resource initialization includes this mask header and the matching offset header.
- Display hardware modules use register access helpers to write or read registers by combining an offset macro with one or more field masks/shifts.
- Field writes typically compute `(value << SHIFT) & MASK`; field reads typically apply `MASK` and shift back down.
- Hardware state transitions, such as enabling HDMI generic packets, programming DP secondary data packets, triggering DPHY training, acknowledging CRC/fast-training events, or updating MST slot allocation tables, are driven by code outside this chunk using these constants.

The chunk itself has no branches, loops, side effects, storage duration, or initialization order.

## State And Data Effects

- These definitions are stateless at runtime. They generate no object code unless referenced by consuming code.
- Correct values are still state-critical: each mask/shift controls which bits are written in memory-mapped display registers.
- The macros describe several stateful hardware concerns:
  - HDMI packet state: send/continuous-send bits, immediate-send bits, pending bits, update locks, double-buffer pending/taken/clear bits, ACR packet controls, AVMUTE, metadata packet control, and infoframe scheduling.
  - DP link state: lane count, enhanced framing, pixel encoding, stream enable, VBID/NoVideo flags, DPHY enable/training/scrambling/CRC state, fast training state/acks, DSC, ALPM, MSO, and MST MSE allocation.
  - Audio state: AFMT clock gating/status, HDMI/DP audio packet controls, ACR N/CTS fields, DP secondary audio M/N readback, IEC 60958 channel-status fields, and audio CRC controls/results.
  - Packet memory/power state: VPG/AFMT/DME memory power fields and generic packet RAM access/index/data fields.

## Dependencies

- The constants depend on the matching register-offset definitions in `dcn_3_0_2_offset.h`; masks without the correct register addresses are not independently useful.
- The visible field names are part of AMD's generated ASIC register contract. Sibling headers for nearby DCN versions contain analogous names, indicating these macros are selected per ASIC generation.
- Downstream dependencies include AMD display register helper layers such as `reg_helper.h` and block-specific register lists/macros that map logical operations onto `mm...`/`reg...` offsets and `...__SHIFT`/`..._MASK` fields.
- The hardware dependency is the DCN 3.0.2 DIO/DIG/VPG/AFMT/DME/DP register layout. Any consuming code assumes these bit positions match the actual ASIC register specification.

## Risks And Invariants

- The chunk boundaries are not semantically independent. Line 39500 continues a `DIG3_HDMI_GENERIC_PACKET_CONTROL5` register group that began before this chunk, and line 41924 ends before all fields of `DP4_DP_MSE_SAT2` are visible.
- Mask/shift pairing is the primary invariant. Each field's mask must match its shift and width. A one-bit error can silently corrupt adjacent hardware fields.
- Register-instance consistency matters. DIG3 and DIG4, and DP3 and DP4, repeat many field layouts with different macro prefixes. Copying a field between instances with the wrong prefix or altered value could misprogram only one display link.
- The `_MASK` constants use `L` suffixes and include high-bit values such as `0xC0000000L` and `0x80000000L`. Consumers and tooling must preserve unsigned-style bit patterns and avoid signed interpretation bugs.
- Fields named `ACK`, `CLR`, `PENDING`, `STATUS`, `LOCK`, and `*_DB_*` likely have hardware side effects or strict sequencing when written. The header does not encode access permissions, write-one-to-clear behavior, timing, or polling requirements.
- Many HDMI/DP packet fields share compact bit lanes for repeated generic slots. Off-by-one mistakes in generated slot fields could cause the wrong infoframe or generic secondary packet slot to be sent.
- Since this is generated hardware metadata, manual edits are high risk unless regenerated from the authoritative register database and compared against the matching offset/header set.

## Unresolved Cross-Chunk References

- The beginning of `DIG3_HDMI_GENERIC_PACKET_CONTROL5` is before line 39500, so the full shift definitions and lower generic-packet masks for that register are outside this chunk.
- The rest of `DP4_DP_MSE_SAT2` and subsequent DP4 register fields continue after line 41924.
- Earlier chunks define prior DIG3, VPG3/AFMT3/DME3, and possibly earlier DP3/DIG3 register groups needed to understand the full per-instance layout.
- Later chunks are needed to complete the DP4 block and any remaining DIG/DP instances.
- The matching offset macros in `dcn_3_0_2_offset.h` are outside this source file and must be correlated to know actual MMIO addresses/base indices.
- The consuming register lists and helper calls that determine which of these fields are read, written, polled, or acknowledged are outside this chunk.
- The authoritative generation source for the mask values is not visible in this repository slice.


### chunk_e631e774360e_0018 lines 41925-44306

# Chunk Research: chunk_e631e774360e_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`  
Line range: `41925-44306`

## Scope

This chunk is a middle slice of the generated DCN 3.0.2 ASIC register shift/mask header. It defines C preprocessor constants for display hardware register fields, not executable code. The range starts inside the `DP4_DP_MSE_SAT2` field set, showing only the final two masks for that register, and ends inside the `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` field set before the last interrupt-enable masks for that register.

The visible content is organized as register comments and `addressBlock` comments followed by paired field macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the bitfield least-significant-bit position.
- `<REGISTER>__<FIELD>_MASK` gives the bitfield mask value.

Within the requested lines there are 2,177 visible `#define` lines: 1,090 shift definitions and 1,087 mask definitions. The mismatch is caused by partial chunk boundaries and one visible debug register field whose mask is not present in this range.

## APIs And Data Defined

The chunk exports preprocessor macros consumed by AMDGPU display code and generated register tables. No functions, structs, enums, storage objects, or callable APIs are declared here.

The first section completes and extends the `DP4_*` DisplayPort field family:

- MST/MSE slot allocation and status fields: `DP4_DP_MSE_SAT_UPDATE`, `DP4_DP_MSE_LINK_TIMING`, `DP4_DP_MSE_MISC_CNTL`, and `DP4_DP_MSE_SAT0_STATUS` through `DP4_DP_MSE_SAT2_STATUS`.
- Main stream attribute timing: `DP4_DP_MSA_TIMING_PARAM1` through `DP4_DP_MSA_TIMING_PARAM4`.
- MSO/DSC controls: `DP4_DP_MSO_CNTL`, `DP4_DP_MSO_CNTL1`, `DP4_DP_DSC_CNTL`, `DP4_DP_DSC_BYTES_PER_PIXEL`.
- Secondary packet controls: `DP4_DP_SEC_CNTL2` through `DP4_DP_SEC_CNTL7`, `DP4_DP_SEC_METADATA_TRANSMISSION`, and `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL`.
- Double-buffer and low-power/link controls: `DP4_DP_DB_CNTL`, `DP4_DP_MSA_VBID_MISC`, `DP4_DP_ALPM_CNTL`, and `DP4_DP_GSP_EN_DB_STATUS`.

The `dce_dc_dcio_dcio_dispdec` address block defines DCIO-level clock and link macros:

- Generic clock output controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`.
- Repeated UNIPHY link and channel crossbar controls for instances A through E.
- DCIO write-command delay, pin straps, LVTMA power sequencing, backlight PWM control, GSL/genlock and swaplock pad controls, and soft-reset bits.

The `dce_dc_dcio_dcio_chip_dispdec` address block defines GPIO, DDC/AUX, HPD, genlock, power sequence, and pad-strength bitfields:

- Generic GPIO mask/value/enable/output registers.
- DDC1 through DDC5 and DDCVGA mask, input, enable, and output registers.
- Genlock/swaplock, HPD, and power-sequence GPIO field groups.
- Pad strength, AUX PHY control, TX enable, RX enable, pull-up, AUX tuning/control, I2C mode/voltage enables, and `AUXI2C_PAD_ALL_PWR_OK` status bits.

The final major area covers DSC compressor instance 0 and the beginning of instance 1:

- `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` define DSC0 top-level clock/debug, input interface, compressor configuration, status, interrupt status/enable, PPS payload fields, memory power, error/statistic counters, rate-buffer fullness levels, and debug bus rotation.
- `DC_PERFMON19_*` defines DSC0-related performance monitor counter selection, counter state, control, interrupt status/acknowledge, and counter value fields.
- `DSC_TOP1_*`, `DSCCIF1_*`, and the start of `DSCC1_*` mirror the DSC1 top/input/compressor control surface through most of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants only.

The implicit consumer flow is:

1. Driver code selects a hardware block instance such as `DP4`, `UNIPHYA`, `DC_GPIO_DDC3`, `DSCC0`, or `DSCC1`.
2. It pairs register address definitions from sibling generated headers with the shift/mask macros defined here.
3. Register helper macros or generated tables use the mask and shift to compose writes or extract fields from memory-mapped register reads.
4. Hardware state is then changed or observed in the display engine: DisplayPort stream setup, secondary packet scheduling, AUX/DDC/HPD GPIO routing, UNIPHY link setup, backlight/power sequencing, DSC configuration, or perfmon measurement.

This header performs no branching, I/O, validation, locking, or register access by itself.

## State And Data Effects

The macros have no storage and do not mutate state directly. They describe hardware bit layouts used by code outside this chunk.

The state represented by the constants includes:

- DisplayPort DP4 timing, MST/MSE/MSO/DSC, secondary packet, metadata, VBID, ALPM, and double-buffer state.
- DCIO clock-output selection, UNIPHY link/crossbar routing, LVTMA power sequencing, PWM backlight timing, pad controls, and reset controls.
- GPIO and physical connector state for DDC, AUX, HPD, genlock/swaplock, generic GPIOs, power sequence pins, pull-ups, receivers, and drive strength.
- DSC0 and DSC1 compressor configuration/status, PPS programming fields, rate-buffer interrupt reporting, memory power state, error counters, and performance monitor counters.

Correctness depends on each `_MASK` matching the field width and each `__SHIFT` matching the mask lsb. The header does not enforce that invariant with static checks.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- File-level include guards, generation provenance, and earlier/later macro families are outside this requested range.
- Register address macros for these field definitions are in sibling DCN generated headers, not in this `_sh_mask.h` slice.
- AMD display code typically consumes these names through register-field table macros and low-level read/modify/write helpers.
- The macro names are hardware ABI-like identifiers. Downstream code relies on exact spelling, instance numbers, and repeated naming patterns across DCN generations.
- The authoritative source for the masks and shifts is the hardware register database or generator that emitted this file; it is not visible in this chunk.

## Risks And Invariants

- The chunk is not self-contained. It begins after the shift definitions for `DP4_DP_MSE_SAT2` and ends before all masks for `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` are visible.
- Repeated instance blocks such as UNIPHY A-E, DDC1-DDC5, AUX1-AUX6, HPD1-HPD6, and DSC0/DSC1 look intentionally mechanical. Copying a value from the wrong instance or field width would compile but misprogram hardware.
- Several fields are write-one or status/acknowledge style controls, including packet send/pending/deadline bits, GPIO status inputs, DSC overflow/underflow bits, and perfmon interrupt acknowledgements. A wrong mask can clear or poll the wrong condition.
- DP4 secondary packet and metadata fields are timing-sensitive. Incorrect line-number, pending, active, or deadline fields could cause missed DisplayPort secondary data packets.
- GPIO/DDC/AUX/HPD fields touch physical connector behavior. Incorrect pad mode, polarity, pull-up, receiver, or power-enable constants could break display detection, AUX transactions, DDC/I2C access, or hotplug handling.
- DSC PPS, slice, rate-control, buffer fullness, and interrupt fields must align with the DSC hardware programming sequence. A bad mask/shift can produce link-visible compression failures without local compiler errors.
- The `L` suffix and 32-bit hexadecimal widths should be preserved because low-level register helpers may assume these constants behave as unsigned 32-bit masks in C expressions.

## Unresolved Cross-Chunk References

- Lines before 41925 contain the `DP4_DP_MSE_SAT2` register comment and its visible shift definitions plus earlier DP4 DisplayPort fields.
- The `DSC_TOP1_DSC_DEBUG_CONTROL__DSC_TEST_CLOCK_MUX_SEL_MASK` companion is not visible after its shift line in this range, so the DSC1 debug field is incomplete locally.
- Lines after 44306 continue `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`, including the remaining rate-control-buffer-model interrupt-enable masks and the rest of the DSC1 PPS/configuration field family.
- Corresponding register address definitions and generated register tables are outside this chunk and must be consulted to map these field macros to MMIO offsets.
- The consuming AMDGPU DCN code that sequences DP4, DCIO/GPIO/AUX/HPD, DSC, and perfmon programming is outside this chunk.
- The hardware register specification or generator inputs needed to independently prove mask/shift correctness are not included in this source range.


### chunk_45f455bc9036_0019 lines 44307-46782

# Chunk Research: chunk_45f455bc9036_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`, lines 44307-46782.

## Scope

This chunk is a generated-style ASIC register shift/mask header segment for AMD DCN 3.0.2 display hardware. It contains preprocessor constants only: no functions, structs, executable statements, or inline APIs. The constants encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for display stream compressor blocks, display performance counters, and the first display writeback block.

The range includes 2,136 `#define` entries: 1,067 shift constants and 1,069 mask constants, plus register-group comments and address-block comments. The range starts in the tail of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS` and ends mid-group in `DWB_OGAM_RAMA_REGION_10_11`.

## APIs and Register Surfaces

The public surface of this chunk is the macro namespace consumed by DC register helper tables. The macros follow these patterns:

- `REGISTER__FIELD__SHIFT` for the field LSB index.
- `REGISTER__FIELD_MASK` for the field mask in a 32-bit register word.
- Instance-prefixed DSC namespaces such as `DSCC1_`, `DSCC2_`, `DSCC3_`, `DSCC4_`, `DSCCIF2_`, `DSCCIF3_`, `DSCCIF4_`, and `DSC_TOP2_` through `DSC_TOP4_`.
- Uninstanced DWB/FC namespaces such as `DWB_ENABLE_CLK_CTRL__DWB_ENABLE__SHIFT` and `FC_MODE_CTRL__FC_FRAME_CAPTURE_EN_MASK`.
- Performance monitor namespaces `DC_PERFMON20` through `DC_PERFMON24`.

The DSC-related surface covers:

- Tail of `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`: four interrupt-enable masks for rate-control buffer model overflow.
- `DSCC1_DSCC_PPS_CONFIG0` through `DSCC1_DSCC_PPS_CONFIG22`: DSC picture parameter set fields, including DSC version, picture and slice dimensions, bits per pixel/component, chunk size, line buffer depth, rate-control thresholds, quantization ranges, BPG offsets, and native 4:2:2/4:2:0 flags.
- `DSCC1_DSCC_MEM_POWER_CONTROL`, DSC error counters, max absolute error registers, rate buffer max fullness, and rate-control buffer max fullness.
- Complete repeated register/field definitions for DSC instances 2, 3, and 4: `DSC_TOP*_DSC_TOP_CONTROL`, `DSC_TOP*_DSC_DEBUG_CONTROL`, `DSCCIF*_DSCCIF_CONFIG*`, `DSCC*_DSCC_CONFIG*`, `DSCC*_DSCC_STATUS`, interrupt status/control, PPS config, memory power, error, and fullness registers.

The perfmon surface covers five monitor blocks:

- `DC_PERFMON20` for the DSC1 perfmon address block.
- `DC_PERFMON21` for DSC2.
- `DC_PERFMON22` for DSC3.
- `DC_PERFMON23` for DSC4.
- `DC_PERFMON24` for DWB0.

Each perfmon block defines fields for `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.

The DWB writeback surface covers:

- Top-level enable/clock and memory-power controls: `DWB_ENABLE_CLK_CTRL`, `DWB_MEM_PWR_CTRL`.
- Frame-capture controls: `FC_MODE_CTRL`, `FC_FLOW_CTRL`, `FC_WINDOW_START`, `FC_WINDOW_SIZE`, `FC_SOURCE_SIZE`.
- Update, CRC, output, host-read, overflow, backpressure, and soft-reset registers.
- Color-processing controls: HDR multiplier, gamut remap mode and coefficient format, remap matrix A/B coefficients.
- Output gamma controls: `DWB_OGAM_CONTROL`, LUT index/data/control, RAM A start/end/base/slope/offset controls for B/G/R channels, and RAM A region descriptors from `DWB_OGAM_RAMA_REGION_0_1` through the first two shift fields of `DWB_OGAM_RAMA_REGION_10_11`.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is indirect through macro expansion:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes `dcn/dcn_3_0_2_sh_mask.h` and builds static shift/mask tables.
- `dsc_shift` and `dsc_mask` are initialized with `DSC_REG_LIST_SH_MASK_DCN20(__SHIFT)` and `DSC_REG_LIST_SH_MASK_DCN20(_MASK)`.
- `dwbc30_shift` and `dwbc30_mask` are initialized with `DWBC_COMMON_MASK_SH_LIST_DCN30(__SHIFT)` and `DWBC_COMMON_MASK_SH_LIST_DCN30(_MASK)`.
- `dcn302_dsc_create()` passes those DSC register, shift, and mask tables into `dsc2_construct()`.
- `dcn302_dwbc_create()` passes the DWB register, shift, and mask tables into `dcn30_dwbc_construct()`.

At runtime, the constructed DSC and DWB objects use the generic DC register helpers (`REG_SET`, `REG_UPDATE`, `REG_GET`, and related helpers) to combine these masks and shifts with MMIO register offsets from `dcn_3_0_2_offset.h`.

## State

The chunk does not allocate or mutate C state. It defines compile-time constants that become fields in static state elsewhere:

- `struct dcn20_dsc_shift` and `struct dcn20_dsc_mask` for DSC field packing/unpacking.
- `struct dcn30_dwbc_shift` and `struct dcn30_dwbc_mask` for DWB field packing/unpacking.
- Perfmon constants available for any table or helper that references the corresponding DC performance monitor fields.

Hardware state represented by the constants includes DSC PPS programming state, DSC interrupt and error state, DSC/DWB memory-power state, perfmon counter state, writeback capture configuration, CRC state, overflow/backpressure status, gamut remap coefficients, and DWB output-gamma LUT/RAM programming.

## Dependencies

Primary dependencies visible from this chunk:

- `dcn_3_0_2_offset.h` supplies the matching register offsets and base indices. The shift/mask macros in this chunk are only meaningful when paired with those offsets.
- `dcn302_resource.c` includes this header and maps the macros into resource-specific register tables.
- `dcn20_dsc.h` defines `DSC_REG_LIST_DCN20()` and `DSC_REG_LIST_SH_MASK_DCN20()`, which expect compatible `DSC_TOP*`, `DSCC*`, and `DSCCIF*` macro names.
- `dcn30_dwb.h` defines `DWBC_COMMON_REG_LIST_DCN30()` and `DWBC_COMMON_MASK_SH_LIST_DCN30()`, which expect compatible `DWB_*` and `FC_*` macro names.
- `reg_helper.h` and the DC register access macros depend on masks and shifts having correct width and alignment.

The chunk also depends structurally on adjacent chunks in the same generated file because some logical register groups are split by the requested line range.

## Risks

- Because this is hardware register metadata, an incorrect mask or shift can silently program the wrong bitfield, corrupt adjacent hardware fields, or make status reads misleading.
- Many DSC register groups are repeated across instances. A copy/generation error in one instance can affect only a subset of display stream compressor blocks, making failures instance-specific and hard to diagnose.
- The DSC PPS fields encode protocol-sensitive DSC parameters. Wrong values in width, slice, rate-control, QP, BPG, or native-format fields can produce link/display corruption rather than a simple software failure.
- The interrupt status/control masks include both occurrence bits and interrupt-enable bits in the same register namespace; using an enable mask where a status mask is expected, or vice versa, would change interrupt behavior.
- DWB gamma and gamut remap fields are densely packed color-pipeline controls. Mask/shift mismatches can cause visible color errors or broken writeback output.
- The chunk is partially bounded through logical register groups, so any automated consumer or research merge must preserve context from neighboring chunks for complete definitions.

## Unresolved Cross-Chunk References

- Lines 44307-44310 are the last four masks for `DSCC1_DSCC_INTERRUPT_CONTROL_STATUS`; the corresponding comment, shifts, and earlier status/enable masks are in the previous chunk.
- The chunk begins with DSC instance 1 PPS and diagnostic definitions but does not include the beginning of the DSC1 top/config/status group, which is also in the previous chunk.
- Lines 46780-46782 start `DWB_OGAM_RAMA_REGION_10_11` and include only two shift definitions. The remaining shift definitions and all masks for that register continue in the next chunk.
- The DWB OGAM region sequence is incomplete in this chunk: `RAMA_REGION_12_13` onward and all RAM B OGAM region/control definitions are expected in later chunks.
- The offset definitions for every register are external to this chunk in `dcn_3_0_2_offset.h`; this chunk alone cannot determine MMIO addresses.
- The exact runtime use sites for every perfmon field are not visible here; this chunk only exposes the `DC_PERFMON20` through `DC_PERFMON24` bitfield constants.


### chunk_3220df924556_0020 lines 46783-49309

# Chunk Research: chunk_3220df924556_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 46783-49309

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: each visible `#define` gives either a hardware register-field bit offset through a `__SHIFT` macro or a bit coverage through a `_MASK` macro. There are no functions, structs, enums, inline helpers, storage declarations, or executable statements in this range.

The range starts inside the `DWB_OGAM_RAMA_REGION_10_11` register group, after the first two shift macros for region 10 appear on the previous lines. It then completes the DWB OGAM RAMA region-pair tail, defines the DWB OGAM RAMB start/end/offset/region fields, covers MPC MPCC instances 0 through 4, covers full MPCC OGAM instances 0 through 2, and starts MPCC OGAM instance 3. The range ends inside `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`, before the final `REGION17_NUM_SEGMENTS_MASK` macro on line 49310.

## APIs And Data Defined

- Defines 2,089 visible register-field macros for compile-time use by AMD display register access code.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register comments such as `//MPCC0_MPCC_CONTROL` and address-block comments such as `// addressBlock: dce_dc_mpc_mpcc0_dispdec`.
- Completes most of the visible `DWB_OGAM_RAMA` region metadata for region pairs `10_11` through `32_33`. The first visible group is partial because `REGION10_LUT_OFFSET__SHIFT` and `REGION10_NUM_SEGMENTS__SHIFT` are just before this range.
- Defines `DWB_OGAM_RAMB` output gamma RAM B fields: per-channel start control, start base, start slope, end base, end value/slope, offsets, and paired exponential-region LUT metadata for region pairs `0_1` through `32_33`.
- Defines repeated MPC blend/composition field sets for MPCC instances 0 through 4: top/bottom source select, OPP ID, blend control, stereo mode control, update-lock selection/status, top and bottom gains, background RGB/YCbCr channels, OGAM memory power control, and MPCC idle/busy/disabled status.
- Defines complete MPCC OGAM field sets for instances 0, 1, and 2. Each instance includes OGAM mode/select/current-state control, LUT index/data/control, RAM A and RAM B per-channel start/end/offset fields, region-pair metadata for `RAMA_REGION_0_1` through `RAMA_REGION_32_33` and `RAMB_REGION_0_1` through `RAMB_REGION_32_33`, gamut-remap coefficient format and mode, and packed A/B matrix coefficient registers.
- Defines the start of MPCC OGAM instance 3 through most of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`. The RAMA region-pair sequence continues after this range.

## Control Flow

There is no direct control flow in this chunk. The constants become part of the compile-time register-field API for DCN 3.0.2.

The implied runtime flow is external to this header:

1. DCN 3.0.2 display resource code includes this header together with the matching offset header.
2. Register helper macros combine a register address/offset with these generated shift and mask constants.
3. Higher-level AMD display code programs DWB output gamma, MPCC composition/blending, MPCC output gamma LUTs, and gamut-remap matrices by composing field values with the visible masks and shifts.
4. Status and current-state read paths use the same constants to decode hardware state such as MPCC idle/busy/disabled flags, update-lock status, OGAM current mode/select, and OGAM memory-power state.

## State And Data Effects

- This chunk declares no software state and performs no mutation by itself.
- The constants indirectly control MMIO state when used by register accessors. Correct callers must shift field values by the `__SHIFT` constant and constrain them to the paired `_MASK`.
- The DWB OGAM RAMA/RAMB region macros describe packed LUT-region programming state. Region pairs use a repeated layout: first region LUT offset at bit 0, first region segment count at bit 12, second region LUT offset at bit 16, and second region segment count at bit 28.
- DWB and MPCC OGAM start/end/offset fields represent per-channel B/G/R piecewise-linear curve state. Start controls include both a region start value and a start segment field; end controls split base and end/slope values across separate registers.
- MPCC control fields represent compositor state: input selection, blend mode, alpha multiplication, overlap-only blending, background bits-per-component, bottom-gain mode, global alpha, and global gain.
- MPCC stereo-mode and update-lock fields expose control/status pairs. Some fields configure behavior, while others report current polarity, lock state, idle, busy, or disabled status.
- MPCC OGAM LUT fields expose host access state: LUT index, LUT data, write-color mask, read color selection, debug read, host selection, and configuration mode.
- Gamut-remap fields are packed 16-bit coefficient pairs for two coefficient banks, A and B, plus mode and coefficient-format controls.

## Dependencies

- Depends on the companion DCN 3.0.2 register offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`; this chunk gives field positions, not MMIO addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header as the DCN 3.0.2 field-definition source.
- Depends on AMD display register helper macros that expect exactly these generated shift/mask macro names. Renaming a macro can break macro expansion even if the numeric value is unchanged.
- Depends on the hardware register database that generated the values. This header does not encode reset values, legal enum meanings, access permissions, write-one-to-clear behavior, timing constraints, or programming sequences.
- Depends on consumers handling 32-bit register packing correctly. Common masks in this chunk include low 9-bit LUT offsets, 3-bit segment counts, 18-bit curve values, 19-bit offsets/gains, 12-bit background channels, 16-bit matrix coefficients, and high-bit masks such as `0xFF000000L`, `0xFFFF0000L`, and `0x70000000L`.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile cleanly while programming or decoding the wrong hardware bits.
- Complete fields should normally have both a `__SHIFT` macro and a `_MASK` macro. This requested range has boundary exceptions at the start and end because it cuts through logical register groups.
- Repeated instance blocks must remain structurally synchronized unless the hardware specification intentionally diverges them. MPCC0 through MPCC4 are highly parallel, and MPCC_OGAM0 through MPCC_OGAM2 repeat the same OGAM/RAMA/RAMB/gamut-remap layout.
- LUT region tables are order-sensitive and width-sensitive. Wrong offsets or segment-count masks can corrupt output gamma curves or make programmed curves address the wrong LUT entries.
- Memory-power control fields are behaviorally sensitive. Incorrect masks or shifts for force, disable, low-power mode, or power-state fields can leave OGAM memories unexpectedly disabled or misreport power state.
- Blend, alpha, gain, and background fields affect final composited pixels. Misaligned masks can cause visible color/alpha errors without an obvious software failure.
- Gamut-remap matrix coefficients are packed in 16-bit halves. Swapping high/low coefficient masks or using the wrong A/B bank can produce incorrect color conversion.
- The `L` suffixes make these C long constants. Consumers should avoid sign-extension or width assumptions when composing values, particularly for masks using the top half or top byte of a 32-bit register.

## Unresolved Cross-Chunk References

- Lines before 46783 contain the beginning of `DWB_OGAM_RAMA_REGION_10_11`; this chunk only sees the second-region shifts and both region masks for that register.
- Earlier chunks contain the start of the DWB OGAM block, including RAM A setup fields and lower region-pair definitions needed to reconstruct the full DWB OGAM programming surface.
- Line 49310 contains the missing `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17__MPCC_OGAM_RAMA_EXP_REGION17_NUM_SEGMENTS_MASK` macro, and later lines contain the rest of MPCC_OGAM3 RAMA/RAMB and gamut-remap definitions.
- Any MPCC instances beyond 4, if present for this ASIC generation, are outside this range and cannot be inferred from this chunk alone.
- Companion offset headers and any generated register-address macros are outside the chunk, so this report cannot map the visible field definitions to MMIO addresses.
- Driver call sites that apply these macros are outside this header range. Exact sequencing for DWB OGAM LUT upload, MPCC blend programming, OGAM memory power transitions, update locking, and gamut-remap bank switching remains cross-file context.
- Legal value meanings for mode fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `MPCC_BG_BPC`, `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, LUT color selection, memory power state, and gamut-remap mode are not defined in this chunk and must be resolved from hardware documentation or higher-level AMD display enum mappings.


### chunk_5ed88d9f32f3_0021 lines 49310-51818

# Chunk Research: chunk_5ed88d9f32f3_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 49310-51818

## Scope

This chunk is a generated DCN 3.0.2 ASIC register shift/mask header segment. It contains C preprocessor constants for MPC/MPCC display color and composition hardware. The range starts on the trailing mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`, completes most of `MPCC_OGAM3` RAMA/RAMB and gamut-remap fields, defines the full visible `MPCC_OGAM4` output-gamma block, then covers MPC configuration, output CSC/denorm programming, and much of the MPC RMU shaper/3D LUT register field map through `MPC_RMU1_SHAPER_RAMB_REGION_30_31`.

The chunk has 2107 `#define` entries: 1053 `__SHIFT` constants and 1054 `_MASK` constants. The extra mask is caused by the line-range boundary beginning after the matching shift definitions for one `MPCC_OGAM3` RAMA field.

## APIs and Data Exposed

- Exposes only preprocessor register-field constants. There are no functions, structs, enums, global objects, or executable statements in this chunk.
- `MPCC_OGAM3` fields include output-gamma RAMA regions 18-33, full RAMB start/slope/base/end/offset fields for B/G/R channels, RAMB regions 0-33, gamut remap coefficient format/mode, and A/B coefficient pairs `C11_C12` through `C33_C34`.
- `MPCC_OGAM4` fields include OGAM control, LUT index/data/control, RAMA and RAMB start/end/offset/region fields, and the same gamut remap coefficient format/mode plus A/B coefficient pairs.
- `MPC` configuration fields include clock gating/test clock selection, soft resets for MPCC0-4 plus SFR/SFT blocks and whole MPC reset, CRC control/source/result registers, perfmon enable, bypass background color registers, host-read throttle, DPP/OPP/MPCC/DWB pending status bits, five vupdate lock sets, and `MPC_DWB0_MUX`.
- `MPC_OUT0` through `MPC_OUT4` fields include output mux selection/status, denorm mode/clip/rounding controls, denorm clamp values, output CSC coefficient format, CSC mode, and 3x4 matrix coefficient pairs split into A and B register banks.
- `MPC_RMU` fields include RMU0/RMU1/RMU2 mux selection/status and memory power control bits, plus RMU0 and RMU1 shaper controls, shaper LUT index/data/write-enable fields, RAMA/RAMB shaper region programming, and 3D LUT controls visible for RMU0. RMU1 is visible through its RAMB region 30-31 definitions.

These macros are part of the generated register access surface consumed by AMDGPU display code. Typical callers combine these masks and shifts with register address definitions from adjacent generated headers and with DC register read/modify/write helpers.

## Control Flow

There is no runtime control flow in this header slice. The effective behavior is compile-time field packing:

- Write paths select a register field, shift a value into place, mask it, and combine it with other fields before programming display hardware.
- Read paths apply the masks and shifts to decode hardware state such as mux status, CRC status, pending update state, current gamma/3D LUT mode, memory power state, or LUT readback data.
- The visible hardware programming flow implied by the macro order is: MPCC OGAM LUT and region setup, gamut remap setup, global MPC reset/status/CRC control, output mux/denorm/CSC setup, then RMU shaper and 3D LUT setup.

## State and Invariants

- The chunk itself is stateless. It describes hardware register state but stores no runtime state.
- Most fields appear as a `__SHIFT` and `_MASK` pair with identical base names. The known exception inside this range is the first line, a boundary-only `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17__MPCC_OGAM_RAMA_EXP_REGION17_NUM_SEGMENTS_MASK` whose matching shifts and sibling masks are earlier in the file.
- Repeated gamma/shaper region registers follow a stable packing pattern: even region LUT offset at shift 0 with mask `0x000001FFL`, even region segment count at shift `0xc` with mask `0x00007000L`, odd region LUT offset at shift `0x10` with mask `0x01FF0000L`, and odd region segment count at shift `0x1c` with mask `0x70000000L`.
- Per-channel start controls commonly use 18-bit start values at shift 0 and 7-bit start segment values at shift `0x14`. Offset fields are usually 19-bit values. Coefficients and clamp pairs commonly split lower and upper 16-bit halves.
- MPC instance ranges assume five MPCC/DPP/OPP-facing slots in several status/reset groups (`0` through `4`), while RMU mux/memory power control exposes RMU0 through RMU2.
- Repetition across `MPCC_OGAM3`/`MPCC_OGAM4`, `MPC_OUT0`-`MPC_OUT4`, and `MPC_RMU0`/`MPC_RMU1` is an important generated-header invariant; consumers may rely on parallel names having parallel bit layouts.

## Dependencies

- Depends on neighboring generated DCN 3.0.2 register headers for register offsets, base addresses, and index macros. This file supplies bit positions and masks only.
- Depends semantically on the DCN 3.0.2 ASIC register specification that generated these constants. The header does not define legal enum values for fields such as mux selections, LUT modes, CRC source selection, CSC mode, denorm mode, or memory power state.
- Consumed by AMDGPU DRM display code under `drivers/gpu/drm/amd`, especially MPC/MPCC programming paths for output gamma, gamut remap, blending/composition routing, CRC capture, output color-space conversion, RMU shaper LUTs, and 3D LUT programming.
- Cross-file register helpers are expected to handle read/modify/write sequencing, locking, update timing, and any hardware-specific delays. None of that behavior is represented in this chunk.

## Risks

- Manual edits are high risk because a wrong shift or mask can silently corrupt display color programming, routing, reset behavior, CRC capture, memory power control, or LUT contents.
- Generated repetition makes local visual review weak: a copy/generator offset error can look plausible while targeting the wrong instance, channel, or bit range.
- Several masks set high bits, including `0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFCL`, and `0xFFFFFFFF`-style patterns elsewhere in this family. Consumers should use the unsigned register types expected by the AMDGPU register helpers.
- Boundary-truncated definitions should not be validated from this chunk alone. The first visible macro is only the tail of an `MPCC_OGAM3` RAMA region definition, and the range ends before `MPC_RMU1_SHAPER_RAMB_REGION_32_33`.
- Field names expose hardware concepts but not valid value ranges beyond bit width. Incorrect values for muxes, LUT modes, CSC modes, memory power controls, or segment counts may still fit the mask while being invalid for hardware.

## Unresolved Cross-Chunk References

- The matching `__SHIFT` constants and earlier masks for `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17` are before line 49310.
- Earlier `MPCC_OGAM3` OGAM control, LUT, RAMA start/end/offset, and RAMA regions 0-17 are outside this chunk.
- Later `MPC_RMU1_SHAPER_RAMB_REGION_32_33` fields, RMU1 3D LUT fields, and any following RMU2 or downstream register groups are after line 51818.
- Actual register address macros and any generated register lists are not included in this shift/mask chunk.
- Driver code that interprets these fields and enforces update ordering, lock sequencing, and legal enum values is outside this header slice.


### chunk_1c2eca21baca_0022 lines 51819-54393

# Chunk Research: chunk_1c2eca21baca_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 51819-54393

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header segment. It contains C preprocessor constants only: no functions, no structs, no inline helpers, and no executable control flow. The constants expose bit positions (`__SHIFT`) and bit masks (`_MASK`) for several hardware register blocks:

- the tail of MPC RMU1 shaper RAMB and 3D LUT definitions;
- a complete MPC RMU2 shaper/3D LUT mask block;
- DC performance monitor instances 25 and 26;
- HPO top clock gating;
- ABM backlight and histogram/luma statistic blocks for ABM0 through ABM4;
- HDA/Azalia controller, endpoint, and input-endpoint interface fields;
- legacy VGA sequencer and the beginning of VGA CRT controller indexed fields.

The chunk begins in the middle of the `MPC_RMU1_SHAPER_RAMB_REGION_*` family and ends in the middle of `CRT0A`, so both boundaries require adjacent chunks for complete register-family coverage.

## APIs and Constants

The exposed API surface is a flat set of generated register-field macros consumed by AMDGPU/DCN register access code. Each field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

Major macro groups in this range:

- `MPC_RMU1_*` tail definitions:
  - `MPC_RMU1_SHAPER_RAMB_REGION_32_33` completes the RMU1 RAMB exponential-region pair for regions 32 and 33.
  - `MPC_RMU1_3DLUT_MODE`, `INDEX`, `DATA`, `DATA_30BIT`, `READ_WRITE_CONTROL`, `OUT_NORM_FACTOR`, and per-channel output offset/scale registers define the RMU1 3D LUT programming interface.

- `MPC_RMU2_*` shaper and 3D LUT definitions:
  - Shaper control, per-channel offsets/scales, LUT index/data/write-enable selection.
  - RAMA and RAMB start/end controls for B/G/R channels.
  - RAMA and RAMB exponential region pairs `0_1` through `32_33`, with repeated `LUT_OFFSET` and `NUM_SEGMENTS` fields for each region pair.
  - 3D LUT mode, index/data access, 30-bit data path enable, RAM select/read select/write mask, output normalization, and per-channel output offset/scale.

- `DC_PERFMON25_*` and `DC_PERFMON26_*`:
  - `PERFCOUNTER_CNTL` selects event, counted value, increment mode, hardware control, run-enable mode, counter-off behavior, restart, interrupts, active state, and counter selector.
  - `PERFCOUNTER_CNTL2` selects counted-value type, hardware stop sources, counter-off selector, and control selector.
  - `PERFCOUNTER_STATE` packs state and select bits for counters 0 through 7.
  - `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` cover monitor state, report count, counter-off interrupt behavior, clock/run gating, interrupt status/ack bits, and 48-bit-ish high/low counter readback pieces.

- HPO top:
  - `HPO_TOP_CLOCK_CONTROL__HPO_HDMISTREAMCLK_GATE_DIS` controls HDMI stream clock gating disable for the HPO top block.

- `ABM0_*` through `ABM4_*`:
  - `BL1_PWM_*` registers describe ambient, user, target/current ABM level, final/minimum duty cycle, automatic ABM/PWM control, sample-rate counters, and group-2 double-buffer/lock state.
  - `DC_ABM1_CNTL` and `IPCSC_COEFF_SEL` control ABM enable/bypass and input color-space coefficient selection.
  - `ACE_OFFSET_SLOPE_0..4`, `ACE_THRES_12`, `ACE_THRES_34`, and `ACE_CNTL_MISC` describe adaptive contrast enhancement slope/offset, thresholds, lock/update-pending/readback bits, and missed-frame status.
  - `HGLS_REG_READ_PROGRESS` and `HG_MISC_CTRL` describe histogram/luma-stat readback progress, missed-frame clear bits, bin configuration, frame-start update selection, update-pending, and lock bits.
  - `LS_*` registers expose luma sum, min/max, filtered min/max, pixel count, threshold, and min/max pixel-value counts.
  - `HG_SAMPLE_RATE`, `LS_SAMPLE_RATE`, histogram bin shift flags/indexes, `HG_RESULT_1..24`, and `BL_MASTER_LOCK` describe histogram sampling and result readback.

- HDA/Azalia controller and endpoints:
  - CORB and RIRB pointer, control, status, size, base-address, response-interrupt, immediate command, immediate response, DMA-position, and wall-clock counter fields.
  - `AZENDPOINT_IMMEDIATE_COMMAND_*` output/input data and index fields for endpoint indexed immediate-command interfaces.

- VGA indexed legacy registers:
  - Sequencer registers `SEQ00` through `SEQ04` define reset, clocking, map mask, character-map select, and memory mode fields.
  - CRT controller registers begin at `CRT00` and run through the first mask in `CRT0A`, covering horizontal/vertical totals, display end, blank/sync timing, overflow bits, row scan, byte pan, and cursor start/disable state.

## Control Flow

There is no runtime control flow in this chunk. The declaration order is the only structure:

1. Finish the tail of RMU1 shaper RAMB and define RMU1 3D LUT fields.
2. Define the full RMU2 shaper, shaper RAMA/RAMB region tables, and RMU2 3D LUT fields.
3. Define DC performance monitor instance 25 under the MPC display performance monitor address block.
4. Define HPO top clock control and DC performance monitor instance 26.
5. Repeat the same ABM register pattern for ABM0, ABM1, ABM2, ABM3, and ABM4.
6. Define HDA/Azalia controller and endpoint immediate-command register fields.
7. Define VGA sequencer fields and enter the VGA CRT controller field set.

Driver runtime behavior is indirect: other code includes this header and uses the macro pairs in register read, write, and read-modify-write helpers. Correct behavior depends on the mask and shift values matching the hardware register layout.

## State Model

The chunk describes hardware register state, not software-owned state.

- RMU shaper state covers LUT mode, LUT indices/data, region segmentation metadata, per-channel start/end bounds, scale/offset, and active/current mode readback bits. RAMA/RAMB definitions imply double-buffered LUT storage.
- RMU 3D LUT state covers mode/size/current mode, 11-bit indices, 16-bit or 30-bit data access, RAM selection, write masks, read selection, normalization, and per-channel output offset/scale.
- Perfmon state covers event selection, counting mode, hardware start/stop/counter-off controls, active state, interrupt status/ack bits, clock/run enable selection, and low/high counter readback.
- ABM state covers PWM duty/level controls, automatic update cadence, lock/update-pending/readback-double-buffer bits, ACE tuning, histogram/luma-stat sampling, missed-frame flags, and result registers.
- HDA/Azalia state covers command/response ring pointers and DMA addresses, interrupt controls/status, immediate command/response handshakes, DMA position buffer address, endpoint immediate-command index/data windows, and wall-clock counter readback.
- VGA state covers legacy sequencer and CRT timing bitfields that are usually programmed through indexed VGA I/O/MMIO paths.

None of these macros allocate, mutate, or synchronize state. They define the bit-level contract used by code elsewhere.

## Dependencies

Visible dependencies are naming and generated-header conventions rather than C symbol dependencies:

- Consumers need companion register address/offset definitions for the same register names, likely in the matching `dcn_3_0_2_offset.h` and related generated AMD DCN headers. This chunk provides only shifts and masks.
- Register access helpers elsewhere must combine these macros with the corresponding address macros and MMIO/indexed-register accessors.
- Address block comments identify logical owners: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, `dce_dc_hpo_hpo_top_dispdec`, `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`, `dce_dc_opp_abm<N>_dispdec`, `dce_dc_hda_azcontroller_azdec`, endpoint Azalia blocks, and VGA indexed blocks.
- ABM0 through ABM4 share the same logical field names after the instance prefix. Consumers are expected to select the correct instance-specific register name rather than iterate through an array defined here.
- HDA/Azalia CORB/RIRB and immediate command fields depend on hardware protocol semantics outside this header; this file does not state ordering, polling, or reset requirements.

The chunk has no includes, local helper macros, type references, function calls, or compile-time conditionals.

## Risks and Invariants

- Boundary incompleteness: line 51819 starts at `MPC_RMU1_SHAPER_RAMB_REGION_32_33`, while earlier RMU1 RAMB region pairs are outside this chunk. Line 54393 ends after `CRT0A__CURSOR_START_MASK`; `CRT0A__CURSOR_DISABLE_MASK` and later CRT fields are outside this chunk.
- Generated names with hardware fields that already contain `MASK` produce names such as `PERFCOUNTER_OFF_MASK_MASK`. This is expected for this style of header but can be confused with a duplicate macro error during manual review.
- Repeated generated blocks invite copy-generation drift. RMU2 RAMA/RAMB region pairs use a fixed bit layout: low region offset at bits 0..8, low region segment count at bits 12..14, high region offset at bits 16..24, and high region segment count at bits 28..30. A single wrong suffix or region number would break only that pair.
- ABM0 through ABM4 are structurally identical in this chunk. Any consumer assuming one ABM instance can substitute for another must still use the correct register prefix and address block.
- Several status/ack fields share registers. Callers must preserve unrelated bits during writes and follow hardware-specific clear/ack semantics that are not encoded by these masks.
- Lock and update-pending fields appear throughout ABM/ACE/HGLS/PWM registers. Register programming code must respect double-buffer and frame-start update sequencing; this header only exposes bits, not sequencing rules.
- Full-register masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xE0000000L`) use an `L` suffix. That is normal for Linux generated register headers, but consumers should treat values as register-width masks rather than signed arithmetic values.
- HDA ring base-address fields have unimplemented low bits and alignment masks. Code that writes these fields must maintain required alignment; the masks alone do not validate DMA address suitability.
- VGA indexed fields are byte-sized masks mixed into the same generated header style as 32-bit DCN fields. Consumers must use the correct indexed VGA access path and register width.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the complete RMU1 shaper RAMB region sequence and for the address block context before `MPC_RMU1_SHAPER_RAMB_REGION_32_33`.
- The following chunk is needed to complete `CRT0A` and the rest of the VGA CRT controller register field definitions.
- Companion offset/address definitions are outside this source chunk. This report cannot map these fields to concrete MMIO offsets by itself.
- Driver-side users of the RMU, perfmon, ABM, HDA/Azalia, and VGA fields are outside this generated header segment. Cross-referencing AMD DCN display, audio, and backlight code is required to classify each field as read-only, write-only, sticky status, write-one-to-clear, or firmware-controlled.


### chunk_e215a312ebb5_0023 lines 54394-56951

# Chunk Research: chunk_e215a312ebb5_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 54394-56951

## Scope

This chunk is a generated AMD DCN 3.0.2 shift/mask header segment. It contains C preprocessor constants only: every register field has a `__SHIFT` macro and a matching `_MASK` macro, used by display driver register helpers to encode and extract bitfields. There are no functions, structs, or executable statements in this range.

The range begins in the middle of the VGA CRTC register block, at the final `CRT0A__CURSOR_DISABLE_MASK`, and then covers VGA graphics/attribute indexed registers plus a large run of Azalia/HD-audio endpoint, descriptor, sink-info, CRC, stream, and endpoint indexed register field definitions. It ends mid-definition of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`; the remaining shift/mask fields for that register continue after line 56951.

## APIs And Macro Families

The only APIs exposed by this chunk are macro names consumed by AMD display code:

- VGA CRTC/graphics/attribute field macros: `CRT0B` through `CRT22`, `GRA00` through `GRA08`, and `ATTR00` through `ATTR14`. These describe legacy VGA cursor, display start, sync, pitch, graphics controller, palette, overscan, panning, and color-select fields.
- `AZALIA_F2_*` endpoint codec macros for converter control, pin control, audio widget capabilities, supported size/rates, stream formats, pin sense, configuration defaults, speaker/channel allocation, multichannel enables, lipsync, HBR, LPIB snapshots, coding type, format changed, keepalive, and IEC 60958 channel-status override bytes.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each defining max channels, supported frequencies, descriptor byte 2, and stereo-frequency support fields.
- Sink information macros for manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- CRC result macros for input CRC and output CRC channel results: `AZALIA_INPUT_CRC0/1_CHANNEL0..7` and `AZALIA_CRC0/1_CHANNEL0..7`.
- Input endpoint variants under `AZALIA_F2_CODEC_INPUT_*`, mirroring converter/pin capability and control fields for input audio paths, including input activity, channel-layout, infoframe, and channel-status fields.
- Root codec/function macros under `AZALIA_F2_CODEC_ROOT_*` and `AZALIA_F2_CODEC_FUNCTION_*`, including vendor/device ID, revision, subordinate node count, subsystem ID bytes, converter synchronization, reset, group type, supported rates/formats, and power states.
- Per-stream macros for `AZF0STREAM0` through `AZF0STREAM15`, each repeating FIFO size control, latency-counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Endpoint-specific `AZF0ENDPOINT0_*` and visible `AZF0ENDPOINT1_*` F0 codec field macros. Endpoint 0 is complete in this chunk and includes audio enable/disable/format-change interrupt status fields; endpoint 1 starts at line 56562 and is cut off at the response configuration default shifts.

## Control Flow

There is no runtime control flow in this header segment. Its behavior is determined when other C files include `dcn_3_0_2_sh_mask.h` and expand helper macros such as `SF(reg, field, __SHIFT)`, `SF(reg, field, _MASK)`, or `FN(reg, field)` into initializer values or register access arguments.

The effective data flow is:

1. Resource and hardware modules include `dcn_3_0_2_offset.h` for register/index addresses and this file for bitfield shifts/masks.
2. Mask/shift lists instantiate ASIC-specific tables such as `struct dce_audio_shift` and `struct dce_audio_mask`.
3. Register helper code uses a field's shift and mask together to read, clear, set, or compare bitfields in memory-mapped or indexed display/audio registers.

The comments named `addressBlock:` are important grouping metadata. They separate indexed register address spaces such as `vga_vgagrphind`, `vga_vgaattrind`, `azendpoint_f2codecind`, `azendpoint_descriptorind`, `azendpoint_sinkinfoind`, `azf0controller_*crc*ind`, `azf0stream*_streamind`, and `azf0endpoint*_endpointind`.

## State And Data

The state represented here is hardware register layout, not mutable C state. Each macro encodes one bit position or bit range:

- Single-bit fields use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L`.
- Packed byte/nibble fields use masks such as `0x0000000FL`, `0x000000F0L`, `0x0000FF00L`, and `0xFF000000L`.
- Full-register payload fields use `0xFFFFFFFFL`, for example stream formats, LPIB values, latency counts, CRC channel results, port IDs, and association info.

Important repeated state layouts visible in this chunk:

- Audio converter format registers pack channel count, sample bit depth, sample-base divisor/multiple/rate, and stream type.
- Digital converter registers pack SPDIF/HDMI-like channel status fields (`DIGEN`, validity, pre-emphasis, copy, non-audio, professional, level, category code, keepalive).
- Configuration default registers pack HD-audio pin default fields: sequence, association, misc, color, connection type, default device, location, and port connectivity.
- Multichannel enable registers pack enable, mute, and channel ID fields for channel pairs `01`, `23`, `45`, `67`; endpoint 0 also has `MULTICHANNEL_ENABLE2` for odd channels `1`, `3`, `5`, `7`.
- Sink info registers pack ELD-like sink identity and description bytes.
- Stream-index blocks repeat identical latency/FIFO fields for 16 streams.
- Endpoint 0 and endpoint 1 repeat mostly identical F0 codec layouts, but the visible endpoint 1 `RESPONSE_PIN_SENSE` field in this chunk exposes only `IMPEDANCE_SENSE`, while earlier generic/endpoint 0 pin sense definitions include presence-detect fields.

## Dependencies

Visible dependencies and consumers include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which includes this header beside `dcn_3_0_2_offset.h`.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides `mm*` and `ix*` register/index addresses matching these field names.
- AMD display register helper macros in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h`, `sources/linux/drivers/gpu/drm/amd/display/dc/dm_services.h`, and audio-specific helpers in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`.
- Audio resource code that builds shift/mask tables from `SF(...)` lists, for example the `DCE120_AUD_COMMON_MASK_SH_LIST` pattern used by DCN resource files.
- Cross-generation sibling headers such as `dcn_3_0_0_sh_mask.h`, `dcn_3_0_1_sh_mask.h`, `dcn_3_0_3_sh_mask.h`, and later DCN/DCE versions with analogous VGA/Azalia macro names.

## Risks

- The chunk boundaries are unsafe for standalone reasoning. The first line is only a mask for a register whose shift and comment are in the previous chunk, and the final register is missing its masks and later shifts in the next chunk.
- These constants are hardware ABI data. A one-bit shift or mask error can silently corrupt audio format programming, pin configuration, interrupt status handling, or indexed register reads/writes.
- Repeated stream and endpoint blocks are easy to edit inconsistently. A typo in one `AZF0STREAMn` or `AZF0ENDPOINTn` macro may compile cleanly but affect only one stream/endpoint instance.
- `_MASK_MASK` names such as `AUDIO_ENABLED_MASK_MASK` and `AUDIO_DISABLED_MASK_MASK` look odd but follow generator naming for a hardware field named `*_MASK`; changing them for style would break macro consumers.
- Some fields have aliases or split forms, such as `STREAM_TYPE` and `STREAM_TYPE_R`, or full `RESPONSE_CONFIGURATION_DEFAULT` plus `_2/_3/_4` byte slices. Consumers may depend on either representation.
- Full-register masks (`0xFFFFFFFFL`) must remain unsigned-width-safe for the surrounding helper code. Type or suffix changes could alter sign/width behavior in expressions on some build configurations.
- Endpoint 1 is only partially visible here, so apparent asymmetries against endpoint 0 may be real hardware differences or may be resolved just outside this chunk.

## Unresolved Cross-Chunk References

- The `CRT0A` register definition starts before line 54394; this chunk sees only `CRT0A__CURSOR_DISABLE_MASK`.
- The address block before `vga_vgagrphind`, likely the VGA CRTC indexed block containing `CRT00` through `CRT0A`, is outside this chunk.
- `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` continues after line 56951 with `LOCATION`, `PORT_CONNECTIVITY`, and all masks, based on the visible pattern and sibling headers.
- Any endpoint 1 registers after response configuration default, such as multichannel mode, IEC 60958 overrides, LPIB/status, remote keepalive, and interrupt status equivalents, are outside this line range if present.
- The actual `mm*`/`ix*` register addresses, base-index routing, and indexed access mechanisms are in companion offset headers and DC register helper code, not in this chunk.
- The generator source for this ASIC register header is not present in the chunk, so field intent must be inferred from macro names and adjacent AMD display code.


### chunk_825f4c6a71cf_0024 lines 56952-59324

# Chunk Research: chunk_825f4c6a71cf_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 56952-59324

## Scope

This chunk is a data-only slice of the generated DCN 3.0.2 shift/mask header. It contains preprocessor constants for HDA/Azalia F0 endpoint codec registers, expressed as `#define` pairs ending in `__SHIFT` and `_MASK`. There are no functions, structs, enums, conditionals, or executable statements in this requested range.

The range starts mid-register in endpoint 1 at `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, after the early field shifts for that register were already defined in the previous chunk. It then completes the tail of endpoint 1, fully covers endpoint address blocks 2, 3, 4, and 5, and enters endpoint 6 through the complete `AZF0ENDPOINT6_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` field definitions.

## APIs And Data Defined

- The public surface is a set of C preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,048 `#define` lines: 1,021 visible shift macros and 1,027 visible mask macros. The imbalance is expected at the chunk boundary because line 56952 starts after several endpoint 1 shift definitions but includes their masks.
- The macros describe bit positions and bit masks for Azalia codec converter, pin, sink-info, multichannel, IEC 60958 channel-status override, LPIB, coding-type, format-change, keepalive, and audio interrupt/status fields.
- Endpoint 2 through endpoint 5 repeat the same register-field layout with only the `AZF0ENDPOINT<N>` prefix changed. Endpoint 1 is only the tail of that layout, and endpoint 6 is only the beginning of it.
- Major converter register groups include `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `CHANNEL_STREAM_ID`, `DIGITAL_CONVERTER`, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Major pin register groups include pin audio-widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable/control, lipsync, HBR, sink info 0-8, hot-plug control, forced unsolicited response, configuration default, LPIB snapshots, coding type, format changed, wireless display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status.
- IEC 60958 channel-status override groups `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8` define fields for mode, source number, clock accuracy, word length, sampling frequency, original sampling frequency, sampling-frequency coefficient, MPEG surround, CGMS-A, and channel numbers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time token substitution:

1. A DCN 3.0.2 implementation includes this generated header with its matching offset header.
2. Register table macros paste register and field tokens into names such as `AZF0ENDPOINT0_AZALIA_F0_CODEC_ENDPOINT_INDEX__AZALIA_ENDPOINT_REG_INDEX_MASK`.
3. The resulting numeric constants populate shift/mask structures or are used by register update helpers.
4. Driver code later combines a register offset, a field mask, and a shift value to read, write, or update the appropriate MMIO field.

For this particular DCN 3.0.2 resource path, `dcn302_resource.c` includes both `dcn_3_0_2_offset.h` and `dcn_3_0_2_sh_mask.h`, then builds `audio_shift` and `audio_mask` through `DCE120_AUD_COMMON_MASK_SH_LIST`. That visible consumer only token-pastes common Azalia endpoint index/data fields and other shared audio fields; the detailed endpoint codec field macros in this chunk are broader generated API data available to other token-pasting consumers and related ASIC variants.

## State And Data Effects

- The chunk itself has no mutable program state and performs no IO.
- The constants describe hardware bitfield layout for Azalia F0 codec endpoint state. Consumers can use them to manipulate audio stream format, channel mapping, digital-converter flags, sink capabilities/identity, hot-plug audio status, keepalive support, LPIB snapshots, and endpoint interrupt status.
- `__SHIFT` values encode right-shift counts for field extraction or left-shift counts for field construction.
- `_MASK` values encode the bit lanes valid for each field. Many fields are single-bit enables/status flags, while descriptor, sink, LPIB, GTC delta, and association fields use byte, word, or full 32-bit masks.
- Endpoint instance number is encoded in the macro name, not the value. Copying a field value between endpoint prefixes may look numerically harmless but changes which generated register symbol a token-pasting consumer resolves.

## Dependencies

- Direct include dependency for DCN 3.0.2 display resources: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`.
- Matching offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`, which provides the `mm...` register offsets and `*_BASE_IDX` selectors corresponding to this field header.
- Consumer macro patterns include `SF(reg_name, field_name, post_fix)` for field masks/shifts and `SR`/`SRI` for register offsets. These rely on exact macro spelling and token concatenation.
- Audio consumers are shaped by headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.h`, where common audio register and mask/shift lists are defined.
- Register access ultimately depends on AMD DC MMIO helpers and generated register tables outside this chunk; this header only supplies numeric bitfield constants.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A wrong shift or mask can silently read or write the wrong field inside an audio endpoint register.
- The field-pair convention matters: most semantic fields need both a shift and a mask. Chunk-local pair checks produce false positives at boundaries because this range starts after some endpoint 1 shifts and ends before the rest of endpoint 6.
- Macro names are part of the API. Token-pasting consumers depend on the exact endpoint prefix, register token, field token, and `__SHIFT`/`_MASK` suffix form.
- Endpoint 2-5 repetition is intentional. A deduplication or refactor that removes per-endpoint macro names would break generated consumers even if numeric masks are identical.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must preserve the unsigned/register-width interpretation expected by MMIO update helpers.
- The chunk contains hardware contract data, not validation logic. It cannot prove that a field is safe to write, whether it is read-only, write-one-to-clear, sticky, or side-effecting.
- Manual edits are high risk because most errors compile cleanly and become hardware behavior bugs in audio enumeration, format programming, sink reporting, or interrupt handling.

## Unresolved Cross-Chunk References

- Lines before 56952 contain the beginning of `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, including the missing shift macros for `SEQUENCE`, `DEFAULT_ASSOCIATION`, `MISC`, `COLOR`, `CONNECTION_TYPE`, and `DEFAULT_DEVICE`.
- Lines after 59324 contain the rest of endpoint 6, including channel stream ID, digital converter, pin controls, descriptors, sink info, status, and interrupt fields.
- Endpoint 0 and other earlier Azalia/global audio register field definitions are outside this requested range.
- The corresponding `mmAZF0ENDPOINT<N>...` offsets and base indexes are in the offset header, not this chunk.
- The actual register read/write paths, audio object methods, and any use of endpoint codec index/data indirection are outside this generated macro slice.


### chunk_40acd262ad27_0025 lines 59325-61627

# Chunk Research: chunk_40acd262ad27_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 59325-61627

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice for Azalia F0 audio endpoint bitfields. It contains only C preprocessor `#define` constants grouped under comment headers naming individual registers. There are no functions, structs, enums, inline helpers, or executable statements.

The visible range covers the tail of `AZF0ENDPOINT6`, all of `AZF0ENDPOINT7`, all of input endpoints `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT3`, and the start of `AZF0INPUTENDPOINT4`. The line range cuts into register groups at both ends: the `AZF0ENDPOINT6` converter capability and converter-format fields begin before this chunk, and `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` continues one mask line after this chunk.

## APIs And Data Defined

- The public surface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,035 `#define` lines: 1,018 `__SHIFT` constants and 1,017 `_MASK` constants. The one missing mask is visible from the chunk boundary: `PORT_CONNECTIVITY__SHIFT` appears for `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, while its `PORT_CONNECTIVITY_MASK` is on line 61628 outside the requested range.
- Shift constants give the bit position of a hardware register field. Mask constants give the already-positioned bit mask, usually with an `L` suffix.
- The macros are data definitions used by token-pasting register helpers elsewhere in the AMD display driver. They are not callable APIs, but they form a compile-time ABI between generated ASIC headers and DCN 3.0.2 display/audio code.

Major visible register families:

- `AZF0ENDPOINT6_AZALIA_F0_CODEC_CONVERTER_*`: channel/stream ID, digital converter flags, supported stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_*`: pin widget and pin capability fields, unsolicited response control, pin sense, output widget enable, channel/speaker allocation, audio descriptors 0-13, multichannel enables, lipsync response, HBR response, sink-info words, hot-plug control, forced unsolicited response, configuration default, CS override registers, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- `AZF0ENDPOINT7_AZALIA_F0_*`: a complete output endpoint block with the same broad converter, pin, descriptor, sink-info, hot-plug, status, and interrupt-status shape as endpoint 6.
- `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT4`: input endpoint converter and input-pin fields. The fully visible input endpoints include audio widget capabilities, converter format/channel/digital converter controls, stream format and size/rate capabilities, input pin widget/capability fields, unsolicited response, input pin sense with `PRESENCE_DETECT`, `IN_ENABLE`, multichannel enable registers for channels 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration default, LPIB snapshot/LPIB/timer snapshot, input status control, and infoframe fields.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and consumer-driven:

1. DCN 3.0.2 display code includes `dcn_3_0_2_sh_mask.h`, directly or through generated register-table headers.
2. Register access helpers paste register and field names into `__SHIFT` and `_MASK` macro names.
3. The caller uses the shift/mask pair to compose, extract, or update MMIO register fields.
4. Hardware effects occur only when consumers use these constants with the matching offset definitions from `dcn_3_0_2_offset.h`.

The repeated output and input endpoint blocks imply table-driven or macro-generated use in higher-level code: endpoints share field layouts, while the endpoint number is embedded in the macro prefix.

## State And Data Effects

- The header has no mutable state and performs no reads or writes.
- The defined constants describe hardware state layouts for Azalia audio endpoints: stream/channel assignment, digital-converter enable and status bits, audio stream format capabilities, pin capabilities, hot-plug state, unsolicited responses, infoframes, LPIB state, sink descriptors, and audio interrupt flags.
- Consumer writes using these fields can affect audio routing, enablement, HDMI/DP audio presentation, high bit-rate audio, channel allocation, sink metadata, clock gating, remote keepalive, and endpoint interrupt behavior.
- Consumer reads using these fields can decode audio enable status, format-change status, presence/pin sense, sink information, input activity, and interrupt flags.
- State consistency depends on using each field with the matching `AZF0ENDPOINT*` or `AZF0INPUTENDPOINT*` register offset. A correct mask paired with the wrong endpoint offset still targets the wrong hardware endpoint.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, which selects DCN 3.0.2 register definitions for the resource implementation.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`; it defines `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*` register offsets that correspond to these masks and shifts.
- The macros rely on standard C preprocessor semantics and are consumed by AMD display register macros/helpers that combine offsets, base indexes, masks, and shifts for MMIO read-modify-write operations.
- Neighbor ASIC headers such as `dcn_3_0_1_sh_mask.h`, `dcn_3_0_3_sh_mask.h`, and newer DCN variants define similar endpoint layouts. Those similarities are useful for comparison but are not substitutes for this DCN 3.0.2 generated contract.

## Risks

- Generated-header drift is the main risk. If any mask or shift diverges from the hardware register specification or from `dcn_3_0_2_offset.h`, callers may silently program or read the wrong bits.
- The endpoint blocks are highly repetitive, so copy-generation errors can be hard to spot by review. Endpoint number, input/output naming, and field direction (`OUT_ENABLE` versus `IN_ENABLE`) are especially important.
- Several fields occupy high bits, such as `AUDIO_ENABLED` at bit 31 and `DOWN_MIX_INHIBIT` at bit 31. Consumers must use unsigned-compatible arithmetic when composing values to avoid sign-extension surprises in intermediate expressions.
- Some masks cover full 32-bit registers, for example stream formats, GTC deltas, LPIB, timer snapshot, and some sink-info fields. Register update helpers must avoid treating these as narrow fields.
- The chunk ends mid-register: a tool that validates shift/mask parity using only this chunk would falsely report a missing `PORT_CONNECTIVITY_MASK`; it is present immediately after the requested range.

## Unresolved Cross-Chunk References

- Lines before 59325 contain the beginning of `AZF0ENDPOINT6`, including converter audio widget capabilities and converter format. This chunk cannot fully describe endpoint 6 without the preceding chunk.
- Line 61628 contains `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT__PORT_CONNECTIVITY_MASK`, completing the register started in this chunk.
- Lines after 61627 continue `AZF0INPUTENDPOINT4` with LPIB snapshot, LPIB, timer snapshot, input status control, and infoframe fields, and likely continue later input endpoint blocks.
- The semantic meaning of individual register fields is determined by the hardware specification and by consumers in AMD display/audio code; this generated header only exposes names, shifts, and masks.


### chunk_a061abb28b11_0026 lines 61628-62433

# Chunk Research: chunk_a061abb28b11_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 61628-62433

## Scope

This chunk is the final slice of the generated AMD DCN 3.0.2 register shift/mask header. It contains only preprocessor macro definitions and register-group comments for Azalia F0 codec input endpoint register fields. There are no C functions, structs, enums, storage declarations, branches, or loops.

The range starts in the tail of `AZF0INPUTENDPOINT4`, immediately after the earlier fields for `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`. It then finishes endpoint 4 LPIB/status/infoframe definitions, defines complete repeated blocks for `addressBlock: azf0inputendpoint5_inputendpointind`, `addressBlock: azf0inputendpoint6_inputendpointind`, and `addressBlock: azf0inputendpoint7_inputendpointind`, and ends with the file-level closing `#endif`.

## APIs And Exported Surface

The exported surface is a set of C preprocessor constants used by AMD GPU/DCN code to compose and decode register values:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted mask for the same field.
- Comments such as `//AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` delimit logical hardware registers.

Endpoint 4 coverage is partial and includes the last visible pin-control groups: `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.

Endpoint 5, endpoint 6, and endpoint 7 each expose the same generated register-field pattern:

- Input converter capability and format fields: audio widget capabilities, converter format channel/sample/rate fields, channel and stream IDs, digital converter flags, stream format capability, and supported size/rate capability fields.
- Input pin parameter fields: audio widget capabilities and pin capabilities such as impedance sense, jack detection, input/output capability, HDMI, DP, VREF control, and EAPD capability.
- Input pin control fields: unsolicited response, input pin sense, widget input enable, multichannel enable banks 0-3 and 4-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response payload, configuration default, LPIB snapshot controls, LPIB counters, input status, and HDMI/DP audio infoframe fields.

The final endpoint 7 macros before the header guard close are `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME__CHANNEL_COUNT`, `CHANNEL_ALLOCATION`, `INFOFRAME_BYTE_5`, and `INFOFRAME_VALID` shift/mask pairs.

## Control Flow

There is no runtime control flow in this chunk. Inclusion is the only compile-time flow: any translation unit that includes this header receives these macro definitions after the preprocessor expands the file.

The generated ordering is regular: address-block comment, register comment, all `__SHIFT` macros for that register, then all `_MASK` macros for that register. This ordering is not semantically required by the preprocessor, but it is important for generated-header auditability and for matching masks to shifts during manual review.

## State And Data Model

The chunk models hardware register state as constants rather than C objects. The state being described is per-input-endpoint Azalia codec state for DCN 3.0.2 hardware.

Visible field classes include:

- Single-bit control/status fields such as `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `KEEPALIVE`, `INPUT_ACTIVITY`, unsolicited-response enable, multichannel enable/mute bits, HBR enable, clock-gating disable, audio enabled, LPIB snapshot lock, and infoframe valid.
- Small packed fields such as channel IDs, stream IDs, bits per sample, sample base divisor/multiple/rate, channel layout, widget type, configuration-default nibbles, and port connectivity.
- Byte or wider fields such as channel allocation, VREF control, unsolicited-response payload, supported audio rates and bits, cyclic buffer wrap count, and IEC/channel-status-like `CC`.
- Full 32-bit values for stream formats, LPIB, and LPIB timer snapshots.

Endpoint prefixing is the only namespace separation among identical layouts. For example, endpoint 5 and endpoint 7 define equivalent `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2` fields but under different `AZF0INPUTENDPOINT5_` and `AZF0INPUTENDPOINT7_` prefixes.

## Dependencies And Integration

This header chunk depends on the surrounding generated AMD ASIC register headers for actual register addresses and register access helpers. By itself it provides only field positions and masks. The companion address/register definitions are expected elsewhere in the same `asic_reg/dcn` generated header set.

Likely consumers are DCN display audio paths that program or inspect Azalia/HD-audio input endpoint hardware for HDMI/DP audio. The field names expose integration points for:

- Stream setup through converter format, channel ID, stream ID, and digital converter flags.
- Pin and sink capability reporting through audio widget, pin capability, HBR, HDMI, DP, and configuration-default fields.
- Runtime status/interrupt-style behavior through input activity, unsolicited response, presence detect, hot plug, LPIB snapshot, and infoframe validity fields.
- Multichannel routing through paired enable/mute/channel-ID banks for channels 0-7.

The `addressBlock: azf0inputendpoint*_inputendpointind` comments are the visible link between these shift/mask macros and generated address-block organization.

## Risks

The main risk is generated data correctness. A wrong mask or shift will compile cleanly and may cause downstream code to touch the wrong hardware bits. The repeated endpoint blocks make generation errors easy to miss because most lines differ only by endpoint number.

Chunk boundary risk exists at the start. Line 61628 is only the final `PORT_CONNECTIVITY_MASK` for endpoint 4 configuration defaults; the matching endpoint 4 shifts and earlier masks are in the previous chunk. Any merged analysis must avoid treating endpoint 4 as complete based on this slice alone.

Several masks use high-bit or all-bit `L`-suffixed constants, including `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Kernel code normally handles these through fixed-width register helpers, but signed `long` promotion or signed intermediate arithmetic in consumers would be risky.

There is no type safety tying a given shift to its matching mask or endpoint. Mixing endpoint prefixes or fields from adjacent logical registers remains a compile-time-valid caller bug.

## Unresolved Cross-Chunk References

- Previous chunk content is needed to reconstruct the full `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT` group and all earlier endpoint 4 input converter/pin definitions.
- Earlier chunks are needed to determine how endpoint 0 through endpoint 4 layouts compare with the complete endpoint 5-7 layouts visible here.
- No next chunk is required for this file: line 62433 is the closing `#endif`, so endpoint 7 `INFOFRAME` is the final visible register group in `dcn_3_0_2_sh_mask.h`.
- Consumer code and companion address headers are outside this chunk, so actual read/write call sites, register offsets, and validation tests remain unresolved at chunk level.

