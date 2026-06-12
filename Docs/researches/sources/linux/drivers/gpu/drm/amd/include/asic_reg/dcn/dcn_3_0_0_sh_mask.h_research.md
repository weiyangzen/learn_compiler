# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d5f8c18b6f85_0001: lines 1-2453
- chunk_6f939a4969fb_0002: lines 2454-4726
- chunk_fcda16423f89_0003: lines 4727-7169
- chunk_dac16bd84342_0004: lines 7170-9808
- chunk_eeb6b37e628d_0005: lines 9809-12294
- chunk_007e6b83cb8a_0006: lines 12295-14794
- chunk_a176999b98e3_0007: lines 14795-17318
- chunk_833a7d06c019_0008: lines 17319-19837
- chunk_2edc2e734b93_0009: lines 19838-22344
- chunk_d5c4b8c54d38_0010: lines 22345-24850
- chunk_cdf89e707c45_0011: lines 24851-27365
- chunk_f1b7322bed37_0012: lines 27366-29920
- chunk_1d9e9da9fbec_0013: lines 29921-32388
- chunk_489a34835411_0014: lines 32389-34854
- chunk_db386ac964fd_0015: lines 34855-37231
- chunk_f3e24d1a6e2b_0016: lines 37232-39610
- chunk_420d9b8aba8e_0017: lines 39611-42004
- chunk_9d7586190062_0018: lines 42005-44404
- chunk_123a1c16631c_0019: lines 44405-46833
- chunk_af5c8578ab32_0020: lines 46834-49228
- chunk_c37859291277_0021: lines 49229-51631
- chunk_9640c70ebe60_0022: lines 51632-54108
- chunk_48a8176953fd_0023: lines 54109-56635
- chunk_0a0c23454e63_0024: lines 56636-59160
- chunk_6a01bd3006a5_0025: lines 59161-61645
- chunk_7f6adcd29c10_0026: lines 61646-64274
- chunk_feaba26f92a7_0027: lines 64275-66713
- chunk_6ce8cbc1d28c_0028: lines 66714-69080
- chunk_819b9e3f04d0_0029: lines 69081-71029

## Synthesized Findings

### chunk_d5f8c18b6f85_0001 lines 1-2453

# Chunk Research: chunk_d5f8c18b6f85_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 1-2453

## Scope and Role

This chunk is the opening section of a generated AMD DCN 3.0.0 register shift/mask header. It starts with the MIT SPDX marker and the `_dcn_3_0_0_SH_MASK_HEADER` include guard, then defines `#define` constants for hardware register bit positions and bit masks.

The visible range is declarative only: it contains no C functions, structs, enums, variables, or executable control flow. Its API surface is the macro namespace consumed by AMDGPU/DC display code when packing and unpacking register fields. Each register field normally has a paired `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro.

The chunk covers these address blocks:

- Lines 6-360: `dce_dc_mmhubbub_vga_dispdec`
- Lines 361-1198: `dce_dc_dccg_dccg_dispdec`
- Lines 1199-1222: `dce_dc_dccg_dccg_dfs_dispdec`
- Lines 1223-1359: `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`
- Lines 1360-1613: `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`, plus RBBMIF timeout/status masks
- Lines 1614-2067: `dce_dc_dmu_dc_pg_dispdec`
- Lines 2068-2204: `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`
- Lines 2205-2259: `dce_dc_dmu_dmu_misc_dispdec`
- Lines 2260-2453: beginning of `dce_dc_dmu_dmcu_dispdec`

## Visible APIs

- The file-level API begins with `_dcn_3_0_0_SH_MASK_HEADER`, preventing duplicate macro definitions during multi-header inclusion. The matching `#endif` is outside this chunk.
- The primary macro API is `<REG>__<FIELD>__SHIFT`, holding the least-significant bit index for a hardware field.
- The paired mask API is `<REG>__<FIELD>_MASK`, holding the unshifted 32-bit or 8-bit bitmask for that field as a hexadecimal literal with `L` suffix.
- Full-width fields use masks such as `0xFFFFFFFFL`, for example `VGA_MEMORY_BASE_ADDRESS__VGA_MEMORY_BASE_ADDRESS_MASK`, DTO phase/modulo fields, perfmon low counters, DCCG current counters, DMCU checksum/data registers, and RBBMIF status words.
- Repeated instance APIs are encoded in the macro names rather than arrays: `D1VGA_CONTROL` through `D6VGA_CONTROL`, `OTG0_*` through `OTG5_*`, `DP_DTO0_*` through `DP_DTO5_*`, `DPPCLK0_DTO_PARAM` through `DPPCLK5_DTO_PARAM`, `SYMCLKA_*` through `SYMCLKF/G_*`, `DC_PERFMON0/1/2_*`, and `DOMAIN0/1/.../21_*`.
- Some status and clear APIs intentionally alias the same bit, such as `DCCG_VSYNC_CNT_INT_CTRL__..._INTERRUPT` and `..._INTERRUPT_CLEAR`, `DMCU_SS_INTERRUPT_CNTL_STATUS__..._INT_OCCURRED` and `..._INT_CLEAR`, and the visible part of `DMCU_INTERRUPT_STATUS__..._INT_OCCURRED` and `..._INT_CLEAR`.

## Register Groups and Hardware Surface

- VGA/MMHUB masks include memory page address registers, render control, sequencer reset behavior, mode control, pitch/height selection, low/high memory base address fields, dispbuf surface addresses, HDP/cache controls, per-display VGA controls for D1-D6, VGA status/interrupt/clear registers, legacy VGA indexed/data registers, DAC registers, and VGA source selection.
- DCCG masks cover PHY PLL pixel-clock resynchronization for PHYPLL A-F, DP DTO DBUF enables, DSC clock DTO parameters, reference-clock and DP reference-clock controls, display/SoC/reference/symbol clock gate timing, display clock frequency ramp control, deep-sleep/GTC DTO control, DCE version fields, DCCG perfmon source enables, DCCG clock gate disable controls, OTG pixel-rate source and DTO controls for OTG0-OTG5, DPP clock DTO parameters and enables, audio DTO source/phase/module registers, VSYNC latch/count/interrupt controls, symbol clock force-disable controls, PHY symbol clock force controls, HDMI character clock control, and DCCG soft reset bits.
- The small DFS block contains `DENTIST_DISPCLK_CNTL`, with display-clock write/max-divider fields and change-done/status fields.
- DC perfmon blocks 0, 1, and 2 expose a repeated register model: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- RBBMIF masks define timeout delay/request-hold fields, decoded timeout-client status words, timeout interrupt address/op/read-write/ack/mask fields, per-client timeout disable bits for clients 0-37, and general RBBMIF status flags.
- DMU power-gating masks define per-domain `PG_CONFIG` and `PG_STATUS` fields for visible domains 0-11 and 16-21, DCPG interrupt status words, DCPG interrupt mask/clear controls split across control registers 1-3, and `DC_IP_REQUEST_CNTL`.
- DMU misc masks include pipe disable, DMU dynamic clock gating and power-optimization controls, memory power control, DMCU/SMU interrupt controls, SMU interrupt routing, and deep-sleep force allowance.
- DMCU masks begin with microcontroller control/status, program and firmware address registers, firmware checksums, ERAM/IRAM host-access controls and data ports, event trigger bits, internal interrupt status, static-screen interrupt status/clear aliases, and the opening shift definitions for `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Consumers impose control flow by including this header alongside register offset definitions and then using the shift/mask constants in register accessor macros or inline helpers.

The implied bitfield operation pattern is:

- Read a register value from MMIO.
- Clear the field with `~MASK`.
- Insert a value with `(value << SHIFT) & MASK`.
- Write the updated register value back, or test status by masking and shifting.

Several visible fields represent hardware state transitions that driver code must order carefully even though this header does not encode sequencing. Examples include DCCG soft reset bits, clock gate disable bits, DTO enable/DB bits, DMU power-gate force/gate bits, interrupt clear bits, and DMCU reset/enable/host memory access bits.

## State

- The chunk itself owns no mutable C state. It defines preprocessor constants only.
- The represented hardware state includes VGA memory/render/cache/interrupt state, DCCG clock routing and DTO state, DCCG and DMU perf counters, RBBMIF timeout/error state, DMU power-gating state, DMU misc control state, and DMCU firmware/RAM/interrupt state.
- State is organized by generated address-block comments and by register comments, not by C data structures. Consumers must know which register offset macro pairs with each mask macro.
- Repeated hardware instances are exposed as separate macro families. There is no type-level guarantee that an OTG, DTO, PHY, DPP clock, perfmon, VGA display, or domain index is matched correctly.
- Status/clear aliasing is visible in multiple interrupt registers. The same bit can be named as both an occurred/status bit and a clear bit, implying write-one-to-clear style behavior in the hardware contract.

## Dependencies

- This header depends on the C preprocessor and on include order rather than on C symbols. It is expected to be included by AMDGPU DC code that also includes the matching DCN 3.0.0 register offset/header files.
- The masks are not useful by themselves without register address macros from companion generated headers, commonly the corresponding offset/header files for `dcn_3_0_0`.
- Runtime access depends on AMD display register accessor infrastructure that accepts register addresses plus field masks/shifts, such as read/modify/write helpers used throughout AMD DC code.
- The semantic meaning of each field depends on the DCN 3.0.0 hardware register specification. This chunk gives bit layout, not legal values, reset values, access mode, side effects, or required programming order.
- The address-block names tie this chunk to AMD display subsystems: MMHUB/VGA, DCCG, DFS, DC perfmon, DMU power gating, DMU misc, and DMCU.

## Risks and Invariants

- Generated macro names are long and highly regular. A one-character mismatch can silently select the wrong field if a nearby macro also exists, especially across numbered instances such as OTG0-OTG5 or DOMAIN0-DOMAIN21.
- Masks and shifts must remain paired. For example, a `_SHIFT` from one register instance combined with a `_MASK` from another similarly named instance may compile but program the wrong bits.
- Several fields occupy high bits, including bit 31 masks such as `0x80000000L`. The `L` suffix relies on platform C integer typing; consumers should avoid signed arithmetic assumptions and should use the existing AMD helper macros.
- Full-width `0xFFFFFFFFL` masks cannot be shifted safely as signed values in generic code. They should be treated as raw register masks.
- Write-one-to-clear aliases create a maintenance hazard: code that treats `*_INT_OCCURRED_MASK` as a normal writable state bit can accidentally clear an interrupt when the hardware interprets writes through the `*_CLEAR` alias.
- Clock, reset, DTO, and power-gating fields can have ordering and timing requirements outside this chunk. The header does not encode waits for status bits such as ramp done, power FSM status, enabled status, or timeout acknowledgements.
- Per-domain power-gating coverage is non-contiguous in this visible chunk: domains 0-11 and 16-21 are present, while domains 12-15 are not defined as `DOMAIN*_PG_CONFIG/STATUS` here. Code should not infer a dense domain register family solely from this slice.
- The chunk ends inside a register definition. Any parser or documentation generator that assumes each register comment is followed by a complete shift/mask set within the chunk will mis-handle `DMCU_INTERRUPT_STATUS`.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closed later in the file.
- `DMCU_INTERRUPT_STATUS` starts at line 2431 and is incomplete at line 2453. The remaining shift entries and all paired mask entries continue in the next chunk.
- Any later `DMCU_INTERRUPT_CONTROL`, DMCU mailbox, ABM, or other DMU/DMCU register groups are outside this range.
- The actual register offsets and address definitions paired with these masks are outside this file or outside this chunk.
- Legal enumerated values for fields such as clock source selects, DTO source selects, perf counter selectors, power FSM status values, and VGA mode fields are not present in this chunk.
- Call sites that use these macros are not visible here, so the report cannot identify which fields are active in current driver paths versus unused generated coverage.


### chunk_6f939a4969fb_0002 lines 2454-4726

# Chunk Research: chunk_6f939a4969fb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 2454-4726

## Scope

This chunk is a middle slice of the generated DCN 3.0.0 shift/mask header for AMD display hardware. It contains C preprocessor constants only: register-field `_SHIFT` values and paired `_MASK` values used by register access macros to pack, extract, enable, clear, or route hardware interrupt bits.

The requested range starts inside the `DMCU_INTERRUPT_STATUS` register block and ends inside `DISP_INTERRUPT_STATUS_CONTINUE21`. It covers 2,195 `#define` lines. The chunk is split across two visible address-block contexts: DMCU-related interrupt/control fields first, then `dce_dc_dmu_ihc_dispdec` display interrupt status and GPU timer fields from line 3907 onward.

## APIs And Data Defined

- The chunk defines no functions, structs, enums, or callable APIs. Its public surface is a large set of preprocessor symbols named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The opening `DMCU_INTERRUPT_STATUS` tail defines DMCU interrupt occurred/clear bits for DCPG IHC domain 4-5 power-up, domain 0-5 power-down, vblank 1-6, ABM1 ready/update, MCP/SCP, external software, UC internal, and UC register-read-timeout events.
- `DMCU_INTERRUPT_STATUS_1` adds OTG0-5 range timing update, generic DMCU, and ABM2-ABM5 high-gain/light-sensor/backlight-update status and clear bits.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK` exposes host-facing ABM0-ABM5, SCP, UC internal, and UC timeout enable masks.
- `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, and `_2` expose microcontroller interrupt enables for ABM, MCP, static-screen, external software, DCPG domain power up/down, vblank, OTG range timing, DMCU generic, and DCIO DPCS TXA-TXG events.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, and `_CONT2` define per-event XIRQ/IRQ selection bits matching the corresponding DMCU interrupt enable/status families.
- `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_INT_CNT_CONTINUE`, and `DMCU_INT_CNT_CONT2` through `CONT5` define scratch storage and 8-bit ABM event counters for ABM0-ABM5.
- `DMCU_FW_CHECKSUM_SMPL_BYTE_POS` and `DMCU_UC_CLK_GATING_CNTL` define firmware checksum byte positions and DMCU microcontroller clock-gating/read-delay fields.
- `MASTER_COMM_*` and `SLAVE_COMM_*` define byte lanes for master/slave communication data and command registers plus interrupt and in-progress control bits.
- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5` define performance monitor interrupt occurred/clear bits for DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, WB0-2, MPC, OPP, OPTC, MMHUBBUB, and AZ counters.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5` and matching `XIRQ_IRQ_SEL1` through `SEL5` define DMCU routing and IRQ/XIRQ selection for those perfmon interrupts.
- `DMCU_DPRX_INTERRUPT_STATUS1`, `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1`, and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` define DisplayPort receiver stream, DPHY error, AUX, I2C, CPU, and message-timeout interrupt fields for DPRX port 0/source-device groups.
- `DMCU_INTERRUPT_STATUS_CONTINUE`, `DMCU_INTERRUPT_TO_UC_EN_MASK_CONTINUE`, and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONTINUE` extend DMCU handling to DCPG domains 6-15, DCCG DMCU vsync counters for OTG0-5, and ABM0 ready/update events.
- `DMCU_INTERRUPT_STATUS_2` and `DMCU_INTERRUPT_TO_UC_EN_MASK_2` cover DCPG domains 16-21 and DCIO DPCS TXA-TXG interrupts.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE` and `DC_GPU_TIMER_START_POSITION_VSTARTUP` define compact per-display 3-bit timer-start positions for D1-D6 events; `DC_GPU_TIMER_READ` and `DC_GPU_TIMER_READ_CNTL` expose timer snapshot read data and selection/enable/control fields.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE21` define the DMU IHC display interrupt status chain. Covered event families include OPTC underflow, OTG snapshot/force/trig/vsync/vertical/vstartup/vready/DRR/vupdate/static-screen/GSL events, DIGA-DIGG fast training and stream-disable, HPD/RX, AUX done and GTC sync, I2C done/read request, RBBMIF timeout, DMCU interrupts, ABM, CWB/DWB, perfmon counters, MPCC stall, VGA CRT, HUBBUB VM fault/timeout, HUBP vblank/vline/timeout/flip/flip-away, OPP/OPTC/MMHUBBUB/AZ perfmon, DCPG power up/down, DCIO DPCS error, AZ audio endpoint events, and the continuation bit into `DISP_INTERRUPT_STATUS_CONTINUE22`.

## Control Flow

There is no executable control flow in this range. Runtime behavior is indirect:

- DCN 3.0/3.0.2 display and DMUB code includes this header together with `dcn_3_0_0_offset.h`.
- Register access helpers use the shift/mask pairs to produce read-modify-write masks and extract fields from MMIO register values.
- Status/clear pairs in DMCU and display interrupt registers share the same bit positions and masks. Consumers typically read an `*_OCCURRED` or status bit and write the corresponding `*_CLEAR` bit to acknowledge hardware state.
- Enable-mask and XIRQ/IRQ-select registers form a routing pipeline: status bits identify events, enable bits decide whether the DMCU/UC sees them, and selector bits choose the microcontroller interrupt line type.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` chain uses bit 31 as a continuation flag in most registers. Interrupt decode code must follow the chain into the next status register when the continuation bit is set.
- GPU timer fields pack per-pipe event selections into one register, so software must update only the intended 3-bit lane for a display instance.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants become compiled-in bit positions for DCN 3.0.0 MMIO operations. Any consumer write using these masks changes hardware interrupt routing, event acknowledgement, communication mailbox state, clock gating, or timer read behavior.
- DMCU state visible through this chunk includes interrupt pending/clear state, routing to host or UC, IRQ-vs-XIRQ selection, ABM interrupt counters, scratch register contents, firmware checksum byte sampling controls, and master/slave communication-register byte fields.
- Display IHC state visible through this chunk includes pending status bits for display pipeline, link, AUX/I2C, audio, perfmon, power-domain, hub, OTG, and error events.
- Timer state visible through this chunk includes selected start positions for v-update and v-startup events and GPU timer readback/control fields.

## Dependencies

- Register addresses are not defined in this file. Consumers need `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h` for the corresponding `mm`/`reg` offsets and base indices.
- DCN 3.0 and DCN 3.0.2 consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn302/irq_service_dcn302.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn30.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c`.
- Interrupt source IDs and human-readable event mappings live outside this chunk, especially under `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which references several visible `DISP_INTERRUPT_STATUS_CONTINUE20/21` fields.
- The shift/mask naming convention depends on generated-register access helpers elsewhere in the display driver. These helpers assume exact macro names and paired `_SHIFT`/`_MASK` definitions.
- Hardware sequencing, locking, valid values, and interrupt-service policy are implemented in IRQ service, DMUB, DC resource, AUX/I2C, HPD, ABM, power-gating, and perfmon code outside this generated header.

## Risks And Invariants

- The file is generated hardware metadata. Manual edits are high risk because spelling, bit positions, and masks must match the DCN 3.0.0 register specification exactly.
- Every visible field should have a consistent `_SHIFT` and `_MASK` pair. A mismatch can compile cleanly but route, clear, or decode the wrong hardware event.
- Status/clear aliases intentionally share bit positions in many interrupt registers. Treating them as independent bits would be wrong; they are two software views of the same acknowledge location.
- Continuation bits in the display interrupt status chain are structurally important. Dropping or misplacing a `DISP_INTERRUPT_STATUS_CONTINUE*` bit can truncate interrupt scanning and hide later pending events.
- The chunk starts in the middle of `DMCU_INTERRUPT_STATUS`, so the complete first register cannot be audited from this range alone.
- The chunk ends inside `DISP_INTERRUPT_STATUS_CONTINUE21`; the `CONTINUE22` target and later status registers are outside the requested range.
- Some field names preserve apparent generated typos, for example `EVENT_OCCURED` and `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT`. Consumers must use the generated spelling.
- Instance numbering is not uniform across families: some fields are user-facing D1-D6/OTG1-OTG6, while others are zero-based OTG0-5, HUBP0-7, DPP0-7, ABM0-5, and DCPG domains 0-21. Translating between these incorrectly is a common integration risk.
- Similar names appear in DCE, other DCN versions, and later DCN 3.5 headers. Including or copying the wrong generation's macro can produce a valid build that targets the wrong bit layout.

## Unresolved Cross-Chunk References

- The beginning of `DMCU_INTERRUPT_STATUS` is before line 2454; ABM1, MCP, external software, SCP, UC, and early DCPG domain power-up shift definitions must be read from the previous chunk for a complete register summary.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`, which feeds static-screen interrupt families referenced by this chunk's DMCU routing masks, is defined immediately before the requested range.
- `DISP_INTERRUPT_STATUS_CONTINUE22` and later display interrupt status registers continue after line 4726 and are needed to finish the DMU IHC interrupt chain.
- Register offsets/base indices for all visible registers are in `dcn_3_0_0_offset.h`; this chunk alone cannot identify MMIO addresses.
- Runtime mappings from these status bits to Linux IRQ source IDs, handler callbacks, and DC/DMUB events are defined in IRQ source and service files outside this header.


### chunk_fcda16423f89_0003 lines 4727-7169

# Chunk Research: chunk_fcda16423f89_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 4727-7169

## Scope and Role

This chunk is a generated AMD DCN 3.0.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, enums, executable statements, or direct MMIO accesses are defined in the visible range.

The macros expose the bit layout contract for display interrupt status/interrupt routing registers, DMCUB control and mailbox registers, MMHUBBUB/MCIF writeback registers, VGAIF registers, HDA/Azalia stream registers, and DC performance monitor instances. Each visible register field is represented by `__SHIFT` and `_MASK` macros, with masks emitted as `L` integer literals.

## Visible APIs and Register Surface

- `DISP_INTERRUPT_STATUS_CONTINUE22` through `DISP_INTERRUPT_STATUS_CONTINUE25` define chained display interrupt-status bitfields. The visible fields cover DCPG IHC power-up/down domains 8-21, ABM0 ready/backlight-update interrupts, OTG0-5 vertical-update-no-lock and DRR v-total-reach interrupts, DSC0-5 input-underflow/core-error interrupts, DWB0/1 frame-captured and overflow interrupts, DMCUB outbound interrupt, DCN PMM GPIO interrupt, DMUB trace-buffer interrupt, and continuation bits to the next status word.
- `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` define packed 3-bit start-position fields for display pipes D1-D6 or D1-D8, depending on event type.
- `*_INTERRUPT_DEST` registers map interrupt sources to destinations. Families include DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DCHUB performance counter, DPP performance counter, MPC, OPP, OPTC, OTG0-5, DIG, I2C/DDC/HPD, DIO/DCIO/HPD, AZ audio, AUX, and DSC interrupt routing.
- `DMCUB_*` fields under `dce_dc_dmu_dmcub_dispdec` define DMUB/DMCUB memory-region offsets, high-offset halves, top-address enable bits, region-3 code-window base/top/offset fields, interrupt enable/ack/status/type registers, external interrupt status/context/ack, instruction/data fault addresses, security and memory controls, inbox/outbox base/size/read/write pointers, timer triggers/window/current value, scratch registers 0-15, DMCUB enable/reset/trace/light-sleep controls, GPINT data registers, undefined-address fault address, low-sleep wake interrupt enable, memory power control, and processor ID.
- `MCIF_WB_*` fields under `dce_dc_mmhubbub_mcif_wb0_dispdec` define writeback buffer-manager control/status, buffer pitch, four buffer status/status2 sets, arbitration, SCLK/p-state/self-refresh controls, luma/chroma sizes, low and high Y/C addresses for buffers 1-4, per-buffer resolution, DRAM-speed-change duration, VMID, and minimum time-to-urgent.
- `MMHUBBUB_*`, `WBIF0_*`, `WBIF_SMU_WM_CONTROL`, `DMU_IF_ERR_STATUS`, and `VGA_SRC_SPLIT_CNTL` fields define watermark and warmup configuration/status/addressing, WBIF misc and outstanding counters, memory power status/control, clock-gating controls, soft resets, DMU interface error status, client unit IDs, and warmup VMID control.
- `MCIF_CONTROL`, `MCIF_WRITE_COMBINE_CONTROL`, and `MCIF_PHASE{0,1,2}_OUTSTANDING_COUNTER` under `dce_dc_mmhubbub_vgaif_dispdec` expose VGAIF latency-counter and write-combine/outstanding-counter fields.
- `DC_PERFMON3_*` exposes a complete performance-monitor register family: counter control, counter control 2, per-counter state/select fields for counters 0-7, perfmon control/control2, counter interrupt status/ack plus high-value bits, low counted value, high read selector, and low read value.
- `AZF0STREAM0` through `AZF0STREAM7` expose repeated Azalia stream index/data register fields. Each stream has an 8-bit register index, write-enable bit, and 32-bit register data field.
- `AZ_CLOCK_CNTL` exposes Azalia stream/control clock-gating disable bits and a DCIPG test-clock selector.
- `DC_PERFMON4_*` begins the HDA/Azalia performance-monitor family with counter control, counter control 2, counter state, and the first three shift fields of `DC_PERFMON4_PERFMON_CNTL`; the rest of that register and following perfmon4 fields are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are implicit in generated register layout:

- Consumers combine a field value with its `__SHIFT` and `_MASK` constants to read or write fields in 32-bit hardware registers.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` status words form a continuation chain by reserving bit 31 for the next status register. This chunk starts at `CONTINUE22`, whose predecessor is referenced just before the chunk, and carries the chain through `CONTINUE25`.
- DMCUB interrupt handling has an implied enable/status/ack/type flow, but this file only defines bit positions. Handler sequencing is implemented elsewhere.
- DMCUB mailbox and GPINT fields imply producer/consumer pointer flow for inboxes and outboxes, but pointer updates and synchronization are outside this header.
- Perfmon fields imply a configure-run-read/ack flow using `PERFCOUNTER_*`, `PERFMON_*`, and interrupt status/ack fields, but this chunk contains no code that starts counters or reads results.

## State and Data Model

- The represented state is hardware register state, exposed as compile-time field positions and masks.
- Most visible APIs are one-register bitfield definitions: a register comment followed by paired `__SHIFT` and `_MASK` macros for each field.
- Interrupt status and destination registers are dense 32-bit maps. Many route or report per-instance sources across repeated hardware blocks: OTG0-5, DSC0-5, HPD1-6, AUX1-6, DPP/DCHUB perf counters 0-7, DCPG domains, and AZ endpoints 0-7.
- DMCUB region registers split addresses into low-offset and high-offset pieces; top-address registers include enable bits at bit 31. Region 3 is subdivided into code windows `CW0` through `CW7`.
- DMCUB inbox/outbox, scratch, timer, fault-address, GPINT, and control fields are full-width or near-full-width register payloads and are likely consumed by DMUB firmware-management code.
- MCIF writeback state is buffer-centric. Buffers 1-4 repeat active/locked/overflow/disable/mode/tag/next/current-line fields, second-status fields for new content/color depth/TMZ/overrun/eye flag, address low/high halves, and width/height fields.
- Perfmon3 and Perfmon4 share an identical repeated control/state schema in this range, suggesting generated instances for different display address blocks.

## Dependencies

- This file depends on the larger generated DCN 3.0.0 register-header contract and include guard outside the requested range.
- Driver code depends on exact macro spellings. The preprocessor provides no type checking, range checking, or validation that a `_MASK` belongs to the corresponding `__SHIFT`.
- Address macros for these registers are not defined in this `*_sh_mask.h` chunk; consumers must pair these masks/shifts with register-address definitions from related generated headers, typically the matching `dcn_3_0_0_offset.h` family.
- Interrupt meaning depends on AMD display interrupt source mappings and handler code outside this header. For example, status bits for DMCUB, OTG, HPD, AUX, DSC, DPP, DCHUB, DCPG, and AZ need external IRQ-source tables and service routines.
- DMCUB mailbox, memory-region, security, and fault fields depend on DMUB firmware protocols and DMCUB driver code elsewhere in the AMD display stack.
- MCIF/MMHUBBUB/WBIF fields depend on writeback, memory-watermark, VMID, power-management, and clock-gating code outside this chunk.

## Risks and Invariants

- The chunk ends mid-register: only the first three `DC_PERFMON4_PERFMON_CNTL` shift macros are visible. Its remaining shifts and all masks are in the following chunk, so this chunk alone must not be treated as a complete perfmon4 API.
- The chunk is adjacent to the `DISP_INTERRUPT_STATUS_CONTINUE21` continuation bit before line 4727. Cross-chunk analysis is required to describe the complete interrupt-status chain entering `CONTINUE22`.
- Generated field names occasionally contain repeated suffixes such as `*_MASK_MASK` for fields whose hardware name itself ends in `MASK` (`MCIF_WB_NB_PSTATE_LATENCY_WATERMARK`, `MCIF_WB_WATERMARK`). Consumers should not normalize these names without checking actual macro spellings.
- There is a visible spelling anomaly inherited from the hardware/generated name: `GENERIC_I2C_DDC_READ_REUEST` appears in the immediately preceding context, and similar generated spellings may be ABI-like for macro consumers. Renaming would break call sites.
- Several registers contain write-one/ack-looking fields (`*_INT_ACK`, fault clear bits, soft reset bits, enable bits), but this header does not encode access semantics. Treating masks as ordinary read/modify/write fields without register-specific rules could acknowledge interrupts or alter reset/power state unexpectedly.
- Many masks occupy high bits, including bit 31 continuation/status/ack fields. Signed integer handling or implicit narrowing can produce incorrect values if consumers do not use unsigned 32-bit register operations.
- The repeated interrupt-destination families are easy to process incorrectly with ad hoc string matching because some are per-instance (`OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`), some are aggregate (`DIG_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`), and some include performance-counter destinations.
- No local validation proves that each shift/mask pair is internally consistent. Since this is generated data, the hardware database or generated-header tests are the authoritative source.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the full `DISP_INTERRUPT_STATUS_CONTINUE21` definition and its bit-31 transition into `DISP_INTERRUPT_STATUS_CONTINUE22`.
- The following chunk is needed to complete `DC_PERFMON4_PERFMON_CNTL` and the remainder of the `DC_PERFMON4_*` register family.
- Related generated offset/address headers are needed to map each visible field macro to an actual MMIO register address.
- IRQ source tables and AMDGPU display interrupt handlers are needed to determine which of the visible interrupt status/destination fields are actually enabled, routed, acknowledged, or ignored at runtime.
- DMUB/DMCUB firmware interface definitions are needed to interpret inbox/outbox payloads, scratch register conventions, GPINT meanings, memory-region layout, and fault handling.
- MCIF/MMHUBBUB writeback implementation code is needed to determine buffer lifecycle semantics, locking behavior, TMZ handling, p-state/watermark update sequencing, and safe power/reset ordering.


### chunk_dac16bd84342_0004 lines 7170-9808

# Chunk Research: chunk_dac16bd84342_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 7170-9808

## Scope

This chunk is a slice of the generated DCN 3.0.0 register shift/mask header. The file is protected by `_dcn_3_0_0_SH_MASK_HEADER` and contains compile-time preprocessor constants only. There are no C functions, structs, enums, conditionals, or executable statements in this range.

The chunk starts in the middle of the `DC_PERFMON4_PERFMON_CNTL` register field list: line 7170 is a shift definition for `PERFMON_CNTOFF_INT_EN`, while the register comment and earlier fields are before the requested range. The chunk ends at the beginning of `DC_PERFMON6_PERFCOUNTER_CNTL`; its later `DC_PERFMON6_PERFCOUNTER_CNTL2`, `DC_PERFMON6_PERFCOUNTER_STATE`, and related fields continue after line 9808.

The visible content is organized by generated `// addressBlock:` comments and register-name comments. The largest covered families are Azalia/HD Audio, DCHUBBUB, DCN VM context programming, HUBP/HUBPREQ/HUBPRET plane fetch programming, cursor and DMDATA programming, and DC performance-monitor blocks.

## APIs And Data Defined

The public API of this chunk is a large set of `#define` constants with names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants encode the bit positions and masks used by AMD display register helpers. The range contains 2,056 visible `#define` lines. Most registers expose paired shift and mask constants; consumers combine them through field-list macros such as `SF`, `HUBP_SF`, `HUBBUB_SF`, `HWS_SF`, `TF_SF`, and `IPP_SF`, then use register helpers such as `REG_SET`, `REG_UPDATE`, or DMUB register-field sequences to program hardware.

Major register groups visible in this range:

- Tail of `DC_PERFMON4`: performance monitor control, count-value interrupt/status fields, high/low counter reads, and count-value low fields.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7`: Azalia codec endpoint index/data field layouts.
- `AZALIA_*` controller/root fields: audio DTO, clock gating, DMA snoop/isochronous controls, cyclic-buffer sync, payload capabilities, input/output CRC controls, memory-power controls, codec root/function controls, audio port connectivity, and GTC group offsets.
- `AZF0STREAM8` through `AZF0STREAM15`: Azalia stream index/data field layouts.
- `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`: input endpoint index/data field layouts.
- `DCHUBBUB_SDPIF`, `DCHUBBUB_RET_PATH`, and main `DCHUBBUB`: system aperture/VM address fields, pipe security-level fields, memory-power controls/status, return-path DCC configuration, CRC controls, arbitration/watermark controls, surface-check addresses, VTG controls, soft reset, clock control, timeout status, performance-measurement fields, and FMON fields.
- `DC_PERFMON5`: DCHUBBUB performance counter and monitor fields.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: per-context page-table depth, block-size, base/start/end address fields, plus default address and fault-control/status/address fields.
- `HUBP0`: surface configuration, tiling, viewport, request-size, control, clock, VM page config, and measurement-window fields.
- `HUBPREQ0`: surface pitch and addresses, meta-surface addresses, flip/surface-control fields, interrupt/status fields, TTU/QoS and prefetch timing fields, VM/DMDATA controls, vblank/flip/nominal delivery parameters, cursor settings, and memory-power controls/status.
- `HUBPRET0`: return-path control, memory-power controls/status, read-line windows, read-line interrupts/status, and read-line values.
- `CURSOR0_0`: cursor enable/mode/pitch/size/position/hot-spot/stereo fields, cursor memory-power fields, and DMDATA address/control/QoS/status/software-data fields.
- Start of `DC_PERFMON6`: HUBP performance counter control fields through `PERFCOUNTER_OFF_MASK__SHIFT`.

## Control Flow

There is no local control flow. This header contributes constants that are folded into downstream code at compile time.

Runtime control flow is indirect and lives in consumers. DCN 3.0 display code includes this header in files such as `dmub_dcn30.c`, `irq_service_dcn30.c`, `hw_translate_dcn30.c`, `hw_factory_dcn30.c`, `dcn30_clk_mgr.c`, and `dcn30_resource.c`. More general display blocks also refer to the same register-field names through family-specific mask/shift tables:

- HUBP code lists fields such as `HUBPREQ0_DCSURF_SURFACE_PITCH`, `HUBP0_DCSURF_SURFACE_CONFIG`, and `CURSOR0_0_CURSOR_CONTROL`.
- HUBBUB code lists and updates `DCHUBBUB_ARB_DF_REQ_OUTSTAND` and related watermark/arbitration fields.
- VMID code lists `DCN_VM_CONTEXT0_CNTL` page-table fields.
- DCE/DCN HW sequencer resource code lists `AZALIA_AUDIO_DTO` and its DTO module field.
- DMUB command structures mirror cursor-control fields for firmware-assisted cursor updates.

When those consumers execute, register helpers read the mask/shift metadata and compose memory-mapped register values. This chunk itself cannot branch, validate input values, serialize hardware access, acknowledge interrupts, or handle errors.

## State And Data Effects

The chunk defines no mutable software state. It allocates no storage, exports no linker symbols, performs no I/O, and has no direct side effects.

The constants affect hardware state indirectly wherever register helpers use them to write fields. Important affected state includes:

- Azalia audio controller state: DTO timing, DMA snoop/isochronous behavior, payload capabilities, codec power/reset controls, CRC measurement, and memory-power settings.
- DCHUBBUB state: VM aperture addresses, security levels, return-path DCC behavior, arbitration watermarks, clock/reset controls, timeout detection, CRC capture, and performance measurement.
- DCN VM state: page-table base/start/end programming for contexts 0-15 and fault-reporting/default-address behavior.
- HUBP/HUBPREQ/HUBPRET state: surface format/tiling, viewport geometry, pitch/address programming, flip synchronization and interrupts, QoS/prefetch timing, line-read interrupts, and memory-power modes.
- Cursor/DMDATA state: cursor enable/mode/address/size/position/hot spot/stereo programming, cursor memory power, and DMDATA update/underflow/software-data controls.
- Perfmon state: counter event selection, count value selection, run/stop behavior, interrupts, status, and counter readback packing.

Because these macros define bit encodings rather than values written directly by this file, invalid runtime values are not constrained here. Downstream callers must ensure field values fit the masks and obey hardware sequencing rules.

## Dependencies

This chunk depends only on C preprocessor semantics and the surrounding include guard. It has no local include dependencies.

External dependencies visible from the repository:

- Register-access frameworks depend on names matching the generated `REGISTER__FIELD` convention. For example, `FD(reg_field)` in DMUB register helpers expands through stored shift/mask tables, and DC register field-list macros use token pasting to reference these constants.
- The matching DCN 3.0.0 register offset/address header supplies register addresses; this shift/mask header supplies field layouts. Consumers need both address and field metadata to safely program a register.
- DCN 3.0 display initialization, IRQ, GPIO, clock, and resource files include `dcn_3_0_0_sh_mask.h` directly.
- Cross-generation headers reuse many same logical field names, but bit widths can differ by ASIC generation. This chunk is specifically the DCN 3.0.0 contract and should not be substituted blindly with DCN 3.0.1, 3.0.2, 3.1.x, 3.5.x, or 4.x layouts.

## Risks And Invariants

- This is generated hardware-description data. Manual edits can desynchronize the driver from the ASIC register database and from sibling offset headers.
- The macro namespace is flat. A renamed, duplicated, or missing field macro can fail builds broadly or, worse, make a field-list macro bind to the wrong generation's assumptions.
- Bit masks and shifts must remain paired. A correct mask with an incorrect shift, or vice versa, can silently corrupt adjacent hardware fields.
- Chunk boundaries split logical register groups. `DC_PERFMON4_PERFMON_CNTL` starts before this range, and `DC_PERFMON6_PERFCOUNTER_CNTL` continues after this range.
- Many fields describe security, VM, memory-power, DMA, fault, interrupt, and underflow behavior. Incorrect definitions can affect isolation, fault attribution, power sequencing, scanout stability, audio behavior, or interrupt clearing.
- Repeated indexed families are prone to generator or copy errors: Azalia endpoints 0-7, streams 8-15, input endpoints 0-7, DCN VM contexts 0-15, DCHUBBUB DCC config pairs 0-11, VTG0-5 controls, and HUBPREQ surface/address pairs.
- Some field names themselves contain `MASK`, such as `PERFCOUNTER_OFF_MASK`; tooling that naively classifies macros by substring can miscount or misclassify shift definitions.
- Field widths vary across generations and sometimes across related registers. Consumers should not infer widths from similar names in other DCN headers.
- Interrupt/status/ack/clear fields appear in perfmon, DCHUBBUB timeout, HUBPREQ flip, HUBPRET read-line, and DMDATA groups. Write-one-to-clear or acknowledge semantics are not documented in this chunk and must be verified in hardware programming code or register specs.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON4_PERFMON_CNTL` register definition begins before line 7170.
- The rest of `DC_PERFMON6` after `PERFCOUNTER_OFF_MASK__SHIFT` is after line 9808.
- Matching register offset definitions are outside this source file, so this chunk alone does not identify MMIO addresses.
- The generated source database or scripts that produced these constants are not present in the requested range.
- Runtime users that program Azalia, DCHUBBUB, DCN VM, HUBP/HUBPREQ/HUBPRET, cursor, DMDATA, and perfmon registers are outside this chunk; this range shows the field encodings but not the ordering, locking, delay, polling, or error-handling rules for programming those fields.


### chunk_eeb6b37e628d_0005 lines 9809-12294

# Chunk Research: chunk_eeb6b37e628d_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 9809-12294

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header segment. It exports C preprocessor constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`; there are no functions, structs, runtime branches, or data objects. The visible content covers the tail of `DC_PERFMON6`, complete HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon macro blocks for display pipe instances 1 and 2, and the beginning of instance 3 through `HUBPREQ3_DST_DIMENSIONS`.

## Exported API Surface

The only API is macro definitions consumed by AMD display register helper layers. The macros provide bit positions and masks for register fields used by `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated descriptor tables such as `HUBP_SF`, `TF_SF`, and `SRI`.

Visible exported families:

- `DC_PERFMON6_*` at lines 9809-9931: continuation of perf counter control plus `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, low/high readout selectors, and counter value fields.
- `HUBP1_*` at lines 9935-10114: surface format/tiling/viewport fields, request-size configuration, HUBP control/status fields, clock control, virtual memory page config, and DCFCLK/DPPCLK measurement window controls.
- `HUBPREQ1_*` at lines 10115-10527: surface pitch/address/meta-address fields, TMZ/DCC surface control, flip control and flip interrupts, surface in-use tracking, TTU/QoS and VM controls, blank/prefetch/nominal/flip timing parameters, cursor delivery settings, ref-to-pixel frequency, and HUBPREQ memory power control/status.
- `HUBPRET1_*` at lines 10529-10635: HUBPRET crossbar/DET buffer control, memory power control/status, read-line controls/values/status, and interrupt controls/status bits.
- `CURSOR0_1_*` at lines 10637-10747: cursor enable/mode/pitch/chunking, cursor surface address/size/position/hot spot/stereo/destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON7_*` at lines 10749-10884: complete perfmon block for the next perf monitor instance, mirroring the same control/state/value/interrupt fields.
- `HUBP2_*`, `HUBPREQ2_*`, `HUBPRET2_*`, and `CURSOR0_2_*` at lines 10886-11698: instance-2 copies of the HUBP request, return, and cursor fields.
- `DC_PERFMON8_*` at lines 11700-11835: complete perfmon block for the next perf monitor instance.
- `HUBP3_*` at lines 11837-12016: instance-3 HUBP surface/viewport/request/control/clock/measurement fields.
- `HUBPREQ3_*` at lines 12017-12294: start of instance-3 HUBPREQ fields from surface pitch through VM controls and the start of timing geometry, ending at `HUBPREQ3_DST_DIMENSIONS`.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time token expansion:

1. DCN 3.0 resource and hardware-object code includes `dcn_3_0_0_offset.h` for register addresses and this header for field shifts/masks.
2. Register-list macros such as `SRI(...)` select the instance address, while field macros such as `HUBP_SF(HUBPREQ0_DCSURF_FLIP_CONTROL, SURFACE_FLIP_TYPE, mask_sh)` paste register/field names into the constants defined here.
3. Runtime helper macros in display code use the populated shift/mask tables to read, write, or update hardware registers.

The repeated instance blocks are intentionally parallel: pipe 1, pipe 2, and pipe 3 expose the same logical fields under different register prefixes so generic HUBP code can be instantiated per pipe.

## State Represented

The chunk describes hardware-visible state rather than software-owned state:

- Surface composition state: pixel format, rotation, mirroring, alpha-plane enable, tiling mode, viewport start/dimension, primary/secondary luma/chroma surface addresses, and meta-surface addresses.
- Memory request and VM state: chunk sizes, PTE/meta grouping, swath heights, VMID, system aperture bounds, L1 TLB enable/mode, VM DMDATA status, in-use and earliest-in-use addresses, and trusted memory zone fields.
- Flip and synchronization state: update locks, flip type, pending state, pending delay/min-time, stereo sync selection, GSL/triple-buffer enable, and flip interrupt status/acknowledge fields.
- Timing and QoS state: TTU watermarks, fixed QoS levels, ramp-disable bits, blank offsets, prefetch ratios, vblank/flip/nominal PTE and metadata timing parameters, and line-delivery timing.
- Power/clock state: HUBP/HUBPREQ/HUBPRET/CURSOR memory power controls and status bits, HUBP clock force/enable states, and DCFCLK/DPPCLK measurement windows.
- Cursor state: cursor mode, address, dimensions, position, hot spot, stereo control, memory power, and DMDATA transfer/QoS/status/software payload fields.
- Performance monitoring state: perf counter event selection, counted value type, run/stop controls, counter states, interrupt status/acks, current value, read selector, and global perfmon control.

## Dependencies and Integration

This header is guarded by `_dcn_3_0_0_SH_MASK_HEADER` near the start of the file. It is paired with `dcn_3_0_0_offset.h`, which supplies `mm...` register addresses and base-index macros. Consumers found in this tree include DCN 3.0 and DCN 3.0.2 resource, IRQ, GPIO, clock manager, and DMUB source files that include both the offset and shift/mask headers.

The most direct integration for this chunk is the DCN HUBP register layer. `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h` builds mask/shift tables from these names using `HUBP_SF(...)`, including fields such as `HUBP0_DCSURF_SURFACE_CONFIG__ALPHA_PLANE_EN`, `HUBPREQ0_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE`, `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_UPDATE_LOCK`, `HUBPRET0_HUBPRET_CONTROL__DET_BUF_PLANE1_BASE_ADDRESS`, and `CURSOR0_0_CURSOR_CONTROL__CURSOR_ENABLE`. The same logical field names are repeated for the visible pipe instances here, allowing instance-specific address macros to bind generic HUBP behavior to pipe 1, 2, or 3.

The perfmon blocks are exported but local display-code searches show limited direct DCN display use of `DC_PERFMON6/7/8` names in this repository subset. They likely remain part of the complete generated ASIC register contract and may be used by diagnostics, debug tooling, or code outside the searched display paths.

## Risks

- Generated macro correctness is critical. A wrong shift or mask silently causes register writes to touch the wrong hardware field, with symptoms such as bad flips, cursor corruption, underflow, VM faults, incorrect power gating, or misleading performance counters.
- Field names must match consumer token-pasting exactly. Renaming or deleting a macro can break builds in generated register tables even if no direct textual function call exists.
- Instance duplication increases drift risk. The `HUBP1`, `HUBP2`, and `HUBP3` blocks should remain structurally aligned unless the hardware spec intentionally differs per instance.
- The line range begins in the middle of `DC_PERFMON6_PERFCOUNTER_CNTL`; the first shift definitions for that register are in the previous chunk, so this report cannot validate the whole `DC_PERFMON6_PERFCOUNTER_CNTL` field set alone.
- The line range ends in the middle of `HUBPREQ3`; later timing/prefetch/nominal/cursor/memory-power fields for instance 3 continue in the next chunk. Whole-instance analysis for `HUBPREQ3` requires that continuation.
- Some masks use all-ones or high-bit values with `L` suffixes. Consumers should treat them as unsigned register masks; signed interpretation in ad hoc code would be risky.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `DC_PERFMON6_PERFCOUNTER_CNTL`, including the register comment and earlier field shift macros before line 9809.
- Previous chunk: likely contains pipe-0 HUBP/HUBPREQ/HUBPRET/CURSOR blocks, which are needed to compare the canonical `HUBP0` names used by `dcn30_hubp.h` with the pipe-1/2/3 blocks visible here.
- Next chunk: continues `HUBPREQ3` after `HUBPREQ3_DST_DIMENSIONS`, including `DST_AFTER_SCALER`, prefetch, vblank, flip, nominal, per-line delivery, cursor settings, and likely HUBPREQ3 memory-power fields.
- Whole-file merge should reconcile this chunk against `dcn_3_0_0_offset.h` to ensure every shift/mask macro has a matching register address macro where consumers expect one.


### chunk_007e6b83cb8a_0006 lines 12295-14794

# Chunk Research: chunk_007e6b83cb8a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 12295-14794

## Scope

This chunk is a generated AMD DCN 3.0 mask/shift header slice. It contains preprocessor constants for register bit fields, not executable C. The visible API is a set of `#define` macros whose names encode hardware block, register, field, and whether the value is a bit `__SHIFT` or `_MASK`.

The range starts in the middle of the `HUBPREQ3` register-field block, at `HUBPREQ3_DST_AFTER_SCALER`, after earlier `HUBPREQ3` VM/TLB and blanking fields. It ends inside the `dce_dc_dpp0_dispdec_cnvc_cfg_dispdec` block at `CNVC_CFG0_FCNV_FP_SCALE_R`; the rest of the CNVC scale, color-keyer, and later DPP0 fields continue after this chunk.

## APIs And Data Defined

- Defines 2,114 macros total: 1,057 `__SHIFT` macros and 1,057 matching `_MASK` macros.
- Covers 350 visible register comment sections. These comments are part of the generated organization and identify the register whose field macros follow.
- Continues `HUBPREQ3` with destination timing, prefetch, vblank/flip/nominal timing parameters, per-line delivery, cursor delivery settings, frequency conversion, DRQ limits, and request-side memory power control/status fields.
- Defines `HUBPRET3`, `HUBPRET4`, and `HUBPRET5` field macros for hubp return/DET control, memory power, read-line windows, vblank/read-line interrupts, read-line value/status, and spare/status fields.
- Defines `CURSOR0_3`, `CURSOR0_4`, and `CURSOR0_5` field macros for cursor enable/control, mode, 2x magnification, pitch, line-per-chunk, address, size, position, hot spot, stereo controls, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- Defines `DC_PERFMON9`, `DC_PERFMON10`, and `DC_PERFMON11` performance monitor field macros for counter control, counter high/low limits, counter state, perfmon control, run enable start/stop selectors, count-off interrupt state, current-value interrupt/ack bits, and high/low counter reads.
- Defines complete repeated `HUBP4` and `HUBP5` hub pipe field blocks for surface pixel format, rotation, mirroring, alpha plane enable, address config, tiling config, primary/secondary viewport start and dimension fields, request-size config, hubp control, clock control, VMPG config, and DCFCLK/DPPCLK measurement windows.
- Defines complete repeated `HUBPREQ4` and `HUBPREQ5` blocks for surface pitch, VMID, primary/secondary luma/chroma surface addresses, metadata surface addresses, surface control/TMZ/DCC fields, flip control, flip interrupts, in-use and earliest-in-use addresses, expansion modes, TTU/QoS controls, DMDATA VM control, VM aperture, L1 TLB control, blank offsets, destination and prefetch timing, vblank/flip/nominal request timing, cursor request settings, and request memory power state.
- Starts `DPP_TOP0` field definitions for DPP clock gating, soft reset, CRC value/control, and host read rate control.
- Starts `CNVC_CFG0` field definitions for surface pixel format, alpha plane enable, format expansion/conversion/bypass/clamp/update/crossbar control, and fixed-point conversion bias/scale fields.

## Control Flow

There is no local control flow. The chunk contributes constants that are expanded by the preprocessor wherever DCN 3.0 display code reads, writes, masks, shifts, or updates hardware registers.

The implicit runtime flow is hardware programming in other driver files:

- Higher-level DC code selects the DCN 3.0 register map for the active ASIC.
- Register access helpers use companion offset macros to address a register and use these field macros to pack or extract field values.
- Surface programming paths configure HUBP/HUBPREQ surface format, tiling, addresses, VMID, DCC/TMZ, viewport, prefetch, TTU/QoS, and flip state.
- Cursor and DMDATA paths configure cursor fetch addresses, position/size/hot spot, stereo behavior, memory power, QoS, and metadata transfer state.
- Power-management and diagnostic paths use memory-power, clock-control, read-line, interrupt, and perfmon fields to observe or control display hardware state.

## State And Data Effects

- This chunk declares no storage and mutates no C state.
- The constants indirectly affect MMIO hardware state through consumers. Incorrect masks or shifts would cause writes to land in the wrong field bits or reads to decode the wrong status bits.
- Many fields are status/control pairs or write-one-clear style fields by convention, such as flip interrupt status/clear, timeout/underflow clear, DMDATA fault/underflow clear, perfcounter interrupt status/ack, and memory power force/disable/status. Callers must preserve the intended bit semantics from the hardware spec.
- Repeated instance suffixes are significant. `HUBPREQ4_*` and `HUBPREQ5_*`, or `DC_PERFMON10_*` and `DC_PERFMON11_*`, have parallel field layouts but target different hardware instances.
- Several masks span high bits of a 32-bit register, for example interrupt ack/status fields and full address low fields. Consumers must use unsigned-width-safe operations when composing values.

## Dependencies

- Depends on companion DCN 3.0 offset headers that define the corresponding register addresses, commonly with names matching the register comment prefix.
- Depends on AMDGPU DC register access macros and generated register lists that combine register offsets with these field masks/shifts.
- Depends on the hardware register database that generated this file. The file has no in-source validation for field width, legal values, or access type.
- Depends on repeated generated naming conventions: `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<BLOCK><INSTANCE>_<REGISTER>__<FIELD>_MASK`.
- The visible hardware domains include DC hub pipe fetch/request/return blocks, cursor/DMDATA blocks, DC perfmon blocks, DPP top control, and CNVC format conversion.

## Risks And Invariants

- Manual edits are high risk because this is hardware ABI data. A typo can compile cleanly while corrupting display programming at runtime.
- Every visible field should retain a matched shift and mask. Missing either side breaks common `REG_SET`, `REG_GET`, or generated accessor patterns.
- Repeated instance blocks must remain synchronized unless the hardware database intentionally diverges them. This chunk shows close structural repetition for instances 3, 4, and 5.
- Field names containing status, clear, ack, force, disable, pending, and interrupt are behaviorally sensitive. Misusing their masks can leave hardware events uncleared, clear events unexpectedly, disable memory/clock domains, or misreport pending flips.
- Address fields split into low/high halves and luma/chroma variants must not be mixed. Incorrect pairing can fetch from wrong memory, trigger VM faults, or display corrupt surfaces.
- The chunk boundaries split logical generated blocks, so isolated analysis cannot prove completeness of `HUBPREQ3` or `CNVC_CFG0`.

## Unresolved Cross-Chunk References

- Lines before 12295 contain the earlier portion of `HUBPREQ3`, including VM/TLB and blank offset definitions that lead into the timing fields visible here.
- Lines after 14794 contain the rest of `CNVC_CFG0`, including additional scale fields and color-keyer fields shown immediately after the boundary.
- Companion offset macros for the registers named here are outside this file or elsewhere in the same generated register include tree.
- The driver call sites that use these masks/shifts are outside this chunk, so exact programming sequences for surface flips, VM/DMDATA handling, cursor fetch, read-line interrupts, memory power, and perfmon setup remain cross-file references.
- Legal enumerations for fields such as pixel format, rotation angle, tiling mode, expansion mode, interrupt type, crossbar selection, and QoS mode are not defined in this chunk and must be resolved from hardware documentation or higher-level DC enum mappings.


### chunk_a176999b98e3_0007 lines 14795-17318

# Chunk Research: chunk_a176999b98e3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 14795-17318

## Scope

This chunk is a generated DCN 3.0.0 register shift/mask header slice. It contains preprocessor constants for AMD display pipeline register fields, not functions or data objects. The visible range starts in the DPP0 CNVC configuration block at `CNVC_CFG0_FCNV_FP_SCALE_G` and ends after the first `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT` definition, before that register's remaining field/mask constants.

The chunk contains 2,113 visible `#define` lines. They follow the generator naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values are bit positions and bit masks for display hardware registers. Most masks use an `L` suffix and are intended to be consumed through AMD display register helper macros rather than as standalone runtime APIs.

## APIs And Data Defined

The chunk contributes macro APIs for these visible address-block groups:

- Continuing DPP0 CNVC config fields before the first visible address-block marker: floating-point conversion scale for G/B, color keyer control/ranges, 2-bit alpha LUT, pre-dealpha, pre-CSC matrix A/B coefficient pairs, coefficient format, pre-degamma, and pre-realpha.
- `dce_dc_dpp0_dispdec_cnvc_cur_dispdec`: `CNVC_CUR0_CURSOR0_*` cursor enable/mode/color/floating-point scale-bias fields.
- `dce_dc_dpp0_dispdec_dscl_dispdec`: `DSCL0_*` scaler, coefficient RAM, tap control, 2-tap sharpening, scale ratios, filter initial values, black color, update pending, autocal, overscan, OTG blanking, RECOUT/MPC sizing, line-buffer format/partitioning, DSCL memory power, output-buffer control, and output-buffer memory power fields.
- `dce_dc_dpp0_dispdec_cm_dispdec`: `CM0_*` color management fields for bypass/control, post-CSC matrices, gamut remap matrices, biases, gamma correction LUTs, blend gamma LUTs, shaper LUTs, memory power controls/status, 3D LUT mode/index/data/read-write/output normalization/offsets, and test-debug access.
- `dce_dc_dpp0_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON12_*` performance counter control, counter state selection, perfmon control, interrupt/status/ack fields, and high/low counter value readout fields.
- `dce_dc_dpp1_dispdec_dpp_top_dispdec`: `DPP_TOP1_*` DPP clock/gating, soft reset, CRC value/control, and host-read rate fields.
- `dce_dc_dpp1_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG1_*` CNVC format, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC, coefficient format, pre-degamma, and pre-realpha fields.
- `dce_dc_dpp1_dispdec_cnvc_cur_dispdec`: `CNVC_CUR1_CURSOR0_*` cursor control/color/FP scale-bias fields.
- `dce_dc_dpp1_dispdec_dscl_dispdec`: first part of `DSCL1_*` scaler fields through `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT`.

These macros form a compile-time ABI between generated register descriptions and the display driver register access layers. They do not allocate storage, declare symbols, or provide callable APIs.

## Control Flow

There is no executable control flow in this range. Runtime behavior enters indirectly when display driver code includes this header and expands register-field lists.

Typical consumers use macros such as `TF_SF`, `TF2_SF`, `IPP_SF`, and related register-list definitions to bind a register field to its generated shift and mask. Those field descriptors are then used by lower-level register helpers such as register set/get/update paths to pack field values into MMIO writes or extract fields from MMIO reads.

The hardware behaviors represented by this chunk include:

- CNVC format conversion, color keying, alpha handling, pre-CSC/pre-degamma/pre-realpha programming.
- Cursor enable/mode/color programming for DPP0 and DPP1 cursor paths.
- DSCL coefficient RAM programming, scaling mode/taps/ratios/initial phases, line-buffer setup, overscan/blanking geometry, and memory power controls.
- CM post-CSC, gamut remap, gamma/blend gamma/shaper LUT programming, 3D LUT host access, and color-management power state control.
- DPP clock gating, resets, CRC capture, and performance counter configuration/readback.

The chunk also defines status/current/pending fields, for example `*_CURRENT`, `*_UPDATE_PENDING`, memory power state fields, perf counter active/status/ack fields, and CRC one-shot pending bits. The polling or acknowledgement loops that use those fields are outside this slice.

## State And Data Effects

The macros themselves have no state and cause no side effects. They affect state only when driver code uses them to construct MMIO register accesses.

Important represented hardware state includes:

- Display data formatting state: pixel format, alpha-plane enablement, expansion/conversion/bypass mode, crossbar channel selection, clamping, and FP bias/scale.
- Color pipeline state: pre-CSC/post-CSC/gamut-remap coefficients, degamma/gamma/blend/shaper LUT modes and LUT contents, 3D LUT index/data and output normalization/offset programming.
- Geometry and scaler state: tap counts, scale ratios, filter phases, overscan, OTG blanking, RECOUT/MPC dimensions, line-buffer memory format and partitions.
- Power and clock state: DPP clock enable/gating, CNVC/DSCL/CM/OBUF soft reset bits, DSCL/CM/OBUF memory power force/disable/state fields.
- Observation/debug state: CRC values/control, performance counter configuration, counter value readback, interrupt status/ack fields, and CM test-debug index/data.

Because many fields are paired `_SHIFT`/`_MASK` definitions, the state invariant is that each field's shift must match the least significant bit of its mask. Generated consumers assume this relationship and generally do not validate it at runtime.

## Dependencies

- Register offsets and base indices for the same hardware blocks are defined in sibling generated offset headers, especially `dcn_3_0_0_offset.h`; this chunk supplies only field positions and masks.
- This header is included by DCN 3.0 display code paths such as DMUB, IRQ, GPIO, and display pipeline setup code.
- DPP/scaler/color-management consumers are organized through display register lists, including patterns visible in `display/dc/dpp/dcn10/dcn10_dpp.h`, where `TF_SF(REGISTER, FIELD, mask_sh)` entries require the corresponding `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros from generated headers.
- CNVC/IPP consumers similarly use field-list macros such as `IPP_SF(...)`.
- The generated names are also coordinated with ASIC-generation variants in other `dcn_*_sh_mask.h` files; some fields are stable across generations, while others differ.

## Risks And Invariants

- The chunk boundaries are not semantically complete. It starts after `CNVC_CFG0_FCNV_FP_SCALE_R` and after earlier `CNVC_CFG0_FORMAT_CONTROL`/FP bias definitions. It ends in the middle of `DSCL1_LB_V_COUNTER`; the `V_COUNTER_C` shift and both masks are on following lines outside this chunk.
- Manual edits are high risk because these constants are generated hardware ABI. A single wrong bit position or mask can cause incorrect MMIO programming, corrupt display color/scaling state, break cursor composition, misread status bits, or hang polling on pending/current/status fields.
- Field names containing `MASK` generate macro names such as `CM0_CM_SHAPER_LUT_WRITE_EN_MASK__CM_SHAPER_LUT_WRITE_EN_MASK_MASK`, `CM0_CM_3DLUT_READ_WRITE_CONTROL__CM_3DLUT_WRITE_EN_MASK_MASK`, and `DC_PERFMON12_PERFCOUNTER_CNTL__PERFCOUNTER_OFF_MASK_MASK`. These are legitimate generated names but are easy to misread or accidentally normalize during refactors.
- DPP instance numbering matters. This range mixes DPP0 blocks and DPP1 blocks; register-list code must pair these masks with matching offset/register definitions or with instance-aware macros that intentionally reuse DPP0 field layouts.
- Some masks cover multi-bit signed or fixed-point coefficient fields, but the header does not encode signedness, scaling, coefficient format, or valid enumerations. Those constraints live in hardware specs or higher-level driver code.
- Status and ack fields share the same macro style as writable configuration fields. Higher-level code must know which fields are read-only, write-one-to-clear, pending/current mirrors, or normal writable controls.
- Several fields are duplicated across RAM A/RAM B and RGB channels. Copy/paste or generator drift across these repeated definitions would be hard to detect at compile time because all macros are numeric constants.

## Unresolved Cross-Chunk References

- The beginning of the DPP0 CNVC config block, including surface pixel format, format control, FP bias, and FP scale R, is before this chunk.
- The rest of `DSCL1_LB_V_COUNTER` and subsequent DPP1 DSCL memory power/output-buffer definitions are after this chunk.
- The matching register address definitions and base indices are in offset headers outside this chunk.
- The display register-list declarations that select which of these fields are used for DCN 3.0 initialization and programming are outside this slice.
- The higher-level semantics for enum values, coefficient formats, LUT programming sequences, power-state polling, CRC capture, perf counter event selection, and write-one-to-clear status/ack handling are not encoded here.


### chunk_833a7d06c019_0008 lines 17319-19837

# Chunk Research: chunk_833a7d06c019_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 17319-19837

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register fields: `*_SHIFT` bit positions and `*_MASK` bit masks. There are no functions, structs, enums, storage declarations, or executable statements.

The line range begins inside the `DSCL1_LB_V_COUNTER` field list and ends after `CM2_CM_GAMCOR_RAMA_REGION_0_1`. Within the range there are 2113 `#define` entries: 1056 shift definitions and 1057 mask definitions. The one-count skew is caused by the chunk starting after `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT`, while still including that field's mask.

## APIs And Data Defined

The visible API is the macro namespace consumed by AMD display register-table code. The naming pattern is:

- `<REGISTER>__<FIELD>__SHIFT` for a field lsb.
- `<REGISTER>__<FIELD>_MASK` for the 32-bit field mask.

The chunk covers these register families:

- Tail of `DSCL1`: `LB_V_COUNTER` chroma counter fields, DSCL LUT/LB memory power control and status, output-buffer control, and OBUF memory power control.
- Complete visible `CM1` DPP color-management block under `dce_dc_dpp1_dispdec_cm_dispdec`: control, post-CSC, gamut remap, bias, gamcor LUT and RAM A/B piecewise-linear regions, blend-gamma LUT and RAM A/B regions, HDR multiplier, memory power, dealpha, coefficient format, shaper LUT/RAM A/B regions, 3D LUT, and CM test/debug registers.
- `DC_PERFMON13` under `dce_dc_dpp1_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: perf-counter control, secondary counter control, state, perfmon control, counter value, high/low readout, and interrupt/misc fields.
- `DPP_TOP2` top-level DPP block: DPP clock enable/gating controls, soft reset, DPP CRC values and control, and host-read control.
- `CNVC_CFG2` converter/config block: surface pixel format, format expansion/conversion/crossbar/clamping, FP scale/bias, color keyer, alpha two-bit LUT, pre-dealpha/pre-realpha, pre-CSC matrices, coefficient format, and pre-degamma mode.
- `CNVC_CUR2` cursor block: cursor mode/enable/expansion and cursor colors plus floating-point cursor scale/bias.
- `DSCL2` scaler block: coefficient RAM selection/data, scaler mode/taps/control, two-tap controls, manual replicate, horizontal/vertical scale ratios and init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/counter, DSCL memory power, and OBUF controls.
- Beginning of `CM2`: control, post-CSC, gamut remap, bias, gamcor control/LUT/RAM A setup, and `CM2_CM_GAMCOR_RAMA_REGION_0_1`.

The macros are chip-specific compile-time constants, not a callable C API. They are paired with register offsets from `dcn_3_0_0_offset.h` and expanded by display-core helper macros into register-address, shift, and mask tables.

## Control Flow

There is no runtime control flow in this header chunk. Runtime behavior is created by consumers that include `dcn_3_0_0_sh_mask.h` and use the constants with register-helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated `*_REG_LIST` / `*_MASK_SH_LIST` tables.

The primary flow implied by this chunk is DPP setup:

- `dcn30_resource.c` includes this header, builds `dpp_regs[]`, `tf_shift`, and `tf_mask` via `DPP_REG_LIST_DCN30` and `DPP_REG_LIST_SH_MASK_DCN30`, then hands those tables to DPP construction.
- `dcn30_dpp.h` maps instance-0 field names such as `DSCL0_*`, `CNVC_CFG0_*`, and `CM0_*` into generic DPP shift/mask structures; the same table shape is reused for DPP instances including the `1` and `2` macros visible here.
- DPP implementation code then programs scaler, cursor, converter, color matrix, gamma, blend-gamma, shaper, memory-power, and CRC fields through the generic register helper layer.
- `DC_PERFMON13` constants are available for DC performance-monitor register programming and counter reads, although this chunk itself only defines field positions.

Thus this range is data for later hardware access paths. It does not choose branches, loop, poll, or call into other code by itself.

## State And Data Effects

The macros do not allocate or mutate software state directly. Their effects are indirect and hardware-facing:

- `DSCL1` / `DSCL2` fields control scaler coefficient RAM addressing and tap data, scaler mode, tap counts, 2-tap behavior, scale ratios, filter init fractions/integers, recout and MPC geometry, line-buffer format and partitioning, blanking, overscan, update/autocal state, and scaler/OBUF memory power.
- `CNVC_CFG2` and `CNVC_CUR2` fields affect pixel format conversion, alpha handling, color keying thresholds, pre-dealpha/pre-realpha, pre-CSC matrices, pre-degamma selection, cursor enable/mode/color, and cursor FP scale/bias.
- `CM1` and `CM2` fields affect DPP color management: bypass/update-pending bits, post-CSC matrices, gamut remap matrices, color bias, gamma-correction LUT access, RAM A/B PWL region programming, blend-gamma RAM programming, shaper programming, 3D LUT data/control, dealpha, HDR multiplier, and CM memory power.
- `DPP_TOP2` fields affect DPP clock enable, clock-gating disables, soft reset, host-read control, and CRC capture/control.
- `DC_PERFMON13` fields affect performance counter event selection, run/active state, counted-value controls, stop controls, interrupt bits, and counter value reads.

Correct behavior depends on exact shift/mask pairings. A wrong constant can compile cleanly while changing unrelated hardware bits during read-modify-write operations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h` supplies the register offsets and base-index macros paired with these field definitions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c` includes this header and constructs DCN30 resource tables, including DPP register, shift, and mask tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h` defines `DPP_REG_LIST_DCN30`, `DPP_REG_LIST_SH_MASK_DCN30_COMMON`, and `DPP_REG_LIST_SH_MASK_DCN30_UPDATED`, which consume many of the `CM*`, `CNVC*`, `DSCL*`, and `DPP_TOP*` fields in this chunk through macro expansion.
- DPP implementation files under `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/` provide the runtime programming logic for scaler, converter, cursor, color-management, and transfer-function operations using those tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn30/`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/`, and DMUB DCN30 sources also include this same generated header, though not every include path uses fields from this specific range.
- `reg_helper.h` and the display block headers provide the token-pasting layer that turns symbolic register/field names into these `__SHIFT` and `_MASK` constants.

## Risks And Invariants

- This is generated hardware-definition data. Manual edits are high risk because single-bit drift in either a shift or mask can silently program the wrong register field.
- The chunk boundaries are not semantic boundaries. The first visible line is not the first field of `DSCL1_LB_V_COUNTER`, and the final line is followed by more `CM2_CM_GAMCOR_RAMA_REGION_*` definitions.
- Every field must keep its `_SHIFT` and `_MASK` definitions consistent. For example, `CM*_..._C11_C12` and similar packed matrix registers rely on paired 16-bit low/high masks matching shifts `0x0` and `0x10`.
- Multi-instance blocks must stay instance-aligned. `DSCL1`/`CM1` and `DSCL2`/`CM2` represent replicated DPP hardware instances; consumers often use generic instance-0 field lists and expect same-layout definitions across instances.
- RAM A/RAM B transfer-function register groups use repeated field names and repeated region-pair layouts. Copy or generator mistakes can compile while corrupting LUT region boundaries, slopes, bases, or offsets.
- Several fields represent status/current/pending bits, such as `*_MODE_CURRENT`, `*_UPDATE_PENDING`, memory power state, perf-counter active/state, CRC status, and coefficient RAM select current. Consumers must treat these as status/readback fields where appropriate, not ordinary writable configuration.
- Numeric constants use a trailing `L`. Regeneration or formatting should preserve the integer form expected by Linux display register helpers.

## Unresolved Cross-Chunk References

- `DSCL1_LB_V_COUNTER__V_COUNTER__SHIFT` and the `DSCL1_LB_MEMORY_CTRL` context immediately precede this range, so the complete `DSCL1_LB_V_COUNTER` group requires the previous chunk.
- `CM2_CM_GAMCOR_RAMA_REGION_2_3` and the rest of CM2 gamcor RAM A/B, blend-gamma, shaper, 3D LUT, and later CM2 fields continue after line 19837.
- The full include guard, file provenance, earlier DPP0/DPP1 definitions, and later DPP/CM blocks are outside this slice.
- Register offsets and base indices are not in this header chunk; they must be resolved from `dcn_3_0_0_offset.h`.
- The actual semantics for each numeric enum value, such as scaler modes, pixel formats, gamma modes, gamut modes, perf-counter events, and memory-power states, are not encoded here and must be inferred from hardware documentation or consumer code.
- The generator/source database that produced this header is not visible in the chunk, so correctness can only be cross-checked against sibling ASIC headers and runtime consumers.


### chunk_2edc2e734b93_0009 lines 19838-22344

# Chunk Research: chunk_2edc2e734b93_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 19838-22344

## Scope

This chunk is a slice of the generated DCN 3.0.0 register shift/mask header. It contains comments and preprocessor constants only; there are no functions, types, storage definitions, loops, conditionals, or executable statements.

The visible range contributes 2,114 `#define` lines: 1,058 field `__SHIFT` macros and 1,056 complete field `_MASK` macros. The imbalance is because the chunk ends in the middle of `CM3_CM_GAMCOR_RAMB_REGION_20_21`, after two `__SHIFT` macros and before the remaining shifts and masks for that register.

## APIs And Data Defined

The exported API surface is a generated macro catalog for MMIO register bitfields. Each complete field normally has:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing/extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field, usually a 32-bit hex literal with an `L` suffix.

Major macro groups visible in this chunk:

- Tail of the `CM2` color-management block: `CM2_CM_GAMCOR_RAMA_REGION_2_3` through `CM2_CM_GAMCOR_RAMB_REGION_32_33`, blend gamma (`CM2_CM_BLNDGAM_*`) controls/LUTs/RAM A/B programming, HDR multiplier, memory power controls/status, dealpha/coefficient format, shaper controls/LUT/RAM A/B programming, 3D LUT mode/index/data/read-write/output normalization/output offsets, and CM2 test/debug index/data fields.
- `DC_PERFMON14_*`: performance counter controls, counter-state select/enables, perfmon controls, interrupt/mask/status fields, and low/high/value fields for the DPP2 performance monitor address block.
- `DPP_TOP3_*`: DPP3 clock/gating/test controls, soft reset fields, CRC values/control fields, and host-read control.
- `CNVC_CFG3_*`: surface pixel format, format-control fields, floating-point conversion bias/scale, color-keyer control and component values, alpha 2-bit LUT, pre-dealpha, pre-CSC mode/matrix coefficients including B coefficients, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR3_*`: cursor0 enable/mode, 2x magnification, pitch, line-per-chunk, color values, and cursor FP scale/bias.
- `DSCL3_*`: scaler coefficient RAM tap select/data, mode, tap control, 2-tap/manual replicate controls, horizontal/vertical filter ratios and init values for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory/status, DSCL memory power control/status, and output-buffer control/memory power.
- Start of the `CM3` color-management block: CM3 control, post-CSC matrices, gamut-remap matrices, bias fields, gamma-correction control/LUT/RAM A programming, and gamma-correction RAM B programming through the first two fields of `CM3_CM_GAMCOR_RAMB_REGION_20_21`.

The chunk includes address-block comments for `dce_dc_dpp2_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`, `dce_dc_dpp3_dispdec_dpp_top_dispdec`, `dce_dc_dpp3_dispdec_cnvc_cfg_dispdec`, `dce_dc_dpp3_dispdec_cnvc_cur_dispdec`, `dce_dc_dpp3_dispdec_dscl_dispdec`, and `dce_dc_dpp3_dispdec_cm_dispdec`.

## Control Flow

There is no local control flow. Runtime behavior appears only in downstream code that includes this header and uses these constants to compose, mask, or decode MMIO register values.

Typical consuming paths combine these field macros with register offsets from the matching DCN 3.0.0 offset header, then issue register reads/writes through AMDGPU display register helpers. Control flow for color programming, LUT loading, scaler setup, cursor setup, memory power transitions, CRC/debug handling, and performance counter configuration lives outside this generated header.

## State And Data Effects

The macros are compile-time constants and do not allocate memory or mutate software state. Their practical state effect is indirect: any caller that writes hardware registers using these constants can change display pipeline state.

Hardware state represented by this range includes:

- Color pipeline state for DPP2/CM2 and DPP3/CM3: gamma correction, blend gamma, shaper, post-CSC, gamut remap, 3D LUT, bias/dealpha/re-alpha, and LUT RAM addressing/data/control.
- Scaler and line-buffer state for `DSCL3`: taps, ratios, init phases, overscan, recout/MPC geometry, black color, line-buffer data format, memory power, and output-buffer power/control.
- Cursor and converter state for DPP3: cursor format/color/FP scale/bias, surface format, color keying, FP conversion, pre-CSC, and alpha LUT fields.
- Diagnostics and measurement state: DPP3 CRC controls/values, CM2 test/debug registers, and `DC_PERFMON14` counter selection/state/value/interrupt fields.
- Memory power and clock/reset state for CM2, DSCL3, OBUF, and DPP_TOP3.

Correctness depends on every shift and mask matching the DCN 3.0.0 hardware specification and the matching register offsets.

## Dependencies

- This file is protected by the DCN 3.0.0 sh/mask include guard declared earlier in the same header.
- These macros are coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, which supplies matching `mm...` register offsets and base-index constants for names such as `CM2_CM_BLNDGAM_CONTROL`, `DC_PERFMON14_PERFCOUNTER_CNTL`, `DPP_TOP3_DPP_CONTROL`, `DSCL3_DSCL_MEM_PWR_CTRL`, and `CM3_CM_GAMCOR_CONTROL`.
- Downstream AMD display code normally consumes generated offset and mask headers through register-list macros and helper layers rather than manually spelling every macro at each call site.
- The repeated naming pattern is shared with neighboring generated ASIC headers under `include/asic_reg/dcn/`; cross-generation code can look mechanically similar while still depending on generation-specific bit positions.

## Risks And Invariants

- The line range is not a complete semantic unit. It starts cleanly at `CM2_CM_GAMCOR_RAMA_REGION_2_3`, but the immediately previous register `CM2_CM_GAMCOR_RAMA_REGION_0_1` is outside the chunk. It ends mid-register at `CM3_CM_GAMCOR_RAMB_REGION_20_21`, with the remaining fields and masks on lines 22345-22350.
- Shift/mask pair consistency is the primary invariant. A wrong shift or mask silently corrupts bitfield packing/extraction and may program unrelated hardware bits.
- Instance numbering matters. This range mixes `CM2`, `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` blocks; a copied field from another instance or ASIC generation can target the wrong display pipeline component.
- LUT/RAM programming fields are order-sensitive in consumers. Index/data/control macros do not encode required sequencing, busy/ack behavior, or access type.
- Status, interrupt, reset, clock-gating, and memory-power fields are hardware-sensitive. Incorrect masks can cause missed interrupts, stuck power transitions, failed LUT programming, display corruption, or diagnostics reporting the wrong state.
- The constants look generated. Manual edits are high risk unless regenerated from the authoritative register database and checked against matching offset/default headers.

## Unresolved Cross-Chunk References

- `CM2_CM_GAMCOR_RAMA_REGION_0_1` appears immediately before this chunk and is needed for the complete CM2 gamma-correction RAM A region table.
- The rest of `CM3_CM_GAMCOR_RAMB_REGION_20_21` and later `CM3_CM_GAMCOR_RAMB_REGION_*` entries continue after this range.
- The complete file-level include guard, copyright, earlier DCN blocks, later DCN blocks, and final `#endif` are outside the requested slice.
- The authoritative hardware register database or generator that produced these masks is not visible in this chunk.
- Consumer code that maps these constants into real register reads/writes is outside the requested line range; full behavioral validation requires the relevant display code and `dcn_3_0_0_offset.h`.


### chunk_d5c4b8c54d38_0010 lines 22345-24850

# Chunk Research: chunk_d5c4b8c54d38_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 22345-24850

## Scope

This chunk is a generated-style AMD DCN 3.0 register shift/mask header segment. It contains only C preprocessor constants for packed hardware register fields: no functions, structs, variables, executable statements, loops, branches, includes, or local preprocessor conditionals.

The range starts inside the `CM3_CM_GAMCOR_RAMB_REGION_20_21` register field group and ends inside the `CM4_CM_BLNDGAM_RAMA_REGION_32_33` register field group. It contains 2,114 visible `#define` lines and 385 register/address-block comments.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helper code:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and masks for 32-bit DPP/DCN hardware registers. The companion register offsets and indices are not defined in this file; they are expected in the matching DCN 3.0 offset headers and consumed through AMDGPU register access macros such as `REG_SET_FIELD`-style helpers.

Major visible groups:

- Tail of DPP3 color management (`CM3_*`): gamma-correction RAM B region definitions, blend gamma control/LUT/RAM A/RAM B definitions, HDR multiplier, color-management memory power controls/status, dealpha and coefficient format controls, shaper controls/LUT/RAM A/RAM B definitions, 3D LUT controls/data/output normalization and offsets, and CM test debug index/data.
- DPP3 performance monitor address block `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON15_*` counter control, state, monitor control, current-value, high, and low masks.
- DPP4 top address block `dce_dc_dpp4_dispdec_dpp_top_dispdec`: `DPP_TOP4_*` clock/gating control, soft reset, CRC value/control, and host-read throttling fields.
- DPP4 CNVC config address block `dce_dc_dpp4_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG4_*` surface pixel format, format conversion, FP bias/scale, color keying, alpha 2-bit LUT, pre-dealpha, pre-CSC matrices including alternate `B` coefficients, coefficient format, pre-degamma, and pre-realpha.
- DPP4 cursor address block `dce_dc_dpp4_dispdec_cnvc_cur_dispdec`: `CNVC_CUR4_CURSOR0_*` enable/mode/update, two cursor colors, and FP scale/bias fields.
- DPP4 scaler address block `dce_dc_dpp4_dispdec_dscl_dispdec`: `DSCL4_*` coefficient RAM selection/data, scaler mode/taps, scale ratios and filter init values, black color, update/autocal, overscan, blanking, recout/MPC sizing, line-buffer format/memory/vcounter, DSCL/OBUF memory power control and status.
- DPP4 color management address block `dce_dc_dpp4_dispdec_cm_dispdec`: beginning of `CM4_*` CM control, post-CSC matrices, gamut remap matrices, bias, gamma-correction control/LUT/RAM A/RAM B, and blend-gamma control/LUT/RAM A definitions.

## Control Flow

There is no local software control flow. Runtime control flow appears only in code that includes this header and uses the macros while programming display pipeline registers.

The implied consumer flow is:

1. Select a DPP instance/register from the matching offset header.
2. Use a `__SHIFT` and `_MASK` pair from this file to compose or extract a field value.
3. Read/modify/write or read a 32-bit register through AMDGPU display register helpers.
4. Follow hardware-specific sequencing outside this file for LUT programming, memory power transitions, scaler updates, CRC/perfmon capture, or color-pipeline enablement.

The repeated RAM region groups encode table layout rather than loops. For example, `*_REGION_0_1` through `*_REGION_32_33` pack two PWL regions per register, usually with region N at low bits and region N+1 at high bits.

## State And Data Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with constants.

When used by driver code, the fields represent hardware state including:

- Color pipeline modes and current-mode status for gamma correction, blend gamma, shaper, post-CSC, gamut remap, pre-CSC, pre-degamma, and pre/re-alpha controls.
- LUT index/data/control state for gamma correction, blend gamma, shaper, and 3D LUT programming.
- PWL RAM A/B start, slope, base, end, offset, LUT offset, and segment-count fields for color curves.
- Memory power request/status fields for CM, DSCL, and OBUF memories.
- DPP clock gating, dynamic gating, soft reset, CRC capture, host read-rate control, and perfmon counters.
- CNVC format conversion, color keying, alpha LUT, cursor controls, and scaler ratios/filter initialization.

Many fields share a 32-bit register with unrelated fields, so consumers must preserve untouched bits during read-modify-write operations. Full-width masks such as `0xFFFFFFFFL` appear for data/counter fields; high-bit masks such as `0x80000000L` rely on unsigned 32-bit hardware semantics even though the literals use the C `L` suffix.

## Dependencies

This header depends on the matching DCN 3.0 register offset/address headers for actual register addresses and on AMDGPU/DC display helper macros for field insertion and extraction.

Runtime consumers are expected in AMDGPU DCN/DPP code paths that program:

- DPP color management and transfer functions.
- Shaper, gamut, CSC, gamma, blend-gamma, and 3D LUT state.
- CNVC input formatting, cursor color/format conversion, and alpha behavior.
- DSCL scaling, line-buffer, overscan, and memory-power behavior.
- DPP CRC and perfmon capture.

The hardware specification or generated register database remains the source of truth for reset values, legal enum values, access permissions, write-one-to-clear behavior, polling requirements, and ordering constraints. None of those semantics are encoded by these mask/shift definitions.

## Risks And Invariants

- Boundary incompleteness: line 22345 starts after the first two shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_20_21`; line 24850 ends before the mask definitions for `CM4_CM_BLNDGAM_RAMA_REGION_32_33`.
- Generated-header fragility: an incorrect mask or shift still compiles but can silently program the wrong hardware bits.
- Shift/mask pairing is mandatory. Similarly named `CM3` and `CM4` macros, or `GAMCOR`, `BLNDGAM`, and `SHAPER` RAM A/B macros, are easy to mix up.
- Repeated RAM region definitions are positional and patterned. For paired region registers, offsets and segment counts follow a consistent bit layout: low region fields at shifts `0x0` and `0xc`, high region fields at `0x10` and `0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Current/status fields and request/control fields often live in the same generated namespace but may have different access behavior in hardware. The header does not distinguish read-only, write-only, sticky, or write-one-to-clear bits.
- `CM3` and `CM4` blocks appear to mirror DPP instance patterns. Mechanical edits should preserve instance numbering and register family alignment unless checked against the register database.
- Some visible groups are only partial logical subsystems. For example, DPP4 blend-gamma RAM B starts after this chunk, while earlier DPP4 CM setup starts within the chunk.

## Unresolved Cross-Chunk References

- The beginning of `CM3_CM_GAMCOR_RAMB_REGION_20_21` is before this chunk.
- The rest of `CM4_CM_BLNDGAM_RAMA_REGION_32_33` and subsequent `CM4_CM_BLNDGAM_RAMB_*` definitions are after this chunk.
- The matching offset definitions for all visible registers are outside this source range.
- Consumer code that interprets enum values, sequences LUT updates, polls update-pending/current fields, handles memory power state, and programs perfmon/CRC is outside this chunk.
- The generator or hardware register database used to produce these masks is not visible here.


### chunk_cdf89e707c45_0011 lines 24851-27365

# Chunk Research: chunk_cdf89e707c45_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 24851-27365

## Scope

This chunk is a generated-style slice of the DCN 3.0.0 register shift/mask header. It defines preprocessor constants for bit positions and masks in AMD display pipeline registers. There are no functions, types, storage objects, inline helpers, conditionals, or executable statements in this range.

The range contains 2,112 `#define` lines. It starts with the final four mask macros for `CM4_CM_BLNDGAM_RAMA_REGION_32_33`, then completes large portions of the DPP4 color-management block, the DPP4 performance-monitor block, and the beginning/middle of DPP5 DPP top, converter, cursor, scaler, output-buffer, and color-management blocks. The chunk ends at the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`; that register's field macros are outside the requested range.

## APIs And Data Defined

The exported API is a set of global C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK`: already-shifted bit mask for that field.

Major visible register families:

- `CM4_CM_BLNDGAM_*`: completion of DPP4 blend-gamma RAM A region masks and the full RAM B programming surface. RAM B includes per-channel start, start-segment, start-slope, start-base, end-base, end, end-slope, offset, and 34 piecewise-linear region descriptors. Region descriptor registers pack two regions per register, with 9-bit LUT offsets at bits 0 and 16 and 3-bit segment counts at bits 12 and 28.
- `CM4_CM_HDR_MULT_COEF`, `CM4_CM_MEM_PWR_CTRL`, `CM4_CM_MEM_PWR_STATUS`, `CM4_CM_DEALPHA`, `CM4_CM_COEF_FORMAT`, and `CM4_CM_SHAPER_*`: DPP4 color-management scalar controls, memory power controls/status, dealpha enable/alpha-blend mode, coefficient format selectors, shaper LUT mode/current state, shaper offsets/scales, shaper LUT index/data/write selection, and complete shaper RAM A/RAM B region descriptors.
- `CM4_CM_MEM_PWR_CTRL2`, `CM4_CM_MEM_PWR_STATUS2`, and `CM4_CM_3DLUT_*`: DPP4 shaper and HDR 3D LUT memory power controls/status, 3D LUT mode/size/current mode, 11-bit LUT index, 16-bit-pair data register, 30-bit data register, RAM select/write/read controls, output normalization, per-channel output offset/scale, and CM test-debug index/data.
- `DC_PERFMON16_*`: DPP4 display performance monitor register fields for counter event selection, counted-value selection, increment mode, hardware run/stop controls, counter state readout for counters 0-7, perfmon state/report count, count-off interrupt control/status/ack, run-enable start/stop selectors, counter interrupt status/ack bits, high/low counter values, and read selection.
- `DPP_TOP5_*`: DPP5 top-level DPP clock-enable and clock-gating fields, soft reset controls for CNVC/DSCL/CM/OBUF, CRC value and CRC control fields, and host-read rate control.
- `CNVC_CFG5_*` and `CNVC_CUR5_*`: DPP5 converter surface pixel format, alpha-plane enable, format expansion/conversion/bypass/clamp/crossbar fields, floating-point bias/scale fields, color keyer controls and ranges, 2-bit alpha LUT entries, pre-dealpha/pre-realpha controls, pre-CSC mode and matrix coefficients for active and B coefficient banks, coefficient format, pre-degamma mode/select, and cursor-0 control/color/FP scale-bias fields.
- `DSCL5_*`: DPP5 scaler coefficient RAM tap selection/data, scaler mode and coefficient-bank selectors, tap counts, 2-tap sharpness controls, manual replication factors, horizontal/vertical luma and chroma scale ratios/init phases, black color, update pending, autocal mode/pipe fields, extended overscan, OTG blanking, recout and MPC sizes, line-buffer format/configuration/counters, DSCL/LB memory power controls/status, OBUF control, and OBUF memory power fields.
- `CM5_CM_*`: DPP5 color-management control, post-CSC and gamut-remap modes/current modes, active and B-bank matrix coefficients, bias fields, gamma-correction and blend-gamma controls/LUT accessors, full gamma-correction RAM A/RAM B region programming, blend-gamma RAM A/RAM B region programming, HDR multiplier, memory power control/status, dealpha, coefficient format, shaper scalar/LUT controls, and the start of shaper RAM A endpoint programming.

Common field-width patterns in this chunk include 16-bit matrix/coordinate pairs packed at bits 0 and 16, 18- or 19-bit color/PWL values masked by `0x0003FFFFL` or `0x0007FFFFL`, 24-bit LUT data masked by `0x00FFFFFFL`, full 32-bit debug/low-value fields masked by `0xFFFFFFFFL`, and repeated two-bit memory-power state/force fields.

## Control Flow

There is no runtime control flow. This header slice is declarative register metadata only.

The only ordering is the generated hardware-block order:

1. Finish an already-open DPP4 blend-gamma RAM A region register.
2. Define DPP4 blend-gamma RAM B, HDR/dealpha/shaper, shaper RAM A/B, memory-power, 3D LUT, and debug masks.
3. Define DPP4 `DC_PERFMON16` masks.
4. Begin DPP5 blocks in address-block order: DPP top, CNVC config, CNVC cursor, DSCL, and CM.
5. Stop at the first comment for the next DPP5 shaper RAM A register.

Runtime sequencing is supplied by AMD display code that includes this header, selects a DPP instance, and writes hardware through register-access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write memory-mapped I/O, allocate memory, mutate driver state, take locks, or emit code.

The constants indirectly affect hardware state when consumers use them to compose register values. The affected hardware surfaces include color-management LUTs and piecewise-linear region tables, gamma-correction and blend-gamma selection, shaper and 3D LUT programming, DPP memory power gating, DPP performance counters and interrupts, DPP5 clock/reset/CRC controls, format conversion and cursor handling, scaler coefficients/geometry/line-buffer state, output-buffer state, and post-CSC/gamut-remap matrices.

## Dependencies

Visible and inferred dependencies:

- The matching DCN 3.0.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, supplies register addresses for the register names whose fields are defined here.
- AMDGPU DC display code includes these macros through DCN 3.0 register headers and uses the local `REG_SET`, `REG_UPDATE`, `REG_GET`, and related register helper patterns to combine offsets with field masks/shifts.
- DPP instance tables and register structs outside this header map logical blocks such as DPP4/DPP5, CNVC, DSCL, CM, and PERFMON to the corresponding macro names.
- The chunk depends on generated ASIC register metadata. The source itself does not document semantic enumerations for each mode value, write-one-to-clear behavior, reset values, or reserved-bit requirements.
- Consumers must keep these field definitions synchronized with hardware sequencing code for color management, cursor, scaler, memory power, CRC, and performance monitor programming.

## Risks And Invariants

- Boundary risk: lines 24851-24854 are only the mask half of `CM4_CM_BLNDGAM_RAMA_REGION_32_33`; the matching comment and `__SHIFT` macros for regions 32 and 33 are before this chunk.
- Boundary risk: line 27365 is only the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`; all `CM5_CM_SHAPER_RAMA_END_CNTL_R__*` field macros are after this chunk.
- The header relies on exact name matching between offset macros and shift/mask macros. A correct mask paired with the wrong offset macro would still program the wrong hardware register.
- Many blocks are generated by copy-like repetition across color channels, RAM A/RAM B banks, region pairs, and DPP instances. Single-character mistakes in channel, bank, region number, or instance prefix can compile cleanly while targeting the wrong field.
- Region descriptor registers use packed fields with unused gaps: LUT offset masks use bits 0-8 and 16-24, while segment-count masks use bits 12-14 and 28-30. Consumers must not assume dense packing.
- Several controls expose current-state/readback fields next to requested-mode fields, such as post-CSC, gamut-remap, gamma-correction, blend-gamma, shaper, scaler coefficient RAM select, and update-pending bits. Driver code must treat status/current fields differently from writable request fields.
- Memory power fields use small multi-bit force/state encodings and separate disable bits. Incorrect masks can leave LUT, line-buffer, OBUF, shaper, gamma, blend-gamma, or HDR 3D LUT memories powered unexpectedly or inaccessible.
- Performance monitor fields include interrupt status and ack bits. Misusing status/ack masks can lose counter interrupts or leave interrupt status asserted.
- Full-width masks such as `0xFFFFFFFFL` and high-half masks such as `0xFFFF0000L` require callers to use the intended helper widths and value masking; unmasked values can overwrite adjacent packed fields.
- Macro namespace is global after inclusion. Mixing incompatible ASIC-family generated headers in one translation unit risks duplicate macro definitions or silently wrong field layouts.

## Unresolved Cross-Chunk References

- The start of `CM4_CM_BLNDGAM_RAMA_REGION_32_33`, including its comment and `__SHIFT` macros, is before line 24851.
- Earlier DPP4 color-management registers, including most of blend-gamma RAM A and preceding CM4 CM controls, are outside this chunk.
- The field definitions for `CM5_CM_SHAPER_RAMA_END_CNTL_R` and the remaining DPP5 shaper RAM A/B region descriptors continue after line 27365.
- Later DPP5 CM registers, later DPP instances, later address blocks, the file-level include guard, and the final `#endif` are outside this range.
- The numeric meaning of mode/select fields, legal programming order for LUT and RAM writes, polling requirements for update-pending/current fields, and reset/default values are not encoded in this macro slice and must be resolved from consumer code or hardware documentation.


### chunk_f1b7322bed37_0012 lines 27366-29920

# Chunk Research: chunk_f1b7322bed37_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 27366-29920

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It contains only preprocessor `#define` constants plus generated register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in this range.

The slice starts inside the `CM5_CM_SHAPER_RAMA_END_CNTL_R` register definition, continues through CM5 shaper RAM/LUT fields, DPP5/OPP performance monitor blocks, six repeated OPP formatter/display-pattern/OPP-buffer/CRC instances, OPP top and DSC remap forwarding blocks, then ODM0-ODM5 OPTC input blocks. It ends at `ODM5_OPTC_MEMORY_CONFIG`, before the `ODM5_OPTC_INPUT_SPARE_REGISTER` definitions and before the next OTG0 address block.

The requested range contains 2,124 macro definitions: 1,062 `__SHIFT` constants and 1,062 `_MASK` constants.

## APIs And Exports

The public API surface is global C preprocessor symbols describing hardware register bit positions and masks. The generated naming convention is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros have no type checking, linkage, storage, or namespace isolation beyond preprocessor naming. They are intended to be consumed with the paired DCN 3.0.0 register address header and AMD display register-access helpers that pack and unpack MMIO fields.

Major exported macro families in this chunk are:

- `CM5_CM_SHAPER_RAMA_*`, `CM5_CM_SHAPER_RAMB_*`, `CM5_CM_MEM_PWR_*`, `CM5_CM_3DLUT_*`, and `CM5_CM_TEST_DEBUG_*`.
- `DC_PERFMON17_*` for DPP5 performance monitoring and `DC_PERFMON18_*` for OPP performance monitoring.
- `FMT0_*` through `FMT5_*`, `DPG0_*` through `DPG5_*`, `OPPBUF0_*` through `OPPBUF5_*`, `OPP_PIPE0_*` through `OPP_PIPE5_*`, and `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC5_*`.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL`.
- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM5_DSCRM_DSC_FORWARD_CONFIG`.
- `ODM0_OPTC_*` through the in-range part of `ODM5_OPTC_*`.

## Register Groups

The CM5 color-management section covers:

- The tail of `CM5_CM_SHAPER_RAMA_END_CNTL_R`, defining red-channel end and end-base fields for shaper RAM A.
- `CM5_CM_SHAPER_RAMA_REGION_0_1` through `CM5_CM_SHAPER_RAMA_REGION_32_33`, each pairing two exponential-region LUT offsets with segment counts.
- `CM5_CM_SHAPER_RAMB_START_CNTL_*` and `CM5_CM_SHAPER_RAMB_END_CNTL_*` for blue, green, and red channel start/end metadata.
- `CM5_CM_SHAPER_RAMB_REGION_0_1` through `CM5_CM_SHAPER_RAMB_REGION_32_33`, mirroring the RAM A paired-region layout for shaper RAM B.
- `CM5_CM_MEM_PWR_CTRL2` and `CM5_CM_MEM_PWR_STATUS2`, covering shaper and HDR 3D LUT memory power force/disable/state fields.
- `CM5_CM_3DLUT_MODE`, index/data registers, 30-bit data access, read/write control, output normalization, per-channel output offset/scale, and CM test debug index/data fields.

`DC_PERFMON17` and `DC_PERFMON18` define the same performance-monitor register layout for different display blocks. The fields cover event selection, counted-value selection, increment/run/restart/interrupt controls, eight counter state slots, performance monitor state/repeat count, counter-off interrupt control/status/ack, run-enable start/stop selection, high/low counter value pieces, and per-counter interrupt status/ack bits.

Each OPP instance from 0 through 5 repeats a formatter, display pattern generator, OPP buffer, pipe control, and pipe CRC layout:

- `FMTn` registers define clamp lower/upper values for R/G/B, dynamic expansion enable/mode, pixel encoding/subsampling controls, double-buffer pending status, truncation and spatial/temporal dithering controls, random seeds and offsets, clamp color format, side-by-side stereo active width, 4:2:0 map memory power controls, and 4:2:2 edge-pixel control.
- `DPGn` registers define display pattern generator enable/mode/dynamic range/bit depth/resolution fields, ramp offsets/increments, active dimensions, two color values per component, segment offsets, and double-buffer pending status.
- `OPPBUFn` registers define active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending status, 3D vertical active spacing, dummy data, and padded-pixel count.
- `OPP_PIPEn` registers define clock enable/status and digital bypass.
- `OPP_PIPE_CRCn` registers define CRC enable/continuous/stereo/interlace/pixel-source controls, one-shot pending status, CRC mask, and CRC result fields.

The OPP top section defines shared output-pixel-processor clock controls, ABM clock status bits for ABM0-ABM5, test clock selection, and ABM backlight PWM source selection.

The DSCRM0-DSCRM5 sections define DSC forward/remap configuration for each instance, including forward enable, OPP pipe source selection, double-buffer pending status, and forward-enable status.

The ODM0-ODM5 OPTC input sections define repeated output data merger input controls:

- Global input soft reset, underflow interrupt enable/type/status/clear/current, underflow occurred status, and double-buffer pending.
- Data source selection for input/output segment count and source selection for segments 0-3.
- Data format and DSC mode selection.
- DSC bytes-per-pixel, segment width, DSC slice width, input clock gate/enable/on status, memory selection, and spare register fields where included.
- ODM5 is incomplete in this chunk: it includes through `ODM5_OPTC_MEMORY_CONFIG` only.

## Control Flow

There is no local control flow in this header slice. Runtime behavior is supplied by driver code that uses these constants when reading or writing MMIO registers:

1. A consumer selects an MMIO register address from the companion address header.
2. The corresponding `__SHIFT` and `_MASK` macros identify the field within that register.
3. Register accessor helpers mask and shift values into writes, or mask and shift register reads back into field values.
4. Hardware state changes, status polling, interrupt acknowledgement, double-buffer synchronization, or counter sampling happen in the consuming driver logic.

The most visible downstream flows implied by the field names are color pipeline LUT programming, shaper region programming, formatter clamp/dither configuration, display pattern generation, OPP buffer setup, pipe clock/bypass control, CRC capture, DSC forwarding, ODM segment routing, OPTC input underflow handling, and display performance counter programming.

## State

This chunk stores no software state. It describes hardware-backed state in DCN MMIO registers.

Important state categories represented by the macros include:

- Color-management programming state: shaper RAM A/B exponential region boundaries, LUT offsets, segment counts, 3D LUT mode/size/current mode, LUT index/data ports, output normalization, and per-channel offset/scale.
- Power and clock state: CM shaper/HDR LUT memory power controls and status, FMT 4:2:0 memory low-power state, OPP top clock gating/status, OPP pipe clock enable/on, and ODM input clock gate/enable/on.
- Double-buffer and pending state: FMT, DPG, OPPBUF, DSCRM, and ODM fields expose pending status for hardware-latched updates.
- Interrupt/status state: performance counter interrupt status/ack bits and ODM underflow interrupt/status/clear/current bits.
- Pixel-processing configuration: clamp ranges, dynamic expansion, pixel encoding, subsampling, truncation, dithering, random seeds, stereo width, pattern dimensions/colors, buffer segmentation, and CRC control/results.
- Routing and merger state: DSC forward source selection, ODM input/output segment counts, segment source selection, data format, DSC mode, slice width, and memory selection.

## Dependencies

Direct dependencies are the companion DCN 3.0.0 register address definitions and the AMD display register accessor framework. This file by itself only provides bit layout; it does not identify MMIO offsets or perform accesses.

Likely consuming code is elsewhere under AMD display DCN/DCE modules, especially color-management, OPP, ODM/OPTC, CRC, performance monitor, and register-table code that builds field descriptors from these generated names. Hardware dependency is DCN 3.0.0 register-layout compatibility; these masks and shifts are not generally portable to other ASIC generations unless the generated headers intentionally match.

The chunk also depends on generator consistency across repeated instances. `FMT0`-`FMT5`, `DPG0`-`DPG5`, `OPPBUF0`-`OPPBUF5`, `OPP_PIPE0`-`OPP_PIPE5`, `OPP_PIPE_CRC0`-`OPP_PIPE_CRC5`, `DSCRM0`-`DSCRM5`, and `ODM0`-`ODM5` are intended to expose parallel field layouts with instance-specific prefixes.

## Risks

- **Generated-header correctness:** A wrong shift or mask silently corrupts MMIO bit operations and can cause incorrect color transforms, bad dithering/clamping, broken ODM routing, missed underflow handling, incorrect CRC results, or misleading performance counters.
- **Boundary incompleteness:** The line range begins after the `CM5_CM_SHAPER_RAMA_END_CNTL_R` comment and after RAMA B/G end-control fields, so the full shaper RAMA start/end sequence is split with the previous chunk. The line range also ends before `ODM5_OPTC_INPUT_SPARE_REGISTER`, so the ODM5 block is split with the next chunk.
- **Repeated-instance drift:** Most OPP and ODM blocks repeat layouts across six instances. A single divergent macro in one instance would be easy to overlook during manual review and could break only one pipe.
- **Status versus control ambiguity:** Macro names do not encode read-only, write-one-to-clear, sticky, self-clearing, or double-buffer semantics. Consumers must follow hardware documentation and existing driver sequencing for fields such as underflow clear, interrupt ack, pending bits, current status bits, and clock-on status.
- **Alias-like names:** Some field names contain `MASK` as part of the field name, such as `CM_3DLUT_WRITE_EN_MASK` and `PERFCOUNTER_OFF_MASK`; their exported mask macros therefore end in `_MASK_MASK`. Generic tooling must distinguish generated field names from the mask suffix.
- **Signed literal hazards:** Masks use `L` suffixes, including high-bit or full-width masks such as `0x80000000L`, `0xC0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should use unsigned 32-bit register types and avoid signed-long assumptions.
- **Macro namespace collisions:** All exports are unscoped preprocessor names. Including multiple ASIC-generation shift/mask headers with overlapping names in one translation unit can create conflicts or accidental reuse if include boundaries are not controlled.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for `CM5_CM_SHAPER_RAMA_START_CNTL_B/G/R`, `CM5_CM_SHAPER_RAMA_END_CNTL_B/G`, and the comment for `CM5_CM_SHAPER_RAMA_END_CNTL_R`.
- The following chunk is needed for `ODM5_OPTC_INPUT_SPARE_REGISTER`, the `dce_dc_optc_otg0_dispdec` address block, and the remaining OPTC timing definitions.
- The companion DCN 3.0.0 address header is required to map these field masks to actual MMIO offsets.
- The generated source database or script that produced this header is not visible in the chunk, so hardware access permissions, reset values, volatility, and write-clear semantics must be resolved from other generated artifacts or hardware documentation.
- Actual behavior for CM LUT programming, formatter configuration, OPP CRC capture, performance monitor sampling, DSC forwarding, ODM setup, and underflow recovery is implemented outside this header.


### chunk_1d9e9da9fbec_0013 lines 29921-32388

# Chunk Research: chunk_1d9e9da9fbec_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 29921-32388

## Scope

This chunk is a generated DCN 3.0.0 AMD display ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for hardware MMIO register fields. There are no functions, structs, inline helpers, executable statements, branches, loops, locks, allocations, or direct register accesses in this range.

The range starts with the complete `ODM5_OPTC_INPUT_SPARE_REGISTER` field pair, then enters `addressBlock: dce_dc_optc_otg0_dispdec`. It fully covers the repeated OTG timing-generator field layouts for `OTG0` and `OTG1`, covers most of `OTG2`, and stops at the first field of `OTG2_OTG_PIPE_UPDATE_STATUS`. The following `OTG3` block starts after this chunk and is outside the requested range.

The visible API surface is a large macro namespace consumed by AMDGPU Display Core register-access code together with companion offset/base-index headers. In this slice there are 2,141 `#define` lines: 1,071 shift macros and 1,070 mask macros. The one unpaired visible shift is caused by the chunk ending in the middle of `OTG2_OTG_PIPE_UPDATE_STATUS`.

## Exported APIs and Macro Families

- `ODM5_OPTC_INPUT_SPARE_REGISTER__OPTC_INPUT_SPARE_REG_{SHIFT,MASK}` exposes the final spare register field for ODM/OPTC input instance 5. Its companion address block and most ODM5 fields are in the preceding chunk.
- `OTG0_*` and `OTG1_*` are complete timing-generator macro families for the first two display timing instances. They include matching `__SHIFT` and `_MASK` constants for each visible field.
- `OTG2_*` repeats the same timing-generator family through `OTG2_OTG_DSC_START_POSITION`, then begins `OTG2_OTG_PIPE_UPDATE_STATUS` with only `OTG_FLIP_PENDING__SHIFT` visible before the chunk boundary.

The complete `OTG0` and `OTG1` sets cover these register groups:

- Core timing: `OTG_H_TOTAL`, horizontal blank start/end, horizontal sync A start/end/polarity/composite/cutoff, horizontal timing divide mode, vertical total/min/max/mid, vertical total control, vertical blank start/end, vertical sync A start/end/polarity/mode, and nominal vsync/v-total interrupt status.
- Trigger and count controls: trigger A/B source selection, pipe select, polarity, resync bypass, edge detection, frequency, delay, occurrence/clear, manual trigger, force-count-now mode/check/source/status/clear, flow-control source/polarity/granularity/status, count control/reset, and manual force-vsync-next-line.
- Generator enable and status: `OTG_CONTROL`, `OTG_MASTER_EN`, `OTG_STATUS`, scan position, nominal vertical position, frame count, vertical-field count, horizontal/vertical count readback, interlace enable/status, and pixel data readback.
- Stereo and 3D: stereo force next eye, stereo status, stereo control, vertical sync control, 3D structure control, frame-packing line count, stereo polarity, field/eye status, and stereo-mode/source selections.
- Snapshot and interrupts: snapshot status/control/position/frame, interrupt control, vertical interrupt 0/1/2 position and controls, vstartup/vupdate/vready parameters, and global sync status/event/clear/status bits.
- Update locking and double buffering: update lock, double-buffer control, master update mode, master update lock, global control 0-4, vupdate keepout, GSL control/windowing, manual trigger/flow control, and pipe update status fields.
- Color and CRC: blank data color and extended color components, CRC control, CRC control 2, CRC0/CRC1 windows and data readback, CRC2/CRC3 data readback, CRC signal mask controls, static-screen control, and blank/static/CRC status fields.
- Clock, DRR, DSC, and spare state: clock control, dynamic refresh rate timing interrupt status, v-total reach range, v-total change limit, DRR trigger window/control, M constant DTO phase/modulo, request control, DSC start position, pipe update status, and spare register.

The `OTG2` set is structurally the same as `OTG0` and `OTG1` up to the chunk boundary. Visible `OTG2` groups include timing, trigger, flow, stereo, interlace, status/readback, snapshot, interrupt, update-lock, color, CRC, static-screen, GSL/global sync, DRR, DTO, request control, and DSC start position fields. Its pipe-update status register is incomplete in this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The control flow is implicit in how driver code elsewhere composes register values from these bit definitions:

- Timing programming uses horizontal and vertical total/blank/sync fields, then status fields report current scan position and counters.
- Dynamic refresh rate programming uses `OTG_V_TOTAL_MIN`, `OTG_V_TOTAL_MAX`, `OTG_V_TOTAL_MID`, `OTG_V_TOTAL_CONTROL`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_V_TOTAL_CHANGE`, `OTG_DRR_TRIGGER_WINDOW`, and `OTG_DRR_CONTROL`.
- Interrupt handling uses status, clear, mask, ack, and type fields such as v-total event status, nominal vsync clear, vertical interrupt controls, global sync status, and DRR timing interrupt status. The header exposes bit layout only; write-one-to-clear or ack sequencing must be supplied by hardware docs and driver code.
- Update synchronization uses update locks, double-buffer controls, master update modes, global control registers, GSL windows, vupdate keepout, and pipe-update pending/status fields. The names imply that callers lock or stage updates before changing timing-sensitive registers.
- CRC capture uses `OTG_CRC_CNTL`, `OTG_CRC_CNTL2`, CRC window controls, CRC data readback, and CRC signal masks. The likely flow is configure source/window/mask, enable capture, then read CRC data/status.
- Trigger flows use trigger A/B controls and manual trigger registers to route internal or external events into timing-generator behavior. Occurred and clear fields expose event status.

All three OTG instances are represented by repeated macro names with instance prefixes. Consumers generally select the proper register address for an instance from a companion offset header, then apply the matching shift/mask macros from this file.

## State Represented

The chunk describes hardware state fields, not software variables. Major state categories include:

- Display timing state: horizontal total, horizontal blanking, sync windows, vertical total, vertical blanking, vertical sync windows, and timing divider/update mode.
- DRR and v-total state: min/max/mid totals, event active periods, forced lock-on-event, masked v-total updates, DRR average-frame state, last-used v-total, reach ranges, and change limits.
- Interrupt state: v-total event occurred/int/ack/mask, nominal vsync state/clear, vertical interrupt 0-2 generation and status, global vstartup/vupdate/vready event and no-lock status, and DRR timing/v-total-reach interrupt bits.
- Trigger and flow-control state: trigger sources, pipe selects, polarity selections/status, edge-detect controls, frequency/delay, manual triggers, force-count-now occurrence, and flow-control input status.
- Generator lifecycle state: master enable, disable/start point controls, field number control/polarity, current master-enable state, out mux, interlace enable/current field, blanking status, frame counters, vertical field counters, and current scan coordinates.
- Stereo and 3D state: forced next eye, stereo enable/source/sync mode, stereo field capture, sync output line, stereo status, and 3D structure fields.
- Snapshot/readback state: pixel data readback, snapshot status/control/position/frame, status position, nominal vertical position, and current HV count.
- Update and synchronization state: update lock, double-buffer enable/update mode/pending status, master update lock/status, global update lock controls, manual flow/trigger controls, GSL membership/master mode/window/check delays, vupdate keepout, and pipe update pending/status fields.
- Color and CRC state: blank data color components, extended color bits, CRC enable/window/data/masks, CRC continuous mode, CRC readback selections, CRC global swap lock fields, and static-screen detection/frame counters.
- Clock, DTO, DSC, and spare state: clock enable/on/gate state, DTO phase/modulo, request mode for horizontal duplicate, DSC start X/line, and spare register contents.

The `OTG0` and `OTG1` state descriptions are complete within this chunk. `OTG2` state is complete through DSC start position but the final pipe-update status register lacks most of its visible field macros until the next line range.

## Dependencies and Consumers

This file depends only on the C preprocessor and the generated AMD register naming convention. It does not include other files in this chunk and does not declare data types.

Practical consumers are AMDGPU Display Core code paths that use register helper macros to read, update, or poll hardware fields. Those consumers need matching DCN 3.0.0 register address definitions from companion generated headers, typically offset/base-index headers under the same `asic_reg/dcn` family. The shift/mask macros here are insufficient alone because they do not identify MMIO addresses, register instances, register access width, reset defaults, enum values, or legal programming sequences.

The repeated `OTG0`, `OTG1`, and `OTG2` blocks depend on external instance-selection logic. A caller must pair an `OTGx_*` field macro with the corresponding `OTGx_*` register address. Cross-instance reuse must be careful because the field layouts appear intentionally aligned, but the prefix still binds the macro to a particular generated register name.

## Risks

- The chunk starts at a tail field for ODM5. Any report or generated tooling that treats this chunk as a complete ODM5 description would miss the ODM5 data-source, format, width, clock, and memory fields in the previous chunk.
- The chunk ends mid-register at `OTG2_OTG_PIPE_UPDATE_STATUS`. Only `OTG_FLIP_PENDING__SHIFT` is visible; its mask and the other pipe-update fields are in the following chunk. This explains the one shift/mask count mismatch.
- Status, clear, ack, mask, and interrupt-type bits are adjacent in many registers. Incorrect use can miss interrupts, clear events unintentionally, or leave events masked.
- Update-lock, double-buffer, global-sync, and GSL fields imply timing-sensitive sequencing. The header does not document when fields latch, which writes are double buffered, or which updates require vblank/vupdate windows.
- Multi-bit fields expose widths but not valid enum values. Source selectors, polarity modes, sync modes, CRC selections, DRR modes, and global-control selectors require external documentation or driver constants.
- Repeated instance blocks invite copy/paste assumptions. `OTG0`, `OTG1`, and `OTG2` look structurally aligned in this chunk, but any consumer-generated table should verify against the complete file and companion offset headers.
- Mask and shift drift in this generated header would directly affect MMIO bit composition. A bad constant can corrupt adjacent timing bits and cause display blanking, unstable refresh behavior, lost interrupts, invalid CRC capture, or synchronization failures.

## Unresolved Cross-Chunk References

- The preceding chunk contains the rest of the `ODM5` OPTC input register field set and the address block context that leads into the visible spare register.
- The following chunk contains the rest of `OTG2_OTG_PIPE_UPDATE_STATUS`, then continues with `OTG2_OTG_SPARE_REGISTER` and the `OTG3` timing-generator block.
- Other chunks of this file are needed to compare all OTG instances, especially whether `OTG3`, `OTG4`, or later instances preserve the same field layout as `OTG0-2`.
- Companion DCN 3.0.0 offset/base-index headers are needed to map these field macros to actual MMIO register addresses.
- Driver source outside this generated header is needed to resolve semantic questions: valid enum values, timing units, write-clear behavior, update-lock sequencing, clock/power prerequisites, interrupt enable policy, and reset defaults.


### chunk_489a34835411_0014 lines 32389-34854

# Chunk Research: chunk_489a34835411_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 32389-34854

## Scope

This chunk is a generated register field shift/mask section for AMD DCN 3.0 OTG timing-generator register blocks. It starts in the tail of the `OTG2` block, contains the full visible `dce_dc_optc_otg3_dispdec` and `dce_dc_optc_otg4_dispdec` address blocks, and then contains most of the `dce_dc_optc_otg5_dispdec` block through the `//OTG5_OTG_REQUEST_CONTROL` marker. The content is declarative C preprocessor API surface only: no functions, structs, runtime branches, or storage definitions appear in this range.

## APIs and Exports

The exported interface is a large set of `#define` constants following the generated pattern:

- `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT`
- `<INSTANCE>_<REGISTER>__<FIELD>_MASK`

The visible instances are `OTG2`, `OTG3`, `OTG4`, and `OTG5`. `OTG2` is only represented by the end of `OTG2_OTG_PIPE_UPDATE_STATUS` and `OTG2_OTG_SPARE_REGISTER`; `OTG3` and `OTG4` appear as complete repeated blocks; `OTG5` is complete until the end of `OTG5_OTG_M_CONST_DTO1`, followed by the next register comment but not its fields.

The `OTG3`, `OTG4`, and `OTG5` blocks define masks and shifts for these register families:

- Horizontal and vertical timing: `OTG_H_TOTAL`, `OTG_H_BLANK_START_END`, `OTG_H_SYNC_A`, `OTG_H_SYNC_A_CNTL`, `OTG_H_TIMING_CNTL`, `OTG_V_TOTAL`, `OTG_V_TOTAL_MIN`, `OTG_V_TOTAL_MAX`, `OTG_V_TOTAL_MID`, `OTG_V_BLANK_START_END`, `OTG_V_SYNC_A`, and `OTG_V_SYNC_A_CNTL`.
- Dynamic refresh and vtotal control: `OTG_V_TOTAL_CONTROL`, `OTG_V_TOTAL_INT_STATUS`, `OTG_DRR_TIMING_INT_STATUS`, `OTG_DRR_V_TOTAL_REACH_RANGE`, `OTG_DRR_V_TOTAL_CHANGE`, `OTG_DRR_TRIGGER_WINDOW`, and `OTG_DRR_CONTROL`.
- Trigger and counter control: `OTG_TRIGA_CNTL`, `OTG_TRIGA_MANUAL_TRIG`, `OTG_TRIGB_CNTL`, `OTG_TRIGB_MANUAL_TRIG`, `OTG_FORCE_COUNT_NOW_CNTL`, `OTG_COUNT_CONTROL`, `OTG_COUNT_RESET`, `OTG_TRIG_MANUAL_CONTROL`, and `OTG_MANUAL_FLOW_CONTROL`.
- Display state and readback: `OTG_STATUS`, `OTG_STATUS_POSITION`, `OTG_NOM_VERT_POSITION`, `OTG_STATUS_FRAME_COUNT`, `OTG_STATUS_VF_COUNT`, `OTG_STATUS_HV_COUNT`, `OTG_PIXEL_DATA_READBACK0`, and `OTG_PIXEL_DATA_READBACK1`.
- Stereo, interlace, and 3D: `OTG_CONTROL`, `OTG_INTERLACE_CONTROL`, `OTG_INTERLACE_STATUS`, `OTG_STEREO_FORCE_NEXT_EYE`, `OTG_STEREO_STATUS`, `OTG_STEREO_CONTROL`, and `OTG_3D_STRUCTURE_CONTROL`.
- Snapshot and interrupt programming: `OTG_SNAPSHOT_STATUS`, `OTG_SNAPSHOT_CONTROL`, `OTG_SNAPSHOT_POSITION`, `OTG_SNAPSHOT_FRAME`, `OTG_INTERRUPT_CONTROL`, and `OTG_VERTICAL_INTERRUPT{0,1,2}_*`.
- CRC programming and readback: `OTG_CRC_CNTL`, `OTG_CRC_CNTL2`, `OTG_CRC0/1_WINDOW{A,B}_{X,Y}_CONTROL`, `OTG_CRC0/1/2/3_DATA_*`, `OTG_CRC_SIG_RED_GREEN_MASK`, and `OTG_CRC_SIG_BLUE_CONTROL_MASK`.
- Update locking, synchronization, and global lock programming: `OTG_UPDATE_LOCK`, `OTG_DOUBLE_BUFFER_CONTROL`, `OTG_MASTER_EN`, `OTG_MASTER_UPDATE_MODE`, `OTG_GLOBAL_SYNC_STATUS`, `OTG_MASTER_UPDATE_LOCK`, `OTG_GSL_CONTROL`, `OTG_GSL_WINDOW_X`, `OTG_GSL_WINDOW_Y`, `OTG_VUPDATE_KEEPOUT`, and `OTG_GLOBAL_CONTROL0` through `OTG_GLOBAL_CONTROL4`.
- Miscellaneous output and timing helpers: `OTG_BLANK_DATA_COLOR`, `OTG_BLANK_DATA_COLOR_EXT`, `OTG_STATIC_SCREEN_CONTROL`, `OTG_GSL_VSYNC_GAP`, `OTG_CLOCK_CONTROL`, `OTG_VSTARTUP_PARAM`, `OTG_VUPDATE_PARAM`, `OTG_VREADY_PARAM`, `OTG_M_CONST_DTO0`, `OTG_M_CONST_DTO1`, `OTG_DSC_START_POSITION` for `OTG3`/`OTG4`, `OTG_PIPE_UPDATE_STATUS` for `OTG3`/`OTG4`, and spare registers.

Most fields use 15-bit coordinate/count masks such as `0x00007FFFL` and `0x7FFF0000L`, one-bit status/control flags, or full-register `0xFFFFFFFFL` masks. Larger packed status/control registers expose multiple bit positions through paired shift/mask macros rather than typed enums.

## Control Flow

There is no executable control flow in this chunk. The effective use pattern is external: DRM/DCN driver code includes this generated header, combines the `SHIFT` and `MASK` macros with register-access helpers, and reads or writes hardware fields. Any sequencing requirements, such as programming timing values before enabling an OTG, clearing interrupt status bits after reading them, or holding update locks during coordinated programming, are not implemented here; this chunk only supplies field layout constants.

The repeated `OTG3`, `OTG4`, and `OTG5` blocks imply a lane/instance-indexed control flow in consuming code. Higher-level display code can select an OTG instance and use the corresponding macro namespace for that physical timing generator. However, this header does not provide the selection logic, instance tables, or register addresses.

## State

No C storage state is declared. The state represented by the macros is hardware register state in the DCN OTG blocks:

- Timing state for horizontal/vertical totals, blanking intervals, sync windows, and nominal positions.
- Interrupt/event state for vtotal changes, nominal vsync, vertical interrupt positions, global sync events, DRR timing events, and update status.
- Synchronization state for global sync lock, master update locks, double-buffering windows, vupdate keepout, and GSL control.
- Diagnostic state for CRC windows/data, pixel readback, snapshot status, frame/vf/hv counters, stereo/interlace status, static-screen detection, and pipe update pending bits.
- Output formatting/control state for blank color, stereo eye behavior, 3D structure, and DSC start position where present.

Because the fields are represented only as masks and shifts, all type safety and valid-value enforcement is delegated to generated register access macros and higher-level driver code.

## Dependencies

This chunk depends on the surrounding generated AMD register header conventions. The immediate dependencies are not `#include` directives in this range, but naming and layout contracts shared with:

- Address-definition headers that provide the actual register offsets for the same `OTGx_*` register names.
- Register access helpers in the AMDGPU/DC display stack that expect `__SHIFT` and `_MASK` suffix conventions.
- Hardware specification data used by AMD's generator for DCN 3.0 field placement.
- Neighboring chunks of this same file that define earlier `OTG0`/`OTG1`/`OTG2` fields and later completion of the `OTG5` block plus subsequent register blocks.

The register families in this chunk are mechanically parallel across OTG instances. Consumers often rely on exact name symmetry across `OTG3`, `OTG4`, and `OTG5`, so missing or inconsistent generated names can break macro expansion in instance-parameterized code.

## Risks and Edge Cases

- The chunk begins mid-register for `OTG2_OTG_PIPE_UPDATE_STATUS`. The `OTG_FLIP_PENDING__SHIFT` field is likely in the previous chunk, while this range contains later shift fields and all masks for that register. Any isolated interpretation of `OTG2` in this chunk is incomplete.
- The chunk ends immediately after the `//OTG5_OTG_REQUEST_CONTROL` comment. Field macros for `OTG5_OTG_REQUEST_CONTROL` are not visible here and must be resolved in the next chunk.
- These generated constants encode hardware ABI details. A wrong mask or shift would not be caught by the compiler if the macro still exists; it would cause incorrect register programming or status decoding at runtime.
- Packed fields share registers heavily. Callers must preserve unrelated bits when updating one field; this header does not provide read-modify-write protection.
- Event/interrupt fields include status, clear, mask, type, and enable bits in close proximity. Misusing a `*_CLEAR_MASK` or `*_ACK_MASK` as a status mask in caller code can accidentally clear hardware events.
- Many coordinate/count masks are 15-bit or 16-bit-limited. Higher-level mode programming must validate display timing values before packing them into these fields.
- `OTG5` lacks visible `OTG5_OTG_DSC_START_POSITION`, `OTG5_OTG_PIPE_UPDATE_STATUS`, `OTG5_OTG_SPARE_REGISTER`, and `OTG5_OTG_REQUEST_CONTROL` field definitions within this range, although equivalent `OTG3`/`OTG4` definitions appear. This may be a chunk-boundary artifact rather than a hardware difference.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `OTG2_OTG_PIPE_UPDATE_STATUS`, including any earlier shift macros and the register comment/address-block context for `OTG2`.
- Previous chunks: likely contain complete `OTG0`, `OTG1`, and most of `OTG2`, which are required to determine whether this range preserves instance symmetry across all OTG blocks.
- Next chunk: required for the fields under `OTG5_OTG_REQUEST_CONTROL` and any remaining `OTG5` registers after line 34854.
- Address/macro companion files: required to pair these shift/mask constants with register offsets and to identify the exact helper macros that consume them.


### chunk_db386ac964fd_0015 lines 34855-37231

# Chunk Research: chunk_db386ac964fd_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 34855-37231

## Scope

This chunk is a generated-style AMD DCN 3.0 register field mask header slice. It defines C preprocessor constants for memory-mapped display hardware registers: `*_SHIFT` values for field bit positions and `*_MASK` values for isolating/updating those fields. There are no functions, types, variables, includes, or executable C statements in the requested range.

The range begins inside the tail of the `OTG5` timing generator field definitions, with `OTG5_OTG_REQUEST_CONTROL__OTG_REQUEST_MODE_FOR_H_DUPLICATE__SHIFT`, and ends inside the `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` mask list. Both boundaries are therefore cross-chunk continuations rather than complete logical module boundaries.

## APIs And Data Defined

The public API surface is the set of generated macro names used by AMDGPU Display Core register helpers. Each visible field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT`: the field's least-significant bit index.
- `<REGISTER>__<FIELD>_MASK`: the raw register mask for the field.

Major register groups visible in this chunk:

- `OTG5_*`: tail of output timing generator 5 fields for horizontal duplicate request mode, DSC start position, pipe update pending/status bits, and a spare register.
- `dce_dc_optc_optc_misc_dispdec`: OPTC miscellaneous selection, clock, ODM memory power, and status fields. This includes `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL2`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON19_*` performance counter and monitor fields, including event selection, count mode, counter state, report count, counter-off interrupt control, cvalue interrupt/ack bits, and high/low value read fields.
- `dce_dc_dio_dout_i2c_dispdec`: DIO I2C/DDC control fields. This covers controller start/reset/select/transaction count, software/DMCU arbitration, interrupt control, software and hardware status for DDC1-DDC6, DDC speed/setup timing, transaction descriptors 0-3, indexed data access, EDID detect control, read-request interrupts, scratch registers, DIO memory power control/status, DIO clocks, power management, soft reset, HDMI RX status timing, and generic interrupt message/clear fields.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd5_dispdec`: six repeated hot-plug detect blocks. Each HPD instance defines interrupt status/control, HPD enable and timers, fast-train control, and connect/disconnect toggle filter delays.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON20_*` performance monitor fields with the same shape as `DC_PERFMON19_*`, but attached to the DIO block.
- `dce_dc_dio_dp_aux0_dispdec`, `dce_dc_dio_dp_aux1_dispdec`, and part of `dce_dc_dio_dp_aux2_dispdec`: DisplayPort AUX channel fields for AUX enable/reset, software transaction control, arbitration, interrupts, software/LS status and data windows, DPHY TX/RX timing/status, GTC sync control/error/status, and AUX PHY wake control where fully visible.

## Control Flow

There is no local control flow in this header chunk. The constants affect runtime behavior only through external driver code that includes this header and performs register accesses.

Expected consuming flow outside this chunk is:

1. Select a register address from the companion DCN 3.0 address header.
2. Use the field's `SHIFT` and `MASK` constants with AMDGPU/DC register access helpers to pack values, extract values, or perform read-modify-write updates.
3. For status and interrupt registers, read status bits, write ACK/CLEAR fields where required, and configure enable/type/mask bits.
4. For I2C/DDC and AUX blocks, sequence hardware transactions by programming control/data fields, waiting on done/status bits, and handling timeout, NACK, defer, overflow, HPD disconnect, or link-service update indications.

The chunk itself does not encode transaction policy, legal enum values, polling loops, reset sequencing, or interrupt service behavior.

## State And Data Effects

This chunk has no storage and mutates no state. It describes stateful hardware fields:

- `OTG5_*` fields expose timing-generator request, DSC start, and pipe update state.
- OPTC miscellaneous fields select DWB/GSL sources, gate or observe OPTC clocks, and force/disable/report ODM memory power states for memory slices 0-11.
- `DC_PERFMON19_*` and `DC_PERFMON20_*` fields expose performance event selection, count modes, run enable start/stop selection, counter active/state bits, interrupt enable/status/ack fields, and counter value reads.
- DIO I2C fields represent the shared DDC controller's command state, arbitration ownership, per-DDC hardware status, EDID detection, data FIFO/index windows, timing/prescale settings, and read-request interrupt state.
- HPD fields represent connector hot-plug sense, delayed sense, RX interrupt status, polarity/enables/acks, debounce/filter timers, HPD enable, and fast-training trigger timing.
- DP AUX fields represent AUX controller enable/reset, HPD binding, software and link-service transaction state, data buffers, arbitration against DMCU/software users, PHY timing, TX/RX status, GTC sync configuration, and GTC sync error/status/ack state.

If any mask or shift is wrong, the failure would surface in hardware programming paths, not in this header directly. Likely symptoms include broken display detection, failed EDID reads, incorrect HPD interrupts, bad AUX transactions, incorrect power gating, or misleading performance counter readings.

## Dependencies

- This file depends only on the C preprocessor for the definitions in this range.
- The masks are meant to be paired with register address constants from the same generated DCN 3.0 ASIC register include tree, such as the companion `dcn_3_0_0_d.h` style address header.
- Consumers are AMDGPU/DC display code using register helper macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing/extraction helpers, or equivalent MMIO read/write helpers.
- Semantic correctness depends on AMD DCN 3.0 hardware register metadata. This chunk gives bit layout only; it does not document reset values, valid enum values, access permissions, side effects, or write-one-to-clear rules.
- Several blocks are repeated hardware instances. Consumer code is expected to select the correct numeric instance (`HPD0`-`HPD5`, `DP_AUX0`-`DP_AUX2`, DDC1-DDC6, perfmon 19/20) consistently with the matching address definitions.

## Risks And Invariants

- The chunk is not self-contained. It starts after the comment and possible earlier fields for `OTG5_OTG_REQUEST_CONTROL`, and it ends before the remaining `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` masks and subsequent AUX2 fields.
- Every `SHIFT`/`MASK` pair must agree. A mask with the wrong bit width or offset can silently corrupt neighboring fields during read-modify-write operations.
- Repeated instance blocks should remain structurally identical except for the instance prefix. Divergence between HPD instances, DDC channels, or AUX channels is likely a generation error unless explicitly documented by hardware metadata.
- Interrupt/status registers use mixed naming such as `*_INT`, `*_ACK`, `*_MASK`, `*_CLEAR`, `*_EN`, and `*_TYPE`. The header does not say which fields are read-only, write-one-to-clear, latched, or level-sensitive, so consumers must rely on external hardware semantics.
- I2C/AUX arbitration fields expose overlapping request/pending aliases, for example software and DMCU use/pending bits sharing masks in AUX arbitration. Driver code must treat these aliases according to the register spec.
- High-bit masks use the `L` suffix, including values such as `0x80000000L`, `0xE0000000L`, and `0xF0000000L`. Any regeneration or porting must preserve integer widths suitable for 32-bit register masks.
- Manual edits are high risk because this file appears generated from ASIC metadata and is consumed by low-level display hardware paths.

## Unresolved Cross-Chunk References

- The full `OTG5_OTG_REQUEST_CONTROL` register context starts before line 34855.
- The complete `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` mask list continues after line 37231, including at least the acknowledge and controller-state masks visible immediately after the range.
- Later `DP_AUX2` GTC sync status and PHY wake definitions are outside this chunk, while analogous complete definitions for `DP_AUX0` and `DP_AUX1` are visible here.
- Register address constants are outside this mask header slice, so this chunk alone cannot map any field to an MMIO offset.
- Driver usage sites are outside the chunk; they are needed to determine which fields are actively used for DCN 3.0 display bring-up, HPD handling, EDID/DDC reads, AUX link training, power management, and perf monitoring.
- Hardware metadata is outside the chunk; valid field values, reset defaults, access modes, and side effects remain unresolved.


### chunk_f3e24d1a6e2b_0016 lines 37232-39610

# Chunk Research: chunk_f3e24d1a6e2b_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 37232-39610

## Scope

This chunk is a generated-style register field header for DCN 3.0.0 display I/O blocks. It exports C preprocessor constants only: every field is represented as a `...__SHIFT` macro and a matching `..._MASK` macro. There are no functions, structs, enums, data definitions, or executable control flow in this range.

The chunk begins inside the `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS` field set, then covers:

- Tail of `dce_dc_dio_dp_aux2_dispdec`: `DP_AUX2_AUX_GTC_SYNC_STATUS` and `DP_AUX2_AUX_PHY_WAKE_CNTL`.
- Complete `dce_dc_dio_dp_aux3_dispdec`, `dce_dc_dio_dp_aux4_dispdec`, and `dce_dc_dio_dp_aux5_dispdec` AUX register field/mask families.
- `dce_dc_dio_dig0_vpg_vpg_dispdec` VPG0 generic packet, GSP update, ISRC, MPEG info, and memory power fields.
- `dce_dc_dio_dig0_afmt_afmt_dispdec` AFMT0 audio/video infoframe, IEC 60958, CRC, ramp, packet, source, status, and memory power fields.
- `dce_dc_dio_dig0_dme_dme_dispdec` DME0 control and memory-control fields.
- `dce_dc_dio_dig0_dispdec` DIG0 front-end, HDMI, AFMT bridge, TMDS, digital back-end, lane, and disable fields.
- Start of `dce_dc_dio_dp0_dispdec`: DP0 link, video stream, DPHY, CRC, fast training, secondary data packet, framing, audio M/N, timestamp, and partial `DP0_DP_SEC_PACKET_CNTL` fields.

## APIs And Exports

The public API surface is the macro namespace consumed by AMDGPU DC register access helpers. The naming convention is stable and machine-friendly:

- `REGISTER__FIELD__SHIFT` gives the bit position for extracting or inserting a field.
- `REGISTER__FIELD_MASK` gives the field mask in the register value.
- Register prefixes identify instance and functional block, for example `DP_AUX3_`, `DP_AUX4_`, `DP_AUX5_`, `VPG0_`, `AFMT0_`, `DIG0_`, and `DP0_`.

The AUX3-AUX5 blocks are nearly identical repeated instances. Each provides fields for:

- AUX top-level enable/reset/HPD/mode detection and calibration controls.
- Software AUX transaction launch, data FIFO indexing, byte counts, and status.
- Link-service AUX status and data.
- AUX arbitration between software and DMCU clients, including duplicated aliases where request and pending-request share the same bit.
- Interrupt status, acknowledge, and mask bits for software AUX completion, link-service completion, and GTC sync events.
- DPHY TX/RX timing, timeout, symbol-period, and state fields.
- GTC sync control, error thresholds, controller status/acknowledge bits, transfer status, and PHY wake control.

The VPG0 block exports generic-packet access and data fields, frame-update and immediate-update controls for generic packet slots 0 through 14, generic status, memory power, ISRC, and MPEG info fields.

The AFMT0 block exports HDMI/DP audio formatting fields: VBI and audio packet controls, audio infoframe bytes, IEC 60958 channel-status/control words, CRC generation/result, ramp generator controls, status, source control, and memory power fields.

The DME0 block exports dynamic metadata enable/mode/line/repeat/control-version fields and memory shutdown/deep-sleep fields.

The DIG0 block exports HDMI and TMDS-oriented field macros including metadata packet controls, HDMI control/status, ACR control and N values, generic HDMI packet slot controls 0 through 14, double-buffer status/lock/disable controls, TMDS control characters and DC balancer settings, digital front-end/back-end enables, CRC/test-pattern fields, FIFO state, lane enable, and force-disable.

The DP0 block begins display-port link field macros for link count/rate, pixel format, MSA metadata, stream timing, DPHY training/symbol/CRC/fast-training, secondary packet enablement, secondary packet framing, audio M/N registers and readbacks, timestamp mode, and the beginning of secondary audio packet control.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time inclusion: driver source includes this header, then uses the macros in register read/modify/write paths. Runtime sequencing is imposed by external code that programs the registers. The macro order follows hardware block order rather than C execution order:

1. Finish AUX2 GTC sync field definitions from the previous chunk.
2. Define full AUX instances 3, 4, and 5 in repeated register order.
3. Move into DIG0 companion packet/audio/metadata blocks: VPG0, AFMT0, DME0, and DIG0.
4. Enter DP0 link and secondary packet field definitions, ending mid-register-family at `DP0_DP_SEC_PACKET_CNTL`.

## State Model

No C storage is declared here. The represented state lives in hardware registers. Important state categories visible in this chunk include:

- AUX transaction state: `*_DONE`, `*_REQ`, timeout state, overflow, HPD disconnect, invalid start/stop/sync, reply byte count, NACK, and arbitration status.
- AUX link-service state: link-service completion, request state, CP IRQ, updated/update-ack bits, data byte/index fields.
- AUX PHY and timing state: TX/RX active/state, half-symbol period, precharge lengths, receive windows, thresholds, timeout lengths, transition filters, and PHY wake pending/ack bits.
- AUX GTC synchronization state: enable, calibration interval, lock acquisition/maintenance periods, retry/threshold controls, lock complete/lost/timeout, critical/max error indicators, ack bits, controller state, and transfer status.
- VPG packet state: selected packet-data index, packet data bytes, per-slot frame/immediate update requests and pending bits, generic conflict/ready status, memory power gates, ISRC data, and MPEG info bytes.
- AFMT audio state: packet send/continue flags, audio layout, channel count/coding info, sample size/frequency, IEC 60958 control bytes, CRC enable/continue/done/result, ramp parameters, and memory power gates.
- DIG0/HDMI state: HDMI scrambling/deep-color/keepout/error fields, VBI/audio/infoframe/generic packet scheduling, double-buffer pending/taken/lock state, ACR N/CTS values and status, TMDS control/DC-balance data, FIFO underflow/overflow state, output CRC/test-pattern state, and lane enable/force-disable state.
- DP0 link/secondary-packet state: lane/rate selection, stream enable/start/stop, steering FIFO mode, MSA fields, DPHY training/scrambler/CRC/fast-training state, secondary packet enables, audio mute/collision bits, framing widths/positions, audio M/N values, timestamp mode, and partial secondary ASP packet control.

## Dependencies

This header depends on external register address definitions and register access helpers elsewhere in the AMDGPU DC code. The macros in this chunk provide only bit positions and masks; they must be paired with register offsets from companion files such as the corresponding `*_offset.h` or register list headers for DCN 3.0.0.

Downstream code is expected to use standard AMD register-field helper patterns, for example field extraction, field insertion, or `REG_UPDATE`-style macros that combine a register address with these `__SHIFT` and `_MASK` names. The correctness of those helpers depends on exact macro spelling and on the one-to-one relationship between shift and mask definitions.

The hardware semantics are defined by DCN 3.0.0 ASIC register specifications, not by this file. For fields that are write-one-to-clear, acknowledge bits, pending bits, aliases, or read-only status, this header does not encode access policy.

## Risks

- Because this is generated register metadata, a single incorrect shift or mask silently corrupts hardware programming. There is no type safety or compile-time validation that a mask matches its shift width.
- The chunk has repeated AUX3-AUX5 definitions. Copy/paste or generator template drift could create instance-specific errors that look visually valid.
- Several fields intentionally share bit positions and masks under different names, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`. Consumers must know whether they are reading status, writing a request, or acknowledging ownership.
- `*_ACK`, `*_CLR`, `*_PENDING`, and `*_MASK_MASK` naming is easy to misuse. For example interrupt mask fields and interrupt status fields can be adjacent and similarly named.
- The line range starts and ends inside larger register families. Any analysis of full AUX2 GTC sync behavior or full DP0 secondary packet programming needs adjacent chunks.
- The macros use `L`-suffixed constants and assume 32-bit register values. Consumers should avoid sign-extension or width assumptions when composing values in wider integer types.
- This header does not document reset values, read/write permissions, reserved bits, side effects, ordering requirements, or register locking requirements. Those details must come from hardware docs or the driver code using the fields.

## Unresolved Cross-Chunk References

- Lines before 37232 contain the beginning of `DP_AUX2_AUX_GTC_SYNC_CONTROLLER_STATUS`; this chunk only contains its final `_MASK` entries before `DP_AUX2_AUX_GTC_SYNC_STATUS`.
- Earlier chunks likely define complete AUX0-AUX2 register field sets. This chunk shows AUX3-AUX5 repetition but cannot prove whether all AUX instances are identical across the file.
- Lines after 39610 continue `DP0_DP_MSE_RATE_CNTL`, `DP0_DP_MSE_RATE_UPDATE`, and the rest of the DP0 display-port register family. The `DP0_DP_SEC_PACKET_CNTL` block is visible only through `DP_SEC_ASP_CHANNEL_COUNT_OVERRIDE_MASK`.
- Register address offsets, default values, and register access wrappers are outside this chunk. Any merged report should connect these sh/mask macros to offset definitions and actual AMDGPU DC programming code.


### chunk_420d9b8aba8e_0017 lines 39611-42004

# Chunk Research: chunk_420d9b8aba8e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 39611-42004

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, inline helpers, branches, loops, or direct register accesses in this range. The effective API is the set of `#define` names that encode register field positions and masks for DCN display I/O blocks.

The dominant naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` for a bitfield's low bit position.
- `<REGISTER>__<FIELD>_MASK` for the field mask, generally a 32-bit hexadecimal literal with `L` suffix.

Consumers are expected to combine these constants with matching register-address definitions from adjacent ASIC register headers and with DRM/AMDGPU register access helpers elsewhere in the tree.

## Exported API Surface

The chunk covers these macro families:

- `DP0_*`: the tail of the DisplayPort 0 register-mask block, beginning inside `DP0_DP_SEC_PACKET_CNTL` and continuing through MSE/MST, MSA timing, MSO, DSC, secondary packet, double-buffer, metadata, ALPM, and GSP8-GSP11 fields.
- `VPG1_*`: Video Packet Generator 1 generic packet, frame update, immediate update, status, memory power, ISRC, and MPEG info field definitions.
- `AFMT1_*`: Audio Formatter 1 VBI/audio packet, channel status, CRC, ramp, status, infoframe, source, and memory power field definitions.
- `DME1_*`: Display Micro-Engine 1 control and memory-control field definitions.
- `DIG1_*`: Digital encoder 1 frontend/backend, HDMI, TMDS, CRC, test-pattern, FIFO, metadata, generic packet, ACR, and lane/disable field definitions.
- `DP1_*`: DisplayPort 1 link, pixel format, stream, physical layer, secondary packet, MSE/MST, MSA timing, MSO, DSC, metadata, ALPM, and GSP field definitions.
- `VPG2_*`: start of Video Packet Generator 2 generic packet/update/status/memory-power/ISRC field definitions; the block continues beyond this chunk.

## Register Blocks and State Modeled

### DP0 continuation

Lines 39611-40070 finish a DP0 DisplayPort block. The first visible lines are only the last three masks for `DP0_DP_SEC_PACKET_CNTL`, so the corresponding shift definitions and earlier masks are outside this chunk.

The DP0 state represented here includes:

- Multi-stream transport allocation/rate state via `DP0_DP_MSE_RATE_CNTL`, `DP0_DP_MSE_RATE_UPDATE`, `DP0_DP_MSE_SAT0` through `SAT2`, `DP0_DP_MSE_SAT_UPDATE`, and corresponding `*_STATUS` registers.
- Main Stream Attribute timing fields via `DP0_DP_MSA_TIMING_PARAM1` through `PARAM4`, including totals, starts, sync widths, polarities, height, and width.
- Multi-stream output enable maps via `DP0_DP_MSO_CNTL` and `DP0_DP_MSO_CNTL1`, covering SST link count and secondary packet stream enables for stream, ASP, ATP, AIP, ACM, GSP0-GSP7, MPG, and ISRC.
- DSC mode, slice width, and bytes-per-pixel fields via `DP0_DP_DSC_CNTL` and `DP0_DP_DSC_BYTES_PER_PIXEL`.
- Secondary packet scheduling and status fields via `DP0_DP_SEC_CNTL2` through `CNTL7`, `DP0_DP_SEC_METADATA_TRANSMISSION`, and `DP0_DP_GSP8_CNTL` through `GSP11_CNTL`.
- Double-buffer state via `DP0_DP_DB_CNTL`, including pending/taken/clear/lock/disable and vupdate double-buffer bits.
- ALPM/link-training state via `DP0_DP_ALPM_CNTL`, including ML PHY sleep/standby send and pending fields.
- GSP enable double-buffer status via `DP0_DP_GSP_EN_DB_STATUS`.

### VPG1

Lines 40072-40252 define the `dce_dc_dio_dig1_vpg_vpg_dispdec` address block. It describes packet generator state for DIG1:

- Indexed generic packet data access through `VPG1_VPG_GENERIC_PACKET_ACCESS_CTRL` and `VPG1_VPG_GENERIC_PACKET_DATA`.
- Frame-based and immediate update controls for generic packet slots 0-14, each with request bits and pending bits.
- Lock/conflict state through `VPG1_VPG_GENERIC_STATUS`.
- GSP memory light-sleep/power state through `VPG1_VPG_MEM_PWR`.
- ISRC indexed data bytes through `VPG1_VPG_ISRC1_2_ACCESS_CTRL` and `VPG1_VPG_ISRC1_2_DATA`.
- MPEG packet bytes through `VPG1_VPG_MPEG_INFO0` and `VPG1_VPG_MPEG_INFO1`.

### AFMT1

Lines 40253-40414 define the `dce_dc_dio_dig1_afmt_afmt_dispdec` audio formatter block. The fields model HDMI/DP audio sideband state:

- VBI and audio packet control through `AFMT1_AFMT_VBI_PACKET_CONTROL`, `AFMT1_AFMT_AUDIO_PACKET_CONTROL`, and `AFMT1_AFMT_AUDIO_PACKET_CONTROL2`.
- Audio infoframe payload fields in `AFMT1_AFMT_AUDIO_INFO0` and `AFMT1_AFMT_AUDIO_INFO1`.
- IEC 60958 channel status and validity fields in `AFMT1_AFMT_60958_0`, `AFMT1_AFMT_60958_1`, and `AFMT1_AFMT_60958_2`.
- CRC generation/control/result state through `AFMT1_AFMT_AUDIO_CRC_CONTROL` and `AFMT1_AFMT_AUDIO_CRC_RESULT`.
- Test ramp controls through `AFMT1_AFMT_RAMP_CONTROL0` through `RAMP_CONTROL3`.
- Audio formatter status, infoframe scheduling, audio source selection, and memory power control through `AFMT1_AFMT_STATUS`, `AFMT1_AFMT_INFOFRAME_CONTROL0`, `AFMT1_AFMT_AUDIO_SRC_CONTROL`, and `AFMT1_AFMT_MEM_PWR`.

### DME1

Lines 40415-40441 define the `dce_dc_dio_dig1_dme_dme_dispdec` block. This is a small field surface for DME control:

- `DME1_DME_CONTROL` exposes enable, source select, target select, software reset, and status fields.
- `DME1_DME_MEMORY_CONTROL` exposes light-sleep disable, force, and memory power state fields.

### DIG1

Lines 40442-41063 define the main `dce_dc_dio_dig1_dispdec` block. This chunk's `DIG1_*` constants cover:

- Frontend/backend encoder control with `DIG1_DIG_FE_CNTL`, `DIG1_DIG_BE_CNTL`, and `DIG1_DIG_BE_EN_CNTL`.
- Output CRC control/result, clock pattern, test pattern, random-pattern seed, and FIFO status fields.
- HDMI metadata, core control/status, audio packet, ACR packet, VBI, infoframe, generic packet, GCP, DB, and ACR numeric/status fields.
- Generic HDMI packet controls 0, 5, 6, and 7-10, including packet send, line number, continuation, and double-buffer fields.
- AFMT gating through `DIG1_AFMT_CNTL`.
- TMDS controls, control characters, feedback, stereo sync selection, sync character patterns, CTL bits, DC balancer, and CTL generator controls.
- Version, lane enable, and forced disable state through `DIG1_DIG_VERSION`, `DIG1_DIG_LANE_ENABLE`, and `DIG1_FORCE_DIG_DISABLE`.

### DP1

Lines 41064-41843 define most of the `dce_dc_dio_dp1_dispdec` block. The DP1 field families mirror the earlier DP0 block but include the full start of the port in this chunk:

- Link control, pixel format, MSA colorimetry/config/misc, video stream control, steer FIFO, timing, N/M values, framing, and VBID fields.
- DPHY control, training-pattern selection, symbol controls, 8b/10b, PRBS, scrambler, CRC enable/control/result, MST CRC state, and fast training state.
- Secondary packet control through `DP1_DP_SEC_CNTL`, `DP1_DP_SEC_CNTL1`, framing registers, audio N/M and readback registers, timestamp, and packet control.
- MSE/MST rate, slot allocation table, update, link timing, misc, and status registers.
- MSA timing parameter fields, MSO secondary-packet enable fields, DSC mode/slice width/bytes-per-pixel fields.
- GSP1-GSP7 scheduling in `DP1_DP_SEC_CNTL2` through `CNTL7`, GSP8-GSP11 controls, metadata transmission, double-buffer control, MSA/VBID override, ALPM, and GSP enable double-buffer pending status.

### VPG2 beginning

Lines 41844-42004 start the `dce_dc_dio_dig2_vpg_vpg_dispdec` block. Visible fields cover:

- Generic packet indexed data access and four-byte data lanes.
- Frame update and immediate update controls for generic packet slots 0-14, including pending bits.
- Generic lock/conflict/clear status.
- GSP memory light-sleep and power state.
- ISRC1/2 access index and the four visible ISRC data byte fields.

The VPG2 block is incomplete at the end of this chunk.

## Control Flow

There is no runtime control flow in this chunk. Ordering still matters for generated-header consumers and for human navigation:

1. The file lists mask/shift constants in hardware-register order.
2. Address-block comments split logical display hardware instances.
3. Repeated channel instances use consistent prefixes (`DP0` then `VPG1`/`AFMT1`/`DME1`/`DIG1`, then `DP1`, then `VPG2`).

Any behavioral control flow is in consuming driver code that writes or reads these fields through register helper macros; this chunk only supplies bit positions and masks.

## Dependencies

This chunk depends on the broader generated ASIC register contract:

- Matching register address definitions must exist outside this `_sh_mask.h` file, typically in paired offset/header files for DCN 3.0.0.
- Consumers rely on Linux DRM/AMDGPU/DC register access macros to apply these masks and shifts.
- The constants implicitly depend on DCN 3.0.0 hardware documentation or the generator source that produced the header.
- Because many blocks are duplicated by hardware instance, semantic correctness depends on the prefix matching the correct instance address block (`DP0` versus `DP1`, `DIG1` versus later DIG blocks, `VPG1` versus `VPG2`).

No local include directives, typedefs, functions, or external symbols are introduced in this line range.

## Risks and Maintenance Notes

- Generated-file risk: manual edits are high risk because a single wrong mask or shift can silently corrupt display hardware programming. Changes should come from the register generator or authoritative hardware tables.
- Boundary risk: this chunk starts mid-register (`DP0_DP_SEC_PACKET_CNTL`) and ends mid-address-block (`VPG2_*`), so standalone review cannot fully validate those surrounding register groups.
- Repetition risk: DP0/DP1 and VPG1/VPG2 fields are structurally similar. Copy/paste or generator-template errors can leave one instance with a mismatched field width or shift while the other appears correct.
- Width risk: wide masks such as `0xFFFF0000L`, `0xF0000000L`, and `0x80000000L` rely on consumers using unsigned or appropriately widened arithmetic when composing values.
- Hardware-state risk: many fields are command/status pairs, especially `*_SEND`, `*_PENDING`, `*_ACTIVE`, `*_DEADLINE_MISSED`, `*_DB_*`, and `*_UPDATE_PENDING`. Incorrect polling or clearing behavior in consuming code would not be visible from this header alone.
- Naming risk: misspelled hardware names are part of the ABI of generated headers. For example `CONFLICT_OCCURED` appears in VPG status fields and should not be "corrected" locally unless all generated consumers change with it.

## Unresolved Cross-Chunk References

- Lines before 39611 likely contain the start of `DP0_DP_SEC_PACKET_CNTL`, including the shift definitions for the visible `DP_SEC_ASP_PRIORITY`, `DP_SEC_VERSION`, and `DP_SEC_ASP_CHANNEL_COUNT_OVERRIDE` masks.
- Earlier chunks likely define the beginning of the `DP0` display-port block and possibly address blocks for DIG0/VPG0/AFMT0/DME0.
- Later chunks are needed to finish the `VPG2` block after `VPG2_VPG_ISRC1_2_DATA`; based on the VPG1 pattern visible in this chunk, subsequent VPG2 MPEG info fields are likely nearby but are outside the requested range.
- Register address definitions, reset values, access permissions, and semantic enumerations are not visible in this `_sh_mask.h` chunk.
- Runtime users that program these fields are not visible here, so this report cannot confirm which fields are actively used by the AMDGPU DCN code paths.


### chunk_9d7586190062_0018 lines 42005-44404

# Chunk Research: chunk_9d7586190062_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 42005-44404

## Scope

This chunk is a generated AMD DCN 3.0.0 register shift/mask header segment. It contains only C preprocessor constants; there are no functions, structs, variables, branches, loops, or direct MMIO operations in this line range.

The range starts at the complete `VPG2_VPG_MPEG_INFO0` and `VPG2_VPG_MPEG_INFO1` field definitions after earlier `VPG2` generic-packet fields. It then covers complete visible `DIG2` AFMT, DME, DIG/HDMI/TMDS, and `DP2` DisplayPort register field groups, complete visible `VPG3`, `AFMT3`, and `DME3` groups, and the beginning of the `DIG3` display encoder/HDMI field group. The chunk ends inside `DIG3_HDMI_GENERIC_PACKET_CONTROL10`, after `HDMI_GENERIC9_EN_DB_PENDING_MASK`; the remaining masks for that register are in the next chunk.

## APIs And Data Defined

The exported API is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,169 macros: 1,087 shift constants and 1,088 mask constants across 209 visible register names. The one extra mask comes from chunk boundaries: the start includes the complete `VPG2_VPG_MPEG_INFO0/1` masks for shift definitions that are also visible, while the end cuts off before all `DIG3_HDMI_GENERIC_PACKET_CONTROL10` pending masks are present.

Address-block coverage visible in this range:

- `dce_dc_dio_dig2_afmt_afmt_dispdec`
- `dce_dc_dio_dig2_dme_dme_dispdec`
- `dce_dc_dio_dig2_dispdec`
- `dce_dc_dio_dp2_dispdec`
- `dce_dc_dio_dig3_vpg_vpg_dispdec`
- `dce_dc_dio_dig3_afmt_afmt_dispdec`
- `dce_dc_dio_dig3_dme_dme_dispdec`
- `dce_dc_dio_dig3_dispdec`

Major macro families:

- `VPG2`: MPEG infoframe payload/checksum/update fields for the tail of the video packet generator instance 2 block.
- `AFMT2` and `AFMT3`: HDMI/DP audio formatter fields for VBI audio packet limits, audio layout/channel enable/stream ID, audio infoframe bytes, IEC 60958 channel status, audio CRC control/result, test ramp controls, audio status/ack bits, audio packet controls, audio source select, and AFMT memory power state.
- `DME2` and `DME3`: metadata engine requestor, enable, stream type, double-buffer pending/taken/clear/lock/disable, metadata line reference, mode, repeat, and memory power state fields.
- `DIG2`: front-end and back-end digital encoder controls, output CRC controls/results, test/random pattern controls, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, double-buffer controls, AFMT enable, TMDS controls, lane enables, version, and force-disable fields.
- `DP2`: DisplayPort link, pixel format, MSA, stream, FIFO, video timing, link framing, DPHY training/pattern/CRC/scrambler/fast-training controls, secondary packet/audio/timestamp controls, MST/MSE allocation and status, MSO controls, DSC controls, metadata transmission, ALPM, and GSP packet controls/status fields.
- `VPG3`: generic packet access/data, frame and immediate update control for generic packets 0-14, status, memory power, ISRC data access, and MPEG infoframe fields.
- `DIG3`: the start of the instance 3 digital encoder block, including DIG FE, CRC/test/FIFO, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, GC, and line/pending controls through the partial `HDMI_GENERIC_PACKET_CONTROL10` block.

## Control Flow

There is no software control flow in this chunk. Runtime control flow is supplied by AMDGPU/DCN display code that includes this header together with matching register-address definitions.

The implied use pattern is:

1. Select the matching `mm<REGISTER>` offset and base-index definition from the companion DCN 3.0.0 offset header.
2. Use this header's `__SHIFT` and `_MASK` constants to pack, clear, update, or extract a hardware register field.
3. Perform reads, writes, read-modify-writes, or polling through AMD display register helper macros.
4. Keep the instance prefix aligned with the selected register address, for example `AFMT2` with DIG2 audio formatter registers, `DP2` with DisplayPort instance 2 registers, and `DIG3` with display encoder instance 3 registers.

The visible generated ordering follows hardware block layout: the previous `VPG2` block finishes with MPEG info fields, DIG2 AFMT/DME/DIG fields precede the corresponding DP2 link block, then DIG3 begins with VPG3/AFMT3/DME3 before its display encoder and HDMI packet controls.

## State And Side Effects

The macros themselves create no storage and have no side effects. They do, however, describe mutable hardware state when consumed by driver code:

- HDMI/AFMT audio state: packet send enables, layout override/select, channel enable, HBR and IEC 60958 override, audio infoframe content, CRC/test ramp controls, FIFO overflow status/ack, audio-enable-change status/ack, and source selection.
- HDMI packet state: generic packet send/continuous/line-reference/update-lock bits, immediate-send and pending bits, generic-packet line numbers, metadata packet enable, VBI packet behavior, ACR CTS/N values and status, error/status flags, AVMUTE/general control, and HDMI double-buffer pending/taken/lock/disable fields.
- DIG/TMDS state: front-end source selection, pixel encoding/depth, stereo and clock-pattern controls, CRC/test pattern configuration, FIFO overflow/underflow/level status, back-end encoder enable, lane enables, TMDS control characters, DC-balance controls, and forced-disable bits.
- DP link state: link rate/lane count, enhanced framing, pixel format, MSA timing/colorimetry/misc fields, stream enable/status, video timing M/N, DPHY training and symbol pattern controls, CRC status/results, scrambler and PRBS controls, MST/MSE slot allocation, MSO controls, DSC enable/bytes-per-pixel, secondary data packets, audio timing, metadata transmission, ALPM, and GSP packet scheduling.
- VPG/DME state: generic packet payload access, update scheduling and pending status, lock/conflict status, memory power state, ISRC/MPEG payload bytes, metadata engine double-buffer state, and DME memory power state.

Many fields are packed into shared 32-bit registers. Consumers must preserve unrelated fields during read-modify-write unless the hardware sequence explicitly permits full-register writes. Ack, clear, pending, status, lock, and disable fields have semantics not encoded by this header.

## Dependencies

This header depends on the matching DCN 3.0.0 generated offset/address header for MMIO register addresses and base-index definitions. The shift/mask macros here do not provide addresses, reset values, access permissions, legal enumerated values, timing constraints, or write-one-to-clear behavior.

Runtime consumers are AMDGPU display/DCN register helpers and stream/link/audio encoder code that combine register addresses with these field constants. Typical helper layers include generated register lists, `REG_SET`/`REG_UPDATE`/field extraction macros, and display link/audio/packet programming paths.

Semantic dependencies outside this chunk include the hardware register database or ASIC specification for legal values and sequencing, especially for DP link training, HDMI packet double-buffer updates, audio FIFO/status acknowledgement, metadata packet transmission, DSC/MSO/MST programming, and reserved/RFU fields.

## Risks And Invariants

- Shift/mask pairing is the primary invariant. Each logical field should use the `__SHIFT` and `_MASK` from the same register and hardware instance.
- Instance prefixes are part of the API. `DIG2`, `DP2`, `AFMT2`, `DME2`, `VPG3`, `AFMT3`, `DME3`, and `DIG3` fields are not interchangeable just because many layouts are mechanically repeated.
- Chunk boundaries split context. The opening `VPG2` MPEG fields depend on earlier `VPG2` generic-packet/update definitions outside this range, and the ending `DIG3_HDMI_GENERIC_PACKET_CONTROL10` register is incomplete.
- Generated macros can compile while being semantically wrong. A single incorrect mask or shift would silently alter MMIO behavior for link training, packet scheduling, audio, CRC, or power-management paths.
- Fields named `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, `*_LOCK`, `*_DISABLE`, and `*_STATUS` imply hardware side effects or polling protocols, but this header does not encode those protocols.
- Several repeated generic packet controls cover packets 0-14. Off-by-one mistakes in packet number, line register, immediate-send bit, or double-buffer pending bit can target the wrong HDMI/VPG packet slot.
- High-bit masks such as `0x80000000L`, wide masks such as `0xFFFF0000L`, and full-width payload masks rely on 32-bit register semantics. Consumers should avoid signedness or widening assumptions when composing values.
- Memory power fields for AFMT, VPG, and DME blocks expose force/state bits, but required power-domain sequencing is outside this header.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the earlier `VPG2` generic packet access/data, frame update, immediate update, status, memory power, and ISRC fields that precede the visible `VPG2_VPG_MPEG_INFO0/1` definitions.
- Next chunk is needed to complete `DIG3_HDMI_GENERIC_PACKET_CONTROL10`, specifically the remaining `HDMI_GENERIC10_EN_DB_PENDING_MASK` through `HDMI_GENERIC14_EN_DB_PENDING_MASK` fields and the following `DIG3` blocks.
- Later chunks are needed for the rest of `DIG3`, likely including HDMI DB/ACR, AFMT, TMDS, lane, and DP3 definitions that mirror the complete DIG2/DP2 pattern visible here.
- File-level header guard, license text, generation metadata, and earlier/later register families are outside this chunk.
- The companion DCN 3.0.0 offset header is required to map these field definitions to actual MMIO offsets.
- Driver call sites outside this header are required to determine active use, legal field values, read-only/write-only behavior, write-one-to-clear semantics, and required polling or delay sequences.


### chunk_123a1c16631c_0019 lines 44405-46833

# Chunk Research: chunk_123a1c16631c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 44405-46833

## Scope and Role

This chunk is a generated AMD DCN 3.0.0 register-field shift/mask header slice. It contains preprocessor constants only: visible entries are `#define` macros for register field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no C functions, structs, variables, inline helpers, branches, loops, or executable statements in this range.

The range starts in the tail of `DIG3_HDMI_GENERIC_PACKET_CONTROL10`, then completes the remaining `DIG3` HDMI/TMDS/back-end field masks, covers the `DP3` DisplayPort block, covers `VPG4`, `AFMT4`, `DME4`, and most of `DIG4`, and ends at the end of `DP4_DP_MSO_CNTL`. The next `DP4_DP_MSO_CNTL1` register begins immediately after the chunk.

## Visible APIs and Register Surfaces

The exported API surface is the macro namespace consumed by AMDGPU display register access code. Visible macro families include:

- `DIG3_HDMI_GENERIC_PACKET_CONTROL10` tail masks for generic packet double-buffer pending bits 10-14.
- `DIG3_HDMI_DB_CONTROL`, `DIG3_HDMI_ACR_*`, `DIG3_AFMT_CNTL`, `DIG3_DIG_BE_*`, `DIG3_TMDS_*`, `DIG3_DIG_VERSION`, `DIG3_DIG_LANE_ENABLE`, and `DIG3_FORCE_DIG_DISABLE`, describing HDMI double-buffering, HDMI audio clock regeneration CTS/N values, audio-format clock gate/status, DIG back-end source/mode/HPD selection, TMDS sync/control/DC-balancer/pattern generation, lane enables, and forced DIG disable.
- `DP3_DP_*` field macros for DisplayPort link control, pixel format, MSA colorimetry/misc/timing, stream control, steering FIFO, video timing and M/N values, link framing, VBID, interrupts, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N, Multi-Stream Encoding rate and slot allocation, MSO controls, DSC controls, metadata transmission, ALPM, GSP8-GSP11 controls, and generic packet double-buffer status.
- `VPG4_VPG_*` macros for generic packet access/data, GSP frame and immediate update control, generic status, memory power control, ISRC access/data, and MPEG infoframe payload registers.
- `AFMT4_AFMT_*` macros for VBI/audio packet controls, HDMI/DP audio infoframe payload words, IEC 60958 channel-status words, audio CRC control/result, audio ramp generation, AFMT status, audio source control, infoframe control, and AFMT memory power state.
- `DME4_DME_*` macros for dynamic metadata engine control and memory power control.
- `DIG4_*` macros for DIG front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, HDMI general control, HDMI double-buffering, HDMI ACR status, AFMT clock control, DIG back-end controls, TMDS controls, lane enables, and force-disable.
- `DP4_DP_*` macros through `DP4_DP_MSO_CNTL`, structurally parallel to the early `DP3` DP block for link, stream, DPHY, secondary-data, audio, MSE, status, MSA timing, and MSO primary controls.

## Control Flow

There is no local control flow. Runtime behavior is indirect: external AMDGPU display code includes this header, selects companion register offset macros from address headers, and uses these shift/mask definitions to compose, update, or decode 32-bit memory-mapped register values.

The implied operational flows are hardware programming sequences outside this chunk: HDMI/AFMT setup, TMDS configuration, DisplayPort link training, packet scheduling, audio timestamp/M/N programming, MST/MSE slot allocation, DSC/MSO setup, ALPM configuration, generic packet double-buffer commits, and CRC/status polling. This header only supplies the bit layout constants needed by those flows.

## State and Data Model

All state represented here is hardware register state. The chunk itself has no mutable software state and performs no initialization.

Each `__SHIFT` macro gives the least-significant bit of a named field. Each `_MASK` macro gives the occupied bit range in a 32-bit register word. Repeated patterns expose single-bit enables/status flags, small enumerated selectors, full or partial payload words, counters, line numbers, M/N audio and video timing values, CRC results, lane enables, secondary packet controls, and memory power states.

Important visible hardware state groups are:

- HDMI and TMDS state for DIG3/DIG4: packet double-buffer pending/taken/lock/disable flags, ACR CTS/N values for 32/44/48 kHz families and status readback, HDMI control/status bits, generic packet enables and line scheduling, GC/color-depth controls, TMDS control characters, DC balancing, sync patterns, and test-pattern generation.
- DIG routing and link state: front-end source selection, pixel mode/rate controls, back-end DIG enable/status, mode selection, HPD selection, lane enable masks, FIFO status, CRC output controls/results, and force-disable bits.
- DisplayPort state for DP3/DP4: link-rate/lane/framing fields, stream enable/status, pixel encoding and component depth, MSA timing/colorimetry/misc/VBID fields, video M/N values, DPHY training/scrambler/CRC/fast-training controls, and interrupt/status bits.
- Secondary data packet state: stream/audio/GSP/metadata send controls, pending/deadline status, line references and line numbers, framing windows, collision/audio mute state, packet coding/version/channel-count fields, and generic packet update status.
- MST/MSO/MSE state: MSE rate numerator/denominator, update pending flags, SAT source and slot-count fields with matching status readbacks, link timing, blank/timestamp/zero-encoder controls, MSO number of SST links, and secondary packet enables.
- Audio and AFMT state: AFMT clock enable/status, audio packet controls, IEC 60958 status words, audio infoframe payload fields, ramp generator settings, CRC controls/results, source selection, and AFMT memory power.
- VPG/DME state: packet memory access/data windows, GSP frame/immediate update controls, ISRC/MPEG payload fields, generic packet status, and memory power controls.

## Dependencies

This chunk has no direct dependency beyond C preprocessing, but the macros are meaningful only as part of the generated AMD register-header contract:

- Companion DCN 3.0.0 register address headers provide the actual register offsets for the names whose fields are described here.
- AMDGPU display code relies on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when using generated register lists and `REG_GET`/`REG_SET`/`REG_UPDATE`-style helpers.
- Numeric values depend on AMD's ASIC register database for DCN 3.0.0. This `_sh_mask` header does not include reset values, access modes, enumerated meanings, or programming order requirements.
- Conceptual dependencies include HDMI/DP packet formats, DisplayPort link training and MSA timing, TMDS encoding, HDMI ACR audio clocking, IEC 60958 channel status, DP secondary data packet scheduling, MST/MSO/MSE allocation, DSC, ALPM, and AMD DCN display pipe routing.

## Risks and Invariants

- This is hardware ABI metadata. A wrong bit position or mask can silently program the wrong field, fail to set a required control, clear unrelated bits, or misread a hardware status.
- `__SHIFT` and `_MASK` pairs must remain aligned. For example, a field shifted to bit 16 must have a mask beginning at bit 16 with the correct width.
- Macro names are API. Renaming or deleting a generated macro can break consumers even if the numeric value is unchanged.
- DIG3/DIG4 and DP3/DP4 blocks are largely mirrored instance families. Differences should be assumed intentional only if they match the ASIC source database; otherwise missing fields or nonparallel masks are suspicious.
- Read/status fields and write/control fields are not distinguished by this chunk. External code must know which fields are read-only, write-one-to-clear, latched, double-buffered, or timing-sensitive.
- Double-buffer and update-pending fields (`*_DB_*`, `*_UPDATE*`, `*_PENDING*`, `*_TAKEN*`) imply sequencing constraints that are not visible here. Incorrect use can race packet updates or hardware vertical-update windows.
- DPHY, link-training, scrambler, CRC, DSC, ALPM, MSO, and MSE fields affect live link behavior. Incorrect writes can disrupt display output or audio/metadata delivery.
- Memory power fields for VPG, AFMT, and DME expose power-gating state/control but this slice does not show allowed transitions or polling requirements.
- Several fields represent reserved, debug, test, or status-like hardware behavior by naming convention only; software should not infer safe write behavior from mask availability.

## Unresolved Cross-Chunk References

- `DIG3_HDMI_GENERIC_PACKET_CONTROL10` begins before line 44405. This chunk only includes masks for `HDMI_GENERIC10_EN_DB_PENDING` through `HDMI_GENERIC14_EN_DB_PENDING`; earlier shifts and masks for the same register are in the previous chunk.
- The full `DIG3` display/HDMI/VPG/AFMT context begins before this range. This slice only shows the end of the DIG3 HDMI generic packet controls and later DIG3 back-end/TMDS/DP3 sections.
- `DP4_DP_MSO_CNTL1` starts immediately after line 46833, followed by `DP4_DP_DSC_CNTL` and later DP4 secondary-packet controls. The corresponding DP3 versions are visible in this chunk, but the DP4 continuation is outside this range.
- Register offsets, reset values, field enumerations, legal state transitions, and access permissions are not present in this `_sh_mask` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.


### chunk_af5c8578ab32_0020 lines 46834-49228

# Chunk Research: chunk_af5c8578ab32_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 46834-49228

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains only preprocessor constants for hardware bitfields, using the naming pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, include directives, or executable C statements in this range.

The requested range contains 2,175 `#define` lines across 202 visible register groups: 1,088 shift macros and 1,087 mask macros. The one-definition imbalance is caused by the final partial `BL_PWM_CNTL` register, where only `BL_ACTIVE_INT_FRAC_CNT__SHIFT` is visible before the chunk ends.

The slice begins in the late `DP4` DisplayPort block at `DP4_DP_MSO_CNTL1`, covers the full `DIG5` pipeline instance and the full `DP5` DisplayPort instance, then enters DCIO link/panel infrastructure through `DC_GENERICA`, `DC_GENERICB`, `UNIPHY[A-F]`, `LVTMA_PWRSEQ_*`, and the first field of `BL_PWM_CNTL`.

## APIs And Exports

The API surface is compile-time register-field metadata consumed by AMD display register helpers. The macros do not access hardware by themselves; they supply bit positions and masks for read-modify-write, field extraction, polling, and acknowledgement code elsewhere.

Major macro families visible in this chunk:

- `DP4_*` tail fields: MSO secondary-packet enable bits, DSC mode/slice-width controls, generic secondary packet send/pending/deadline/line controls, double-buffer status, MSA/VBID override bits, metadata transmission, DSC bytes-per-pixel, ALPM sleep/standby controls, and GSP8-GSP11 send/line/status masks.
- `VPG5_*`: video packet generator instance 5 fields for generic packet access/data, frame and immediate update controls for generic stream packets 0-11, generic status, memory power control, ISRC data access, and MPEG info payload bytes.
- `AFMT5_*`: audio formatter instance 5 fields for VBI/audio packet enables, HDMI audio infoframe payload bytes, IEC 60958 channel-status words, audio CRC control/result, ramp controls, AFMT status, audio source select, infoframe control, and AFMT memory power state.
- `DME5_*`: display metadata engine controls, including enable, output select, input pixel format select, metadata line/field/ubuf controls, dynamic metadata mode, memory power, and clock gate disable.
- `DIG5_*`: digital encoder instance 5 fields for front-end selection, stereosync/start controls, Dolby Vision and symbol-clock/TMDS input controls, output CRC, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packets, guard-band and data-island controls, AFMT and TMDS back-end controls, lane enable, version, and forced disable.
- `DP5_*`: DisplayPort instance 5 fields for link count/rate, pixel format, MSA colorimetry/misc/timing/VBID, stream control and interrupts, steer FIFO, DPHY training/symbol/scrambler/PRBS/CRC/MST/FEC/fast-training controls, secondary data/audio/framing/timestamp packets, MST MSE rate/slot allocation and status, MSO controls, DSC, metadata transmission, ALPM, GSP8-GSP11, and DB controls.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, and `DC_REF_CLK_CNTL`: generic DCIO output, enable, mask, and clock/reference-clock selection fields.
- `UNIPHY[A-F]_*`: repeated PHY link-control and channel-crossbar fields for pixel-valid reset, minimum low duration, per-channel inversion, lane stagger delay, HPD-gated link enable mask, channel source selection, and crossbar link enable.
- `DCIO_WRCMD_DELAY` and `DC_PINSTRAPS`: write-command delay fields for DCRXPHY/ZCAL/UNIPHY and static pinstrap fields for audio, connectivity, CCBYPASS, and SMS enable.
- `LVTMA_PWRSEQ_*` and partial `BL_PWM_CNTL`: panel power-sequencer enable/target/current-state/done/delay/reference-divider controls plus the first visible backlight PWM active counter field.

## Control Flow

There is no software control flow in the chunk. The ordering is generated hardware-description order, separated by comments naming registers and address blocks.

The field names imply several hardware programming flows that live outside this header:

1. `VPG5`, `AFMT5`, `DME5`, and `DIG5` fields are programmed as part of enabling a digital output stream, packet generation, audio infoframes, metadata, test patterns, and TMDS/HDMI back-end behavior.
2. `DP5` fields support DisplayPort link setup, link training, stream timing, M/N audio and video parameters, secondary packet scheduling, MST slot allocation, MSO, DSC, metadata, and ALPM transitions. Status, pending, and deadline fields imply external polling or acknowledgement loops.
3. `UNIPHY[A-F]` and `DCIO_*` fields are used when selecting physical link routing, applying resets or timing delays, and enabling link output after crossbar and per-channel settings are ready.
4. `LVTMA_PWRSEQ_*` and `BL_PWM_*` fields participate in panel power and backlight sequencing, including target state, current state, done status, reference dividers, delays, and PWM duty/period programming.

Any legal value checks, lock/update ordering, write-one-to-clear behavior, waits, retries, or register side-effect handling are implemented by driver code and hardware documentation outside this chunk.

## State And Data Semantics

The macros describe packed fields in 32-bit MMIO registers. They are immutable C preprocessor constants; mutable state is the underlying DCN hardware register file.

Common state patterns visible in the line range:

- One-bit control/status fields: enable, reset, lock, disable, override, polarity, pending, taken, clear, acknowledged, active, done, and interrupt/status flags.
- Packed numeric fields: line numbers, timing totals/start/sync/size values, audio N/M and CTS values, byte payload fields, CRC values, packet periods, MST slot counts, DSC slice width and bytes-per-pixel, power-sequence delays, PHY delay settings, lane stagger delay, and backlight PWM active count.
- Repeated packet state: `VPG5_VPG_GSP_FRAME_UPDATE_CTRL`, `VPG5_VPG_GSP_IMMEDIATE_UPDATE_CTRL`, `DP[4-5]_DP_SEC_CNTL2` through `7`, `DP[4-5]_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DIG5_HDMI_GENERIC_PACKET_CONTROL*` expose send, pending, line selection, any-line, continuous-send, and deadline/status bits across packet indices.
- Repeated hardware instances: `DIG5`, `DP5`, and `UNIPHY[A-F]` mirror fields seen in sibling instance blocks elsewhere in the same generated file, so generated parity across instances is part of the implicit contract.
- Handshake and double-buffer fields appear in `DP[4-5]_DP_DB_CNTL`, `DP[4-5]_DP_GSP_EN_DB_STATUS`, `DIG5_HDMI_DB_CONTROL`, VPG update controls, LVTMA status, and the partial PWM block; these should be treated as hardware state machines, not simple memory variables.

## Dependencies And Integration

This chunk depends on the companion generated DCN 3.0 register-address header for the actual MMIO offsets. This file provides only field masks and shifts; register addresses, base indices, register lists, and access wrappers are outside the requested range.

Observed include sites for `dcn_3_0_0_sh_mask.h` include DCN30/DCN302 DMUB, IRQ service, clock manager, GPIO, hardware translation/factory, and resource code under `sources/linux/drivers/gpu/drm/amd/display/`. Those consumers typically combine these macros with AMD display helper macros such as register read/write, field update, and field get operations.

The naming convention is the integration contract:

- A register address macro such as `mmDP5_DP_LINK_CNTL` or `mmDIG5_HDMI_CONTROL` comes from an offset/header table outside this chunk.
- A field name such as `DP_LINK_RATE` or `HDMI_PACKET_GEN_VERSION` is paired with `__SHIFT` and `_MASK` constants from this file.
- Driver code performs the actual read-modify-write, polling, acknowledgement, or table initialization.

The visible address-block comments also tie the groups to hardware regions: `dce_dc_dio_dig5_vpg_vpg_dispdec`, `dce_dc_dio_dig5_afmt_afmt_dispdec`, `dce_dc_dio_dig5_dme_dme_dispdec`, `dce_dc_dio_dig5_dispdec`, `dce_dc_dio_dp5_dispdec`, and `dce_dc_dcio_dcio_dispdec`.

## Risks

- Incorrect shift or mask constants compile cleanly but can program the wrong hardware bits, causing display link failures, packet corruption, audio/metadata issues, PHY routing errors, panel power sequencing failures, or broken backlight behavior.
- This range starts after earlier `DP4` definitions and ends inside `BL_PWM_CNTL`. Treating the chunk boundaries as register-family boundaries would miss required context and produce an incomplete register map.
- Many visible fields are handshake-like (`*_PENDING`, `*_TAKEN`, `*_TAKEN_CLR`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, `*_DEADLINE_MISSED`, `*_STATUS`, `*_DONE`). Consumers must preserve the hardware-defined semantics for reads, writes, clears, and polling.
- DisplayPort fields span protocol-sensitive areas such as link training, MST/MSE, MSO, DSC, secondary packets, metadata, and ALPM. The masks do not encode legal values or sequencing constraints.
- HDMI/AFMT/VPG packet fields expose many byte lanes and per-packet controls. A field-width or line-number mismatch can silently produce malformed infoframes or stale packet updates.
- Repeated instance blocks are vulnerable to generator drift. `DIG5`/`DP5` should align with sibling `DIG0-4`/`DP0-4` and any following instances; `UNIPHYA-F` should remain mechanically identical except for the instance prefix.
- High-bit masks such as `0x80000000L` use an `L` suffix. Linux builds normally handle these constants as intended, but downstream arithmetic should avoid relying on signed interpretation.

## Unresolved Cross-Chunk References

- The chunk begins at `DP4_DP_MSO_CNTL1`; earlier `DP4` link, DPHY, stream, MSA, MSE, and `DP4_DP_MSO_CNTL` definitions are before line 46834 and are required for a complete DP4 register-family report.
- `BL_PWM_CNTL` is incomplete in this chunk. Its remaining shifts and masks, plus `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, and later DCIO/GSL/soft-reset or GPIO-related fields, continue after line 49228.
- Companion register address definitions, base indices, and generated register lists are outside this `*_sh_mask.h` slice, so this chunk alone cannot map fields to numeric MMIO addresses.
- Runtime users and sequencing code are outside the range. The report can identify likely consumers and hardware flows from names, but cannot prove exact ordering or side-effect rules without driver code or hardware documentation.
- Cross-instance consistency for `DIG5`, `DP5`, and `UNIPHY[A-F]` requires comparison with neighboring chunks that define sibling instances and with generated headers from adjacent DCN generations.


### chunk_c37859291277_0021 lines 49229-51631

# Chunk Research: chunk_c37859291277_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 49229-51631

## Scope

This chunk is a generated DCN 3.0.0 AMD display register bitfield header slice. It contains only preprocessor constants: `#define` macros for register field shifts and masks. There are no C functions, types, executable statements, or runtime branches in this range.

The requested range starts in the middle of the `BL_PWM_CNTL` macro group and ends in the middle of the `DSCC2_DSCC_PPS_CONFIG17` macro group. Within the range there are 2,166 visible `#define` lines covering backlight PWM, DCIO GPIO/pad controls, DSC compressor instances 0-2, and DSC perfmon instances 21-22.

## APIs And Data Defined

- Public macro API shape is consistent across the chunk: `REGISTER__FIELD__SHIFT` gives the bit offset and `REGISTER__FIELD_MASK` gives the corresponding register bit mask.
- Backlight/DCIO setup at the start includes `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, `BL_PWM_GRP1_REG_LOCK`, `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, and `DCIO_SOFT_RESET`.
- `dce_dc_dcio_dcio_chip_dispdec` begins at line 49314 and defines GPIO masks, output values, output enables, and readback/status fields for generic GPIOs, DDC1-DDC6, DDCVGA, genlock/swaplock, HPD1-HPD6, panel power sequencing pins, pad strength, AUX pad controls, RX enable, pull-up enable, and AUX/I2C pad power-good bits.
- `dce_dc_dsc0_dispdec_*` begins at line 50328 and defines DSC top, DSCCIF, DSCC, and DC perfmon macros for DSC instance 0. This includes clock/debug control, input underflow and format fields, PPS configuration registers 0-22, memory power control, error/statistics registers, fullness-level registers, debug bus rotate controls, and `DC_PERFMON21_*`.
- `dce_dc_dsc1_dispdec_*` begins at line 50861 and repeats the same DSC/DSCC structure for instance 1 plus `DC_PERFMON22_*`.
- `dce_dc_dsc2_dispdec_*` begins at line 51383 and includes DSC top, DSCCIF, DSCC config/status/interrupt fields, and PPS config 0 through the visible part of config 17 for instance 2.
- The DSC PPS fields map standard DSC picture parameter concepts into bitfields: version, PPS identifier, line buffer depth, bits per component/pixel, chunk size, picture and slice dimensions, initial delays/offsets, scale intervals, BPG offsets, RC model size, RC thresholds, and range min/max QP plus range BPG offsets.

## Control Flow

There is no direct control flow in this chunk. The macros are consumed by other AMDGPU display code through register access helpers that compose field values with masks and shifts.

The implied configuration flow is hardware-register oriented:

- Backlight code can program PWM duty/period, fractional enable, PWM enable, update delay, and grouped register locking using the `BL_PWM_*` macros.
- DCIO code can select pad ownership/masking, drive or read GPIO values, enable outputs, configure HPD behavior, control DDC/AUX electrical parameters, and observe AUX/I2C power readiness.
- DSC code can enable clocks, configure DSCCIF input format and dimensions, program DSCC compression parameters and PPS payload fields, monitor double-buffer update pending state, enable/observe overflow or underflow interrupts, and read compression error/fullness counters.
- Perfmon code can select counted events, counter control modes, run/stop conditions, interrupt enables/status/ack bits, state selectors, and high/low counter-value windows.

## State And Data Effects

- The header itself has no storage or side effects. Its only state contribution is compile-time constants.
- Runtime state affected by consumers includes display GPIO pad state, HPD detection, DDC/AUX routing and electrical tuning, panel/backlight sequencing, DCIO soft resets, DSC compressor configuration, DSC memory power state, DSC error/fullness observability, and DC perfmon counter state.
- Several fields represent status or pending state rather than configuration, such as `*_RECV`, `*_Y`, `*_ALL_PWR_OK`, `DSCC_DOUBLE_BUFFER_REG_UPDATE_PENDING`, DSCC overflow/underflow occurred bits, `PERFCOUNTER_ACTIVE`, `PERFCOUNTER_INT*_STATUS`, and `PERFMON_CNTOFF_INT_STATUS`.
- Several fields are write/control bits that likely require ordering around hardware update points, such as `BL_PWM_GRP1_REG_LOCK`, `BL_PWM_GRP1_UPDATE_AT_FRAME_START`, soft reset bits, DSC clock enables, underflow recovery/interrupt enables, DSCC memory power force/disable bits, and perfmon interrupt acknowledgements.

## Dependencies

- This file depends on the companion generated register address header for the same IP block. These macros identify bit positions only; callers also need register address macros to issue MMIO reads and writes.
- Consumers generally depend on AMDGPU/DC register helper macros such as field get/set/update wrappers, but those helpers are outside this chunk.
- Semantic correctness depends on the DCN 3.0.0 ASIC register specification that generated this header. The chunk itself does not explain reset values, access type, write-one-to-clear behavior, timing requirements, or legal enum values.
- The repeated DSC instance macro families depend on consistent instance numbering across adjacent address and mask headers: DSC0 pairs with `DSCC0_*` and `DC_PERFMON21_*`, DSC1 pairs with `DSCC1_*` and `DC_PERFMON22_*`, and DSC2 begins here without its perfmon block in this range.

## Risks And Invariants

- This is generated hardware interface data; manual edits are high risk. A wrong shift or mask silently directs consumers to the wrong hardware bits.
- Every `__SHIFT` must match its corresponding `_MASK`. For multi-bit fields the mask width must also match valid hardware encoding width; for example PPS dimensions use 16-bit halves, interrupt groups use low status bits and high interrupt-enable bits, and perfmon counter selectors occupy packed fields.
- Macro naming is part of the API. AMDGPU display code commonly builds field names by convention, so renaming a register or field macro can break compile-time register table initializers even if numeric values are unchanged.
- The DCIO GPIO groups pack multiple physical pins into one register. Off-by-one shifts in these groups can cross-wire HPD, DDC, AUX, or power-sequence pins and cause display detection, link training, or panel power regressions.
- Status and acknowledge masks are adjacent in perfmon and interrupt-control registers. Confusing `*_STATUS`, `*_ACK`, `*_INT_EN`, and `*_OCCURRED` fields can produce missed interrupts or uncleared sticky status.
- The chunk starts after `BL_PWM_CNTL__BL_ACTIVE_INT_FRAC_CNT__SHIFT`; the visible `BL_PWM_CNTL` group is incomplete. The chunk also ends before all `DSCC2_DSCC_PPS_CONFIG17` masks and before later DSCC2 PPS registers, so local validation of those groups is incomplete.

## Unresolved Cross-Chunk References

- The beginning of `BL_PWM_CNTL` is immediately before this chunk, including at least `BL_PWM_CNTL__BL_ACTIVE_INT_FRAC_CNT__SHIFT`.
- Preceding LVTMA power-sequence macros set context for the visible backlight PWM fields and are outside the requested range.
- The rest of `DSCC2_DSCC_PPS_CONFIG17` follows after line 51631, including the visible field's remaining masks and later PPS range entries.
- DSCC2 memory power, error/fullness/statistics, debug, and perfmon macro families are not visible here and must be resolved in later chunks.
- Actual register addresses, generated register lists, field access helpers, and runtime AMDGPU/DC call sites are outside this header slice.


### chunk_9640c70ebe60_0022 lines 51632-54108

# Chunk Research: chunk_9640c70ebe60_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 51632-54108

## Overview

This chunk is part of a generated AMD DCN 3.0.0 register shift/mask header. It contains no functions or executable branches; its API is a set of preprocessor constants that describe bit positions and bit masks for display stream compression, display perfmon, and writeback/color-pipeline registers. Register access code elsewhere combines these `__SHIFT` and `_MASK` macros with register address macros from sibling headers to read, write, or update hardware fields.

The range starts inside `DSCC2_DSCC_PPS_CONFIG17`, containing only the final three masks for QP range 4. It then covers the tail of DSC slice/compressor instance 2, full generated blocks for DSC/DSCC instances 3 through 5 and their perfmon blocks, the writeback 0 top-level control block, writeback perfmon 27, and the beginning of the DWB color-processing block through `DWB_OGAM_RAMB_END_CNTL1_R`. The range ends before the matching `DWB_OGAM_RAMB_END_CNTL2_R` and RAMB offset/region registers.

## APIs And Register Families

- `DSCC2_*`, `DSC_TOP3/4/5_*`, `DSCCIF3/4/5_*`, and `DSCC3/4/5_*` expose display stream compression control and status fields. The visible fields include DSC top control/debug bits, DSCC interface slice dimensions and muxing, DSCC configuration/status/interrupt fields, PPS programming registers, memory power controls, squared-error counters, max-absolute-error counters, and rate buffer fullness counters.
- `DSCC*_DSCC_PPS_CONFIG*` defines DSC picture parameter set fields: version and identifier fields, line/buffer/chunk/slice dimensions, bits-per-pixel, block prediction, offset/scale parameters, delay/final-offset values, flatness and RC model settings, native 4:2:2/4:2:0 flags, and range table entries `RANGE_MIN_QP*`, `RANGE_MAX_QP*`, and `RANGE_BPG_OFFSET*`.
- `DC_PERFMON23` through `DC_PERFMON27` define performance-counter control, counted-value selection, counter state, global perfmon control, interrupt/misc flags, counter-value low, and high/low readback fields. Instances 23-26 are paired with DSC instances 2-5; instance 27 is paired with writeback 0.
- `DWB_*` top-level macros define writeback enable/clock gating, DWB memory power for output FIFO and OGAM LUT memories, frame-capture mode, crop/window/source sizes, update lock/pending state, CRC control/masks/values, output format/denorm/min/max, MMHUBBUB backpressure tracking, host-read rate control, overflow interrupt/status/counters, and soft reset.
- `DWB_HDR_MULT_COEF`, `DWB_GAMUT_REMAP*`, and `DWB_OGAM*` define writeback color-processing fields: HDR multiplier, gamut remap mode and coefficient format, two sets of packed 16-bit gamut-remap matrix coefficients, OGAM mode/select/current state, LUT index/data/control, and piecewise-linear RAM A and RAM B region metadata.
- `DWB_OGAM_RAMA_REGION_0_1` through `DWB_OGAM_RAMA_REGION_32_33` each pack two region descriptors. For each pair, the first region uses low bits for LUT offset and segment count, and the second region uses the upper half with the same 9-bit offset and 3-bit segment-count pattern.

## Control Flow

There is no local control flow in this chunk. The generated macros form data consumed by DRM display register helpers. Typical caller flow is:

1. Select a register address from the matching DCN 3.0.0 address header or a higher-level `reg` table.
2. Use a `__SHIFT` macro to align a field value and the corresponding `_MASK` macro to clear or isolate the field.
3. Read, write, or read-modify-write the hardware register through AMDGPU/DC register access helpers.

The meaningful sequencing in the header is structural rather than executable. DSC instances repeat in order: DSC top, DSCCIF, DSCC, PPS, error/rate counters, then DC perfmon. The DWB section similarly groups top-level writeback controls, perfmon controls, then DWB color-processing controls. The partial line boundaries mean this chunk cannot independently describe the complete `DSCC2_DSCC_PPS_CONFIG17` or `DWB_OGAM_RAMB` API.

## State And Data

The chunk defines compile-time constants for hardware register state. There are 2133 `#define` lines in the requested range: 1065 shift constants and 1068 mask constants. The data domains include:

- DSC compressor programming state: PPS fields, line/slice dimensions, rate-control thresholds, flatness/QP range tables, mode flags, interrupt/status bits, and compression-quality/error counters.
- Perfmon state: event selection, counted-value type, increment/run/stop/restart/interrupt modes, counter active/state bits, counter value snapshots, and interrupt ack/mask controls.
- DWB top-level state: enable and clock gating, memory power state, frame-capture/cropping parameters, update synchronization, CRC generation, overflow reporting, output clamping/formatting, backpressure counters, and soft reset.
- DWB color state: HDR multiplier, gamut remap matrix banks A/B, OGAM LUT access controls, RAM A and RAM B PWL start/end/base/slope/offset fields, and RAM A region tables.

Several bit-layout invariants are visible:

- Most field names come in exact shift/mask pairs under the same register prefix. Code generation or table consumers likely assume this naming convention.
- Full-width counters and data fields use `0xFFFFFFFFL`; packed two-field registers commonly use low 16 bits and high 16 bits.
- DSCC range-table registers pack two QP ranges per register using 5-bit min, 5-bit max, and 6-bit BPG offset fields at bit positions `0`, `5`, `10`, `16`, `21`, and `26`.
- Perfmon control fields reserve high selector bits such as `PERFCOUNTER_CNTL_SEL` and `PERFCOUNTER_CNTL2_SEL` at bits 29-31.
- DWB OGAM region-pair registers pack offsets at bits `0` and `16`, segment counts at bits `12` and `28`, leaving gaps that callers must preserve.

## Dependencies

- This header depends on the sibling generated register address header for the actual register addresses. The macros here only describe field layout, not MMIO offsets.
- AMD display code in the DCN/DM stack depends on these names through register-field tables and helper macros that use `REG_FIELD`, `REG_SET`, `REG_GET`, `REG_UPDATE`, or equivalent generated field descriptors.
- DSCC and DSC PPS users depend on DSC programming code that computes PPS values, range table entries, native 4:2:2/4:2:0 mode flags, rate-control offsets, and error/statistics reads.
- Perfmon macros depend on display perfmon setup and readback code that selects events, controls counter run modes, handles interrupts/acks, and reads high/low counter values in the correct order.
- DWB macros depend on writeback programming code for capture mode, output format, CRC/debug reads, overflow handling, MMHUBBUB backpressure diagnostics, gamut remap, and output gamma LUT programming.
- Hardware semantics are external to this generated header. The header records bit layout for DCN 3.0.0, but it does not validate field values, ordering constraints, reset values, or side effects.

## Risks

- This is hardware-facing generated data. A wrong shift or mask can silently program the wrong hardware field, corrupt DSC bitstreams, misconfigure writeback, or make perf counters report misleading data.
- The macros are untyped constants and do not validate input widths. Callers that shift/mask manually or pass over-wide values can truncate fields without diagnostics.
- Partial-register updates are risky for status and interrupt fields. Fields such as overflow ack/mask/status, DSCC interrupt control/status, and perfmon interrupt ack/status may have write-one-to-clear or read-sensitive behavior that is not expressible in this header.
- Register instance numbers are easy to confuse. `DSCC3/4/5` and `DC_PERFMON24/25/26` repeat nearly identical layouts, while `DC_PERFMON23` belongs to the tail of the prior DSC instance and `DC_PERFMON27` belongs to DWB.
- The line range cuts across generated register groups. A merger that treats this chunk as complete would miss the first half of `DSCC2_DSCC_PPS_CONFIG17` and the continuation of RAMB OGAM registers after `DWB_OGAM_RAMB_END_CNTL1_R`.
- DWB color registers contain many repeated channel-specific and region-pair names. Copy/paste errors between `R`, `G`, `B`, RAM A, and RAM B fields could produce visually subtle color errors.
- Some masks intentionally include gaps between fields. Reconstructing masks from apparent field widths instead of using the generated constants could clobber reserved bits.

## Unresolved Cross-Chunk References

- `DSCC2_DSCC_PPS_CONFIG17` begins before line 51632. This chunk only sees `RANGE_MIN_QP4_MASK`, `RANGE_MAX_QP4_MASK`, and `RANGE_BPG_OFFSET4_MASK`; the shifts and QP3 fields are in the previous chunk.
- Earlier DSCC2/DSC2/DSCCIF2 definitions and the corresponding address-block opening are outside this range. This chunk only contains the tail of instance 2 plus its perfmon 23 block.
- `DWB_OGAM_RAMB_END_CNTL2_R`, `DWB_OGAM_RAMB_OFFSET_*`, RAMB region tables, and any later DWB color-processing macros continue after line 54108.
- The actual register-address macros, reset values, access attributes, and generated register lists are not in this shift/mask header chunk.
- Driver call sites that program these fields are outside this chunk, so side-effect semantics such as interrupt clearing, update-lock timing, LUT write sequencing, and safe readback order must be confirmed in the relevant AMD display source files.


### chunk_48a8176953fd_0023 lines 54109-56635

# Chunk Research: chunk_48a8176953fd_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 54109-56635

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or standalone APIs are declared here. The visible definitions describe bit positions and masks for DWB OGAM RAMB, MPC MPCC compositor instances, and MPC MPCC OGAM instances.

The requested range starts in the middle of the wider DWB OGAM RAMB register group and ends at the beginning of the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` definition, so both ends have cross-chunk context.

## APIs And Data Defined

- Defines `__SHIFT` and `_MASK` constants for the tail of `DWB_OGAM_RAMB_*`: `END_CNTL2_R`, per-channel `OFFSET_{B,G,R}`, and paired region descriptors `REGION_0_1` through `REGION_32_33`.
- Defines six complete MPCC address blocks, `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc5_dispdec`, with repeated register fields for:
  - top/bottom input selection and OPP routing: `MPCC_TOP_SEL`, `MPCC_BOT_SEL`, `MPCC_OPP_ID`;
  - blending control: `MPCC_MODE`, alpha blend mode, premultiplied alpha, active-overlap-only blending, background bits-per-component, bottom gain mode, global alpha, and global gain;
  - stereo/multiplex control: `MPCC_SM_*` enable, mode, frame/field alternation, forced next-frame/top polarity, and current-frame polarity;
  - update locking, top/bottom gains, background RGB/YCbCr components, OGAM memory power controls, and idle/busy/disabled status.
- Defines complete `dce_dc_mpc_mpcc_ogam0_dispdec`, `dce_dc_mpc_mpcc_ogam1_dispdec`, and `dce_dc_mpc_mpcc_ogam2_dispdec` blocks, plus the first part of `dce_dc_mpc_mpcc_ogam3_dispdec`.
- Each complete MPCC OGAM block includes OGAM mode/select/current-state controls, LUT index/data/control registers, RAMA and RAMB piecewise-linear region setup, and gamut-remap coefficient fields.
- RAMA/RAMB region descriptors are encoded in pairs: low region LUT offset at shift `0x0`, low region segment count at `0xc`, high region LUT offset at `0x10`, and high region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- Gamut remap coefficient registers pack two 16-bit coefficients per 32-bit register, using shifts `0x0` and `0x10` with masks `0x0000FFFFL` and `0xFFFF0000L`.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is indirect: display driver code includes this header, selects the appropriate register macro for a DCN 3.0 ASIC path, composes values by shifting and masking fields, and writes or reads MMIO registers through register-access helpers outside this file.

The visible constants participate in several hardware programming flows:

- MPCC composition setup chooses top and bottom inputs, associates the MPCC with an OPP, programs blend mode and alpha/gain behavior, optionally sets background color channels, and checks MPCC status.
- MPCC update-lock fields coordinate when register updates become visible to hardware.
- MPCC OGAM programming selects an OGAM RAM/LUT path, writes LUT indices/data, programs RAMA/RAMB PWL start/end/base/slope/offset/region fields, then may select the active/current OGAM state.
- Gamut remap setup programs coefficient format, mode, and the A/B coefficient banks.

The chunk itself contains only the constants needed by those flows; the sequencing, locking, polling, and error handling are unresolved outside this range.

## State And Data Effects

- The macros do not allocate storage or mutate state.
- When consumed by MMIO write helpers, these constants map software field values onto hardware register bits. Incorrect use can change display-composition state, output-pixel processing, OGAM LUT contents, gamut remap coefficients, update-lock behavior, or MPCC memory power state.
- Status masks such as `MPCC_IDLE`, `MPCC_BUSY`, `MPCC_DISABLED`, `MPCC_UPDATE_LOCKED_STATUS`, current OGAM mode/select, and OGAM memory power state are intended for reads from hardware state rather than local software state.
- RAMA/RAMB A/B banks imply double-buffered or selectable OGAM/gamut data, but this chunk only exposes field locations; the policy for selecting or swapping banks is in consuming code.

## Dependencies

- Depends on the broader generated register-header family for DCN 3.0. This file supplies shift/mask names; sibling headers normally supply register addresses, offsets, and higher-level register lists used by the driver.
- Consuming code likely uses AMDGPU/DC register helpers such as field-setting macros or generated register tables that combine a register address macro with these `__SHIFT` and `_MASK` constants.
- The semantic meaning of values written into fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, `MPCC_GAMUT_REMAP_MODE`, or memory power control fields is not encoded here; it must come from hardware specs or driver-side enums/constants.
- The repeated instance layout assumes that MPCC0-5 and MPCC_OGAM0-3 share identical field packing where corresponding macros have matching shifts and masks.

## Risks And Invariants

- This is generated hardware ABI data. Renaming, deleting, or changing a mask/shift silently breaks register programming rather than producing local compile-time logic errors.
- Line 54109 starts after earlier `DWB_OGAM_RAMB_*` start/end definitions. A merged report must avoid treating the visible DWB RAMB group as complete.
- Line 56635 ends after only the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B__...START_B__SHIFT` macro. The matching segment shift and masks continue in the next chunk, so `MPCC_OGAM3` is incomplete here.
- MPCC0-5 definitions are highly repetitive. Copy/paste or generator drift in one instance would be easy to miss; consumers may assume field parity across instances.
- Several fields are bit-packed in shared registers. Callers must preserve unrelated bits during read-modify-write operations, especially for control, update-lock, LUT-control, memory-power, region-pair, and gamut-remap coefficient registers.
- Region-pair macros encode two logical regions in one register. Off-by-one region indexing or A/B bank confusion would route LUT offsets or segment counts to the wrong hardware region.
- Masks include `L` suffixed constants and high-bit masks such as `0xFFFF0000L` and `0xFF000000L`; code using signed intermediate types could mis-handle these on unusual compilation targets.

## Unresolved Cross-Chunk References

- The beginning of the `DWB_OGAM_RAMB_*` group is before this chunk, including earlier RAMB start/base/slope and end-control definitions for B/G/R channels.
- The rest of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` and subsequent `MPCC_OGAM3` RAMB/gamut-remap definitions continue after line 56635.
- Register address definitions corresponding to these masks are outside this chunk, likely in a related DCN 3.0 offset/header file.
- Driver code that consumes these macros, including MPCC topology programming, OGAM LUT loading, gamut remap setup, update locking, status polling, and power-state handling, is outside this source range.
- Hardware documentation or generated metadata defining legal field values and side effects is not visible in this chunk.


### chunk_0a0c23454e63_0024 lines 56636-59160

# Chunk Research: chunk_0a0c23454e63_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 56636-59160

## Scope

This chunk is a generated AMD DCN 3.0.0 register field mask/shift header slice. It contains only preprocessor definitions and register-heading comments; it does not contain functions, structs, executable statements, or standalone declarations.

The range starts in the middle of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` field definitions and ends in the middle of `MPC_RMU0_SHAPER_RAMB_REGION_2_3`. Most definitions have the standard shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The values are bit positions and bit masks used by AMD display register access helpers to pack, update, and decode hardware register fields.

## APIs And Data Defined

The chunk contributes register field constants for several Display Core Next MPC/MPCC blocks:

- Tail of `MPCC_OGAM3` output gamma RAM B programming, plus gamut remap coefficient fields.
- Full `MPCC_OGAM4` and `MPCC_OGAM5` output gamma blocks, including control, LUT index/data/control, RAM A/B piecewise-linear region descriptors, offsets, start/end parameters, and gamut remap coefficients.
- `dce_dc_mpc_mpc_cfg_dispdec`, including MPC clock control, soft reset, CRC control/selection/results, perfmon enable, bypass background color, host read control, DPP and OPP/MPCC/DWB pending status, per-pipe vertical-update lock fields, and DWB0 mux selection/status.
- `dce_dc_mpc_mpc_ocsc_dispdec`, including output mux and denorm controls for outputs 0-5, shared output CSC coefficient format, and output CSC mode/coefficient fields for outputs 0-5.
- Beginning of `dce_dc_mpc_mpc_rmu_dispdec`, including RMU mux control, RMU memory power control, RMU0 shaper control, shaper offsets/scales, shaper LUT access, RAM A region layout, and the beginning of RAM B region layout.

These macros form a low-level API for later register tables. In this tree, `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` references visible fields such as `MPC_RMU0_SHAPER_CONTROL`, `MPC_RMU_SHAPER_LUT_MODE`, and `MPC_RMU_SHAPER_MODE_CURRENT` through `SF(..., mask_sh)` entries. Offset constants for the same registers live in the paired `dcn_3_0_0_offset.h` file.

## Control Flow

There is no direct control flow in this header slice. Runtime control flow appears in driver code that consumes the macros:

- Register table setup maps register names and field names into typed field/mask structures.
- MPC/MPCC programming paths select an output gamma, output CSC, output mux, denorm, CRC, shaper, or RMU operation.
- The register helpers then combine a `__SHIFT` and `_MASK` value with a desired field value, perform read-modify-write operations, or read status bits.

Hardware-visible sequencing is implied by the fields, not implemented here. Examples include update locks for pipes 0-5, `*_MODE_CURRENT` status fields that reflect latched hardware state, CRC update locking and one-shot pending status, mux status fields, soft reset bits, and RMU memory power state bits.

## State And Data Effects

The macros are compile-time constants and mutate no C state by themselves. When consumed, they describe stateful hardware registers:

- `MPCC_OGAM4`/`MPCC_OGAM5` and the tail of `MPCC_OGAM3` affect output gamma lookup tables, RAM A/B region segmentation, per-channel offsets, start/end bases, slopes, and gamut remap matrices.
- MPC config fields affect clock gating/test clock selection, soft reset of MPCC/SFR/SFT blocks, CRC capture configuration and results, bypass background color, host read throttling, pending-update status, vupdate lock registers, and DWB0 routing.
- Output CSC fields affect per-output mux routing, rate/flow-control status and error acknowledgement, denormalization clamps, output CSC coefficient format, CSC mode/current mode, and paired 16-bit matrix coefficients for A/B coefficient banks.
- RMU fields affect RMU output selection/status, memory power forcing/disabling/low-power state for RMU0-2, and RMU0 shaper LUT setup and RAM region descriptors.

Correct behavior depends on callers pairing these masks with the matching register offsets and with hardware programming sequences outside this chunk.

## Dependencies

- The file-level include guard and SPDX header are outside this chunk but make this a normal C header.
- Register offsets and base indices are not defined here; they are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`.
- Higher-level AMD display code depends on these names through generated mask/shift table macros, especially under `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/`.
- The naming convention is a dependency: generated helpers expect register and field names to match exactly between offset headers, shift/mask headers, and `SF`/`SRI` macro use sites.
- Hardware documentation or the generator that produced this file is needed to validate the numeric values; the chunk itself provides no semantic comments beyond address block and register names.

## Risks And Invariants

- The chunk boundaries are not syntactically independent. Line 56636 starts after the first field of `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B`, and line 59160 stops before the masks for `MPC_RMU0_SHAPER_RAMB_REGION_2_3`.
- Any rename, missing macro, or mismatch between a `__SHIFT` and `_MASK` constant can break register field packing at compile time or, worse, silently program the wrong hardware bits.
- Many repeated register families differ only by instance number, RAM bank, channel, or coefficient bank. Mechanical edits are high risk because small copy/paste errors can target the wrong output pipe or color channel.
- Status/current fields such as mux status, `*_MODE_CURRENT`, CRC pending/enabled bits, memory power state, and pending-update bits should not be treated as ordinary write-only configuration fields by consumers.
- The LUT and PWL region fields have tightly packed bit widths: LUT offsets are generally 9-bit, region segment counts 3-bit, start values 18-bit, start segments 7-bit, end values 16-bit, and offsets often 19-bit. Callers must clamp or validate values before packing because these macros only mask bits.
- Soft reset and memory power control fields can affect broad display hardware state. Incorrect field definitions or unsequenced use in consumers can cause display corruption, hangs, stale status reads, or lost pending updates.

## Unresolved Cross-Chunk References

- The beginning of the `MPCC_OGAM3_MPCC_OGAM_RAMB_START_CNTL_B` register is before this chunk.
- The remainder of `MPC_RMU0_SHAPER_RAMB_REGION_2_3` and later RMU shaper/RMU registers are after this chunk.
- Register address definitions, base index selection, and instance mapping are in `dcn_3_0_0_offset.h`, not in this range.
- Higher-level programming order for gamma LUTs, gamut remap, output CSC, CRC, vupdate locks, mux changes, soft resets, and RMU power sequencing is implemented in display driver source outside this header.
- The generator or hardware register specification that proves these masks and shifts correct is not visible in the requested line range.


### chunk_6a01bd3006a5_0025 lines 59161-61645

# Chunk Research: chunk_6a01bd3006a5_0025

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 59161-61645

## Scope

This chunk is a generated-style DCN 3.0.0 register shift/mask header segment. It contains only preprocessor constants, not executable functions. The exported API surface is the macro namespace used by AMD DC register access helpers to pack, mask, and extract bitfields from memory-mapped display hardware registers.

The chunk starts inside the `MPC_RMU0` region table, then covers full repeated blocks for `MPC_RMU1` and `MPC_RMU2`, DC perfmon instances 28 and 29, the AFMT/VPG/DME6 stream metadata/audio packet registers, HPO top clock control, ABM0 and ABM1, and the beginning of ABM2.

## APIs And Macro Groups

- `MPC_RMU0_*`, `MPC_RMU1_*`, and `MPC_RMU2_*`: mask/shift definitions for MPC RMU shaper LUTs, RAM A/B segmented shaper regions, and 3D LUT read/write paths. Each register field has a paired `__SHIFT` and `_MASK` macro.
- `DC_PERFMON28_*` and `DC_PERFMON29_*`: perf counter and perf monitor control/status fields. These include event select, counter value select, increment mode, run-enable, interrupt enable/status/ack, counter state, counter-off selection, high/low counter value reads, and perfmon clock enable fields.
- `AFMT6_*`: audio formatter masks for HDMI/DP audio packet controls, audio infoframe payload fields, IEC 60958 channel-status fields, audio CRC control/result, ramp/test generation, status, audio source selection, infoframe update, and AFMT memory power state.
- `VPG6_*`: generic packet and video packet generator fields, including indexed packet data bytes, frame/immediate update requests and pending bits for generic packet slots 0-14, generic conflict/lock status, VPG memory power, ISRC indexed data, and MPEG infoframe fields.
- `DME6_*`: display metadata engine control and memory power masks. Fields bind metadata to a HUBP requestor id, enable the metadata engine, select stream type, observe/clear double-buffer state, and control low-power memory state.
- `HPO_TOP_CLOCK_CONTROL`: single HPO top clock gate field, `HPO_HDMISTREAMCLK_G_GATE_DIS`.
- `ABM0_*`, `ABM1_*`, and partial `ABM2_*`: adaptive backlight management and ambient/backlight masks. These cover BL1 PWM levels, PWM ABM control, update sample rate, group register locks, ABM enable/bypass, color-space coefficient selection, ACE slopes/offsets/thresholds, HGLS read progress, histogram/luma stats, histogram result bins, sample-rate controls, and master locks.

## Control Flow

There is no direct control flow in this chunk. The implicit usage flow is driven by register clients that include this header and pair these masks with register addresses from related `*_offset.h` or register-list headers.

Typical flows represented by the fields are:

- RMU shaper/3D LUT programming: select LUT mode, program shaper offsets/scales, write LUT indices/data, choose RAM A or RAM B banks, describe 34 exponential shaper regions in packed two-region registers, and configure 3D LUT mode/read/write controls.
- Perfmon programming: select event and counted value type, enable counter operation, configure start/stop/counter-off behavior, read low/high counter values, and use interrupt status/ack masks.
- AFMT/VPG stream packet programming: write indexed generic/audio/infoframe data, request frame-synchronized or immediate packet updates, and observe pending/conflict/status bits.
- DME metadata update: configure the metadata requestor and stream type, enable the engine, and track/clear double-buffer handoff state.
- ABM programming: set ambient/user/target/current/final PWM levels, enable automatic level/duty updates, lock grouped registers for frame-start update, configure ACE and histogram/luma sampling, and read luma/histogram result registers.

## State Exposed

The macros describe several classes of hardware state:

- Configuration state: LUT modes, RAM bank select, audio layout/channel fields, metadata stream type, ABM enable/bypass, ABM ACE coefficients, thresholds, sample rates, and clock/memory power policy bits.
- Indexed data state: shaper LUT data/index, 3D LUT data/index, VPG generic packet bytes, ISRC packet bytes, MPEG infoframe bytes, audio infoframe/channel-status fields, and histogram result words.
- Synchronization state: double-buffer pending/taken bits in DME, frame/immediate update pending bits in VPG, ABM grouped register locks/update-pending bits, HGLS/ACE locks, and master-lock/ignore-master-lock fields.
- Status/interrupt state: AFMT FIFO overflow and audio-enable-change bits, audio CRC done/result bits, VPG conflict status/clear, DC perfmon counter/perfmon interrupt status and acknowledge fields, and ABM missed-frame/read-progress indicators.

## Dependencies

This header segment depends on consumers following the AMD DC register access convention: macro names encode `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, and caller code combines them with register offsets defined elsewhere. It depends semantically on the matching DCN 3.0.0 address definitions and on helper macros/functions that apply masks and shifts when reading or writing MMIO registers.

The repeated instance prefixes imply dependencies on surrounding register tables:

- `MPC_RMU0/1/2` must align with MPC RMU instance addresses from adjacent chunks/files.
- `DC_PERFMON28/29` must align with their perfmon address blocks: `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec` and `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`.
- `AFMT6`, `VPG6`, and `DME6` represent a matched stream/output instance and should be used with the corresponding instance-6 offsets.
- `ABM0/1/2` definitions map to OPP ABM address blocks and must line up with OPP/ABM register addresses and any ABM service code that assumes identical field layouts across instances.

## Risks And Edge Cases

- The chunk begins mid-register group: `MPC_RMU0_SHAPER_RAMB_REGION_2_3` has only trailing masks here, while its comment and shifts start before line 59161. A merged report must stitch this to the previous chunk before treating `MPC_RMU0` coverage as complete.
- The chunk ends mid-`ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS`. Its remaining masks and later ABM2 histogram/luma fields are outside this chunk.
- Many macros repeat identical field names under different instance prefixes. Mechanical edits or generated-regeneration mismatches can silently bind code to the wrong instance while still compiling.
- Several field names include `_MASK_MASK`, for example write-enable mask fields. This is intentional naming from a field named `*_MASK`, but it is easy for scripts or reviewers to misclassify as a duplicate suffix error.
- Several fields are write-one-to-clear or acknowledge-style by naming (`*_ACK`, `*_CLR`, `*_CLEAR`). Consumers must avoid ordinary read-modify-write patterns that accidentally clear status.
- Lock and update-pending fields (`*_REG_LOCK`, `*_UPDATE_PENDING`, `*_DB_PENDING`, `*_DB_TAKEN`) imply frame-synchronized hardware handoff. Incorrect sequencing can cause missed-frame indicators or stale readback even when the bit masks themselves are correct.
- The ABM blocks expose 17-bit PWM levels, 10-bit luma thresholds, 24-bit pixel counts, and full 32-bit histogram bins. Callers must clamp values to field width before shifting.
- Perfmon high/low value reads and `PERFMON_READ_SEL` likely require ordered reads and selected counter lanes outside this header; the macros do not enforce atomicity.

## Unresolved Cross-Chunk References

- Previous chunk: full `MPC_RMU0` shaper control, offsets/scales, RAMA definitions, RAMB start/end definitions, and the beginning of `MPC_RMU0_SHAPER_RAMB_REGION_2_3`.
- Next chunk: completion of `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS`, the rest of ABM2 histogram/luma/BL master lock definitions, and likely subsequent ABM instances or display blocks.
- Offset definitions are not present in this file segment. Any API-level conclusion about register addresses, block base addresses, or instance counts requires the matching DCN 3.0.0 offset/header chunks.
- Runtime users are outside this chunk. The report cannot confirm which of these fields are actively used by AMD DC code versus generated but unused without cross-referencing consumers.


### chunk_7f6adcd29c10_0026 lines 61646-64274

# Chunk Research: chunk_7f6adcd29c10_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 61646-64274

## Scope

This chunk is a generated AMD DCN 3.0 register shift/mask header slice. It contains only C preprocessor `#define` constants and register-name comments; it has no functions, declarations, structs, or executable statements.

The range begins in the middle of the `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` macro group and then covers complete register-field macro groups for ABM3, ABM4, ABM5, HDA/Azalia controller and codec blocks, legacy VGA indexed blocks, and the start of AZF0 stream latency macros. The range contains 2,088 `#define` lines spanning about 485 register macro groups.

## APIs And Data Defined

- The public surface is a set of preprocessor names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are consumed by register access helpers elsewhere in the AMDGPU/DC codebase to pack, extract, and update hardware register bitfields.
- ABM coverage includes the tail of `ABM2_DC_ABM1_*` and full repeated `ABM3_*`, `ABM4_*`, and `ABM5_*` groups for adaptive backlight management:
  - PWM level fields such as ambient light level, user level, target/current ABM level, final duty cycle, and minimum duty cycle.
  - PWM control fields for ABM enablement, ambient-level use, automatic current-level updates, final duty-cycle calculation, update sample rates, and group register locks.
  - DC ABM control fields for IPCSC coefficient selection, ACE offset/slope and threshold programming, ACE lock/update state, HGLS read progress, HG/LS luma statistics, sample-rate counters, histogram bin shift flags/indexes, histogram result registers 1-24, and BL master lock.
- HDA/Azalia controller coverage includes CORB/RIRB pointers, base addresses, control/status/size fields, immediate command/response interfaces, DMA position buffer base addresses, and wall-clock alias fields.
- HDA endpoint coverage includes immediate command output/input interface data and index fields.
- VGA indexed coverage includes sequencer (`SEQ00`-`SEQ04`), CRT controller (`CRT00`-`CRT18`, `CRT1E`, `CRT1F`, `CRT22`), graphics controller (`GRA00`-`GRA08`), and attribute controller (`ATTR00`-`ATTR14`) shift/mask definitions.
- Azalia codec endpoint coverage includes output converter format/stream/channel controls, digital converter controls, stripe/ramp/GTC controls, audio widget capabilities, supported rates/formats, pin widget controls, unsolicited response, pin sense, default configuration bytes, speaker/channel allocation, audio descriptors, multichannel enablement, lipsync/HBR, sink info access, channel status override fields, LPIB snapshots, coding/format-change status, wireless-display identification, remote keepalive, and pin capabilities.
- Descriptor/sink-info indexed blocks define fields for `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia CRC result blocks define full-width CRC result masks for input CRC0/CRC1 and output CRC0/CRC1 channels 0-7.
- Azalia input endpoint coverage mirrors the output codec surface for input converter and input pin controls, including input status and infoframe fields.
- Root/function codec coverage includes vendor/device ID, revision ID, subordinate node count, function power state, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state capability fields.
- The final visible block starts `azf0stream0_streamind`, defining FIFO size control, latency-counter reset, and the first line of worst-case latency count.

## Control Flow

There is no direct control flow in this header range. Runtime control flow appears only in code that includes this header and chooses which register fields to read or write.

The implied flow for consumers is conventional AMD register-field manipulation:

- Select a register macro group for an instantiated hardware block, such as ABM3/4/5 or an Azalia endpoint.
- Use the `__SHIFT` constant to position a field value and the matching `_MASK` constant to isolate or clear the field in a 32-bit register value.
- For status registers, read a register and extract fields such as read-in-progress, missed-frame, update-pending, input activity, infoframe valid, CRC value, or latency counts.
- For control registers, write fields such as ABM enable bits, lock bits, sample-rate counters, CORB/RIRB control bits, immediate-command status, codec reset, power-state set, stream ID, channel ID, mute/enable bits, and unsolicited-response enables.

## State And Data Effects

- This chunk itself has no storage and mutates no software state.
- The constants describe hardware state encoded in memory-mapped or indexed registers. Writes made by consumers may affect display backlight behavior, ABM histogram/luma collection, audio command rings, codec pin/converter state, VGA compatibility registers, and audio stream latency accounting.
- Several macros represent lock or update-pending protocols, especially `*_GRP2_REG_LOCK`, `*_HGLS_REG_LOCK`, `*_ACE_LOCK`, and `*_DBUF_*_UPDATE_PENDING`; incorrect consumers can race hardware update timing even though the macros are passive.
- Full-width masks such as `0xFFFFFFFFL` identify whole-register data values, including histogram results, luma sums, CRC results, LPIB snapshots, descriptor data, sink description words, and IDs.

## Dependencies

- This file depends on the companion address-definition header for register offsets. The names here provide only field shifts and masks, not register addresses.
- Consumers generally depend on AMDGPU/DC register helper macros that combine register offsets with these field masks, such as generated `REG_GET`, `REG_SET`, `REG_UPDATE`, or related accessors in surrounding AMD display code.
- The ABM macro groups depend semantically on hardware instances `dce_dc_opp_abm3_dispdec`, `dce_dc_opp_abm4_dispdec`, and `dce_dc_opp_abm5_dispdec`, plus the already-open ABM2 group from the previous chunk.
- HDA/Azalia groups depend on AMD display audio hardware blocks: controller decode, endpoint decode, codec-function indexed space, descriptor indexed space, sink-info indexed space, CRC result indexed spaces, input endpoint codec space, root codec space, and stream indexed space.
- VGA groups depend on legacy VGA indexed register semantics, where the macro names describe fields inside indexed sequencer/CRT/graphics/attribute registers rather than ordinary C data.

## Risks And Invariants

- The chunk is not syntactically standalone. It starts after the first several `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` definitions and ends before the `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT` mask plus later stream registers.
- Shift/mask pairs must stay synchronized. A wrong shift with a right mask, or vice versa, silently corrupts field extraction or write composition.
- Repeated ABM3, ABM4, and ABM5 groups are structurally almost identical but instance-prefixed. Mechanical edits must preserve the prefix-to-instance mapping and must not collapse them into aliases unless all consumers and generated register tables agree.
- Several fields share high bits for lock, clear, update-pending, and valid flags. In particular, bit 31 is frequently a lock, clear, valid, or EPSS-style flag depending on register context; generic bit handling would be unsafe.
- Status/clear registers encode write-one-to-clear style fields, such as missed-frame clear and CORB/RIRB status clear bits. Consumers must know hardware semantics before writing masks that look like ordinary status bits.
- HDA command ring fields include pointer reset and DMA base-address controls. Misprogramming these fields can break audio command transport, not just expose bad status.
- Codec pin/converter fields mix HDMI/DP audio concepts, including channel allocation, HBR, lipsync, sink descriptors, and infoframes. The masks are low-level encodings and do not validate that field combinations are protocol-correct.
- Legacy VGA register definitions can affect compatibility modes and display state if used on active hardware; the macros do not indicate safe sequencing or required indexing protocol.
- The `L` suffix on masks should be preserved. On unusual build targets, signedness and width assumptions around large masks such as `0x80000000L` depend on how the consuming macros cast values.

## Unresolved Cross-Chunk References

- The ABM2 address block and the beginning of `ABM2_DC_ABM1_HGLS_REG_READ_PROGRESS` are before line 61646.
- The complete `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT` group and subsequent AZF0 stream registers continue after line 64274.
- Register offset definitions for all macro groups are outside this chunk, likely in a companion `*_offset.h` generated header.
- The generated source or register database that produced these masks is not visible here, so field meanings are inferred from macro names and bit layouts.
- Runtime consumers that sequence ABM updates, HDA/Azalia command handling, codec pin programming, CRC reads, and VGA indexed accesses are outside this header slice.
- Hardware documentation needed to distinguish read-only, write-only, write-one-to-clear, lock-protected, and double-buffered fields is outside this chunk.


### chunk_feaba26f92a7_0027 lines 64275-66713

# Chunk Research: chunk_feaba26f92a7_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 64275-66713

## Scope Notes

This chunk is part of the generated AMD DCN 3.0.0 shift/mask header. It contains Azalia/HD Audio register field macros for stream-indirect blocks and endpoint-indirect blocks. The range starts inside the `azf0stream0_streamind` register group, then defines the remaining `AZF0STREAM1` through `AZF0STREAM15` stream field masks, complete `AZF0ENDPOINT0` through `AZF0ENDPOINT2` endpoint field masks, and the beginning of `AZF0ENDPOINT3`.

There are no C functions, structs, enums, inline routines, or executable statements in this chunk. Its API surface is entirely preprocessor constants using the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` convention.

## APIs And Register Field Constants

The stream API surface covers Azalia stream latency and FIFO accounting:

- The chunk begins with the tail of `AZF0STREAM0`, exposing `AZALIA_CUMULATIVE_LATENCY_COUNT` and `AZALIA_CUMULATIVE_REQUEST_COUNT` full-width counter masks at shift 0.
- `AZF0STREAM1` through `AZF0STREAM15` each expose the same five register groups:
  - `AZALIA_FIFO_SIZE_CONTROL`: `MIN_FIFO_SIZE`, `MAX_FIFO_SIZE`, and `MAX_LATENCY_SUPPORT`.
  - `AZALIA_LATENCY_COUNTER_CONTROL`: `AZALIA_LATENCY_COUNTER_RESET`.
  - `AZALIA_WORSTCASE_LATENCY_COUNT`: full 32-bit worst-case count.
  - `AZALIA_CUMULATIVE_LATENCY_COUNT`: full 32-bit cumulative latency count.
  - `AZALIA_CUMULATIVE_REQUEST_COUNT`: full 32-bit cumulative request count.

The endpoint API surface is repeated for `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and `AZF0ENDPOINT2`, and begins the same pattern for `AZF0ENDPOINT3`:

- Converter capability and control fields:
  - `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, with widget type, delay, channel count, format override, power/control capability, stripe, processing, digital, connection-list, unsolicited, and stereo flags.
  - `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, covering channel count, bits per sample, sample base/rate, divisor, multiplier, and type.
  - `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, including channel ID, stream ID, and converter busy.
  - `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including digital enable, validity, validity config, pre-emphasis, copyright, non-audio, professional, level, and category code.
  - Supported stream formats, size/rate capabilities, stripe control, ramp-rate control, GTC embedding, and GTC counter delta/min/max registers.
- Pin capability and control fields:
  - `CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and `CODEC_PIN_PARAMETER_CAPABILITIES`.
  - Unsolicited response, pin sense, widget control, channel/speaker mapping, and 14 ELD/audio descriptor registers (`AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`).
  - Multichannel enable/mute/channel-ID controls for paired channels, lip-sync response, HBR capability/enable, sink info registers, hot-plug control, forced unsolicited response, configuration default, second multichannel-enable register, and multichannel mode.
  - IEC 60958 channel-status override registers `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8` for source number, clock accuracy, word length, sampling frequency, original sampling frequency, CGMS-A, and channel numbers.
  - Association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt statuses.

For `AZF0ENDPOINT3`, this chunk reaches only through the start of `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6`; the rest of endpoint3 continues after the requested range.

## Control Flow

There is no runtime control flow. Inclusion of this header makes the macros available to AMDGPU/DC register-access code at compile time. External code is expected to select an Azalia stream or endpoint register from the paired offset header, then use these shift and mask constants to encode, decode, or preserve individual bitfields during register read/modify/write operations.

The visible grouping is generated and linear: comments identify address blocks such as `azf0streamN_streamind` and `azf0endpointN_endpointind`, followed by shift macros and mask macros for each register in that block.

## State And Data Model

The state represented by this chunk is hardware register state:

- Stream registers model per-stream FIFO sizing and latency counters. FIFO size fields are packed into low/middle bytes, while the latency and request counters use full `0xFFFFFFFFL` masks.
- Endpoint registers model HDMI/DP audio codec converter and pin state for each endpoint. The fields include capability advertisements, audio stream format selection, digital converter status, ELD/audio descriptors, sink identity text bytes, hot-plug/audio enable state, LPIB snapshots, and endpoint interrupt status bits.
- Most macros come in paired normalized shift and raw mask forms. Consumers must shift values before applying masks or use helper macros that do that consistently.
- The header itself allocates no storage and mutates no state. Hardware state changes only when external register-access code writes values built with these constants.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_0_0_sh_mask.h` for the opening include guard and the surrounding generated register definitions. It also depends semantically on the paired DCN 3.0.0 offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`, which provides the register addresses or indexed-register selectors corresponding to these shift/mask macros.

Runtime consumers are outside this chunk in the AMDGPU Display Core and audio paths. Those consumers provide the register I/O helpers, indexed-address sequencing, locking, and hardware ordering rules needed to safely read and write the Azalia stream and endpoint registers.

The endpoint blocks are strongly patterned. `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, and the visible part of `AZF0ENDPOINT3` expose equivalent field layouts with only the endpoint number changing. Code that abstracts over endpoints may rely on this generated naming symmetry, but the C preprocessor does not provide type checking for such constructed macro names.

## Risks And Edge Cases

- The requested range starts mid-register group. The first visible line is part of `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT`/counter context from the previous chunk, so a complete `AZF0STREAM0` description requires earlier lines.
- The range ends mid-register group. `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6` is only partially visible here, and the remainder of endpoint3 fields must be read from the next chunk.
- Many masks use full-width `0xFFFFFFFFL` constants or high-bit masks such as `0x80000000L`. Callers should use unsigned or appropriately sized register values to avoid sign-extension or truncation surprises in intermediate expressions.
- Several capability fields and descriptor bytes are dense packed bitfields. Incorrect shift/mask pairing can silently advertise wrong audio capabilities, sink descriptors, channel mappings, or IEC 60958 channel-status values.
- Stream and endpoint blocks are repetitive but endpoint-specific. Accidentally mixing an `AZF0ENDPOINT1` mask with an `AZF0ENDPOINT2` register address will compile but target the wrong generated namespace assumption.
- The macros describe hardware layout only. They do not encode access permissions, reset values, side effects, or sequencing constraints; those must come from the hardware spec and the calling driver code.
- Because this is a generated ASIC header, hand editing any macro value risks low-level display/audio regressions that are difficult to diagnose from compile-time checks.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `azf0stream0_streamind`, including `AZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, `AZF0STREAM0_AZALIA_LATENCY_COUNTER_CONTROL`, and the beginning of `AZF0STREAM0_AZALIA_WORSTCASE_LATENCY_COUNT`.
- The broader Azalia function/global register definitions before line 64275 provide context for how these stream and endpoint blocks fit into the full audio register map.
- Later lines contain the rest of `AZF0ENDPOINT3`, including the completion of `CODEC_CS_OVERRIDE_6`, `CODEC_CS_OVERRIDE_7/8`, association/status/LPIB/coding/format/wireless/keepalive/audio interrupt fields, and likely additional endpoint blocks.
- Register offset macros for all `AZF0STREAM*` and `AZF0ENDPOINT*` registers are outside this file in the matching DCN 3.0.0 offset header.
- Actual use sites, register I/O helpers, and required hardware sequencing are outside this generated header in AMDGPU/DC implementation files.


### chunk_6ce8cbc1d28c_0028 lines 66714-69080

# Chunk Research: chunk_6ce8cbc1d28c_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`  
Line range: 66714-69080

## Scope

This chunk is a generated register field shift/mask section for AMD DCN 3.0 Azalia audio codec endpoint registers. It contains preprocessor exports only: 2045 `#define` entries in the requested range, split into 1027 `__SHIFT` constants and 1018 `_MASK` constants. There are no C functions, structs, enums, storage definitions, branches, loops, or include directives in this range.

The visible endpoint coverage is:

- Tail of `AZF0ENDPOINT3`, beginning inside `PIN_CONTROL_CODEC_CS_OVERRIDE_6` and continuing through endpoint 3 audio interrupt status fields.
- Complete repeated output endpoint blocks for `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`.
- Beginning of `AZF0INPUTENDPOINT0`, through `CODEC_INPUT_PIN_PARAMETER_CAPABILITIES__EAPD_CAPABLE__SHIFT`.

## APIs and Exports

The API surface is the macro namespace consumed by register access helpers elsewhere in the AMDGPU/DCN driver. Each register field is exported as a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.

The macros are grouped by generated comments naming the register, for example `AZF0ENDPOINT4_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, followed by fields such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`. Multi-bit fields use masks such as `0x0000000FL`, `0x00000070L`, or wider 32-bit masks; single-bit flags use one-bit masks matching their shifts.

Major exported register families in the complete output endpoint blocks include:

- Converter capability/control registers: audio widget capabilities, converter format, channel/stream ID, digital converter flags, supported stream formats, supported size/rates, stripe control, ramp rate, and GTC embedding/counter-delta registers.
- Pin capability/control registers: pin audio widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker map, audio descriptors 0 through 13, multichannel enable and enable2, lipsync/HBR responses, sink info 0 through 8, hot plug control, unsolicited response force, default configuration, multichannel mode, IEC 60958 channel-status override registers 0 through 8, association info, output status, LPIB snapshot/control values, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.
- Input endpoint 0 begins a parallel input-converter namespace with input converter audio widget capabilities, input converter format, input channel/stream ID, input digital converter flags, stream formats, supported size/rates, input pin audio widget capabilities, and the first input pin capability shifts.

## Control Flow

There is no executable control flow in this chunk. Compile-time behavior is direct macro substitution by the C preprocessor. Runtime control flow is introduced only by external driver code that includes this header and uses these constants in register read-modify-write operations or bitfield extraction.

The local organization is data-table-like and repetitive. The endpoint 4 through 7 output blocks follow the same sequence of register comments and field macros, differing primarily in the endpoint prefix. This suggests the chunk was generated from hardware register descriptions rather than manually authored logic.

## State and Data Semantics

This chunk does not allocate or mutate software state. It describes hardware register bit layout for several Azalia codec endpoint instances:

- Audio format state: channel count, sample size, sample rate/divisor/multiple, stream type, stream/channel IDs, coding type, format-changed flags, change reasons, and responses.
- Digital audio state: DIGEN, validity, VCFG, preemphasis, copyright, non-audio/professional mode, level, category code, keepalive, and IEC 60958 channel-status override fields.
- Sink/output state: audio descriptors, speaker allocation, sink info, hot plug controls, lipsync, HBR, multichannel settings, wireless display identification, remote keepalive, output-active status, and audio enable/disable interrupt flags.
- Timing/counter state: LPIB snapshot lock, cyclic buffer wrap count, LPIB value, LPIB timer snapshot, presentation-time embedding controls, and GTC counter delta/min/max values.

Because masks are already shifted into register position, consumers must combine them with the matching `__SHIFT` from the same endpoint/register/field tuple. Reusing a mask with a field from another register can compile cleanly but address the wrong bits semantically.

## Dependencies

This range depends on the surrounding generated header contract:

- Register address macros for the same `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT0` names are expected elsewhere, likely in the paired offset/header files for DCN 3.0. This chunk only provides field shifts and masks.
- External AMDGPU/DCN code likely uses these constants through common macros such as field get/set helpers that expect the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention.
- The hardware contract is the DCN 3.0 Azalia codec register specification. The header itself does not validate field widths, reserved bits, register access permissions, or endpoint availability.

No local includes or type dependencies are introduced here.

## Risks

- The range starts and ends mid-register-block. A chunk-local consumer view is incomplete for `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_6` at the start and `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES` at the end.
- Since this is generated macro data, accidental edits to any literal shift or mask value can silently break register programming while still compiling.
- Repetition across endpoints 4 through 7 makes copy/paste or generator drift hard to detect by inspection; endpoint prefix mismatches would also compile but target the wrong logical endpoint.
- Some fields expose full 32-bit masks (`0xFFFFFFFFL`) while others are narrow. External code must avoid shifting values into full-width fields in a way that depends on signed `long` width or integer promotion assumptions on unusual build targets.
- The input endpoint namespace is similar but not identical to output endpoints (`CODEC_INPUT_*` naming and input pin fields). Treating input endpoint macros as interchangeable with output endpoint macros would be a semantic bug even where field names and bit positions match.

## Unresolved Cross-Chunk References

- Lines before 66714 contain the earlier part of endpoint 3, including the beginning of `PIN_CONTROL_CODEC_CS_OVERRIDE_6` and likely the complete converter/pin blocks for endpoints preceding this tail.
- Lines after 69080 contain the remainder of `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`, including the masks for the shifts visible at the end of this chunk and subsequent input endpoint registers.
- Address definitions, register index constants, and any higher-level field access macros are outside this chunk. They must be reviewed in adjacent generated DCN 3.0 register headers and in the AMDGPU/DCN code that includes them to understand actual runtime access paths.


### chunk_819b9e3f04d0_0029 lines 69081-71029

# Chunk Research: chunk_819b9e3f04d0_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`
Line range: 69081-71029

## Scope

This chunk is the final portion of the DCN 3.0.0 shift/mask register header. It contains only preprocessor metadata: `#define` constants for register field shifts and masks plus comment labels naming register groups. There are no C functions, structs, enums, executable statements, or conditional branches inside the visible range.

The range starts mid-register-group inside `AZF0INPUTENDPOINT0_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`, beginning at the `DP` shift and then listing the masks for that endpoint-0 pin capability register. It continues through endpoint 0 input-pin control fields, then defines complete repeated register field maps for `AZF0INPUTENDPOINT1` through `AZF0INPUTENDPOINT7`. The final visible line is the file's closing `#endif`.

## APIs And Macros Defined

- The chunk defines 1,750 `#define` constants with the naming pattern `AZF0INPUTENDPOINT<n>_<register>__<field>__SHIFT` and `AZF0INPUTENDPOINT<n>_<register>__<field>_MASK`.
- Endpoint 0 is partial in this range. Visible endpoint-0 fields cover the tail of input-pin capability masks and the input-pin control groups: unsolicited response, pin sense, widget control, multichannel enable banks, HBR, channel allocation, hot-plug control, unsolicited-response force, configuration default, LPIB snapshot/control, input status, and audio infoframe.
- Endpoints 1 through 7 each expose the same complete input endpoint macro set:
  - Input converter audio widget capabilities: channel capability, amplifier presence, amplifier override, format override, stripe, processing widget, unsolicited-response capability, connection list, digital, power control, LR swap, widget delay, and type.
  - Input converter format control: number of channels, bits per sample, sample base divisor, sample base multiple, sample base rate, and stream type.
  - Channel/stream mapping: channel ID and stream ID nibbles.
  - Digital converter control: `DIGEN`, validity/configuration bits, pre-emphasis/copy/non-audio/professional/channel-status fields, and `KEEPALIVE`.
  - Stream-format and supported-size/rate capability registers.
  - Input pin widget/capability fields for HDMI/DP-capable digital pins.
  - Input pin runtime controls for unsolicited responses, sense/presence, input enable, multichannel routing/mute/channel IDs, HBR, channel allocation, hot-plug audio enable, forced unsolicited payloads, default configuration, LPIB snapshots, input activity/status, and infoframe reporting.
- The line range also defines address-block comments for `azf0inputendpoint1_inputendpointind` through `azf0inputendpoint7_inputendpointind`, documenting the repeated indexed endpoint blocks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: register group comments are followed by matching shift constants and mask constants. Consumers include this header and use the constants at compile time to compose, extract, or update bitfields in memory-mapped DCN/Azalia audio registers.

The repeated endpoint sequence is deterministic. For endpoints 1-7, each address block starts with input converter parameter/control registers, then stream format/rate capability registers, then input pin parameter/control registers. Endpoint 0 is already in progress before line 69081, so its converter parameter/control and early pin capability fields are outside this chunk.

## State And Data Effects

- These macros have no direct side effects. They do not allocate storage, emit code, access hardware, or mutate state by themselves.
- The constants describe hardware register state layout for the AMD DCN 3.0.0 display audio input endpoints. When used by driver code, the masks and shifts govern reads/writes to fields such as audio stream format, stream/channel IDs, HBR enablement, hot-plug audio enablement, unsolicited-response signaling, LPIB snapshot state, and input infoframe status.
- Several fields are full-register or high-width masks, such as `STREAM_FORMATS_MASK` and `LPIB_MASK` at `0xFFFFFFFFL`, `IMPEDANCE_SENSE_MASK` at `0x7FFFFFFFL`, `PRESENCE_DETECT_MASK`/`INFOFRAME_VALID_MASK` at bit 31, and multichannel channel-ID masks spread across four-bit nibbles.
- Endpoint-specific macro prefixes encode the endpoint index. Driver code that selects endpoints dynamically must map the chosen endpoint to the correct macro/register address set elsewhere; these macros do not provide an indexed table or helper abstraction.

## Dependencies

- This header depends on normal C preprocessor inclusion and on its surrounding header guard, whose closing `#endif` is visible at line 71029.
- The values are useful only together with corresponding register address definitions, likely in adjacent AMD generated register headers for DCN 3.0.0, and with driver helper macros that apply `*_MASK`/`*_SHIFT` pairs to hardware register reads and writes.
- Semantic interpretation depends on AMD DCN/Azalia audio hardware contracts and the Linux AMDGPU/DC display audio code that consumes these field names.
- The chunk assumes the same generated naming convention used in the rest of `dcn_3_0_0_sh_mask.h`: comments name a register, and following `#define`s enumerate fields for that register.

## Risks And Invariants

- The range begins inside an endpoint-0 register group. A per-file merged report must combine this with the previous chunk to reconstruct the complete endpoint-0 input converter and pin capability definition set.
- Endpoints 1-7 appear mechanically repeated and should remain bit-identical except for the endpoint index in the macro prefix. Accidental divergence between repeated endpoint blocks would be hard to spot manually and could misprogram only one audio endpoint.
- Mask/shift pairs must stay synchronized. A wrong shift with a correct mask, or the reverse, can silently encode or decode fields incorrectly.
- Some fields occupy high bits or wide ranges, including bit 31 status/enable fields and full 32-bit masks. Signed integer handling in consumer code should use unsigned register types; the `L` suffix alone does not guarantee unsigned semantics.
- The input converter audio widget capability group includes `FORMAT_OVERRIDE`, while the input pin audio widget capability group in this chunk does not. Consumers should not assume every similarly named widget capability register has identical fields.
- This is generated hardware metadata. Manual cleanup, reformatting, or deduplication could break exact macro names expected by existing AMDGPU/DC register access code.

## Unresolved Cross-Chunk References

- The beginning of the file, the header guard opening, and earlier DCN 3.0.0 register field groups are outside this chunk.
- Endpoint 0's complete input endpoint definition starts before line 69081, including its converter fields and early `INPUT_PIN_PARAMETER_CAPABILITIES` shifts.
- Register address macros corresponding to these shift/mask names are outside this range.
- All C code that consumes these macros, including register read/write helpers and endpoint selection logic, is outside this chunk.
- The hardware documentation or generator source that produced these constants is not visible here, so field semantics are inferred from macro names and bit layouts only.

