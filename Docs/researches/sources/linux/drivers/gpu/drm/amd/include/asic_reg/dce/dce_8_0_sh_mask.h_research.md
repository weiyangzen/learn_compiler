# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_52557be32866_0001: lines 1-4183
- chunk_056dbc424f2c_0002: lines 4184-8158
- chunk_1fed195a1710_0003: lines 8159-11925
- chunk_9775220256a8_0004: lines 11926-13127

## Synthesized Findings

### chunk_52557be32866_0001 lines 1-4183

# Chunk Research: chunk_52557be32866_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`  
Line range: 1-4183

## Scope

This chunk is the first 4,183 lines of the generated DCE 8.0 register field mask/shift header. It contains the license/header guard and `#define` pairs for bit masks and shift counts used by AMD display driver code to pack, unpack, set, clear, and test fields in DCE 8.0 MMIO registers. There are no functions, structs, enums, or executable statements in this range.

The covered register families include display pipe power gating, ABM/backlight controls, CRTC timing/status/interrupt/CRC fields, DAC output and autodetect fields, performance counters, DCCG/PLL/display clock controls, DMIF/MCIF/DCI memory-interface controls, DCO/DCIO clock/reset/pad controls, GPIO/DDC/HPD/power-sequencing fields, and the start of DVO pad voltage-reference control.

## APIs And Entry Points

- Public preprocessor API: `*_MASK` and `*__SHIFT` macros. Each macro name follows the generated pattern `REGISTER__FIELD_MASK` or `REGISTER__FIELD__SHIFT`.
- Include guard API: `DCE_8_0_SH_MASK_H`.
- Consumers include low-level AMDGPU/Radeon display register helpers that combine these macros with register-address headers, read/write wrappers, and field helper macros such as `REG_SET`, `REG_UPDATE`, or equivalent bitfield code elsewhere in the driver.
- This header does not define register addresses. It supplies field layout metadata only, so callers need sibling DCE 8.0 register offset headers to know which MMIO register a field belongs to.

## Control Flow

There is no runtime control flow. Compile-time flow is limited to the header guard:

1. Lines 1-24 provide generated-register documentation comments and the MIT-style license.
2. Lines 25-26 open the `DCE_8_0_SH_MASK_H` include guard.
3. Lines 27-4183 emit flat macro definitions. Most fields are represented as a mask macro followed immediately by a shift macro.
4. The chunk stops before the header guard closes; later chunks continue the same macro stream.

Logical grouping is by hardware register prefix rather than by C block structure:

- Lines 27-130: pipe power-gating and DCPG debug/control registers.
- Lines 131-402: BL1 PWM and ABM1 backlight/adaptive-backlight statistics and control fields.
- Lines 403-1089: CRTC timing generator, sync, trigger, status, snapshot, interrupt, test pattern, CRC, external timing sync, static-screen, stereo/3D, GSL, and test debug fields.
- Lines 1091-1343: DAC output, CRC, autodetect, comparator, power, FIFO, and performance monitor fields.
- Lines 1345-2259: VGA pixel PLLs, DCCG clock control, soft resets, symbol clocks, display PLL fields, debug output routing.
- Lines 2261-2899: DMIF/MCIF/DCI addressing, arbitration, memory power, clock gating, buffer-manager, generic/pad/reference-clock fields.
- Lines 2929-3529: DCO memory/light-sleep, DCIO impedance calibration, pinstraps, LVTMA power sequencing, BL PWM, GSL/swaplock, GPU timer, DCO clock/ramp, DCIO debug fields.
- Lines 3535-4183: DC GPIO groups for generic pins, DVO data, DDC1-DDC6, VGA DDC, sync, genlock/swaplock, HPD, power sequencing, pad strength, AUX/I2C pads, and the beginning of DVO strength/VREF control.

## State And Data Flow

- The macros encode 32-bit register field layout. Masks isolate field bits; shifts move raw field values into or out of those masked positions.
- Important stateful hardware domains represented in this chunk:
  - Per-pipe power-gating state for pipes 0-5: force-on, gate request, PGFSM read data, debug status, desired/requested/power status.
  - ABM/backlight state: PWM levels, ambient/user/target/current/final duty values, sample-rate counters, group locks, ACE slopes/offsets/thresholds, histogram/luma stats, overscan pixel values, and ABM debug interrupts.
  - CRTC state: horizontal/vertical totals, blanking, sync polarity/start/end, vtotal min/max selection, trigger latches, force-count/force-vsync, master enable, blank/interlace/stereo flags, frame/count readback, update locks, interrupt masks/status/clear fields, CRC windows/data, external timing sync, static screen events, 3D structure, and GSL lock timing.
  - Clock and reset state: DCCG gates, display clock ramping, pixel DTO phases/modulos, PLL dividers/spread-spectrum/lock/update fields, DCFE/DCI/DCO/DIG/UNIPHY soft reset bits, symbol clock enables, DCO clock/ramp gates.
  - Memory-interface state: DMIF address configuration and arbitration, MCIF/VIP read/write control, buffer status/address/pitch, VMID, cache/memory power states, NACK status/clear bits, and DCI clock gates.
  - Physical IO state: impedance calibration for UNIPHY/AUX links, LVTMA power sequence state, panel PWM, genlock/swaplock pad routing, GPIO mask/receive/output/enable fields, HPD receive/mask/pull-down fields, DDC/AUX pad mode/strength fields, and DVO pad drive strength/VREF fields.
- Many similarly named fields repeat across pipes or links. The macro names carry the pipe/link number, while the bit layout is often identical for each instance.
- Lock/update/pending fields in ABM, CRTC, PLL, BL PWM, and related blocks imply hardware double-buffering or frame-boundary commit behavior, but this header only exposes the bit positions.

## Dependencies

- Depends only on the C preprocessor. No included headers appear in this chunk.
- Semantically depends on AMD DCE 8.0 hardware register definitions and companion address/offset headers under the same ASIC register tree.
- Driver code must know field value semantics from hardware documentation or higher-level driver tables; this file only gives masks and shifts, not value names.
- Generated nature is visible from the file comment and uniform macro layout; the authoritative source is likely AMD register description data rather than hand-written C.

## Risks And Edge Cases

- This is generated hardware ABI data. Incorrect edits can silently corrupt MMIO programming, causing display bring-up failures, bad timings, broken power sequencing, lost interrupts, or hangs.
- Mask/shift pairs must stay synchronized. A wrong shift with a correct mask, or the inverse, can compile cleanly and still write the wrong bits.
- Some masks occupy high bits such as `0x80000000`; callers should use unsigned arithmetic when composing field values to avoid signed overflow or sign-extension surprises.
- Several field names contain repeated suffixes such as `MASK_MASK`, reflecting a register field named `MASK`. These are intentional generated names and should not be normalized casually.
- Repeated pipe/link/register families make copy/paste or generator drift hard to catch by visual inspection. Per-instance differences, such as unusual HPD or power-sequence bit placements, should be treated as hardware-specific until verified.
- Debug, clear, acknowledge, reset, lock, and power-gating fields are side-effect-prone in hardware. The presence of a mask macro does not imply that read-modify-write is safe for every field.
- The chunk ends mid-header and before the include guard close, so preprocessing this isolated chunk would be invalid unless the rest of the file is present.

## Unresolved Cross-Chunk References

- The `DVO_VREF_CONTROL` register begins in this chunk and continues after line 4183; line 4183 defines only `DVO_VREF_CONTROL__DVO_VREFCAL_MASK 0xf0` before the corresponding shift and later DVO fields appear in the next chunk.
- The include guard closure is outside this range.
- Later chunks define additional DCE 8.0 register field macros for the rest of the display pipeline; conclusions about complete DVO, UNIPHY, HDMI/DP, audio, or other later register families require those chunks.
- Any mapping from these masks/shifts to actual MMIO addresses must be resolved through companion register offset headers and driver call sites outside this chunk.


### chunk_056dbc424f2c_0002 lines 4184-8158

# Chunk Research: chunk_056dbc424f2c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`
Line range: 4184-8158

## Scope

This chunk is a generated-style AMD DCE 8.0 register bitfield mask/shift section. It contains only C preprocessor `#define` constants; there are no functions, structs, enums, include directives, local variables, or executable statements in this range.

The range starts inside `DVO_VREF_CONTROL`: line 4184 provides only `DVO_VREFCAL__SHIFT`, while the matching `DVO_VREFCAL_MASK` and earlier VREF fields are on lines 4179-4183. The range ends inside `SLAVE_COMM_DATA_REG1`: only byte 0 and byte 1 fields are visible on lines 8155-8158, with byte 2 and byte 3 fields continuing after the chunk.

The visible slice contains 3,975 `#define` lines: 1,987 mask macros, 1,988 shift macros, and 533 distinct register-name prefixes.

## APIs And Macro Surface

The public API exported by this chunk is the AMD register-header bitfield convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Driver code includes this header alongside companion register-offset headers and uses these constants to compose read-modify-write operations against memory-mapped display registers. Typical consumers clear a field with `~FIELD_MASK` and encode a new value with `value << FIELD__SHIFT`.

Major register families visible in this chunk:

- DVO, UNIPHY, DAC, and I2S/SPDIF GPIO field definitions at the start of the slice, covering output PHY test patterns, skew, TX emphasis/voltage swing, PLL setup, power control, synchronization, BIST/test output, lane inversion, and channel crossbar fields.
- DCP primary graphics plane fields: `GRPH_*` enable/control, tiling, format, surface addresses, pitch, viewport extents, update lock/pending state, page-flip interrupts, display fetch queue, compression, stereo flip, XDMA recovery and underflow monitoring, and hardware rotation.
- Overlay plane fields: `OVL_*` enable/control, tiling, surface addresses, pitch, source/destination extents, update locking, DFQ state, secondary surface and stereo flip, plus overlay scaler edge-pixel controls.
- Color pipeline fields: input gamma, prescale, input CSC, output CSC, common transform matrices, denorm, output round/clamp, key ranges, degamma, gamut remap, spatial dither, LUT programming, regamma LUT/region controls, and alpha blending.
- Cursor fields for both `CUR_*` and `CUR2_*`: enable/mode, surface address, size, position, hot spot, colors, update locking, stereo offsets, and request filtering.
- Digital front-end/back-end and encoder fields: `DIG_*`, `HDMI_*`, `AFMT_*`, `TMDS_*`, `LVDS_*`, and `DOUT_*` macros for source selection, CRC, test patterns, FIFO state, HDMI packets, audio format infoframes, ACR values, IEC 60958 channel status, TMDS control patterns, LVDS data formatting, lane enables, scratch registers, and DCE/VCE routing.
- Hotplug and display I2C fields: `DC_HPD1` through `DC_HPD6`, fast-train and toggle-filter controls, `DC_I2C_*` hardware/software transaction fields for DDC1-DDC6 and DDCVGA, and `GENERIC_I2C_*` control/status/transaction/pin-selection fields.
- Interrupt fabric and microcontroller fields: `DISP_INTERRUPT_STATUS*` continuation registers, display timer controls, AUX debug registers, `DMCU_*` control/status/RAM/firmware/interrupt routing fields, host/uC interrupt masks, scratch, interrupt counters, firmware checksum byte positions, uC clock gating, and master/slave communication registers.

## Control Flow

There is no direct software control flow in this chunk. The control-flow effect is indirect through hardware programming sequences in AMDGPU display code.

Several field groups imply hardware state-machine sequencing:

- `GRPH_UPDATE`, `OVL_UPDATE`, `CUR_UPDATE`, and `CUR2_UPDATE` expose pending/taken bits, update locks, stereo update modes, and multiple-update suppression. Callers must sequence surface or mode updates around these lock/pending semantics.
- `GRPH_FLIP_CONTROL`, `GRPH_STEREOSYNC_FLIP`, `OVL_STEREOSYNC_FLIP`, `DCP_GSL_CONTROL`, and flip-rate fields control page-flip timing and synchronization across display pipes.
- `DC_I2C_CONTROL`, `DC_I2C_TRANSACTION0` through `TRANSACTION3`, `DC_I2C_DATA`, and the generic I2C equivalents model transaction programs: start/stop bits, read/write direction, stop-on-NACK behavior, byte counts, data indexes, go/reset/enables, done/abort/timeout status, and interrupt acknowledgement.
- `DC_HPDn_INT_STATUS`, `DC_HPDn_INT_CONTROL`, and `DC_HPDn_CONTROL` model hotplug sense, delayed sense, RX interrupt status, acknowledgement, polarity, enable, timers, and debounce/filter controls.
- `DISP_INTERRUPT_STATUS` and continuation registers form a chained interrupt-status surface. High-bit continuation fields indicate that additional status registers must be inspected for the full interrupt set.
- `DMCU_CTRL`, RAM access controls, firmware address/checksum fields, event trigger, internal interrupt status, and host/uC interrupt routing fields support DMCU firmware boot, mailbox-like communication, and interrupt delivery sequences.

## State Modeled By The Macros

The chunk models hardware state rather than software-owned data structures.

Important state categories include:

- Display output PHY state: UNIPHY transmitter pre-emphasis, voltage swing, PLL dividers/reference selection/spread spectrum, power/reset, link enable, channel inversion/crossbar, BIST/test pattern output, and DVO skew/VREF.
- Audio/video GPIO state: I2S/SPDIF mask, output value, enable, input/readback, and drive-strength fields.
- Plane memory state: graphics and overlay surface base addresses, high address bits, pitch, offsets, extents, tiling parameters, bank/pipe configuration, endian/color crossbar swizzle, compression surface address/pitch, and in-use address readback.
- Color and composition state: CSC matrix coefficients, prescale bias/scale values, clamp bounds, key ranges, degamma/regamma/gamut modes, LUT indexes/data/write masks, dither seeds, alpha and cursor blending.
- Cursor state: primary and secondary cursor image addresses, size, position, hot spot, colors, stereo offsets, update locks, urgent/force-memory-controller controls, and magnification.
- Encoder packet/audio state: HDMI/AFMT packet send/continue/update/line controls, generic packet bytes, AVI/MPEG/audio infoframes, ACR CTS/N values and status, audio CRC/ramp/test controls, IEC 60958 status fields, audio FIFO status, and source selection.
- Link and connector state: DIG source selection, stereo gating, dual-link enable, TMDS/LVDS formatting, lane enables, HPD sense/interrupt state, AUX debug data, I2C arbitration, EDID detect, and fast-training delays.
- Global display interrupt state: per-pipe mode-change, underflow, vline/vblank, CRTC trigger/snapshot, DP fast training, stream disable, HPD/RX, AUX done, I2C done, DMCU, ABM, timing sync, vertical interrupt, performance monitor, and continuation bits.
- DMCU state: uC enable/reset/status, firmware and RAM access windows, firmware checksum sampling, DMCU/DCPG/vblank interrupt occurrence/clear/mask/routing, scratch and communication registers.

## Dependencies

This chunk is useful only with surrounding generated AMD display headers and driver register-access helpers:

- Register address macros for these fields are defined in companion DCE 8.0 register offset headers, not in this line range.
- Callers depend on AMDGPU register access helpers and generated macro utilities elsewhere in the driver tree to read/write MMIO registers.
- Adjacent chunks are needed for complete register records at both boundaries: `DVO_VREF_CONTROL` begins before line 4184, and `SLAVE_COMM_DATA_REG1` continues after line 8158.
- Semantic meanings for encoded values are mostly not present here. For example, the numeric encodings for color modes, array modes, PLL reference sources, HPD timing values, I2C status codes, audio packet modes, and interrupt routing selections require hardware documentation or higher-level driver code.
- Sibling ASIC-version headers provide similar macro names with generation-specific masks and field availability. Code must include the DCE version matching the active ASIC.

## Risks And Invariants

- Manual edits are high risk. A one-bit mask or shift error can silently corrupt display hardware programming, causing scanout corruption, bad color conversion, broken hotplug, failed I2C/EDID transactions, bad audio packets, missed interrupts, or DMCU communication failures.
- Boundary splits are significant. This chunk is not a syntactically or semantically complete register section because it starts and ends in the middle of register field groups.
- Many fields use high-bit masks such as `0x80000000`. Downstream code should operate on unsigned register values and avoid signedness-sensitive arithmetic.
- Several macros intentionally include repeated `MASK` words, such as interrupt mask fields named `*_MASK_MASK`. These are part of the generated API and should not be normalized.
- Repeated per-instance definitions must remain aligned across HPD1-HPD6, DDC1-DDC6, AUX1-AUX6, CRTC/display-pipe continuation registers, and DMCU DCFE/vblank interrupt fields. Copying fields across instances without preserving suffixes would misroute hardware operations.
- Enable/value and status/ack/clear pairs require careful use. Acknowledgement or clear fields often share the same bit position as occurrence/status fields, and override-style fields are inert or dangerous depending on their matching enable bits.
- Field widths do not validate caller input. Callers must mask or range-check values before shifting into fields such as addresses, LUT indexes, matrix coefficients, timers, packet bytes, I2C counts, and interrupt masks.

## Unresolved Cross-Chunk References

- Lines 4179-4183 before this chunk define the missing `DVO_VREF_CONTROL` mask and earlier VREF fields for the register that is partially visible at line 4184.
- Lines 8159-8162 after this chunk complete `SLAVE_COMM_DATA_REG1`, and subsequent lines continue with `SLAVE_COMM_DATA_REG2`, `SLAVE_COMM_DATA_REG3`, and related communication fields.
- Register offset definitions, block instancing rules, and MMIO access helpers are outside this chunk.
- The higher-level display code that consumes these masks for plane programming, color management, hotplug, I2C/DDC, HDMI audio/infoframes, interrupt handling, and DMCU firmware/mailbox sequencing is outside this source range.
- Hardware reset defaults, legal enum values, and ordering requirements for multi-register programming sequences are not visible in this generated mask/shift slice.


### chunk_1fed195a1710_0003 lines 8159-11925

# Chunk Research: chunk_1fed195a1710_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`
Line range: 8159-11925

## Scope

This chunk is a generated-style hardware register field header for AMD DCE 8.0 display hardware. Every line in the requested range is a `#define`; there are no functions, types, branches, includes, or executable statements in this slice. The exported API surface is the preprocessor symbol set itself: paired `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` constants used by register read-modify-write helpers elsewhere in the AMD DRM driver.

The chunk contains 3,767 `#define` lines. It begins in the middle of `SLAVE_COMM_DATA_REG1` and ends in the middle of `AZALIA_F2_CODEC_PIN_CONTROL_MULTICHANNEL23_ENABLE`, so neighboring chunks are needed for complete definitions of those two register groups.

## API And Register Families

- DMCU communication and debug: `SLAVE_COMM_DATA_REG1` through `SLAVE_COMM_CNTL_REG` define byte lanes and host-message state for the slave communication port. `DMCU_TEST_DEBUG_INDEX` and `DMCU_TEST_DEBUG_DATA` expose indexed debug access bits.
- DMCU perfmon interrupt state and routing: `DMCU_PERFMON_INTERRUPT_STATUS1` through `STATUS4` provide `*_INT_OCCURRED` and `*_INT_CLEAR` masks for DCI, DCO, DCCG, DCFE0-5, and SCANIN counters plus per-block counter-off events. `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` through `MASK4`, `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL4`, and `DMCU_PERFMON_INTERRUPT_TO_HOST_EN_MASK1` through `MASK4` define routing/masking fields for the same counter groups.
- DisplayPort link, stream, PHY, CRC, secondary data, and MST: `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_STEER_FIFO`, MSA timing/misc registers, `DP_DPHY_*`, `DP_SEC_*`, and `DP_MSE_*` cover link training status, pixel encoding/depth, stream enable/status, steering FIFO overflow/ack bits, video M/N timing, physical-layer training/test/CRC controls, secondary packet audio timing, and multi-stream allocation tables.
- AUX and GTC sync: `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, `AUX_INTERRUPT_CONTROL`, `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, `AUX_LS_DATA`, `AUX_DPHY_*`, and `AUX_GTC_SYNC_*` define software AUX transaction control/status, link-service AUX status, arbitration between software and DMCU users, electrical timing, GTC lock/error/status fields, and indexed GTC sync data.
- DVO and FBC: `DVO_*` masks configure digital video output enable/source/format/timing polarity and FIFO/CRC status. `FBC_*` masks configure frame buffer compression enable/source/coherency, start/stop delays, compression algorithms/depths, indexed lookup-table entries, debug CSR windows, misc error handling, and status.
- Formatter and line buffer: `FMT_*` defines clamping, forced output, truncation/dithering, CRC, and debug fields. `LB_*` defines data format, memory and vline/vblank status, sync reset selection, color keying, buffer urgency/status, and test debug fields.
- Multi-view and scaler pipeline: `MVP_*`, `DC_MVP_LB_CONTROL`, `SCL_*`, `VIEWPORT_*`, and `EXT_OVERSCAN_*` define AFR/multi-view flip controls, mixer/slave/FIFO/CRC/debug state, scaler coefficient RAM selection/data, tap counts, scale ratios/init phases, update locking, sharpening, viewport dimensions, overscan, and mode-change detection.
- Legacy VGA/DAC and analog support: `GEN*`, `DAC_*`, `SEQ*`, `CRT*`, `GRA*`, `ATTR*`, `VGA_*`, `D1VGA_CONTROL` through `D6VGA_CONTROL`, `VGADCC_DBG_DCCIF_C`, and `BPHYC_DAC_*` define VGA sequencer/CRTC/graphics/attribute register fields, render/cache/page controls, per-display VGA routing, interrupt/status clear bits, debug readback windows, and DAC calibration/analog monitor fields.
- Display pipe gating/power: `DPG_*` defines pipe arbitration weights, watermark masks, urgency thresholds, DPM/MCLK-change controls, stutter/self-refresh controls, non-latched stutter fields, repeater programming, and debug/test registers.
- Azalia/HDA audio controller and codec: `AZROOT_*`, `AZENDPOINT_*`, `GLOBAL_*`, `CORB_*`, `RIRB_*`, `IMMEDIATE_*`, `DMA_POSITION_*`, `OUTPUT_STREAM_DESCRIPTOR_*`, `AZALIA_F0_*`, `AZALIA_F2_*`, and `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` define HDA root/endpoint immediate command fields, global capabilities/control/status, interrupt routing, stream synchronization, command/response ring buffers, output stream descriptor controls, codec root/function parameters, converter controls, pin widget capabilities/configuration, speaker/channel/down-mix/audio descriptors, and the start of multichannel pin controls.

## Control Flow

There is no local runtime control flow. Control flow is indirect: driver code includes this header, selects a register field macro, and combines the field's `MASK` and `SHIFT` with register access helpers. Many status groups follow a hardware protocol pattern visible from the field names:

- status/clear pairs share the same bit position, such as `DMCU_PERFMON_INTERRUPT_STATUS*__*_INT_OCCURRED_MASK` and `*_INT_CLEAR_MASK`;
- interrupt groups commonly expose event, acknowledge, mask, and interrupt-status fields, for example `DP_STEER_FIFO`, `DP_VID_INTERRUPT_CNTL`, `AUX_INTERRUPT_CONTROL`, `LB_*_STATUS`, `MVP_FIFO_STATUS`, and `VGA_*`;
- indexed debug/data windows pair an index register with a data register and often include a write-enable bit, for example `DMCU_TEST_DEBUG_*`, `DP_TEST_DEBUG_*`, `FBC_TEST_DEBUG_*`, `FMT_TEST_DEBUG_*`, `LB_TEST_DEBUG_*`, `MVP_TEST_DEBUG_*`, `SCL_TEST_DEBUG_*`, `DPG_TEST_DEBUG_*`, and `VGA_TEST_DEBUG_*`;
- state-machine status fields are exposed as bit ranges rather than enum values, for example AUX RX/TX state, GTC sync lock/acquisition state, DP fast training state, and VGA mode auto-trigger state.

## State

This chunk encodes register state layout but stores no C state. The state represented by the constants is hardware state in memory-mapped DCE registers:

- single-bit enables, resets, masks, acks, interrupt-occurrence flags, and status bits;
- packed multi-bit fields for lane counts, pixel formats, stream IDs, watermarks, timing values, descriptor bytes, channel IDs, FIFO levels, scale ratios, viewport dimensions, and hardware state-machine states;
- full-register data windows using `0xffffffff` masks for debug, payload, command, response, address, and descriptor data registers;
- repeated register arrays expressed as separate macro names, such as `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, `FBC_IND_LUT0` through `FBC_IND_LUT15`, and per-pipe `D1VGA_CONTROL` through `D6VGA_CONTROL`.

Several fields intentionally alias the same bit positions for different read/write semantics, such as AUX arbitration request versus pending request fields, interrupt occurred versus clear fields, and status versus acknowledge fields. Consumers must preserve the hardware-specified semantics when writing those bits.

## Dependencies

This header has no direct includes in the chunk, but it depends on the rest of the ASIC register header set for complete use:

- register address definitions are expected in the matching DCE 8.0 register offset header, while this file provides only masks and shifts;
- consumer code must supply the register access helpers/macros that apply `MASK` and `SHIFT`;
- field names assume AMD DCE display hardware domains: DMCU, DisplayPort/AUX, DVO, FBC, FMT, LB, MVP, SCL, VGA, DPG, and Azalia/HDA audio;
- the file-level include guard and any adjacent register families are outside this chunk.

## Risks

- Boundary risk: line 8159 starts after `SLAVE_COMM_DATA_REG1` byte 0 and byte 1 definitions; line 11925 contains only the first mask of `AZALIA_F2_CODEC_PIN_CONTROL_MULTICHANNEL23_ENABLE`. A merged report must incorporate adjacent chunks before treating either group as complete.
- Generated-header risk: changing any mask, shift, or macro spelling can silently corrupt hardware register programming. These constants should normally be regenerated from the authoritative register database rather than hand-edited.
- Alias risk: names ending in `_MASK_MASK` are not typos in this generated convention; they are the mask constants for fields whose hardware field name itself ends in `_MASK`.
- Write-one/ack risk: clear and acknowledge fields often reuse event bit positions. Code using these macros must avoid generic read-modify-write behavior where hardware expects write-one-to-clear or write-one-to-ack semantics.
- Width/sign risk: some masks use the high bit (`0x80000000`) or full width (`0xffffffff`); consumers should use unsigned 32-bit arithmetic to avoid sign-extension or narrowing issues.
- Repetition risk: many families are mechanically repeated across counters, pipes, descriptors, or streams. Off-by-one copy mistakes in consumers can route interrupts or audio descriptors to the wrong block even when each macro value is individually valid.

## Unresolved Cross-Chunk References

- Previous chunk needed: complete `SLAVE_COMM_DATA_REG1` byte 0 and byte 1 masks/shifts are immediately before line 8159, along with preceding `MASTER_COMM_*` definitions.
- Next chunk needed: complete `AZALIA_F2_CODEC_PIN_CONTROL_MULTICHANNEL23_ENABLE` shifts and related fields continue after line 11925, followed by later multichannel enable groups.
- File-level merge needed: this chunk has no register offset definitions, include guard context, generation metadata, or consumer mapping. Those must be resolved from other chunks and companion headers before producing the final per-file research report.


### chunk_9775220256a8_0004 lines 11926-13127

# Chunk Research: chunk_9775220256a8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_8_0_sh_mask.h`
Line range: 11926-13127

## Scope

This chunk is the final portion of the generated AMD DCE 8.0 register field mask/shift header. It contains only `#define` preprocessor constants and the closing `#endif /* DCE_8_0_SH_MASK_H */`. The range starts in the middle of an Azalia F2 codec pin multichannel field group, continues through Azalia controller/F0 codec fields, then covers BLND, SI/CNV/SISCL display pipeline fields, and ends with XDMA field masks and shifts.

The file is declarative. It defines no functions, structs, enums, storage, or executable statements. The public surface is the macro namespace consumed by AMDGPU display/audio code to isolate bit fields within MMIO register values.

## APIs And Register Families

- Azalia F2 codec pin-control fields: multichannel enable/mute/channel-id fields for paired channels `23`, `45`, `67`, single channels `1`, `3`, `5`, `7`, multichannel mode, lip-sync response bytes, high-bit-rate audio capability/enable, sink info index/data, manufacturer/product IDs, sink description length, two port IDs, description bytes `0..17`, IEC 60958 channel status override fields `0..8`, association info, and digital output status.
- Azalia controller/audio engine fields: controller clock gating, audio DTO phase/module and force control, audio SCLK control, underflow filler sample, DMA non-snoop/isochronous controls for data/BDL/CORB/RIRB/DP paths, cyclic buffer position/sync, global capabilities, output payload and stream arbiter controls, debug registers, CRC0/CRC1 control/result/channel registers, indexed debug/data registers, stream index/data registers, FIFO sizing, latency counters, stream debug, and F0 endpoint index/data.
- Azalia F0 codec converter and pin fields: converter widget capabilities, format and stream/channel controls, digital converter flags, supported stream formats/rates, stripe/ramp/GTC embedding and delta debug fields, pin widget capabilities, pin capabilities, unsolicited response controls, pin sense, widget output enable, speaker/channel allocation, audio descriptors `0..13`, multichannel enable/mode fields, lipsync/HBR responses, sink info fields, hot plug/audio enable, forced unsolicited response, configuration default, IEC 60958 overrides, association info, and digital output status.
- BLND fields: blender mode, alpha mode, premultiplied/global alpha controls, stereo/mode control, PTI control, update pending/taken/lock bits, underflow interrupt flag/ack/mask/pipe index, vertical update locks for DCP/SCL clients, update status bits, debug mux/data, and indexed test debug access.
- SI and CNV fields: scan-in enable and clock/memory power controls, CNV input source/pipe/stereo/window/frame controls, window coordinates and size, update lock/status bits, source size, CSC bypass, CSC matrix coefficient pairs, rounding offsets, clamp limits, CRC test controls/results, debug selection/mode/status, and indexed CNV debug access.
- SISCL fields: coefficient RAM selector and tap data, scaler mode, tap counts, destination size, horizontal/vertical scale ratios and initial positions for Y/RGB and CbCr, round/clamp fields, overflow and coefficient-RAM conflict interrupt/status bits, outside-pixel/black-color strategy, CRC test fields, backpressure counters, and indexed SISCL debug access.
- XDMA fields: MC/PCIe client config, local surface tiling descriptors, interrupt stat/mask/ack fields, clock gating delays and disables, memory power controls, BIF error status/clear, perf/status fields, interface busy status, test debug access, RBBMIF read/write timing controls, power-gating control/write/status fields, and always-on XDMA debug index/data.

## Control Flow

There is no runtime control flow in this chunk. Downstream code supplies control flow by reading a register, masking with `*_MASK`, shifting by `*__SHIFT`, and writing updated values back through AMDGPU register helpers. The repeated `MASK`/`SHIFT` pairs encode how callers should extract or compose fields, but the header does not enforce ordering, valid values, or synchronization.

The only preprocessor control flow visible here is the file-level include guard close at the end of the chunk. The opening guard and earlier definitions are outside the requested range.

## State And Data Effects

The macros directly mutate no state. They describe bit fields for hardware state owned by several display and audio blocks:

- HDMI/DP audio state in Azalia codec/controller blocks, including EDID-like sink metadata, audio descriptor capabilities, channel mapping, HBR enablement, IEC 60958 channel-status overrides, DMA behavior, FIFO/latency accounting, CRC/debug status, and hot-plug/audio enable state.
- Blender state for alpha composition, update locking, underflow interrupt reporting, and pipeline update status.
- Scan-in/converter/scaler state for source selection, frame/window geometry, color-space conversion, clamp/range handling, CRC diagnostics, coefficient RAM programming, overflow/conflict interrupts, outside-pixel fill colors, and MCIF backpressure counters.
- XDMA state for PCIe/MC transactions, tiling layout, urgent/underflow/perf interrupts, clock and memory power management, interface errors, read/write timeout behavior, and SERDES/power-gating debug status.

Because these definitions are integer preprocessor constants, any incorrect mask or shift silently compiles and affects every caller that includes this header.

## Dependencies

- Consumers depend on sibling DCE 8.0 address headers for the actual register offsets. This `_sh_mask.h` chunk supplies field masks and shift values, not register addresses.
- The naming convention depends on AMD generated register naming: `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Register access helpers in AMDGPU display/audio code typically combine these macros with read-modify-write utilities.
- The Azalia definitions depend on the HDA/HDMI/DP audio register model, including converter nodes, pin widgets, IEC 60958 channel status fields, audio descriptors, stream/channel IDs, sink info, and unsolicited responses.
- BLND, SI, CNV, and SISCL masks depend on display pipeline blocks that are configured elsewhere in the driver; this chunk only describes the fields those blocks expose.
- XDMA masks depend on XDMA register definitions and consumers that understand PCIe/MC tiling, interrupt, clock-gating, memory-power, and power-gating semantics.
- The final `#endif` depends on the include guard opened earlier in the file.

## Risks And Invariants

- The chunk begins mid-register group. `AZALIA_F2_CODEC_PIN_CONTROL_MULTICHANNEL23_ENABLE__MULTICHANNEL23_ENABLE_MASK` is immediately before the requested range, while its `__SHIFT` and remaining fields are inside this chunk. A merged report should account for the split group.
- Field masks and shifts must remain paired. Many names repeat across F2 and F0 Azalia groups with similar field meanings but different register names or packing; mixing them can produce valid C with wrong hardware behavior.
- Several fields have repeated interrupt patterns: flag/stat, ack, mask, int status, and int type. The masks distinguish event state from acknowledgement and masking bits; using the wrong member can drop or fail to clear hardware events.
- Names such as `*_MASK_MASK` are generated names for fields whose hardware field is named `MASK`, not typographical duplicates. They should not be normalized without checking consumers and generator rules.
- Some fields cover full 32-bit values (`0xffffffff`) while others are narrow subfields. Callers must not shift full-width masks by signed types or assume all fields fit in 16 bits.
- Geometry and coefficient fields have nonuniform widths: CNV window coordinates are 12-bit, source/scaler sizes are 15-bit, SISCL scale ratios are 27-bit, CSC coefficients use 13-bit or 15-bit fields, and init fractions use 24 bits plus a 5-bit integer component. Incorrect width assumptions can truncate display calculations.
- Update lock/pending/taken fields in BLND and CNV imply hardware sequencing requirements, but those requirements are not visible in the header. Call sites need to preserve ordering around vertical updates and pipeline programming.
- XDMA interrupt masks distinguish master memory urgent, master underflow, slave read urgent, and perf measurement fields with stat/mask/ack bits packed in one register. A wrong bit position may acknowledge or mask the wrong interrupt source.
- The closing `#endif` terminates the entire header; edits near the end can affect include visibility for all earlier generated constants.

## Unresolved Cross-Chunk References

- Lines before 11926 contain the start of the `AZALIA_F2_CODEC_PIN_CONTROL_MULTICHANNEL23_ENABLE` group and earlier audio descriptor/F2 Azalia definitions.
- The include guard opening, file generator context, and earlier DCE 8.0 register families are outside this chunk.
- Address macros for these registers are not in this chunk; they should be resolved in companion DCE 8.0 `_d.h` headers or other generated address headers.
- Runtime users of these fields are outside this file. Inspect AMDGPU display/audio register access code to determine which fields are actively programmed for HDMI/DP audio, blender updates, scan-in/converter/scaler setup, and XDMA paths.
- Hardware reset values, legal enumerations, write-one-to-clear behavior, and required programming order are not encoded by these masks/shifts and must come from ASIC documentation, generator metadata, or downstream driver usage.

