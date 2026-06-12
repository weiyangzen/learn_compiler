# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_06da5ec878cc_0001: lines 1-4130
- chunk_b3c23577930a_0002: lines 4131-7765
- chunk_992f1c39529b_0003: lines 7766-11656
- chunk_4c3fe71c5f79_0004: lines 11657-15166
- chunk_3a260f5a8112_0005: lines 15167-16653

## Synthesized Findings

### chunk_06da5ec878cc_0001 lines 1-4130

# Chunk Research: chunk_06da5ec878cc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 1-4130

## Scope and Role

This chunk is the opening portion of the generated AMD DCE 10.0 register field mask/shift header. It contains the license, include guard `DCE_10_0_SH_MASK_H`, and preprocessor constants for bit masks and bit shifts used by the AMDGPU DRM display code when reading or programming DCE registers.

The chunk contains no functions, structs, enums, inline code, or executable control flow. Its API surface is the macro namespace itself: every field is exposed as a pair of `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants. Register address definitions are not in this file; this header supplies only bitfield extraction/insertion metadata.

## Visible APIs and Macro Families

- Lines 27-130 define display pipe power-gating and DC power-gating control/status fields: `PIPE0_PG_*` through `PIPE5_PG_*`, `DC_IP_REQUEST_CNTL`, `DC_PGFSM_*`, `DC_PGCNTL_STATUS_REG`, and DCPG debug index/data registers.
- Lines 131-401 define backlight PWM/ABM1 fields: BL1 PWM levels, ABM enable/source selection, ACE slope/offset/threshold registers, histogram/luma statistic fields, ABM sample-rate controls, ABM histogram result registers, overscan pixel values, master locks, and ABM debug access.
- Lines 403-1165 define CRTC/DCFE display timing, status, interrupt, sync, CRC, test-pattern, snapshot, stereo, static-screen, global-swap-lock, master-update, and debug fields. These include horizontal/vertical totals, blanking, sync A/B, vtotal min/max, trigger A/B controls, frame/count readbacks, vertical interrupt positions, and external timing sync loss/status controls.
- Lines 1167-1309 define DAC fields: enable/source select, CRC controls and signatures, sync tristate, autodetect configuration/status/interrupts, forced output, powerdown, comparator output, DAC power control, FIFO status, and DAC test debug registers.
- Lines 1311-1433 define generic performance counter/perfmon masks and shifts for event selection, counter state, interrupt status/ack, high/low values, and perfmon test debug registers.
- Lines 1435-1901 define DCCG clock and timing fields: reference/DP reference clock controls, AVSYNC/GTC/DS DTOs, DCCG debug, SMU interrupt glue, DAC/DVO clock enables, DCCG gate disable bits, CGTT delay registers, resync controls, micro/millisecond time bases, DISPCLK ramp controls, DCCG perfmon, CRTC0-5 pixel-rate controls, DP DTO phase/modulo pairs, DCCG soft resets, symbol-clock force controls, DVO clock skew controls, audio DTOs, and DCCG test clock/debug fields.
- Lines 1903-2067 define PLL/CPLL reserved macro-control words plus `DENTIST_DISPCLK_CNTL` and DC debug bus/output selection fields.
- Lines 2069-2625 define DMIF/MCIF/DCI memory-interface fields: address configuration, request/burst/underflow controls, arbitration controls, VMID fields, urgency override, MCIF write-combine, interface NACK status, RBBMIF timeout/status controls, DCI memory power status/control, DCI clock gating, DCI soft reset, and DCI debug access.
- Lines 2627-3409 define pipe DMIF buffer allocation, generic DC clock outputs, pad external signal selection, DC GPIO debug, UNIPHY A-G link/channel crossbar controls, UNIPHY impedance calibration, AUX/DCIO impedance calibration, pinstrap/DVO data config, LVTMA power sequencing and backlight PWM, DCIO GSL controls, GPU timer read/start-position fields, DCIO clock/debug/soft reset/DPHY selection, and DCIO debug data registers.
- Lines 3411-4130 define the start of the GPIO and pad-control section: DCIO debug registers, generic GPIO mask/A/EN/Y fields, DVO data GPIO fields, DDC1-DDC6/DDCVGA fields with AUX mode/polarity and drive strength bits, sync/genlock/HPD/power-sequence GPIO fields, pad strength controls, PHY AUX controls, I2C pad controls, DVO strength/vref/skew controls, DAC reserved macro words, and the first two UNIPHY reserved macro words.

## Control Flow

There is no C control flow in this chunk. The effective usage flow occurs in downstream code:

- Callers include this header alongside matching DCE 10.0 register offset headers.
- A field write is built by shifting a value by `*_SHIFT`, masking with `*_MASK`, and merging it into a register value.
- A field read masks a register value with `*_MASK` and shifts it back by `*_SHIFT`.
- Multi-register state transitions are implied by the register groups, such as lock/update-pending bits for ABM/BL/CRTC double-buffered registers, clear/ack bits for interrupts and NACK statuses, and enable/status pairs for clock, power, and reset controls.

## State Represented

- Power state is represented for pipes, DCFE/DCI memories, DCI/DCIO/DCCG soft resets, and clock-gating controls.
- Display timing state is represented by CRTC horizontal/vertical totals, blanking, sync, counters, vblank/update status, stereo, CRC windows, external timing sync, static-screen, GSL, and snapshot fields.
- Backlight/ABM state is represented by PWM level registers, ABM enable/source fields, adaptive contrast enhancement parameters, histogram/luma outputs, sample-rate controls, missed-frame flags, and register-lock bits.
- Memory-interface state is represented by DMIF/MCIF buffer allocation, arbitration, VMID, tiling/address configuration, urgency, NACK, timeout, and memory-power control/status fields.
- IO/link state is represented by UNIPHY link and lane controls, impedance calibration, AUX/DDC modes, HPD and sync GPIOs, LVTMA panel power sequencing, DVO pad strength/skew/vref, and DCIO debug/soft-reset fields.

## Dependencies

- The macro names depend on the generated DCE 10.0 register naming convention and must match the corresponding register-offset header for `dce_10_0`.
- Downstream AMDGPU display code depends on the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` pairing convention for read-modify-write helpers.
- This chunk depends only on the C preprocessor; it has no includes and introduces no type or symbol dependencies beyond the include guard.
- Semantic meaning for many fields depends on AMD display hardware documentation or adjacent generated headers. For example, values for selector fields such as `*_SOURCE_SELECT`, `*_MODE_SEL`, `*_CLK_SEL`, `*_FRAME_START_DISP_SEL`, and `*_XBAR_SOURCE` are not enumerated here.

## Risks and Invariants

- The header is generated-style hardware metadata. Changing a numeric mask or shift can silently misprogram hardware registers, affecting display timing, clocking, power gating, memory fetch, GPIO/DDC/AUX, or panel sequencing.
- Every usable field should appear as a mask/shift pair. Downstream helpers typically assume both macros exist and share the same base name.
- Many register field names contain `MASK_MASK`, such as GPIO mask fields and perf-counter mask fields. This is intentional naming from a field named `*_MASK`, not a duplicated typo.
- Several fields are clear/ack/status/update-pending bits. Treating those as normal persistent configuration bits in caller code can clear interrupts, acknowledge errors, or race with hardware double-buffer updates.
- Numerous control fields are repeated across pipes, links, DDC pads, and CRTC instances. Copy/paste mistakes between instance numbers would compile cleanly because the macro forms are nearly identical.
- Full-width `0xffffffff` masks and high-bit masks such as `0x80000000` require unsigned-aware use in callers to avoid sign-extension or promotion surprises in hand-written expressions.
- Reserved macro-control registers expose full-width masks but no semantics. They should not be treated as ordinary configurable feature registers without cross-checking hardware documentation.

## Unresolved Cross-Chunk References

- The file continues after line 4130. The visible chunk ends at `UNIPHY_MACRO_CNTL_RESERVED1`; additional UNIPHY, digital encoder, audio, HDMI/DP, and other DCE field groups may continue in later chunks.
- Register offsets, register block base addresses, and any helper macros/functions that consume these masks are outside this chunk.
- Enumerated meanings for selector/mode fields are not present here and must be resolved from hardware documentation or other AMDGPU headers/source.
- Any duplicated patterns across DCE versions cannot be validated from this chunk alone; comparing `dce_10_0_sh_mask.h` against adjacent DCE generation headers would be a separate cross-file task.


### chunk_b3c23577930a_0002 lines 4131-7765

# Chunk Research: chunk_b3c23577930a_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 4131-7765

## Scope

This chunk is a generated-style register field mask/shift header slice for AMD DCE 10.0 display hardware. It contains only C preprocessor `#define` constants, with no functions, structs, executable statements, includes, or conditional compilation in the visible range. The exposed "API" is the macro namespace consumed by register read/modify/write helpers elsewhere in the AMD DRM driver.

Every visible line in the requested range is a `#define`; the chunk contributes 3635 macro definitions. The usual shape is:

- `<REGISTER>__<FIELD>_MASK <hex-mask>`
- `<REGISTER>__<FIELD>__SHIFT <hex-shift>`

Consumers combine these with the matching register-address macros from adjacent generated headers, and with accessor helpers/macros outside this chunk, to compose or decode MMIO register values.

## Register Families and API Surface

The beginning of the chunk finishes PHY reserved macro-control fields:

- `UNIPHY_MACRO_CNTL_RESERVED2` through `UNIPHY_MACRO_CNTL_RESERVED31`, each exposing a full-width `UNIPHY_MACRO_CNTL_RESERVED` field with mask `0xffffffff` and shift `0`.
- `DCRX_PHY_MACRO_CNTL_RESERVED0` through `DCRX_PHY_MACRO_CNTL_RESERVED379`, each exposing a full-width `DCRX_PHY_MACRO_CNTL_RESERVED` field.
- `DPHY_MACRO_CNTL_RESERVED0` through `DPHY_MACRO_CNTL_RESERVED63`, each exposing a full-width `DPHY_MACRO_CNTL_RESERVED` field.

The DCP/graphics section defines masks and shifts for display plane and overlay programming:

- Primary graphics plane: `GRPH_ENABLE`, `GRPH_CONTROL`, `GRPH_SWAP_CNTL`, primary/secondary surface addresses, pitch, high address registers, surface offsets, start/end coordinates, update/flip controls, DFQ controls/status, interrupt status/control, compression surface address/pitch, XDMA recovery/underflow, and stereo flip state.
- Overlay plane: `OVL_ENABLE`, `OVL_CONTROL1`, `OVL_CONTROL2`, swap control, primary/secondary surface addresses, pitch, offsets, start/end coordinates, update state, DFQ state, edge-pixel control, secondary stereo flip fields, and high address fields.
- Color and scaling pipe: prescale controls/values for graphics and overlay, input/output CSC matrix registers, common matrix A/B transform registers, denorm, output rounding/clamp, color key ranges, degamma, gamut remap, spatial dither, random seeds, LUT access, and regamma LUT/region programming.
- Cursor and alpha: `CUR_CONTROL`, cursor surface address/high address, size, position, hot spot, color registers, update state, request filter, stereo control, plus `ALPHA_CONTROL`.
- Debug/test/CRC: DCP CRC control/mask/current/last, DCP debug/test index/data, line-buffer gap fields, GSL sync/update controls, `HW_ROTATION`, and `DCP_DEBUG2`.

The digital output/audio section defines masks and shifts for front-end/back-end output generation:

- DIG front end/back end: `DIG_FE_CNTL`, `DIG_OUTPUT_CRC_CNTL`, CRC result, clock/test/random patterns, FIFO status, DISPCLK switch status/control, `DIG_BE_CNTL`, `DIG_BE_EN_CNTL`, lane enable, test/debug index/data, and FE test/debug index/data.
- HDMI packetization: `HDMI_CONTROL`, `HDMI_STATUS`, audio packet control, ACR packet control/status, VBI packet control, infoframe controls, generic packet controls, and general control packet (`HDMI_GC`) fields.
- AFMT audio/infoframe data: `AFMT_AUDIO_PACKET_CONTROL2`, ISRC packet data blocks, AVI infoframe payload registers, MPEG infoframe fields, generic packet header/bytes, audio info fields, IEC 60958 channel status registers, audio CRC controls/results, ramp/test controls, status, VBI packet control, infoframe control, source select, and DTO debug control.
- TMDS/LVDS output: `TMDS_CNTL`, control characters, feedback selection, stereosync select, sync char patterns, TMDS debug controls, CTL bits, DC balancer controls, CTL0/1 and CTL2/3 generation controls, TMDS debug taps 1-13, `LVDS_DATA_CNTL`, and lane enable.

The DMCU section defines masks for the display microcontroller control plane:

- Core control/status: `DMCU_CTRL`, `DMCU_STATUS`, PC and firmware address registers, firmware checksum high/low, firmware checksum sample-byte selection, and uC clock gating/read-delay fields.
- RAM access: ERAM/IRAM host access enable bits, auto-increment controls, read/write addresses, byte enables, byte mode flags, and read/write data fields.
- Event and interrupt routing: software interrupt generation, internal interrupt code, internal-to-host trigger, internal uC interrupt status bits, static-screen interrupt status/occurred/clear bits, DMCU interrupt status, host enable masks, uC enable masks, and uC IRQ/XIRQ routing select masks.
- Communication mailbox: master/slave communication data registers split into byte fields, command registers split into byte fields, master/slave interrupt bits, and slave message-in-progress status.
- DMCU debug/test: test debug index/data and scratch register fields.

The tail of the chunk covers DMCU performance-monitor interrupt state:

- `DMCU_PERFMON_INTERRUPT_STATUS1` maps DCI, DCO, and DCCG perfmon counters 0-7 plus counter-off events to occurred/clear bits.
- `DMCU_PERFMON_INTERRUPT_STATUS2` maps DCFE0-2 perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS3` maps DCFE3-5 perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS4` maps WB and DCRX perfmon counters and counter-off events.
- `DMCU_PERFMON_INTERRUPT_STATUS5` maps DCFEV perfmon counters and its counter-off event.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK1` maps DCI/DCO/DCCG perfmon interrupt enable-to-uC fields.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` begins DCFE perfmon interrupt enable-to-uC fields and continues beyond this chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors the generated register table order. The operational control flow is indirect:

1. A consumer chooses a register and field macro pair.
2. The consumer shifts a field value by `<FIELD>__SHIFT`.
3. The consumer masks with `<FIELD>_MASK`.
4. The consumer writes, clears, or decodes a hardware register through external MMIO helpers.

Several interrupt-status registers intentionally reuse the same bit for `*_INT_OCCURRED` and `*_INT_CLEAR`. That suggests write-one-to-clear semantics, but the actual write behavior is owned by hardware and by consumers outside this chunk.

## State Model

This header stores no C state. It describes hardware state layout:

- Full-register reserved regions for PHY macro control blocks, mostly as opaque 32-bit fields.
- Plane state fields for graphics and overlay surfaces, including addresses, pitches, formats, tiling, stereo updates, DFQ, compression, and underflow tracking.
- Color pipeline state for CSC, gamut remap, degamma/regamma LUTs, dithering, prescale, clamps, and color-keying.
- Cursor position, image, size, hot spot, color, stereo, and update-pending state.
- Digital-output state for HDMI/AFMT/TMDS/LVDS packetization, clocking, debug, CRC, and lane control.
- DMCU firmware/RAM/mailbox/interrupt routing state.
- Perfmon interrupt pending/clear/enable state across display subblocks.

Because all values are masks and shifts, correctness depends on the generated constants matching the target ASIC register specification.

## Dependencies

Visible dependencies are entirely external:

- Register address definitions for the same DCE 10.0 registers, likely in sibling generated `*_d.h` or related ASIC register headers.
- AMD DRM register accessor helpers that understand the `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming convention.
- Call sites in the DCE display, audio, HDMI/DP, cursor, plane, DMCU, and perfmon code that use these macros to program hardware.
- Hardware semantics for clear-on-write bits, status bits, indexed debug registers, LUT access, RAM access, and mailbox handshakes.

No local include or type dependency is introduced in this range.

## Risks

- Generated-header drift is the primary risk. A wrong mask or shift silently corrupts hardware programming, often without compiler diagnostics.
- Many interrupt `*_CLEAR` masks equal their corresponding `*_OCCURRED` masks. Consumers must avoid read/modify/write patterns that accidentally clear pending interrupts while only intending to inspect status.
- Full-width reserved fields expose opaque registers as writable masks. Any consumer that writes these without ASIC-specific knowledge can alter undocumented PHY behavior.
- Address and high-address fields split surfaces across low/high registers. Consumers must coordinate low/high writes and update locks to avoid transient invalid addresses.
- LUT and indexed debug registers depend on sideband index/write-enable state. Using masks correctly is necessary but not sufficient; register ordering matters outside this header.
- DMCU RAM and mailbox fields expose host access, auto-increment, byte-enable, command, interrupt, and message-in-progress bits. Race handling and polling are external responsibilities.
- The chunk ends mid-family at `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2`, so any whole-family reasoning about perfmon-to-uC enables requires the next chunk.

## Unresolved Cross-Chunk References

- Lines before 4131 likely define the first `UNIPHY_MACRO_CNTL_RESERVED*` entries and earlier DCE register masks; this chunk starts at `UNIPHY_MACRO_CNTL_RESERVED2`, so the UNIPHY reserved family is incomplete here.
- The matching register address macros are not visible in this chunk and must be resolved in sibling ASIC register definition headers.
- Consumer code that interprets fields such as `GRPH_CONTROL`, `OVL_CONTROL1`, `HDMI_CONTROL`, `AFMT_AUDIO_PACKET_CONTROL`, `DMCU_CTRL`, and interrupt status/clear fields is outside this chunk.
- `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` continues past line 7765; this chunk only includes fields through `DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN`.
- Whole-file merged research should reconcile this chunk with neighboring chunks to group repeated generated families, avoid double-counting partially visible register blocks, and identify actual call sites.


### chunk_992f1c39529b_0003 lines 7766-11656

# Chunk Research: chunk_992f1c39529b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 7766-11656

## Scope

This chunk is a generated-style AMD DCE 10.0 register field mask header region. It contains only C preprocessor `#define` constants, using the consistent naming form `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. There are no function definitions, types, variables, includes, conditionals, or executable statements in this range.

The chunk starts inside `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2`: line 7766 is the shift macro for `DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN`, while its matching mask macro is immediately before the requested range. The chunk ends inside `PLL_CNTL`: line 11656 defines `PLL_ANTIGLITCH_RESETB__SHIFT`, and later `PLL_CNTL` fields continue after the requested range.

## APIs and Data Definitions

The visible "API" is a large set of compile-time constants for clients that read, modify, or compose DCE register values. Each field generally appears as a pair:

- `..._MASK`: a bit mask already positioned within a 32-bit register value.
- `...__SHIFT`: the least-significant bit position for that field.

Major register areas covered by this chunk:

- DMCU performance-monitor interrupt routing at lines 7766-8340:
  - `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` through `MASK5` for enabling counter and counter-off interrupts toward the display microcontroller.
  - `DMCU_PERFMON_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` through `SEL5` for selecting XIRQ/IRQ routing of those same counter interrupt sources.
  - `DMCU_PERFMON_INTERRUPT_TO_HOST_EN_MASK1` through `MASK5` for enabling performance-monitor interrupts toward the host.
  - The repeated fields cover `DCI`, `DCO`, `DCCG`, `DCFE0` through `DCFE5`, `WB`, `DCRX`, and `DCFEV` performance counter blocks.
- DMCU DisplayPort receiver interrupt state and routing at lines 8341-8572:
  - `DMCU_DPRX_INTERRUPT_STATUS1` exposes status bits for DP sink/receiver link training, aux, payload, audio/video, HPD, timer, generic, and DMCU source events.
  - `DMCU_DPRX_INTERRUPT_TO_UC_EN_MASK1` and `DMCU_DPRX_INTERRUPT_TO_UC_XIRQ_IRQ_SEL1` provide enable and XIRQ/IRQ select bits for those receiver interrupt sources.
- DisplayPort link, stream, physical-layer, secondary-packet, and MST controls at lines 8573-8874:
  - Link and stream registers include `DP_LINK_CNTL`, `DP_PIXEL_FORMAT`, `DP_CONFIG`, `DP_VID_STREAM_CNTL`, `DP_LINK_FRAMING_CNTL`, `DP_VID_TIMING`, `DP_VID_N`, `DP_VID_M`, `DP_VID_MSA_VBID`, and `DP_VID_INTERRUPT_CNTL`.
  - DPHY registers include training pattern, symbol, 8b/10b, PRBS, scrambling, CRC, MST CRC, and fast-training fields.
  - Secondary-data and MST registers include `DP_SEC_CNTL`, framing registers, audio M/N readback registers, timestamp, packet control, `DP_MSE_RATE_*`, `DP_MSE_SAT*`, and MSE timing/misc fields.
  - `DP_TEST_DEBUG_*` and `DP_FE_TEST_DEBUG_*` expose index/data debug accessors.
- AUX channel controls and status at lines 8875-9224:
  - `AUX_CONTROL`, `AUX_SW_CONTROL`, `AUX_ARB_CONTROL`, and `AUX_INTERRUPT_CONTROL` define software AUX transaction control, arbitration, and interrupt masking.
  - `AUX_SW_STATUS`, `AUX_LS_STATUS`, `AUX_SW_DATA`, and `AUX_LS_DATA` expose AUX transaction state and payload fields.
  - `AUX_DPHY_*` controls/status cover AUX PHY transmit/receive behavior.
  - `AUX_GTC_SYNC_*` registers cover global time-code sync control, errors, controller status, sync status, sync data, and phase-offset override.
  - `DP_AUX_DEBUG_A` through `DP_AUX_DEBUG_Q` expose full-width debug readback/data fields.
- DVO, frame-buffer compression, formatter, line-buffer, and MVP blocks at lines 9225-10174:
  - DVO macros cover enable, source select, output, control, CRC, FIFO error status, and debug index/data fields.
  - FBC macros cover compression control/mode, idle masks, start/stop delay, debug registers, indirect LUT entries, CSM region offsets, client-region mask, CSR debug access, misc control, status, and test debug.
  - FMT macros cover component clamp, dynamic expansion, output control, forced output data, bit depth, dithering seeds and pattern control, CRC generation/signature fields, and debug selectors.
  - `LB_*` and `LBV_*` macros cover line-buffer data formats, memory control/status, vertical line/vblank status, sync reset, color keying, urgency, buffer status, and debug registers. `LBV` adds chroma-related counter fields.
  - MVP macros cover AFR flip mode/FIFO, flip line insertion, MVP control registers, FIFO status, slave status, in-band counters, black keyer, CRC, receive counters, and debug registers.
- Scalar, viewport, color-management, gamma, and unpacked graphics-plane controls at lines 10175-10990:
  - `SCL_*` and `SCLV_*` macros define coefficient RAM selection/tap data, modes, taps, filter scale ratios and initial phases, rounding offsets, update controls, viewport starts/sizes, overscan, mode-change detection, and debug fields.
  - `COL_MAN_*`, `INPUT_CSC_*`, `OUTPUT_CSC_*`, `PRESCALE_*`, `DENORM_CLAMP_*`, and `GAMMA_CORR_*` macros define color-management update, color-space conversion matrices, prescale, denormal clamp ranges, gamma LUT access, and two gamma-region sets.
  - `UNP_*` macros define unpacked graphics enable/control, swap control, primary/secondary luma/chroma surface addresses and high parts, pitch, offsets, coordinates, update, in-use address reporting, DFQ status/control, interrupts, stereo sync flip, CRC, rotation, and debug fields.
- Legacy VGA/DAC/indexed register and VGA control macros at lines 10991-11554:
  - Generic VGA sequencer/CRTC/graphics/attribute fields include `GENMO_*`, `GENFC_*`, `GENS*`, `DAC_*`, `SEQ*`, `CRT*`, `GRA*`, and `ATTR*`.
  - VGA high-level controls include render control, source select, sequencer reset control, mode control, surface pitch/height, memory base and display buffer surface addresses, HDP/cache control, per-pipe `D1VGA_CONTROL` through `D6VGA_CONTROL`, status, interrupt control/status/clear, main/test control, page address registers, and debug index/data fields.
- Analog output and PLL setup at lines 11555-11656:
  - `BPHYC_DAC_MACRO_CNTL` and `BPHYC_DAC_AUTO_CALIB_CONTROL` define DAC analog white level/fine control, bandgap adjustment, monitor/core monitor, calibration enable/mask/wait, and calibration completion.
  - `PLL_REF_DIV`, `PLL_FB_DIV`, `PLL_POST_DIV`, `PLL_SS_AMOUNT_DSFRAC`, `PLL_SS_CNTL`, `PLL_DS_CNTL`, `PLL_IDCLK_CNTL`, and the beginning of `PLL_CNTL` define display PLL divisors, spread-spectrum controls, delta-sigma controls, ID clock enables/drive strengths, and early PLL reset/power/reference-clock fields.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor simply substitutes constants into C code that includes this header.

The implied hardware-control flow is external:

- Consumers choose a DCE register, clear or set fields using the visible masks, shift values into position using the visible shifts, and perform MMIO reads/writes elsewhere.
- Interrupt programming is represented as parallel status, enable-mask, host/UC routing, and XIRQ/IRQ-select fields, but actual interrupt acknowledgement and dispatch live outside this header.
- Indexed debug and legacy VGA-style registers use index/data macro pairs, but the sequencing of writes to index registers and reads/writes of data registers is not encoded here.

## State and Invariants

All visible state is immutable compile-time register layout state.

Important invariants:

- Most fields have exactly one mask and one shift macro. Consumers depend on the mask and shift describing the same bitfield.
- Many single-bit fields use masks such as `0x1`, `0x2`, `0x4`, and shifts `0x0`, `0x1`, `0x2`; wider fields use contiguous masks such as `0x3`, `0x30`, `0xff`, `0x3ff`, or `0xffffffff`.
- DMCU performance-monitor interrupt groups are patterned by source block and counter number. Counter 0-7 fields usually occupy bits 0-23 in groups of eight, while counter-off fields appear at higher bits such as 24-26.
- Per-instance display-pipe macros are duplicated across numeric pipes and planes, for example `D1VGA_CONTROL` through `D6VGA_CONTROL`, `DCFE0` through `DCFE5`, and luma/chroma `_L`/`_C` graphics-plane address fields.
- Several registers expose full-width data fields with mask `0xffffffff` and shift `0`, especially debug and address/data registers.
- Status, clear, mask, and enable registers have related names but may have different read/write side effects in hardware. This chunk provides only bit layout, not access semantics.

## Dependencies

The chunk depends on external context for meaning:

- Register address definitions are not in this chunk. They are expected to come from the paired DCE 10.0 register offset headers, commonly named alongside this file in `asic_reg/dce`.
- MMIO accessor helpers, read-modify-write helpers, and field composition macros in the AMDGPU/DC driver consume these `_MASK` and `__SHIFT` constants.
- Hardware semantics come from the DCE 10.0 ASIC register specification. This header does not define legal enum values, reset values, side effects, timing requirements, or sequencing requirements.
- Display subsystems referenced by names in this chunk include DMCU, DisplayPort, AUX, DVO, FBC, FMT, LB/LBV, MVP, SCL/SCLV, color management, UNP graphics, VGA, DAC, and PLL blocks.
- The file is likely generated from AMD register metadata. Keeping it synchronized with the corresponding address header and generated register model is more important than local formatting style.

## Risks

- Incorrect masks or shifts can compile cleanly but program the wrong hardware bits, causing display bring-up failures, incorrect interrupt routing, bad link training, corrupted scanout, or analog/PLL misconfiguration.
- The chunk starts and ends mid-register-family, so local validation cannot prove pair completeness for `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2` or `PLL_CNTL`.
- Repeated field patterns make copy/paste and off-by-one mistakes hard to spot, especially across counter numbers, display pipe numbers, luma/chroma variants, and status/enable/select register families.
- Status and clear registers may use write-one-to-clear or latched read semantics, but those side effects are not visible in this header. A consumer using these masks without the hardware programming guide can acknowledge or mask interrupts incorrectly.
- The PLL and DAC fields affect analog and clocking behavior. Wrong encodings may produce unstable clocks or invalid output timing even though the bitfield operation itself is syntactically correct.
- Full-width masks such as `0xffffffff` leave no room for field isolation mistakes; consumers must still ensure that the target register is safe to overwrite as a whole.
- Debug index/data pairs and legacy VGA indexed registers require external access ordering. These macros do not prevent races or incorrect index selection.

## Unresolved Cross-Chunk References

- The matching mask for line 7766, `DMCU_PERFMON_INTERRUPT_TO_UC_EN_MASK2__DCFE1_PERFMON_COUNTER1_INT_TO_UC_EN_MASK`, is before this chunk.
- The rest of `PLL_CNTL` after `PLL_ANTIGLITCH_RESETB__SHIFT` is in the next chunk, including additional PLL control/status fields visible just past line 11656.
- Register offset macros and any register-list structures for all names in this chunk are outside the requested range.
- The users that compose these masks into MMIO operations are outside this header chunk.
- Legal field value enumerations, reset values, and hardware side effects for interrupt, AUX, DP, FBC, scaler, VGA, DAC, and PLL registers are not visible here.


### chunk_4c3fe71c5f79_0004 lines 11657-15166

# Chunk Research: chunk_4c3fe71c5f79_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 11657-15166

## Scope

This chunk is a generated-style AMD DCE 10.0 ASIC register bitfield header segment. It contains only C preprocessor `#define` constants, almost entirely paired `*_MASK` and `*__SHIFT` macros used by DRM/AMDGPU code to isolate and position fields in memory-mapped display, audio, hotplug, PLL, writeback, and interrupt registers.

The requested range starts inside the `PLL_CNTL` register field list and ends inside the `DISP_INTERRUPT_STATUS_CONTINUE5` register field list. Within the range there are 3,510 `#define` lines and 533 visible register-name groups.

There are no functions, structs, enums, storage definitions, includes, or conditional compilation blocks in this chunk.

## APIs And Data Surface

The API surface is the macro namespace exported by this header. Each macro follows the common AMD register-header pattern:

- `<REGISTER>__<FIELD>_MASK` gives the raw bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit shift for the same field.

Primary register families visible in this chunk include:

- PLL and PPLL controls: `PLL_CNTL`, `PLL_ANALOG`, `PLL_VREG_CNTL`, `PLL_UNLOCK_DETECT_CNTL`, `PLL_DEBUG_CNTL`, `PLL_UPDATE_LOCK`, `PLL_UPDATE_CNTL`, `PLL_XOR_LOCK`, `PLL_ANALOG_CNTL`, `VGA25/28/41_PPLL_*`, `DISPPLL_BG_CNTL`, `PPLL_DIV_UPDATE_DEBUG`, `PPLL_STATUS_DEBUG`, `PPLL_DEBUG_MUX_CNTL`, and `PPLL_SPARE*`.
- UNIPHY physical-layer controls: `UNIPHY_TX_CONTROL1` through `UNIPHY_TX_CONTROL4`, `UNIPHY_POWER_CONTROL`, `UNIPHY_PLL_FBDIV`, `UNIPHY_PLL_CONTROL1/2`, `UNIPHY_PLL_SS_*`, synchronization, BIST, debug, test-output, TMDP, and TPG registers.
- Display pipe and power gating controls: `DPG_PIPE_ARBITRATION_CONTROL*`, `DPG_WATERMARK_MASK_CONTROL`, `DPG_PIPE_URGENCY_CONTROL`, `DPG_PIPE_DPM_CONTROL`, `DPG_PIPE_STUTTER_CONTROL`, `DPG_PIPE_NB_PSTATE_CHANGE_CONTROL`, `DPG_PIPE_STUTTER_CONTROL_NONLPTCH`, repeater/debug/test registers.
- Azalia/HDA audio controller and codec registers: `AZROOT_*`, `AZENDPOINT_*`, `AZALIA_F0_*`, `AZALIA_F2_*`, global controller registers, CORB/RIRB DMA registers, stream descriptors, pin/converter controls, audio descriptors, GTC embedding/offsets, CRC controls, memory power controls, stream debug, and audio interrupt/status controls.
- Blender/writeback/converter controls: `BLND_CONTROL*`, `SM_CONTROL2`, `BLND_UPDATE`, `BLND_UNDERFLOW_INTERRUPT`, `BLND_V_UPDATE_LOCK`, `BLND_REG_UPDATE_STATUS`, `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_*`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, `CNV_CSC_*`, `CNV_TEST_*`, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `CNV_INPUT_SELECT`, and `WB_SOFT_RESET`.
- DC front-end, hotplug, scratch, and interrupt status registers: `DCFE_*`, `DCFEV_*`, `DCFEV_DMIFV_*`, `DC_HPD_*`, `DCO_SCRATCH*`, `DCE_VCE_CONTROL`, `DISP_INTERRUPT_STATUS`, and continuation registers `DISP_INTERRUPT_STATUS_CONTINUE` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE5`.

Representative fields expose hardware control/status semantics such as PLL reset/power-down/lock/calibration, pre-emphasis and voltage swing, PLL spread-spectrum settings, UNIPHY test/debug state, HDA stream buffer positions and command rings, codec converter formats and channel mappings, audio presence and format-change status, writeback/conversion CSC matrix terms, HPD RX/connection state, and display interrupt bits for CRTC, DIG, AUX, HPD, underflow, vertical-line, vertical-blank, external timing sync, writeback scaler, and buffer-manager events.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is created by consumers that include this header and use the masks/shifts in read-modify-write sequences or status decoding, typically with helpers/macros elsewhere in the AMD DRM driver.

The logical flow inside the file is register-table ordering rather than code flow:

1. The chunk begins in the tail of generic PLL bitfields, then covers VGA PPLL variants and UNIPHY transmitter/PLL state.
2. It transitions to display pipe gating/watermark controls.
3. The largest middle section maps Azalia/HDA controller, output codec, and input codec fields.
4. It then covers blender/writeback/converter and DC front-end controls.
5. The final section maps the chained display interrupt status registers, where high bit 31 of each continuation register points to the next continuation register.

The `DISP_INTERRUPT_STATUS*` groups are particularly flow-like from a status-walk perspective: `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE` leads to `DISP_INTERRUPT_STATUS_CONTINUE`, which can lead through continuation registers `2`, `3`, `4`, and `5`.

## State And Ownership

This chunk owns no mutable state. It defines compile-time numeric constants that describe hardware register layouts. State exists only in the underlying DCE 10.0 hardware registers and in driver code that reads, modifies, writes, or interprets those registers.

Important state categories represented by the macros:

- PLL/PPLL/UNIPHY state: clock source selection, divider/calibration status, lock detection, bias/analog trims, spread spectrum, PLL enable/reset, transmitter electrical settings, BIST/test/debug outputs, and TMDP/TPG controls.
- Power and display pipe state: stutter, DPM, NB p-state, watermark mask/control, urgency, arbitration, and repeater/debug fields.
- Audio state: HDA global capabilities/control/status, CORB/RIRB ring pointers, immediate command interfaces, stream descriptor controls, codec power/reset, pin presence and unsolicited responses, channel status/infoframe/multichannel settings, audio descriptor data, GTC embedding, CRC state, memory power gating, and enabled/disabled/format-change interrupt status.
- Blender/writeback/converter state: blending enable/mode, stereo/alpha controls, update locks/status, underflow interrupt, writeback configuration, converter format/source/window, CSC coefficients/clamps/rounding, test CRCs, and debug selection.
- Hotplug/front-end/interrupt state: HPD connect/RX interrupt status and controls, debounce/filter timing, scratch registers, VCE/display interaction control, and per-pipe display interrupt status bits.

Macro consumers must preserve register ownership and hardware sequencing rules defined outside this header. These macros do not encode reset values, access permissions, write-one-to-clear behavior, volatile ordering, or required delays.

## Dependencies

This chunk depends on the rest of the generated ASIC register header set for complete register access:

- The corresponding address/offset header, usually a sibling `*_d.h` or register-offset header, is needed to know which MMIO register a mask/shift applies to.
- Driver-side register access helpers are needed to perform reads/writes and field packing, such as AMDGPU/DC macros that combine a `MASK` and `SHIFT` with an MMIO address.
- Earlier and later portions of `dce_10_0_sh_mask.h` define adjacent register field groups and boundary-completing macros not visible in this requested range.
- Hardware documentation or the generator database is needed for semantic details not represented by macro names, including legal values, reset values, side effects, and read/write permissions.

Visible dependencies by subsystem include DCE display clocking/PHY code for PLL and UNIPHY fields, display pipe/power management code for DPG/DCFE fields, audio/HDA code for `AZALIA_*` fields, writeback/converter code for `WB_*` and `CNV_*` fields, hotplug/AUX handling for `DC_HPD_*` and `AUX*` interrupt fields, and display interrupt handling for `DISP_INTERRUPT_STATUS*` fields.

## Risks And Edge Cases

The chunk starts mid-register: earlier `PLL_CNTL` fields such as reset, power-down, bypass, post-div source, VCO/refclk selection, and anti-glitch fields are outside this range. A merged per-file report should avoid treating this chunk as the complete `PLL_CNTL` definition.

The chunk ends on `DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_TRIGA_INTERRUPT_MASK` at line 15166. Its matching `DISP_INTERRUPT_STATUS_CONTINUE5__CRTC6_TRIGA_INTERRUPT__SHIFT` macro is on the next line outside the requested range, so this chunk contains one visibly incomplete mask/shift pair at its trailing boundary.

Because this is a generated bitfield header, small numeric mistakes have high impact: an incorrect mask or shift can make driver code touch the wrong hardware bit, potentially breaking display clocks, PHY training, audio, hotplug, writeback, or interrupt handling. The header itself provides no type checking or range checking.

Several register families are repeated with numeric or lettered instance names, such as `VGA25/28/41`, `AUDIO_DESCRIPTOR0..13`, `SINK_DESCRIPTION0..17`, `AZALIA_CRC0/1`, `AZALIA_INPUT_CRC0/1`, `CRTC1..6`, `DIGB..DIGF`, `AUX2..6`, and `DC_HPD2..6`. Copy/paste or generator drift between instances would be easy to miss during manual review.

Some fields have shared or generic names across different registers, for example `ENABLE`, `POWER_CONTROL`, `FORMAT_CHANGED`, `CHANNEL_ID`, `LPIB`, `PRESENCE_DETECT`, and `PLL_UPDATE_PENDING`. Consumers must always qualify them with the full register macro name; using field-name-only assumptions would be unsafe.

The display interrupt status continuation chain is sensitive to bit 31 continuation flags. Missing a continuation status bit can cause later interrupt banks to be skipped; reading all continuation registers unconditionally may be safer in some handlers but must match the hardware's intended protocol.

This header does not state whether status bits are sticky, clear-on-read, write-one-to-clear, or level-sensitive. That behavior must be recovered from register documentation or caller code.

## Unresolved Cross-Chunk References

The complete `PLL_CNTL` field list begins before line 11657. Earlier fields and their semantics must be merged from the previous chunk.

The complete `DISP_INTERRUPT_STATUS_CONTINUE5` field list continues after line 15166. At minimum, the missing shift for `CRTC6_TRIGA_INTERRUPT` and later fields for CRTC6 trigger/vsync, DIGF, HPD6, AUX6, external timing sync, vertical interrupts, and continuation to `DISP_INTERRUPT_STATUS_CONTINUE6` are outside this range.

Address macros for all register groups are outside this chunk and likely outside this `*_sh_mask.h` file. Any report that maps fields to actual MMIO offsets must consult the matching DCE 10.0 register definition header.

Legal enumerated values for multi-bit fields such as PLL source selections, spread-spectrum controls, UNIPHY voltage/pre-emphasis settings, HDA format fields, converter format fields, CSC selection, and interrupt control modes are not defined in this chunk.

Driver call sites that use these macros are not in this file. The exact runtime sequencing, locking, register-update protocol, and interrupt-clearing behavior remain cross-file concerns for AMDGPU/DC display, audio, hotplug, and writeback code.


### chunk_3a260f5a8112_0005 lines 15167-16653

# Chunk Research: chunk_3a260f5a8112_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h`
Line range: 15167-16653

## Scope

This chunk is the final portion of the DCE 10.0 register mask/shift header. It contains only preprocessor constants and the closing include guard for `DCE_10_0_SH_MASK_H`. The constants define bit masks and bit shifts for display interrupt continuation registers, DCO/DIG power-clock-reset/debug controls, DC and generic I2C/DDC engines, and XDMA master/slave registers.

The chunk starts in the middle of the `DISP_INTERRUPT_STATUS_CONTINUE5` register field list and ends with `#endif /* DCE_10_0_SH_MASK_H */`, so it is both a partial continuation of earlier interrupt definitions and the physical end of the header.

## APIs

The API surface is a large set of `#define` symbols following the AMD generated naming convention:

- `<REGISTER>__<FIELD>_MASK` gives the raw bit mask for a field.
- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit position used to pack or extract the field.

Visible register families:

- `DISP_INTERRUPT_STATUS_CONTINUE5` through `DISP_INTERRUPT_STATUS_CONTINUE9` expose interrupt status bits for CRTC6 events, DIGF/DIGG DisplayPort events, HPD6/AUX6 events, DCRX/DCCG/DCI/DCO/DCFE/WB performance monitor counters, CWB interrupt events, AUX GTC sync lock/error events, and continuation bits chaining to the next status register.
- `DCO_MEM_PWR_STATUS`, `DCO_MEM_PWR_CTRL`, and `DCO_MEM_PWR_CTRL2` expose display controller memory power state/control fields for I2C, TVOUT, MVP, DisplayPort blocks `DPA` through `DPG`, and HDMI0 through HDMI6.
- `DCO_CLK_CNTL` and `DCO_CLK_RAMP_CNTL` expose clock gating and clock ramp disable bits for DCO, ABM, DVO, DAC, FMT0 through FMT5, and DIGA through DIGG.
- `DPDBG_CNTL` and `DPDBG_INTERRUPT` expose DisplayPort debug enable/input/symbol-clock/error-detection/line-length controls and FIFO-overflow interrupt mask/type/ack/occurred/status fields.
- `DCO_POWER_MANAGEMENT_CNTL`, `DCO_SOFT_RESET`, `DIG_SOFT_RESET`, `DCO_STEREOSYNC_SEL`, `DCO_TEST_DEBUG_INDEX`, and `DCO_TEST_DEBUG_DATA` expose power-management reset/busy, per-block soft reset, stereo sync selection, and debug index/data fields.
- `DC_I2C_*` registers define the main display I2C/DDC controller interface: control, arbitration, interrupt control, software status, per-DDC hardware status, per-DDC speed/setup, transaction descriptors, data FIFO/indexing, VGA DDC, EDID detect control, and DDC read request interrupts.
- `GENERIC_I2C_*` registers define a parallel generic I2C controller with control, interrupt, status, speed/setup, transaction, data, pin selection, and pin debug fields.
- `XDMA_*` registers define cross-DMA client configuration, local tiling, interrupts, clock gating, memory power, BIF/status/debug, master transfer controls, slave transfer controls, urgency/stall tuning, NACK status, performance measurement, latency, read-return buffer status, channel control, and remote GPU address fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect: C code elsewhere includes this header, then uses the masks and shifts when reading, writing, polling, acknowledging, or clearing hardware registers.

The implied hardware control flow is visible in the field groupings:

- Interrupt status continuation registers form a chain via fields such as `DISP_INTERRUPT_STATUS_CONTINUE5__DISP_INTERRUPT_STATUS_CONTINUE6_MASK`, continuing through later registers. Interrupt handlers must follow those continuation bits to inspect additional status registers.
- I2C transfers are modeled by programming control/arbitration, one or more transaction descriptors, data/index registers, and then observing done/abort/timeout/NACK/status bits. Separate interrupt fields provide mask, acknowledge, and status/occurred semantics.
- DCO/DIG reset and clock fields imply ordered enable/disable/reset sequences outside this header. The header only supplies the field encodings.
- XDMA master/slave operation is controlled by setup registers for surface address/pitch/dimensions/tiling, enable/read-request/channel fields, urgent/stall settings, and status bits for active, flushing, flip pending, NACK, performance, and latency observation.

## State And Register Semantics

- All state is hardware register state represented as 32-bit bitfields. The header itself stores no C state.
- Interrupt-related registers use recurring `*_STAT`, `*_INT`, `*_ACK`, `*_MASK`, `*_OCCURRED`, and `*_STATUS` patterns. Drivers must preserve the distinction between raw occurrence/status bits, enable/mask bits, and write-to-ack/clear bits.
- DCO memory power fields distinguish status (`*_MEM_PWR_STATE`) from control (`*_LIGHT_SLEEP_FORCE`, `*_LIGHT_SLEEP_DIS`, `*_MEM_PWR_FORCE`, `*_MEM_PWR_DIS`) and global HDMI power mode selection.
- DCO/DIG reset fields are per functional block: DAC/audio/DB clock/FMT/MVP/ABM/DVO for DCO and FE/BE reset pairs for DIGA through DIGG plus `DPDBG_SOFT_RESET`.
- I2C/DDC state includes bus ownership arbitration between software and DMCU, transaction count, per-transaction read/write/start/stop/stop-on-NACK/count fields, per-channel EDID detect state, and per-DDC read request interrupt state.
- The generic I2C block mirrors the main I2C programming model but uses narrower transaction/data index fields and adds explicit SCL/SDA pin selection/debug fields.
- XDMA state spans memory identity/security (`SWAP`, `VMID`, `PRIV`), tiling layout, power and clock gating, BIF errors, debug ports, master/slave enable/reset/active bits, local and remote addresses, channel dimensions, cache and TLB power state, urgent thresholds/timers, NACK tags/clear bits, and performance/latency counters.

## Dependencies

- This header depends on the companion address/register definition headers that define the register offsets corresponding to these mask/shift names. This chunk only defines field layout, not register addresses.
- Consumers depend on common AMDGPU/DC register helpers that combine these macros with read-modify-write operations, field packing, and field extraction.
- Correct use depends on the DCE 10.0 hardware specification or generated register database that established the bit positions. The chunk gives raw encodings but not valid enumerated values for multi-bit fields such as power states, I2C status, clock selectors, tiling modes, VMIDs, NACK codes, or GSL groups.
- Interrupt handling depends on driver code outside this chunk that maps these status bits to Linux DRM/AMDGPU interrupt sources.
- I2C/DDC behavior depends on display connector/DDC/AUX code elsewhere in the AMD display stack, plus DMCU arbitration logic for shared hardware ownership.
- XDMA behavior depends on higher-level XDMA setup paths, memory controller/PCIe configuration, surface tiling interpretation, and any cross-GPU transfer management code.

## Risks

- Chunk-boundary risk: line 15167 starts after the beginning of `DISP_INTERRUPT_STATUS_CONTINUE5`, so the complete field list for that register is split across chunks.
- Generated-header risk: these constants are likely machine-generated from hardware register metadata. Manual edits are high risk because one wrong mask or shift silently corrupts register programming.
- Macro naming contains double `MASK` patterns for fields whose hardware name ends in `MASK`, for example `*_MASK_MASK`. Consumers must use the exact generated symbol rather than trying to derive names ad hoc.
- Multi-bit fields expose only masks and shifts, not valid value ranges or enum meanings. Callers can compile invalid field values unless higher-level helpers validate them.
- Interrupt fields with ack/clear semantics can be destructive if written incorrectly. Confusing `*_ACK`, `*_MASK`, `*_STAT`, or `*_OCCURRED` bits can either lose interrupts or leave them stuck pending.
- Several I2C and XDMA fields control resets, bus ownership, stalls, urgent thresholds, memory readiness, remote addresses, and NACK clearing. Misprogramming can hang a display bus, corrupt a transfer, or mask hardware faults.
- The file ends at this chunk, so any missing include guard or accidental trailing edit would affect all users of this generated header.

## Unresolved Cross-Chunk References

- The start of `DISP_INTERRUPT_STATUS_CONTINUE5` is in the previous chunk and is needed for a complete description of that register.
- Earlier chunks define the other DCE 10.0 mask/shift macros and the opening include guard.
- Register offset definitions for these masks are outside this file or in companion generated headers.
- The helper macros/functions that consume `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` are outside this chunk.
- The runtime interrupt, I2C/DDC, DCO/DIG reset/clock/power, and XDMA programming sequences are implemented in AMDGPU/DC source files outside this generated mask header.
- Enumerated meanings for multi-bit field values are not visible in this chunk and must be resolved from hardware docs, generated enum headers, or consuming driver code.

