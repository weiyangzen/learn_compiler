# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_26d08f39c94e_0001: lines 1-3029
- chunk_2bbca6fe1078_0002: lines 3030-6048
- chunk_d6fcc468b940_0003: lines 6049-7358

## Synthesized Findings

### chunk_26d08f39c94e_0001 lines 1-3029

# Chunk Research: chunk_26d08f39c94e_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 1-3029

## Scope

This chunk is the first part of the DCE 10.0 register-address header. It contains the license block, include guard `DCE_10_0_D_H`, and 3004 preprocessor definitions through line 3029. The definitions map symbolic AMD display-engine register names to numeric register offsets. There are no C functions, structs, enums, loops, branches, or runtime data initializers in this range.

The API surface is entirely macro based. Consumers include this header with the paired `dce_10_0_sh_mask.h` field/mask header, then pass `mm...` and `ix...` constants into MMIO or indexed-register access helpers in AMDGPU, PowerPlay, BACO, and Display Core DCE 10.0 code.

## Register Families Covered

- Lines 27-50 define display pipe power-gating and DCPG control/status registers: `mmPIPE0_PG_CONFIG` through `mmPIPE5_PG_STATUS`, `mmDC_IP_REQUEST_CNTL`, `mmDC_PGFSM_*`, `mmDC_PGCNTL_STATUS_REG`, and DCPG test-debug index/data registers.
- Lines 51-115 define backlight PWM and ABM1 adaptive backlight/luma histogram registers, including `mmBL1_PWM_*`, `mmDC_ABM1_*`, histogram result registers `mmDC_ABM1_HG_RESULT_1` through `mmDC_ABM1_HG_RESULT_24`, and ABM test-debug registers.
- Lines 116-1003 define a large CRTC/DCFE timing-generator register map. Most registers have a generic alias, such as `mmCRTC_H_TOTAL`, plus per-instance aliases `mmCRTC0_...` through `mmCRTC6_...`. Covered functions include timing totals, blanking, sync, status counters, snapshots, stereo, trigger controls, update locks, test patterns, master update control, MVP, colors, vertical interrupts, GSL, and CRTC test-debug access.
- Lines 1004-1029 define DAC control, CRC, autodetect, forced output, power, FIFO, and test-debug registers.
- Lines 1030-1159 define display performance monitor registers. Generic `mmPERFCOUNTER_*` and `mmPERFMON_*` names are aliased to `mmDC_PERFMON0_*` and repeated through higher monitor instances, with nonuniform base offsets for global, CRTC-local, and other monitor blocks.
- Lines 1160-1461 define clocking and PLL control under REFCLK, DPREFCLK, AVSYNC, DCCG, DMCU/SMU interrupt control, pixel-rate controls for CRTC0-CRTC5, DP DTO phase/modulo pairs, symbol clock enables, audio DTOs, CPLL reserved registers, PLL reserved registers, and `mmDENTIST_DISPCLK_CNTL`.
- Lines 1462-1524 define DC debug bus output, DMIF/MCIF memory-interface control, pipe arbitration and request limits, indexed debug constants `ixDMIF_DEBUG02_CORE0/CORE1`, RBBMIF timeout/status, DCI memory power/clock/reset controls, and DCI debug/test registers.
- Lines 1525-1939 define general DCIO, UNIPHY, GPIO, pad, backlight PWM, GSL, timer, DVO, DAC macro reserved, and UNIPHY macro reserved registers. This block includes `ixDCIO_DEBUG*` indexed constants and per-UNIPHY aliases `mmDCIO_UNIPHY0_*` through `mmDCIO_UNIPHY6_*`.
- Lines 1940-2319 define DCRX PHY macro reserved registers `mmDCRX_PHY_MACRO_CNTL_RESERVED0` through `...379`.
- Lines 2320-2383 define DPHY macro reserved registers `mmDPHY_MACRO_CNTL_RESERVED0` through `...63`.
- Lines 2384-3029 start the DCP surface and color-pipeline register block. Covered groups include graphics plane enable/control/surface/pitch/offset/window/update/flip/compression registers, overlay plane equivalents, overlay scaler edge pixel control, prescale controls and values, input CSC, output CSC, two communication matrix blocks, denorm, output round/clamp, color key ranges, degamma control, and the start of gamut remap.

## API And Naming Patterns

The public interface is the macro name. Most `mm` symbols are direct MMIO register offsets; `ix` symbols are indexed-register selector values used through an index/data register pair such as `mmDMIF_TEST_DEBUG_INDEX`/`DATA` or `mmDCIO_TEST_DEBUG_INDEX`/`DATA`.

The header exposes two alias styles:

- Generic aliases such as `mmCRTC_H_TOTAL`, `mmGRPH_ENABLE`, and `mmGAMUT_REMAP_CONTROL` point to instance 0 offsets.
- Instance aliases encode the hardware block number, such as `mmCRTC3_CRTC_H_TOTAL` or `mmDCP5_GRPH_ENABLE`. These allow callers to select a specific pipe without applying their own offset arithmetic.

Instance spacing is regular in many blocks but not globally uniform. CRTC0-2 use offsets around `0x1bxx`, `0x1dxx`, and `0x1fxx`, while CRTC3-6 jump to `0x41xx`, `0x43xx`, `0x45xx`, and `0x47xx`. DCP0-2 use `0x1axx`, `0x1cxx`, `0x1exx`, while DCP3-5 use `0x40xx`, `0x42xx`, and `0x44xx`. Some blocks have six instances, some seven, and DMIF request/arbitration symbols expose PIPE6/PIPE7 even though the initial power-gating block only covers PIPE0-PIPE5.

## Control Flow

There is no executable control flow in this chunk. Compile-time inclusion is controlled only by:

- `#ifndef DCE_10_0_D_H`
- `#define DCE_10_0_D_H`

The include guard is opened here and is not closed within this chunk because the source file continues past line 3029. Runtime control flow is created by downstream driver code that chooses which register constant to read, write, poll, or mask.

## State Model

The macros represent hardware state locations rather than software state. Driver state changes happen when external code writes these offsets through MMIO helpers. Important visible state categories include:

- Power and clock state: pipe power gating, DC memory power, DCCG gates, symbol clocks, PLL/CPLL, DISPCLK, REFCLK, and SMU/DMCU interrupt control.
- Display timing state: CRTC totals, blanking windows, sync controls, counters, snapshots, update locks, vertical interrupt positions, stereo, test pattern, and GSL timing.
- Memory fetch state: DMIF/MCIF arbitration, pipe request limits, VMID, tiling, buffer controls, and RBBMIF timeout/status.
- Connector/PHY/pad state: DCIO, UNIPHY, DVO, GPIO, pad strength, AUX, LVTMA power sequencing, and macro reserved registers.
- Pixel pipeline state: graphics and overlay surface addresses, pitch, offsets, compression, update/flip state, color-space conversion, prescale, matrices, clamping, keying, degamma, and partial gamut-remap configuration.

## Dependencies And Consumers

This header depends on no other header in this chunk. Its dependency direction is outward: DCE 10.0 driver files include it for register addresses and usually include `dce_10_0_sh_mask.h` for field masks. Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c`, `vi.c`, `gfx_v8_0.c`, `gmc_v8_0.c`, `mxgpu_vi.c`, DCE100 display resource/hwseq files, and PowerPlay SMU/BACO code for Tonga, Fiji, Iceland, and Polaris10.

The numeric values must match the ASIC register database used by the rest of the AMDGPU display stack. Related generated headers for DCE 8, 11, 11.2, and later offset-style DCE/DCN headers carry overlapping names with different generation-specific layouts.

## Risks

- Register values are hardware ABI. Any incorrect macro value can redirect driver reads/writes to the wrong hardware register and cause display bring-up failures, clock/power bugs, hangs, or silent display corruption.
- Generic aliases point at instance 0. Code that accidentally uses a generic alias while intending a nonzero instance can program the wrong pipe.
- Instance counts differ by block. CRTC aliases go through CRTC6 in this range, DCP aliases through DCP5, UNIPHY aliases through UNIPHY6, and DMIF exposes PIPE6/PIPE7 controls. Consumers must not infer a single global instance count.
- Indexed `ix...` constants are not MMIO offsets. Treating them like direct `mm...` offsets would target the wrong access path.
- Many `*_RESERVED*` macro names are still meaningful hardware addresses. They should not be removed or renumbered merely because their field purpose is not documented in the name.
- The chunk boundary splits the DCP gamut-remap register sequence, so partial processing of this chunk alone would produce an incomplete DCP color register map.

## Unresolved Cross-Chunk References

- The include guard opened at lines 24-25 is closed in a later chunk.
- The DCP gamut-remap block continues after line 3029. This chunk ends at `mmDCP0_GAMUT_REMAP_C21_C22`; aliases for DCP1-DCP5 for that register and subsequent gamut-remap coefficients begin in the next chunk.
- Additional DCP/LB/BLND/HPD/I2C/audio or later display-register families are outside this chunk and must be reconciled with this first DCP sequence when producing the merged per-file report.
- Field definitions, masks, and shifts are not present here; they are expected in the paired `dce_10_0_sh_mask.h` and in downstream access macros.


### chunk_2bbca6fe1078_0002 lines 3030-6048

# Chunk Research: chunk_2bbca6fe1078_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 3030-6048

## Scope and Role

This chunk is the second of three chunks for the DCE 10.0 generated register-address header. It contains 3,019 C preprocessor `#define` entries and no executable functions, structs, enums, or inline helpers. Its role is to publish symbolic MMIO/register-index constants for AMD DCE 10.0 display blocks so driver code can use names such as `mmDIG_FE_CNTL`, `mmDP_LINK_CNTL`, `mmLB_DATA_FORMAT`, `mmSCL_COEF_RAM_SELECT`, and `mmVGA_RENDER_CONTROL` instead of numeric register offsets.

The visible range starts in the middle of the display controller pipeline (`DCP`) gamut-remap register group and ends immediately after two `BPHYC_DAC_*` DAC macro constants, just before the BPHYC PLL register group that begins in the next chunk. Most macros follow the ASIC register naming convention where an unqualified base name maps to block instance 0 and instance-qualified names map to other pipes, encoders, links, or display blocks.

## Visible APIs and Register Families

- DCP/gamut, cursor, LUT, CRC, graphics, overlay, rotation, and regamma address macros occupy lines 3030-3601. These include `mmDCP{0..5}_...` aliases over per-pipe DCP address spaces, with visible base offsets such as DCP0 `0x1a..`, DCP1 `0x1c..`, DCP2 `0x1e..`, DCP3 `0x40..`, DCP4 `0x42..`, and DCP5 `0x44..`.
- Digital encoder front-end macros occupy lines 3602-4323. Each DIG register has `mmDIG0_` through `mmDIG6_` instance forms over address ranges `0x4a..`, `0x4b..`, `0x4c..`, `0x4d..`, `0x4e..`, `0x4f..`, and `0x54..`. This group includes DIG front-end control, output CRC, HDMI, AFMT/audio packet, TMDS, LVDS, and DIG test-debug registers.
- DMCU and firmware/interrupt communication macros occupy lines 4324-4386. These cover microcontroller control/status, firmware address windows, RAM access, master/slave command registers, perfmon interrupt masks, and DPRX interrupt routing.
- DisplayPort link and AUX macros occupy lines 4387-4997. The DP link group exposes `mmDP{0..6}_...` forms for link control, pixel format, MSA/timing, CRC, debug, secondary packet, DPHY, and test-debug registers. The AUX portion exposes `mmAUX_*`, `mmDP_AUX{0..5}_*`, and `ixDP_AUX_DEBUG_*` indexed debug constants.
- DVO and framebuffer-compression macros occupy lines 4998-5045. DVO has enable/source/output/control/CRC/debug constants, while FBC has compression control, LUT, client region, debug CSR, status, and test-debug constants.
- Formatter macros occupy lines 5046-5217. The `mmFMT{0..5}_...` set covers clamp components, bit depth, dither, temporal/random seed, force-output, CRC, dynamic-expansion, debug, and indexed `ixFMT_DEBUG*` constants.
- Line-buffer, MVP, and vertical line-buffer macros occupy lines 5218-5533. The `mmLB{0..5}_...` group covers data format, memory size/control, vline/vblank status, black keyer, buffer urgency/status, debug, and test-debug registers. `mmMVP_*`, `mmLB*_MVP_*`, `mmLBV_*`, and `ixMVP_DEBUG_*` constants cover multi-view/AFR flip and vertical pipeline variants.
- Scaler macros occupy lines 5534-5802. The pipe-instanced `mmSCL{0..5}_...` group covers coefficient RAM, mode, taps, filter controls, scale ratios, viewport, overscan, mode-change detection, debug, and test-debug registers. The `mmSCLV_*` group is a non-instanced vertical/UNP-style scaler block at `0x4670`-`0x4695`.
- Color management and UNP macros occupy lines 5803-5924. Color management includes input/output CSC matrices A/B, prescale, denorm clamp, gamma-correction LUT/control/region registers, and color-manager debug controls. UNP covers graphics enable/control, luma/chroma surface addresses, pitch, offsets, view rectangle, update/in-use addresses, DFQ, interrupts, CRC, hardware rotation, debug, and test-debug registers.
- VGA legacy and BPHYC DAC macros occupy lines 5925-6048. These include VGA/SEQ/CRT/GRA/ATTR port-style MMIO aliases and indexed VGA register numbers (`ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`), higher-level VGA control/status/interrupt registers, and the two visible BPHYC DAC macro controls.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. The only compile-time behavior is textual macro substitution by the C preprocessor. Driver call sites consume these constants through register access helpers such as `RREG32()` and `WREG32()`, sometimes adding a per-CRTC or per-block offset to an unqualified base constant.

The implicit data flow is an address-map pattern:

- Unqualified pipe-local names generally describe instance 0 and share the same numeric value as the `0`-qualified form, for example `mmLB_DATA_FORMAT` equals `mmLB0_LB_DATA_FORMAT`.
- Pipe/encoder/link instance suffixes encode fixed address strides or banks. DCP, FMT, LB, and SCL instances share `0x1a/0x1c/0x1e/0x40/0x42/0x44`-style regions; DIG and DP instances use `0x4a/0x4b/0x4c/0x4d/0x4e/0x4f/0x54`-style regions.
- Indexed-register constants with `ix` prefixes are not top-level MMIO offsets in the same way as `mm` constants. They name index values used through debug or legacy indexed register windows, such as `ixDP_AUX_DEBUG_A`, `ixFMT_DEBUG0`, `ixCRT00`, and `ixATTR10`.
- The chunk provides address constants only. Bitfields, masks, shifts, and enum values are expected in sibling generated headers such as `dce_10_0_sh_mask.h` and `dce_10_0_enum.h`.

## State and Invariants

- The header has no mutable state. Its "state" is the generated mapping from symbolic register names to numeric offsets for one ASIC generation.
- Instance aliases are an important invariant: base macros and their instance-0 forms must remain equal where the generator emits both. Changing only one alias would make code that uses a base register plus a runtime offset diverge from code that uses an explicit instance macro.
- Address-bank spacing is another invariant. Many AMD display drivers derive per-pipe access by adding CRTC offsets to base macros; those offsets depend on these generated constants having the expected pipe-instance layout.
- `mm` and `ix` prefixes must not be conflated. The same file mixes direct MMIO offsets, legacy VGA port/register-window aliases, and indexed debug register numbers.
- Some macro names are repeated conceptually across hardware generations in neighboring headers (`dce_8_0_d.h`, `dce_11_0_d.h`, `dce_11_2_d.h`), but the numeric values are generation-specific. Consumers include this exact header when targeting DCE 10.0/VI-era paths.

## Dependencies and Consumers

- This header depends only on the C preprocessor and its include guard `DCE_10_0_D_H`. It has no direct C type or function dependencies.
- Sibling generated headers provide related register metadata: `dce_10_0_sh_mask.h` for masks/shifts and `dce_10_0_enum.h` for enumerated field values.
- Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/dce_v10_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`, several GMC/virtualization files, PowerPlay SMU/BACO files, and DC display resource/hardware-sequencing files.
- Example visible call sites use `mmVGA_RENDER_CONTROL` for VGA gating and `mmLB_DATA_FORMAT + amdgpu_crtc->crtc_offset` for per-CRTC line-buffer programming. That usage relies on this header's unqualified base macros being compatible with runtime offset arithmetic.
- The constants represent hardware contract data. The authoritative dependency is the ASIC register database/generator that produced this header, not handwritten logic in this repository.

## Risks and Maintenance Notes

- A single wrong numeric literal can direct a read/write to the wrong display hardware register. Since the macros are compile-time constants and many names are similar, such errors may compile cleanly and fail only on affected ASICs or display configurations.
- The repeated instance pattern makes copy/paste or generator mistakes hard to spot manually. For example, DCP/DIG/DP/FMT/LB/SCL families contain hundreds of nearly identical lines where only instance number and high address byte differ.
- Code that adds runtime offsets to unqualified macros is sensitive to address-map consistency. If future generated headers switch to base-index plus offset-style definitions, older access patterns could silently become invalid.
- Legacy VGA and indexed debug constants in the same range are easy to misuse as normal MMIO offsets. Callers must know whether a constant is for direct register access, an indexed register selector, or an old VGA-style port alias.
- This chunk crosses several hardware domains with different addressing schemes. A broad include of this header exposes all names globally, so macro collisions with other ASIC-generation headers are possible if multiple generation headers are included in one translation unit without careful ordering.
- The BPHYC DAC group starts at the end of this chunk and continues with PLL definitions in the next chunk. Any automated analysis or merge must preserve that this chunk is only a partial BPHYC view.

## Unresolved Cross-Chunk References

- The previous chunk covers the file prologue and the first part of the DCE 10.0 address map through `mmDCP0_GAMUT_REMAP_C21_C22` at line 3029. This chunk begins at `mmDCP1_GAMUT_REMAP_C21_C22`, so the full DCP gamut-remap family must be reconstructed across chunks 1 and 2.
- The next chunk begins at line 6049 with BPHYC PLL register definitions such as `mmPLL_REF_DIV` and `mmBPHYC_PLL*_PLL_REF_DIV`. The two BPHYC DAC macros at lines 6047-6048 are only the leading edge of that physical-layer block.
- This chunk does not show the closing `#endif` for the include guard; that appears later in the file.
- Field-level meanings for the visible addresses are unresolved here and require cross-reference to `dce_10_0_sh_mask.h`, `dce_10_0_enum.h`, hardware documentation, and the driver code that reads/writes these macros.
- The per-file merged report should reconcile this chunk with chunks 1 and 3 to describe the whole register map, including families not visible here and any trailing physical-layer/register groups.


### chunk_d6fcc468b940_0003 lines 6049-7358

# Chunk Research: chunk_d6fcc468b940_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_d.h`
Line range: 6049-7358

## Scope

This chunk is the final slice of the DCE 10.0 generated register-address header. It contains only preprocessor `#define` constants for AMD display/audio/transfer hardware register offsets and then closes the header include guard with `#endif /* DCE_10_0_D_H */` at line 7358.

The range starts at the display PLL register block (`mmPLL_REF_DIV`) and covers these main register families:

- BPHYC PLL and VGA PPLL aliases for three PLL instances.
- BPHYC UNIPHY control, PLL, synchronization, test, TMDS/DisplayPort, TPG, and debug aliases for seven UNIPHY instances.
- DMIF page pipe arbitration, urgency, stutter, DPM, watermark, repeater, and debug registers for seven pipes.
- Azalia/HD-audio root, endpoint, codec, stream, converter, pin, CRC, DTO, DMA, interrupt/status, and indexed register constants.
- Blender (`BLND`) registers for seven display pipes.
- Writeback/color-conversion (`WB`/`CNV`) registers.
- DCFE/DCFEV frontend clock/reset/debug and DMIFV power registers.
- Hot-plug-detect (`HPD`) interrupt/control/filter registers for six HPD blocks.
- DCO scratch, interrupt, memory-power, clock, debug, power-management, soft-reset, and stereo-sync registers.
- DC I2C, DDC, generic I2C, and EDID detection register offsets.
- XDMA global, master pipe, and slave/channel register offsets.

## APIs And Data Defined

The API surface is macro-only. This chunk exports symbolic names for MMIO register offsets; it does not define C functions, types, structs, enums, variables, inline helpers, or bit masks.

The dominant macro prefixes are:

- `mm*`: memory-mapped register offsets used by AMDGPU display register access helpers.
- `ix*`: indexed/sub-register constants, mostly for Azalia codec/control tables and audio descriptors.

The generated alias pattern is central to this range. Many generic names point at instance 0 and are followed by instance-qualified names for the same register:

- `mmPLL_REF_DIV` and `mmBPHYC_PLL0_PLL_REF_DIV` both map to `0x1700`, while PLL1 and PLL2 aliases are at `0x172a` and `0x1754`.
- `mmUNIPHY_TX_CONTROL1` and `mmBPHYC_UNIPHY0_UNIPHY_TX_CONTROL1` both map to `0x48c0`, while UNIPHY1..6 repeat at `0x48e0`, `0x4900`, `0x4920`, `0x4940`, `0x4960`, and `0x4980`.
- `mmDPG_PIPE_ARBITRATION_CONTROL1` and `mmDMIF_PG0_DPG_PIPE_ARBITRATION_CONTROL1` both map to `0x1b30`, while DMIF_PG1..6 repeat at `0x1d30`, `0x1f30`, `0x4130`, `0x4330`, `0x4530`, and `0x4730`.
- `mmBLND_CONTROL` and `mmBLND0_BLND_CONTROL` both map to `0x1b6d`, with BLND1..6 using the same pipe bases as DMIF page groups.
- `mmXDMA_MSTR_PIPE_CNTL` and `mmXDMA_MSTR_PIPE0_XDMA_MSTR_PIPE_CNTL` both map to `0x400`, with pipe1..5 repeated at `0x410`, `0x420`, `0x430`, `0x440`, and `0x450`.

Several address families use paired index/data registers:

- Azalia immediate command output/input interfaces expose index and data macros that share the same address value (`0x18`) in multiple root/endpoint naming forms.
- `mmAZALIA_STREAM_INDEX`/`mmAZALIA_STREAM_DATA` are repeated for streams 0..15, with streams 0..7 at `0x1780..0x178f` and streams 8..15 at `0x59c0..0x59cf`.
- `mmAZALIA_F0_CODEC_ENDPOINT_INDEX`/`DATA` are repeated for endpoint 0..7 at 4-register strides from `0x17a8`.
- `mmAZALIA_F0_CODEC_INPUT_ENDPOINT_INDEX`/`DATA` are repeated for input endpoint 0..7 at 4-register strides from `0x59d4`.
- DCO, BLND, CNV, DC I2C, and XDMA test/debug blocks expose index/data pairs intended for indirect debug access.

## Control Flow

There is no runtime control flow in this chunk. The only visible compile-time control flow is the terminal `#endif`, which closes the include guard opened earlier in the file.

Runtime control flow is external. AMDGPU display, audio, I2C, HPD, and XDMA code includes this header, selects one or more of these macros, and passes the resulting numeric offsets to register access helpers. For replicated hardware blocks, call sites can either use the instance-specific aliases directly or compute addresses from a base macro plus a known stride. This chunk encodes those bases and validates the intended stride pattern, but it contains no access sequencing, locking, polling, timeout, or error-handling logic.

## State And Data Effects

This chunk has no C storage and no direct side effects. It still models hardware state by naming the offsets through which other code mutates or observes state:

- PLL and PPLL registers control divider, spread-spectrum, digital spread, analog, voltage-regulator, update-lock, and debug state for display clock generation.
- UNIPHY registers control transmitter lanes, power, PLL setup, spread spectrum, synchronization, test/BIST, TMDS/DP-related state, TPG seed/control, and debug output for physical display links.
- DMIF page registers control display memory fetch arbitration, watermark masking, urgency, DPM, stutter, NB p-state handling, repeater programming, and per-pipe debug.
- Azalia registers represent HD-audio controller, codec, converter, pin, stream, endpoint, CRC, DMA, DTO, payload, power, and interrupt/status state.
- BLND registers represent per-pipe blending control, update state, underflow interrupt state, vertical update locking, and debug access.
- CNV/WB registers represent writeback enable/configuration, color-conversion matrices, clamps, CRC tests, input selection, debug, and reset state.
- HPD registers represent hotplug interrupt status/control, HPD control, DisplayPort fast-train control, and toggle filtering.
- DC I2C/DDC/generic I2C registers represent hardware and software I2C transaction state for display connector discovery and EDID reads.
- XDMA registers represent peer/display DMA client configuration, surface tiling/base/pitch/addressing, urgency, NACK/status, performance measurement, master pipe commands, slave channel state, and remote GPU address programming.

Because these are raw offsets, correct state behavior depends on consumers using the matching mask/shift definitions from adjacent generated mask headers and honoring hardware sequencing rules outside this file.

## Dependencies

This chunk depends only on the C preprocessor for definition, but consumers depend on the wider AMDGPU display register framework:

- Other generated DCE 10.0 headers define field masks, shifts, and register list tables. This file supplies offsets only; bitfield semantics are outside this chunk.
- AMDGPU display code commonly includes `dce_10_0_d.h` together with matching `*_sh_mask.h` or related ASIC register headers before using `RREG32`, `WREG32`, indexed-register helpers, or display-engine abstractions.
- The naming and offset patterns imply generated input from AMD ASIC register databases; manual edits should be treated as generator drift unless corresponding source data changes.
- Audio users must distinguish `mm` Azalia controller offsets from `ix` codec/index constants. Some visible values intentionally overlap across address spaces, such as `mmAZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_INDEX`, `mmAZROOT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA`, and indexed codec verbs.
- I2C/HPD users depend on connector routing data and display topology outside this header to map connector instances to HPD/DDC register blocks.
- XDMA users depend on cross-device DMA setup, GPU address allocation, tiling definitions, PCIe/BIF behavior, and synchronization code outside this chunk.

## Risks And Invariants

The main invariant is that generic aliases identify instance 0 for repeated hardware blocks. Code that treats generic `mmPLL_*`, `mmUNIPHY_*`, `mmDPG_*`, `mmBLND_*`, `mmDC_HPD_*`, or `mmXDMA_MSTR_*` names as instance-independent can accidentally program only block 0.

Stride patterns are part of the ABI:

- PLL0/1/2 blocks are separated by `0x2a` register slots for the visible PLL/PPLL aliases.
- UNIPHY0..6 blocks are separated by `0x20` register slots.
- DMIF/BLND pipe bases follow `0x1bxx`, `0x1dxx`, `0x1fxx`, `0x41xx`, `0x43xx`, `0x45xx`, and `0x47xx`; this is not a single uniform arithmetic sequence across the pipe2-to-pipe3 transition.
- HPD0..5 registers are separated by `0x8` register slots from `0x1898`.
- XDMA master pipes use `0x10` register-slot strides; XDMA slave channels use `0x8` register-slot strides.

Several symbols intentionally share the same numeric value because the hardware uses register overlays, index/data windows, or different software naming domains. Deduplicating these macros by value or assuming value uniqueness would lose semantic information.

Some address ordering is not strictly monotonic by line. For example, `mmDCO_SOFT_RESET` and `mmDIG_SOFT_RESET` appear after `mmDCO_POWER_MANAGEMENT_CNTL` but have offsets `0x1871` and `0x1872`, while nearby stereo/debug registers use `0x186e..0x1870`. Tools that infer register ranges from line order rather than numeric values can produce wrong spans.

The chunk closes the header. Any automated merge or chunk synthesis must account for this terminal guard and avoid appending later chunk content after line 7358.

## Unresolved Cross-Chunk References

- The include guard opening, license/generation banner, and earlier register families for DCE 10.0 are outside this chunk.
- Bitfield masks and shifts for all registers named here are outside this file or in other generated headers; this chunk cannot explain individual register field meanings beyond the names.
- Earlier chunks likely define related display pipe, timing, cursor, surface, GRPH, SCL, viewport, DIG, and VGA register offsets used with the DMIF/BLND/DCFE/HPD state exposed here.
- Driver call sites that sequence PLL programming, UNIPHY link training, Azalia codec setup, I2C transactions, HPD interrupt handling, writeback configuration, and XDMA transfers are outside this header.
- The generator/source register database that establishes whether every alias is valid for every DCE 10.0 ASIC variant is not visible in the chunk.

