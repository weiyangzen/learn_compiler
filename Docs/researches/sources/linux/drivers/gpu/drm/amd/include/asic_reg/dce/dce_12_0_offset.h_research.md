# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_710a08d010dd_0001: lines 1-2498
- chunk_8e010dd9e357_0002: lines 2499-5109
- chunk_589b101df94e_0003: lines 5110-7640
- chunk_643793f5cfd1_0004: lines 7641-10219
- chunk_b13c5002febc_0005: lines 10220-12716
- chunk_162272c1a478_0006: lines 12717-15221
- chunk_8d2ec6e4b1be_0007: lines 15222-17824
- chunk_35f5bd5001c0_0008: lines 17825-18209

## Synthesized Findings

### chunk_710a08d010dd_0001 lines 1-2498

# Chunk Research: chunk_710a08d010dd_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 1-2498

## Scope

This chunk is the opening portion of a generated-style AMD DCE 12.0 register offset header. It contains the license, the opening include guard `_dce_12_0_OFFSET_HEADER`, and a large sequence of preprocessor constants mapping display-controller register symbolic names to MMIO/register offsets plus per-register `_BASE_IDX` selectors. There are no C functions, structs, enums, inline routines, or executable statements in this range.

The chunk defines 1,211 visible register-offset macros in this range, paired with 1,209 `_BASE_IDX` macros, plus the include guard macro. The apparent register/base imbalance is because line 2498 ends on `mmDCRX_PHY_MACRO_CNTL_RESERVED16` while its `_BASE_IDX` partner starts in the next chunk.

## API Surface

The public API exported by this chunk is entirely macro based:

- Include guard: `_dce_12_0_OFFSET_HEADER` starts at lines 21-22 and is not closed in this chunk.
- Register offset macros: names generally use the `mm...` prefix and expand to hexadecimal register offsets, for example `mmDC_PERFMON0_PERFCOUNTER_CNTL`, `mmMCIF_WB0_MCIF_WB_BUFMGR_SW_CONTROL`, `mmVGA_RENDER_CONTROL`, `mmDCHUB_FB_LOCATION`, `mmAZALIA_CONTROLLER_CLOCK_GATING`, `mmDC_GPIO_DDC1_MASK`, and `mmDPRX_DPHY_READY`.
- Base-index macros: every complete register macro normally has a matching `<register>_BASE_IDX` macro. Values visible here are mostly `2`, with special VGA legacy apertures using `0` or `1`.
- Address-block comments: `// addressBlock:` and `// base address:` comments group generated definitions by hardware block, but they do not affect compilation.

The named address blocks that start in this chunk are:

- `dce_dc_dispdec_VGA_MEM_WRITE_PAGE_ADDR` at lines 26-29.
- `dce_dc_dispdec_VGA_MEM_READ_PAGE_ADDR` at lines 32-35.
- `dce_dc_dc_perfmon0_dispdec` at lines 38-57.
- `dce_dc_dc_perfmon13_dispdec` at lines 60-79.
- `dce_dc_dc_displaypllregs_dispdec` at lines 82-121.
- `dce_dc_dccg_pll0_dispdec` at lines 124-209.
- `dce_dc_dc_perfmon1_dispdec` at lines 212-231.
- `dce_dc_mcif_wb0_dispdec` at lines 234-315.
- `dce_dc_mcif_wb1_dispdec` at lines 318-399.
- `dce_dc_mcif_wb2_dispdec` at lines 402-483.
- `dce_dc_cwb0_dispdec` at lines 486-503.
- `dce_dc_cwb1_dispdec` at lines 506-523.
- `dce_dc_dc_perfmon9_dispdec` at lines 526-545.
- `dce_dc_dispdec` starts at line 548 and continues past line 2498.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control structure is the include guard:

- `#ifndef _dce_12_0_OFFSET_HEADER`
- `#define _dce_12_0_OFFSET_HEADER`

The closing `#endif` is outside this chunk. Inclusion behavior therefore depends on later chunks preserving the guard closure. All other lines are unconditional macro definitions once the guard is active.

## State Modeled

Although this chunk has no mutable software state, its macros model hardware state addressability for DCE 12.0 display registers. Major state groups visible in the range include:

- VGA and legacy indexed register access: page-address registers, VGA memory/render controls, sequencer/reset controls, CRTC/attribute/graphics indexed aliases, DAC index/data aliases, and VGA source controls.
- Performance monitor blocks: `DC_PERFMON0`, `DC_PERFMON1`, `DC_PERFMON9`, and `DC_PERFMON13` counters, controls, state, current values, high/low counter values, and interrupt/misc registers.
- PLL and display clock state: PPLL voltage/mode/frequency/bandwidth/calibration/observe controls, DCCG DTOs, pixel-rate controls for CRTC instances, audio DTOs, display/ref/symbol clocks, gate-disable controls, and time-base divisors.
- MCIF writeback state: three replicated `MCIF_WB0` through `MCIF_WB2` buffer-manager groups covering software control, current line, buffer status, pitch, Y/C addresses and offsets for four buffers, arbitration, SCLK change, watermark, QoS, luma/chroma size, warm-up, clock-gating, and self-refresh controls.
- CWB capture/writeback state: `CWB0` and `CWB1` controls, fence parameters, CRC masks, and CRC results.
- Frame-buffer compression and power gating: FBC control/status, compressed surface address/pitch, indirect LUTs, CSM region offsets, pipe power-gating config/enable/status for pipes 0-5, DSI and DCFEV power-gating, DCPG interrupts, and DC IP request/status registers.
- DMIF/DCI/DCHUB memory path state: DMIF arbitration/status, per-pipe arbitration and max-request controls, low-power tiling, MCIF combine/outstanding counters, RBBMIF timeout/status, DCI memory power and clock controls, DVMM fault/PTE controls, cursor memory controls, and DCHUB framebuffer/AGP/DRAM aperture registers.
- Writeback scaler and color conversion state: WB enable/config/reset/warm-up, CNV mode/window/source/CSC/test CRC controls, WBSCL coefficient RAM, tap/filter ratios and init values, clamp/overflow/backpressure, and RAM shutdown.
- DMCU/backlight/ABM state: DMCU control/status/interrupt/scratch/firmware/checksum/communication registers, BL1 PWM and ABM registers, DC_ABM1 ACE coefficients and thresholds, histogram/luma statistics, sample rates, histogram result registers, and DMCU perfmon interrupt routing.
- Audio and codec state: Azalia controller clocking, DTOs, DMA controls, stream arbitration, payload capability, CRC controls/results, memory power, codec root/function parameters, and audio port connectivity.
- DAC/I2C/DCO/display interrupt state: DAC enable/source/CRC/autodetect/power/comparator registers, DC I2C and generic I2C controls/status/data/pin selection, DCO scratch/power/clock/reset/interrupt fields, format memory controls, and display interrupt continuation registers.
- DCIO, GPIO, link, panel, and timer state: generic DC registers, UNIPHY link and crossbar controls, pin straps, LVTMA panel power sequence, backlight PWM, genlock/swaplock, GPU timer read/start positions, DCIO reset/clock/impedance calibration, semaphores, GPIO mask/A/EN/Y groups for DDC, DDCVGA, sync, HPD, power sequence, I2C pads, and AUX controls.
- DPHY/DPRX/DCRX receiver state: DPHY reserved macro controls, DPRX AUX reference/control/status/KSV/message buffer and pending registers, DPRX DPHY DPCD lane/training/link-quality/error/status/deskew controls, DCRX clock/reset/gating controls, and the start of DCRX PHY reserved macro controls.

## Dependencies

This header depends only on the C preprocessor. It does not include any other file in this chunk and introduces no type or function dependencies.

Practical consumers elsewhere in the AMD DRM tree are expected to combine these offset macros with:

- register access helpers that accept `mm...` offset symbols and `_BASE_IDX` selectors;
- related DCE 12.0 bitfield/mask headers that define field-level masks and shifts for the same registers;
- ASIC-specific tables or generated register lists that assume these exact names and offsets.

The `_BASE_IDX` constants are part of the dependency contract: using an offset with the wrong base index can address the wrong MMIO aperture even when the symbolic register name is correct.

## Risks

- Generated-register fragility: hand editing, reformatting, or regenerating only part of this file can silently break driver register access.
- Duplicate numeric offsets are intentional in several legacy VGA/indexed regions, such as multiple VGA/DAC/attribute aliases sharing offsets around lines 592-630. Consumers must use the right semantic alias, not infer uniqueness from the numeric offset.
- Base-index mixing is a high-risk failure mode. Early `mmdispdec_*` page-address macros use base index `0`, many legacy VGA/DCCG entries use base index `1`, and most later display/core registers use base index `2`.
- Reserved macro blocks such as `mmPLL_MACRO_CNTL_RESERVED*`, `mmDPHY_MACRO_CNTL_RESERVED*`, `mmDAC_MACRO_CNTL_RESERVED*`, and `mmDCRX_PHY_MACRO_CNTL_RESERVED*` expose hardware address slots with little semantic information. Incorrect use requires external register documentation or matching mask headers.
- The chunk boundary splits a macro pair: `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is defined at line 2498, while `mmDCRX_PHY_MACRO_CNTL_RESERVED16_BASE_IDX` is outside this chunk.
- The file-level include guard is opened here but not closed here; syntax validity depends on later chunks.

## Unresolved Cross-Chunk References

- The `dce_dc_dispdec` address block starts at line 548 and continues past line 2498. Later chunks must complete the DCRX PHY reserved macro run and all remaining DCE 12.0 register definitions.
- The matching `_BASE_IDX` for `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is expected immediately after this range in the next chunk.
- The closing `#endif` for `_dce_12_0_OFFSET_HEADER` is outside this chunk.
- Bit-level meanings, field masks, shifts, reset values, and legal programming sequences are not present in this offset header chunk and must be resolved from companion register mask/shift headers or AMD hardware documentation.
- Actual register read/write control flow is not visible here; consumers in driver implementation files determine ordering, locking, polling, and error handling.


### chunk_8e010dd9e357_0002 lines 2499-5109

# Chunk Research: chunk_8e010dd9e357_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`  
Line range: 2499-5109

## Scope

This chunk is a generated-style AMD DCE 12.0 register-offset header slice. It contains only preprocessor register offset macros and matching `*_BASE_IDX` macros; there are no functions, structs, enums, includes, or executable statements in this range.

The range begins in the middle of the `dce_dc_dispdec` address block and then covers these visible block families:

- Tail of the global display decoder block: `mmDCRX_PHY_MACRO_CNTL_RESERVED17` through `RESERVED379`, audio CRC/test controls for I2S/SPDIF, and `ZCAL_MACRO_CNTL_RESERVED0` through `RESERVED4`.
- Azalia function-0 stream, codec endpoint, and input endpoint windows: streams 0-15, endpoints 0-7, and input endpoints 0-7.
- Display pipe 0 blocks: `DCP0`, `LB0`, `DCFE0`, `DC_PERFMON3`, `DMIF_PG0`, `SCL0`, `BLND0`, `CRTC0`, and `FMT0`.
- Display pipe 1 blocks: `DCP1`, `LB1`, `DCFE1`, `DC_PERFMON4`, `DMIF_PG1`, `SCL1`, `BLND1`, `CRTC1`, and `FMT1`.
- Start of display pipe 2: `DCP2_GRPH_ENABLE` through `DCP2_GRPH_X_START`.

Within the requested range there are 2407 `#define` lines: 1203 register offset macros and 1204 `*_BASE_IDX` companion macros. The count is intentionally unbalanced because line 2499 is only the `mmDCRX_PHY_MACRO_CNTL_RESERVED16_BASE_IDX` companion for a register offset defined in the previous chunk.

## APIs And Data Surface

The exposed API is entirely macro-based. Each hardware register is represented by:

- `mm<name>`: a register offset value, for example `mmDCP0_GRPH_CONTROL 0x055b`, `mmCRTC0_CRTC_CONTROL 0x06ef`, or `mmFMT1_FMT_CONTROL 0x0946`.
- `mm<name>_BASE_IDX`: a base-index selector, usually `2` in this chunk. The VGA page macros before this range use base index `0`, but all visible DCRX/Azalia/display-pipe macros in this slice use `2`.

The chunk's display pipe data surface is highly regular:

- `DCP0` and `DCP1` each expose 153 register offsets for graphics enable/control, surface address high/low pairs, pitch, viewport start/end, gamma/LUT, prescale, input/output CSC, regamma, alpha, stereo, cursor, viewport split, DVMM/PTE, hub request, and surface counter controls. `DCP2` starts the same template but this chunk ends after its early graphics viewport macros.
- `LB0` and `LB1` each expose 32 line-buffer and blanking registers, including data format, keyer color, memory size/status, VLINE status, sync reset selection, buffer-level status/control, and MVP line-buffer controls.
- `DCFE0` and `DCFE1` each expose 7 front-end clock, VLINE control/status, SOFT_RESET, and FLUSH registers.
- `DMIF_PG0` and `DMIF_PG1` each expose 11 pipe arbitration, chunk ID, priority, URGENCY, STUTTER, VM, DVMM, and status registers.
- `SCL0` and `SCL1` each expose 29 scaler coefficient RAM, tap, mode, viewport, H/V ratio/init, recout, update, autocal, manual scaler, round offset, and mode-change-mask registers.
- `BLND0` and `BLND1` each expose 7 blender control, VGA control, underflow, viewport, SM control, and update-status registers.
- `CRTC0` and `CRTC1` each expose 106 timing-generator registers for horizontal/vertical timing, sync, vtotal min/max/control, test/debug/status, stereo, snapshot, interrupts, update locks, colors, CRC windows/data, external timing sync, static screen, 3D, GSL, range timing, and DRR.
- `FMT0` and `FMT1` each expose 17 formatter registers for component clamp, dynamic expansion, bit depth, dither seeds, clamp control, CRC masks/signatures, side-by-side stereo, and 4:2:0 hblank timing.

Azalia macros expose index/data pairs only:

- `AZF0STREAM0`-`AZF0STREAM15` each provide `AZALIA_STREAM_INDEX` and `AZALIA_STREAM_DATA`.
- `AZF0ENDPOINT0`-`AZF0ENDPOINT7` each provide codec endpoint index/data.
- `AZF0INPUTENDPOINT0`-`AZF0INPUTENDPOINT7` each provide codec input endpoint index/data.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior is created by consumers that include this header and use the macros in register access helpers, register tables, or offset calculations.

The visible control-flow pattern in consumers is table-driven:

- DCE 12.0 display code includes this offset header together with `dce_12_0_sh_mask.h`, then uses the offsets with register read/write helper macros.
- Timing-generator code reads and writes `CRTC0_*` register names plus per-instance offsets derived from `CRTC1_* - CRTC0_*`, so the repeated CRTC0/CRTC1 layout here supports generic controller selection.
- Hardware sequencer and resource code similarly derive per-instance offsets from DCP/CRTC/FMT base register differences instead of hard-coding every pipe instance separately.
- IRQ service and GPIO/factory/translation code include this same header to bind DCE 12.0 interrupt and GPIO metadata to the correct register offsets.

Any ordering requirements, polling loops, locking, or error handling are outside this header. This chunk only supplies numeric constants used by those flows.

## State And Invariants

The represented state is immutable hardware address-map data encoded as C preprocessor constants.

Important invariants visible in this range:

- Register definitions are intended to appear as pairs: one offset macro followed by one `_BASE_IDX` macro. The only pair break inside the requested range is at the line-range start, where `mmDCRX_PHY_MACRO_CNTL_RESERVED16` is just before the chunk.
- `DCRX_PHY_MACRO_CNTL_RESERVED17` through `RESERVED379` are a contiguous reserved-register run from `0x2c17` through `0x2d81`, followed by audio CRC/test controls at `0x2d82`-`0x2d94` and ZCAL reserved registers at `0x2d96`-`0x2d9a`.
- Azalia stream offsets 0-7 occupy `0x0458`-`0x0467`, endpoint offsets occupy `0x0480`-`0x04ab`, stream offsets 8-15 occupy `0x0520`-`0x052f`, and input endpoint offsets occupy `0x0534`-`0x0551`.
- Pipe 0 and pipe 1 display blocks follow the same register templates with a consistent `0x200` offset delta for matching DCP/LB/DCFE/perfmon/DMIF/SCL/BLND/CRTC/FMT registers.
- The next pipe template starts at `DCP2` with a further `0x200` delta from `DCP1`; this chunk ends before the full `DCP2` block is visible.
- Address-block comments give local base addresses for the generated map, but the `mm*` values are already the offsets consumed by driver code.

## Dependencies

Direct dependencies are minimal: this file depends only on the C preprocessor and on the header guard that was opened before this chunk.

Semantic dependencies are stronger:

- The constants must match the DCE 12.0 hardware register map and the matching bitfield definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h`.
- Consumers rely on exact macro names. Examples from the driver tree include DCE 12.0 timing generator, hardware sequencer, resource, IRQ service, GPIO translate/factory, and `amdgpu/gmc_v9_0.c` include paths.
- Repeated pipe layout is used by generic display code that computes instance offsets from macro differences such as `mmCRTC1_CRTC_CONTROL - mmCRTC0_CRTC_CONTROL` or `mmDCP1_GRPH_CONTROL - mmDCP0_GRPH_CONTROL`.
- `*_BASE_IDX` values must remain consistent with lower-level register access helpers that combine a base-index/aperture selector with the register offset.

Observed direct include consumers in this source tree include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/dce120/dce120_timing_generator.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dce120/irq_service_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`

## Risks And Edge Cases

- A wrong register offset can direct MMIO reads or writes to the wrong display block, causing blanking, missed interrupts, incorrect color programming, bad surface addresses, or hangs.
- A wrong `_BASE_IDX` can route an otherwise correct offset through the wrong register aperture/base, which is especially risky because almost every visible macro here uses the same base index value.
- The generated templates are repetitive. Copy/generator drift between pipe 0, pipe 1, and later pipes would break offset-delta assumptions used by generic resource and timing-generator code.
- The chunk begins and ends mid-template. Automated analysis that assumes every visible `*_BASE_IDX` has its offset in the same chunk, or every `DCP*` block is complete, will be wrong for this line range.
- Reserved DCRX/ZCAL registers have no semantic field names here. Consumers should treat them as hardware-reserved address slots unless another specification or chunk assigns meaning.
- Display pipe macros cover sensitive register families: surface addresses, PTE/DVMM control, cursor addresses, timing generator control, update locks, and interrupt status/control. Incorrect sequencing in consumers is not visible in this header but can produce hardware-visible failures.
- Since these are macros rather than typed constants, the compiler cannot validate block membership, register access permissions, offset monotonicity, or consistency with the paired shift/mask header.

## Unresolved Cross-Chunk References

- `mmDCRX_PHY_MACRO_CNTL_RESERVED16`, the offset paired with line 2499, is immediately before this chunk.
- The `dce_dc_dispdec` address-block comment and earlier global display decoder, DPRX/DPHY, and DCRX control registers are outside this range.
- The `DCP2` block continues after line 5109 with the rest of the DCP2 graphics, CSC, LUT, cursor, DVMM, and counter registers.
- Later pipe instances (`LB2`, `DCFE2`, `CRTC2`, `FMT2`, and beyond) are outside this chunk, so full pipe symmetry cannot be verified here.
- The matching shift/mask definitions that describe bitfields for these offsets are in separate headers and are not visible in this chunk.
- Runtime meaning is determined by display-core consumers and hardware documentation; this header slice does not show register access ordering, locking, polling conditions, or valid value ranges.


### chunk_589b101df94e_0003 lines 5110-7640

# Chunk Research: chunk_589b101df94e_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`  
Line range: 5110-7640

## Scope And Role

This chunk is a generated DCE 12.0 register-offset header slice for AMD display hardware. It contains only preprocessor constants: one `mm...` register offset macro for each hardware register and, normally, a matching `mm..._BASE_IDX` macro selecting the SOC15 base segment used to form the final MMIO address.

The range starts in the middle of the `dce_dc_dcp2_dispdec` address block, after the first DCP2 graphics surface setup registers. It then covers the rest of pipe 2's DCP block, the LB/DCFE/perfmon/DMIF/SCL/BLND/CRTC/FMT blocks for pipes 2, 3, and 4, and begins pipe 5's DCP block. The line range ends at `mmDCP5_DVMM_PTE_ARB_CONTROL` before its `_BASE_IDX` line and before the remaining DCP5 tail.

## APIs And Entry Points

- Register-offset macros for DCP2, DCP3, DCP4, and the visible portion of DCP5. These include graphics plane programming, surface addresses, compression, input/output CSC matrices, degamma/regamma/gamut remap, cursor registers, LUT programming, CRC registers, DVMM/PTE controls, stereo/rotation, and surface counter controls.
- Line-buffer macros for LB2, LB3, and LB4, covering data format, memory controls, viewport/window dimensions, vertical blank status, black keyer controls, alpha and overscan color, DLB data, and MVP LB control.
- DCFE macros for DCFE2, DCFE3, and DCFE4, covering clock, memory power, and flush control.
- DC perfmon macros for `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7`, each with counter control, state, monitor control, compare/current value, and high/low counter registers.
- DMIF page macros for `DMIF_PG2`, `DMIF_PG3`, and `DMIF_PG4`, including arbitration, chunk watermark, request limit, frame watermark, pipe urgent, DVMM, and status registers.
- Scaler macros for SCL2, SCL3, and SCL4, including coefficient RAM selection/tap data, mode, control, tap control, viewport and recout sizing/start registers, update, bypass, autocalculation, overscan, horizontal filter scale ratio, manual ratio, and mode-change mask.
- Blender macros for BLND2, BLND3, and BLND4, including control, vertical update lock, alpha/float control, underflow interrupt/status, and register-update status.
- CRTC timing macros for CRTC2, CRTC3, and CRTC4, including blanking, totals, sync, interlace, stereo, count/control, status, update locks, trigger/force counts, master update, test pattern, static screen, nominal V total, interrupt controls, CRC, manual flow control, startup/vertical interrupt timing, and DRR control.
- Formatter macros for FMT2, FMT3, and FMT4, including clamp, bit depth, control, dither seeds, CRC controls/signatures, stereo control, and 4:2:0 hblank early start.

## Control Flow

There is no executable control flow in this chunk. Its "flow" is compile-time macro expansion: driver code includes `dce_12_0_offset.h`, combines `mm..._BASE_IDX` with SOC15 base macros, and adds the raw `mm...` offset to form register addresses.

Visible consumers use helper macros such as `SR`, `SRI`, and `SRI(reg_name, block, id)` to build typed register tables. For example, DCE120 resource code computes per-CRTC offsets from `mmCRTCn_CRTC_CONTROL` constants, and DCE120 timing/IRQ code includes this offset header with `dce_12_0_sh_mask.h` to pair offsets with field shifts and masks.

## State And Invariants

- This slice contains 1212 non-`_BASE_IDX` register defines and 1211 `_BASE_IDX` defines. The missing base-index companion is explained by the chunk boundary: `mmDCP5_DVMM_PTE_ARB_CONTROL` is line 7640 and `mmDCP5_DVMM_PTE_ARB_CONTROL_BASE_IDX` appears immediately after this range.
- Every visible `_BASE_IDX` value in the requested range is `2`.
- Address blocks are grouped by display pipe instance. The visible pipe groups use regular address spacing: DCP2 starts around `0x095a`, DCP3 around `0x0b5a`, DCP4 around `0x0d5a`, and DCP5 around `0x0f5a`; similarly LB/SCL/CRTC/FMT blocks progress by pipe.
- The comments identify hardware address blocks and base addresses, but the actual usable addresses are derived by consumers from the base-index macro and offset macro rather than from comments.
- Macro names encode both block and instance. Consumers depend on exact token concatenation patterns such as `mm ## block ## id ## _ ## reg_name`.

## Dependencies

- This header depends on the surrounding generated header guard and file-level AMD license outside the requested lines.
- It is normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_sh_mask.h` for field shifts and masks.
- SOC15 base-address headers such as `soc15_hw_ip.h` and ASIC offset headers such as `vega10_ip_offset.h` provide the `DCE_BASE__INST0_SEG...` values used with `_BASE_IDX`.
- Display driver consumers include DCE120 resource, timing-generator, IRQ, GPIO, and HW sequencer code. The visible usage pattern builds register tables and computes per-instance offsets; this chunk itself does not name those structs.
- Older DCE headers such as `dce_10_0_d.h`, `dce_11_0_d.h`, and `dce_11_2_d.h` expose similar logical register names at different addresses, so cross-generation code must include the correct header for the target ASIC.

## Risks And Edge Cases

- The line range is not aligned to address-block boundaries. It omits the opening DCP2 lines before `mmDCP2_GRPH_Y_START` and ends before the base index and tail registers for DCP5.
- A single wrong numeric offset or `_BASE_IDX` silently misdirects MMIO. Since these are compile-time constants, ordinary type checking will not detect hardware-map mismatches.
- The repeated pipe layout invites assumptions about fixed deltas between instances. Most visible blocks are regular, but consumers should still use named macros rather than arithmetic unless the local code explicitly validates the stride.
- The `_BASE_IDX` values are all `2` here, but consumers should not generalize this to the entire file or other ASIC generations.
- Comments contain address-block base addresses such as `0x1000`, `0x1800`, `0x2000`, and perfmon-specific bases, while macro values are offset-style addresses. Mixing comment base addresses with `mm...` values could double-count or address the wrong segment.
- Field-level semantics are not visible in this file. Correct bit programming depends on the matching shift/mask header and higher-level display code.
- The final visible macro lacks its companion `_BASE_IDX` inside this chunk, so any chunk-local parser that expects exact offset/base pairs will report one incomplete pair unless it looks across the boundary.

## Unresolved Cross-Chunk References

- The start of the DCP2 address block, including `mmDCP2_GRPH_ENABLE`, `mmDCP2_GRPH_CONTROL`, and primary/secondary surface address setup, is before line 5110.
- The `_BASE_IDX` for `mmDCP5_DVMM_PTE_ARB_CONTROL` and the remaining DCP5 registers, including flip-rate, GSL, rotation, underflow detection, and regamma LUT controls, continue after line 7640.
- Pipe 0, pipe 1, and the later pipe 5 companion blocks are outside this chunk, so full per-pipe comparison requires adjacent chunk reports.
- Register field shifts, masks, reset values, and bit meanings are in `dce_12_0_sh_mask.h` or hardware documentation, not in this offset slice.
- Runtime behavior is controlled by AMD display code that consumes these macros through register-table initializers and MMIO helper macros; this chunk only supplies the numeric constants.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.


### chunk_643793f5cfd1_0004 lines 7641-10219

# Chunk Research: chunk_643793f5cfd1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 7641-10219

## Scope and Role

This chunk is a middle slice of the AMD DCE 12.0 register offset header. It contains generated-style C preprocessor constants only: no functions, structs, enums, conditionals, include directives, or executable code.

The visible range defines 2,415 `#define` entries:

- 1,207 register offset macros, from `mmDCP5_GRPH_FLIP_RATE_CNTL` through `mmDP0_DP_HBR2_EYE_PATTERN`.
- 1,208 `_BASE_IDX` companion macros. The extra base-index macro is caused by the line-range boundary: `mmDCP5_DVMM_PTE_ARB_CONTROL` is on line 7640, immediately before this chunk, while `mmDCP5_DVMM_PTE_ARB_CONTROL_BASE_IDX` is line 7641.

Every visible `_BASE_IDX` macro has value `2`. Register offset values in the chunk run from the DCP5 tail at `0x0fd4` through the early DP0 block at `0x192a`.

## Visible API Surface

The chunk exports compile-time register offset names for DCE 12.0 display hardware. The macro API follows the local AMD register-header convention:

- `mm<block>_<register>` gives a register offset token used by display register access tables and helpers.
- `mm<block>_<register>_BASE_IDX` gives the register base-index selector used with that offset.

Major visible address-block groups are:

- Tail of `DCP5`: graphics flip, GSL, line-buffer gap, stereoscopic flip, hardware rotation, XDMA recovery/underflow registers, regamma LUT/control regions, alpha control, and surface counters.
- Display pipe 5 blocks at base address `0x2800`: `LB5`, `DCFE5`, `DMIF_PG5`, `SCL5`, `BLND5`, `CRTC5`, and `FMT5`.
- Virtual/secondary display blocks for instance 0 and 1: `UNP0/1`, `LBV0/1`, `SCLV0/1`, `COL_MAN0/1`, `DCFEV0/1`, `DMIFV_PG0/1`, `BLNDV0/1`, and `CRTCV0/1`.
- Performance-monitor blocks: `DC_PERFMON8`, `DC_PERFMON11`, `DC_PERFMON12`, and `DC_PERFMON2`.
- Hot-plug detect blocks `HPD0` through `HPD5`.
- DisplayPort AUX blocks `DP_AUX0` through `DP_AUX5`.
- Start of digital output block `DIG0`, including output CRC, pattern generation, HDMI, AFMT audio/infoframe, TMDS, backend, and lane-enable registers.
- Start of DisplayPort stream/link block `DP0`, ending at `DP_HBR2_EYE_PATTERN` in this chunk.

The header is included by DCE 12.0 display code such as `dce120_timing_generator.c`, `irq_service_dce120.c`, `dce120_hwseq.c`, DCE 12.0 GPIO code, DCE 12.0 resource setup, and `amdgpu/gmc_v9_0.c`.

## Control Flow

There is no runtime control flow in this chunk. It contributes preprocessor symbols that are compiled into consumers.

The effective control flow lives in code that includes this header and uses these macros in register-access paths. Typical consumers build ASIC-specific register tables or issue MMIO reads/writes through AMDGPU display helpers. The sequence and side effects of operations such as flips, CRTC timing updates, HPD interrupt handling, AUX transactions, HDMI/DP setup, regamma programming, and performance counter sampling are not encoded in this file.

## State and Data Model

This chunk models hardware register address state, not software-owned mutable state. The constants identify DCE 12.0 display decode registers across multiple repeated display-pipe instances and link/output instances.

Important visible hardware-state domains include:

- Plane, cursor, gamma, memory, flip, XDMA, and alpha state in the DCP5 tail.
- Line-buffer format, memory, vline/vblank status, keying, urgency, and MVP flip state in `LB5` and `LBV*`.
- Front-end clock, reset, memory power, flush, and miscellaneous state in `DCFE5` and `DCFEV*`.
- DMIF arbitration, urgency, chunk sizing, stutter, buffer, and prefetch controls in `DMIF_PG5` and `DMIFV_PG*`.
- Scaler tap coefficients, viewport, recout, mode, clipping, cursor filter, and autodetect controls in `SCL5` and `SCLV*`.
- Blend control, update, and black-color state in `BLND5` and `BLNDV*`.
- CRTC timing, counters, blanking, stereo, static screen, master update, CRC, trigger, manual force, underflow, and interrupt/status registers in `CRTC5` and `CRTCV*`.
- Color-management gamut/remap and input CSC tables in `COL_MAN0/1`.
- HPD control, interrupt, RX interrupt timer, and toggle filter timer state in `HPD0` through `HPD5`.
- AUX software-control, arbitration, interrupt, status, data, DPHY, and GTC sync registers in `DP_AUX0` through `DP_AUX5`.
- DIG/HDMI/AFMT/TMDS output registers and early DP0 link/video stream registers.

The macros do not describe reset values, permissions, field widths, clear-on-write behavior, timing requirements, or register side effects. Those semantics come from sibling shift/mask headers, display driver code, and hardware documentation.

## Dependencies

- The file is guarded by `_dce_12_0_OFFSET_HEADER` and depends only on the C preprocessor for this chunk.
- Field-level interpretation depends on sibling DCE 12.0 mask/shift headers, especially `dce_12_0_sh_mask.h`, because this offset header gives register addresses but not bit masks.
- Runtime access depends on AMDGPU display register helpers and ASIC-specific register lists/macros in DCE 12.0 display code.
- Correct use depends on matching DCE 12.0 offsets with the intended ASIC generation. Nearby DCE/DCN headers define many similarly named registers with different numeric offsets.
- Repeated block instances depend on surrounding code mapping logical pipes, links, HPD pins, and AUX engines to the right `mm*` prefix.

## Risks and Invariants

- Manual edits are high risk. A wrong offset or wrong `_BASE_IDX` value can compile cleanly while directing reads or writes to the wrong hardware register.
- Offset/base-index pairs are an invariant. Each visible register macro normally has a companion `_BASE_IDX` macro with value `2`; this chunk starts with one unmatched `_BASE_IDX` because the register macro is in the previous chunk.
- Many repeated blocks have near-identical names and layouts across instances, such as `HPD0`-`HPD5`, `DP_AUX0`-`DP_AUX5`, and virtual pipe instance 0/1 blocks. Copying a macro from the wrong instance can select the wrong physical link, pipe, or hot-plug block.
- The chunk combines control, status, interrupt, counter, LUT/table, data, and pattern-test registers. The offset header cannot prevent consumers from applying write sequences to status-only registers or ignoring required ordering around latches, updates, and interrupts.
- `DIG0` and `DP0` registers affect external display signaling and audio/video packetization. Incorrect offsets in this area can break link training, HDMI/DP infoframes, audio, CRC diagnostics, or lane/backend enable sequencing.
- The visible address-block comments include base-address annotations, but the macro values are the actual exported constants consumed by code. Consumers should not recompute offsets from the comments.

## Unresolved Cross-Chunk References

- Line 7641 is the base-index companion for `mmDCP5_DVMM_PTE_ARB_CONTROL` on line 7640, outside this chunk. The beginning of the `DCP5` address block and many earlier DCP5 register offsets are in previous chunks.
- The visible `DCP5` section starts mid-block and does not include its `addressBlock` comment inside this range.
- The `DP0` block starts at lines 10194-10195 but continues after line 10219 with `mmDP0_DP_VID_MSA_VBID`, DP DPHY controls, secondary-data/audio packet registers, and MSE status registers in the next chunk.
- Full field semantics for all registers require matching mask/shift definitions from sibling headers outside this chunk.
- Actual call-site behavior for programming these registers is outside the chunk in DCE 12.0 display, GPIO, IRQ, resource, timing-generator, hardware-sequencer, and memory-controller code.


### chunk_b13c5002febc_0005 lines 10220-12716

# Chunk Research: chunk_b13c5002febc_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 10220-12716

## Scope

This chunk is a generated-style AMD DCE 12.0 register offset header segment. It contains only preprocessor constants: `mm...` register offset macros and matching `mm..._BASE_IDX` macros. There are no C declarations, functions, structs, enums, conditionals, or executable statements in the requested range.

The range starts in the middle of the `DP0` DisplayPort register block and ends in the middle of the `DCIO_UNIPHY1` reserved macro-control block. All visible `_BASE_IDX` values are `2`, meaning consumers combine these offsets with SOC15 segment base index 2 through register helper macros.

The visible segment contains 2,429 `#define` lines: 1,215 register offset macros and 1,214 `_BASE_IDX` macros. The one-count mismatch is because line 12716 includes `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90`, while its `_BASE_IDX` pair is just outside the chunk at line 12717.

## APIs And Data Defined

The chunk exports compile-time register-address constants for DCE 12.0 display hardware. These constants are the API surface: code includes this header and uses token-pasting helpers such as `SR`, `SRI`, `REG_SET`, `REG_UPDATE`, and `REG_GET` to convert logical register names into MMIO offsets.

Visible address blocks:

- Lines 10220-10307: tail of `mmDP0_*`, covering DP0 video MSA/VBID, video interrupt control, DPHY training/symbol/scrambler/CRC/fast-training controls, secondary-data packet/audio timing registers, MSE/SAT controls, HBR2 pattern control, and MSE SAT status registers. The block began before this chunk.
- Lines 10310-10475: `dce_dc_dig1_dispdec`, base address comment `0x400`, defining `mmDIG1_*` stream encoder offsets from `DIG_FE_CNTL` through `AFMT_CNTL`.
- Lines 10478-10591: `dce_dc_dp1_dispdec`, base address comment `0x400`, defining the full visible DP1 link block from `DP_LINK_CNTL` through `DP_MSE_SAT2_STATUS`.
- Lines 10594-10759: `dce_dc_dig2_dispdec`, base `0x800`, defining the same DIG register pattern for DIG2.
- Lines 10762-10875: `dce_dc_dp2_dispdec`, base `0x800`, defining the same DP register pattern for DP2.
- Lines 10878-11043: `dce_dc_dig3_dispdec`, base `0xc00`, defining the same DIG register pattern for DIG3.
- Lines 11046-11159: `dce_dc_dp3_dispdec`, base `0xc00`, defining the same DP register pattern for DP3.
- Lines 11162-11327: `dce_dc_dig4_dispdec`, base `0x1000`, defining the same DIG register pattern for DIG4.
- Lines 11330-11443: `dce_dc_dp4_dispdec`, base `0x1000`, defining the same DP register pattern for DP4.
- Lines 11446-11611: `dce_dc_dig5_dispdec`, base `0x1400`, defining the same DIG register pattern for DIG5.
- Lines 11614-11727: `dce_dc_dp5_dispdec`, base `0x1400`, defining the same DP register pattern for DP5.
- Lines 11730-11895: `dce_dc_dig6_dispdec`, base `0x1800`, defining the same DIG register pattern for DIG6.
- Lines 11898-12011: `dce_dc_dp6_dispdec`, base `0x1800`, defining the same DP register pattern for DP6.
- Lines 12014-12335: `dce_dc_dcio_uniphy0_dispdec`, base `0x0`, defining `mmDCIO_UNIPHY0_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED159`.
- Lines 12338-12371: `dce_dc_dc_combophycmregs0_dispdec`, base `0x0`, defining common COMBOPHY register offsets: fuses, lane power management, TX control, TMDP, lane resets, Z calibration, and RFU registers.
- Lines 12374-12503: `dce_dc_dc_combophytxregs0_dispdec`, base `0x0`, defining four repeated lane groups for COMBOPHY TX registers. Each lane has command-bus TX control, margin/de-emphasis, global command-bus control, and `TX_DISP_RFU0` through `TX_DISP_RFU12`.
- Lines 12506-12531: `dce_dc_dc_combophypllregs0_dispdec`, base `0x0`, defining COMBOPHY PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT output offsets.
- Lines 12534-12716: start of `dce_dc_dcio_uniphy1_dispdec`, base `0x320`, defining `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED90`; the block continues after the chunk.

The DIG blocks define 82 register offsets per instance. The repeated stream encoder families include front-end and back-end controls, output CRC, pattern generation, FIFO status, HDMI packet/control/status registers, AFMT audio/infoframe/generic packet registers, HDMI ACR values and status, TMDS controls, version/lane-enable, and final AFMT control.

The full visible DP1-DP6 blocks define 56 register offsets per instance. Their families cover link control, pixel format, MSA colorimetry/timing, stream control, steer FIFO, video N/M, link framing, HBR2 eye pattern, VBID, video interrupts, DPHY training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary packet/audio timing registers, MSE rate/SAT/link timing/misc controls, HBR2 pattern control, and MSE SAT status.

## Control Flow

There is no direct control flow in this range. The runtime path is indirect:

- DCE 12.0 display modules include `dce_12_0_offset.h` together with `dce_12_0_sh_mask.h`, `soc15_hw_ip.h`, and ASIC base-offset headers.
- Register table macros expand these constants at compile time. For example, DCE resource and hardware modules use helpers equivalent to `BASE(mmREG_BASE_IDX) + mmREG` to populate register-offset structures.
- Later encoder/link/PHY code uses those structures through `REG_SET`, `REG_UPDATE`, `REG_GET`, `generic_reg_set_soc15`, `generic_reg_update_soc15`, and `dm_read_reg_soc15` style helpers.
- Hardware behavior is controlled by consumers outside this chunk: stream encoder setup uses DIG/HDMI/AFMT/TMDS offsets; link encoder and DisplayPort paths use DP offsets; PHY/link bring-up and diagnostics may use UNIPHY/COMBOPHY offsets.

Because this file contributes constants only, branch decisions, sequencing, polling, interrupt handling, lane training, audio packet setup, and error recovery all live in other driver files.

## State And Data Effects

The macros themselves hold no mutable C state. They affect state only when consumers expand them into MMIO addresses and perform register reads or writes.

State reachable through these offsets includes:

- Display stream encoder state for DIG1-DIG6: source selection, front-end/back-end enable, output CRC state, test-pattern state, FIFO status, HDMI mode and packet generation, AFMT/audio/infoframe packet contents, TMDS control symbols, and lane enable/version registers.
- DisplayPort link state for DP0 tail and DP1-DP6: stream control, link framing, MSA timing values, DPHY training and test-pattern controls, scrambler/8b10b/CRC state, secondary-data packet and audio timestamping state, multi-stream transport MSE/SAT state, and status registers.
- PHY state for UNIPHY0/UNIPHY1 and COMBOPHY0: reserved macro-control windows, common PHY fuses/configuration, lane reset/power/TX/de-emphasis controls, PLL frequency/bandwidth/calibration/loop/regulator controls, observe registers, and DFT output.

All visible offsets are raw numeric constants. There is no locking, ordering, endianness handling, or validation in this header; those concerns belong to the MMIO helper layer and the hardware programming sequences that consume the macros.

## Dependencies

- This chunk depends on the surrounding header contract that every register offset macro used by SOC15 helpers has a matching `_BASE_IDX` macro. That contract is visible throughout this range, except for the final cross-chunk pair at line 12716/12717.
- Consumers depend on `soc15_hw_ip.h` and ASIC base-offset headers such as `vega10_ip_offset.h` to define `BASE(...)`/segment values used with `_BASE_IDX`.
- Consumers also depend on `dce_12_0_sh_mask.h` for field masks and shifts. This offset header names register addresses only; it does not define bitfields.
- Display Core modules that include this header include DCE 12.0 timing generator, IRQ service, HW sequencer, GPIO translation/factory, and resource code. Resource code uses macros like `SR(reg_name)` and `SRI(reg_name, block, id)` to initialize register tables from `mm...` symbols.
- Logical users for these specific macro families include `dce_stream_encoder.h` for DIG/HDMI/AFMT/TMDS registers and `dce_link_encoder.h` for DP link registers.

## Risks And Invariants

- Pair integrity is critical. Most consuming macros assume both `mmFOO` and `mmFOO_BASE_IDX` exist. A missing or renamed `_BASE_IDX` macro creates build failures; an incorrect value can target the wrong SOC15 segment at runtime.
- The chunk boundary creates a visible incomplete pair: `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90` is present at line 12716, but `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX` is outside the requested range at line 12717.
- Repetition across DIG1-DIG6 and DP1-DP6 is an invariant. Instance offsets progress by display block base comments (`0x400`, `0x800`, `0xc00`, `0x1000`, `0x1400`, `0x1800`) and by matching macro names. A single copied value from the wrong instance would direct one encoder/link operation to the wrong hardware block.
- The chunk starts in the middle of DP0. Earlier DP0 offsets such as link control and pixel/MSA setup are outside this chunk, while later DP0 DPHY/secondary/MSE offsets are inside. Any per-instance completeness check must include the previous chunk.
- The UNIPHY and COMBOPHY reserved/RFU names do not document bit-level semantics. Writing to these registers without the matching programming guide or existing validated sequence is risky because reserved fields can have silicon-specific effects.
- These constants are likely generated from hardware register databases. Manual edits are high risk unless regenerated and compared against the authoritative ASIC register spec.
- Address aliases are possible by design in different address blocks, such as UNIPHY0 and COMBOPHY common offsets beginning around `0x213e`. Correct interpretation depends on block/base selection, not just the raw offset number.

## Unresolved Cross-Chunk References

- The `dce_dc_dp0_dispdec` block starts before line 10220. Its block comment, base address, and earlier DP0 macros are outside this chunk.
- The `dce_dc_dcio_uniphy1_dispdec` block continues after line 12716, starting with the missing `_BASE_IDX` for `RESERVED90` and subsequent `RESERVED91+` macros.
- Field masks and shifts for all visible registers are in `dce_12_0_sh_mask.h`, outside this chunk.
- The actual register-table initializers and runtime programming sequences that consume these offsets are in DCE display modules outside this chunk.
- Hardware meaning for reserved/RFU UNIPHY and COMBOPHY registers is not inferable from this offset header alone.


### chunk_162272c1a478_0006 lines 12717-15221

# Chunk Research: chunk_162272c1a478_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 12717-15221

## Scope

This chunk is a generated register-offset section for AMD DCE 12.0 display PHY register blocks. It contains only C preprocessor `#define` constants and address-block comments; there are no functions, types, runtime branches, or executable statements. The exported surface is a set of `mm...` register offset macros plus paired `..._BASE_IDX` macros used by downstream register-access code.

The range starts inside the `DCIO_UNIPHY1` reserved macro-control run and ends inside the `DCIO_UNIPHY6` reserved macro-control run. Complete repeated blocks for UNIPHY/COMBOPHY instances 2 through 5 are visible, plus complete COMBOPHY common/TX/PLL blocks for instance 1 and a partial UNIPHY6 block.

## APIs and Exported Macros

The chunk contributes 2,425 `#define` lines:

- 1,212 register offset macros, usually named `mm<block>_<register>`, such as `mmDC_COMBOPHYTXREGS3_CMD_BUS_TX_CONTROL_LANE0`.
- 1,213 base-index metadata macros named `<offset_macro>_BASE_IDX`, all with value `2`.
- The extra base-index count is caused by line 12717, which is `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX`; its paired offset macro is just before the chunk.

Visible address blocks:

- `dce_dc_dc_combophycmregs1_dispdec`, base `0x320`, lines 12858-12893: `COMMON_FUSE1..3`, common TX/control/reset/calibration registers, and `COMMON_DISP_RFU1..7`.
- `dce_dc_dc_combophytxregs1_dispdec`, base `0x320`, lines 12894-13025: per-lane TX controls for lanes 0-3.
- `dce_dc_dc_combophypllregs1_dispdec`, base `0x320`, lines 13026-13053: PLL frequency, bandwidth, calibration, loop, regulator, observe, and DFT output registers.
- `dce_dc_dcio_uniphy2_dispdec`, base `0x640`, lines 13054-13377: `UNIPHY_MACRO_CNTL_RESERVED0..159`.
- `dce_dc_dc_combophycmregs2_dispdec`, `dce_dc_dc_combophytxregs2_dispdec`, and `dce_dc_dc_combophypllregs2_dispdec`, base `0x640`, lines 13378-13573.
- `dce_dc_dcio_uniphy3_dispdec`, base `0x960`, lines 13574-13897: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs3_dispdec`, `dce_dc_dc_combophytxregs3_dispdec`, and `dce_dc_dc_combophypllregs3_dispdec`, base `0x960`, lines 13898-14093.
- `dce_dc_dcio_uniphy4_dispdec`, base `0xc80`, lines 14094-14417: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs4_dispdec`, `dce_dc_dc_combophytxregs4_dispdec`, and `dce_dc_dc_combophypllregs4_dispdec`, base `0xc80`, lines 14418-14613.
- `dce_dc_dcio_uniphy5_dispdec`, base `0xfa0`, lines 14614-14937: `RESERVED0..159`.
- `dce_dc_dc_combophycmregs5_dispdec`, `dce_dc_dc_combophytxregs5_dispdec`, and `dce_dc_dc_combophypllregs5_dispdec`, base `0xfa0`, lines 14938-15133.
- `dce_dc_dcio_uniphy6_dispdec`, base `0x12c0`, lines 15134-15221: partial `RESERVED0..42`.

The COMBOPHY TX blocks have a stable per-instance shape: each instance exports lane 0 through lane 3, and each lane exports `CMD_BUS_TX_CONTROL`, `MARGIN_DEEMPH`, `CMD_BUS_GLOBAL_FOR_TX`, and `TX_DISP_RFU0..12`. The COMBOPHY PLL blocks have a stable 12-register shape: `FREQ_CTRL0..3`, `BW_CTRL_COARSE`, `BW_CTRL_FINE`, `CAL_CTRL`, `LOOP_CTRL`, `VREG_CFG`, `OBSERVE0`, `OBSERVE1`, and `DFT_OUT`.

## Control Flow

There is no executable control flow. The only ordering is declarative:

1. Continuation of UNIPHY1 reserved register aliases.
2. COMBOPHY common, TX, and PLL aliases for instance 1.
3. Full repeated groups for instances 2, 3, 4, and 5: UNIPHY reserved aliases followed by COMBOPHY common/TX/PLL aliases at the same base address.
4. Start of UNIPHY6 reserved aliases.

Downstream code controls behavior by selecting these constants in register read/write macros. This chunk itself does not decide which display PHY, lane, PLL, or reserved register is accessed.

## State and Data Model

The state represented here is static hardware address metadata:

- Offset values progress in contiguous hexadecimal ranges. For example, `UNIPHY2_RESERVED0..159` spans `0x22ce..0x236d`, and `COMBOPHYTXREGS5` spans `0x2546..0x2585`.
- Every visible complete register macro has an associated `_BASE_IDX` value of `2`, indicating the register base aperture/index expected by the AMD register-access layer.
- Several named COMBOPHY aliases share offset values with UNIPHY reserved aliases at the same instance base. For example, `mmDCIO_UNIPHY2_UNIPHY_MACRO_CNTL_RESERVED0` and `mmDC_COMBOPHYCMREGS2_COMMON_FUSE1` both resolve to `0x22ce`. This appears intentional: reserved UNIPHY macro-control slots are also exposed through more semantic COMBOPHY common/TX/PLL names.

## Dependencies

Visible dependencies are convention-based rather than include-based:

- Consumers must use the generated `mm...` macro names exactly; there is no type safety or namespace isolation beyond macro naming.
- Consumers must pair register offsets with the corresponding `_BASE_IDX` value where the AMDGPU/DC register access macros require a base index.
- Bit masks, shifts, and field meanings are not present in this offset header slice. They are expected to come from sibling generated register headers or from display driver code that knows these register layouts.
- The address-block comments and base-address comments are metadata for readers/generation provenance; the C preprocessor does not use them.

## Risks

- Because this is macro-only generated hardware metadata, a wrong numeric offset or missing `_BASE_IDX` silently redirects MMIO access at compile time. There is no local runtime guard.
- The repeated structure is easy to edit incorrectly by hand. Instance numbers, lane numbers, and offset progressions must remain synchronized.
- The aliasing between `DCIO_UNIPHYn_UNIPHY_MACRO_CNTL_RESERVED*` and `DC_COMBOPHY*REGSn_*` can confuse audits: the same numeric offset may have both a reserved-style name and a semantic COMBOPHY name.
- The chunk boundary creates an orphan `_BASE_IDX` at the start. Any chunk-local validator that expects strict offset/base-index pairs would report a false mismatch unless it accounts for the previous chunk.
- The chunk ends before the full UNIPHY6 reserved range is visible, so this chunk alone cannot verify whether `UNIPHY6_RESERVED43..159` and later COMBOPHY6 aliases remain consistent.

## Unresolved Cross-Chunk References

- The offset macro for `mmDCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED90_BASE_IDX` is immediately before line 12717. The visible continuation then covers `UNIPHY1_RESERVED91..159`.
- The address-block header and earlier `UNIPHY1_RESERVED0..90` definitions are in a previous chunk, so this report cannot fully validate the UNIPHY1 block shape.
- `DCIO_UNIPHY6` continues after line 15221 with `UNIPHY_MACRO_CNTL_RESERVED43` and later entries. The rest of UNIPHY6, plus any COMBOPHY6 common/TX/PLL blocks, belong to a later chunk.
- Field-level definitions for these offsets are outside this chunk; any final merged report should correlate these offset names with the corresponding mask/shift headers if those files are part of the larger research scope.


### chunk_8d2ec6e4b1be_0007 lines 15222-17824

# Chunk Research: chunk_8d2ec6e4b1be_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 15222-17824

## Scope

This chunk is part of a generated AMD DCE 12.0 register-offset header. It contributes C preprocessor APIs only: `#define` constants for memory-mapped register offsets and paired `_BASE_IDX` routing indices. There are no functions, structs, executable branches, local variables, or runtime control flow in this range.

The range starts in the middle of the `dce_dc_dcio_uniphy6_dispdec` address block, at `mmDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED43`, and ends in the middle of the `azf0inputendpoint4_inputendpointind` block after the first three input-endpoint indirect offsets.

## API Surface

The exported API is a large macro namespace used by DCE/DCE120 display and audio code through register access helpers such as `RREG32`, `WREG32`, `REG_GET`, `REG_SET`, and generated register tables. Most `mm*` macros represent direct register offsets, while `ix*` macros represent indirect index-space offsets for Azalia stream and endpoint blocks.

Major macro families visible in this chunk:

- `mmDCIO_UNIPHY6_UNIPHY_MACRO_CNTL_RESERVED43` through `RESERVED159`, all with `_BASE_IDX 2`. This is a continuation of a prior `UNIPHY6` block.
- `mmDC_COMBOPHYCMREGS6_*`, `mmDC_COMBOPHYTXREGS6_*`, and `mmDC_COMBOPHYPLLREGS6_*` for Combo PHY common, per-lane TX, PLL, fuse, calibration, margin/de-emphasis, observe, and DFT offsets.
- `mmDCIO_UNIPHY8_UNIPHY_MACRO_CNTL_RESERVED0` through the rest of the `UNIPHY8` reserved macro-control range, with `_BASE_IDX 2`.
- `mmDC_COMBOPHYCMREGS8_*`, `mmDC_COMBOPHYTXREGS8_*`, and `mmDC_COMBOPHYPLLREGS8_*`, mirroring the Combo PHY 6 register shape for another PHY instance.
- `mmDSI0_*` and `mmDSI1_*` for DSI display, video mode, command mode, DMA, readback, trigger, reset, lane CRC, timer, PHY timing, BIST, interrupt, FIFO, TE, status, and power-control offsets.
- `mmDPRX_SD0_*` and `mmDPRX_SD1_*` for DisplayPort receiver stream-decode control, MSA/VBID state, stream timing, MSE, pixel format, received-status, line-number capture, deframing errors, SDP/audio metadata, measured totals, and counters.
- `mmDC_PERFMON10_*` for a display perfmon counter instance.
- `mmZCAL_*` for impedance/calibration-related global controls and fuses.
- Commented-out VGA legacy aliases for memory page and indexed VGA registers. These are deliberately not active macros in this chunk.
- `mmAZALIA_*`, `mmAZENDPOINT_*`, `mmAZROOT_*`, `mmCORB_*`, `mmRIRB_*`, `mmDMA_*`, `mmWALL_CLOCK_*`, `mmRESPONSE_*`, and `mmIMMEDIATE_*` for the Azalia/HDA controller root, command/response rings, DMA, wall clock, response, and immediate-command interfaces.
- `mmAZSTREAM0_*` through `mmAZSTREAM7_*` for Azalia output stream descriptors. Each stream repeats control/status, link-position, cyclic-buffer length, last-valid index, FIFO size/format aliases, BDL lower/upper pointers, and an LPIB alias.
- `ixAZF0STREAM0_*` through `ixAZF0STREAM15_*` for indirect Azalia FIFO/latency counters.
- `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*` for output endpoint converter and pin-control registers, including audio widget capabilities, stream formats, channel/stream ID, GTC embedding, audio descriptors, sink info, hot-plug control, codec status overrides, LPIB, coding type, format-change, keepalive, and audio enable/interrupt status.
- `ixAZF0INPUTENDPOINT0_*` through the beginning of `ixAZF0INPUTENDPOINT4_*` for input endpoint converter and pin-control registers.

## Address Blocks

Visible block boundaries and their roles:

- Lines 15222-15457: continuation of `UNIPHY6` reserved macro-control offsets from the previous chunk.
- Lines 15458-15653: `COMBOPHY6` common, TX-lane, and PLL registers.
- Lines 15654-16173: `UNIPHY8` plus `COMBOPHY8` common, TX-lane, and PLL registers.
- Lines 16174-16473: two DSI controller instances, `DSI0` and `DSI1`, with identical register shapes and separate offset ranges.
- Lines 16474-16665: two DPRX stream-decoder instances, `DPRX_SD0` and `DPRX_SD1`, with identical register shapes and separate offset ranges.
- Lines 16666-16697: `DC_PERFMON10` and `ZCAL` direct-register blocks.
- Lines 16698-16735: VGA address-block comments only; the `#define` lines are commented out.
- Lines 16736-16967: Azalia controller direct-register blocks, including root/controller state and eight output streams.
- Lines 16968-17111: Azalia F0 stream indirect blocks 0-15, each exposing FIFO and latency counter indices.
- Lines 17112-17711: Azalia F0 output endpoint indirect blocks 0-7.
- Lines 17712-17824: Azalia F0 input endpoint indirect blocks 0-4, with endpoint 4 continuing into the next chunk.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is external and data-driven: including C files select one of these macros and pass the offset/base-index pair to AMDGPU display register access helpers. Direct `mm*` offsets are consumed through MMIO helpers, while indirect `ix*` offsets are used by code that first writes an endpoint or stream index register and then reads or writes the paired data register.

The repeated instance numbering controls external iteration patterns. Driver code can map logical PHY, DSI, DPRX, Azalia stream, or codec endpoint indices to these macro names through generated tables or instance-specific register lists.

## State

This header does not own runtime state. It describes hardware state locations:

- PHY state: lane power management, TX control, margin/de-emphasis, PLL frequency/bandwidth/calibration, observe, DFT, and reserved macro-control slots.
- DSI state: controller status, video/command mode setup, DMA command/data location, readback data/type, trigger/reset controls, lane CRC/error/timer state, PHY timing, BIST, interrupts, FIFO, TE, lane status, and memory power control.
- DPRX state: stream enable/control, MSA/VBID, current line, display timer snapshots, MSE state, received-status toggles, line-number captures, deframing and FIFO errors, SDP/audio metadata, and measured totals.
- Perfmon/ZCAL state: counter registers and calibration/fuse locations.
- Azalia state: controller global registers, CORB/RIRB rings, stream descriptor state, DMA positions, wall clock, immediate command/response interfaces, FIFO/latency counters, output endpoint audio descriptors, sink/hotplug state, and input endpoint status/infoframe controls.

The `_BASE_IDX` values are part of the addressing state contract. In this chunk, most display-core direct registers use base index `2`, Azalia controller direct registers mostly use base index `0`, some stream link-position aliases use base index `1`, and indirect `ix*` constants do not have `_BASE_IDX` companions because they are offsets inside an indexed register space.

## Dependencies

This chunk depends on the rest of `dce_12_0_offset.h` for complete generated namespace continuity and on `dce_12_0_sh_mask.h` for field masks/shifts that give semantic bit layout to these offsets. It is included by DCE120 display code such as timing generator, IRQ service, hardware sequencing, GPIO translation/factory, resource setup, and some AMDGPU core paths.

The Azalia direct and indirect offsets line up with older DCE access patterns that write `mmAZALIA_F0_CODEC_ENDPOINT_INDEX` and read/write `mmAZALIA_F0_CODEC_ENDPOINT_DATA`; those index/data macros are outside this line range, so endpoint `ix*` constants in this chunk are only usable when paired with the codec endpoint indirect-access registers defined elsewhere.

The generated names also need consistency with corresponding ASIC register specifications and with neighboring AMD register headers (`dce_10_0_*`, `dce_11_*`, `dcn_*`) that expose similar Azalia and display-controller register names for other hardware generations.

## Risks

- Offset corruption risk is high despite the file being declarative: a wrong numeric offset or `_BASE_IDX` can redirect MMIO to the wrong display, PHY, DSI, DPRX, audio, or perfmon register.
- The chunk contains many repeated instance blocks. Copy/generation mistakes can be hard to detect because names differ only by instance numbers (`6`, `8`, `0`, `1`, stream/endpoint indices) and offsets often progress monotonically.
- Several active offsets are named `RESERVED` or `RFU`. External code should treat them as hardware-defined placeholders unless bit semantics are known from the matching mask header or ASIC spec.
- Some aliases intentionally share the same numeric offset, such as Azalia stream FIFO size and format registers. Naive duplicate-offset validation could flag these as errors even when the hardware exposes overlapping views.
- The commented VGA definitions are not exported macros. Code depending on `mmVGA_*` names from this block would not compile unless those names are defined elsewhere.
- `ix*` endpoint and stream offsets are not direct MMIO addresses. Using them with direct MMIO helpers instead of the appropriate indirect index/data path would address the wrong location.

## Unresolved Cross-Chunk References

- The `UNIPHY6` address block begins before line 15222. Earlier reserved entries and the active block comment are in the previous chunk.
- `UNIPHY8` and `COMBOPHY8` blocks likely mirror earlier `UNIPHY`/`COMBOPHY` instances not visible in this chunk; whole-file synthesis should compare instance numbering and offset spacing across chunks.
- Field-level meanings for all registers in this chunk are unresolved here and must be resolved from `dce_12_0_sh_mask.h` or hardware documentation.
- The Azalia codec endpoint index/data direct registers required to use the `ixAZF0ENDPOINT*` and `ixAZF0INPUTENDPOINT*` constants are defined outside this range.
- The `azf0inputendpoint4_inputendpointind` block continues after line 17824, and input endpoints 5+ are not visible in this chunk.
- File prologue guards, generated-file provenance, and any include guard termination are outside this chunk.


### chunk_35f5bd5001c0_0008 lines 17825-18209

# Chunk Research: chunk_35f5bd5001c0_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`
Line range: 17825-18209

## Scope

This chunk is the final slice of the generated DCE 12.0 register-offset header. It contains preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements. The slice starts inside the `azf0inputendpoint4_inputendpointind` block, covers the complete `azf0inputendpoint5`, `azf0inputendpoint6`, `azf0inputendpoint7`, `f2codecind`, audio descriptor/sink/CRC, and legacy VGA indirect blocks, then closes the file-level include guard with `#endif`.

The visible constants are `ix*` indirect-register offsets. They name register indices within address blocks whose visible comments all report base address `0x0`; the actual hardware access path is supplied by consumers of this header and by neighboring register accessor infrastructure outside this chunk.

## APIs And Constants Defined

The chunk defines 326 `#define` constants. These macros are the exported interface of this slice because downstream AMDGPU/DCE code includes this header and uses the names as compile-time register indices.

Visible groups include:

- The tail of `AZF0INPUTENDPOINT4`, starting at `ixAZF0INPUTENDPOINT4_AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER` and continuing through input-pin status/infoframe offsets.
- Complete `AZF0INPUTENDPOINT5`, `AZF0INPUTENDPOINT6`, and `AZF0INPUTENDPOINT7` groups, each repeating the same converter and input-pin offset pattern: converter widget capabilities, converter format, stream ID, digital converter, supported formats/rates, pin capabilities, unsolicited response, pin sense, widget control, multichannel controls, HBR, channel allocation, hot-plug control, LPIB snapshot/LPIB/timer, input status, and infoframe.
- The `AZALIA_F2_CODEC_*` function-2 codec block, including root/function parameters, converter controls, pin controls, audio descriptors, multichannel enables, channel-status overrides, LPIB/status fields, input converter/pin controls, and input-pin channel-status registers.
- `ixAUDIO_DESCRIPTOR0` through `ixAUDIO_DESCRIPTOR13` for indexed audio descriptor entries.
- Sink-info registers such as manufacturer/product IDs, sink description length, port IDs, and `ixSINK_DESCRIPTION0` through `ixSINK_DESCRIPTION17`.
- Input and output CRC result registers for channels 0-7: `ixAZALIA_INPUT_CRC0_*`, `ixAZALIA_INPUT_CRC1_*`, `ixAZALIA_CRC0_*`, and `ixAZALIA_CRC1_*`.
- Legacy VGA indexed register names for sequencer (`ixSEQ00`-`ixSEQ04`), CRT controller (`ixCRT00`-`ixCRT18`, plus `ixCRT1E`, `ixCRT1F`, `ixCRT22`), graphics controller (`ixGRA00`-`ixGRA08`), and attribute controller (`ixATTR00`-`ixATTR14`).

One intentional alias is visible in the F2 codec pin block: `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR` and `ixAZALIA_F2_CODEC_PIN_CONTROL_AUDIO_DESCRIPTOR_DATA` both map to `0x3776`. This likely exposes the same indexed data register under both a logical descriptor name and a data-register name.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control-flow event is the closing `#endif` for `_dce_12_0_OFFSET_HEADER`, whose opening guard is at the beginning of the file outside this chunk.

Runtime control flow is indirect: C files that include this header pass these constants into AMD register read/write helper paths. The choice of which macro to use is made in those consumers; this range only supplies numeric register indices.

## State And Data Effects

The chunk mutates no runtime state. Its compile-time state effect is to populate the preprocessor namespace with DCE 12.0 register-offset names.

Because these are raw hardware register offsets, changing any value changes the address/index that later register accessors use. That can affect HDMI/DisplayPort audio configuration, input endpoint status reads, audio descriptor programming, CRC diagnostics, or legacy VGA register access depending on the consumer path.

The values are plain hexadecimal integer literals with no type suffixes. They rely on C integer constant semantics and are intended for use as small register index constants, not as storage-backed data.

## Dependencies

This chunk depends on file context before the requested range for:

- The copyright/license block.
- The include guard declaration, `#ifndef _dce_12_0_OFFSET_HEADER` and `#define _dce_12_0_OFFSET_HEADER`.
- The start of the `azf0inputendpoint4_inputendpointind` address block and its first three macros, which precede line 17825.

Consumers visible elsewhere in the AMD tree include `dce120_timing_generator.c`, `gmc_v9_0.c`, `dce120_hwseq.c`, `irq_service_dce120.c`, DCE 12.0 GPIO translation/factory code, and `dce120_resource.c`, all of which include `dce/dce_12_0_offset.h`. Actual read/write semantics depend on AMDGPU/DC register helper macros, base-index definitions, and companion mask/shift headers outside this chunk.

The naming and offsets mirror equivalent generated register headers for other DCE/DCN generations, so build correctness also depends on avoiding cross-generation macro/header mismatches.

## Risks And Invariants

- The chunk starts mid-block. Lines 17825-17845 are only the tail of `AZF0INPUTENDPOINT4`; the address-block comment and first three endpoint-4 macros are outside the requested slice.
- The file ends in this chunk. Removing or moving the final `#endif` would break the include guard for the whole header.
- Register names are the stable API. Renaming a macro can break compile-time consumers even if the numeric value stays unchanged.
- Numeric values are hardware contracts. A one-digit offset error can route reads/writes to the wrong indirect register and is unlikely to be caught by the C type system.
- Repeated endpoint groups must remain aligned. Endpoints 5-7 intentionally share the same per-endpoint offset pattern; accidental divergence should be treated as suspicious unless confirmed against the hardware register specification.
- The F2 codec block contains adjacent families with similar names, such as output pin controls versus input pin controls, and paired low/high channel-status or override entries. Mechanical edits risk swapping logically distinct registers.
- Several blocks are indexed arrays encoded as individually named macros (`AUDIO_DESCRIPTOR*`, `SINK_DESCRIPTION*`, CRC channel registers, VGA indexed registers). Adding/removing one name can break code that assumes contiguous register numbering.

## Unresolved Cross-Chunk References

- The start of the include guard and most earlier DCE 12.0 register-offset definitions are in preceding chunks.
- The beginning of `azf0inputendpoint4_inputendpointind` is outside this chunk, so this report cannot fully verify the endpoint-4 pattern.
- The generated source or hardware register database that produced these macros is not visible here.
- Companion field mask/shift definitions and register access helper macros are outside this range.
- Runtime consumers that read or write these offsets are outside this header chunk; this slice alone cannot prove which of the defined constants are actively used.

