# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5d4c664d6fc7_0001: lines 1-4132
- chunk_f89d44d430e5_0002: lines 4133-7722
- chunk_344cd17c4c82_0003: lines 7723-11771
- chunk_3d14c5a759ee_0004: lines 11772-15239
- chunk_311fd1e27427_0005: lines 15240-17567

## Synthesized Findings

### chunk_5d4c664d6fc7_0001 lines 1-4132

# Chunk Research: chunk_5d4c664d6fc7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`  
Line range: 1-4132

## Scope

This chunk covers the beginning of the generated AMD DCE 11.0 register shift/mask header. It starts with the license and include guard, then defines C preprocessor constants for register bit fields from display-controller power gating through GPIO power-sequence output bits.

The file is not executable C logic. Its public surface is a large set of `#define` constants named in the pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

The paired constants let driver code pack and unpack hardware register fields with normal bitwise operations, for example `(value & FIELD_MASK) >> FIELD__SHIFT` when reading or `(field << FIELD__SHIFT) & FIELD_MASK` when writing.

## APIs and Consumers

This chunk exports register-field constants for AMD display code that includes `dce/dce_11_0_sh_mask.h`. Visible repository consumers include DCE 11.0 display, GPIO, IRQ, timing generator, compressor, memory input, OPP, AUX, link encoder, audio, clock manager, resource, and Polaris BACO code.

Major API families visible in this line range:

- Include guard: `DCE_11_0_SH_MASK_H`.
- Display pipe/DCFE power gating: `PIPE0_PG_*`, `PIPE1_PG_*`, `PIPE2_PG_*`, `DCFEV0_PG_*`, `DCPG_INTERRUPT_*`, `DC_PGFSM_*`, `DC_PGCNTL_*`.
- Backlight and adaptive backlight management: `BL1_PWM_*`, `DC_ABM1_*`, `ABM_TEST_DEBUG_*`.
- CRTC timing and synchronization: `CRTC_H_*`, `CRTC_V_*`, trigger, flow-control, stereo, status, snapshot, interrupt, update-lock, test-pattern, CRC, static-screen, 3D-structure, and GSL registers.
- Analog DAC and performance monitor fields: `DAC_*`, `PERFCOUNTER_*`, `PERFMON_*`.
- DCCG/display clocking: `REFCLK_*`, `DPREFCLK_*`, `DCCG_*`, pixel-rate controls for CRTC0-5, DP DTO phase/modulo registers, soft reset, symbol-clock enables, audio DTO fields, PLL reserved words, and debug/test clock fields.
- Display memory interface and virtualization: `DMIF_*`, `PIPE*_ARBITRATION_CONTROL3`, `PIPE*_MAX_REQUESTS`, `DVMM_*`, `LOW_POWER_TILING_CONTROL`, `MCIF_*`, `RBBMIF_*`.
- DCI power, reset, and debug controls: `DCI_MEM_PWR_*`, `DCI_CLK_*`, `DCI_SOFT_RESET`, `DCI_MISC`, `DCI_DEBUG_CONFIG`, `PIPE*_DMIF_BUFFER_CONTROL`.
- Digital I/O and PHY setup: `DC_GENERICA/B`, `DC_PAD_EXTERN_SIG`, `DC_REF_CLK_CNTL`, `UNIPHY[A-G]*`, `UNIPHYLPA/B*`, `UNIPHY_IMPCAL_*`, `AUXP_IMPCAL`, `AUXN_IMPCAL`, `DCIO_IMPCAL_*`, `DC_PINSTRAPS`, `DC_DVODATA_CONFIG`.
- Panel power/backlight sequencing and DCIO synchronization/debug: `LVTMA_PWRSEQ_*`, `BL_PWM_*`, `DCIO_GSL_*`, `DC_GPU_TIMER_*`, `DCIO_CLOCK_CNTL`, `DCIO_DEBUG*`, `DCIO_SOFT_RESET`, `DCIO_DPHY_SEL`.
- GPIO register fields: `DC_GPIO_GENERIC_*`, `DC_GPIO_DVODATA_*`, `DC_GPIO_DDC1` through `DC_GPIO_DDC6`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_SYNCA_*`, `DC_GPIO_GENLK_*`, `DC_GPIO_HPD_*`, and the beginning of `DC_GPIO_PWRSEQ_*`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is in consumers that include the header and use the constants to construct register read/modify/write sequences.

Typical consumer flow implied by these definitions:

- Select a register address from a companion `*_offset.h` or register-address header.
- Use `*_MASK` to isolate a field or clear the field before update.
- Use `*__SHIFT` to align logical values into or out of the register bit position.
- Write the resulting 32-bit value through AMD display register helpers.
- Poll status fields such as `*_POWER_STATUS`, `*_UPDATE_PENDING`, `*_INT_STATUS`, `*_PWR_STATE`, `*_FIFO_ERROR`, `*_FAULT_STATUS`, or GPIO `*_Y` input/readback fields.

Register naming also implies state-machine sequences in consumers: power-gate config/enable/status, interrupt mask/clear/status, CRTC update lock and double-buffer pending checks, backlight/panel power sequencing, memory power force/disable/status, soft reset asserts/deasserts, clock gate controls, HPD/DDC GPIO muxing, and PHY impedance calibration.

## State Encoded

The chunk encodes hardware state layout, not software variables. Important state surfaces include:

- Power state: pipe/DCFE power-force, power-gate, desired/requested power state, PGFSM status, DCI memory power force/disable/mode/status, DVMM PTE memory power state, DCCG/DCI soft-reset bits.
- Interrupt state: DCPG power up/down, CRTC vertical/update/snapshot/trigger/GSL/static-screen, DAC autodetect, perfmon/perfcounter, SMU/DC events, and GPIO-related HPD state.
- Timing state: horizontal/vertical totals, blanking, sync start/end/polarity, V total min/max control, frame/line counters, stereo/3D flags, snapshot positions, CRC windows, and test-pattern configuration.
- Display quality/backlight state: ABM histogram/luma/ACE coefficients and thresholds, BL PWM duty/period/update-lock fields, LVTMA power-sequence delays and pin states.
- Clocking state: reference/display/symbol clock gate disables, pixel-rate source and DTO enables for CRTC0-5, audio DTO source/phase/module, microsecond/millisecond dividers, DCCG performance counters.
- Memory-interface state: DMIF address config, arbitration, VMID assignment, request limits, underflow/status, DVMM fault/PTE controls, MCIF translation/cache/write-combine controls, RBBMIF timeout and client masks.
- PHY/link/GPIO state: UNIPHY link control and channel crossbar fields, impedance calibration controls/status, AUX calibration, pinstraps, DVO data mapping, generic/DDC/HPD/genlock/power-sequence GPIO mask/A/EN/Y fields.

Most fields fit in 32-bit register values. Full-register fields use `0xffffffff`; packed fields commonly use 1-bit flags, 2-4 bit selectors, 8/10/12/14/16-bit counters, or high-bit lock/status flags.

## Dependencies

This header depends on the generated DCE 11.0 register map being consistent across the corresponding address headers and driver code:

- Companion register address/offset headers identify the actual MMIO register addresses. This file only supplies field masks and shifts.
- Consumer code depends on the exact macro naming convention. A field name typo or changed suffix breaks compile-time references.
- Register helper macros/functions in AMD display and power-management code depend on masks being contiguous and shifts matching the least-significant set bit.
- The constants are tied to DCE 11.0 ASIC hardware. Reusing them for other DCE/DCN generations is only safe when the register layout is documented as compatible.
- The file-level include guard prevents double inclusion but does not protect against conflicting macro names from other ASIC-generation headers included in the same translation unit.

## Risks and Edge Cases

- This is generated hardware contract data. A wrong mask or shift can compile cleanly while programming the wrong hardware bits, causing display bring-up failures, missed interrupts, power-gating hangs, clock misconfiguration, memory-interface faults, or broken GPIO/DDC/HPD behavior.
- Many fields are write-one-to-clear, lock, pending, force, status, or reset bits by convention in their names. The header does not encode access type, reset value, side effects, or ordering constraints; consumers must get those from hardware docs or existing driver sequencing.
- Several macro names contain doubled semantic suffixes such as `*_MASK_MASK` when the register field itself is named `*_MASK`. Consumers must use the full generated name exactly.
- Repeated pipe/link families are easy to mix up: CRTC0-5, DP_DTO0-5, PIPE0-7, UNIPHY A-G, low-power UNIPHY LPA/LPB, DDC1-6, and HPD1-6 fields have similar layouts but not always identical bit positions.
- Full-register `0xffffffff` masks require unsigned 32-bit handling in consumers. Sign extension or narrower integer types would corrupt comparisons and shifts.
- The chunk includes many reserved/debug registers and test debug index/data windows. These may be hardware-private or unsafe outside diagnostic paths.
- The line range ends in the middle of a logical register definition. `DC_GPIO_PWRSEQ_Y` has only `BLON`, `DIGON`, and `ENA_BL` fields visible in this chunk; `VSYNC_IN` and `HSYNC_IN` follow immediately after the chunk boundary.

## Unresolved Cross-Chunk References

- `DC_GPIO_PWRSEQ_Y` continues after line 4132 with `DC_GPIO_VSYNC_IN` and `DC_GPIO_HSYNC_IN` fields at lines 4133-4136.
- `DC_GPIO_PAD_STRENGTH_*` begins after this chunk, so GPIO electrical drive-strength definitions are not covered here.
- Later portions of this same header contain additional DCE 11.0 register field families not visible in this chunk, likely including more DCIO, encoder, AUX, audio, HDMI/DP, and related display blocks.
- This chunk cannot validate whether every `_MASK` has a corresponding `__SHIFT` later in the full file; the visible chunk itself uses the expected paired pattern except where the line boundary cuts a register family.
- The actual register offsets, access modes, reset values, and sequencing requirements are outside this chunk and must be resolved from companion generated headers, hardware docs, and the driver source that includes this file.


### chunk_f89d44d430e5_0002 lines 4133-7722

# Chunk Research: chunk_f89d44d430e5_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 4133-7722

## Scope And Role

This chunk is a generated register bitfield mask/shift section for AMD DCE 11.0 display hardware. It contains 3,590 preprocessor definitions arranged as 1,795 `_MASK` and `__SHIFT` pairs. The definitions name bit positions inside memory-mapped display controller registers; this file does not define register addresses, functions, structs, enums, or executable logic.

The slice starts inside the `DC_GPIO_PWRSEQ_Y` register definition, then covers GPIO pad controls, AUX/I2C pad controls, large reserved macro-control windows, graphics plane and cursor fields, color/gamma/LUT fields, digital encoder/HDMI/audio packet fields, TMDS fields, and a large DMCU interrupt/performance-monitor area. It ends inside `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3`.

## APIs And Entry Points

The only API surface in this chunk is the C preprocessor macro namespace exported by the header:

- Each field provides a `<REGISTER>__<FIELD>_MASK` macro and a matching `<REGISTER>__<FIELD>__SHIFT` macro.
- Consumers combine these with register address definitions from companion ASIC register headers and driver helpers that pack, mask, shift, read, and write MMIO register fields.
- Visible register families include `DC_GPIO_*`, `PHY_AUX_CNTL`, `DVO_*`, `DAC_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`, `GRPH_*`, `INPUT_*`, `OUTPUT_*`, `COMM_MATRIX*`, `DC_LUT_*`, `REGAMMA_*`, `DIG_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, and `DMCU_*`.

There are no callable entry points. Inclusion of the header makes the macros available to AMDGPU display code compiled for DCE 11.0.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor performs simple textual substitution when other C files reference these macros.

The apparent organization is declarative and sequential:

- Lines 4133-4218 finish GPIO power-sequence output fields and define pad strength, AUX, and I2C pad masks.
- Lines 4219-5186 cover DVO controls and many full-width reserved macro-control registers for DAC, UNIPHY, DCRX PHY, and DPHY blocks.
- Lines 5187-5932 define DCP/graphics-plane, surface address, update, flip, CSC, gamma, gamut, dither, cursor, LUT, CRC, virtual-memory, and underflow fields.
- Lines 5933-6638 define DIG, HDMI, AFMT, audio infoframe, generic packet, ACR, TMDS, and digital encoder debug/test fields.
- Lines 6639-7722 define DMCU control/status, firmware address/checksum fields, RAM access, event triggers, microcontroller interrupts, host/uC interrupt masks, scratch/communication registers, and DMCU performance-monitor interrupt status/uC-enable masks.

## State And Invariants

The state represented here is hardware register state, not software-owned mutable state:

- GPIO and pad state includes power-sequence input bits, drive-strength fields, AUX/DDC pad wake/pull-down/enable controls, I2C SCL/SDA masks, output enables, and sampled line values.
- Reserved macro-control ranges are exposed as full 32-bit fields with mask `0xffffffff` and shift `0x0`, preserving raw access to undocumented or reserved register slots.
- Graphics-plane state covers enable, format/depth, tiling, swap, surface addresses and high dword addresses, pitch, viewport start/end, update locks/pending bits, flip control, request limits, XDMA recovery/underflow state, and stereo sync.
- Color pipeline state covers input/output CSC matrices, common transform matrices, denormalization, rounding, clamps, color key ranges, degamma/gamut remap controls, spatial dithering, LUT read/write/autofill controls, CRC masks/results, and regamma regions.
- Cursor state covers mode, expansion, address, size, position, hot spot, color registers, update pending/taken bits, request filtering, and stereo cursor controls.
- Digital output state covers DIG frontend/backend control, CRC and test patterns, FIFO status, display-clock switch status, HDMI packet controls, audio/AFMT infoframes, generic packet payloads, ACR timing/status, IEC 60958 channel-status fields, TMDS control symbols, DC balancer, lane enable, and debug registers.
- DMCU state covers microcontroller reset/enable/security/interrupt behavior, firmware address ranges/checksum fields, ERAM/IRAM access, event triggers, internal interrupt status, spread-spectrum interrupt state, host/uC interrupt masks, communication mailbox registers, test debug access, and performance-monitor interrupt status/routing.

Important macro invariants visible in this range:

- Every field has a mask/shift pair, and the counts are balanced in this chunk.
- Single-bit fields use masks such as `0x1`, `0x2`, or higher single-bit values with matching shift values.
- Packed repeated fields, especially performance-monitor counters, map sequential counter numbers to sequential bit positions.
- Several interrupt status registers define both `_INT_OCCURRED` and `_INT_CLEAR` names with identical masks and shifts, reflecting read-vs-write semantics on the same bit position.
- Full-register raw fields consistently use mask `0xffffffff` and shift `0x0`.

## Dependencies

This chunk depends on context outside the visible lines for meaning and safe use:

- The file-level include guard and license header are before the chunk.
- Register address macros are not in this chunk; these `_SH_MASK` macros must be paired with address definitions, normally from the matching DCE 11.0 register definition headers.
- AMDGPU/DCE code must know each register's access type and side effects. The mask names alone do not encode whether a bit is read-only, write-one-to-clear, latched, volatile, or reserved.
- The generated naming convention is a dependency: driver register helper macros typically construct field operations from `<REGISTER>`, `<FIELD>_MASK`, and `<FIELD>__SHIFT` names.
- Hardware documentation supplies semantic details for values wider than one bit, such as pixel formats, surface modes, color matrix coefficient formats, HDMI/AFMT packet options, TMDS encodings, and DMCU interrupt routing.

## Risks And Edge Cases

- Because this is hardware-facing generated data, a wrong numeric mask or shift can silently program the wrong bitfield and cause display bring-up, audio, link-training, interrupt, or power-management failures.
- The chunk includes many reserved or full-width raw fields. Writing those values without ASIC-specific guidance can alter undocumented hardware state.
- Interrupt fields with shared `_INT_OCCURRED` and `_INT_CLEAR` bit positions are risky for generic read-modify-write code; clearing may require writing a bit that also reads as status.
- DMCU interrupt and performance-monitor masks are dense and repetitive. Copy/paste or generator errors are difficult to detect by inspection, especially across repeated DCI, DCO, DCCG, DCFE, HUBP, WB, and DCRX counter groups.
- The source range starts and ends in the middle of logical register groups, so local completeness checks should not assume `DC_GPIO_PWRSEQ_Y` or `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` are fully represented here.
- The header does not encode register ordering, reset values, access width, locking requirements, power-domain requirements, or sequencing constraints.

## Unresolved Cross-Chunk References

- Lines immediately before 4133 define earlier `DC_GPIO_PWRSEQ_Y` fields and related `DC_GPIO_PWRSEQ_EN` macros; this chunk only contains the `VSYNC_IN` and `HSYNC_IN` tail for that register.
- Lines after 7722 continue `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` with `DCFE5` performance-monitor counter routing and likely additional off/remaining interrupt-enable fields.
- The companion address header defining the actual MMIO offsets for these register names is outside this source range.
- Consumer code that uses these masks and shifts is outside this file, so this chunk alone cannot identify which fields are actively used by the driver versus generated but unused.
- Hardware semantics for reserved registers and multi-bit encoded values are not visible in this generated mask header.


### chunk_344cd17c4c82_0003 lines 7723-11771

# Chunk Research: chunk_344cd17c4c82_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 7723-11771

## Scope

This chunk is a generated register field mask/shift table for AMD DCE 11.0 display hardware. It contains only C preprocessor `#define` constants, with the naming pattern:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

There are no callable functions, structs, enums, or executable control-flow constructs in this range. The effective API is the macro surface consumed by register read/modify/write helpers elsewhere in the AMDGPU DRM driver.

## Register Areas Covered

The chunk starts in the middle of DMCU perfmon interrupt routing and ends inside UNIPHY power-control fields:

- Lines 7723-8246: DMCU performance monitor and DPRX interrupt routing fields. These include `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` through `MASK5`, `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5`, and `DMCU_DPRX_INTERRUPT_STATUS1`/enable/XIRQ select fields. The fields cover DCFE3-5, WB, DCRX, DCFEV, DCI/DCO/DCCG perf counters, DisplayPort receiver stream events, DPHY error thresholds, AUX/I2C/CPU interrupts, and timeout interrupts.
- Lines 8247-8568: DisplayPort link, video, DPHY, MSA, secondary-data, MST/MSE, and DP debug fields. Notable registers include `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, `DP_DPHY_*`, `DP_SEC_*`, and `DP_MSE_*`.
- Lines 8569-8922: AUX channel control/status/debug fields. This covers AUX arbitration, software and link-service status, DPHY RX/TX tuning/status, GTC sync control/status/data, and DP AUX debug readbacks.
- Lines 8923-8990: DVO output fields, including enable/source selection, output mode, clock/data control, CRC, FIFO error status, and debug selectors.
- Lines 8991-9156: Frame buffer compression fields under `FBC_*`, including enable/control, idle masks, compression mode, debug, indirect LUT slots, CSM offsets, client region mask, CSR debug data, misc controls, and status.
- Lines 9157-9300: Formatter fields under `FMT_*`, including component clamps, dynamic expansion, bit depth and dithering, temporal dither seeds/patterns, CRC signatures, and debug controls.
- Lines 9301-9484: Line buffer and multi-view pipeline support under `LB_*`, `MVP_*`, and `DC_MVP_LB_CONTROL`. These fields describe data format, memory control/status, vline/vblank interrupt/status bits, keyer colors, buffer urgency/status, AFR flip FIFO/line controls, MVP CRC/debug/status, and LB update coupling.
- Lines 9485-9644: Video line-buffer variant fields under `LBV_*`, including luma/chroma counters and otherwise similar memory, vline/vblank, keyer, buffer, and debug fields.
- Lines 9645-9868: MVP control/debug fields, including super-AA/AFR controls, FIFO status, slave/inband status, black keyer, CRC, receive counters, and many numbered debug registers.
- Lines 9869-10170: Scalar fields under `SCL_*`, `VIEWPORT_*`, `EXT_OVERSCAN_*`, and `SCLV_*`. These define coefficient RAM access, mode/tap/control fields, filter ratios and initial phases, update controls, viewport dimensions, overscan, mode-change detection, and video/chroma scalar variants.
- Lines 10171-10568: Color-management fields. This includes update locking, input/output CSC matrix coefficients, prescale, denorm clamp ranges, gamma correction LUT and region controls, FIFO error flags, input gamma LUT controls, black/white offsets, and color-management debug selectors.
- Lines 10569-10802: Underlay graphics plane fields under `UNP_*`, covering plane enable/control, luma/chroma surface addresses, pitch, offsets, extents, update control, outstanding request limits, in-use addresses, DVMM PTE controls, interrupt status/control, stereo flip, CRC, rotation, line-buffer gaps, and debug.
- Lines 10803-11364: Legacy VGA register field masks and shifts. This includes VGA generic, DAC, sequencer, CRT controller, graphics controller, attribute controller, render/source/reset/mode/surface/memory/HDP/cache/status/interrupt/main/test/debug controls, and per-display `D1VGA_CONTROL` through `D6VGA_CONTROL`.
- Lines 11365-11771: DAC PHY, display PLL/PPLL, and UNIPHY fields. This covers `BPHYC_*`, `PLL_*`, `VGA25/28/41_PPLL_*`, `DISPPLL_BG_CNTL`, `PPLL_*`, `UNIPHY_TX_CONTROL1` through `UNIPHY_TX_CONTROL4`, and the first part of `UNIPHY_POWER_CONTROL`.

## APIs And Consumers

The exported API is compile-time constants for MMIO bitfield manipulation. Typical consumers combine a register value with a `_MASK` to isolate or clear a field, and use the matching `__SHIFT` to encode or decode field values. The header does not provide helpers itself, so correctness depends on external driver macros and functions that pair these constants with register offsets from sibling generated headers.

Field pairs are mostly one-to-one. A consumer should treat each `_MASK` and `__SHIFT` as an inseparable pair scoped to its register. Reusing a field value across similarly named blocks can be unsafe unless the mask and shift match exactly, because the chunk mixes one-bit enables/status flags, multi-bit selectors, full-width data registers, and overlapping status/clear aliases.

## Control Flow

There is no local runtime control flow. Hardware-facing control flow is implied by the register semantics:

- Interrupt routing and status fields are intended for sequences that read occurrence bits, write clear bits, enable delivery to the DMCU microcontroller, and choose XIRQ routing.
- DP link and stream fields participate in link training, stream enable/disable deferral, M/N timing, DPHY training patterns, CRC collection, secondary packet programming, and MST/MSE bandwidth programming.
- AUX fields support request arbitration, command execution, status polling, interrupt acknowledgement, GTC synchronization, and debug readback.
- FBC, FMT, LB/LBV, MVP, SCL/SCLV, color, and UNP fields are normally programmed as part of atomic display pipeline updates, often behind update-lock or double-buffer mechanisms defined here.
- VGA and PLL/UNIPHY fields are low-level mode-setting state, where sequencing with reset, power, lock, calibration, and update-pending bits is handled by external code.

## State

This chunk defines hardware-visible state rather than software state. Important state categories include:

- Interrupt state: occurred, clear, enable, mask, ack, and XIRQ select fields for DMCU, DPRX, DP, AUX, line buffer, VGA, and underlay graphics events.
- Link/stream state: DP training complete/status, pixel format, lane count, VBID/MSA values, DPHY scrambler/training/CRC controls, secondary packet timing, and MSE allocation tables.
- Buffer/compression state: FBC mode/LUT/misc/status, line buffer memory and urgency state, FIFO error/status fields, and underlay outstanding request limits.
- Pipeline geometry and filtering state: scalar ratios, taps, coefficient RAM indexes/data, viewport starts/sizes, overscan, vline/vblank counters, and chroma-specific SCLV/LBV state.
- Color state: CSC matrix values, prescale values, denorm clamp ranges, gamma correction regions, LUT read/write indices, and input gamma/black-white offsets.
- Legacy and clocking state: VGA indexed register state, per-display VGA routing enables, PLL divisors, spread spectrum, lock/update/debug state, VGA PPLL controls, and UNIPHY transmitter/power controls.

## Dependencies

This header depends on the generated register-offset header for matching register names and on AMDGPU/DCE register access helpers for actual reads and writes. It also depends on the hardware specification preserving the encoded bit positions; there is no runtime validation in this file.

Cross-file consumers are expected in display manager, DCE, DC, BIOS/parser, IRQ, link, AUX/DDC, FBC, color, cursor/plane, and clock programming code under the AMDGPU DRM tree. The macro names suggest coupling to DisplayPort (`DP_*`, `AUX_*`), DMCU firmware interrupt handling (`DMCU_*`), display pipeline programming (`FMT_*`, `LB*`, `SCL*`, `COL_MAN_*`, `UNP_*`), legacy VGA (`VGA_*`, `CRT*`, `GRA*`, `ATTR*`), and PHY/PLL code (`PLL_*`, `PPLL_*`, `UNIPHY_*`).

## Risks

- Because this is generated hardware metadata, a wrong mask or shift silently corrupts MMIO programming. There are no local type checks or range checks.
- Several registers expose status and write-one-to-clear aliases on the same bit positions, especially `DMCU_DPRX_INTERRUPT_STATUS1`. Consumers must distinguish read status from write clear behavior even though the mask values are identical.
- The chunk begins mid-register group at `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3`; fields for earlier DCFE instances are in the previous chunk. A merged analysis must not infer that DCFE0-4 enable definitions are absent from the file.
- The chunk ends before completing the `UNIPHY_POWER_CONTROL` family; later UNIPHY PLL, spread-spectrum, or power bits continue in the next chunk.
- Many similarly named blocks differ only by suffix (`LB`/`LBV`, `SCL`/`SCLV`, luma/chroma `_L`/`_C`, `VGA25/28/41`). Mechanical substitutions can target the wrong pipe, plane, channel, or PLL.
- Full-width masks such as data/debug/LUT registers (`0xffffffff`) require callers to avoid shifting beyond width and to preserve write semantics expected by indexed register access.

## Unresolved Cross-Chunk References

- Lines before 7723 contain the earlier part of `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK3` and prior perfmon enable masks, including related DCFE0-4 fields.
- Lines after 11771 continue `UNIPHY_POWER_CONTROL` and likely the rest of the UNIPHY/PHY register field set.
- Register address definitions are not in this chunk; the corresponding `dce_11_0_d.h` or related generated headers are needed to map these field macros to MMIO offsets.
- The actual semantic interpretation of enumerated field values, legal ranges, reset values, and programming order is not encoded here and must come from hardware documentation or consumer code.


### chunk_3d14c5a759ee_0004 lines 11772-15239

# Chunk Research: chunk_3d14c5a759ee_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 11772-15239

## Overview

This chunk is a generated AMD DCE 11.0 register bitfield header segment. It contains only C preprocessor `#define` constants for register-field masks and field shifts. No functions, types, inline helpers, includes, comments, conditionals, or executable statements are defined in this range.

The visible range covers 539 register macro groups. It begins in the middle of `UNIPHY_POWER_CONTROL`, continues through UNIPHY PLL/test/calibration, DPG/DPGV display pipe arbitration and watermark controls, a large Azalia/HD-audio register block, blender/writeback/conversion/DCFE/HPD/scratch registers, and ends in the middle of the display interrupt status continuation chain at `DISP_INTERRUPT_STATUS_CONTINUE3`.

## APIs

The only API surface is macro names consumed by AMDGPU display code and other generated register-access helpers:

- Every normal field exposes a `<REGISTER>__<FIELD>_MASK` constant and a matching `<REGISTER>__<FIELD>__SHIFT` constant.
- Full-width or pass-through fields use masks such as `0xffffffff` with shift `0x0`, for example DCO scratch registers and several debug/data registers.
- Register groups are encoded in macro names; this chunk does not provide register addresses. Address macros are expected from companion generated headers such as offset/header files for the same ASIC family.
- Some field names intentionally include `MASK` as part of the hardware field name, yielding identifiers like `DPG_WATERMARK_MASK_CONTROL__URGENCY_WATERMARK_MASK_MASK`.
- Macros are integer constants suitable for bit extraction and update patterns such as `(value & FIELD_MASK) >> FIELD__SHIFT` or `(field << FIELD__SHIFT) & FIELD_MASK`.

Major visible API families:

- `UNIPHY_*`: PLL divider/control/spread-spectrum, data synchronization, BIST/test output, TMDP impedance/resistance calibration, test-pattern generator, and debug fields.
- `DPG_*` and `DPGV0_*`/`DPGV1_*`: display pipe arbitration, urgency, DPM, stutter, NB pstate, repeater, debug, and test-index/data fields.
- `AZROOT_*`, `AZENDPOINT_*`, `AZALIA_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, `OUTPUT_STREAM_DESCRIPTOR_*`: HD-audio/Azalia controller, codec, command ring, response ring, stream descriptor, CRC, DMA, payload, and interrupt bitfields.
- `AZALIA_F0_*` and `AZALIA_F2_*`: codec converter, pin, input converter, input pin, multichannel, channel status, HBR, lipsync, sink information, hotplug, and LPIB snapshot fields.
- `BLND_*`, `WB_*`, `CNV_*`: blender, writeback, conversion window, CSC matrix/clamp/CRC, debug, soft reset, and input-select fields.
- `DCFE_*` and `DCFEV_*`: frontend clock gating, soft reset, debug selection, memory power control/status, and video frontend/DMIFV memory power fields.
- `DC_HPD_*`, `DCO_SCRATCH*`, `DCE_VCE_CONTROL`, `DISP_INTERRUPT_STATUS*`: hotplug-detect status/control/timing, scratch registers, VCE pipe selection, and global display interrupt status bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor processes the visible lines linearly as macro definitions.

The only control-like behavior is implicit in how downstream register code uses these constants:

- Enable/ack/status fields, such as `DC_HPD_INT_CONTROL__DC_HPD_INT_ACK`, `BLND_UNDERFLOW_INTERRUPT__BLND_UNDERFLOW_INT_ACK`, `INTERRUPT_CONTROL`, and `INTERRUPT_STATUS`, are likely written or read by interrupt handlers.
- Clock, reset, and power fields, such as `DCFE_CLOCK_CONTROL`, `DCFE_SOFT_RESET`, `DCFE_MEM_PWR_CTRL`, `AZALIA_MEM_PWR_CTRL`, and `WB_EC_CONFIG`, are likely used in hardware bring-up, power management, or suspend/resume paths.
- Status chains use continuation bits: `DISP_INTERRUPT_STATUS` points to `DISP_INTERRUPT_STATUS_CONTINUE`, which points onward through `CONTINUE2`, `CONTINUE3`, and later continuation registers. This is represented only by bit macros, not by code in this chunk.

## State

The chunk contributes static compile-time state describing the layout of DCE 11.0 hardware registers. Each macro pair defines the bit position and bit mask for a hardware register field; no storage is allocated in this header.

Important state represented in this range:

- UNIPHY PLL and physical-link state: PLL enable/reset/clock/reference divider fields, spread-spectrum controls, synchronization state, BIST error/status, transmitter impedance calibration controls, and test-pattern state.
- Display pipe watermarks and low-power policy: urgency watermarks, stutter/self-refresh controls, MCLK/NB pstate change controls, and DPG/DPGV variants for primary/video paths.
- Azalia controller state: global capabilities/control/status, interrupts, CORB/RIRB DMA rings, immediate command/response registers, stream descriptor control/status/format/BDL pointers, DMA position, wall-clock counters, stream synchronization, and payload capabilities.
- Codec-visible audio state: F0/F2 converter formats, channel/stream IDs, digital converter controls, pin sense/configuration, channel allocation, audio descriptors, multichannel enables, HBR/lipsync, speaker allocation, sink description, hotplug, LPIB snapshots, wireless display IDs, and keepalive fields.
- CRC/debug/test state: Azalia input/output CRC selectors/results/channels, test debug index/data registers, latency counters, stream debug, blender/converter debug and CRC fields.
- Pixel processing and writeback state: blender mode/global gain/alpha/stereo controls, update locks/status, writeback enable/configuration, conversion window/source sizes, CSC coefficients, clamps, and CRC signatures.
- DCFE/DCFEV frontend power and reset state: clock gate disable bits, soft-reset bits, memory force/disable/mode/status fields for DCP, SCL, LB, BLND, cursor, color management, and DMIFV luma/chroma memories.
- Hotplug and interrupt state: HPD sense/delayed sense/RX interrupt/timer fields, HPD ack/polarity/enable bits, fast-train/toggle filter settings, DCO scratch registers, and display interrupt bits for CRTC/DIG/HPD/AUX/ABM/DMCU/WB-related events.

## Dependencies

This header slice depends on the surrounding generated AMDGPU register-header ecosystem:

- Register address definitions for the same symbolic register names must come from companion generated files; this chunk only provides masks and shifts.
- Downstream code must include this file before using these DCE 11.0 field macros in register read-modify-write helpers.
- Naming consistency is a dependency: generated accessors and handwritten driver code expect exact `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` spellings.
- Hardware semantics are external to this file. The chunk records bit placement, but not valid enum values, reset values, side effects, write-one-to-clear behavior, or sequencing rules.
- The display interrupt continuation macros depend on adjacent continuation register groups outside the requested range to represent the full interrupt bitmap.

## Risks

- Manual edits are high risk because this is generated hardware-description data. A one-bit mask or shift error can silently program the wrong register field.
- The chunk boundaries split semantic register groups: line 11772 starts after earlier `UNIPHY_POWER_CONTROL` fields, and line 15239 stops before `DISP_INTERRUPT_STATUS_CONTINUE3` completes.
- Field names containing `MASK_MASK` are easy to misread as generator mistakes, but they are valid when the hardware field itself ends in `_MASK`.
- Some groups have repeated patterns across DPG, DPGV0, and DPGV1, or across F0/F2 and input/output Azalia paths. Mechanical copy/paste or deduplication could accidentally collapse distinct register namespaces.
- Interrupt and status fields may have side effects when written in hardware, but this header does not encode access type. Callers need the register programming guide or existing driver conventions.
- Full-width masks such as `0xffffffff` must be handled with unsigned-width care in consumers; signed integer promotion mistakes can affect comparisons or shifts in nonstandard helper code.
- The macro list has no include guards or context visible in this chunk; correctness of guard structure and generated file ordering is resolved outside the requested lines.

## Unresolved Cross-Chunk References

- `UNIPHY_POWER_CONTROL` begins before line 11772. Earlier fields such as power-down/reset/bias controls are outside this chunk and are needed for the complete register layout.
- `DISP_INTERRUPT_STATUS_CONTINUE3` continues after line 15239. The requested range includes only the beginning of the CRTC4/DIGD/HPD4/AUX4/BUFMGR/WBSCL/CRTC3 interrupt continuation fields; the rest of the same register and later continuation registers are outside this chunk.
- Register offsets, reset values, enum meanings, and access semantics are not present in this mask/shift slice and must be resolved from companion generated headers, hardware docs, or downstream driver usage.
- Any code paths that use these macros, including AMDGPU display initialization, audio setup, HPD interrupt handling, writeback, and power-management flows, are outside this chunk.


### chunk_311fd1e27427_0005 lines 15240-17567

# Chunk Research: chunk_311fd1e27427_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_sh_mask.h`
Line range: 15240-17567

## Scope

This chunk is the final large slice of the DCE 11.0 generated shift/mask header. It contains only `#define` constants for register bit fields: every field is represented by a `<REGISTER>__<FIELD>_MASK` macro and a matching `<REGISTER>__<FIELD>__SHIFT` macro. There are no C functions, structs, enums, or executable statements in the requested range.

The range starts in the middle of the `DISP_INTERRUPT_STATUS_CONTINUE3` register fields and ends with the file-level include guard terminator `#endif /* DCE_11_0_SH_MASK_H */`.

## APIs And Data Defined

- Interrupt status continuation fields: `DISP_INTERRUPT_STATUS_CONTINUE3` through `DISP_INTERRUPT_STATUS_CONTINUE10`, covering CRTC4-6 vertical interrupts, CRTC5/6 events, DIGE/F/G and DIGLPA/B DisplayPort fast-training/video-stream-disable interrupts, HPD5/6, AUX5/6, GTC sync lock/error, DCRX/DCCG/DCI/DCO/WB/DCFE performance monitor interrupts, and continuation bits to chained status registers.
- DCO/DIG control fields: `DCO_MEM_PWR_STATUS*`, `DCO_MEM_PWR_CTRL*`, `DCO_CLK_CNTL*`, `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DIG_SOFT_RESET_2`, stereo-sync selection, and DCO/DIG/DP debug index/data registers.
- DC I2C register fields: global `DC_I2C_CONTROL`, arbitration, interrupt control, software status, DDC1-DDC6 and DDCVGA hardware status/speed/setup, EDID detect control, read-request interrupts, transactions 0-3, and indexed data access.
- Generic I2C fields: generic control, interrupt, status, speed, setup, transaction, data, pin selection, and pin debug fields.
- BLNDV fields: blender control, stereo mode control, update locks/status, underflow interrupt, debug, and test debug registers.
- CRTCV fields: timing totals/blank/sync registers, v-total control/status, triggers, force-count, flow control, stereo, master enable/control, blank/interlace/status/counters, snapshots, update locks, test patterns, MVP in-band/status, color registers, vertical interrupts 0-2, CRC windows/data, static-screen detection, 3D structure, and GSL synchronization fields.
- XDMA fields: MC/PCIE client config, surface tiling, interrupts, clock gating, memory power/status, debug, page-gate controls, master/slave controls, local/remote/cache addresses, urgent controls, nack status, pipe/channel controls, dimensions, latency/performance measurement, and slave buffer/channel state.

These macros form a compile-time register-field API for C code that reads or writes memory-mapped AMD DCE 11.0 display registers. They are data definitions in the preprocessor namespace rather than runtime objects.

## Control Flow

There is no local control flow in this range. Control flow appears only in consumers that include this header and use the masks/shifts in register access helpers.

Typical consuming flow is:

1. Read or prepare a 32-bit register value through AMDGPU/DC register access code.
2. Clear a field with the `*_MASK` macro, or extract a field by masking and shifting right by the matching `*__SHIFT`.
3. Insert a field value by shifting left by `*__SHIFT` and masking with `*_MASK`.
4. Write the resulting value back to the hardware register, or branch on extracted status bits.

The interrupt-status continuation registers encode chained status scanning: high continuation bits such as `DISP_INTERRUPT_STATUS_CONTINUE4`, `...5`, `...6`, `...7`, `...8`, and `...10` indicate that software may need to inspect the next status register. The actual interrupt walk and dispatch logic is outside this chunk.

## State And Data Effects

- The header itself has no runtime state and performs no reads, writes, allocation, locking, or I/O.
- The macros describe hardware state fields. When used by driver code, they affect interpretation and programming of display hardware state including interrupts, power gating, soft resets, clock gating, I2C/DDC transactions, blender timing/update locks, CRTC scanout timing, CRC capture, static-screen detection, and XDMA transfers.
- Status-like fields include event/occurred bits, busy/active bits, power-state bits, NACK/error fields, frame/line counters, and FIFO/underflow indicators.
- Control-like fields include enable, mask, ack/clear, force, reset, soft-reset, timing, address, pitch, urgent-level, and interrupt-type bits.
- Many fields are paired control/status interfaces: for example interrupt blocks expose `*_OCCURRED`/`*_STATUS`, `*_ACK`/`*_CLEAR`, `*_MASK`, and `*_INT_TYPE`; reset and power blocks expose force/disable/state/transition fields.

## Dependencies

- The chunk depends on the rest of `dce_11_0_sh_mask.h` for the include guard opening and preceding register field definitions. The requested range includes the final include guard close.
- It is normally used alongside address-definition headers for the same ASIC register block, such as the matching DCE 11.0 register offset/header files under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/`.
- Consumers are AMDGPU display and DC code that include generated ASIC register headers and use local register macros/helpers for field updates.
- The values are hardware ABI constants. Their correctness depends on the DCE 11.0 register specification and on consistency with any sibling generated headers that map register names to MMIO addresses.

## Risks And Invariants

- Mask/shift pairs must remain consistent. A wrong shift for a correct mask, or the reverse, causes silent field extraction/insertion errors.
- Register names encode hardware instances. Reusing a field from the wrong instance, such as DDC5 versus DDC6 or DIGE versus DIGF, would target the wrong interrupt or control bit.
- Several fields use high bits such as `0x80000000`; consumers must use unsigned 32-bit arithmetic or compatible macros to avoid signed interpretation bugs.
- Interrupt acknowledgement and clear fields are risky in consumers because write-one-to-clear or ack semantics can lose events if code clears unrelated bits or races hardware updates.
- Power, clock-gating, and soft-reset fields can destabilize display hardware if used without ordering constraints from the surrounding driver. This chunk provides bit layout only, not sequencing rules.
- DDC/I2C transaction count, data index, read/write, NACK, timeout, and arbitration fields must be coordinated with the I2C engine state machine. The macros do not enforce transaction ordering or bounds.
- Address and pitch fields in XDMA master/slave blocks include low/high address halves; consumers must preserve address-width assumptions and write ordering.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE3` is before line 15240, so this chunk starts after earlier fields in the same register.
- Earlier chunks contain the include guard opening and many preceding DCE 11.0 mask/shift definitions that complete this generated header.
- Register address macros are outside this file or outside this line range; this chunk names fields but not their MMIO offsets.
- Driver functions that consume these macros for interrupt handling, I2C/DDC transactions, CRTC programming, BLNDV programming, and XDMA operation are outside the requested range.
- The generator or authoritative hardware specification for these constants is not visible in this chunk.

