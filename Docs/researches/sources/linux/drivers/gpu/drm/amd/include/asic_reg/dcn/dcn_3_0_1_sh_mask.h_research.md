# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfa33e8ab37c_0001: lines 1-2497
- chunk_7a6adcf70eab_0002: lines 2498-4772
- chunk_e0f8920b7dc4_0003: lines 4773-7226
- chunk_129e6cc634b5_0004: lines 7227-9868
- chunk_8f1e9f7c2b7c_0005: lines 9869-12383
- chunk_52fe978c6859_0006: lines 12384-14898
- chunk_4835ce144ad0_0007: lines 14899-17415
- chunk_21590dbaf5bf_0008: lines 17416-19939
- chunk_ba6f2c93eb93_0009: lines 19940-22471
- chunk_d748d2a0d34a_0010: lines 22472-24969
- chunk_2eb38b184612_0011: lines 24970-27407
- chunk_de0bdb8bdb67_0012: lines 27408-29769
- chunk_08c634c0a968_0013: lines 29770-32191
- chunk_4f2a560794e7_0014: lines 32192-34598
- chunk_274aa82f684b_0015: lines 34599-36983
- chunk_2f04429bc031_0016: lines 36984-39499
- chunk_e196d37b88d2_0017: lines 39500-42034
- chunk_22a58dd242d1_0018: lines 42035-44551
- chunk_f7dd24d21c74_0019: lines 44552-47200
- chunk_6b92fa774d35_0020: lines 47201-49570
- chunk_e191a645b164_0021: lines 49571-51910
- chunk_78f2a7fcd594_0022: lines 51911-53361

## Synthesized Findings

### chunk_cfa33e8ab37c_0001 lines 1-2497

# Chunk Research: chunk_cfa33e8ab37c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 1-2497

## Scope

This chunk is the beginning of a generated AMD DCN 3.0.1 register bitfield header. It contains the copyright/license preamble, include guard, and a long sequence of `#define` constants for register field shifts and masks. It does not implement functions or runtime control flow; its public surface is the C preprocessor symbol set used by AMD display code to build register tables and field-access helpers.

The visible address blocks cover HDA/Azalia audio controller and endpoint fields, legacy VGA/MMHUBBUB fields, DCCG clock-generation fields, DCCG and DMU perfmon fields, DC power-gating fields, DMU/DMCU control and memory-access fields, and the start of `DMCU_INTERRUPT_STATUS`. The requested range ends in the middle of the `DMCU_INTERRUPT_STATUS` mask definitions.

## APIs And Register Surface

- Header guard: `_dcn_3_0_1_SH_MASK_HEADER`.
- Every register field is exposed as paired macros named like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- HDA/Azalia controller fields include global capabilities/versioning, payload capabilities, global reset/flush/unsolicited-response control, wake/status bits, stream interrupt control/status for streams 0-15, stream synchronization, CORB/RIRB base addresses and pointers, immediate command/response interfaces, DMA position buffer base address, and wall-clock counters.
- HDA endpoint blocks expose immediate command output and input interface data/index masks.
- VGA/MMHUBBUB fields cover page-address registers, indexed VGA CRTC/SEQ/ATTR/DAC/GRPH registers, VGA render/mode/memory/cache controls, per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA status/interrupt/clear registers, QoS, and source selection.
- DCCG fields define clock and DTO programming masks for PHYPLL pixel clocks, DP DTOs, DPPCLK/DSCCLK DTOs, DISPCLK frequency changes, GTC counters, millisecond/microsecond timebase dividers, perfmon controls, clock-gate disables, CGTT turn-on/off delays, SYMCLK clock enables/disables, audio DTO sources/phases/modules, vsync latch values, vsync counter control/interrupt bits, and soft-reset bits.
- DCCG DFS defines `DENTIST_DISPCLK_CNTL`, including DISPCLK/DPPCLK divider and change/done toggle fields.
- DC perfmon blocks 0, 1, and 2 define repeated counter-control, counter-state, perfmon-control, interrupt/ack, high/low counter-value, and read-selection masks.
- DMU power-gating fields include `DOMAIN0/1/2/3/4/5/6/7/16/17/18_PG_CONFIG` and status fields plus interrupt status/control registers for domains 0-21 and IP request control.
- DMU misc fields include pipe disable, DMCUB enable, DMU/DMCU/RBBMIF clock gating/status, DMCU ERAM/IRAM memory-power controls, and deep-sleep force controls.
- DMCU fields include microcontroller reset/enable/IRQ gating/status, firmware/program-counter/checksum address fields, ERAM/IRAM host access controls, ERAM/IRAM read/write data paths, event triggers, internal interrupt status, static-screen interrupt status/clear bits, and the first part of `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The only compile-time structure is:

1. The include guard opens at lines 21-22.
2. Generated comments partition the macro stream by hardware address block and register name.
3. Each register section emits all field `__SHIFT` macros and then all corresponding `_MASK` macros.
4. Repeated hardware instances are represented by repeated macro names with numeric suffixes or prefixes, such as stream 0-15, PHYPLL A-D, OTG0-3, DPPCLK0-5, DSCCLK0-2, DC perfmon 0-2, and power domains 0-21.

Runtime behavior is supplied by consumers that combine these symbols with register offsets and accessor macros. For example, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` includes this header and uses `FD_MASK(reg, field)` / `FD_SHIFT(reg, field)` expansion from `dmub_reg.h` to initialize DMUB register field tables.

## State And Data Effects

- This header does not allocate storage, declare structs, define functions, or mutate state.
- Its data effect is purely preprocessor-visible: it maps hardware register fields to literal bit positions and masks.
- Many masks cover full 32-bit register values (`0xFFFFFFFFL`), while narrower fields use byte/word/domain-specific masks.
- Some status and clear fields intentionally share the same bit position and mask, such as `DMCU_INTERRUPT_STATUS__ABM1_HG_READY_INT_OCCURRED` and `DMCU_INTERRUPT_STATUS__ABM1_HG_READY_INT_CLEAR`. Consumers must distinguish read/status semantics from write-one-to-clear semantics by register operation, not by different mask values.
- The range ends after `DMCU_INTERRUPT_STATUS__DCPG_IHC_DOMAIN1_POWER_UP_INT_CLEAR_MASK`; the remaining masks for the same register are outside this chunk.

## Dependencies

- Paired offset definitions from `dcn_3_0_1_offset.h` provide register addresses; this file only provides field shifts and masks.
- Consumer macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_reg.h` rely on this exact token-pasting naming convention.
- The only direct include found in the local AMD display tree is `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes both the offset header and this mask header before building `dmub_srv_dcn301_regs`.
- Broader AMD display modules may also consume these symbols indirectly through generated per-IP register lists and mask/shift structs.
- Semantic correctness depends on the ASIC register database/generator that produced this file, not on local logic in the header.

## Risks And Invariants

- The file is generated hardware ABI data. Manual edits can silently corrupt register programming while still compiling.
- Macro names are the API. Renaming a register, field, or suffix breaks token-pasted consumers even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. A wrong shift with a right mask, or the inverse, can make field packing/extraction corrupt adjacent hardware bits.
- Numeric suffixes encode hardware instances. Mixing `OTG0`/`OTG1`, `DPPCLK0`/`DPPCLK1`, `DOMAIN0`/`DOMAIN1`, or similar repeated groups can route control to the wrong display pipe, clock, or power domain.
- Several interrupt/status registers use the same bit for "occurred" and "clear" aliases. Generic code must respect hardware read/write semantics and avoid treating duplicate masks as duplicate bugs.
- Power, reset, and clock-gating fields are high-impact: incorrect masks in `DCCG_GATE_DISABLE_CNTL*`, `DCCG_SOFT_RESET`, `DMU_CLK_CNTL`, `DMCU_CTRL`, or domain power-gating registers could hang display hardware or prevent firmware interaction.
- The chunk boundary splits a register definition. Any merged analysis must combine lines after 2497 to get the complete `DMCU_INTERRUPT_STATUS` field set.

## Unresolved Cross-Chunk References

- The include guard closes near the end of the full 53,361-line header, far beyond this chunk.
- Lines after 2497 complete `DMCU_INTERRUPT_STATUS`, then continue into `DMCU_INTERRUPT_STATUS_1` and many later DCN 3.0.1 blocks not visible here.
- Address offsets, base-instance macros, and segment definitions are in companion headers such as `dcn_3_0_1_offset.h` and `vangogh_ip_offset.h`, not in this chunk.
- Consumers determine register-access behavior, locking, ordering, and write-one-to-clear handling outside this header.
- The hardware meaning of field values, beyond bit placement, is not encoded here; it must be inferred from AMD register specifications or from consumers that program these fields.


### chunk_7a6adcf70eab_0002 lines 2498-4772

# Chunk Research: chunk_7a6adcf70eab_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 2498-4772

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register shift/mask header slice. It contains preprocessor constants only: 2,194 `#define` macros, split into 1,083 `__SHIFT` constants and 1,111 `_MASK` constants. There are no functions, structs, enum definitions, includes, or executable statements in this range.

The visible register families are mostly display microcontroller interrupt routing and display interrupt status registers:

- `DMCU_*` register fields: 1,212 macros.
- `DISP_INTERRUPT_STATUS*` fields: 818 macros.
- `DC_GPU_TIMER_*` fields: 92 macros.
- `MASTER_COMM_*` and `SLAVE_COMM_*` command/data fields: 70 macros.
- `DC_DMCU_SCRATCH` and a small number of standalone control fields.

The chunk starts in the middle of `DMCU_INTERRUPT_STATUS` masks and ends in the middle of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` masks.

## APIs And Data Contract

The exported API is the C preprocessor namespace consumed by AMDGPU DC/display code. Each macro name follows the local generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask for that same field.

The DMCU interrupt groups define status, clear, enable, and microcontroller IRQ-select fields for ABM, static screen, DCPG power domain, VBLANK, OTG timing, DWB, DCCG, DSC, HUBP, DPP, DIG, and DPRX events. Many status fields use paired `*_OCCURRED` and `*_CLEAR` names with the same shift and mask, implying write-one-to-clear or read/write status semantics handled by downstream register-access code.

The `DMCU_INTERRUPT_TO_HOST_EN_MASK` group exposes host-visible interrupt gating for ABM0-3, SCP, UC internal, and UC register read timeout interrupts. The `DMCU_INTERRUPT_TO_UC_EN_MASK*` and `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL*` groups expose parallel interrupt routing into the DMCU firmware, including continuation registers for additional OTG, DWB, DCCG, DSC, HUBP, DPP, and DIG events.

The `MASTER_COMM_*` and `SLAVE_COMM_*` groups define mailbox-style data, command, command-send, command-status, parameter-count, and interrupt-enable/status bits used for host/DMCU communication. The chunk does not define register addresses or transaction helpers; it only defines bit positions and masks.

The `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE22` groups expose a chained display interrupt status bitmap. Bit 31 is repeatedly named as the next continuation bit, for example `DISP_INTERRUPT_STATUS_CONTINUE21__DISP_INTERRUPT_STATUS_CONTINUE22`. Visible fields cover OTG vertical/underflow/trap/source-select events, HUBP/DPP underflow and power events, DCCG/DPP/HUBP power-gate interrupts, DSC events, DIG link/audio events, DIO HPD/RX power events, I2C/DDC read or completion events, ABM ready/update events, DCPG domain 8-15 power events, and DRR/v-update timer events.

The `DC_GPU_TIMER_*` groups provide packed per-display timing start positions and GPU timer read controls. Most timer start-position fields are 3-bit values packed at four-bit strides for display pipes D1-D6 or D1-D8, depending on the register.

## Control Flow

There is no runtime control flow in this chunk. Compile-time use is indirect: C code includes this header, passes the macros to AMDGPU/DC register helper macros, and the compiler substitutes integer constants into register read/modify/write operations.

The operational flow implied by the constants is:

1. Read a hardware register or prepare a write value.
2. Use `*_MASK` and `*__SHIFT` pairs to isolate, clear, set, or test a field.
3. For interrupt status registers, test `*_OCCURRED` fields and write matching `*_CLEAR` fields where supported.
4. For routing registers, enable or disable corresponding host/UC/XIRQ bits.
5. Follow display interrupt continuation bits to inspect the next `DISP_INTERRUPT_STATUS_CONTINUE*` register.

The chunk itself also has a generated ordering pattern: all shift definitions for a register group generally appear before all masks for that same group. Consumers must not rely on source order for semantics beyond macro availability.

## State

The state represented here is hardware register layout for DCN 3.0.1 display/DMCU blocks, not software-owned storage.

Important visible state domains include:

- DMCU interrupt state: status and clear bits for ABM, MCP, external software, static screen, DCPG domain power-up/power-down, VBLANK, OTG timing, DWB, DCCG, DSC, HUBP, DPP, DIG, and DPRX events.
- Interrupt routing state: host enable masks, microcontroller enable masks, and XIRQ IRQ selection fields. The enable masks are single-bit gates; the XIRQ selection fields are mostly 2-bit selectors packed at even bit offsets.
- DMCU counters and scratch/control state: `DMCU_INT_CNT*`, checksum sample byte position, microcontroller clock-gating controls, and `DC_DMCU_SCRATCH`.
- Host/firmware mailbox state: master and slave data registers, command byte fields, command send/status flags, parameter byte counts, and interrupt-enable/status flags.
- Display interrupt state: a long continuation bitmap split across `DISP_INTERRUPT_STATUS` and `DISP_INTERRUPT_STATUS_CONTINUE*` groups. The status chain reaches `CONTINUE22` in this chunk and continues beyond it in the next chunk.
- GPU timer state: timer read value/control and packed timer start positions for v-update, v-startup, v-ready, flip, v-update-no-lock, and flip-away events.

## Dependencies

This header depends on the AMD ASIC register generation pipeline and the DCN 3.0.1 hardware specification for field offsets and masks. The chunk does not show the generator or the register address header; it is only the shift/mask side of the generated contract.

Downstream dependencies are expected to include AMDGPU display code under `drivers/gpu/drm/amd/display` and register helper layers that combine address macros from companion headers with these field macros. Code using these definitions must include the matching DCN 3.0.1 address/header set; mixing this file with another ASIC generation can silently target incorrect bits.

The constants also depend semantically on firmware and hardware behavior:

- DMCU firmware must interpret routed UC/XIRQ interrupt bits consistently with these selectors.
- Display interrupt handlers must understand the continuation-bit chain.
- Register write paths must know which status bits are read-only, write-one-to-clear, or simple enable fields; those access semantics are not encoded in this header.

## Risks And Edge Cases

The chunk begins at line 2498 after the `DMCU_INTERRUPT_STATUS` shift definitions and after masks for ABM1, MCP, external software, SCP, UC internal, timeout, and DCPG domain 0-1 power-up fields. A whole-register analysis must merge with the preceding chunk to get the complete `DMCU_INTERRUPT_STATUS` field set.

The chunk ends at line 4772 after only D1-D4 masks for `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. The remaining D5-D8 masks and the next `DISP_INTERRUPT_STATUS_CONTINUE23` group are outside this chunk.

Many paired status and clear fields intentionally share the same bit. A parser that deduplicates by mask value would lose important semantic aliases such as `*_OCCURRED` versus `*_CLEAR`.

There are register groups whose continuation bits are encoded as ordinary field masks at bit 31. Consumers must distinguish a continuation indicator from an interrupt source and avoid treating it as a normal serviceable event.

Some field groups have sparse bit allocation. For example, DMCU host enable and status registers skip reserved bits, and XIRQ selector fields are mostly 2-bit values. Code that assumes dense field numbering or derives masks solely from adjacent shifts would be wrong.

The macros use `L`-suffixed hexadecimal constants. This is normal in these generated headers, but register helper code should keep unsigned-width behavior in mind when composing masks around bit 31, such as `0x80000000L`.

There is at least one generated spelling anomaly visible in the I2C fields: `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` appears without the second `Q` in `REQUEST`. Consumers must use the generated token exactly.

## Unresolved Cross-Chunk References

Previous lines are required for the full `DMCU_INTERRUPT_STATUS` register definition, including its comment header, all shift fields, and the first masks before DCPG domain 2 power-up. Earlier chunks may also define register address macros or preceding DMCU groups that explain how this status register is accessed.

Following lines are required to complete `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` and to cover `DISP_INTERRUPT_STATUS_CONTINUE23` and later display interrupt status groups. The continuation chain visible here explicitly points beyond the chunk through `DISP_INTERRUPT_STATUS_CONTINUE22__DISP_INTERRUPT_STATUS_CONTINUE23`.

The actual users of these macros are not visible in this header slice. Resolving which interrupts are enabled, cleared, or serviced requires cross-referencing AMDGPU/DC source files and companion generated address headers outside this chunk.


### chunk_e0f8920b7dc4_0003 lines 4773-7226

# Chunk Research: chunk_e0f8920b7dc4_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 4773-7226

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor definitions for bit positions and bit masks across display interrupt status/route registers, DMCUB/DMU control registers, MMHUBBUB and MCIF writeback registers, Azalia stream register accessors, and display performance-monitor blocks.

The range contains 2,158 `#define` entries and no C functions, structs, enums, inline code, or conditional compilation. The visible API is entirely textual: macros with names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## APIs And Exports

The chunk exports register-field constants for these major families:

- Display interrupt status continuation registers: `DISP_INTERRUPT_STATUS_CONTINUE23`, `DISP_INTERRUPT_STATUS_CONTINUE24`, and `DISP_INTERRUPT_STATUS_CONTINUE25`. These cover DCPG domain power events, DSC underflow/core/perfmon events, DMCUB mailbox/timer/general events, HPO perfmon events, MMHUBBUB warmup, and ABM ready/update interrupts.
- Interrupt destination routing registers: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST`.
- DMU/RBBMIF/DMCUB registers under address blocks `dce_dc_dmu_fgsec_dispdec`, `dce_dc_dmu_rbbmif_dispdec`, and `dce_dc_dmu_dmcub_dispdec`. These include timeout/status/disable/flag fields, DMCUB region offsets and top addresses, code-window base/top/offset fields, interrupt enable/ack/status/type fields, external interrupt metadata, fault address registers, security/memory control, inbox/outbox mailbox pointers, timer registers, scratch registers, GPINT data registers, memory power control, and processor id.
- MMHUBBUB writeback and VGA registers under `dce_dc_mmhubbub_mcif_wb0_dispdec`, `dce_dc_mmhubbub_mmhubbub_dispdec`, and `dce_dc_mmhubbub_vgaif_dispdec`. These cover MCIF writeback buffer manager control/status, four buffer status/address/resolution groups, luma/chroma sizing, arbitration/QoS, clock gating, self-refresh, p-state/watermark handling, warmup control/addressing, memory power, soft reset, client unit ids, VGA split/control, and MCIF outstanding counters.
- Performance-monitor registers: `DC_PERFMON3_*` for the MMHUBBUB perfmon block and the start of `DC_PERFMON4_*` for the HDA/Azalia perfmon block. The fields expose event selection, counted-value selection, counter state, perfmon run/control status, interrupt status/ack bits, high/low counter values, and read selectors.
- HDA Azalia stream indexed accessors: `AZF0STREAM0_AZALIA_STREAM_INDEX`/`DATA` through `AZF0STREAM7_AZALIA_STREAM_INDEX`/`DATA`, plus `AZ_CLOCK_CNTL`.

## Control Flow

There is no runtime control flow in this slice. Including the header only expands C preprocessor symbols used by AMD display driver code when composing register writes, extracting register fields, routing interrupts, and decoding hardware status.

The generated ordering is still meaningful as hardware-map structure. It begins with the tail of a GPU timer bitfield family from the previous chunk, continues through a large interrupt status/destination section, then moves through explicit `addressBlock` comments for DMU, MMHUBBUB, HDA stream, and perfmon register blocks.

## State Model

The chunk models hardware register state as fixed bit layouts:

- Each field generally has a paired `__SHIFT` and `_MASK` macro. Single-bit fields use one-bit masks; packed multi-bit fields use contiguous masks such as 3-bit destination positions, byte-sized ids/counts, 13-bit width/height fields, 20-bit/21-bit timing fields, or full `0xFFFFFFFFL` data/address fields.
- Interrupt status and destination families encode display event state and routing policy. Bit 31 in `DISP_INTERRUPT_STATUS_CONTINUE23` and `CONTINUE24` points to the next continuation register, so consumers can traverse a chained interrupt status map.
- DMCUB state includes mailbox ring locations (`INBOX*`/`OUTBOX*` base, size, read pointer, write pointer), timer triggers/current values, GPINT data registers, scratch registers `0..15`, security reset/fault clear bits, and memory power/clock/reset controls.
- MCIF writeback state is arranged around four buffers. The repeated buffer groups expose active/locked/overflow/disable/mode/tag/current-line state, high/low Y and C addresses, luma/chroma sizes, and width/height resolution fields.
- MMHUBBUB state covers warmup, watermarks, memory power status/control, clock gating, soft reset, outstanding counters, VMID controls, and writeback/VGA client identifiers.
- Perfmon state is multi-counter. The `DC_PERFMON3` and `DC_PERFMON4` families include event selection, counter control, counter state selectors, run enable start/stop selectors, interrupt status/ack bits for counters 0 through 7, and split high/low value reads.

## Dependencies

This chunk depends only on the C preprocessor and on the surrounding generated AMD ASIC register headers. There are no includes or local type dependencies in this line range.

External driver consumers are expected to combine these field macros with companion register address macros from related DCN headers, commonly via AMD display register helper macros that take `REG`, `FIELD`, `MASK`, and `SHIFT` names. The naming contract is therefore the dependency surface: renaming or changing one macro can break compile-time references or silently corrupt register programming if a stale value still compiles.

The comments identify several hardware address blocks whose register addresses are not defined in this chunk. This file supplies bit layouts; consumers need address definitions elsewhere in the same ASIC register set to perform actual MMIO reads and writes.

## Risks

- The file is generated and highly repetitive. Manual edits to one instance, such as `OTG0_INTERRUPT_DEST` but not `OTG1_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, can create instance-specific behavior that is hard to notice in review.
- Register mask correctness is hardware-critical. A wrong shift or mask can acknowledge the wrong interrupt, route an interrupt to the wrong destination, clear a fault bit unintentionally, or program an invalid memory/QoS/power state.
- Several fields are status/ack/control pairs in adjacent bits or adjacent registers. Confusing status masks with ack masks in consumer code can leave interrupts uncleared or clear pending events unexpectedly.
- DMCUB mailbox and scratch registers use full-width masks. Consumers must apply the correct register semantics outside this header; the mask alone does not distinguish base addresses, sizes, pointers, commands, or arbitrary scratch data.
- MCIF writeback buffer groups are repeated for four buffers and include address, lock, overflow, new-content, and TMZ-related fields. Instance or buffer-number mixups can affect capture/writeback memory selection and security behavior.
- The chunk ends inside the `DC_PERFMON4_PERFCOUNTER_STATE` macro family, so any automated analysis that treats this report as a complete perfmon4 description would miss the trailing state fields and later `DC_PERFMON4_PERFMON_*` registers.

## Unresolved Cross-Chunk References

- Lines 4773-4776 are the tail of `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`; the corresponding register comment and earlier D1-D4 shift/mask definitions are in the previous chunk.
- This chunk starts at `DISP_INTERRUPT_STATUS_CONTINUE23`, so earlier display interrupt continuation registers and any root interrupt-status entry points are outside the range.
- Interrupt destination macros here require companion register-address macros from other generated headers or other chunks; this slice only supplies shift/mask definitions.
- The DMCUB region list omits region 3 in the simple `REGION*_OFFSET` sequence and instead defines `REGION3_CW0..CW7` code-window base/top/offset groups. The meaning and use of that address-window split must be resolved from DMCUB programming code or adjacent register-address headers.
- `DC_PERFMON3` is complete in this chunk, but `DC_PERFMON4` begins at line 7160 and line 7226 cuts off during `DC_PERFMON4_PERFCOUNTER_STATE`. The next chunk must complete `DC_PERFMON4_PERFCOUNTER_STATE` and the remaining `DC_PERFMON4_PERFMON_*` definitions.


### chunk_129e6cc634b5_0004 lines 7227-9868

# Chunk Research: chunk_129e6cc634b5_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 7227-9868

## Scope

This chunk is a generated DCN 3.0.1 register shift/mask header segment. It does not define functions, structs, or executable logic; it exports preprocessor constants that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for memory-mapped display, audio, hub, cursor, and performance-monitor registers. Consumers combine these definitions with register-address macros from companion `*_d.h` headers and register access helpers in AMD display/DMUB code.

## API Surface

The visible API is a flat macro namespace. Each register field normally has two exported constants:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: mask for preserving or extracting the field.

Major macro groups in this line range:

- `DC_PERFMON4_*`: tail of display performance monitor 4 definitions, including `PERFMON_STATE`, report count, counter-off interrupt enable/status/ack, counter value high/low, and read selection.
- `AZF0ENDPOINT0..7_*`: HDA/Azalia function 0 output endpoint indirect register index/data fields, each exposing endpoint register index and data masks.
- `AZALIA_*`: controller-level audio clock gating, DTO phase/module/control, SOCCLK wake, DMA snoop/isochronous mode, RIRB/CORB/BDL controls, cyclic-buffer sync, global capabilities, output/input payload capability, CRC controls/results, and audio memory power state controls.
- `AZALIA_F0_CODEC_*`, `CC_RCU_DC_AUDIO_*`, `REG_DC_AUDIO_*`: codec root parameters, channel count, resync FIFO, supported formats/rates/power states, function power/reset/response controls, port connectivity overrides, and GTC group offsets.
- `AZF0STREAM8..15_*`: stream indirect register index/data fields, including `AZALIA_STREAM_REG_WRITE_EN`.
- `AZF0INPUTENDPOINT0..6` and following input endpoint macros: input endpoint indirect register index/data fields begin in this chunk and continue across the range.
- `DCHUBBUB_*`: display hub/buffer arbitration, watermark, self-refresh, DRAM clock change, timeout, global timer, soft reset, clock control, latency/performance measurement, VM fault, host VM, and test debug fields.
- `SURFACE_CHECK0..3_*`: surface checker address low/high fields and in-use status bits.
- `VTG0..3_CONTROL`: vertical timing generator enable and initial counter fields.
- `FMON_CTRL` and `FMON_CTRL_1`: fabric/flow monitor controls, filters, UID filters, urgent thresholds, mode/state, and SOF selection.
- `DC_PERFMON5_*`: DCHUBBUB-scoped performance monitor definitions with the same broad counter-control/state/value pattern as other DC perfmon blocks.
- `DCN_VM_*`: VM context fault default address, protection fault controls, fault status, and fault address fields.
- `HUBP0_*`: first HUBP pipe surface configuration and request-side fields, including pixel format, rotation/mirroring/alpha-plane enable, address/tiling config, primary/secondary viewport start/dimensions, request-size config, blank/disable/timeout/underflow controls, clock gating/status, VMPG config, debug, and measurement window controls.
- `HUBPREQ0_*`: HUBP request-side surface pitch, VMID, primary/secondary surface and metadata addresses, TMZ/DCC surface control, flip control/status/interrupts, surface-in-use tracking, expansion mode, delivery/urgent timing parameters, cursor request settings, memory power control/status, and vblank/flip VM/PTE/meta timing.
- `HUBPRET0_*`: return-side DET/crossbar and memory-power controls, read-line controls, read-line interrupt/status fields.
- `CURSOR0_0_*`: pipe 0 cursor enable, mode, address, size, position, hot spot, stereo, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data fields.
- `DC_PERFMON6_*`: beginning of HUBP0 performance monitor definitions; this chunk ends in the middle of `DC_PERFMON6_PERFMON_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The control flow is indirect and occurs in consumers that:

1. Select a register address from a companion register-address header.
2. Use the matching `__SHIFT` and `_MASK` constants here to pack field values into a register word or extract status from a readback word.
3. Write or read the register through AMD display register helpers.

Field naming implies hardware sequencing requirements, but those sequences are not implemented here. Examples visible in the chunk include watermark change request/status fields, surface flip pending/interrupt fields, HUBP blank/disable/underflow clear fields, performance monitor start/stop selectors, memory power force/status fields, and VM fault clear/status fields.

## State Model

This header stores no software state. It describes hardware state surfaces:

- Performance monitor state: `PERFMON_STATE`, counter state selectors, counter active bits, counted value high/low fields, interrupt status/ack bits.
- Audio/Azalia state: endpoint and stream indirect windows, DTO configuration, DMA cacheability/isochronous policy, CRC complete/result registers, codec function power state, reset, and memory power state.
- DCHUBBUB global state: arbitration watermarks, self-refresh and DRAM clock change thresholds, timeout status/interrupts, soft reset, clock gating, global timer, host VM arbitration, and VM fault status/address.
- HUBP/HUBPREQ/HUBPRET pipe 0 state: surface format, tiling, viewport geometry, request chunk sizing, VMID, surface/meta addresses, flip locks and pending status, in-use tracking, blank/disable/underflow status, clock gating status, read-line status, and memory power status.
- Cursor state: cursor image address, geometry, hot spot, stereo offset, memory power, and DMDATA payload/QoS/underflow status.

Many status/clear pairs are represented only as bit definitions. Whether a bit is read-only, write-one-to-clear, or latched must be determined from hardware docs or calling code; this chunk only gives bit layout.

## Dependencies

Visible dependencies are compile-time and naming-contract based:

- Companion DCN 3.0.1 register address definitions, likely `dcn_3_0_1_d.h`, provide the `mm...` register addresses that pair with these shift/mask macros.
- AMD display register helper macros/functions, such as register update/read helpers in `drivers/gpu/drm/amd/display`, consume these constants through register tables.
- DMUB DCN 3.0.1 code includes this header (`dmub_dcn301.c` references `dcn/dcn_3_0_1_sh_mask.h`), so this macro set is part of the DCN301 firmware-service register contract.
- Similar definitions exist in other DCN generation headers. Cross-generation reuse depends on exact field compatibility, not just similar names.

No external libraries or runtime symbols are declared in the chunk.

## Risks

- Bit layout correctness is critical. A single wrong mask or shift can cause incorrect MMIO writes, affecting display scanout, audio, power management, VM fault handling, or interrupt behavior.
- The macros are untyped. Callers can pass values wider than the mask unless helper macros sanitize them; overflow may clobber adjacent fields.
- Register names repeat by instance (`HUBP0`, later `HUBP1+`; `DC_PERFMON4/5/6`; stream/endpoint indices). Copy/paste or table-generation errors can silently wire one instance to another.
- Several fields have side effects by name: reset, clear, ack, request, interrupt enable/status, memory power force/disable, clock gating disable, flip locks, and VM fault controls. Incorrect use can hang display updates, mask real faults, or create power-state races.
- This chunk starts and ends mid-logical sections. `DC_PERFMON4` begins before the requested range, and `DC_PERFMON6` continues after it, so a merged report must avoid treating this chunk as a complete file-level API.
- Some masks use broad full-register fields (`0xFFFFFFFFL`) and high-bit fields (`0x80000000L`), so signedness and literal width assumptions in consumers matter on nonstandard compile contexts, even though the Linux kernel's C environment normally handles these constants as intended.

## Unresolved Cross-Chunk References

- The start of `DC_PERFMON4` is before line 7227; this chunk only contains the trailing perfmon control/value macros.
- `AZF0INPUTENDPOINT` definitions appear to continue through endpoint 7 and possibly beyond within or around this chunk; adjacent chunks should confirm complete endpoint coverage.
- DCHUBBUB arbitration definitions begin before the visible `DCHUBBUB_ARB_HOSTVM_CNTL` continuation and include watermark families A-D. The earlier part of the DCHUBBUB block is needed for a complete arbitration/watermark map.
- `DC_PERFMON6_PERFMON_CNTL` continues after line 9868, so the HUBP0 perfmon section is incomplete here.
- Repeated HUBP instance patterns continue after this range (`HUBP1`, `HUBP2`, and later instances are visible outside the chunk). Whole-file synthesis should compare instance parity and note any intentional per-instance differences.
- Register addresses, reset defaults, access permissions, and enumerated field meanings are not in this `*_sh_mask.h` chunk; they must be resolved from companion address headers, hardware documentation, or consumer code.


### chunk_8f1e9f7c2b7c_0005 lines 9869-12383

# Chunk Research: chunk_8f1e9f7c2b7c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 9869-12383

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It has no executable C functions; its API is the preprocessor metadata used by register-helper code:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts at the tail of the `DC_PERFMON6` block, then covers the DCN hub pipe register field contracts for pipe instances 1 and 2, and starts pipe instance 3. The visible address blocks are `dce_dc_dcbubp1_*`, `dce_dc_dcbubp2_*`, and the beginning of `dce_dc_dcbubp3_*`.

## APIs And Data Contracts

- `DC_PERFMON6`, `DC_PERFMON7`, and `DC_PERFMON8` macros expose performance monitor/counter controls. `DC_PERFMON6` is partial at the beginning of this chunk; `DC_PERFMON7` and `DC_PERFMON8` include counter event selection, counted value type, counter state for slots 0-7, perfmon run/clock/interrupt control, interrupt status/ack fields, and high/low counter value fields.
- `HUBP1`, `HUBP2`, and `HUBP3` core hub pipe macros describe surface configuration, address/tiling geometry, primary/secondary viewport starts and dimensions for luma and chroma, request-size setup, hub pipe blank/disable/underflow/status controls, clock control, VMPG/debug registers, and DCFCLK/DPPCLK measurement windows. `HUBP3` is complete for the core hubp block in this chunk.
- `HUBPREQ1`, `HUBPREQ2`, and the visible part of `HUBPREQ3` define request-side plane programming fields: pitch, VMID, primary/secondary surface addresses, meta-surface addresses, TMZ/DCC/stereo surface control, flip control/status/interrupt fields, in-use and earliest-in-use addresses, request expansion modes, TTU/QoS controls, DM data VM status, VM aperture and L1 TLB controls, destination timing, prefetch/vblank/flip/nominal delivery parameters, cursor delivery settings, and request memory power controls. `HUBPREQ3` stops at `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL`.
- `HUBPRET1` and `HUBPRET2` macros define return-side DET and read-line register fields: DET buffer base address, 3-to-2 packing disable, crossbar source selection, return memory power force/disable/status, read-line control and value registers, vblank/read-line interrupt mask/type/clear/status fields, and line/vblank status fields.
- `CURSOR0_1` and `CURSOR0_2` macros define per-hubp cursor and DM data fields: cursor enable/mode/magnify/pitch/lines-per-chunk, surface address, size, position, hot spot, stereo offset, destination offset, cursor memory power state, DM data address/control/QoS/status, and software DM data payload fields.

These constants are consumed by register tables rather than by direct calls. In DCN301 resource setup, `HUBP_REG_LIST_DCN30(id)` builds per-instance register addresses while `HUBP_MASK_SH_LIST_DCN30(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN30(_MASK)` populate `struct dcn_hubp2_shift` and `struct dcn_hubp2_mask`.

## Control Flow And Structure

There is no runtime control flow in this header. The meaningful structure is generated ordering by hardware block and pipe instance:

- Lines 9869-9923 finish visible `DC_PERFMON6` perfmon control/value macros from the preceding block.
- Lines 9928-10114 define `HUBP1` core surface, tiling, viewport, request-size, hubp control, clock/debug, and measurement fields.
- Lines 10115-10528 define `HUBPREQ1` request-side surface address, flip, VM, TTU/QoS, DLG/prefetch/vblank/flip/nominal timing, cursor-setting, and memory-power fields.
- Lines 10529-10635 define `HUBPRET1` return-side DET, memory-power, read-line, and interrupt fields.
- Lines 10636-10739 define `CURSOR0_1` cursor and DM data fields.
- Lines 10740-10873 define `DC_PERFMON7` for the pipe-1 perfmon block.
- Lines 10878-11064, 11065-11478, 11479-11585, and 11586-11689 repeat the same core/request/return/cursor schema for pipe instance 2.
- Lines 11690-11823 define `DC_PERFMON8` for the pipe-2 perfmon block.
- Lines 11828-12014 define `HUBP3` core fields, and lines 12015-12383 begin `HUBPREQ3`, ending inside request memory power control.

The repeated instance pattern is the main control-flow substitute. Common DCN 3.x hubp code can execute the same register operations for each pipe while selecting instance-specific offsets and identical field positions.

## State And Invariants

- Every visible field is represented by a shift and a mask pair. Masks are 32-bit literals with an `L` suffix; field width is inferred from the mask. Chunk boundaries split some pairs or groups outside this range, especially around `DC_PERFMON6` and `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL`.
- Hardware state is split across multiple logical surfaces: primary/secondary, luma/chroma, and surface/meta-surface addresses. Address registers use low/high parts and must be updated in the ordering expected by hubp code.
- `DCSURF_SURFACE_CONTROL` combines state for TMZ, DCC enable, DCC independent block fields, and stereo primary/secondary surfaces. Callers must keep these fields consistent with the programmed address type and tiling/DCC metadata.
- `DCSURF_FLIP_CONTROL` and `DCSURF_FLIP_CONTROL2` hold flip type, stereo sync mode, pending/update-lock status, GSL enable, and triple-buffer enable. These are stateful fields used by page-flip sequencing and debug state reads.
- `DCHUBP_CNTL` carries active hardware state such as blanking, disable, no-outstanding-request, VTG select, TTU mode, timeout status/clear/interrupt enable, underflow status/clear, and vready timing behavior.
- `HUBPREQ*_DCN_DMDATA_VM_CNTL`, `CURSOR0_*_DMDATA_*`, and VM aperture/TLB fields bind hubp requests to VM and DM data behavior. Status and clear bits are write/read hardware latches rather than plain storage.
- Timing/QoS state is represented by DLG, TTU, prefetch, vblank, flip, nominal, per-line delivery, ref-to-pixel frequency, and cursor delivery fields. Their numerical values are calculated elsewhere and only encoded here.
- Memory power control/status appears in hubpreq, hubpret, and cursor blocks. Force/disable fields and status fields should be treated as hardware state-machine controls, not independent software flags.

## Dependencies

- The matching DCN 3.0.1 offset header, `dcn_3_0_1_offset.h`, supplies register addresses. This chunk only supplies bit positions and masks.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` includes this header and constructs `hubp_regs`, `hubp_shift`, and `hubp_mask` using `HUBP_REG_LIST_DCN30(id)` and `HUBP_MASK_SH_LIST_DCN30(...)`; `dcn301_hubp_create()` passes those tables to `hubp3_construct()`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.h` defines the DCN30 hubp register-field lists that reference many of these generated names through `HUBP_SF(...)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c` is the principal runtime consumer for this family: it programs VM aperture registers, surface flips and addresses, tiling, DCC, DM data, deadline/setup registers, and reads back state using `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_READ`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` also includes `dcn_3_0_1_sh_mask.h` for DCN301 DMUB common register field masks/shifts, although the hubp fields in this chunk are primarily used by display core resource/hubp code.
- Semantic enums and calculated values are external: surface pixel formats, swizzle/tiling modes, rotation, DCC block sizes, VMID/TMZ policy, QoS/TTU/DLG calculations, and interrupt routing live in display core code or hardware definitions outside this generated header.

## Risks

- Generated ABI risk: these values are hardware bitfield contracts. A wrong shift or mask compiles cleanly but can corrupt adjacent register fields or program incorrect hardware behavior.
- Instance-copy risk: pipe instances 1, 2, and 3 are nearly identical. Generator or manual drift can be difficult to detect because names differ mainly by numeric instance.
- Chunk-boundary risk: the start omits earlier `DC_PERFMON6` context, and the end cuts off `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` before its masks and follow-on status/timing fields.
- Register sequencing risk: address programming depends on high-before-low ordering and on surface update lock/flip semantics implemented outside this header. The constants alone do not enforce safe sequencing.
- Status/ack/clear risk: underflow, timeout, flip interrupt, perf counter interrupt, DM data VM fault/underflow/late/done, and read-line interrupt fields have hardware latch semantics. Treating them as ordinary read/write bits can lose events or leave interrupts asserted.
- DCC/TMZ/meta-surface risk: fields for encrypted surfaces, DCC enable, and metadata addresses must match plane memory layout. Inconsistent values may cause display corruption, memory faults, or stale metadata use.
- Power-state risk: hubpreq, hubpret, and cursor memory power controls can affect request, DET, cursor ROB, and page-table/meta memory availability. Misprogramming force/disable bits can break fetches even when address and timing fields are correct.

## Unresolved Cross-Chunk References

- The full `DC_PERFMON6` block begins before line 9869; this chunk only sees the tail of `PERFMON_CNTL` and later `DC_PERFMON6` perfmon value/control fields.
- `HUBP0`, `HUBPREQ0`, `HUBPRET0`, and `CURSOR0_0` definitions used as template names in `HUBP_MASK_SH_LIST_DCN30(...)` are outside this chunk.
- `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` starts at line 12383 but its shift/mask definitions continue in the following chunk, along with `HUBPREQ3_HUBPREQ_MEM_PWR_STATUS`, later `HUBPREQ3` vblank/flip parameters, `HUBPRET3`, `CURSOR0_3`, and the next perfmon block.
- Register offsets, base index definitions, and address block base mappings live in `dcn_3_0_1_offset.h` and related IP offset headers, not in this shift/mask slice.
- Runtime behavior for programming and reading these fields is in DCN hubp/resource code. This chunk does not define ordering, enum meanings, reset defaults, or hardware side effects.


### chunk_52fe978c6859_0006 lines 12384-14898

# Chunk Research: chunk_52fe978c6859_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 12384-14898

## Scope

This chunk is a generated-style AMD DCN 3.0.1 register shift/mask header segment. It contains C preprocessor constants only: `...__SHIFT` bit-position macros and paired `..._MASK` bit-field masks for memory-mapped display registers. There are no functions, structs, enums, storage definitions, or executable statements in the range.

The range starts inside the tail of the `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` register field definitions, continues through HUBP request/return, cursor, HUBP perfmon, DPP top, CNVC, DSCL scaler, and the large `CM0` color-management block, then ends inside `DC_PERFMON10_PERFCOUNTER_STATE`.

## APIs And Data Defined

- The chunk defines 2,117 macros. Each visible API is a compile-time field descriptor used by register helper code to shift, mask, compose, and decode DCN register values.
- `HUBPREQ3` tail fields define request-side memory power force/disable/state fields for DPTE, MPTE, metadata, and PDE memories, plus vblank/flip timing parameters for VM/PTE/meta request groups.
- `HUBPRET3` fields cover return-side DET buffer control, 3-to-2 packing, component crossbar source selection, DET/DMROB/PIXCDC memory power controls and status, read-line windows, vblank/read-line interrupt masks/types/clears/status bits, line-value snapshots, and read-line status.
- `CURSOR0_3` fields define cursor enable/mode/TMZ/pitch/rotation bypass/lines-per-chunk/perfmon bits, cursor surface address high/low, size, position, hot spot, stereo control, destination offset, cursor memory power, DisplayPort metadata address/control/QoS/status, and software metadata data injection.
- `DC_PERFMON9` fields define HUBP-side performance counter control, counter control 2, per-counter state selectors, perfmon global control, perfmon clock/run-enable controls, counter-value interrupt/misc controls, and high/low counter value access.
- `DPP_TOP0` fields define DPP clock gating, DPP disable/status, gating delay, debug mux selection, soft reset bits for CNVC/DSCL/CM/DMUX blocks, CRC values and control, and host-read pipe selection.
- `CNVC_CFG0` fields define converter pixel format, alpha/expansion behavior, color-depth/denorm/clamp/format controls, FP bias/scale per channel, color-keyer enable/selection/alpha/R/G/B values, 2-bit alpha LUT entries, pre-dealpha, pre-CSC mode and A/B matrix coefficients, coefficient format, pre-degamma, and pre-realpha mode.
- `CNVC_CUR0` fields define cursor overlay control, enable/mode/expansion/premultiplied-alpha settings, cursor color entries, and FP scale/bias for cursor conversion.
- `DSCL0` fields define scaler coefficient RAM tap selection/data, mode and tap controls, two-tap hardcoded/sharp controls, manual replication, luma/chroma horizontal and vertical scale ratios and initial phases, bottom-field phases, black color, update pending, autocalibration, overscan, OTG blanking, recout/MPC dimensions, line-buffer format and partitioning, line-buffer/scaler/OBUF memory power controls and status, and OBUF behavior.
- `CM0` fields dominate the chunk. They define color-module bypass/update state, post-CSC mode and A/B matrices, gamut remap mode and A/B matrices, bias values, gamma-correction controls and LUT access, PWL RAMA/RAMB start/slope/base/end/offset/region descriptors, blender-gamma controls and PWL RAMA/RAMB descriptors, HDR multiplier coefficient, CM memory power controls/status, dealpha and coefficient format, shaper controls/offsets/scales/LUT access/write mask, shaper RAMA/RAMB descriptors, second-stage shaper/3DLUT memory power, 3DLUT mode/index/data/read-write controls/output normalization/output offsets, and CM test-debug index/data.
- `DC_PERFMON10` begins at the end of the chunk and defines DPP-side perf counter control and control-2 fields plus the first part of `PERFCOUNTER_STATE`.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow reaches these constants indirectly when AMDGPU DCN 3.0.1 display code programs display pipes, cursors, scaling, color conversion, gamma/shaper/3DLUT tables, memory power states, interrupts, CRCs, and performance counters through register helper macros.

The visible field families imply several hardware programming sequences, but those sequences are not encoded here. Examples include index/data/control flows for gamma, blender-gamma, shaper, 3DLUT, scaler coefficient RAM, debug registers, and metadata software data; update-pending/current fields for double-buffered color/scaler state; and interrupt clear/status flows for HUBPRET read-line/vblank and perfmon counter events.

## State And Data Effects

- This header segment allocates no runtime storage and mutates no state by itself.
- The macros are state-critical indirectly. A wrong shift or mask can corrupt adjacent bits in a register write, cause a readback field to be decoded incorrectly, or program a different hardware behavior than the caller intended.
- The file represents bit-level state for multiple DCN pipeline blocks: HUBP request/return power and timing state, cursor state, metadata state, perfmon state, DPP reset/CRC/host-read state, converter state, scaler state, and extensive color-management LUT/matrix/PWL state.
- Many fields have explicit paired desired/current or pending/status semantics, such as `CM_POST_CSC_MODE` versus `CM_POST_CSC_MODE_CURRENT`, `CM_GAMCOR_MODE` versus current bits, `SCL_COEF_RAM_SELECT` versus current/readback bits, `CM_UPDATE_PENDING`, and `SCL_UPDATE_PENDING`.
- LUT/index/data surfaces are stateful even though represented as plain masks. Correct consumers must coordinate index selection, data writes, color/channel masks, RAM selection, read selection, and enable bits according to hardware ordering.
- Memory power fields consistently expose force/disable controls and state readbacks for sub-block memories such as HUBPREQ request memories, HUBPRET DET/DMROB/PIXCDC, cursor, DSCL LUT/LB/OBUF, CM gamma/degamma/gamut/ROM memories, shaper, and HDR 3DLUT.

## Dependencies

- This chunk depends on the rest of `dcn_3_0_1_sh_mask.h` for complete field coverage, include guards, and adjacent register families.
- Register addresses are not defined here. Consumers need the matching DCN 3.0.1 offset header, typically `dcn_3_0_1_offset.h`, to pair these masks/shifts with MMIO offsets.
- Register helper macros and field-access patterns live outside the chunk in AMD display code, such as generated register lists, `REG_SET`/`REG_UPDATE`-style helpers, and block-specific register structs.
- Semantic constraints such as legal enum values, write-one-to-clear behavior, read-only status bits, double-buffer update timing, and required polling/ordering are not described in this generated mask file; they must come from hardware specs and consuming driver code.
- Functional consumers are spread across HUBP, cursor, DPP top, CNVC, DSCL, CM/color pipeline, perfmon, CRC, power-management, and debug paths in the AMDGPU DC display stack.

## Risks And Invariants

- The chunk starts after the `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` register comment and after some fields from that register may have already begun in the previous chunk. A merged per-file report must join the boundary before treating the register as complete.
- The chunk ends partway through `DC_PERFMON10_PERFCOUNTER_STATE`; later state masks and the rest of the `DC_PERFMON10` perfmon block continue after this range.
- Shift/mask pairs must remain numerically consistent. A mask width or position that does not match its shift can silently damage unrelated register fields during read-modify-write operations.
- Repeated matrix and PWL region families are highly regular. Manual edits risk breaking one channel, RAM bank, or region pair while leaving neighboring generated entries apparently valid.
- Several controls expose indirect RAM programming. Using the masks without the correct index/data/write-enable/read-select ordering can write the wrong LUT entry or read stale data.
- Status and clear fields share registers with enable/type/mask fields in interrupt/perfmon blocks. Consumers must avoid preserving or setting clear/ack bits accidentally during generic read-modify-write updates.
- `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and signed-C literal behavior can be sensitive to type promotion in nonstandard helper code, even though Linux register macros normally handle these constants as unsigned register values.

## Unresolved Cross-Chunk References

- The beginning of `HUBPREQ3_HUBPREQ_MEM_PWR_CTRL` is before line 12384.
- Earlier `HUBPREQ3` nominal, delivery, cursor, reference-frequency, and DRQ-limit fields are before this chunk and provide context for the visible vblank/flip timing tail.
- The remainder of `DC_PERFMON10_PERFCOUNTER_STATE` and subsequent `DC_PERFMON10` perfmon control/value fields are after line 14898.
- Equivalent instance blocks for other pipes, such as neighboring HUBPREQ/HUBPRET/CURSOR/DPP/CNVC/DSCL/CM instances, are outside this chunk and are needed to verify generated symmetry across all DCN pipes.
- The matching offset macros, register access tables, enum/value definitions, and runtime programming sequences are outside this source slice.


### chunk_4835ce144ad0_0007 lines 14899-17415

# Chunk Research: chunk_4835ce144ad0_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 14899-17415

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or local storage. The exported surface is the set of `#define` symbols named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, which downstream display driver code uses to compose and decode MMIO register values.

The chunk contains about 2,116 macro definitions. Major prefixes in this line range are `DC_PERFMON10`, `DPP_TOP1`, `CNVC_CFG1`, `CNVC_CUR1`, `DSCL1`, `CM1`, `DC_PERFMON11`, `DPP_TOP2`, and the beginning of `CNVC_CFG2`.

## APIs And Register Surfaces

The first visible lines continue `DC_PERFMON10_PERFCOUNTER_STATE` masks for counter state and state-select fields. The matching shifts and the first fields of this register are outside the chunk, so consumers must rely on the previous chunk for the complete `DC_PERFMON10_PERFCOUNTER_STATE` API.

`DC_PERFMON10` then defines performance monitor control and value registers:

- `PERFMON_CNTL` covers monitor state, report count, counter-off interrupt enable/status/ack, and counter-off boolean mode.
- `PERFMON_CNTL2` covers interrupt type, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose counter value, high/low readout, interrupt status bits, and per-counter ack bits.

`DPP_TOP1` defines DPP instance 1 top-level control:

- clock enable and gate-disable bits for DPP clock, DSCL clock, DISPCLK, and test clock selection.
- soft reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`.
- DPP CRC value and control fields, including CRC enable, continuous/one-shot state, source selection, stereo/interlace/pixel-format controls, cursor format selection, and CRC mask.
- host read rate control.

`CNVC_CFG1` defines color conversion and pre-processing for DPP pipe 1:

- surface pixel format and alpha plane enable.
- format expansion/conversion, alpha enable, bypass, clamp, update-pending, and channel crossbar fields.
- floating-point conversion bias/scale for RGB.
- color-keyer enable/mode, alpha/red/green/blue low/high ranges, 2-bit alpha LUT, pre-dealpha/pre-realpha, pre-degamma, coefficient format, and pre-CSC matrix coefficients for two banks (`PRE_CSC_*` and `PRE_CSC_B_*`).

`CNVC_CUR1` exposes cursor 0 controls for DPP pipe 1: enable, expansion, pixel inversion, ROM cursor, cursor mode, alpha modulation, update pending, two 24-bit cursor colors, and cursor FP scale/bias.

`DSCL1` defines scaler and line-buffer fields for pipe 1:

- coefficient RAM tap select/data, scaler mode, tap counts, 2-tap controls, manual replicate factors, horizontal/vertical scale ratios and init values for luma/chroma/bottom fields.
- black color, update pending, autocal mode/pipe selection, overscan, OTG blanking, recout start/size, MPC size.
- line-buffer data format and memory partitioning/counters.
- DSCL LUT/LB memory power force/disable/mode/status fields and OBUF control/memory power fields.

`CM1` is the largest surface in this chunk. It defines color-management registers for pipe 1:

- bypass/update pending, post-CSC mode and matrix banks, gamut remap mode and matrix banks, bias, coefficient formats, HDR multiplier, dealpha.
- gamma correction (`GAMCOR`) control, LUT index/data/control, start/end/offset settings, and region maps for RAM A and RAM B.
- blend gamma (`BLNDGAM`) control, LUT index/data/control, start/end/offset settings, and region maps for RAM A and RAM B.
- shaper control, offsets/scales, LUT index/data/write selection, RAM A/B start/end settings, and RAM A/B region maps.
- memory power control/status for gamma, blend gamma, shaper LUT, and 3D LUT RAM groups.
- 3D LUT mode, index, data, 30-bit data, read/write control, normalization factor, output offsets, and test debug index/data.

`DC_PERFMON11` repeats the performance monitor macro API for DPP pipe 1's DC performance monitor address block, including counter selection/mode/window/limit controls, high-bit limit, state selectors, monitor control, interrupt state/ack, and counter value readout.

`DPP_TOP2` begins DPP pipe 2 and mirrors the pipe 1 top-level control, soft reset, CRC, and host read fields.

`CNVC_CFG2` begins pipe 2 color-conversion configuration and mirrors the visible `CNVC_CFG1` surface through `PRE_REALPHA_EN`. The line range ends before the final visible `CNVC_CFG2_PRE_REALPHA__PRE_REALPHA_ABLND_EN_MASK` line, so this register is incomplete inside the requested chunk.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is include-time macro availability: C translation units include this header, then register helper macros or hand-written bitfield operations pair each `__SHIFT` and `_MASK` constant to set or extract hardware fields.

The file order is hardware-block order. Within each address block, each register comment is followed by all shift constants and then all mask constants. Repeated blocks use numeric suffixes (`1`, `2`, `10`, `11`) to distinguish DPP instances and perfmon instances.

## State

This chunk defines static register layout metadata, not mutable software state. The represented hardware state includes:

- performance counter control, interrupt, state, and value readout state for `DC_PERFMON10` and `DC_PERFMON11`.
- DPP clock gating, soft reset, CRC, and host-read configuration for pipes 1 and 2.
- CNVC pixel format, alpha, pre-CSC, color-keying, degamma, dealpha, and realpha configuration for pipes 1 and 2.
- scaler geometry, filtering, line-buffer, overscan, and memory power state for `DSCL1`.
- color-management matrices, LUTs, RAM bank selectors, power state, 3D LUT state, and debug selectors for `CM1`.

Several fields are status or pending bits (`*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_MEM_PWR_STATUS`, perf counter interrupt status). These are still only bit definitions here; their synchronization semantics depend on the driver code that reads or writes the corresponding registers.

## Dependencies

This header depends on the matching register-address header and on downstream AMD display driver register access helpers. The shift/mask macros are meaningful only when paired with the corresponding register offsets from related `dcn_3_0_1` ASIC headers.

The numeric values also depend on AMD's generated DCN 3.0.1 hardware specification. The repeated pipe suffixes imply cross-file coupling with register list macros, resource tables, and code that assumes each DPP/CNVC/DSCL/CM instance has a consistent per-pipe layout.

## Risks

- A bad mask or shift silently corrupts MMIO programming. There is no type checking because the public API is raw preprocessor constants.
- The chunk starts mid-register for `DC_PERFMON10_PERFCOUNTER_STATE`; validating this register requires the previous chunk.
- The chunk ends mid-register for `CNVC_CFG2_PRE_REALPHA`; the `PRE_REALPHA_ABLND_EN_MASK` line is outside the requested range at line 17416.
- Many pipe 1 and pipe 2 definitions are intended to mirror each other. Any generated mismatch may only surface as display corruption, CRC mismatch, color pipeline errors, or power-management faults on a specific pipe.
- Large groups of repetitive LUT region definitions are prone to off-by-one errors in generated names, offsets, or masks. Consumers may program 34-region PWL tables, so an error in a single region macro can affect gamma, blend gamma, or shaper table programming.
- Memory power force/disable/status bits are hardware-sensitive. Incorrect use of these constants in runtime code could disable LUT/LB/OBUF/3D LUT memories while active.

## Unresolved Cross-Chunk References

- Previous chunk: complete `DC_PERFMON10_PERFCOUNTER_STATE` shifts and masks before line 14899 are needed to document the full perfcounter state register.
- Previous file sections: include guards, file provenance, address macros, and earlier DPP/perfmon instances are outside this chunk.
- Next chunk: `CNVC_CFG2_PRE_REALPHA__PRE_REALPHA_ABLND_EN_MASK`, `CNVC_CUR2`, `DSCL2`, `CM2`, and later pipe 2 surfaces continue after line 17415.
- Downstream driver usage is not visible here. The actual call sites that combine these masks with register writes, polling loops, interrupts, or LUT programming are in other AMD DCN source files.


### chunk_21590dbaf5bf_0008 lines 17416-19939

# Chunk Research: chunk_21590dbaf5bf_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`

Line range: 17416-19939

## Scope

This chunk is part of the generated DCN 3.0.1 register shift/mask header for AMD display hardware. It contains preprocessor constants only: each register field is exported as a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, structs, inline helpers, or runtime branches in this range.

The chunk begins in the tail of the DPP2 `CNVC_CFG2_PRE_REALPHA` definitions, covers several complete DPP2 address blocks, then starts the corresponding DPP3 blocks and ends partway through `CM3` post-CSC B-matrix definitions. The surrounding header guard and licensing are outside this range.

## Exported API Surface

The public API is the macro namespace consumed by DCN301 display code and generic DPP helpers:

- `CNVC_CUR2_*` and `CNVC_CUR3_*`: cursor enable, expansion, pixel inversion, ROM enable, cursor mode, pixel alpha modulation, update-pending status, cursor color entries, and floating-point cursor scale/bias fields.
- `DSCL2_*` and `DSCL3_*`: display scaler fields for coefficient RAM tap selection/data, scaler mode, tap counts, boundary and 2-tap control, manual replication, horizontal/vertical scale ratios and init phases, black color, update/autocal state, overscan, OTG blanking windows, recout/MPC size, line-buffer format/memory partitioning, vertical counters, DSCL memory power state/control, OBUF control, and OBUF memory power state/control.
- `CM2_*`: a large color-management field set for post-CSC, gamut remap, bias, gamma correction, blend gamma, shaper LUT, 3D LUT, memory power, dealpha, coefficient format, HDR multiplier, and test/debug registers.
- `DC_PERFMON12_*`: DPP2 display performance monitor counter control, counter state, monitor control, current value/misc, and low/high counter value fields.
- `DPP_TOP3_*`: DPP3 top-level control, soft reset, CRC values/control, and host read control fields.
- `CNVC_CFG3_*`: DPP3 converter configuration for surface pixel format, format control, floating-point conversion bias/scale, color keyer ranges, alpha 2-bit LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, and pre-realpha.
- `CM3_*`: starts DPP3 color-management definitions with CM bypass/update-pending and post-CSC control/matrix fields. This chunk stops at `CM3_CM_POST_CSC_B_C13_C14`; the rest of the `CM3` block continues in a later chunk.

These macros are token-level constants. Consumers generally use higher-level macro lists such as `DPP_REG_LIST_SH_MASK_DCN30(__SHIFT)` and `DPP_REG_LIST_SH_MASK_DCN30(_MASK)` from `display/dc/dpp/dcn30/dcn30_dpp.h`, instantiated in `display/dc/resource/dcn301/dcn301_resource.c` as `tf_shift` and `tf_mask`.

## Control Flow

There is no executable control flow in this chunk. Build-time control flow is limited to C preprocessor substitution:

1. Register list macros in DPP/resource code name a register and field.
2. Token-pasting helper macros expand those names into `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK`.
3. The constants from this header populate shift/mask structs used by runtime register programming code.

Runtime sequencing, such as scaler programming, color LUT programming, cursor update, memory power control, and perf counter setup, is implemented in display driver source files outside this generated header.

## State Model

The chunk models hardware register state as bitfield metadata:

- For each field, `__SHIFT` gives the bit offset and `_MASK` gives the bit mask within a hardware register.
- Many fields are explicit state or latch indicators, including `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `*_SELECT_CURRENT`, memory `*_PWR_STATE`, perf counter state selectors, and active/interrupt bits.
- Memory power definitions are split by function: CM GAMCOR/BLNDGAM/HDR3DLUT/SHAPER, DSCL LUT/LB groups, and DSCL OBUF.
- DPP2 and DPP3 definitions are mostly repeated per hardware instance. The shared DPP mask structs usually use instance-0 field names, while this file provides instance-specific macro symbols for all instances.

Because this is a generated hardware contract, the constants are effectively immutable ABI-like data for the DCN 3.0.1 register layout.

## Dependencies and Consumers

Direct dependencies are minimal: this header only needs the C preprocessor and its own include guard. It does not include other headers in this range.

Important consumers visible in the repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`, which includes `dcn/dcn_3_0_1_sh_mask.h` and uses the mask/shift macro lists to initialize DCN301 resource structures.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`, which includes the same header for DMUB common register field masks/shifts.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h`, which defines the DPP register and mask-list macros for CNVC, DSCL, CM, and DPP_TOP fields that correspond to many names in this chunk.
- Matching address macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; the mask/shift constants here are only meaningful when paired with those register offsets.

## Risks

- Manual edits are high risk. A single wrong mask or shift silently corrupts hardware register programming for scaling, cursor composition, color conversion, gamma/LUT programming, clock gating, reset, CRC, or performance monitoring.
- The chunk boundaries split logical blocks. Line 17416 starts after the `CNVC_CFG2_PRE_REALPHA` block has already begun, and line 19939 ends before the full `CM3` color-management block is complete.
- Register names are instance-specific, but some consumers use shared instance-0 token names for field layouts. Any generated mismatch between instances could break token-pasted macro expansion or cause incorrect assumptions that all instances share identical bit layouts.
- Repeated LUT region definitions are large and patterned; off-by-one errors in region-pair names or region field masks would be difficult to detect by ordinary compilation if the macro name still exists.
- Several state/control fields are adjacent high-bit masks, such as perf counter control and format crossbar fields. Incorrect masks could clobber unrelated fields in read-modify-write sequences.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier `CNVC_CFG2` converter configuration definitions and the start of `CNVC_CFG2_PRE_REALPHA`; this chunk only includes its final mask line before switching to `CNVC_CUR2`.
- DPP0/DPP1 equivalents for the same CNVC/DSCL/CM macro families are outside this chunk and are needed to compare instance layout consistency.
- The `CM3` block continues after line 19939 with the rest of post-CSC B-matrix, gamut remap, gamma, LUT, shaper, 3D LUT, memory power, and debug fields.
- Runtime behavior for the fields is unresolved here and must be read from DPP implementation files, especially DCN30 DPP/scaler/color-management code and DCN301 resource initialization.
- Semantic meanings of enumerated field values, such as scaler modes, color matrix modes, LUT config modes, memory power states, and perf counter selectors, are not defined in this header; they must come from hardware documentation or driver-side enums/helpers.


### chunk_ba6f2c93eb93_0009 lines 19940-22471

# Chunk Research: chunk_ba6f2c93eb93_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 19940-22471

## Scope

This chunk is generated AMD DCN 3.0.1 register shift/mask metadata. It contains no functions, data objects, or executable control flow. Its effective API is the C preprocessor namespace of `#define` constants used by AMDGPU DC display code to pack, unpack, program, and poll hardware register fields.

The line range starts in the middle of the `CM3` color-management register block and ends in the middle of the `DPG3_DPG_OFFSET_SEGMENT` register group. Within the requested range there are 2,116 `#define` lines covering 362 visible register groups.

## APIs

- `CM3` color-management masks and shifts dominate the first part of the chunk. The visible groups cover the tail of post-CSC bank B matrix coefficients, gamut-remap control and A/B coefficient banks, output bias values, gamma correction (`GAMCOR`) LUT controls, blend-gamma (`BLNDGAM`) LUT controls, HDR multiplier, memory power control/status, de-alpha, coefficient format, shaper controls/LUTs, 3D LUT controls/data, output normalization/offsets, and test/debug index/data.
- `CM3_CM_GAMCOR_*`, `CM3_CM_BLNDGAM_*`, and `CM3_CM_SHAPER_*` define paired `RAMA`/`RAMB` bank fields. They expose start, slope, base, end, offset, and repeated region descriptor fields for regions `0_1` through `32_33`, with repeated blue/green/red channel variants where applicable.
- The `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` address block exposes `DC_PERFMON13_*` masks and shifts for one display performance monitor instance. It includes performance counter control, secondary control, per-counter state selector bits, perfmon global control, interrupt/status/ack fields, current-value high/low fields, and selectable high/low readback registers.
- The `dce_dc_opp_fmt0/1/2/3_dispdec` address blocks expose formatter instance metadata for pipes 0 through 3. Each instance has the same field layout for component clamps, dynamic expansion, formatter control, bit-depth/truncation/dithering controls, random seeds and channel offsets, clamp color format, side-by-side stereo width, 4:2:0 memory power controls, and 4:2:2 edge control.
- The `dce_dc_opp_dpg0/1/2/3_dispdec` address blocks expose display pattern generator fields. Instances 0 through 2 are complete in this chunk and include control, ramp, dimensions, RGB/YCbCr color registers, offset/segment, and double-buffer status. Instance 3 is partial: it includes control through the two `DPG_OFFSET_SEGMENT` shift definitions, while the masks and status fields continue after the requested range.
- The `dce_dc_opp_oppbuf0/1/2_dispdec` address blocks expose OPP buffer active width, segmentation, overlap, pixel repetition, double-buffer pending, 3D vertical active-space/dummy data, and padded-pixel count fields.
- The `dce_dc_opp_opp_pipe0/1/2_dispdec` address blocks expose OPP pipe clock enable/on and digital-bypass fields.
- The `dce_dc_opp_opp_pipe_crc0/1/2_dispdec` address blocks expose pipe CRC control, mask, and result fields for A/R/G/B/C channels, including one-shot pending, continuous enable, stereo/interlace modes, pixel selection, and source selection.

## Control Flow

There is no runtime branch or call flow in this chunk. The only ordering is preprocessor ordering:

1. Continue the `CM3` color-management block from post-CSC bank B coefficient fields.
2. Define `CM3` gamut-remap, bias, gamma correction, blend gamma, shaper, 3D LUT, memory power, and debug field constants.
3. Switch to the `DC_PERFMON13` address block and define performance monitor field constants.
4. Emit repeated OPP pipe-instance blocks for formatter, display pattern generator, OPP buffer, OPP pipe control, and pipe CRC instances 0, 1, and 2.
5. Begin the same formatter and display pattern generator sequence for instance 3, ending mid-register at `DPG3_DPG_OFFSET_SEGMENT`.

Consumers provide actual control flow by selecting registers from companion offset headers, combining these shift/mask constants with field values, and issuing hardware register reads or writes through AMDGPU DC register helper macros.

## State And Data Effects

- This header does not allocate state or mutate memory by itself.
- The constants encode hardware state layout: each `__SHIFT` identifies the bit position for a named field and each `__MASK` identifies the field width and location inside a 32-bit register.
- Many fields are writable programming state, including color matrices, gamut-remap modes, LUT indices/data, LUT bank selection, formatter pixel encoding/dithering/clamping controls, DPG pattern parameters, OPP buffer segmentation, and pipe CRC enable/mode fields.
- Several fields are readback or status state, including `*_CURRENT` mode fields, memory power status fields, double-buffer pending bits, pipe CRC result fields, performance counter state/active/status fields, and perfmon current-value/readback fields.
- LUT-related fields imply indexed or banked programming protocols: host code must program index/control registers, write data, select RAM A/B banks, and handle current/pending status outside this header.

## Dependencies

- Depends on inclusion by C sources or generated register tables that need DCN 3.0.1 field masks. This chunk is useful only together with companion register offset/base headers, especially the matching `dcn_3_0_1_offset.h`-style definitions for actual register addresses.
- Depends on AMDGPU/DC helper macros that conventionally consume `REG_FIELD`, `REG_SET`, `REG_UPDATE`, or equivalent shift/mask naming patterns. Those helpers are outside this line range.
- The `CM3`, `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPEn`, `OPP_PIPE_CRCn`, and `DC_PERFMON13` prefixes must match hardware block instance naming in other generated headers and driver register lists.
- The constants depend on hardware documentation or generation scripts for DCN 3.0.1. There is no validation logic here to ensure masks and shifts match silicon behavior.

## Risks And Invariants

- This file is generated register metadata; manual edits are high risk because one wrong mask or shift silently corrupts hardware programming.
- The chunk starts inside a logical register family. The preceding `CM3_CM_POST_CSC_B_C11_C12` and `CM3_CM_POST_CSC_B_C13_C14` fields are outside the requested range, so any merged analysis must not treat the visible post-CSC bank B fields as a complete matrix.
- The chunk ends before `DPG3_DPG_OFFSET_SEGMENT` masks and `DPG3_DPG_STATUS` are included. Instance 3 should not be considered complete from this chunk alone.
- Repeated instance blocks must remain bit-compatible across `FMT0`-`FMT3`, `DPG0`-`DPG3`, `OPPBUF0`-`OPPBUF2`, `OPP_PIPE0`-`OPP_PIPE2`, and `OPP_PIPE_CRC0`-`OPP_PIPE_CRC2`. Divergence in a repeated block may indicate either a real hardware difference or a generation error.
- Field names ending in `_CURRENT`, `_STATUS`, `_PENDING`, `_ACTIVE`, `*_RESULT*`, or interrupt status/ack fields likely have read-only, write-one-to-clear, or timing-sensitive semantics in hardware. The header exposes bit positions only; access semantics must be checked in driver code or hardware documentation.
- Several masks use the high bit range of 32-bit registers, such as dither/FRC selectors and perfmon interrupt fields. Consumers must use unsigned 32-bit operations to avoid sign-extension mistakes.
- Banked LUT programming is sensitive to ordering and double buffering. `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, RAM A/B region descriptors, and current mode fields must be coordinated by driver logic outside this header.
- The `DC_PERFMON13` fields expose counter enable, restart, interrupt, off-mask, and selector controls; incorrect programming can affect diagnostics or produce misleading performance data, even though it should not alter display output directly.

## Unresolved Cross-Chunk References

- The full `CM3` address block declaration and earlier `CM3` register groups are in previous lines. This chunk starts at line 19940 after the first two post-CSC bank B coefficient-pair registers.
- The masks for `DPG3_DPG_OFFSET_SEGMENT`, `DPG3_DPG_STATUS`, and the following `OPPBUF3` address block are after line 22471.
- Actual register addresses, block base indices, and register-list structs are not present in this mask header slice.
- Driver code that consumes these macros is outside the chunk, so write ordering, locking, double-buffer update sequencing, LUT upload protocols, and status polling behavior remain cross-file references.
- Generation provenance is outside the chunk. If the project tracks generated-register sources, those scripts or source tables are needed to verify whether the repeated instance patterns are intentional.


### chunk_d748d2a0d34a_0010 lines 22472-24969

# Chunk Research: chunk_d748d2a0d34a_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 22472-24969

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It exports C preprocessor macros only; there are no functions, structs, inline helpers, branches, or runtime data definitions in this range. Each visible register field normally has paired `__SHIFT` and `_MASK` macros whose names encode hardware block, register, and field.

The chunk begins mid-register in the tail of the DPG3 block, starting with `DPG3_DPG_OFFSET_SEGMENT` masks and `DPG3_DPG_STATUS`, then covers OPP/OPPBUF/DSCRM/perfmon/ODM/OTG mask definitions. It ends mid-OTG2 register at `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT`; the paired mask and later OTG2 registers continue after this chunk.

## APIs And Exported Macros

Visible macro families:

- `DPG3_*`: tail of display pipe generator 3 segment offset/status fields, including `DPG_X_OFFSET`, `DPG_SEGMENT_WIDTH`, and `DPG_DOUBLE_BUFFER_PENDING`.
- `OPPBUF3_*`: output pixel processor buffer 3 control and 3D parameter fields such as active width, display segmentation, overlap pixels, pixel repetition, dummy RGB data, and padded segment pixels.
- `OPP_PIPE3_*`: OPP pipe 3 clock and digital-bypass fields.
- `OPP_PIPE_CRC3_*`: OPP pipe CRC 3 enable/control, mask, and result macros for ARGB/C components.
- `OPP_TOP_*` and `OPP_ABM_*`: top-level OPP clock-gating/test-clock/ABM clock-status fields and ABM BLPWM selection.
- `DSCRM0_*`, `DSCRM1_*`, `DSCRM2_*`: DSC remap/forwarding controls, OPP pipe source selection, double-buffer pending status, and forward-enable status.
- `DC_PERFMON14_*`: performance counter 14 control, state, perfmon control, interrupt/status/ack bits, and low/high counter-value access fields.
- `ODM0_*` through `ODM3_*`: OPTC input/ODM segment routing, DSC data format, bytes per pixel, segment/slice widths, input clock controls, memory selection, and spare register masks.
- `OTG0_*` and `OTG1_*`: complete visible timing-generator macro sets for horizontal/vertical timing, syncs, triggers, force-count, flow control, stereo/interlace, status counters, snapshots, interrupts, double-buffer/update locks, blank color, vertical interrupts, CRC windows/data, static-screen detection, 3D structure, global sync lock, GSL, vupdate keepout, DRR, DTO, request control, DSC start position, pipe update status, and spare register.
- `OTG2_*`: starts another timing-generator instance and reaches through interrupt control and `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` within this chunk.

These macros are the API surface for C code that uses generic register-field helpers, usually by passing a register field token that expands to a shift/mask pair. The naming convention is therefore part of the interface: consumers depend on exact prefixes, suffixes, hex values, and one-to-one shift/mask pairing.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is declarative:

1. Address-block comments group macros by hardware register block.
2. Register comments introduce the following field macros.
3. For each field, a `__SHIFT` macro gives the low bit position and a `_MASK` macro gives the bit mask.
4. Repeated hardware instances reuse the same field layout with different instance prefixes, especially `ODM0`-`ODM3` and `OTG0`-`OTG2`.

Runtime control flow is in downstream DRM/DC code that includes this header and performs register read/modify/write operations.

## State Model

The state represented here is hardware register state, not host memory state. Important state categories visible in this chunk include:

- Double-buffer and update state: `*_DOUBLE_BUFFER_PENDING`, `OTG*_OTG_UPDATE_PENDING`, update locks, update-instantly bits, DRR timing update pending bits, and pipe update pending bits.
- Clock/power gating state: `OPP_PIPE_CLOCK_EN`, `OPP_PIPE_CLOCK_ON`, OPP top ABM clock-on status, ODM input clock enable/on/gate-disable, and OTG clock control.
- Timing state: OTG horizontal/vertical totals, blank ranges, sync ranges, DRR min/max/mid totals, startup/update/ready parameters, DTO phase/modulo, and DSC start position.
- Interrupt/status state: underflow status/clear in ODM, V-total events, trigger events, snapshot/force-count/force-vsync interrupts, vertical interrupts, DRR interrupts, perf counter interrupts, and CRC status controls.
- Diagnostic/readback state: OPP/OTG CRC result/data fields, pixel data readback, frame/VF/HV counters, static-screen counters, and perfmon counter values.
- Routing/configuration state: DSC forwarding source selection, ODM segment source selection, OTG output mux, trigger source pipe selection, global sync/GSL selection, and manual flow-control selection.

Several macros expose write-one-style clear/ack fields by name (`*_ACK`, `*_CLEAR`, `*_INT_ACK`), but this header does not encode access semantics beyond bit positions and masks.

## Dependencies

This chunk depends on the wider generated-header contract in `dcn_3_0_1_sh_mask.h`:

- Include guards, generation metadata, register address macros, and other instance definitions are outside this range.
- Consumers need matching register-offset headers and access helpers elsewhere in the AMDGPU DCN stack; this chunk only supplies shift/mask constants.
- The field names must match companion register-list headers and driver tables that use macro-token concatenation.
- Repeated instance layouts imply dependency on hardware register symmetry across OPP/ODM/OTG instances. The chunk itself does not validate that symmetry.

There are no direct `#include` directives or C type dependencies in this range.

## Risks

- A single incorrect mask or shift can silently corrupt unrelated hardware fields during read/modify/write operations.
- Missing or mismatched shift/mask pairs are high risk because many AMD register helper macros assume both names exist for a field token. This chunk ends with `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` while the corresponding mask is outside the requested line range.
- Repeated instance blocks are mechanically similar; copy/generation errors can affect one pipe while leaving other pipes apparently correct.
- Several masks use high bits such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`; signedness assumptions around `long` constants can be compiler/architecture-sensitive if downstream code does not cast consistently.
- Status, ack, and clear fields are represented with the same macro style as normal configuration fields. Driver code must know the hardware access semantics from register documentation or higher-level tables.
- The chunk boundary starts after `DPG3_DPG_OFFSET_SEGMENT` shift definitions and ends before the full `OTG2_OTG_UPDATE_LOCK` and later OTG2 block, so local review alone cannot prove pair completeness.

## Unresolved Cross-Chunk References

- Lines before 22472 define the beginning of the DPG3 block, including the `DPG3_DPG_OFFSET_SEGMENT` shift macros for masks that appear at lines 22472-22473.
- The full file context before this chunk likely contains include guards and earlier pipe instances (`DPG0`-`DPG2`, earlier OPP/CRC/perfmon blocks) needed to understand naming regularity.
- Lines after 24969 contain `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK_MASK`, `OTG2_OTG_DOUBLE_BUFFER_CONTROL`, and the remainder of the OTG2 timing-generator block.
- Address and register offset definitions are not in this chunk; consumers must combine these masks with companion address headers to perform actual MMIO.
- Any validation of whether `OTG0`, `OTG1`, and `OTG2` layouts are intentionally identical requires adjacent chunks containing complete OTG2 and later OTG instances.


### chunk_2eb38b184612_0011 lines 24970-27407

# Chunk Research: chunk_2eb38b184612_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 24970-27407

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor constants only: `#define` symbols naming register fields and their bit positions (`__SHIFT`) or bit masks (`_MASK`). There are no C declarations, functions, structs, enums, or executable statements in the requested range.

The range starts inside the `OTG2_OTG_UPDATE_LOCK` register definition: line 24970 provides only `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK_MASK`; the matching shift macro is at line 24969, outside this chunk. It then finishes the `OTG2` timing generator group, contains the full `OTG3` timing generator address block, moves through OPTC misc and perfmon register fields, covers DIO I2C and DIO misc fields, defines HPD0 through HPD3 fields, and ends in the middle of `DC_PERFMON16_PERFCOUNTER_STATE`: line 27407 is the last visible shift macro before the remaining shift and mask macros continue at line 27408 and later.

Visible address-block comments in this chunk are:

- `dce_dc_optc_otg3_dispdec` starting at line 25465.
- `dce_dc_optc_optc_misc_dispdec` starting at line 26291.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec` starting at line 26400.
- `dce_dc_dio_dout_i2c_dispdec` starting at line 26538.
- `dce_dc_dio_dio_misc_dispdec` starting at line 26948.
- `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd3_dispdec` starting at lines 27172, 27220, 27268, and 27316.
- `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec` starting at line 27364.

## APIs And Data Defined

The chunk exports register-field macro names that are consumed by AMD display register helper macros such as `FD_MASK(reg, field)`, `FD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, and `REG_FIELD_SHIFT(reg, field)`. These helpers concatenate a register and field name into the exact macro symbols defined here.

The visible slice contains 2,438 source lines, including 2,157 `#define` lines. Of the defines, 1,082 are shift macros and 1,075 are mask macros. The main macro families visible here are:

- `OTG2_*`: the tail of timing-generator 2 fields, including update lock, double buffering, master enable, blank color, vertical interrupts, CRC windows/data/signature masks, static-screen detection, 3D structure control, global sync lock, global controls, dynamic refresh-rate timing status/control, DSC start position, pipe update status, and spare register fields.
- `OTG3_*`: a complete timing-generator 3 group, including horizontal/vertical totals, blank/sync timing, trigger A/B controls, force-count, flow control, stereo state/control, status/readback/snapshot fields, interrupts, update locking, double-buffer status, blank color, CRC controls/windows/data, global sync lock, global controls, DRR, DSC position, and pipe update status.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL*`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`: OPTC-level source select, clock, memory power, memory power state, and spare register fields.
- `DC_PERFMON15_*`: full visible perfmon 15 counter control, counter state, perfmon control, interrupt/status/ack, current-value, high, and low register field macros.
- `DC_I2C_*`: DIO I2C control, arbitration, interrupt, software status, DDC1-DDC4 hardware status, DDC1-DDC4 speed/setup, four transaction descriptors, data FIFO/index fields, EDID detect control, and read-request interrupt fields.
- `DIO_*` and `DIG_SOFT_RESET`: DIO scratch registers, DIO memory power status/control, DIO clock gating/test-clock fields, power-management bits, digital front-end/back-end resets for DIGA through DIGG, HDMI RX status timer, and generic interrupt message/clear fields.
- `HPD0_*` through `HPD3_*`: hot-plug detect status, control, RX interrupt ack/enables, HPD timers, fast train delay/enable, and toggle filter delay fields for four HPD instances.
- `DC_PERFMON16_*`: the beginning of perfmon 16, including counter control, counter control 2, and the first half of counter-state shift fields.

## Control Flow

There is no direct control flow in this range. Runtime behavior is created when other AMD display code uses these macros to read, update, or test hardware registers.

The typical indirect flow is:

1. A DCN 3.0.1 source file includes `dcn_3_0_1_offset.h` for register addresses and this header for field layout.
2. Register helper macros concatenate symbolic register and field names into the shift/mask macros from this file.
3. Driver code builds read-modify-write values or extracts hardware status by applying the masks and shifts to MMIO register values.
4. Hardware-side state changes as a result: OTG timings and update locks control display timing behavior, I2C fields drive DDC/EDID transactions, HPD fields acknowledge or enable hotplug interrupts, and perfmon fields configure/display performance counter state.

Two direct include sites are visible outside this chunk: `display/dc/resource/dcn301/dcn301_resource.c` and `display/dmub/src/dmub_dcn301.c`. The DMUB path also uses `FD_MASK` and `FD_SHIFT` from `dmub_reg.h` to build field tables from these macro names.

## State And Data Effects

The chunk itself has no storage and mutates no state. Its values define the bit contract for hardware register access elsewhere.

Important state represented by the fields includes:

- OTG update state: lock bits, pending double-buffer updates, instantaneous update selection, vertical update/startup/ready parameters, GSL sync state, global control lock/state bits, and DRR timing interrupt/status bits.
- Display integrity/readback state: CRC control modes, CRC windows, CRC result fields, static-screen events, pixel readback, status-position, frame/vf/hv counts, snapshot fields, stereo state, and vertical interrupt controls.
- DIO I2C transaction state: software ownership/arbitration, queued-go suppression, abort bits, SW and DDC completion interrupts/acks/masks, SW error status, DDC hardware request/urgent/done state, EDID detection, transaction counts, data index, and read-request interrupts.
- DIO/HPD link-management state: DIO scratch values, light-sleep force/disable bits, clock gating, soft reset bits for DIG instances, HDMI RX status timer configuration, generic interrupt message/clear, HPD sense status, HPD interrupt polarity/enables/acks, connection/RX timers, fast-training delays, and HPD debounce delays.
- Perfmon state: counter event selection, counted value type, run/stop control, interrupt enables/status/acks, counter value read selectors, and current-value register fields for perfmon 15 and the first visible part of perfmon 16.

Because these are preprocessor constants, a wrong value does not fail locally; it changes the machine code generated in any consumer that uses the affected register field.

## Dependencies

- Register address definitions for the same symbolic register names are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`.
- SoC base offsets come from adjacent platform headers such as `vangogh_ip_offset.h` in the visible DCN301 include sites.
- Field access depends on token-concatenating helper macros, including `FD_SHIFT`/`FD_MASK` in `display/dmub/src/dmub_reg.h` and the broader AMDGPU `REG_FIELD_SHIFT`/`REG_FIELD_MASK` pattern.
- The register groups are mirrored across related generated headers for other DCN ASIC versions, so consumers often rely on common register-list macros while swapping the included offset and sh/mask header.
- Hardware semantics are external to this header: the chunk supplies bit positions and masks, not the ordering requirements, polling rules, or interrupt-clear protocols for the registers.

## Risks And Invariants

- The requested range is not a syntactically complete logical unit. It starts after the `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` macro and ends before the rest of `DC_PERFMON16_PERFCOUNTER_STATE`, so cross-chunk merging must preserve adjacent macros.
- Shift and mask macros are coupled by exact naming. A typo in either the register prefix or field suffix breaks token-concatenation users at compile time, while a wrong numeric value can compile but touch the wrong hardware bits.
- Many fields are repeated across indexed instances (`OTG2`/`OTG3`, `HPD0`-`HPD3`, `DDC1`-`DDC4`, DIGA-DIGG, ODM_MEM0-11). Instance numbering and bit spacing are part of the ABI with generated register lists; reordering or normalizing names would break consumers.
- Several fields use high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Tools must preserve the literal values and suffixes to avoid signedness or width surprises in C expressions.
- Fields named with a trailing `MASK` inside the hardware name produce macro names like `*_MASK_MASK`; this is intentional in the generated convention and should not be deduplicated.
- Interrupt and ack fields are especially sensitive: HPD, I2C, vertical interrupt, perfmon, and DRR status/clear/ack masks often have write-one-to-clear or enable semantics defined by hardware. The header does not encode those semantics, so consumers must apply the right access pattern.
- Generated-header edits are high risk unless regenerated from the same ASIC register source and validated against matching offset headers and hardware documentation.

## Unresolved Cross-Chunk References

- The first visible line depends on line 24969 for the missing `OTG2_OTG_UPDATE_LOCK__OTG_UPDATE_LOCK__SHIFT` macro.
- The earlier `OTG2` address-block start and the first part of the `OTG2` register family are outside this range.
- `DC_PERFMON16_PERFCOUNTER_STATE` continues after line 27407 with additional counter-state shifts and all corresponding masks.
- The offset macros for every register in this range are in `dcn_3_0_1_offset.h`, outside this chunk.
- The code that decides when to program OTG, I2C, HPD, DIO, and perfmon registers is outside this header, mainly under AMD display DC, DCE/DCN, DIO, IRQ, DMUB, and resource modules.
- Hardware behavior for each bit field, including legal values for multi-bit fields and required sequencing around locks, resets, interrupts, and power gating, is not visible in this chunk.


### chunk_de0bdb8bdb67_0012 lines 27408-29769

# Chunk Research: chunk_de0bdb8bdb67_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 27408-29769

## Scope And Role

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains preprocessor constants only: no functions, types, storage definitions, include directives, conditional compilation, or executable control flow are introduced in this range.

The visible API surface is a set of `#define` symbols named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and bit masks for MMIO register fields. They are consumed by AMDGPU/DC display register helper macros and code that composes, extracts, or updates register fields.

Within this range there are 2,176 `#define` entries, covering 1,084 `__SHIFT` constants, 1,092 `_MASK` constants, and 162 visible register names. The small mismatch is caused by chunk boundaries and generated field coverage rather than local logic.

## Register Groups

### DC_PERFMON16 tail

The range begins in the middle of `DC_PERFMON16_PERFCOUNTER_STATE`. Lines 27408-27431 complete the upper counter-state fields for counters 4-7 and include masks for counters 0-7. The corresponding shifts for counters 0-3 are immediately before this chunk.

Lines 27432-27500 define additional `DC_PERFMON16` performance monitor registers:

- `PERFMON_CNTL` exposes perfmon state, report count, count-off logic, count-off interrupt enable/status/ack.
- `PERFMON_CNTL2` exposes count-off interrupt type, perfmon clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC` exposes per-counter interrupt status and ack bits for counters 0-7 plus high bits of the current value.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose low/high readback fields and read selector bits.

These macros are state descriptors for performance counter programming. Code using them must preserve status/ack semantics and avoid assuming that all fields are writable.

### DP_AUX0 through DP_AUX3

Lines 27502-28853 define four repeated DisplayPort AUX controller address blocks:

- `dce_dc_dio_dp_aux0_dispdec`
- `dce_dc_dio_dp_aux1_dispdec`
- `dce_dc_dio_dp_aux2_dispdec`
- `dce_dc_dio_dp_aux3_dispdec`

Each block has the same visible register pattern with an instance prefix `DP_AUX0`, `DP_AUX1`, `DP_AUX2`, or `DP_AUX3`:

- `AUX_CONTROL`: enable/reset, reset-done, link-service read, update disable, HPD disconnect behavior, mode-detect enable, HPD selection, impedance calibration request, test/deglitch/spare bits.
- `AUX_SW_CONTROL`: software transaction start, link-service read trigger, start delay, write-byte count.
- `AUX_ARB_CONTROL`: AUX register arbitration priority/status and ownership request/done bits for software and DMCU users. Some request and pending names intentionally alias the same bit position and mask.
- `AUX_INTERRUPT_CONTROL`: software done, link-service done, GTC sync lock done, and GTC sync error interrupt/status/ack/mask bits.
- `AUX_SW_STATUS` and `AUX_LS_STATUS`: transaction reply/status, timeout, HPD disconnect/receive-detect, byte count, done, sync phase, and invalid stop indicators.
- `AUX_SW_DATA` and `AUX_LS_DATA`: 32-bit data payload registers.
- `AUX_DPHY_*`: transmit reference, transmit control, receive control, and transmit/receive status fields.
- `AUX_GTC_SYNC_*`: global time-code sync control, error control, controller status, and sync status fields.
- `AUX_PHY_WAKE_CNTL`: AUX PHY wake control/status fields.

The repeated structure is important for generated per-instance register access tables. Any consumer should select the instance through the register address/header layer, then use the same field semantics for each AUX channel.

### VPG0

Lines 28854-29034 define `dce_dc_dio_dig0_vpg_vpg_dispdec` video packet generator fields:

- Generic packet access/data registers for direct packet payload access.
- `VPG_GSP_FRAME_UPDATE_CTRL` and `VPG_GSP_IMMEDIATE_UPDATE_CTRL`, each with enable, line reference, priority, send, pending, missed-deadline, any-line, per-slot line reference, and line-number fields for generic stream packets 0-14.
- Generic status, memory power state/force/disable, ISRC1/2 access/data, and MPEG info registers.

These fields describe packet scheduling state for secondary data packets. The send/pending/deadline fields imply hardware-managed state transitions, but this header only exposes the bit layout.

### AFMT0

Lines 29035-29196 define `dce_dc_dio_dig0_afmt_afmt_dispdec` audio formatter fields:

- VBI and audio packet controls.
- HDMI/audio infoframe fields, including speaker allocation, channel count, coding type, sample size/frequency, level shift, downmix inhibition, and checksum.
- IEC 60958 channel-status fields and valid/channel-number bits.
- Audio CRC control/result, ramp controls, AFMT status, audio packet control, infoframe update, audio source select, and AFMT memory power control.

These macros support HDMI/DP audio packet formatting and status handling. Fields with `ACK`, `STATUS`, `OVERFLOW`, or `CHG` names should be treated as hardware status/ack bits by the higher-level driver code.

### DME0

Lines 29197-29223 define `dce_dc_dio_dig0_dme_dme_dispdec` metadata engine fields:

- `DME_CONTROL`: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/taken-clear/disable.
- `DME_MEMORY_CONTROL`: memory power force, disable, state, and default low-power state.

This is a compact metadata-engine register block, probably used for dynamic metadata packet handling adjacent to the DIG0 path.

### DIG0, HDMI, AFMT bridge, and TMDS

Lines 29224-29769 define the beginning of `dce_dc_dio_dig0_dispdec`, covering front-end, HDMI, TMDS, and part of DIG back-end state:

- DIG front-end/control fields: source select, stereo sync select/gate, start, bypass select, input pixel select, Dolby Vision enable/missed metadata, symbol clock status, TMDS pixel encoding, and TMDS color format.
- DIG output CRC, clock pattern, test pattern, random pattern seed, and FIFO status fields.
- HDMI metadata, general control/status, audio packet control, ACR packet control, VBI packet control, infoframe controls, generic packet controls, generic packet line scheduling, generic packet pending bits, double-buffer control, audio clock regeneration values/status, and AFMT audio clock bridge control.
- DIG back-end and enable controls: dual link, swap, RB switch, front-end source select, mode, HPD select, DIG enable, and BE symbol clock status.
- TMDS controls: sync phase, control-char output enables, feedback, stereo sync select, sync character patterns, CTL bits, DC balancer control, sync DC-balance character values.
- The chunk ends at `DIG0_DIG_VERSION__DIG_TYPE__SHIFT` without the corresponding mask, which is on the next line outside the chunk.

The HDMI generic packet controls are the densest visible portion. They define enable, continue, line, send, pending, update, frame-id, and high-bit line fields for generic packets 0-14. Some packet-control registers pack multiple packet fields into one 32-bit register, so consumers must apply the correct mask/shift pair for the intended slot.

## Control Flow And State

There is no C control flow. The effective runtime flow is external:

1. Driver code includes this header, usually through ASIC register macro layers.
2. Register helper macros use the `__SHIFT` and `_MASK` constants to encode field values into 32-bit MMIO writes or decode fields from MMIO reads.
3. Hardware state is changed or observed through those writes/reads.

The state represented here is hardware state, not C process state. Visible state classes include:

- Enable/reset and done flags for AUX and DIG blocks.
- Interrupt status, mask, and ack bits for AUX, perfmon, and AFMT paths.
- Software/hardware arbitration ownership for AUX register access.
- Payload, byte-count, reply, timeout, and invalid-stop status for AUX transactions.
- Link-service and GTC synchronization status.
- Packet scheduling state for VPG and HDMI generic packets.
- Audio formatter status, CRC, ramp, IEC 60958, and memory-power state.
- Metadata engine double-buffer state.
- DIG/HDMI/TMDS output mode, formatting, CRC/test-pattern, FIFO, and back-end enable state.

## Dependencies

This chunk depends on the larger generated register-header ecosystem:

- Address constants for the same registers are expected in the companion `dcn_3_0_1_offset.h` or adjacent generated offset header.
- Higher-level AMDGPU DC register macros are expected to concatenate or reference these names when building field operations.
- Hardware semantics come from AMD DCN 3.0.1 register specifications; this header only records bit positions and masks.
- Repeated instance blocks (`DP_AUX0` through `DP_AUX3`) depend on matching per-instance register offsets elsewhere.
- The `DIG0`, `AFMT0`, `DME0`, and `VPG0` prefixes imply this is instance 0; later chunks likely define corresponding DIG/AFMT/DME/VPG instances.

No local include dependency, macro indirection, or conditional compilation is visible in this slice.

## Risks And Edge Cases

- The chunk starts mid-register: `DC_PERFMON16_PERFCOUNTER_STATE` shifts for counters 0-3 are outside the requested range, while masks for all counters are inside. A merged report must avoid treating this chunk as the complete register definition.
- The chunk ends mid-register: `DIG0_DIG_VERSION__DIG_TYPE__SHIFT` is present, but `DIG0_DIG_VERSION__DIG_TYPE_MASK` is on line 29770 outside the chunk.
- Several generated aliases intentionally share bit positions and masks, such as AUX software/DMCU use request and pending request fields. Deduplication tools must not collapse differently named macros without confirming semantic equivalence.
- Status, ack, mask, pending, taken, clear, and done fields have side-effect-sensitive hardware semantics. This header cannot say whether a bit is write-one-to-clear, read-only, or double-buffered; users must rely on the register programming guide or driver call sites.
- The source is generated and highly repetitive. Manual edits risk breaking naming consistency across instances or mismatching shift/mask pairs.
- All values use `L`-suffixed hexadecimal constants. Consumers assuming unsigned width should account for 32-bit fields such as `0x80000000L` and `0xFFFFFFFFL` on platforms where `long` width differs.

## Unresolved Cross-Chunk References

- Preceding chunk: completes context for `DC_PERFMON16_PERFCOUNTER_STATE`, especially the comment header and lower counter-state shifts at lines 27399-27407.
- Following chunk: completes `DIG0_DIG_VERSION`, defines `DIG0_DIG_LANE_ENABLE`, `DIG0_FORCE_DIG_DISABLE`, and then continues into the `dce_dc_dio_dp0_dispdec` DisplayPort block.
- Companion generated files are needed to connect these shift/mask constants to actual register addresses and to any enum-like field values.
- Driver source outside this header is needed to identify which fields are actively programmed, which are read-only diagnostics, and which have write-clear or double-buffer sequencing constraints.


### chunk_08c634c0a968_0013 lines 29770-32191

# Chunk Research: chunk_08c634c0a968_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 29770-32191

## Scope

This chunk is a generated AMD DCN 3.0.1 register field shift/mask header segment. It contains C preprocessor `#define` constants only; there are no functions, structs, enums, or executable statements. The visible range contributes 2,168 `#define` lines grouped under 236 register comments.

The range starts in the middle of the DIG0 display encoder block at the final visible mask for `DIG0_DIG_VERSION`, then completes `DIG0_DIG_LANE_ENABLE` and `DIG0_FORCE_DIG_DISABLE`. It then covers these address blocks:

- `dce_dc_dio_dp0_dispdec`: the full visible DP0 DisplayPort register-field family from `DP0_DP_LINK_CNTL` through `DP0_DP_GSP_EN_DB_STATUS`.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`: VPG1 generic packet access/data, generic-subpacket frame/immediate update controls, status, memory power, ISRC, and MPEG info registers.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`: AFMT1 VBI/audio/infoframe/IEC60958/ramp/CRC/status/memory-power field definitions.
- `dce_dc_dio_dig1_dme_dme_dispdec`: DME1 control and memory control fields.
- `dce_dc_dio_dig1_dispdec`: DIG1 frontend/backend, HDMI, AFMT bridge, CRC, test pattern, FIFO, metadata, generic packet, audio clock regeneration, TMDS, lane-enable, and force-disable fields.
- `dce_dc_dio_dp1_dispdec`: the beginning of the DP1 DisplayPort field family from `DP1_DP_LINK_CNTL` through the first half of `DP1_DP_GSP8_CNTL`.

The chunk ends mid-register: it includes `DP1_DP_GSP8_CNTL__DP_MSO_SEC_GSP8_ENABLE_MASK` but not the remaining masks for `DP1_DP_GSP8_CNTL`, which continue after line 32191.

## APIs And Data Defined

This header exposes macro names consumed by AMDGPU display code through register access helper tables/macros. Each register field generally has two constants:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset within a 32-bit MMIO register.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask for the same field.

The macros are compile-time constants, mostly hexadecimal literals with an `L` suffix for masks. They do not allocate storage and do not provide type-safe APIs.

Major field groups visible in this chunk include:

- DP0/DP1 link and stream control: link-training status, embedded-panel mode, pixel encoding/depth/combine, lane count, stream enable/status/deferred disable, timing M/N generation, VBID/MSA placement, interrupt status, and double-buffer controls.
- DP DPHY controls: FEC status/enables, scrambler and 8b/10b controls, training pattern symbols, PRBS settings, CRC controls/results, MST CRC controls/status, fast-training timing and lanes, bit/serial swap controls, and HBR2 pattern controls.
- DP secondary-data and metadata controls: SEC packet enable/update/send/immediate flags, audio timestamp/N/M readbacks, generic subpacket send controls `GSP0..GSP11`, line-number programming, PPS flags, metadata packet transmission, and GSP enable double-buffer status.
- Multi-stream and compression support: MSE rate/link timing, slot allocation table entries and statuses, MSO controls, DSC enable and bytes-per-pixel fields.
- HDMI/DIG1 support: HDMI mode/deep-color/packetization controls, generic packet transmit/update controls, audio sample packet controls, ACR packet N/CTS values and status, guard-band/control bits, TMDS control characters, TMDS DC balancer fields, DIG frontend/backend source/output/pixel-rate controls, CRC/test-pattern fields, FIFO status, and lane enables.
- VPG1/AFMT1/DME1 support: generic packet memory access, GSP update policy, audio/VBI packet enablement, IEC60958 channel-status bytes, audio CRC/ramp generation, MPEG/ISRC metadata, DME memory power state, and HDCP/control-message related DME bits.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior appears only when other driver code uses these macros to read, mask, shift, compose, or update MMIO register values.

The implied control patterns are typical AMD display register programming sequences:

1. Select a register from the paired offset/address header.
2. Use a `__SHIFT`/`_MASK` pair from this header to encode a field value or decode a hardware status bit.
3. Write control bits or poll status bits for link training, stream enable/disable, packet send completion, CRC validity, double-buffer update state, audio/metadata packet timing, MST slot allocation, DSC/MSO state, or HDMI/TMDS operation.

Because this file defines only field positions, all ordering requirements, waits, locks, and error handling are outside the requested range.

## State And Data Effects

The macros themselves have no state and cause no side effects. They affect driver state indirectly by defining the bit layout used for:

- Hardware control writes, such as enabling video streams, DPHY FEC/scrambling/PRBS/CRC, secondary-data packets, MSO/DSC, ALPM sleep/standby requests, HDMI packet paths, AFMT audio, TMDS lanes, and DME control paths.
- Hardware status reads, such as link-training completion/status, stream status, FIFO overflow, CRC result validity, send-pending/send-active/deadline-missed flags, DB pending/taken flags, SAT status, and lane/power memory state.
- Packet scheduling state, including line-number fields, immediate/frame-update controls, double-buffer disable/status fields, and send-in-idle/send-any-line policy fields.

Correct values are critical because most fields represent packed hardware register bits. A wrong mask or shift can write neighboring bits in the same register or decode a status value incorrectly.

## Dependencies

This chunk depends on the larger generated register-header scheme:

- Actual register addresses/offsets are not defined here; for this ASIC family they are paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`.
- Consumers are AMDGPU DC/display code that includes ASIC-specific `*_sh_mask.h` files and uses generated register access macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent local wrappers.
- The naming convention links fields in this file to register names in offset headers and to table initializers in DCN resource/register-list code. The visible `DP0_`, `DP1_`, `DIG1_`, `VPG1_`, `AFMT1_`, and `DME1_` prefixes imply instance-specific use by display pipe/link programming paths.
- Hardware semantics are external to this header and come from the DCN 3.0.1 display IP specification or the generator that produced the file.

No preprocessor conditionals are visible in this chunk, so all macros in the range are unconditionally available once the header is included.

## Risks And Invariants

- The chunk boundaries are not semantically independent. Line 29770 is the mask half of `DIG0_DIG_VERSION`, whose register comment and shift are before this range; line 32191 cuts off `DP1_DP_GSP8_CNTL` before its remaining masks.
- `__SHIFT` and `_MASK` constants must stay paired. For example, a field shifted at bit 0 should correspond to the low bits in its mask, while line-number fields commonly occupy bits 16-31 with `0xFFFF0000L`.
- Instance symmetry is an invariant. DP1 definitions largely mirror DP0 definitions with only the prefix changed; accidental divergence between corresponding DP0 and DP1 masks would cause instance-specific bugs.
- Several control registers pack many one-bit command/status fields close together, especially `DP*_DP_SEC_CNTL*`, `DP*_DP_GSP*_CNTL`, `VPG1_VPG_GSP_*_UPDATE_CTRL`, and `DIG1_HDMI_GENERIC_PACKET_CONTROL*`. Any typo can affect unrelated packet sends, acknowledgements, or interrupt/status bits.
- Some field names end in `_MASK` as part of the hardware field name, producing macro names like `...__DP_STEER_OVERFLOW_MASK_MASK`. Code generation and search tooling must distinguish the field name from the final mask suffix.
- Many fields are command/status handshakes (`*_SEND`, `*_PENDING`, `*_ACTIVE`, `*_DEADLINE_MISSED`, `*_ACK`, `*_CLR`). The header cannot express write-one-to-clear, sticky, read-only, or timing semantics; consumers must know those rules elsewhere.
- The macros use untyped integer constants. Call sites must avoid shifting values into fields without masking/range checking, especially for multi-bit fields such as timing parameters, line numbers, audio values, SAT entries, M/N values, and generic packet controls.

## Unresolved Cross-Chunk References

- The complete `DIG0_DIG_VERSION` definition starts before this chunk.
- The remaining masks for `DP1_DP_GSP8_CNTL` and subsequent DP1 registers continue after this chunk.
- The address definitions in `dcn_3_0_1_offset.h` and any register-list structs that bind these masks to driver register accessors are outside this range.
- The generator source, if any, and the authoritative hardware register specification are not visible here.
- Runtime users that program DP link training, HDMI/TMDS, VPG/AFMT/DME packets, DSC/MSO, ALPM, CRC, or metadata paths are outside the chunk, so this report cannot verify which visible fields are actively used by the driver.


### chunk_4f2a560794e7_0014 lines 32192-34598

# Chunk Research: chunk_4f2a560794e7_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 32192-34598

## Scope

This chunk is a generated AMD DCN 3.0.1 ASIC register shift/mask header slice. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` masks for MMIO register fields. There are no functions, structs, enums, runtime branches, loops, locks, or direct register accesses in this range.

The range starts in the middle of the `DP1_DP_GSP8_CNTL` mask list, then covers the end of DP1 secondary generic stream packet controls, complete DIG2-side VPG/AFMT/DME/DIG/DP2 field families, the beginning of DIG3-side VPG/AFMT/DME/DIG field families, and ends in the middle of `DIG3_HDMI_GENERIC_PACKET_CONTROL0`.

## Exported APIs And Macro Families

- `DP1_DP_GSP8_CNTL`, `DP1_DP_GSP9_CNTL`, `DP1_DP_GSP10_CNTL`, and `DP1_DP_GSP11_CNTL` expose secondary generic stream packet control fields for DP1 packet slots 8-11. Visible fields include MSO per-lane enables, packet enable, line reference, send-in-idle, explicit send, any-line send, pending/active/deadline-missed status, and target line number.
- `DP1_DP_GSP_EN_DB_STATUS` exposes double-buffer pending status bits for DP1 generic secondary packet enable state across GSP slots 0-11.
- `VPG2_*` and `VPG3_*` define video packet generator fields for generic packet data access, byte lanes, frame-update and immediate-update requests/pending bits for generic slots 0-14, generic conflict/ready status, memory power control/status, ISRC1/2 indexed data, and MPEG infoframe payload bytes.
- `AFMT2_*` and `AFMT3_*` define audio formatter fields for VBI/audio packet control, audio infoframe bytes, IEC 60958 channel-status words, audio CRC control/result, ramp generator controls, audio status, audio packet scheduling, infoframe control, audio source selection, and AFMT memory power.
- `DME2_*` and `DME3_*` expose dynamic metadata engine control fields: enable, line reference, line number, mode, repeat enable, version, and memory shutdown/deep-sleep controls.
- `DIG2_*` defines a broad digital encoder instance-2 field family: front-end control, output CRC, clock and test patterns, random pattern seed, FIFO status, HDMI metadata/control/status, audio and ACR packet controls, VBI/infoframe/generic packet controls, HDMI double-buffer controls, ACR values/status, AFMT bridge enable, back-end enable, TMDS controls, sync/DC-balance controls, version, lane enable, and force-disable bits.
- `DP2_*` defines DisplayPort instance-2 fields for link count/rate, pixel format, MSA colorimetry and miscellaneous fields, video stream control/timing, steering FIFO, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary packet controls and framing, audio M/N values and readbacks, timestamps, MSE/SAT controls and status, MSO/DSC controls, DP double-buffer controls, metadata transmission, DSC bytes-per-pixel, ALPM controls, GSP slots 8-11, and GSP enable double-buffer status.
- `DIG3_*` begins the digital encoder instance-3 field family and covers the same early blocks as DIG2 through HDMI generic packet control slot 0-7 definitions. The chunk includes front-end control, CRC/test-pattern/FIFO fields, HDMI metadata/control/status, audio/ACR/VBI/infoframe controls, and most of `DIG3_HDMI_GENERIC_PACKET_CONTROL0`.

## Control Flow And Programming Model

This header has no executable control flow. Runtime behavior is supplied by AMDGPU Display Core code that includes this file, pairs the shift/mask macros with companion register offsets, and performs register read/modify/write, polling, or interrupt handling.

The macro ordering follows hardware block order:

1. Finish late DP1 GSP control/status fields from the previous chunk.
2. Define DIG2 companion packet/audio/metadata blocks: VPG2, AFMT2, DME2, DIG2, and then the full DP2 register family.
3. Start the parallel DIG3-side packet/audio/metadata blocks: VPG3, AFMT3, DME3, and early DIG3 HDMI/TMDS-related fields.

The field names show the intended programming model. Generic packet slots are written through indexed data access registers, then latched through frame-update or immediate-update controls with pending status bits. HDMI/DP secondary packets have send, continuous-send, line-reference, lock, pending, and deadline-missed fields that external code must sequence around scan timing. CRC and test-pattern blocks use configure/enable/readback flows. DP DPHY, fast-training, MSE/SAT, MSO, DSC, ALPM, and double-buffer registers expose state-machine controls and status bits that must be driven by display-link training and stream programming code outside this header.

## State Represented

The macros represent hardware register state, not software-owned storage:

- DP1/DP2 generic secondary packet state: packet-slot enables, MSO lane enables, line targeting, send requests, active/pending/deadline status, and enable double-buffer pending bits.
- VPG2/VPG3 packet payload state: data index, four byte lanes per access, per-slot frame/immediate update requests, pending bits, conflict/ready status, ISRC payload bytes, MPEG info payload bytes, and memory power state.
- AFMT2/AFMT3 audio state: HDMI/DP audio packet scheduling, audio layout/channel count/coding/sample information, IEC 60958 channel status, CRC generation and results, ramp generator setup, packet status, source select, and memory power state.
- DME2/DME3 dynamic metadata state: enablement, transmission mode, line scheduling, repetition, control version, and memory power gating.
- DIG2/DIG3 digital encoder state: front-end enable/source selection, back-end enable, FIFO error/calibration/status bits, output CRC results, test-pattern/random-pattern controls, HDMI scrambling/deep-color/keepout/error status, ACR source/N/CTS/status values, VBI/infoframe/generic packet scheduling, double-buffer lock/taken/pending status, TMDS control characters, stereo sync, DC balancer controls, lane enables, and forced disable.
- DP2 link state: lane count/rate, pixel format, MSA/VBID override fields, video stream start/stop/timing, DPHY training and symbol controls, scrambler and CRC state, secondary data/audio packet framing, MSE/SAT allocation and status, MSO controls, DSC enable/bytes-per-pixel, metadata packet transmission, and ALPM sleep/standby request and pending state.

## Dependencies And Consumers

This chunk depends only on C preprocessor inclusion and the generated AMD register-header naming convention. The macros become useful only when paired with matching DCN 3.0.1 register address definitions, base indices, and AMDGPU DC register helper macros.

Likely consumers are Display Core modules that program DIG, DP, HDMI, VPG, AFMT, and DME instances through `REG_GET`, `REG_SET`, `REG_UPDATE`, or similar helpers. Those consumers must supply access policy, legal enum values, update-lock sequencing, polling timeouts, and interrupt clear behavior. None of those semantics are encoded in this file.

The field families in this range are instance-specific variants of repeated hardware templates. Correctness depends on exact macro spelling because downstream register tables often bind fields by token pasting or generated field lists.

## Risks

- The chunk starts mid-register at `DP1_DP_GSP8_CNTL`; its `__SHIFT` definitions and the register comment are in the previous chunk. A standalone consumer cannot reconstruct the complete DP1 GSP8 field set from this range alone.
- The chunk ends inside `DIG3_HDMI_GENERIC_PACKET_CONTROL0`; the final visible line is still part of the slot 0-7 generic packet mask list, and the following `DIG3_HDMI_GENERIC_PACKET_CONTROL6` and later DIG3 blocks are outside this range.
- Generated shift/mask headers have no type safety. A wrong mask, shift, or prefix can silently program the wrong hardware bits in display timing, packet scheduling, link training, or power-control paths.
- `DIG3_DIG_FIFO_STATUS` contains an apparent naming anomaly: `DIG0_DIG_FIFO_STATUS__DIG_FIFO_MAXIMUM_LEVEL__SHIFT` appears inside the DIG3 FIFO status block, while the matching DIG3 maximum-level mask is not present in this chunk. This may be generator drift, an intentional omitted alias, or a cross-instance typo; consumers expecting `DIG3_DIG_FIFO_STATUS__DIG_FIFO_MAXIMUM_LEVEL__SHIFT` would not find it here.
- Several fields use status/ack/clear/mask naming patterns, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, and `*_MASK_MASK`. The header does not distinguish read-only, write-one-to-clear, sticky, or write-sensitive fields.
- Repeated DIG2/DIG3 and VPG/AFMT/DME instance families invite copy/paste assumptions. Similar layout does not prove identical reset values, access policies, or legal field encodings across instances.
- Multi-bit fields expose only width and position. Valid values for link rates, pixel formats, color depths, line numbers, DSC/MSO modes, MSE/SAT entries, and ALPM timing must come from hardware documentation or driver logic.

## Unresolved Cross-Chunk References

- Lines before 32192 contain the beginning of `DP1_DP_GSP8_CNTL` and the preceding DP1 secondary-packet, DSC, metadata, MSA/VBID, and ALPM fields.
- Lines after 34598 continue `DIG3_HDMI_GENERIC_PACKET_CONTROL0` and then likely define the remaining DIG3 HDMI generic packet control registers, ACR values/status, AFMT bridge, TMDS, version, lane enable, force-disable, and subsequent DP3 fields.
- Companion DCN 3.0.1 offset/base-index headers are required to map these field macros to MMIO addresses.
- Driver source outside this generated header is required to resolve legal enumerations, register sequencing, update-lock behavior, interrupt clear semantics, reset defaults, and whether the `DIG0_` prefix inside the DIG3 FIFO status block is intentional.


### chunk_274aa82f684b_0015 lines 34599-36983

# Chunk Research: chunk_274aa82f684b_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`  
Line range: 34599-36983

## Scope Notes

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It contains only C preprocessor constants for memory-mapped display hardware registers: no functions, structs, enums, initializers, branches, or executable statements.

The requested range starts with the final mask for `DIG3_HDMI_GENERIC_PACKET_CONTROL0`, covers the rest of the `DIG3` HDMI/TMDS tail visible here, covers the `dce_dc_dio_dp3_dispdec` DisplayPort block, covers DCIO link/panel/backlight/GPIO control groups, and ends inside the `DC_GPIO_RXEN` mask list. Within the range there are 2180 `#define` lines: 1099 shift macros and 1081 mask macros. The imbalance is due to boundary cuts at the start and end of the requested line range.

## APIs And Register Field Constants

The exported API surface is the generated macro namespace for DCN 3.0.1 register fields. Consumers pair these constants with register address macros from `dcn_3_0_1_offset.h` and AMDGPU/DC register access helpers.

All normal field definitions follow the generated convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset used to encode or decode a field value.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for that field inside the 32-bit register.

Major visible macro groups:

- `DIG3` HDMI and TMDS tail:
  - The chunk begins with `DIG3_HDMI_GENERIC_PACKET_CONTROL0__HDMI_GENERIC7_UPDATE_LOCK_DISABLE_MASK`, whose matching register comment and shifts are before this range.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL6` defines send, continuous-send, line-reference, and update-lock-disable controls for HDMI generic packets 8 through 14.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL5` defines immediate-send and immediate-send-pending fields for generic packets 0 through 14.
  - `DIG3_HDMI_GC` covers AVMUTE, continuous AVMUTE, default phase, packing phase, and packing phase override.
  - `DIG3_HDMI_GENERIC_PACKET_CONTROL1` through `CONTROL4`, plus `CONTROL7` through `CONTROL10`, provide per-packet line numbers and enable-double-buffer-pending mirrors.
  - `DIG3_HDMI_DB_CONTROL`, HDMI ACR value/status registers, `DIG3_AFMT_CNTL`, backend enable, lane enable, force-disable, and TMDS control/sync/DC-balancer fields complete the visible DIG3 tail.
- `DP3` DisplayPort block under `dce_dc_dio_dp3_dispdec`:
  - Link and stream setup fields appear in `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_MSA_COLORIMETRY`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_MSA_MISC`, and video timing/M/N registers.
  - DPHY and training fields appear in `DP3_DP_DPHY_INTERNAL_CTRL`, `DP3_DP_DPHY_CNTL`, training-pattern selection, symbol pattern registers, 8b/10b, PRBS, scrambler, CRC, MST CRC, fast-training, bit-swap, and HBR2 pattern control registers.
  - Secondary data/audio fields appear in `DP3_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, `SEC_FRAMING1` through `SEC_FRAMING4`, audio N/M and readback registers, timestamp, packet count, and metadata transmission registers.
  - MST/MSO/DSC-related fields appear in MSE rate/update/SAT/link timing/status registers, `DP3_DP_MSO_CNTL`, `DP3_DP_MSO_CNTL1`, `DP3_DP_DSC_CNTL`, and `DP3_DP_DSC_BYTES_PER_PIXEL`.
  - ALPM and generic secondary packet groups appear in `DP3_DP_ALPM_CNTL`, `DP3_DP_GSP8_CNTL` through `GSP11_CNTL`, and `DP3_DP_GSP_EN_DB_STATUS`.
- DCIO display I/O block under `dce_dc_dcio_dcio_dispdec`:
  - `DC_GENERICA` and `DC_GENERICB` provide generic GPIO A/B data, mask, enable, and Y/output fields.
  - `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `DCIO_WRCMD_DELAY`, `DC_PINSTRAPS`, and `DCIO_SOFT_RESET` describe clock, reference clock, write-command delay, pinstrap, and soft-reset controls.
  - `UNIPHYA` through `UNIPHYD` link and channel crossbar controls define link enable/mode, lane selection, muxing, and per-channel crossbar routing fields.
  - `PANEL_PWRSEQ0` and `PANEL_PWRSEQ1` groups define panel power sequencing controls, state, reference divider, delay registers, and lock status.
  - `BL_PWM0` and `BL_PWM1` groups define backlight PWM control, PWM period, group lock, and lock/update state.
  - `DCIO_GSL_GENLK_PAD_CNTL` and `DCIO_GSL_SWAPLOCK_PAD_CNTL` expose genlock and swaplock pad controls.
- DCIO chip/GPIO block under `dce_dc_dcio_dcio_chip_dispdec`:
  - `DC_GPIO_GENERIC_*` groups define masks, A/input readback, enable, and Y/output for generic GPIO pins and panel-related pins.
  - `DC_GPIO_DDC1` through `DC_GPIO_DDC4`, plus `DC_GPIO_DDCVGA`, define DDC clock/data mask, A, enable, and Y fields.
  - `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, `DC_GPIO_PWRSEQ0_*`, and `DC_GPIO_PWRSEQ1_*` provide mask/A/enable/Y fields for genlock, hot-plug detect, and power-sequence pins.
  - `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `PHY_AUX_CNTL`, `DC_GPIO_TX12_EN`, and `DC_GPIO_AUX_CTRL_0` through `AUX_CTRL_2` define drive strength, AUX/HPD/DDC analog control, spike filter, slew, bias, comparator, and transmit-enable fields.
  - The chunk ends inside `DC_GPIO_RXEN`, after the shifts and first six masks for generic GPIO receive-enable fields.

## Control Flow

There is no runtime control flow in this chunk. The header contributes constants at preprocessing and compilation time only.

The implied external control flow is:

1. Select a register address macro from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`, such as `mmDIG3_HDMI_GENERIC_PACKET_CONTROL6`, `mmDP3_DP_LINK_CNTL`, `mmUNIPHYA_LINK_CNTL`, `mmPANEL_PWRSEQ0_CNTL`, `mmDC_GPIO_GENERIC_MASK`, or `mmDC_GPIO_RXEN`.
2. Use AMDGPU/DC register helpers to read, write, poll, or read-modify-write the 32-bit MMIO register.
3. Use this chunk's `*_MASK` and `*__SHIFT` constants to isolate status fields or encode command/configuration fields.
4. Rely on driver-side sequencing for packet scheduling, HDMI/AFMT updates, DP link training, secondary packet transmission, MST/MSO/DSC setup, panel power sequencing, backlight PWM updates, GPIO muxing, HPD/DDC/AUX configuration, and reset ordering.

The constants do not encode ordering requirements, access permissions, reset values, timeout policies, write-one-to-clear behavior, or legal enum values.

## State And Data Model

This chunk creates no C storage and mutates no software state. It describes hardware register state.

Important state shapes visible in the range:

- HDMI generic packet state is split across send, continuous-send, line-reference, line-number, immediate-send, pending, update-lock, and double-buffer-pending fields.
- HDMI general-control and ACR fields represent AVMUTE, packing/default phase, audio clock regeneration values, and ACR status readback.
- TMDS state includes backend enable, lane enables, control characters, sync patterns, control-bit generation, DC balancing, stereo sync selection, and force-disable bits.
- DP3 link state includes lane/link controls, stream enable/status, pixel format, MSA/VBID/misc fields, video timing/M/N values, FIFO/TU status, training-pattern controls, FEC/CRC/scrambler/PRBS controls, and fast-training status.
- DP3 secondary packet state includes audio packet timing, M/N readbacks, timestamp, packet send/update/active/pending bits, metadata transmission, generic secondary packet controls, and double-buffer status.
- MST/MSO/DSC state is represented by MSE SAT source/slot allocations, MSE rate/update/status registers, MSO stream controls, DSC enable/mode/slice/bytes-per-pixel fields, and metadata transport controls.
- DCIO state covers generic data pins, clock/reference controls, PHY link routing, channel crossbars, pinstraps, soft resets, genlock/swaplock pad controls, panel power sequencing, and backlight PWM generation.
- GPIO state is represented through the common mask/A/EN/Y register model: mask selects software ownership or override behavior, A reads pin input, EN controls output enable, and Y drives output values.
- AUX, DDC, and HPD analog/IO state includes pad strength, PHY AUX controls, spike filter enables/selects, fall slew, bias/current/resistance selection, comparator selection, TX enable, and RX enable.

Because masks are already shifted into register position, callers should use `__SHIFT` to pack field payloads and `*_MASK` to clear or isolate the positioned bits.

## Dependencies

This chunk depends structurally on the rest of `dcn_3_0_1_sh_mask.h` for the file-level include guard, license, earlier generated definitions, and adjacent register groups split by the requested line range.

The direct register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`. Visible paired offsets include:

- `mmDIG3_HDMI_GENERIC_PACKET_CONTROL6` at `0x239b`, base index `2`.
- `mmDP3_DP_LINK_CNTL` at `0x2408`, base index `2`.
- `mmUNIPHYA_LINK_CNTL` at `0x286d`, base index `2`.
- `mmPANEL_PWRSEQ0_CNTL` at `0x2883`, base index `2`.
- `mmDC_GPIO_GENERIC_MASK` at `0x28c8`, base index `2`.
- `mmDC_GPIO_RXEN` at `0x2919`, base index `2`.

Repository include sites for this generated DCN 3.0.1 header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`

Operational semantics are supplied by the AMDGPU display stack and hardware specification, not by this header. Expected consumers use these constants with register helper macros and generated register lists for stream encoders, link encoders, GPIO, panel, DMUB, resource, and display power/link management paths.

## Risks And Edge Cases

- The line range is not self-contained at either boundary. It starts with a lone `DIG3_HDMI_GENERIC_PACKET_CONTROL0` mask whose comment, shifts, and earlier masks are before line 34599, and it ends before the remaining `DC_GPIO_RXEN` masks after line 36983.
- `*_MASK` constants are already positioned. Treating them as unshifted width masks, or shifting them again, will target incorrect bits.
- Many fields are status, pending, ACK, interrupt, reset, lock, or hardware handshaking bits rather than ordinary configuration bits. Blind read-modify-write updates can disturb latched state or clear/trigger hardware events.
- Packet controls for HDMI generic packets, DP secondary packets, metadata, and DSC-related transmission depend on video timing and double-buffer update state that is not documented in this header.
- DP3 link training, FEC, scrambler, CRC, PRBS, fast-training, MST/MSO, DSC, and ALPM fields are dense. Incorrect masks can compile cleanly while breaking link bring-up, stream timing, audio/metadata transport, or multi-stream allocation.
- GPIO mask/A/EN/Y fields are repeated across generic, DDC, HPD, genlock, and power-sequence pins. Prefix or instance mixups are compile-time invisible but can drive or sample the wrong physical pin.
- AUX/DDC/HPD analog-control fields expose slew, spike filtering, bias, resistance/current selection, comparator selection, RX, and TX controls. Bad values can cause connector detection, DDC, AUX, or HPD reliability problems.
- Panel power sequence, backlight PWM, group lock, and soft reset fields may have ordering and timing constraints. This mask header does not state those constraints.
- Constants use C long literals with an `L` suffix even though the hardware fields are 32-bit. Callers should preserve the driver register-helper width model.
- This file appears generated from hardware register metadata. Manual edits or deduplication across repeated register families carry high regression risk unless checked against the authoritative generated source.

## Unresolved Cross-Chunk References

- The complete `DIG3_HDMI_GENERIC_PACKET_CONTROL0` register group starts before line 34599. This chunk contains only the final `HDMI_GENERIC7_UPDATE_LOCK_DISABLE_MASK`.
- Earlier `DIG3` HDMI/AFMT groups before `DIG3_HDMI_GENERIC_PACKET_CONTROL6` are outside this chunk and are needed to understand generic packet indices 0 through 7 and preceding DIG3 packet payload registers.
- Later `DC_GPIO_RXEN` masks after line 36983 are outside this chunk. The visible shifts cover generic, sync, genlock, swaplock, HPD, BLON, DIGON, and ENA_BL receive-enable fields, but only generic A through F masks are present here.
- Register addresses and base indices live in `dcn_3_0_1_offset.h`, not in this shift/mask chunk.
- The file's include guard, license, and earlier/later DCN 3.0.1 generated register definitions are outside this requested slice.
- Actual behavior lives in AMDGPU/DC users of these macros, including DMUB DCN 3.0.1 code, DCN 3.0.1 resource construction, stream encoder/link encoder setup, DP link training, HDMI/DP packet programming, GPIO/HPD/DDC/AUX handling, panel power sequencing, backlight programming, and reset/power-management flows.


### chunk_2f04429bc031_0016 lines 36984-39499

# Chunk Research: chunk_2f04429bc031_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 36984-39499

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or executable control flow. The public surface is the set of `#define` names that encode bit shifts and bit masks for DC GPIO, AUX/I2C pads, DCIO UNIPHY reserved registers, DSC encoder instances, DSC/DWB perfmon blocks, DWB frame capture/output control, and the beginning of DWB color processing/gamut remap registers.

The chunk contains 2101 `#define` lines. Each register field generally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The macros are compile-time API constants consumed by AMDGPU DC register access helpers and generated register tables. They are expected to be combined with register address macros defined elsewhere, commonly in companion `*_offset.h` or generated register list headers.

## API Surface

### DC GPIO and AUX/I2C pad controls

The chunk starts in the middle of `DC_GPIO_RXEN`, exposing only the tail masks for receive-enable bits:

- Generic GPIO G receive enable.
- HSYNC/VSYNC receive enable.
- Genlock clock/VSYNC receive enable.
- Swaplock A/B receive enable.
- HPD1-HPD6 receive enable.
- Backlight/digital/enable-backlight lanes for BL0 and BL1.

It then defines complete shift/mask groups for:

- `DC_GPIO_PULLUPEN`: pull-up enables for generic GPIO A-G, HSYNC/VSYNC, HPD1-HPD6, and BLON/DIGON/ENA_BL lanes.
- `DC_GPIO_AUX_CTRL_3`: AUX1-AUX6 termination disable/enable control naming (`AUX*_NEN_RTERM`), DP/DN swap, and 2-bit hysteresis tuning fields.
- `DC_GPIO_AUX_CTRL_4`: 4-bit `AUX*_AUX_CTRL` fields for AUX1-AUX6.
- `DC_GPIO_AUX_CTRL_5`: AUX1-AUX6 voltage output drive tuning, DDC pad I2C mode bits, DDC I2C 1.2V enable bits, and DDC pad I2C control bits.
- `AUXI2C_PAD_ALL_PWR_OK`: per-PHY power-good bits for AUX/I2C PHY1-PHY6.

### DCIO UNIPHY reserved control fields

Three address blocks are represented:

- `dce_dc_dcio_dcio_uniphy1_dispdec`
- `dce_dc_dcio_dcio_uniphy2_dispdec`
- `dce_dc_dcio_dcio_uniphy3_dispdec`

For each UNIPHY instance, the chunk defines `DCIO_UNIPHY{1,2,3}_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED47`. Each register has a single field covering all 32 bits:

- `UNIPHY_MACRO_CNTL_RESERVED<n>__SHIFT` is `0x0`.
- `UNIPHY_MACRO_CNTL_RESERVED<n>_MASK` is `0xFFFFFFFFL`.

These are raw reserved macro-control fields. The names expose register positions but do not document legal values.

### DSC0, DSC1, and DSC2 display stream compression blocks

The chunk contains repeated DSC register definitions for instances 0, 1, and 2. Each instance includes:

- `DSC_TOP<n>_DSC_TOP_CONTROL`: DSC clock enable and display/DSC clock gating disable fields.
- `DSC_TOP<n>_DSC_DEBUG_CONTROL`: debug enable and test clock mux select fields.
- `DSCCIF<n>_DSCCIF_CONFIG0`: underflow recovery, underflow interrupt enable/status, input pixel format, bits per component, and double-buffer update pending fields.
- `DSCCIF<n>_DSCCIF_CONFIG1`: picture width and height.
- `DSCC<n>_DSCC_CONFIG0`: ICH reset mode, slices per line, alternate ICH encoding, and vertical slice count. Instance 0 includes an extra `ALTERNATE_ICH_ENCODING_EN` field compared with the visible instance 1 and 2 groups.
- `DSCC<n>_DSCC_CONFIG1`: rate-control buffer model size.
- `DSCC<n>_DSCC_STATUS`: double-buffer update pending status.
- `DSCC<n>_DSCC_INTERRUPT_CONTROL_STATUS`: overflow/underflow status bits and interrupt-enable bits for rate buffers 0-3 and rate-control buffer models 0-3.
- `DSCC<n>_DSCC_PPS_CONFIG0` through `DSCC<n>_DSCC_PPS_CONFIG22`: DSC picture parameter set fields, including version, PPS identifier, line buffer depth, bits per component/pixel, VBR/simple/native modes, chunk size, picture/slice sizes, initial delays, BPG offsets, RC model size, flatness QP range, RC buffer thresholds, and range min/max QP plus BPG offsets for ranges 0-14.
- `DSCC<n>_DSCC_MEM_POWER_CONTROL`: default memory low-power state, memory power force/disable/state, and native 4:2:2 memory power fields.
- Error/statistics registers: squared error lower/upper for R/Y, G/Cb, B/Cr; max absolute error fields; rate buffer max fullness levels; rate-control buffer max fullness levels.
- `DSCC<n>_DSCC_TEST_DEBUG_BUS_ROTATE`: debug bus rotate fields for four debug buses.

### DSC perfmon blocks

The chunk defines perfmon blocks for DSC instances:

- `DC_PERFMON17_*` for DSC0.
- `DC_PERFMON18_*` for DSC1.
- `DC_PERFMON19_*` for DSC2.

Each block provides the same set of counter and monitor controls:

- `PERFCOUNTER_CNTL`: event select, counted-value select, increment mode, hardware-control select, run enable mode, count-off start disable, restart enable, interrupt enable, off-mask, active status, and counter select.
- `PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off selector, and counter-control selector.
- `PERFCOUNTER_STATE`: packed state and state selector bits for counters 0-7.
- `PERFMON_CNTL`: monitor state, report count, count-off AND/OR selection, count-off interrupt enable/status/ack.
- `PERFMON_CNTL2`: count-off interrupt type, clock enable, run-enable start selector, and run-enable stop selector.
- `PERFMON_CVALUE_INT_MISC`: counter interrupt status/ack bits for counters 0-7 plus high counter-value bits.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: counter value readback fields and read selector.

### DWB writeback, frame capture, CRC, overflow, and perfmon

The `dce_dc_wb0_dispdec_dwb_top_dispdec` block defines DWB0 top-level controls:

- `DWB_ENABLE_CLK_CTRL`: DWB enable, display clock gate disables, and test clock selection.
- `DWB_MEM_PWR_CTRL`: output FIFO and OGAM LUT memory power force/disable/state fields.
- `FC_MODE_CTRL`: frame capture enable/rate, crop enable, stereo eye selection/polarity, new-content marker, and current frame capture enable status.
- `FC_FLOW_CTRL`: first-pixel delay count.
- `FC_WINDOW_START`, `FC_WINDOW_SIZE`, `FC_SOURCE_SIZE`: X/Y origin, capture dimensions, and source dimensions.
- `DWB_UPDATE_CTRL`: update lock and update pending bits.
- `DWB_CRC_CTRL`, `DWB_CRC_MASK_R_G`, `DWB_CRC_MASK_B_A`, `DWB_CRC_VAL_R_G`, `DWB_CRC_VAL_B_A`: CRC enable/control, channel masks, and channel signatures.
- `DWB_OUT_CTRL`: output format, denorm mode, and output clamp max/min fields.
- `DWB_MMHUBBUB_BACKPRESSURE_CNT_EN` and `DWB_MMHUBBUB_BACKPRESSURE_CNT`: backpressure counter enable and max backpressure count.
- `DWB_HOST_READ_CONTROL`: host read rate control.
- `DWB_OVERFLOW_STATUS`: overflow flag, ack, mask, interrupt status, and interrupt type.
- `DWB_OVERFLOW_COUNTER`: overflow type and output X/Y count fields.
- `DWB_SOFT_RESET`: soft reset bit.
- `DWB_DEBUG_CTRL`: debug enable and debug select.

The `DC_PERFMON20_*` block mirrors the perfmon pattern above for the DWB0 writeback block.

### DWB color processing start

The chunk begins the `dce_dc_wb0_dispdec_dwbcp_dispdec` block:

- `DWB_HDR_MULT_COEF`: 19-bit HDR multiplier coefficient.
- `DWB_GAMUT_REMAP_MODE`: active gamut remap mode plus current mode readback.
- `DWB_GAMUT_REMAP_COEF_FORMAT`: coefficient format.
- `DWB_GAMUT_REMAPA_C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`: paired 16-bit coefficient fields.
- `DWB_GAMUT_REMAPA_C31_C32`: only the shift definitions for `C31` and `C32` are visible before the chunk ends.

## Control Flow

There is no runtime control flow. The only ordering is the generated declaration order:

1. Tail of a DC GPIO receive-enable register.
2. GPIO pull-up and AUX/DDC pad control fields.
3. UNIPHY1-UNIPHY3 reserved full-register fields.
4. DSC0, DSC1, and DSC2 compression/control/status/PPS fields.
5. Perfmon17-Perfmon19 for the DSC instances.
6. DWB0 top-level frame capture/output/CRC/overflow controls.
7. Perfmon20 for DWB0.
8. Start of DWB color processing and gamut remap coefficient fields.

Consumers provide the actual sequencing by reading/writing hardware registers with these masks. For example, driver code may lock updates through `DWB_UPDATE_CTRL`, configure frame capture window/source fields, enable CRC/output, and then poll status/interrupt fields. This chunk itself only provides constants for those operations.

## State and Data Model

The state modeled here is hardware register state. Most fields are narrow bitfields packed into 32-bit registers. Recurring patterns include:

- Single-bit enables/status/ack bits: clock enable, interrupt enable, overflow flags, update lock/pending, soft reset, debug enable.
- Paired 16-bit fields: dimensions, coefficient pairs, CRC masks/signatures, max absolute error pairs.
- Full 32-bit diagnostic/statistical fields: squared error lower/upper registers and UNIPHY reserved fields.
- Multi-counter packed state: perfmon state packs eight counter states and selectors into a single register.
- DSC PPS data: values map closely to Display Stream Compression PPS content and rate-control tables.

Some field names imply write-one-to-ack or latched-status semantics, such as `*_ACK`, `*_STATUS`, `*_INT_STATUS`, and `*_OVERFLOW_OCCURRED`. The header does not encode those semantics beyond the field locations.

## Dependencies

This chunk depends on the broader generated AMD DCN register ecosystem:

- Register address macros are not present here and must come from companion generated headers.
- Access helpers/macros in AMDGPU DC code use these constants to compose masked register writes and reads.
- The field names align with hardware blocks: DC GPIO/DCIO, DSC/DSCC/DSCCIF, DC perfmon, and DWB/DWBCP.
- Legal values, reset values, side effects, and read/write permissions are not present in this mask header; those must be sourced from hardware specifications or higher-level driver code.

There are no includes or C dependencies inside this line range because it is a pure macro body segment of a larger header.

## Risks and Edge Cases

- The chunk begins mid-register: `DC_GPIO_RXEN` shift definitions and earlier masks are outside this range. A merged report must connect these tail masks to the preceding chunk.
- The chunk ends mid-register: `DWB_GAMUT_REMAPA_C31_C32` masks are absent from this range and should be resolved from the following chunk.
- Reserved UNIPHY macros expose writable-looking full-width masks, but their names indicate reserved macro-control registers. Driver use should be treated as hardware-specific and potentially risky without documented values.
- Similar DSC blocks are repeated with instance-specific prefixes. Mechanical edits or consumers that assume all instances have identical visible fields should account for differences such as `DSCC0_DSCC_CONFIG0` having an `ALTERNATE_ICH_ENCODING_EN` field in this chunk while the visible `DSCC1/2` groups do not.
- Interrupt/status fields share registers with interrupt-enable and ack bits. Incorrect masked writes could accidentally acknowledge, mask, or enable interrupts.
- Several fields use full-width `0xFFFFFFFFL` masks or high-bit masks such as `0x80000000L`/`0xE0000000L`; consumers must use unsigned-safe register operations to avoid signed literal surprises in downstream code.
- This generated header provides no validation for DSC PPS parameter ranges beyond bit width. Higher-level code must ensure values are hardware-valid and DSC-compliant.

## Unresolved Cross-Chunk References

- Preceding chunk: complete `DC_GPIO_RXEN` context, including the register comment, all `*_SHIFT` definitions, and masks before `DC_GPIO_GENERICG_RXEN_MASK`.
- Following chunk: completion of `DWB_GAMUT_REMAPA_C31_C32`, including masks for `DWB_GAMUT_REMAPA_C31` and `DWB_GAMUT_REMAPA_C32`, and likely the remaining gamut remap A/B coefficient registers.
- Companion headers: register offsets and block-instance address mappings required to know the actual MMIO addresses for every macro group in this chunk.
- Driver users: higher-level AMDGPU DC code that determines legal programming order, locking, polling, and side-effect handling for GPIO/AUX, DSC, perfmon, and DWB registers.


### chunk_e196d37b88d2_0017 lines 39500-42034

# Chunk Research: chunk_e196d37b88d2_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 39500-42034

## Scope

This chunk is a generated AMD DCN 3.0.1 register shift/mask header slice. It exports C preprocessor constants only; there are no functions, structs, enums, branches, loops, or direct MMIO operations in this range.

The API surface is the usual AMD display register-field contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field low bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask, usually a 32-bit hex literal with an `L` suffix.
- Consuming code combines these constants with matching register address macros and AMD DC register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SF`, `SR`, and instance-array register tables.

## Exported API Surface

The chunk covers these macro families:

- Tail of DWB gamut remap RAM A and DWB gamut remap RAM B coefficient fields, including packed 16-bit color matrix coefficients `C11` through `C34`.
- DWB output gamma (`DWB_OGAM_*`) control, LUT index/data/control, RAM A/RAM B PWL setup, offsets, and region tables.
- DCHVM control/status/debug registers under `dce_dc_dchvm_hvm_dispdec`.
- MPCC0 through MPCC3 compositor controls, source selects, gains, background color, memory power, and status fields.
- MPCC OGAM0, OGAM1, and OGAM2 complete output-gamma and gamut-remap blocks.
- Start of MPCC OGAM3, through the first fields of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`.

## Register Blocks And State

### DWB Gamut And OGAM

Lines 39500-40004 continue the Display Writeback color-management block. The visible gamut-remap coefficients are packed as two 16-bit fields per register: low half at shift `0x0` with mask `0x0000FFFFL`, high half at shift `0x10` with mask `0xFFFF0000L`. The chunk starts at the masks for `DWB_GAMUT_REMAPA_C31_C32`, so its shifts are in the previous chunk.

`DWB_OGAM_CONTROL` models output gamma mode, selected RAM, PWL disable, and current-mode/current-select readback. `DWB_OGAM_LUT_INDEX`, `DWB_OGAM_LUT_DATA`, and `DWB_OGAM_LUT_CONTROL` expose indexed LUT programming state, including write color mask, read color selection, read debug, host RAM selection, and config mode.

The DWB OGAM RAM A/RAM B blocks expose identical PWL metadata:

- Per-channel start values and start segment fields for B/G/R.
- Per-channel start base and start slope fields.
- Per-channel end base, end, and end slope fields.
- Per-channel offsets.
- Region descriptors `REGION_0_1` through `REGION_32_33`, each packing two region LUT offsets and two segment counts.

In consuming code, these fields feed DWB color management paths such as `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/dcn30_dwb_cm.c`, where DWB OGAM RAM A/B register sets are selected and programmed through `REG(...)`, `REG_SET`, and `REG_UPDATE`.

### DCHVM

Lines 40005-40054 define the `dce_dc_dchvm_hvm_dispdec` block. It provides small control/status/debug fields for display HVM:

- `DCHVM_CTRL0` and `DCHVM_CTRL1` for enable and control bits.
- `DCHVM_CLK_CTRL` for clock gating/force/status fields.
- `DCHVM_MEM_CTRL` for memory light-sleep/power force and state fields.
- `DCHVM_RIOMMU_CTRL0` and `DCHVM_RIOMMU_STAT0` for RIOMMU control and busy/state observation.
- Debug index/data fields in `DCHVM_DEBUG_CTRL0`, `DCHVM_TEST_DEBUG_INDEX`, and `DCHVM_TEST_DEBUG_DATA`.

### MPCC0-MPCC3

Lines 40055-40386 define four repeated MPCC compositor instances under address blocks `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`.

Each MPCC instance exports fields for:

- Top and bottom source selection via `MPCC*_MPCC_TOP_SEL` and `MPCC*_MPCC_BOT_SEL`.
- Output pipe binding via `MPCC*_MPCC_OPP_ID`.
- Alpha, pre-multiply, overlap-only, mode, bias, and secondary ARGB alpha controls via `MPCC*_MPCC_CONTROL`.
- stereo/sideband mode control through `MPCC*_MPCC_SM_CONTROL`.
- update-lock selection through `MPCC*_MPCC_UPDATE_LOCK_SEL`.
- top and bottom blend gains through `MPCC*_MPCC_TOP_GAIN`, `BOT_GAIN_INSIDE`, and `BOT_GAIN_OUTSIDE`.
- background color channels through `MPCC*_MPCC_BG_R_CR`, `BG_G_Y`, and `BG_B_CB`.
- memory power fields through `MPCC*_MPCC_MEM_PWR_CTRL`.
- busy, idle, and mux status through `MPCC*_MPCC_STATUS`.

The four instances use the same bit layouts. The instance number is encoded in the register prefix, while consumers generally map these into MPCC arrays or per-instance register structures.

### MPCC OGAM0-OGAM2

Lines 40387-41993 define complete output-gamma and gamut-remap blocks for MPCC OGAM instances 0, 1, and 2. These are structurally repeated `dce_dc_mpc_mpcc_ogam*_dispdec` blocks.

For each instance, the OGAM portion includes:

- `MPCC_OGAM*_MPCC_OGAM_CONTROL` mode/select/PWL-disable fields plus current mode/select readback.
- Indexed LUT programming through `MPCC_OGAM*_MPCC_OGAM_LUT_INDEX`, `LUT_DATA`, and `LUT_CONTROL`.
- RAM A and RAM B PWL metadata: start controls, start slope/base, end controls, offsets, and `REGION_0_1` through `REGION_32_33`.

For each instance, the gamut-remap portion includes:

- `MPCC_OGAM*_MPCC_GAMUT_REMAP_COEF_FORMAT`.
- `MPCC_OGAM*_MPCC_GAMUT_REMAP_MODE` and current-mode readback.
- A and B coefficient banks, each exposing the same 3x4 matrix coefficient pairs: `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34`.

The MPCC gamut remap fields are used by MPC color-management code such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.c` and related headers, where mode selection chooses bypass, bank A, or bank B and the packed coefficient registers are programmed as a matrix.

### MPCC OGAM3 Beginning

Lines 41994-42034 start `dce_dc_mpc_mpcc_ogam3_dispdec`. The visible portion includes:

- `MPCC_OGAM3_MPCC_OGAM_CONTROL`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_INDEX`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_DATA`.
- `MPCC_OGAM3_MPCC_OGAM_LUT_CONTROL`.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_B`.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_G`.
- The start of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, ending after the `EXP_REGION_START_R_MASK` line.

The `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R` register is incomplete in this chunk; its segment mask continues in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. Ordering is still meaningful because the generated file is laid out in hardware register order:

1. Complete or partial register groups are introduced by `//<REGISTER>` comments.
2. Address-block comments identify hardware blocks and instances.
3. Each register usually lists all shift macros first, followed by all mask macros.
4. Repeated hardware instances reuse the same bit layout with instance-specific prefixes.

Runtime behavior lives in the AMD display driver code that includes this header and applies the masks/shifts to memory-mapped registers.

## Dependencies

This chunk depends on the broader generated ASIC register ecosystem:

- Matching register address and base-index definitions outside this `_sh_mask.h` file, typically in the paired DCN 3.0.1 offset header.
- AMD DC register helper macros and register table initializers that expect these generated names to match exactly.
- DWB code under `display/dc/dwb/dcn30`, especially DWB gamut/OGAM programming paths.
- MPC/MPCC code under `display/dc/mpc/dcn30` and later resource headers that map MPCC and MPCC OGAM instance registers into arrays or structures.
- Hardware specifications or generator metadata for DCN 3.0.1, which are the source of truth for bit positions and masks.

## Risks And Maintenance Notes

- Generated-file risk: hand-editing a shift or mask can silently corrupt display hardware programming. Fixes should come from the register generator or authoritative hardware tables.
- Boundary risk: this chunk starts mid-register at `DWB_GAMUT_REMAPA_C31_C32` and ends mid-register at `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`.
- Repetition risk: DWB OGAM RAM A/B and MPCC OGAM0/1/2/3 blocks are highly repetitive. A one-instance mismatch may be hard to spot by visual review.
- Packed-field risk: many matrix coefficients and region descriptors share one 32-bit register. Consumers must apply the correct mask/shift pair for the intended coefficient or region half.
- Status/control risk: fields named `*_CURRENT`, `*_PENDING`, `*_BUSY`, `*_IDLE`, and memory power state fields are readback/status surfaces. Treating them as ordinary writable fields in consuming code would be a behavioral bug, but access permissions are not visible in this header.
- Signedness risk: masks such as `0xFFFF0000L`, `0x70000000L`, and high-bit status masks rely on the kernel's existing unsigned register-helper behavior.
- ABI naming risk: generated macro names are consumed mechanically by table-building macros. Apparent misspellings in field names should not be locally corrected unless all generated headers and consumers are regenerated consistently.

## Unresolved Cross-Chunk References

- The shifts for `DWB_GAMUT_REMAPA_C31_C32` are before line 39500; only its two masks are visible here.
- Earlier DWB gamut remap control, coefficient format, mode, and bank A coefficient registers are outside this chunk.
- The complete file header, include guard, and earlier DCN 3.0.1 register blocks are outside this slice.
- The paired offset header, reset values, access permissions, and semantic enumerations are not present in this `_sh_mask.h` range.
- `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R` continues after line 42034, beginning with the missing segment mask and then the rest of the MPCC OGAM3 RAM A/RAM B and gamut-remap blocks.
- Runtime call paths are only inferred from matching symbols in DWB/MPC code; this chunk itself does not show which fields are exercised for a given ASIC, display topology, or color-management feature.


### chunk_22a58dd242d1_0018 lines 42035-44551

# Chunk Research: chunk_22a58dd242d1_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 42035-44551

## Scope

This chunk is a generated-style AMD DCN 3.0.1 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts mid-register with the remaining mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, then completes the visible `MPCC_OGAM3` output-gamma RAM A/RAM B and gamut-remap field macros. It continues through MPC config, output color-space conversion, RMU shaper/3DLUT, DC perfmon counter, ABM0 backlight/histogram, and the beginning of ABM1 backlight/histogram definitions. The chunk ends inside `ABM1_DC_ABM1_HG_MISC_CTRL`, before that register's remaining masks.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCN register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,111 macros across 389 visible register names. The address-block comments visible in the chunk are:

- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_mpc_mpc_ocsc_dispdec`
- `dce_dc_mpc_mpc_rmu_dispdec`
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`
- `dce_dc_opp_abm0_dispdec`
- `dce_dc_opp_abm1_dispdec`

The `MPCC_OGAM3` section exposes output gamma RAM A and RAM B field layouts: per-channel start slope/base/end/offset fields and paired exp-region registers from regions 0-33. Region registers use a repeated layout: low region LUT offset at shift 0, low region segment count at shift 12, high region LUT offset at shift 16, and high region segment count at shift 28. The same section defines gamut-remap coefficient format/mode and A/B matrix coefficient pairs `C11` through `C34`.

The MPC config section defines clock gate/test-clock controls, MPCC/SFR/SFT/MPC soft-reset bits, CRC enable/source/result fields, perfmon event enable, bypass background color, host-read throttling, DPP/OPP/MPCC/DWB pending status bits, VUPDATE lock-set bits for sets 0-3, and the DWB0 mux selector/status fields.

The MPC OCSC section covers output muxes 0-3, denorm clamp/mode fields for R/Cr, G/Y, and B/Cb, common output CSC coefficient-format bits, and per-output CSC mode plus A/B coefficient matrix pairs for outputs 0-3.

The MPC RMU section covers RMU0/RMU1 mux state, memory-power control, shaper mode/offset/scale/LUT access, shaper RAM A/B start/end/region maps, and 3DLUT mode/index/data/read-write/output-normalization/output-offset fields for both RMU instances.

The DC perfmon section covers `DC_PERFMON21` counter configuration, counter state, perfmon control, interrupt status/ack, current values, and high/low readback registers.

The ABM sections cover ABM0 completely through histogram result registers and master lock, then ABM1 from PWM/backlight level controls through part of histogram miscellaneous control. Visible ABM fields include ambient/user/target/current/final/minimum PWM levels, PWM ABM enable bits and step size, sample-rate counters, group-2 register locks, ABM enable/bypass, IPCSC coefficient selection, read-progress/missed-frame bits, histogram/luma statistics fields, bin shift/index fields, and histogram result registers.

## Control Flow

There is no software control flow in this chunk. Runtime control flow exists only in code that includes this header and uses these constants to pack or extract register fields.

The implied hardware programming flow is:

1. Select the matching DCN 3.0.1 register offset from the companion address/offset header.
2. Use this header's `__SHIFT` and `_MASK` macros to place field values into a 32-bit register word or extract them from a readback value.
3. Perform read, write, or read-modify-write operations through AMDGPU display register helpers.
4. For repeated instances, select the correct output/RMU/ABM/region/channel macro rather than relying on identical bit positions alone.

Several visible register groups imply sequencing constraints in consumers even though none are encoded here: update-lock bits around ABM/PWM/HGLS state, CRC update locks and pending bits, RMU LUT index/data/write-enable sequences, 3DLUT index/data/read-write selection, soft resets, memory-power state changes, and perfmon interrupt ack/status handling.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with numeric constants.

When consumed by driver code, these fields represent hardware state including:

- MPCC output-gamma RAM shape, region, offset, and gamut-remap matrix state.
- MPC clocking, reset, CRC, mux, background, pending-update, VUPDATE lock, and DWB routing state.
- Output denorm clamp and CSC mode/matrix state for four output paths.
- RMU mux, memory power, shaper LUT/RAM, and 3DLUT programming/readback state for RMU0 and RMU1.
- DC perfmon counter selection, run/stop modes, state, interrupt status/ack, and counter values.
- ABM backlight PWM levels, automated update behavior, register locks, ambient/backlight/histogram/luma readback, sample rates, and master-lock state.

Many registers contain multiple packed fields inside one 32-bit word. Consumers must preserve unrelated bits during read-modify-write unless a hardware-specific sequence explicitly allows full-register writes. Full-width masks such as `0xFFFFFFFFL` on perfmon values, luma sums, histogram bin flags, and histogram result registers represent whole-register payloads or readbacks, not necessarily free-form write permission.

## Dependencies

This header depends on the matching DCN 3.0.1 register offset/address header for MMIO addresses and instance layout. The macros here describe only bit positions and masks; they do not provide register addresses, reset values, access permissions, legal enumerations, timing requirements, polling conditions, or lock/update semantics.

Runtime consumers are AMDGPU DCN display code and register-helper macros that combine field values with masks and shifts, commonly through `REG_SET_FIELD`-style helpers or generated accessors. The meaningful call sites are likely color-management programming, MPC mux/CSC setup, RMU shaper and 3DLUT programming, CRC/perfmon diagnostics, ABM/backlight control, and histogram/luma statistic collection.

The file is generated data. The semantic source of truth for legal values, reserved-bit treatment, read-only/write-one-to-clear behavior, sequencing, and power-domain requirements must come from the hardware register database/specification and surrounding DCN driver code.

## Risks And Invariants

- Boundary incompleteness: line 42035 is only a mask for `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`; its comment and shifts are in the previous chunk. Line 44551 ends before the remaining masks for `ABM1_DC_ABM1_HG_MISC_CTRL`.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register instance, output, channel, RAM bank, RMU, or ABM block.
- Repetition is intentional. OGAM RAM A/B regions, RMU0/RMU1 shaper regions, MPC_OUT0-3 CSC matrices, and ABM0/ABM1 blocks use highly regular layouts. Mechanical edits should preserve those patterns unless checked against the register database.
- Generated-header errors compile cleanly. An incorrect mask or shift can silently corrupt color transforms, gamma LUT programming, mux routing, diagnostics, backlight control, or histogram collection.
- Status and ack fields share registers in several blocks. Consumers must distinguish readback/status bits from clear/ack or control bits using external register semantics.
- Lock/update fields such as CRC update lock, VUPDATE lock sets, ABM group locks, HGLS locks, and master locks imply ordering requirements not documented by these macros.
- High-bit masks using `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on 32-bit register semantics. Consumers should avoid signedness or widening surprises when composing values.
- Reserved, status, and full-width payload fields should not be assumed writable just because a mask is present.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of `MPCC_OGAM3_MPCC_OGAM_RAMA_START_CNTL_R`, including its comment and shift macros before the mask at line 42035.
- Earlier chunks are needed for the start of the `MPCC_OGAM3` register block and any file-level include guards, licensing, generated aliases, or address-block context before this line window.
- Next chunk is needed for the rest of `ABM1_DC_ABM1_HG_MISC_CTRL`, including the masks after `ABM1_HGLS_IGNORE_MASTER_LOCK_EN_MASK`.
- Later chunks are needed for the rest of the ABM1 luma statistics, sample-rate, histogram bin/result, lock, and any following OPP/ABM blocks.
- The companion DCN 3.0.1 offset header is required to map these field definitions to actual register addresses.
- Driver call sites outside this header are required to determine which fields are actively programmed, read-only, diagnostic-only, write-one-to-clear, or protected by specific update-lock and polling sequences.


### chunk_f7dd24d21c74_0019 lines 44552-47200

# Chunk Research: chunk_f7dd24d21c74_0019

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 44552-47200

## Scope

This chunk is a generated register-field shift/mask header segment. It contains no functions, structs, executable statements, or inline logic. Its public API surface is the set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with separately defined register address constants and register access helpers elsewhere in the AMDGPU DCN code.

The chunk begins in the middle of the `ABM1_DC_ABM1_HG_MISC_CTRL` definition: lines 44552-44553 contain the remaining masks for `ABM1_DBUF_HGLS_REG_UPDATE_PENDING` and `ABM1_HGLS_REG_LOCK`, while the corresponding register comment and earlier fields are in the previous chunk.

## Register Areas Covered

### ABM / Backlight and Histogram Blocks

The first portion covers the tail of `ABM1` and full repeated blocks for `ABM2` and `ABM3`:

- `ABM1_DC_ABM1_*` tail: luminance statistics, histogram sample controls, histogram bin index/shift flags, `HG_RESULT_1` through `HG_RESULT_24`, and `BL_MASTER_LOCK`.
- `addressBlock: dce_dc_opp_abm2_dispdec`: `ABM2_BL1_PWM_*` backlight/PWM registers and `ABM2_DC_ABM1_*` histogram/luma registers.
- `addressBlock: dce_dc_opp_abm3_dispdec`: same register layout as ABM2 with `ABM3_` prefixes.

Important ABM field groups:

- Backlight/PWM state: ambient light level, user level, target/current ABM level, final/minimum duty cycle.
- PWM ABM control: `BL1_PWM_USE_ABM_EN`, ambient-level enable, automatic current-level update, automatic final-duty-cycle calculation, and update step size.
- PWM update timing and locking: sample-rate counters, reset bits, initial counter value, `BL1_PWM_GRP2_REG_LOCK`, update-pending, frame-start update selection, readback-double-buffer selection, and master-lock bypass.
- ABM core control: `ABM1_EN` and `ABM1_PROCESSING_BYPASS`.
- Input color-space coefficient selection: per-channel `ABM1_IPCSC_COEFF_SEL_B/G/R` plus HGLS lock.
- HGLS read progress: in-progress bits, missed-frame bits, and missed-frame clear bits for HG/LS/BL register reads.
- Histogram/luma scanning: HG bin-count/bit-width/fine-mode selection, scan pixel process override, luma sum/min/max/filtering/pixel-count fields, min/max threshold fields, and min/max pixel count fields.
- Histogram output: packed `HG_RESULT_1` through `HG_RESULT_24` full-width masks and bin shift-index registers.

The ABM2 and ABM3 sections are near-duplicates. A consumer usually treats instance selection by prefix/address table, while the masks and shifts describe the same per-instance bit layout.

### Legacy VGA Indexed Blocks

The chunk defines classic VGA indexed-register bitfields under:

- `addressBlock: vga_vgaseqind`: `SEQ00` through `SEQ04`.
- `addressBlock: vga_vgacrtind`: `CRT00` through `CRT22` subset.
- `addressBlock: vga_vgagrphind`: `GRA00` through `GRA08`.
- `addressBlock: vga_vgaattrind`: `ATTR00` through `ATTR14`.

These macros expose 8-bit legacy VGA sequencer, CRT controller, graphics controller, and attribute controller fields. Covered state includes VGA reset, dot clock/shift modes, map enables, font plane selection, horizontal/vertical timing totals and sync/blank positions, cursor location/shape, display start/pitch, line compare, graphics set/reset and rotate/function select, read/write modes, address selection, palette entries, graphics/text mode selection, blink, pixel panning, map enable, and color select.

### Azalia / HD-Audio Codec and Endpoint Blocks

Most of the chunk covers Azalia/HD-audio register field masks for function group 2 and endpoint 0:

- `addressBlock: azendpoint_f2codecind`
- `addressBlock: azendpoint_descriptorind`
- `addressBlock: azendpoint_sinkinfoind`
- `addressBlock: azf0controller_azinputcrc0resultind`
- `addressBlock: azf0controller_azinputcrc1resultind`
- `addressBlock: azf0controller_azcrc0resultind`
- `addressBlock: azf0controller_azcrc1resultind`
- `addressBlock: azinputendpoint_f2codecind`
- `addressBlock: azroot_f2codecind`
- `addressBlock: azf0stream0_streamind` through `azf0stream15_streamind`
- `addressBlock: azf0endpoint0_endpointind`, ending partway through its audio descriptor definitions.

Key HD-audio field groups:

- Converter format and routing: channel count, bits/sample, sample-base divisor/multiple/rate, stream type, channel ID, and stream ID.
- Digital converter control: `DIGEN`, validity/configuration/pre-emphasis/copyright/non-audio/professional bits, channel status category code, keepalive, stripe control/capability, ramp rate, and GTC presentation timestamp embedding.
- Widget and pin capabilities: audio channel capability, amplifier presence/override, format override where present, stripe, processing widget, unsolicited response, connection list, digital, power control, LR swap, delay, type, jack/pin capabilities, HDMI/DP, VREF, EAPD.
- Pin controls and responses: connection list entries, widget output/input enables, unsolicited response tag/enable, pin sense/presence, configuration default fields, speaker/channel allocation, downmix info, audio descriptors, HBR, lipsync, sink info index/data, remote keepalive, wireless display identification, output status, LPIB snapshot/data/timer, coding type, and format-changed notification fields.
- Audio descriptor indexed block: `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing max channels, supported frequencies, descriptor byte 2, and stereo frequency bits.
- Sink info indexed block: manufacturer/product IDs, sink description length, port IDs, and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- CRC result blocks: input CRC0/CRC1 and CRC0/CRC1 channel result registers for channels 0-7.
- Input endpoint F2 codec: input-side converter format/routing/digital converter, input widget/pin controls, multichannel enables, HBR, LPIB snapshot/data/timer, input status control, infoframe, channel status low/high, and input pin capabilities.
- Root F2 codec: vendor/device ID, revision ID, subordinate node count, power state, subsystem ID responses, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state support.
- Stream blocks 0-15: repeated FIFO size control, latency counter control, worst-case latency, cumulative latency, and cumulative request count fields.
- Endpoint 0 F0 codec: converter and pin capability/control fields similar to the F2 endpoint, plus GTC counter delta/min/max fields. This block continues beyond the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by downstream register access code that:

1. Selects a register address from a companion offset/header table.
2. Uses this chunk's `__SHIFT` and `_MASK` constants to compose or extract field values.
3. Performs MMIO or indexed-register reads/writes through AMDGPU/DCN helper routines.

For generated register headers like this one, incorrect constants alter downstream behavior silently at compile time rather than producing local control-flow failures.

## State Modeled

The macros model hardware state, not C state:

- ABM/PWM state for automatic backlight modulation, ambient/user levels, duty cycle, sampling cadence, luma/histogram measurements, lock/update-pending state, and readback synchronization.
- Legacy VGA state for indexed text/graphics timing, memory-map, cursor, palette, and mode-control registers.
- Azalia/HD-audio state for codec capabilities, stream format/routing, HDMI/DP audio metadata, pin configuration/sense, unsolicited responses, sink info, channel allocation, multichannel enables, latency counters, CRC diagnostics, and function-level power/reset/subsystem state.

Many fields are latched, status-like, or write-one-to-clear by hardware convention, but this header only names their bit positions and masks. Semantics such as read-only, write-clear, and required sequencing must be inferred from register programming documentation or driver call sites.

## Dependencies

Direct dependencies visible in this chunk are limited to the C preprocessor. The macros depend on:

- Matching register address definitions from sibling generated headers for DCN 3.0.1.
- AMDGPU/DCN register helper macros that expect `_MASK` and `__SHIFT` naming conventions.
- Hardware naming consistency across repeated ABM instances (`ABM1`, `ABM2`, `ABM3`), streams (`AZF0STREAM0`-`AZF0STREAM15`), audio descriptors, sink descriptions, and CRC channels.
- Downstream code preserving the intended integer width of constants with `L` suffixes.

No local includes or type dependencies are introduced in this range.

## Risks

- The chunk starts mid-register and ends mid-register; automated per-chunk analysis can miss paired fields unless adjacent chunks are consulted.
- Several ABM2/ABM3 fields retain `ABM1_` field names inside the register, e.g. `ABM2_DC_ABM1_*` and `ABM3_DC_ABM1_*`. This is likely hardware nomenclature, but it is easy to misread as a copy/paste bug when mapping instances.
- `ABM2_BL1_PWM_BL_UPDATE_SAMPLE_RATE` and similar instance-specific registers include `ABM1_HGLS_REG_LOCK` field names. Consumers should treat the literal generated names as authoritative unless a verified register-spec erratum says otherwise.
- Large repeated full-width result/data masks (`0xFFFFFFFFL`) provide no range checking; callers must know whether values are counters, packed fields, descriptors, CRCs, or opaque data.
- Legacy VGA fields are mostly 8-bit masks while the constants are C long literals. Register helpers must not accidentally write beyond the intended indexed byte.
- HD-audio capability and control fields use many small packed fields with similar names across F0/F2/input/output paths. A prefix mix-up can compile cleanly while programming the wrong endpoint or direction.
- Some fields indicate hardware synchronization (`*_REG_LOCK`, `*_UPDATE_PENDING`, `*_READ_IN_PROGRESS`, missed-frame clear bits, LPIB snapshot locks). Misordered writes in downstream code can lead to stale readback or missed frame updates, but no sequencing guard is present in this header.

## Unresolved Cross-Chunk References

- The definition of `ABM1_DC_ABM1_HG_MISC_CTRL` begins before line 44552; only its final update-pending and lock masks are in this chunk.
- The surrounding `ABM1` address-block header and earlier ABM1 control/PWM fields are outside this chunk.
- `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` begins at line 47198 and is incomplete at line 47200. Its masks and any following descriptor registers continue in the next chunk.
- Companion register address definitions, reset values, access attributes, and driver call sites are not visible here.
- The generated header may have parallel files for other DCN versions; compatibility differences cannot be resolved from this chunk alone.


### chunk_6b92fa774d35_0020 lines 47201-49570

# Chunk Research: chunk_6b92fa774d35_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 47201-49570

## Scope

This chunk is a generated DCN 3.0.1 register bitfield shift/mask header slice for Azalia F0 endpoint indirect registers. It contains only preprocessor definitions and register-group comments; there are no C functions, types, or data initializers.

The range begins inside the `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` field group at line 47201, after two shift macros for the same register appeared just before the requested boundary. It then finishes the tail of endpoint0, contains complete repeated endpoint blocks for endpoint1, endpoint2, and endpoint3, and starts endpoint4 through the first two shift macros of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`. Lines after 49570 contain the remaining masks for that same register and subsequent endpoint4 fields.

Within the requested range there are 2050 `#define` macros: 244 with the `AZF0ENDPOINT0` prefix, 470 each for `AZF0ENDPOINT1`, `AZF0ENDPOINT2`, and `AZF0ENDPOINT3`, and 396 for the partial `AZF0ENDPOINT4` block.

## APIs

- The public surface of this chunk is macro constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. These macros are intended for AMD register helper code that composes or extracts bitfields from 32-bit MMIO/indirect register values.
- Complete endpoint1-3 blocks expose the same field API for:
  - converter capabilities and controls: audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC delta/min/max registers;
  - pin capabilities and controls: pin audio widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker mapping, audio descriptors 0-13, multichannel enable/mode controls, lip-sync, HBR, sink information, hot-plug control, forced unsolicited response, configuration default, IEC 60958 channel-status overrides 0-8, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed state, wireless display ID, remote keepalive, audio enable state, and audio enabled/disabled/format-changed interrupt status;
  - field-level constants for each register, such as `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `DIGEN`, `KEEPALIVE`, `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `AUDIO_ENABLED`, `UNSOLICITED_RESPONSE_FORCE`, and interrupt `FLAG`/`MASK`/`TYPE`.
- Endpoint0 is represented only from descriptor10 tail onward. Endpoint4 is represented only from converter capability through the start of `CODEC_CS_OVERRIDE_3`.
- The matching register address/index macros are outside this file in `dcn_3_0_1_offset.h`, including endpoint indirect data/index registers and `ixAZF0ENDPOINTn_*` register indices.

## Control Flow

There is no executable control flow in this chunk. All behavior is compile-time macro substitution.

The implied runtime control flow is in consumers that:

1. select an Azalia endpoint indirect register index from the matching offset header;
2. read or write the endpoint data register through display register access helpers;
3. use these `__SHIFT` and `_MASK` constants, usually through AMD field helper macros, to isolate or construct individual fields;
4. repeat the same pattern across endpoint instances by choosing the endpoint-specific macro prefix.

Because endpoint1-3 are structurally repeated and endpoint4 begins the same pattern, control flow outside this chunk can be table-like even though the preprocessor API itself is fully expanded per endpoint.

## State

- This chunk defines no storage and maintains no runtime state.
- The state represented by the macros is hardware state in Azalia F0 endpoint indirect registers: audio format/capability fields, sink metadata, multichannel routing, IEC 60958 channel-status override controls, LPIB snapshots, hot-plug/audio enable status, and related interrupt status bits.
- All masks are 32-bit values with an `L` suffix, and all shifts are small hexadecimal constants. Consumers are expected to combine each mask with its matching shift and register name.
- The repeated endpoint blocks are position- and name-sensitive. A macro prefix mismatch, missing field, or divergent mask in one endpoint block would create subtle endpoint-specific behavior differences while still compiling.

## Dependencies

- Depends on preprocessor inclusion by DCN 3.0.1 display code. Visible include users include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`.
- Depends on companion address/index definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; this chunk supplies bit positions, while the offset header supplies `mmAZF0ENDPOINTn_AZALIA_F0_CODEC_ENDPOINT_INDEX`, `mmAZF0ENDPOINTn_AZALIA_F0_CODEC_ENDPOINT_DATA`, and `ixAZF0ENDPOINTn_*` indices.
- Depends on AMD register helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, or similar macros that concatenate register and field names to find the corresponding `__SHIFT` and `_MASK` constants.
- Semantic dependencies come from HD Audio/Azalia and display-audio hardware contracts: HDMI/DP audio descriptors, speaker/channel allocation, HBR capability, sink info, IEC 60958 channel status, unsolicited responses, and LPIB reporting.

## Risks

- Boundary risk: the requested range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10` and ends in the middle of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`. A merged report must not treat either boundary as a full register-group boundary.
- Generated-header drift is the main maintenance risk. If one endpoint's copy differs from the others unintentionally, endpoint-specific audio behavior can diverge without compiler diagnostics.
- Macro names are the ABI for field helpers. Renaming a register or field, changing the endpoint prefix, or altering `__SHIFT`/`_MASK` suffix spelling can break compile-time concatenation in helper macros.
- Mask/shift mismatches are silent at compile time. A wrong mask or shift can corrupt adjacent hardware bits, especially in packed registers such as converter format, multichannel enable, response configuration default, and channel-status override registers.
- Some field names include `MASK` as the hardware field name, producing macro names such as `AUDIO_ENABLED_MASK_MASK`. This is valid in the generated convention but easy for humans or scripts to misread as duplicate suffix noise.
- Direct users of this exact endpoint-prefixed macro set were not visible in the quick source search under display/amdgpu C files; usage may be through generated tables, indirect macro expansion, or code outside the searched paths.

## Unresolved Cross-Chunk References

- Lines before 47201 contain the start of endpoint0 and the missing first two shift macros for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR10`.
- Lines after 49570 contain the remaining masks for `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`, the rest of endpoint4, and likely later endpoint blocks.
- The full include guard, generator provenance, and any file-level comments are outside this chunk.
- The matching endpoint address/index definitions and any table that maps logical audio instances to `AZF0ENDPOINTn` prefixes are outside this chunk in companion headers and driver code.
- Actual runtime register access paths for these exact endpoint-prefixed DCN 3.0.1 fields are not shown in this chunk; confirming all consumers requires cross-referencing the offset header, register helper macros, and DCN audio/display initialization paths in adjacent chunks.


### chunk_e191a645b164_0021 lines 49571-51910

# Chunk Research: chunk_e191a645b164_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 49571-51910

## Scope

This chunk is part of a generated AMD DCN 3.0.1 ASIC register shift/mask header. It contains only preprocessor constants: register-field `__SHIFT` values and matching `_MASK` values for Azalia F0 audio endpoint and input endpoint indirect register blocks. There are no functions, structs, enums, storage definitions, or executable control paths in this slice.

The chunk begins mid-register with the final masks for `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`, continues through the tail of endpoint4, contains complete output endpoint blocks for endpoint5, endpoint6, and endpoint7, then contains input endpoint0 and input endpoint1, and ends partway through input endpoint2 pin audio-widget capability masks.

## APIs And Exports

The exported surface is a large set of C preprocessor macros consumed by AMDGPU display/audio code that needs to compose or decode register values. Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a long integer literal.

The visible macro families include:

- Endpoint4 tail macros for channel-status override fields, pin association/status, LPIB snapshot/LPIB timer fields, format-change status, wireless display identification, remote keepalive, audio enable state, and audio enabled/disabled/format-changed interrupt status.
- Complete `addressBlock: azf0endpoint5_endpointind` beginning at line 49665.
- Complete `addressBlock: azf0endpoint6_endpointind` beginning at line 50209.
- Complete `addressBlock: azf0endpoint7_endpointind` beginning at line 50753.
- Complete `addressBlock: azf0inputendpoint0_inputendpointind` beginning at line 51297.
- Complete `addressBlock: azf0inputendpoint1_inputendpointind` beginning at line 51555.
- Partial `addressBlock: azf0inputendpoint2_inputendpointind` beginning at line 51813 and ending mid pin audio-widget capability mask set at line 51910.

For output endpoint5/6/7, the repeated public macro groups cover converter parameters, converter controls, pin parameters, pin controls, channel-status overrides, pin association/status, LPIB, format change, keepalive, and audio interrupt status. For input endpoint0/1 and the visible part of input endpoint2, the macro groups cover input converter parameters/controls and input pin parameters/controls.

## Register Families

Endpoint4 tail:

- `PIN_CONTROL_CODEC_CS_OVERRIDE_4` through `_8` define IEC 60958 channel-status fields such as sampling frequency coefficient, MPEG surround info, CGMS-A, validity, and channel numbers.
- Pin-level fields include association info, digital output active status, LPIB snapshot lock and wrap count, raw LPIB, LPIB timer snapshot, coding type, format changed status/reason/response, wireless display identification, and remote keepalive capability/enable.
- Audio status interrupt groups expose flag, mask, and type fields for enabled, disabled, and format-changed events.

Endpoint5/6/7 output endpoint blocks:

- `CODEC_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` describes capabilities including channel support, amplifier presence, format override, stripe, processing widget, unsolicited response, connection list, digital, power control, LR swap, delay, and widget type.
- `CODEC_CONVERTER_CONTROL_CONVERTER_FORMAT` encodes number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- `CODEC_CONVERTER_CONTROL_CHANNEL_STREAM_ID` maps channel ID and stream ID.
- `CODEC_CONVERTER_CONTROL_DIGITAL_CONVERTER` exposes digital enable and IEC-style status bits including validity, pre-emphasis, copy, non-audio, professional, level, category code, and keepalive.
- Stream format, supported size/rate, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max macros provide ancillary converter programming fields.
- Pin parameter/control groups cover pin capabilities, unsolicited response, pin sense, widget control, speaker/channel routing, 14 audio descriptors, multichannel enable and mute/channel-id maps, lipsync, HBR capability/enable, sink info bytes/manufacturer/product descriptors, hot-plug control, forced unsolicited responses, configuration defaults, multichannel mode, IEC channel-status override registers, pin association, digital output status, LPIB, format change, wireless display, remote keepalive, and audio event interrupt fields.

Input endpoint0/1 and partial input endpoint2:

- Input converter capability/control groups mirror the output converter format, channel-stream ID, digital converter, stream format, and supported size/rate definitions, but with `AZF0INPUTENDPOINT*` prefixes.
- Input pin parameter groups expose audio widget and pin capability fields.
- Input pin control groups include unsolicited response, input pin sense, widget control, multichannel enable maps, HBR capability/enable, channel allocation, hot-plug/audio-enabled state, forced unsolicited response, configuration defaults, LPIB snapshot/LPIB timer, input status control, and infoframe fields.
- The input endpoint2 block is incomplete in this chunk; only converter parameter/control groups, supported size/rate, and the start of `CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are visible.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration ordering in the header:

1. Finish a register block from the previous chunk for endpoint4.
2. Emit consecutive per-register `//` comments followed by their field shift and mask macros.
3. Repeat the same generated schema for endpoint5, endpoint6, and endpoint7 output endpoints.
4. Switch to input endpoint address blocks and repeat the input endpoint schema.
5. End while still inside input endpoint2 pin capability definitions.

Consumers control behavior elsewhere by including this header and using the macros in read/modify/write helpers. Those consumers are outside this chunk.

## State And Data Model

The state represented here is hardware register layout state, not software-owned mutable state. Each macro encodes one stable bitfield location in a 32-bit Azalia F0 register.

Important data patterns:

- Single-bit flags use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L` with matching shifts.
- Multi-bit fields use contiguous masks, for example channel IDs/numbers with nibble masks, configuration-default fields across bytes/nibbles, category-code fields, and full-register payloads with `0xFFFFFFFFL`.
- Endpoint5/6/7 are structurally duplicated with only the endpoint number changing, which indicates multiple hardware endpoint instances sharing the same register layout.
- Input endpoint0/1 are likewise duplicated; input endpoint2 follows the same pattern but continues beyond this chunk.

## Dependencies

This header depends on the surrounding generated ASIC register ecosystem:

- Address macros and register offsets are expected to be in sibling generated headers for DCN 3.0.1, while this file provides only shifts and masks.
- DRM AMD display/audio implementation code likely depends on these exact macro names through register helper macros that combine address, shift, and mask definitions.
- The naming and field semantics depend on the hardware register specification for DCN 3.0.1 Azalia F0 endpoint and input endpoint indirect blocks.
- The file-level include guards and any top-level includes are outside this chunk.

No local includes, type declarations, or helper macro definitions are visible in this line range.

## Risks

- Generated macro duplication means a single bad generated field can be copied across endpoint5/6/7 or input endpoint instances. Manual review should compare repeated endpoint layouts mechanically rather than by eye.
- The chunk starts and ends inside logical register/address-block context. Merge-time research must preserve the adjacent chunks to avoid treating partial endpoint4 and endpoint2 data as complete.
- Macro names are long and differ only by endpoint number or `INPUT`/non-`INPUT`; accidental use of an output endpoint macro for an input endpoint, or endpoint5 macro for endpoint6/7, would compile but target the wrong register field.
- Masks use `L` suffixes. On usual kernel build targets these constants are fine for 32-bit register fields, but downstream code should still use the established register helper types to avoid sign/width surprises for high-bit masks such as `0x80000000L` and `0xF0000000L`.
- There is no validation logic in this header. Correctness relies on generated consistency between `__SHIFT` and `_MASK` values and on alignment with address definitions elsewhere.

## Unresolved Cross-Chunk References

- Lines before 49571 contain the beginning of `AZF0ENDPOINT4_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_3`; only two masks are visible here.
- Earlier chunks likely contain endpoint0 through endpoint4 full output endpoint definitions and the file prologue/include guard.
- Later chunks contain the remainder of `AZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, the rest of input endpoint2 pin controls, and any subsequent input endpoint blocks or file epilogue.
- Address/register offset definitions for these shift/mask macros are not in this slice and must be correlated from sibling register header chunks during final per-file synthesis.


### chunk_78f2a7fcd594_0022 lines 51911-53361

# Chunk Research: chunk_78f2a7fcd594_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 51911-53361

## Scope

This chunk is the final slice of the generated DCN 3.0.1 shift/mask header for AMD display audio input endpoint indexed registers. It starts in the middle of the `AZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` mask group, then covers the remaining input-endpoint-2 pin groups and full duplicated groups for input endpoints 3 through 7. The chunk ends at the file's closing `#endif` for `_dcn_3_0_1_SH_MASK_HEADER`.

The visible register families are under the `azf0inputendpoint*_inputendpointind` address blocks. They describe HDA/Azalia codec input converter and input pin fields as preprocessor constants, not executable code.

## APIs And Data Defined

- Defines 1,302 preprocessor constants: 648 `__SHIFT` values and 654 `_MASK` values.
- Endpoint coverage:
  - `AZF0INPUTENDPOINT2`: 142 visible constants, starting mid-way through input pin audio-widget-capability masks and continuing through the endpoint-2 pin control/status groups.
  - `AZF0INPUTENDPOINT3` through `AZF0INPUTENDPOINT7`: 232 constants each, with complete converter parameter/control groups and input pin parameter/control groups.
- For each full endpoint 3-7 block, the converter-side groups include:
  - `INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT`
  - `INPUT_CONVERTER_CONTROL_CHANNEL_STREAM_ID`
  - `INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
  - `INPUT_CONVERTER_PARAMETER_STREAM_FORMATS`
  - `INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`
- For each endpoint 2-7 pin-side block, the input pin groups include:
  - `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`
  - `INPUT_PIN_PARAMETER_CAPABILITIES`
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE`
  - `INPUT_PIN_CONTROL_RESPONSE_INPUT_PIN_SENSE`
  - `INPUT_PIN_CONTROL_WIDGET_CONTROL`
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE`
  - `INPUT_PIN_CONTROL_MULTICHANNEL_ENABLE2`
  - `INPUT_PIN_CONTROL_RESPONSE_HBR`
  - `INPUT_PIN_CONTROL_CHANNEL_ALLOCATION`
  - `INPUT_PIN_CONTROL_HOT_PLUG_CONTROL`
  - `INPUT_PIN_CONTROL_UNSOLICITED_RESPONSE_FORCE`
  - `INPUT_PIN_CONTROL_RESPONSE_CONFIGURATION_DEFAULT`
  - `INPUT_PIN_CONTROL_LPIB_SNAPSHOT_CONTROL`
  - `INPUT_PIN_CONTROL_LPIB`
  - `INPUT_PIN_CONTROL_LPIB_TIMER_SNAPSHOT`
  - `INPUT_PIN_CONTROL_INPUT_STATUS_CONTROL`
  - `INPUT_PIN_CONTROL_INFOFRAME`

## Control Flow

There is no runtime control flow in this chunk. It is a macro-only hardware register description.

The compile-time data flow is through inclusion of `dcn_3_0_1_sh_mask.h` by DCN 3.0.1 display code, notably `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn301.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`. Call sites can combine these field macros with register access helpers and the companion address/index macros from `dcn_3_0_1_offset.h` to compose, mask, shift, read, or write hardware register fields.

## State And Data Effects

- This chunk declares constants only; it allocates no storage and mutates no state.
- The constants describe bit positions and masks for HDA/Azalia input converter and input pin state: converter format, channel/stream IDs, digital converter control bits, stream formats, supported sizes/rates, pin capabilities, unsolicited response settings, input pin sense, widget input enable, multichannel enable/mute/channel IDs, HBR capability/enable, channel allocation, hot-plug/audio-enable state, LPIB snapshots, input activity/status, and audio infoframe fields.
- Hardware state effects occur only in consumers that use these macros to access indexed endpoint registers. The visible chunk itself does not show those consumers or any read/modify/write sequencing.

## Dependencies

- The macros depend on the enclosing include guard opened near the top of the file: `_dcn_3_0_1_SH_MASK_HEADER`.
- These field definitions are paired with address and indexed-register IDs in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_offset.h`; for example, `ixAZF0INPUTENDPOINT2_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` through `ixAZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` are the companion index constants.
- The endpoint register access path also depends on the `mmAZF0INPUTENDPOINT*_AZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX` and `..._DATA` MMIO address macros outside this chunk.
- Consumers need the broader AMDGPU/DC display register helper macros that know how to apply `__SHIFT` and `_MASK` definitions. Those helper macros are not in this source range.

## Risks And Invariants

- The line range starts inside a macro group. The first visible lines are masks for endpoint 2 input pin audio-widget capabilities; the corresponding group comment and shift definitions begin before line 51911.
- Endpoint 3-7 blocks are mechanically duplicated. Any change to one endpoint's field layout should be checked against the sibling endpoint blocks and the generated source of truth.
- Mask and shift pairs must stay consistent. A wrong shift, mask width, or copied endpoint prefix would silently target the wrong hardware field in register helper code.
- Several masks cover multi-bit fields, including channel IDs, channel allocation, supported rates/bits, configuration default fields, LPIB values, and infoframe bytes. Callers must still range-limit values before shifting into these masks.
- The constants use long-suffixed hexadecimal literals. Formatting or generator changes should preserve literal widths and suffixes expected by C preprocessor/register helper expressions.
- The final `#endif` at line 53361 closes the whole header, not just this endpoint section. Automated chunk processing must not treat it as belonging only to endpoint 7.

## Unresolved Cross-Chunk References

- The opening copyright, include guard, and earlier register groups are before this chunk.
- Endpoint 2 converter definitions and the beginning of endpoint 2 `INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` are before line 51911.
- The register offset/index definitions used with these shift/mask macros are in `dcn_3_0_1_offset.h`, outside this chunk.
- The generated register-spec source, if any, is not visible here, so field semantics beyond names, shifts, and masks must be confirmed against hardware documentation or generator inputs.
- Actual read/write call sites and sequencing constraints for these audio endpoint registers are outside this chunk.

