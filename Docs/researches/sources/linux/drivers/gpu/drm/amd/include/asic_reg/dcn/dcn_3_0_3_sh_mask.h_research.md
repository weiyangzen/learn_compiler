# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2f774ae6487f_0001: lines 1-2408
- chunk_dd40aa7cdc96_0002: lines 2409-4721
- chunk_7be4905aa7ee_0003: lines 4722-7371
- chunk_a64b79ab7a8d_0004: lines 7372-9907
- chunk_c4f395c0c35a_0005: lines 9908-12420
- chunk_08003a4d310a_0006: lines 12421-14932
- chunk_c5de1e7b1239_0007: lines 14933-17348
- chunk_27735b122637_0008: lines 17349-19745
- chunk_57e4b473fd38_0009: lines 19746-22126
- chunk_2eb78debf6be_0010: lines 22127-24619
- chunk_19be73bb4244_0011: lines 24620-27146
- chunk_12cd708d8abb_0012: lines 27147-29730
- chunk_4f4d6d56f6f9_0013: lines 29731-32100
- chunk_5e477c9b691b_0014: lines 32101-34415
- chunk_9af4c547fc52_0015: lines 34416-35366

## Synthesized Findings

### chunk_2f774ae6487f_0001 lines 1-2408

# Chunk Research: chunk_2f774ae6487f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 1-2408

## Scope

This chunk is the opening slice of the generated DCN 3.0.3 register shift/mask header. It starts with the MIT license, opens the `_dcn_3_0_3_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for early display-core registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or runtime storage. Its public surface is a token-pasting contract consumed by AMD display register helpers: for a register field named `REG__FIELD`, the file provides `REG__FIELD__SHIFT` and `REG__FIELD_MASK` values.

The visible address blocks cover:

- `dce_dc_mmhubbub_vga_dispdec`: legacy VGA memory/page/render/control/status/interrupt fields, indexed VGA register aliases, DAC aliases, D1-D6 VGA control, and source select.
- `dce_dc_dccg_dccg_dispdec`: DCCG clocking, DTO, refclock, perfmon, gate-disable, pixel-rate, SYMCLK, soft-reset, audio DTO, VSYNC latch/counter, and PHY symbol-clock control fields.
- `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` field definitions.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: DC perfmon0 and perfmon1 counter/control/status fields.
- `dce_dc_dmu_dmu_misc_dispdec`: DMU clock, memory-power, SMU interrupt, and force/deep-sleep allowance fields.
- `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware/RAM access, event/internal interrupt, host/UC interrupt masks, XIRQ selection, scratch, communication mailbox, perfmon interrupt, DPRX interrupt, and continued interrupt routing/count fields.

The chunk ends inside the DMCU block after the `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2` masks for `DCIO_DPCS_TXA` through `DCIO_DPCS_TXG`. The following `DMCU_INTERRUPT_STATUS_2` register begins at line 2420, outside this requested range.

## APIs And Data Defined

- The API is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,176 `#define` lines: the include guard plus 1,089 visible shift defines and 1,086 visible mask defines. The shift/mask counts need not match one-to-one because some status/clear semantic fields share the same bit position and mask.
- Shift values are bit positions such as `0x0`, `0x10`, or `0x1f`.
- Mask values are register-width bit masks with an `L` suffix, such as `0x00000001L`, `0x03FF0000L`, or `0xFFFFFFFFL`.
- Register field names encode both hardware block and semantic role. Examples include `VGA_RENDER_CONTROL__VGA_BLINK_RATE`, `DCCG_GATE_DISABLE_CNTL__SYMCLKA_FE_GATE_DISABLE`, `DPPCLK_DTO_CTRL__DPPCLK0_DTO_ENABLE`, `DC_PERFMON0_PERFCOUNTER_CNTL__DC_PERFMON0_PERFCOUNTER_EN`, `DMCU_CTRL__DMCU_ENABLE`, and `DMCU_DPRX_INTERRUPT_STATUS1__DPRX_AUX_P0_AUX_INT_OCCURRED`.
- Some fields intentionally define multiple semantic names for the same bit. For example, many DMCU interrupt status registers expose both `*_OCCURRED` and `*_CLEAR` shift/mask constants at the same bit, reflecting read-status and write-clear usage of the same hardware bit.
- The header does not define register offsets. It must be paired with `dcn_3_0_3_offset.h`, which provides `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` constants.

Major visible field families include:

- VGA memory/render/control: page address selection, linear/aperture modes, sequencer reset behavior, VGA cache/HDP controls, VGA interrupt status/mask/clear, D1-D6 VGA pipe controls, and VGA source selection.
- DCCG clock controls: pixel clock resync, DP DTO DBUF enables, refclock selection/enables, DISPCLK frequency-change controls, global/test gate-disable controls, SYMCLK/DPPCLK/DSCCLK DTO controls, audio DTO sources and phase/module registers, VSYNC counter controls and interrupts, and forced PHY symbol clocks.
- Performance counters: repeated `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, current value, high, and low fields for perfmon0 and perfmon1.
- DMU/DMCU firmware and mailbox fields: DMCU enable/reset/IRAM controls, firmware start/end/ISR addresses, checksum fields, ERAM/IRAM access controls, master/slave communication data and command/status fields, scratch registers, and microcontroller clock gating.
- DMCU interrupt routing: interrupt status, host-enable masks, UC-enable masks, XIRQ selection, perfmon interrupt status/enables, DPRX interrupt status/enables/XIRQ selection, continued VSYNC/ABM interrupt bits, and DPCS TX XIRQ selection bits at the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly through compile-time macro expansion in register-access code.

The normal consuming flow is:

1. A DCN 3.0.3 implementation file includes `sienna_cichlid_ip_offset.h`, `dcn_3_0_3_offset.h`, and this `dcn_3_0_3_sh_mask.h`.
2. Register-list macros name registers and fields symbolically.
3. Helper macros paste tokens into this header's constants. Examples include `FD_SHIFT(reg, field)` expanding to `reg__field__SHIFT`, `FD_MASK(reg, field)` expanding to `reg__field_MASK`, and DC register-table macros such as `DCCG_SF(...)`/`DCCG_SFI(...)`.
4. Runtime code calls register helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or `REG_WAIT`, which use stored shift/mask tables to encode or decode MMIO bitfields.

The chunk therefore determines how consumers manipulate individual bits of hardware registers, but it does not itself decide when those writes or reads happen.

## State And Data Effects

- The chunk has no mutable software state.
- Its constants are compile-time data used to build per-ASIC register mask/shift tables.
- Consumer state affected by these constants includes VGA routing/state, display and PHY clock programming, clock-gating controls, pixel-rate and DTO programming, performance monitor setup, DMU/DMCU firmware control, DMCU RAM access, microcontroller mailbox commands, interrupt routing, and interrupt acknowledge/write-clear behavior.
- Incorrect shift or mask values can make an otherwise correct register write alter the wrong bitfield, leave stale bits in place, or fail to clear/enable an interrupt.
- Several fields are write-clear or enable-mask fields. Consumers must use the right semantic constant even when the bit position matches a related status field.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c` includes this header and uses `FD_MASK`/`FD_SHIFT` to populate `dmub_srv_dcn303_regs` field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes this header as the DCN 3.0.3 resource implementation's register field source.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c` includes this header for IRQ table masks and acknowledge masks, though many specific IRQ fields used there appear later in the file outside this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn303/dcn303_dccg.h` defines DCN 3.0.3 DCCG register/mask-shift lists that depend on DCCG fields visible in this chunk, including `DPPCLK_DTO_CTRL`, `DPPCLK0_DTO_PARAM`, `REFCLK_CNTL`, `DISPCLK_FREQ_CHANGE_CNTL`, and `OTG0/1_PIXEL_RATE_CNTL`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_reg.h` defines the token-pasting `FD_SHIFT` and `FD_MASK` conventions that require these exact macro names.
- `sources/linux/drivers/gpu/drm/amd/display/dc/inc/reg_helper.h` defines the `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT` helper family that consumes shift/mask tables derived from headers like this one.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`, is required to resolve register addresses. This header only defines field positions and masks.

## Risks And Invariants

- The strongest invariant is exact ASIC register-map fidelity. These values should be treated as generated hardware contract data, not hand-maintained logic.
- Macro names are part of the ABI between generated headers and display code. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value is unchanged.
- Shift and mask constants must remain synchronized. A correct shift with a stale mask, or vice versa, can corrupt adjacent fields during read-modify-write operations.
- Same-bit status/clear aliases are intentional in DMCU interrupt registers. Tools that flag duplicate masks or shifts need to understand write-clear hardware semantics.
- Field widths are encoded only by the mask. Callers must still clamp or validate field values before packing them; oversized values can be truncated into the masked field by helper code.
- The include guard opens here but closes at the end of the full 35,366-line file. This chunk is not a standalone compilable header.
- Generated formatting is regular and token-oriented. Reflowing names, removing suffixes, or changing numeric suffix spelling can create compile-time failures across many display modules.

## Unresolved Cross-Chunk References

- The line range ends before `DMCU_INTERRUPT_STATUS_2`, `DMCU_INTERRUPT_TO_UC_EN_MASK_2`, and the following DMU/IHC interrupt status blocks. The DPCS TX XIRQ selection fields at lines 2405-2408 should be interpreted with those next interrupt status/enable definitions.
- Later chunks contain DMCUB, writeback/MMHUBBUB, audio, HUBP, DPP, OTG/OPTC, AUX/HPD, and other register fields that are not visible here.
- The closing `#endif` is outside this chunk.
- Register offsets and base segment indexes are outside this chunk in `dcn_3_0_3_offset.h`; absolute MMIO addresses cannot be verified from this shift/mask slice alone.
- Runtime users of many visible DMCU fields are not all visible in the small consumer sample inspected here, partly because DCN 3.0.3 has `disable_dmcu = true` in its resource defaults and also uses DMUB-oriented paths.
- The generator or upstream register database that produced these values is not present in this chunk, so the authoritative source for bit assignments, reserved gaps, and alias rationale remains external.


### chunk_dd40aa7cdc96_0002 lines 2409-4721

# Chunk Research: chunk_dd40aa7cdc96_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 2409-4721

## Scope And Role

This chunk is part of AMD DCN 3.0.3's generated register shift/mask header. It contains preprocessor-only register field metadata: each hardware field is exported as a `#define` ending in `__SHIFT` or `_MASK`. There are no C functions, structs, enums, loops, or runtime branches in this range. The practical API is the set of macro names consumed by register access helpers such as `FD_MASK`, `FD_SHIFT`, and direct register table initializers in DCN 3.0.3 display code.

The chunk contributes 2,188 `#define` entries across two address blocks:

- `dce_dc_dmu_ihc_dispdec`, covering display interrupt status chains, interrupt destination routing, and GPU timer latch/read fields.
- `dce_dc_dmu_dmcub_dispdec`, covering DMCUB region address windows and DMCUB interrupt enable/ack/status fields.

## APIs And Register Surfaces

The public surface is compile-time constants with a consistent naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value.
- Most one-bit interrupt fields have matching shift and mask values; packed multi-bit timer/address fields use wider masks.

Important groups in this chunk:

- Lines 2409-2463 continue DMCU interrupt routing/status definitions for DCIO DPCS TXD through TXG and include full `DMCU_INTERRUPT_STATUS_2` and `DMCU_INTERRUPT_TO_UC_EN_MASK_2` TXA-TXG field masks. These map DCIO DPCS TX interrupts to uC/XIRQ selection, occurrence/clear bits, and uC enable bits.
- Lines 2466-2510 start the `dce_dc_dmu_ihc_dispdec` address block and define DC GPU timer fields for `V_UPDATE`, `VSTARTUP`, `READ`, and `READ_CNTL`. Timer start-position fields are packed per display pipe D1-D6 in 3-bit slots; `DC_GPU_TIMER_READ` exposes a full 32-bit read value; `DC_GPU_TIMER_READ_CNTL` includes a 7-bit read selector plus nominal vsync start-position fields.
- Lines 2511-3543 define the `DISP_INTERRUPT_STATUS` cascade through `DISP_INTERRUPT_STATUS_CONTINUE25`. These registers expose display interrupt pending/status bits for OPTC underflow, OTG IHC events, DIG/DP events, HPD/HPDRX, AUX, I2C, ABM, DMCU, WBSCL, DWB, HUBP, DCHUB, DPP, MPC, OPP, DCCG, DCPG domains, DSC, DMCUB mailbox/timer/fault events, MMHUBBUB, and continuation bits at bit 31. The continuation bits form a linked status chain: a high bit indicates that the next `DISP_INTERRUPT_STATUS_CONTINUE*` register has relevant status.
- Lines 3351-3410 add more DC GPU timer start-position fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`. `FLIP` and `FLIP_AWAY` cover D1-D8, while `VREADY` and `V_UPDATE_NO_LOCK` cover D1-D6.
- Lines 3544-4470 define many `*_INTERRUPT_DEST` registers. These route interrupt classes to destinations for DCCG, DMU, DCPG, MMHUBBUB, writeback, DCHUB, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO, HPD, AZ audio, AUX, and DSC. Each field is generally a one-bit destination selector or route bit for a specific interrupt source.
- Lines 4471-4660 switch to the `dce_dc_dmu_dmcub_dispdec` address block and define DMCUB memory region windows. Region 0, 1, 2, 4, 5, 6, and 7 have low/high offset registers plus top-address and enable bits. Region 3 is subdivided into CW0-CW7 base/top/offset windows. Address masks use 29-bit top/base fields (`0x1FFFFFFF`), offset low masks usually start at bit 8 (`0xFFFFFF00`), and high offset fields expose 16 bits.
- Lines 4661-4721 define the start of DMCUB interrupt control: `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, and the first two shifts of `DMCUB_INTERRUPT_STATUS`. Enable and ack fields cover timer0/1, inbox0/1 ready/done, outbox0/1 ready/done, GPINT0-2, and undefined-address fault.

## Control Flow

There is no executable control flow inside this chunk. The control-flow behavior is encoded indirectly by register naming and bit layout:

- Display interrupt status traversal depends on continuation fields such as `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE_MASK` and later `DISP_INTERRUPT_STATUS_CONTINUE*__DISP_INTERRUPT_STATUS_CONTINUE<N>_MASK` bits, usually at bit 31. Interrupt handling code can test these bits to decide whether to inspect the next status register in the chain.
- Interrupt enable, ack, status, and destination groups provide parallel register views. A driver can enable a source, route it to a destination, observe it in a status register, and clear or acknowledge it by writing the corresponding ack/clear bit.
- DMCUB region registers define address-window state; firmware setup code programs offset/base/top/enable fields before DMCUB uses the windows.

## State Model

The macros are stateless, but they describe mutable hardware state:

- Interrupt status registers represent pending hardware events.
- Interrupt clear/ack fields represent write-side state transitions that clear pending events.
- Interrupt enable and destination fields configure whether events are delivered and where they are routed.
- DC GPU timer registers expose latched timing positions and timer read selection.
- DMCUB region registers configure DMCUB-visible memory windows and code window subregions.

The register state is external to this header and lives in the GPU display/DMCUB hardware. The header only fixes field positions expected by the compiled driver.

## Dependencies

This chunk depends on the rest of `dcn_3_0_3_sh_mask.h` for surrounding field definitions and on `dcn_3_0_3_offset.h` for matching register offsets. Direct includes observed in this repository are:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`, which includes this header with `dcn_3_0_3_offset.h` and uses `FD_MASK`/`FD_SHIFT` style expansion for DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`, which includes this header with DCN offsets and uses register/mask macros to build IRQ source metadata.

The macros also rely on common AMD display register-helper conventions: consumers concatenate register and field names to reach `<reg>__<field>_MASK` and `<reg>__<field>__SHIFT`.

## Risks And Maintenance Notes

- Generated-header fragility: hand edits can silently desynchronize field masks from silicon documentation or `dcn_3_0_3_offset.h`.
- Continuation chain correctness is critical. Missing or wrong bit-31 continuation masks could cause interrupt handlers to skip later status registers.
- Some names preserve hardware-spec spelling, including `OCCURED` and `REUEST`. Consumers must use the exact macro names; spelling cleanup would be an API break.
- Region address masks encode alignment and width assumptions. Incorrect shifts or masks could make DMCUB program invalid memory windows or overlap regions.
- The line range begins and ends inside logical register groups, so a merged report must avoid treating the edge groups as complete within this chunk alone.

## Unresolved Cross-Chunk References

- The `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2` register starts before this chunk at lines 2405-2408 with TXA-TXC shift definitions. This chunk only contains TXD-TXG shifts and TXA-TXG masks.
- `DMCUB_INTERRUPT_STATUS` starts at line 4719, but this chunk ends after the timer0/timer1 status shifts at lines 4720-4721. The remaining DMCUB status shifts and masks, including inbox/outbox, GPINT, fault, and any later DMCUB fields, are in the next chunk.
- Whole-file context is needed to map every `DISP_INTERRUPT_STATUS_CONTINUE*` status bit to matching enable/ack controls, because this chunk is only one slice of a much larger generated register map.


### chunk_7be4905aa7ee_0003 lines 4722-7371

# Chunk Research: chunk_7be4905aa7ee_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`  
Line range: 4722-7371

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only: no functions, types, branches, loops, storage definitions, or executable statements. The constants expose bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) for display-core hardware registers used by downstream AMDGPU/DC register access code.

The requested range starts inside the `DMCUB_INTERRUPT_STATUS` register definition, after the `TIMER0` and `TIMER1` shift fields from the previous chunk, and ends inside `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK`, before that register's final stop-select mask in the next chunk. Within the range there are 2067 `#define` entries, mostly balanced as 1033 shifts and 1034 masks.

## APIs and Register Interfaces

The public interface is the macro namespace itself. Downstream code can combine these constants with register helper macros such as field extraction, field composition, or read-modify-write helpers defined elsewhere in the AMDGPU display driver.

Major register groups covered here:

- DMCUB status/control and mailbox fields: interrupt status/type, external interrupt status/context/ack, instruction/data fault addresses, security control, memory control, inbox/outbox base/size/read/write pointers, timer triggers/current/window, scratch registers 0-15, general-purpose interrupt data, low-power wake interrupt enable, memory power control, and processor id.
- MCIF writeback and MMHUBBUB fields: writeback buffer manager software control/status, per-buffer status/address/resolution fields for buffers 1-4, arbitration, SCLK/P-state/self-refresh, VMID, writeback watermarks, warmup configuration/control/base/region, memory power, clock control, soft reset, DMU interface error status, and client unit id.
- VGA/MCIF interface fields: MCIF control, write-combine control, and outstanding counters for phases 0-2.
- DC performance monitor fields: `DC_PERFMON3_*` for MMHUBBUB and `DC_PERFMON4_*` for DCHUBBUB, including counter control, counter state, monitor control, current-value interrupt/misc status, and high/low value registers.
- HDA/Azalia audio fields: codec endpoint index/data for endpoints 0-7, controller clock/DTO/DMA/RIRB/CORB controls, payload capabilities, CRC controls/results, audio memory power state, root codec parameters, channel/resync/power/reset/subsystem/control fields, GTC group offsets, stream index/data for streams 8-15, and input endpoint index/data for input endpoints 0-7.
- DCHUBBUB SDPIF, return path, arbitration, timing, CRC, clock, timeout, FMON, and VM request fields: security levels, memory power, DCC config, CRC controls/values, QoS/watermark controls for sets A-D, VTG controls, soft reset, DCFCLK/hubbub clock control, performance measurement controls, timeout interrupt status, fractional urgent bandwidth, frequency monitor controls, VM context/page table registers for contexts 0-15, default address, fault control/status, and fault address.
- HUBP0 start fields: surface format/address/tiling, primary and secondary viewport coordinates and dimensions for luma/chroma planes, request-size configuration, HUBP control/blank/timeout/underflow fields, HUBP clock control, VM page size config, and DCFCLK/DPPCLK measurement window controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Register comments identify the hardware register or address block.
2. Each register's field shifts are listed first.
3. The corresponding field masks follow.
4. Address block comments partition the macro namespace by hardware block.

The chunk's ordering matters for generated-header review and human navigation, but C preprocessing treats the resulting macro definitions as globally available after inclusion.

## State and Data

This chunk defines compile-time constants representing hardware bit layout, not mutable software state. The encoded hardware state categories include:

- DMCUB firmware/host communication state through inbox/outbox pointers, interrupt status/type bits, GPINT data, scratch registers, timers, and fault registers.
- Display memory and writeback state through MCIF writeback buffer slots, luma/chroma addresses, pitch, resolution, arbitration, P-state, self-refresh, and VMID fields.
- MMHUBBUB/DCHUBBUB power, clock, reset, watermark, QoS, CRC, timeout, and VM translation state.
- Audio controller and codec state through Azalia endpoint, stream, DMA, CRC, payload, power, and codec-parameter bitfields.
- HUBP0 plane-fetch state through surface format, tiling, viewport, request sizing, blank/disable/underflow/timeout, clock gating, and performance measurement fields.

Several fields are full 32-bit values with `0xFFFFFFFFL` masks, especially addresses, pointers, counters, scratch registers, and data payloads. Other fields are packed subfields that require the paired shift and mask constants to avoid corrupting neighboring hardware bits.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Register address macros for these same register names are expected in companion AMD DCN generated headers, commonly `*_offset.h` or related register-list headers.
- Downstream register access code depends on the naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The include guard, file-level generation metadata, and the beginning/end of partially visible register definitions are outside this requested range.
- Hardware semantics are not described here; callers need AMD DCN/DMCUB/HUBBUB/HUBP/HDA programming knowledge or higher-level driver abstractions to know when fields are readable, writable, sticky, clear-on-write, or status-only.

The macro consumers are likely AMDGPU display/DC code paths that program firmware mailboxes, VM contexts, writeback buffers, audio, HUBBUB arbitration, HUBP plane fetch, and display performance counters. This header itself does not include or call those consumers.

## Risks and Edge Cases

- The chunk begins mid-register. `DMCUB_INTERRUPT_STATUS__DMCUB_TIMER0_INT_STAT__SHIFT` and `DMCUB_INTERRUPT_STATUS__DMCUB_TIMER1_INT_STAT__SHIFT` are at lines 4720-4721, immediately before the requested range, while their masks are inside this chunk. A line-range-only consumer will see an incomplete shift/mask pair for the first two status bits.
- The chunk ends mid-register. `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK__HUBP_PERFMON_STOP_SEL_DPPCLK_MASK` is at line 7372, immediately after the requested range, so the stop-select shift is visible but its mask is not.
- Because this is generated hardware data, a single wrong mask or shift can silently program an adjacent hardware bit. There is no local type safety, range checking, or compile-time validation tying a field's shift to its mask.
- Many names are highly repetitive across numbered contexts, buffers, streams, endpoints, and watermark sets. Manual edits or hand-written copies would be error-prone; regeneration from the authoritative register database is safer.
- Full-width masks such as `0xFFFFFFFFL` use a long integer suffix. On unusual C compilation models, signedness and width assumptions are inherited from the broader kernel build environment and helper macros.
- Status and clear fields are adjacent in several control registers, for example fault, timeout, underflow, CRC, memory power, and interrupt registers. Downstream read-modify-write code must preserve write-one-to-clear or sticky-status semantics defined outside this header.
- VM context registers are repeated for contexts 0-15. Any caller indexing contexts indirectly must map context number to the correct register name elsewhere; this header provides only explicit per-context constants.

## Unresolved Cross-Chunk References

- The start of `DMCUB_INTERRUPT_STATUS` is outside this chunk, including the register comment and two timer status shifts.
- The rest of `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` continues after line 7371, at least with the stop-select mask.
- Address-block context before line 4722 likely identifies the DMCUB block containing the initial DMCUB registers; only later address-block comments are visible in this chunk.
- Register offsets, base addresses, instance numbering, and any generated `SRI`, `REG_FIELD`, or `REG_SET` helper tables are not present in this line range.
- Higher-level semantics for DMCUB mailbox protocol, MCIF writeback buffer ownership, MMHUBBUB/DCHUBBUB watermark programming, HDA/Azalia codec handling, VM fault decoding, and HUBP0 plane programming require other chunks or source files.


### chunk_a64b79ab7a8d_0004 lines 7372-9907

# Chunk Research: chunk_a64b79ab7a8d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`  
Line range: 7372-9907

## Scope And Role

This chunk is a generated-style AMD DCN 3.0.3 ASIC register shift/mask header slice. It contains preprocessor constants only: each hardware register field is exposed as paired `__SHIFT` and `_MASK` macros, grouped by comment headers for address blocks and registers. There are no C functions, structs, enums, or runtime statements in this range.

The range starts at the tail of `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` and then covers complete or partial register-mask groups for HUBPREQ/HUBPRET/CURSOR/PERFMON blocks for display pipes 0 and 1, followed by DPP0 top, converter, cursor-converter, scaler, and color-management blocks. It ends inside the `CM0_CM_GAMCOR_RAMA_REGION_14_15` macro group; later gamma correction region groups continue after this chunk.

## APIs And Data Shape

The effective API is the macro namespace consumed by AMD display driver code and generated register tables. The visible macros follow these shapes:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field, usually a 32-bit hex literal with `L` suffix.
- Register grouping comments such as `//HUBPREQ0_DCSURF_SURFACE_PITCH`.
- Address-block comments such as `// addressBlock: dce_dc_dcbubp0_dispdec_hubpreq_dispdec`.

This chunk has 2,108 `#define` entries. Major address blocks visible in the requested range are:

- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: `HUBPREQ0_*` surface pitch, VMID, primary/secondary surface and metadata addresses, surface control, flip control and interrupts, in-use tracking, TTU/QoS, VM aperture/TLB, vblank/flip/nominal timing parameters, delivery, cursor settings, and memory power control/status.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: `HUBPRET0_*` control, memory power, read-line control/value/status, and interrupt fields.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: `CURSOR0_0_*` cursor control, address, size, position, hot spot, stereo, memory power, and DMDATA fields.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` counter, perfmon control, counter state, current value, high/low counter fields.
- `dce_dc_dcbubp1_dispdec_hubp_dispdec`: `HUBP1_*` surface config, address/tiling, viewport, request-size, HUBP control, clock control, VMPG, and measurement-window fields.
- `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, `hubpret`, `cursor0`, and `dcperfmon`: pipe-1 analogues using `HUBPREQ1_*`, `HUBPRET1_*`, `CURSOR0_1_*`, and `DC_PERFMON6_*`.
- `dce_dc_dpp0_dispdec_dpp_top_dispdec`: `DPP_TOP0_*` control, soft reset, CRC, and host-read control fields.
- `dce_dc_dpp0_dispdec_cnvc_cfg_dispdec`: `CNVC_CFG0_*` pixel format, format control, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC, coefficient format, pre-degamma, and pre-realpha fields.
- `dce_dc_dpp0_dispdec_cnvc_cur_dispdec`: `CNVC_CUR0_*` cursor-converter control and color/scale/bias fields.
- `dce_dc_dpp0_dispdec_dscl_dispdec`: `DSCL0_*` scaler coefficient RAM, scale mode/taps, filter ratios/init values, black color, update/autocal, overscan, OTG blanking, recout/MPC size, line-buffer format/memory, memory power, and output-buffer fields.
- `dce_dc_dpp0_dispdec_cm_dispdec`: `CM0_*` color-management control, post-CSC, gamut remap, bias, gamma correction LUT/control, RAMA/RAMB-like gamma correction start/end/offset and region fields. The chunk reaches through region pair `14_15` only.

## Control Flow

There is no executable control flow in this chunk. Driver control flow is indirect: C code includes this header, selects register fields by macro name, and composes register values using shifts and masks. The semantic ordering is still important because consumers and generators rely on stable macro names and address-block grouping matching the companion register-address header and the generated register list structures.

The repeated pipe pattern is visible: pipe 0 uses `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, and `DC_PERFMON5`; pipe 1 uses `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON6`; DPP resources then begin at `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and `CM0`.

## State And Invariants

The state represented here is hardware register field layout, not mutable software state. Important invariants:

- Each field normally has exactly one shift macro and one mask macro. Multi-field registers appear as contiguous sets of shifts followed by matching masks.
- Masks must correspond to the documented shift and field width; for example paired low/high address macros split 32-bit low address fields from 16-bit high address fields, while VMID fields are 4-bit masks.
- Register names encode hardware block and instance. Changing `0`, `1`, `5`, `6`, or DPP/CM/CNVC/DSCL prefixes changes the hardware target and is not a cosmetic rename.
- Primary/secondary, chroma `_C`, metadata, in-use, and earliest-in-use register families must stay aligned across address low/high and VMID fields.
- Power-control/status fields use related but distinct control/status names; control bits such as `*_SDIS`, `*_LS`, `*_DS`, and `*_SHUTDOWN` should not be conflated with status bits.
- The chunk boundary is not semantic: line 7372 continues a macro group from the preceding chunk, and line 9907 stops before `CM0_CM_GAMCOR_RAMA_REGION_14_15` masks are complete and before later gamma-region register groups.

## Dependencies

Direct dependencies are preprocessor inclusion and generated register-access conventions in the AMDGPU display driver. This header is expected to be used together with companion DCN 3.0.3 ASIC register headers in the same directory, especially address headers that define register offsets for the `_sh_mask.h` field masks.

Visible dependent domains include:

- HUBP/HUBPREQ/HUBPRET plane fetch programming: surface addresses, pitches, tiling/request sizing, viewport dimensions, flip timing, TTU/QoS, VM/TLB behavior, cursor fetch, and memory power.
- Cursor and DMDATA handling for both pipe instances.
- DC performance-monitor counter setup and sampling through `DC_PERFMON5_*` and `DC_PERFMON6_*`.
- DPP top-level control, reset, CRC, and host-read behavior.
- Converter/color pipeline programming: pixel format, alpha/color-key handling, pre-CSC, post-CSC, gamut remap, gamma correction LUTs, and scaler/line-buffer setup.

External to this chunk, code usually consumes these macros through AMD display helper macros and register tables that combine an address macro, a shift macro, and a mask macro for read-modify-write operations.

## Risks And Edge Cases

- This file is generated or generator-compatible hardware data. Manual edits risk silent hardware misprogramming even when the C compiler accepts the header.
- A wrong mask/shift pair can corrupt neighboring fields in the same register, especially packed control registers such as flip control, interrupts, perfmon state/control, DPP CRC control, scaler mode, and color-management controls.
- Instance-number mistakes are high risk. Pipe 0 and pipe 1 groups are nearly identical, but `DC_PERFMON5` vs `DC_PERFMON6`, `CURSOR0_0` vs `CURSOR0_1`, and `HUBPREQ0` vs `HUBPREQ1` are distinct hardware instances.
- Address and metadata fields are split across low/high and primary/secondary/chroma variants. Dropping a `_HIGH`, `_C`, or metadata suffix changes the programmed address or plane.
- Some fields are status/readback bits while others are write controls or clear bits. The macro names alone expose the distinction, but this chunk does not include access policy, volatility, or write-one-to-clear semantics.
- The line range begins and ends mid-register-family. Any report that validates completeness must merge with neighboring chunks before judging missing macros.

## Unresolved Cross-Chunk References

- Lines before 7372 contain the start of the `HUBP0_HUBP_MEASURE_WIN_CTRL_DPPCLK` macro group and earlier `HUBP0_*` definitions. This chunk only sees the final `HUBP_PERFMON_STOP_SEL_DPPCLK_MASK` line from that group.
- Lines after 9907 continue `CM0_CM_GAMCOR_RAMA_REGION_14_15` and later gamma correction region pairs such as `16_17`, `18_19`, and beyond.
- The companion address-offset macros for these shift/mask definitions are outside this chunk and likely live in adjacent generated ASIC register headers.
- Driver call sites that use these macros are outside the requested source slice; resolving exact behavioral use requires searching AMD display modules for `HUBPREQ0_*`, `HUBP1_*`, `DSCL0_*`, `CNVC_CFG0_*`, and `CM0_*`.
- Whole-file consistency for repeated pipe/DPP instances requires neighboring chunks that cover other HUBP/DPP/CM instances and the file guard/prologue/epilogue.


### chunk_c4f395c0c35a_0005 lines 9908-12420

# Chunk Research: chunk_c4f395c0c35a_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 9908-12420

## Scope

This chunk is a contiguous slice of the generated AMD DCN 3.0.3 register shift/mask header. It is not executable C; its API is a set of preprocessor constants with the generated contract:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The range starts on the final mask line for `CM0_CM_GAMCOR_RAMA_REGION_14_15`, covers the tail of DPP0 color-management metadata, all visible `DC_PERFMON7`, and the start of DPP1 display-pipe metadata through most of `CM1_CM_GAMCOR_RAMB_REGION_32_33`. The range ends before the final masks for that register group and before the following `CM1_CM_BLNDGAM_*` block.

## APIs And Data Contracts

- `CM0_CM_GAMCOR_RAMA_*` and `CM0_CM_GAMCOR_RAMB_*` macros describe DPP0 gamma-correction RAM A/B region programming. Visible fields cover exponential region LUT offsets, segment counts, per-channel start/end/base/slope controls, and per-channel offsets.
- `CM0_CM_BLNDGAM_*` macros describe DPP0 blend-gamma control, LUT index/data/control, RAM A/B region setup, per-channel offsets, and the same paired-region encoding used by gamma correction.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_DEALPHA`, `CM0_CM_COEF_FORMAT`, and `CM0_CM_CONTROL`-adjacent macros provide smaller color-management controls for HDR multiplier, dealpha behavior, coefficient formatting, and debug indexing.
- `CM0_CM_SHAPER_*` macros describe DPP0 shaper LUT programming: control/status/current mode fields, per-channel offsets and scales, LUT index/data/write mask fields, and RAM A/B start/end/region tables.
- `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_MEM_PWR_CTRL2`, and `CM0_CM_MEM_PWR_STATUS2` expose memory power force/disable/state fields for gamma-correction, blend-gamma, shaper, and 3D LUT memories.
- `CM0_CM_3DLUT_*` macros describe the DPP0 3D LUT interface: mode, bank selection/current state, index/data access, 30-bit data packing, read/write controls, output normalization factors, and per-channel output offsets.
- `DC_PERFMON7_*` macros describe a display performance monitor instance: counter select and state fields for counters 0-7, global perfmon enable/clear/run/clock controls, interrupt status/ack bits, and high/low counter readback fields.
- `DPP_TOP1_*` macros introduce DPP1 top-level control: DPP clock enable, DPP/DISP clock gate disable fields, soft resets for CNVC/DSCL/CM/OBUF, CRC readback/control fields, and host-read rate control.
- `CNVC_CFG1_*` and `CNVC_CUR1_*` macros describe DPP1 input conversion and cursor-color metadata: surface pixel format, alpha-plane enable, format expansion/conversion/bypass/clamp, floating-point scale/bias, color keyer fields, alpha LUT fields, pre-dealpha, pre-realphabet, pre-degamma, and pre-CSC matrix fields.
- `DSCL1_*` macros describe DPP1 scaler state: coefficient RAM tap selection/data, DSCL mode, tap counts, 2-tap controls, manual replicate factors, horizontal/vertical luma/chroma scale ratios and init phases, black color, update/autocal state, overscan, OTG blank windows, recout/MPC geometry, line-buffer format/memory controls, vertical counters, DSCL/LB/LUT memory power controls/status, and OBUF controls.
- `CM1_CM_*` macros begin DPP1 color-management metadata: CM bypass/update state, post-CSC matrices, gamut-remap matrices, CM bias, gamma-correction control/LUT/RAM A/B tables, and gamma-correction memory programming through the partial `CM1_CM_GAMCOR_RAMB_REGION_32_33` group.

These constants are data consumed by register-list and field-list macros in the display driver. They only become a usable register API when paired with matching offsets from `dcn_3_0_3_offset.h`.

## Control Flow And Structure

There is no runtime control flow in this generated header. The meaningful structure is ordered hardware block metadata:

- Lines 9908-10208 finish DPP0 gamma-correction RAM A/B metadata visible from the previous chunk.
- Lines 10209-10674 cover DPP0 blend-gamma control, LUT access, RAM A/B region metadata, and related per-channel curve programming fields.
- Lines 10675-11178 cover DPP0 miscellaneous CM controls, shaper LUT/RAM A/B programming, memory power controls/status, 3D LUT programming, and CM debug access.
- Lines 11179-11316 define the `DC_PERFMON7` block.
- Lines 11317-11381 define DPP1 top-level clock/reset/CRC/host-read fields.
- Lines 11382-11576 define DPP1 CNVC config and cursor color registers.
- Lines 11577-11813 define DPP1 DSCL scaler, line-buffer, memory-power, and output-buffer fields.
- Lines 11814-12420 define the start of DPP1 CM fields through a split gamma-correction RAM B region group.

The repeated region-control pattern is central: many registers encode two regions per 32-bit word. For region registers, low bits hold even-region LUT offset and segment count, while upper bits hold odd-region LUT offset and segment count. Higher-level code can iterate adjacent register addresses and use the same field semantics across RAM A/B and across DPP instances.

## State And Invariants

- Every hardware field is normally represented as a shift constant and a mask constant. Chunk boundaries violate that local completeness at both ends: line 9908 is only a trailing mask for `CM0_CM_GAMCOR_RAMA_REGION_14_15`, and line 12420 is only the first mask in `CM1_CM_GAMCOR_RAMB_REGION_32_33`.
- Masks are 32-bit constants with an `L` suffix; shifts are hexadecimal bit offsets. Field width is implied by the mask.
- Gamma, blend-gamma, and shaper region tables use a consistent four-field layout: region N LUT offset at shift `0x0`, region N segment count at `0xc`, region N+1 LUT offset at `0x10`, and region N+1 segment count at `0x1c`, with masks `0x000001FF`, `0x00007000`, `0x01FF0000`, and `0x70000000`.
- Per-channel curve endpoints are split by color channel (`_B`, `_G`, `_R`) and by semantic value: start, start segment, start slope, start base, end base, end value, end slope, and offset.
- LUT programming state is double-buffered in several places. `*_SELECT`, `*_SELECT_CURRENT`, RAM A/B register families, LUT host selection, write masks, index, and data fields together define which bank is being written and which bank is active.
- Status/current fields such as `CM_GAMCOR_MODE_CURRENT`, `CM_SHAPER_MODE_CURRENT`, `CM_POST_CSC_MODE_CURRENT`, memory power state fields, perfmon interrupt status fields, and scaler update pending fields represent hardware state and are not simple software-owned storage.
- DPP1 blocks mirror DPP0 naming with an instance number in the register prefix (`DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`). Driver tables rely on this naming regularity to use common DPP code for different instances.

## Dependencies

- The primary local dependency is the matching address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`; this chunk only defines field shifts and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes `dcn_3_0_3_sh_mask.h` and builds DCN 3.0.3 DPP register, shift, and mask tables using `DPP_REG_LIST_DCN30(id)` plus `DPP_REG_LIST_SH_MASK_DCN30(__SHIFT)` and `DPP_REG_LIST_SH_MASK_DCN30(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.h` names the register-list and field-list macros that select these generated constants for CM, CNVC, DSCL, and DPP_TOP programming.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp_cm.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/dpp/dcn30/dcn30_dpp.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dcn30/dcn30_cm_common.c` contain the runtime register operations that use these fields with `REG_SET`, `REG_SET_2`, `REG_SET_4`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dcn10/dcn10_ipp.h` supplies older/common IPP/CNVC register-list patterns that match the `CNVC_CFG*` and `CNVC_CUR*` portions of this chunk.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c` also includes the DCN 3.0.3 offset and shift/mask headers, though this visible chunk is mostly DPP/CM/DSCL metadata rather than DMUB register metadata.
- Semantic values for pixel formats, transfer functions, CSC/gamut matrix modes, LUT modes, scaler modes, color-key behavior, memory-power policies, and perfmon event selection are external to this generated header.

## Risks

- Boundary risk: the first and last register groups are incomplete inside this chunk. A per-file merger must combine adjacent chunk reports before validating shift/mask pairing for `CM0_CM_GAMCOR_RAMA_REGION_14_15` and `CM1_CM_GAMCOR_RAMB_REGION_32_33`.
- Generated-header drift risk: these constants are hardware ABI data. A wrong mask or shift can compile cleanly while silently programming an adjacent hardware field.
- Instance-copy risk: DPP0 and DPP1 blocks are intentionally repetitive. Generator or manual copy errors are hard to detect because names differ mainly by instance prefix.
- Region-table risk: curve code iterates through sequential region registers. Missing or mismatched region start/end addresses or masks can corrupt LUT segmentation across many regions, not just one field.
- Bank-selection risk: gamma, blend-gamma, shaper, and 3D LUT programming relies on RAM A/B selection and current-state fields. Incorrect masks can cause writes to the active bank or leave software reading stale current-state bits.
- Memory-power sequencing risk: power force/disable/state fields for CM, DSCL, LB, LUT, and OBUF memory interact with `REG_WAIT` and deferred register writes in runtime code. Bad metadata can hang waits or access powered-down memory.
- Scaler geometry risk: DSCL ratios, init phases, taps, recout sizes, overscan, blanking, and line-buffer partition fields jointly define image sampling. Mask errors here can produce visible corruption rather than a clean failure.
- Perfmon latch/ack risk: `DC_PERFMON7` has status and ack bits packed near counter-value fields. Read/modify/write mistakes can clear interrupts or read the wrong counter lane.

## Unresolved Cross-Chunk References

- The shift definitions and earlier masks for `CM0_CM_GAMCOR_RAMA_REGION_14_15` are in the previous chunk; this chunk starts with only its final `REGION15_NUM_SEGMENTS_MASK`.
- The final masks for `CM1_CM_GAMCOR_RAMB_REGION_32_33` and the following `CM1_CM_BLNDGAM_*` block are in the next chunk.
- Earlier DPP0 CM setup before `CM0_CM_GAMCOR_RAMA_REGION_14_15`, including the beginning of the `CM0_CM_GAMCOR_RAMA_*` table and upstream CM control fields, is outside this range.
- Later DPP1 blend-gamma, shaper, memory power, 3D LUT, and any following DPP1/DC_PERFMON blocks are outside this range.
- Register offsets, generated source database provenance, enum values, and the runtime sequencing rules for programming color pipelines, scaler state, memory power, and perfmon counters are external to this chunk.


### chunk_08003a4d310a_0006 lines 12421-14932

# Chunk Research: chunk_08003a4d310a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 12421-14932

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only; there are no functions, types, runtime branches, or local storage. The visible API is the macro naming contract used by AMD display register helpers: `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<INSTANCE>_<REGISTER>__<FIELD>_MASK`.

The range starts in the tail of `CM1_CM_GAMCOR_RAMB_REGION_32_33`, containing only the final mask definitions for gamma-correction RAMB regions 32 and 33. It ends inside `OTG0_OTG_GLOBAL_SYNC_STATUS`, after the `VUPDATE_INT_STATUS__SHIFT` macro and before the remaining global-sync shifts and masks.

## APIs And Data Defined

- Defines 2,127 macros total: 1,067 `__SHIFT` macros and 1,060 `_MASK` macros. The imbalance is expected from chunk boundaries: the first lines are mask-only tail definitions and the final block is shift-only partial content.
- Covers 349 generated comment lines, including register comments and address-block markers.
- Continues `CM1` color-management macros for blend-gamma (`CM_BLNDGAM`) control, LUT indexing/data/control, RAMA/RAMB start/end/offset fields, and repeated region-pair descriptors for regions 0-33. Region-pair descriptors pack LUT offsets and segment counts for two regions per register.
- Defines `CM1` HDR multiplier, memory power control/status, dealpha, coefficient format, shaper control, shaper offsets/scales, shaper LUT access, shaper RAMA/RAMB start/end/region fields, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offsets, and test-debug index/data macros.
- Defines `DC_PERFMON8` and `DC_PERFMON9` performance-monitor macros for counter control, counter state, perfmon enable/mode, current-value interrupt status/clear/ack fields, and high/low count registers.
- Defines OPP formatter/output blocks for instances 0 and 1: `FMT0`/`FMT1` clamp, dynamic expansion, format control, bit-depth/dither controls, 4:2:0 memory mapping, 4:2:2 control; `DPG0`/`DPG1` test-pattern generator controls, ramp, dimensions, colors, offsets, and status; `OPPBUF0`/`OPPBUF1` buffering and 3D parameters; `OPP_PIPE0`/`OPP_PIPE1` pipe control; and `OPP_PIPE_CRC0`/`OPP_PIPE_CRC1` CRC control/mask/result macros.
- Defines OPP top-level and DSC remap macros: `OPP_TOP_CLK_CONTROL`, `OPP_ABM_CONTROL`, and `DSCRM0`/`DSCRM1` DSC forward configuration.
- Defines ODM input macros for `ODM0` and `ODM1`: global control, data-source select, data-format control, bytes per pixel, width control, input clock control, memory config, and spare register fields.
- Starts the `OTG0` timing-generator block, covering horizontal/vertical totals and syncs, vertical-total min/max/mid/control, interrupt status, triggers A/B, force-count, flow control, stereo control/status, pixel readback, position/frame counters, update lock, double buffering, master enable, blank color, vertical interrupts 0-2, CRC windows/data/signature masks, static screen control, 3D structure control, GSL vsync gap, master update mode, clock control, vstartup/vupdate/vready params, and the beginning of global sync status.

## Control Flow

There is no direct control flow in this chunk. At runtime these constants are consumed by AMDGPU DC register-access helpers and generated register tables. The implicit flow is:

1. Driver code selects the DCN 3.0.3 register definitions for the active ASIC.
2. Higher-level display code computes field values for color management, formatter/output, ODM, OTG, CRC, interrupts, or performance monitoring.
3. Register helpers combine companion register offsets with this chunk's shifts and masks to write or read MMIO fields.
4. Hardware state changes in the display pipeline according to those packed register writes, or status is decoded from register reads.

## State And Data Effects

- The header declares no variables and mutates no software state.
- Constants indirectly affect hardware state. Wrong masks or shifts can silently program the wrong bit positions while still compiling.
- `CM1` macros represent color pipeline state: blend-gamma curves, shaper curves, 3D LUT data, HDR scaling, alpha handling, coefficient formats, and memory power controls.
- `FMT`, `DPG`, `OPPBUF`, `OPP_PIPE`, `DSCRM`, and `ODM` macros represent output-pixel formatting, test pattern generation, buffering, DSC forwarding, output stream composition, CRC capture, and pipe-top clock behavior.
- `OTG0` macros represent timing-generator state: scan timings, trigger events, stereo/interlace behavior, vertical interrupts, CRC windows, blank color, static-screen detection, global sync, clock/reset, and update locking.
- Several fields are status, clear, ack, pending, busy, force, override, or enable bits. Consumers must preserve hardware-specific read/write semantics that are not encoded in the macro names alone.

## Dependencies

- Depends on companion DCN 3.0.3 register-offset headers that define the MMIO addresses matching these register names.
- Depends on AMDGPU DC register helper macros that expect paired shift/mask symbols and the generated naming convention used here.
- Depends on hardware register database generation; this file does not validate access type, legal enum values, reset values, or field dependencies.
- Depends on higher-level DC color-management code for interpreting blend-gamma, shaper, and 3D LUT formats and legal programming sequences.
- Depends on OPP/ODM/OTG driver code for sequencing clock/reset, update locks, timing changes, CRC capture, vertical interrupts, and performance-monitor setup.

## Risks And Invariants

- Manual edits are high risk because this is hardware ABI data. A one-bit mask or shift error can compile cleanly and corrupt display programming.
- Most complete register fields should have a matched `__SHIFT` and `_MASK`; apparent mismatches in this chunk come from line-range boundaries, not necessarily from the full file.
- Repeated instance blocks such as `FMT0`/`FMT1`, `DPG0`/`DPG1`, `OPPBUF0`/`OPPBUF1`, `ODM0`/`ODM1`, and `DSCRM0`/`DSCRM1` must remain synchronized unless the ASIC register database intentionally diverges them.
- Region-pair LUT macros encode paired offsets and segment counts in one register. Mixing region numbers, RAMA/RAMB halves, or RGB channel fields can corrupt gamma/shaper curve programming.
- Interrupt and event fields in `OTG0` and `DC_PERFMON*` are behaviorally sensitive. Incorrect clear/ack/status masks can drop events, leave interrupts asserted, or report stale timing/performance state.
- Power, clock, reset, and memory-control fields are sensitive to ordering. The masks alone do not encode required wait loops, busy checks, or safe update windows.
- Several masks use high bits of 32-bit registers, including CRC pending bits and control/status fields. Consumers should use unsigned-width-safe bit operations.

## Unresolved Cross-Chunk References

- Lines before 12421 contain the start of `CM1_CM_GAMCOR_RAMB_REGION_32_33`, including its comment and shift definitions.
- Lines after 14932 contain the rest of `OTG0_OTG_GLOBAL_SYNC_STATUS`, including additional global-sync shift fields and the mask definitions for the register.
- Companion address/offset definitions are outside this chunk and likely in related generated DCN 3.0.3 register headers.
- Exact call sites and programming sequences for CM1 LUT loading, OPP/FMT setup, ODM routing, OTG timing updates, CRC capture, vertical interrupts, and perfmon operation are outside this chunk.
- Legal values for mode/select fields, LUT formats, bit-depth modes, dither controls, data-source selectors, stereo/interlace modes, interrupt types, CRC selectors, and timing modes are not defined here and must be resolved from hardware documentation or higher-level driver enums.


### chunk_c5de1e7b1239_0007 lines 14933-17348

# Chunk Research: chunk_c5de1e7b1239_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 14933-17348

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It contains preprocessor constants only: each register field is exposed as a `__SHIFT` macro and a matching `__MASK` macro. There are no C functions, structs, runtime branches, or direct register accesses in this range.

The chunk starts in the middle of `OTG0_OTG_GLOBAL_SYNC_STATUS`, then finishes the visible tail of OTG0 output timing generator definitions. It then covers the full visible `dce_dc_optc_otg1_dispdec` block, OPTC miscellaneous controls, two DC performance monitor blocks, DIO I2C/DDC registers, DIO clock/power/reset controls, HPD0/HPD1 hot-plug registers, DP AUX0 control/status/PHY/GTC-sync registers, and ends partway through DP AUX1 at `DP_AUX1_AUX_INTERRUPT_CONTROL`.

## APIs and Macro Surface

The public interface in this chunk is the macro namespace consumed by AMDGPU display code through register helper macros. Each field has this shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Important register groups exposed here:

- `OTG0_*`: tail definitions for global sync status, master update lock, GSL control/windows, VUPDATE keepout, global update controls, DRR timing controls, DTO constants, DSC start position, pipe update status, and spare register.
- `OTG1_*`: full timing generator field set for horizontal/vertical totals, blanking, sync, triggers A/B, force-count, flow control, stereo, interlace, status/readback, counters, snapshots, interrupts, update locking, double buffering, blank color, vertical interrupts, CRC windows/data, static screen detection, 3D structure, GSL, master update mode, clock control, startup/update/ready parameters, global sync, DRR, DTO, request control, DSC, pipe update, and spare register.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_*`, `OPTC_MISC_SPARE_REGISTER`: shared OPTC selection, clock, ODM memory power, and spare fields.
- `DC_PERFMON10_*` and `DC_PERFMON11_*`: performance counter event selection, counted value selection, increment/run modes, interrupt control/ack bits, counter state multiplexing, read selectors, high/low counter values, and current-value interrupt status.
- `DC_I2C_*`: software I2C control, arbitration between SW/DMCU users, interrupt status/ack/mask fields for SW and DDC engines, SW/HW status, DDC1/DDC2 speed/setup, transaction descriptors, data window, EDID-detect control, and read-request interrupt fields.
- `DIO_*` and `DIG_SOFT_RESET`: scratch registers, DIO memory power status/control, DIO/DIG/AFMT/TMDS clock gates, power-management reset/busy fields, front-end/back-end soft resets for DIGA through DIGG, HDMI RX status timer, and generic interrupt message/clear.
- `HPD0_*` and `HPD1_*`: hot-plug detect sense/status, interrupt ack/polarity/enable, RX interrupt handling, connection timers, fast-training delays/enables, and toggle filter delays.
- `DP_AUX0_*`: AUX enable/reset/mode/HPD selection, SW transaction control, AUX register arbitration, interrupt controls, SW/LS status, SW/LS data FIFOs, DPHY TX/RX timing/status controls, GTC sync control/error/controller/status, and AUX PHY wake control.
- `DP_AUX1_*`: beginning of the second AUX block, covering AUX control, SW control, arbitration, and the first part of interrupt control.

## Control Flow

There is no executable control flow in this chunk. Control behavior is implicit in the hardware state machines represented by register fields:

1. OTG fields describe display timing programming and status observation: totals, blanking, sync pulses, trigger routing, interlace/stereo state, vertical interrupts, CRC capture, static screen detection, update locks, and DRR/VUPDATE sequencing.
2. OPTC/ODM/DIO fields configure shared display output routing, clock gates, memory light-sleep controls, soft resets, and power-management state.
3. I2C/DDC fields model a transaction sequence: request register ownership, program DDC speed/setup and transaction slots, write/read data, start with `DC_I2C_GO`, then observe/ack done, abort, timeout, NACK, EDID-detect, or read-request interrupt fields.
4. HPD fields model hot-plug detection: enable HPD, configure debounce/toggle/fast-train timers, observe sense/status bits, and ack HPD or RX interrupts.
5. DP AUX fields model AUX ownership and transaction flow: enable/reset AUX, arbitrate SW or DMCU register access, program SW or link-service requests, inspect done/timeout/overflow/NACK/error states, tune AUX DPHY timing, and manage GTC synchronization and PHY wake state.

Any actual sequencing, polling, delay, lock, or interrupt handling is implemented outside this header by code that writes/reads the registers using these constants.

## State

This chunk defines constants for state stored in display hardware registers. It does not allocate memory or mutate software state.

Visible hardware state categories include:

- Timing state: OTG totals, blanking ranges, sync positions, current HV positions, frame/VF counts, field/stereo status, snapshot status, and DRR-selected totals.
- Update/lock state: OTG update lock, global/master update lock, double-buffer enable/update-pending bits, VSTARTUP/VUPDATE/VREADY events, VUPDATE no-lock state, and pipe update pending flags.
- Interrupt state: OTG vertical/global/DRR interrupts, perfmon counter interrupts, I2C/DDC interrupts, HPD/RX interrupts, HDMI RX status timer, generic DIO interrupts, and AUX SW/LS/GTC sync interrupts.
- Counter/diagnostic state: CRC data and masks, perfmon counter values/state, pixel data readback, scratch registers, AUX TX/RX state, and GTC sync controller state.
- Power/clock/reset state: OPTC and DIO clock gates, ODM/DIO memory power controls/status, DIG soft reset fields, and DIO power-management reset/busy fields.
- Link/sideband state: I2C/DDC transaction/status fields, HPD status/timers, AUX data windows, AUX DPHY timing/status, and AUX GTC sync status.

Many fields are single-bit control/status bits, while packed fields commonly use 2-bit, 3-bit, 5-bit, 8-bit, 10/11/15/16-bit, or full 32-bit masks. Several status/ack/clear naming patterns indicate write-one-to-clear or ack-style hardware semantics, but those semantics are not encoded by the macros themselves.

## Dependencies

This header slice depends on the surrounding generated AMD register header ecosystem:

- Register address macros are expected to come from companion address headers for `dcn_3_0_3`, not from this `_sh_mask.h` file.
- Callers normally combine these `__SHIFT` and `_MASK` definitions with AMDGPU/DC register helper macros such as field pack/extract/read/write helpers elsewhere in the driver.
- The chunk assumes the same generated naming scheme as adjacent DCN register headers: register instance prefixes such as `OTG0`, `OTG1`, `HPD0`, `HPD1`, `DP_AUX0`, and `DP_AUX1` must align with address definitions and runtime instance mapping.
- Hardware block ownership is external: OPTC/OTG, DIO, HPD, AUX, DMCU, and perfmon driver code must decide when fields may be programmed and how to serialize access.
- The semantics of enumerated field values are not present here; they must come from hardware specs, driver code, or adjacent generated documentation.

## Risks and Edge Cases

- The chunk boundaries split registers. Line 14933 starts after the first `OTG0_OTG_GLOBAL_SYNC_STATUS` shift definitions, and line 17348 stops before the rest of `DP_AUX1_AUX_INTERRUPT_CONTROL` and following AUX1 status fields. A per-file analysis must merge adjacent chunks for complete register definitions.
- Similar registers across instances are easy to mix up. `OTG0`/`OTG1`, `HPD0`/`HPD1`, and `DP_AUX0`/`DP_AUX1` have parallel fields but different register instances; using the wrong prefix can program the wrong hardware block.
- Several macros contain repeated words from generated names, such as `*_MASK_MASK` for fields whose field name ends in `MASK`. This is expected but can confuse manual searches and code generation.
- Some fields share the same bit position and mask under alternate names. For example, AUX arbitration exposes request and pending aliases for SW/DMCU ownership. Consumers must understand whether a name is command-like or status-like before writing it.
- Ack, clear, status, and interrupt-enable fields coexist in the same register definitions. Incorrect read-modify-write handling could clear pending hardware events or leave interrupts masked/unmasked unexpectedly.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use `L` suffixes. Code using signed intermediate types or narrow integer types could mishandle these values.
- Packed timing fields often use 11-bit or 15-bit masks. Values derived from display modes must be range-checked by callers; these macros do not prevent truncation.
- Power, clock gate, and reset fields are safety-sensitive. The header does not encode ordering constraints around enabling clocks, forcing light sleep, asserting DIG resets, or accessing AUX/I2C while blocks are powered down.
- Perfmon and AUX status registers include many status/ack pairs. Polling loops and interrupt handlers in other files must avoid races between status reads and ack writes.

## Unresolved Cross-Chunk References

- The complete `OTG0_OTG_GLOBAL_SYNC_STATUS` definition begins before line 14933, including earlier `VSTARTUP` and `VUPDATE` shift macros.
- The complete `DP_AUX1_AUX_INTERRUPT_CONTROL` definition continues after line 17348, followed by AUX1 status/data/DPHY/GTC fields that likely mirror `DP_AUX0`.
- Register address definitions for every macro in this chunk are outside this file or outside this line range.
- Driver call sites that consume these fields are outside the chunk; this report cannot determine which macros are actually used by DCN 3.0.3 runtime paths.
- Enumerated meanings for fields such as trigger source selections, clock selections, perfmon event selections, AUX controller states, and I2C status codes are not defined here.
- Adjacent chunks are needed to confirm whether the same pattern continues for additional OTG, HPD, AUX, or DIO instances beyond those visible here.


### chunk_27735b122637_0008 lines 17349-19745

# Chunk Research: chunk_27735b122637_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 17349-19745

## Scope

This chunk is part of a generated AMD DCN 3.0.3 ASIC register shift/mask header. It contains preprocessor constants only: each register field is represented as a `__SHIFT` bit offset and a matching `_MASK` value. There are no functions, structs, runtime branches, or direct register accesses in this slice.

The range starts in the final mask definitions of `DP_AUX1_AUX_INTERRUPT_CONTROL`, then covers the rest of the `DP_AUX1` AUX/I2C-related field masks visible here. It then covers full or partial display I/O blocks for DIG instance 0 and DIG instance 1:

- `DP_AUX1_*` AUX channel status, data, DPHY, GTC sync, and PHY wake fields.
- `VPG0_*`, `AFMT0_*`, `DME0_*`, `DIG0_*`, and `DP0_*` register fields.
- `VPG1_*`, `AFMT1_*`, and the start of `DME1_*`.

## APIs and Macro Surface

The "API" exposed by this header is the macro naming contract consumed by AMD display register helper macros such as `REG_UPDATE`, `REG_GET`, and generated register-list initializers elsewhere in the driver. This chunk contributes masks and shifts for the following hardware areas:

- `DP_AUX1_AUX_*`: software AUX transactions, link-service AUX transactions, byte data windows, AUX DPHY TX/RX timing and status, AUX GTC sync control/status/error handling, and AUX PHY wake arbitration.
- `VPG0_*` and `VPG1_*`: generic stream packet access/data registers, frame-update and immediate-update controls for generic packet slots 0-14, generic packet status, memory power controls, ISRC packet access/data, and MPEG infoframe payload fields.
- `AFMT0_*` and `AFMT1_*`: audio formatter controls for HDMI/DP audio packet layout, channel enables, audio infoframe payload fields, IEC 60958 channel-status words, audio CRC control/result, generated ramp/test audio controls, FIFO/status acknowledgement bits, audio packet send/update bits, audio source selection, and AFMT memory power controls.
- `DME0_*` and partial `DME1_*`: metadata engine controls, including HUBP requestor ID, engine enable, stream type, double-buffer pending/taken status and clear/disable bits, plus memory power state fields.
- `DIG0_*`: digital front end, output CRC, clock/test/random pattern, FIFO status, HDMI metadata/audio/video/infoframe/generic packet controls, HDMI ACR values/status, AFMT/backend enable, TMDS controls, lane enable, version, and force-disable fields.
- `DP0_*`: DisplayPort link, pixel format, MSA timing/colorimetry/misc fields, stream control, DPHY training/scrambler/CRC/PRBS/fast-training fields, secondary-data/audio/timestamp/metadata packet controls, MST/MSE slot allocation fields and statuses, DSC-related fields, ALPM, and generic stream packet controls/status.

The macros are plain constants and do not impose type safety. Correct use depends on pairing the relevant register address macro from the matching offset/address header with the field mask/shift macro from this file.

## Control Flow

There is no C control flow in this chunk. Operational control flow is implicit in how driver code will use these definitions:

- Software programs hardware by reading or writing a register address from a companion offset header, then using these `__SHIFT`/`_MASK` constants to encode or decode fields.
- Many status/control pairs imply polling or acknowledge flows, for example AUX `*_DONE`, `*_REQ`, timeout/error bits and ACK fields; VPG generic packet update and pending bits; AFMT FIFO overflow/change ACK bits; HDMI/DP packet update controls; DP training/status bits; DME double-buffer pending/taken/clear fields.
- Frame-update versus immediate-update macros in VPG blocks indicate two update paths for packet data: deferred update synchronized to a frame boundary or immediate update with pending-status tracking.
- DP0 and HDMI/DIG0 field groups describe hardware sequencing surfaces for link setup, stream enable, packet transmission, CRC capture, training, and audio clock recovery, but the actual sequencing is implemented outside this header.

## State

This file chunk does not own state, but its constants describe several hardware state surfaces:

- AUX state: SW/LS/GTC transaction completion, request status, receive timeout/overflow/invalid symbol/start/stop conditions, reply byte count, arbitration state, GTC lock acquisition/loss/error status, and PHY wake pending/ack state.
- Packet generator state: VPG generic lock/conflict status, update-pending bits for generic packets, ISRC/MPEG payload bytes, and memory power status.
- Audio formatter state: audio enable/HBR status, FIFO overflow, audio enable change, CRC done/result, channel layout/status payloads, generated ramp parameters, and memory power status.
- Metadata engine state: metadata engine enable, stream type, HUBP requestor ID, double-buffer pending/taken/clear, disable, and memory power force/disable/state/default-low-power settings.
- DIG/HDMI/DP state: stream enable/start fields, CRC enable/result/status, FIFO state, HDMI infoframe/generic packet/update controls, ACR values/status, TMDS encoding/control state, DP link/video/training/secondary packet/MST/DSC/ALPM state.

Because this is a generated mask header, any incorrect constant changes would not fail locally in this file; failures would surface as incorrect MMIO bitfield programming at runtime.

## Dependencies

This chunk depends on the generated register naming convention used throughout AMD DC:

- Companion offset/address headers define the register addresses, for example `regDP_AUX1_*`, `regVPG0_*`, `regAFMT0_*`, `regDME0_*`, `regDIG0_*`, `regDP0_*`, `regVPG1_*`, `regAFMT1_*`, and `regDME1_*`.
- AMD display code uses macro families such as `SR`, `SRI`, `REG_FIELD`, `REG_UPDATE`, `REG_GET`, and block-specific `*_SF` helpers that expect these exact suffixes.
- The hardware layout is DCN 3.0.3-specific. Similar field names exist in other generated ASIC headers, but masks/shifts can differ by generation or instance.
- Register fields in this chunk are grouped by display pipeline/DIO instance. Code using instance 0 versus instance 1 definitions must match the correct register address block and object instance.

## Risks

- The chunk begins mid-register: lines 17349-17351 are only the final masks for `DP_AUX1_AUX_INTERRUPT_CONTROL`; the matching shifts and earlier masks are in the previous chunk. A merged report must not treat this chunk as the full definition of that register.
- The chunk ends mid-register: line 19745 includes only `DME1_DME_MEMORY_CONTROL__DME_MEM_PWR_FORCE_MASK`; remaining masks for `DME_MEM_PWR_DIS`, `DME_MEM_PWR_STATE`, and `DME_MEM_DEFAULT_MEM_LOW_POWER_STATE` appear after the requested range.
- Macros with nearly identical names across instances (`VPG0`/`VPG1`, `AFMT0`/`AFMT1`, `DME0`/`DME1`) are easy to mix if register-list construction does not preserve the same instance index.
- Status and acknowledge fields share registers in several blocks. Incorrect writes using raw masks rather than read-modify-write helpers may clear or acknowledge hardware status unexpectedly.
- Some fields are full-width masks such as `0xFFFFFFFFL`, while others are sparse or single-bit. Callers must not assume contiguous field width except as encoded by the mask.
- Generated headers are not self-validating. Any hand edit, stale generation, or mismatch with the offset header can produce silent runtime hardware programming defects.

## Unresolved Cross-Chunk References

- Previous chunk: contains the start of `DP_AUX1_AUX_INTERRUPT_CONTROL`, including its field comments and shift definitions before the final masks at this chunk's first three lines.
- Next chunk: contains the rest of `DME1_DME_MEMORY_CONTROL` masks and begins the `dce_dc_dio_dig1_dispdec` block with `DIG1_DIG_FE_CNTL`.
- Later chunks are needed to cover the rest of DIG1/DP1 and any additional DIO instances, which are expected to mirror much of the DIG0/DP0 structure visible here.
- Earlier chunks define global DCCG, GPIO, HPD/AUX, and address-block context that may explain how these DIO register fields are powered, clocked, or muxed.


### chunk_57e4b473fd38_0009 lines 19746-22126

# Chunk Research: chunk_57e4b473fd38_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 19746-22126

## Scope

This chunk is a generated AMD DCN 3.0.3 register shift/mask header slice. It starts at the tail of `DME1_DME_MEMORY_CONTROL`, then defines most of the `DIG1` display encoder, HDMI/TMDS, `DP1` DisplayPort, DCIO/UNIPHY, panel power/backlight, and DC GPIO field macros. It ends inside `DC_GPIO_PULLUPEN`, after only the first few pull-up enable shifts.

The file content in this range is pure preprocessor data. Every visible API is a `#define` in the generated `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK` style, separated by address-block and register comments. There are no functions, structs, enums, storage definitions, or executable C statements.

## APIs And Data Defined

- The opening three lines complete `DME1_DME_MEMORY_CONTROL` masks for DME memory power disable, power state, and default low-power state. The matching register comment and shift definitions are before this chunk.
- `addressBlock: dce_dc_dio_dig1_dispdec` defines `DIG1` front-end and HDMI/TMDS display encoder fields. Major groups include `DIG1_DIG_FE_CNTL`, output CRC controls/results, clock/test/random patterns, FIFO status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI double-buffer control, ACR CTS/N programmed and status values, AFMT audio clock, back-end enable/source/mode/HPD selection, TMDS sync/control/DC-balance/test-generation controls, DIG version, lane enables, and forced DIG disable.
- The HDMI generic packet API covers packets 0-14 across several registers. `DIG1_HDMI_GENERIC_PACKET_CONTROL0` handles send/continuous/line-reference/update-lock bits for packets 0-7; `CONTROL6` covers packets 8-14; `CONTROL5` exposes immediate-send and pending bits for packets 0-14; `CONTROL1` through `CONTROL4` and `CONTROL7` through `CONTROL10` hold per-packet line numbers and DB-pending status.
- `addressBlock: dce_dc_dio_dp1_dispdec` defines `DP1` link, stream, PHY, secondary-data-packet, MST/MSE, MSO, DSC, ALPM, and GSP fields. Major groups include link status/training, pixel format, MSA misc/timing/VBID, stream enable/defer/status/interrupt, steering FIFO overflow/ack, video M/N generation, link framing, DPHY FEC/bypass/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls and status, secondary packet enables and framing, audio M/N/readbacks, packet coding/priority/version, MSE rate/slot allocation/status, MSO secondary packet enables, DSC mode/slice width, GSP8-GSP11 line/send controls, and GSP double-buffer status.
- `addressBlock: dce_dc_dcio_dcio_dispdec` defines shared DCIO controls: generic A/B clock routing, DCIO clock gate disable, ref-clock output selection, UNIPHYA/UNIPHYB link and channel crossbar controls, write-command delays, pin strap readouts, LVTMA power sequencing and state/readback/delays, backlight PWM controls and update lock, GSL genlock/swaplock pad controls, and soft reset bits for UNIPHYA-G, DSYNCA-G, DCRXPHY, and ZCAL.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec` defines GPIO-facing register fields. It covers generic GPIO A-G mask/output-enable/output-state/readback fields; DDC1, DDC2, and DDCVGA clock/data mask, pull/powerdown, receive, AUX-pad mode/polarity, hardware powerdown, strength, A/EN/Y fields; genlock and swaplock GPIO mask/A/EN/Y fields; HPD mask, RX HPD, HPD1-6 A/EN/Y fields and Schmitt/slew/spare/select controls; power-sequence GPIO BLON/DIGON/ENA_BL mask/A/EN/Y fields; pad strength registers; `PHY_AUX_CNTL`; TX12 enable; AUX control registers 0-2; and the start of RX enable and pull-up enable maps.
- The chunk contains 2,180 `#define` lines by local count. The largest visible groups are HDMI generic packet controls, DP secondary packet/GSP controls, GPIO mask/control groups, AUX controls, and HPD/power-sequence GPIO groups.

## Control Flow

There is no local control flow. Runtime behavior is determined by DCN display driver code that includes this header and uses the constants with register access helpers.

The effective flow is external: DC driver code chooses when to program HDMI, DP, DCIO, UNIPHY, panel power, backlight, AUX/DDC, HPD, and GPIO registers. This chunk supplies compile-time bit positions and masks used to compose read/modify/write operations. Status and ack fields visible here imply polling or interrupt/ack flows outside the chunk, for example HDMI error ack/status, DIG FIFO error ack, DP stream disable ack, DP steering/TU overflow ack, DPHY CRC/fast-training status, MSE update pending, GSP send pending/deadline missed, backlight update pending, and HPD/GPIO receive states.

## State And Data Effects

- The macros define no software storage and mutate no state by themselves.
- When consumed by register helpers, the constants affect hardware state for display link setup, packet emission, audio timing metadata, link training diagnostics, panel sequencing, backlight PWM, clock routing, GPIO pad modes, AUX/DDC behavior, HPD detection, and physical-layer reset/gating.
- HDMI fields can change metadata packet generation, infoframe scheduling, ACR audio clock regeneration, AVMUTE/general-control behavior, deep color/scrambling, TMDS test/control characters, and double-buffer updates.
- DP fields can change link framing, stream enable state, pixel format, M/N timing, FEC, DPHY training/test/CRC modes, secondary data packet scheduling, MST slot allocation, MSO stream setup, DSC parameters, ALPM, and generic secondary packet handling.
- DCIO/UNIPHY fields can change physical link enable, lane crossbar mapping, channel inversion, pixel-valid reset, write command delays, and block soft resets.
- GPIO/AUX/DDC/HPD fields can change pin masking, drive enable, readback routing, pull-up/pull-down and powerdown behavior, pad strength, receiver enablement, spike rejection, slew/compensation/bias settings, and HPD input interpretation.

## Dependencies

- These macros are meaningful only with matching DCN 3.0.3 register address definitions from neighboring generated ASIC register headers. This chunk does not define MMIO offsets.
- Consumers depend on AMD display register helper conventions that pair `REG_FIELD__SHIFT` and `REG_FIELD_MASK` definitions with generated register lists and helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or related bitfield macros. Those helpers and use sites are outside the requested range.
- The generated names assume the encompassing include guard and file-level include context from earlier in `dcn_3_0_3_sh_mask.h`.
- The `DIG1` and `DP1` names are instance-specific. Other DIG/DP instances are expected to appear in adjacent chunks or sibling generated headers; code that maps logical links to physical instances depends on those parallel definitions being consistent.
- The field names encode HDMI, DisplayPort, DSC, MST/MSO, AUX/DDC, HPD, panel power sequencing, and GPIO hardware concepts, but this chunk contains no protocol constants or validation logic.
- Many macros have high-bit masks such as `0x80000000L`; consumers implicitly depend on the generated `L` suffix and compiler/preprocessor treatment remaining compatible with the rest of the AMDGPU DC register infrastructure.

## Risks And Invariants

- Boundary risk: line 19746 begins mid-register. A parser or merged report must join it with the preceding `DME1_DME_MEMORY_CONTROL` shift definitions and the register comment.
- Boundary risk: line 22126 ends inside `DC_GPIO_PULLUPEN`. Only `DC_GPIO_GENERICA_PU_EN`, `GENERICB_PU_EN`, and `GENERICC_PU_EN` shifts are visible in this chunk; the remaining pull-up shifts and all masks are in the next chunk.
- Bitfield integrity is the main invariant. Each mask must match its shift and intended field width. A one-bit error can corrupt neighboring hardware fields during read/modify/write operations and may only surface as display link, audio, HPD, AUX/DDC, or panel power failures.
- Several register names naturally create double `MASK_MASK` symbols, such as fields named `*_MASK` inside `*_MASK` registers. Tooling must treat these as generated macro names, not as accidental duplication.
- Ack, pending, status, and clear fields must not be treated as ordinary retained configuration bits by consumers. Examples include HDMI DB taken clear, DP stream disable ack, FIFO error ack, MSE update pending, GSP pending/deadline missed, backlight update pending, and DPHY training/CRC status fields.
- Some fields expose physical pad tuning and reset controls. Incorrect values in `UNIPHY*_LINK_CNTL`, `DCIO_SOFT_RESET`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_*`, `DC_GPIO_HPD_EN`, and GPIO pad strength registers can break link bring-up, AUX/DDC transactions, hot-plug detection, or panel sequencing.
- The generated API is globally visible after inclusion. Mixing this DCN 3.0.3 header with incompatible ASIC address/mask headers in one translation unit would risk macro redefinition or silent use of the wrong field layout.
- This range is generated data. Manual cleanup of apparent oddities, spacing, names, or suffixes would be risky unless regenerated from the authoritative register database.

## Unresolved Cross-Chunk References

- The complete `DME1_DME_MEMORY_CONTROL` definition starts before line 19746.
- The rest of `DC_GPIO_PULLUPEN` continues after line 22126.
- Matching register address macros and instance register lists are outside this chunk, so this slice cannot map any field to an MMIO address by itself.
- Use sites that define the actual HDMI, DP, DCIO, GPIO, HPD, AUX/DDC, panel power, and backlight programming sequences are outside this header slice.
- Parallel `DIG`, `DP`, DME, GPIO, and DCIO instance definitions in neighboring chunks are needed to confirm whether all instances have identical layouts.
- Hardware reset values, legal field values, and protocol-level interpretations are not present here; they must come from the AMD register database, hardware specification, or consuming driver code.


### chunk_2eb78debf6be_0010 lines 22127-24619

# Chunk Research: chunk_2eb78debf6be_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`

Line range: 22127-24619

## Scope

This chunk is a generated-style AMD DCN 3.0.3 register bitfield header segment. It contains only preprocessor constants, mostly paired `__SHIFT` and `_MASK` definitions for hardware register fields. There are no functions, structs, runtime branches, or data objects in this range; the API surface is the macro namespace consumed by AMD display driver code that programs or reads DCN registers.

The slice begins in the middle of `DC_GPIO_PULLUPEN` field definitions and ends at the first shift macro for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`, so both edges depend on adjacent chunks for complete register coverage.

## APIs and Register Field Groups

- `DC_GPIO_PULLUPEN` continuation at lines 22127-22159 defines pull-up enable field shifts and masks for generic GPIO pins D-G, HSYNCA, VSYNCA, HPD1-HPD6, BLON, DIGON, and ENA_BL. The earlier generic A-C shift definitions are outside this chunk, while their masks are visible here.
- `DC_GPIO_AUX_CTRL_3` through `DC_GPIO_AUX_CTRL_5` at lines 22160-22258 expose AUX/DDC pad tuning fields: AUX termination enable, DP/DN swap, hysteresis tuning, 4-bit AUX control nibbles, VOD tuning, DDC pad I2C mode, 1.2V enable, and pad I2C control bits for six channels.
- `AUXI2C_PAD_ALL_PWR_OK` at lines 22259-22273 provides one-bit power-good status fields for AUX/I2C PHY1-PHY6.
- DSC instance 0 register masks begin at line 22274. `DSC_TOP0_*`, `DSCCIF0_*`, and `DSCC0_*` define clock/debug controls, DSCC input-interface configuration, compression controls, interrupt/status fields, PPS programming fields, memory power control, error counters, rate-buffer fullness counters, and debug bus selection.
- `DC_PERFMON12_*` at lines 22670-22807 defines performance counter programming and state for the DSC0 perfmon block, including counter enable/reset/start/stop, event selector/mux fields, state fields, and counter value high/low fields.
- DSC instance 1 mirrors the instance 0 API from lines 22808-23192 via `DSC_TOP1_*`, `DSCCIF1_*`, and `DSCC1_*` macros, with the same PPS, interrupt, memory-power, error, rate-buffer, and status concepts under instance-specific macro prefixes.
- `DC_PERFMON13_*` at lines 23193-23330 mirrors perfmon controls for the DSC1 perfmon block.
- DWB top/writeback registers at lines 23331-23459 expose clock enable, memory power state, flow-control mode/window/source sizing, update control, CRC control/mask/value fields, output format/destination, MMHUBBUB backpressure counting, host read control, overflow status/counter, and soft reset.
- `DC_PERFMON14_*` at lines 23460-23597 provides the same perfmon control/value API pattern for the DWB perfmon block.
- DWB color-processing registers at lines 23598-24137 define HDR multiplier, gamut-remap mode and coefficient format, two 3x3 remap coefficient banks, output gamma (`DWB_OGAM_*`) control/index/data/LUT-control fields, and OGAM RAM A/RAM B piecewise region programming. The region macros cover pairs 0-1 through 32-33 for both RAM A and RAM B, each packing a LUT offset and segment count for two adjacent regions into one register.
- `MPCC0_*` and `MPCC1_*` at lines 24138-24303 define MPC composition plane controls for two MPCC instances: top/bottom mux selection, OPP id, alpha/blending/mode controls, stereo-mix controls, update-lock selection, top/bottom gains, background color components, OGAM memory power controls, and idle/busy/disabled status fields.
- `MPCC_OGAM0_*` at lines 24304-24619 begins shared MPCC output-gamma controls: mode/select/current status, LUT index/data/control, RAM A start/slope/base/end/offset fields, RAM A region pairs 0-1 through 32-33, RAM B start/slope/base/end/offset fields, and the start of RAM B region pair 0-1.

## Control Flow

There is no executable control flow in this chunk. Driver code includes this header and uses the constants in register accessor macros or helpers elsewhere. The implicit flow is:

1. A caller chooses a register field macro pair by hardware block and instance prefix.
2. The caller shifts a field value by the `__SHIFT` constant and masks it with the `_MASK` constant, or extracts a field using the same metadata.
3. The resulting value is written to or read from the hardware register address defined in a companion address header.

Repeated macro families encode hardware sequencing expectations but do not implement them. For example, DWB and MPCC OGAM programming likely uses LUT index/data/control macros followed by RAM A/B region programming, but this chunk only provides field coordinates.

## State

The state represented here is hardware register state, not C storage:

- GPIO/AUX/DDC electrical state: pull-up enables, AUX termination/swap/tuning, DDC pad mode, and PHY power-good status.
- DSC compressor state: clock/debug enablement, DSCC input format, picture/slice/PPS parameters, interrupt status/enables, memory-power controls, error statistics, and rate-control buffer fullness.
- Perfmon state: counter programming, event select, counter state, and accumulated counter values for perfmon blocks 12-14.
- DWB state: writeback clocking, memory power, frame-capture flow control, source/window dimensions, CRC values, output routing, host-read/overflow status, color remap, and OGAM LUT/region data.
- MPCC state: layer selection, alpha/multiplication/blending configuration, stereo-mix configuration, gain/background values, memory power state, status bits, and output-gamma LUT/region metadata.

All state widths are encoded by masks. Many fields are single-bit flags; wider fields include pixel dimensions, PPS bitfields, event selectors, counter values, gamut coefficients, gamma start/base/slope/offset fields, and LUT region offset/segment fields.

## Dependencies

- This file depends on the broader AMDGPU DCN register-header convention: companion headers provide register addresses, and driver code uses these `__SHIFT`/`_MASK` macros through register read/write helpers.
- Macro names depend on stable generated naming conventions: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers typically build field tables or `REG_FIELD`-style initializers from those exact names.
- Register families depend on hardware block topology visible in comments: DSC0/DSC1, DSCCIF0/1, DSCC0/1, DC_PERFMON12/13/14, DWB, MPCC0/1, and MPCC_OGAM0.
- Repeated RAM-region macros depend on adjacent pairs using the same bit layout: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.
- The chunk is not self-contained for `DC_GPIO_PULLUPEN` or `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`; complete macro pairs for those registers require neighboring chunks.

## Risks

- Because these are raw hardware bitfield constants, incorrect masks or shifts can silently program wrong register bits. Risks include display link failures, AUX/DDC electrical misconfiguration, DSC compression errors, bad writeback output, incorrect color conversion/gamma, perfmon misreads, or MPCC blend/status errors.
- The repeated DSC0/DSC1, perfmon, DWB OGAM, and MPCC OGAM macro patterns are easy to mechanically copy with an incorrect instance prefix or channel suffix. Consumer tables must avoid mixing instance 0 and instance 1 fields.
- Some registers expose status and interrupt bits next to enable bits in the same register family, especially DSCC interrupt/status and DWB overflow/status fields. Callers need the register semantics from hardware documentation or driver code before deciding whether writes clear status bits.
- Multi-field masks often reserve gaps between fields. Callers should not infer contiguous payload layouts beyond the explicit masks.
- The line range starts and ends mid-register-family. A report or generated parser that treats this chunk as a complete source-file view would miss earlier `DC_GPIO_PULLUPEN` definitions and later `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_*` definitions.

## Unresolved Cross-Chunk References

- `DC_GPIO_PULLUPEN` is incomplete at the start of this chunk. Earlier lines likely contain the register comment and shift macros for `DC_GPIO_GENERICA_PU_EN`, `DC_GPIO_GENERICB_PU_EN`, and `DC_GPIO_GENERICC_PU_EN`.
- Companion register address definitions are outside this file or outside this chunk. This chunk only defines field positions and masks, not register offsets.
- Driver consumers for these macros are outside the chunk. The actual programming order for DSC PPS setup, DWB capture/output, OGAM LUT programming, MPCC composition, and perfmon sampling must be verified in implementation files.
- `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1` begins at line 24618 and only its region0 LUT offset shift is visible at line 24619. Its remaining shifts/masks and subsequent RAMB region pairs are in the next chunk.
- Higher MPCC or MPCC_OGAM instances, if present for this ASIC, are not visible here; this chunk covers MPCC0/1 and MPCC_OGAM0 only.


### chunk_19be73bb4244_0011 lines 24620-27146

# Chunk Research: chunk_19be73bb4244_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 24620-27146

## Scope

This chunk is a generated-style slice of the DCN 3.0.3 register shift/mask header. It defines C preprocessor constants for bit offsets and masks in AMD display-controller hardware registers. There are no functions, structs, enums, storage objects, inline helpers, conditionals, or executable statements in this range.

The range contains 2,106 `#define` lines across 2,527 source lines. It starts in the middle of the `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1` definition and ends in the middle of the `RESPONSE_INTERRUPT_COUNT` definition. Within those boundaries it covers the tail of MPCC OGAM0, all MPCC OGAM1 field masks, MPC configuration and output color-space conversion fields, RMU shaper and 3D LUT fields, two DC performance-monitor blocks, HPO top clock control, two ABM blocks, and the beginning of the HDA CORB/RIRB command-response register fields.

## APIs And Data Defined

The exported API is a global macro namespace with the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within its register.
- `<REGISTER>__<FIELD>_MASK`: already-shifted mask for the same field.

Major visible register groups:

- `MPCC_OGAM0_*`: completion of RAM B region descriptors for OGAM0 regions 0-33 and gamut-remap coefficient format, mode/current-state, and active/B-bank matrix coefficient fields. The first two macros in this chunk belong to a register whose comment and first field are before line 24620.
- `MPCC_OGAM1_*`: full MPCC output-gamma block for OGAM1, including OGAM control flags, LUT index/data/control, RAM A and RAM B per-channel start/end/offset controls, 34 region descriptors per RAM bank, gamut-remap coefficient format, gamut-remap mode/current-state, and 3x4 matrix coefficient pairs for A and B banks.
- `MPC_*` configuration fields: clock control, soft reset, CRC control/selection/results, performance monitor event selection, bypass background color, host-read control, DPP pending status, misc pending status, vupdate lock sets 0/1, and DWB0 mux selection.
- `MPC_OUT*` OCSC fields: output mux selection, denormalization control/clamps for two outputs, global CSC coefficient format, per-output CSC mode, and A/B coefficient-bank matrix pairs for outputs 0 and 1.
- `MPC_RMU*`: RMU control and memory power control, RMU0 shaper control, offsets/scales, LUT index/data/write mask, RAM A/RAM B shaper endpoint and region descriptors, 3D LUT mode/index/data/read-write controls, and 3D LUT output normalization and per-channel offsets.
- `DC_PERFMON15_*` and `DC_PERFMON16_*`: performance counter event selection, counted-value selection, increment mode, hardware run/stop controls, counter state readout for counters 0-7, perfmon state/report count, interrupt status/ack/control fields, and high/low counter readout.
- `HPO_TOP_CLOCK_CONTROL`: HPO clock enable, clock-gate disable, and dynamic clock-gating disable fields.
- `ABM0_*` and `ABM1_*`: backlight PWM levels, duty-cycle bounds, PWM update/sample/lock controls, ABM control and IPCSC coefficient selection, ACE offset/slope and threshold fields, HGLS read-progress and lock/update controls, histogram/gain and luma-statistics controls/readbacks, sample-rate controls, histogram bin shift configuration, 24 histogram result registers, and BL master lock.
- HDA AZ controller fields at the end: CORB write/read pointer, CORB control/status/size, RIRB lower/upper base address, RIRB write pointer, and the first shift macro for `RESPONSE_INTERRUPT_COUNT`.

Common field layout patterns include 16-bit packed pairs at bits 0 and 16, 9-bit LUT offsets with 3-bit segment counts in region descriptor registers, 18- or 19-bit PWL base/offset values, 10-bit luma thresholds, 24-bit counters/results, full 32-bit data/readback masks, and high-bit lock/reset/status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated address-block and register order:

1. Finish part of the already-open MPCC OGAM0 RAM B region table.
2. Define the complete MPCC OGAM1 output-gamma and gamut-remap field surface.
3. Define MPC configuration, OCSC output, RMU, and MPC performance-monitor fields.
4. Define HPO top clock-control and HPO performance-monitor fields.
5. Define ABM0 and ABM1 backlight/adaptive brightness fields.
6. Begin HDA AZ controller CORB/RIRB command-response fields and stop inside `RESPONSE_INTERRUPT_COUNT`.

Runtime sequencing is supplied by AMD display driver code that includes this generated header, combines these field macros with offset macros, and performs MMIO through register helper APIs.

## State And Data Effects

This file slice has no direct state effects. It does not access MMIO, allocate memory, mutate driver state, acquire locks, or emit executable code.

The constants indirectly affect hardware state when consumers use them to compose register writes or decode register reads. The hardware surfaces represented here include MPCC output gamma LUTs and region tables, gamut-remap matrices, MPC clock/reset/CRC/pending/lock state, output mux and CSC state, RMU shaper and 3D LUT state, performance-monitor counters and interrupts, HPO clock gating, ABM PWM/backlight and histogram/luma state, and HDA CORB/RIRB command-response DMA pointers.

## Dependencies

Visible and inferred dependencies:

- The matching offset header for DCN 3.0.3 supplies register-address macros for these field definitions.
- AMDGPU display code normally consumes these macros through DCN register tables and helper patterns such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and related field-list macros.
- Register instance mappings outside this header connect logical blocks such as MPCC OGAM0/1, MPC output 0/1, RMU0, DC_PERFMON15/16, ABM0/1, HPO, and HDA AZ controller to the generated macro names.
- The source depends on generated ASIC register metadata; it does not encode semantic enum names, reset values, reserved-bit rules, write-one-to-clear behavior, timing constraints, or polling requirements.
- Consumers must preserve consistency between this shift/mask header, the corresponding offset header, and any per-ASIC register tables. A mismatch can compile successfully while targeting the wrong bit field or register instance.

## Risks And Invariants

- Boundary risk: line 24620 starts after the comment and first field shift for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`. The region 0 LUT-offset shift and all masks for this register are split across the previous chunk and this chunk.
- Boundary risk: line 27146 defines only `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT__SHIFT`; its mask and subsequent HDA RIRB/control/status/size and immediate-command fields are after this chunk.
- Macro correctness depends on exact prefix, register, field, bank, channel, and instance naming. Copy-like repetitions across OGAM0/OGAM1, RAM A/RAM B, output 0/1, ABM0/ABM1, and perfmon 15/16 can hide one-character mistakes until runtime.
- Region descriptor registers are sparsely packed: two regions share a register, with LUT offsets at bits 0 and 16 and segment counts at bits 12 and 28. Callers must use the masks rather than assuming dense packing.
- Several registers place writable request fields beside current/status/readback fields, such as gamut-remap current mode, CSC modes, pending-status fields, performance-monitor states, ABM read-progress/status, and HDA pointer reset/status bits.
- Lock/update fields appear throughout the ABM and vupdate-lock groups. Misusing lock bits can stall or desynchronize double-buffered hardware updates.
- Performance monitor status and ack fields share nearby bit positions. Incorrect use of ack masks can drop interrupts or leave status asserted.
- HDA CORB/RIRB pointer and DMA-enable masks are narrow hardware protocol fields; consumers must not write unmasked values into reserved high bits.
- Full-width masks such as `0xFFFFFFFFL` and high-half masks such as `0xFFFF0000L` require register helpers to mask input values before shifting, or adjacent packed fields can be overwritten.
- This global macro namespace assumes only compatible ASIC-family generated headers are included in a translation unit. Mixing incompatible generated headers risks duplicate names or silently wrong layouts.

## Unresolved Cross-Chunk References

- The start of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_0_1`, including the register comment and `MPCC_OGAM_RAMB_EXP_REGION0_LUT_OFFSET__SHIFT`, is before line 24620.
- Earlier MPCC OGAM0 controls, LUT accessors, RAM A descriptors, RAM B start/end/offset controls, and part of RAM B region 0/1 are outside this chunk.
- `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT_MASK` and the remaining HDA AZ controller RIRB/control/status/size and immediate-command fields continue after line 27146.
- Later file content, the final include-guard close, and any additional address blocks are outside the requested line range.
- The numeric meanings of mode/select fields, legal LUT programming order, lock/update sequencing, performance-monitor interrupt policy, ABM sampling behavior, HDA DMA protocol sequencing, and reset/default values are not encoded in this macro slice and must be resolved from consumer code or hardware documentation.


### chunk_12cd708d8abb_0012 lines 27147-29730

# Chunk Research: chunk_12cd708d8abb_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 27147-29730

## Scope

This chunk is part of a generated AMD DCN 3.0.3 ASIC register field header. It contributes C preprocessor macro definitions for bit shifts and masks only; there are no functions, structs, enums, storage definitions, or executable control-flow statements in this range.

The chunk contains 2,060 visible `#define` entries. Each register field is usually exported as a pair:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the field mask in the raw register value.

The visible address blocks cover HDA/Azalia controller, endpoint, input endpoint, root codec, stream latency, and legacy VGA indexed-register fields.

## APIs And Macro Surface

The API surface is the macro namespace consumed by AMDGPU display/audio code through normal C include expansion. Important groups visible in this chunk include:

- HDA RIRB and immediate-command registers: `RESPONSE_INTERRUPT_COUNT`, `RIRB_CONTROL`, `RIRB_STATUS`, `RIRB_SIZE`, `IMMEDIATE_COMMAND_OUTPUT_INTERFACE*`, `IMMEDIATE_RESPONSE_INPUT_INTERFACE`, `IMMEDIATE_COMMAND_STATUS`, DMA position buffer base address fields, and wall clock alias fields.
- Endpoint immediate command aliases under `dce_dc_hda_azendpoint_azdec` and `dce_dc_hda_azinputendpoint_azdec`, using `AZENDPOINT_IMMEDIATE_COMMAND_*` macros.
- Legacy VGA indexed registers:
  - sequencer block `SEQ00` through `SEQ04`;
  - CRT controller block `CRT00`, `CRT01`, `CRT02`, `CRT03`, `CRT04`, `CRT05`, `CRT06`, `CRT07`, `CRT08`, `CRT09`, `CRT0A`, `CRT0B`, `CRT0C`, `CRT0D`, `CRT0E`, `CRT0F`, `CRT10`, `CRT11`, `CRT12`, `CRT13`, `CRT14`, `CRT15`, `CRT16`, `CRT17`, `CRT18`, `CRT1E`, `CRT1F`, and `CRT22`;
  - graphics controller block `GRA00` through `GRA08`;
  - attribute controller block `ATTR00` through `ATTR14`.
- F2 output codec endpoint macros under `azendpoint_f2codecind`, including converter format, stream/channel IDs, digital converter flags, GTC embedding, audio widget capabilities, pin capabilities, configuration defaults, speaker/channel allocation, descriptors, multichannel controls, channel-status override fields, LPIB snapshots, format-change status, wireless display identification, remote keepalive, and connection-list length.
- Descriptor and sink-info indexed blocks under `azendpoint_descriptorind` and `azendpoint_sinkinfoind`, including `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, manufacturer/product IDs, port IDs, and sink description bytes `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Azalia CRC result blocks for input and output CRC channels: `AZALIA_INPUT_CRC0_CHANNEL0..7`, `AZALIA_INPUT_CRC1_CHANNEL0..7`, `AZALIA_CRC0_CHANNEL0..7`, and `AZALIA_CRC1_CHANNEL0..7`.
- F2 input codec endpoint macros under `azinputendpoint_f2codecind`, mirroring converter/pin capabilities and adding input-specific controls such as `IN_ENABLE`, `PRESENCE_DETECT`, input multichannel enables, `INPUT_STATUS_CONTROL`, infoframe fields, and channel status low/high words.
- Root F2 codec macros under `azroot_f2codecind`, including vendor/device ID, revision, subordinate node count, power state, subsystem ID bytes, converter synchronization, function reset, function group type, supported rates/formats, and power-state capability bits.
- Repeated stream telemetry blocks `AZF0STREAM0` through `AZF0STREAM15`, each defining FIFO size capability fields, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Endpoint instance macros for `AZF0ENDPOINT0` and the beginning of `AZF0ENDPOINT1`. Endpoint 0 is largely complete in this chunk and covers converter, pin, sink, multichannel, channel-status, LPIB, coding, format-change, remote keepalive, and audio enable/interrupt status fields. Endpoint 1 starts at line 29495 and is visible through the first three shift definitions for audio descriptor 7.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A driver source includes this header, directly or through other AMDGPU register headers.
2. Register accessor macros or helper functions use the exported `__SHIFT` and `_MASK` constants to compose, extract, or update hardware register fields.
3. The actual read/modify/write ordering, polling, interrupt handling, and validation happen outside this header.

Because this file only declares constants, any behavioral sequencing inferred from names such as `RIRB_DMA_ENABLE`, `CODEC_RESET`, `AUDIO_ENABLED`, `FORMAT_CHANGED`, or `LPIB_SNAPSHOT_LOCK` belongs to the consuming driver code and the hardware spec, not to executable code in this chunk.

## State Model

No C state is allocated here. The state represented by the macro names is hardware state:

- HDA command/response state: RIRB control/status, immediate command busy/result-valid bits, DMA position buffer base address, and wall clock alias.
- VGA state: sequencer reset/mode fields, CRTC timing/cursor/display-start fields, graphics controller read/write mode fields, and attribute palette/mode fields.
- Azalia codec/endpoint state: converter stream format, digital converter status flags, audio widget capabilities, pin capabilities, unsolicited response controls, pin sense, sink identity/description, multichannel routing, IEC 60958 channel status overrides, LPIB snapshots, coding type, format changes, remote keepalive, and audio enable/interrupt status.
- Stream telemetry state: per-stream FIFO size limits and latency/request counters for streams 0-15.

The macros encode expected field widths through masks, including full 32-bit fields (`0xFFFFFFFFL`), byte fields (`0x000000FFL`), packed byte groups, one-bit flags, and multi-bit packed capability fields.

## Dependencies

This chunk depends on the rest of the same generated header for:

- the include guard opened near the top of the file;
- adjacent definitions for registers whose fields cross chunk boundaries;
- subsequent endpoint instances and tail definitions after line 29730.

Consumers depend on companion address headers that define register offsets for the same register names. This `_sh_mask.h` file provides field positions and masks, not addresses. In AMDGPU DCN code these constants are typically paired with generated register-offset headers and local register helper macros that apply masks/shifts during MMIO access.

No external library, kernel subsystem, or local helper is invoked directly in this chunk.

## Risks

- The file is generated-style and very wide; hand edits can easily desynchronize masks from hardware offsets or from companion register-address headers.
- Many blocks are repetitive across endpoint and stream instances. Copy/paste or generation errors may produce one endpoint with a mismatched field layout while adjacent endpoints look correct.
- Masks use `L`-suffixed constants, including values such as `0x80000000L` and `0xFFFFFFFFL`. On normal supported kernel targets this is expected, but consumers should avoid signed assumptions when shifting or comparing these values.
- Several macros describe control bits with hardware side effects when written by consumers, such as resets, interrupt controls, DMA enable, snapshot locks, audio enable/disable interrupts, unsolicited response force, and format-change acknowledgements. This header cannot enforce ordering or read/write semantics.
- The chunk starts and ends mid-definition group, so local-only analysis is incomplete for `RESPONSE_INTERRUPT_COUNT` at the start and `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7` at the end.

## Unresolved Cross-Chunk References

- Line 27147 contains `RESPONSE_INTERRUPT_COUNT__N_RESPONSE_INTERRUPT_COUNT_MASK`; its matching `__SHIFT` appears immediately before this chunk at line 27146.
- The initial RIRB area follows earlier RIRB base-address and write-pointer definitions before line 27147, so the complete RIRB register family spans the previous chunk.
- Line 29730 stops after `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7__DESCRIPTOR_BYTE_2__SHIFT`; its matching masks and later endpoint 1 descriptors continue after this chunk.
- Endpoint families are only partially visible here. `AZF0ENDPOINT0` begins without an explicit `addressBlock` marker in this range, implying its marker or prior context is in an earlier chunk, while `AZF0ENDPOINT1` continues into the next chunk. Later endpoint instances visible in nearby file context are outside this chunk.
- Semantic users of these macros, including register accessors, interrupt handlers, audio setup paths, and display/audio integration code, are not present in this header chunk and must be researched in consuming source files.


### chunk_4f4d6d56f6f9_0013 lines 29731-32100

# Chunk Research: chunk_4f4d6d56f6f9_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 29731-32100

## Scope

This chunk is a middle slice of the generated DCN 3.0.3 shift/mask header. It contains C preprocessor constants for HDA/Azalia Function 0 endpoint indexed registers, specifically late endpoint 1 fields, complete endpoint 2 through endpoint 4 field blocks, and the beginning of endpoint 5.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, or executable statements. The visible content is 2,050 `#define` lines plus generated comment markers naming each indexed register group. The chunk begins mid-register at endpoint 1 `AUDIO_DESCRIPTOR7` masks and ends mid-register at endpoint 5 `PIN_CONTROL_CODEC_CS_OVERRIDE_0`, so it is not a standalone logical register section.

## APIs And Data Defined

- The public API surface is generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros pair with indexed-register names from the matching offset header, such as `ixAZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`, and are consumed by token-pasting register-field helpers.
- All visible register prefixes are Azalia F0 endpoint instances: partial `AZF0ENDPOINT1`, complete `AZF0ENDPOINT2`, complete `AZF0ENDPOINT3`, complete `AZF0ENDPOINT4`, and partial `AZF0ENDPOINT5`.
- Repeated converter fields define audio-widget capability, converter format, channel/stream id, digital converter control, supported stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter deltas.
- Repeated pin fields define pin audio-widget capability, pin capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, audio descriptor slots 0-13, multichannel enable registers, lipsync, HBR, sink info, hot-plug control, forced unsolicited responses, configuration default, channel-status overrides, LPIB snapshots, coding type, format-changed status, wireless display identification, remote keepalive, and audio enable/interrupt status.
- Common repeated field layouts include:
  - Audio descriptors: `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, and `DESCRIPTOR_BYTE_2`.
  - Multichannel enable: per-channel-pair enable, mute, and channel id fields for `01`, `23`, `45`, and `67`.
  - Multichannel enable 2: odd-channel enable, mute, and channel id fields for channels `1`, `3`, `5`, and `7`.
  - Sink info: manufacturer/product ids, sink description length, port ids, and packed description bytes.
  - IEC 60958 channel-status override registers: mode/source number, clock accuracy, word length, sampling-frequency fields, channel numbers, and override-enable bits.
  - Endpoint interrupt status: flag, mask, and type fields for audio enabled, audio disabled, and audio format changed events.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow only indirectly when included by DCN 3.0.3 display code and expanded by field-access macros.

The typical consuming flow is:

1. A DCN 3.0.3 source file includes `dcn_3_0_3_offset.h` and this `dcn_3_0_3_sh_mask.h`.
2. Register helper macros paste a register token and field token into names like `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL__AUDIO_ENABLED_MASK`.
3. The matching `ixAZF0ENDPOINT*` indexed register id from the offset header selects the Azalia codec endpoint register, while this header supplies the bit position and bit mask.
4. MMIO or indexed-register helpers use those constants to read, update, or decode endpoint audio state.

Because this range is generated macro data, branch behavior, locking, ordering, and error handling are in consumers outside the chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for hardware-visible state in Azalia codec endpoint registers.
- Consumer writes may affect HDMI/DP audio endpoint behavior: stream format selection, channel mapping, mute/enable state, HBR capability/enable, lipsync values, pin configuration defaults, ELD/sink-description data, IEC 60958 channel-status override values, hot-plug audio enable, unsolicited responses, LPIB snapshots, and format-change acknowledgement.
- Consumer reads may decode audio presence, pin sense, output-active status, audio enable state, and audio enable/disable/format-change interrupt flags.
- Endpoint 2-4 layouts are strongly repeated and appear intended to be instance-identical except for the endpoint number in the macro prefix. Endpoint 1 and endpoint 5 are only partially visible in this chunk.

## Dependencies

- Direct includes of this header are visible in:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c`
- The paired register-id/offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_offset.h`, which supplies `ixAZF0ENDPOINT*_...` indexed register constants and `mmAZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX/DATA` access registers.
- The macros rely on AMD display register helper conventions such as field-mask and field-shift token pasting (`FD_MASK`, `FD_SHIFT`, `REG_FIELD`, `REG_GET`, `REG_UPDATE`, and related generated register-table macros).
- Semantic dependencies come from the HDA/Azalia and HDMI/DP audio register model: fields such as `HBR_ENABLE`, `PIN_SENSE`, `LPIB`, IEC 60958 channel status, and sink-description data are interpreted according to that hardware contract.
- This file is generated for DCN 3.0.3; nearby generated headers for other DCN/DCE versions have similar blocks, but numeric masks and available fields must be treated as ASIC-specific.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can cause consumers to update the wrong hardware bit without causing a compile error.
- Each `__SHIFT` value must match its corresponding `_MASK` bit range. Many fields are packed into byte or nibble lanes, so off-by-four or off-by-eight errors are plausible copy/regeneration hazards.
- Endpoint instance prefixes must remain exact. Accidentally copying an endpoint 2 macro name into endpoint 3 or endpoint 4 would compile only if the expected macro is still present, but any register table using token pasting would target the wrong field definition or fail to compile.
- Repeated endpoint blocks are intentionally near-identical. Diff tools should treat the endpoint number as the expected changing component, but still verify that endpoint 2-4 field sets remain synchronized.
- The chunk boundaries split logical register definitions. Endpoint 1 `AUDIO_DESCRIPTOR7` shift definitions are outside this range while its masks are inside; endpoint 5 `PIN_CONTROL_CODEC_CS_OVERRIDE_0` starts inside this range and continues after line 32100.
- Several mask names include a field named `MASK`, producing identifiers like `AUDIO_ENABLED_MASK_MASK`. This is intentional generated naming for a hardware field named `AUDIO_ENABLED_MASK`; cleanup scripts must not simplify it.
- The `L` suffix on mask constants is part of the generated C macro style. Removing it could change type behavior in some preprocessor expressions on unusual build targets.

## Unresolved Cross-Chunk References

- Lines before 29731 contain the start of endpoint 1 and the `AZF0ENDPOINT1_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR7` shift definitions; this chunk only sees that register's three mask macros.
- Lines after 32100 contain the rest of `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, followed by endpoint 5 channel-status override registers and later endpoint 5 pin/audio status fields.
- The matching `ixAZF0ENDPOINT*` indexed register constants and endpoint index/data MMIO registers are outside this chunk in `dcn_3_0_3_offset.h`.
- Actual read/write paths for these fields are outside this generated header. This chunk alone cannot determine which endpoint fields are programmed by DCN 3.0.3 resource setup, IRQ handling, DMUB code, or audio-specific helpers.
- The hardware-generation source that produced this header is not present in the chunk, so field availability, reserved bits, and endpoint-count rationale must be verified against generated-register sources or adjacent chunks.


### chunk_5e477c9b691b_0014 lines 32101-34415

# Chunk Research: chunk_5e477c9b691b_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 32101-34415

## Scope

This chunk is a generated AMD DCN 3.0.3 shift/mask header slice. It contains preprocessor constants for Azalia/HD Audio display endpoint register fields, not executable C. The exported surface is `#define` macros whose names encode the endpoint instance, register, bit field, and whether the value is a `__SHIFT` or `_MASK`.

The requested range starts inside the existing `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0` field group and ends inside `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. It therefore contains several complete generated blocks plus partial boundary blocks.

Visible counts in this range:

- 2,032 `#define` lines total.
- 1,017 `__SHIFT` macros and 1,015 `_MASK` macros; the mismatch is from chunk boundaries, not from a visible complete register group.
- 262 visible register comment sections.
- Seven visible `addressBlock` starts: `azf0endpoint6_endpointind`, `azf0endpoint7_endpointind`, and `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint4_inputendpointind`.

## APIs And Data Defined

The chunk defines field-level constants for several repeated Azalia endpoint families:

- Tail of `AZF0ENDPOINT5`: IEC 60958 channel-status override fields, codec pin association/output/LPIB/coding/format/keepalive fields, audio enable status, and audio enabled/disabled/format-changed interrupt status fields.
- Complete `AZF0ENDPOINT6` and `AZF0ENDPOINT7` output endpoint blocks: converter audio widget capabilities, converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, stripe/ramp/GTC controls, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker, audio descriptors 0-13, multichannel enable groups, lip-sync/HBR response, sink info, hot-plug control, forced unsolicited response, default configuration, IEC 60958 channel-status overrides, LPIB snapshots, format change, remote keepalive, audio enable status, and audio interrupt status.
- Complete `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT3` input endpoint blocks: input converter capability/format/channel-stream/digital-converter/stream-format/rate-size fields, input pin widget and pin capabilities, unsolicited response, input pin sense, widget control, multichannel enable groups, HBR response, channel allocation, hot-plug control, forced unsolicited response, default configuration, LPIB snapshot/readback fields, input status control, and audio infoframe fields.
- Start of `AZF0INPUTENDPOINT4`: input converter capability/format/channel-stream/digital-converter/stream-format/rate-size fields and the first three shifts of input pin audio widget capabilities.

The macros follow the generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.

Prominent field groups include converter format fields (`NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, sample base divisor/multiple/rate, stream type), digital converter flags (`DIGEN`, validity/config/copy/non-audio/professional bits, channel status `CC`, `KEEPALIVE`), pin/sink capability fields, EDID/ELD-like sink info payload fields, IEC 60958 channel-status override fields, multichannel enable/mute/channel ID fields, hot-plug/audio enabled status fields, LPIB position snapshot fields, and interrupt flag/mask/type fields.

## Control Flow

There is no runtime control flow in this chunk. There are no functions, branches, loops, conditionals, inline helpers, or preprocessor `#if` blocks within the requested range.

The only local ordering is generated register-map ordering:

1. Finish part of endpoint5 pin/channel-status and audio status metadata.
2. Define complete output endpoint6 and endpoint7 metadata.
3. Define complete input endpoint0 through input endpoint3 metadata.
4. Start input endpoint4 metadata.

Runtime sequencing is entirely in consumers that include this header, select an endpoint instance, read or write the companion register offset, and use these masks/shifts to pack or decode register values.

## State And Data Effects

This chunk declares no storage and directly mutates no software or hardware state. It does not access MMIO, allocate memory, take locks, or call helper APIs.

The constants indirectly affect hardware state when AMDGPU display/audio code uses them with register access helpers. Incorrect values in this chunk could cause consumer code to:

- Program the wrong audio stream format, bit depth, rate, channel count, stream ID, or channel ID.
- Mis-set HDMI/DP audio channel status bits such as IEC 60958 sampling frequency, word length, channel numbers, CGMS-A, clock accuracy, or original sampling frequency.
- Misinterpret sink capabilities, pin sense, hot-plug/audio enabled state, HBR support, channel allocation, or infoframe-valid state.
- Mishandle audio enable/disable/format-change interrupt flags, masks, or interrupt type fields.
- Read inconsistent LPIB/cyclic-buffer position snapshots if lock and snapshot masks are wrong.
- Break repeated endpoint isolation by applying endpoint6/7 or inputendpoint0-4 field constants to the wrong companion offset macro.

## Dependencies

Visible and inferred dependencies:

- Companion offset definitions for `dcn_3_0_3` provide the MMIO register addresses corresponding to these field names; this file only gives bit positions and masks.
- AMDGPU DC register access helpers use paired shift/mask macros to compose `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register-table operations.
- The generated naming convention is part of the API: consumers expect `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` symbols to exist with exactly matching register and field names.
- Hardware register database generation is an external dependency. The source slice does not define legal enum values, access type, reset values, or reserved-bit policy.
- The hardware domains represented here are Azalia function 0 display-audio output endpoints and input endpoints for DCN 3.0.3. Correct use depends on endpoint routing/resource code outside this header.
- Audio/HDMI/DP semantics for IEC 60958 channel status, HBR, ELD/sink info, infoframes, and LPIB position tracking are defined by hardware specs and higher-level display/audio code, not by this macro-only chunk.

## Risks And Invariants

- Boundary risk: line 32101 starts after the `IEC_60958_CS_MODE__SHIFT` definition for `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, while its mask remains visible in this chunk. Treating this chunk as self-contained creates an apparent shift/mask imbalance.
- Boundary risk: line 34415 ends after only three `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift macros. The rest of that register's shifts and all visible masks for the group continue after the range.
- Complete visible register groups should preserve a one-to-one field pairing between `__SHIFT` and `_MASK`; consumers often rely on both symbols.
- Repeated endpoint blocks are highly regular. Output endpoint6 and endpoint7 appear structurally parallel, and inputendpoint0-3 appear structurally parallel. Instance-number typos can compile while targeting the wrong endpoint metadata.
- Masks covering high bits, such as `AUDIO_ENABLED`, `INFOFRAME_VALID`, multichannel channel IDs, and configuration-default fields, require unsigned 32-bit-safe operations in consumers.
- Fields named `FLAG`, `MASK`, `TYPE`, `ACK`, `UR_ENABLE`, `FORCE`, `LOCK`, `HOT_PLUG`, and `AUDIO_ENABLED` are behaviorally sensitive because they likely control interrupts, unsolicited responses, snapshot locking, or live hardware status.
- This is generated hardware ABI data. Manual edits are risky because wrong shifts/masks can silently corrupt MMIO programming without compiler errors.
- The field constants must remain synchronized with the companion offset header and with any generated register tables in DCN 3.0.3 display/audio code.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `AZF0ENDPOINT5_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_0`, including the register comment and `IEC_60958_CS_MODE__SHIFT` at line 32100.
- Earlier endpoint5 converter, pin capability, audio descriptor, multichannel, sink info, hot-plug, and default configuration fields are before this range.
- The remainder of `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` follows this range, beginning with additional shifts at line 34416 and then its masks.
- Later inputendpoint4 pin capability/control fields and any following input endpoint blocks are outside this chunk.
- The file-level license, include guard, earlier/later register families, and final `#endif` are outside the requested line range.
- Companion offset macros and all consumer call sites are outside this chunk, so exact register addresses, endpoint selection logic, programming order, locking, polling, interrupt handling, and legal field values remain cross-file references.


### chunk_9af4c547fc52_0015 lines 34416-35366

# Chunk Research: chunk_9af4c547fc52_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 34416-35366

## Scope

This chunk is the final segment of the generated DCN 3.0.3 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage, or executable statements.

The requested range starts inside `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, covers the remainder of input endpoint 4, complete input endpoint 5 and 6 blocks, complete input endpoint 7 blocks, and ends with the file's closing `#endif` for `_dcn_3_0_3_SH_MASK_HEADER`.

## APIs And Data Defined

The exported API is a flat macro namespace used by AMD display/audio register-access code:

- `<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the field mask inside the 32-bit register.

Visible register groups are all Azalia/HDA function 0 input endpoint definitions:

- `AZF0INPUTENDPOINT4_*`: tail of input pin audio-widget capability definitions, then pin capabilities, unsolicited response control, input pin sense response, widget input enable, multichannel enable registers for channels 0-7, HBR capability/enable, channel allocation, hot-plug control, forced unsolicited response payload, default configuration response, LPIB snapshot/LPIB/timer snapshot, input status, and audio infoframe fields.
- `AZF0INPUTENDPOINT5_*`, `AZF0INPUTENDPOINT6_*`, and `AZF0INPUTENDPOINT7_*`: full repeated endpoint blocks, each adding input converter capability/control fields before the same input pin controls.
- Input converter fields include audio widget capabilities, converter format packing, channel/stream ID, digital converter control bits, supported stream formats, and supported size/rate bitmaps.
- Pin parameter fields describe HDA pin widget and pin capabilities such as digital/audio type, power control, connection list, unsolicited response capability, HDMI/DP, EAPD, VREF control, jack detect, input/output capability, and impedance/presence sense.
- Pin control fields define channel muting/enabling and channel IDs, HBR mode, channel allocation, hot-plug audio-enable state, unsolicited response force, configuration-default response nibbles, link position-in-buffer snapshots, input activity/status interrupt enables, and HDMI-style infoframe fields.

The macros are data definitions for bit layout only. Register addresses are not defined here; they are expected to come from the companion DCN 3.0.3 address header.

## Control Flow

There is no runtime control flow in this chunk. The implied external control flow is:

1. Consumer code selects an endpoint instance and register address from a companion address-definition header.
2. It uses the matching `__SHIFT` and `_MASK` constants from this header to pack a register value or extract a field from a register readback.
3. It performs MMIO or indirect endpoint register access through AMDGPU display/audio helpers outside this file.

The repeated endpoint 5-7 blocks indicate that callers can apply the same audio endpoint programming sequence per endpoint instance: configure converter format and stream/channel IDs, set digital converter/HBR behavior, set pin controls and unsolicited response policy, then read status/sense/LPIB/infoframe state as needed.

## State And Data Effects

This header creates no software state and has no direct side effects. The state surfaces represented by the macros are hardware register fields:

- Audio stream format state: number of channels, bits per sample, sample base divisor/multiple/rate, and stream type.
- Stream routing state: channel ID and stream ID fields for each input converter.
- Digital converter state: `DIGEN`, validity/configuration/preemphasis/copy/non-audio/professional/level bits, category code, and keepalive.
- Pin capability and presence state: impedance sense, presence detect, jack detect, HDMI/DP flags, VREF, EAPD, and input/output capability.
- Multichannel state: per-channel-pair enable, mute, and channel ID fields across `MULTICHANNEL_ENABLE` and `MULTICHANNEL_ENABLE2`.
- Interrupt/notification state: unsolicited response tag/enable, force payload, input activity unsolicited-response enables, and infoframe-change unsolicited-response enable.
- Playback/capture progress state: LPIB snapshot lock, cyclic buffer wrap count, LPIB value, and LPIB timer snapshot.
- Hot-plug/audio state: clock gating disable, clock-on state, and audio-enabled bit.

Access type, reset value, valid enumerations, and write-one-to-clear semantics are not encoded by these macros.

## Dependencies

The chunk depends on naming and generation consistency with the rest of the AMD DCN 3.0.3 register headers:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_d.h` or a similarly named companion address header provides `mm...` addresses for the registers whose field masks are defined here.
- AMD display/audio register helper macros and functions outside this file consume the shift/mask names for register read/modify/write operations.
- Adjacent chunks of this same file define earlier Azalia controller, stream, endpoint, and endpoint 4 input-converter fields.
- Hardware documentation or generated register databases provide the missing semantic contract: access permissions, reset values, legal field values, and endpoint instance topology.

No external kernel symbols, libraries, or callable APIs are declared in the requested range.

## Risks And Invariants

- The chunk boundary is not a semantic boundary. Lines 34413-34415, immediately before the requested range, define the first three shifts for `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`; this chunk includes later shifts and all masks for that same register.
- Endpoint prefixes are part of the API contract. `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` are structurally repeated but must not be collapsed unless the consumer deliberately indexes endpoint instances through a verified register table.
- Each `_MASK` must match its corresponding `__SHIFT` and field width. A one-bit mismatch can corrupt neighboring MMIO fields during packed writes.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and `L`-suffixed literals rely on normal kernel C integer handling; misuse in non-kernel tooling can introduce signedness or width surprises.
- Several fields are likely side-effect sensitive when written: unsolicited response force, hot-plug control, clock gating disable, HBR enable, multichannel mute/enable, LPIB snapshot lock, and interrupt enable fields.
- This generated header provides no value range checking. Consumers must ensure values are shifted and masked correctly before writes.
- The closing `#endif` at line 35366 means this chunk terminates the header guard; any missing or extra definitions after endpoint 7 would require regeneration of the source, not just local editing.

## Unresolved Cross-Chunk References

- The first three `AZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift macros are before this chunk.
- Earlier chunks are needed for input endpoints 0-3 and the input-converter portion of endpoint 4.
- Register addresses for these fields are outside this `*_sh_mask.h` file in the companion DCN 3.0.3 address header.
- Consumer code that determines endpoint ordering, indirect-register indexing, and audio programming sequences is outside the requested range.
- Reset values, read/write permissions, write-one-to-clear behavior, and legal enum values are not visible in this chunk and must be resolved from hardware docs, generated register metadata, or AMD display/audio driver consumers.

