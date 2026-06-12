# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_02783e89cc37_0001: lines 1-2511
- chunk_24b66a9836fe_0002: lines 2512-4963
- chunk_2c36c7b49fe1_0003: lines 4964-7318
- chunk_5e0211fac856_0004: lines 7319-9647
- chunk_5e0c10028c78_0005: lines 9648-12071
- chunk_9a2666408f57_0006: lines 12072-14858
- chunk_1ea077438caf_0007: lines 14859-17353
- chunk_ec0fd34c976a_0008: lines 17354-19857
- chunk_310266cf56bf_0009: lines 19858-22353
- chunk_04fababb9ca0_0010: lines 22354-24849
- chunk_ed0a91e845c6_0011: lines 24850-27342
- chunk_7d56f5569aff_0012: lines 27343-29839
- chunk_dc6d0e9829f5_0013: lines 29840-32339
- chunk_449910254909_0014: lines 32340-34836
- chunk_ce69b49eaf72_0015: lines 34837-37207
- chunk_8f0c9f1d064d_0016: lines 37208-39670
- chunk_c4ec6413b274_0017: lines 39671-42138
- chunk_aeae38e8362c_0018: lines 42139-44609
- chunk_d93b5c034e30_0019: lines 44610-47224
- chunk_9eb6e721f629_0020: lines 47225-49897
- chunk_6922584968d0_0021: lines 49898-52523
- chunk_b2779d49fc4a_0022: lines 52524-55007
- chunk_d96d78c85e0a_0023: lines 55008-57539
- chunk_2e268d32a3f0_0024: lines 57540-59907
- chunk_b825eed0bef7_0025: lines 59908-62231
- chunk_81365e24262c_0026: lines 62232-64636
- chunk_f24d1a022bac_0027: lines 64637-64798

## Synthesized Findings

### chunk_02783e89cc37_0001 lines 1-2511

# Chunk Research: chunk_02783e89cc37_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 1-2511

## Scope

This chunk is the opening slice of the AMD DCE 12.0 register shift/mask header. It contains the MIT-style AMD license, the `_dce_12_0_SH_MASK_HEADER` include guard, and 2,133 `#define` constants for 316 visible register names.

The header is generated-style hardware metadata rather than executable logic. Each register field normally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`, the low-bit position of the field.
- `<REGISTER>__<FIELD>_MASK`, the pre-shifted bit mask for the field.

The range starts at the top of the file and ends in the middle of the `DCE_VERSION` register definition: `DCE_VERSION__MAJOR_VERSION__SHIFT` and `DCE_VERSION__MINOR_VERSION__SHIFT` are visible here, while the corresponding masks begin at line 2512 in the next chunk.

## APIs And Data Defined

The chunk exports preprocessor constants consumed by DCE 12.0 display code and low-level AMDGPU register code. It does not define C functions, structs, enums, storage objects, or inline helpers.

Major register groups visible in this chunk:

- VGA memory paging aliases: `dispdec_VGA_MEM_WRITE_PAGE_ADDR` and `dispdec_VGA_MEM_READ_PAGE_ADDR`.
- Display controller performance monitor blocks: `DC_PERFMON0`, `DC_PERFMON13`, `DC_PERFMON1`, and `DC_PERFMON9`, including counter control, state, interrupt/status, count-value, high, and low registers.
- Display PLL registers: `PPLL_VREG_CFG`, `PPLL_MODE_CNTL`, frequency control registers, bandwidth/coarse/fine controls, calibration, loop, refclk, clkout, DFT, analog, post-divide, observe, and update controls.
- PLL macro reserved registers: `PLL_MACRO_CNTL_RESERVED0` through `PLL_MACRO_CNTL_RESERVED41`, each exposing a full-width `PLL_MACRO_CNTL_RESERVED*` field.
- MCIF writeback blocks: `MCIF_WB0`, `MCIF_WB1`, and `MCIF_WB2`, covering buffer-manager software control/status, per-buffer Y/C addresses and offsets, buffer status/status2, pitch, arbitration, SCLK change, VCE control, P-state latency/watermark control, clock gating, warm-up, self-refresh, QoS, and luma/chroma size.
- CWB blocks: `CWB0` and `CWB1`, covering capture/writeback control, fence parameters, CRC control, masks, and CRC results.
- Legacy VGA and indexed VGA-style ports: `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`, `VGA_MODE_CONTROL`, surface/memory controls, HDP/cache controls, `D1VGA_CONTROL` through `D6VGA_CONTROL`, VGA interrupt/status registers, source select, CRTC/graphics/sequencer index/data ports, DAC ports, and generic VGA compatibility registers.
- DCCG and clock-control registers near the end of the chunk: PHY PLL pixel-clock resync controls for PHYPLL A-E, `DCFEV0/1_CRTC_PIXEL_RATE_CNTL`, SYMCLK low-power controls, DPREFCLK and REFCLK controls, MIPI clock control, DSICLK/REFCLK/DPREFCLK clock-gating delay controls, DCCG perf clock enables, DCCG deep-sleep DTO controls, audio DTO2 phase/modulo, AOMCLK enables, pin straps, and miscellaneous display straps.
- Partial `DCE_VERSION` field shifts, with masks outside this range.

Approximate group counts from the visible macros are: 512 `DC_PERFMON*` macros, 786 `MCIF_WB*` macros, 84 `CWB*` macros, 202 `PPLL*` macros, 84 `PLL_MACRO*` macros, 302 VGA-compatible macros, 146 DCCG/clock macros, and a small remainder for display-page, strap, and version registers.

## Control Flow

There is no runtime control flow in this range. The only compile-time control flow is the include guard:

- `_dce_12_0_SH_MASK_HEADER` prevents duplicate macro definitions when multiple DCE 12.0 implementation files include this header.
- No conditional feature selection, register-family branching, or macro-generated loops are present in this chunk.

Runtime behavior appears only in consumers. DCE 12.0 files include this header together with `dce_12_0_offset.h`, then compose register operations through macros such as `FD(reg__field)` or `FN(reg, field)`. Those helpers pass the shift/mask constants from this header to read/modify/write helpers such as `generic_reg_update_soc15`, `generic_reg_set_soc15`, `get_reg_field_value`, and related register accessor wrappers.

## State And Data Effects

This chunk has no direct state effects: it allocates no data, mutates no memory, reads no hardware, and writes no hardware.

The constants indirectly define how consumer code interprets and programs hardware register state. Incorrect values in this chunk would affect:

- Performance monitor selection, counter enable/disable, interrupt acknowledge/status, and count-value extraction for visible `DC_PERFMON*` instances.
- PLL and pixel-clock programming fields, including frequency, calibration, loop, divider, reference-clock, output-clock, deep-color, double-rate, and resync controls.
- MCIF writeback buffer lifecycle state: buffer addresses, pitches, enabled/locked state, current line, buffer flip/submission status, overflow/error bits, watermarking, P-state behavior, QoS, self-refresh, and clock gating.
- CWB capture/writeback enablement, CRC masks/results, and fence parameters.
- Legacy VGA routing, memory aperture/page selection, mode controls, interrupt/status handling, and display-pipe VGA control.
- DCCG/reference/audio/deep-sleep clock controls and strap fields.

Because these are pre-shifted masks and shift positions, consumers typically rely on the invariant that `((value & MASK) >> SHIFT)` extracts a field and that write helpers clear `MASK` before inserting `(new_value << SHIFT) & MASK`.

## Dependencies

Primary dependencies visible from the repo:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h` provides the corresponding `mm<REGISTER>` offsets and `<REGISTER>_BASE_IDX` values. This chunk only supplies field-level bit layout.
- DCE 12.0 consumers include this header directly, including `display/dc/dce120/dce120_timing_generator.c`, `display/dc/hwss/dce120/dce120_hwseq.c`, `display/dc/irq/dce120/irq_service_dce120.c`, `display/dc/resource/dce120/dce120_resource.c`, `display/dc/gpio/dce120/hw_translate_dce120.c`, `display/dc/gpio/dce120/hw_factory_dce120.c`, and `amdgpu/gmc_v9_0.c`.
- Register helper macros in AMD display code depend on the naming convention. For example, `FD(reg__field)` expands to the `reg__field__SHIFT` and `reg__field_MASK` names defined here.
- SOC15 base segment definitions from `soc15_hw_ip.h` and ASIC-specific base offsets such as `vega10_ip_offset.h` are used with the offset header to build full register addresses; this mask header does not carry address information.

The file appears to be generated from ASIC register descriptions. Local correctness therefore depends on keeping this header synchronized with the DCE 12.0 offset header and with any generated register-list structs that expect these field names.

## Risks And Invariants

- The chunk boundary splits `DCE_VERSION`. Consumers that need `DCE_VERSION` masks require the next chunk as well; this chunk alone has only the shift macros for that register.
- Mask/shift pairing is the core invariant. A field with a correct shift but incorrect mask, or vice versa, can silently corrupt unrelated hardware bits during read/modify/write operations.
- Several status and acknowledge fields are adjacent in the same register, especially performance monitor and VGA interrupt/status registers. Mislabeling status versus ACK masks can cause stuck interrupts or unintended interrupt clearing.
- MCIF writeback fields include buffer address, offset, size, fence, lock, and status bits. Errors here can produce bad display writeback memory accesses, stale buffer flips, or incorrect synchronization with display/VCE paths.
- PLL, pixel-clock, deep-sleep, and clock-gating fields control hardware timing. Incorrect constants can cause display bring-up failures, unstable pixel clocks, or power-management regressions that are difficult to diagnose from software alone.
- The `PLL_MACRO_CNTL_RESERVED*` fields expose full-width masks. Although named reserved, consumers or debug tooling might still access them; changing these names or widths can break generated register dumps or low-level bring-up paths.
- The `L` suffix on masks makes these C long constants. Code and tooling should preserve the literal values exactly, especially for high-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`.
- Macro namespace is global after inclusion. Duplicate names with other ASIC register headers are avoided by including only the intended ASIC-family mask header in each translation unit; mixing multiple incompatible mask headers can create redefinition or wrong-field hazards.

## Unresolved Cross-Chunk References

- `DCE_VERSION__MAJOR_VERSION_MASK` and `DCE_VERSION__MINOR_VERSION_MASK` are immediately after this range in chunk `chunk_24b66a9836fe_0002`.
- The include guard closing `#endif` is far later in the file, outside this chunk.
- Many sibling instances and later register blocks for DCE 12.0 are outside this range, so this chunk does not provide a complete per-file register inventory.
- The matching address definitions for all visible registers are in `dce_12_0_offset.h`; this chunk alone cannot map a field to an MMIO address.
- The generated source data or script that produced these masks is not visible in this chunk, so hardware-spec validation must compare against the generator output or ASIC register database.
- Actual read/write semantics, sequencing rules, and required delays for these fields live in consumer drivers and hardware documentation, not in this macro header.


### chunk_24b66a9836fe_0002 lines 2512-4963

# Chunk Research: chunk_24b66a9836fe_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 2512-4963

## Scope And Role

This chunk is a generated-style register bitfield header slice for AMD DCE 12.0 display hardware. It contains 2,169 `#define` macros, almost all arranged as paired `__SHIFT` and `_MASK` constants under `//REGISTER_NAME` comments. Driver code includes this header to build read/modify/write values for memory-mapped display controller registers without hardcoding bit positions.

The visible range starts in the middle of the `DCE_VERSION` register group, containing only the `MAJOR_VERSION_MASK` and `MINOR_VERSION_MASK` macros; its matching shift macros are immediately before the chunk. The range ends in the middle of `DMCU_INTERRUPT_TO_UC_EN_MASK`, after the first set of `*_SHIFT` definitions and before the corresponding masks for those fields.

## APIs

The API surface is preprocessor-only. There are no C functions, structs, enums, inline helpers, storage definitions, or executable statements in this range. The exported names follow the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset for a field inside a 32-bit register.
- `REGISTER__FIELD_MASK`: mask for the same field, usually with an `L` suffix.

The macro groups visible here cover these main hardware blocks:

- DCCG and clocking: `PHYPLLG_PIXCLK_RESYNC_CNTL`, `DCCG_GTC_*`, `DENTIST_DISPCLK_CNTL`, `MIPI_DTO_*`, `DAC_CLK_ENABLE`, `DVO_CLK_ENABLE`, `DISPCLK_FREQ_CHANGE_CNTL`, `DCCG_PERFMON_CNTL`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `PIXCLK*_RESYNC_CNTL`, `CRTC*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE/MODULO`, `DCCG_SOFT_RESET`, `SYMCLK*`, `DVOACLK*`, and audio DTO/test-clock selection registers.
- Frame buffer compression: `FBC_CNTL`, `FBC_IDLE_FORCE_CLEAR_MASK`, `FBC_START_STOP_DELAY`, `FBC_COMP_CNTL`, `FBC_COMP_MODE`, `FBC_IND_LUT0` through `FBC_IND_LUT15`, CSM/client region masks, debug/status, alpha controls, and related miscellaneous controls.
- Power gating and DCPG: `PIPE0` through `PIPE5` power-gate config/enable/status groups, `DSI_PG_*`, `DCFEV0/1_PG_*`, `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_CONTROL`, and `DCPG_INTERRUPT_CONTROL2`.
- DMIF, MCIF, DCI, and DCHUB: `DMIFV_STATUS`, `DMIF_CONTROL`, `DMIF_STATUS`, pipe arbitration/max-request controls, `DMIF_P_VMID`, address calculation/status controls, `LOW_POWER_TILING_CONTROL`, `MCIF_*`, `SMU_WM_CONTROL`, `RBBMIF_*`, `DCI_MEM_PWR_*`, `DCI_CLK_CNTL*`, `PIPE*_DMIF_BUFFER_CONTROL`, `DMIF_URG_OVERRIDE`, DVMM/PTE/fault controls, framebuffer and AGP/DRAM aperture controls, and `DCHUB_CONTROL_STATUS`.
- Writeback and conversion/scaler: `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, window/source-size/update controls, color-space conversion matrix/round/clamp registers, CNV test CRC/input selection, `WB_SOFT_RESET`, warm-up controls, WBSCL coefficient RAM, mode/tap/destination/filter/clamp/overflow/conflict/outside-pixel/backpressure/RAM-shutdown controls.
- DMCU and interrupt routing: `DMCU_CTRL`, `DMCU_STATUS`, firmware address and checksum registers, RAM access and ERAM/IRAM read/write controls, event trigger, microcontroller internal interrupt status, static-screen interrupt status, DMCU interrupt status, host enable mask, and the beginning of microcontroller enable mask definitions.

## Control Flow

There is no runtime control flow in the chunk. The ordering is declarative:

1. A `//REGISTER_NAME` comment introduces a group.
2. One or more `__SHIFT` macros assign field bit offsets.
3. One or more `_MASK` macros assign field masks for those same fields.
4. Repeated hardware instances, such as CRTC/DP DTO/pipe power-gating groups, are emitted as near-identical numbered groups.

Control flow in consuming driver code is external to this header. The visible constants are typically consumed by AMDGPU display register helper macros or direct bitfield operations to extract fields, set/clear enables, poll status bits, acknowledge interrupts, select clock sources, program DTO ratios, or manage power state transitions.

## State And Data Effects

The chunk defines no mutable state and performs no side effects by itself. Its state model is the hardware register state encoded by the constants:

- Clock and DTO fields control display clock selection, divider programming, phase/modulo ratios, resync enables, gate disables, soft resets, and performance-monitor selection.
- FBC fields encode compression enablement, compressed surface metadata, indirect LUT values, CSM/client region offsets, debug/status bits, and alpha/override behavior.
- Power-gating fields expose per-pipe, DSI, DCFEV, and DCPG interrupt status/control bits, including request, status, and mask/clear semantics.
- DMIF/MCIF/DCI/DCHUB fields encode memory-interface arbitration, VMID, tiling, request limits, outstanding counters, memory power request/status, clock gating, soft reset, DVMM faults/PTE requests, and aperture/base/top address state.
- WB/CNV/WBSCL fields encode writeback enable/configuration, color conversion, scaler coefficients and taps, dimensions, filter initialization, clamps, CRC test state, and backpressure counters.
- DMCU fields encode microcontroller run/reset/status, firmware and RAM access windows, event triggers, internal/static-screen interrupts, power-transition interrupts, vblank interrupt bits, and host/UC routing masks.

Several interrupt registers intentionally define `*_OCCURRED`, `*_CLEAR`, and sometimes `*_STATUS` fields on the same bit positions. That is a hardware access contract: read and write-one-to-clear semantics may share a mask, so consumers must use the specific macro matching the intended operation.

## Dependencies

This chunk depends on the rest of the DCE 12.0 register header set for meaning and safe use:

- Register address macros for the same register names are expected in companion headers, commonly `dce_12_0_d.h` or related ASIC register address files. This chunk only defines shifts and masks.
- Consumers usually depend on AMD display helper macros such as field get/set/read/write wrappers that combine register addresses with these `__SHIFT` and `_MASK` constants.
- The chunk assumes 32-bit register fields. Many full-width fields use `0xFFFFFFFFL`; multi-bit fields use masks such as `0x0000007FL`, `0xFFFF0000L`, or high-bit masks like `0x80000000L`.
- Functional interpretation depends on DCE 12.0 hardware documentation and surrounding AMDGPU display code. The header records bit layout, not policy or sequencing.
- Numbered groups assume hardware instance naming consistency across address definitions and driver tables, for example `CRTC0` through `CRTC5`, `PIPE0` through `PIPE7` for selected DMIF controls, and `VBLANK1` through `VBLANK6` in DMCU interrupt fields.

## Risks And Invariants

- The chunk boundaries split two macro groups. `DCE_VERSION` is missing its `__SHIFT` definitions in this chunk, and `DMCU_INTERRUPT_TO_UC_EN_MASK` is missing the `VBLANK6`/`STATIC_SCREEN6` shifts and all masks after line 4963.
- The macros are generated register ABI. Renaming, deduplicating, reformatting into enums, or changing suffixes can break large amounts of driver code that expects the exact preprocessor names.
- Shift/mask consistency is critical. A wrong shift with a correct mask, or vice versa, silently corrupts register programming.
- Repeated instance groups are easy to misread. `CRTC0`-`CRTC5`, `DP_DTO0`-`DP_DTO5`, `PIPE0`-`PIPE7`, and `VBLANK1`-`VBLANK6` use similar names but are not interchangeable.
- Some names encode inverted behavior, such as `*_GATE_DISABLE`, `*_PWR_REQ_DIS`, or `*_FORCE_*`. A set bit may disable a path rather than enable it.
- Full-width fields with `0xFFFFFFFFL` should be treated as data payload fields rather than booleans; callers must provide already-scaled or hardware-formatted values.
- Interrupt clear and occurred fields frequently share a bit. Using a clear mask during status polling, or writing an occurred/status bit as if it were a normal control field, can lose interrupts.
- The `L` suffix type is part of the historical generated C style. On typical Linux targets this is fine for 32-bit register masks, but consumers should still cast through the existing kernel register helpers rather than relying on ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- Lines before 2512 complete the `DCE_VERSION` group with `MAJOR_VERSION__SHIFT` and `MINOR_VERSION__SHIFT`.
- Lines after 4963 complete `DMCU_INTERRUPT_TO_UC_EN_MASK` with `VBLANK6_INT_TO_UC_EN`, `STATIC_SCREEN6_INT_TO_UC_EN`, and all matching `_MASK` definitions.
- Register address definitions for these groups are outside this file or outside this chunk; this slice alone cannot identify MMIO offsets.
- Include guards, license header, generation provenance, and any file-level comments are outside this range.
- Driver code that uses these masks and shifts, including sequencing for clock programming, power gating, FBC, writeback, DMIF/DCI/DCHUB, DVMM, and DMCU interrupts, is outside this header chunk.
- Any merged per-file report should combine this chunk with adjacent chunks before claiming complete coverage for `DCE_VERSION`, `DMCU_INTERRUPT_TO_UC_EN_MASK`, or the whole DCE 12.0 register-mask namespace.


### chunk_2c36c7b49fe1_0003 lines 4964-7318

# Chunk Research: chunk_2c36c7b49fe1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 4964-7318

## Scope

This chunk is a middle slice of the AMD DCE 12.0 register shift/mask header. It contains only preprocessor definitions: each register block is introduced by a `//REGISTER_NAME` comment and followed by `#define` constants for field bit shifts and field masks. There are no functions, types, storage definitions, or executable statements in this range.

The requested line range starts inside the `DMCU_INTERRUPT_TO_UC_EN_MASK` block and ends inside the `DAC_FIFO_STATUS` block. Those two partial blocks need neighboring chunks for their full field lists.

## APIs And Data Defined

- The chunk exposes C preprocessor macros consumed by AMDGPU display code and register helper macros. The local naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- DMCU interrupt and mailbox-related macros cover `DMCU_INTERRUPT_TO_UC_EN_MASK`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `DC_DMCU_SCRATCH`, `DMCU_INT_CNT`, `DMCU_FW_CHECKSUM_SMPL_BYTE_POS`, `DMCU_UC_CLK_GATING_CNTL`, and master/slave communication data, command, and control registers.
- Backlight and ABM level macros cover `BL1_PWM_*` ambient/user/target/current/final/minimum duty fields, ABM control, update sample-rate control, and group-2 register locking.
- DMCU interrupt extension macros cover `_1` interrupt enable, XIRQ selection, and status fields for DCFEV power, vblank, range timing update, generic DMCU interrupts, and DPRX interrupt sources. The DPRX groups include status, UC enable, and XIRQ selection definitions for stream, DPHY error, AUX/I2C/CPU, timeout, HPD, MST, and SDP-related events.
- ABM1 image-analysis macros cover `DC_ABM1_CNTL`, IPCSC coefficient selection, ACE offsets/slopes and thresholds, HGLS read progress, histogram/gamma and local scene controls, luma sums/min/max/filtering, pixel counts, overscan bins, sample rates, bin shift indexes, and 24 histogram result registers.
- Perfmon interrupt macros cover `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS5`, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK5`, and corresponding `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`.
- Azalia display-audio macros cover controller clock gating, audio DTO, SOCCLK control, underflow filler, data/BDL/RIRB/CORB DMA controls, cyclic-buffer position/sync, payload capabilities, stream arbitration, input/output CRC controls/results, memory power control/status, codec root/function parameters, power/reset/subsystem/converter controls, port connectivity override fields, and GTC group offsets.
- DAC macros begin at `DAC_ENABLE` and cover source selection, CRC controls/results masks, sync tristate, stereosync, autodetect controls/status/interrupts, forced output, powerdown, comparator enable/output, power control, DFT config, and the beginning of FIFO status.

## Control Flow

This range has no direct control flow. Runtime behavior occurs only when other AMDGPU display code includes this header and uses these macros to compose MMIO register reads, writes, and read-modify-write operations.

The implied hardware control flows are register-driven:

- DMCU interrupt fields select which hardware events are delivered to the microcontroller, which are routed as XIRQ sources, and which status bits report or clear interrupt occurrence.
- Master/slave communication fields represent byte-addressable command and data mailboxes plus interrupt/in-progress bits between host-side display code and the DMCU firmware.
- ABM/backlight fields control automatic brightness management inputs, sample cadence, register lock/update timing, histogram collection, and luma statistics readback.
- Azalia fields configure display-audio clocking, DMA/cache behavior, CRC diagnostics, codec-reported capabilities, memory power modes, and port connectivity overrides.
- DAC fields control analog output enablement, CRC capture, sync tristate routing, autodetect, forced data, powerdown, comparator sensing, and FIFO status.

## State And Data Effects

- The macros themselves create no state and allocate no data. They are compile-time constants.
- When used by callers, the constants address hardware state in DCE 12.0 display blocks. Some masks are for read-only status fields, some are for control fields, and some use the same bit position for an `*_OCCURRED` status and an `*_CLEAR` write-ack field.
- Interrupt-related state is sensitive to write semantics: status blocks such as `DMCU_INTERRUPT_STATUS_1`, `DMCU_DPRX_INTERRUPT_STATUS1`, and perfmon status blocks pair occurred and clear names on the same bit positions.
- Lock and pending fields such as `BL1_PWM_GRP2_REG_LOCK`, `BL1_PWM_BL_UPDATE_SAMPLE_RATE__ABM1_HGLS_REG_LOCK`, and `DC_ABM1_HGLS_REG_READ_PROGRESS` imply synchronization with display frame timing or hardware update windows.
- Several fields expose full-register values (`0xFFFFFFFFL`) or packed byte/word lanes, so consumers must preserve unrelated bits when updating only one field.

## Dependencies

- This header depends on the matching DCE 12.0 register address definitions, normally the sibling address header for the same ASIC block. The macros here only define field positions and masks, not MMIO offsets.
- Consumers depend on AMDGPU display register access helpers that combine a register address with these `__SHIFT` and `_MASK` constants, such as read-modify-write helpers and field extraction/set helpers in the driver.
- The field names encode hardware contracts for DMCU firmware, DisplayPort receiver interrupt routing, ABM/backlight logic, Azalia HD-audio over display links, and DAC analog-output blocks. The semantic definitions for those hardware blocks are outside this header.
- The header is generated-style hardware description data. Correctness depends on consistency with the ASIC register specification and with nearby chunks that define adjacent register fields.

## Risks And Invariants

- Chunk boundaries split registers. Line 4964 is in the middle of `DMCU_INTERRUPT_TO_UC_EN_MASK`; earlier fields in that same register are above the range. Line 7318 is in the middle of `DAC_FIFO_STATUS`; the remaining FIFO shifts and all FIFO masks are below the range.
- Shift/mask pairs must remain aligned. A wrong shift, wrong mask width, or mismatched field name can silently program the wrong hardware bit.
- Interrupt clear macros are especially risky because many `*_OCCURRED` and `*_CLEAR` fields intentionally share shifts and masks. Treating duplicate bit positions as accidental duplication would break acknowledge behavior.
- Some names include `_MASK_MASK` because the register field itself is named `*_MASK`. Tools that collapse suffixes or infer naming mechanically may confuse field names with macro-kind suffixes.
- The perfmon, DPRX, and histogram blocks are large repeated families. Off-by-one copy errors across numbered instances or channels would be hard to detect at compile time.
- Full-width masks use `0xFFFFFFFFL`; code must avoid signedness and width assumptions when these macros are used in expressions on non-32-bit types.
- These macros do not enforce access ordering, polling timeouts, lock acquisition, or power-domain preconditions. Those requirements live in consuming driver code and firmware protocols.

## Unresolved Cross-Chunk References

- The start of `DMCU_INTERRUPT_TO_UC_EN_MASK` is before this chunk, including the first shifts for the same register block.
- The end of `DAC_FIFO_STATUS` is after this chunk, including `DAC_FIFO_FORCE_RECAL_AVERAGE`, `DAC_FIFO_FORCE_RECOMP_MINMAX`, and all visible FIFO masks.
- The actual MMIO register offsets for all registers named here are outside this chunk, likely in the matching DCE 12.0 address header.
- The driver routines that include this header and use these fields for DMCU interrupts, ABM/backlight, Azalia audio, and DAC programming are outside this source range.
- Hardware documentation or generator inputs explaining valid values, side effects, reset values, and read/write permissions are not present in this chunk.


### chunk_5e0211fac856_0004 lines 7319-9647

# Chunk Research: chunk_5e0211fac856_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 7319-9647

## Scope and Role

This chunk is a generated-style AMD DCE 12.0 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `MASK` values for fields in display-core, DCIO, DDC/I2C, interrupt, memory-power, clock, GPIO, UNIPHY, panel-power, backlight, GPU timer, and impedance-calibration registers.

The visible section starts in the middle of the `DAC_FIFO_STATUS` register definition and then covers complete register groups from `DC_I2C_CONTROL` through `DCIO_IMPCAL_CNTL_CD`. It ends immediately before the `UNIPHY_IMPCAL_PSW_CD` group, so the final impedance-calibration family continues in the next chunk.

This file does not implement executable logic. Its role is to provide stable symbolic bit positions and masks used by AMDGPU display code when composing, updating, or decoding MMIO register values.

## Visible API Surface

- `DAC_FIFO_STATUS` tail fields expose FIFO recalibration, min/max recomputation, calibrated status, overwrite level, average level, minimum level, and maximum level masks. The shift definitions for the early fields begin before this chunk.
- `DC_I2C_*` register groups define the display-controller I2C/DDC engine:
  - `DC_I2C_CONTROL` for starting transactions, soft/send/status reset, DDC line selection, and transaction count.
  - `DC_I2C_ARBITRATION` for software priority, register access status, queued-go behavior, aborting hardware or software transfers, and ownership handoff between software and DMCU.
  - `DC_I2C_INTERRUPT_CONTROL` for software-done and DDC1-DDC6/DDCVGA hardware-done interrupt, acknowledge, and mask bits.
  - `DC_I2C_SW_STATUS` for software status, done, aborted, timeout, interrupted, buffer overflow, stopped-on-NACK, per-transaction NACK indicators, and request state.
  - `DC_I2C_DDC1_HW_STATUS` through `DC_I2C_DDC6_HW_STATUS` and `DC_I2C_DDCVGA_HW_STATUS` for hardware status, done/request/urgent bits, EDID detect status, valid-try count, and EDID detect state.
  - `DC_I2C_DDC1_SPEED` through `DC_I2C_DDC6_SPEED` plus `DC_I2C_DDCVGA_SPEED` for threshold, stall-filter behavior, start/stop timing control, and prescale.
  - `DC_I2C_DDC1_SETUP` through `DC_I2C_DDC6_SETUP` plus `DC_I2C_DDCVGA_SETUP` for data/clock drive enable, data-drive select, EDID detect enable/mode, channel enable, intra-byte delay, intra-transaction delay, and time limit.
  - `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` for per-slot read/write, stop-on-NACK, ACK-on-read, start, stop, and byte count controls.
  - `DC_I2C_DATA` for data read/write value, FIFO/index field, and index-write selector.
  - `DC_I2C_EDID_DETECT_CTRL` for EDID detect timeout.
  - `DC_I2C_READ_REQUEST_INTERRUPT` for read-request interrupt enables, acknowledge bits, interrupt status, and a generic I2C done interrupt.
- `GENERIC_I2C_*` groups mirror a generic I2C engine with control, interrupt, status, speed, setup, transaction, data, and pin-selection fields.
- `DCO_SCRATCH0` through `DCO_SCRATCH7` expose full-width 32-bit scratch register masks.
- `DCE_VCE_CONTROL` exposes video pipe and audio stream selection for display/VCE routing.
- `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE11` define a large interrupt-status namespace for display events. Visible fields include CRTC set/force-count/vertical-interrupt/generic/extension triggers, HPD and DDC GPIO events, DC GPIO events, DCFE/DMIF events, display-pipe line buffer events, AZ audio events, DCP events, SCL events, DCCG performance counters, VBIOS software interrupt, DC underflow, DMCU firmware interrupt, ABM, VUPDATE/VBLANK, DIG and DIGLP stream-disable events, range-timing updates, and DCE/DCCG counter interrupts.
- `DCO_MEM_PWR_STATUS`, `DCO_MEM_PWR_CTRL`, and `DCO_MEM_PWR_CTRL2` define power-state status and controls for display memories such as VGA, LB, DCP, SCL, I2C, DMCU, ABM, BLND, CRTC, DWB, MPC, FMT, and CM memories, plus memory power-control enable and shutdown-disallow masks.
- `DCO_CLK_CNTL`, `DCO_CLK_CNTL2`, and `DCO_CLK_CNTL3` expose clock gating, clock enable, clock ratio, global clock enable, and gating-disable fields for display subsystem blocks such as DISPCLK, DCFCLK, DENTIST, DPREFCLK, UNIPHYA-G, DCCG, DIG, CRTC, DWB, DCP, DMCU, ABM, BLND, MPC, VPG, AFMT, FMT, I2C, AUX, LVTMA, GPIO, GSL, GPU timer, DDC, and MEM_PWR.
- `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DIG_SOFT_RESET_2`, and `DCIO_SOFT_RESET` provide display/PHY reset and power-management bitfields. They include soft reset masks for DVO, DIG, DVOA, DVOE, LVTMA, UNIPHY A-G, DSYNC A-G, DAC A, DCRXPHY, DPHY, ZCAL, and low-power UNIPHY/DSYNC pairs.
- `DCO_STEREOSYNC_SEL` and `DCO_SOFT_RESET` expose stereo-sync selection and output reset controls.
- `DCO_MEM_PWR_STATUS1` gives additional memory power-status fields for DPG memories.
- `DCO_HDMI_RXSTATUS_TIMER_CONTROL` provides HDMI RX status timer width, base-period, base-multiplier, and base-type masks.
- `DCO_PSP_INTERRUPT_STATUS`, `DCO_PSP_INTERRUPT_CLEAR`, `DCO_GENERIC_INTERRUPT_MESSAGE`, and `DCO_GENERIC_INTERRUPT_CLEAR` define PSP and generic interrupt message/clear fields.
- `FMT_MEMORY0_CONTROL` through `FMT_MEMORY5_CONTROL` define formatter memory shutdown, deep-sleep, light-sleep, and memory power-control enable fields.
- `DC_GENERICA` and `DC_GENERICB` expose generic 32-bit display-core registers.
- `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, and `DC_GPIO_DEBUG` cover external pad signal selection, reference-clock controls, and GPIO debug select/enable fields.
- `UNIPHYA_LINK_CNTL` through `UNIPHYG_LINK_CNTL` define per-link pixel-valid reset, pixel-frequency-change, minimum pixel-valid low duration, per-channel inversion, lane-stagger delay, and HPD link-enable mask fields.
- `UNIPHYA_CHANNEL_XBAR_CNTL` through `UNIPHYG_CHANNEL_XBAR_CNTL` define channel source crossbar selection and link-enable fields for each UNIPHY block.
- `DCIO_WRCMD_DELAY` exposes write-command delay fields for DCIO command spacing.
- `DC_DVODATA_CONFIG` exposes DVO data clock inversion and sync selection fields.
- `LVTMA_PWRSEQ_CNTL`, `LVTMA_PWRSEQ_STATE`, `LVTMA_PWRSEQ_REF_DIV`, `LVTMA_PWRSEQ_DELAY1`, and `LVTMA_PWRSEQ_DELAY2` define panel/backlight power-sequencing bits, target/current state fields, reference divider, and sequencing delay fields.
- `BL_PWM_CNTL`, `BL_PWM_CNTL2`, `BL_PWM_PERIOD_CNTL`, and `BL_PWM_GRP1_REG_LOCK` define backlight PWM source select, enable, active-int-frac counter, period, and grouped register-lock/update behavior.
- `DCIO_GSL_GENLK_PAD_CNTL`, `DCIO_GSL_SWAPLOCK_PAD_CNTL`, `DCIO_GSL0_CNTL`, `DCIO_GSL1_CNTL`, and `DCIO_GSL2_CNTL` define genlock/swaplock pad mode/mux/output-enable and GSL routing controls.
- `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_P_FLIP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL` define GPU timer trigger positions, pipe/CRTC selection, read value, and read latch controls.
- `DCIO_CLOCK_CNTL` and `DCO_DCFE_EXT_VSYNC_CNTL` expose DCIO clock gating and external VSYNC source/polarity/insertion controls.
- `DCIO_DPHY_SEL` exposes DPHY lane selector fields for lanes 0-3.
- `UNIPHY_IMPCAL_LINKA`, `UNIPHY_IMPCAL_LINKB`, `UNIPHY_IMPCAL_LINKC`, and `UNIPHY_IMPCAL_LINKD` define per-link impedance-calibration enable, calibration output, error, error acknowledge, calibration value, step delay, override value, override enable, and selection fields.
- `UNIPHY_IMPCAL_PERIOD` defines the full-width calibration period field.
- `AUXP_IMPCAL` and `AUXN_IMPCAL` define AUX positive/negative impedance-calibration enable, output, error, acknowledge, value, step delay, override, and override-enable fields.
- `DCIO_IMPCAL_CNTL` and `DCIO_IMPCAL_CNTL_CD` define impedance-calibration control override, soft reset, status, arbitration state, and, for the non-CD variant, AUX calibration interval.
- `UNIPHY_IMPCAL_PSW_AB` defines calibration pull-switch fields for links A and B.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select a register by name through a companion offset-definition header.
2. Compose or isolate a field value with the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` macros from this file.
3. Read, write, or update the hardware register through AMDGPU display register helpers in other source files.

The only sequencing semantics visible here are encoded by register families and field names. For example, I2C operation likely uses control/arbitration/status/transaction/data registers together; panel power sequencing likely uses LVTMA control/state/delay registers together; impedance calibration likely uses per-link calibration registers with shared control/status registers.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 32-bit MMIO registers.
- Naming consistently follows `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code can use this convention to derive field packing/unpacking without hard-coded constants.
- Repeated hardware instances are represented by repeated register groups:
  - DDC channels 1-6 plus DDCVGA.
  - Generic transaction slots 0-3 for DC I2C.
  - Scratch registers 0-7.
  - Display interrupt continuation registers 0-11.
  - Formatter memories 0-5.
  - UNIPHY links A-G and impedance-calibration links A-D in this chunk.
- Most masks are 32-bit constants with `L` suffix. Multi-bit fields use contiguous masks that match their shift values; single-bit fields use one-bit masks.
- Several fields use full-width masks, such as scratch registers, generic registers, GPU timer read value, and impedance-calibration period.

## Dependencies and Integration Points

- This header depends on the companion DCE 12.0 register-offset/address headers for the actual register addresses. This chunk only supplies bit shifts and masks.
- Driver call sites likely combine these macros with AMDGPU register helper macros such as field set/get/update patterns. Those helpers are outside this chunk.
- The names are part of the DCE/DC hardware contract. They must align with the generated register database used by other ASIC register headers and by display core code.
- The `DC_I2C_*` and `GENERIC_I2C_*` constants integrate with DDC, EDID, AUX/I2C-over-display, and firmware/DMCU arbitration code.
- The `DISP_INTERRUPT_STATUS*` constants integrate with interrupt service paths that decode display events and acknowledge or mask interrupt sources in separate control registers.
- The `DCO_MEM_PWR_*`, `DCO_CLK_*`, and reset constants integrate with power sequencing, clock gating, display bring-up, suspend/resume, and block reset paths.
- The `UNIPHY*`, `DCIO*`, `LVTMA*`, `BL_PWM*`, and impedance-calibration constants integrate with link encoder setup, panel/backlight control, PHY calibration, and display output routing.

## Risks and Invariants

- Because this file encodes hardware bit positions, a one-bit shift or mask error can silently program the wrong field. The risk is high for repeated groups such as DDC1-DDC6, UNIPHYA-G, and interrupt continuation registers where copy/paste or generator errors are hard to detect by inspection.
- The chunk begins mid-register at `DAC_FIFO_STATUS`; any per-register analysis or regeneration must preserve the fields from the previous chunk to avoid producing an incomplete definition.
- The chunk ends before `UNIPHY_IMPCAL_PSW_CD`; the impedance-calibration family is incomplete without the following chunk.
- Many fields are write-one-to-clear, acknowledge, interrupt-mask, reset, or ownership-handoff bits by naming convention. Incorrect read-modify-write behavior in consumers could clear pending events, leave interrupts masked, abort transfers, or hold blocks in reset.
- The DDC/I2C arbitration fields encode ownership between software, hardware, and DMCU. Code that ignores the request/done protocol could race firmware or hardware transfers.
- The interrupt-status register series is wide and sparse. Consumers must use the correct continuation register for each interrupt source; reusing a similarly named field from another continuation register would decode or clear the wrong event.
- Power, clock, and reset fields are tightly coupled to hardware sequencing. Setting a clock gate or memory shutdown bit while a dependent block is active can produce hangs, underflows, or lost display output.
- `MASK_MASK` names, such as interrupt mask fields ending in `_MASK_MASK` and `UNIPHY_LINK_ENABLE_HPD_MASK_MASK`, are intentional products of the register-field naming convention. Automated tooling must not collapse or "deduplicate" the repeated word.
- Full-width masks such as `0xFFFFFFFFL` must be handled carefully in signed contexts; consumers should treat register values as unsigned 32-bit quantities.

## Unresolved Cross-Chunk References

- Lines before 7319 contain the start of `DAC_FIFO_STATUS`, including the register comment and earlier shift definitions. This chunk only sees the tail of that group.
- The matching register address definitions are not in this file range; they are expected in companion `dce_12_0_offset.h` or related ASIC register headers.
- The code that consumes these macros for I2C/DDC transactions, interrupt handling, clock/power gating, link setup, backlight/panel sequencing, and impedance calibration is outside this chunk.
- The final visible group, `DCIO_IMPCAL_CNTL_CD`, ends at its `IMPCAL_ARB_STATE_MASK`; the next register group `UNIPHY_IMPCAL_PSW_CD` starts at line 9648 outside the requested range.
- Link and calibration groups for UNIPHY links E/F/G and additional AB/CD/EF pull-switch controls appear to continue after this chunk and are needed for a whole-file view of DCIO impedance calibration.


### chunk_5e0c10028c78_0005 lines 9648-12071

# Chunk Research: chunk_5e0c10028c78_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 9648-12071

## Scope

This chunk is a generated-style register bitfield mask/shift section for AMD DCE 12.0 display hardware. It contains only preprocessor macros: each register block is introduced by a `//REGISTER_NAME` comment and followed by paired `__SHIFT` and `_MASK` defines for fields inside that register. There are no functions, structs, enums, executable statements, or include directives in this range.

The visible hardware areas are UNIPHY/DCIO impedance calibration and low-power link control, DPCS TX/RX interrupt status, DCIO semaphores, a large GPIO pad block, DVO/I2C/I2S/SPDIF/AUX electrical controls, DAC/DPHY reserved macro registers, DisplayPort receiver AUX registers, and DisplayPort receiver DPHY link-training/error/deskew registers. The range ends in the middle of `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`; only its first three shift macros are visible here.

## APIs And Register Surfaces

- The exported API surface is the macro namespace consumed by AMDGPU/DC display register access helpers. Callers can combine a field value with `*_SHIFT` and `*_MASK` to read, write, or update specific bits in memory-mapped display-controller registers.
- Lines 9648-9704 complete part of the UNIPHY impedance-calibration family: `UNIPHY_IMPCAL_PSW_CD`, `UNIPHY_IMPCAL_LINKE`, `UNIPHY_IMPCAL_LINKF`, `DCIO_IMPCAL_CNTL_EF`, and `UNIPHY_IMPCAL_PSW_EF`. Fields cover calibration enable, calibration output/error status, calibration value and delay, override/override-enable, calibration select, PSW values for links C-F, soft reset, status, and arbiter state.
- Lines 9705-9764 define low-power UNIPHY link controls for `UNIPHYLPA` and `UNIPHYLPB`: pixel-valid reset, minimum low-duration, per-channel inversion, lane stagger delay, HPD-gated link enable masks, channel crossbar sources, and overall link enable.
- Lines 9765-9826 expose DPCS interrupt controls. `DCIO_DPCS_TX_INTERRUPT` has repeated type/mask/occur triplets for TXA through TXG plus low-power TXLPA/TXLPB. `DCIO_DPCS_RX_INTERRUPT` exposes the same triplet for RXA.
- Lines 9827-9866 define eight identical `DCIO_SEMAPHORE0` through `DCIO_SEMAPHORE7` registers, each split into a 16-bit request field and a 16-bit grant field.
- Lines 9867-10560 define the main DC GPIO register model. Families generally appear as `_MASK`, `_A`, `_EN`, and `_Y` registers, where `_MASK` carries pad mask/pull/receive/strength controls, `_A` carries assigned or asserted value bits, `_EN` carries output-enable bits, and `_Y` carries observed/output value bits. Covered pads include generic GPIO A-G, DVO data/control/clock, DDC1-DDC6, DDCVGA, HSYNC/VSYNC, GENLK/swaplock, HPD1-HPD6, and panel power sequencing signals such as BLON, DIGON, and ENA_BL.
- Lines 10561-10653 define electrical control registers for AUX/I2C/DVO pads: `PHY_AUX_CNTL`, `DC_GPIO_I2CPAD_*`, `DC_GPIO_I2CPAD_STRENGTH`, `DVO_STRENGTH_CONTROL`, `DVO_VREF_CONTROL`, and `DVO_SKEW_ADJUST`.
- Lines 10654-10762 define I2S/SPDIF GPIO mask, value, enable, output, and drive-strength macros for I2S data/MCLK/BCLK/LRCK and SPDIF pins, including SPDIF1 analog/pull-up/RX/schmitt/input-mode controls.
- Lines 10763-11125 define broader pad enable/tuning controls: `DC_GPIO_TX12_EN`, `DC_GPIO_AUX_CTRL_0` through `_6`, `DC_GPIO_RXEN`, `AUXI2C_PAD_ALL_PWR_OK`, and `DC_GPIO_PULLUPEN`. These cover TX12 enables, fall slew selection, spike rejection, C/R selection, bias/res-bias, HPD tuning, AUX termination/swap/hysteresis, AUX per-port controls, DDC I2C-mode and 1.2 V enable bits, pad power-ok bits, pull-up enables, and AUX pad RX selection.
- Lines 11126-11161 define DAC macro controls: `BPHYC_DAC_MACRO_CNTL`, four `DAC_MACRO_CNTL_RESERVED*` registers, and `BPHYC_DAC_AUTO_CALIB_CONTROL`. Visible fields include DAC power/control, data enables, automatic calibration run/powerdown, comparator outputs, calibration masks, calibration selected output, resistance-power-down, and nominal calibration code.
- Lines 11162-11356 define `DISP_DSI_DUAL_CTRL` and 64 `DPHY_MACRO_CNTL_RESERVED0` through `DPHY_MACRO_CNTL_RESERVED63` registers. These are opaque full-width or reserved values rather than semantically named fields.
- Lines 11357-11665 define DisplayPort receiver AUX-channel registers. Covered areas include AUX reference pulse division, AUX control, HPD control, RX status and error masks, AUX DPHY TX/RX control/status, DMCU interrupt status/ack, CPU-to-DMCU and DMCU-to-CPU interrupts, AUX/EDID/DPCD/message/KSV buffer index/data registers, message timeout/buffer controls, scratch registers, and per-message pending flags.
- Lines 11666-12071 define DisplayPort receiver DPHY link state, DPCD-training mirrors, readiness/comma/status bits, per-lane error thresholds and counters, global BS/SR/CPBS error counters, lane setup/inversion, advanced LFSR correction options, seven-symbol-window detection, enable/clock control, ECF registers, enhanced-frame enable, forced MTP/header counts, dynamic deskew data/control, deskew bypass, internal reset controls, and the beginning of BS-interval-error-threshold-exceeded status.

## Control Flow

- There is no runtime control flow in this chunk. The C preprocessor emits constants that other C/C++ translation units use during compilation.
- The only ordering convention is structural: a comment names a hardware register, then all shift macros for that register appear before the corresponding mask macros. Consumers are expected to pair names, not rely on textual adjacency.
- Most register families use repetitive, lane/pad/port-indexed layouts. Examples include TX interrupt triplets, semaphores 0-7, DDC1-DDC6, HPD1-HPD6, AUX1-AUX6, DPHY lanes 0-3, and DPHY reserved registers 0-63.
- Runtime flows implied by the bits are outside this header: display driver code will perform read-modify-write sequences, poll status flags, clear/ack interrupts, run calibration/training, or configure pad electrical state using these macros.

## State And Invariants

- Every semantic bitfield is represented by at least one shift macro and usually a matching mask macro with the same register/field stem. A field value must be shifted by `__SHIFT` and constrained by `_MASK` before being merged into a register value.
- Masks are 32-bit constants with an `L` suffix. Several masks use the high bit, including `0x80000000L`; on platforms where `long` is 32-bit this can be signed as a C literal, so downstream code should treat these as bit masks rather than arithmetic values.
- The GPIO families encode a consistent state model across many pads: mask/pull/receive controls in `_MASK`, assigned values in `_A`, output enables in `_EN`, and resulting pin values in `_Y`. The exact electrical meaning of asserted bits is hardware-defined outside this chunk.
- DDC/AUX pads carry mode and electrical state beyond simple GPIO: AUX pad mode/polarity, hardware pull-down permission, clock/data drive strength, voltage-domain enables, termination, differential pair swap, hysteresis, and power-ok status.
- Interrupt/status/ack registers encode stateful hardware side effects. Names such as `*_OCCUR`, `*_ACK`, `*_CLEAR`, `*_STATUS`, and `*_PENDING` imply read/clear or write-to-ack behavior, but the header only defines positions and masks; side-effect semantics are in the register specification and driver usage.
- DPHY link state is per-lane and per-symbol in several places. Lanes 0-3 have repeated readiness, comma, error-threshold, error-count, lane setup, bypass, and reset fields. Correct code must preserve lane-to-bit mapping.
- The DPHY macro reserved register block exposes only full 32-bit `DPHY_MACRO_CNTL_RESERVED*_MASK` fields. Because the fields are semantically reserved/opaque, callers should not infer individual bit meaning from this chunk.
- The line range terminates before the mask macros for `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`, so that register's visible definition is incomplete in this chunk.

## Dependencies

- This file is paired with DCE 12.0 register-offset headers and with AMDGPU/DC register access macros, normally helpers that take a register name plus `*_MASK` and `*_SHIFT` constants to perform packed bitfield operations.
- Correct interpretation depends on the DCE 12.0 ASIC register specification. The macro names expose field intent but not legal values, reset defaults, side effects, sequencing rules, timing requirements, or whether fields are read-only/write-only/write-one-to-clear.
- The GPIO/AUX/DDC/HPD macros are likely consumed by AMD display GPIO, I2C-over-AUX/DDC, HPD, panel-power, and connector-detection code outside this header.
- The UNIPHY and DPCS macros are dependencies for display-link bring-up, transmitter calibration, low-power link control, and interrupt handling code outside this chunk.
- The DPRX AUX/DPHY macros are dependencies for DisplayPort receiver-side support, DPCD/EDID/message buffer handling, link training, error counting, dynamic deskew, and DMCU interrupt coordination outside this header.
- Macro stability depends on generated naming conventions in neighboring chunks of this same file. Adjacent chunks define preceding/following registers in the same DCE 12.0 namespace.

## Risks

- This is a high-blast-radius generated hardware header: a wrong bit position or mask can silently misprogram display hardware, causing link-training failures, HPD/DDC/AUX breakage, panel power sequencing errors, interrupt storms, or unreadable status.
- The repeated register families are easy to copy/paste incorrectly. DDC1-DDC6, AUX1-AUX6, HPD1-HPD6, DPHY lanes 0-3, and semaphores 0-7 all rely on consistent indexing and bit spacing.
- Several field names contain `MASK_MASK` because the field itself is named `MASK`. This is intentional in the generated naming scheme, but it is visually confusing and can lead to mistaken grep-based edits.
- Hardware side effects are not represented. Fields named `ACK`, `CLEAR`, `RESET`, `RUN`, `PD`, `PWR_OK`, `OCCUR`, or `PENDING` require caller knowledge about write polarity, read-clear behavior, and sequencing.
- Full-width `0xFFFFFFFFL` masks for reserved or data registers make it possible for callers to overwrite all bits. For reserved macro-control registers, this should only be done by code that has external ASIC-specific knowledge.
- The visible chunk begins after earlier UNIPHY calibration definitions and ends before the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` register is complete, so isolated validation of family completeness is not possible from this range alone.
- Literal signedness and width can be subtle for high-bit masks with the `L` suffix. Existing kernel bitfield helpers usually handle this pattern, but ad hoc arithmetic or comparisons could be fragile.

## Unresolved Cross-Chunk References

- The preceding chunk likely contains earlier UNIPHY impedance-calibration definitions for links A-D and the start of the DCIO/UNIPHY calibration family; this chunk starts at `UNIPHY_IMPCAL_PSW_CD`.
- The following chunk is required to complete `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS`, including at least its mask definitions and any remaining fields after line 12071.
- Register address definitions for these names are outside this file or in a paired `dce_12_0_offset.h`-style header; this chunk only supplies bitfield packing constants.
- Driver code that actually uses these macros is outside this generated header, so legal values, programming order, polling loops, interrupt acknowledgement rules, and reset/calibration sequences cannot be confirmed here.
- The ASIC generation source for this header is not present in the chunk. If discrepancies are suspected, the authoritative register database or generated-header pipeline must be checked elsewhere.


### chunk_9a2666408f57_0006 lines 12072-14858

# Chunk Research: chunk_9a2666408f57_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 12072-14858

## Scope

This chunk is a middle slice of the generated DCE 12.0 register shift/mask header. It contains `#define` constants for hardware register fields, not executable C logic. The macros pair each register field with a `__SHIFT` bit offset and a `_MASK` value used by AMDGPU display code to compose, update, or decode memory-mapped display-controller registers.

The requested range begins inside the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` macro group, after its shift definitions and at its mask definitions, and ends after only the first field of `LB0_LB_BUFFER_STATUS`. The range therefore is not syntactically or semantically a complete register-block slice.

## APIs And Data Defined

- DPRX/DCRX fields: tail-end DisplayPort receiver DPHY status flags for symbol/disparity/test-pattern threshold events, SR-lock detection, loss-of-align/deskew, excessive error, deskew FIFO overflow, a spare 32-bit DPHY register, DCRX clock-gating disables, soft resets, light-sleep disables, clock delay controls, test-clock selection, and many full-width `DCRX_PHY_MACRO_CNTL_RESERVED0..379` registers.
- Audio fields: I2S0/I2S1 and SPDIF0/SPDIF1 controls, status bits, CRC-test controls/data, continuous-repeat counts, and `ZCAL_MACRO_CNTL_RESERVED0..4`.
- Azalia fields: repeated index/data windows for `AZF0STREAM0..15`, `AZF0ENDPOINT0..7`, and `AZF0INPUTENDPOINT0..7`. Stream index registers expose 8-bit `AZALIA_STREAM_REG_INDEX` plus `AZALIA_STREAM_REG_WRITE_EN`; endpoint index registers expose 14-bit endpoint register indices; data windows are full 32-bit.
- DCP0 graphics plane fields: enable/control, tiling/swizzle, surface addresses and high address bits, pitch, viewport offsets/start/end, gamma/CSC matrices, update/flip controls, DFQ status, primary-flip interrupts, compression/FBC surface controls, outstanding request limits, prescale, denorm, clamp/round, keying ranges, degamma/gamut/remap, spatial dither, CRC, DVMM PTE controls, GSL, stereosync, rotation, XDMA underflow and flip diagnostics, regamma LUT programming, alpha control, and surface counters.
- LB0 line-buffer fields: data format, memory sizing/status, desktop height, vline/vline2/vblank counters and interrupts, sync-reset selection, black/keyer color registers, buffer level/urgency registers, and the first `LB0_LB_BUFFER_STATUS__LB_BUFFER_EMPTY_MARGIN__SHIFT` macro.

These definitions are an API to the register-access macro layer: code can refer to field names such as `GRPH_SW_MODE`, `REGAMMA_CNTLA_EXP_REGION0_LUT_OFFSET`, or `LB_MEMORY_SIZE` through register-field tables rather than hard-coding bit positions.

## Control Flow

There is no runtime control flow in this header chunk. Control flow appears only in consuming driver code:

- Register helper macros such as `REG_UPDATE`, `REG_UPDATE_N`, `REG_SET`, and related generated field-list machinery select the relevant `__SHIFT` and `_MASK` constants and perform read-modify-write operations on MMIO registers.
- DCE 12.0 display initialization includes this header from files such as `dce120_timing_generator.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, GPIO helpers, and `dce120_resource.c`.
- DCP0 fields feed display-plane programming paths. For example, `GRPH_CONTROL` fields are used by mem-input tiling setup to program GFX9 swizzle, bank, pipe, shader-engine, and color-expansion fields.
- LB0 fields feed transform/line-buffer setup. `dce_transform.h` maps `LB0_LB_DATA_FORMAT`, `LB0_LB_MEMORY_CTRL`, clamp, dither, gamut, CSC, and regamma fields into transform register tables.
- Azalia stream/endpoint fields are indirect register-window controls: consumers write an index field, optionally set a write-enable bit for stream windows, and read or write the paired data register.

## State And Data Effects

- The header itself has no storage and mutates no software state.
- The macros describe hardware state and therefore indirectly control display behavior when consumed: graphics-plane enablement, pixel format/depth, memory tiling, surface base addresses, cursor state, gamma/LUT curves, CSC/gamut transforms, dithering, vblank/vline interrupt state, buffer urgency, and audio stream/endpoint register selection.
- Status/interrupt field groups use common hardware conventions: `*_OCCURRED`/`*_INT_OCCURRED` report latched events, `*_ACK` or clear fields acknowledge them, `*_MASK` fields suppress interrupts, and `*_TYPE` fields select interrupt behavior.
- Many address fields intentionally mask off low bits, commonly shifting addresses by 8 bits with masks such as `0xFFFFFF00L` and using separate 8-bit high-address registers. Consumers must preserve the expected alignment and high/low split.
- Reserved macro groups expose full-width `0xFFFFFFFFL` register payloads but do not define semantics in this chunk.

## Dependencies

- Register offsets and base indices live in the companion `dce_12_0_offset.h`; this chunk only defines field-level masks and shifts.
- The generated naming convention depends on AMDGPU display register helpers that derive field names from `REG_FIELD_LIST` and `*_MASK_SH_LIST` tables.
- DCP0/LB0 consuming tables are outside this file, notably in `drivers/gpu/drm/amd/display/dc/dce/dce_transform.h` and DCE mem-input code.
- The same header is selected by DCE 12.0-specific display sources, so the correctness of these constants depends on DCE 12.0 register layout rather than older DCE 6/8/10/11 layouts or newer DCN layouts.
- Hardware semantics for field values, enumerations, write-one-to-clear behavior, and reserved registers are not documented by this header; they come from ASIC register specifications and consuming driver conventions.

## Risks And Invariants

- Boundary risk: line 12072 starts after the `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` shift macros, and line 14858 is followed by the rest of `LB0_LB_BUFFER_STATUS`. Any generated documentation or parser must merge adjacent chunks to recover complete register groups at both edges.
- Shift/mask consistency is the main invariant. A field's mask must correspond to its shift and width; a mismatch would silently corrupt MMIO read-modify-write operations.
- Register-family alignment matters. DCP0 masks must stay aligned with `mmDCP0_*` offsets, and LB0 masks must stay aligned with `mmLB0_*` offsets. Reusing these masks with another generation's offsets can program the wrong bits.
- Full-width reserved macros are risky to write through because the header provides no safe bit-level meaning; consumers should treat them as opaque unless another hardware document defines them.
- Interrupt/status fields can be destructive if misused: writing an ACK or clear bit when intending to update a mask bit can drop pending events.
- Address masks imply alignment. Passing byte addresses without applying the expected shift/mask protocol can truncate low address bits or fail to program high bits.
- The DCP0 regamma and LUT fields are dense and highly positional; swapping region offsets, segment counts, or A/B curve fields would produce wrong color output without an obvious compile-time error.

## Unresolved Cross-Chunk References

- The complete `DPRX_DPHY_BS_INTERVAL_ERROR_THRESH_EXCEEDED_STATUS` group begins before this chunk.
- The complete `LB0_LB_BUFFER_STATUS` group continues after this chunk, along with later LB0 MVP and DCFE0 blocks.
- The address definitions for all registers in this chunk are in `dce_12_0_offset.h`, outside the requested range.
- Consuming register tables and helper macros that bind these constants into structures are outside this chunk.
- Enumerated meanings for field values, especially graphics formats, swizzle modes, color/gamma modes, audio stream indices, and reserved registers, are not visible here.


### chunk_1ea077438caf_0007 lines 14859-17353

# Chunk Research: chunk_1ea077438caf_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 14859-17353

## Scope and Role

This chunk is a generated AMD DCE 12.0 register shift/mask header slice. It exposes C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by DRM/AMDGPU display code when reading, writing, or composing display controller registers.

The range starts in the middle of the `LB0_LB_BUFFER_STATUS` definition and then covers complete macro groups for multiple display blocks: `DCFE0`, `DC_PERFMON3`, `DMIF_PG0`, `SCL0`, `BLND0`, `CRTC0`, `FMT0`, and much of `DCP1`. It ends in the middle of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`, so both boundaries require adjacent chunks for complete register coverage.

## Visible APIs and Data Definitions

The visible API is entirely macro-based. There are no functions, structs, enums, or executable statements in this range.

- `LB0` tail fields cover line-buffer empty/full status, no-outstanding-request status, MVP AFR flip mode/FIFO reset, MVP flip line number insertion, and MVP swap-lock control.
- `DCFE0` fields cover display frontend clock gating, soft reset controls, memory power control/status for DCP/LUT/regamma/scaler/cursor/LB/blender memories, miscellaneous self-refresh ECO enable, and flush status/clear/deep flush bits.
- `DC_PERFMON3` fields define performance counter setup, counted-value type, hardware stop selectors, counter state selectors, perfmon state/control, interrupt status/ack fields, and high/low counter readout fields.
- `DMIF_PG0` fields define display memory interface pipe arbitration weights, watermark masks, urgency level/ramp/static controls, stutter/self-refresh control, low-power controls, repeater programming, preprocessor check control, and DVMM status.
- `SCL0` fields define scaler coefficient RAM access, scaler mode, tap count, bypass/manual/automatic control, horizontal and vertical filter control/ratios/init phases, round offsets, update lock/status, sharpness, ALU control, coefficient RAM conflict status, viewport start/size, overscan, and mode-change detection/masking.
- `BLND0` fields define blender alpha/global-gain and mode controls, SM control, stereo/multiplane control, update timing/lock controls, underflow interrupt status/mask/ack, V-update lock, and register update status.
- `CRTC0` fields define timing, sync, trigger, flow-control, stereo, status, count, blanking, interlace, field indication, pixel readback, snapshot, start-line, interrupt, update-lock, test-pattern, MVP in-band, master enable/mode, colors, vertical interrupts, CRTC CRC windows/results, external timing sync, static-screen, 3D structure, GSL, range timing interrupt, and DRR control bitfields.
- `FMT0` fields define formatter clamp components, dynamic expansion, formatter control, bit-depth/dither/truncation settings, random seeds, clamp mode, CRC mask/result fields, side-by-side stereo, and 4:2:0 hblank early start.
- `DCP1` fields begin the second display controller pipe's DCP register masks: graphics enable/control, LUT bypass, swap, primary/secondary surface addresses and high address bytes, pitch, viewport offsets/start/end, input gamma, graphics update/flip/in-use status, DFQ, interrupts, compression address/pitch, outstanding request limits, prescale, input/output CSC matrices, common matrix A/B transforms, denorm/round/clamp/keying/degamma/gamut remap, spatial dither, cursor control/address/position/hotspot/color/update/stereo, DC LUT programming, DCP CRC, DVMM PTE control/arbitration, flip rate, GSL, LB data gap, stereo sync flip, hardware rotation, XDMA underflow detection control, regamma LUT and region programming, alpha control, and XDMA recovery surface address fields.

Each register field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted mask.

Some fields naturally produce names ending in `MASK_MASK`, for example `DCP1_REGAMMA_LUT_WRITE_EN_MASK__REGAMMA_LUT_WRITE_EN_MASK_MASK` or XDMA interrupt mask fields. These are generated names for hardware fields whose own names include `MASK`, not typographical errors visible from this chunk.

## Control Flow

There is no local control flow. At compile time, the preprocessor substitutes these constants into driver code. At runtime, control flow is in consumers that use these constants with AMD register helpers to:

- isolate a field from a 32-bit register value with `(value & FIELD_MASK) >> FIELD_SHIFT`;
- compose a field by shifting a value and masking it before a write;
- update one field while preserving unrelated register bits;
- poll status/interrupt/ack fields for display pipeline state.

The register groups imply a common display-programming sequence outside this header: enable clocks/resets and memory power (`DCFE0`), configure memory fetch and watermarks (`DMIF_PG0`), configure scaler/blender/CRTC/formatter pipe state (`SCL0`, `BLND0`, `CRTC0`, `FMT0`), then program graphics plane, color, cursor, LUT/regamma, and flip state (`DCP1`). That sequence is inferred from register naming only; it is not implemented in this chunk.

## State and Hardware Semantics

The macros describe hardware state, not software storage.

- Status fields expose live or latched hardware state, such as line-buffer empty/full conditions, no-outstanding-request state, flush completion, performance counter active/interrupt state, DMIF DVMM status, scaler coefficient RAM conflicts, blender underflow, CRTC status/position/frame counters, CRC results, and XDMA cache underflow status.
- Control fields drive persistent hardware configuration, such as clock gates, soft resets, memory power modes, watermarks, scaler ratios, CRTC timing, formatter dithering, graphics surface addresses, color-space matrices, LUT/regamma tables, cursor parameters, GSL sync behavior, and DVMM PTE behavior.
- Ack and clear fields appear throughout the chunk (`*_ACK`, `CLEAR_*`, interrupt ack bits). Their write semantics must be verified against the hardware programming guide or driver call sites; this header only provides bit positions.
- Address fields are split into low/high register halves for graphics, cursor, compression, and XDMA recovery surfaces. The low address fields often start at bit 8 and use masks such as `0xFFFFFF00L`, while high fields cover upper address bits.
- Repeated indexed region registers, especially regamma `REGION_0_1` through `REGION_14_15`, pack two neighboring regions into one register with low and high half fields for LUT offset and segment count.

## Dependencies

- This header slice depends on the rest of `dce_12_0_sh_mask.h` for complete register coverage. The chunk boundaries cut through two register definitions and omit many sibling pipe instances.
- Consumers need matching register address definitions, typically from the paired DCE 12.0 address header (`dce_12_0_d.h`) or generated register-offset headers, because this file only defines shifts and masks.
- Downstream code normally uses these constants through AMDGPU/DC register helper macros such as field set/get/update helpers and MMIO read/write wrappers. Those helpers are outside this chunk.
- Hardware meaning depends on the DCE 12.0 display block specification. The header records numeric bit layouts but does not define value enumerations, legal ranges, write ordering, reset values, or side effects.
- The file is generated-style data and must stay synchronized with other generated ASIC register headers for the same IP version, including address, default, and field-value headers when present.

## Risks and Invariants

- The range starts after `LB0_LB_BUFFER_STATUS__LB_BUFFER_EMPTY_MARGIN__SHIFT` and ends before the masks for `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`. Any per-file merge must combine adjacent chunks to avoid treating these register groups as incomplete.
- A wrong shift/mask pair can silently corrupt hardware programming. These constants are shared low-level definitions, so errors can affect modesetting, page flips, power management, cursor, CRC, or underflow handling.
- Many one-bit fields are status, mask, or ack bits with similar names. Confusing `*_STATUS`, `*_MASK`, and `*_ACK` fields in callers can lose interrupts, clear latched events unexpectedly, or leave events masked.
- Multi-bit fields have implicit width constraints that are not expressed by the macros. Callers must clamp or validate values before shifting them into fields such as scaler ratios, CRTC timing, surface addresses, LUT indexes, regamma slopes, and matrix coefficients.
- Register families are instance-specific. This chunk includes pipe/block `0` for `DCFE`, `DMIF_PG`, `SCL`, `BLND`, `CRTC`, and `FMT`, but includes `DCP1` rather than `DCP0`. Callers must use the mask set matching the address instance they program.
- Fields named with repeated `MASK` suffixes can be misread by tooling or reviewers. They are valid generated symbols, but search/report tooling should avoid collapsing them as duplicates.
- Address fields with low bits omitted imply alignment requirements. Software that writes unaligned physical/GPU addresses may lose low bits or program invalid surface locations.
- Power, reset, and clock-gating fields can have ordering requirements with status polling. The macros alone do not encode those waits or dependencies.

## Unresolved Cross-Chunk References

- The beginning of `LB0_LB_BUFFER_STATUS` is in the previous chunk, including at least `LB_BUFFER_EMPTY_MARGIN__SHIFT` and preceding LB0 urgency/status definitions.
- The rest of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` continues after line 17353, including later XDMA underflow interrupt mask/ack shifts and all masks for the same register.
- Other DCP1 registers after XDMA underflow status, plus later display blocks and pipe instances, are outside this chunk.
- The corresponding address macros for every register group are outside this `_sh_mask` file slice and must be resolved from the generated address headers during whole-file or folder-level research.
- Actual control-flow use of these fields is not visible here; driver call sites in AMDGPU/DC decide programming order, polling loops, interrupt semantics, and validation of field values.


### chunk_ec0fd34c976a_0008 lines 17354-19857

# Chunk Research: chunk_ec0fd34c976a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 17354-19857

## Scope

This chunk is a generated AMD DCE 12.0 register field shift/mask header segment. It contains no functions, structs, runtime branches, or executable control flow. Its API surface is a large set of C preprocessor constants used by AMDGPU display code to pack, extract, test, and acknowledge fields in memory-mapped display controller registers.

The chunk begins inside `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` and ends at the first field of `DCP2_REGAMMA_CNTLA_END_CNTL1`, so both edges are partial register definitions. The complete register definition context for the first and last registers is in adjacent chunks.

Major address blocks visible in this chunk:

- Tail of `dce_dc_dcp1_dispdec`: final DCP1 XDMA underflow/flip/surface-counter masks.
- `dce_dc_lb1_dispdec`: line-buffer 1 format, memory, vline/vblank interrupts, keyer, buffer status, urgency, and MVP swap/AFR controls.
- `dce_dc_dcfe1_dispdec`: DCFE1 clocking, soft reset, memory power control/status, misc, and flush status.
- `dce_dc_dc_perfmon4_dispdec`: perf counter and perf monitor control/state/value/interrupt masks.
- `dce_dc_dmif_pg1_dispdec`: DMIF pipe arbitration, watermark, urgency, stutter, low-power, repeater, preprocessor, and DVMM status masks.
- `dce_dc_scl1_dispdec`: scaler coefficient RAM, filter, viewport, overscan, update, conflict, and mode-change masks.
- `dce_dc_blnd1_dispdec`: blender control, stereo mode, update, underflow interrupt, v-update lock, and register-update status masks.
- `dce_dc_crtc1_dispdec`: CRTC timing, sync, triggers, counters, stereo, snapshot, interrupts, update locks, CRC, external timing sync, static screen, 3D structure, GSL, and DRR masks.
- `dce_dc_fmt1_dispdec`: formatter clamp, dynamic expansion, pixel encoding/subsampling, bit-depth/dither, CRC, stereo, and 4:2:0 hblank masks.
- Start of `dce_dc_dcp2_dispdec`: DCP2 graphics plane, surface addresses, color conversion matrices, cursor, LUT, CRC, DVMM/PTE, GSL, XDMA underflow, and regamma startup masks.

## APIs

The public interface is macro-only. Each field usually has two constants:

- `REGISTER__FIELD__SHIFT` gives the bit position used when constructing or decoding a register value.
- `REGISTER__FIELD_MASK` gives the bit mask for the field.

The macro prefixes encode display pipe or functional block instance:

- `DCP1_`, `LB1_`, `DCFE1_`, `DMIF_PG1_`, `SCL1_`, `BLND1_`, `CRTC1_`, and `FMT1_` describe pipe/block instance 1.
- `DC_PERFMON4_` describes performance monitor instance 4.
- `DCP2_` begins graphics plane/controller instance 2 near the end of the chunk.

These constants are typically consumed by register access helpers in AMD display code, such as read/modify/write helpers that combine an address macro from a companion register-address header with these shift/mask macros. This chunk itself does not define the register addresses, enum values for field meanings, or helper macros.

## Control Flow

There is no executable control flow. The logical flow is the generated register ordering:

1. Complete the tail of DCP1 XDMA underflow and flip/surface-counter status fields.
2. Define the pipe-1 display pipeline from line buffer (`LB1`) through DCFE, DMIF, scaler, blender, CRTC, and formatter.
3. Start the next graphics controller instance (`DCP2`) with plane format/addressing, color pipeline, cursor, LUT, CRC, DVMM, GSL, XDMA, and regamma fields.

Within each register comment, definitions follow a stable pattern: all `__SHIFT` constants first, then corresponding `_MASK` constants. Driver code using these macros depends on that naming convention rather than on this file having functions or call relationships.

## State

The represented hardware state is display-pipe register state, not C program state. Important state categories visible here include:

- Plane and flip state: DCP1/DCP2 surface addresses, high address bits, in-use address, pitch, DFQ controls, flip pending/taken bits, flip interrupt bits, XDMA flip and underflow status.
- Line-buffer state: LB1 memory sizing, data format, vline/vblank status and acknowledgements, urgency thresholds, empty/full conditions, outstanding request status, and MVP AFR/swap-lock fields.
- Clock/reset/power state: DCFE1 clock gate disables, soft-reset bits, memory power force/disable/mode/status fields, and flush completion bits.
- Performance monitor state: DC_PERFMON4 counter selection, run/stop modes, counter state, counted values, high/low value fragments, and counter interrupt status/ack bits.
- Memory-interface state: DMIF_PG1 arbitration slots, watermarks, urgency/stutter/P-state policy, repeater timing, and DVMM forced-flip status/clear bits.
- Scaler/blender/formatter state: SCL1 coefficient RAM selection/data/update/conflict fields, viewport and overscan fields, BLND1 alpha/stereo/update/underflow fields, and FMT1 clamp/dither/CRC/pixel-encoding/subsampling fields.
- Timing-generator state: CRTC1 totals, blank/sync windows, triggers, force-count controls, stereo/snapshot status, interrupt masks/status/clear bits, CRC windows/data, external timing sync, static-screen detection, 3D structure, GSL, and DRR control.
- Color pipeline state: DCP2 input/output CSC matrices, common matrices, gamut remap, denorm/round/clamp, degamma/regamma, prescale, display LUT, and CRC fields.

State transitions such as interrupt acknowledgement, clear bits, update locks, reset requests, and pending/taken status are only exposed as bit definitions here. Their ordering and side effects are controlled by hardware and by driver code outside this chunk.

## Dependencies

Visible dependencies are naming and hardware-contract dependencies rather than C includes:

- Companion DCE 12.0 register address headers are needed to pair these field masks with actual MMIO register offsets.
- AMDGPU display register access helpers must know the same `REGISTER__FIELD` naming convention for shifts and masks.
- Hardware documentation or generated register databases define the semantic values for multi-bit fields such as pixel formats, CSC modes, stereo modes, interrupt types, clock modes, stutter policies, and memory power states.
- Adjacent chunks in this same header define the rest of partial registers and the rest of the DCP1/DCP2 instance families.
- The Linux DRM/AMDGPU display stack depends on these constants matching the DCE 12.0 hardware layout exactly; there is no runtime validation in this header.

## Risks And Edge Cases

- The chunk starts in the middle of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS`; consumers need the preceding chunk for `CNT`, `CNT_STATUS`, `FRAME_MASK`, and `FRAME_ACK` shift definitions.
- The chunk ends in the middle of `DCP2_REGAMMA_CNTLA_END_CNTL1`; the matching mask and subsequent regamma region definitions are outside this range.
- Several field names include suffixes such as `_MASK_MASK`, `_INT_MASK_MASK`, and `_MSK_MASK`. These are generated names for fields whose hardware name itself contains `MASK` or `MSK`; manual cleanup would risk breaking expected macro names.
- Most masks use `L`-suffixed constants. Call sites should preserve unsigned/width expectations when shifting or combining into 32-bit register values.
- Multi-bit fields encode hardware enums not visible here. Incorrect literal values can still fit the mask but program invalid hardware behavior.
- Interrupt/status fields commonly have separate occurred/status, clear/ack, mask, and type bits. The header does not say which bits are write-one-to-clear or read-only; driver code must follow block-specific programming sequences.
- Repeated pipe-instance patterns make copy/paste errors easy. For example, DCP2 fields mirror DCP1-style graphics fields but target instance 2; using a pipe-1 mask with a pipe-2 register address would be a silent compile-time success and a runtime bug.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DCP1_GRPH_XDMA_CACHE_UNDERFLOW_DET_STATUS` and earlier DCP1 graphics-plane fields.
- The following chunk contains the rest of `DCP2_REGAMMA_CNTLA_END_CNTL1` and later DCP2 regamma region definitions.
- Register offset macros for the registers named here are not in this chunk; they are expected in companion `*_offset.h` or related generated AMD ASIC register headers.
- Field value enumerations and programming sequences for clocks, resets, watermarks, scaling modes, CRC modes, color spaces, LUT formats, DVMM/PTE behavior, and interrupt clearing are not present.
- The higher-level AMDGPU display code that binds these masks to concrete MMIO accesses, locking, pipe selection, and update timing is outside this header segment.


### chunk_310266cf56bf_0009 lines 19858-22353

# Chunk Research: chunk_310266cf56bf_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 19858-22353

## Scope

This chunk is a slice of the generated DCE 12.0 register shift/mask header. It contains only comments and preprocessor constants; there are no functions, types, storage definitions, or executable statements.

The visible range contributes 2,132 `#define` macros: 1,066 `__SHIFT` constants and 1,066 matching `_MASK` constants. These encode bit positions and bit masks for display engine registers. The chunk begins with the final mask macro for `DCP2_REGAMMA_CNTLA_END_CNTL1` and ends before the final mask macro for `DCP3_CUR_STEREO_CONTROL`, so both boundaries are partial register blocks.

## APIs And Data Defined

The exported API surface is a generated macro catalog. Each register field is represented by a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset used when packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: the register mask for that field, usually a 32-bit hex literal with an `L` suffix.

Major register groups visible in this chunk:

- `DCP2_*`: regamma control A/B endpoint and region fields, alpha control, XDMA recovery and underflow/flip diagnostics, and graphics surface counters.
- `LB2_*`: line buffer data format, memory control/status, vertical line and blank interrupt/status bits, keyer colors, buffer urgency/status, no-outstanding-request status, and MVP flip controls.
- `DCFE2_*`: display front-end clock, soft reset, memory power control/status, misc, and flush fields.
- `DC_PERFMON5_*`: performance counter control, state, counter selection, value interrupt status/ack/mask, and counter value words.
- `DMIF_PG2_*`: display memory interface pipe arbitration, watermark masking, urgency levels, stutter/low-power controls, repeater programming, preprocessing, and DVMM status.
- `SCL2_*`: scaler coefficient RAM access, mode/tap/filter controls, viewport and overscan sizing, mode-change detection, update, sharpening, ALU, and coefficient conflict status.
- `BLND2_*`: blender control, stereo/multiplane control, update status/locking, and underflow interrupt fields.
- `CRTC2_*`: timing generator horizontal/vertical totals, syncs, triggers, counting, stereo, snapshot, interrupts, update locks, test pattern, master enable/update, colors, CRC, external timing sync, static screen, 3D structure, global swap lock, range timing, and dynamic refresh-rate controls.
- `FMT2_*`: formatter clamp, dynamic expansion, output format control, bit-depth truncation/dither/FRC, CRC masks/signatures, side-by-side stereo, and 4:2:0 hblank early start.
- `DCP3_*`: the start of the DCP3 plane block, including graphics enable/control/swap/surfaces/updates/flip/interrupts/compression, prescale, input/output CSC matrices, common matrices, denorm/round/clamp/keying, degamma/gamut remap, spatial dither, random seeds, cursor address/size/position/colors/update, request filtering, and the first part of cursor stereo control.

The chunk also contains address-block markers for `dce_dc_lb2_dispdec`, `dce_dc_dcfe2_dispdec`, `dce_dc_dc_perfmon5_dispdec`, `dce_dc_dmif_pg2_dispdec`, `dce_dc_scl2_dispdec`, `dce_dc_blnd2_dispdec`, `dce_dc_crtc2_dispdec`, `dce_dc_fmt2_dispdec`, and `dce_dc_dcp3_dispdec`.

## Control Flow

There is no local control flow. Runtime control flow appears only in code that includes this header and uses the macros to compose MMIO register values or decode MMIO register values.

Typical downstream use is expected to combine these field constants with register addresses from `dce_12_0_offset.h`, then read/write hardware registers through AMDGPU/DC register helpers. The consuming control flow lives in DCE 12.0 display code such as timing generator setup, interrupt service setup, hardware sequencing, GPIO translation/factory code, and resource construction. This chunk itself only supplies the bit layout constants those paths depend on.

## State And Data Effects

The macros define compile-time constants and do not allocate memory or mutate software state. Their practical state effect is indirect: any code that writes registers using these masks can alter display hardware state.

Important hardware state represented here includes:

- Plane 2 and plane 3 display pipeline state: regamma, graphics surface addresses, format, scaling, blending, CSC, cursor, and compression controls.
- Timing-generator state for CRTC2: totals, blanking, sync, interrupts, stereo, snapshots, CRCs, dynamic refresh, and master/update locks.
- Memory and buffering state: line buffer status/urgency, DCFE memory power, DMIF arbitration/stutter/low-power behavior, and DCP/DCP3 outstanding requests.
- Diagnostics and interrupts: underflow, vline/vblank, CRTC vertical/update/range timing, external sync, formatter CRC, performance counters, and blender underflow.

Correctness depends on each `__SHIFT` and `_MASK` pair matching the actual DCE 12.0 hardware register specification.

## Dependencies

- This file is protected by the `_dce_12_0_SH_MASK_HEADER` include guard, declared earlier in the same header.
- The macros are coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which supplies matching `mm...` register offsets and `_BASE_IDX` constants. For example, `mmDCP2_REGAMMA_CNTLA_END_CNTL1`, `mmFMT2_FMT_BIT_DEPTH_CONTROL`, and `mmDCP3_CUR_STEREO_CONTROL` are defined there.
- DCE 12.0 AMDGPU/DC files include both the offset and sh/mask headers, including `amdgpu/gmc_v9_0.c`, `display/dc/dce120/dce120_timing_generator.c`, `display/dc/irq/dce120/irq_service_dce120.c`, `display/dc/hwss/dce120/dce120_hwseq.c`, `display/dc/gpio/dce120/*`, and `display/dc/resource/dce120/dce120_resource.c`.
- The naming convention matches other generated ASIC register headers under `include/asic_reg/dce/` and `include/asic_reg/dcn/`, so shared helper macros may construct field names through register/field macro lists rather than spelling every macro directly.

## Risks And Invariants

- The requested range is not a syntactic unit. Line 19858 is only the `_MASK` half of `DCP2_REGAMMA_CNTLA_END_CNTL1`; its comment and `__SHIFT` half are on lines 19856-19857. Line 22353 omits `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK`, which is on line 22354.
- Shift/mask pair consistency is the core invariant. A field's mask must match its shift and width; a mismatch would silently corrupt MMIO packing/extraction.
- Register-block numbering matters. Many names are instance-specific (`DCP2`, `LB2`, `CRTC2`, `FMT2`, `DCP3`). Accidentally copying a mask between instances or ASIC generations could program the wrong plane/timing-generator block.
- These values are hardware-facing. Incorrect masks for control, update-lock, interrupt-ack, reset, memory-power, or surface-address fields can cause display corruption, missed interrupts, stuck updates, underflow, or writes to the wrong register bits.
- Several masks cover status and acknowledgement bits in the same register families. Consumers must preserve write-one-to-clear or ack semantics where applicable; the header does not encode access type.
- The constants look generated. Manual edits are high risk unless regenerated from the authoritative register database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- The start of `DCP2_REGAMMA_CNTLA_END_CNTL1` is immediately before this chunk, so the complete register block requires the previous chunk.
- `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK` is immediately after this chunk, and the later DCP3 LUT/regamma blocks continue beyond the range.
- The complete file-level include guard, copyright, earlier DCE/DCP/LB/CRTC blocks, and final `#endif` are outside this chunk.
- The authoritative register generator or hardware database that produced these masks is not visible here.
- Consumer code that maps these macros into concrete register reads/writes is outside the requested line range; full behavioral validation requires those chunks plus `dce_12_0_offset.h`.


### chunk_04fababb9ca0_0010 lines 22354-24849

# Chunk Research: chunk_04fababb9ca0_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 22354-24849

## Scope

This chunk is a generated-style register shift/mask segment for AMD DCE 12 display hardware. It contains only C preprocessor definitions for register bit fields; there are no functions, structs, enums, executable statements, storage definitions, or include directives in this range.

The range starts at the final mask define for `DCP3_CUR_STEREO_CONTROL`, then covers the end of the DCP3 block, full field metadata for several pipe-3 display blocks, and the beginning of the DCP4 block:

- Tail of `DCP3_CUR_STEREO_CONTROL`, then DCP3 LUT, CRC, DVMM PTE, flip/GSL/stereo, rotation, XDMA underflow, regamma, alpha, XDMA recovery, and surface counter fields.
- Full address-block sections for `LB3`, `DCFE3`, `DC_PERFMON6`, `DMIF_PG3`, `SCL3`, `BLND3`, `CRTC3`, and `FMT3`.
- Beginning of `DCP4`, from graphics enable/control/surface/prescale/input CSC/output CSC/common matrix A fields through the first two shift macros for `DCP4_COMM_MATRIXB_TRANS_C31_C32`.

The chunk has 2131 `#define` lines: 1066 `__SHIFT` macros and 1065 `_MASK` macros. The imbalance is caused by the requested boundaries: line 22354 is a mask whose shift appears in the previous chunk, while lines 24848-24849 are shifts whose masks appear in the next chunk.

## APIs And Data Surface

The API surface is entirely macro-based. Each register field is exposed as:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset used to position or extract the field.
- `<REGISTER>__<FIELD>_MASK`: the field mask within the register word, almost always with an `L` suffix.

These macros are intended to be paired with register address macros from `dce_12_0_offset.h`, for example `mmDCP3_DC_LUT_RW_MODE`, `mmCRTC3_CRTC_H_TOTAL`, `mmFMT3_FMT_CONTROL`, and `mmDCP4_GRPH_CONTROL`. Runtime code then uses helper macros such as `FD(reg__field)`, `get_reg_field_value()`, and `generic_reg_update_soc15()` to translate field names into masks and shifts.

Major field groups visible in this chunk:

- DCP3 display controller pipe fields: LUT programming (`DC_LUT_*`), PWL and 30-bit color data, LUT offsets, DCP CRC, DVMM PTE setup, flip-rate and GSL controls, stereo flip, hardware rotation, XDMA underflow diagnostics, regamma regions A/B, alpha, recovery surface, and surface counters.
- LB3 line-buffer fields: data format, memory control/status, desktop height, vline/vblank interrupts/status, black/keyer color fields, buffer urgency/status, MVP AFR flip FIFO/line insert, and MVP LB control.
- DCFE3 frontend fields: clock control, soft reset, memory power control/status, miscellaneous flags, and flush controls.
- DC_PERFMON6 fields: performance counter enables/selectors, counter state, perfmon control, threshold/mask state, and low/high counter values.
- DMIF_PG3 fields: pipe arbitration, watermark mask, urgency level, stutter and low-power controls, repeater programming, pre-processing control, and DVMM status.
- SCL3 scaler fields: coefficient RAM selection/data, mode, tap counts, bypass/replication, automatic mode, horizontal/vertical filter ratios and initial phases, update bits, sharpening, ALU control, conflict status, viewport, overscan, and mode-change detection/mask registers.
- BLND3 blender fields: blend control, SM control, secondary control, update lock/status, underflow interrupt, and register update status.
- CRTC3 timing generator fields: horizontal/vertical totals, blanking, sync A/B, triggers, force count, flow control, stereo, status/readback, update locking, VGA/test-pattern controls, MVP status, master enable/update, colors, vertical interrupts, CRC windows/data, external timing sync, static screen, 3D structure, GSL, range timing, and DRR control.
- FMT3 formatter fields: clamp components, dynamic expansion, format control, bit depth and dithering, random seeds, clamp control, CRC controls/signatures, side-by-side stereo, and 4:2:0 hblank early start.
- DCP4 initial graphics/color fields: graphics enable/control, LUT bypass and swap controls, primary/secondary surface addresses, pitch, offsets, start/end coordinates, input gamma, update/flip/interrupt status/control, DFQ status, compression metadata, outstanding request limit, prescale control/values, input CSC, output CSC, and common matrix A/B coefficients up to the partial `COMM_MATRIXB_TRANS_C31_C32` entry.

## Control Flow

There is no direct control flow in this chunk. It supplies constants for code that performs MMIO field operations elsewhere.

Visible consumer patterns in this repository are table-driven and macro-expanded:

- `dce120_resource.c` includes `dce_12_0_offset.h` and this header, then builds register tables using `SR()` and `SRI()` macros that combine base indexes with `mm...` register offsets.
- `dce120_timing_generator.c` includes this header and uses field names through `FD(reg__field)` in `CRTC_REG_UPDATE*`/`CRTC_REG_SET*` wrappers, plus `get_reg_field_value()` for status extraction.
- `dce120_hwseq.c`, `irq_service_dce120.c`, DCE 12 GPIO code, and `gmc_v9_0.c` include the same DCE 12 offset and shift/mask headers, so these definitions participate in display programming, interrupt handling, GPIO translation/factory setup, and some GMC diagnostics or setup paths.

All decisions about when to program a LUT, flip a surface, lock updates, enable interrupts, read CRCs, or adjust timing live in those consumers. This chunk only defines the bit encodings used by those operations.

## State And Invariants

The state represented here is immutable hardware register layout metadata encoded as preprocessor macros.

Important invariants visible in the range:

- Register field macros are organized in comment-delimited groups, with all shift defines for a register generally listed before all mask defines for that same register.
- Most fields are packed into 32-bit register masks. Full-register values use `0xFFFFFFFFL`; half-word coefficient/color fields commonly use `0x0000FFFFL` and `0xFFFF0000L`.
- Many paired coefficient or color registers use a repeated low/high pattern: field one at shift `0x0` with mask `0x0000FFFFL`, field two at shift `0x10` with mask `0xFFFF0000L`.
- DCP/LB/SCL/BLND/CRTC/FMT block numbers encode display-pipe instance identity. This chunk mostly describes pipe 3 and then starts pipe 4; consumers often calculate per-instance offsets from register address differences.
- Update-lock and pending bits appear across multiple blocks (`DCP3_*_UPDATE`, `SCL3_SCL_UPDATE`, `BLND3_BLND_UPDATE`, `CRTC3_CRTC_UPDATE_LOCK`, `DCP4_GRPH_UPDATE`), implying that consumers must preserve hardware update sequencing when touching related fields.
- Interrupt status/control registers often pair `*_OCCURRED` bits with `*_CLEAR`, `*_MASK`, `*_ACK`, or `*_MODE` fields; write-one-to-clear or mask semantics are determined by hardware and consumer code, not by this header.
- Several status registers expose readback or latch state, such as line-buffer vline/vblank status, DCFE memory power status, CRTC position/status/frame counts, FMT CRC signatures, and DCP surface/inuse status.

## Dependencies

Direct syntactic dependencies are minimal: this chunk only needs the C preprocessor. Semantic dependencies are broader:

- It depends on the opening header guard and earlier definitions in `dce_12_0_sh_mask.h`, outside this chunk.
- It is designed to be used with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which provides the matching `mm...` register addresses and base indexes.
- It depends on AMD's generated ASIC register source of truth for DCE 12; manual edits would need to stay consistent with the hardware programming guide or generator.
- Display code depends on exact macro spelling. Token-pasting helpers such as `FD(reg__field)` and register table macros fail at compile time if a field is renamed or if only a shift or mask half is available in the included header.
- Runtime correctness depends on common AMD register helpers interpreting `__SHIFT` and `_MASK` pairs consistently.

Observed include consumers for the DCE 12 shift/mask header include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

## Risks And Edge Cases

- Incorrect shift or mask constants would silently program the wrong hardware bits. In this area that could affect display timing, surface flips, line-buffer behavior, gamma/color conversion, CRC validation, interrupts, or power/stutter control.
- Partial register updates are especially risky for packed fields: a wrong mask can clear neighboring fields when helpers perform read-modify-write operations.
- Update-lock and pending-state fields are timing-sensitive. Misusing `*_UPDATE_LOCK`, `*_UPDATE_PENDING`, `*_SURFACE_UPDATE_*`, or CRTC master update fields can cause visible display corruption or missed flips.
- Interrupt definitions require correct clear/mask/ack handling. Treating a status bit as a normal writable field can either fail to clear an interrupt or accidentally mask future events.
- CRC and readback fields are diagnostic/status surfaces; stale or misread masks can produce false validation failures in display tests.
- The line-buffer, DMIF, DVMM, urgency, and stutter fields influence memory fetch behavior. Incorrect values can manifest as underflow, stutter, or power-management regressions rather than immediate compile failures.
- DCP3 and DCP4 use repeated names with only the block index changed. Copy/paste or generator errors can compile cleanly but bind consumers to the wrong pipe instance.
- The range boundary is not aligned to register groups. Any per-chunk analysis that assumes complete shift/mask pairs inside this chunk would be wrong for `DCP3_CUR_STEREO_CONTROL` and `DCP4_COMM_MATRIXB_TRANS_C31_C32`.

## Unresolved Cross-Chunk References

- The first line, `DCP3_CUR_STEREO_CONTROL__CURSOR_SECONDARY_OFFSET_MASK`, belongs to a register group whose comment and shift definitions are in the previous chunk.
- Earlier DCP3 cursor, surface, graphics, and base DCP setup fields are outside this range, so the full DCP3 pipe state cannot be reconstructed from this chunk alone.
- The chunk ends after `DCP4_COMM_MATRIXB_TRANS_C31_C32__COMM_MATRIXB_TRANS_C31__SHIFT` and `...C32__SHIFT`; the matching masks for that register and later DCP4 fields begin in the next chunk.
- DCP0-DCP2, LB0-LB2, SCL0-SCL2, BLND0-BLND2, CRTC0-CRTC2, and FMT0-FMT2 definitions are outside this range. Consumers may rely on symmetry across those instances.
- Matching register address macros are in `dce_12_0_offset.h`, not in this chunk. This chunk cannot by itself identify MMIO addresses or base-index segments.
- Hardware semantics for each field, including legal enum values and write-clear behavior, are not encoded here and must be resolved from AMD hardware documentation or runtime consumers.


### chunk_ed0a91e845c6_0011 lines 24850-27342

# Chunk Research: chunk_ed0a91e845c6_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 24850-27342

## Scope

This chunk is a generated-style register field header segment for AMD DCE 12.0 display hardware. It exports C preprocessor constants for bit shifts and bit masks. There are no functions, structs, inline routines, branches, loops, or direct memory accesses in this slice.

The line range begins inside the `DCP4_COMM_MATRIXB_TRANS_C31_C32` register definition and ends inside the `DCP5_GRPH_FLIP_CONTROL` register definition, so both edges are partial definitions whose complete context is outside this chunk.

## API Surface

The exported API is the macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are intended for register programming helpers elsewhere in the AMDGPU display stack. The macros encode field positions and masks for packed 32-bit display controller registers.

Visible address blocks and major macro groups:

- `DCP4_*`: display controller pipe 4 graphics, cursor, LUT, color, CRC, DVMM, XDMA, regamma, alpha, and surface counter fields.
- `LB4_*`: line buffer 4 data format, memory, vline/vblank status, keyer color, urgency, FIFO, MVP flip, and swap-lock fields.
- `DCFE4_*`: display front-end 4 clock gating, soft reset, memory power, misc, and flush fields.
- `DC_PERFMON7_*`: performance counter and perfmon control/state/value fields.
- `DMIF_PG4_*`: display memory interface page/pipe arbitration, watermark, urgency, stutter, low-power, repeater, preprocessing, and DVMM status fields.
- `SCL4_*`: scaler coefficient RAM, mode, tap, bypass, automatic/manual controls, horizontal/vertical filter ratios and init values, viewport, overscan, update, sharpening, ALU, and conflict/status fields.
- `BLND4_*`: blender control, update lock/status, and underflow interrupt fields.
- `CRTC4_*`: timing generator fields for totals, blanking, syncs, triggers, stereo, status, interrupts, CRC windows/data, external timing sync, static screen, 3D, GSL, and DRR control.
- `FMT4_*`: formatter clamp, dynamic expansion, format control, bit-depth/dither, CRC, side-by-side stereo, and 4:2:0 hblank fields.
- `DCP5_*`: beginning of display controller pipe 5 graphics enable/control, surface address, pitch, viewport, gamma, update, and partial flip-control fields.

## Control Flow

This chunk has no software control flow. The effective flow is the hardware data path implied by the register groups:

1. `DCP4_*` defines source plane configuration, color conversion/remap, cursor, LUT/regamma, and surface update state.
2. `LB4_*`, `DCFE4_*`, and `DMIF_PG4_*` define buffering, front-end power/reset/clocking, and memory-interface behavior for pipe 4.
3. `SCL4_*` defines scaler setup and viewport transformation.
4. `BLND4_*` defines blend-stage controls and update synchronization.
5. `CRTC4_*` defines timing, trigger, interrupt, CRC, synchronization, and dynamic refresh behavior.
6. `FMT4_*` defines final output formatting, clamp, dithering, CRC, and stereo/420 output behavior.
7. `DCP5_*` starts the next pipe's DCP register field definitions.

Driver code using these macros is expected to compose register values by shifting field values with the `__SHIFT` constants and masking with the matching `_MASK` constants before register writes or reads.

## State Represented

The macros describe hardware state fields, including:

- Plane enablement, graphics format, tiling/swizzle mode, surface base addresses, pitch, source offsets, and visible extents.
- Update-pending, update-taken, lock, multiple-update-disable, immediate-flip, XDMA flip, DRR, and multiflip controls.
- Cursor enablement, format, address, size, position, hot spot, colors, stereo offsets, and cursor update locking.
- Color pipeline state: degamma/regamma modes, gamut/remap matrices, denorm/round/clamp, alpha/keying ranges, LUT indexing/data, and write masks.
- Dither and CRC state in DCP and FMT blocks.
- Line-buffer memory sizing, vline/vblank status and interrupt masks, urgency thresholds, empty/full status, and outstanding request status.
- Clock gating, soft reset, memory power control/status, flush, and miscellaneous front-end controls.
- DMIF arbitration, watermarks, urgency, stutter, low-power, repeater, preprocessing, and DVMM status.
- Scaler coefficient RAM selection/data, tap counts, ratios, initial phases, viewport, overscan, update state, sharpening, ALU, and mode-change detection.
- CRTC timing, blank/sync windows, trigger A/B controls, force-count, flow control, stereo, status counters, snapshots, update locking, test pattern, interrupts, CRC windows, external timing sync, static screen, 3D, GSL, and DRR.

## Dependencies

This file is a low-level register definition dependency. It likely pairs with the corresponding DCE 12.0 register offset header, commonly named like `dce_12_0_offset.h`, because this slice supplies field positions and masks but not register addresses.

Downstream dependencies are display driver code paths that program DCE 12.0 hardware. They rely on the generated macro names staying stable and matching the hardware register layout. Any code using helper macros such as field setters/getters depends on the one-to-one relationship between each `__SHIFT` and `_MASK` definition.

The chunk also depends on adjacent chunks for complete register definitions at both boundaries:

- The first two lines are only the mask definitions for `DCP4_COMM_MATRIXB_TRANS_C31_C32`; its register comment and shift definitions are before line 24850.
- The final lines start `DCP5_GRPH_FLIP_CONTROL` and include only shift definitions through `GRPH_SURFACE_UPDATE_PENDING_MODE`; the remaining masks and fields continue after line 27342.

## Risks

- Boundary incompleteness: extracting this range alone gives incomplete definitions for `DCP4_COMM_MATRIXB_TRANS_C31_C32` and `DCP5_GRPH_FLIP_CONTROL`.
- Generated-header fragility: these constants are hardware ABI data. A wrong bit position or mask can silently misprogram display hardware.
- Repetition risk: many blocks are pipe-indexed copies (`DCP4`, `DCP5`, `LB4`, `SCL4`, `CRTC4`, `FMT4`). Manual edits are prone to copy/paste errors where the prefix or field width differs.
- Mask/shift coupling: callers must use the matching shift and mask for the same field. Mixing similarly named fields across pipe instances can target the wrong bits.
- Status/control ambiguity: some fields represent write-control bits, some are status bits, and some are write-one-to-clear or pending/taken bits. The macro names alone do not encode full access semantics.
- Width limits: many values are narrow fields inside 32-bit registers, such as 8-bit seed/address-high fields, 10-14 bit coordinates, 16-bit color/CRC fields, and single-bit control/status fields. Callers must clamp or validate values before composition.

## Unresolved Cross-Chunk References

- Prior chunk needed for the start of `DCP4_COMM_MATRIXB_TRANS_C31_C32`.
- Prior DCP4 chunks likely define the earlier graphics surface and matrix registers for pipe 4, needed to understand the full DCP4 sequence.
- Later chunk needed for the remainder of `DCP5_GRPH_FLIP_CONTROL` and subsequent DCP5 register groups.
- Register address definitions are not in this `_sh_mask.h` chunk; address mapping must be resolved from the corresponding offset header.
- Access semantics, reset values, and sequencing constraints are not visible in this generated mask header and must be resolved from AMD display driver code or hardware documentation.


### chunk_7d56f5569aff_0012 lines 27343-29839

# Chunk Research: chunk_7d56f5569aff_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 27343-29839

## Scope

This chunk is a contiguous slice of the generated AMD DCE 12.0 register shift/mask header. It contains preprocessor constants only: no functions, types, storage definitions, or executable control flow are introduced in this range.

The range starts in the middle of the `DCP5_GRPH_FLIP_CONTROL` register definition, after its `__SHIFT` constants and at the first visible `*_MASK` constant. It then covers the rest of the visible DCP5 display pipe 5 register fields, several following display pipe address blocks, the CRTC5 timing block, and the beginning of the FMT5 formatter block. The range ends in the middle of `FMT5_FMT_BIT_DEPTH_CONTROL`, after the temporal dither reset mask but before the `FMT_25FRC_SEL`, `FMT_50FRC_SEL`, and `FMT_75FRC_SEL` masks.

The visible address-block boundaries inside the chunk are:

- continuing `dce_dc_dcp5_dispdec` from the previous chunk through `DCP5_GRPH_SURFACE_COUNTER_OUTPUT`
- `dce_dc_lb5_dispdec`
- `dce_dc_dcfe5_dispdec`
- `dce_dc_dc_perfmon8_dispdec`
- `dce_dc_dmif_pg5_dispdec`
- `dce_dc_scl5_dispdec`
- `dce_dc_blnd5_dispdec`
- `dce_dc_crtc5_dispdec`
- beginning `dce_dc_fmt5_dispdec`

## APIs And Data Contract

The public surface is the set of `#define` names consumed by DCE 12.0 display code and register access helpers. This chunk contributes 2131 field constants: 1065 `__SHIFT` constants and 1066 `_MASK` constants. They are grouped under 343 visible register names.

Macro groups by block:

- `DCP5`: 654 defines across 136 register groups, covering graphics surface update/flip state, DFQ status, interrupts, compressed-surface address fields, prescale, input/output CSC matrices, common matrices, denorm/round/clamp/keying, degamma/gamut remap, spatial dithering, cursor control and update, LUT access, DCP CRC, DVMM PTE control, GSL, XDMA flip/recovery/underflow telemetry, regamma regions, alpha, and surface counters.
- `LB5`: 174 defines across 32 register groups, covering line-buffer data format, memory control/status, vline/vblank interrupt state, sync reset selection, keyer colors, buffer level/urgency/status, outstanding request status, MVP AFR flip controls, and MVP line insertion.
- `DCFE5`: 126 defines across 7 register groups, covering DCFE clock control, soft reset, memory power control/status, misc state, and flush control.
- `DC_PERFMON8`: 128 defines across 9 register groups, covering performance-counter selection, state, enable/reset control, counter-value interrupt configuration, and high/low counter values.
- `DMIF_PG5`: 92 defines across 11 register groups, covering pipe arbitration, watermark masking, urgency/stutter/low-power controls, repeater programming, pre-processing check control, and DVMM status.
- `SCL5`: 124 defines across 29 register groups, covering coefficient RAM access, scaler mode/tap/filter settings, viewport/overscan, update, sharpness/ALU controls, conflict status, and mode-change detection/masks.
- `BLND5`: 86 defines across 7 register groups, covering blender mode, alpha mode, stereosync, feedthrough, background color, global alpha, dig feeder enable, underflow interrupt, v-update lock, and register update status.
- `CRTC5`: 678 defines across 106 register groups, covering horizontal/vertical timing, vtotal/DRR control, sync generation, trigger controls, frame/count status, blank/interlace/stereo/snapshot/update locks, test patterns, master update, MVP in-band status, colors, vertical interrupts, CRC windows/data, external timing sync, static screen detection, 3D structure, GSL timing, range timing interrupts, and DRR control.
- `FMT5`: 69 defines across 6 register groups, covering clamp component limits, dynamic expansion, formatter control, and the first part of bit-depth/truncation/dithering control.

Every macro follows the generated naming contract:

```c
#define <REGISTER>__<FIELD>__SHIFT  <bit offset>
#define <REGISTER>__<FIELD>_MASK    <bit mask>
```

The macros are intended to be paired with register address constants from companion generated headers such as `dce_12_0_d.h` and with register read/modify/write helpers in the AMD display driver. Consumers use the shift and mask values to encode or extract bitfields without hard-coding offsets.

## Control Flow

There is no runtime control flow in this chunk. At compile time, inclusion of `dce_12_0_sh_mask.h` exposes these constants to C translation units.

The runtime control flow that depends on this data lives in AMDGPU display and graphics code that includes this header. Repository-wide visible include users include:

- `drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

The typical consumer flow is: choose a DCE 12.0 register address, compose a new register value by clearing the field mask and OR-ing a shifted field value, then write it through MMIO; or read an MMIO register, mask and shift the field, and branch in driver code based on the decoded value.

## State And Semantics

The header itself holds no mutable state. Its constants describe hardware state layouts for the DCE 12.0 display engine, especially pipe instance 5. Mutability is in the hardware registers addressed by other generated headers and accessed by driver code.

Important state domains represented by this chunk include:

- Graphics plane state: surface address-in-use fields, flip controls, DFQ reset/status, update/interrupt status, compressed surface fields, XDMA flip and recovery telemetry, cursor state, and surface counters.
- Color pipeline state: prescale values, input/output CSC matrices, common matrices, denorm, output rounding/clamping, keying, degamma, gamut remap, LUT access, regamma piecewise regions, alpha, formatter clamps, and bit-depth/dither controls.
- Scanout and timing state: line-buffer configuration, scaler coefficients/viewport/filtering, blender control and underflow state, CRTC timing totals, sync controls, blank/interlace/stereo controls, update locks, vertical interrupts, CRC windows, external timing sync, static screen, 3D structure, GSL, range timing, and DRR.
- Power/performance/status state: DCFE clock/reset/memory power/flush controls, DMIF arbitration/watermark/urgency/stutter controls, DVMM status fields, and perfmon counter selection/value/interrupt fields.

The numeric values are semantic hardware contracts. For example, a `*_MASK` value defines which bits of a 32-bit MMIO register belong to a field, while the matching `__SHIFT` value defines the least-significant bit position for encoding and decoding that field.

## Dependencies

This chunk depends on generated DCE 12.0 register address and offset headers for complete use. The shift/mask macros alone do not identify MMIO addresses; they must be paired with companion register definitions and instance-offset tables from the same ASIC register family.

The visible macros also depend on AMD display driver helper conventions. Code using these constants commonly relies on helper macros or functions that take a register address, a field mask, and a shift value to perform read/modify/write operations.

Hardware dependencies include the DCE 12.0 display block layout and the meaning of each pipe-5 register field. The source file appears generated from an ASIC register database; the generator and hardware database are not visible in this chunk.

Cross-file similarities are visible with other generated ASIC headers, such as DCN `*_sh_mask.h` files that define matching formatter bit-depth fields. Those similarities help show the naming pattern but do not prove that every DCE 12.0 field has identical semantics across ASIC families.

## Risks And Invariants

- The chunk starts and ends inside register definitions. `DCP5_GRPH_FLIP_CONTROL` needs the preceding lines for its `__SHIFT` constants, and `FMT5_FMT_BIT_DEPTH_CONTROL` needs the following lines for its final three FRC-selection masks.
- The file is generated data. Manual edits to bit positions or masks are high risk because there is no local executable logic to catch a wrong bitfield at compile time.
- Shift/mask pairs must stay synchronized. A correct mask with an incorrect shift, or the reverse, can silently encode the wrong field value into hardware.
- Register-name prefixes encode block and pipe instance. Accidentally using a `DCP5`, `LB5`, `SCL5`, `BLND5`, `CRTC5`, or `FMT5` field with another instance's address can write the wrong pipe or decode unrelated bits.
- Several fields are status, clear, pending, interrupt, reset, lock, or power-control bits. Even though this header is inert, consumers may trigger hardware side effects when writing masks for fields such as interrupt clear, soft reset, flush, update lock, underflow clear, CRC reset, static-screen clear, or timing-sync clear.
- Many color and timing fields are multi-bit fixed-point or packed values. The masks define storage width but not value range policy, scaling, signedness, or legal enumerations; those rules must come from hardware docs or higher-level driver code.
- The address-block comments are structural metadata, not C symbols. Tools that parse only `#define` lines may lose the block grouping needed to understand pipe ownership.

## Unresolved Cross-Chunk References

- The beginning of `DCP5_GRPH_FLIP_CONTROL` is before line 27343, including the visible fields' `__SHIFT` constants at lines 27339-27342.
- The earlier part of the DCP5 address block, including the block marker and preceding graphics plane register groups, is outside this chunk.
- The final masks for `FMT5_FMT_BIT_DEPTH_CONTROL` continue after line 29839 at lines 29840-29842, followed by additional FMT5 dither seed, clamp, CRC, and formatter registers.
- Companion generated headers that provide register addresses, base indices, and instance offsets are outside this chunk.
- The driver code that gives these fields operational behavior is outside this chunk; this report can identify likely consumers from includes but not the full write/read paths for every field.
- The ASIC register database or generator that produced the constants is not present here, so the hardware-level derivation of each mask and shift remains external.


### chunk_dc6d0e9829f5_0013 lines 29840-32339

# Chunk Research: chunk_dc6d0e9829f5_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 29840-32339

## Scope

This chunk is a generated AMD DCE 12.0 register shift/mask header slice. It exports C preprocessor constants only: register field `__SHIFT` values and corresponding `_MASK` values. There are no functions, structs, runtime branches, or direct MMIO accesses in this chunk. The APIs are the macro names consumed by AMDGPU display code to construct, extract, or update bitfields for DCE display frontend, underlay/video, scaler, color management, display clock/frontend control, perf counters, DMIF, blender, and CRTC video timing blocks.

The slice starts in the middle of `FMT5_FMT_BIT_DEPTH_CONTROL` masks and ends in the middle of `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`.

## Exported Macro Families

- `FMT5_*` tail constants cover formatter dither, clamp, CRC, side-by-side stereo, and 4:2:0 hblank early-start fields. The first visible lines are only the final FRC-selection masks for `FMT5_FMT_BIT_DEPTH_CONTROL`; their matching shifts and earlier masks are before this chunk.
- `UNP0_*` constants cover the underlay plane block: graphics enable/control, luma/chroma tiling parameters, swap/crossbar selection, primary/secondary/top/bottom surface addresses and high-address bits, pitch, source offsets, start/end coordinates, update control, outstanding request limit, in-use surface address readback, DVMM PTE behavior, PTE arbitration, graphics interrupt status/control, stereosync flip, flip control, CRC, line-buffer gap, and hardware rotation.
- `LBV0_*` constants cover the line buffer/video block: data format, memory control/status, desktop height, vline/vline2 ranges and counters, interrupt masking, vline/vblank status, sync reset select, black/keyer color fields, buffer level/urgency/status, and no-outstanding-request status.
- `SCLV0_*` constants cover video scaler programming: coefficient RAM selection and tap data, scaler mode/tap/control registers, manual/automatic replication, horizontal and vertical filter control/ratio/init fields for luma and chroma, viewport start/size, overscan, mode-change detection/masking, and bottom-field filter init fields.
- `COL_MAN0_*` constants cover color-management programming: update gating, input/output CSC controls and matrix coefficients, prescale, denorm clamp ranges, regamma LUT indexing/data/write masks, regamma curve A/B start/slope/end/region fields, FIFO error reporting, input gamma LUT access/autofill, input gamma controls/black-white offsets, degamma control, and gamut remap coefficients.
- `DCFEV0_*` constants cover display frontend video clock/reset and memory power controls: frontend and DMIFV clocks, soft reset, DMIFV memory power control/status, generic memory power control/status, luma/chroma flush, and misc flags.
- `DC_PERFMON11_*` constants cover display performance counter control: counter enable/clear/start/stop/mode/status/select fields, state, perfmon global controls, and counter value high/low readback fields.
- `DMIFV_PG0_DPGV0_*` and `DMIFV_PG0_DPGV1_*` constants cover two DMIF video page groups/pipes. Both include arbitration controls, watermark masking, urgency, DPM, stutter and non-LPTCH stutter control, NB P-state change control, repeater programming, and pre-processor checks.
- `BLNDV0_*` constants cover video blender control, alpha/multiplication controls, format conversion, update control, underflow interrupt, update lock, and register update status.
- `CRTCV0_*` constants begin the video CRTC block: horizontal/vertical timing totals, blanks, sync A/B fields, vertical-total min/max/control and interrupt status, DTM test, trigger A/B controls, force-count, flow control, stereo, AV sync, CRTC enable/blank/interlace/status/readback/count/snapshot/update controls, test pattern generation, master update locks/mode, MVP in-band fields, stop gating, update interrupts, overscan/blank/black colors, vertical interrupt 0/1/2, CRC windows/data, and external timing sync controls/interrupts.

## Control Flow and Programming Model

The file has no executable control flow. The operational flow is encoded by the register group semantics exposed through the macros:

- Update/lock fields such as `UNP0_UNP_GRPH_UPDATE`, `SCLV0_SCLV_UPDATE`, `COL_MAN0_COL_MAN_UPDATE`, `BLNDV0_BLNDV_UPDATE`, `BLNDV0_BLNDV_V_UPDATE_LOCK`, `CRTCV0_CRTCV_UPDATE_LOCK`, `CRTCV0_CRTCV_DOUBLE_BUFFER_CONTROL`, and `CRTCV0_CRTCV_MASTER_UPDATE_LOCK` imply staged programming where software writes multiple fields, controls when they latch, and polls or reads update status.
- Interrupt/status fields follow the usual enable/status/clear/type pattern. Examples include UNP graphics interrupts, LBV vline/vblank status, blender underflow, CRTC vertical interrupts, v-total/update interrupts, and external timing sync loss/signal interrupts.
- Address and pitch fields in `UNP0_*` imply a surface setup sequence: configure format/tiling/swizzle, program luma/chroma addresses and high address bits, set pitch/offset/window coordinates, then request or observe update completion.
- Scaler and color manager fields imply table/coefficient programming sequences: select coefficient/LUT index, write data, control write masks or modes, then use update controls to latch.
- CRTC timing fields imply a timing-generator setup sequence with totals/blanks/syncs, optional test/stereo/trigger modes, color fallback registers, CRC selection/windowing, and external timing sync.

## State Represented

The macros describe hardware state bit layouts. State categories visible in this chunk include:

- Pixel format, tiling, address translation, bank/pipe/tile split, endian and channel crossbar state for the underlay plane.
- Framebuffer address state for luma/chroma and primary/secondary/top/bottom surfaces, including low and high register halves.
- Pending/current update state, in-use address readback, interrupt status bits, CRC current/last values, and hardware rotation.
- Line-buffer memory size, vline/vblank counters, buffer fill/urgency/no-request status, keyer and black-color values.
- Scaler coefficients, scale ratios, initial phases, viewport geometry, overscan extents, mode-change detection, and replication modes.
- Color pipeline matrices, clamp/prescale ranges, gamma/regamma LUT contents, gamut remap matrix values, FIFO error flags, and gamma mode controls.
- Clock, soft-reset, memory power, flush, and perf counter state for display frontend and DMIFV sub-blocks.
- DMIF arbitration, watermark, stutter, DPM, NB P-state, and repeater controls for two video pipes.
- Blender enable/update/underflow state.
- CRTC timing, sync, trigger, stereo, counter, snapshot, lock, CRC, color, test pattern, vertical interrupt, and external timing synchronization state.

## Dependencies and Consumers

This header depends only on the C preprocessor and the surrounding generated ASIC register-header convention. It is expected to be included with companion DCE 12.0 address headers and consumed by AMDGPU display code that uses register helper macros to combine an address, a field shift, and a mask.

Important external dependencies are not defined in this chunk:

- Register addresses for these names are in adjacent `dce_12_0` register offset headers, not in this `_sh_mask.h` slice.
- Enumeration meanings for multi-bit values such as format, depth, tiling mode, stutter mode, interrupt type, CRC select, sync polarity, and frame-rate fields are not documented here.
- Read/write semantics, latch timing, write-one-to-clear behavior, and power-domain prerequisites must come from display driver logic or hardware documentation.

## Risks

- The chunk boundaries split register definitions. A consumer or merger that treats this chunk alone as complete would miss earlier `FMT5_FMT_BIT_DEPTH_CONTROL` shifts and the final `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL__CRTC_EXT_TIMING_SYNC_INT_TYPE_MASK` at line 32340.
- Because the file is generated, manual edits would be high risk. Incorrect shift/mask constants can silently corrupt unrelated hardware fields.
- Several register families encode status and clear bits next to enable/type bits. Downstream code must preserve unrelated bits and respect write-clear semantics when using these masks.
- Address, pitch, and tiling masks expose only bit positions, not alignment or valid value constraints. Misprogramming these fields can produce display corruption, memory faults, or hangs.
- Power, clock, reset, flush, and DMIF arbitration fields interact with active display pipelines. Correct sequencing depends on code outside this header.
- Repeated luma/chroma and pipe0/pipe1 register patterns are easy to confuse because names differ only by suffixes such as `_L`, `_C`, `DPGV0`, and `DPGV1`.

## Unresolved Cross-Chunk References

- Lines before 29840 contain the `FMT5_FMT_BIT_DEPTH_CONTROL` comment and all visible shift definitions for the FRC-selection masks that appear at this chunk start.
- Lines after 32339 contain the final mask for `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` and continue with more `CRTCV0_*` timing, static-screen, and 3D-structure fields.
- Earlier chunks likely define the rest of formatter instance 5 and preceding display blocks. Later chunks are needed to complete the CRTC video block and to determine whether additional repeated CRTC/LBV/SCLV/COL/UNP instances follow.
- Companion address-definition headers and driver source are required to map these field macros to actual MMIO offsets and to understand runtime programming sequences.


### chunk_449910254909_0014 lines 32340-34836

# Chunk Research: chunk_449910254909_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 32340-34836

## Scope

This chunk is a generated-style AMD DCE 12.0 register field shift/mask header segment. It contains only preprocessor constants and register-block comments; it does not contain C functions, structs, enums, storage definitions, or executable statements.

The requested range starts at the last mask macro for `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`, then covers the remaining visible `CRTCV0` timing/static-screen/GSL macros, complete `UNP1`, `LBV1`, `SCLV1`, `COL_MAN1`, `DCFEV1`, `DC_PERFMON12`, `DMIFV_PG1`, and `BLNDV1` display-decoder blocks, and the beginning of the `CRTCV1` block through part of `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`.

## APIs And Data Defined

The chunk defines register-field helper macros following the pattern:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask for that field.

The visible register groups are:

- `CRTCV0_*`: tail of video CRTC0 timing-sync interrupt, static-screen, 3D structure, GSL vsync-gap/window/control fields.
- `UNP1_UNP_*`: underlay/plane graphics enable, format/tile/layout controls, endian and color crossbar controls, primary/secondary luma/chroma surface addresses, high address bits, pitches, surface offsets, visible extents, update controls, outstanding request limits, DVMM PTE controls, interrupt status/control, stereo sync flip, flip control, CRC registers, LB gap, and hardware rotation.
- `LBV1_LBV_*`: line-buffer data format, memory control/status, desktop height, vline/vline2 start/end and status, counters, interrupt masks, sync reset selection, black keyer and color keyer values, buffer level/urgency/status, and no-outstanding-request status.
- `SCLV1_SCLV_*`: scaler coefficient RAM access, mode/tap/control registers, horizontal and vertical filter ratios/init values for luma/chroma/bottom fields, round offsets, update controls, ALU control, viewport start/size, overscan, and mode-change detection/mask fields.
- `COL_MAN1_*`: color-management update, input/output CSC controls and coefficient pairs, prescale and denorm clamp values, regamma controls/LUT/index/data/write masks, regamma control A/B region tables, pack/output FIFO error interrupt fields, input gamma LUT controls/data, input gamma control fields, black/white offsets, degamma, and gamut remap matrix fields.
- `DCFEV1_DCFEV_*`: DC front-end clock, soft reset, DMIFV clock/memory power control/status, front-end memory power control/status, luma/chroma flush, and miscellaneous display front-end fields.
- `DC_PERFMON12_*`: performance counter control/state, perfmon control, current-value interrupt configuration/status, and high/low counter value fields.
- `DMIFV_PG1_DPGV0_*` and `DMIFV_PG1_DPGV1_*`: two DMIFV pipe groups with arbitration controls, watermark masks, urgency/DPM/stutter/NB-pstate controls, non-latched stutter controls, repeater programming, and preprocessor check control.
- `BLNDV1_BLNDV_*`: blender control and secondary control, update, underflow interrupt, update lock, and register update status fields.
- `CRTCV1_CRTCV_*`: start of video CRTC1 timing generation, sync, trigger, count, stereo, snapshot, update lock, test pattern, master update, MVP inband, vertical update, overscan/blank/black colors, vertical interrupts, CRC windows/data, and external timing-sync fields.

These macros are an API surface for register-access code that composes register values with masks and shifts. They are paired with address macros from `dce_12_0_offset.h`; this file contributes field layout only.

## Control Flow

There is no runtime control flow in this range. Control flow exists only in consumers that include this header and use the macros in register read/modify/write paths.

The visible constants imply typical hardware-control flows outside the chunk:

- Plane programming can enable `UNP1_UNP_GRPH_ENABLE`, configure `UNP1_UNP_GRPH_CONTROL`, set surface addresses/pitches/offsets, and then request or observe `UNP1_UNP_GRPH_UPDATE` state.
- Line-buffer, scaler, color-management, blender, and CRTC blocks expose update-lock, pending, status, interrupt enable/status/clear/type, and FIFO/underflow status fields used by display-mode programming and interrupt handlers.
- `DMIFV_PG1_DPGV0` and `DMIFV_PG1_DPGV1` define duplicated pipe control fields, so consuming code likely selects a pipe instance and applies the same programming sequence to either register set.
- `CRTCV1` macros define timing generator setup and status flows: total/blank/sync programming, trigger setup/manual trigger, count reset/force, vertical interrupt controls, CRC collection windows, and external timing-sync loss/signal handling.

## State And Data Effects

The chunk itself mutates no state. All definitions are compile-time preprocessor constants with no generated storage.

State effects occur when external code uses these constants to access MMIO registers:

- `*_INT_ENABLE`, `*_INT_STATUS`, `*_CLEAR`, and `*_INT_TYPE` fields affect interrupt masking, acknowledgement, and polarity/type behavior.
- `*_UPDATE`, `*_UPDATE_LOCK`, `*_DOUBLE_BUFFER_CONTROL`, and `*_REG_UPDATE_STATUS` fields coordinate double-buffered hardware updates.
- Surface address, pitch, viewport, scaler, CSC, gamma, gamut-remap, and blender fields affect display scanout, scaling, color conversion, and compositing.
- Power, clock, memory, stutter, watermark, DPM, and p-state fields affect display front-end and memory-interface power/performance behavior.
- Status/counter/readback macros expose hardware state but do not define the read side effects or write-one-to-clear semantics by themselves.

## Dependencies

This header is protected by `_dce_12_0_SH_MASK_HEADER` and is included by AMDGPU display and memory-management code, including `dce120_timing_generator.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, `dce120_resource.c`, DCE120 GPIO helpers, and `amdgpu/gmc_v9_0.c`.

The macros depend on naming and bit-layout alignment with:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h` for register addresses.
- AMD display register-access helper macros/functions outside this chunk, which combine address, mask, and shift definitions for MMIO reads/writes.
- Adjacent generated sections of this same file for complete field sets of partially covered registers and for sibling instances such as `CRTCV0`/`CRTCV1`, `DPGV0`/`DPGV1`, and other DCE display pipes.

No external library, kernel API, or hardware access primitive is declared directly in this chunk.

## Risks And Invariants

- The chunk boundaries are not semantic boundaries. Line 32340 is only the final mask from `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`; its comment and shift macros are immediately before the requested range. Lines 34830-34836 define only part of `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`; the remaining masks continue after the range.
- Every `*_MASK` value must match its corresponding `*_SHIFT` and field width. A one-bit error silently changes MMIO programming.
- Register-instance prefixes are meaningful. `CRTCV0` versus `CRTCV1`, `DPGV0` versus `DPGV1`, and luma/chroma suffixes such as `_L`/`_C` must not be collapsed or reused casually.
- Several control/status fields are likely write-sensitive, especially interrupt clear, update, reset, memory power, flush, and stutter/p-state controls. The mask header does not encode access type, write-one-to-clear behavior, reset values, or sequencing requirements.
- Address and mask headers must stay generated from the same register database. Mixing this mask header with a different offset header or ASIC version can target the wrong bits.
- Because these are preprocessor definitions, duplicate names or altered include ordering would be caught only by compile diagnostics or, worse, by later macro replacement behavior.

## Unresolved Cross-Chunk References

- The beginning of `CRTCV0_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` is before this chunk.
- The end of `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` and the following `CRTCV1_CRTCV_EXT_TIMING_SYNC_SIGNAL_INTERRUPT_CONTROL`, static-screen, 3D, and GSL fields are after this chunk.
- Register addresses for all fields are outside this file in `dce_12_0_offset.h`.
- The access helpers that consume these masks and shifts are outside the requested range.
- Hardware semantics such as reset values, access permissions, double-buffer timing, interrupt clear semantics, and valid enumerated values are not visible in this chunk.


### chunk_ce69b49eaf72_0015 lines 34837-37207

# Chunk Research: chunk_ce69b49eaf72_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 34837-37207

## Scope

This chunk is a generated-style AMD DCE 12.0 register field header slice. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for memory-mapped display controller registers. There are no C functions, types, initializers, or executable statements in the requested range.

The range starts inside the `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` register's mask definitions and ends at the first `DIG0_DIG_RANDOM_PATTERN_SEED` shift define. The surrounding register group continues before and after this chunk.

## APIs And Data Defined

The visible API surface is a set of `#define` names consumed by AMDGPU display code and register helper macros. Each register field normally has two constants:

- `<register>__<field>__SHIFT`, giving the right-shift amount for the field.
- `<register>__<field>_MASK`, giving the raw bit mask to isolate or update the field.

Major register groups covered here:

- `CRTCV1_*`: tail of vertical CRTC timing-related definitions, including external timing sync interrupt/signal interrupt masks, static screen control, 3D structure control, global swap lock (`GSL`) vsync gap/window/control fields.
- `HPD0_*` through `HPD5_*`: six repeated hot-plug detect blocks, each defining interrupt status/control, HPD enable/timers, DisplayPort fast-training delay/enables, and connect/disconnect toggle filter delays.
- `DC_PERFMON2_*`: display performance monitor block 2, including perf counter control/state, perfmon enable/mode controls, counter value interrupt misc fields, and low/high counter value registers.
- `DP_AUX0_*` through `DP_AUX5_*`: six repeated DisplayPort AUX channel blocks. Each channel defines AUX transaction control, software control/data/status, arbitration, interrupt control, LS status/data, DPHY TX/RX controls/status, and GTC sync error/status/controller fields.
- `DIG0_*`: beginning of digital front-end block 0, including source selection, stereo sync gating, output CRC, clock/test pattern fields, and the first random-pattern seed shift.

The chunk is part of the file guarded by `_dce_12_0_SH_MASK_HEADER`; the guard and license are outside the requested line range.

## Control Flow

There is no local control flow. These constants affect runtime behavior only when included by driver code that reads, writes, or updates hardware registers.

Expected consuming flow outside this chunk is:

- Select a register address from the companion `dce_12_0_d.h` style address header.
- Use a field's `SHIFT` and `MASK` constants to pack a value for a register write, unpack a value from a register read, or perform read-modify-write updates.
- For interrupt-style registers, drivers usually read status bits, write ACK/CLEAR bits, and enable or disable interrupt bits using these masks.
- For HPD and DP AUX blocks, code normally sequences detect, AUX transaction, reply/status polling, timeout/error handling, and interrupt acknowledgement through the fields defined here.

Because this file only exposes masks and shifts, policy decisions such as when to enable HPD, how to arbitrate AUX access, how to clear GTC sync errors, or how to configure DIG output tests are all outside the chunk.

## State And Data Effects

This chunk itself has no storage and mutates no state. Its constants describe stateful hardware registers:

- `CRTCV1_*` fields represent timing sync, static-screen, 3D structure, and GSL state/control bits for a CRTC instance.
- `HPD[0-5]_*` fields expose hot-plug sense/status bits, interrupt acknowledgement/enables, debounce/filter timers, HPD enable, and fast-training triggers.
- `DC_PERFMON2_*` fields expose performance counter selection, clear/send/update control bits, counter state, interrupt threshold/enable/ack bits, and counter values.
- `DP_AUX[0-5]_*` fields expose AUX request command/address/bytes, reply/status/error flags, FIFO/indexed software data windows, arbitration owner/state, DPHY timing controls, TX/RX state, and GTC sync status/error acknowledgement bits.
- `DIG0_*` fields expose digital front-end source/start control, output CRC controls/result, clock pattern, test pattern, and part of random pattern seed configuration.

Incorrect constants in this header would not fail locally, but would cause incorrect register programming in any driver path that relies on the affected field.

## Dependencies

- This header depends only on the C preprocessor; no included declarations are needed for the constants themselves.
- It is paired with register address definitions elsewhere in the same AMD ASIC register include tree, commonly `dce_12_0_d.h` or related generated address headers.
- Consumers are expected to use these names with AMDGPU/DC register access macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, field packing helpers, or equivalent read/write helpers in the DRM AMD display stack.
- Semantic correctness depends on the DCE 12.0 hardware register specification: the header encodes bit positions and masks but does not document legal values, side effects, reset values, or write-one-to-clear behavior.

## Risks And Invariants

- The line range is not syntactically or semantically self-contained. It begins with the final three masks for `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL`, whose shift definitions are immediately before the chunk, and ends after only one shift for `DIG0_DIG_RANDOM_PATTERN_SEED`, whose remaining shift and masks are after the chunk.
- The repeated HPD and DP AUX channels must remain structurally identical except for their numeric instance prefixes. A copy/paste or generation error in one channel could affect only that connector/AUX instance and be difficult to diagnose.
- `SHIFT` and `MASK` pairs must agree. If a field mask does not cover the bits implied by its shift and width, register helper macros can silently clobber adjacent fields or extract bad values.
- Interrupt/status fields include ACK, CLEAR, ENABLE, TYPE, and STATUS style names. Driver code must know which bits are read-only, write-one-to-clear, or latched; the mask header alone does not encode those access rules.
- DP AUX request/status fields are dense and error-prone: command, address byte, byte count, reply byte count, timeout, partial-byte, invalid-start/stop, defer, NACK, HPD disconnect, and overflow fields share the same control/status words. Bad masks can break monitor detection, EDID reads, link training, or GTC sync.
- All constants use long integer suffixes such as `0x...L`. Porting or regeneration should preserve widths sufficient for high-bit masks like `0x80000000L` and `0xF0000000L`.
- Since this appears generated from hardware register metadata, manual edits carry high risk unless validated against the upstream generated source or register database.

## Unresolved Cross-Chunk References

- The complete `CRTCV1_CRTCV_EXT_TIMING_SYNC_INTERRUPT_CONTROL` field set starts before line 34837.
- The complete `DIG0_DIG_RANDOM_PATTERN_SEED` field set and subsequent `DIG0` registers continue after line 37207.
- Register address constants for these masks are outside this chunk, so this range alone cannot map fields to MMIO offsets.
- Driver code that consumes these constants is outside the chunk; usage sites are needed to determine which fields are active on DCE 12.0 hardware and which are legacy or diagnostic-only.
- Hardware semantics for valid enum values, reset values, read/write permissions, and write-one-to-clear behavior are not visible in this generated mask header.


### chunk_8f0c9f1d064d_0016 lines 37208-39670

# Chunk Research: chunk_8f0c9f1d064d_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 37208-39670

## Scope

This chunk is a generated AMD DCE 12.0 register bitfield header slice. It contains only preprocessor constants: field shift positions and bit masks for display encoder (`DIG*`) and DisplayPort (`DP*`) register blocks. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The range starts inside the `DIG0_DIG_RANDOM_PATTERN_SEED` block: line 37207, just before the chunk, defines `DIG_RANDOM_PATTERN_SEED__SHIFT`; this chunk begins at `DIG_RAN_PAT_DURING_DE_ONLY__SHIFT` and includes both masks for that register. The range ends inside `DIG2_AFMT_ISRC2_0`: it includes the four `AFMT_UPC_EAN_ISRC16..19` shift definitions, while the matching mask definitions are immediately after the chunk at lines 39671-39674.

## APIs And Data Defined

- The exported surface is a large set of macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Within the requested range there are 1,080 visible `_SHIFT` macros and 1,077 visible `_MASK` macros. The imbalance is from the chunk ending before the four `DIG2_AFMT_ISRC2_0` masks and starting after one `DIG0_DIG_RANDOM_PATTERN_SEED` shift.
- The chunk covers the tail of the `dce_dc_dig0_dispdec` block, including DIG0 FIFO status, HDMI packet/control/status fields, AFMT audio/infoframe/channel-status fields, TMDS backend controls, DIG backend controls, lane enable, and AFMT control.
- It covers the full visible `dce_dc_dp0_dispdec` block for `DP0`, including DP link control, pixel format, MSA colorimetry/timing/VBID, stream control, DPHY training/symbol/scrambler/CRC/fast-training fields, secondary-data packet controls, and MST/MSE slot allocation/status fields.
- It covers the full visible `dce_dc_dig1_dispdec` and `dce_dc_dp1_dispdec` repetitions. The DIG1 and DP1 field layouts mirror the DIG0/DP0 definitions in this chunk, with register-name prefixes changed to `DIG1_` and `DP1_`.
- It begins `dce_dc_dig2_dispdec`, covering `DIG2_DIG_FE_CNTL`, output CRC, clock/test/random pattern, FIFO status, HDMI control/status/packet controls, HDMI infoframe/generic packet controls, HDMI GC, AFMT audio packet control2, and AFMT ISRC1 blocks through the first half of `DIG2_AFMT_ISRC2_0`.

These macros are a compile-time hardware register contract. Consumers normally combine a mask and shift to extract a field from a 32-bit MMIO register value or to insert an encoded field value before writing a register.

## Control Flow

There is no runtime control flow in the chunk. The only ordering is declarative:

- Comment lines name a hardware register or address block.
- Each register block lists all shift constants first, followed by matching mask constants.
- Repeated display engines follow a mechanical pattern: DIG0/DP0, then DIG1/DP1, then the start of DIG2.

Runtime control flow is supplied by drivers that include this header, such as AMD display timing, GPIO, IRQ, resource, hardware-sequencer, and amdgpu code paths that include `dce/dce_12_0_sh_mask.h`. Those users decide when to read, mask, shift, and write hardware registers; this chunk only supplies numeric constants.

## State And Data Effects

- The chunk mutates no state and allocates no data objects.
- It defines preprocessor constants with no storage, so there is no link-time symbol ownership.
- The constants indirectly affect hardware state when included code writes DCE/DIG/DP registers. Incorrect field positions here would cause callers to set or read the wrong hardware bits.
- Field families visible here affect encoder and transport state including HDMI deep color, HDMI/AFMT infoframe transmission, audio clock regeneration packet fields, IEC 60958 channel-status words, audio CRC/ramp controls, TMDS control patterns, DP link/PHY training, DP secondary packet enables, and DP MST slot allocation.

## Dependencies

- The chunk depends on the file-level include guard and copyright/license/header context before line 37208.
- It depends on the generated register-name convention shared with companion DCE 12.0 headers, especially address headers that define register offsets and driver helper tables that pair offsets with these masks/shifts.
- The numeric values use 32-bit-style hex masks with an `L` suffix; consumers must use integer types wide enough for masks such as `0x80000000L` and `0xC0000000L`.
- The macros are consumed through normal C preprocessing. There is no type checking that a `DIG0_*` field is used only with the matching `DIG0_*` register offset, so correctness depends on naming discipline and generated-table consistency.
- Similar macro names also appear in other ASIC-generation headers under `include/asic_reg/dcn/`, but those are separate hardware contracts and can differ in field availability or bit positions.

## Risks

- Boundary risk: this chunk is not self-contained. The opening `DIG0_DIG_RANDOM_PATTERN_SEED` register begins before the chunk, and the closing `DIG2_AFMT_ISRC2_0` masks are after the chunk.
- Generated-header drift is high impact. A one-bit shift or mask typo would compile cleanly but can corrupt hardware programming for display outputs.
- The large repeated DIG/DP patterns make copy/paste or generator errors hard to review manually; DIG0, DIG1, and DIG2 blocks must remain aligned with their corresponding register offset definitions.
- Some comment-only register markers, such as `DIG0_AFMT_INTERRUPT_STATUS`, `DIG1_AFMT_INTERRUPT_STATUS`, and `DIG2_AFMT_INTERRUPT_STATUS`, have no field macros in this chunk. That may be intentional if the register has no named fields here, but downstream tooling should not assume every comment marker is followed by definitions.
- Signedness and width assumptions matter for high-bit masks. On platforms or tools where `long` width or signed interpretation is relevant, callers should cast through the existing register access helpers rather than performing ad hoc signed arithmetic with these constants.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `DIG0_DIG_RANDOM_PATTERN_SEED`, plus earlier DIG0 frontend/output CRC/clock/test-pattern fields needed for a complete DIG0 register inventory.
- The following chunk contains the `DIG2_AFMT_ISRC2_0` masks and the rest of the DIG2 AFMT/HDMI/TMDS/DP2-style continuation, if present in the generated file.
- File-level consumers and register offset definitions are outside this chunk, so this report cannot verify every mask/shift pair against the corresponding MMIO address macro.
- Whole-file synthesis should reconcile this chunk with adjacent generated repetitions to confirm that all DIG instances and DP instances have complete, consistently ordered field blocks.


### chunk_c4ec6413b274_0017 lines 39671-42138

# Chunk Research: chunk_c4ec6413b274_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 39671-42138

## Scope

This chunk is a generated AMD DCE 12.0 register field header slice. It contains C preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in display encoder register blocks. There are no functions, structs, variables, inline helpers, or executable statements in this range.

The visible range starts inside the DIG2 audio/infoframe/TMDS field block, covers all visible DP2, DIG3, and DP3 field blocks, and ends at the first comment for `DIG4_HDMI_ACR_48_0` after defining `DIG4_HDMI_ACR_44_1`. The actual register addresses live in the companion `dce_12_0_offset.h`; this file supplies bit layout metadata for those addresses.

## APIs And Data Defined

- The public API surface is macro definitions of the form `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- DIG2 coverage in this chunk includes the tail of the DIG2 stream encoder fields: ISRC2 bytes, AVI and MPEG infoframe payload fields, generic packet payload fields, HDMI generic packet control, HDMI ACR values/status, AFMT audio metadata, IEC 60958 channel-status fields, AFMT CRC/ramp/status/audio packet controls, VBI/infoframe/audio source controls, DIG back-end controls, TMDS controls, DIG version/lane enable, and AFMT control.
- DP2 coverage includes DisplayPort link, pixel format, MSA colorimetry/misc/timing, stream enable/status, steer FIFO, video M/N, framing, HBR2 eye pattern, VBID, interrupts, DPHY controls/training symbols/8b10b/PRBS/scrambler/CRC/fast training, MSA timing overrides, secondary-data controls/framing/audio timestamp/packet control, MST MSE rate and slot-allocation controls/status, and DPHY byte/symbol swap and HBR2 pattern control fields.
- DIG3 coverage mirrors a full stream encoder instance: front-end control, output CRC, clock/test/random patterns, FIFO status, HDMI control/status/packet controls, AFMT interrupt status marker, GC/audio packet/ISRC/infoframe/generic packet/audio controls, TMDS controls, DIG version/lane enable, and AFMT control.
- DP3 coverage mirrors the DP2 block with equivalent `DP3_` register names and fields.
- DIG4 coverage starts another stream encoder instance and includes front-end/output CRC/clock/test/FIFO/HDMI/AFMT/ISRC/infoframe/generic packet fields through `DIG4_HDMI_ACR_44_1`; `DIG4_HDMI_ACR_48_0` is only introduced by the final comment in this chunk.
- By prefix count, this range defines 436 DIG2 macros, 342 DP2 macros, 648 DIG3 macros, 342 DP3 macros, and 388 DIG4 macros.

## Control Flow

There is no runtime control flow in this header chunk. The macros are consumed at compile time by register access tables and helpers in the AMD display driver.

The typical control path is indirect:

- DCE120 resource setup includes `dce_12_0_offset.h` and this `dce_12_0_sh_mask.h`.
- Register-list macros such as `SRI(reg_name, block, id)` build per-instance register addresses from `mmDIG{id}_...` or `mmDP{id}_...` offset macros.
- Field-list macros such as `SE_SF(reg_name, field_name, post_fix)` expand to the shift/mask constants from this file and populate shift/mask structs, for example `se_shift` and `se_mask` in `dce120_resource.c`.
- Runtime code then uses `REG_UPDATE`, `REG_GET`, `REG_SET`, and related helpers. Those helpers combine a register address with the field shift and mask to read, modify, or write the relevant MMIO register bits.

Visible fields are used by HDMI/DP stream setup, audio packet programming, infoframe transmission, link training status, MST secondary-data scheduling, CRC/debug paths, and stream encoder source/lane control, but the policy decisions and MMIO operations are outside this chunk.

## State And Data Effects

- This chunk itself has no storage and mutates no state.
- The constants define how later code interprets and writes hardware register state. A wrong mask or shift can redirect writes to the wrong bit positions or misread hardware status.
- State affected by consumers includes HDMI deep color and packet generation, ACR audio clock recovery parameters, AFMT audio/infoframe packet contents, DisplayPort video stream enable/status, DP link-training completion/status, DPHY training/CRC/scrambling controls, MST MSE rate/slot allocation, DIG source selection/start/lane enable, and TMDS encoding/control bits.
- The macros assume 32-bit register-field packing. Most masks use `L`-suffixed hexadecimal constants such as `0xFFFFF000L`, `0xC0000000L`, or byte lane masks.

## Dependencies

- The file is guarded by `_dce_12_0_SH_MASK_HEADER` and is intended to be included alongside DCE 12.0 offset definitions.
- Consumers depend on matching register-address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, such as `mmDIG2_AFMT_AVI_INFO0`, `mmDP2_DP_LINK_CNTL`, `mmDIG3_HDMI_CONTROL`, and `mmDIG4_DIG_FE_CNTL`.
- DCE120 display code includes this header from modules such as `dce120_resource.c`, `dce120_timing_generator.c`, `dce120_hwseq.c`, GPIO translation/factory code, IRQ service code, and some amdgpu initialization paths.
- Register helper dependencies are outside the chunk: `reg_helper.h` defines `FN(reg_name, field)` and the `REG_*` helper family, while DCE stream/link encoder headers define field-list macros such as `SE_COMMON_MASK_SH_LIST_DCE120` and link register lists.
- Hardware semantic dependencies come from the DCE 12.0 display register specification. The header does not document valid enumerated values for fields such as pixel encoding, color depth, lane enable, or packet control modes.

## Risks And Invariants

- The chunk boundaries are not semantic module boundaries. The first line continues the existing `DIG2_AFMT_ISRC2_0` block from the previous chunk, and the final line is only the comment starting the next `DIG4_HDMI_ACR_48_0` block.
- Register prefix consistency is critical. `DIG2_`, `DIG3_`, `DIG4_`, `DP2_`, and `DP3_` macros must match the companion `mmDIG2_`, `mmDIG3_`, `mmDIG4_`, `mmDP2_`, and `mmDP3_` address macros and the resource table instance IDs.
- Shift/mask pairs must agree. For each field, the mask should occupy exactly the field width at the advertised shift; editing only one side silently corrupts `REG_UPDATE` and `REG_GET` behavior.
- Many blocks are instance copies. Copy/paste or generator errors that make one instance differ from its siblings can cause only one connector/link instance to fail, which is harder to detect than a global compile failure.
- Fields that expose status or clear-on-write behavior, such as interrupt/status, CRC, FIFO status, or link status fields, are especially sensitive because a wrong mask may clear or sample unrelated hardware state.
- Literal width and suffixes should be preserved. Several high-bit masks rely on the existing hexadecimal values and `L` suffixes; mechanical formatting should not reinterpret them as signed narrow constants.
- This generated header has no local tests or assertions. Correctness is mainly validated by compile-time expansion and hardware/display behavior.

## Unresolved Cross-Chunk References

- The beginning of `DIG2_AFMT_ISRC2_0` and earlier DIG2 HDMI/control fields are before this chunk.
- The rest of the DIG4 ACR, audio, TMDS, AFMT, DP4, and later display encoder/register blocks continue after this chunk.
- The matching address definitions for all registers are in `dce_12_0_offset.h`, outside the requested range.
- The stream/link/audio encoder structs and DCE120 resource initialization that consume these masks are outside this header chunk.
- Runtime behavior for HDMI/DP programming, link training, MST scheduling, audio packet setup, infoframe checksum generation, and CRC/status handling is implemented in display driver source files outside this range.


### chunk_aeae38e8362c_0018 lines 42139-44609

# Chunk Research: chunk_aeae38e8362c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 42139-44609

## Scope

This chunk is a middle slice of the generated DCE 12.0 register shift/mask header. It contains only C preprocessor constants; there are no functions, structs, branches, loops, or direct MMIO reads/writes in the requested range.

The visible range covers the tail of the `DIG4` display encoder mask set, all visible `DP4`, `DIG5`, and `DP5` mask sets, and the opening part of `DIG6` through the first mask in `DIG6_TMDS_CTL_BITS`. It starts just after the `//DIG4_HDMI_ACR_48_0` register comment and ends before the remaining `DIG6_TMDS_CTL_BITS` masks.

## APIs And Data Defined

- Public API is entirely macro based. Each field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,155 `#define` entries: 1,079 `__SHIFT` macros and 1,076 `_MASK` macros. The three-macro imbalance comes from the ending boundary: `DIG6_TMDS_CTL_BITS` has four visible shifts but only `TMDS_CTL0_MASK` before line 44609.
- Register-comment grouping shows 304 register blocks plus 4 address-block markers.
- Prefix coverage by generated display instance:
  - `DIG4`: 260 macros for late HDMI ACR/status, AFMT audio/infoframe, DIG back-end, TMDS, lane enable, and AFMT control fields.
  - `DP4`: 342 macros for DisplayPort link, pixel format, MSA, video timing, DPHY/link training, CRC, secondary-data packets, audio timing, and MST/MSE allocation/status fields.
  - `DIG5`: 648 macros for a full digital encoder/audio formatter/HDMI/TMDS block.
  - `DP5`: 342 macros mirroring the `DP4` DisplayPort block for instance 5.
  - `DIG6`: 563 visible macros for the start of a full digital encoder block, ending mid-`DIG6_TMDS_CTL_BITS`.

Major register families in this chunk include HDMI control/status/audio clock regeneration/generic packet controls, AFMT AVI/MPEG/audio/generic/ISRC infoframes, IEC 60958 channel-status fields, audio CRC/test ramp controls, DIG front/back-end controls, TMDS control characters/patterns/DC balancer generation controls, DP link/video/MSA/PHY training and CRC controls, DP secondary packet controls, and DP MST MSE rate/SAT controls.

## Control Flow

There is no runtime control flow inside the chunk. Runtime behavior is introduced by consumers that include this header together with `dce_12_0_offset.h`.

Typical control flow is:

1. A DCE120 source file includes `dce_12_0_offset.h` and this shift/mask header.
2. Register-list macros construct per-block register address, shift, and mask tables or pass field pairs directly through helper macros.
3. Access helpers such as `FD(reg__field)`, `generic_reg_update_soc15`, `dm_read_reg_soc15`, `get_reg_field_value`, and `set_reg_field_value` combine the generated `__SHIFT` and `_MASK` constants with register addresses.
4. Display code performs read/modify/write, polling, or field extraction against actual MMIO registers.

Visible DCE120 include consumers include `dce120_timing_generator.c`, `dce120_resource.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, GPIO factory/translate code, and `gmc_v9_0.c`. Stream-encoder register lists in `dce_stream_encoder.h` reference many same-field families visible here, such as AFMT generic packets, HDMI control, DP MSE, DP SEC, DIG FE, audio source selection, AFMT 60958, and infoframe controls.

## State And Data Effects

- The chunk itself has no mutable C state and allocates no storage.
- Its constants define how downstream code extracts or updates hardware state in 32-bit display registers.
- Incorrect masks or shifts would affect MMIO programming for HDMI, TMDS, DP link training, DP secondary packets, MST allocation, audio packets, infoframes, CRC status, and interrupt/status acknowledgement fields.
- Some visible fields are stateful hardware controls or status/ack bits, for example `HDMI_ERROR_ACK`, `AFMT_AUDIO_FIFO_OVERFLOW_ACK`, `AFMT_AZ_AUDIO_ENABLE_CHG_ACK`, DP CRC controls/results, DP MSE SAT status, and update-pending bits. Consumers must preserve the semantic distinction between enable, status, mask, update, and ack fields.

## Dependencies

- This header depends on the generated DCE 12.0 register-address metadata in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, which supplies matching `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX` definitions.
- Runtime consumers depend on AMD Display Core register helpers, especially token-pasting field helpers such as `FD(reg_field)` in `dm_services.h` and register-list construction macros such as `SR`/`SRI` in DCE120 resource code.
- The generated names must match structure fields in per-hardware register tables such as stream encoder, timing generator, IRQ, GPIO, audio, link encoder, and resource objects.
- Similar ASIC-generation headers (`dce_10_0_sh_mask.h`, `dce_11_0_sh_mask.h`, later `dcn_*_sh_mask.h`) provide related but not always identical register fields. Consumers must include the version matching the active ASIC generation.

## Risks And Invariants

- Mask/shift pairs are the core invariant. Most fields must have both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; chunk boundaries can split pairs, so this slice should not be treated as a standalone complete API.
- The `_MASK` constants are raw bit positions in a 32-bit register, not already shifted logical values. Consumers usually clear with the mask, shift logical input by `__SHIFT`, then mask or merge into the register value.
- Field names that already end in `MASK` generate names such as `HDMI_ERROR_MASK_MASK`; these are intentional generated symbols and should not be normalized by hand.
- Instance prefixes (`DIG4`, `DP4`, `DIG5`, `DP5`, `DIG6`) encode hardware block instance identity. Mixing a field macro from one instance with an address from another can compile but program the wrong bit layout if an instance diverges.
- Several fields have write-to-clear/update/ack-like semantics. A bad read-modify-write sequence can lose HDMI/AFMT/DP status, leave pending bits uncleared, or trigger unwanted packet updates.
- The visible `DP4` and `DP5` blocks are highly parallel. Copy/paste or generator drift between instances would be hard to detect through compilation alone because names remain syntactically valid.

## Unresolved Cross-Chunk References

- The preceding lines contain earlier `DIG4` definitions, including the register comment for `DIG4_HDMI_ACR_48_0` at line 42138 and the earlier `DIG4` HDMI/control/infoframe blocks not visible in this range.
- The following lines complete `DIG6_TMDS_CTL_BITS` with `TMDS_CTL1_MASK`, `TMDS_CTL2_MASK`, and `TMDS_CTL3_MASK`, then continue into the rest of the `DIG6` TMDS/DC balancer and later DCE 12.0 mask definitions.
- The header guard, license, and earlier generated families are outside this chunk.
- Companion address definitions in `dce_12_0_offset.h` are required to map these masks to real MMIO offsets.
- Hardware-specific field semantics and legal values are not encoded here; they require the matching enum headers, hardware documentation, and the downstream display/audio/link programming paths.


### chunk_d93b5c034e30_0019 lines 44610-47224

# Chunk Research: chunk_d93b5c034e30_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 44610-47224

## Scope and Role

This chunk is part of AMD DCE 12.0 generated register field metadata. It contains only preprocessor constants: each register field is represented by a `__SHIFT` macro and a matching `MASK` macro with a 32-bit hexadecimal bit mask.

The range begins inside the tail of the `DIG6_TMDS_CTL_BITS` register masks, then completes several `DIG6` TMDS/DIG/audio-format fields. Most of the chunk covers the full `dce_dc_dp6_dispdec` address block, large reserved UNIPHY macro-control ranges for UNIPHY0 and UNIPHY1, mirrored COMBOPHY common/TX/PLL register blocks for PHY instances 0 and 1, and ends mid-register in `DC_COMBOPHYPLLREGS1_OBSERVE1`.

## Visible APIs and Register Surfaces

- `DIG6_*` macros expose field positions for the sixth digital encoder's TMDS control, DC balancer, control-signal generator, lane enable, DIG version, and AFMT audio clock control.
- `DP6_*` macros expose the sixth DisplayPort stream/link surface: link control, pixel format, MSA colorimetry and timing, video stream enable/status, steer FIFO overflow flags, DPHY test/training/CRC controls, fast training state, secondary packet/audio controls, MST/MSE slot allocation tables, and MSE status.
- `DCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159` and the matching `DCIO_UNIPHY1_...RESERVED0` through `...RESERVED159` define full-width reserved 32-bit macro-control fields.
- `DC_COMBOPHYCMREGS0_*` and `DC_COMBOPHYCMREGS1_*` define common ComboPHY fields for fuse values, nominal margin/de-emphasis, lane power management, TX control, lane resets, impedance/calibration override, and RFU display registers.
- `DC_COMBOPHYTXREGS0_*` and `DC_COMBOPHYTXREGS1_*` define per-lane TX control for lanes 0-3: power state, power-gate enable, ready status, margin/de-emphasis selection, global link/PCS/PLL/boost fields, and per-lane RFU registers.
- `DC_COMBOPHYPLLREGS0_*` and the visible part of `DC_COMBOPHYPLLREGS1_*` define PLL frequency-control words, reference/VCO/fractional/SSC controls, bandwidth tuning, calibration, loop controls, regulator configuration, observe/debug fields, and DFT output for instance 0. Instance 1 is visible through the beginning of `OBSERVE1`.

## Control Flow

There is no executable control flow in this chunk. The header contributes compile-time macro constants consumed by AMDGPU display driver code elsewhere.

The effective runtime flow is external: call sites include this header, select register fields by macro name, and use the `__SHIFT`/`MASK` pairs to compose, extract, or update memory-mapped register values. Any sequencing rules for link training, video stream enable, PHY power, PLL programming, or audio/secondary packet handling are not encoded here.

## State and Data Model

- All state represented here is hardware register state, not C storage. The macros describe bit layout for 32-bit register words.
- The `__SHIFT` values identify least-significant bit positions. The corresponding masks identify the field width and location.
- Most fields are single-bit controls or status flags; wider fields include link timing, M/N counters, MSA overrides, secondary packet framing widths, MSE rate/slot tables, fuse-derived calibration values, PLL frequency-control words, and full-width RFU/reserved registers.
- UNIPHY reserved ranges use a uniform full-word `UNIPHY_MACRO_CNTL_RESERVED_MASK` of `0xFFFFFFFFL`, meaning the header exposes raw 32-bit reserved payloads without semantic subdivision.
- COMBOPHY blocks are heavily mirrored between instances 0 and 1 and across TX lanes 0-3. This implies consumers commonly use instance/lane-specific register tables generated from parallel naming patterns.
- The chunk starts and ends on partial register groups: the first visible lines are masks for `DIG6_TMDS_CTL_BITS`, and the final visible line is only the `digobs_trig_div` shift for `DC_COMBOPHYPLLREGS1_OBSERVE1`; the remaining masks for that register are in the next chunk.

## Dependencies

- This file depends on no functions, structs, or other headers inside the visible range; it is pure preprocessor data.
- Consumers depend on exact macro names matching generated register address headers and AMD display helper macros used elsewhere in the DRM AMDGPU tree.
- The `DP6_*` surface depends conceptually on DisplayPort link, DPHY, MSA, secondary-data-packet, audio, and MST/MSE semantics, but this chunk only names the bit fields.
- The COMBOPHY and UNIPHY surfaces depend on ASIC-specific PHY register programming rules that are not present in this mask header.
- Correct use depends on pairing these masks with the matching register offsets from related `dce_12_0` address/header files; this chunk does not define addresses.

## Risks and Invariants

- This is generated hardware ABI metadata. Manual edits are high risk because a single shift or mask typo can silently corrupt hardware register programming.
- Macro naming is part of the API surface. Renaming a field can break driver code even if the numeric value is unchanged.
- Shift/mask pairs must stay mathematically consistent. For example, a field shifted to bit 16 must have a mask covering the same field width at bit 16.
- Instance mirroring is an important invariant: UNIPHY0/1, COMBOPHYCMREGS0/1, COMBOPHYTXREGS0/1, and COMBOPHYPLLREGS0/1 should remain structurally parallel unless the ASIC specification intentionally differs.
- Reserved and RFU fields should not be treated as generally safe software controls. Their presence as masks only means the generated register database exposes the bits.
- Some status and acknowledge fields are adjacent to enable/mask fields, such as DP stream disable, steer FIFO overflow, DPHY fast training, MSE update, and PLL observe controls. External code must preserve documented write-one-to-clear or read-only behavior, which is not visible here.
- Several hardware-sensitive controls appear in this slice: DPHY training/scrambling/CRC, DP secondary packet/audio mute, lane resets, TX power gating, boost, PLL fractional/SSC/calibration, and regulator settings. Incorrect use can affect display link bring-up or stability.

## Unresolved Cross-Chunk References

- The `DIG6_TMDS_CTL_BITS` register begins before line 44610; this chunk only includes three of its mask macros.
- The address block that owns the initial `DIG6_*` macros begins before this chunk.
- `DC_COMBOPHYPLLREGS1_OBSERVE1` continues after line 47224 with additional shift and mask definitions, and `DC_COMBOPHYPLLREGS1_DFT_OUT` is also outside this chunk.
- Later chunks continue into `dce_dc_dcio_uniphy2_dispdec`, so this chunk does not cover all UNIPHY instances in the file.
- Register offsets, enumerated field values, access permissions, reset values, and programming sequences are not defined in this `_sh_mask` header slice; they must be resolved from neighboring generated headers, hardware docs, and driver call sites.


### chunk_9eb6e721f629_0020 lines 47225-49897

# Chunk Research: chunk_9eb6e721f629_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 47225-49897

## Scope

This chunk is a generated-style AMD DCE 12.0 register field mask header segment. It contains C preprocessor `#define` constants for register bit positions and masks. It has no functions, types, inline helpers, branches, loops, or direct register I/O.

The range starts inside the `DC_COMBOPHYPLLREGS1_OBSERVE1` register definition: the first visible line is only `lock_timer__SHIFT`, while earlier `OBSERVE1` shift fields are above the chunk. It then completes `DC_COMBOPHYPLLREGS1_DFT_OUT`, covers full display PHY/UNIPHY groups for instances 2 and 3, covers the large reserved table for `UNIPHY4`, and ends inside `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` before that register's mask definitions.

Visible address blocks:

- `dce_dc_dcio_uniphy2_dispdec`: `DCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs2_dispdec`: common COMBOPHY instance 2 fuse, margin/deemphasis, lane power/reset, calibration, TX control, and RFU fields.
- `dce_dc_dc_combophytxregs2_dispdec`: per-lane TX control, margin/deemphasis, global TX command bus, and TX RFU fields for lanes 0-3.
- `dce_dc_dc_combophypllregs2_dispdec`: PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT fields.
- `dce_dc_dcio_uniphy3_dispdec`: `DCIO_UNIPHY3_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs3_dispdec`: common COMBOPHY instance 3 fields matching the instance 2 common layout.
- `dce_dc_dc_combophytxregs3_dispdec`: per-lane TX fields for COMBOPHY TX instance 3, lanes 0-3.
- `dce_dc_dc_combophypllregs3_dispdec`: PLL field layout matching the instance 2 PLL block.
- `dce_dc_dcio_uniphy4_dispdec`: `DCIO_UNIPHY4_UNIPHY_MACRO_CNTL_RESERVED0` through `...RESERVED159`.
- `dce_dc_dc_combophycmregs4_dispdec`: begins with common fuse fields and partial nominal margin/deemphasis shifts.

## API Surface

The API exported by this chunk is purely macro-based:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the 32-bit field mask, normally with an `L` suffix.

Callers in the display driver can combine these with register read/write helper macros to compose values, extract fields, or validate bit widths. The chunk supplies field metadata only; register addresses, access methods, reset values, and sequencing rules are not defined here.

Key visible macro families:

- `DCIO_UNIPHY{2,3,4}_UNIPHY_MACRO_CNTL_RESERVED{0..159}` each expose one full-width `UNIPHY_MACRO_CNTL_RESERVED` field at shift `0x0` and mask `0xFFFFFFFFL`.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_FUSE1/2/3` expose fuse validity, populated/unpopulated bits, RON/RTT override/control fields, refresh calibration enable, TX FIFO pointer, electrical-idle detect threshold selection, and spare regions.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_MAR_DEEMPH_NOM` defines nominal TX margin and generation-specific deemphasis bytes.
- `DC_COMBOPHYCMREGS{2,3}_COMMON_LANE_PWRMGMT`, `COMMON_TXCNTRL`, `COMMON_LANE_RESETS`, and `COMMON_ZCALCODE_CTRL` define lane power gating, slew/dual-DVI control, active-low lane resets for lanes 0-7, and Z-calibration override controls.
- `DC_COMBOPHYTXREGS{2,3}_CMD_BUS_TX_CONTROL_LANE{0..3}` defines per-lane TX power, power-gating enable, and ready fields.
- `DC_COMBOPHYTXREGS{2,3}_MARGIN_DEEMPH_LANE{0..3}` defines per-lane margin, deemphasis, and margin-enable fields.
- `DC_COMBOPHYTXREGS{2,3}_CMD_BUS_GLOBAL_FOR_TX_LANE{0..3}` defines link-speed, gang-mode, max-link-rate, PCS clock/frequency, PLL always-on, read-clock divide, TX boost, and binary RON-code offset fields.
- `DC_COMBOPHYPLLREGS{2,3}_FREQ_CTRL*`, `BW_CTRL_*`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE*`, and `DFT_OUT` define PLL frequency-control words, divider/SSC controls, loop bandwidth, TDC/KDCO calibration, feedback/phase controls, regulator controls, debug observe selectors, lock timer/status control fields, and DFT output.

## Control Flow

There is no executable software control flow in this chunk.

The implied hardware programming flow is that display PHY setup code uses these macros to program or inspect the DCIO/COMBOPHY/UNIPHY blocks for transmitter instances 2, 3, and part of 4:

1. Common COMBOPHY fields select fused calibration data, power-gating behavior, lane resets, TX control defaults, and Z-calibration overrides.
2. Per-lane TX command-bus fields set lane power state, per-lane margin/deemphasis, global link parameters, PCS clock behavior, boost, and drive-strength offsets.
3. PLL fields define output frequency, fractional-N operation, spread-spectrum enablement, loop/filter behavior, calibration behavior, regulator behavior, debug observation, and DFT data access.
4. UNIPHY reserved macro-control fields represent full 32-bit reserved/control slots whose behavior is not explained by the field names in this header.

Any real read/modify/write sequencing, polling, or synchronization is outside this generated `_sh_mask.h` slice.

## State Represented

The chunk describes packed 32-bit hardware register fields rather than C runtime state. The represented hardware state includes:

- Full-width reserved macro-control words for UNIPHY instances 2, 3, and 4.
- Common COMBOPHY fuse and calibration state, including validity bits, RON/RTT calibration values and controls, TX FIFO pointer fuse data, electrical-idle threshold selection, and spare/unpopulated regions.
- Lane-level state for eight logical common lanes, including active-low resets and power-gating masks/delays.
- Per-transmitter-lane state for four TX lanes per COMBOPHY TX instance, including power state, power gating, ready status, margin/deemphasis settings, link-speed controls, PCS clocking, boost controls, and drive-strength offset.
- PLL state for instances 2 and 3, including frequency-control words, reference/VCO dividers, fractional and SSC enable bits, bandwidth controls, calibration controls, loop/feedback controls, VREG controls, observe/debug selectors, lock timing, and DFT data.

The values are position-sensitive ABI data for AMD display hardware. Prefixes distinguish otherwise repeated layouts across hardware instances; for example, `DC_COMBOPHYPLLREGS2_*` and `DC_COMBOPHYPLLREGS3_*` carry the same field names and masks for different register blocks.

## Dependencies

- This header depends on the generated AMD ASIC register naming convention and on downstream code treating matching `__SHIFT` and `_MASK` macros as a pair.
- It is expected to be paired with the corresponding DCE 12.0 register offset/address header, commonly a sibling such as `dce_12_0_offset.h`; this chunk does not provide register addresses.
- Runtime users are AMDGPU display/DC code paths that program DCE 12.0 DCIO, UNIPHY, COMBOPHY common, COMBOPHY TX, and COMBOPHY PLL registers through register access helpers.
- Hardware semantic dependencies are outside the chunk: field access type, reset value, safe programming order, required delays, polling conditions, and which reserved/RFU bits must be preserved are not encoded in these macros.
- Adjacent generated chunks define the same layouts for earlier/later PHY instances and complete the partially visible boundary registers.

## Risks

- Boundary incompleteness: line 47225 starts after the first four `DC_COMBOPHYPLLREGS1_OBSERVE1` shift definitions, and line 49897 stops before `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` mask definitions. Treating this chunk alone as complete would lose field-pair information at both edges.
- Mask/shift mismatch risk: callers must use the matching prefix, register, and field. The file repeats nearly identical layouts across instances 2, 3, and 4, so copy/paste or automated transformation mistakes can silently target the wrong PHY instance.
- Reserved/RFU field risk: the chunk exposes many full-width reserved or RFU fields. The header gives bit positions but not whether writes are legal, ignored, dangerous, or require preserving readback values.
- Hardware ABI fragility: an incorrect mask or shift can misprogram display PHY, link training, PLL lock, lane reset, or power management behavior without compile-time diagnostics.
- Narrow-field truncation risk: many fields are 1-5 bits wide, while callers often pass plain integers. Correct use requires masking/range validation before shifting.
- Access-semantics ambiguity: fields named `*_rdy`, `*_clkdone`, lock/observe bits, and reset bits may have status, latch, clear, or active-low semantics not visible in this header.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `DC_COMBOPHYPLLREGS1_OBSERVE1` definition, including `digobs_sel`, `digobs_trig_sel`, `digobs_div`, and `digobs_trig_div` shifts before this chunk.
- Later lines are needed for the complete `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` masks and the rest of the COMBOPHYCMREGS4 common block.
- Register address macros are outside this `_sh_mask.h` chunk and must be resolved from the matching offset/address header.
- Driver call sites that use these specific macros are outside the chunk; this slice cannot determine which fields are actively used by DCE 12.0 display initialization, link training, or diagnostics.
- Hardware documentation or generated register metadata is needed to resolve reserved/RFU semantics, reset values, legal value ranges, and required write ordering.


### chunk_6922584968d0_0021 lines 49898-52523

# Chunk Research: chunk_6922584968d0_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 49898-52523

## Scope

This chunk is a generated register shift/mask segment for AMD DCE 12.0 display PHY registers. It begins in the middle of the `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` field definitions, completes the remaining COMBOPHY common/TX/PLL mask definitions for PHY instance 4, covers UNIPHY reserved macro-control fields for instances 5 and 6, and continues through COMBOPHY common/TX/PLL masks for PHY instances 5 and 6. The chunk ends inside `DC_COMBOPHYPLLREGS6_VREG_CFG`, after the `vref_pwr_on` shift and before the remaining shift/mask definitions for that register.

## APIs and Data Exposed

- Defines C preprocessor constants only: `*_SHIFT` field positions and `*_MASK` bit masks. There are no functions, structs, enums, or storage definitions in this chunk.
- Completes visible `DC_COMBOPHYCMREGS4_COMMON_*` field macros for margin/de-emphasis nominal settings, lane power management, TX control, TMDP spare value, lane reset bits, impedance calibration override fields, and display RFU registers.
- Defines the `dce_dc_dc_combophytxregs4_dispdec`, `dce_dc_dc_combophytxregs5_dispdec`, and `dce_dc_dc_combophytxregs6_dispdec` macro families. For lanes 0-3, each TX block exposes:
  - `CMD_BUS_TX_CONTROL_LANEn`: `tx_pwr`, `tx_pg_en`, `tx_rdy`.
  - `MARGIN_DEEMPH_LANEn`: `txmarg_sel`, `deemph_sel`, `tx_margin_en`.
  - `CMD_BUS_GLOBAL_FOR_TX_LANEn`: link/global fields such as `twosym_en`, `link_speed`, `gang_mode`, `max_linkrate`, `pcs_freq`, `pcs_clken`, `pcs_clkdone`, `pll1_always_on`, `rdclk_div2_en`, `tx_boost_adj`, `tx_boost_en`, and `tx_binary_ron_code_offset`.
  - `TX_DISP_RFU0` through `TX_DISP_RFU12` per lane, each exposing a full-register `rfu_value*` mask.
- Defines the `dce_dc_dc_combophypllregs4_dispdec`, `dce_dc_dc_combophypllregs5_dispdec`, and beginning of `dce_dc_dc_combophypllregs6_dispdec` macro families. Visible PLL fields cover frequency-control words, fractional-N/SSC/frequency-jump selection, coarse/fine bandwidth tuning, calibration controls, loop controls, voltage-regulator controls, observe registers, and DFT output for instances 4 and 5. Instance 6 is visible through part of `VREG_CFG`.
- Defines `dce_dc_dcio_uniphy5_dispdec` and `dce_dc_dcio_uniphy6_dispdec` reserved macro-control constants. Each reserved register `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159` exposes `ReservedReg` at shift 0 with mask `0xFFFFFFFFL`.

These macros are part of the DCE 12.0 register access API used by AMDGPU display code. Typical consumers combine address definitions from adjacent generated headers with these shift/mask constants through register read/modify/write helpers.

## Control Flow

There is no executable control flow in this chunk. The effective flow is compile-time name expansion:

- Driver code names a register field macro, applies the corresponding mask and shift, and emits a packed register value.
- Read paths use the same mask/shift constants to isolate hardware status or configuration bits such as `tx_rdy`, `pcs_clkdone`, PLL observe fields, or calibration flags.
- Write paths can configure lane power, resets, margin/de-emphasis, link speed, PLL frequency/control, and reserved/debug fields by composing these generated constants with values chosen by display initialization or link-training code outside this header.

## State and Invariants

- The chunk describes hardware register state but holds no runtime state itself. All constants are immutable preprocessor definitions.
- Each named field is represented by a pair of constants, one `__SHIFT` and one `MASK`; correctness depends on both matching the hardware register specification.
- Repeated COMBOPHYTX register families are structurally identical across PHY instances 4, 5, and 6 and lanes 0-3. This repetition is an important generated-header invariant: lane-specific code can often substitute instance/lane names while relying on identical bit layouts.
- RFU and reserved fields intentionally use full-width masks (`0xFFFFFFFFL`) with shift 0. These should be treated as reserved/vendor-defined registers unless a later hardware document or driver path proves a specific meaning.
- Multi-bit masks must align with their shifts: examples include `tx_pwr` at bits 0-2, `tx_pg_en` at bits 3-4, global TX fields through bits 22-23, PLL frequency integer/fraction fields, and PLL control/calibration fields spanning several packed ranges.
- The requested range cuts through two logical register definitions: it starts after the shift definitions for `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` and ends before all `DC_COMBOPHYPLLREGS6_VREG_CFG` masks are visible.

## Dependencies

- Depends on the surrounding generated DCE 12.0 register headers for actual register addresses, register-index macros, and any higher-level field composition helpers.
- Consumed by AMDGPU DRM display code under `drivers/gpu/drm/amd`, especially DCE/DC link encoder, PHY, PLL, and DCIO programming paths that need DCE 12.0 register bitfields.
- Semantically depends on the DCE 12.0 ASIC register specification. The header itself does not explain field semantics beyond names such as `link_speed`, `ssc_en`, `lane_*_reset_l`, or `kdco_ratio`.
- Cross-instance correctness depends on generated consistency with neighboring COMBOPHY instances not fully contained in this chunk, including earlier instance 4 common fields and later instance 6 PLL fields.

## Risks

- Manual edits are high risk. A wrong mask or shift can silently program hardware lanes, PLLs, calibration, or power management incorrectly.
- The `L` suffix leaves literal signedness dependent on platform C rules for values such as `0xFFFFFFFFL` and high-bit masks. This is conventional in generated Linux register headers, but consumers must still use appropriate unsigned register types.
- Reserved/RFU full-register masks can be dangerous if treated as stable functional fields. Writes to reserved bits may affect undocumented hardware behavior.
- Because this chunk is generated and highly repetitive, copy/paste or generator-offset errors could create a valid-looking macro name with an incorrect bit layout; review should compare against the ASIC register source rather than only local pattern matching.
- The chunk boundary prevents local validation of two complete register groups: the beginning of `DC_COMBOPHYCMREGS4_COMMON_MAR_DEEMPH_NOM` and the end of `DC_COMBOPHYPLLREGS6_VREG_CFG`.

## Unresolved Cross-Chunk References

- The earlier lines for `DC_COMBOPHYCMREGS4_COMMON_FUSE1`, `FUSE2`, `FUSE3`, and the shift half of `COMMON_MAR_DEEMPH_NOM` are outside this chunk.
- The remaining `DC_COMBOPHYPLLREGS6_VREG_CFG` shift/mask definitions, plus later PLLREGS6 observe/DFT and any following address blocks, are outside this chunk.
- Actual register offsets, base addresses, and generated register-name macros are not in this chunk and must be resolved from related DCE 12.0 headers.
- The C code paths that use these macros for link training, PHY power sequencing, PLL setup, calibration, and diagnostics are not visible here.
- The generator or canonical hardware description that produced these constants is not visible, so this chunk cannot independently prove the masks against the ASIC specification.


### chunk_b2779d49fc4a_0022 lines 52524-55007

# Chunk Research: chunk_b2779d49fc4a_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 52524-55007

## Scope

This chunk is a generated AMD DCE 12.0 register-field mask header segment. It contains no executable functions; its API surface is the set of `#define` constants that map hardware register fields to bit shifts and masks.

The range begins inside the `DC_COMBOPHYPLLREGS6_VREG_CFG` field block, completes the visible `DC_COMBOPHYPLLREGS6_OBSERVE*` and `DFT_OUT` definitions, then covers these address blocks:

- `dce_dc_dcio_uniphy8_dispdec`: `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159`.
- `dce_dc_dc_combophycmregs8_dispdec`: common fuse, lane power, TX control, lane reset, ZCAL, and RFU fields for COMBOPHY common registers.
- `dce_dc_dc_combophytxregs8_dispdec`: repeated TX lane field definitions for lanes 0 through 3.
- `dce_dc_dc_combophypllregs8_dispdec`: frequency, bandwidth, calibration, loop, regulator, observe, and DFT fields for COMBOPHY PLL 8.
- `dce_dc_dsi0_dispdec`: complete visible DSI0 control, video/command mode, DMA, readback, trigger, timing, BIST, error, interrupt, clock, FIFO, TE, lane, performance, and command-memory power masks.
- `dce_dc_dsi1_dispdec`: DSI1 fields from `DSI1_DISP_DSI_CTRL` through the start of `DSI1_DISP_DSI_HS_TIMER_CTRL`; the chunk ends before the visible DSI1 block is complete.

## APIs

The API convention is consistent across the chunk:

- Each register comment such as `//DSI0_DISP_DSI_CTRL` introduces preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift values are hexadecimal bit positions. Masks are 32-bit field masks with an `L` suffix.
- Several status/error fields define aliases for the same bit, such as `*_STAT` and `*_AK`, `*_ERR` and `*_ERR_CLR`, or `*_MASK` and `*_MASK_MASK`. These names represent hardware semantics rather than distinct bit positions.

The COMBOPHY/UNIPHY portion exposes low-level display PHY programming fields:

- `DC_COMBOPHYPLLREGS6_OBSERVE0/1` and `DFT_OUT` define debug/observation and DFT output extraction fields.
- `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED*` defines 160 full-width reserved registers, each exposing one `UNIPHY_MACRO_CNTL_RESERVED` field with shift 0 and mask `0xFFFFFFFFL`.
- `DC_COMBOPHYCMREGS8_COMMON_*` defines fuse fields, ACI force/override controls, lane power and reset controls, TX common controls, Z calibration controls, and several full-width RFU fields.
- `DC_COMBOPHYTXREGS8_*_LANE{0..3}` repeats lane-local TX command-bus, de-emphasis/margin, global TX controls, and RFU fields for four lanes.
- `DC_COMBOPHYPLLREGS8_*` defines PLL frequency fractional/integer programming, coarse/fine bandwidth controls, calibration, loop control, regulator configuration, observation, and DFT fields.

The DSI0 block is the largest complete API group in this chunk:

- `DSI0_DISP_DSI_CTRL` controls DSI enable, video/command mode enable, data/clock lane enables, PHY lane enables, clock-domain resets, CRTC select, ECC/CRC checking, byte-order flip, pre-trigger, and interleave mode.
- `DSI0_DISP_DSI_STATUS` exposes busy states, FIFO empty/full/overflow states, command/DMA underflow, interleave contention, TE abort, and watermark events; many event bits also have `_CLR` aliases.
- Video-mode registers describe sync/pixel/blanking data types, VSYNC/HSYNC payloads, and video data control.
- Command-mode registers describe command enable behavior, BTA, generic/DCS command packet fields, DMA command/data offsets and geometry, FIFO control, null packets, and display-engine data length.
- Readback and ACK/error registers expose MIPI DSI protocol errors, readback payload words, readback datatype selectors, ACK/error summary bits, and clear aliases.
- Trigger and external TE/reset registers define DMA/DENG/BTA software triggers, hardware trigger selection, external TE muxing, pulse detection, and panel reset.
- Lane, CRC, timer, EOT, BIST, interrupt, clock, FIFO, TE, lane-status, performance, hsync, readback-count, and command-memory power registers complete the DSI0 programming surface.

The DSI1 block mirrors DSI0 naming and bit layout for the portion visible here:

- `DSI1_DISP_DSI_CTRL` through `DSI1_DISP_DSI_ACK_ERROR_REPORT` match the DSI0 control/status/video/command/DMA/readback/error pattern.
- `DSI1_DISP_DSI_TRIG_CTRL`, `EXT_MUX`, software trigger, external reset, CRC, lane-control, `DLN0_PHY_ERROR`, and LP timer fields are visible.
- The final visible lines start `DSI1_DISP_DSI_HS_TIMER_CTRL`, exposing `HS_TX_TO` shift and mask before the chunk ends.

## Control Flow

There is no runtime control flow in this header segment. The effective control flow is compile-time textual substitution:

1. Driver code includes this header, usually together with address-register headers for the same ASIC generation.
2. Call sites combine a register value with these `_MASK` and `_SHIFT` macros to extract or update a bitfield.
3. Writes to status, interrupt, and error registers may use same-bit aliases like `_CLR`, `_AK`, or `_MASK_MASK` to express hardware-specific write-one-to-clear, acknowledge, or interrupt-mask semantics.
4. Repeated DSI0/DSI1 and lane0-lane3 macro families allow common driver helpers to be parameterized by instance or lane, but the header itself contains only concrete macro names.

Any sequencing requirements, polling loops, reset ordering, or interrupt handling are outside this chunk in the driver code that consumes the constants.

## State And Side Effects

This chunk defines symbolic constants only. It has no storage, no function calls, no memory allocation, no direct MMIO, and no side effects by itself.

The state represented by the constants is hardware state in the display PHY and DSI blocks:

- PHY PLL/regulator/debug state in `DC_COMBOPHYPLLREGS6` and `DC_COMBOPHYPLLREGS8`.
- Reserved UNIPHY macro-control state in `DCIO_UNIPHY8`.
- COMBOPHY common lane power, reset, TX, fuse, calibration, and RFU state.
- Per-lane TX command and de-emphasis state for COMBOPHY TX lane 0 through lane 3.
- DSI0 and DSI1 controller state for enable/reset, video and command transmission, DMA memory layout, FIFO state, lane state, TE/reset signaling, BIST, clock gating, performance counters, interrupts, and protocol error reporting.

Side effects happen only when consumers use these macros to read, write, set, clear, or acknowledge the corresponding MMIO fields. The duplicated clear/ack aliases make it especially important that consumers distinguish read status bits from write-one-to-clear or write-one-to-ack operations.

## Dependencies

This generated header depends on adjacent ASIC register metadata:

- Register address definitions for the same register names, likely in the companion `dce_12_0_offset.h` or related DCE 12.0 headers.
- Driver-side register helpers/macros that apply `<field>_MASK` and `<field>__SHIFT` values to build MMIO read-modify-write values.
- The AMD display stack's DSI, DCIO, COMBOPHY, and UNIPHY programming code, which determines the legal ordering and values for these fields.
- Hardware documentation or generated register databases that define the semantics behind opaque names such as `RFU`, `RESERVED`, `DFT`, `ZCAL`, `DENG`, `BTA`, and `TE`.

The DSI1 definitions visibly depend on the DSI0 schema: names and bit positions are duplicated with an instance prefix change. COMBOPHY TX lane definitions likewise depend on a repeated per-lane schema.

## Risks And Edge Cases

- The chunk starts mid-register at line 52524, after earlier `DC_COMBOPHYPLLREGS6_VREG_CFG` shift definitions. A per-file report must merge this with the previous chunk to reconstruct the full `VREG_CFG` field list.
- The chunk ends mid-register at line 55007 in `DSI1_DISP_DSI_HS_TIMER_CTRL`; following DSI1 timeout, timing, BIST, interrupt, clock, FIFO, TE, lane-status, performance, and memory-power fields are expected to continue in the next chunk.
- The `DCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0..159` block is large and uniform. Because every field is full-width and named reserved, accidental driver writes through these macros could touch undocumented hardware state.
- Several macros include repeated words such as `*_MASK_MASK` and aliases where status and clear names share the same bit. These are generated names, but they are easy to misuse in handwritten code or automated parsers that assume one semantic per bit.
- The DSI0 and DSI1 blocks appear intentionally mirrored. Any manual change to one instance without the other would likely create instance-specific programming bugs.
- Many multi-bit fields are not self-describing in this header; for example `CRTC_SEL`, trigger selectors, datatype selectors, BIST modes, power modes, and PHY timing values need external valid-value definitions.
- Full-width RFU/DFT/readback fields use `0xFFFFFFFFL`. Consumers must preserve appropriate access width and signedness assumptions when porting to code that treats `long` differently.
- Reserved/RFU fields and hardware clear bits can have non-idempotent behavior. The header alone does not encode access type, reset value, or whether bits are read-only, write-one-to-clear, write-one-to-set, or write-protected.

## Unresolved Cross-Chunk References

- Earlier lines before 52524 contain the beginning of `DC_COMBOPHYPLLREGS6_VREG_CFG` and likely prior COMBOPHYPLLREGS6 registers.
- Later lines after 55007 complete `DSI1_DISP_DSI_HS_TIMER_CTRL` and likely mirror the rest of the complete DSI0 block for DSI1.
- Address constants for these masks are outside this chunk; without them, this segment identifies bit positions but not MMIO offsets.
- Call sites that use these macros are outside the header chunk, so actual sequencing, locking, polling, and error-handling behavior cannot be inferred here.
- Hardware access semantics for reserved fields, clear aliases, acknowledge aliases, interrupt masks, and BIST/status fields require generated metadata or driver usage outside this range.


### chunk_d96d78c85e0a_0023 lines 55008-57539

# Chunk Research: chunk_d96d78c85e0a_0023

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 55008-57539

## Scope

This chunk is part of a generated AMD DCE 12.0 register shift/mask header. It contains preprocessor APIs only: `#define` constants for bit shifts and bit masks, grouped by register comments and address block comments. There are no C functions, structs, enums, executable statements, or include directives in this range.

The range contains 2052 `#define` lines, approximately 1027 `__SHIFT` definitions and 1071 `_MASK` definitions. The count differs because some field names themselves end in `MASK`, producing generated macro names such as `...__FIELD_MASK_MASK`, and because the chunk begins and ends at non-address-block boundaries.

## API Surface

The exposed API is the set of generated constants consumed by register access helpers elsewhere in the AMD GPU display/audio driver stack. Each register section follows the pattern:

- `REGISTER__FIELD__SHIFT`: low-bit position for the field.
- `REGISTER__FIELD_MASK`: raw bit mask for the field.

Major groups in this line range:

- `DSI1_DISP_DSI_*` tail registers at lines 55008-55319: timeout status, PHY clock timing, EOT packet control, generic escape trigger, MIPI BIST setup/status, DSI error and interrupt masks, DSI clock control/status, FIFO state, command FIFO, TE freeze control, lane status, perf latency selectors, hsync length/readback counters, and command memory power control.
- `DPRX_SD0_DPRX_SD_*` at lines 55320-55580 and `DPRX_SD1_DPRX_SD_*` at lines 55581-55841: two repeated DisplayPort receiver stream-decode register groups covering enable/reset/clock bits, MSA payload words, VBID/current line/timer state, MST slot assignment, pixel format, MSA/status interrupts, line-number interrupts, main/secondary deframing errors, VCPF phase, majority vote, pixel/audio/SDP FIFO errors, SDP steering/control/data, measured totals, BS counter, and MSE ACT handled state.
- `DC_PERFMON10_*` at lines 55842-55981: performance counter selection, run/stop/restart/interrupt controls, state slots for counters 0-7, monitor control, counted values, and high/low readback words.
- `COMP_EN_CTL`, `COMP_EN_DFX`, and `ZCAL_FUSES` at lines 55982-56037: z-calibration, impedance/termination calibration, DFX/autocal/fuse fields.
- Empty address-block markers at lines 56038-56046 for VGA memory read/write page address and `dce_dc_dispdec[948..986]`; this chunk defines no shift/mask macros for those markers.
- `dce_dc_azdec` controller registers at lines 56047-56153: HDA CORB/RIRB pointers, sizes, DMA enables/status, immediate command/response interfaces, DMA position buffer base address, and wall-clock alias.
- `AZSTREAM0..7_OUTPUT_STREAM_DESCRIPTOR_*` at lines 56154-56649: HDA output stream descriptor control/status, current link position, cyclic buffer length, last valid index, FIFO size, format, BDL lower/upper base addresses, and link-position alias for streams 0 through 7.
- `AZF0STREAM0..15_AZALIA_*` at lines 56650-57001: indexed stream FIFO size limits, latency counter reset, worst-case latency, cumulative latency, and cumulative request count.
- `AZF0ENDPOINT0_AZALIA_F0_*` at lines 57002-57539: start of endpoint0 codec converter and pin-node register fields, including audio widget capabilities, converter format/channel/stream ID/digital converter controls, supported formats/rates, stripe and GTC embedding controls, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, audio descriptors, multichannel enable/mode, sink info strings, hot-plug/audio-enabled state, configuration default, IEC 60958 channel-status overrides, LPIB snapshot fields, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.

## Control Flow

There is no direct software control flow in this header chunk. The useful control-flow information is implicit in hardware protocol fields:

- DSI interrupt and timeout registers use status/ack/mask triples. Several status and ack fields intentionally share the same shift and mask, for example DSI command-mode DMA done, DSI error, SW BTA done, command FIFO done, and calibration done.
- DSI MIPI BIST fields expose a typical setup/start/status flow: configure frame/block/LSFR fields, assert `MIPI_BIST_START`, then observe busy/done and clear done.
- DSI command/FIFO controls split data payload (`CMDFIFO_DATA`) from enable/level control and DENG FIFO start/enable/clock state.
- DPRX stream-decode blocks expose enable/reset/clock bits, followed by status/ack/mask event fields for received MSA, video-stream-status toggles, line-number interrupts, and SDP receipt.
- Azalia HDA registers model normal command/response ring flow: CORB/RIRB pointers and sizes, DMA enable bits, status bits, immediate command busy/result-valid bits, and stream descriptor run/reset/error/interrupt bits.
- Endpoint0 codec fields model HDA verb-visible state rather than code flow: converter format, stream/channel selection, pin response data, unsolicited response enable/force, format-change response fields, and audio enabled/disabled/format-changed interrupt triplets.

## State

The chunk defines hardware state surfaces, not software storage:

- DSI1 state includes timeout latched bits, error interrupt masks, interrupt status/ack/mask bits, clock active/on flags, DENG/command FIFO levels and errors, TE freeze state, lane stop/ULPS state, hsync length bounds, readback counters, and command memory power state.
- DPRX SD0/SD1 state includes stream enable/status, decoded MSA/VBID/current line/frame, display timer snapshot/mode, MST slot configuration and active slot state, pixel encoding/component depth, deframing and FIFO error latches, SDP/audio payload FIFOs, measured timing totals, and MSE ACT handling.
- Perfmon10 state includes event selections, counter activity, counter interrupt status/ack, monitor state, counted values, and selected high/low readback values.
- ZCAL state includes calibration enable/done, override/fuse validity, calibration codes, and analog/debug selection fields.
- Azalia controller and stream state includes HDA ring buffer pointers, DMA buffer base addresses, immediate command status/data, stream run/reset/errors/FIFO readiness, audio stream formats, BDL addresses, per-stream FIFO sizing, and latency counters.
- Endpoint0 codec/pin state includes HDA capability parameter fields, pin detect/configuration state, channel allocation and audio descriptors, sink description bytes, hot-plug/audio enabled status, channel-status overrides, LPIB snapshots, and endpoint audio interrupt flags/masks/types.

## Dependencies

- These macros depend on companion address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, for example `mmDSI1_DISP_DSI_INTERRUPT_CTRL`, `mmDPRX_SD0_DPRX_SD_CONTROL`, `mmDPRX_SD1_DPRX_SD_CONTROL`, `mmAZSTREAM0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, and `ixAZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED`.
- The generated constants are normally used with AMD register helper macros that combine a register address with a `__SHIFT` and `_MASK` pair to compose/read/write fields. This chunk does not define those helper macros.
- The DSI1 section depends on DSI1 register/address-block context from earlier lines; this range starts in the middle of the DSI1 block.
- The `AZF0ENDPOINT0_*` endpoint register block continues past line 57539 and depends on later lines for complete endpoint0 and subsequent endpoint definitions.
- Similar macro families exist in other generated ASIC headers (`dcn_*_sh_mask.h` / `*_offset.h`), so names in this DCE header can collide if multiple ASIC-family headers are included in the same translation unit without the intended guard/isolation.

## Risks

- This is generated hardware ABI data. Any manual edit to a shift or mask can silently corrupt register programming, interrupt handling, audio routing, or display link behavior.
- Field names ending in `MASK` produce double-suffixed macros such as `...__RDBK_DATA_ECC_ERR_MASK_MASK`; consumers must distinguish a field named `*_MASK` from the generated bitmask suffix.
- Several status/clear or status/ack fields intentionally share the same bit. Naive code that treats every macro as an independent field can double-write or clear latched status unexpectedly.
- Many full-width masks are `0xFFFFFFFFL`; signedness and integer width assumptions can matter if consumers cast or combine these constants outside the established kernel register-helper patterns.
- Some Azalia/CORB/RIRB masks are 8-bit or 16-bit style constants such as `0x00FFL`, `0x01L`, and `0xFFFFL`, unlike the more common 32-bit display masks. Generic tooling should not assume every mask occupies a 32-bit hexadecimal width.
- The chunk includes many repeated blocks (`DPRX_SD0/1`, `AZSTREAM0..7`, `AZF0STREAM0..15`). Mechanical edits or parsers must preserve the numeric instance in both register names and address mappings.
- Empty address-block markers for VGA memory page address areas may look like missing data, but no shift/mask definitions are present in this chunk for those markers.
- The chunk ends inside `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`; only two `__SHIFT` macros are visible here. The type shift and masks are in the next chunk, so this register is incomplete in this isolated range.

## Unresolved Cross-Chunk References

- Previous chunk: DSI1 address-block start and earlier DSI1 registers, including lane/PHY/timer context immediately before `DSI1_DISP_DSI_TIMEOUT_STATUS`, are outside this range.
- Next chunk: completion of `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS` is required to obtain its `AUDIO_FORMAT_CHANGED_TYPE` shift and all masks.
- Next chunk: `azf0endpoint1_endpointind` begins immediately after endpoint0, based on the following lines outside this range; comparisons between endpoint0 and endpoint1 require the next chunk.
- Per-file merged research should reconcile this chunk with `dce_12_0_offset.h` address macros and with adjacent generated chunks to ensure every register has both address and shift/mask coverage.


### chunk_2e268d32a3f0_0024 lines 57540-59907

# Chunk Research: chunk_2e268d32a3f0_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 57540-59907

## Scope

This chunk is generated AMD DCE 12.0 register bitfield metadata for Azalia function 0 endpoint-indirect audio blocks. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, variables, inline helpers, include directives, or executable statements.

The range starts at the tail of `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`, where only the final `AUDIO_FORMAT_CHANGED_TYPE__SHIFT` and the three mask constants are visible. It then contains complete endpoint-indirect blocks for `azf0endpoint1_endpointind` through `azf0endpoint4_endpointind`, and ends inside the early part of `azf0endpoint5_endpointind` at the shift constants for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.

## APIs

The exposed API surface is a macro namespace consumed by low-level AMDGPU display/audio register access code. Each register field generally has:

- A `...__FIELD__SHIFT` macro naming the bit offset.
- A `...__FIELD_MASK` macro naming the already-shifted bit mask.

The visible macro prefixes are:

- `AZF0ENDPOINT0_*`: only the ending constants for audio format changed interrupt status.
- `AZF0ENDPOINT1_*`, `AZF0ENDPOINT2_*`, `AZF0ENDPOINT3_*`, and `AZF0ENDPOINT4_*`: complete repeated endpoint blocks.
- `AZF0ENDPOINT5_*`: a partial endpoint block, from converter capability fields through the start of pin audio descriptor 0.

For each complete endpoint block, the register families include:

- Converter parameter/control fields: audio widget capabilities, converter format, channel/stream id, digital converter, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin parameter/control fields: pin audio widget capabilities, pin capabilities, unsolicited response, response pin sense, widget output enable, channel/speaker allocation, audio descriptors 0 through 13, multichannel enable, lipsync response, HBR response, sink info 0 through 8, hot plug control, forced unsolicited response, default configuration response, multichannel enable 2, and multichannel mode.
- IEC 60958 channel status override fields: `PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`.
- Pin status/control fields: association info, digital output status, LPIB snapshot/control values, coding type, format change status/ack/reason/response, wireless display identification, remote keepalive, audio enable status, and enabled/disabled/format-changed interrupt status.

The endpoint 5 portion repeats the same generated pattern but is incomplete in this chunk. It includes converter fields, pin capability fields, unsolicited response/pin sense/widget output/channel speaker fields, and only the shift-side constants for `CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the generated header:

- Line 57540 continues a register section opened before this chunk.
- Lines 57546, 58090, 58634, 59178, and 59722 begin endpoint address-block comment sections.
- Endpoint 1 through endpoint 4 blocks are structurally identical, each listing the same register-field families under a different endpoint number.
- The range ends before endpoint 5's `AUDIO_DESCRIPTOR0` mask constants and the remaining endpoint 5 register families.

Any runtime behavior comes from consumers that include this header and use the constants while reading, writing, masking, or composing hardware register values. This header itself performs no validation and emits no code.

## State and Data Model

The "state" represented here is hardware register layout, encoded as compile-time integer constants. The macros model fixed bit positions in 32-bit Azalia/HD-audio-related DCE registers.

Important field groups visible in this range include:

- Audio format and stream selection fields such as number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel id, and stream id.
- Digital converter and IEC 60958 channel-status bits such as `DIGEN`, validity/configuration/pre-emphasis/copy/non-audio/professional flags, category code, keepalive, sampling frequency, word length, source number, CGMS-A, and per-channel numbers.
- HDMI/DisplayPort sink and pin metadata, including speaker allocation, channel allocation, HDMI/DP connection bits, extra connection info, LFE playback level, level shift, downmix inhibit, manufacturer/product ids, port ids, sink description bytes, hot-plug controls, remote keepalive, wireless display identification, and digital output active status.
- Multichannel controls that pack enable, mute, and channel id fields for channel pairs or individual odd channels.
- Timing/accounting fields such as GTC counter deltas, LPIB snapshot lock/wrap count, LPIB value, and LPIB timer snapshot.
- Interrupt/status fields for audio enabled, audio disabled, and audio format changed events, each using flag/mask/type style fields.

The constants are already shifted masks, not widths. Callers are expected to combine masks with shifts themselves or through separate local helper macros elsewhere. Since these are textual constants, the compiler does not know whether a field is read-only, write-only, write-one-to-clear, sticky, or endpoint-specific.

## Dependencies

Direct dependencies inside this chunk are limited to the C preprocessor and integer constant expressions. The chunk references no types, functions, enums, or symbols defined elsewhere.

Practical use depends on register address definitions from adjacent generated DCE 12.0 headers and on AMDGPU/DCE register access helpers outside this file. This chunk only defines the bit layout for named registers; it does not define the register addresses, endpoint selection mechanism, read/write helpers, or higher-level HDMI/DP audio policy that interprets these fields.

The repeated endpoint numbering implies coordination with neighboring chunks:

- Endpoint 0's block begins before this range.
- Endpoint 5 continues after this range.
- Later endpoint blocks, if present, are outside this range.

## Risks and Edge Cases

- The requested range begins mid-register. For `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`, the first two shift constants and the section comment are outside the chunk, so this range alone cannot describe the full endpoint 0 layout.
- The requested range ends mid-register. `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` has its shift constants here, but its mask constants begin immediately after line 59907. Consumers need both halves for normal field extraction/composition.
- The endpoint blocks are highly repetitive. Manual edits or generated drift in one endpoint can be easy to miss because endpoint 1 through endpoint 4 should match structurally while differing only in endpoint number.
- Mask/shift mistakes are hardware ABI bugs. A bad value can silently target the wrong field, causing wrong audio format reporting, bad HDMI/DP speaker/sink metadata, missed unsolicited responses, incorrect interrupt handling, or incorrect channel-status bits.
- Many fields are status or interrupt related (`FLAG`, `MASK`, `TYPE`, `FORMAT_CHANGED`, `HOT_PLUG`, `OUTPUT_ACTIVE`). The header does not encode access semantics, so call sites must know whether reading, writing, acknowledging, or clearing a field is valid.
- Some macro names include both a field named `MASK` and the mask suffix, for example `...__AUDIO_FORMAT_CHANGED_MASK_MASK`. This is generated but visually awkward and easy to misuse in manual code.
- All constants use `L`-suffixed integer literals. In normal register code they fit in 32 bits, but callers still rely on C integer conversion rules at the use site.

## Unresolved Cross-Chunk References

- Lines 57537-57539, immediately before this range, define the comment and first two shift constants for `AZF0ENDPOINT0_AZALIA_F0_AUDIO_FORMAT_CHANGED_INT_STATUS`.
- Lines 59908-59911, immediately after this range, define the missing mask constants for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`.
- The rest of endpoint 5, including audio descriptors 1 through 13 and the later pin/status/interrupt families, is after this range.
- Register address macros and any helper APIs that pair these shift/mask constants with actual MMIO register addresses are outside this chunk.
- Runtime consumers that interpret these fields in display/audio initialization, hotplug, HDMI/DP audio, interrupt handling, or LPIB/GTC timing code are outside this chunk.


### chunk_b825eed0bef7_0025 lines 59908-62231

# Chunk Research: chunk_b825eed0bef7_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`
Line range: 59908-62231

## Scope

This chunk is a generated-style AMD DCE 12.0 register shift/mask header segment. It contains only C preprocessor constants for packed hardware register fields: no functions, structs, storage definitions, executable statements, loops, or branches.

The range starts inside `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0`, after its shift definitions and before the following descriptor blocks. It then covers the tail of endpoint 5, all visible field definitions for endpoint 6 and endpoint 7, the complete visible input endpoint 0-2 groups, and the beginning of input endpoint 3 through `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. The range ends exactly at the last mask for that input endpoint 3 audio-widget-capabilities register.

## API Surface

The exported API is the macro namespace consumed by AMDGPU/DCE register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants describe bit positions and bit masks for 32-bit Azalia/HD-audio display endpoint registers. The companion register indices are not in this file; for this chunk they are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, including `ixAZF0ENDPOINT5_*`, `ixAZF0ENDPOINT6_*`, `ixAZF0ENDPOINT7_*`, and `ixAZF0INPUTENDPOINT0..3_*`.

Visible output endpoint groups include:

- Endpoint 5 pin audio descriptor masks for descriptor 0 and full shift/mask definitions for descriptors 1-13, with max channels, supported frequencies, and descriptor-byte fields.
- Endpoint 5 pin controls for multichannel enablement, lipsync, HBR capability/enable, sink info and description bytes, hot-plug audio enable, forced unsolicited response, configuration default, multichannel mode, IEC 60958 channel-status override fields, association info, digital output status, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and audio enable/disable/format interrupt status.
- Complete endpoint 6 and endpoint 7 patterns: converter widget capabilities, converter format, channel/stream ID, digital converter, stream formats, supported size/rates, stripe/ramp/GTC controls, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel/audio descriptors, multichannel controls, sink info, hot plug, channel-status overrides, LPIB, coding/format/wireless/keepalive, and audio interrupt status.

Visible input endpoint groups include:

- Complete input endpoint 0, 1, and 2 patterns for input converter parameters and controls, input pin capabilities, unsolicited response, input pin sense, widget input enable, multichannel enable sets 0-3 and 4-7, HBR, channel allocation, hot plug/audio enable, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input activity/status interrupts, and audio infoframe fields.
- The start of input endpoint 3, covering converter widget capabilities, converter format, channel/stream ID, digital converter, stream formats, supported size/rates, and input-pin audio widget capabilities.

## Control Flow

There is no software control flow in this chunk. Runtime control flow appears only in consumers that include this header and use these macros with register read/write helpers.

The implied hardware programming flow is:

1. Select an Azalia endpoint indirect address/data pair from the offset header.
2. Select an `ix*` indirect register index for the endpoint register.
3. Use these `__SHIFT` and `_MASK` macros to compose or extract field values.
4. Issue MMIO or indirect indexed register reads/writes through AMDGPU display/audio helper code.

For the output endpoint blocks, the fields model HDMI/DP display-audio output programming: converter format and stream ID, digital converter channel-status bits, speaker/channel allocation, EDID-like audio descriptor and sink-info response payloads, hot-plug audio enablement, LPIB reporting, and interrupt status. For the input endpoint blocks, the fields model input converter/pin configuration, activity and infoframe status, HBR, LPIB snapshots, and unsolicited response behavior.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They populate the preprocessor namespace with hardware field constants.

When used by driver code, the fields represent hardware state such as:

- Audio format, stream ID, channel ID, non-audio/professional/copyright/pre-emphasis/channel-status flags, and keepalive.
- Pin capabilities, HDMI/DP flags, presence/pin sense, widget enablement, and hot-plug audio enable state.
- Audio descriptor capabilities, supported frequencies, max channels, speaker/channel allocation, sink manufacturer/product IDs, port IDs, and sink description bytes.
- Multichannel enable, mute, and channel ID lanes for output endpoint pairs or input endpoint channels.
- LPIB lock/value/timer snapshots and wrap counters.
- Unsolicited response tags, payloads, and force/enable bits.
- Interrupt and status bits for audio enabled, disabled, format changed, input activity, and input channel-layout/infoframe changes.

Many fields are narrow subfields inside a 32-bit register, while some are full-width values (`0xFFFFFFFFL`) such as LPIB, timer snapshots, port IDs, stream formats, and GTC deltas. Callers must preserve unrelated bits during read-modify-write operations.

## Dependencies

This header depends on the matching DCE 12.0 offset header for register indices and endpoint address/data windows. Relevant companion constants include endpoint 5-7 indices around `ixAZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` through audio interrupt status, and input endpoint 0-3 indices around `ixAZF0INPUTENDPOINT*_AZALIA_F0_CODEC_INPUT_*`.

Runtime consumers depend on AMDGPU register helper macros and indirect endpoint accessors. Nearby AMDGPU DCE generations show the expected pattern: code writes an endpoint index register, reads or writes endpoint data, and uses `REG_SET_FIELD`-style helpers with matching shift/mask definitions to update individual fields.

The semantic source of truth for valid values, reset values, access permissions, and sequencing requirements is not present in this generated mask header. Those details must come from the hardware register database/specification or from the display-audio driver paths that program Azalia endpoints.

## Risks And Invariants

- Boundary incompleteness: line 59908 starts mid-register, so `AUDIO_DESCRIPTOR0` shift definitions are outside this chunk; line 62231 ends before the next input endpoint 3 pin-capability register.
- Generated-header fragility: a wrong mask or shift silently changes hardware programming while still compiling cleanly.
- Shift/mask pairing is mandatory. Each `__SHIFT` must be used with the same register and field's `_MASK`; similarly named endpoint 5/6/7 and input endpoint 0/1/2/3 macros are easy to mix up.
- Repeated endpoint blocks are intentional. Endpoint 6 and 7 mirror output endpoint layouts; input endpoint 0-2 mirror each other. Mechanical edits should preserve those patterns unless checked against the register spec.
- Some fields intentionally share bit positions across related semantics, especially status and clear bits in interrupt/status registers. Duplicate shifts/masks should not be assumed to be accidental.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on 32-bit hardware semantics; consumers should avoid signedness surprises in wider C expressions.
- The macros do not encode read-only, write-only, write-one-to-clear, lock, polling, power-domain, or ordering requirements.

## Unresolved Cross-Chunk References

- Previous chunk needed for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR0` shift definitions and preceding endpoint 5 pin/speaker context.
- Previous and subsequent chunks are needed to understand the full file-level include guard and surrounding generated block ordering.
- Subsequent chunk needed for the rest of `AZF0INPUTENDPOINT3`, starting with `AZF0INPUTENDPOINT3_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES`.
- `dce_12_0_offset.h` is required to map these field definitions to indirect register indices and endpoint index/data addresses.
- Driver code outside this source range is required to determine which macros are active on DCE 12.0 hardware, how endpoint instances are selected, and which status bits require explicit clearing or polling.


### chunk_81365e24262c_0026 lines 62232-64636

# Chunk Research: chunk_81365e24262c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 62232-64636

## Scope

This chunk is a generated DCE 12.0 register shift/mask header slice. It contains only preprocessor constants and register-group comments; there are no C functions, types, storage declarations, or executable statements.

The visible API surface is 2055 `#define` constants that describe bit shifts and bit masks for AMD DCE/Azalia audio, HDMI/DP audio descriptor and sink-info blocks, Azalia CRC result blocks, and the start of legacy VGA sequencer/CRTC indexed registers. Each field is represented by a paired `__SHIFT` and `_MASK` macro under a generated register-name prefix.

## APIs And Data Defined

- Continues the `AZF0INPUTENDPOINT3` input endpoint area that began before this chunk. The visible endpoint 3 portion covers input pin capabilities, unsolicited-response controls, pin sense, widget input enable, multichannel enable/mute/channel-id fields for channels 0-7, HBR enable/capability, channel allocation, hot-plug/audio enable state, forced unsolicited response payloads, configuration default fields, LPIB snapshot/state registers, input activity/status, and audio infoframe fields.
- Defines complete repeated input endpoint blocks for `AZF0INPUTENDPOINT4`, `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` under address blocks `azf0inputendpoint4_inputendpointind` through `azf0inputendpoint7_inputendpointind`. These blocks expose converter capabilities, converter format, channel/stream identifiers, digital converter status/control, stream format and supported rate/bit-size parameters, then the same input pin capability/control/LPIB/infoframe surface as endpoint 3.
- Defines the `f2codecind` address block for `AZALIA_F2_CODEC_*` root/function/converter/pin and input-pin registers. This includes root vendor/device/revision/subordinate-node parameters; function power, subsystem, synchronization, reset, group type, supported size/rate, stream format, and power-state parameters; output converter format, stream/channel, digital converter, stripe, ramp-rate, GTC embedding, widget capabilities, supported sizes/rates, and stream formats; output pin controls for connection lists, widget control, unsolicited responses, pin sense, configuration defaults, speaker/channel allocation, downmix, audio descriptors, multichannel enables, lipsync, HBR, sink info indexing/data, channel-status overrides, association, digital output status, LPIB, coding type, format change, wireless-display identification, remote keepalive, pin capabilities, and connection-list length.
- Defines the `AZALIA_F2_CODEC_INPUT_*` side of `f2codecind`, including input converter format, stream/channel, digital converter, widget capabilities, supported sizes/rates and stream formats, input pin widget/unsolicited/pin-sense/configuration controls, channel allocation, per-channel multichannel enable/mute/channel-id controls, HBR, LPIB snapshot/LPIB/timer snapshot, input activity/status, infoframe fields, channel-status low/high dwords, and input pin capabilities.
- Defines `descriptorind` audio descriptor fields for `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes max channel count, supported frequency, supported bitrate, and audio format code fields.
- Defines `sinkinfoind` sink metadata fields: manufacturer ID, product ID, sink description length, port ID dwords, and byte-wide `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17`.
- Defines Azalia input and output CRC result blocks: `AZALIA_INPUT_CRC0_CHANNEL0-7`, `AZALIA_INPUT_CRC1_CHANNEL0-7`, `AZALIA_CRC0_CHANNEL0-7`, and `AZALIA_CRC1_CHANNEL0-7`. Each channel field is a full 32-bit CRC value.
- Defines the `vgaseqind` legacy VGA sequencer indexed register masks for `SEQ00` through `SEQ04`, covering sequencer reset bits, character clock/dot/shift modes, plane map enables, font-bank selection, 256K memory mode, odd/even mode, and chain mode.
- Begins the `vgacrtind` legacy VGA CRTC indexed register block and covers `CRT00` through `CRT17` within this chunk. The visible fields include horizontal/vertical total/display/blank/sync positions, skew bits, overflow bits for high vertical counters, row scan and byte pan, cursor start/end/disable/skew/location, display start, vertical interrupt control, pitch, underline/address-count modes, wrap/byte mode, and CRTC sync enable.

## Control Flow

There is no runtime control flow. The file is a declarative macro table used by later code to construct, mask, or decode register field values.

The only structural flow is the generated declaration order:

1. The chunk starts inside the endpoint 3 input-pin register family; its converter and earlier pin macros are in the previous chunk.
2. Endpoint 4 through endpoint 7 repeat the same generated converter and input-pin macro pattern.
3. The larger `f2codecind` block defines F2 codec root/function/converter/pin macro families.
4. Descriptor, sink-info, CRC, VGA sequencer, and VGA CRTC indexed blocks follow.
5. The chunk ends inside the VGA CRTC block at `CRT17`; later CRTC and graphics-controller indexed register macros continue in the next chunk.

Runtime code that consumes these macros usually follows a read-modify-write pattern outside this file: clear a field with `_MASK`, shift a value by `__SHIFT`, OR it into a register value, and write through the AMDGPU register accessors associated with the matching register-offset header.

## State And Data Effects

- This chunk has no mutable state and no direct side effects.
- The constants encode hardware-visible state layouts. Writing values based on these masks can affect Azalia/HD-audio converter operation, HDMI/DP audio channel mapping, unsolicited response generation, hot-plug audio state, LPIB snapshots, CRC capture/reporting, sink metadata reporting, and legacy VGA sequencer/CRTC behavior.
- Several fields represent status readback rather than ordinary configuration, such as input activity, pin sense presence/impedance, CRC channel values, LPIB/timer snapshots, digital output status, and format-change status.
- Some fields can trigger or gate behavior when written by consumers, including function reset, converter synchronization, unsolicited-response force bits, hot-plug audio enable, LPIB snapshot lock, format-change acknowledgement controls, and VGA reset/sync-control bits.
- Many macros are full-width `0xFFFFFFFFL` masks for data payloads such as LPIB, timer snapshots, CRC results, port IDs, and audio descriptor data. Consumers must treat those as complete register payloads rather than subfields.

## Dependencies

- This header depends on its generated include guard and the rest of `dce_12_0_sh_mask.h`; the visible range is not standalone because it starts in the middle of an address block and ends before the file finishes.
- The macros are paired with sibling generated register-offset headers for DCE 12.0. These shift/mask constants name fields, but the register addresses and access paths are defined elsewhere.
- Consumers are AMDGPU DRM display/audio code under `drivers/gpu/drm/amd`, especially code that programs DCE Azalia, HDMI/DP audio, sink audio descriptors, CRC diagnostics, and VGA indexed registers.
- Numeric encodings depend on the DCE 12.0 hardware register specification and generator output. The header itself provides no validation that masks match field widths or that repeated endpoint instances have identical layouts.
- The endpoint blocks depend conceptually on HD-audio codec verb/register semantics: converter format fields, stream/channel IDs, digital converter flags, pin widget capabilities, pin configuration defaults, HBR, channel allocation, LPIB, and unsolicited responses all mirror HD-audio/HDMI/DP audio concepts.

## Risks And Invariants

- Numeric stability is the primary invariant. Renaming, reordering, narrowing masks, changing suffixes, or normalizing repeated definitions would break source compatibility or program incorrect hardware fields.
- The chunk boundary at line 62232 starts in the middle of `AZF0INPUTENDPOINT3`; a merged report must combine this with the previous chunk to reconstruct the complete endpoint 3 converter/input-pin surface.
- The chunk boundary at line 64636 ends in the middle of `vgacrtind`; later CRTC registers and the following VGA graphics block are outside this slice.
- Endpoint 4-7 blocks are highly repetitive but are not aliases. Each endpoint has its own macro prefix, and consumers must use the macro family matching the endpoint/register address being accessed.
- Field names with similar concepts exist in different domains: for example `AZF0INPUTENDPOINT*_...INPUT_PIN_CONTROL_RESPONSE_HBR`, `AZALIA_F2_CODEC_PIN_CONTROL_HBR`, and `AZALIA_F2_CODEC_INPUT_PIN_CONTROL_HBR`. Their masks may look alike, but they belong to different register namespaces.
- Some masks use byte-sized VGA legacy fields (`0xFFL`) while most Azalia fields are 32-bit register subfields. Width assumptions must be taken from the macro, not inferred from the block name.
- Several control/status fields use high-bit masks such as `0x80000000L` for presence, validity, or enable state. Signed integer handling in consumers would be risky if values are not kept in unsigned register-sized types.
- Generated macro names include long, mechanically constructed prefixes. Manual edits or formatter-driven wrapping could accidentally change token spelling, which is the actual API exported by this header.

## Unresolved Cross-Chunk References

- The preceding endpoint 3 converter definitions and the first part of the endpoint 3 input pin parameter block are outside this range.
- The register offset definitions corresponding to these shift/mask macros are outside this file slice, so the exact MMIO/indexed access path for each register cannot be proven from this chunk alone.
- The runtime users that decide when to program endpoint 4-7, F2 codec controls, audio descriptors, sink info, CRC blocks, and VGA registers are not visible here.
- The hardware generator metadata and DCE 12.0 register specification that justify each mask and shift are not included in the chunk.
- The remainder of `vgacrtind`, subsequent VGA indexed blocks, and the file terminator are in later chunks.


### chunk_f24d1a022bac_0027 lines 64637-64798

# Chunk Research: chunk_f24d1a022bac_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`  
Line range: 64637-64798

## Scope Notes

This chunk is the final section of the generated AMD DCE 12.0 shift/mask header. It starts in the middle of the `CRT17` register field list, completes the remaining VGA CRTC indexed-register field masks, defines the VGA graphics-controller indexed-register fields under `vgagrphind`, defines the VGA attribute-controller indexed-register fields under `vgaattrind`, and then closes the file's include guard.

The chunk contains no executable code, functions, types, or runtime initialization. Its API surface is a set of preprocessor constants used by register-access code to extract, compose, or update bitfields in legacy VGA-compatible display registers.

## APIs And Register Field Constants

The exported interface is the macro namespace for DCE 12.0 VGA indexed register fields:

- CRTC tail fields: `CRT17__WRAP_A15TOA0_MASK`, `CRT17__BYTE_MODE_MASK`, `CRT17__CRTC_SYNC_EN_MASK`, `CRT18__LINE_CMP_{__SHIFT,MASK}`, `CRT1E__GRPH_DEC_RD1_{__SHIFT,MASK}`, `CRT1F__GRPH_DEC_RD0_{__SHIFT,MASK}`, and `CRT22__GRPH_LATCH_DATA_{__SHIFT,MASK}`.
- VGA graphics-controller indexed registers in address block `vgagrphind`:
  - `GRA00` set/reset bits 0-3.
  - `GRA01` set/reset enable bits 0-3.
  - `GRA02` color compare nibble.
  - `GRA03` rotate count and function-select bits.
  - `GRA04` read-map select bits.
  - `GRA05` write mode, read mode, CGA odd/even, odd/even shift, and packed graphics controls.
  - `GRA06` graphics/text mode, odd/even mode, and address-select fields.
  - `GRA07` color-don't-care bits 0-3.
  - `GRA08` bit mask byte.
- VGA attribute-controller indexed registers in address block `vgaattrind`:
  - `ATTR00` through `ATTR0F` palette-entry fields, each exposing `ATTR_PAL` at shift 0 with mask `0x3F`.
  - `ATTR10` mode-control bits for graphics mode, monochrome emulation, line graphics, blink, pan-top-only, pixel-clock divide-by-two, and color-select enable.
  - `ATTR11` overscan color byte.
  - `ATTR12` color-plane enable and video-status mux fields.
  - `ATTR13` pixel panning nibble.
  - `ATTR14` color-select low/high fields.

All field macros follow the local generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The corresponding indexed register numbers are not defined in this chunk; for example, `ixCRT17`, `ixGRA00`, and `ixATTR10` are in `dce_12_0_offset.h`.

## Control Flow

There is no runtime control flow. The only preprocessor control-flow action visible here is the closing `#endif` for `_dce_12_0_SH_MASK_HEADER`, whose opening guard is at the top of the file.

At compile time, users include this header and combine the constants with register read/modify/write helper macros or inline expressions. A typical dependency pattern is:

1. Select the indexed register address from the paired offset header, such as an `ixCRT*`, `ixGRA*`, or `ixATTR*` constant.
2. Read or prepare an 8-bit VGA indexed-register value through the relevant AMDGPU/DC register-access abstraction.
3. Use this chunk's mask and shift macros to isolate or encode a field.
4. Write the modified value back through the same indexed-register path.

## State And Data Model

The state represented by this chunk is hardware state, not C object state. Each macro describes the position and width of a field inside an indexed VGA register byte:

- Most masks are single-bit flags (`0x01L`, `0x02L`, `0x04L`, etc.).
- Some fields are packed nibbles or multi-bit controls, such as `GRA03__GRPH_ROTATE_MASK` (`0x07L`), `GRA03__GRPH_FN_SEL_MASK` (`0x18L`), `GRA06__GRPH_ADRSEL_MASK` (`0x0CL`), `ATTR12__ATTR_VSMUX_MASK` (`0x30L`), and `ATTR14__ATTR_CSEL2_MASK` (`0x0CL`).
- Several full-byte fields use `0xFFL`, including `CRT18__LINE_CMP_MASK`, `CRT1F__GRPH_DEC_RD0_MASK`, `CRT22__GRPH_LATCH_DATA_MASK`, `GRA08__GRPH_BMSK_MASK`, and `ATTR11__ATTR_OVSC_MASK`.
- The palette entries `ATTR00` through `ATTR0F` expose only six low bits via `0x3FL`.

Because these are macros, no memory is allocated and no state is mutated by the header itself. State changes occur only in external code that consumes these constants during hardware register accesses.

## Dependencies

This chunk depends structurally on the rest of `dce_12_0_sh_mask.h` for the header guard and for preceding DCE 12.0 register field definitions. It also depends on the paired DCE 12.0 register offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`, where the indexed register selector values such as `ixCRT17`, `ixGRA00`, and `ixATTR10` are defined.

Searches in `sources/linux/drivers/gpu/drm/amd` show direct includes of `dce/dce_12_0_sh_mask.h` from DCE 12.0 AMDGPU/DC implementation files, including `amdgpu/gmc_v9_0.c`, DCE 12.0 timing-generator code, GPIO factory/translation code, IRQ service code, HW sequencer code, and resource code. A targeted search outside generated `*_sh_mask.h` headers did not find direct references to the exact `CRT17__`, `GRAxx__`, or `ATTRxx__` macro names from this chunk, so any use may be indirect, conditional, absent in this source snapshot, or limited to generated/register-table contexts not matched by the exact-name search.

The field values are duplicated across related AMD display-generation headers, including DCE and DCN shift/mask files. That duplication suggests these are legacy VGA-compatible bit definitions carried across display ASIC generations.

## Risks And Edge Cases

- The requested range begins after the `CRT17` shift definitions and several `CRT17` masks. A reader of only this chunk sees the final three `CRT17` masks but not the full `CRT17` field group; the immediately preceding lines are needed for the complete register definition.
- The macros encode 8-bit indexed VGA registers, but the constants are written as C long literals with an `L` suffix. Callers must still preserve register-access width and avoid treating the field mask as implying a 32-bit hardware register.
- `ATTR00` through `ATTR0F` intentionally expose only six palette bits. Code that assumes full-byte palette fields would incorrectly preserve or modify reserved/high attribute bits.
- Multi-bit masks require correct shift/mask pairing. For example, `GRA03__GRPH_FN_SEL_MASK` is `0x18L` with shift 3, while `ATTR12__ATTR_VSMUX_MASK` is `0x30L` with shift 4; using a mask without shifting normalized values would produce wrong field encodings.
- The chunk ends the entire header. Any generated update that appends definitions after this point would have to move the final `#endif`; otherwise new definitions would fall outside the include guard or be omitted.
- Since these are generated hardware constants, hand edits carry a high regression risk. Changing any value can silently corrupt low-level display/VGA state programming.

## Unresolved Cross-Chunk References

- The start of the `CRT17` field group is before line 64637, including shifts for `WRAP_A15TOA0`, `BYTE_MODE`, and `CRTC_SYNC_EN`, plus masks for earlier `CRT17` fields.
- The definitions for earlier CRTC indexed registers (`CRT00` through `CRT16`) are before this chunk and are needed to understand the full `vgacrtcind` address block.
- The include guard opening, copyright/license block, and the large set of DCE display-controller register masks are before this chunk.
- Paired register offset constants such as `ixCRT18`, `ixGRA05`, and `ixATTR14` are outside this file in `dce_12_0_offset.h`.
- Actual register access helpers, locking rules, indexed-port sequencing, and read/modify/write behavior are defined in AMDGPU/DC source outside this generated shift/mask header.

