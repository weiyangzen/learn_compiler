# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_32f8a0cacd23_0001: lines 1-2496
- chunk_3a39773d0b67_0002: lines 2497-4770
- chunk_feb8d370c420_0003: lines 4771-7157
- chunk_e1fee4a6b2a8_0004: lines 7158-9826
- chunk_f2ad036fa1d0_0005: lines 9827-12331
- chunk_586d38d1b08c_0006: lines 12332-14832
- chunk_0406b52e9cd5_0007: lines 14833-17357
- chunk_ebecb5de9d2f_0008: lines 17358-19874
- chunk_d9ea70dddc04_0009: lines 19875-22396
- chunk_7f32e1f9a150_0010: lines 22397-24919
- chunk_c4364fd413bc_0011: lines 24920-27395
- chunk_4f2daf3e061b_0012: lines 27396-29975
- chunk_0785b6ce58a3_0013: lines 29976-32486
- chunk_51c413ea334a_0014: lines 32487-34949
- chunk_37d13be18335_0015: lines 34950-37364
- chunk_79290fb56305_0016: lines 37365-39709
- chunk_48b40306b10e_0017: lines 39710-42146
- chunk_dc22d6c7eacf_0018: lines 42147-44570
- chunk_4cd2b5108b61_0019: lines 44571-46994
- chunk_5fbff089a203_0020: lines 46995-49404
- chunk_8535fdaf108a_0021: lines 49405-51971
- chunk_e7427da5e313_0022: lines 51972-54450
- chunk_fa51c0cd8ce3_0023: lines 54451-57009
- chunk_53245859abf3_0024: lines 57010-59530
- chunk_84a96ffd31fb_0025: lines 59531-62260
- chunk_fa9c340f821a_0026: lines 62261-64629
- chunk_73e3018ce1f8_0027: lines 64630-66949
- chunk_37435ee90775_0028: lines 66950-68033

## Synthesized Findings

### chunk_32f8a0cacd23_0001 lines 1-2496

# Chunk Research: chunk_32f8a0cacd23_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 1-2496

## Scope

This chunk is the opening slice of a generated AMD DCN 2.0 register shift/mask header. It contains the license, include guard `_dcn_2_0_0_SH_MASK_HEADER`, and 2,153 `#define` constants that describe bit shifts and masks for hardware register fields.

The chunk covers the beginning of the file through the first fields of `DMCU_UC_INTERNAL_INT_STATUS`. It is not a standalone C translation unit: the header guard is opened here and closes far later in the file, and the last register field family continues beyond the requested line range.

## APIs And Data Defined

- Public compile-time API: preprocessor symbols named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Constants are numeric register-field metadata only. They do not allocate storage, define functions, or declare C types.
- Values use hexadecimal integer literals, usually with an `L` suffix for masks. Full-register fields often use `0xFFFFFFFFL`; narrow fields use bit-position-specific masks such as `0x00000001L`.
- The visible address blocks are:
  - `dce_dc_mmhubbub_vga_dispdec`: VGA page addresses, render/sequencer/mode controls, VGA memory/cache/HDP controls, D1-D6 VGA pipe controls, VGA status/interrupts, legacy VGA indexed register windows, DAC registers, and source selection.
  - `dce_dc_dccg_dccg_dispdec`: display clock generator controls including PHYPLL pixel-clock resync, DP/DSC/DPP DTOs, reference clocks, clock gating, soft resets, perfmon clock enables, pixel-rate controls for OTG0-OTG5, audio DTOs, VSYNC counters, and test-clock selection.
  - `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` divider/change-status fields for DISPCLK and DPPCLK.
  - `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`: perf counter control, state, interrupt/status, and value readback macros for perfmon instances 0 and 1.
  - `dce_dc_dccg_dccg_pll_dispdec`: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, all modeled as full-width reserved fields.
  - `dce_dc_dmu_rbbmif_dispdec`: RBBM interface timeout delay/status/interrupt/disable and status-flag fields.
  - `dce_dc_dmu_dc_pg_dispdec`: power-gating config/status for domains 0-11 and 16-21, domain power interrupt status/control banks, and `DC_IP_REQUEST_CNTL`.
  - `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: perfmon instance 2 control/state/value macros.
  - `dce_dc_dmu_dmu_misc_dispdec`: DC pipe disable, DMU clock/memory power, DMCU-SMU interrupt, SMU interrupt, and deep-sleep force allowance fields.
  - `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware address/checksum, RAM access, ERAM/IRAM read/write, event trigger, and the start of internal interrupt status fields.

## Control Flow

There is no runtime control flow in this range. The effective flow is compile-time inclusion:

1. A C source or another generated register header includes this file.
2. The include guard prevents repeated macro definition.
3. Driver code or generated helper macros combine each `__SHIFT` and `_MASK` value with register addresses from sibling headers to pack, mask, read, or update hardware register fields.

Any actual sequencing, polling, interrupt handling, power gating, clock programming, or DMCU firmware loading is implemented outside this header. This chunk only provides the bit layout consumed by that code.

## State And Data Effects

- The chunk has no direct mutable state and no side effects.
- The macros indirectly affect hardware state when callers use them to form MMIO read-modify-write values.
- The main state domains represented by the visible macros are VGA legacy display behavior, DCCG clock/source/gating/reset state, pixel-rate DTO state, perfmon counter state, RBBM timeout state, DMU power-gating state, SMU/DMCU interrupt state, and DMCU firmware/RAM access state.
- Several banks are patterned by instance number, such as `D1VGA_CONTROL` through `D6VGA_CONTROL`, `OTG0_PIXEL_RATE_CNTL` through `OTG5_PIXEL_RATE_CNTL`, `DPPCLK0_DTO_PARAM` through `DPPCLK5_DTO_PARAM`, and `DC_PERFMON0/1/2_*`. Consumers likely depend on these repeated layouts being identical except for instance prefixes.

## Dependencies

- Depends on the C preprocessor and inclusion from AMDGPU DCN display code.
- Expected to pair with sibling generated headers in the same ASIC register family, especially address-definition headers that provide register offsets and other `dcn_2_0_0` register metadata.
- Runtime users are likely AMDGPU DRM display/DCN modules that use local register access helper macros to apply `_MASK` and `__SHIFT` constants.
- The field meanings depend on AMD DCN 2.0 hardware specifications; no semantic enum values or field descriptions are defined in this chunk.

## Risks And Invariants

- This is generated hardware interface data. A single wrong shift or mask can silently program the wrong register bits.
- Shift/mask pairs must stay aligned: every `<REGISTER>__<FIELD>__SHIFT` should match the low bit of `<REGISTER>__<FIELD>_MASK`.
- Repeated instance families must remain structurally consistent. Copy/paste drift between OTG, DPPCLK, DSCCLK, domain power, or perfmon instances would cause instance-specific bugs that are hard to diagnose.
- Full-width masks such as `0xFFFFFFFFL` use a signed long literal suffix on some C ABIs; existing kernel macro usage likely expects this style, so mechanical type rewrites are risky.
- Some register fields are interrupt clear/ack bits, power gating controls, clock gates, or reset bits. Misuse by consumers can affect display stability, clocking, firmware execution, or interrupt delivery.
- The chunk boundary is not semantically complete: line 2496 stops after `DMCU_UC_INTERNAL_INT_STATUS__UC_INT_REAL_TIME_INTERRUPT__SHIFT`, before the visible register's masks and possible remaining fields.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- Address macros and register offsets are outside this file or outside this chunk; this report only covers field shifts and masks.
- The continuation of `DMCU_UC_INTERNAL_INT_STATUS` after line 2496 is unresolved here.
- Later chunks must cover the rest of the DMCU register block and all subsequent DCN 2.0 register field families.
- Driver call sites that consume these macros, including register helper APIs and any validation/tests for generated register tables, are outside this chunk.


### chunk_3a39773d0b67_0002 lines 2497-4770

# Chunk Research: chunk_3a39773d0b67_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 2497-4770

## Scope

This chunk is a generated-style AMD DCN 2.0 register shift/mask header segment. It contains no functions or executable control flow; its API is the set of C preprocessor constants used by AMDGPU display, DMCU/DMUB, and interrupt code to read, write, enable, route, and clear hardware register fields.

The line range starts inside the `DMCU_UC_INTERNAL_INT_STATUS` field family and ends inside `DISP_INTERRUPT_STATUS_CONTINUE22`. Within the range there are 2,274 lines, 75 register comment blocks, roughly 1,104 `__SHIFT` defines, and roughly 1,261 `_MASK` defines.

## APIs And Register Surfaces

The exported interface is a large set of macros named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers combine these with the matching offset header `dcn_2_0_0_offset.h` and local register helpers such as `REG_GET`, `REG_UPDATE`, `FD_MASK`, `FD_SHIFT`, or interrupt table builders.

Major DMCU-facing register groups in this chunk:

- `DMCU_UC_INTERNAL_INT_STATUS`: interrupt status bits for the DMCU microcontroller core, including IRQ/XIRQ pins, software interrupt, illegal opcode trap, timers, real-time interrupt, input capture, pulse accumulator edge, and pulse accumulator overflow. The chunk begins after the first several shifts, so the full group begins in the previous chunk.
- `DMCU_SS_INTERRUPT_CNTL_STATUS`: static-screen interrupt status, occurred, and clear fields for static-screen instances 1 through 6. Each occurred and clear alias shares the same bit position and mask.
- `DMCU_INTERRUPT_STATUS`, `DMCU_INTERRUPT_STATUS_1`, and `DMCU_INTERRUPT_STATUS_2`: host-visible DMCU interrupt occurred/clear fields for ABM, MCP/SCP, external software, UC internal/read-timeout, DCPG/IHC power-up and power-down domains, vblank, OTG range timing update, generic DMCU interrupt, DCIO DPCS TX interrupts, and higher DCPG domains.
- `DMCU_INTERRUPT_TO_HOST_EN_MASK`: host interrupt enable mask bits for ABM0/ABM1 and selected DMCU-originated interrupts.
- `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, `_2`, and `_CONTINUE`: enable masks selecting which display, DCPG, static-screen, vblank, ABM, DPCS, and counter events are delivered to the DMCU microcontroller.
- `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, and `_CONT2`: routing selectors that choose the DMCU interrupt line class, IRQ versus XIRQ, for the same broad event families.
- `DMCU_INT_CNT` and `DMCU_INT_CNT_CONTINUE`: byte-sized interrupt counters for ABM1 and ABM0 histogram/luma/backlight events.
- `DC_DMCU_SCRATCH`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, and `DMCU_UC_CLK_GATING_CNTL`: scratch, firmware-checksum sample-byte position, and DMCU clock gating fields.
- `MASTER_COMM_*` and `SLAVE_COMM_*`: command/data/control register field masks for host-to-DMCU and DMCU-to-host mailbox-style communication registers.

Performance-monitor and DP receiver interrupt groups:

- `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`: occurred/clear bits for DMU, DIO, DCCG, HUBP0-7, HUBBUB, DPP0-7, writeback, MMHUBBUB, MPC, OPP, OPTC, HDA, and DSC performance counter interrupts.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`: DMCU enable bits for those performance-monitor interrupt families.
- `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`: IRQ/XIRQ routing selectors for performance-monitor events.
- `DMCU_DPRX_INTERRUPT_STATUS1`: occurred/clear bits for DP receiver stream, VBID, vertical, SDP, DPHY error-threshold, lock/loss, AUX, I2C, CPU, and timeout events.
- `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1` and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1`: DMCU enable and IRQ/XIRQ routing fields for the DP receiver interrupt status set.

Display interrupt controller groups:

- `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`: display GPU timer start/read controls for OTG/vupdate/vstartup timing.
- `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE` through `DISP_INTERRUPT_STATUS_CONTINUE22`: chained display interrupt status fields. These cover DOUT/DIG DP training and stream-disable events, DIO stream encoder VID_STREAM_DISABLE events, DCFE/DCPG power events, OTG IHC vertical/startup/ready/static-screen/vupdate/vsync-gap events, DWB, DCHUBBUB, DCN PMM, DMCU events, GPIO/HOTPLUG/AUX/I2C events, DDC hardware-done/read-request events, AZ audio endpoint events, DCHUBP VM/error events, DPP underflow, DIO PHY lane disable events, ABM0 events, and vupdate-no-lock interrupts.

## Control Flow

There is no runtime branch or call control flow in this chunk. The meaningful flow is register-map structure:

- Each register block is introduced by a `//REGISTER_NAME` comment, followed by all field shifts and then the corresponding masks.
- Status registers use paired `*_OCCURRED` and `*_CLEAR` symbols on identical bit positions, documenting write-one-to-clear style hardware semantics while keeping read and clear names available to callers.
- Enable and routing blocks mirror status blocks. A typical event can have a status/clear macro, a DMCU-enable macro, and an IRQ/XIRQ selector macro, so callers must choose the correct register family for observation, delivery, and routing.
- The display interrupt status registers form a continuation chain. Many `DISP_INTERRUPT_STATUS_CONTINUE*` registers include a field named for the next continuation register at bit 31, for example `DISP_INTERRUPT_STATUS_CONTINUE21__DISP_INTERRUPT_STATUS_CONTINUE22`.

## State And Side Effects

The macros do not own state and have no direct side effects. They describe hardware state:

- Status bits reflect latched hardware interrupt state.
- Clear aliases describe bits that are written back to acknowledge/clear latched events.
- Enable masks determine which events are routed to host or DMCU interrupt paths.
- XIRQ/IRQ selector masks determine how enabled events enter the DMCU microcontroller.
- Communication register fields describe shared command/data mailboxes between host and DMCU firmware.
- GPU timer fields describe display-timing-related hardware counters and start positions.

Because the same physical bit is often exposed under both `*_OCCURRED` and `*_CLEAR`, callers must respect register access semantics from the hardware block. Treating these as ordinary read-modify-write software variables can accidentally acknowledge interrupts.

## Dependencies

Direct dependencies visible from this chunk:

- The matching address definitions in `dcn_2_0_0_offset.h`; these macros only define field layout, not register addresses.
- AMD display register helper macros that derive field masks and shifts from these names, such as `FD_MASK`, `FD_SHIFT`, `REG_GET`, `REG_SET`, `REG_UPDATE`, and interrupt table construction macros.
- Interrupt source ID mappings under `include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which connect hardware source IDs to field names such as `DISP_INTERRUPT_STATUS_CONTINUE22__OTG*_IHC_V_UPDATE_NO_LOCK_INTERRUPT`, ABM0 events, and DCPG domain interrupts.
- DCN 2.0 users that include this header, including `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dmub/src/dmub_dcn20.c`, and `amdgpu/gmc_v10_0.c`.
- Hardware/IP naming conventions for DMCU, DCPG, OTG, DIO, DPP, HUBP, HUBBUB, DWB, DSC, AZ audio, AUX, DDC, and DCIO blocks.

## Risks And Edge Cases

- The chunk starts mid-register and ends mid-register. Automated consumers or reviewers must merge with adjacent chunks to see the full `DMCU_UC_INTERNAL_INT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE22` definitions.
- Occurred and clear fields share masks throughout the DMCU, perfmon, DPRX, and status groups. Code that writes an `*_OCCURRED_MASK` instead of the intended `*_CLEAR_MASK` may still clear hardware because the bit is identical, obscuring mistakes.
- Some field names include `_MASK_MASK` because the hardware field itself is named `*_MASK`, for example `DMCU_INTERRUPT_TO_HOST_EN_MASK__ABM0_HG_READY_INT_MASK_MASK`. This is expected for the generated naming scheme but can confuse manual searches and macro construction.
- Register continuation fields at bit 31 are not ordinary event sources. Handling them as interrupts rather than chain indicators would misinterpret the display interrupt status chain.
- Several blocks encode up to six or eight instances by fixed bit positions. Driver code must keep instance numbering aligned with the hardware generation; using DCN 2.0 masks against a different DCN generation can silently target the wrong bit.
- The typo-like field `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` appears in `DISP_INTERRUPT_STATUS_CONTINUE21`. Consumers must use the generated spelling exactly.
- The header provides no type safety. All masks are integer constants with an `L` suffix, so incorrect register/mask pairings are compile-time valid unless higher-level helper macros catch them.

## Unresolved Cross-Chunk References

- The beginning of `DMCU_UC_INTERNAL_INT_STATUS`, including the first field shifts before line 2497, is in the previous chunk.
- The remainder of `DISP_INTERRUPT_STATUS_CONTINUE22`, including later masks and the transition to `DC_GPU_TIMER_START_POSITION_VREADY`, is in the next chunk.
- File-level include guards, generated-header provenance, and earlier DCN register families are outside this range.
- The matching offset values for all `DMCU_*`, `DC_GPU_TIMER_*`, and `DISP_INTERRUPT_STATUS*` registers are defined in offset headers outside this chunk.
- The executable interrupt handling, ACK paths, and register helper implementations that consume these masks are outside this header segment.


### chunk_feb8d370c420_0003 lines 4771-7157

# Chunk Research: chunk_feb8d370c420_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 4771-7157

## Scope

This chunk is a middle slice of the generated AMD DCN 2.0.0 shift/mask register header. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for display interrupt status, interrupt destination routing, writeback/capture, writeback scaler, writeback performance monitor, MCIF writeback buffer management, and the beginning of MMHUBBUB control fields.

There are no functions, structs, enums, includes, or executable statements in this range. The public API is the set of macro names and numeric constants consumed by AMDGPU display code and generated register access helpers.

## APIs And Data Defined

- Completes the visible tail of `DISP_INTERRUPT_STATUS_CONTINUE22` from the previous chunk, including DCPG domain 8-15 power-up/down status masks, ABM0 ready/update bits, OTG0-5 vertical-update-no-lock bits, and the continuation bit to `DISP_INTERRUPT_STATUS_CONTINUE23`.
- Defines GPU timer start-position fields for display pipes: `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. The VREADY/V_UPDATE groups cover D1-D6, while FLIP/FLIP_AWAY cover D1-D8.
- Defines `DISP_INTERRUPT_STATUS_CONTINUE23` and `DISP_INTERRUPT_STATUS_CONTINUE24`, extending interrupt status coverage to DCPG domains 16-21, DSC0-5 input underflow/core error/perfmon events, DMCUB timer/inbox/outbox/general-data/fault events, and the continuation bit to later status registers.
- Defines interrupt destination routing macros for many display blocks: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST`.
- Defines writeback/capture block fields under `addressBlock: dce_dc_wb0_dispdec_cnv_dispdec`: `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_START`, `CNV_WINDOW_SIZE`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, converter CRC/debug fields, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `WB_HW_DEBUG`, `WB_SOFT_RESET`, and warm-up controls.
- Defines writeback scaler fields under `addressBlock: dce_dc_wb0_dispdec_wbscl_dispdec`: coefficient RAM select/data, scaler mode, tap counts, destination size, horizontal/vertical scale ratios and filter init values, round offsets, overflow/conflict status and ACKs, test CRCs, backpressure counters, output clamps, outside-pixel strategy, and test debug access.
- Defines writeback performance monitor fields under `addressBlock: dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON3_PERFCOUNTER_*`, `DC_PERFMON3_PERFMON_*`, counter state selectors, run/stop controls, interrupt status/ACK bits, and counter value low/high fields.
- Defines MCIF writeback channel 0 fields under `addressBlock: dce_dc_mmhubbub_mcif_wb0_dispdec`: buffer manager control/status, four-buffer status/status2 groups, arbitration, SCLK change, debug index/data, Y/C addresses and offsets, VCE control, p-state watermark/control, client watermark, clock gating, warm-up, self-refresh, QoS, security level, luma/chroma sizes, high address bytes, and per-buffer resolution.
- Defines the same generated MCIF writeback channel 1 family under `addressBlock: dce_dc_mmhubbub_mcif_wb1_dispdec`, except this visible range does not include a `MCIF_WB1_MCIF_WB_SECURITY_LEVEL` group analogous to the WB0 group.
- Starts MMHUBBUB fields under `addressBlock: dce_dc_mmhubbub_mmhubbub_dispdec`: `WBIF0_MISC_CTRL`, `WBIF0_SMU_WM_CONTROL`, outstanding counters, `VGA_SRC_SPLIT_CNTL`, `MMHUBBUB_MEM_PWR_STATUS`, `MMHUBBUB_MEM_PWR_CNTL`, and the `*_SHIFT` half of `MMHUBBUB_CLOCK_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only structural pattern is generated declaration order: each register comment is followed by all visible `__SHIFT` macros for its fields, then all visible `_MASK` macros for the same fields.

Runtime behavior is indirect. Driver code includes this header and uses these constants to compose register read-modify-write operations, decode hardware status bits, route interrupts, acknowledge events, configure writeback/capture, set scaler coefficients, program MCIF buffer addresses, and manage MMHUBBUB clocks or memory power states.

## State And Data Effects

- The chunk itself has no mutable storage and no side effects.
- The macros define hardware ABI values. A `*_SHIFT` value is a bit position; the matching `_MASK` value identifies the field width and location in a 32-bit register.
- Interrupt status and destination groups represent hardware-observed state and routing policy. Status fields include continuation bits that link chains of status registers.
- Writeback and scaler groups affect capture enablement, source/window dimensions, stereo/interlace fields, frame-capture state, coefficient RAM contents, CRC/debug state, clamp values, overflow ACKs, and backpressure counters.
- Perfmon groups control and observe performance counters, including active state, counted-value type, run-enable sources, count-off behavior, interrupt enable/status/ACK bits, and high/low counter readback.
- MCIF writeback groups expose buffer manager state for four Y/C buffers per channel, including active/disabled/locked state, next-buffer selection, field/eye flags, line counters, overrun and frame/line error bits, buffer addresses, VMID, address-fence enable, p-state and QoS controls, and Trusted Memory Zone related fields in the per-buffer status2 registers.
- MMHUBBUB groups expose write-combine, SMU watermark-change handshaking, outstanding request counters, VGA split selection, memory power state/control, and clock-gate override fields.

## Dependencies

- This header depends on generated sibling DCN 2.0.0 register offset headers that define the actual register addresses. The macros in this chunk are field layouts only.
- Consumers are expected to use local AMDGPU register helper macros/functions, commonly combining these constants with register addresses to read, write, mask, and shift fields.
- Numeric encodings depend on the DCN 2.0.0 hardware specification and the generator that produced `dcn_2_0_0_sh_mask.h`; the source range contains no independent validation of field widths or semantics.
- Interrupt destination and status fields depend conceptually on the display interrupt handler/IH routing code, DMCUB/DMU firmware interface, DCPG power-gating code, OTG timing code, DSC error/perfmon handling, DIO/AUX/HPD/I2C connector paths, and audio endpoint handling.
- Writeback, WBSCL, perfmon, MCIF, and MMHUBBUB fields depend on surrounding display writeback/capture, memory hub, power management, SMU watermark, and performance monitoring code outside this file.

## Risks And Invariants

- The chunk begins inside `DISP_INTERRUPT_STATUS_CONTINUE22`; the earlier `__SHIFT` definitions for that register are partly outside the requested range. Merging or reviewing this chunk alone can miss the full field set.
- The chunk ends inside `MMHUBBUB_CLOCK_CNTL`; the matching `_MASK` definitions for that register are in the next chunk. The register definition is incomplete in this slice.
- Macro names are the stable API. Renaming generated identifiers, changing spelling, or normalizing repeated names such as `*_MASK_MASK` would break consumers.
- Numeric stability is critical. Any changed shift or mask value can silently misprogram hardware fields, route interrupts incorrectly, fail to clear/ACK status bits, or corrupt writeback buffer programming.
- Many fields are one-bit interrupt enable/status/ACK or reset/control bits. Treating status, enable, and ACK masks interchangeably would be unsafe even when their bit positions are adjacent.
- Several groups are repeated by instance, especially OTG0-5, DSC0-5, AUX1-6, HPD1-6, endpoint0-7, MCIF_WB0/1, and MCIF buffer 1-4. Instance copy/paste errors would compile cleanly but target the wrong hardware block.
- Address and size fields span luma/chroma, low/high address parts, offsets, pitches, and per-buffer resolutions. Consumers must preserve the expected split fields rather than assuming a single flat address or dimension register.
- Some masks use the high bit or full 32-bit width, such as `0x80000000L` and `0xFFFFFFFFL`; signedness assumptions in consumers can create bugs if values are not handled as unsigned register masks.
- The WB0/WB1 MCIF sections are similar but not exactly identical in this range: WB0 includes `MCIF_WB0_MCIF_WB_SECURITY_LEVEL`, while no corresponding WB1 security-level register appears before the WB1 section ends.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE22`, including its register comment and early field shifts, is in the previous chunk.
- `DISP_INTERRUPT_STATUS_CONTINUE24` does not show a continuation bit in this range; whether later status registers continue is outside this slice.
- `MMHUBBUB_CLOCK_CNTL` is cut off after the visible `__SHIFT` definitions; its `_MASK` definitions and following MMHUBBUB registers are in the next chunk.
- Register address definitions, enum values for field contents, and helper APIs that consume these shift/mask macros are not present in this source range.
- No generator metadata, tests, static assertions, or hardware spec references are visible here to prove that the masks match field widths or that repeated instance groups remain synchronized.


### chunk_e1fee4a6b2a8_0004 lines 7158-9826

# Chunk Research: chunk_e1fee4a6b2a8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 7158-9826

## Scope

This chunk is a generated AMD DCN 2.0 register field mask/shift header segment. It contains only C preprocessor constants; there are no functions, types, variables, executable statements, or standalone register addresses in this range.

The requested range starts in the middle of the `MMHUBBUB_CLOCK_CNTL` register definition: lines 7158-7166 contain only the mask macros, while the matching shift macros are immediately before this chunk. The range then covers MMHUBBUB reset/status fields, MCIF counters, three DC perfmon blocks, a large Azalia/HDA audio register field section, DCHUBBUB/VM/hubbub arbitration fields, and the beginning of HUBP0/HUBPREQ0 surface-request programming. It ends cleanly at `HUBPREQ0_NOM_PARAMETERS_7`; additional HUBPREQ0 delivery/cursor/memory-power fields continue after the chunk.

## APIs And Data Defined

The API surface is a collection of macro constants following the generated naming pattern:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask.

Major register groups visible in this chunk:

- `MMHUBBUB_*` and `DMU_IF_ERR_STATUS`: clock-gate masks, soft reset bits for VGA/VGAIF/WBIF0/DMUIF, DMU outstanding-read error/status clear bits, and VGA/WBIF0 client unit IDs.
- `MCIF_*`: memory-client latency counter enable/urgent-only control, write-combine timeout, and phase 0-2 outstanding counters.
- `DC_PERFMON4_*`, `DC_PERFMON5_*`, and `DC_PERFMON6_*`: repeated perf-counter control blocks. They define event select, counted-value select, increment mode, run/stop controls, interrupt enable/status/ack fields, 64-bit counter value pieces, high/low read selects, state selection, report count, and perfmon clock/run enable fields.
- `AZF0STREAM0` through `AZF0STREAM15`: Azalia stream indirect index/data field masks for stream register-window access.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7` and `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`: Azalia codec endpoint and input-endpoint indirect index/data field masks.
- `AZALIA_*`: HDA controller and codec-root fields for clock gating, audio DTO, SOCCLK, DMA control, RIRB/DP/CORB control, cyclic-buffer position/sync, payload capabilities, stream arbitration, input/output CRC controls/results, memory power control/status, codec root IDs/revision, channel count, supported sizes/rates, stream formats, power states, reset, subsystem ID, converter synchronization, GTC offsets, and audio port connectivity.
- `DCHUBBUB_SDPIF_*` and `DCN_VM_*` near the SDPIF block: secure-display path configuration, force-IO status, framebuffer/AGP/local-HBM aperture location registers, local-HBM address locking, per-pipe surface and metadata security levels, and SDPIF memory power control/status.
- `DCHUBBUB_RET_PATH_*`: return-path DCC configuration entries for instances 0-11, memory power control/status, and hubbub CRC control/value fields.
- `DCHUBBUB_ARB_*`, `VTG0_CONTROL` through `VTG5_CONTROL`, `DCFCLK_CNTL`, `FMON_CTRL`, and other `DCHUBBUB_*`: arbitration outstanding-request limits, saturation/QoS forcing, DRAM state control, watermark sets A-D for urgency/self-refresh/DRAM clock change, watermark change request/ack, timeout enables, global timer, surface check addresses, VTG enable/selection, soft reset, clock control, performance measurement windows, vline snapshot, timeout detection/interrupts, debug index/data, and frequency monitor controls.
- `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`: per-VM-context page-table control and base/start/end address high/low fields, plus default/fault address and VM fault control/status fields.
- `HUBP0_*`: HUBP instance 0 surface pixel format, rotation, mirroring, address/tiling config, primary/secondary luma/chroma viewport starts and dimensions, request sizing for luma/chroma, HUBP enable/blank/disable/VTG/timeout/underflow controls, HUBP clock gates/status, VMPG config, debug data, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ0_*`: HUBPREQ instance 0 surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface/flip/queue/frame pacing/in-use status, expansion mode, TTU QoS watermarks, TTU request-delivery controls for surfaces and cursors, VM system aperture/default/fault/page-table context 0 fields, L1 TLB control, blank/scaler/prefetch/vblank/flip/nominal timing parameters.

## Control Flow

There is no direct control flow in this chunk. All behavior is created by consumers that include this header and use these constants in register read/modify/write helpers.

The implicit runtime flow is hardware-programming flow:

1. Driver code selects a register address from the matching DCN 2.0 address headers or register tables outside this file.
2. It packs a field value with the `__SHIFT` and `MASK` macros from this header.
3. It writes or reads the MMIO register through AMDGPU/DC register-access helpers.
4. Hardware state changes according to the programmed register: audio DMA/codec behavior, hubbub arbitration and watermarks, VM translation/fault handling, HUBP surface fetch, flip handling, prefetch timing, TTU QoS, and perfmon counters.

The perfmon groups imply a common programming sequence outside this chunk: choose event/control selectors, enable counting and interrupts as needed, read low/high counter values, and acknowledge status bits. The VM/HUBP/HUBPREQ fields imply sequencing constraints outside this header, such as configuring VM apertures and page tables before enabling fetches, and programming surface address/tiling/pitch/viewport/timing fields around flips and blanking.

## State And Data Effects

This file segment defines compile-time constants only. It does not allocate storage, mutate memory, perform MMIO, or maintain state by itself.

State affected indirectly by consumers includes:

- MMHUBBUB/VGAIF/WBIF0/DMUIF reset, clock, memory-power, and error status.
- MCIF latency/outstanding/write-combine diagnostic counters.
- DC perfmon instances 4, 5, and 6 state, selected events, counter values, interrupt status, and acknowledgements.
- Azalia audio controller, codec-root, stream, endpoint, input-endpoint, DMA, CRC, payload, and memory-power state.
- DCHUBBUB arbitration, security, return-path DCC, CRC, timeout, clock, timer, and frequency-monitor state.
- DCN VM context page-table ranges, fault defaults, fault reporting, and TLB behavior.
- HUBP0/HUBPREQ0 fetch state for surface format, tiling, viewport, VMID, addresses, metadata addresses, flips, queueing, TTU/QoS, prefetch, vblank, flip, and nominal delivery timing.

Because these are masks and shifts, the main invariant is field-layout accuracy. A wrong bit offset or mask silently programs the wrong hardware bits.

## Dependencies

- This chunk depends on the surrounding generated header conventions and the rest of `dcn_2_0_0_sh_mask.h` for adjacent field definitions. The first visible register, `MMHUBBUB_CLOCK_CNTL`, has its shifts before line 7158.
- Consumers need matching register-address definitions from the DCN 2.0 ASIC register headers; this file supplies field layouts, not register offsets.
- The constants are consumed by AMD display driver register macros and helpers, typically through generated register lists that pair address symbols with `__SHIFT`/`MASK` symbols.
- The field names depend on DCN 2.0 hardware blocks: MMHUBBUB, MCIF, DC_PERFMON, Azalia/HDA, DCHUBBUB, DCN VM, HUBP0, and HUBPREQ0.
- Many fields are meaningful only in combination with other generated headers and driver logic outside this chunk, such as clock/power sequencing, display-mode timing calculations, VM setup, surface flip paths, and audio stream setup.

## Risks And Invariants

- The chunk boundary splits `MMHUBBUB_CLOCK_CNTL`: only masks are visible here, with corresponding shifts above the requested range. Any per-register analysis must merge that register with the previous chunk.
- The file is likely generated from hardware register descriptions. Manual edits risk desynchronizing this header from address headers, register tables, firmware expectations, or other ASIC generations.
- Repeated register families are easy to corrupt mechanically. `DC_PERFMON4/5/6`, `AZF0STREAM0..15`, endpoint/input-endpoint 0..7, VM contexts 0..15, DCC CFG 0..11, VTG 0..5, and luma/chroma HUBP/HUBPREQ register pairs must preserve instance numbering and field symmetry.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and signed-looking `long` suffixes must be preserved exactly for the kernel's existing macro style and C integer behavior.
- Some fields are status/ack/clear bits, such as perfmon interrupt ack, VM fault status, timeout clear, underflow clear, watermark-change ack, and DMU error clear. Consumers must know write-one-to-clear or latch behavior from hardware docs; the macro names alone do not encode full side effects.
- Address fields are split across LSB/MSB registers and often include system/snoop/TMZ attribute bits in the MSB register. Consumers must avoid treating all MSB bits as address bits.
- HUBPREQ0 timing and TTU/QoS fields encode calculated display pipeline timing. Incorrect values can cause underflow, missed flips, VM faults during fetch, or unstable power-management transitions.
- Security/TMZ/VM fields overlap display fetch, metadata, and fault-default behavior. Incorrect programming can affect protected-content paths or fault isolation.

## Unresolved Cross-Chunk References

- The start of `MMHUBBUB_CLOCK_CNTL` is before this chunk; its shift macros are not in the requested range.
- Additional HUBPREQ0 registers continue after line 9826, including per-line delivery, cursor settings, ref-frequency conversion, DRQ limits, and HUBPREQ memory-power fields.
- Register address macros and block instance address mappings are outside this `_sh_mask.h` file segment.
- The driver code that uses these constants for register programming, sequencing, and read/modify/write access is outside this chunk.
- Hardware reset values, access types, write-one-to-clear semantics, and legal enumerated values are not present in this header.
- The source generator or canonical register database for these masks is not visible in this range.


### chunk_f2ad036fa1d0_0005 lines 9827-12331

# Chunk Research: chunk_f2ad036fa1d0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 9827-12331

## Scope

This chunk covers a generated AMD DCN 2.0 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for bit-field shifts and masks, grouped by hardware register comment headers and `addressBlock` comments. There are no functions, types, runtime statements, or executable control paths in this range.

The visible range starts in the tail of the `HUBPREQ0` register block with line-delivery, cursor-setting, reference-clock, DRQ-limit, and memory-power fields. It then defines full register-field maps for HUBPRET, cursor, performance-monitor, XFC, HUBP, and HUBPREQ instances for pipes 0, 1, and 2. The chunk ends mid-register at `DC_PERFMON9_PERFCOUNTER_STATE`, so the remaining fields for that register are in the next chunk.

The chunk contains 2,105 `#define` lines: 1,055 `__SHIFT` constants and 1,050 `_MASK` constants across 355 visible register names. The small mismatch is caused by the line-range boundary ending after several `DC_PERFMON9_PERFCOUNTER_STATE` shift macros but before the corresponding mask macros.

## APIs and Entry Points

This header segment exports macro constants consumed by AMDGPU DC register access code. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for the same field.

The visible exported macro families are:

- `HUBPREQ0_*` tail macros for line delivery timing, cursor request settings, reference-to-pixel clock conversion, DRQ delta limit, and HUBPREQ memory power control/status.
- `HUBPRET0_*`, `HUBPRET1_*`, and `HUBPRET2_*` macros for detiler/output control, memory power control/status, read-line windows, interrupt masks/status/clears, read-line value, and read-line status.
- `CURSOR0_0_*`, `CURSOR0_1_*`, and `CURSOR0_2_*` macros for cursor control, surface address, size, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- `DC_PERFMON7_*`, `DC_PERFMON8_*`, and the beginning of `DC_PERFMON9_*` macros for display performance counter control, counter state, perfmon control, interrupt/misc compare values, and counter value registers.
- `HUBPXFC0_*` and `HUBPXFC1_*` macros for XFC control, xbuffer read base addresses and pitch, delay configuration, underflow status, slave VTG/scaler configuration, and MPC configuration.
- `HUBP1_*` and `HUBP2_*` macros for surface configuration, address/tiling config, primary/secondary viewport geometry, request-size config, HUBP control, clock control, VMPG config, debug DB, and measurement-window control.
- `HUBPREQ1_*` and `HUBPREQ2_*` macros for surface pitch/address/meta-address programming, flip/queue/frame-pacing controls, in-use and earliest-in-use addresses, TTU/QoS controls, VM aperture/page-table/protection-fault fields, blank/destination dimensions, prefetch/vblank/flip/nominal timing parameters, line-delivery settings, cursor request settings, and memory power control/status.

There are no C-callable APIs. The macro API is source-level and must remain synchronized with sibling offset/address headers and generated register lists.

## Register Block Inventory

Visible address blocks:

- Lines 9880-9988: `dce_dc_dcbubp0_dispdec_hubpret_dispdec`, exporting `HUBPRET0_*`.
- Lines 9989-10100: `dce_dc_dcbubp0_dispdec_cursor0_dispdec`, exporting `CURSOR0_0_*`.
- Lines 10101-10238: `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting `DC_PERFMON7_*`.
- Lines 10239-10326: `dce_dc_dcbubp0_dispdec_hubpxfc_dispdec`, exporting `HUBPXFC0_*`.
- Lines 10327-10516: `dce_dc_dcbubp1_dispdec_hubp_dispdec`, exporting `HUBP1_*`.
- Lines 10517-10974: `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, exporting `HUBPREQ1_*`.
- Lines 10975-11083: `dce_dc_dcbubp1_dispdec_hubpret_dispdec`, exporting `HUBPRET1_*`.
- Lines 11084-11195: `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, exporting `CURSOR0_1_*`.
- Lines 11196-11333: `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting `DC_PERFMON8_*`.
- Lines 11334-11421: `dce_dc_dcbubp1_dispdec_hubpxfc_dispdec`, exporting `HUBPXFC1_*`.
- Lines 11422-11611: `dce_dc_dcbubp2_dispdec_hubp_dispdec`, exporting `HUBP2_*`.
- Lines 11612-12069: `dce_dc_dcbubp2_dispdec_hubpreq_dispdec`, exporting `HUBPREQ2_*`.
- Lines 12070-12178: `dce_dc_dcbubp2_dispdec_hubpret_dispdec`, exporting `HUBPRET2_*`.
- Lines 12179-12290: `dce_dc_dcbubp2_dispdec_cursor0_dispdec`, exporting `CURSOR0_2_*`.
- Lines 12291-12331: start of `dce_dc_dcbubp2_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting the beginning of `DC_PERFMON9_*`.

The lines before 9880 are the continuation of the previous `HUBPREQ0` block, whose `addressBlock` comment is outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Register comment headers identify one hardware register.
2. The shift macros for its fields appear first.
3. The mask macros for the same fields normally follow.
4. Related registers are grouped under `addressBlock` comments and repeated by pipe or hardware instance number.

Driver code elsewhere uses these constants with register read/modify/write helpers to compose or extract bit fields. The implied data flow is from generated hardware-register metadata to C preprocessor expansion, then into compiled register programming code.

## State and Data Model

The represented state is hardware state, not C in-memory state. Important state groups include:

- Surface scanout and memory layout state: `HUBP1_*`, `HUBP2_*`, `HUBPREQ1_*`, and `HUBPREQ2_*` surface config, pitch, address, meta-address, tiling, viewport, VM aperture, page table, and protection-fault fields.
- Flip and queue state: `DCSURF_FLIP_CONTROL`, `DCSURF_FLIP_CONTROL2`, `DCSURF_QUEUE_CONTROL`, frame-pacing counters, surface-flip interrupt fields, and in-use address fields.
- Timing and QoS state: TTU/QoS controls, prefetch/vblank/flip/nominal timing parameters, per-line delivery timing, blank offsets, destination dimensions, and reference-clock-to-pixel-clock conversion.
- Power-management state: HUBPREQ, HUBPRET, and cursor memory power force/disable/low-power-state fields and matching status fields.
- Cursor and metadata state: cursor enable/mode/address/size/position/hotspot/stereo/DMDATA fields for instances 0, 1, and 2.
- Interrupt/status state: HUBPRET read-line/vblank interrupt mask/type/clear/status fields, surface flip interrupt fields, XFC underflow status, cursor DMDATA status, and perfmon interrupt/status fields.
- Performance-monitor state: `DC_PERFMON7_*`, `DC_PERFMON8_*`, and partial `DC_PERFMON9_*` counter controls, counter states, compare-value interrupt configuration, and low/high counter values.
- XFC state: XFC enable/format/alpha/region/source-selection/delay/underflow/slave timing/scaler/MPC fields for instances 0 and 1.

The macros encode bit positions and masks as integer constants with an `L` suffix for masks. Consumers are responsible for shifting values into fields and preserving unrelated bits.

## Dependencies

Visible dependencies are structural and generated:

- The macros depend on the hardware register specification for DCN 2.0 and on the generator that emits AMD ASIC register headers.
- They depend on consistent naming with companion headers in the same generated register family, especially address/offset headers that define register addresses and any `*_SHIFT`/`*_MASK` consumers in the AMD display driver.
- Consumer code is expected to use Linux DRM/AMDGPU register helpers and DCN register tables that reference these names by exact token spelling.
- Repeated instance suffixes (`0`, `1`, `2`, and perfmon numbers `7`, `8`, `9`) depend on the surrounding file's larger pipe-instance layout; later chunks continue the same repetition for additional fields and blocks.

No external libraries, includes, functions, global variables, or conditional compilation directives are introduced in this range.

## Risks and Edge Cases

- The chunk begins mid-block. `HUBPREQ0_PER_LINE_DELIVERY_PRE` and later `HUBPREQ0_*` tail registers rely on `HUBPREQ0` context and earlier surface/VM/timing registers from the previous chunk.
- The chunk ends mid-register. `DC_PERFMON9_PERFCOUNTER_STATE` has only five shift macros visible through `PERFCOUNTER_CNT2_STATE__SHIFT`; remaining shifts and all visible masks for that register continue after line 12331.
- Macro correctness is all-or-nothing: a wrong shift or mask silently misprograms hardware fields. There is no type checking or range checking at the macro definition site.
- Naming drift is risky because consumers use exact preprocessor tokens. For example, `HUBPREQ1_*` and `HUBPREQ2_*` are nearly identical but instance-specific; accidental copy/paste or generation mismatch would compile while targeting the wrong hardware block.
- Several fields split addresses into low/high registers and sometimes add system/snoop/TMZ bits in high-address registers. Consumers must combine these consistently with address alignment expectations not visible in this chunk.
- Interrupt and status registers include mask, type, clear, raw status, and latched interrupt status fields in adjacent bits. Misusing a clear mask as a status mask would have side effects in hardware.
- Power-control fields mix multi-bit `*_FORCE` fields with single-bit disable fields and separate status fields. Values need semantic interpretation from hardware documentation outside this header.
- The repeated perfmon and XFC blocks are partial within the whole file; the exact mapping from `DC_PERFMON7/8/9` to display pipes and from `HUBPXFC0/1` to instances is inferred from `addressBlock` comments, not enforced by code here.

## Unresolved Cross-Chunk References

- Previous chunk lines 7158-9826 contain the beginning and most of `HUBPREQ0_*`, including the `addressBlock` comment and earlier surface, VM, prefetch, vblank, flip, and nominal timing fields that this chunk continues.
- Next chunk lines 12332-14832 continues `DC_PERFMON9_PERFCOUNTER_STATE` and likely completes the `DC_PERFMON9_*` block and following register-instance blocks.
- This chunk does not show the file header, include guard, generator provenance, or any comments defining register semantics beyond names.
- This chunk does not show companion address-offset macros or the AMD display driver call sites that combine these shifts and masks with register access helpers.
- Whole-file merge should reconcile repeated instance patterns across all 28 chunks of `dcn_2_0_0_sh_mask.h`; this chunk alone cannot prove that all pipe instances and perfmon numbers are complete or aligned.

## Summary

This chunk is a generated register-field map for a DCN 2.0 AMD display hardware header. It exports shift/mask macro constants for HUBPREQ/HUBPRET/HUBP/cursor/perfmon/XFC register fields across pipe instances 0, 1, and 2. Its main integration contract is exact macro naming and bit accuracy for low-level AMDGPU DC register programming. The highest risks are boundary incompleteness, silent hardware misconfiguration from incorrect masks or shifts, and copy-like instance repetition that can hide wrong-instance token references.


### chunk_586d38d1b08c_0006 lines 12332-14832

# Chunk Research: chunk_586d38d1b08c_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 12332-14832

## Scope

This chunk is a generated register field header slice for AMD DCN 2.0 display hardware. It exports preprocessor constants only: each register field has a `__SHIFT` macro and a matching `MASK` macro, with names encoding the hardware instance, register, and field. There are no C functions, structs, enums, includes, or runtime statements in this range.

The slice contains 2,106 `#define` entries. It begins in the middle of the `DC_PERFMON9_PERFCOUNTER_STATE` register definition and ends in the middle of `HUBP5_DCHUBP_CNTL`, so both boundary blocks depend on adjacent chunks for the full register field set.

## API Surface

The exported API is the macro namespace consumed by AMDGPU DC display register access code, usually through generated register helper tables and macros that combine register addresses from companion headers with field masks and shifts from this file.

Major macro families visible in this chunk:

- `DC_PERFMON9_*`, `DC_PERFMON10_*`, and `DC_PERFMON11_*`: display perfmon/perfcounter fields for counter control, counted value type, state selection, interrupt status/acknowledge, high/low counter values, and read selection.
- `HUBPXFC2_*`, `HUBPXFC3_*`, and `HUBPXFC4_*`: hubp XFC fields for enable bits, pixel/chunk format, XBUF read base/pitch, transfer and precharge delays, prefetch and underflow watermarks, underflow/lost-command status, slave VTG/scaler settings, and MPC destination placement.
- `HUBP3_*`, `HUBP4_*`, and the start of `HUBP5_*`: hubp surface configuration fields for pixel format, rotation, mirroring, address/tiling configuration, primary and secondary viewport coordinates for luma/chroma planes, request-size configuration, blank/disable/underflow control, clock gating/status, VM page size, debug, and DCFCLK/DPPCLK measurement windows.
- `HUBPREQ3_*` and `HUBPREQ4_*`: hub request fields for pitch, VMID, primary/secondary luma and chroma surface addresses, metadata addresses, DCC/TMZ surface controls, flip locking and pending state, queue and frame pacing state, flip interrupts, in-use and earliest-in-use addresses, request expansion modes, TTU/QoS programming, VM apertures and page table addresses, fault defaults, L1 TLB control, blank offsets, destination dimensions, prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor request settings, and hubpreq memory power state.
- `HUBPRET3_*` and `HUBPRET4_*`: hub return fields for DET buffer base, component crossbar source selection, memory power controls/status, read-line control/status, vblank/read-line interrupt masks/types/clears/status, and read-line snapshots.
- `CURSOR0_3_*` and `CURSOR0_4_*`: cursor and DMDATA fields for cursor enable/mode/TMZ/snoop/system/pitch/chunking, cursor address/size/position/hot spot/stereo/destination offset, cursor memory power, DMDATA address/security attributes, update/repeat/mode/size, QoS, underflow status, and software DMDATA payload.

## Control Flow

There is no executable control flow in this chunk. The effective control behavior is declarative: downstream driver code selects a register field macro, shifts an input value by the `__SHIFT` value, applies the corresponding mask, and writes or reads hardware MMIO registers. Status and clear fields imply hardware-side control semantics, such as acknowledging perfmon interrupts, clearing XFC underflow, clearing hubp timeout/underflow status, purging queues, and clearing surface flip/vblank/read-line interrupts.

The repeated instance pattern is important: instance suffixes `3` and `4` usually expose nearly identical field layouts for parallel HUBP/HUBPREQ/HUBPRET/CURSOR/DCF perfmon blocks. The `HUBP5` block starts near the end and is incomplete in this chunk.

## State Represented

The macros represent hardware register state rather than software state. Visible state categories include:

- Surface state: pixel format, tiling, address config, pitches, primary/secondary luma and chroma surface addresses, metadata addresses, DCC enable flags, TMZ/security bits, and in-use/earliest-in-use tracking.
- Timing and fetch state: viewport dimensions, swath/chunk/meta chunk sizing, TTU/QoS thresholds, prefetch, vblank, flip, nominal, per-line delivery, reference-to-pixel frequency conversion, and destination deltas.
- Control/status state: hubp blank/disable/timeout/underflow flags, queue enable/purge/status, flip pending/interrupt/status, XFC underflow/lost command status, perfmon counter activity and interrupt status, and read-line/vblank status.
- Power state: hubpreq memories, hubpret DET/DMROB/PIXCDC memories, cursor CROB memory, and clock gating/status fields.
- VM state: VMID, system aperture bounds/defaults, protection fault defaults, context0 page table base/start/end, L1 TLB controls, and page-table TMZ bits.

## Dependencies

This header slice depends on the broader generated DCN register header set:

- Register address macros for these same registers are expected in companion `dcn_2_0_0_offset.h` or related generated offset headers.
- Driver code depends on exact macro names and bit layouts when using field helpers such as mask/shift composition macros in AMDGPU DC code.
- The chunk's naming scheme depends on the generated address block hierarchy in comments, for example `dce_dc_dcbubp3_dispdec_hubpreq_dispdec`.
- It implicitly depends on hardware documentation or generation scripts as the source of truth; there is no local validation logic in this file.

## Risks

- A wrong mask or shift silently corrupts MMIO programming. Many fields control memory addresses, security/TMZ state, page-table state, interrupts, power gating, and fetch timing, so small transcription errors can cause display corruption, GPU faults, hangs, or security attribute mismatches.
- The file is highly repetitive across instances. Copy/paste or generator drift could leave one instance inconsistent with another even when the hardware layout should match.
- Some field names are unusual or typo-prone, such as `SURFACE_INUSE_RAED_NO_LATCH`; downstream code may depend on the exact generated spelling.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use long integer suffixes. Consumers must handle signedness and width carefully in expressions.
- Boundary incompleteness matters: this chunk starts after the first `DC_PERFMON9_PERFCOUNTER_STATE` fields and ends before the remaining `HUBP5_DCHUBP_CNTL` fields, so a reviewer must not treat the first or last register groups as complete from this chunk alone.

## Unresolved Cross-Chunk References

- The opening `DC_PERFMON9_PERFCOUNTER_STATE` block is missing its earlier `CNT0`, `STATE_SEL0`, `CNT1`, and related initial fields from the previous chunk.
- The larger `DC_PERFMON9` perfmon family begins before this range; register address definitions and earlier counter control fields must be resolved in previous chunks and companion headers.
- `HUBP5_DCHUBP_CNTL` continues after line 14832 with the remaining masks for `HUBP_IN_BLANK`, `HUBP_VTG_SEL`, timeout, interrupt, and underflow fields.
- The rest of instance 5 blocks, likely `HUBP5` clock/debug/measure, `HUBPREQ5`, `HUBPRET5`, cursor, perfmon, and XFC families, are outside this chunk.
- Actual consumers that map these macros into `struct` register lists or `SFR_FIELD`/`REG_FIELD` helper invocations are outside this header slice.


### chunk_0406b52e9cd5_0007 lines 14833-17357

# Chunk Research: chunk_0406b52e9cd5_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 14833-17357

## Scope

This chunk is a generated AMD DCN 2.0 register shift/mask header slice. It defines C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) for the `HUBP5` pipeline tail, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, `DC_PERFMON12`, `HUBPXFC5`, and the beginning of DPP0 blocks (`DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`).

The chunk starts mid-register: lines 14833-14845 contain only the final masks for `HUBP5_DCHUBP_CNTL`; the corresponding register comment and shifts are in the previous chunk. It ends mid-register-family at `CM0_CM_SHAPER_RAMB_REGION_12_13`, with later masks and later RAMB region registers expected in the next chunk.

## APIs and Data Surface

This file exposes no functions or runtime APIs. Its public interface is macro names consumed by AMD display driver register-access helpers. The naming convention is consistent:

- `<block>_<register>__<field>__SHIFT` gives the right-shift amount for a field within a 32-bit MMIO register.
- `<block>_<register>__<field>_MASK` gives the unshifted field mask, usually with an `L` suffix.
- Register group comments (`//HUBPREQ5_DCSURF_FLIP_CONTROL`, etc.) act as generated section labels, not compiled symbols.
- `// addressBlock:` comments identify the hardware address block represented by the following register-field macros.

Major exposed macro groups in this slice:

- `HUBP5`: clock gating/enables, virtual memory page config, request debug, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ5`: surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface control, flips, queue/pacing, in-use addresses, TTU/QoS, VM aperture/page-table/fault settings, display timing/prefetch parameters, cursor timing, and request-memory power control/status.
- `HUBPRET5`: DET buffer/crossbar controls, DET/DMROB/PIXCDC memory power controls, read-line windows/status, and interrupt masks/status/clears.
- `CURSOR0_5`: cursor enable/mode/address/size/position/hotspot/stereo, cursor memory power, and display metadata (`DMDATA`) address/control/QoS/status/software data fields.
- `DC_PERFMON12`: performance counter control/state, perfmon control, counter interrupt status/ack bits, and high/low counter-value reads.
- `HUBPXFC5`: crossbar/frame-composition control, XBUF read base addresses and pitch, delay/prefetch/underflow controls, slave VTG/scaler timing, and MPC destination start.
- `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, `CM0`: DPP clock/reset/CRC/host-read controls; color conversion/format/keyer/cursor controls; scaler coefficient, ratio, init, recout, line-buffer, output-buffer and memory-power controls; color-management matrices, gamut remap, bias, degamma, blend gamma, HDR multiplier, shaper LUTs and region tables.

## Control Flow

There is no executable control flow in this chunk. All lines are preprocessor definitions or generated comments. Runtime behavior is introduced only when other C source files include this header and use the macros to compose, read, or update MMIO register fields.

The implied use pattern in the driver is:

1. Select a register address macro from a companion register-address header.
2. Use this header's `__SHIFT` and `_MASK` constants to pack or extract a field.
3. Read/write the hardware register through AMD display register helper macros.

## State and Hardware Meaning

The macros describe hardware-visible state, not software storage. Notable state clusters visible in this chunk include:

- Display pipe and fetch control state: `HUBP5_DCHUBP_CNTL` flags for blanking, disable, outstanding requests, timeout, and underflow are partially visible at the chunk start.
- Surface fetch state: `HUBPREQ5_DCSURF_*` defines pitch, base addresses, metadata addresses, DCC/TMZ flags, flip pending state, triple-buffering/GSL flags, queue IDs, and in-use addresses for primary/secondary and luma/chroma surfaces.
- Memory management state: `HUBPREQ5_DC_VM_*` and `HUBPREQ5_DCN_VM_MX_L1_TLB_CNTL` define VMID, system aperture defaults, page-table base/start/end, protection fault addresses/defaults, fault interrupt/default handling, L1 TLB enable, and unmapped access behavior.
- Timing and QoS state: `HUBPREQ5_DCN_*_TTU_*`, `BLANK_OFFSET`, `DST_*`, `PREFETCH_SETTINGS`, `VBLANK_PARAMETERS_*`, `FLIP_PARAMETERS_*`, `NOM_PARAMETERS_*`, and per-line delivery fields encode request delivery, prefetch, and vertical blank/flip timing.
- Cursor and metadata state: `CURSOR0_5_CURSOR_*` and `CURSOR0_5_DMDATA_*` define cursor image placement, memory attributes, stereo offset, metadata transport, QoS, and software-injected metadata words.
- Performance monitor state: `DC_PERFMON12_*` fields define counter state selection, threshold/control behavior, interrupt ack/status bits, and counter-value reads.
- DPP/color/scaler state: `DPP_TOP0_*`, `CNVC_*`, `DSCL0_*`, and `CM0_*` define pixel conversion, scaler coefficient RAM access, scaling ratios, recout/MPC geometry, memory power state, color-space conversion matrices, gamut remap matrices, LUT index/data/write enables, and piecewise region descriptors for degamma, blend gamma, and shaper RAMs.

Several field names imply write-one-to-clear or status/ack behavior (`*_CLEAR`, `*_CLR`, `*_ACK`, `*_STATUS`), but this chunk only supplies bit encodings. Correct side effects depend on register documentation and calling code.

## Dependencies

This chunk depends on surrounding generated register headers for full use:

- Companion address headers must define the actual MMIO register offsets for these named registers.
- Earlier/later parts of `dcn_2_0_0_sh_mask.h` define adjacent instances and fields not contained in this range.
- AMD display helper macros/functions must consume these constants to perform masked register operations.
- Hardware documentation or generated source metadata is required to interpret enum values for multi-bit fields such as pixel formats, cursor modes, QoS levels, memory power states, LUT modes, perfmon selections, and scaler filter types.

The prefix numbering indicates this is instance-specific metadata (`HUBP5`, `HUBPREQ5`, `HUBPRET5`, `CURSOR0_5`, `DPP_TOP0`, `CM0`), so equivalent fields for other pipes likely live in other chunks with different numeric prefixes.

## Risks and Gotchas

- The line range cuts through register definitions at both ends. Consumers of this report must merge with adjacent chunks to avoid treating `HUBP5_DCHUBP_CNTL` or `CM0_CM_SHAPER_RAMB_REGION_12_13` as complete based on this chunk alone.
- Many fields share names with suffixes `_C`, `_B`, `_G`, `_R`, `_L`, and numeric surface/cursor indices. Confusing luma/chroma or color-channel variants could program the wrong register bits even though masks look structurally similar.
- `MASK_MASK` macro names such as `SURFACE_GSL_MASK_MASK` and `DPP_CRC_MASK_MASK` are generated from field names ending in `MASK`; they are intentional but easy to mishandle in scripts that strip suffixes naively.
- Several 32-bit masks are full-width (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`). Code using signed `long` assumptions or non-32-bit intermediate types can produce misleading values on some build targets.
- Status/clear/ack fields are mixed in the same registers as enable/type fields for flip interrupts, HUBPRET interrupts, XFC underflow, and perfmon counters. Read-modify-write helpers must preserve unrelated bits and respect hardware clear semantics.
- Large repeated LUT region tables for `CM0_CM_DGAM_*`, `CM0_CM_BLNDGAM_*`, and `CM0_CM_SHAPER_*` have regular pair packing: region N fields generally use low bits and region N+1 fields use upper bits. Off-by-one region indexing would silently write a valid but wrong field.

## Unresolved Cross-Chunk References

- `HUBP5_DCHUBP_CNTL` is incomplete in this chunk. Its comment and `__SHIFT` definitions occur before line 14833; this chunk only includes masks from `HUBP_IN_BLANK_MASK` through `HUBP_UNDERFLOW_CLEAR_MASK`.
- The earlier `HUBPREQ5_DCSURF_*` address and pitch section begins at line 14898, but equivalent address offset macros are outside this file or earlier companion files.
- `CM0_CM_SHAPER_RAMB_REGION_12_13` is incomplete at the end of the chunk. Lines after 17357 should contain its remaining masks and subsequent `CM0_CM_SHAPER_RAMB_REGION_*` definitions.
- The semantic enum values for fields such as `CURSOR_MODE`, `SURFACE_FLIP_TYPE`, `PAGE_TABLE_DEPTH`, `SCL_COEF_RAM_FILTER_TYPE`, `CM_DGAM_LUT_MODE`, and memory power states are not visible in this chunk.
- Other pipe instances (`HUBP0-4`, `HUBP6+`, `DPP_TOP1+`, `CM1+`, etc.) are outside this chunk and must be checked for duplicated or instance-specific differences.


### chunk_ebecb5de9d2f_0008 lines 17358-19874

# Chunk Research: chunk_ebecb5de9d2f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 17358-19874

## Scope

This chunk is a generated AMD DCN 2.0 register field shift/mask header segment. It contains no C functions, structs, runtime branches, or executable control flow. Its externally visible API is a set of preprocessor constants that describe bit positions and masks for memory-mapped display-pipeline registers.

The line range starts inside `CM0_CM_SHAPER_RAMB_REGION_12_13` and ends inside `DSCL2_DSCL_MEM_PWR_CTRL`, so both chunk boundaries are partial register definitions. Complete context for those two registers is in adjacent chunks.

Major address blocks visible in this chunk:

- Tail of DPP0 color-management (`CM0`) shaper RAMB region, memory power, 3D LUT, output offset/scale, and test-debug masks.
- `dce_dc_dpp0_dispdec_dpp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON13` performance counter and monitor masks.
- DPP1 top, CNVC config, CNVC cursor, DSCL, CM, and `DC_PERFMON14` blocks.
- DPP2 top, CNVC config, CNVC cursor, and the beginning of DSCL masks.

## APIs

The API surface is macro-only. The macros follow the generated AMD register-field naming scheme:

- `REGISTER__FIELD__SHIFT` gives the bit offset for packing or extracting a register field.
- `REGISTER__FIELD_MASK` gives the field mask in the 32-bit register value.

Important prefix groups in this chunk:

- `CM0_` covers the tail of DPP0 color-management state, especially shaper RAMB and 3D LUT programming.
- `DC_PERFMON13_` and `DC_PERFMON14_` cover DPP0 and DPP1 display performance monitor instances visible in this file ordering.
- `DPP_TOP1_` and `DPP_TOP2_` cover DPP instance clock gate, soft reset, CRC, and host-read control fields.
- `CNVC_CFG1_`, `CNVC_CUR1_`, `CNVC_CFG2_`, and `CNVC_CUR2_` cover converter pixel format, format control, fixed-point scale/bias, color keying, alpha LUT, and cursor control/color fields.
- `DSCL1_` and `DSCL2_` cover scaler coefficient RAM, tap/filter controls, ratios, init phases, overscan, output sizes, line-buffer partitions, counters, and memory power fields.
- `CM1_` is the largest group in the chunk and covers DPP1 color-management matrices, gamut remap, bias, degamma, blend gamma, shaper, 3D LUT, memory power, and debug fields.

These constants are intended to be paired with register address macros from companion generated headers and used through AMDGPU display register access helpers. The chunk itself does not provide register offsets, enum values, helper functions, or programming sequences.

## Control Flow

There is no executable control flow. The logical order is the hardware/register-generation order:

1. Finish DPP0 `CM0` shaper RAMB region and 3D LUT field definitions.
2. Define DPP0 perfmon instance `DC_PERFMON13`.
3. Define DPP1 top-level, CNVC, cursor, scaler, and color-management fields.
4. Define DPP1 perfmon instance `DC_PERFMON14`.
5. Start DPP2 top-level, CNVC, cursor, and scaler fields.

Within most register comments, shift macros appear before corresponding mask macros. Repeated indexed families, such as RAM region pairs and matrix coefficient pairs, use the same bit layout across many registers.

## State

The represented state is hardware register state, not C program state. Visible state categories include:

- DPP top state: clock enable/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, DPP CRC values/control, and host-read throttling.
- Converter state: surface pixel format, format expansion/conversion, alpha enable, bypass alignment, positive clamp, update pending status, fixed-point bias/scale, color key thresholds, and alpha 2-bit LUT entries.
- Cursor state: enable, expansion, pixel inversion, ROM mode, cursor mode, pixel-alpha modulation, update pending status, cursor colors, and cursor floating-point scale/bias.
- Scaler state: coefficient RAM tap selection/data, scaler mode, tap counts, boundary behavior, 2-tap hardcoded/sharpen controls, manual replication, horizontal/vertical ratios and initial phases for luma/chroma/bottom fields, overscan, OTG blank ranges, recout/MPC sizes, line-buffer format, line-buffer partitions, counters, DSCL memory power, OBUF behavior, and OBUF memory power.
- Color-management state: bypass/update pending, input CSC and alternate input CSC coefficient matrices, gamut remap and alternate gamut remap matrices, bias, degamma LUT mode/index/data/write controls, degamma RAMA/RAMB regions, blend gamma RAMA/RAMB regions, shaper RAMA/RAMB regions, 3D LUT mode/index/data/read-write controls, output normalization/offset/scale, memory power controls/status, and test debug index/data.
- Perfmon state: event selection, counted-value selection, increment/run enable modes, hardware stop/count-off selection, restart and interrupt enable bits, active status, per-counter state selectors, perfmon report count and count-off interrupt status/ack bits, counter-value high/low fragments, and per-counter interrupt status/ack bits.

State transitions such as reset, update pending, interrupt acknowledgement, memory power forcing/disable, LUT write enable, and perfmon run/stop are only represented by masks. Their timing, ordering, and side effects are defined by the hardware and by driver code outside this header.

## Dependencies

- Companion DCN 2.0 register address headers are required to map these field masks to MMIO offsets.
- AMDGPU display register helpers depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming contract.
- Hardware-generated register metadata or DCN 2.0 documentation is needed for semantic values of multi-bit fields such as pixel formats, LUT modes, CSC modes, scaler modes, tap counts, memory power states, CRC selections, and perfmon events.
- Adjacent chunks in this same oversized header supply the missing starts/ends of partial register definitions and neighboring instance families.
- Higher-level DRM/AMDGPU display code supplies locking, pipe selection, register write ordering, double-buffer update rules, and interrupt clearing behavior.

## Risks And Edge Cases

- The chunk starts after the first two shift macros for `CM0_CM_SHAPER_RAMB_REGION_12_13`; the `REGION12` shift definitions and register comment are outside this range.
- The chunk ends after the `DSCL2_DSCL_MEM_PWR_CTRL` shifts through `LB_G4_MEM_PWR_DIS`; remaining `DSCL2_DSCL_MEM_PWR_CTRL` shifts and all masks are outside this range.
- Many generated names include repeated suffixes such as `_MASK_MASK` because the hardware field name itself contains `MASK`. Renaming these would break generated call-site expectations.
- The constants use `L`-suffixed integer literals and are intended for 32-bit register fields. Callers must preserve width and signedness expectations when shifting or combining values.
- Multi-bit masks accept many numeric values that may not be valid hardware enum values. This header does not validate those values.
- The pipe-instance prefixes are visually repetitive. Accidentally mixing `CM0`, `CM1`, `DSCL1`, `DSCL2`, `DPP_TOP1`, or `DPP_TOP2` masks with the wrong register address would compile but program the wrong bit layout or instance.
- Interrupt/status/ack fields expose bits but not write-one-to-clear versus read-only semantics. Driver code must rely on block-specific programming sequences.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `CM0_CM_SHAPER_RAMB_REGION_12_13` and earlier DPP0 CM shaper/blend/degamma definitions.
- The following chunk contains the rest of `DSCL2_DSCL_MEM_PWR_CTRL`, `DSCL2_DSCL_MEM_PWR_STATUS`, OBUF controls, and later DPP2 blocks.
- Register offset macros for all register names here are outside this chunk, likely in companion generated DCN offset headers.
- Field value enums and valid programming sequences for color matrices, LUT RAM selection, 3D LUT access, scaler coefficient RAM updates, memory power state changes, CRC capture, cursor update, and perfmon operation are not present.
- The code that uses these masks to perform MMIO reads/writes, synchronization, update locking, and interrupt handling is outside this generated header segment.


### chunk_d9ea70dddc04_0009 lines 19875-22396

# Chunk Research: chunk_d9ea70dddc04_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 19875-22396

## Scope Summary

This chunk is a generated AMD DCN 2.0 register shift/mask header slice. It contains preprocessor constants only; there are no functions, structs, enums, branches, or executable statements. The exported surface is 2,117 `#define` macros: 1,054 `__SHIFT` constants and 1,063 `_MASK` constants.

The range starts in the middle of the `DSCL2_DSCL_MEM_PWR_CTRL` field definitions, then covers the tail of DPP instance 2 scaler/output-buffer masks, the full visible `CM2` color-management mask block, `DC_PERFMON15`, and DPP instance 3 top/CNVC/cursor/scaler masks. It then enters the `CM3` color-management block and ends in the middle of `CM3_CM_BLNDGAM_RAMA_REGION_32_33`.

## APIs and Entry Points

The API exposed by this chunk is a flat macro namespace for register-field programming:

- Shift macros use the form `<REGISTER>__<FIELD>__SHIFT` and provide the bit offset for a field inside a 32-bit register.
- Mask macros use the form `<REGISTER>__<FIELD>_MASK` and provide the field bitmask, normally with an `L` integer suffix.
- Register grouping is encoded by comment markers such as `// addressBlock: dce_dc_dpp2_dispdec_cm_dispdec`, `// addressBlock: dce_dc_dpp3_dispdec_dscl_dispdec`, and `// addressBlock: dce_dc_dpp3_dispdec_cm_dispdec`.

Major visible macro families:

- `DSCL2_DSCL_MEM_PWR_STATUS`, `DSCL2_OBUF_CONTROL`, and `DSCL2_OBUF_MEM_PWR_CTRL` expose tail DPP2 scaler/output-buffer memory power and output-buffer fields.
- `CM2_*` exposes DPP2 color-management fields: CM bypass/update state, input CSC matrices, gamut remap matrices, bias fields, degamma LUT index/data/write masks, degamma RAM A/B region programming, blend-gamma LUT and RAM A/B region programming, HDR multiplier, memory-power controls/status, dealpha, coefficient format, shaper LUT/RAM A/B programming, 3D LUT mode/index/data/read-write control/output normalization/offsets, and test-debug fields.
- `DC_PERFMON15_*` exposes DPP2/DC performance monitor fields for counter controls, counter state, perfmon controls, current-value interrupt/status/ack fields, and high/low counter reads.
- `DPP_TOP3_*` exposes DPP3 top-level clock, reset, CRC, and host-read fields.
- `CNVC_CFG3_*` exposes DPP3 surface pixel format, format conversion, FP bias/scale, color-key, and alpha 2-bit LUT fields.
- `CNVC_CUR3_*` exposes DPP3 cursor0 control, color, and FP scale/bias fields.
- `DSCL3_*` exposes DPP3 scaler coefficient RAM, mode/tap controls, scale ratios, initial phases, overscan, blanking, recout/MPC geometry, line-buffer format/memory controls, DSCL memory power, and output-buffer controls.
- `CM3_*` begins the DPP3 color-management block and mirrors early `CM2` functionality through input CSC, gamut remap, bias, degamma LUT/RAM A/B, and the first part of blend-gamma RAM A programming.

## Control Flow

There is no runtime control flow inside this header. The effective flow is compile-time and table-driven:

1. DCN 2.0 display source includes `dcn/dcn_2_0_0_sh_mask.h`.
2. Register-table macros or register helper macros reference a register field's `__SHIFT` and `_MASK` symbols.
3. AMDGPU/DC helpers combine field masks, shifts, register offsets from companion offset headers, and runtime values to read, modify, or write MMIO registers.

The order of definitions still matters for human and generator validation: fields are grouped by hardware block and repeated per DPP instance. DPP2 color-management fields precede DPP2 perfmon fields; DPP3 top/CNVC/cursor/scaler fields precede DPP3 color-management fields.

## State and Data Structures

This chunk defines constants, not mutable software state. The hardware state described by the constants includes:

- Scaler and output-buffer state: coefficient RAM selection/data, scaler modes, tap counts, filter ratios and initial phases, overscan/blanking geometry, recout/MPC rectangles, line-buffer format, line-buffer memory groups, LUT/output-buffer memory power force/disable/mode/status, and output-buffer hold/bypass behavior.
- Color-management state: CM bypass/update pending, input CSC and gamut remap matrices for normal and B paths, channel bias, degamma/blend-gamma/shaper LUT indices and data registers, LUT write masks, piecewise RAM A/B start/end/slope/region descriptors, HDR multiplier, dealpha, coefficient format, memory-power controls/status, 3D LUT data path, output normalization/offsets, and test-debug index/data.
- Performance-monitor state: counter event selection, counted-value selection, increment/run modes, hardware start/stop controls, counter state selectors, perfmon report count/control, interrupt enable/status/ack bits, and high/low counter read selectors.
- DPP3 top/converter/cursor state: DPP clock gating and soft reset, CRC controls/values, host-read control, pixel format conversion/crossbar/clamp/alpha behavior, floating-point bias/scale, color-key channels, cursor enable/mode/format/address-mode fields, and cursor color/scale/bias fields.

The macro prefixes encode hardware instance ownership. `CM2`, `DSCL2`, and `DC_PERFMON15` relate to the DPP2 pipeline area visible in this chunk; `DPP_TOP3`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3` relate to DPP3.

## Dependencies

This chunk depends on the outer file context of `dcn_2_0_0_sh_mask.h`, including its include guard and generated naming convention. It is not useful alone without companion register offset definitions and the DC register access helpers that know how to apply masks and shifts.

Visible local include users of the full header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`

Practical consumers also depend on adjacent generated DCN 2.0 headers, especially register offset headers and any local register-list macros that bind `mm...` register names to these field masks and shifts. Same-named fields recur in other DCN version mask headers, so code must include the version-specific header matching the ASIC register layout.

## Risks and Edge Cases

- This is generated hardware metadata. A single incorrect shift or mask can silently program the wrong bits in a display register.
- The chunk starts and ends mid-register-family, so validating only this range can produce false "missing field" conclusions.
- Similar instance blocks are not interchangeable. `CM2` and `CM3` fields often mirror each other, but they target different DPP instances through companion offset/register tables.
- Some masks cover packed paired fields, such as matrix coefficient pairs or region descriptors with LUT offset and segment count in one register. Callers must use both the matching mask and shift.
- Field names with repeated terms are intentional generated names, for example `PERFCOUNTER_OFF_MASK_MASK`; renaming for readability would break macro consumers.
- Register layouts can differ across DCN generations even when symbolic field names are the same. Cross-version search results are useful for comparison but cannot prove compatibility.
- Because macros are untyped integer constants, misuse can compile cleanly: applying a `CM3` mask to a `CM2` register or a DCN 2.0 mask to a different generation may not fail at compile time.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of `DSCL2_DSCL_MEM_PWR_CTRL`, including earlier shift fields for LUT and line-buffer groups G1-G4. This chunk begins at `LB_G5_MEM_PWR_FORCE__SHIFT` and then includes the masks for the full register.
- The previous chunk also contains earlier DPP2 DSCL fields before the memory-power tail; complete DPP2 scaler coverage requires chunk `chunk_ebecb5de9d2f_0008`.
- The next chunk continues immediately after line 22396 with the rest of `CM3_CM_BLNDGAM_RAMA_REGION_32_33` and subsequent `CM3` blend-gamma RAM B, shaper, memory-power, 3D LUT, and debug fields.
- Register offsets for these fields are outside this chunk and must be resolved in companion `dcn_2_0_0_offset.h` data.
- Higher-level behavior, legal field values, sequencing requirements, and lock/update protocols are not encoded here; they must be resolved from DCN 2.0 display code and hardware programming documentation.


### chunk_7f32e1f9a150_0010 lines 22397-24919

# Chunk Research: chunk_7f32e1f9a150_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 22397-24919

## Scope

This chunk is a generated-style DCN 2.0 register shift/mask header slice. It contains preprocessor constants only: no functions, types, inline helpers, storage definitions, or executable control flow. The macros define bit shifts and masks for AMD display pipeline register fields used by driver register programming helpers elsewhere in the tree.

The chunk starts inside `CM3_CM_BLNDGAM_RAMA_REGION_32_33` and ends inside `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33`, so both boundary register blocks are incomplete in this chunk.

## API Surface

The exposed API is a large set of `#define` constants following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended for C preprocessor consumption by AMD display register-field helpers such as `SF(...)` and register-write macros in DCN code. The source file itself does not define those helpers; it supplies the mask/shift tokens that other headers and C files bind into per-IP register tables.

Major macro groups visible in this chunk:

- `CM3_CM_BLNDGAM_*`: blend gamma RAM B programming plus the tail of RAM A region 32/33. Fields cover region start, start segment, linear slope, end, end slope/base, and paired region LUT offsets/segment counts.
- `CM3_CM_*`: color-management controls for HDR multiply coefficient, memory power control/status, dealpha, coefficient format, shaper control, shaper offsets/scales, shaper LUT index/data/write-enable mask, shaper RAM A/B regions, 3D LUT mode/index/data/read-write control, output normalization/offsets, and test debug index/data.
- `DC_PERFMON16_*`: performance counter and perfmon control/state/value fields for a DPP3 perfmon address block.
- `MPCC0_MPCC_*` through `MPCC7_MPCC_*`: repeated multi-plane compositor channel fields for top/bottom selection, OPP id, blend/control modes, stereo/mux status control, update-lock selection, gains, background color channels, memory power, stall status, and status.
- `MPC_*`: global MPC configuration fields for clock/reset, CRC control/selection/results, perfmon event control, bypass background values, stall grace window, host-read control, pending-taken status, update acknowledgements, output muxing, and denormalization/clamp settings.
- `ADR_*`, `CFG_*`, `CUR_*` vupdate-lock set fields: register bitmaps for address/config/current vertical update lock sets 0 through 5.
- `MPCC_OGAM0_MPCC_OGAM_*`: output gamma block 0 controls including mode, LUT index/data/RAM control, RAM A/RAM B start/slope/end/region layout.

The line range contains approximately 2,126 `#define` entries. Numeric constants are 32-bit masks with `L` suffixes and hexadecimal shifts; consumers should treat them as register layout data, not as algorithmic logic.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and mirrors hardware register address-block organization:

1. Complete the tail of CM3 blend-gamma RAM A region 32/33.
2. Define CM3 blend-gamma RAM B and color-management/shaper/3D-LUT field layouts.
3. Enter `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` and define perfmon fields.
4. Define repeated MPCC instance blocks 0 through 7.
5. Enter `dce_dc_mpc_mpc_cfg_dispdec` and define global MPC fields plus output path fields.
6. Enter `dce_dc_mpc_mpcc_ogam0_dispdec` and define MPCC OGAM0 fields, ending mid-register.

Any effective control flow is in downstream code that reads or writes registers using these constants.

## State And Data Model

The chunk represents static hardware state layout:

- Register fields are encoded as bit positions (`__SHIFT`) and bit masks (`_MASK`).
- Paired region registers generally encode two regions per register: low region fields use shift `0x0`/`0xc` with masks such as `0x000001FFL` and `0x00007000L`; high region fields use shift `0x10`/`0x1c` with masks such as `0x01FF0000L` and `0x70000000L`.
- Per-channel RGB/BGR blocks repeat the same layout for `_B`, `_G`, and `_R` channel suffixes.
- MPCC instance blocks 0-7 repeat identical field names under instance-specific prefixes, implying indexed hardware channels selected by macro prefix rather than by C arrays in this file.
- Memory power fields expose force/shutdown/light-sleep controls and status bits for CM3 and MPCC sub-blocks.
- Status fields expose read-only or observational hardware state such as idle, busy, top/bottom selection status, update-pending status, and stall status. The header does not encode access direction; that knowledge must come from register documentation or caller behavior.

There is no mutable C state in the file. State changes happen only when external driver code applies these masks and shifts to MMIO register values.

## Dependencies

Direct dependencies visible in the chunk are limited to preprocessor naming conventions and hardware register layout. The chunk has no `#include` directives, no type references, and no functions.

Downstream dependencies inferred from repository references:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`, and other DCN 2.0 display files include `dcn/dcn_2_0_0_sh_mask.h`.
- MPC-related headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h` reference fields from this chunk with macros like `SF(MPCC0_MPCC_CONTROL, MPCC_BG_BPC, mask_sh)` and `SF(MPCC_OGAM0_MPCC_OGAM_MODE, MPCC_OGAM_MODE, mask_sh)`.
- Register address macros are expected to come from the companion DCN 2.0 offset header, while this file supplies masks and shifts. Correct use requires matching offset and sh/mask headers from the same ASIC register generation.

## Risks

- Because this is generated hardware layout data, a single wrong mask or shift silently corrupts MMIO programming and can produce display corruption, hangs, bad blending, incorrect gamma/color output, broken CRC/perfmon reads, or power-management failures.
- The repeated MPCC0-MPCC7 and RAM region patterns are high-risk for copy/paste or generator drift. Field names differ mainly by numeric prefix or channel suffix, so review by visual inspection is error-prone.
- Boundary chunks are incomplete: this chunk lacks the first `CM3_CM_BLNDGAM_RAMA_REGION_32_33` shift line at 22396 and lacks the final masks for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33` at 24920-24924. A merged report must not treat either boundary register as fully covered here.
- Some constants represent status fields while others represent control fields, but the macro names do not enforce read/write semantics. Misuse depends on downstream call sites.
- Cross-generation headers define similar field names for later DCN versions. Mixing DCN 2.0 offsets with non-2.0 masks, or vice versa, would create hard-to-diagnose register programming errors.

## Unresolved Cross-Chunk References

- Lines before 22397 contain the beginning of `CM3_CM_BLNDGAM_RAMA_REGION_32_33`, including `CM3_CM_BLNDGAM_RAMA_EXP_REGION32_LUT_OFFSET__SHIFT` at line 22396 and the preceding RAM A region sequence. Full blend-gamma RAM A coverage depends on the prior chunk.
- Lines after 24919 complete `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33` with region 33 segment shift and all masks, then continue into the `MPCC_OGAM1` address block. Full OGAM0 RAM B coverage and the transition to OGAM1 depend on the next chunk.
- Companion register offsets and base indices are outside this chunk, likely in `dcn_2_0_0_offset.h`; this chunk alone cannot map field masks to MMIO addresses.
- The semantic meaning of enumerated values for mode fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `CM_SHAPER_LUT_MODE`, `CM_3DLUT_MODE`, and `MPCC_OGAM_MODE` is not present in this header slice and must be resolved from driver logic or hardware documentation.


### chunk_c4364fd413bc_0011 lines 24920-27395

# Chunk Research: chunk_c4364fd413bc_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 24920-27395

## Scope

This chunk is a generated AMD DCN 2.0 register shift/mask header segment for MPC MPCC output gamma (`MPCC_OGAM`) registers. It starts at the tail of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_32_33`, covers the full generated mask/shift blocks for `MPCC_OGAM1` through `MPCC_OGAM5`, and ends inside the `MPCC_OGAM6` RAM B region table at `MPCC_OGAM_RAMB_REGION_20_21`.

The content is declarative preprocessor data only. It defines `#define` constants for bit shifts and masks; it has no C functions, structs, runtime branches, or direct register I/O.

## APIs And Data Defined

- The chunk contributes register-field constants named like `MPCC_OGAM<n>_<register>__<field>__SHIFT` and `MPCC_OGAM<n>_<register>__<field>_MASK`.
- Address blocks covered are `dce_dc_mpc_mpcc_ogam1_dispdec` through `dce_dc_mpc_mpcc_ogam6_dispdec`, plus the final few definitions from the preceding `MPCC_OGAM0` block.
- For each complete `MPCC_OGAM1` through `MPCC_OGAM5` instance, the visible register families are:
  - `MPCC_OGAM_MODE`: 2-bit `MPCC_OGAM_MODE`.
  - `MPCC_OGAM_LUT_INDEX`: 9-bit LUT index.
  - `MPCC_OGAM_LUT_DATA`: 19-bit LUT data.
  - `MPCC_OGAM_LUT_RAM_CONTROL`: write-enable color mask, RAM select, and configuration/status fields.
  - RAM A and RAM B PWL setup registers for RGB start, start segment, linear slope, end, end slope/base, and paired region descriptors from regions `0_1` through `32_33`.
- The `MPCC_OGAM6` block is complete through RAM A and partially complete through RAM B region `20_21`; later RAM B region pairs are outside this chunk.
- Common region-pair layout is repeated throughout: lower region LUT offset at bits `0..8`, lower region segment count at bits `12..14`, upper region LUT offset at bits `16..24`, and upper region segment count at bits `28..30`.

## Control Flow

There is no executable control flow in this range. Runtime flow appears only in consumers that include this header and feed these constants into AMD display register helper macros.

The relevant consumer path is the DCN20 MPC output gamma programming code:

- Resource files instantiate per-MPCC register arrays with `MPC_REG_LIST_DCN2_0(inst)` and populate shared `mpc_shift`/`mpc_mask` tables via `MPC_MASK_SH_LIST_DCN2_0`.
- `dcn20_mpc.c` reads these mask/shift fields into gamma programming helpers, selects RAM A or RAM B through `MPCC_OGAM_LUT_RAM_CONTROL`, writes LUT index/data values, and programs the region start/end/slope registers for the selected MPCC instance.
- Higher-level DC color state enables or bypasses MPCC output gamma through `mpcc_ogam_mode`, `mpcc_ogam_select`, and PWL-disable state, but the mode decisions are outside this header chunk.

## State And Data Effects

- These macros have no storage and mutate no state by themselves.
- At compile time, they become constants used to initialize `struct dcn20_mpc_shift` and `struct dcn20_mpc_mask` fields and to generate register-field update operations.
- At runtime, incorrect values here would affect MMIO writes to MPC output gamma hardware: LUT RAM selection, LUT data indexing, channel write masks, configuration status polling, and PWL region packing for RGB RAM A/B.
- The repeated instance suffixes encode hardware instance identity. `MPCC_OGAM1` through `MPCC_OGAM6` are separate register namespaces even though most field layouts are identical.

## Dependencies

- This file is paired with `dcn_2_0_0_offset.h`, which supplies the register addresses; this chunk supplies only bit shifts and masks.
- Display code includes this header through DCN resource and DMUB paths, notably DCN20/201/21 resource setup and DMUB DCN20 code.
- The main software consumers are `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.h` and `dcn20_mpc.c`, where `SF(...)`, `SRII(...)`, `REG_SET`, `REG_UPDATE_2`, and `REG_GET` depend on matching mask/shift names.
- Enum values for related MPCC OGAM concepts, such as RAM A/B selection and segment-count encodings, are outside this chunk in generated AMD enum headers such as `navi10_enum.h` and later SOC enum files.

## Risks And Invariants

- This is generated hardware interface data. Manual edits are high risk because a single wrong mask or shift silently redirects bitfield writes in display hardware registers.
- The chunk boundaries split generated register families. The first five lines finish a register begun before line 24920, and the final line omits the `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21__MPCC_OGAM_RAMB_EXP_REGION21_NUM_SEGMENTS_MASK` definition at line 27396.
- Field-name spelling is part of the macro API. Consumers refer to suffixes such as `MPCC_OGAM_RAMA_EXP_REGION0_LUT_OFFSET` through generated `SF(...)` macros, so renaming or deduplicating definitions would break compilation.
- The RAM A and RAM B layouts must remain symmetric. The DCN20 MPC programming code switches between RAM A and RAM B while using the same abstract PWL field structure; layout divergence would corrupt bank-switched output gamma programming.
- Region-pair masks must remain positionally consistent across all MPCC instances. The region programming code treats `REGION_0_1` and `REGION_32_33` as endpoints for indexed region writes; instance-to-instance drift would affect only selected pipes and be hard to diagnose.
- The visible `MPCC_OGAM_LUT_RAM_CONTROL__MPCC_OGAM_LUT_WRITE_EN_MASK_MASK` name contains the repeated `MASK_MASK` pattern because the hardware field itself is named `LUT_WRITE_EN_MASK`; this should not be "cleaned up" by text normalization.

## Unresolved Cross-Chunk References

- The beginning of `MPCC_OGAM0` is before this range, including its mode, LUT, RAM A, and most RAM B definitions.
- The rest of `MPCC_OGAM6` RAM B region definitions continue after line 27395, starting with the missing region `21` segment-count mask and then regions `22_23` through `32_33`.
- Register address definitions for all referenced `MPCC_OGAM<n>` registers are in the paired offset header, not this chunk.
- The actual gamma LUT programming algorithms, color-transfer-function conversion, and register write helpers are outside this file in DC MPC and color-management code.
- Hardware reset values, legal enum meanings for `MPCC_OGAM_MODE`, and validation tests for output gamma behavior are not visible in this chunk.


### chunk_4f2daf3e061b_0012 lines 27396-29975

# Chunk Research: chunk_4f2daf3e061b_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 27396-29975

## Scope

This chunk is a generated-style AMD DCN 2.0 register bitfield header segment. It contains C preprocessor constants only: `*_SHIFT` values for field offsets and `*_MASK` values for packed hardware fields. There are no functions, structs, enums, executable statements, includes, or header guards in this line range.

The range starts in the middle of the `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21` register definition, then covers complete blocks for `MPCC_OGAM7`, MPC output CSC/perfmon, ABM0, and OPP pipe instances 0-4. It ends inside `FMT5_FMT_CONTROL`, with the remaining FMT5 control shifts and masks after the chunk.

## APIs And Register Surface

The API surface is the set of preprocessor symbols included by DCN20 display code and consumed through register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SF`, `SRI`, and `OPP_SF`. Each field has the convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major register groups in this chunk:

- Tail of `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21`, plus `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_22_23` through `32_33`.
- Full `dce_dc_mpc_mpcc_ogam7_dispdec` block: `MPCC_OGAM7_MPCC_OGAM_MODE`, LUT index/data/RAM control, RAMA and RAMB start/slope/end controls for B/G/R channels, and RAMA/RAMB region-pair registers `0_1` through `32_33`.
- `dce_dc_mpc_mpc_ocsc_dispdec`: output color-space conversion format, per-output `MPC_OUT0` through `MPC_OUT5` CSC mode and matrix coefficient registers for A and B banks, plus OCSC test/debug index and data.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON17_*` counter control, counter-state, perfmon control, compare/value, high, and low registers.
- `dce_dc_opp_abm0_dispdec`: backlight PWM levels, ABM controls, ACE offsets/slopes/thresholds, histogram/luma statistics, histogram sample rates, bin shift controls, histogram results 1-24, and master lock.
- OPP instance groups for pipes 0-4: `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPEn`, and `OPP_PIPE_CRCn` register masks.
- Start of `dce_dc_opp_fmt5_dispdec`: FMT5 clamp component, dynamic expansion control, and first four `FMT5_FMT_CONTROL` shift fields.

## Control Flow

There is no local software control flow. Runtime behavior is indirect: DCN20 display code pairs these masks/shifts with register offsets from companion `dcn_2_0_0_offset.h` and writes memory-mapped hardware registers.

The visible hardware programming flows implied by these fields are:

- MPCC OGAM programming selects LUT RAM A or B, enables write color masks, programs RAM index/data, writes per-channel piecewise-linear region descriptors, polls/reads config status, and finally selects an output gamma mode.
- MPC OCSC programming selects output CSC mode and loads 3x4 color matrices into A or B coefficient banks for outputs 0-5.
- Perfmon programming selects counters, controls counter state, enables/masks interrupts, and reads captured high/low counter values.
- ABM programming controls backlight PWM levels, adaptive brightness mode, ACE thresholds/curves, luma statistics, histogram bins, and register locking.
- FMT/DPG/OPPBUF/OPP_PIPE/CRC programming controls output formatting, truncation/dithering, clamping, 4:2:0/4:2:2 behavior, display pattern generation, output-buffer segmentation/3D parameters, pipe clock/bypass state, and CRC capture/result reads.

Concrete consumers visible outside this chunk include `dcn20_mpc.c`, where OGAM masks drive output gamma LUT setup and mode selection, and `dcn20_opp.h`, where DPG, OPPBUF, and FMT mask/shift lists populate OPP register-field tables.

## State

This header does not allocate C state. It names hardware state packed into registers:

- MPCC OGAM mutable state: gamma mode, LUT index/data, RAM A/B selection, write enables, config status, start/end/slope/base values, and per-region LUT offsets/segment counts.
- MPC output CSC state: coefficient format, mode, A/B matrix banks, and test/debug index/data.
- DC perfmon state: selected counters, clear/freeze/enable controls, compare values, overflow/underflow status, interrupt/mask bits, and captured counter values.
- ABM/PWM state: ambient/user/target/current/final/minimum duty levels, ABM enable and mode controls, ACE curve tables, histogram/luma counters, sample-rate controls, and master lock state.
- OPP pipe state: formatter clamp/dither/encoding controls, DPG colors and dimensions, OPP buffer segmentation and dummy data, pipe clock/bypass flags, and CRC control/results.

Several fields are status or pending indicators rather than plain write fields, for example `MPCC_OGAM_CONFIG_STATUS`, `DPG_DOUBLE_BUFFER_PENDING`, `OPPBUF_DOUBLE_BUFFER_PENDING`, `OPP_PIPE_CLOCK_ON`, `OPP_PIPE_CRC_ONE_SHOT_PENDING`, and perfmon overflow/underflow flags.

## Dependencies

Direct dependencies are the C preprocessor and the AMD register-definition naming convention. Practical dependencies include:

- Companion register address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`.
- DC register accessor macros and table-building macros that concatenate register and field names with `__SHIFT` or `_MASK`.
- DCN20 MPC code, especially `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn20/dcn20_mpc.c` and `dcn20_mpc.h`, for MPCC OGAM and MPC OCSC masks.
- DCN20 OPP code, especially `sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.h`, for DPG, OPPBUF, and formatter masks.
- ABM code under `sources/linux/drivers/gpu/drm/amd/display/dc/dce/`, which programs `DC_ABM1_*` registers that are defined in this chunk.
- Hardware documentation or register database for DCN 2.0 display blocks; this file appears generated and does not document field access policy beyond bit positions and masks.

## Risks

- Incorrect shifts or masks can silently program the wrong hardware bits. High-impact areas include MPCC OGAM RAM selection/configuration, LUT region descriptors, OCSC matrix coefficients, ABM PWM/ACE controls, formatter dithering/encoding fields, pipe clock/bypass fields, and CRC controls.
- The chunk boundaries split logical registers. Line 27396 is only the final mask for `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21`, and line 29975 stops before the rest of `FMT5_FMT_CONTROL`.
- Many register groups are mechanically repeated across instances. Hand edits can introduce instance skew between MPCC OGAM6/7, OPP pipes 0-4, or CSC outputs 0-5.
- Some fields encode latched status, pending bits, interrupt controls, clear/reset semantics, or hardware locks. The header does not say which fields are read-only, write-one-to-clear, double-buffered, or timing-sensitive.
- OGAM region descriptors are dense paired fields: low region offset/segment at bits 0 and 12, high region offset/segment at bits 16 and 28. A wrong field pairing can corrupt gamma curve layout rather than failing at compile time.
- The constants use `L`-suffixed hexadecimal masks. Consumers assume these masks fit the expected register width and are interpreted consistently by the register helper types.

## Unresolved Cross-Chunk References

- The beginning of the `MPCC_OGAM6` block, including earlier RAMB regions and likely RAMA/mode/LUT fields, is before line 27396.
- `MPCC_OGAM6_MPCC_OGAM_RAMB_REGION_20_21` starts before this chunk; only its final `REGION21_NUM_SEGMENTS_MASK` is visible here.
- The remainder of `FMT5_FMT_CONTROL`, including shifts after `FMT_SPATIAL_DITHER_FRAME_COUNTER_BIT_SWAP` and all masks for the register, is after line 29975.
- Later FMT5 registers, and likely DPG5/OPPBUF5/OPP_PIPE5/CRC5 definitions if present, are outside this chunk.
- The companion offset definitions are not in this chunk, so register addresses and base indices cannot be verified here.
- Consumer initialization tables that instantiate these symbols for DCN20 resources are outside this chunk; this slice cannot prove which of the many visible instance fields are actually referenced by each ASIC path.


### chunk_0785b6ce58a3_0013 lines 29976-32486

# Chunk Research: chunk_0785b6ce58a3_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 29976-32486

## Scope

This chunk is a generated DCN 2.0.0 ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, calls, branches, loops, locks, or direct register accesses in the slice. The usable API surface is the macro namespace consumed by AMDGPU/DC register helpers together with companion register-offset headers.

The range starts in the middle of the `FMT5_FMT_CONTROL` field list and ends after the early `OTG2_OTG_VSYNC_NOM_INT_STATUS` fields. It fully covers complete per-instance blocks for late formatter/OPP pipe 5 definitions, OPP top/DSC/perfmon definitions, ODM instances 0-5, complete OTG timing-generator instances 0-1, and the first timing fields of OTG instance 2.

## Exported APIs and Macro Families

- `FMT5_*` tail macros expose formatter instance 5 fields for pixel encoding, subsampling, CbCr bit reduction bypass, double-buffer pending status, PTI enable, bit-depth/truncation/spatial and temporal dither controls, random dither seeds and offsets, clamp control, side-by-side stereo active width, 4:2:0 memory power control, and 4:2:2 left-edge extra pixel count.
- `DPG5_*` macros describe display pattern generator instance 5: enable/mode, dynamic range, bit depth, resolution selector fields, field polarity, ramp increments and offsets, active dimensions, RGB/YCbCr color pairs, segment offset/width, and double-buffer pending status.
- `OPPBUF5_*`, `OPP_PIPE5_*`, and `OPP_PIPE_CRC5_*` cover output pixel processor pipe 5 buffering, 3D dummy data and padding, pipe clock/digital bypass controls, pipe CRC enable/mode/source/pixel selection, mask selection, and CRC result readback fields.
- `OPP_TOP_CLK_CONTROL` exposes top-level OPP display clock gate disables, ABM clock gate/status fields, and test clock selection.
- `DSCRM0_*` through `DSCRM5_*` each expose the same DSC forward configuration fields: forward enable, OPP pipe source select, double-buffer update pending, and enable status.
- `DC_PERFMON18_*` macros define one display performance monitor block: counter event/value selection, increment/run/interrupt modes, active state, counter state selectors for counters 0-7, global perfmon state/report count/count-off interrupt status and ack, clock enable, run-enable start/stop selectors, per-counter interrupt status/ack, and high/low counter-value readback fields.
- `ODM0_*` through `ODM5_*` cover OPTC input/ODM instance controls: input soft reset and enable state, memory power force/disable/status/default state, segmented/two-pixel/stereo format controls, data-source and DSC source selects, memory selector, H/V 3D structure selection, 4:2:0 enable, bytes per pixel, active width, input clock enable/on status, memory config, and spare register fields.
- `OTG0_*` and `OTG1_*` are complete timing-generator macro sets in this chunk. They cover horizontal/vertical totals, blanking, sync timing and polarity, dynamic refresh rate total min/max/mid control, v-total and vsync interrupt status, trigger A/B routing and manual trigger, force-count-now, flow control, stereo and AV sync controls, master enable, blanking, pipe abort, interlace, readback/status counters, snapshot controls, interrupt controls, update locks and double buffering, blank/black colors and extended color bits, vertical interrupt 0-2 controls, CRC control/window/data/masks, static-screen detection, 3D structure, global swap lock/status, master update mode/locks, clock control, startup/update/ready parameters, global control registers, manual flow/trigger controls, range timing update status, DRR status, DSC start position, pipe update status, and spare register fields.
- `OTG2_*` begins the next timing-generator instance. This chunk includes only the early timing fields through nominal vsync interrupt status: H total/blank/sync controls, H timing divide-by-2 control, V total/min/max/mid, V total dynamic control, V total interrupt status, and nominal vsync interrupt clear/status fields.

## Control Flow and Programming Model

This header has no executable control flow. The field names expose the programming model that driver code elsewhere follows:

- Formatter and OPP programming is staged around double-buffered fields and pending status bits such as `FMT5_FMT_CONTROL__FMT_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DPG5_DPG_STATUS__DPG_DOUBLE_BUFFER_PENDING`, `OPPBUF5_OPPBUF_CONTROL__OPPBUF_DOUBLE_BUFFER_PENDING`, and `DSCRM*_DSCRM_DSC_FORWARD_CONFIG__DSCRM_DSC_DOUBLE_BUFFER_REG_UPDATE_PENDING`.
- CRC and performance monitoring use enable/select/readback flows: configure source/mode/masks, enable or arm capture/counting, poll or service interrupt/status fields, then read result or value registers. This appears in `OPP_PIPE_CRC5_*`, `OTG*_OTG_CRC_*`, and `DC_PERFMON18_*`.
- ODM fields imply a source-routing setup flow from OPP/DSC inputs into OPTC timing: select data source, data format, width, bytes per pixel, memory/clock state, then enable or observe input state.
- OTG fields imply the normal timing-generator sequence: program totals, blanking, syncs, trigger/flow/stereo/interlace options, color fallback values, CRC windows, update-lock behavior, and interrupt positions before or while enabling the timing generator.
- Interrupt-style registers follow common status/clear/mask/type conventions. Examples include v-total events, nominal vsync clear, vertical interrupt controls, global sync events, range timing update, pipe update clears, and perf counter status/ack fields.

## State Represented

The macros represent bit layouts for hardware state, not software-owned variables. Visible state categories include:

- Formatter state for FMT5 pixel encoding, chroma subsampling, bit reduction, truncation, spatial/temporal dithering, dither seeds, clamp configuration, stereo width, 4:2:0 memory power, and 4:2:2 edge handling.
- Test-pattern and output-pipe state for DPG5 colors/dimensions/ramp/segmenting, OPPBUF5 active width/segmentation/pixel repetition/3D padding, OPP pipe 5 clock/bypass state, and pipe CRC results.
- DSC routing state for six DSCRM instances, including the selected OPP pipe source and whether DSC forwarding is enabled or pending update.
- Perfmon state for selected events, per-counter control/state, count-off interrupt state, value high/low readback, run gating, and clock enable.
- ODM input state for six OPTC input blocks, including memory power status, reset, source selection, DSC source, stereo/4:2:0 format handling, active width, input clock status, and spare state.
- OTG0/OTG1 timing state including full scan timing, trigger routing, flow-control input status, stereo/field/interlace status, master enable status, current scan position, frame and vertical-field counters, snapshot state, interrupt positions, CRC data, static-screen detection, global swap-lock synchronization, update locks, DRR last-used total, DSC start position, and flip/DC/cursor update pending/taken status.
- OTG2 timing state is only partially visible and currently limited to early horizontal/vertical timing and nominal vsync/v-total interrupt state.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It is intended to be used with companion DCN 2.0.0 offset/base-index headers, especially the matching register address definitions for `FMT5`, `DPG5`, `OPPBUF5`, `OPP_PIPE5`, `OPP_PIPE_CRC5`, `DSCRM*`, `DC_PERFMON18`, `ODM*`, and `OTG*`.

The actual consumers are AMDGPU Display Core register-access helpers and block-specific driver code that combine an MMIO offset, field mask, and field shift to read, compose, update, or poll hardware fields. Enumeration values for multi-bit fields, register access ordering, clock/power-domain prerequisites, write-one-to-clear behavior, and hardware reset defaults are not defined in this chunk.

## Risks

- The chunk begins mid-register in `FMT5_FMT_CONTROL`; earlier shifts and the register comment are outside this range. Treating this report as a complete formatter-5 description would miss fields before line 29976.
- `OTG2` is only partially present. Code or documentation generated from this chunk alone would describe OTG2 as much smaller than OTG0/OTG1 even though following chunks likely continue the repeated timing-generator layout.
- Many macros encode status, clear, mask, and type bits in adjacent positions. Driver code must preserve unrelated bits and respect write-clear or ack semantics that are not documented here.
- Repeated instance families invite copy/paste or generated-database drift. `DSCRM0-5`, `ODM0-5`, and `OTG0-2` field layouts should remain intentionally aligned unless hardware documentation says otherwise.
- Incorrect masks or shifts in a generated hardware header can silently corrupt unrelated MMIO fields, causing display timing errors, CRC/perfmon misreads, routing failures, or hangs.
- Field widths alone do not document valid value ranges, units, or sequencing constraints. For timing totals, interrupt positions, DSC start positions, color depths, source selects, and power-state controls, the driver must rely on hardware specs and surrounding DC logic.

## Unresolved Cross-Chunk References

- Lines before 29976 contain the beginning of `FMT5_FMT_CONTROL` and preceding FMT5 register definitions, including the comment and first visible control fields.
- Earlier chunks likely define FMT5 clamp component registers, dynamic expansion control, and OPP pipe 4 or earlier OPP/FMT instances, which are needed to compare instance consistency.
- Later lines continue the `OTG2` block after `OTG2_OTG_VSYNC_NOM_INT_STATUS`, starting with additional vertical blank/sync, trigger, control, status, interrupt, CRC, update-lock, GSL, and pipe-update fields.
- Companion `dcn_2_0_0_offset.h` or equivalent generated address headers are required to bind these shift/mask macros to actual MMIO addresses.
- Driver source outside this header is required to resolve semantic questions such as exact enum meanings, legal timing ranges, latch/update sequencing, and interrupt clear behavior.


### chunk_51c413ea334a_0014 lines 32487-34949

# Chunk Research: chunk_51c413ea334a_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 32487-34949

## Scope

This chunk is a generated-style AMD DCN 2.0 register field shift/mask header segment. It contains only preprocessor constants and register-block comments; it does not define C functions, structs, enums, global storage, or executable logic.

The requested range starts partway through the `dce_dc_optc_otg2_dispdec` address block at `OTG2_OTG_V_BLANK_START_END`, completes the visible remainder of the `OTG2` output timing generator field definitions, covers complete `OTG3` and `OTG4` output timing generator field groups, and ends in the early `OTG5` timing setup fields at `OTG5_OTG_V_TOTAL_MIN`.

## APIs And Data Defined

The exported API surface is the macro namespace for DCN 2.0 OTG register fields. Each register field uses the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask.

The chunk covers repeated OTG instance prefixes: `OTG2_`, `OTG3_`, `OTG4_`, and the beginning of `OTG5_`. These instances expose equivalent field layouts for separate output timing generator pipes, with the requested range containing:

- Timing geometry fields: horizontal total/blank/sync, vertical total/min/max/mid, vertical blank, vertical sync, horizontal divide-by-two timing, vertical total control, nominal vsync, and dynamic refresh rate related values.
- Trigger and synchronization fields: `TRIGA`, `TRIGB`, manual trigger controls, trigger source/pipe/polarity/delay/status/clear fields, force-count-now controls, manual force-vsync-next-line, vertical sync control, flow control, global sync status, GSL control/windows/vsync gap, and manual flow control.
- OTG enable and scanout controls: master enable, control/status, blank control, pipe abort, interlace control/status, count reset/control, master update mode, update lock, double-buffer control, global control registers, and vupdate keepout.
- Status and readback fields: current blank/active/sync/update status, horizontal/vertical counters, nominal vertical position, frame/VF/HV counts, pixel data readback, snapshot status/position/frame, update-lock status, pipe update status, and spare register fields.
- Stereo and 3D fields: stereo force-next-eye, stereo status/control, 3D structure control, stereo sync/eye flags, field-number and stereo-select status bits.
- Interrupt and event fields: vertical interrupt 0/1/2 position/control, v-total event status, nominal-vsync interrupt status, global sync event status, range timing update status, interrupt masks/types/clear/ack/status fields, and event-occurrence fields.
- CRC and test/diagnostic fields: CRC control, CRC window A/B X/Y controls, CRC0/1/2/3 data fields, CRC signature masks, static screen control, DSC start position, and request control.
- Color fill fields: blank data color and black color low/high-extension fields for RGB/CrCb/Y channels.
- Clock/update parameter fields: OTG clock enable/status, vstartup/vupdate/vready parameter fields, master update lock controls, global update lock enable, update-lock double-buffer coordinates, and DCCG vupdate mode.

The constants are field-layout definitions only. Paired register address constants live outside this chunk, typically in the corresponding DCN 2.0 offset header.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes macros available to C translation units; all sequencing is imposed by callers that perform MMIO register reads, writes, and read/modify/write operations.

The visible field groups imply common external control flows:

- Timing programming sets total, blank, sync, polarity, interlace, and master-enable fields for a selected OTG instance.
- Dynamic refresh and vtotal adjustment code uses `V_TOTAL_MIN`, `V_TOTAL_MAX`, `V_TOTAL_MID`, `V_TOTAL_CONTROL`, `DRR_CONTROL`, and associated event/interrupt status fields.
- Synchronization code configures trigger sources, manual triggers, force-count-now events, GSL windows, master update locks, and global control/update-lock fields across one or more OTG pipes.
- Interrupt handlers or polling paths read event/status bits and acknowledge/clear fields such as vtotal events, nominal-vsync events, vertical interrupts, global sync events, range timing updates, trigger occurrences, force-count-now, and pipe update status.
- Diagnostics and validation code can program CRC windows, read CRC data/signature fields, capture snapshots, and read pixel/status counters.

The macros themselves do not encode the required ordering, locking, or polling loops for those flows.

## State And Data Effects

The chunk has no C storage and no direct side effects. Its state model is hardware MMIO state represented by bit positions and masks.

When consumed by AMDGPU/DC register access code, these fields affect or observe hardware state:

- `*_MASTER_EN`, `*_CONTROL`, `*_BLANK_CONTROL`, `*_PIPE_ABORT_CONTROL`, and `*_INTERLACE_CONTROL` fields can change timing-generator operation and display scanout behavior.
- `*_UPDATE_LOCK`, `*_DOUBLE_BUFFER_CONTROL`, `*_MASTER_UPDATE_*`, `*_GLOBAL_CONTROL*`, and `*_VUPDATE_KEEPOUT` fields coordinate double-buffered register updates and update-lock timing.
- `*_INT_*`, `*_EVENT_*`, `*_CLEAR`, `*_ACK`, and `*_MSK` fields affect interrupt masking, event acknowledgement, and status reporting.
- `*_TRIG*`, `*_FORCE_COUNT_NOW*`, `*_FLOW_CONTROL*`, `*_GSL*`, and `*_GLOBAL_SYNC_STATUS` fields participate in cross-pipe synchronization and trigger routing.
- `*_STATUS*`, `*_COUNT*`, `*_SNAPSHOT*`, `*_PIXEL_DATA_READBACK*`, and `*_PIPE_UPDATE_STATUS` expose current hardware timing, counters, pending/taken update status, and readback data.
- `*_CRC*`, `*_STATIC_SCREEN_CONTROL`, `*_3D_STRUCTURE_CONTROL`, `*_DSC_START_POSITION`, and color fill fields affect diagnostics, static-screen detection, 3D/stereo behavior, compression start positioning, and generated blank/black pixel values.

Access type, reset values, write-one-to-clear behavior, and valid enumerated values are not present in this mask header.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_0_0_sh_mask.h` for the include guard and adjacent generated definitions. It also depends on the paired DCN 2.0 register offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, for the actual OTG register addresses.

Direct include sites for `dcn/dcn_2_0_0_sh_mask.h` in this source snapshot include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn20/irq_service_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`

The exact `OTG2_`/`OTG3_`/`OTG4_`/`OTG5_` macro names from this chunk may be consumed through generated register lists or higher-level register-field helper macros rather than direct textual references in implementation files. The chunk itself declares no helper functions and imports no kernel APIs.

## Risks And Invariants

- The chunk boundaries split repeated register groups. `OTG2` begins before line 32487, while `OTG5` continues after line 34949. A per-file merge must include adjacent chunks for complete instance definitions.
- Field masks and shifts must remain paired exactly. A wrong bit offset or mask width can silently program the wrong MMIO bits.
- OTG instance prefixes are semantically important. `OTG2`, `OTG3`, `OTG4`, and `OTG5` describe distinct timing generator instances and should not be collapsed unless the consuming code intentionally indexes equivalent hardware blocks.
- Many fields are write-sensitive: clear/ack bits, update-lock controls, master-enable controls, pipe abort, trigger clear/manual trigger, force-vsync/force-count controls, and interrupt masks/types can affect live display state.
- The header does not document reserved bits, reset values, clock/power prerequisites, or whether status bits are sticky, read-only, write-one-to-clear, or level-triggered.
- Generated mask headers and offset headers must come from the same register database and ASIC generation. Mixing DCN 2.0 masks with another generation's offsets can corrupt register programming.
- Several field names include hardware spelling such as `OCCURED`; consumers must use the exact generated names despite spelling inconsistencies.

## Unresolved Cross-Chunk References

- The start of the `OTG2` address block is before this chunk, including `OTG2_OTG_H_TOTAL`, horizontal blank/sync/control fields, vertical total/min/max/mid fields, `OTG2_OTG_V_TOTAL_CONTROL`, `OTG2_OTG_V_TOTAL_INT_STATUS`, and `OTG2_OTG_VSYNC_NOM_INT_STATUS`.
- The rest of the `OTG5` address block is after this chunk, beginning with `OTG5_OTG_V_TOTAL_MAX` and continuing through the same OTG trigger, status, interrupt, CRC, update-lock, GSL, global-control, DRR, DSC, pipe-update, and spare-register families visible for `OTG3` and `OTG4`.
- Earlier chunks are needed to confirm whether `OTG0` and `OTG1` have identical field layouts and whether the `OTG2` prefix is part of a larger repeated pattern.
- Later chunks are needed to confirm the full `OTG5` layout and any following address blocks.
- Register address macros are outside this file in the paired offset header.
- Actual register access helpers, instance-selection tables, locking rules, interrupt dispatch, and hardware sequencing are defined outside the requested range.


### chunk_37d13be18335_0015 lines 34950-37364

# Chunk Research: chunk_37d13be18335_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 34950-37364

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains no functions, structs, runtime branches, or storage definitions. The exported API surface is preprocessor constants that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for memory-mapped display registers. In this line range there are 2167 `#define` entries: 1091 shift constants and 1076 mask constants.

The chunk starts mid-register-family in the OPTC timing generator 5 (`OTG5`) block and ends in the middle of the `DP_AUX0_AUX_SW_STATUS` field list. It also crosses multiple address block comments that partition generated register definitions by hardware block.

## API Surface

The visible API consists of macros named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed indirectly by AMD display register helper macros such as `REG_SET`, `REG_SET_N`, `REG_GET`, `REG_UPDATE`, `FN(reg, field)`, and `FD(reg__field)`. The corresponding register address macros are expected to live in `dcn_2_0_0_offset.h`, using matching register names such as `mmOTG5_OTG_V_TOTAL_CONTROL`.

Major exported register groups visible in this chunk:

- `OTG5_*`: timing generator 5 vertical timing, triggers, blanking, interlace, stereo, snapshots, interrupts, double-buffering, CRC, static-screen detection, global sync lock, vupdate keepout, DRR, DSC start position, pipe update status, and spare register fields.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, `OPTC_MISC_SPARE_REGISTER`: OPTC miscellaneous source selection, clock, output data merger memory power, and spare fields.
- `DC_PERFMON19_*`: OPTC-side display controller performance monitor 19 counter control, counter-state selection, report/count-off control, interrupt status/ack bits, and counter value readout fields.
- `DC_I2C_*`: DIO I2C software and hardware DDC control, arbitration, interrupt control, status, per-DDC speed/setup, transaction descriptors, data, EDID detection, and DDC read-request interrupt fields.
- `DIO_*`, `DCE_VCE_CONTROL`, `DIG_SOFT_RESET`: DIO scratch registers, memory power status/control, clock control, power management, digital soft reset controls, HDMI RX status timer, PSP/generic interrupt status/clear/message fields.
- `HPD0_*` through `HPD5_*`: hot-plug-detect interrupt status/control, HPD control, fast-train control, and toggle filter control fields for six HPD instances.
- `DC_PERFMON20_*`: DIO-side display controller performance monitor 20 definitions parallel to `DC_PERFMON19_*`.
- `DP_AUX0_AUX_*`: beginning of DisplayPort AUX channel 0 control, software control, arbitration, interrupt control, and the start of software status fields.

## Control Flow

There is no executable control flow in this chunk. Operational sequencing is implied by register semantics:

- Timing generator control flows are represented by fields for enabling/disabling `OTG5`, forcing count snapshots, selecting trigger sources, handling vertical total changes, double-buffering updates, locking master update state, and reporting pipe update status.
- Interrupt-like flows use repeated `*_INT`, `*_ACK`, `*_MASK`, `*_STATUS`, and `*_CLEAR` field triplets/quartets. These appear in vertical total, vertical interrupts, range timing, I2C, HPD, perfmon, PSP, and AUX blocks.
- I2C and AUX flows expose software-start/status fields (`AUX_SW_GO`, `AUX_SW_DONE`, `DC_I2C_SW_STATUS`), arbitration fields, timeout/error status bits, and read/write byte count fields. Driver code must combine these fields with polling or interrupt handlers in other files.
- Power-management flows are declarative: `ODM_MEM_PWR_*` and `DIO_MEM_PWR_*` fields expose control/status bits for memory power gating and light/deep sleep state, but this header does not sequence those transitions.

## State

The state represented here is hardware register state, not C object state. State categories include:

- Display timing and frame state: vertical totals, blank/sync windows, current line/frame counters, nominal vertical position, stereo field/eye state, global sync lock state, and pipe update state.
- Control latches and one-shot actions: trigger clear/manual trigger bits, force-count-now, count reset, master update lock, snapshot lock, interrupt ACK bits, HPD clear/ack bits, soft reset fields, and AUX/I2C transaction start fields.
- Readback/status fields: OTG pixel readback, CRC data, interrupt status, memory power status, clock status, I2C/AUX receive errors, HPD level/rx status, and perfmon counter values.
- Configuration fields: source selectors, polarity selectors, clock gates, timeout enables, DDC speed/setup timings, transaction byte counts, masks, CRC window bounds, static-screen thresholds, and filter timers.

Several fields intentionally alias one bit position/mask under two names. For example, `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_USE_AUX_REG_REQ` and `DP_AUX0_AUX_ARB_CONTROL__AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask, as do the DMCU AUX request aliases. Consumers must know whether the shared bit is interpreted as a request or pending status in the current access direction.

## Dependencies

Direct dependencies are preprocessor-only:

- Requires inclusion in a C compilation unit or another header that uses these macros.
- Depends on matching register offset/base-index definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`.
- Depends on AMD display register access helpers that construct field descriptors from `REGISTER__FIELD` names and apply the associated shift/mask values.
- Depends on hardware documentation or generated register database correctness; the header itself has no validation logic.

Visible external semantic dependencies:

- Interrupt source mappings for I2C/DDC/HPD paths are defined outside this file, for example under `include/ivsrcid/dcn/`.
- Register helper macros in the display stack assume the `__SHIFT` and `_MASK` constants are paired and named exactly according to generated conventions.
- `DC_PERFMON19` and `DC_PERFMON20` fields depend on perfmon control code elsewhere to select counters, start/stop collection, acknowledge count-off interrupts, and read high/low counter values consistently.

## Risks

- Because this is generated bitfield data, a single incorrect mask or shift silently corrupts MMIO operations at runtime. Failures can appear as display timing instability, broken HPD/I2C/AUX communication, failed link training, lost interrupts, power-gating problems, or invalid performance counter reads.
- Several status/control fields are write-one-to-clear or ACK-style by naming convention. Incorrect use of `_ACK`, `_CLEAR`, or `_MASK` fields can lose interrupts or leave interrupt lines asserted.
- The chunk starts and ends mid-logical block: preceding `OTG5` horizontal/vertical definitions are outside this chunk, and following `DP_AUX0` status/transaction definitions continue after the chunk. Any per-file synthesis must merge adjacent chunks to avoid incomplete block descriptions.
- Repeated HPD0-HPD5 and DDC1-DDC6 patterns create copy/paste risk in consumers. Instance-specific register addresses and masks must remain aligned by suffix.
- Aliased field names with identical masks can be semantically directional. Treating a pending/status alias as a write request alias, or the reverse, can be wrong even when the bit position is identical.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers handling unsigned register values correctly.

## Unresolved Cross-Chunk References

- The `OTG5` block began before line 34950. Horizontal timing, earlier vertical total fields, and the address-block marker for the OPTC timing generator are outside this chunk.
- The `DP_AUX0_AUX_SW_STATUS` register is incomplete at line 37364. Additional SW status masks and likely later AUX LS/status/data/timing registers must be read from the following chunk.
- File-level purpose and include relationships require earlier/later chunks: this slice does not include the header guard close context except by whole-file inspection, and it does not include all generated register families.
- Consumer code that maps these generated fields into register lists is outside this source file. The final merged report should connect this header to the DCN 2.0 resource, timing generator, AUX, I2C, HPD, perfmon, and DMUB/DC register access code that includes it.


### chunk_79290fb56305_0016 lines 37365-39709

# Chunk Research: chunk_79290fb56305_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 37365-39709

## Scope

This chunk is a middle slice of the generated AMD DCN 2.0 register shift/mask header. It contains only preprocessor constants for hardware register bit fields: 2,180 visible `#define` lines, including 1,083 `__SHIFT` symbols and 1,097 `_MASK` symbols across 148 visible register names.

The slice starts inside the `DP_AUX0_AUX_SW_STATUS` register-field family, after earlier shift definitions for that register have already begun in the previous chunk. It then covers the remainder of the `DP_AUX0` AUX field definitions, complete repeated `DP_AUX1` through `DP_AUX5` AUX blocks, and the beginning of the `DIG0` digital transmitter/audio/HDMI field definitions. The range ends inside `DIG0_AFMT_GENERIC_2`, before the final byte mask for that register and before later `DIG0` generic packet fields.

## APIs And Data Defined

The public API surface is macro-only. Consumers include this header and refer to symbols with the generated form:

- `<REGISTER>__<FIELD>__SHIFT`: the bit position for a register field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for the same field.

No functions, typedefs, structs, storage objects, inline helpers, or enum values are defined in this chunk. The constants are part of the compile-time hardware interface used by AMDGPU/DCN register access code.

Visible register families include:

- `DP_AUX0`: completion of `AUX_SW_STATUS`, then `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, DPHY TX/RX controls and status, GTC sync control/error/controller/status fields, and `AUX_PHY_WAKE_CNTL`.
- `DP_AUX1` through `DP_AUX5`: complete repeated AUX register blocks for control, software control, arbitration, interrupts, software and link-service status/data, DPHY timing/status, GTC sync, and PHY wake control.
- `DIG0_DIG_*`: front-end control, output CRC control/result, clock/test/random pattern controls, and FIFO status.
- `DIG0_HDMI_*`: metadata packet control, generic packet controls, HDMI control/status, audio packet control, ACR/VBI packet controls, infoframe controls, general control, double-buffer control, and generic packet line selectors.
- `DIG0_AFMT_*`: audio format controls, ISRC payload/status fields, MPEG infoframe fields, and generic packet header/data byte fields.
- `DIG0_DME_CONTROL`: dynamic metadata engine enable, stream type, HUBP requestor, and metadata double-buffer status/control fields.

The chunk marks address-block transitions for `dce_dc_dio_dp_aux1_dispdec` through `dce_dc_dio_dp_aux5_dispdec`, then `dce_dc_dio_dig0_dispdec`. `DP_AUX0` began in an earlier address block before this chunk.

## Control Flow

There is no runtime control flow in this line range. The effective flow is compile-time and data-driven:

1. A driver source file or generated register definition layer includes this header.
2. Register helper macros combine these shift and mask constants with register offsets from sibling ASIC register headers.
3. Driver code reads, writes, polls, acknowledges, or updates MMIO registers by applying the relevant `_MASK` and `__SHIFT` definitions.

The hardware behavior implied by the names includes AUX transaction sequencing, interrupt acknowledgement/masking, GTC sync lock/error reporting, HDMI packet scheduling, audio/infoframe packet formatting, CRC/test-pattern setup, FIFO observation, and metadata double-buffer handoff. The actual branch logic and ordering for those operations live in DCN/AMDGPU source files outside this generated header.

## State And Data Effects

The chunk has no direct mutable software state and no side effects. It describes bit layouts for mutable display-engine hardware state that is changed elsewhere through MMIO.

Important state domains represented here:

- AUX channel transaction state: request/done bits, reply byte counts, timeout/overflow/error flags, hot-plug disconnect detection, receive framing errors, arbitration status, link-service updates, and CP IRQ reporting.
- AUX channel data windows: software and link-service data bytes, indexes, read/write selection, and auto-increment control.
- AUX PHY timing: TX reference selection/rate/divider, precharge/OE timing, RX start/receive windows, transition filtering, threshold allowances, phase detection lengths, timeout length/multiplier, and TX/RX status timing.
- AUX GTC synchronization: enablement, impedance calibration, lock acquisition/maintenance parameters, retry/error thresholds, lock complete/lost/timeout/error flags, phase-adjust status, controller state, and sync status counters.
- Digital transmitter state: DIG front-end reset/clock/OTG selection, CRC controls/results, test/random pattern configuration, FIFO fullness/overflow/underflow flags, HDMI enable/deep-color/packet-state bits, and HDMI status conditions.
- Packet/audio metadata state: HDMI generic packet lines, infoframe enable/update bits, audio layout/channel/HBR fields, ISRC byte payloads, MPEG info payloads, audio format generic header/data bytes, and DME metadata double-buffer ownership.

Repeated instance families are a core invariant. The `DP_AUX1` through `DP_AUX5` blocks mirror the same field structure with only the instance prefix changed. Consumers can rely on instance-specific macro names while using common AUX programming logic.

## Dependencies

- Depends on the C preprocessor and normal kernel header inclusion semantics.
- Pairs with sibling DCN 2.0 offset/base-address headers that define register addresses; this file only defines field positions and masks.
- Consumed by AMDGPU DRM display/DCN register-access helpers, commonly through generated register lists and read-modify-write helpers that expect matching `__SHIFT` and `_MASK` names.
- Field semantics depend on AMD DCN 2.0 hardware documentation or the upstream register database used to generate this header.
- Correct runtime behavior depends on callers using these constants with the matching DCN 2.0 ASIC register offsets. Reusing them with another generation or instance map would target incorrect bits.

## Risks And Invariants

- Shift/mask consistency is critical: each `<REGISTER>__<FIELD>__SHIFT` must match the low set bit of `<REGISTER>__<FIELD>_MASK`, and the mask width must match the hardware field width.
- Repeated AUX instance blocks create copy/generation drift risk. A single incorrect `DP_AUXn` field can affect only one connector/AUX engine, which may make failures hardware-port-specific.
- Several fields are interrupt, acknowledgement, clear, reset, double-buffer, arbitration, or enable bits. Incorrect masks can acknowledge the wrong event, leave interrupts masked, force stale packet metadata, or corrupt transaction ownership.
- Boundary risk is present at both ends: the chunk begins after the `DP_AUX0_AUX_SW_STATUS` family has already started and ends before `DIG0_AFMT_GENERIC_2` is complete.
- Many masks use `L`-suffixed hex constants, including high-bit masks such as `0x80000000L` and `0xE0000000L`. This is normal for generated kernel register headers, but mechanical type changes can alter diagnostics or signedness assumptions on some hosts.
- The file is generated hardware metadata with little inline semantic documentation. Literal correctness is best validated against the generator/source register database, not by local style review.

## Unresolved Cross-Chunk References

- The beginning of `DP_AUX0_AUX_SW_STATUS` is in the previous chunk; only its trailing shifts and all masks are visible here.
- The address block and early `DP_AUX0` registers before `AUX_SW_STATUS` are outside this chunk.
- `DIG0_AFMT_GENERIC_2__AFMT_GENERIC_BYTE11_MASK` and the subsequent `DIG0_AFMT_GENERIC_3` through later packet controls continue in the next chunk.
- The include guard opening/closing and the rest of the generated header are outside this range.
- Register offsets, base indices, and higher-level DCN register helper macros are not visible in this chunk and must be joined from sibling ASIC register headers and AMDGPU/DCN source.
- Runtime call sites that use these AUX, HDMI, AFMT, DME, and DIG macros are outside this range, so this chunk cannot confirm the exact sequencing or polling logic used by the driver.


### chunk_48b40306b10e_0017 lines 39710-42146

# Chunk Research: chunk_48b40306b10e_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 39710-42146

## Scope

This chunk is a generated-style AMD DCN 2.0 register field shift/mask header slice. It covers the tail of the DIG0 display encoder mask definitions, all visible DP0 display decoder field definitions in this range, a large DIG1 display encoder block, and the start of DP1 display decoder field definitions. It begins inside `DIG0_AFMT_GENERIC_2` with only the final byte mask visible, and it ends inside `DP1_DP_MSA_TIMING_PARAM3` before that register's high-word masks are complete.

There are no functions, structs, enums, or executable statements in this chunk. The public surface is entirely C preprocessor constants of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Shape

The chunk exports register bitfield metadata for DCN 2.0 display I/O programming:

- `__SHIFT` macros define the least significant bit position of a hardware register field.
- `_MASK` macros define the bit mask for isolating or updating the same field.
- Field definitions are grouped by register comments, with shifts generally listed first and masks following.
- Consumers combine these macros with register address definitions from `dcn_2_0_0_offset.h` and AMD register helper macros such as stream/link encoder field table builders and `REG_*` read/write/update helpers.

Major register families visible in the chunk:

- DIG0 AFMT and HDMI packet fields: generic payload bytes, generic packet line controls, HDMI ACR N/CTS values and status, audio infoframe fields, IEC 60958 channel-status fields, audio CRC controls/results, ramp test controls, audio/status/packet controls, VBI and infoframe controls, AFMT audio clock control, generic update controls, HDMI immediate-send controls, and force-disable.
- DIG0 digital backend and TMDS fields: backend source/mode/HPD selection, enable/symbol-clock state, lane enables, TMDS sync/control characters, feedback delay/select, DC balancer controls, generated control bits, and version/type.
- DP0 link and video fields under `dce_dc_dio_dp0_dispdec`: link control, pixel format, MSA colorimetry and misc, stream control, steer FIFO, video timing/N/M, link framing, HBR2 eye pattern, VBID, and interrupt control.
- DP0 DPHY and training fields: DPHY controls, training pattern selection, symbol generation, 8b/10b control, PRBS and scrambler control, CRC enable/control/results, MST CRC status, fast training and fast training status, bit-scrambler/symbol-replacement swap, and HBR2 pattern control.
- DP0 secondary packet, audio, metadata, and MST/MSO fields: `DP_SEC_CNTL*`, GSP enable/send/status/line fields, framing controls, audio N/M and readbacks, timestamp and ASP packet controls, MSE rate/update/SAT/link timing/misc/status, MSA timing params, MSO controls, DSC controls and bytes-per-pixel, double-buffer controls, MSA VBID misc, metadata transmission, and ALPM control.
- DIG1 frontend, HDMI, DME, AFMT, backend, and TMDS fields: front-end source/start/clock/pixel encoding/color format, output CRC, clock/test/random-pattern/FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic/GC/DB controls, metadata engine controls, ISRC and MPEG info packets, generic packet payload and header bytes, audio info/60958/CRC/ramp/status controls, backend/TMDS/lane/AFMT update controls, and force-disable.
- DP1 link, DPHY, secondary packet, audio, MSE, and partial MSA timing fields: analogous to the earlier DP0 definitions through `DP1_DP_MSA_TIMING_PARAM3`, but the chunk stops before all `DP1_DP_MSA_TIMING_PARAM3` masks are present.

## Control Flow

There is no runtime control flow in this chunk. Including this header only makes macro constants available at compile time.

Downstream control flow is supplied by AMD display driver code:

1. A DCN 2.0 component includes `dcn_2_0_0_offset.h` and `dcn_2_0_0_sh_mask.h`.
2. Component code maps logical stream/link encoder fields to register offsets, masks, and shifts.
3. Runtime helpers read, write, poll, or update memory-mapped hardware registers.
4. Values are shifted and masked using the constants from this chunk.

Examples visible elsewhere in the tree include `dcn20_stream_encoder.c` writing `AFMT_GENERIC_0` through `AFMT_GENERIC_7`, updating `AFMT_VBI_PACKET_CONTROL`, and programming HDMI/DP metadata packet fields, plus `dcn20_link_encoder.c` setting `TMDS_CTL_BITS.TMDS_CTL0` and using lane-enable fields.

## State And Invariants

This chunk defines immutable compile-time metadata, not mutable program state. The state represented by the constants is hardware register state in DCN display encoder and DisplayPort blocks.

Important invariants visible in this range:

- Most fields appear in shift/mask pairs with identical register and field names.
- Repeated DIG instances use the same layout pattern: `DIG0_*` and `DIG1_*` groups expose analogous AFMT, HDMI, TMDS, backend, lane, and force-disable fields.
- Repeated DP instances use the same layout pattern: `DP0_*` and `DP1_*` groups expose analogous link, DPHY, secondary packet, MSE, and MSA fields where both instances are visible.
- Generic AFMT payload registers pack four bytes per 32-bit register at shifts `0x0`, `0x8`, `0x10`, and `0x18`, with byte masks `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`.
- HDMI ACR CTS fields are 20-bit values shifted by `0xc` with mask `0xFFFFF000L`; ACR N fields are 20-bit values at shift `0x0` with mask `0x000FFFFFL`.
- Several pending/status/ack fields are one-bit latch-style fields, especially AFMT update pending bits, DP secondary packet send pending/deadline bits, CRC done bits, collision status/ack, audio mute status, and MSE update status.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, and `0xFC000000L` are common and rely on the kernel register helpers treating these constants as 32-bit register masks.

Address block transitions visible in this slice:

- The initial DIG0 definitions inherit the preceding DIG0 address block from before line 39710.
- Line 40184 starts `dce_dc_dio_dp0_dispdec`.
- Line 40831 starts `dce_dc_dio_dig1_dispdec`.
- Line 41719 starts `dce_dc_dio_dp1_dispdec`.

## Dependencies

Direct dependencies are minimal because this is a constant header. Meaningful companion files and consumers include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, which provides matching register offsets and base indices.
- DCN 2.0 display components that include this header, including `display/dmub/src/dmub_dcn20.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `drivers/gpu/drm/amd/amdgpu/gmc_v10_0.c`.
- Stream and link encoder code under `display/dc/dio/dcn20`, which uses these fields through table macros and `REG_*` helpers.
- Hardware register specifications for DCN 2.0/DCIO, which are the source of truth for the bit positions and masks.

## Risks And Edge Cases

- The chunk starts mid-register: line 39710 is only `DIG0_AFMT_GENERIC_2__AFMT_GENERIC_BYTE11_MASK`; the register comment, shifts, and earlier masks for `DIG0_AFMT_GENERIC_2` are in the previous chunk.
- The chunk ends mid-register: `DP1_DP_MSA_TIMING_PARAM3` includes shifts and the first two masks, but the `DP_MSA_HSYNCWIDTH` and `DP_MSA_HSYNCPOLARITY` masks continue after line 42146.
- Generated repetition across `DIG0`/`DIG1` and `DP0`/`DP1` makes copy or regeneration errors easy to miss; transposing one field between instances can compile but program the wrong hardware lane, packet slot, or timing field.
- Consumers assume exact naming alignment between offset, mask, shift, and field table macros. A typo in register prefix, field name, `__SHIFT`, or `_MASK` can cause build failures or silent incorrect bit updates.
- Packet update and pending bits are timing-sensitive. Misprogramming AFMT generic update, HDMI generic immediate-send, DP GSP send, or DP secondary framing fields can produce stale metadata, missed packets, or packet collisions.
- Link training and PHY-related fields affect physical DisplayPort/TMDS behavior. Incorrect masks for DPHY, scrambler, PRBS, CRC, fast training, lane enable, or TMDS controls can cause link-training failures that appear far from the register definition.
- Full high-word masks and signed `L` suffix constants should remain consistent with existing AMD register helper casts; changing these literals can alter integer promotion behavior around bit 31.
- Several status/ack fields share registers with control fields. Callers need read-modify-write helpers that preserve unrelated bits and use the documented ack semantics.

## Unresolved Cross-Chunk References

- The complete `DIG0_AFMT_GENERIC_2` definition begins before line 39710; this chunk only shows its final byte-11 mask.
- The file header, include guard, earlier address blocks, and earlier DIG0 frontend/HDMI/generic-packet definitions are outside this chunk.
- Matching register address macros are in `dcn_2_0_0_offset.h`, not in this chunk.
- Runtime helper definitions and field-table macros such as stream/link encoder `SE_SF`/`LE_SF` users are outside this source slice.
- The DP1 block continues after line 42146 with the remaining `DP1_DP_MSA_TIMING_PARAM3` masks, `DP1_DP_MSA_TIMING_PARAM4`, MSO, DSC, later secondary packet controls, metadata, ALPM, and any subsequent address blocks.
- The chunk does not prove which of the visible status or pending bits are read-only, write-one-to-clear, or write-trigger bits; that requires the hardware spec or the out-of-chunk driver call sites.


### chunk_dc22d6c7eacf_0018 lines 42147-44570

# Chunk Research: chunk_dc22d6c7eacf_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 42147-44570

## Scope

This chunk is a middle slice of the generated DCN 2.0.0 ASIC register shift/mask header. It contains preprocessor constants for display output blocks, not executable C. The requested range starts inside the `DP1_DP_MSA_TIMING_PARAM3` register field definitions and ends inside the `DIG3_TMDS_STEREOSYNC_CTL_SEL` register field definitions.

The visible content is organized as comment-delimited register groups followed by paired `__SHIFT` and `_MASK` macros for each bitfield. Within this range there are 2,167 visible `#define` lines: 1,083 shift definitions and 1,084 mask definitions. The one-extra mask count is caused by the chunk starting after the shift definitions for `DP1_DP_MSA_TIMING_PARAM3`.

## APIs And Data Defined

The chunk exports C preprocessor macros consumed by AMD display driver code and by generated register tables. Each macro name follows the hardware pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field lsb position.
- `<REGISTER>__<FIELD>_MASK` gives the field bit mask, usually with an `L` suffix.

The first visible section completes `DP1` DisplayPort main-stream attributes and secondary packet controls:

- `DP1_DP_MSA_TIMING_PARAM3` tail masks for horizontal sync width and polarity.
- `DP1_DP_MSA_TIMING_PARAM4` display stream height/width fields.
- `DP1_DP_MSO_CNTL`, `DP1_DP_MSO_CNTL1`, and `DP1_DP_DSC_CNTL` for multi-stream output and Display Stream Compression fields.
- `DP1_DP_SEC_CNTL2` through `DP1_DP_SEC_CNTL7` for generic secondary packet send, pending, deadline, line number, active, and idle-send controls.
- `DP1_DP_DB_CNTL`, `DP1_DP_MSA_VBID_MISC`, `DP1_DP_SEC_METADATA_TRANSMISSION`, `DP1_DP_DSC_BYTES_PER_PIXEL`, and `DP1_DP_ALPM_CNTL`.

The chunk then covers the `dce_dc_dio_dig2_dispdec` address block. `DIG2_*` groups define digital frontend/backend, HDMI packet/audio, AFMT audio metadata, CRC, generic infoframe, TMDS, and force-disable fields. Examples include `DIG2_DIG_FE_CNTL`, `DIG2_HDMI_CONTROL`, `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, `DIG2_AFMT_60958_*`, `DIG2_AFMT_AUDIO_PACKET_CONTROL`, `DIG2_DIG_BE_CNTL`, and `DIG2_TMDS_*`.

The middle of the chunk covers the `dce_dc_dio_dp2_dispdec` address block. `DP2_*` groups define DisplayPort link status, pixel format, MSA colorimetry, video timing, DPHY training/CRC/scrambling, secondary packet/audio timestamp controls, MST/MSE slot allocation timing and status, MSO/DSC, metadata, double-buffer, VBID, and ALPM fields.

The final visible section starts the `dce_dc_dio_dig3_dispdec` address block. It mirrors much of the `DIG2_*` HDMI/AFMT/TMDS surface for digital encoder instance 3 and continues through `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants. Runtime behavior enters them indirectly when AMDGPU DCN display code expands register-access helper macros or table initializers that combine register addresses from sibling headers with these shift/mask names.

The implicit flow for consumers is:

1. Select a hardware block instance, such as DP1, DP2, DIG2, or DIG3.
2. Select a register field macro pair from this header.
3. Use the mask and shift to compose a register write, extract a register read value, or populate a register-field descriptor table.
4. Program display link state, HDMI/audio packets, DisplayPort secondary data, DSC/MSO/MST state, TMDS controls, or status/CRC acknowledgement bits.

The chunk itself performs no branching, no I/O, no register access, and no validation.

## State And Data Effects

The macros have no storage and mutate no state by themselves. Their effect is entirely through consuming code that uses them to access memory-mapped display registers.

If used correctly, the constants describe hardware bit layouts for:

- DisplayPort stream timing, VBID, secondary packet transmission, DSC, ALPM, MSO, and double-buffer control.
- HDMI metadata/generic/audio packets, audio clock regeneration, infoframes, GCP, VBI packet handling, and packet update/status bits.
- AFMT audio infoframe fields, IEC 60958 channel-status fields, audio CRC/ramp test controls, audio source selection, and FIFO/status acknowledgements.
- Digital encoder frontend/backend routing, enable state, CRC/status, FIFO state, TMDS control characters, and TMDS feedback/stereosync selection.

Incorrect values would not fail locally in this header; they would produce wrong register writes or reads at runtime, potentially affecting link bring-up, audio packetization, metadata delivery, DisplayPort MST/MSO behavior, DSC setup, or status-bit acknowledgement.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard, file-level generation provenance, and sibling register address macros are outside this chunk.
- Consumers normally pair these `_sh_mask.h` definitions with corresponding register-offset headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- Higher-level AMD display code typically accesses these macros through generated register lists and helpers rather than calling anything in this chunk directly.
- The `DP1`, `DP2`, `DIG2`, and `DIG3` macro families are repeated across adjacent ASIC-generation headers, so cross-generation code may rely on consistent names while values vary by hardware generation.

No local type, function, enum, or struct definition is introduced here. The only language dependency is the C preprocessor.

## Risks And Invariants

- The chunk is not syntactically self-contained. It starts with masks whose `__SHIFT` companions and register comment are immediately before the requested line range, and it ends before the final mask for `DIG3_TMDS_STEREOSYNC_CTL_SEL`.
- Macro names are part of a generated hardware contract. Renaming a macro can break generated register tables or driver source that expects exact field names.
- Bitfield mask/shift consistency is the main invariant. A field's mask must align with its shift and width; the header does not enforce this with compile-time checks.
- Many control/status fields are single-bit acknowledgements or pending flags. A wrong mask can acknowledge the wrong condition or miss a required hardware status transition.
- Repeated instance blocks such as `DIG2`/`DIG3` and `DP1`/`DP2` look intentionally similar. Mechanical edits risk copying an instance number or field width incorrectly.
- The constants are hardware-specific. Reusing values across DCN generations without checking the corresponding ASIC register specification could silently misprogram hardware.
- Formatting tools should preserve macro spelling, hexadecimal values, and integer suffixes because downstream code may include these headers in low-level register programming paths.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `DP1_DP_MSA_TIMING_PARAM3` register comment and its `VSYNCWIDTH`, `VSYNCPOLARITY`, `HSYNCWIDTH`, and `HSYNCPOLARITY` shift definitions.
- Line 44571, just after the requested range, contains `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL_MASK`; the next chunk also continues the `DIG3_TMDS_*` field family.
- The corresponding register address definitions for these fields are outside this `_sh_mask.h` chunk and must be resolved in sibling generated headers.
- The consuming AMDGPU display code that maps these macros into register read/write helpers is outside this chunk.
- The generator or authoritative hardware register database that produced these definitions is not visible here, so mask/shift correctness cannot be independently derived from this range alone.


### chunk_4cd2b5108b61_0019 lines 44571-46994

# Chunk Research: chunk_4cd2b5108b61_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 44571-46994

## Scope

This chunk is a generated-style AMD DCN 2.0 register bitfield header segment. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, enums, includes, or executable statements in this range.

The range starts in the middle of the `DIG3_TMDS_STEREOSYNC_CTL_SEL` register definition, covers the tail of DIG3, a complete DP3 DisplayPort block, a complete DIG4 digital-output block, a complete DP4 DisplayPort block, and ends after the `DIG5_DIG_FE_CNTL` field masks.

## APIs and Defined Surface

The public surface is macro-only. Each register field is exposed through generated names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for AMDGPU/DC register helpers that combine a register address from a companion offset header with shift/mask constants from this header. This chunk supplies bit packing metadata, not register addresses or legal field values.

Major visible groups:

- `DIG3_*`: tail of digital encoder instance 3 fields, including TMDS sync/control patterns, TMDS DC balancer controls, per-control-bit generation settings, DIG version and lane enable, AFMT audio clock, generic VBI packet update bits, HDMI generic immediate-send bits, and force-disable control.
- `DP3_*`: DisplayPort instance 3 fields for link status/training, pixel format, MSA colorimetry/misc/timing, stream enable/status, steering FIFO overflow, video M/N timing, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary data packets, audio M/N/timestamps, MST/MSE slot allocation, MSO, DSC, generic sideband packet scheduling, double-buffering, VBID overrides, metadata transmission, DSC bytes-per-pixel, and ALPM link sleep/standby control.
- `DIG4_*`: digital encoder instance 4 fields covering front-end source selection, output CRC/test pattern/FIFO status, HDMI metadata/generic/audio/ACR/VBI/infoframe/GC controls, DME controls, AFMT ISRC/MPEG/generic/audio/IEC60958/ramp/status/CRC controls, back-end selection/enable, TMDS controls, lane enable, audio clock, generic VBI packet update bits, HDMI generic immediate-send bits, and force-disable control.
- `DP4_*`: DisplayPort instance 4 mirrors the DP3 register set with the same link, video, DPHY, secondary-data, MST/MSE, MSO, DSC, metadata, double-buffering, VBID, and ALPM field families under the `DP4_` prefix.
- `DIG5_DIG_FE_CNTL`: start of digital encoder instance 5, limited in this chunk to front-end source/stereosync/start/bypass/input-pixel/Dolby Vision/symbol-clock/TMDS pixel encoding and color-format fields.

## Control Flow

There is no runtime control flow here. The only ordering is structural: a `//REGISTER` comment identifies a register, then its `__SHIFT` macros and `_MASK` macros are listed.

Operational flow is only implied by field names. Examples include enable/status pairs, pending bits, acknowledge/clear fields, immediate-send controls, double-buffer update controls, deadline-missed flags, link-training controls, and sleep/standby request-pending fields. Driver code outside this header performs the actual read-modify-write, polling, interrupt acknowledgement, link-training, packet scheduling, and audio/video programming sequences.

The chunk also shows repeated-instance layout as an important contract. `DP3_*` and `DP4_*` have parallel register families, and the DIG3/DIG4 TMDS and AFMT tail fields use matching naming patterns where the hardware instance supports the same function.

## State and Data Model

The represented state is packed 32-bit hardware register state:

- Link and stream state: DP link training complete/status, embedded panel mode, lane count, pixel encoding, component depth, stream enable/status, change keepout, TU/steering FIFO overflow, and link framing.
- Timing and main-stream attributes: MSA misc bytes, MSA timing parameters, VBID override fields, video M/N controls, video interrupt timing, and double-buffer state.
- PHY and training state: DPHY control, lane symbol values, 8b/10b controls, PRBS, scrambler reset/disable, CRC setup/results, MST CRC controls, fast-training request/status, HBR2 pattern controls, and bit/symbol swap controls.
- Secondary packet and audio state: SDP/ASP/ATP/AIP/ACM/ISRC/MPG/GSP send bits, pending/deadline flags, line numbers, active/idle send status, framing bytes, audio M/N and timestamp fields, audio info and IEC60958 channel status in the DIG4 AFMT/HDMI groups.
- MST/MSO/DSC state: MSE rate and slot allocation tables/status, update controls, link timing, MSO secondary stream enables, DSC mode/slice width, and DSC bytes-per-pixel.
- HDMI/TMDS/DIG state: DIG source and back-end routing, front-end and back-end symbol clocks, lane enables, TMDS control characters and generated control-bit behavior, DC balancer settings, HDMI generic packet scheduling, ACR, VBI/infoframe, guard band, deep color, and metadata packet controls.
- Power/low-power state: AFMT audio clock enable/on, force-DIG-disable, ALPM sleep/standby sends and pending bits, and line-number scheduling for low-power transitions.

Masks use `L`-suffixed constants and often reach high bits such as `0x80000000L` or full upper-half fields. Consumers should treat these as 32-bit register masks and avoid signed arithmetic assumptions.

## Dependencies

- Correct use depends on companion DCN 2.0 register address headers, normally with matching register names but without field suffixes.
- AMDGPU/DC register helper macros must pair each field's `*_MASK` with its matching `*__SHIFT` when encoding or extracting bitfield values.
- Hardware semantic details are outside this chunk: reset values, read/write permissions, write-one-to-clear behavior, legal enum values, timing requirements, and side effects are not defined by these macros.
- The DIG/DP instance numbering must align with resource tables and link encoder mappings elsewhere in the driver. A `DP3_` field is not interchangeable with a `DP4_` field even when the bit layout is identical.
- The line range is part of a larger generated header, so adjacent chunks are needed for complete DIG3 and DIG5 register families.

Likely consumers include AMD display link encoder, stream encoder, HDMI/DP packet, audio/AFMT, MST/MSO, DSC, DisplayPort link-training, and register-trace/debug code that uses generated DCN 2.0 masks.

## Risks and Edge Cases

- Boundary truncation: line 44571 contains only the `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL_MASK` macro. Its comment and shift macro are in the previous chunk.
- Boundary truncation: the chunk ends immediately after `DIG5_DIG_FE_CNTL`; the rest of DIG5, including output CRC, test pattern, FIFO, HDMI, AFMT, TMDS, and DP5-adjacent blocks, is expected in the following chunk.
- Repeated DP3/DP4 definitions are easy to confuse. A wrong instance prefix can compile while programming the wrong DisplayPort engine.
- Side-effect fields are not self-describing enough for safe standalone use. Names such as `ACK`, `CLR`, `RESET`, `PENDING`, `DEADLINE_MISSED`, `SEND`, `SEND_ACTIVE`, and `SLEEP_SEND` require external sequencing rules.
- Packet update and immediate-send fields have paired pending/status bits. Incorrect polling or update timing can lead to stale HDMI/DP infoframes, missed secondary packets, or frame-boundary races.
- DPHY training, scrambler, CRC, and fast-training fields are link-sequencing-sensitive. Misordered writes can break link training or corrupt diagnostic reads.
- MST/MSO/DSC fields encode source IDs, slot counts, slice width, and packet enables. These must stay consistent with bandwidth/link calculations and stream allocation code outside this generated header.
- High-bit and full-width masks with `L` suffixes can be fragile if downstream code stores them in signed scalar types or performs unguarded shifts.

## Unresolved Cross-Chunk References

- The start of `DIG3_TMDS_STEREOSYNC_CTL_SEL` is outside this chunk; the preceding chunk should contain its `__SHIFT` macro and nearby DIG3 back-end/TMDS setup fields.
- Earlier DIG3 HDMI/AFMT/TMDS registers precede this range and are needed to reconstruct the complete DIG3 digital encoder surface.
- The following chunk is required to complete the `DIG5` block after `DIG5_DIG_FE_CNTL`.
- Register offsets, base indices, reset values, access permissions, legal enum meanings, and programming sequences must be resolved from paired DCN 2.0 address headers, AMD register specifications, or driver code that consumes these macros.
- DP5 or later DisplayPort instance definitions, if present, are outside this chunk and should be compared with DP3/DP4 for repeated-instance consistency.


### chunk_5fbff089a203_0020 lines 46995-49404

# Chunk Research: chunk_5fbff089a203_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 46995-49404

## Scope

This chunk is a generated AMD DCN 2.0 register mask/shift header slice. It contains only preprocessor macro definitions for hardware register bitfields, in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. There are no functions, structs, enums, executable statements, or local include directives in this range.

The range covers 2,174 macro definitions across 227 visible register groups. It begins inside `addressBlock: dce_dc_dio_dig5_dispdec` at `DIG5_DIG_OUTPUT_CRC_CNTL`, continues through the `DIG5` HDMI/AFMT/TMDS/DIG back-end controls, then covers `addressBlock: dce_dc_dio_dp5_dispdec`, `addressBlock: dce_dc_dcio_dcio_dispdec`, and the start of `addressBlock: dce_dc_dcio_dcio_chip_dispdec`. The chunk ends inside the `DC_GPIO_HPD_EN` register block.

## APIs And Exports

The exported API surface is compile-time constants for DCN 2.0 display hardware fields. Downstream code combines these masks and shifts with companion register-address macros and MMIO helper functions.

Major macro families in this chunk:

- `DIG5_*`: display interface generator instance 5 fields for output CRC, clock/test/random patterns, FIFO status, HDMI metadata/generic packets, HDMI control/status, HDMI audio clock regeneration, VBI/infoframe packets, AFMT ISRC/MPEG/generic payload bytes, audio info/channel status, audio CRC/ramp/status controls, DIG back-end enable/control, TMDS control characters/sync patterns/DC balancing, DIG version/lane enable, AFMT clock control, generic packet update/pending status, and forced DIG disable.
- `DP5_*`: DisplayPort instance 5 fields for link training/status, pixel format, MSA colorimetry/misc/VBID timing, stream enable/disable interrupts, steer FIFO and overflow acknowledgement, DPHY control/training/PRBS/scrambler/CRC/FEC/fast training, secondary-data-packet enable/framing/audio timing/generic packet send controls, MST/MSE rate and slot-allocation tables, MSO controls, DSC mode/bytes-per-pixel, metadata transmission, and ALPM sleep/standby signaling.
- `DC_GENERICA`, `DC_GENERICB`, and `DC_REF_CLK_CNTL`: generic DCIO clock/reference-output selection fields.
- `UNIPHY[A-F]_*`: repeated PHY link-control and channel-crossbar definitions for six UNIPHY instances. Each link block exports pixel-valid reset, channel inversion, lane staggering, HPD-gated link enable, channel source selection, and link-enable fields.
- `DCIO_*`, `DC_PINSTRAPS`, `LVTMA_*`, and `BL_PWM_*`: write-command delay, pinstrap, panel power sequencing, backlight PWM, GSL genlock/swaplock pad, clock gate/test-clock, and soft-reset fields.
- `DC_GPIO_*`: generic GPIO, DDC/AUX pads 1 through 6 plus VGA DDC, genlock/swaplock GPIO, and the start of HPD GPIO controls. These include mask, pull, receive, AUX mode/polarity, hardware pull-down enable, drive-strength, A/value, EN/output-enable, and Y/readback fields.

## Control Flow

There is no C control flow in this chunk. The only ordering is the generated register declaration order, grouped by comments naming registers and address blocks.

The hardware sequencing implied by the fields is important for consumers outside this header:

- DIG5/HDMI/AFMT consumers typically configure clocks, lane enable, packet payloads, packet send modes, and update/pending bits before or during stream enable.
- DP5 consumers perform link setup, DPHY training, stream enable, M/N timing, MSA/VBID programming, secondary packet scheduling, MST/MSO slot programming, DSC configuration, metadata transmission, and ALPM transitions through separate control/status fields.
- DCIO/UNIPHY consumers select clocks and lane routing, assert or release soft resets, and enable links after programming crossbar and PHY controls.
- Panel/backlight consumers coordinate LVTMA power-state transitions, delay registers, PWM period/duty registers, and lock/update-pending fields.
- GPIO consumers manipulate separate mask/configuration, output value (`*_A`), output enable (`*_EN`), and input/readback (`*_Y`) registers for DDC, HPD, generic GPIO, and genlock/swaplock pins.

Any polling, acknowledgement, write-one-to-clear behavior, lock/unlock ordering, or retry logic is implemented by external driver code; this chunk only supplies bit positions.

## State And Data Semantics

The macros describe packed bit state in 32-bit hardware registers. Common semantics visible in this range:

- Single-bit controls and statuses are represented by one-bit masks, including enable, pending, status, ack, mask, reset, lock, bypass, override, and polarity fields.
- Multi-bit fields encode packed values such as line numbers, link lane counts, pixel encoding/depth, M/N dividers, MSA bytes, CRC values, DP MST slots, MSO secondary-packet enables, DSC slice width/bytes-per-pixel, power-sequence delays, PWM period/duty, and GPIO receive/drive-strength fields.
- Repeated packet fields appear in compact arrays: HDMI generic packets 0-7, AFMT generic bytes 0-7, DP secondary GSP packets 0-7, and their line/send/pending/deadline/status controls.
- Repeated hardware-instance fields follow predictable prefixes: `DIG5` and `DP5` are instance-specific DIO blocks, while `UNIPHYA` through `UNIPHYF` share identical link/crossbar layouts.
- GPIO blocks use a consistent split: `*_MASK` configures masking, pull state, receive mode, AUX mode/polarity, and drive strength; `*_A` provides output value; `*_EN` controls output enable and pad options; `*_Y` exposes readback/input state.
- Some fields are explicitly status or handshake-related, such as FIFO errors, HDMI/AFMT/DP packet pending flags, DPHY CRC valid/phase error, fast-training completion, DP DB pending/taken, LVTMA power sequence done, PWM update pending, and HPD receive fields.

No mutable software state is declared here. The mutable state is the underlying DCN 2.0 hardware register file that these masks describe.

## Dependencies And Integration

This header depends conceptually on companion generated register-address headers in the AMDGPU DCN include tree. This chunk supplies only bit shifts and masks; actual MMIO offsets, register lists, and helper accessors are outside this line range.

Integration is through AMD display driver register helpers that use the generated naming convention:

- Register address macros identify the MMIO register.
- `__SHIFT` and `_MASK` macros from this file encode or decode fields.
- Driver code performs read-modify-write, polling, acknowledgement, and table initialization.

The naming and structure mirror other DIO/DCIO instances in this same file. `DIG5` and `DP5` likely align with preceding `DIG0`-`DIG4`/`DP0`-`DP4` chunks and possibly following chip GPIO chunks, so generator consistency across instances is part of the implicit contract.

## Risks

- Incorrect masks or shifts compile cleanly but can silently program the wrong hardware bit, causing display link, audio packet, hotplug, GPIO, backlight, or panel power failures.
- The repeated instance blocks are vulnerable to generator drift. `UNIPHYA-F`, DDC1-6, and packet 0-7 fields should be compared mechanically against their sibling instances when validating the full file.
- Several fields are handshake or interrupt-related (`*_PENDING`, `*_ACK`, `*_MASK`, `*_STATUS`, `*_TAKEN_CLR`). Misinterpreting these as ordinary read/write data can leave packets stuck, fail to clear events, or mask interrupts.
- DisplayPort link training, FEC, DSC, MST/MSO, metadata, and ALPM fields have external protocol constraints not encoded by these macros. Consumers must enforce legal values and sequencing.
- GPIO/DDC/AUX/HPD fields affect physical pads. Wrong pull, polarity, drive-strength, AUX mode, or output-enable settings can break monitor detection or DDC/AUX transactions.
- `MASK` constants use an `L` suffix. Linux-supported targets normally handle these values as intended, but consumers should avoid signed arithmetic assumptions, especially for high-bit masks such as `0x80000000L`.
- This chunk ends mid-register, so a report or generated table that treats `DC_GPIO_HPD_EN` as complete from this slice alone will miss later HPD enable masks.

## Unresolved Cross-Chunk References

- The chunk starts after the `DIG5_DIG_FE_CNTL` block and its `addressBlock: dce_dc_dio_dig5_dispdec` comment, which are visible immediately before line 46995 but outside the requested range.
- The DIG5 block is a continuation of earlier DIG instance patterns. Other chunks are needed to confirm parity with `DIG0`-`DIG4` and any register-address definitions for DIG5.
- The DP5 block begins in this chunk, but companion DP5 register offsets and runtime users are outside the range. Other DP instance chunks are needed to compare generated field consistency.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec` begins here, but the GPIO chip block continues beyond line 49404. The chunk ends inside `DC_GPIO_HPD_EN`; remaining HPD enable masks, `DC_GPIO_HPD_Y`, and subsequent power-sequence GPIO definitions are in the next chunk.
- All access ordering, legal value ranges, and register side-effect semantics are unresolved in this header slice and must be inferred from AMD display driver consumers or hardware documentation.


### chunk_8535fdaf108a_0021 lines 49405-51971

# Chunk Research: chunk_8535fdaf108a_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 49405-51971

## Scope

This chunk is a generated AMD DCN 2.0 register shift/mask header slice. It contains C preprocessor constants only: every register field has a `__SHIFT` macro and a matching bit-mask macro used by AMDGPU display register access helpers. There are no functions, structs, loops, branches, or runtime allocations in this chunk.

The range starts in the middle of the `DC_GPIO_HPD_EN` mask definitions, continues through GPIO/AUX pad-control registers, UNIPHY reserved register fields for PHY instances 0 through 6, DSC0 and DSC1 top/DSCCIF/DSCC register fields, and DSC perfmon register fields. It ends in the middle of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`; the remaining masks for that register and following DSC2 register families are outside this chunk.

## APIs And Register Families

The public API surface here is a macro namespace consumed by AMD display code. Callers combine these constants with register addresses from adjacent `*_d.h` files and with AMD register helper macros to pack, unpack, set, or test hardware fields.

Visible families include:

- GPIO/HPD and power-sequencing masks: tail macros for `DC_GPIO_HPD_EN`, full `DC_GPIO_HPD_Y`, `DC_GPIO_PWRSEQ_MASK`, `DC_GPIO_PWRSEQ_A`, `DC_GPIO_PWRSEQ_EN`, and `DC_GPIO_PWRSEQ_Y`. These cover HPD input states/enables, backlight/digital-panel power sequencing, sync input fields, pull-down disable bits, and receiver status bits.
- Pad drive and AUX/DDC controls: `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_TX12_EN`, `DC_GPIO_AUX_CTRL_0` through `DC_GPIO_AUX_CTRL_5`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, and `AUXI2C_PAD_ALL_PWR_OK`. These define slew, receiver select, spike rejection, comparator select, bias, termination, polarity swap, hysteresis, RX enable, pull-up enable, and pad power-good fields for AUX, DDC, HPD, and power-sequence GPIOs.
- UNIPHY reserved fields: address blocks `dce_dc_dcio_dcio_uniphy0_dispdec` through `dce_dc_dcio_dcio_uniphy6_dispdec` define `DCIO_UNIPHY<n>_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED47`. Each reserved register exposes a single full-width `UNIPHY_MACRO_CNTL_RESERVED<N>` field with shift `0x0` and mask `0xFFFFFFFFL`.
- DSC0 and DSC1 top/DSCCIF/DSCC fields: duplicated register sets for display stream compression engines 0 and 1 include top clock/debug control, DSCCIF input underflow/pixel-format/component-depth/update-pending fields, DSCC enable/status/interrupt fields, PPS configuration registers 0 through 22, memory power control, squared-error counters, maximum absolute error counters, rate-buffer fullness counters, rate-control-buffer fullness counters, and test debug bus rotation.
- DSC perfmon fields: `DC_PERFMON21_*` covers the DSC0 perfmon block and `DC_PERFMON22_*` covers the DSC1 perfmon block. These include perfcounter control, count type, hardware start/stop controls, counter state selectors, perfmon state/report count/control-off interrupt fields, clock/run-enable controls, counter interrupt status/ack bits, and high/low counter readout fields.

## Control Flow

There is no executable control flow in this chunk. The effective flow is generated by the C preprocessor and the downstream register helper macros:

- A writer chooses a register address macro from a matching DCN address header, then uses one or more `__SHIFT` and mask constants from this file to compose a 32-bit register value.
- A reader uses the same shift and mask constants to isolate a hardware field from a 32-bit register value.
- The declaration order mirrors hardware register block order. That order matters for human and generated-table consistency, but not for C execution.
- Repeated DSC0/DSC1 and UNIPHY0-6 sections are parallel hardware instances. Their macro names encode instance identity rather than runtime loops.

The chunk boundaries are important: line 49405 starts after the `DC_GPIO_HPD_EN` shift definitions and most masks, while line 51971 stops before all `DC_PERFMON22_PERFMON_CVALUE_INT_MISC` masks are emitted. Any parser or report merger must account for these partial register definitions.

## State And Data

All state represented here is hardware register state, not C-owned memory:

- GPIO state fields report or control HPD pins, panel power sequencing pins, AUX/DDC pad behavior, RX enables, pull-ups, and pad power-good status.
- UNIPHY reserved fields expose opaque 32-bit hardware control words for each PHY instance. The header gives no semantic subfields beyond full-width reserved names.
- DSC state fields represent compression configuration and observability: enable/reset/slice/pixel settings, PPS payload words, underflow and interrupt state, memory power state, numeric error accumulation, rate-buffer fullness, and debug bus rotation.
- Perfmon fields represent hardware counter configuration and status: selected events, increment modes, counted-value type, run gating, interrupt status/ack, active state, state read selectors, and 32-bit/48-bit style counter read components.

Important data invariants:

- Most fields appear as exact `__SHIFT`/mask pairs. If either value is wrong, register helper macros can silently write or read the wrong bit range.
- Many one-bit fields use sparse bit positions, especially HPD and power-sequence fields. Adjacent logical signals are not always adjacent bits.
- DSC PPS registers pack multiple protocol-level values into 32-bit words. Examples include bits-per-pixel, slice dimensions, RC thresholds, range QP minima/maxima, and BPG offsets.
- `0xFFFFFFFFL` masks denote full 32-bit fields and appear on reserved UNIPHY words and DSC accumulated error/readout words.
- Perfmon interrupt status and ack bits share registers. Software must preserve the intended write-one-to-ack or status semantics defined by the hardware block; this header only supplies bit positions.

## Dependencies

This chunk depends on the broader AMD display register infrastructure:

- Matching register address definitions in DCN 2.0 address headers, especially the corresponding `dcn_2_0_0_d.h` register-name macros.
- AMDGPU/DC register helper macros that consume `REG_FIELD__SHIFT` and `REG_FIELD_MASK` constants to build `REG_SET`, `REG_UPDATE`, `REG_GET`, or similar read/modify/write operations.
- Display core GPIO, AUX/DDC, HPD, link encoder/UNIPHY, panel power sequencing, DSC, and perfmon code paths under `sources/linux/drivers/gpu/drm/amd/display`.
- Hardware XML/generator input not present in this chunk. The naming and exact numeric values look machine-generated and should be treated as hardware ABI data rather than hand-authored logic.
- Adjacent chunks of this same oversized header for incomplete register groups at both boundaries and for DSC2+ continuation after this line range.

## Risks

- Boundary incompleteness is the main local risk. `DC_GPIO_HPD_EN` begins before this chunk, and `DC_PERFMON22_PERFMON_CVALUE_INT_MISC` continues after it; isolated tooling could mistake these for complete register records.
- Manual edits are high risk. A single typo in a shift, mask, instance number, or field prefix can compile cleanly while corrupting hardware programming.
- The `RESERVED` UNIPHY fields are opaque. They may still be used for bring-up, diagnostics, or firmware-directed sequences, so renaming or pruning them would break consumers even without obvious semantic names.
- DSC0 and DSC1 sections are nearly identical. Copy/paste or generated-diff mistakes can accidentally cross instance prefixes, causing DSC0 code to use DSC1 masks or the reverse.
- Perfmon status/ack fields are easy to misuse because status and ack bits sit in the same register family. The header does not document side effects; consumers must rely on hardware programming guides or existing driver conventions.
- `L`-suffixed masks such as `0x80000000L` and `0xFFFFFFFFL` can interact with signed `long` width in generic C code. Kernel register helpers normally use fixed-width unsigned values, but ad hoc arithmetic around these macros should be avoided.

## Unresolved Cross-Chunk References

- The beginning of `DC_GPIO_HPD_EN` is before line 49405. This report sees only the final four masks for HPD5/HPD6-related fields.
- The full context for the preceding DC GPIO address block is outside this chunk; this range starts directly in register macros without an address-block comment.
- The `DC_PERFMON22_PERFMON_CVALUE_INT_MISC` register is incomplete at line 51971. Its ack masks and `PERFMON_CVALUE_HI_MASK` appear after this chunk, followed by `DC_PERFMON22_PERFMON_CVALUE_LOW`, `DC_PERFMON22_PERFMON_HI`, and `DC_PERFMON22_PERFMON_LOW`.
- DSC2 top/DSCCIF/DSCC definitions begin after this chunk, so only DSC0 and DSC1 are covered here.
- Runtime consumers and semantic side effects for the GPIO/AUX, UNIPHY, DSC, and perfmon fields must be resolved in driver source files and hardware documentation; this generated header only supplies numeric bit layouts.


### chunk_e7427da5e313_0022 lines 51972-54450

# Chunk Research: chunk_e7427da5e313_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 51972-54450

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains no executable C functions, types, storage, or inline helpers; its API surface is a large set of preprocessor constants that describe bit positions and masks for display hardware registers.

The chunk starts inside the tail of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`, providing remaining acknowledge masks and the high counter-value mask, then completes `DC_PERFMON22_PERFMON_CVALUE_LOW`, `DC_PERFMON22_PERFMON_HI`, and `DC_PERFMON22_PERFMON_LOW`. It then covers repeated DSC encoder instances 2 through 5, matching DC perfmon instances 23 through 26, and the beginning of the DMCUB display microcontroller register block through `DMCUB_EXT_INTERRUPT_ACK`.

Major address blocks visible in this range:

- `dce_dc_dsc2_dispdec_dsc_top_dispdec`, `dce_dc_dsc3_dispdec_dsc_top_dispdec`, `dce_dc_dsc4_dispdec_dsc_top_dispdec`, and `dce_dc_dsc5_dispdec_dsc_top_dispdec`: DSC top-level clock and debug controls for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dsccif_dispdec`: DSC compressed-stream input interface configuration for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dscc_dispdec`: DSCC encoder configuration, DSC picture parameter set fields, status/error counters, memory power, and debug-bus rotation for instances 2-5.
- `dce_dc_dsc{2..5}_dispdec_dsc_dcperfmon_dc_perfmon_dispdec`: DC perfmon counter and control registers for perfmon instances 23-26.
- `dce_dc_dmu_dmcub_dispdec`: DMCUB memory-region offset/top-address fields, region 3 cache-window fields, and interrupt enable/ack/status/type fields through external interrupt acknowledge.

## APIs

The exported interface is a set of macros following the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register value, usually with an `L` suffix.
- Register block comments such as `//DSCC2_DSCC_PPS_CONFIG0` and address-block comments identify the register family but do not create C symbols.

The DSC top/control groups expose:

- `DSC_TOP{2..5}_DSC_TOP_CONTROL` fields for `DSC_CLOCK_EN`, `DSC_DISPCLK_R_GATE_DIS`, and `DSC_DSCCLK_R_GATE_DIS`.
- `DSC_TOP{2..5}_DSC_DEBUG_CONTROL` fields for debug enable and test clock mux selection.

The DSCCIF groups expose:

- `DSCCIF{2..5}_DSCCIF_CONFIG0` fields for underflow recovery enable, underflow interrupt enable/status, input pixel format, bits per component, and double-buffer update pending.
- `DSCCIF{2..5}_DSCCIF_CONFIG1` fields for input picture width and height.

The DSCC groups expose a repeated DSC encoder programming schema for instances 2-5:

- `DSCC{2..5}_DSCC_CONFIG0/1` fields for ICH reset behavior, slice counts, alternate ICH encoding, rate-control buffer model size, and ICH disable.
- `DSCC{2..5}_DSCC_STATUS` field for double-buffer register update pending.
- `DSCC{2..5}_DSCC_INTERRUPT_CONTROL_STATUS` fields for rate-buffer overflow/underflow occurrence bits, rate-control buffer model overflow bits, and matching interrupt-enable bits across buffer/model indices 0-3.
- `DSCC{2..5}_DSCC_PPS_CONFIG0` through `PPS_CONFIG22`, covering the DSC picture parameter set: version, PPS identifier, line-buffer depth, bits per component, bits per pixel, VBR/native format flags, chunk size, picture and slice dimensions, initial delays, scale values, BPG offsets, initial/final offsets, flatness QP thresholds, rate-control edge factors, target offsets, quantization limit pairs, and range-min/range-max/range-BPG fields for ranges 0-14.
- `DSCC{2..5}_DSCC_MEM_POWER_CONTROL` fields for memory power-down, power force, light sleep, shutdown, write/read margin, and memory PGEN.
- Error/statistic fields for squared error lower/upper values on R/Y, G/Cb, and B/Cr channels, maximum absolute errors, rate-buffer max fullness levels, and rate-control buffer model max fullness levels.
- `DSCC{2..5}_DSCC_TEST_DEBUG_BUS_ROTATE` fields for debug-bus selection, segment selection, rotation trigger/status, and write enable.

The DC perfmon groups expose counter-selection and measurement controls for the DSC-related perfmon instances:

- The chunk completes the tail of perfmon 22 counter value readback.
- `DC_PERFMON23` through `DC_PERFMON26` define `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- These fields cover counter mode, event select, clear, gate/disable controls, run and state selections, counter IDs, overflow/underflow direction, interrupt status/acknowledge bits for counters 0-7, and high/low readback selection.

The DMCUB groups expose the start of display microcontroller address-window and interrupt programming:

- `DMCUB_REGION{0,1,2,4,5,6,7}_OFFSET` and `_OFFSET_HIGH` split region offsets into a lower register with an 8-bit shift and a high 16-bit register.
- `DMCUB_REGION{0,1,2,4,5,6,7}_TOP_ADDRESS` pairs a 29-bit top address field with an enable bit at bit 31.
- `DMCUB_REGION3_CW{0..7}_BASE_ADDRESS`, `_TOP_ADDRESS`, `_OFFSET`, and `_OFFSET_HIGH` define base/top/enable/offset fields for eight region-3 cache windows.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, and `DMCUB_INTERRUPT_TYPE` define timer, inbox, outbox, GPINT, and undefined-address-fault bits.
- `DMCUB_INTERRUPT_STATUS` defines status bits for the same interrupt sources plus instruction-fetch fault and data-write fault status.
- `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, and `DMCUB_EXT_INTERRUPT_ACK` define external interrupt count/id, context id, and acknowledge fields.

## Control Flow

There is no runtime control flow in this header chunk. The effective flow is compile-time substitution by C preprocessor macros:

1. Driver code includes this header with the companion DCN 2.0 offset/address headers.
2. Register helpers combine `_MASK` and `_SHIFT` constants with values to construct read-modify-write payloads or extract field values from MMIO reads.
3. DSC programming code can reuse the repeated instance schema by selecting the concrete instance-specific macro family, for example DSCC2, DSCC3, DSCC4, or DSCC5.
4. Perfmon code can select counter events and read values using matching perfmon instance constants.
5. DMCUB control code can configure memory windows and interrupt handling using these masks, but the actual sequencing, locking, and polling are outside this chunk.

The only ordering implied by the text is organizational: each register's shift definitions are emitted before its masks, and repeated hardware instances are emitted in increasing instance order. The header does not encode legal write order, reset order, interrupt acknowledgement sequence, or polling loops.

## State And Side Effects

The chunk declares constants only. It has no local or global state, allocates no memory, performs no I/O, and causes no side effects by itself.

The represented state is hardware register state:

- DSC top clock/debug state for DSC instances 2-5.
- DSCCIF input format, dimensions, underflow status, and pending double-buffer update state.
- DSCC encoder state for slice layout, PPS fields, rate-control model, memory power, error accumulators, fullness statistics, and debug-bus behavior.
- Perfmon event-selection, run-control, state, counter-value, and interrupt state for perfmon instances 22-26, with perfmon 22 only partially visible in this chunk.
- DMCUB region-window base/top/offset/enable state and interrupt state for timer, mailbox, GPINT, undefined address, instruction fetch fault, data write fault, and external interrupt reporting.

Side effects arise only in consumers that use these macros for MMIO access. Status, acknowledge, interrupt-enable, and fault fields may have different read/write semantics even when they share the same bit number pattern across registers. The header names signal some intent, such as `_ACK`, `_INT_EN`, `_STATUS`, and fault fields, but do not encode access type or write-one-to-clear rules.

## Dependencies

This chunk depends on the larger generated AMD register-header ecosystem:

- Companion DCN 2.0 register address/offset definitions for the same register names. This file gives field positions but not the MMIO addresses.
- AMD display register helper macros/functions that apply mask/shift constants when reading or writing hardware registers.
- DSC encoder setup code that maps DRM/display DSC parameters into DSCC PPS fields and instance-specific register writes.
- DC perfmon code that understands counter event IDs, state-selection values, counter run controls, and readback sequencing.
- DMCUB boot/control/interrupt code that understands region-window layout, mailbox semantics, and fault handling.
- Hardware register metadata outside this chunk for reset values, valid enumerations, access type, clock/power domain constraints, and reserved-bit rules.

The repeated instance blocks depend on consistency with surrounding chunks. DSCC2-DSCC5, DSC_TOP2-DSC_TOP5, DSCCIF2-DSCCIF5, and DC_PERFMON23-DC_PERFMON26 have near-identical structures that likely correspond to repeated hardware pipes. Any generated-register consumer that assumes this symmetry must still use the correct concrete macro names for each instance.

## Risks And Edge Cases

- The line range begins in the middle of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`. Earlier status/shift definitions for the same register are outside this chunk, so a merged file report must combine the prior chunk to describe perfmon 22 completely.
- The DMCUB block is only partially visible. The next lines after this chunk continue with instruction-fetch fault address, data-write fault address, security control, and memory control fields, so this report cannot describe the full DMCUB programming surface.
- Many DSCC PPS fields are tightly packed multi-bit hardware values. The header gives bit geometry but not legal value ranges beyond mask width, so invalid DSC parameter encoding remains possible if consumers do not validate against DSC and hardware rules.
- The `DSCC*_INTERRUPT_CONTROL_STATUS` registers combine occurrence/status bits and interrupt-enable bits in one register family. Consumers must avoid confusing status fields with enable fields when acknowledging or masking errors.
- Several memory-power and DMCUB region fields may have power, clock, firmware, or security implications. The header does not indicate when it is safe to write them or whether writes require DMCUB reset/quiescence.
- DMCUB top address fields combine a 29-bit address with an enable bit at bit 31. Arithmetic or parser code that treats the whole mask as an address field could accidentally include the enable bit or truncate high address bits.
- Lower DMCUB offsets use `0xFFFFFF00L` with shift 8 and separate high 16-bit registers. Consumers need matching split-address assembly logic; using only the lower field would lose address bits.
- Generated names with long repeated prefixes are easy for manual code to mistype, especially across DSCC instance numbers and perfmon instance numbers that do not match one-to-one by numeric suffix.
- Constants use an `L` suffix. In normal kernel C this is expected, but external tooling or language bindings must preserve unsigned 32-bit behavior for masks such as `0x80000000L` and `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- Lines before 51972 contain the beginning of `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`, including status and acknowledge shift definitions that pair with the visible masks in this chunk.
- Earlier chunks likely define DSC, DSCCIF, DSCC, and perfmon instances 0-1 or earlier repeated hardware instances, which are needed to explain the full generated instance pattern.
- Lines after 54450 continue the `dce_dc_dmu_dmcub_dispdec` block with DMCUB fault-address, security, and memory-control registers.
- Register address definitions are not in this chunk; the companion offset header is required to map these field masks to MMIO offsets.
- Actual call sites are outside this header, so this chunk alone cannot determine which DSC instances are enabled on a given ASIC, how perfmon counters are selected, or how DMCUB interrupts are acknowledged in driver control flow.
- Hardware access types, reset values, reserved-bit requirements, and legal enum values require external generated metadata or AMD hardware documentation not visible in this line range.


### chunk_fa51c0cd8ce3_0023 lines 54451-57009

# Chunk Research: chunk_fa51c0cd8ce3_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 54451-57009

## Scope

This chunk is a generated-style slice of the DCN 2.0 register shift/mask header. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU display code when programming DCN registers through register helper macros. There are no functions, structs, enums, storage objects, branches, includes, or compile-time conditionals in this range.

The range contains 2,105 `#define` lines: 1,053 shift definitions and 1,052 mask definitions. The one-count mismatch is caused by the chunk ending after the first `__SHIFT` of `CM4_CM_SHAPER_RAMB_REGION_24_25`; the remaining shifts and masks for that register continue after line 57009.

The chunk starts in the DMCUB register group immediately after external interrupt definitions, covers MCIF writeback instance 2, XFC pipe instances 0-5 plus global XFC controls, DPP4 top/CNVC/cursor/scaler blocks, and most of the DPP4 color-management block. It ends mid-table in the CM4 shaper RAMB region definitions.

## APIs And Data Defined

The exported API is a macro naming convention used by AMD display register access layers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field inside a memory-mapped register.
- `<REGISTER>__<FIELD>_MASK`: field mask before shifting or extraction.

Major register families visible in this chunk:

- DMCUB firmware/control fields: instruction/data fault addresses, security control, memory QoS/space control, inbox/outbox base/size/read/write pointers, timer triggers/current/window, scratch registers 0-15, DMCUB enable/reset/light-sleep/traceport control, GPINT data registers, undefined-address fault address, low-power wake interrupt enable, memory power control/status fields, and processor ID.
- `MCIF_WB2` writeback buffer manager fields: software enable/lock/interrupt/VMID/fence controls, current line/status, pitch, four buffer status/status2 registers, arbitration and SCLK-change controls, debug index/data, Y/C buffer addresses and offsets for buffers 1-4, VCE watermark/control, NB P-state watermark/control, clock gating, warm-up/self-refresh, multi-level QoS, luma/chroma buffer sizes, high address words, and per-buffer resolution.
- `XFCP0` through `XFCP5` per-pipe XFC fields: enable, read/write urgent watermarks, request limit, destination selection, source selection, XBUF write base addresses, XBUF configuration, and XBUF size.
- Global XFC fields: memory power control, write surface/configuration controls, IO backpressure release timer, GPU request/throttle/control fields, VM control/init base/init pixel value, four GPU base-address registers, and XFC monitor control/timer/stat counters.
- DPP4 top fields: DPP control, soft reset, CRC values/control, and host read control.
- CNVC CFG4 fields: surface pixel format, format expansion/reduction controls, alpha controls, component bit-depth control, FP bias/scale values, color-keyer control and per-channel key values, and alpha two-bit LUT entries.
- CNVC CUR4 fields: cursor enable/type/mode/2x magnitude, pitch, line-per-chunk, urgent control, color registers, and cursor FP scale/bias.
- DSCL4 fields: scaler coefficient RAM selection/data, scaler mode and taps, scaler/DSCL control, two-tap/alpha enable, manual replication, horizontal and vertical filter ratios/init values for luma and chroma, black offset, update/autocal, overscan, OTG blanking, RECOUT/MPC sizes, line-buffer format and memory control/status, memory power control/status, and output-buffer controls.
- CM4 color-management fields: global CM control, input CSC matrices and bias matrices, gamut remap matrices and bias matrices, bias registers, degamma control/LUT/index/write-enable, degamma RAM A/B start/slope/end/region tables, blend gamma control/LUT/index/write-enable, blend gamma RAM A/B tables, HDR multiplier coefficient, CM memory power control/status, dealpha and coefficient-format controls, shaper control/offset/scale/LUT/write-enable, shaper RAM A table, and the visible start of shaper RAM B table.

Many fields are repeated by color channel (`R`, `G`, `B`), RAM bank (`RAMA`, `RAMB`), pipe instance (`XFCP0`-`XFCP5`), buffer number (`BUF_1`-`BUF_4`), or gamma/shaper region pair (`REGION_0_1`, `REGION_2_3`, and so on). These repetitions are part of the public macro API: consumer code forms field descriptors by exact macro names.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the active DMCUB block.
2. Define the `dce_dc_mmhubbub_mcif_wb2_dispdec` writeback block.
3. Define six `dce_dc_mmhubbub_xfcpN_dispdec` pipe blocks.
4. Define global `dce_dc_mmhubbub_xfc_dispdec` controls and monitors.
5. Define DPP4 top, CNVC CFG4, CNVC CUR4, DSCL4, and CM4 field metadata.
6. Stop inside the CM4 shaper RAMB region table.

Runtime sequencing is implemented by the display, DMUB, writeback, scaler, cursor, and color-management code that includes this generated header and passes these field macros into register read/modify/write helpers.

## State And Data Effects

This chunk has no direct side effects. It does not read or write MMIO registers, allocate memory, mutate driver state, or take locks.

The macros indirectly affect hardware state when used by consumer code. Incorrect shifts or masks here would cause register helper macros to preserve, set, clear, or extract the wrong bits. The affected state surface includes DMCUB boot/reset/security/mailbox state, writeback buffer manager state, XFC compression/buffer/GPU backpressure behavior, DPP4 reset/CRC/readback state, CNVC format/cursor state, DSCL4 scaling and memory power state, and CM4 color transforms and LUT programming.

Some fields are especially state-sensitive:

- Acknowledge/clear/interrupt-enable fields such as DMCUB fault clears, MCIF writeback interrupt ack/enables, and XFC monitor reset/clear fields may have write-one-to-clear or edge-triggered semantics in hardware, but this header only supplies bit layout.
- Pointer, base-address, high-address, size, pitch, resolution, and VMID fields are consumed as memory addressing metadata; wrong masks can produce out-of-bounds or stale writeback/XBUF accesses.
- LUT index/data/write-enable fields for degamma, blend gamma, and shaper programming depend on strict programming order in consumers. This chunk defines only the bit packing, not the required sequence.
- Memory power control/status fields for DMCUB, XFC, DSCL4, and CM4 expose low-power state machines; consumers must handle polling, gating, and reset ordering outside this file.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, supplies register addresses for these field definitions. This shift/mask header is not sufficient for MMIO access by itself.
- AMDGPU display register helper macros such as `REG_GET`, `REG_UPDATE`, and generated `*_SF`/`*_SR` tables depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- DMUB code uses DMCUB fields such as `DMCUB_SEC_CNTL__DMCUB_SEC_RESET`, `DMCUB_SEC_CNTL__DMCUB_MEM_UNIT_ID`, and `DMCUB_SEC_CNTL__DMCUB_SEC_RESET_STATUS` through ASIC-specific register tables.
- Display writeback code depends on the `MCIF_WB2` fields alongside sibling MCIF_WB instances outside this chunk.
- XFC programming depends on per-pipe `XFCP0`-`XFCP5` fields and global `MMHUBBUB_XFC_*` fields being consistent with DCN 2.0 hubbub/XFC hardware.
- DPP4 plane programming depends on the CNVC, cursor, DSCL, and CM field definitions matching the corresponding DPP instance address map.
- Hardware register database generation is an external dependency. The local source shows generated names and values, but it does not prove the values match silicon documentation.

## Risks And Invariants

- Boundary risk: line 54451 starts after `DMCUB_EXT_INTERRUPT_*` definitions. The DMCUB block is not self-contained in this chunk, so interrupt status/context/ack fields must be resolved from the previous chunk.
- Boundary risk: line 57009 ends after only `CM4_CM_SHAPER_RAMB_REGION_24_25__CM_SHAPER_RAMB_EXP_REGION24_LUT_OFFSET__SHIFT`. The remaining fields for regions 24/25 and later shaper RAMB regions are outside this chunk.
- Every complete field should have both a `__SHIFT` and `_MASK` definition with matching register and field names. The visible mismatch of 1,053 shifts to 1,052 masks is expected from the trailing split, but any mismatch inside the chunk would be a generated-header defect.
- Field masks must align with their shifts. Multi-bit fields such as VMID, watermarks, sizes, line counters, matrix coefficients, LUT offsets, and region segment counts depend on exact width preservation.
- The macro namespace is global after inclusion. Mixing incompatible ASIC-family shift/mask headers in one translation unit can create duplicate macro names or bind code to the wrong field layout.
- The repeated per-instance and per-region tables are easy to audit visually but hard to validate manually; generation or copy errors can affect only one pipe, one buffer, one channel, or one gamma segment pair.
- Status fields and control fields share the same register groups. Consumer code must know which fields are read-only, write-only, sticky, write-one-to-clear, or self-clearing from hardware docs or driver logic; this chunk does not encode access type.
- The DPP4 suffix implies instance-specific plane programming. Consumers must not reuse these field macros with offsets from a different DPP instance unless the register layout is identical and intentionally aliased by the register tables.
- LUT programming fields for degamma, blend gamma, and shaper are tightly coupled to adjacent region tables. A correct mask in this chunk can still be unsafe if paired with an index/data sequencing bug in consumer code.

## Unresolved Cross-Chunk References

- The file-level license, include guard, earlier register families, and earlier DMCUB external interrupt fields are before this range.
- `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, and `DMCUB_EXT_INTERRUPT_ACK` immediately precede this chunk and are part of the same DMCUB functional area.
- Offset definitions for every visible register are in `dcn_2_0_0_offset.h`, not in this chunk.
- Sibling MCIF writeback instances before or after `MCIF_WB2` are outside this range; this chunk alone cannot confirm whether `WB0`, `WB1`, or later instances have identical field layouts.
- Sibling DPP instances outside `DPP4` are outside this range; this chunk alone cannot confirm layout identity for `DPP0`-`DPP3` or later DPP blocks.
- The rest of `CM4_CM_SHAPER_RAMB_REGION_24_25` and following shaper RAMB region definitions continue after line 57009.
- Actual register programming sequences, wait loops, locking, reset dependencies, and error handling are in consumer driver code and hardware documentation, not in this macro-only slice.


### chunk_53245859abf3_0024 lines 57010-59530

# Chunk Research: chunk_53245859abf3_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 57010-59530

## Scope

This chunk is generated AMD DCN 2.0.0 register field metadata. It contains C preprocessor `#define` constants for bit shifts and masks, organized by register comments and `addressBlock` comments. There is no executable code, no functions, and no type declarations in this range.

The chunk begins inside the `CM4_CM_SHAPER_RAMB_REGION_24_25` register field list, continues through the end of the DPP4 color-management/performance-monitor section, covers a large DPP5 display pipe section, then enters the HDA/Azalia controller and output stream descriptor masks. It ends inside the `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT` field list.

## APIs and Data Definitions

- The public surface of this chunk is macro constants. Each field generally has a pair of definitions:
  - `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
  - `<REGISTER>__<FIELD>_MASK` gives the field mask, usually as an `L`-suffixed integer literal.
- Lines 57010-57120 complete the visible tail of `CM4` color-management shaper and 3D LUT field masks:
  - The range starts mid-register with `CM4_CM_SHAPER_RAMB_REGION_24_25` masks, then defines complete `CM4_CM_SHAPER_RAMB_REGION_26_27`, `28_29`, `30_31`, and `32_33` region masks.
  - It defines `CM4_CM_MEM_PWR_CTRL2` / `STATUS2`, `CM4_CM_3DLUT_*` mode/index/data/read-write/output normalization/output offset fields, and `CM4_CM_TEST_DEBUG_*` fields.
- Lines 57122-57258 define the `dce_dc_dpp4_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` block as `DC_PERFMON27_*` masks:
  - Counter configuration: `PERFCOUNTER_CNTL`, `CNTL2`, and `STATE`.
  - Perfmon control/status: `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- Lines 57260-57327 define DPP5 top-level display pipe masks:
  - `DPP_TOP5_DPP_CONTROL`, `DPP_SOFT_RESET`, CRC value/control registers, and `HOST_READ_CONTROL`.
- Lines 57329-57431 define DPP5 CNVC masks:
  - `CNVC_CFG5_*` surface pixel format, format control, floating-point bias/scale, color keyer, and alpha LUT fields.
  - `CNVC_CUR5_*` cursor control/color/floating-point scale-bias fields.
- Lines 57433-57668 define DPP5 scaler and line-buffer masks:
  - `DSCL5_SCL_*` coefficient RAM, mode, tap control, horizontal/vertical scale ratios, filter init values, black offset, update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data format, memory control/status, OBUF control, and OBUF memory power control.
- Lines 57670-58978 define the DPP5 color-management block, `CM5_CM_*`:
  - Global color-management controls, input color-space conversion matrices, gamut remap matrices, bias, degamma, blend gamma, shaper, HDR multiplier, memory power, dealpha, coefficient format, 3D LUT, and test/debug masks.
  - The gamma/shaper region registers use dense repeated region-pair fields such as `RAMA_REGION_0_1` through `32_33` and `RAMB_REGION_0_1` through `32_33`, with offset and segment-count fields packed into low and high halves of each register.
- Lines 58981-59117 define DPP5 performance-monitor masks as `DC_PERFMON28_*`, mirroring the `DC_PERFMON27_*` layout from DPP4.
- Lines 59119-59233 define HDA/Azalia controller and endpoint masks:
  - CORB/RIRB pointer, control, status, size, immediate command/response, DMA position base address, and wall clock alias fields.
  - Endpoint/root immediate command input/output data and index fields.
- Lines 59235-59530 define HDA/Azalia output stream descriptor masks for `AZSTREAM0` through part of `AZSTREAM4`:
  - Each complete stream block includes control/status bits, link position, cyclic buffer length, last valid index, FIFO size, stream format, BDL lower/upper base address, and link position alias masks.
  - `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT` is incomplete in this chunk; `SAMPLE_BASE_RATE_MASK` appears immediately after the requested end line.

## Control Flow

There is no runtime control flow in this chunk. The file is a hardware register bitfield map consumed by other C code at compile time.

The only ordering visible here is structural:

1. Register comments identify a register.
2. Shift macros for that register's fields are emitted first.
3. Mask macros for the same fields are emitted after the shifts.
4. `addressBlock` comments delimit hardware sub-blocks such as DPP4 perfmon, DPP5 top/CNVC/DSCL/CM/perfmon, and HDA/Azalia controller/stream blocks.

Any actual read-modify-write sequencing, polling, interrupt handling, LUT programming, or power-management flow is outside this header slice and lives in consumers of these macros.

## State and Side Effects

- The macros encode hardware state layout, not software state. They describe where fields live inside memory-mapped DCN/HDA registers.
- Including this header has no direct side effects beyond adding preprocessor definitions to the translation unit.
- Runtime state implied by the masks includes:
  - Color-management LUT programming state for CM4/CM5 degamma, blend-gamma, shaper, and 3D LUT blocks.
  - DPP5 scaler, line-buffer, OBUF, CRC, cursor, conversion, gamut, and memory power state.
  - DPP4/DPP5 perfmon counter configuration, active state, counted values, overflow flags, interrupt status/ack fields, and high/low counter values.
  - HDA/Azalia command rings, response rings, immediate command status, DMA position, wall clock, endpoint command windows, and output stream descriptor run/error/format/BDL state.
- Several fields are status or acknowledgement bits, for example perfmon interrupt status/ack fields, stream FIFO/descriptor errors, stream buffer completion status, CORB/RIRB status bits, and immediate command busy/status bits. Correct side effects depend on the hardware semantics attached to those fields, not on this header alone.

## Dependencies

- The macros depend on register-name consistency with companion generated headers, especially the corresponding address/offset header for DCN 2.0.0. These masks are useful only when paired with the correct register addresses and register access helpers.
- Consumers are expected to use AMD display register helper macros/functions that combine register offsets, field masks, and shifts to compose or extract field values.
- Naming indicates dependencies on the DCN display pipeline model:
  - `DPP_TOP5`, `CNVC_CFG5`, `CNVC_CUR5`, `DSCL5`, and `CM5` are the DPP5 instance equivalents of earlier DPP instances.
  - `DC_PERFMON27` corresponds to the DPP4 perfmon block, while `DC_PERFMON28` corresponds to the DPP5 perfmon block.
  - `AZSTREAM0` through `AZSTREAM4` represent HDA/Azalia output stream descriptor instances.
- The generated values rely on hardware register specifications. Examples of repeated conventions visible in this chunk include 32-bit full-register masks (`0xFFFFFFFFL`), 16-bit high/low packed fields (`0x0000FFFFL` and `0xFFFF0000L`), and 9-bit LUT offsets plus 3-bit segment counts for region-pair registers.

## Risks and Edge Cases

- The chunk begins in the middle of `CM4_CM_SHAPER_RAMB_REGION_24_25`. The first field for that register, `CM_SHAPER_RAMB_EXP_REGION24_LUT_OFFSET__SHIFT`, is before line 57010. Treating this chunk as an independently complete register inventory would miss that field.
- The chunk ends before `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT__SAMPLE_BASE_RATE_MASK` at line 59531 and before the rest of the `AZSTREAM4` descriptor block. Any per-register analysis must merge with the following chunk.
- This file is generated, highly repetitive, and precision-sensitive. A one-character typo in a mask or shift can route writes to the wrong hardware bits, especially in repeated families such as `CM5_CM_BLNDGAM_*`, `CM5_CM_SHAPER_*`, `DC_PERFMON27/28_*`, and `AZSTREAMn_*`.
- Instance-number similarity is a maintenance risk. `CM4` and `CM5`, `DPP_TOP5`, `DSCL5`, `DC_PERFMON27`, `DC_PERFMON28`, and `AZSTREAM0-4` have near-identical field patterns but refer to different hardware instances.
- Some masks use short literals such as `0xFFFFL`, `0x000FL`, or `0x4000L` while others use full 32-bit forms. Consumers must not infer field width from formatting alone; the associated shift/mask pair is authoritative.
- Several fields look write-one-to-clear, status, or command-trigger related by name, such as interrupt acknowledgements, stream reset/run bits, CORB/RIRB reset/control bits, and immediate command status. This header does not encode access type, volatility, clear semantics, or required ordering.
- Region-pair registers pack two logical regions into one 32-bit register. For example, the low region uses offset bits near `0x0` and segment bits near `0xc`, while the high region uses offset bits near `0x10` and segment bits near `0x1c`. Off-by-one region selection would silently program the neighboring segment.
- BDL lower base address masks split unimplemented low bits from the implemented base address beginning at bit 7. Callers must preserve or intentionally clear alignment bits according to hardware requirements.

## Unresolved Cross-Chunk References

- The opening `CM4_CM_SHAPER_RAMB_REGION_24_25` register definition starts before line 57010, so the full field set for that register is only recoverable from the previous chunk.
- The DPP4 `CM4` section itself also starts before this chunk. This chunk only sees its shaper RAMB tail, memory-power, 3D LUT, and debug registers.
- The following `AZSTREAM4` fields continue after line 59530, including `SAMPLE_BASE_RATE_MASK`, BDL pointer masks, and link position alias masks.
- Later HDA/Azalia stream instances, if present, are outside this range. This chunk cannot confirm whether `AZSTREAM5+` follow the same pattern.
- Actual software consumers, access helpers, register offsets, and hardware access ordering are outside this header slice. Cross-check companion generated offset headers and AMD display driver code before changing or interpreting these constants as behavior.


### chunk_84a96ffd31fb_0025 lines 59531-62260

# Chunk Research: chunk_84a96ffd31fb_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 59531-62260

## Scope

This chunk is a generated-style AMD DCN 2.0.0 register shift/mask header segment. It contains preprocessor constants only: no functions, structs, storage objects, branches, loops, or executable statements.

The range starts mid-block at the final visible mask for `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT`, then covers the rest of the visible AZSTREAM4 descriptor pointer/alias fields, complete AZSTREAM5-7 output stream descriptor field masks, legacy VGA indexed register masks, Azalia F2 codec/endpoint masks, Azalia descriptor and sink-info masks, CRC result masks, input-endpoint F2 codec masks, Azalia root/function masks, AZF0 stream latency/FIFO masks for streams 0-15, all visible AZF0 endpoint0 masks, and the beginning of AZF0 endpoint1 converter masks through `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MIN`.

## API Surface

The exported API is the macro namespace used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line window defines 2,051 `#define` entries. The constants describe bit positions and masks for 8-bit indexed VGA registers and 32-bit Azalia/HD-audio display controller registers. Companion register addresses or indirect indices are not defined here; they are provided by `dcn_2_0_0_offset.h`.

Major visible groups:

- `AZSTREAM4-7_OUTPUT_STREAM_DESCRIPTOR_*`: stream reset/run, interrupt enables/status, FIFO ready/error, stream number, stripe/priority, current buffer position, cyclic buffer length, last valid index, FIFO size, audio format, BDL lower/upper pointers, and LPIB alias fields. AZSTREAM4 is partial; AZSTREAM5-7 are complete in this chunk.
- VGA indexed blocks `SEQ00-SEQ04`, `CRT00-CRT22`, `GRA00-GRA08`, and `ATTR00-ATTR14`: classic VGA sequencer, CRTC, graphics, and attribute fields such as reset, clocking, map enables, timing low/high bits, cursor fields, graphics modes, palette entries, overscan, panning, and color-select bits.
- `AZALIA_F2_CODEC_*` output codec/converter/pin blocks: converter format, channel/stream ID, digital converter channel-status bits, stripe/ramp/GTC controls, widget and pin capabilities, unsolicited response, pin sense, configuration defaults, speaker/channel allocation, down-mix/HBR/lipsync, audio descriptor payloads, multichannel controls, sink info, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format change, wireless display identification, and remote keepalive.
- `AUDIO_DESCRIPTOR0-13` and `SINK_DESCRIPTION0-17`: audio descriptor capability byte fields and sink description data bytes, plus manufacturer/product/port IDs and sink description length.
- `AZALIA_INPUT_CRC*` and `AZALIA_CRC*`: full-width CRC result channel fields for input and output CRC result banks 0 and 1.
- `AZALIA_F2_CODEC_INPUT_*`: input converter format/channel/digital controls, input pin widget/unsolicited/pin-sense/configuration/channel-allocation/multichannel/HBR/LPIB/input-status/infoframe/channel-status fields, and input pin capability masks.
- `AZALIA_F2_CODEC_ROOT/FUNCTION_*`: root vendor/device/revision/subordinate node fields, function power state, subsystem ID response slices, converter synchronization, reset, group type, supported sizes/rates, stream formats, and power-state support.
- `AZF0STREAM0-15_AZALIA_*`: per-stream FIFO allocation, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- `AZF0ENDPOINT0_AZALIA_F0_*`: endpoint0 converter capabilities, converter format, stream/channel ID, digital converter, supported formats/rates, stripe/ramp/GTC controls and deltas, pin capabilities, unsolicited/pin-sense/widget control, channel/speaker mapping, descriptors 0-13, multichannel enable banks, lipsync/HBR, sink info, hot-plug audio control, forced unsolicited response, configuration defaults, multichannel mode, IEC 60958 overrides, association/digital-output/LPIB/coding/format/wireless/keepalive fields, and audio enable/disable/format-change interrupt status.
- `AZF0ENDPOINT1_AZALIA_F0_*`: endpoint1 converter capability/control subset through `GTC_COUNTER_DELTA_MIN`; its pin parameter/control blocks are outside this chunk.

## Control Flow

There is no software control flow in this header chunk. Runtime control flow exists in consumers that include the offset and mask headers, then use `REG_*` or `IX_REG_*` helpers to read, modify, and write registers.

The implied programming pattern is:

1. Choose the direct MMIO register or an indirect index/data register pair from `dcn_2_0_0_offset.h`.
2. Choose the matching register index, for example `mmAZSTREAM5_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, `ixSEQ00`, `ixAZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, or `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.
3. Use the field's `__SHIFT` and `_MASK` constants to pack or extract the value.
4. Issue the actual direct or indirect register access through AMDGPU/DC register helper code.

For stream descriptors, the hardware flow represented by the fields is setup of audio DMA stream state, format, buffer position, and descriptor-list base addresses. For Azalia endpoint blocks, the flow is HDMI/DP display-audio codec enumeration and programming: advertise capabilities, bind streams and channels, program IEC/channel-status fields, expose sink/audio descriptors, handle hot-plug and unsolicited responses, and snapshot/report LPIB and timing state. For VGA blocks, the flow is classic indexed VGA register programming and decode/timing state preservation.

## State And Side Effects

The macros create no runtime state and have no direct side effects. They expand into integer constants in the preprocessor namespace.

When used by driver code, the fields refer to hardware state including:

- Stream control/status bits, interrupt enables, error/completion status, FIFO readiness, stream numbers, format parameters, buffer lengths, link positions, and BDL base addresses.
- VGA sequencer, CRT timing, cursor, palette, graphics decode, panning, and attribute controller state.
- Azalia converter audio format, channel/stream mapping, digital converter flags, channel status, keepalive, stripe/ramp/GTC presentation-time embedding, and GTC delta counters.
- Pin and widget capability reporting, HDMI/DP capability flags, presence/pin sense, unsolicited response tags, connection/configuration defaults, hot-plug audio enablement, and forced response payloads.
- Audio descriptors, sink IDs, port IDs, sink description bytes, speaker/channel allocation, down-mix information, HBR/lipsync support, multichannel enable/mute/channel-ID lanes, LPIB snapshots, wrap counts, coding type, format-change responses, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- Per-stream latency and FIFO instrumentation for AZF0 streams 0-15.

Many masks are full-width `0xFFFFFFFFL` values, while others are narrow subfields inside a shared register. Consumers must preserve unrelated bits during read-modify-write operations unless the hardware register is explicitly written as a full value.

## Dependencies

This header segment depends on matching register address and indirect-index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`. Examples visible there include direct `mmAZSTREAM5_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` and indirect `ixSEQ00`, `ixAZALIA_F2_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`, `ixAZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL`, and `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

Runtime consumers include DCN 2.0 display and GPU code that includes both `dcn_2_0_0_offset.h` and `dcn_2_0_0_sh_mask.h`, such as DC clock-manager, resource, GPIO, IRQ, DMUB, and GMC paths. Field packing/extraction is mediated by AMD display register helper macros in `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h`, including direct `REG_*` helpers and indirect `IX_REG_*` helpers.

The semantic source of truth for valid enumerated values, access permissions, reset values, write-one-to-clear behavior, and ordering requirements is not encoded in this chunk. Some related enum value headers exist elsewhere in the AMDGPU tree for later ASIC families, but this generated mask file only provides bit layout.

## Risks And Invariants

- Boundary incompleteness: line 59531 starts after most of `AZSTREAM4_OUTPUT_STREAM_DESCRIPTOR_FORMAT`; earlier AZSTREAM4 format shifts/masks are outside this chunk.
- Boundary incompleteness: line 62260 ends before `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and before endpoint1 pin parameter/control fields.
- Generated-header fragility: any incorrect shift or mask compiles cleanly but can silently corrupt hardware programming.
- Shift/mask pairing is mandatory. A field's `__SHIFT` must be used with the same register and field's `_MASK`; repeated endpoint, stream, descriptor, and VGA names make copy/paste mixups plausible.
- Repeated blocks are intentional. AZSTREAM5-7 mirror each other, AZF0STREAM0-15 share the same latency/FIFO shape, audio descriptors 0-13 share layouts, sink descriptions 0-17 share byte fields, and CRC channel banks share full-width masks.
- Some aliases intentionally share bit positions and masks, such as `STREAM_TYPE` and `STREAM_TYPE_R`, or status/enable-style fields across similar interrupt registers. Identical values are not necessarily duplicates to remove.
- High-bit masks such as `0x80000000L`, full-width masks, and `L` suffix constants rely on 32-bit register semantics; consumers should avoid signedness surprises when values are promoted in C expressions.
- This header does not encode read-only, write-only, volatile, write-one-to-clear, lock, polling, clock/power-domain, or hardware sequencing constraints.
- Direct MMIO stream descriptor fields and indirect Azalia/VGA fields are mixed in one header segment; consumers must use the correct access path for the register family.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of AZSTREAM4, including its control/status, position, length, FIFO, and most format field definitions.
- Next chunk is needed for the rest of AZF0 endpoint1, beginning with `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and then endpoint1 pin parameter/control blocks.
- File-level include guards, generated-file provenance, and earlier/later address-block ordering require surrounding chunks.
- `dcn_2_0_0_offset.h` is required to map these field definitions to MMIO addresses or indirect indices.
- Register helper definitions and runtime call sites outside this source range are required to determine which fields are actively used on DCN 2.0 hardware and which status bits require explicit acknowledgement, polling, or preserved writes.


### chunk_fa9c340f821a_0026 lines 62261-64629

# Chunk Research: chunk_fa9c340f821a_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 62261-64629

## Scope

This chunk is part of a generated AMD DCN 2.0 register shift/mask header. It contains preprocessor constants only: each register-like comment is followed by `#define` symbols ending in `__SHIFT` and `MASK`. There are no C functions, data structures, branches, loops, or storage definitions in this range.

The visible range starts in the endpoint 1 Azalia F0 block at `AZF0ENDPOINT1_AZALIA_F0_CODEC_CONVERTER_GTC_COUNTER_DELTA_MAX` and continues through endpoint 1 pin/audio status fields. It then covers complete `addressBlock` sections for `azf0endpoint2_endpointind`, `azf0endpoint3_endpointind`, and `azf0endpoint4_endpointind`, and ends partway through `azf0endpoint5_endpointind` at the `MULTICHANNEL67_MUTE` shift field.

## APIs And Exported Surface

The exported API is a large set of macro names consumed by other AMD GPU/DCN display and audio code to build or decode register values. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.
- Register groups are marked by comments such as `//AZF0ENDPOINT2_AZALIA_F0_CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT`.

Endpoint 1 coverage is partial. It starts after the earlier endpoint 1 converter fields and includes the converter GTC max delta, pin widget/capability controls, audio descriptors 0-13, multichannel enable/mode controls, IEC 60958 channel-status override fields, pin association/status/LPIB/coding/format/keepalive fields, and audio enable/disable/format-changed interrupt status fields.

Endpoints 2, 3, and 4 repeat the same endpoint-local macro pattern in full. Each includes converter capability/format/channel stream/digital converter/stream format/rate/stripe/ramp/GTC fields, pin capability/control fields, audio descriptors, multichannel controls, sink info description byte fields, hot plug and unsolicited response controls, IEC 60958 channel-status override fields, LPIB snapshot fields, coding type, format-changed, remote keepalive, and audio status/interrupt fields.

Endpoint 5 is partial in this chunk. It begins at `// addressBlock: azf0endpoint5_endpointind`, defines converter fields, pin capabilities, channel/speaker and audio descriptor fields 0-13, then stops inside `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` before the corresponding masks appear.

## Control Flow

There is no runtime control flow. The only flow is compile-time inclusion: downstream code includes this header and references these constants in register helper macros or direct bit operations. The intended usage pattern is to mask and shift values consistently for Azalia/HD-audio endpoint register programming.

The chunk itself is ordered by hardware address block, then by logical register. Within each register group, all shifts appear before masks. This ordering matters for readability and generated consistency but does not affect the C preprocessor because all macros become available after inclusion.

## State And Data Model

The header does not allocate or mutate state. It encodes hardware register layout as constants.

Field widths are represented by masks. Common patterns visible in this chunk include:

- Single-bit flags such as `DIGEN`, `AUDIO_ENABLE_STATUS`, `OUTPUT_ACTIVE`, and interrupt flags/masks.
- Nibble fields such as channel IDs, IEC 60958 fields, and configuration-default subfields.
- Byte fields for descriptor bytes, sink description bytes, coding type, and interrupt reason/response fields.
- Full 32-bit fields for GTC delta values, stream formats, association info, LPIB, and LPIB timer snapshots.

The repeated endpoint sections imply the same logical state model is instantiated per audio endpoint. Endpoint-specific prefixes are the only namespace separation.

## Dependencies And Integration

This chunk depends on the rest of `dcn_2_0_0_sh_mask.h` for surrounding endpoint definitions and on companion generated address/register headers for actual register offsets and register names. By itself it supplies only field shift/mask values.

Likely consumers are AMD DRM DCN audio/display code paths that program Azalia/HDMI/DP audio endpoint registers. The semantic dependencies visible in the names include:

- HDMI/DP audio pin capabilities and connection flags.
- HD-audio converter format fields: channels, sample size, sample rate divisor/multiple/base, stream type, channel ID, and stream ID.
- Digital converter control fields including validity, copy/professional/non-audio bits, channel count, and keepalive.
- IEC 60958 channel status override fields and override-enable flags.
- Hot-plug, unsolicited response, LPIB snapshot, format-changed, audio enabled/disabled, and remote keepalive status/interrupt fields.

The comment `addressBlock: azf0endpoint*_endpointind` is the visible bridge to the address-block organization in adjacent generated headers.

## Risks

The biggest risk is generated-data correctness. A wrong shift or mask compiles cleanly and can silently program the wrong hardware bits. The repetitive endpoint pattern lowers implementation complexity but increases copy/generation risk, especially where endpoint prefixes differ but field layouts should remain identical.

Partial chunk boundaries are a research and merge risk. Line 62261 begins after endpoint 1 converter GTC delta/min definitions, so endpoint 1 is not complete here. Line 64629 stops inside endpoint 5 `MULTICHANNEL_ENABLE`; the channel-id shift and all masks for that register continue after this chunk.

The macros use `L`-suffixed constants. Most masks fit in unsigned 32-bit values, but masks such as `0x80000000L`, `0xC0000000L`, `0xF0000000L`, and `0xFFFFFFFFL` can be sensitive to host C type width/sign rules if downstream code uses signed intermediates instead of the kernel's register helper conventions.

There is no local type checking tying a mask to its matching shift or register. Callers can mix endpoint prefixes or fields from different logical registers and still compile.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of `AZF0ENDPOINT1` and the converter fields immediately before `GTC_COUNTER_DELTA_MAX`.
- Next chunk is needed to complete `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`, including `MULTICHANNEL67_CHANNEL_ID__SHIFT` and all mask macros, plus the remainder of endpoint 5.
- Whole-file merge should compare endpoint 1 through endpoint 5 repeated layouts against adjacent chunks to confirm no generated field is missing or inconsistent at chunk boundaries.


### chunk_73e3018ce1f8_0027 lines 64630-66949

# Chunk Research: chunk_73e3018ce1f8_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 64630-66949

## Scope

This chunk is a generated-style register field header slice for AMD DCN 2.0 Azalia/HDA audio hardware. It contains only preprocessor `#define` constants for register bit shifts and bit masks. There are no C functions, types, global variables, or executable statements in this range.

The range starts in the middle of the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` definitions and ends in the middle of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`. The visible blocks cover the tail of output endpoint 5, complete output endpoint 6 and 7 register-field definitions, complete input endpoints 0 through 2, and the beginning of input endpoint 3.

## APIs And Data Defined

The "API" exposed by this chunk is a set of C preprocessor symbols whose names encode hardware register blocks and fields:

- `AZF0ENDPOINT5_*`: tail of output endpoint 5 pin-control fields, including lipsync, HBR, sink info, hot-plug control, unsolicited response force, configuration default, multichannel enable, IEC 60958 channel-status override fields, LPIB snapshots, coding type, format changed, wireless display identification, remote keepalive, and audio interrupt status fields.
- `AZF0ENDPOINT6_*` and `AZF0ENDPOINT7_*`: complete repeated output endpoint schemas for converter parameters, converter controls, GTC embedding/counter deltas, pin capabilities, unsolicited responses, pin sense, output enable, speaker/channel allocation, audio descriptor registers 0-13, multichannel registers, sink information, hot-plug control, configuration default, channel-status overrides, LPIB snapshots, format status, remote keepalive, and enable/interrupt status.
- `AZF0INPUTENDPOINT0_*`, `AZF0INPUTENDPOINT1_*`, and `AZF0INPUTENDPOINT2_*`: complete repeated input endpoint schemas for input converter capabilities/control, stream formats, input pin capabilities, unsolicited response, input pin sense, input enable, multichannel maps for channels 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration default, LPIB snapshots, input status control, and audio infoframe fields.
- `AZF0INPUTENDPOINT3_*`: beginning of the same input endpoint schema through the first field of `CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`.

Each register field generally has a pair of constants:

- `...__FIELD__SHIFT`, giving the right-shift amount for the field within a 32-bit register value.
- `...__FIELD_MASK`, giving the field mask as an `L`-suffixed hexadecimal literal.

The masks are 32-bit register masks, even when represented as C `long` literals. Full-register fields use `0xFFFFFFFFL`; high-bit flags use masks such as `0x80000000L`.

## Control Flow

There is no runtime control flow in this chunk. All lines are comments or `#define` directives consumed at compile time.

The implied control flow is in external register-access code: drivers include this header, read or write MMIO/indirect Azalia registers, then apply these `_MASK` and `_SHIFT` constants to compose, extract, or test specific fields. Typical consumers use these definitions with AMD register helper macros to update fields such as audio enable, HBR enable, channel allocation, unsolicited response flags, stream format, LPIB snapshots, or infoframe validity.

## State And Data Effects

This chunk mutates no runtime state by itself. The constants describe mutable hardware state owned by the DCN Azalia audio block:

- Converter state: audio widget capability bits, sample format fields, channel/stream IDs, digital converter status bits, supported stream formats and size/rate capabilities, stripe control, ramp rate, and GTC presentation-time embedding metadata.
- Output pin state: pin capabilities, unsolicited-response tag/enable, pin sense, output enable, HDMI/DP speaker and channel allocation, audio descriptor payload fields, multichannel enable/mute/channel-id maps, sink identity and description bytes, hot-plug clock/audio-enable state, configuration default, IEC 60958 channel-status override fields, LPIB snapshots, codec coding type, format-change status, and endpoint audio enable/interrupt status.
- Input pin state: input converter format/status, input pin capabilities, input presence/impedance sense, input enable, input multichannel mapping, HBR/channel allocation, hot-plug state, forced unsolicited response payload, configuration default, LPIB snapshots, input activity/layout status, and audio infoframe fields.

The constants themselves have no storage. Their correctness affects register programming and decoding wherever this header is included.

## Dependencies

This chunk depends on surrounding generated register headers for complete register access:

- The companion address/offset header for `dcn_2_0_0` provides the actual register addresses or indices. This `_sh_mask` header only provides per-field shifts and masks.
- AMD DC/DM register helper code supplies the macros or inline functions that combine address constants with these `_SHIFT` and `_MASK` symbols.
- The names match hardware address blocks noted by comments such as `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, and `azf0inputendpoint*_inputendpointind`.
- The field layouts reflect the DCN 2.0 Azalia/HDA hardware specification and HDA/HDMI/DP audio concepts such as pin widgets, stream IDs, channel allocation, IEC 60958 channel status, LPIB, and unsolicited responses.

The chunk has no local `#include`, conditional compilation, or macro metaprogramming dependencies visible in the requested range.

## Risks And Invariants

- The chunk boundaries are not syntactically meaningful module boundaries. Line 64630 starts after the beginning of endpoint 5 multichannel-enable definitions, and line 66949 stops before the rest of input endpoint 3 unsolicited-response-force definitions.
- Field names are highly repetitive across endpoints. A one-character endpoint-number or field-name mistake would compile but program the wrong hardware register field.
- Shift/mask pairs must stay aligned. For example, a field shifted by `0x1f` must pair with `0x80000000L`, nibble channel IDs use masks such as `0x000000F0L`, and full-register counters use `0xFFFFFFFFL`.
- Output endpoints and input endpoints use similar but not identical schemas. Output pin widget control exposes `OUT_ENABLE`, while input pin widget control exposes `IN_ENABLE`; output pin sense in this range lacks the input endpoint `PRESENCE_DETECT` bit visible in input pin sense fields.
- Endpoint repetitions should remain structurally identical where the hardware schema is repeated. Endpoint 6 and endpoint 7 output definitions appear to mirror the same field layout; input endpoints 0, 1, and 2 mirror one another, and input endpoint 3 begins the same pattern.
- Generated headers are brittle under manual edits. Reformatting is low risk, but changing literal values, removing suffixes, or reordering definitions can silently break register access.
- `0x80000000L` and `0xFFFFFFFFL` depend on consumers treating these as bit patterns for register values, not signed arithmetic values. Code should prefer unsigned register storage when applying masks.

## Unresolved Cross-Chunk References

- The beginning of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` is before this chunk, so its complete shift list is not visible here.
- The remaining `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` mask definitions and later input endpoint 3 blocks continue after this chunk.
- Earlier endpoint blocks, likely endpoint 0-5 output definitions, are outside this range and are needed to confirm full endpoint symmetry.
- Later input endpoint blocks, if present, are outside this range and are needed to confirm all input endpoints share the same layout.
- Actual register addresses, indirect addressing mechanisms, and accessor macros are in companion headers/source files outside this chunk.
- Runtime behavior, ordering requirements, locking, and hardware side effects of using these fields are not visible in this header slice.


### chunk_37435ee90775_0028 lines 66950-68033

# Chunk Research: chunk_37435ee90775_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 66950-68033

## Scope Notes

This chunk is the final section of the generated DCN 2.0.0 shift/mask header for AMD GPU display/audio register fields. It starts inside the `AZF0INPUTENDPOINT3` input-pin-control field definitions, contains complete repeated `azf0inputendpoint4_inputendpointind`, `azf0inputendpoint5_inputendpointind`, and `azf0inputendpoint6_inputendpointind` address-block macro sets, contains the full visible `azf0inputendpoint7_inputendpointind` macro set, and then closes the header's include guard with `#endif`.

The chunk contains no executable C logic, functions, structs, or runtime initialization. Its API surface is a dense set of preprocessor constants defining bit shifts and masks for Azalia/HD-audio input converter and input pin indirect registers.

## APIs And Register Field Constants

The exported interface in this chunk is the generated macro namespace:

- Tail of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_*`, covering the end of `UNSOLICITED_RESPONSE_FORCE`, all of `RESPONSE_CONFIGURATION_DEFAULT`, `LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.
- Full endpoint blocks for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7`, each using the same register layout and field names.
- For each complete endpoint block, converter-side constants cover:
  - `INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, including channel capability, amplifier/format/processing flags, unsolicited-response capability, connection list, digital/power/LR-swap flags, widget delay, and type.
  - `INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`, including number of channels, bits per sample, sample divisor/multiple/base rate, and stream type.
  - `INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`, with channel ID and stream ID nibbles.
  - `INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`, including `DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, and `KEEPALIVE`.
  - `INPUT_CONVERTER_PARAMETER_STREAM_FORMATS` as a full 32-bit capabilities field.
  - `INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`, with rate capabilities in low bits and bit-depth capabilities at bits 16-20.
- For each complete endpoint block, pin-side constants cover:
  - `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` with the same general widget-capability shape as the converter, except without a `FORMAT_OVERRIDE` field in this visible pin definition.
  - `INPUT_PIN_PARAMETER_CAPABILITIES`, including impedance sense, trigger, jack detection, headphone/output/input/balanced I/O, HDMI, VREF control, EAPD, and DP capability flags.
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`, with response tag and enable.
  - `INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`, with impedance sense and presence detect.
  - `INPUT_PIN_CONTROL_WIDGET_CONTROL`, with `IN_ENABLE`.
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE` for multichannel lanes 0-3 and `MULTICHANNEL_ENABLE2` for lanes 4-7. Each lane has enable, mute, and 4-bit channel ID fields.
  - `INPUT_PIN_CONTROL_RESPONSE_HBR`, with HBR capable and HBR enable flags.
  - `INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`, with an 8-bit channel allocation field.
  - `INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`, with clock gating disable, clock-on state, and audio-enabled state.
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`, with unsolicited-response payload and force bit.
  - `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`, with HD-audio default-configuration fields such as sequence, default association, misc, color, connection type, default device, location, and port connectivity.
  - `INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`, `LPIB`, `LPIB_TIMER_SNAPSHOT`, `INPUT_STATUS_CONTROL`, and `INFOFRAME`.

All visible field macros follow the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are 971 `#define` lines in the requested range: 49 for the endpoint 3 tail and 255 each for endpoints 4, 5, 6, and 7.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow event visible in this chunk is the final `#endif`, which closes the include guard opened near the top of the file as `_dcn_2_0_0_SH_MASK_HEADER`.

At compile time, consumers combine these macros with the paired address/index constants and AMDGPU/DC register access helpers. The intended usage pattern is:

1. Select an endpoint's MMIO index/data pair, such as `mmAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `_DATA`.
2. Select an indirect register index, such as `ixAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME`.
3. Read, compose, or update a 32-bit register value.
4. Use this chunk's `__SHIFT` and `_MASK` macros to isolate or encode individual hardware fields.

## State And Data Model

The state represented by this chunk is hardware register state, not C heap or stack state. Each macro describes a stable bit position inside an Azalia/HD-audio input endpoint indirect register:

- Single-bit flags include capability bits such as `DIGITAL`, `POWER_CONTROL`, `HDMI`, `DP`, hot-plug/audio state, HBR state, unsolicited-response enable/force, and per-lane multichannel enable/mute controls.
- Packed fields include channel IDs, stream IDs, sample format fields, widget type, channel allocation, channel layout, default configuration fields, and infoframe fields.
- Full-width fields include stream formats, LPIB, and LPIB timer snapshot masks with `0xFFFFFFFFL`.
- High-bit state fields use masks such as `PRESENCE_DETECT_MASK` and `INFOFRAME_VALID_MASK` at bit 31, and `AUDIO_ENABLED_MASK` at bit 31.
- The multichannel control registers pack four lanes per register. In `MULTICHANNEL_ENABLE`, lanes 0-3 occupy byte-like groups at bits 0, 8, 16, and 24; in `MULTICHANNEL_ENABLE2`, lanes 4-7 reuse the same layout.

The header itself allocates no memory and mutates no state. Any state change happens in external code that writes endpoint indirect registers using these constants.

## Dependencies

This chunk depends structurally on the rest of `dcn_2_0_0_sh_mask.h` for the copyright/license text, include guard opening, and preceding register-field definitions. It also depends on the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_offset.h`, which defines:

- Endpoint MMIO index/data register pairs for endpoints 4-7 around lines 1658-1685, with base index `2`.
- Indirect register selectors for endpoint 4 around lines 17433-17455 and analogous endpoint 5, 6, and 7 selector blocks immediately afterward.

Direct includes of `dcn/dcn_2_0_0_offset.h` and `dcn/dcn_2_0_0_sh_mask.h` appear in DCN 2.0 AMDGPU/display implementation files such as `display/dmub/src/dmub_dcn20.c`, `display/dc/irq/dcn20/irq_service_dcn20.c`, `display/dc/resource/dcn20/dcn20_resource.c`, `display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`, `display/dc/gpio/dcn20/hw_factory_dcn20.c`, and `amdgpu/gmc_v10_0.c`.

A targeted search outside generated `*_sh_mask.h` and `*_offset.h` files did not find direct users of the exact endpoint 4-7 macro names from this chunk. They may be unused in this source snapshot, accessed through generated macro tables/prefix indirection, or retained for register coverage across ASIC generations.

## Risks And Edge Cases

- The requested range starts in the middle of the endpoint 3 `UNSOLICITED_RESPONSE_FORCE` register group. The `UNSOLICITED_RESPONSE_PAYLOAD__SHIFT` line is before the chunk, while the payload mask and force field are inside the chunk. A merged report must not treat the endpoint 3 group as complete based on this chunk alone.
- This chunk ends the file. Endpoint 7 is visible through `INFOFRAME`, followed by the include-guard `#endif`; any generated additions after line 68033 would need to stay inside the guard.
- These are generated hardware constants. Hand-editing a shift or mask can silently corrupt low-level display/audio programming, especially where repeated endpoint blocks must remain identical except for the endpoint number prefix.
- Several masks use bit 31 (`0x80000000L`) or full-width `0xFFFFFFFFL` values with a signed long suffix. Consumers should use unsigned-safe register types or existing AMD register helpers to avoid sign-extension or comparison mistakes on platforms where `long` width matters.
- Field values must be normalized before shifting and masking. For example, channel IDs and stream IDs are packed nibbles, default-configuration fields occupy multiple positions, and `CC` in the digital converter uses a multi-bit mask at bits 8-14.
- Endpoint index/data registers are indirect-register windows. Using a field mask with the wrong endpoint's index/data pair or wrong `ix*` selector can address the wrong hardware endpoint even when the bitfield layout looks identical.
- The pin audio widget capabilities omit `FORMAT_OVERRIDE` while the converter capabilities include it. Treating pin and converter capability layouts as fully interchangeable would misalign fields after bit 3.

## Unresolved Cross-Chunk References

- The first part of `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE` is before line 66950, including at least `UNSOLICITED_RESPONSE_PAYLOAD__SHIFT`.
- The complete endpoint 3 converter and pin definitions, including earlier pin-control groups such as multichannel controls, are before this chunk.
- The header guard opening, license block, and all earlier DCN 2.0 display/Azalia register field definitions are before this chunk.
- The paired endpoint MMIO addresses and indirect register selector values are in `dcn_2_0_0_offset.h`, not this shift/mask chunk.
- Any semantic interpretation of HD-audio verbs, unsolicited-response behavior, infoframe payload meaning, or LPIB timing comes from the hardware specification and consumer driver logic outside this generated macro header.

