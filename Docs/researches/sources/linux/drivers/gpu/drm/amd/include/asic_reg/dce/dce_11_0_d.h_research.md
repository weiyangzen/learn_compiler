# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2f4fcc8ab9b4_0001: lines 1-3029
- chunk_6aaba4d0b908_0002: lines 3030-6045
- chunk_1488fed55c70_0003: lines 6046-7658

## Synthesized Findings

### chunk_2f4fcc8ab9b4_0001 lines 1-3029

# Chunk Research: chunk_2f4fcc8ab9b4_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 1-3029

## Scope and Purpose

This chunk is the opening portion of the DCE 11.0 register-address header. It starts with the AMD copyright/license block and the `DCE_11_0_D_H` include guard, then exports preprocessor constants mapping display-engine register symbolic names to MMIO/register indices. The content is data-definition only: there are no C types, functions, inline helpers, expressions with side effects, or control-flow constructs.

The register names use two major prefixes:

- `mm...` for memory-mapped display register offsets used by AMDGPU register access macros.
- `ix...` for indexed debug/register selector values, visible here for DMIF, IDDCCIF, and DCIO debug paths.

Within lines 1-3029 there are 3004 `#define` entries. The dominant families are CRTC timing/status aliases, DCP/graphics/color/cursor aliases, DCIO/UNIPHY/DCRX/DPHY physical interface reserves, DCCG clocking registers, performance counters, DMIF/DVMM/MCIF/DCI memory-interface registers, and backlight/ABM controls.

## API Surface

This header's API is a compile-time macro namespace. Consumers include it to address DCE 11.0 hardware blocks by symbolic register name rather than by literal numeric offset. The chunk exposes:

- Power-gating and display front-end power-management registers near the start: `mmPIPE0_PG_CONFIG`, `mmPIPE*_PG_ENABLE`, `mmDCFEV0_PG_*`, `mmDCPG_INTERRUPT_*`, and `mmDC_PGFSM_*`.
- Backlight and adaptive backlight management registers: `mmBL1_PWM_*`, `mmDC_ABM1_*`, and ABM debug registers.
- Full CRTC0-CRTC5 aliases for timing, sync, trigger, status, snapshot, update-lock, test-pattern, CRC, static-screen, stereo, master-update, blank/color, vertical interrupt, GSL, and debug registers. Generic `mmCRTC_*` names are paired with per-instance names such as `mmCRTC0_CRTC_H_TOTAL` through `mmCRTC5_CRTC_H_TOTAL`.
- DAC control/status and CRC registers.
- DC performance-monitor aliases from `mmPERFCOUNTER_*` and `mmPERFMON_*` to `mmDC_PERFMON0...mmDC_PERFMON11_*`.
- DCCG display clock generator controls: write-command delay, global timer, deep sleep DTO, gate-disable controls, CAC status, audio DTO registers, soft reset, test debug, CPLL macro reserves, and PLL macro reserve aliases for `DCCG_PLL0` through `DCCG_PLL2`.
- DMIF/DVMM/MCIF/DCI memory/display interface controls: address config, arbitration, VMID, urgent overrides, indexed debug registers, max requests, DVMM PTE and fault registers, MCIF memory controls, RBBMIF timeout/status, DCI power and clock controls, and per-pipe DMIF buffer controls.
- DCIO and board/link I/O registers: generic DC pads, UNIPHY link/channel crossbar controls, impedance calibration, DVO, LVTMA power sequencing, backlight PWM, GPU timer, DCIO clock/debug/reset/test controls, DC GPIO groups for DDC, sync, HPD, power sequencing, I2C pads, and pad strength.
- UNIPHY, DCRX, and DPHY macro-control reserved register ranges. These are large sequential constant blocks used to preserve address coverage for PHY macro register spaces even when the semantic bit fields are not named here.
- DCP/graphics pipe registers for DCP0-DCP5: `mmGRPH_*`, `mmINPUT_GAMMA_CONTROL`, flip/update/address/pitch/tiling/request/filter controls, viewport and prescale controls, alpha/key/color-matrix controls, gamma/degamma/gamut controls, cursor registers, LUT registers, DCP CRC registers, and the beginning of DCP-local DVMM PTE aliases.

## Addressing Patterns

The chunk repeatedly defines a generic register name at the base instance and then six pipe-specific aliases:

- CRTC instances use offsets `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, and `0x45xx` for CRTC0-CRTC5. Example: `mmCRTC_H_TOTAL` and `mmCRTC0_CRTC_H_TOTAL` are both `0x1b80`, while CRTC1-CRTC5 use the corresponding per-pipe offsets.
- DCP instances use offsets `0x1axx`, `0x1cxx`, `0x1exx`, `0x40xx`, `0x42xx`, and `0x44xx` for DCP0-DCP5. Example: `mmGRPH_ENABLE` and `mmDCP0_GRPH_ENABLE` are both `0x1a00`.
- Performance monitors span a less uniform set of base offsets: low indices around `0x170` and `0x364`, CRTC/DCP-adjacent ranges around `0x18c8`, `0x1b24`, `0x1d24`, `0x1f24`, `0x4124`, `0x4324`, `0x4524`, `0x4724`, and high blocks at `0x59a0` and `0x5f68`.
- UNIPHY reserved aliases cover multiple instances with regular strides: `DCIO_UNIPHY0` starts at `0x48c0`, later instances continue at `0x48e0`, `0x4900`, `0x4920`, `0x4940`, `0x4960`, `0x4980`, `0x49c0`, and `0x49e0`.
- DCRX and DPHY reserved ranges are sequential address runs beginning at `0x5a84` and `0x5d98`, respectively.

These alias patterns are a core part of the API contract: driver code can select either a block-generic name for the first instance or a fully qualified per-pipe/per-block name for an explicit hardware instance.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow is limited to the include guard:

- `#ifndef DCE_11_0_D_H`
- `#define DCE_11_0_D_H`

The closing `#endif` is outside this chunk, near the end of the complete file. All operational behavior happens in downstream driver code that includes this file and writes/reads the defined register offsets.

## State Model

The only state represented here is hardware register address state:

- Each macro binds a symbolic register name to a numeric offset/index.
- Read/write behavior, reset values, bit layouts, and field masks are not defined here; those are expected in sibling generated headers, especially mask/shift headers for DCE 11.0.
- Per-instance aliases duplicate addresses intentionally. For example, a generic DCP or CRTC macro often equals the instance-0 macro.
- Reserved macro-control ranges expose addressable hardware slots without naming their semantic fields.

Because this is an address header, correctness depends on exact numeric values and stable names. A wrong constant can redirect a driver register access to a different hardware register.

## Dependencies and Integration

This chunk has no `#include` dependencies and does not depend on local types or functions. Its consumers depend on broader AMDGPU register-access infrastructure:

- AMDGPU/DC register read/write helpers use these `mm*` offsets when programming display hardware.
- Field-mask headers such as DCE 11.0 `_sh_mask` files are needed to interpret or update bit fields safely.
- ASIC register tables and generated offset headers for other display IP versions must remain consistent with this naming scheme so common driver code can use per-ASIC macro aliases.
- Indexed debug values such as `ixDMIF_DEBUG02_CORE0`, `ixIDDCCIF02_DBG_DCCIF_C`, and `ixDCIO_DEBUG*` are meaningful only with the corresponding indexed debug/data register access path.

## Risks and Edge Cases

- The file appears generated or mechanically derived from hardware register documentation. Manual edits risk breaking hardware access, especially where aliases intentionally share values.
- Generic names such as `mmCRTC_*`, `mmGRPH_*`, or `mmDC_LUT_*` refer to instance 0 in this chunk. Driver code must choose explicit instance macros or indexed access when operating on other pipes.
- Large reserved ranges (`PLL_MACRO_CNTL_RESERVED*`, `UNIPHY_MACRO_CNTL_RESERVED*`, `DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`) provide little semantic guidance. Misuse requires external hardware documentation or matching mask headers.
- The chunk includes many adjacent numeric sequences. Off-by-one generation errors would be hard to spot in review but could affect display bring-up, clocking, memory arbitration, link training, cursor, gamma, or CRC behavior.
- Address spaces are not monotonic across the whole chunk. Some CRTC registers after CRC return to earlier offsets for 3D/GSL controls, and families switch among low MMIO, display-pipe, DCIO, and high PHY ranges.
- The `mmDCP*` and `mmCRTC*` alias sets assume the DCE 11.0 six-pipe layout. Reusing these macros on a different ASIC generation would be unsafe unless the compatibility layer guarantees identical addresses.

## Unresolved Cross-Chunk References

- The include guard closure is outside this line range.
- The DCP/DVMM alias series continues immediately after line 3029: this chunk ends at `mmDCP1_DVMM_PTE_CONTROL`, while `mmDCP2_DVMM_PTE_CONTROL` through later DCP/DVMM, DCP debug, graphics flip-rate, stereo, and additional plane/color registers continue in the next chunk.
- Field masks, shifts, reset values, and semantic bit definitions are not visible here and must be resolved from sibling register mask headers or later generated documentation.
- Downstream call sites that consume these constants are outside this header; this chunk alone cannot show which registers are actively used by the Linux AMDGPU display driver.


### chunk_6aaba4d0b908_0002 lines 3030-6045

# Chunk Research: chunk_6aaba4d0b908_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 3030-6045

## Scope

This chunk is a declarative register-address slice from the AMD DCE 11.0 ASIC register header. It contains only preprocessor constants, almost all in the `mm*` memory-mapped register namespace plus several `ix*` indexed-register constants near the end. There are no functions, structs, or executable statements.

The slice starts mid-family at `mmDCP2_DVMM_PTE_CONTROL`, after the generic, DCP0, and DCP1 aliases were defined in the previous chunk, and ends mid-family at `ixCRT0F`, with additional CRT, graphics, attribute, and VGA registers continuing in the next chunk.

## APIs Defined In This Chunk

The public API surface is the set of C preprocessor macros consumed by AMDGPU display code through register access helpers. Each macro maps a symbolic register name to a numeric DCE 11.0 register offset.

- DCP/graphics plane registers, lines 3030-3376: completes `DVMM_PTE_CONTROL` aliases for DCP2-DCP5, then defines DCP CRC, PTE arbitration, debug, flip-rate, GSL, stereo flip, hardware rotation, XDMA underflow, regamma LUT/control, alpha control, and surface-counter registers. Most families have one generic `mmDCP_*`, `mmGRPH_*`, `mmREGAMMA_*`, or similar alias at the DCP0 address and per-instance aliases `mmDCP0_*` through `mmDCP5_*`.
- DIG/HDMI/AFMT/TMDS encoder registers, lines 3377-4276: defines digital front-end, CRC, test-pattern, FIFO, prescale, scaler, HDMI control/status, AFMT audio/infoframe, TMDS control/sync, DIG mode/clock/lane/debug, and DIG front-end debug registers. These use a generic alias and per-DIG instance aliases `mmDIG0_*` through `mmDIG8_*`.
- DMCU and host/uC communication registers, lines 4277-4336: defines display microcontroller control/status, firmware address/checksum, ERAM/IRAM access, interrupt masks/statuses/selectors, master/slave communication mailboxes, performance-monitor interrupt routing, and DPRX interrupt routing registers.
- DP and AUX registers, lines 4337-5076: defines DisplayPort link, stream, MSA, timing, secondary stream, stuffing, training, DPHY, AUX, interrupt, debug, and DPCD-style indexed aliases. Per-link aliases are mostly `mmDP0_*` through `mmDP8_*`; `mmDP7_DP_DPHY_FAST_TRAINING_STATUS` is visibly absent from the otherwise repeated DP instance matrix.
- DVO and FBC registers, lines 5077-5124: defines DVO enable/source/output/sync/memory-register constants and frame-buffer-compression control/status/indirection tags.
- FMT registers, lines 5125-5275: defines formatter bit depth, control, dithering, clamping, dynamic expansion, CRC, debug, and indexed debug constants. Formatter aliases cover `mmFMT0_*` through `mmFMT5_*`.
- LB/MVP/LBV registers, lines 5276-5591: defines line-buffer format, memory, vline/vblank, sync reset, keyer, debug, data-format, and memory test registers for `mmLB0_*` through `mmLB5_*`; also defines multi-view plane and LBV registers plus MVP debug indexes.
- SCL and SCLV registers, lines 5592-5862: defines scaler coefficient RAM, tap/mode/control, bypass, replicate, automatic mode, horizontal/vertical filter ratios and init values, viewport, overscan, mode-change detection, debug, and test-debug registers. `mmSCL0_*` through `mmSCL5_*` mirror the main SCL block; `mmSCLV_*` provides a separate video/scaler variant at the 0x4670 range, including luma/chroma viewport and chroma filter aliases.
- Color-management registers, lines 5863-5941: defines color-management update, input/output CSC coefficient registers, prescale, denorm clamp, gamma correction LUT/PWL region registers, FIFO error registers, input-gamma LUT programming, bandwidth offsets, and debug/test-debug constants.
- UNP registers, lines 5942-6001: defines unpacker graphics enable/control, luma/chroma surface addresses, pitch, offsets, viewport extents, update, in-use addresses, DVMM PTE control/arbitration, interrupts, flip/CRC, rotation, debug, and test-debug registers.
- Legacy VGA and indexed constants, lines 6002-6045: begins the VGA register alias region with general, feature-control, status, DAC, sequencer, and CRTC index/data ports, plus `ixSEQ00`-`ixSEQ04` and `ixCRT00`-`ixCRT0F`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is normal preprocessor substitution: code that includes this header can pass a macro such as `mmDP0_DP_LINK_CNTL` or `mmSCL3_SCL_MODE` into AMDGPU register read/write macros, where the integer value becomes the hardware register offset.

The repeated generic-plus-instance pattern is important for downstream control flow outside this file. Driver code can either address a known instance directly through an instance-specific macro, or use generic register-list code that relies on separately defined instance mappings and offsets in sibling headers.

## State

The chunk describes hardware state rather than owning software state. The constants point to stateful DCE display blocks:

- DCP state for graphics surfaces, CRC capture, regamma tables, DVMM/PTE behavior, rotation, underflow detection, and debug access.
- Encoder state for DIG/HDMI/AFMT/TMDS/DP link setup, stream timing, audio/infoframe packets, training, test patterns, FIFO/debug status, and AUX transactions.
- DMCU state for firmware memory, interrupt routing, host/uC command mailboxes, and performance/DPRX events.
- Pipe state for FMT, LB, MVP, SCL, SCLV, color management, and UNP blocks, including LUTs, coefficient RAMs, CSC matrices, gamma/PWL tables, surface addresses, viewport dimensions, and interrupt/debug status.
- Legacy VGA indexed state through CRTC, sequencer, DAC, and general/status aliases.

Several macro names alias the same numeric address intentionally. For example, generic block names often equal instance 0, and VGA read/write/index/data aliases share port offsets. Consumers must interpret the same offset according to the selected hardware block and access path.

## Dependencies

This header depends on the broader AMDGPU register-header convention:

- Sibling generated headers, especially `dce_11_0_sh_mask.h` and related offset/index headers, provide bit masks, shifts, base-index metadata, or register-field definitions used with these `mm*` constants.
- AMDGPU display register helpers and macros such as register read/modify/write wrappers consume these symbolic offsets; this file does not define those helpers.
- The numeric values are hardware ABI for DCE 11.0 ASICs. They must match the silicon register map and the generated naming scheme expected by the rest of `drivers/gpu/drm/amd`.
- This chunk relies on adjacent chunks for complete families: the DCP `DVMM_PTE_CONTROL` family begins before line 3030, and the legacy VGA indexed-register family continues after line 6045.

## Risks

- Off-by-one or missing instance aliases can silently program the wrong display engine. The repeated blocks are mechanically patterned, but some families are not perfectly rectangular, such as the visible absence of one DP7 fast-training-status alias.
- Generic aliases usually point to instance 0. Code that assumes a generic macro is instance-independent can accidentally touch only DCP0, DIG0, DP0, FMT0, LB0, or SCL0.
- Several registers are write-sensitive hardware controls or indirect-index/data pairs, including LUTs, coefficient RAMs, DMCU RAM access, AUX, and legacy VGA ports. Incorrect ordering by consumers can corrupt display state even though this header itself has no logic.
- The chunk contains intentional address sharing and non-monotonic ordering, such as `mmUNP_PIPE_OUTSTANDING_REQUEST_LIMIT` appearing before lower-valued UNP registers and VGA aliases sharing offsets. Automated validators should not treat duplicate or out-of-order values as automatically erroneous.
- Because the file is generated-style hardware data, hand edits are high risk. A typo in either the macro name or address compiles cleanly but can cause runtime display failures.

## Unresolved Cross-Chunk References

- Lines before 3030 define the start of DCP color/LUT/CRC and `DVMM_PTE_CONTROL` aliases; this chunk begins after `mmDCP0_DVMM_PTE_CONTROL` and `mmDCP1_DVMM_PTE_CONTROL`.
- Lines after 6045 continue the legacy CRT index list and add graphics-controller, attribute-controller, and further VGA control registers. Any full report should merge this chunk with the following VGA continuation to describe that legacy register set completely.
- Bit meanings for all registers are outside this `_d.h` address header and must be resolved through the matching `_sh_mask.h` file or hardware documentation.
- Call-site behavior, locking, sequencing, and power/display-pipe ownership are not visible here; they are determined by AMDGPU display code that includes these constants.


### chunk_1488fed55c70_0003 lines 6046-7658

# Chunk Research: chunk_1488fed55c70_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 6046-7658

## Scope and Role

This chunk is the final slice of the AMD DCE 11.0 register-address header. It contains only C preprocessor constants and the closing include guard for `DCE_11_0_D_H`; there are no functions, structs, enums, runtime branches, or storage definitions in this range.

The visible macros map symbolic register names to MMIO or indexed-register offsets for legacy VGA/CRT state, display PLL and physical-layer controls, DMIF/DPG arbitration, Azalia/HD-audio blocks, blending, writeback/conversion, display controller front-end support, hot-plug/I2C/display interrupts, virtual pipe timing, and XDMA master/slave paths. This header is an address namespace consumed by AMDGPU display code and by companion bitfield headers that define masks and shifts for the same registers.

## Visible API Surface

- Legacy VGA and indexed VGA state is exposed through `ixCRT*`, `ixGRA*`, `ixATTR*`, `mmGRPH8_IDX`, `mmGRPH8_DATA`, `mmATTRX`, `mmATTRDW`, `mmATTRDR`, and `mmVGA_*` constants. Several access aliases deliberately share one address, such as `mmATTRX`, `mmATTRDW`, and `mmATTRDR` at `0xf0`, or `mmGRPH8_IDX` and `mmGRPH8_DATA` at `0xf3`.
- Per-pipe VGA control aliases `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL` provide display-pipe-specific VGA routing/control offsets.
- Display PHY and PLL registers are represented by generic names such as `mmPLL_REF_DIV`, `mmPLL_FB_DIV`, `mmPLL_POST_DIV`, `mmPLL_CNTL`, `mmDISPPLL_BG_CNTL`, and `mmPPLL_*`, plus explicit `mmBPHYC_PLL0_*`, `mmBPHYC_PLL1_*`, and `mmBPHYC_PLL2_*` aliases.
- UNIPHY transmitter and PHY-lane programming is exposed by `mmUNIPHY_*` generic macros and `mmBPHYC_UNIPHY0_*` through `mmBPHYC_UNIPHY8_*` instance macros. The visible set covers TX controls, power, PLL feedback/control/spread-spectrum, synchronization, analog BIST, TMDS/DP-related `TMDP_REG*`, test-pattern generator, seed, and debug registers.
- DMIF/DPG pipe arbitration macros include generic `mmDPG_*` offsets and pipe-group aliases `mmDMIF_PG0_*` through `mmDMIF_PG5_*`. The covered state includes arbitration controls, watermark masks, urgency, DPM, stutter, NB P-state change, repeater programming, debug registers, pre-processing check control, and test debug index/data.
- Virtual DPG registers are split into `mmDPGV0_*` and `mmDPGV1_*`, followed by indexed debug selectors `ixDPGV*`. These define the virtual display pipe arbitration/debug surface separately from the six regular DMIF pipe groups.
- Azalia/HD-audio register space appears in three forms: indexed codec-node selectors (`ixAZALIA_F2_*`), direct MMIO controller/function registers (`mmAZALIA_*`, `mmAZALIA_F0_*`, `mmAZROOT_*`, `mmAZENDPOINT_*`), and replicated stream/endpoint aliases (`mmAZF0STREAM*`, `mmAZF0ENDPOINT*`, `mmAZF0INPUTENDPOINT*`).
- Generic HD-audio controller registers without the `AZALIA_` prefix include `mmGLOBAL_CAPABILITIES`, `mmGLOBAL_CONTROL`, `mmINTERRUPT_CONTROL`, CORB/RIRB registers, immediate command/response registers, DMA-position registers, and stream descriptor registers. These names collide with a generic-looking namespace and rely on include context to avoid ambiguity.
- Blend stage register macros include six physical instances `mmBLND0_*` through `mmBLND5_*` and a generic `mmBLND_*` alias for control, update, underflow interrupt, vertical update lock, update status, debug, and test-debug access.
- Writeback and color conversion state appears as `mmWB_*` and `mmCNV_*`, covering enable/configuration, conversion mode/window/source size, CSC matrix coefficients, rounding offsets, clamps, CRC test outputs, debug controls, soft reset, and converter test debug index/data.
- Display front-end macros include six `mmDCFE0_*` through `mmDCFE5_*` instances for clock control, soft reset, debug config, memory power control/status, and misc state, plus a virtual/front-end video group `mmDCFEV_*` with DMIFV and memory-power controls.
- Display common control includes HPD interrupt/control/fast-train/toggle-filter registers for HPD0-HPD5, DCO scratch/memory/clock/reset/power-management/test-debug registers, display interrupt status continuation registers, DP debug, DIG soft resets, DC I2C/DDC registers, and generic I2C registers.
- Virtual blender and virtual CRTC timing macros include `mmBLNDV_*` and `mmCRTCV_*`. `mmCRTCV_*` covers timing totals/sync/blanking, count/status/snapshot, stereo, update locks, in-band MVP controls, colors, vertical interrupt positions, CRC windows/data, static-screen control, GSL, 3D structure, and test-debug registers.
- XDMA register macros cover global XDMA state, power/debug/status, master configuration, six replicated master pipes, slave global controls, and six slave channels. Pipe/channel aliases follow regular strides: master pipe aliases use `0x400`, `0x410`, ... `0x450`, while slave channels use `0x470`, `0x478`, ... `0x498`.

## Control Flow and Preprocessor Behavior

- Runtime control flow is absent. This chunk contributes compile-time integer constants that become operands to register access macros or table initializers elsewhere in the driver.
- The only visible preprocessor control-flow action is the final `#endif /* DCE_11_0_D_H */`, closing an include guard that begins in an earlier chunk.
- Many register families use a two-level addressing idiom: a generic macro names the first instance, and instance-specific macros name each physical pipe/link/channel. Consumers can either program fixed register names or construct per-instance register tables.
- Several blocks intentionally define multiple semantic names to the same offset. Examples include index/data aliases, read/write views of a shared register, packed subregister names, and direct aliases for instance zero. These duplicate values are part of the hardware ABI, not duplicate code.
- Indexed `ix*` names define secondary selector values used through an index/data register pair, while `mm*` names define direct MMIO register offsets. Mixing these access paths would be a caller bug; the header itself does not enforce the distinction.

## State Model

- The state represented by this chunk is hardware state, not software-owned state. Each macro is a stable numeric address for a register or indexed subregister in the DCE 11.0 display/audio/XDMA register map.
- Repeated display-pipe register banks use consistent base offsets: regular display pipes appear at `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, and `0x45xx` for pipe-like instances, matching visible DMIF, BLND, and DCFE patterns.
- BPHYC PLL state has three PLL instances in the `0x1700`, `0x172a`, and `0x1754` neighborhoods. Generic PLL macros alias PLL0, while `mmBPHYC_PLL1_*` and `mmBPHYC_PLL2_*` expose the shifted instances.
- BPHYC UNIPHY state has nine visible instances. UNIPHY0 starts at `0x48c0`, UNIPHY1 at `0x48e0`, UNIPHY2 at `0x4900`, UNIPHY3 at `0x4920`, UNIPHY4 at `0x4940`, UNIPHY5 at `0x4960`, UNIPHY6 at `0x4980`, UNIPHY7 at `0x49c0`, and UNIPHY8 at `0x49e0`, with a mostly regular per-register offset layout.
- Azalia state spans direct controller registers, F0 codec-function registers, F2 indexed codec verbs, output/input stream descriptor state, endpoint data windows, CRC controls, GTC offsets, sink/audio-descriptor metadata, and power/clock-gating controls.
- Virtual display state is grouped under `DPGV`, `DCFEV`, `BLNDV`, and `CRTCV`, indicating separate register windows for virtual or video-oriented display paths alongside the six regular pipes.
- XDMA state is split into global interface/power/debug registers, master-side memory/remote-surface/channel-start/cache/performance state, and slave-side urgent/latency/remote-address/channel state.

## Dependencies and Integration Points

- This header depends on consumers including it in a DCE 11.0 ASIC register context. It does not include helper headers in this chunk, but the symbolic names are normally paired with generated shift/mask headers for field-level programming.
- Register access depends on AMDGPU/DRM display helpers that interpret `mm*` values as MMIO offsets and `ix*` values as indexed-register selectors. The visible chunk does not define the read/write macros.
- The address families align with hardware blocks managed elsewhere: VGA disable/routing code, clock/PLL programming, PHY/UNIPHY link training, DMIF watermarks and power management, HD-audio/HDMI/DP audio setup, HPD interrupt handling, I2C/DDC/EDID access, CRTC timing programming, blending/writeback/conversion, and XDMA transport.
- The replicated instance macros are likely consumed by register tables in display resource code. The generic aliases provide compatibility for code paths that operate on instance zero or manually add offsets.
- Because this is the tail of the file, the include guard closure depends on earlier chunks for the opening guard, file banner, and earlier register families.

## Risks and Invariants

- Numeric correctness is the main invariant. A single wrong hex literal silently redirects register access to the wrong hardware register and can cause display bring-up failures, audio failures, hangs, bad power management, or misleading debug reads.
- Duplicate offsets are intentional in several places. Deduplication or automated "cleanup" based only on value equality would break semantic access names such as read/write aliases, index/data windows, and instance-zero aliases.
- Generic macros often alias instance zero. Code that assumes a generic macro applies to every instance must still use the explicit per-instance macro or a validated offset table for nonzero pipes.
- `ix*` indexed selector constants and `mm*` MMIO constants are interleaved. Callers must preserve the access method; using an indexed selector as an MMIO offset, or an MMIO offset through an index/data window, would target unrelated state.
- The chunk includes broad names such as `mmGLOBAL_CONTROL`, `mmINTERRUPT_STATUS`, and `mmDMA_POSITION_LOWER_BASE_ADDRESS`. These can be ambiguous across hardware blocks if included with other generated register headers or if names are copied without context.
- Address strides are regular in many blocks but not universal. For example, UNIPHY7/8 and audio stream registers use different high address neighborhoods than earlier instances. Deriving addresses arithmetically without consulting these macros risks off-by-bank errors.
- Some macros expose debug/test registers and power/reset controls. Incorrect use can perturb hardware state rather than only observing it.
- The file ends at line 7658. Any generated merger must retain this closing include guard exactly once when synthesizing whole-file context from chunks.

## Unresolved Cross-Chunk References

- The opening include guard, copyright/license header, and earlier address definitions are outside this chunk.
- Companion field definitions, if present in adjacent generated headers such as shift/mask files, are not visible here; this chunk only supplies register offsets.
- The functions and register tables that consume these macros are outside this file. Cross-reference is needed to determine which DCE 11.0 display, audio, HPD/I2C, and XDMA paths actually use each visible constant.
- Earlier chunks likely define the regular CRTC, DCP, SCL, LB, DMIF, and related DCE register families that pair with the virtual and common blocks visible here.
- Hardware access semantics for `mmAZROOT_*`, `mmAZENDPOINT_*`, `ixAZALIA_*`, `mmGRPH8_*`, and other index/data pairs require caller-side context not present in this header.

