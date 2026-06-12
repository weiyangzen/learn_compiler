# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6349e602764c_0001: lines 1-2216
- chunk_ff1d39297d99_0002: lines 2217-4417
- chunk_c4db9fd5b230_0003: lines 4418-6589
- chunk_1dbac672bdc8_0004: lines 6590-8808
- chunk_51f3048ce32c_0005: lines 8809-11027
- chunk_1feb4af1dc41_0006: lines 11028-13247
- chunk_b7399d73fa56_0007: lines 13248-15466
- chunk_be6de1caeb42_0008: lines 15467-17687
- chunk_95e1ce64b6c2_0009: lines 17688-19906
- chunk_17faa23089d5_0010: lines 19907-22124
- chunk_c0cd3fffe053_0011: lines 22125-24343
- chunk_b2709c284cfb_0012: lines 24344-26561
- chunk_fa9cb1b8c165_0013: lines 26562-28783
- chunk_ac39fea78ea4_0014: lines 28784-31001
- chunk_679e17cdf391_0015: lines 31002-33220
- chunk_2fe43ca667d6_0016: lines 33221-35439
- chunk_b472d4d2b41f_0017: lines 35440-37660
- chunk_7c9bb70c3c66_0018: lines 37661-39880
- chunk_b26891d492b5_0019: lines 39881-42098
- chunk_bedd1fbeba63_0020: lines 42099-44316
- chunk_f7463df9bac9_0021: lines 44317-46535
- chunk_7ddd84e0974b_0022: lines 46536-48853
- chunk_4ee4d40d7c42_0023: lines 48854-51075
- chunk_19ee80aaef28_0024: lines 51076-53428
- chunk_93061111f0f9_0025: lines 53429-53464

## Synthesized Findings

### chunk_6349e602764c_0001 lines 1-2216

# Chunk Research: chunk_6349e602764c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 1-2216

## Scope and Role

This chunk is the opening portion of a generated AMD DCN 3.5.1 register field header. It contains no C functions, structs, enums, or runtime branches. Its API surface is a large set of preprocessor constants that describe register field bit positions and masks for DCN 3.5.1 hardware blocks, especially Azalia/HD-audio controller, stream, and endpoint registers.

The file starts with MIT licensing, a 2024 AMD copyright notice, and the include guard `_dcn_3_5_1_SH_MASK_HEADER`. Within the requested range there are 2,212 visible `#define` entries: one include-guard define, 1,107 `__SHIFT` field-position constants, and 1,104 `_MASK` constants.

## APIs and Macro Families

The visible API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: already-positioned mask for the same field.

These names are consumed by register helper macros such as `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`, visible in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, where `DMUB_DCN35_FIELDS()` populates runtime register-mask and shift tables from this header.

Major visible macro groups:

- Lines 6-68: `AZCONTROLLER0_*` CORB/RIRB command and response ring fields, immediate command/response fields, and DMA position-buffer base-address fields.
- Lines 70-114: `AZALIA_F2_CODEC_PIN_CONTROL_*` and `SINK_DESCRIPTION*` fields for manufacturer/product IDs, sink description length, port IDs, and 18 one-byte sink description registers.
- Lines 116-178: `AZALIA_INPUT_CRC*` and `AZALIA_CRC*` channel CRC fields for channels 0-7 in CRC banks 0 and 1.
- Lines 180-402: `AZF0STREAM0` through `AZF0STREAM15` stream latency/FIFO fields. Each stream repeats FIFO min/max/latency support fields plus latency reset, worst-case latency count, cumulative latency count, and cumulative request count.
- Lines 404-873: complete `AZF0ENDPOINT0` audio endpoint field set.
- Lines 874-1343: complete `AZF0ENDPOINT1` audio endpoint field set.
- Lines 1344-1813: complete `AZF0ENDPOINT2` audio endpoint field set.
- Lines 1814-2216: beginning of `AZF0ENDPOINT3`, ending mid-register at `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4__IEC_60958_CS_SAMPLING_FREQUENCY_COEFF_MASK`.

Each complete endpoint block in this chunk defines fields for converter widget capabilities, converter format, channel/stream ID, digital converter status/control, supported stream formats and sample/bit rates, stripe control, ramp rate, GTC embedding and deltas, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0-13, multichannel enable/mute/channel IDs, lipsync, HBR, sink info, hotplug control, forced unsolicited response, configuration defaults, multichannel enable2/mode, IEC 60958 channel-status override bytes, association info, digital output active status, LPIB snapshots, coding type, format-change status, wireless-display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status fields.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is limited to the include guard. Runtime control flow is delegated to consumers that include this header and pair these constants with register offsets, register-list macros, and helper macros.

Important consumer pattern visible outside the chunk:

- `dmub_srv_dcn351_regs_init()` includes `dcn_3_5_1_offset.h` and this mask header, then expands register-list macros to initialize offset, mask, and shift tables for DMUB/DCN 3.5-family fields.
- DCN 3.5.1 IRQ and resource code includes this header so shared register helpers can address fields by symbolic names.

## State and Data Semantics

This chunk has no mutable software state. It models hardware register state by declaring stable bit-layout constants. Correctness depends on each `__SHIFT` matching its corresponding `_MASK`; consumers typically use the pair to encode or decode field values.

Notable state represented by visible fields:

- CORB/RIRB ring pointers, reset bits, DMA enables, memory-error/status bits, response interrupt configuration, and ring-size capabilities.
- Immediate command write/read status fields, including busy and result-valid state.
- DMA position-buffer enable and base-address alignment bits.
- Audio stream FIFO sizing and latency counter state for 16 streams.
- Audio endpoint converter and pin state, including stream format, stream/channel routing, digital audio flags, presentation time/GTC embedding, hotplug/audio enable, sink metadata, channel/speaker allocation, multichannel routing, IEC 60958 channel-status override fields, LPIB snapshots, keepalive, and audio event interrupt status.

The masks are literal constants with `L` suffixes. Many full-width fields use `0xFFFFFFFFL`; narrower fields use already-shifted masks such as `0x00F00000L`, so callers should not shift the mask again unless their helper API explicitly expects that convention.

## Dependencies and Integration Points

Visible direct dependencies are only the C preprocessor and the surrounding AMD register-header convention. This header is not self-sufficient for register access; it must be paired with:

- DCN 3.5.1 offset definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`.
- Register-list or field-list macros from DCN/DMUB code that enumerate which symbolic fields to materialize.
- Register helper macros such as `FD_MASK`, `FD_SHIFT`, and hardware register read/write wrappers.

Direct includes found in the repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`

Nearby ASIC generations contain matching macro families, for example `dcn_3_5_0_sh_mask.h`, `dcn_3_6_0_sh_mask.h`, and `dcn_4_2_0_sh_mask.h`. This suggests the file is generated from hardware register descriptions and should usually be updated by regenerating the ASIC register headers rather than hand editing.

## Risks

- Because the header is generated and very large, manual edits risk silent hardware programming bugs. A one-bit shift/mask mismatch can corrupt unrelated fields in MMIO writes.
- Repeated endpoint blocks are highly similar. Copy/paste or generation drift between endpoints can be hard to review visually.
- The visible chunk starts at the file header but ends inside the `AZF0ENDPOINT3` IEC 60958 override sequence. Any analysis of endpoint 3 completeness requires the next chunk.
- Consumers that include multiple ASIC mask headers in one translation unit may hit macro-name collisions because register-field macro names are not namespaced by file beyond the register prefix. The include graph should keep only the intended ASIC generation visible for a given source.
- The macros encode hardware semantics but not access rules. Write-one-to-clear, read-only, sticky, or side-effectful behavior must be understood from register specs or higher-level driver code, not from this mask header alone.

## Unresolved Cross-Chunk References

- `AZF0ENDPOINT3` is incomplete in this chunk. Lines after 2216 should contain the remaining masks for `CODEC_CS_OVERRIDE_4`, further `CODEC_CS_OVERRIDE_*` fields, and likely the rest of the endpoint-3 pin/audio status block, mirroring endpoints 0-2.
- The file-wide include guard closing `#endif` is outside this chunk.
- Later chunks are needed to determine how many additional Azalia endpoints are defined and where this header transitions from audio/Azalia fields to other DCN 3.5.1 display blocks.
- Whole-file validation should compare this chunk with adjacent chunks and with `dcn_3_5_1_offset.h` to ensure every field-list consumer has matching offset, mask, and shift definitions.


### chunk_ff1d39297d99_0002 lines 2217-4417

# Chunk Research: chunk_ff1d39297d99_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 2217-4417

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register shift/mask header segment. It contains only C preprocessor `#define` constants for Azalia/HDA-style audio endpoint bitfields: no functions, structs, enums, control statements, storage definitions, or inline helpers appear in this range.

The visible range starts in the middle of `AZF0ENDPOINT3` IEC 60958 channel-status override definitions, covers complete repeated output endpoint blocks for `AZF0ENDPOINT4` through `AZF0ENDPOINT7`, then starts input endpoint definitions for `AZF0INPUTENDPOINT0` and the first register of `AZF0INPUTENDPOINT1`.

## APIs And Exported Surface

- The public API surface is the macro set itself. Each register field is exported as paired `__SHIFT` and `_MASK` constants, for example `...__NUMBER_OF_CHANNELS__SHIFT` with `...__NUMBER_OF_CHANNELS_MASK`.
- Output endpoint macro prefixes visible here are `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`. Endpoint 3 is partial in this chunk; endpoints 4-7 are complete repeated blocks within this range.
- Input endpoint prefixes visible here are `AZF0INPUTENDPOINT0` and `AZF0INPUTENDPOINT1`. Input endpoint 0 is mostly complete for converter and pin control fields visible in this chunk; input endpoint 1 begins at `CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and continues after the chunk.
- The macros describe hardware bit positions and masks for HDA/Azalia concepts: converter widget capabilities, converter format, channel/stream IDs, digital converter controls, supported formats/rates, GTC embedding and delta counters, pin widget and pin capabilities, unsolicited response controls, pin sense, widget enable controls, speaker/channel allocation, audio descriptors, multichannel enables, lipsync/HBR responses, sink information, hotplug/audio-enabled state, IEC 60958 channel-status overrides, LPIB snapshots, format-change interrupts, and input infoframe state.
- Consumers pair these `_sh_mask.h` constants with same-generation offset macros from `dcn_3_5_1_offset.h`; direct include sites visible elsewhere in the tree include DCN 3.5.1 DMUB, IRQ service, and resource setup code.

## Register Families In This Chunk

- `AZF0ENDPOINT3` lines 2217-2283 finish output endpoint 3 channel-status override and status/interrupt fields: IEC 60958 channel numbers, association info, digital output status, LPIB snapshot/LPIB/timer snapshot, coding type, format-changed status, wireless display identification, remote keepalive, audio enable status, and audio enabled/disabled/format-changed interrupt status.
- `AZF0ENDPOINT4` lines 2284-2753 define a full output endpoint block. It starts with converter widget capabilities and format/stream controls, continues through pin widget capabilities and HDMI/DP pin controls, then ends with audio enable and interrupt status registers.
- `AZF0ENDPOINT5` lines 2754-3223 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0ENDPOINT6` lines 3224-3693 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0ENDPOINT7` lines 3694-4163 repeat the same output endpoint schema as endpoint 4 with endpoint-local macro names.
- `AZF0INPUTENDPOINT0` lines 4164-4395 define input converter and input pin fields. The input block differs from output endpoints by using input converter/pin names, input pin sense with `PRESENCE_DETECT`, `IN_ENABLE` widget control, input-side multichannel enable fields, input channel allocation, input status/control, and an input infoframe register.
- `AZF0INPUTENDPOINT1` lines 4396-4417 begin the next input endpoint at the converter audio widget capabilities register. The register is partial in this chunk and lacks its remaining masks after `UNSOLICITED_RESPONSE_CAPABILITY_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is macro substitution by the C preprocessor. Driver code that includes this header can use the constants to assemble, mask, test, or shift register values, typically alongside register offsets and read/write helpers from the AMD display stack.

The apparent flow is generated ordering: each endpoint block lists register fields in hardware-register order, with all `__SHIFT` defines for a register followed by corresponding `_MASK` defines. Repeated endpoint blocks are mechanically parallel, which lets shared code address the same field layout across endpoints by selecting the endpoint-specific register offset and mask names.

## State And Data Effects

- This chunk defines no writable state and performs no I/O.
- The constants encode hardware state layout. A wrong value changes how downstream code interprets or programs DCN 3.5.1 audio endpoint registers.
- Common single-bit state fields include enable/status flags such as `DIGEN`, `OUTPUT_ACTIVE`, `AUDIO_ENABLED`, `FORMAT_CHANGED`, `REMOTE_KEEP_ALIVE_ENABLE`, `HBR_ENABLE`, hotplug `CLOCK_GATING_DISABLE`, and unsolicited-response enable/force bits.
- Multi-bit state fields include audio format attributes, channel IDs, stream IDs, channel allocation, speaker allocation, sample rates, bit-depth capabilities, sink IDs/descriptions, LPIB values, GTC deltas, IEC 60958 channel-status fields, and audio descriptor bytes.
- Full-register masks such as `0xFFFFFFFFL` mark fields where the whole 32-bit register is treated as a single value, including stream formats, association info, LPIB, timer snapshot, port IDs, and GTC delta registers.

## Dependencies

- This header depends on the C preprocessor and on include ordering that brings it into the AMDGPU DCN 3.5.1 display build where the matching offset header is available.
- Semantic correctness depends on the DCN 3.5.1 hardware register specification or the generator that emitted this file. The chunk itself provides no validation logic.
- The macro naming contract depends on AMD display register helper conventions: consumers commonly derive field operations from names ending in `__SHIFT` and `_MASK`.
- The values are closely coupled to `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; masks without matching offsets cannot identify the register address.
- Similar macro layouts exist in other DCN/DCE generation headers, indicating that this file participates in a generated family of ASIC register definitions rather than a hand-written API.

## Risks And Failure Modes

- Manual edits are high-risk because the file is generated, very repetitive, and hardware-coupled. A one-character mask or shift error can silently corrupt register programming.
- Endpoint repetition is easy to misread. Endpoint-local names are identical except for prefixes such as `AZF0ENDPOINT4` versus `AZF0ENDPOINT5`; copying a macro from the wrong endpoint can target the wrong register instance.
- Some register blocks are only partial in this chunk. Endpoint 3 starts mid-register family and input endpoint 1 ends mid-register family, so a per-file analysis must merge neighboring chunks before declaring complete endpoint coverage.
- Masks use `L`-suffixed constants. This matches existing kernel-style generated headers, but consumers must still handle signedness and width carefully when combining masks such as `0x80000000L` or `0xFFFFFFFFL`.
- The macros do not encode access semantics. Read-only, write-only, write-one-to-clear, sticky interrupt, or side-effect behavior must be known from the hardware spec or higher-level driver code.
- Interrupt/status fields visible here have separate flag, mask-enable, and type bits. Misusing a `_MASK` constant as a writable clear value, or confusing a field named `..._MASK` with the generated bitmask suffix, could create subtle IRQ behavior bugs.

## Unresolved Cross-Chunk References

- Lines before 2217 are needed to complete `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_4`, the earlier endpoint 3 converter/pin fields, and output endpoints 0-2.
- Lines after 4417 are needed to complete `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and the rest of input endpoint 1.
- The include guard, file-level comments, generator provenance, and any trailing declarations or guard close are outside this chunk.
- The matching register addresses are in `dcn_3_5_1_offset.h`, not in this chunk. Consumers require both offset and mask headers to perform actual register access.
- Actual read/write call sites and higher-level audio endpoint policy are outside this header chunk; this segment only exposes field layout constants.


### chunk_c4db9fd5b230_0003 lines 4418-6589

# Chunk Research: chunk_c4db9fd5b230_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 4418-6589

## Scope

This chunk is a data-only slice of the generated DCN 3.5.1 register shift/mask header. It contains `#define` constants for AMD display audio Azalia input endpoint indexed registers and DCCG clock/pixel-rate registers. It has no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries.

The requested range contains 2,172 visible macro definitions: 1,083 `__SHIFT` macros and 1,089 `_MASK` macros. The mismatch is expected because the range starts in the middle of `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, after several shift definitions and early masks from that register were defined in the previous chunk.

The chunk begins at line 4418 with the remaining masks for input endpoint 1 converter audio-widget capabilities and ends at line 6589 with `DP_DTO1_MODULO__DP_DTO1_MODULO_MASK`. The next line begins `OTG1_PHYPLL_PIXEL_RATE_CNTL`, so the OTG1 pixel clock/DTO family is split across the chunk boundary.

## APIs And Data Defined

The public API is a generated macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted register mask, usually with an `L` integer suffix.
- Register and field names are part of the compile-time interface consumed by AMD display register helper macros through token pasting.

Major Azalia/HDA display-audio input endpoint groups:

- `AZF0INPUTENDPOINT1`: line 4418 starts inside converter `AUDIO_WIDGET_CAPABILITIES` masks, then covers converter format, channel/stream ID, digital converter flags, stream formats, supported size/rates, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget input enable, multichannel enable groups 0-7, HBR, channel allocation, hot-plug control, forced unsolicited response, default configuration, LPIB snapshot/value/timer, input status/control, and input infoframe fields.
- `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7`: complete repeated input endpoint blocks with the same converter and input-pin register layout as endpoint 1.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`: repeated audio descriptor field masks for descriptor bytes used by HDMI/DP audio capability reporting.
- `AZENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_DATA` and `_INDEX`, plus `AZINPUTENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_DATA` and `_INDEX`: full-width immediate command/index data fields for endpoint command interfaces.

Important repeated endpoint fields include:

- Converter format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, and `STREAM_TYPE`.
- Converter digital fields: `DIGEN`, validity/configuration/professional/copy/non-audio flags, channel-status `CC`, and `KEEPALIVE`.
- Pin capability fields: impedance sense, jack detection, headphone/output/input capability, HDMI/DP indicators, VREF control, and EAPD capability.
- Pin control fields: unsolicited response tag/enable, input pin sense, input widget enable, channel allocation, HBR capability/enable, hot-plug audio state, default configuration nibbles/fields, and infoframe channel/count/validity fields.
- Multichannel fields: two packed registers expose channels 0-3 and 4-7 with per-lane enable, mute, and four-bit channel ID subfields.

Major DCCG and display-clock groups:

- PHY and stream clock controls: `PHYPLLA_PIXCLK_RESYNC_CNTL` through `PHYPLLE_PIXCLK_RESYNC_CNTL`, `DPSTREAMCLK_CNTL`, `SYMCLK32_SE_CNTL`, `SYMCLK32_LE_CNTL`, and `DTBCLK_P_CNTL`.
- DTO and divider controls: `DP_DTO_DBUF_EN`, `DSCCLK0_DTO_PARAM` through `DSCCLK3_DTO_PARAM`, `DCCG_DS_DTO_INCR`, `DCCG_DS_DTO_MODULO`, `DCCG_GTC_DTO_INCR`, `DCCG_GTC_DTO_MODULO`, `DP_DTO0_PHASE`, `DP_DTO0_MODULO`, `DP_DTO1_PHASE`, `DP_DTO1_MODULO`, and `OTG_PIXEL_RATE_DIV`.
- Clock gating and CGTT controls: `DPREFCLK_CGTT_BLK_CTRL_REG`, `REFCLK_CGTT_BLK_CTRL_REG`, `DISPCLK_CGTT_BLK_CTRL_REG`, `SOCCLK_CGTT_BLK_CTRL_REG`, `SYMCLK_CGTT_BLK_CTRL_REG`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `DCCG_GATE_DISABLE_CNTL4`, and `DCCG_GATE_DISABLE_CNTL5`.
- Status, timing, and performance controls: `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, `DCCG_DS_CNTL`, `DCCG_DS_HW_CAL_INTERVAL`, `DPREFCLK_CNTL`, `DCCG_GTC_CNTL`, `DCCG_GTC_CURRENT`, `MILLISECOND_TIME_BASE_DIV`, `MICROSECOND_TIME_BASE_DIV`, `DISPCLK_FREQ_CHANGE_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_CAC_STATUS`, and `DCCG_DISP_CNTL_REG`.
- OTG pixel-rate controls: `OTG0_PIXEL_RATE_CNTL`, `OTG0_PHYPLL_PIXEL_RATE_CNTL`, `OTG1_PIXEL_RATE_CNTL`, and the opening DTO phase/modulo pair for OTG1/DP DTO1.

## Control Flow

There is no direct runtime control flow in this chunk. It provides compile-time constants used by runtime code that reads and writes hardware registers.

The typical consuming flow is:

1. DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h` file.
2. Register helper macros combine an offset macro such as `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` or `regOTG0_PIXEL_RATE_CNTL` with matching field `__SHIFT` and `_MASK` macros from this file.
3. Runtime code performs indexed-register or MMIO reads/writes using those generated constants.
4. Hardware state changes or is decoded for display audio input endpoint setup, audio stream/channel mapping, infoframe reporting, hot-plug/unsolicited response behavior, LPIB snapshots, display clock gating, DTO programming, pixel-rate selection, and performance monitoring.

Incorrect constants in this chunk can therefore redirect runtime behavior without changing any C control-flow syntax. A wrong mask or shift may make a consumer branch on the wrong status bit, program the wrong clock gate, encode the wrong audio stream format, or poll the wrong enable/status field.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- The Azalia input endpoint macros describe hardware-visible state for DCN display-audio input converter and input pin widgets.
- Consumer writes can affect converter format, stream ID, channel ID, digital converter flags, input pin enablement, multichannel lane enable/mute/channel assignment, HBR enablement, hot-plug audio enablement, forced unsolicited response payloads, default configuration, LPIB snapshot locking, and input status unsolicited-response enables.
- Consumer reads can observe audio widget/pin capabilities, supported stream formats and size/rates, pin sense and presence detect, channel allocation, HBR capability, hot-plug audio state, LPIB values, input activity, channel layout, infoframe bytes, and infoframe validity.
- The DCCG macros describe hardware state for display clock generation, gating, clock turn-on/turn-off delays, DTO phase/modulo values, stream clock source selection, pixel-rate source selection, FIFO/error/status bits, global timer counters, and performance monitor enable/selection fields.
- Several fields are full-register values with masks such as `0xFFFFFFFFL`; many others are sparse single-bit flags or packed nibbles/bytes. Masks are already positioned and should not be treated as unshifted widths.

## Dependencies

- The closest companion header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, which supplies the matching indexed-register offsets and MMIO register offsets. Examples visible there include `ixAZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, `regDPSTREAMCLK_CNTL`, `regDCCG_GATE_DISABLE_CNTL5`, `regOTG0_PIXEL_RATE_CNTL`, `regOTG1_PIXEL_RATE_CNTL`, and `regDP_DTO1_MODULO`.
- Direct include consumers found in this tree are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- Consumers depend on AMD display register access helpers that paste register and field tokens into exact `*_MASK` and `*__SHIFT` identifiers. The macro names are therefore an API, not just documentation.
- The Azalia endpoint field semantics depend on the HDA/display-audio indexed register model. The DCCG field semantics depend on the DCN display clock generator and OTG pixel-rate hardware.
- Similar field families exist in neighboring ASIC generation headers, but this file is the DCN 3.5.1-specific generated contract.

## Risks And Invariants

- Exact generated-register fidelity is the primary invariant. Numeric errors compile cleanly but can silently corrupt hardware programming.
- Shift/mask pairs must agree. For example, high-bit fields at shift `0x1f` must use masks such as `0x80000000L`, and packed multichannel ID nibbles must stay aligned to bits 4, 12, 20, and 28.
- Endpoint instance prefixes must remain consistent. A copied `AZF0INPUTENDPOINT6` macro in an endpoint 7 block would direct token-pasted consumers to the wrong hardware endpoint.
- The repeated input endpoint layout is intentionally duplicated. Apparent repetition is not dead code; each endpoint prefix selects a distinct indexed endpoint instance.
- DCCG gate-disable fields are active control bits. Confusing enable/status fields with gate-disable fields can invert intended clock behavior in consumers.
- DTO and pixel-rate fields are timing-sensitive. Wrong `PHASE`, `MODULO`, source-select, add/drop pixel, or enable-status masks can produce display timing or audio/video synchronization failures.
- Status and control fields may have hardware side effects not encoded in the macro name, such as lock, force, status, run, reset, and error-detection bits. This header only gives bit layout, not legal write ordering or clear semantics.
- Manual edits are high risk unless regenerated from the authoritative register database and cross-checked against the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 4418 contain the shift definitions and early masks for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`. This chunk only contains that register's final six masks.
- The earlier file region contains the include guard, license, top-level Azalia controller fields, output endpoint blocks, input endpoint 0, and the start of input endpoint 1.
- Lines after 6589 continue the OTG1 pixel-rate family with `OTG1_PHYPLL_PIXEL_RATE_CNTL`, then likely continue into later OTG pixel-rate/DTO definitions and the rest of the generated DCN 3.5.1 shift/mask file.
- Absolute register addresses, indexed endpoint index/data register addresses, and base-index metadata are outside this chunk in `dcn_3_5_1_offset.h`.
- Runtime policy for when these audio endpoint and DCCG fields are read or written is outside this generated header in DCN 3.5.1 display, IRQ, DMUB, and resource code.


### chunk_1dbac672bdc8_0004 lines 6590-8808

# Chunk Research: chunk_1dbac672bdc8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 6590-8808

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header. It contains only preprocessor constants for register bitfields, with names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range starts in the tail of `OTG1_PHYPLL_PIXEL_RATE_CNTL`, covers DCCG clock/audio/VSYNC controls, Azalia/HDA codec fields, DC perf monitor fields, DMU/SMU/ZSC timer and power-management controls, and a large part of the display interrupt status chain. It ends mid-register at `DISP_INTERRUPT_STATUS_CONTINUE19`, after the first four audio-enabled interrupt masks.

## APIs And Data Defined

- Defines 2,219 macros: 1,117 `__SHIFT` constants and 1,102 `_MASK` constants.
- The macros are the field-level API paired with register-offset macros from `dcn_3_5_1_offset.h`; consumers use these constants to pack, extract, or update fields inside 32-bit MMIO registers.
- Values are literal bit positions and masks, almost always hexadecimal with an `L` suffix for masks.
- Several fields occupy the whole register, using shift `0x0` and mask `0xFFFFFFFFL`, such as DTO phase/modulo values, GPU timer reads, audio descriptor data, LPIB snapshots, and perf counter low values.

Major register groups visible in this chunk:

- Pixel clock and DTO programming: `OTG2_PIXEL_RATE_CNTL`, `OTG3_PIXEL_RATE_CNTL`, `DP_DTO2/3_PHASE`, `DP_DTO2/3_MODULO`, `OTG*_PHYPLL_PIXEL_RATE_CNTL`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DTBCLK_DTO*_PHASE`, `DTBCLK_DTO*_MODULO`, `DTBCLK_DTO_DBUF_EN`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, and `HDMISTREAMCLK0_DTO_PARAM`.
- DCCG clock/reset/status controls: `DPPCLK_CGTT_BLK_CTRL_REG`, `DCCG_CAC_STATUS2`, `SYMCLK[A-E]_CLOCK_ENABLE`, `DCCG_SOFT_RESET`, `DSCCLK_DTO_CTRL`, `FORCE_SYMCLK_DISABLE`, `DCCG_GATE_DISABLE_CNTL3`, and `DENTIST_DISPCLK_CNTL`.
- DCCG audio and VSYNC support: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO0/1_PHASE`, `DCCG_AUDIO_DTO0/1_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_PHASE`, `DCCG_AUDIO_DTBCLK_DTO_MODULO`, `DCCG_VSYNC_OTG0-5_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, and `DCCG_VSYNC_CNT_INT_CTRL`.
- Azalia/HDA codec fields: root/function parameters, power state, subsystem ID response bytes, converter format/channel/digital-converter controls, GTC embedding, pin control, speaker/channel allocation, audio descriptors, multichannel controls, channel-status overrides, sink info, LPIB snapshots, format-changed state, remote keepalive, pin capabilities, and matching input converter/input pin variants.
- DC performance monitor fields for `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2`, including counter control, counter control 2, state, perfmon control, interrupt/status/ack fields, low/high values, and read selectors.
- DMU/SMU/power-management fields: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, `ZSC_STATUS`, and `DCPG_INTERRUPT_CONTROL_1`.
- GPU timer fields: `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`.
- Display interrupt status chain: `DISP_INTERRUPT_STATUS`, `DISP_INTERRUPT_STATUS_CONTINUE`, and `DISP_INTERRUPT_STATUS_CONTINUE2` through the visible part of `DISP_INTERRUPT_STATUS_CONTINUE19`.

## Control Flow

There is no executable control flow in this chunk. Its practical flow is compile-time macro expansion:

1. DCN 3.5.1 source includes this header and `dcn_3_5_1_offset.h`.
2. Register table or field helper macros paste symbolic register and field names into `mm<REGISTER>`, `<REGISTER>__<FIELD>__SHIFT`, and `<REGISTER>__<FIELD>_MASK`.
3. Access helpers read a 32-bit register value, clear the field mask, shift a new value into position, and write the result back; status paths use masks and shifts to test interrupt/status bits.

The interrupt status registers form a visible chained flow: each `DISP_INTERRUPT_STATUS*` register includes a high-bit `DISP_INTERRUPT_STATUS_CONTINUE*` field at bit 31. Consumers must follow that continuation bit to inspect the next status register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to affect hardware state for clock source selection, DTO rates, soft resets, audio codec configuration, VSYNC capture/interrupt behavior, DC perf monitoring, DMU/SMU control, GPU timer snapshots, and display interrupt handling.
- The masks encode field widths. Incorrect widths can truncate programmed values or leak adjacent bits when updating packed registers.
- Interrupt masks map hardware events to bits, including OTG/OPTC underflow, HPD/AUX, DIG DP training and stream-disable events, HUBP perf/IHC events, flip and flip-away events, DCPG domain power-down events, DCIO DPCS errors, and Azalia endpoint audio events.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header for DCN 3.5.1 DMUB support.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for IRQ source definitions and status handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header for DCN 3.5.1 resource/register table setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk does not define register addresses.
- Register access depends on AMD display MMIO helpers and generated register-list macros outside this chunk. This header only supplies field positions and masks.
- The semantics of many field values, such as selector enumerations, valid DTO ratios, power-state encodings, and interrupt acknowledge behavior, are not defined here; they come from hardware specs and consuming driver code.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently write the wrong hardware bit while still compiling.
- Shift/mask pairs must remain consistent. For a field with shift `N`, the mask must occupy the intended bits beginning at `N`; many consumers assume this when using generic field-update helpers.
- Macro spelling is part of the API. Token-pasting register macros depend on exact register and field names, including instance numbers such as `OTG2`, `DPPCLK3`, `AZALIA_F2`, `DC_PERFMON2`, and `DISP_INTERRUPT_STATUS_CONTINUE17`.
- Some apparently duplicated field names are intentional aliases, for example `STREAM_TYPE` and `STREAM_TYPE_R` sharing the same bit in Azalia converter format.
- Full-register masks such as `0xFFFFFFFFL` must not be narrowed by cleanup tools or integer-type rewrites.
- Interrupt continuation bits at `0x80000000L` are structural. Dropping or renaming them can make IRQ handling stop scanning later status registers.
- This is generated register-map data. Manual edits carry high risk unless they are derived from the same ASIC register database as the rest of the header.
- Chunk-local validation can report false mismatches because the requested range starts and ends inside register families.

## Unresolved Cross-Chunk References

- Lines before 6590 contain the start of `OTG1_PHYPLL_PIXEL_RATE_CNTL` and earlier OTG/DCCG definitions; this chunk only includes the last four `OTG1_PHYPLL_PIXEL_RATE_CNTL` macros.
- Lines after 8808 contain the rest of `DISP_INTERRUPT_STATUS_CONTINUE19`, including remaining audio-enabled masks, audio-disabled masks, DIGG masks, and the continuation to `DISP_INTERRUPT_STATUS_CONTINUE20`.
- The offset definitions for every register named here are outside this chunk in `dcn_3_5_1_offset.h`.
- Consumer code deciding which fields are read-only, write-one-to-clear, latched, or safe to update is outside this chunk.
- The hardware source database that generated these bit positions and masks is not visible here, so field meaning and reserved-bit policy cannot be independently confirmed from this slice.


### chunk_51f3048ce32c_0005 lines 8809-11027

# Chunk Research: chunk_51f3048ce32c_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 8809-11027

## Scope

This chunk is a generated AMD DCN 3.5.1 shift/mask header segment. It contains C preprocessor field definitions only: each visible symbol maps a hardware register field to either a bit shift (`__SHIFT`) or a bit mask (`_MASK`). There are no functions, structs, statements, branches, or runtime control paths in this range.

The requested range starts in the middle of `DISP_INTERRUPT_STATUS_CONTINUE19`, at the mask half of Azalia endpoint audio interrupt fields, then covers display interrupt status continuation registers, interrupt destination routing fields, DMCUB/RBBMIF/register-window fields, writeback/MCIF/MMHUBBUB fields, DC performance monitor 3, Azalia stream/clock fields, and the beginning of DC performance monitor 4. It ends after two `DC_PERFMON4_PERFCOUNTER_CNTL2` shift defines, before the rest of that register's fields.

Within lines 8809-11027 there are 2219 `#define` entries over 253 register-name prefixes: 1104 shift defines and 1115 mask defines.

## APIs And Register Families

The public interface of this chunk is the macro set consumed by AMDGPU display register helpers. Main families visible in this range:

- `DISP_INTERRUPT_STATUS_CONTINUE19` through `DISP_INTERRUPT_STATUS_CONTINUE25`: bit positions and masks for chained display interrupt status registers. Covered events include Azalia endpoint audio format/enabled/disabled transitions, DIG G/H fast-training and stream-disable interrupts, OTG CPU static-screen, v-update, GSL vsync-gap, vstartup, vready, v-update-without-lock, DRR v-total-reach, DMCUB outbox, GFX trigger, and DMCUB undefined-address fault status.
- `DC_GPU_TIMER_START_POSITION_*`: compact 3-bit timer start-position selectors for vready, flip, v-update-without-lock, and flip-away events across display pipes.
- `*_INTERRUPT_DEST`: interrupt destination/routing fields for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO, DCIO, HPD, AZ, AUX, DSC, and HPO. Most fields are small destination selectors or per-source routing bits.
- `DMCUB_RBBMIF_*` and `RBBMIF_*`: DMCUB RBBM interface security, timeout, status, interrupt status, timeout-disable, and status-flag fields.
- `DMCUB_REGION*` and `DMCUB_REGION3_CW*`: DMCUB memory region offset/top-address/base-address fields, including high-word fields and repeated code-window definitions for region 3.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, and `DMCUB_INTERRUPT_TYPE`: DMCUB timer, inbox, outbox, GPINT0-GPINT6, GPINT_IH, and undefined-address fault enable/ack/status/type fields.
- Other `DMCUB_*`: external interrupt status/context/ack, instruction/data fault addresses, security control, memory control, inbox/outbox base/size/read/write pointers, timers, scratch registers, control/reset, GPINT data ports, low-speed wake, memory power, current timer, processor id, and undefined-address fault address.
- `MCIF_WB_*`: writeback buffer-manager control/status, per-buffer status/status2, pitch, buffer Y/C addresses and high addresses, arbitration, SCLK/self-refresh/clock-gater controls, security, luma/chroma size, resolution, VMID, min TTO, p-state latency watermark, and watermark fields.
- `MMHUBBUB_*`, `WBIF_*`, `DMU_IF_ERR_STATUS`, and `MULTI_LEVEL_QOS_CTRL`: warmup, memory power, clock, reset, client id, VMID, outstanding counters, and QoS/error-status field definitions around memory hub/writeback interfaces.
- `DC_PERFMON3_*`: performance counter 3 control, counted-value selection, counter state selection, perfmon run/count-off control, cvalue interrupt/ack/status, and high/low counter-value fields.
- `AZF0STREAM0` through `AZF0STREAM7` and `AZ_CLOCK_CNTL`: Azalia stream indexed register access/data fields and Azalia clock-gating/test-clock fields.
- `DC_PERFMON4_PERFCOUNTER_CNTL` and the start of `DC_PERFMON4_PERFCOUNTER_CNTL2`: performance counter 4 event selection, counted-value selection, increment mode, hardware control, run-enable mode, count-off behavior, restart, interrupt enable, active status, selector bits, and the first two CNTL2 shift fields.

## Control Flow

There is no direct control flow in this header chunk. Its effective behavior occurs through preprocessing and register-helper expansion:

- DCN 3.5.1 display code includes `dcn_3_5_1_offset.h` with this matching `dcn_3_5_1_sh_mask.h`.
- Register-list macros in display, DMUB, IRQ, and resource code concatenate logical register and field names into these generated symbols.
- Helper macros such as `REG_GET`, `REG_SET`, `REG_UPDATE`, `DMUB_SR`, `DMUB_SF`, and IRQ table constructors use the shift/mask values to extract or update fields inside MMIO register values.
- Runtime sequencing is controlled by the consumers, not by this file. For example, DMCUB interrupt paths use enable, status, and ack fields as separate register operations; this chunk only defines the bit layout those operations rely on.

## State And Data

The chunk encodes static hardware bitfield layout for DCN 3.5.1:

- Every field is represented as numeric preprocessor data, typically a shift and a mask. Single-bit fields use one-bit masks; multi-bit selectors use packed masks such as `0x00000F00L`, `0x0FFFFF00L`, or full-width `0xFFFFFFFFL`.
- Chained `DISP_INTERRUPT_STATUS_CONTINUE*` registers reserve bit 31 as the continuation bit to the next status register in several entries, visible as `DISP_INTERRUPT_STATUS_CONTINUE*_MASK` or `__SHIFT`.
- The interrupt destination families encode routing state for many display blocks. These fields are stateful in hardware, but this header stores only field locations.
- DMCUB region and code-window macros expose address-window configuration state, including low/high split offsets and top addresses.
- DMCUB inbox/outbox, scratch, timer, GPINT, interrupt, and fault-address fields describe the software-visible interface between host display code and the display microcontroller.
- MCIF writeback fields describe buffer-manager state: active/locked/overflow/disabled status, buffer tags, current/next buffer IDs, line counters, TMZ/security flags, Y/C addresses, pitches, dimensions, and watermark/QoS knobs.
- DC perfmon fields define programmable counter state, event selectors, interrupt status/ack bits, count-off modes, and counter readback fields.
- Azalia stream fields expose an indexed stream-register access pattern: each stream has an 8-bit register index, write-enable bit, and 32-bit data register.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, which directly includes this DCN 3.5.1 shift/mask header for DMUB register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, which directly includes this header and uses field masks in IRQ source tables, including DMCUB outbox interrupt enable/ack/status fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`, which directly includes this header with the matching offset header while building DCN 3.5.1 resources.
- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, required to pair register offsets with the field shifts/masks defined here.
- DMUB register-list headers and code such as `dmub_dcn35.h` and `dmub_dcn35.c`, where `DMCUB_INTERRUPT_ENABLE` and fields like `DMCUB_GPINT_IH_INT_EN` are used through generated `DMUB_SR`, `DMUB_SF`, and `REG_UPDATE` helpers.
- IRQ source-id headers such as `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h`, which document many `DISP_INTERRUPT_STATUS_CONTINUE20/21/22/24` interrupt names and source IDs that correspond to fields in this chunk.
- Common AMD display register-access machinery under `sources/linux/drivers/gpu/drm/amd/display/dc/` and `sources/linux/drivers/gpu/drm/amd/display/dmub/`, which relies on exact macro spellings rather than ordinary C symbol lookup.

## Risks

- This is generated register metadata, so a wrong numeric shift or mask can silently direct driver code to the wrong bit while still compiling.
- The chunk starts and ends inside register definitions. A reader looking only at this range will see partial `DISP_INTERRUPT_STATUS_CONTINUE19` and partial `DC_PERFMON4_PERFCOUNTER_CNTL2` coverage.
- Shift/mask pairs must stay synchronized. A mask with the right name but wrong width or bit position can corrupt adjacent fields during `REG_UPDATE` operations.
- Repeated destination and per-instance families are copy/generator-drift sensitive: OTG0-OTG5, stream0-stream7, buffer1-buffer4, GPINT0-GPINT6, and DMCUB region/code-window repeats differ mainly by name and bit slot.
- Interrupt fields have hardware side effects in their consumers. Incorrect enable, ack, status, or type masks can lose interrupts, repeatedly fire an IRQ, or prevent DMCUB host communication.
- DMCUB memory-region and fault-address fields are security- and stability-sensitive. Wrong masks for region bounds, offsets, or security controls can break firmware memory isolation or fault diagnosis.
- Writeback/MCIF fields interact with buffer ownership, security/TMZ state, watermarks, and overflow handling. Bitfield errors can cause capture corruption, stale buffers, underruns/overruns, or security-state mismatch.
- Perfmon counter fields are dense selector/control surfaces. Wrong field placement can produce misleading telemetry without an obvious functional failure.

## Unresolved Cross-Chunk References

- `DISP_INTERRUPT_STATUS_CONTINUE19` begins before line 8809. Its shift definitions and earlier masks for endpoint format changes and endpoint0-3 audio-enabled interrupts are outside this chunk.
- `DC_PERFMON4_PERFCOUNTER_CNTL2` continues after line 11027. The remaining shift fields and all masks for that register are outside this chunk, followed by additional `DC_PERFMON4_*` definitions.
- File-level provenance, header guards, include context, and earlier DCN 3.5.1 register field families are outside the requested range.
- Exact runtime semantics of each field are not fully defined by this generated header. They must be resolved from hardware documentation, generated register databases, IRQ source-id headers, and the consuming DC/DMUB register access code.
- Register offsets and base indices are not present in this shift/mask header and must be paired from `dcn_3_5_1_offset.h`.


### chunk_1feb4af1dc41_0006 lines 11028-13247

# Chunk Research: chunk_1feb4af1dc41_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 11028-13247

## Scope

This chunk is a generated-style register bitfield header segment. It contains only C preprocessor `#define` constants for register-field shifts and masks; it declares no functions, structs, enums, variables, inline helpers, includes, or executable control flow. The exposed API surface is the macro namespace consumed by AMD DCN 3.5.1 display driver code that packs, masks, shifts, reads, writes, or decodes hardware register fields.

The chunk begins in the middle of the `DC_PERFMON4_PERFCOUNTER_CNTL2` field list and ends in the middle of `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`, so both boundaries depend on adjacent chunks for complete per-register coverage.

## APIs and Macro Groups

- `DC_PERFMON4_*` lines 11028-11129: finishes the DC performance monitor 4 counter control block. It defines counter control 2 fields, eight counter state/status selectors, perfmon run/control fields, counter-value interrupt status/ack bits, and high/low counter value access masks.
- `AZF0ENDPOINT*`, `AZF0STREAM*`, and `AZF0INPUTENDPOINT*` lines 11130-11487: indexed register/data access macros for Azalia codec endpoints 0-7, streams 8-15, and input endpoints 0-7. Index masks are narrow (`0x00003FFF` or `0x000000FF`), while data masks are full 32-bit.
- `AZALIA_*`, `CC_RCU_*`, and `REG_DC_AUDIO_*` lines 11162-11407: audio controller, DTO, DMA/cache-snoop/isoc controls, CRC engines, memory power state, codec function parameters/control, port-connectivity overrides, and GTC group offsets.
- `DCHUBBUB_*`, `COMPBUF_*`, `SURFACE_CHECK*`, `VTG*`, `DCFCLK_*`, and `FMON_*` lines 11488-12005: DCHUBBUB SDPIF configuration, VM aperture fragments, force-IO status, memory-power controls/status, CRC/debug/stat counters, arbitration/watermarks, hostvm controls, surface-check address slots, VTG enables, soft reset/clock control, latency/performance measurement, timeout detection, and frame-monitor fields.
- `DC_PERFMON5_*` lines 12006-12131: complete performance monitor 5 field set, following the same macro shape as `DC_PERFMON4` and `DC_PERFMON6`: counter control, control2, state selectors, perfmon control, interrupt/status/ack, and counter value high/low registers.
- `DCN_VM_CONTEXT0..15_*` plus VM default/fault fields lines 12132-12421: per-context page-table depth/block-size and page-table base/start/end address fields for 16 VM contexts, followed by default address and VM fault control/status/address decode fields.
- `HUBP0_*` lines 12422-12585: HUBP pipe 0 surface configuration, address/tiling/viewports, request-size config, hubp control, clock control, VMPG config, and DCFCLK/DPPCLK measurement window fields.
- `HUBPREQ0_*` lines 12586-12919: HUBP request pipe 0 surface pitch, VMID, primary/secondary luma/chroma surface and metadata addresses, surface control, flip control/interrupt/in-use tracking, TTU/QoS, VM/TLB, blanking/prefetch/vblank/flip/nominal timing parameters, cursor delivery, destination timing, and request memory power fields.
- `HUBPRET0_*` lines 12920-13005: HUBP return pipe 0 control, memory power, read-line controls/status/value, and interrupt fields.
- `CURSOR0_0_*` lines 13006-13091: cursor plane 0 controls, address/size/position/hotspot, stereo controls, memory power, DMData address/control/QoS/status/software data fields.
- `DC_PERFMON6_*` lines 13092-13217: complete performance monitor 6 field set, matching the repeated perfmon register pattern.
- `HUBP1_*` lines 13218-13247: begins HUBP pipe 1 surface configuration, address config, tiling config, primary viewport start, and the first two shift definitions for primary viewport dimensions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time textual substitution:

1. Register-access code references a macro such as `HUBPREQ0_DCSURF_FLIP_CONTROL__SURFACE_FLIP_PENDING_MASK`.
2. The preprocessor substitutes the literal bit mask or shift.
3. Higher-level register helper macros/functions in other files use the value to extract or construct register fields.

The repeated per-register convention is consistent: field `__SHIFT` constants appear before matching field `_MASK` constants for the same register. Several repeated hardware instances use the same field layout with a different instance prefix, for example `DCN_VM_CONTEXT0..15`, `DC_PERFMON4..6`, and the transition from `HUBP0` to `HUBP1`.

## State Model

The chunk does not allocate or mutate software state. It describes hardware state encoded in MMIO registers:

- Perfmon state includes counter active bits, run/stop selectors, interrupt status/ack bits, counted value selection, and high/low counter values.
- Azalia state includes endpoint/stream index/data windows, DTO phase/module, DMA behavior, CRC status/results, codec power/reset/subsystem state, and audio port connectivity overrides.
- DCHUBBUB state includes SDPIF credit/error/status bits, VM aperture address ranges, memory-power force/disable/state bits, CRC/debug/performance counters, arbitration watermarks, DRAM/p-state/c-state force controls, timeout status/interrupt bits, and global timer controls.
- DCN VM state includes page-table context configuration for contexts 0-15 and fault default/status/address reporting.
- HUBP/HUBPREQ/HUBPRET/CURSOR state includes surface format/tiling/viewports, request sizing, surface addresses, flip state/interrupts, in-use addresses and VMIDs, TTU/QoS timing, VM/TLB controls, memory power, read-line events, and cursor DMData controls.

## Dependencies

- These macros depend on the surrounding generated header contract: names encode `REGISTER__FIELD_SHIFT` and `REGISTER__FIELD_MASK` for use by AMDGPU display register helper code.
- Actual register offsets are not present in this chunk; consumers must pair these masks/shifts with address definitions from corresponding DCN 3.5.1 register offset headers or earlier/later sections of the same generated include set.
- Correct use depends on kernel register helper macros that apply masks and shifts consistently. The chunk itself provides no type checking, range checking, side-effect ordering, locking, or MMIO access sequencing.
- Several hardware blocks represented here are part of a larger repeated-instance model. Missing adjacent chunks likely contain the start of `DC_PERFMON4_PERFCOUNTER_CNTL2`, earlier perfmon 4 definitions, later `HUBP1`/`HUBPREQ1` definitions, and other instance repetitions.

## Risks and Edge Cases

- Boundary incompleteness: line 11028 starts after earlier `DC_PERFMON4_PERFCOUNTER_CNTL2` fields, and line 13247 ends before the matching masks for `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`; a merged report must not treat this chunk as complete for those registers.
- Macro-only API risk: consumers can combine a mask with the wrong shift or register prefix without compiler diagnostics because all values are integer literals.
- Generated-data drift: a single incorrect literal can silently misprogram hardware. High-risk areas include VM page-table/fault fields, DCHUBBUB arbitration/watermark controls, surface address high/low fields, and flip/interrupt status bits.
- Repetition risk: many register instances have near-identical layouts (`DCN_VM_CONTEXT0..15`, perfmon 4/5/6, surface address luma/chroma variants). Mechanical copy or generation errors can be hard to spot by review because differences are mostly numeric suffixes.
- Status/clear/ack fields share registers with ordinary controls in multiple groups. Driver code must preserve unrelated bits when acknowledging interrupts or clearing sticky status.
- Full-width masks such as `0xFFFFFFFFL` are intentionally used for data/address/value registers, but they provide no semantic bounds for physical address width, VM page number width, or hardware-valid enum values.

## Unresolved Cross-Chunk References

- `DC_PERFMON4_PERFCOUNTER_CNTL2` begins before line 11028. Earlier shift fields such as `PERFCOUNTER_COUNTED_VALUE_TYPE` and `PERFCOUNTER_HW_STOP1_SEL` are not visible here, though their masks are visible.
- The broader `DC_PERFMON4` register set likely starts in the previous chunk; only its tail appears here.
- `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` is cut off at line 13247 after the width/height shift definitions. Its masks and the rest of the `HUBP1` family must be resolved from the next chunk.
- This chunk defines `HUBP0` and `HUBPREQ0`/`HUBPRET0` extensively but only begins `HUBP1`; other pipe instances are outside this chunk.
- Register address definitions and consumer-side helper macros are outside this line range, so this chunk alone cannot prove which fields are actively used or how write ordering is enforced.


### chunk_b7399d73fa56_0007 lines 13248-15466

# Chunk Research: chunk_b7399d73fa56_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 13248-15466

## Scope

This chunk is a generated DCN 3.5.1 shift/mask header slice for AMD display-core registers. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts in the middle of the `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` field set and continues through repeated HUBP/HUBPREQ/HUBPRET/cursor/performance-monitor definitions for display pipes 1, 2, and 3. It ends inside `CURSOR0_3_DMDATA_STATUS`, before that register's masks and the rest of cursor pipe 3 / `DC_PERFMON9` fields in the next chunk.

There are 2,219 `#define` lines in this range: 1,109 `__SHIFT` constants and 1,110 `_MASK` constants. The mask surplus is a chunk-boundary artifact because line 13248 begins after the first two shifts for `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION`.

## APIs And Data Defined

The public API surface is a dense set of preprocessor constants named:

- `<REGISTER>__<FIELD>__SHIFT`, holding bit positions.
- `<REGISTER>__<FIELD>_MASK`, holding the already-shifted bit mask.

Major visible register families:

- `HUBP1`, `HUBP2`, and `HUBP3` field definitions for surface configuration, address/tiling configuration, primary and secondary viewports, request-size configuration, `DCHUBP_CNTL`, HUBP clock control, VM page size, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` field definitions for surface pitch, VMID, primary/secondary surface and metadata addresses, surface control, flip control, flip interrupts, in-use addresses, expansion mode, TTU/QoS timing, DMDATA VM control, VM system aperture, L1 TLB controls, blank/destination/prefetch timing, vblank/flip/nominal request parameters, per-line delivery, cursor request settings, and HUBPREQ memory power/status.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` field definitions for return-path control, return-path memory power/status, read-line windows, vblank/read-line interrupts, read-line values, and read-line status.
- `CURSOR0_1`, `CURSOR0_2`, and partial `CURSOR0_3` field definitions for cursor control, surface address, size, position, hot spot, stereo control, destination offset, cursor memory power/status, DMDATA address/control/QoS/status, and software DMDATA control/data.
- `DC_PERFMON7` and `DC_PERFMON8` complete counter/control/value field definitions in this range. `DC_PERFMON9` starts immediately after the requested range.

The definitions encode hardware bit layout. Examples of the semantic groups visible here include TMZ/DCC surface protection and compression bits, flip pending/lock/interrupt bits, TTU delivery and QoS fields, VM fault/underflow/done status bits, cursor mode/address/position fields, and performance-counter event, run, interrupt, and value-selection fields.

## Control Flow

There is no runtime control flow in this chunk. The constants affect later control flow indirectly when DCN 3.5.1 code builds register tables and uses MMIO helper macros.

The typical consuming flow is:

1. DCN 3.5.1 source includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register-list macros token-paste register and field names into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` style expressions.
3. Resource initialization stores the resulting masks and shifts in per-block register metadata such as `hubp_shift` and `hubp_mask`.
4. HUBP, cursor, IRQ, DMUB, and hardware-sequencer code later calls register helpers such as `REG_UPDATE`, `REG_UPDATE_N`, `REG_GET`, and `REG_READ`, which use those masks/shifts to modify or decode MMIO fields.

Because consumers use generated token-pasted names, the macro names are as important as the numeric values.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data used to describe mutable hardware state.

State affected by consumers includes:

- HUBP viewport geometry, tiling, surface addresses, metadata addresses, pitch, VMID, and DCC/TMZ configuration.
- Flip/update-lock state, page-flip pending status, stereo flip behavior, triple-buffer controls, and flip interrupt status/clear/mask bits.
- Request scheduling and latency state: swath/PTE/meta chunk sizing, TTU delivery timing, QoS ramps, vblank/flip/nominal prefetch parameters, per-line delivery, and DRQ limits.
- VM and memory-management state: L1 TLB enable/mode bits, system aperture bounds, DMDATA VM fault/underflow/late/done status, and VM page size.
- Power-management state for HUBP, HUBPREQ, HUBPRET, cursor memory, and related clock-gating/status fields.
- Cursor state: enable, mode, request mode, magnification, pitch, TMZ, chunking, surface address, dimensions, position, hot spot, stereo offsets, and DMDATA software/hardware delivery.
- DC performance-monitor state for counters 7 and 8, including event selection, counter run/stop controls, interrupt ack/status, high/low counter values, and read selection.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header and initializes DCN 3.5.1 register masks/shifts. In the visible local context, `HUBP_MASK_SH_LIST_DCN35(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN35(_MASK)` populate `hubp_shift` and `hubp_mask`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for DCN 3.5.1 interrupt register field metadata.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header and uses `DMUB_SF(reg, field)` with `FD_MASK`/`FD_SHIFT` to populate DMUB-visible field metadata.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; it supplies the register offsets and base indexes for the fields defined here.
- HUBP register-list and field-list macros are defined in neighboring display headers such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.h`.
- Runtime users are the shared AMD display register helpers and DCN HUBP/cursor/DMUB/IRQ/hardware-sequencer paths that interpret `struct dcn35_hubp2_shift`, `struct dcn35_hubp2_mask`, and related register metadata.

## Risks And Invariants

- Exact generated-register-map fidelity is the core invariant. Any changed shift or mask can silently program the wrong bits in MMIO registers.
- Every logical field normally appears as a shift/mask pair. Chunk-local validation must account for the requested range beginning and ending inside logical groups.
- Token-pasted names must remain exact. Renaming `HUBPREQ1_DCSURF_SURFACE_CONTROL__PRIMARY_SURFACE_DCC_EN_MASK`, for example, breaks consumers even if the value is unchanged.
- Repeated pipe instances must preserve instance prefixes. Copying `HUBPREQ1` values into `HUBPREQ2` or `HUBPREQ3` names, or mixing cursor instance prefixes, could compile while targeting the wrong plane's register table.
- Shift and mask must agree: the lowest set bit of a mask should match the corresponding `__SHIFT`, and field width must match the hardware specification.
- Status/clear/mask fields often share a register. Misidentifying a clear bit as a status bit, or vice versa, can produce sticky interrupts, missed page flips, or hidden underflow/fault conditions.
- Address-high fields commonly use 16-bit masks while low address fields use 32-bit masks. Wider or narrower masks would corrupt address programming.
- Performance-monitor blocks repeat a common layout. Counter state, ack/status, and high/low value fields must remain aligned across `DC_PERFMON7`, `DC_PERFMON8`, and later `DC_PERFMON9`.

## Unresolved Cross-Chunk References

- Lines before 13248 contain the beginning of `HUBP1_DCSURF_PRI_VIEWPORT_DIMENSION` and earlier pipe-1 `HUBP1_DCSURF_*` field definitions.
- Lines after 15466 contain the remaining `CURSOR0_3_DMDATA_STATUS` masks, `CURSOR0_3_DMDATA_SW_*` definitions, and the following `DC_PERFMON9` block.
- The corresponding register offsets and `_BASE_IDX` constants are in `dcn_3_5_1_offset.h`, outside this chunk.
- The actual code that writes or reads these fields is outside this generated header, mostly in DCN resource initialization, HUBP implementation, hardware sequencing, IRQ service, and DMUB register setup.
- Hardware semantics for numeric encodings, reset values, legal enum values, and write-one-to-clear behavior are not documented in this chunk; they must be inferred from AMD register specs or consuming driver code.


### chunk_be6de1caeb42_0008 lines 15467-17687

# Chunk Research: chunk_be6de1caeb42_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 15467-17687

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,218 `#define` macros: 1,109 `__SHIFT` constants and 1,109 `_MASK` constants, plus a small generated comment/spacing gap around `CM0_CM_TEST_DEBUG_INDEX`.

The line range begins inside the `CURSOR0_3_DMDATA_STATUS` register field set, after `DMDATA_DONE__SHIFT` from the previous chunk. It ends on the first `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` shift definition, before the remaining status/ack shifts and all masks for that register in the following chunk.

Major visible areas:

- Tail of `CURSOR0_3` DMDATA status/software-data fields.
- Complete `DC_PERFMON9` field definitions.
- DPP0 top-level, CNVC0 converter/cursor, DSCL0 scaler/output-buffer, and CM0 color-management/gamma-correction fields.
- Complete `DC_PERFMON10` field definitions.
- DPP1 top-level, CNVC1 converter/cursor, DSCL1 scaler/output-buffer, and CM1 color-management/gamma-correction fields.
- Partial `DC_PERFMON11` field definitions through `PERFMON_CNTL2`, plus only `PERFCOUNTER_INT0_STATUS__SHIFT` from `PERFMON_CVALUE_INT_MISC`.

## APIs

The exported interface is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the field bit position.
- `REGISTER__FIELD_MASK` gives the matching 32-bit mask, with most values using an `L` suffix.
- Register instance ownership is encoded in generated prefixes such as `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, `CM0`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`, and `DC_PERFMON9/10/11`.

Important macro families in this chunk:

- `CURSOR0_3_DMDATA_STATUS`, `CURSOR0_3_DMDATA_SW_CNTL`, and `CURSOR0_3_DMDATA_SW_DATA`: DMDATA underflow status/clear, done mask, software update/repeat/size controls, and software data payload.
- `DC_PERFMON9_*` and `DC_PERFMON10_*`: complete performance monitor instances, including event select, counted-value select/type, increment mode, hardware control selection, run-enable behavior, counter-off/restart/interrupt controls, per-counter state selectors, perfmon state/report count, counter-off interrupt status/ack, current-value interrupt status/ack bits, high/low counter value fields, and read selectors.
- `DC_PERFMON11_*`: partial performance monitor instance covering `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, and the first field shift of `PERFMON_CVALUE_INT_MISC`.
- `DPP_TOP0_*` and `DPP_TOP1_*`: DPP clock enable/gating controls, soft reset bits for CNVC/DSCL/CM/OBUF, CRC value registers, CRC control fields, and host-read control.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter surface pixel format, format control, floating-point conversion bias/scale, color keying, alpha 2-bit LUT, pre-dealpha, pre-CSC mode, pre-CSC coefficient matrices for primary and alternate paths, coefficient format, pre-degamma, and pre-realpha.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor enable/mode/format, 2x magnify, degamma, expansion, HDR multiplier, cursor color registers, and cursor floating-point scale/bias.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM access, scaler mode and taps, DSCL control, 2-tap hardcoded/sharpness controls, manual replication, luma/chroma scaling ratios and filter initial phases, black color, update/autocal, overscan, OTG blank windows, recout/MPC geometry, line-buffer format/memory, vertical counter, memory power controls/status, and output-buffer controls.
- `CM0_CM_*` and `CM1_CM_*`: color-management control, post-CSC and alternate post-CSC matrices, gamut remap and alternate gamut remap matrices, bias, gamma-correction control, LUT index/data/write controls, RAM A/B piecewise curve parameters, RAM A/B region descriptors, HDR multiplier, gamma RAM memory power control/status, dealpha, and coefficient format. `CM0_CM_TEST_DEBUG_INDEX` is also present in this chunk; a corresponding `CM1` test-debug register is not visible before the range moves to `DC_PERFMON11`.

Repeated gamma-correction region-pair registers use a stable packing pattern for both CM instances and both RAM banks: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30.

## Control Flow

There is no executable control flow. The practical compile-time flow is:

1. DCN 3.5.1 display code includes this generated shift/mask header.
2. Companion register-address headers identify the MMIO register offset for a selected block instance.
3. Driver register helpers combine a matching `__SHIFT` and `_MASK` pair to pack, extract, or update field values.

The definition order follows generated hardware block order rather than runtime call order:

1. Finish the visible tail of DPP3 cursor DMDATA status/software fields.
2. Define `DC_PERFMON9`.
3. Define DPP0/CNVC0/DSCL0/CM0 fields.
4. Define `DC_PERFMON10`.
5. Define DPP1/CNVC1/DSCL1/CM1 fields.
6. Start `DC_PERFMON11`, ending inside `PERFMON_CVALUE_INT_MISC`.

Within each register, the generated convention is that all shifts for that register appear before the masks. The chunk boundaries break this convention for `CURSOR0_3_DMDATA_STATUS` at the start and `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` at the end.

## State

This header describes hardware register state, not mutable C program state. Visible state categories include:

- Cursor DMDATA state: completion/underflow bits, underflow clear, software updated/repeat controls, software DMDATA size, and software-provided DMDATA payload.
- Perfmon state: event selection, counted-value source/type, increment mode, hardware stop/run controls, run-enable start/stop selection, counter-off controls, restart, interrupt enable/status/ack, per-counter state selectors, report counts, high/low count values, and read selectors for instances 9 and 10, plus the first portion of instance 11.
- DPP top-level state: clock enables and clock-gating disables, soft reset controls, CRC capture/compare controls, CRC values, CRC trigger selection, and host-read behavior.
- Converter/cursor state: pixel format, alpha mode, color expansion/format selection, floating-point bias/scale, color-key control and values, alpha LUT entries, pre-dealpha, pre-CSC matrix programming, pre-degamma, pre-realpha, cursor mode/format/magnification/degamma/expansion, cursor colors, and cursor scale/bias.
- Scaler/output state: coefficient RAM selection/data, scaler enable and tap modes, 2-tap hardcoded coefficients, sharpness, manual replication, luma/chroma horizontal and vertical ratios/phases, black color, update/autocal controls, overscan/blank geometry, recout/MPC sizes, line-buffer format/memory partitions, vertical counter, DSCL memory power controls/status, and OBUF memory controls.
- Color-management state: CM bypass/update and mode controls, post-CSC and gamut remap matrices, alternate matrix paths, bias values, gamma LUT access, RAM A/B curve start/end/slope/base/offset values, region offset/segment descriptors, HDR multiplier, gamma RAM memory power force/disable/status, dealpha, coefficient format, and CM0 test debug index/write enable.

Side-effecting transitions such as soft reset, LUT write enable, perf counter restart, interrupt acknowledgement, DMDATA underflow clear, memory power force/disable, scaler update, and CRC trigger are represented only as bit positions and masks. Timing, ordering, read/write permissions, and latch semantics are outside this chunk.

## Dependencies

- Companion DCN 3.5.1 register offset/address headers are required to map these fields to MMIO addresses.
- AMDGPU DC register helper macros depend on exact generated names and matching `REGISTER__FIELD__SHIFT`/`REGISTER__FIELD_MASK` pairs.
- Runtime display code supplies pipe/DPP instance selection, locking, double-buffer update sequencing, interrupt handling, power sequencing, and value validation.
- Hardware documentation or generator metadata is required for legal values of multi-bit fields such as perfmon event IDs, scaler modes, tap counts, pixel formats, CSC/gamut modes, coefficient formats, memory power states, CRC selections, cursor modes, and LUT write modes.
- Adjacent chunks are needed to complete the partial `CURSOR0_3_DMDATA_STATUS` context before this line range and the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` register after this line range.

## Risks And Edge Cases

- The chunk starts after `CURSOR0_3_DMDATA_STATUS__DMDATA_DONE__SHIFT`; a chunk-local parser sees the `DMDATA_DONE_MASK` without its matching shift.
- The chunk ends after only `DC_PERFMON11_PERFMON_CVALUE_INT_MISC__PERFCOUNTER_INT0_STATUS__SHIFT`; the remaining shifts and all masks for that register are outside the requested range.
- Macro names are highly repetitive across perfmon instances, DPP instance numbers, DSCL instances, CM instances, RAM A/B banks, RGB channel suffixes, matrix rows, and gamma region-pair numbers. Mixing a mask from one instance with another instance's register address can compile but program the wrong field.
- Some generated field names intentionally contain repeated words, such as `PERFCOUNTER_OFF_MASK_MASK`, because the hardware field is named `PERFCOUNTER_OFF_MASK`. Normalizing these names would break generated consumers.
- Masks are untyped preprocessor integer constants. Callers must preserve the intended 32-bit register width, shift values before masking as expected by local helpers, and avoid silently truncating values wider than a field.
- Status and ack fields expose bit locations but not access semantics. The chunk does not say whether a field is read-only, write-one-to-clear, latched, self-clearing, or synchronization-sensitive.
- Memory power, soft reset, LUT programming, scaler update, CRC trigger, and perfmon interrupt fields can have hardware side effects. The header does not encode required delays, safe update windows, or ordering against display pipe activity.
- Similar layouts across DCN generations and DPP instances should not be assumed equivalent without checking the matching DCN 3.5.1 offset and mask headers.
- The visible asymmetry where `CM0_CM_TEST_DEBUG_INDEX` appears but no `CM1_CM_TEST_DEBUG_INDEX` appears in this slice may be a chunk-boundary or generation-layout artifact; it cannot be resolved from this chunk alone.

## Unresolved Cross-Chunk References

- The preceding chunk contains `CURSOR0_3_DMDATA_ADDRESS_HIGH/LOW`, `CURSOR0_3_DMDATA_CNTL`, `CURSOR0_3_DMDATA_QOS_CNTL`, and `CURSOR0_3_DMDATA_STATUS__DMDATA_DONE__SHIFT`, which complete the cursor DMDATA programming context that this chunk begins within.
- The following chunk contains the rest of `DC_PERFMON11_PERFMON_CVALUE_INT_MISC`, including remaining interrupt status/ack shifts, `PERFMON_CVALUE_HI`, all masks, and later `DC_PERFMON11_PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.
- The following chunk also continues into `DPP_TOP2` and later instance-2 display-pipe fields, which are likely structurally parallel to the DPP0/DPP1 groups visible here.
- Companion offset headers and driver call sites are required to determine which runtime paths program these fields and whether all exposed DCN 3.5.1 bitfields are active on this ASIC.


### chunk_95e1ce64b6c2_0009 lines 17688-19906

# Chunk Research: chunk_95e1ce64b6c2_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 17688-19906

## Scope

This chunk is a generated DCN 3.5.1 shift/mask header slice. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) only. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts inside the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` field list, covers the full display pipe 2 and pipe 3 DPP/CNVC/DSCL/CM mask surfaces, covers full `DC_PERFMON12` and `DC_PERFMON13` performance monitor field groups, and then enters the first output formatter instance (`FMT0`) through most of `FMT0_FMT_BIT_DEPTH_CONTROL`.

## APIs And Data Defined

The public API surface is a large set of macro constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. These are consumed by AMD display register table macros and MMIO helper code to pack, update, and extract fields from 32-bit hardware registers.

Major visible register families include:

- `DC_PERFMON11`, `DC_PERFMON12`, and `DC_PERFMON13` performance counter fields. The chunk includes counter event selection, counted-value selection, increment/run-enable modes, hardware stop controls, counter state selectors for counters 0-7, perfmon state/report count, counter-off interrupt enable/status/ack, current-value high/low reads, and per-counter interrupt status/ack fields.
- `DPP_TOP2` and `DPP_TOP3` top-level display pipe controls. These cover DPP clock enable and gate-disable controls, soft reset bits for `CNVC`, `DSCL`, `CM`, and `OBUF`, DPP CRC values and CRC configuration, and host read rate control.
- `CNVC_CFG2` and `CNVC_CFG3` canvas/configuration converter fields. These include surface pixel format, alpha-plane enable, format expansion/conversion/bypass/crossbar controls, floating-point bias/scale coefficients for RGB, color keyer low/high values, 2-bit alpha LUT entries, pre-dealpha, pre-CSC mode and coefficients including B-side coefficient banks, pre-degamma, pre-realpha, and coefficient format selection.
- `CNVC_CUR2` and `CNVC_CUR3` cursor fields. The chunk defines cursor mode, expansion, enable, pitch, update pending, stereo/2x magnify, secure, color0/color1, and floating-point scale/bias masks for cursor plane handling.
- `DSCL2` and `DSCL3` display scaler fields. The visible fields cover scaler coefficient RAM tap selection/data, scaler mode and coefficient RAM bank selection, tap counts, boundary mode, 2-tap hardcoded coefficient/sharpness controls, manual replication, horizontal and vertical luma/chroma scale ratios and init values, black color, update pending, autocal controls, overscan, OTG blanking, recout/MPC sizes, line-buffer format/partitioning/counters, scaler/LB memory power control/status, output-buffer controls, and output-buffer memory power state.
- `CM2` and `CM3` color management fields. These cover bypass/update pending, post-CSC controls and matrix coefficients, gamut remap controls and matrices, bias terms, gamma correction mode/select, gamma LUT index/data/control, RAM A and RAM B piecewise-linear region start/end/slope/base/offset/region descriptors, HDR multiplier coefficient, GAMCOR memory power control/status, dealpha, and coefficient format selection.
- `FMT0` output formatter fields. The chunk begins FMT0 clamp component lower/upper values, dynamic expansion control, format control for stereo sync, spatial dither frame counters, pixel encoding, subsampling, and CBCR reduction bypass, then defines most bit-depth/truncation/spatial and temporal dithering field shifts and masks.

Most pairs appear in the generated pattern where all shifts for a register are emitted first and all masks for the same register follow. Many fields are single-bit controls, but matrix, coefficient, LUT, region, counter, and packed low/high registers use wider masks such as `0x0000FFFFL`, `0xFFFF0000L`, `0x0003FFFFL`, `0x07FFFFFFL`, or `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. The macros shape later control flow indirectly when display code performs register updates:

1. DCN 3.5.1 implementation files include `dcn_3_5_1_offset.h` and this matching `dcn_3_5_1_sh_mask.h`.
2. Register table macros paste register and field names into these `__SHIFT` and `_MASK` macro names.
3. Generic register helpers use the mask and shift to construct read/modify/write values for MMIO registers.
4. The hardware block then changes behavior according to the programmed fields, for example scaler taps, color matrices, gamma LUT selection, memory power state, CRC capture, performance counter state, or output formatter dithering.

Because this file provides field metadata rather than code, any bad value compiles into otherwise normal control paths and only appears as incorrect hardware programming at runtime.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state controlled elsewhere.

State affected by consumers includes:

- DPP pipe 2 and pipe 3 clock gating, soft reset, CRC state, and host read pacing.
- Pipe 2 and 3 CNVC format conversion, alpha handling, color keying, pre-CSC matrix state, pre-degamma/pre-realpha, and cursor format/color state.
- Pipe 2 and 3 DSCL coefficient RAM selection and contents, luma/chroma scale ratios, filter init positions, overscan, recout dimensions, line buffer allocation, and scaler/output-buffer low-power memory states.
- Pipe 2 and 3 CM post-CSC, gamut remap, bias, gamma correction LUT, RAM A/B PWL region programming, HDR multiplier, dealpha, and GAMCOR memory power state.
- DC performance monitor instances 11-13, including event selection, counter lifecycle state, interrupt status/ack bits, current-value reads, and report/count-off configuration.
- FMT0 clamp, dynamic expansion, pixel encoding, subsampling, truncation, and dithering state.

The state naming shows repeated per-instance blocks. `DPP_TOP2`/`CNVC_CFG2`/`DSCL2`/`CM2` and `DPP_TOP3`/`CNVC_CFG3`/`DSCL3`/`CM3` have nearly identical field layouts but target different hardware instances through corresponding offset-table entries outside this file.

## Dependencies

- Direct known includers of this generated header are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; it supplies the register addresses that pair with these shift/mask constants.
- Consumers rely on register-list and field-list macros such as DPP, CNVC, DSCL, CM, perfmon, and OPP field tables that use token pasting to map an abstract field name to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Register access depends on AMD display MMIO helpers that apply masks and shifts during read/modify/write operations.
- Field semantics depend on the DCN 3.5.1 ASIC register specification or generator database. This header records numeric positions and masks but not value enumerations.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong field in display hardware.
- Macro spelling is part of the API. Token-pasting consumers require exact register prefixes, field names, double-underscore separators, and `_MASK`/`__SHIFT` suffixes.
- Repeated instance blocks must remain instance-correct. Copying a `DSCL2` mask into a `DSCL3` name, or vice versa, would compile but misalign the generated register tables.
- Shift and mask pairs must agree. For example, a field shifted by `0x10` should generally have a mask in the upper halfword when the field is 16 bits wide; generated consistency is required for all packed matrix, color, size, and counter fields.
- Some field names intentionally include words such as `MASK` inside the field name, producing macros like `PERFCOUNTER_OFF_MASK_MASK`; this is not a duplicate suffix error.
- Status and ack fields share tightly coupled interrupt behavior in perfmon and CRC/control registers. Wrong masks can cause stale interrupt status, failed acknowledgment, or unexpected interrupt generation.
- Power-control fields for DSCL line buffers, OBUF, and CM GAMCOR memories are hardware sequencing sensitive. Incorrect masks can force or disable memory power states on the wrong sub-block.
- The chunk is not a standalone complete header slice. It begins after earlier `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` fields and ends before the rest of `FMT0_FMT_BIT_DEPTH_CONTROL` and subsequent FMT0 registers.

## Unresolved Cross-Chunk References

- Lines before 17688 contain the beginning of the `DC_PERFMON11_PERFMON_CVALUE_INT_MISC` group, including at least the missing `PERFCOUNTER_INT0_STATUS__SHIFT` field visible by pattern.
- Lines after 19906 contain the remaining `FMT0_FMT_BIT_DEPTH_CONTROL` masks, including `FMT_TEMPORAL_DITHER_RESET`, `FMT_25FRC_SEL`, `FMT_50FRC_SEL`, and `FMT_75FRC_SEL`, plus later FMT0 registers such as dither random seeds, clamp control, memory control, 422 control, and DPG0 fields.
- The corresponding register offsets and base indexes are not in this chunk; absolute MMIO addresses require `dcn_3_5_1_offset.h`.
- Value enumerations for modes such as `DSCL_MODE`, `CNVC_SURFACE_PIXEL_FORMAT`, `DPP_CRC_SRC_SEL`, `CM_GAMCOR_MODE`, `FMT_PIXEL_ENCODING`, and perfmon event selectors are not defined here.
- The generated source database and generator rules are outside this file, so the authoritative reason for field widths, reserved gaps, and per-instance duplication is external.


### chunk_17faa23089d5_0010 lines 19907-22124

# Chunk Research: chunk_17faa23089d5_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 19907-22124

## Scope

This chunk is a data-only slice of the generated DCN 3.5.1 register shift/mask header. It contains preprocessor constants for bitfield positions and masks; there are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts in the middle of the `FMT0_FMT_BIT_DEPTH_CONTROL` register field definitions, covers complete repeated output-pipe blocks for instances 0 through 3, covers DSCRM, DC perfmon, ODM, and all of OTG0, then ends at the first two field shifts for `OTG1_OTG_STATIC_SCREEN_CONTROL`. The visible range contains 2,218 `#define` lines: 1,108 `__SHIFT` definitions and 1,110 `_MASK` definitions. The shift/mask count differs because the requested line range starts and ends inside register definitions.

## APIs And Data Defined

The public API surface is the macro naming contract used by AMD display register-table code:

- `BLOCK_REGISTER__FIELD__SHIFT` defines the bit offset for a field within a hardware register.
- `BLOCK_REGISTER__FIELD_MASK` defines the field mask for the same field.
- Consumers combine these macros with matching register offsets from `dcn_3_5_1_offset.h` and token-pasting register-access helpers.

Visible register families include:

- `FMT0` tail fields for bit depth, dither random seeds, clamp control, side-by-side stereo, 4:2:0 memory power, and 4:2:2 control.
- Complete `FMT1`, `FMT2`, and `FMT3` formatter blocks, including component clamp lower/upper bounds, dynamic expansion, pixel encoding/subsampling, truncation, spatial and temporal dithering/FRC, random seeds, clamp mode, stereo width, 4:2:0 memory power, and 4:2:2 edge control.
- `DPG0` through `DPG3` display pattern generator blocks, covering enable/mode, dynamic range, bit depth, vertical/horizontal resolution, field polarity, ramp setup, dimensions, RGB/YCbCr colors, x-offset/segment width, and double-buffer status.
- `OPPBUF0` through `OPPBUF3` output-pixel-processor buffer blocks, covering active width, segmentation, overlap, pixel repetition, 3D vertical active-space sizes, dummy RGB data, and segment padding.
- `OPP_PIPE0` through `OPP_PIPE3` pipe control fields for clock enable/status and digital bypass.
- `OPP_PIPE_CRC0` through `OPP_PIPE_CRC3` CRC control, mask, and result fields for ARGB/C components.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` top-level OPP clock/ABM controls.
- `DSCRM0` through `DSCRM3` DSC forward configuration fields, including OPP ID selection and source pipe routing.
- `DC_PERFMON14` performance counter control, state, perfmon control, counter value, high, and low fields.
- `ODM0` through `ODM3` OPTC input blocks, covering global input enable/control, data-source selection, format, bytes per pixel, width, input clock, memory config, and spare register.
- Full `OTG0` timing generator field coverage: horizontal/vertical totals, blanking, sync, dynamic refresh-rate total control, interrupt status, trigger controls, stereo, interlace, readback/status/counter controls, snapshots, vertical interrupts, CRC windows/data/signature masks, static screen, 3D structure, global swap lock, clocking, vstartup/vupdate/vready, master/global controls, DRR timing status, DTO constants, request control, DSC start position, pipe update status, and spare register.
- `OTG1` begins the same OTG timing generator shape and is complete through CRC signature mask fields, but `OTG1_OTG_STATIC_SCREEN_CONTROL` is only partially visible at the end of the chunk.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior indirectly when compiled into AMD display register access code.

Typical consuming flow:

1. A DCN 3.5.1 implementation file includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register table macros select an offset macro for a hardware register and matching `__SHIFT`/`_MASK` macros for its fields.
3. MMIO helper code reads, writes, or updates bitfields by shifting caller-provided values and applying the generated masks.
4. Hardware state changes occur in formatter, pattern generator, OPP, ODM, OTG, DSC routing, perfmon, interrupt, CRC, DRR, stereo, timing, and clock-control paths depending on which consumer uses the macro.

The regular instance pattern is part of the implicit control contract: instance-specific code can select `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPE_CRCn`, `ODMn`, and `OTGn` tables by pipe or timing-generator index.

## State And Data Effects

This header chunk has no mutable software state. Its constants describe hardware bit layouts that consumers use to mutate or sample display hardware state.

Affected hardware state includes formatter clamp/dither/subsampling controls, DPG test-pattern generation, OPP buffer segmentation and CRC capture, DSC forwarding to OPPs, DC performance counters, ODM input muxing and memory controls, and OTG timing/interrupt/CRC/static-screen/3D/global-sync/DRR state.

Several fields are status or pending bits rather than pure configuration bits, for example formatter double-buffer update pending, DPG double-buffer pending, OPP CRC one-shot pending, OTG interrupt/status bits, OTG update pending bits, global sync lock/status bits, and pipe update pending bits. Consumers must treat read-only, write-one-clear, and pending/status semantics according to the hardware spec and higher-level register helpers; this chunk only supplies positions and masks.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; these shift/mask macros are not useful for MMIO without the corresponding register offsets.
- DCN 3.5.1 consumers include files under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351`, `dc/irq/dcn351`, `dc/hwss/dcn351`, `dc/clk_mgr/dcn35`, and `display/dmub/src`, with direct includes visible in `dmub_dcn351.c` and `irq_service_dcn351.c`.
- Register access depends on the AMD display register-table and bitfield helper conventions used throughout DC, such as token-pasted register names, `REG_SET`/`REG_UPDATE`-style operations, and offset/base-index lookup from generated ASIC headers.
- Field semantics depend on the DCN 3.5.1 hardware register database that generated this file. The header itself does not explain legal values, side effects, reset values, read/write permissions, or synchronization requirements.
- Neighbor chunks of this same file define the preceding and following shift/mask fields for boundary-split registers and define other block families not visible here.

## Risks And Invariants

- Exact macro names are part of the compile-time API. Renaming, deleting, or changing instance numbers can break token-pasting consumers even if the numeric value is unchanged.
- Numeric masks and shifts must remain synchronized. A correct mask with an incorrect shift, or the reverse, can silently program the wrong field bits.
- Repeated instance blocks must preserve instance-specific prefixes. Accidentally copying `OTG0` masks into `OTG1`, or `FMT2` names into `FMT3`, could compile but target the wrong register-table entries.
- Some masks cover the high bit, for example `0x80000000L`, so consumers and generators must preserve unsigned-width expectations and not truncate through signed narrow types.
- Pending/status/clear interrupt fields have side-effect-sensitive semantics in hardware. Generic update code must avoid writing unrelated status bits when programming adjacent configuration fields.
- The chunk starts inside `FMT0_FMT_BIT_DEPTH_CONTROL`, so chunk-local checks will see trailing masks without their corresponding shifts. The chunk also ends inside `OTG1_OTG_STATIC_SCREEN_CONTROL`, so the visible shifts do not have visible masks.
- Because this is generated hardware data, manual edits are high risk. The main invariant is fidelity to the ASIC register specification and consistency with the matching offset header and DCN351 register tables.

## Unresolved Cross-Chunk References

- Lines before 19907 contain the earlier `FMT0_FMT_BIT_DEPTH_CONTROL` shifts and masks for truncation, spatial dithering, temporal dither enable/depth/offset, and FRC selection fields; this chunk only shows the final four masks for that register.
- Lines after 22124 contain the remaining `OTG1_OTG_STATIC_SCREEN_CONTROL` fields and masks, followed by the rest of the OTG1 block and later generated definitions.
- The offset header is required to map these field layouts to actual MMIO addresses, but it is outside this chunk.
- The implementation code that decides when and how to program these fields is outside this chunk, especially formatter, OPP, ODM, OTG, IRQ, DMUB, clock, and resource code for DCN351.
- Legal enum values for multi-bit fields such as pixel encoding, dither modes, CRC source selection, trigger sources, global swap lock modes, DRR update modes, and ODM data-source selection are not defined in this visible range.


### chunk_c0cd3fffe053_0011 lines 22125-24343

# Chunk Research: chunk_c0cd3fffe053_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 22125-24343

## Scope

This chunk is a generated-style C preprocessor register field header section for AMD DCN 3.5.1 display hardware. It contains only `#define` constants for register field bit shifts and masks. There are no functions, types, executable statements, include directives, or local data objects in this range.

The chunk starts in the middle of the `OTG1_OTG_STATIC_SCREEN_CONTROL` field list and then completes late OTG1 timing-generator fields, complete OTG2 and OTG3 timing-generator field families, shared GSL/OPTC/ODM/perfmon field families, and a large DC I2C/DDC block. It ends in the middle of `DC_I2C_READ_REQUEST_INTERRUPT` masks.

## APIs and Exported Macros

The public surface is the set of C macros named with the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the starting bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Callers normally combine these macros with register access helpers elsewhere in the AMD display driver, for example to shift a field value into place, mask a value out of a register read, or build tables consumed by generated register accessor code. This chunk itself does not provide such helpers.

Major macro families visible in this range:

- `OTG1_*`: the tail of OPTC/OTG1 static screen, 3D structure, GSL gap/control/windows, master update lock, vstartup/vupdate/vready, global sync status, global control, DRR, DTO, DSC start position, pipe update status, and spare register fields.
- `OTG2_*`: a complete-ish OTG2 timing generator block covering horizontal/vertical timing totals, blanking/sync, trigger A/B control, force-count, stereo, interlace, pixel readback, status counters, snapshot, interrupt, update lock, double buffering, vertical interrupts, CRC windows/data/signatures, static screen, GSL/global update, DRR, DTO, DSC, pipe update, and spare register fields.
- `OTG3_*`: the same repeated field families as OTG2, with register names renamed from `OTG2_` to `OTG3_`.
- Shared display timing/control blocks: `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON15_*`: performance counter control/state and perfmon counter/value/interrupt-misc field macros.
- `DC_I2C_*`: DC I2C controller, arbitration, interrupt, software status, DDC1-DDC5 hardware status/speed/setup, transaction descriptor, data, EDID detect, and the beginning of read-request interrupt masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual macro ordering. That ordering still matters to readers and generators because related fields are grouped by register: all shift definitions for a register generally appear before the corresponding mask definitions, and repeated blocks for OTG2 and OTG3 preserve the same field order.

The effective usage flow happens outside this header:

1. A driver source includes this header together with address definitions and register access helpers.
2. Code selects a register field macro pair, such as a `__SHIFT` and `_MASK`.
3. The helper code uses the mask and shift to encode, update, or decode MMIO register fields.

No conditional compilation, computed constants, macro functions, or dependencies on earlier macro expansion are visible in this line range.

## State and Data Model

The state modeled here is hardware register state, not software-owned mutable state. Each macro encodes a fixed bit layout for DCN 3.5.1 display registers.

Key state domains represented:

- OTG timing state: horizontal/vertical totals, blanking intervals, sync windows, nominal/current counters, frame counters, interlace status, stereo eye state, snapshot counters, and CRC collection state.
- Synchronization and update state: global sync interrupt/status bits, master update locks, double-buffer update pending bits, GSL readiness and vsync-gap status, vupdate keepout windows, global control selection, and pipe update pending flags.
- Trigger and interrupt state: trigger A/B controls and manual triggers, force-vsync/force-count events, vertical interrupt controls, DRR timing/reach events, and OTG interrupt mask/type bits.
- Power/status state: ODM memory power force/disable/status fields and OPTC clock gate/on/test clock controls.
- Perfmon state: DC perfmon15 event selection, counter modes, counter state selectors, counter values, and value-interrupt misc controls.
- I2C/DDC state: controller enable/status, arbitration ownership, interrupt masks/types/acks, DDC hardware status for channels 1-5, channel speed/setup timing, transaction descriptors, indexed data access, EDID detect timing, and DDC read request interrupt status/mask/ack bits.

Most field widths are inferable from masks. Common examples include 15-bit timing positions with `0x00007FFF`/`0x7FFF0000`, 24-bit frame counts with `0x00FFFFFF`, full-width DTO/perfmon/spare values with `0xFFFFFFFF`, and bit-packed event/status fields in low, middle, and high register bytes.

## Dependencies

This chunk depends on the larger generated register-header ecosystem rather than local code:

- Address/register-name definitions for the same DCN 3.5.1 blocks are expected in neighboring `*_offset.h` or related ASIC register headers.
- Driver-side register helpers in AMDGPU/DC code are expected to consume `__SHIFT` and `_MASK` macros consistently.
- The repeated naming contract across OTG instances is important: code generation, table initializers, or macro composition may rely on replacing instance numbers such as `OTG2_` and `OTG3_`.

No external headers, libraries, or symbols are referenced directly in this chunk.

## Risks and Correctness Notes

- Because this is a hardware ABI map, a wrong bit position or mask silently misprograms display hardware. The highest-risk fields are control/clear/ack bits, interrupt mask/type bits, update locks, clock control, DRR timing, CRC selection, and I2C arbitration/transaction fields.
- The chunk is highly repetitive. Copy-generation drift between OTG2 and OTG3, or between DDC1-DDC5 setup/speed groups, would be easy to miss in review.
- Some macro names naturally contain repeated `MASK`, for example fields named `..._MSK` or `..._MASK` produce macro names like `..._MASK_MASK`. This is intentional naming from the source register field, but downstream scripts that split on suffixes must handle it carefully.
- Numeric constants use the `L` suffix and are intended as 32-bit register masks. Consumers should avoid sign-extension assumptions for high-bit masks such as `0x80000000L`.
- The report range includes partial register groups at both boundaries, so a merged per-file report must not treat the first or last group here as complete without adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 22125 are needed for the beginning of `OTG1_OTG_STATIC_SCREEN_CONTROL`, including at least the earlier shift definitions for `OTG_STATIC_SCREEN_EVENT_MASK` and `OTG_STATIC_SCREEN_FRAME_COUNT`.
- Lines before 22125 likely contain the earlier OTG1 timing, trigger, status, CRC, and vertical interrupt families that make OTG1 comparable to the complete OTG2/OTG3 blocks visible here.
- Lines after 24343 are needed to finish `DC_I2C_READ_REQUEST_INTERRUPT`; this chunk stops after `DC_I2C_DDC4_READ_REQUEST_OCCURRED_MASK`, before the remaining DDC4, DDC5, DDC6, DDCVGA, ack-enable, and interrupt-type mask definitions.
- Later chunks likely continue the DC I2C block with additional control/status registers beyond read-request interrupts.



### chunk_b2709c284cfb_0012 lines 24344-26561

# Chunk Research: chunk_b2709c284cfb_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 24344-26561

## Overview

This chunk is a generated-style register field definition segment for AMD DCN 3.5.1 display hardware. It contains only C preprocessor constants, all in the form:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The constants describe bit positions and bit masks for display I/O, HPD, perfmon, DP AUX, and initial VPG0 registers. There are no functions, structs, branches, loops, or runtime side effects in this chunk. Its "API" is the macro namespace consumed by AMD display register access code elsewhere.

## APIs and Macro Surface

The visible macro surface is organized by hardware register name. Major groups in this line range are:

- `DC_I2C_READ_REQUEST_INTERRUPT` tail masks for DDC4, DDC5, DDC6, DDCVGA, read-request ACK enable, and interrupt type.
- `DIO_SCRATCH0` through `DIO_SCRATCH7`, each exposing full 32-bit scratch register masks.
- DIO status/control registers:
  - `DIO_DP_ALPM_WAKEUP_INTERRUPT_STATUS`
  - `DIO_MEM_PWR_STATUS`
  - `DIO_MEM_PWR_CTRL`
  - `DIO_MEM_PWR_CTRL2`
  - `DIO_POWER_MANAGEMENT_CNTL`
  - `DIO_HDMI_RXSTATUS_TIMER_CONTROL`
- Link encoder routing registers `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL`, each defining `ENC_TYPE_SEL`, `HPO_HDMI_ENC_SEL`, and `HPO_DP_ENC_SEL`.
- Hot-plug detect register groups `HPD0` through `HPD4`:
  - `DC_HPD_INT_STATUS`
  - `DC_HPD_INT_CONTROL`
  - `DC_HPD_CONTROL`
  - `DC_HPD_FAST_TRAIN_CNTL`
  - `DC_HPD_TOGGLE_FILT_CNTL`
- `DC_PERFMON16_*` counter and perfmon fields:
  - `PERFCOUNTER_CNTL`
  - `PERFCOUNTER_CNTL2`
  - `PERFCOUNTER_STATE`
  - `PERFMON_CNTL`
  - `PERFMON_CNTL2`
  - `PERFMON_CVALUE_INT_MISC`
  - `PERFMON_CVALUE_LOW`
  - `PERFMON_HI`
  - `PERFMON_LOW`
- Repeated DP AUX register field sets for `DP_AUX0` through `DP_AUX4`:
  - `AUX_CONTROL`
  - `AUX_SW_CONTROL`
  - `AUX_ARB_CONTROL`
  - `AUX_INTERRUPT_CONTROL`
  - `AUX_SW_STATUS`
  - `AUX_LS_STATUS`
  - `AUX_SW_DATA`
  - `AUX_LS_DATA`
  - `AUX_DPHY_TX_REF_CONTROL`
  - `AUX_DPHY_TX_CONTROL`
  - `AUX_DPHY_RX_CONTROL0`
  - `AUX_DPHY_RX_CONTROL1`
  - `AUX_DPHY_TX_STATUS`
  - `AUX_DPHY_RX_STATUS`
  - `AUX_GTC_SYNC_CONTROL`
  - `AUX_GTC_SYNC_ERROR_CONTROL`
  - `AUX_GTC_SYNC_CONTROLLER_STATUS`
  - `AUX_GTC_SYNC_STATUS`
  - `AUX_PHY_WAKE_CNTL`
- Initial VPG0 fields:
  - `VPG_GENERIC_PACKET_ACCESS_CTRL`
  - `VPG_GENERIC_PACKET_DATA`
  - `VPG_GSP_FRAME_UPDATE_CTRL`
  - `VPG_GSP_IMMEDIATE_UPDATE_CTRL`
  - `VPG_GENERIC_STATUS`
  - `VPG_MEM_PWR`
  - `VPG_ISRC1_2_ACCESS_CTRL`
  - `VPG_ISRC1_2_DATA`
  - `VPG_MPEG_INFO0`
  - partial `VPG_MPEG_INFO1`

These macros are compile-time constants, so their direct consumers likely use them through AMD DC register helper macros such as field get/set/update patterns. This chunk itself does not define those helper APIs.

## Control Flow

There is no executable control flow in this chunk. Logical hardware flows implied by the field names include:

- I2C/DDC read-request interrupt handling: occurred/int/ack/mask bits for DDC channels and global ACK/int-type control.
- DIO power-management sequencing: memory power state observation, light-sleep disable/force bits, and power-management reset/busy-off controls.
- Link routing: per-link selection among encoder types and HPO HDMI/DP encoder indices.
- HPD event handling: sense/status polling, interrupt polarity/enables, ACK bits, RX interrupt handling, connection/RX timers, fast-train delays, and toggle-filter delays.
- Perfmon operation: event selection, counter run/stop selection, counter state selection, interrupt status/ACK fields, counter values, and read selection.
- DP AUX transactions: software-triggered AUX command flow, arbitration between software and DMCU access, interrupt ACK/masking, link-service status, data/index windows, DPHY timing/status, GTC sync control/status/error reporting, and AUX PHY wake signaling.
- VPG generic packet updates: indexed packet data writes, frame/immediate update request and pending bits, conflict status/clear, memory light sleep, ISRC data windows, and MPEG info packet payload fields.

These flows are inferred from register field names only; the actual sequencing and polling behavior is outside this header chunk.

## State

The chunk models hardware register state through bitfields but stores no software state. Relevant hardware state categories include:

- Interrupt state: DDC read-request, HPD, AUX software/link-service/GTC sync, and perfmon counter interrupts.
- Acknowledgement bits: DDC read request ACK, HPD INT/RX ACK, AUX done/error ACKs, perfmon counter ACKs, VPG conflict clear, and update pending bits.
- Power state: DIO I2C/DP memory power state and VPG GSP memory power state, plus light-sleep disable/force controls.
- Link and PHY state: DIO link encoder selections, HPD sense/delayed sense, AUX TX/RX DPHY active/state/half-symbol periods, AUX PHY wake pending/ACK.
- Data windows: AUX SW/LS data byte and index fields, VPG generic packet data bytes, VPG ISRC data bytes, and MPEG info packet fields.
- Performance state: DC perfmon event selection, counter state fields for eight counters, counter values, run enable start/stop selection, and counter interrupt state.

Because the masks and shifts are generated constants, correctness depends on exact agreement with the DCN 3.5.1 register specification.

## Dependencies

Visible dependencies are naming and structural dependencies, not C include dependencies:

- The constants depend on matching register address definitions in adjacent generated headers, commonly `*_offset.h` or similarly named ASIC register headers for DCN 3.5.1.
- Runtime use depends on AMD DRM display code that combines these masks/shifts with register addresses and read/modify/write helpers.
- Repeated channel families (`HPD0`-`HPD4`, `DP_AUX0`-`DP_AUX4`, `DIO_LINKA`-`DIO_LINKF`) imply external indexing tables or macros that map logical links/connectors/AUX engines to the correct register-name prefix.
- Field semantics depend on the hardware/firmware contract for DCN 3.5.1, including DMCU arbitration on AUX registers and display core interrupt handling.
- Some fields expose reserved or spare names such as `SPARE_0` and `SPARE_1`; callers should treat them according to the hardware spec rather than infer behavior from this file alone.

## Risks and Edge Cases

- Chunk boundary risk at the start: lines 24344-24360 contain only the tail mask definitions for `DC_I2C_READ_REQUEST_INTERRUPT`; the corresponding earlier shift macros and lower DDC masks are in the previous chunk.
- Chunk boundary risk at the end: line 26561 stops at `VPG0_VPG_MPEG_INFO1__VPG_MPEG_INFO_FR_MASK`; `VPG_MPEG_INFO_UPDATE_MASK` and subsequent AFMT/VPG fields continue in the next chunk.
- Since this is a generated hardware header, a one-bit mask or shift error can silently cause writes to the wrong hardware field. There is no local type checking or range checking.
- Several field names include `MASK` as part of the field name and also end in `_MASK`, for example `AUX_SW_DONE_MASK_MASK` and `DC_I2C_DDC*_READ_REQUEST_MASK_MASK`. Search and code-generation tools must distinguish "field named MASK" from the generated mask suffix.
- Some aliases intentionally share the same bit position and mask, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`, and similarly for DMCU AUX request bits. Deduplication tools must not treat these as accidental duplicates without checking semantics.
- Interrupt ACK and status fields often share the same register but different bits. Callers must avoid broad writes that inadvertently clear ACK-sensitive or write-one-to-clear fields.
- Per-instance repeated blocks are mostly identical, but consumers should not assume all instances exist on every ASIC configuration without checking higher-level capability tables.
- Hex constants use an `L` suffix and are 32-bit register masks. Code that casts through signed integer types could mishandle high-bit masks such as `0x80000000L` on platforms where `long` width/sign assumptions differ.

## Unresolved Cross-Chunk References

- Previous chunk should provide the beginning of `DC_I2C_READ_REQUEST_INTERRUPT`, including DDC1-DDC4 shift fields and earlier masks that this chunk continues.
- Previous chunks likely define preceding DIO/I2C register families and may include the register address macros consumed together with these shift/mask macros.
- Next chunk should continue `VPG0_VPG_MPEG_INFO1` with the missing update mask and then proceed into AFMT0 audio/video packet fields visible immediately after line 26561.
- Later chunks likely repeat VPG/AFMT definitions for additional instances beyond VPG0/AFMT0.
- Consumers that map `DP_AUXn` or `HPDn` instances to physical connectors are outside this chunk and must be researched in AMD DC link/AUX/HPD source files.


### chunk_fa9cb1b8c165_0013 lines 26562-28783

# Chunk Research: chunk_fa9cb1b8c165_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`  
Line range: 26562-28783

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no functions, structs, calls, branches, loops, locks, or direct register accesses in this line range.

The range starts at the final visible mask for `VPG0_VPG_MPEG_INFO1`, then covers AFMT/DME/DIG/HDMI and DisplayPort instance 0 fields, VPG/AFMT/DME/DIG/HDMI instance 1 fields, and ends inside `DIG1_HDMI_GENERIC_PACKET_CONTROL10` before that register's full mask list is visible.

## Exported APIs and Macro Families

- The file-level API is the macro namespace itself. Each register field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; when the hardware field name already contains `MASK`, generated names can contain `MASK_MASK`, such as error-mask style fields in HDMI and DP status/control registers.
- `VPG0` is represented only by the tail mask `VPG_MPEG_INFO_UPDATE_MASK` for `VPG0_VPG_MPEG_INFO1`; the rest of the VPG0 MPEG info register is outside this chunk.
- `AFMT0_*` and `AFMT1_*` expose audio formatter fields for VBI/audio packet control, HDMI audio packet limits, audio layout/channel enable/DP stream ID/HBR override, audio infoframe payload fields, IEC 60958 channel status words, audio CRC control/result, audio test ramp counters, status and FIFO overflow/change ack bits, audio source select, infoframe update/source, and AFMT memory power force/disable/state.
- `DME0_*` and `DME1_*` define metadata engine control and memory-power fields. The visible fields include metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken status and clear/disable controls, transmission-missed status/clear, memory power force/disable/state, and default low-power memory state.
- `DIG0_*` and `DIG1_*` define front-end and HDMI transmitter fields. Common visible groups include DIG source/stereo/bypass selection, output CRC control/result, clock and test-pattern generation, random-pattern seed, FIFO enable/reset/level/calibration/error state, HDMI metadata packet scheduling, HDMI control/status, audio delay, ACR packet controls, VBI and infoframe sends/line numbers, generic packet send/continuous/line-reference/update-lock controls, generic packet immediate-send pending bits, AVMUTE/general-control fields, generic packet line-number registers, HDMI double-buffer control for generic packets, ACR N/CTS values and readback status, AFMT mode select, backend clock/control, TMDS control characters and generator counters, DCBalancer control, and DIG version.
- `DP0_*` is the largest family in this chunk. It covers DP link enable/link-rate/lane-count and enhanced framing, pixel encoding/component depth, MSA colorimetry and timing parameters, stream enable, steering FIFO, DPHY internal/control/training/symbol/8b10b/scrambler/PRBS/CRC/fast-training fields, VBID and video interrupts, secondary-data-packet controls and framing, audio N/M programming and readback, MST/MSE rate and slot allocation tables plus status, MSO controls, DSC mode, metadata transmission, ALPM and AUX-less ALPM controls, GSP8-GSP11 packet controls, GSP double-buffer status, DP DB control, and MSA VBID misc fields.
- `VPG1_*` covers generic packet access/data, GSP frame-update controls, immediate-update controls, generic status, memory power, ISRC access/data, and MPEG info fields. The packet-control macros expose packet stream selection, frame update pending/lock behavior, line scheduling, line references, immediate update triggers and pending state, generic packet sent indicators, and memory power state.
- The final visible `DIG1_HDMI_GENERIC_PACKET_CONTROL10` section includes the shift for generic packet 14 line number, shifts for generic packet 0-14 enable double-buffer pending bits, the mask for generic packet 14 line, and only the first pending mask for generic packet 0.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by field names and repeated hardware block layouts:

- Driver code elsewhere combines companion register offsets with these masks and shifts in MMIO read/modify/write helpers.
- HDMI and VPG generic packet programming appears staged: software writes packet data or line controls, selects send/continuous/immediate behavior, observes pending/sent/status fields, and may use update-lock or double-buffer-pending fields to coordinate changes with frame boundaries.
- AFMT audio setup likely follows source/layout/channel programming, IEC 60958/audio infoframe payload programming, optional CRC/test ramp controls, packet-send enable, and status/ack handling for FIFO overflow or audio enable changes.
- DME metadata programming uses requestor/source selection, engine enable, double-buffer pending/taken observation, clear bits, missed-transmission status, and memory power controls.
- DIG/HDMI setup sequences configure source routing, FIFO reset/calibration, HDMI timing/control, ACR/audio/VBI/infoframe/generic packet behavior, error status/ack/masks, and TMDS/backend controls.
- DP0 programming spans link setup, DPHY training/test/CRC/scrambler/PRBS controls, stream/MSA timing, secondary packet scheduling, MST/MSE slot allocation, DSC/MSO/ALPM controls, metadata transmission, and pending/status polling.

## State Represented

The macros describe hardware register bit layout, not software-owned state. Visible hardware state categories include:

- Audio formatter state: HDMI/DP audio packet configuration, channel/layout status, channel status words, infoframe contents, CRC capture result, test-ramp counters, FIFO overflow, HBR/audio enable status, source select, and memory power state.
- Metadata engine state: metadata requestor routing, enable/disable state, double-buffer pending/taken state, missed-transmission status, and memory power state.
- DIG/HDMI state: source selection, stereo/bypass paths, FIFO reset/read levels/calibration/error status, output CRC, test-pattern generation, HDMI packet scheduling, ACR and audio packet behavior, metadata/infoframe/VBI/generic packet state, AVMUTE/general-control state, TMDS controls, backend clock state, and HDMI error/status bits.
- DP0 state: link and lane configuration, pixel format and MSA timing, stream enable, DPHY training/test/CRC/scrambler/fast-training status, secondary packet and audio timing, MST/MSE slot allocation and update status, MSO/DSC mode, ALPM and AUX-less ALPM parameters, GSP packet scheduling, metadata transmission, and double-buffer status.
- VPG1 state: generic packet memory/data access, frame-update and immediate-update packet scheduling, sent indicators, ISRC/MPEG packet data fields, and VPG memory power state.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD register-header naming convention. It must be paired with companion DCN 3.5.1 register offset/base-index headers to bind these masks and shifts to actual MMIO addresses.

Expected consumers are AMDGPU Display Core register tables and block-specific driver code for audio formatting, metadata, DIG/HDMI, DP link/stream management, VPG packets, and power/status handling. This header does not define legal enum values, reset defaults, units, timing constraints, clear/ack semantics, clock and power prerequisites, or ordering requirements.

## Risks

- The line range starts mid-register: only `VPG0_VPG_MPEG_INFO1__VPG_MPEG_INFO_UPDATE_MASK` is visible, with the matching shifts and earlier masks outside this chunk.
- The line range ends mid-register: `DIG1_HDMI_GENERIC_PACKET_CONTROL10` is incomplete, with most generic packet enable double-buffer pending masks expected after line 28783.
- These constants directly describe MMIO bit placement. Any wrong shift or mask can corrupt adjacent fields in the same register and cause audio, HDMI packet, DP link, metadata, FIFO, or power-state failures.
- Several fields are status, interrupt, ack, clear, pending, or mask bits adjacent to normal configuration bits. Callers must preserve unrelated bits and follow hardware-specific write-one-to-clear or clear-on-write behavior that is not documented here.
- Repeated instance families invite generated-table drift. `AFMT0/1`, `DME0/1`, and `DIG0/1` look structurally mirrored in this chunk, but a consumer should compare adjacent chunks or generated sources before assuming all instances and suffixes are identical.
- Multi-bit selectors expose only width and position. Valid values for source selects, packet modes, line references, DP link rates, DPHY training patterns, MST slot sources, DSC/MSO modes, ALPM controls, and metadata stream types must come from hardware documentation or other driver code.
- High-bit masks such as `0x80000000L`, full-width masks, and fields named `*_MASK_MASK` require unsigned-style MMIO handling and careful generated-name use to avoid confusing hardware "mask" fields with C bit masks.

## Unresolved Cross-Chunk References

- Lines before 26562 contain the full `VPG0_VPG_MPEG_INFO1` shift/mask group and earlier VPG0 packet state needed to understand the visible tail mask.
- Lines after 28783 continue `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, likely completing the remaining generic packet enable double-buffer pending masks and then the rest of the DIG1/DP1/VPG-related sequence.
- Companion generated DCN 3.5.1 offset and base-index headers are required to map these field definitions to register addresses.
- Driver source outside this header is required to resolve enum values, update sequencing, audio/packet scheduling rules, DP training/link-management flows, power-domain requirements, and status clear/ack semantics.


### chunk_ac39fea78ea4_0014 lines 28784-31001

# Chunk Research: chunk_ac39fea78ea4_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 28784-31001

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It contains 2,218 preprocessor definitions and no functions, structs, enums, includes, storage, or executable C statements. The visible API surface is entirely `#define` constants following the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The chunk starts in the mask half of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, completes the tail of the `DIG1` HDMI/TMDS register block, covers a large `DP1` DisplayPort block, covers `VPG2`, `AFMT2`, `DME2`, and most of the `DIG2` digital/HDMI/TMDS block, then enters the beginning of `DP2` and stops inside `DP2_DP_MSO_CNTL`.

## APIs And Data Defined

The exported constants are compile-time bitfield metadata for DCN 3.5.1 display hardware registers. There are 1,105 visible `__SHIFT` macros and 1,113 visible `_MASK` macros. The mask count is higher because the first visible lines are masks for a register whose matching shifts begin before this chunk.

Major visible groups:

- `DIG1_*`: the chunk starts with generic HDMI packet double-buffer pending masks for packets 1-14, then defines HDMI double-buffer control, HDMI ACR CTS/N fields and status for 32/44/48 kHz families, AFMT audio clock state, digital backend routing and HPD selection, TMDS sync/control-character fields, TMDS feedback, sync pattern, control bits, DC balancer, sync DC-balance characters, generated control fields for TMDS control signals 0-3, and the `DIG_VERSION` field.
- `DP1_*`: a complete large DisplayPort instance block covering link status/training completion, pixel format, MSA colorimetry/configuration/misc/timing, video stream control, steer FIFO, video timing and M/N, link framing, HBR2 eye pattern, VBID/MSA placement, video-disable interrupt controls, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC/MST-CRC/fast-training controls and status, secondary data packet controls and framing, audio N/M and readback fields, timestamp mode, secondary packet control, MST MSE rate/update/SAT tables/status, DPIA spare bits, MSO and DSC controls, secondary control extension registers, double-buffer control, MSA/VBID misc, metadata transmission, ALPM controls, GSP8-GSP11 controls, GSP enable double-buffer status, and AUX-less ALPM control registers.
- `VPG2_*`: generic packet access/data fields, frame-update and immediate-update controls for generic stream packets 0-14, generic packet status, memory power state, ISRC access/data, and MPEG info packet payload fields.
- `AFMT2_*`: audio formatter fields for VBI packet control, audio packet control/timing/layout/channel metadata, audio infoframe bytes, IEC 60958 channel status fields, audio CRC control/result/status, ramp generator controls, infoframe source/update, audio source select, and AFMT memory power state.
- `DME2_*`: dynamic metadata engine enable/requestor/stream type, metadata double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power controls.
- `DIG2_*`: second digital encoder instance fields for front-end source/stereosync/bypass selection, output CRC, clock/test/random patterns, FIFO control/calibration/status, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet controls, HDMI general control and double-buffer control, ACR values/status, AFMT clock state, backend routing/HPD selection, TMDS sync/control-character/feedback/stereosync/sync-pattern/control-bit/DC-balance/generated-control fields, and `DIG_VERSION`.
- `DP2_*`: the start of the second DisplayPort instance, from link control through video/MSA/DPHY/secondary-packet/MSE/MSA-timing fields and the first ten definitions of `DP2_DP_MSO_CNTL`.

## Control Flow

There is no local control flow. The preprocessor makes the constants available to C translation units that include `dcn_3_5_1_sh_mask.h`.

The runtime control flow is external and follows the AMD display register-helper pattern: DCN 3.5.1 code includes the matching offset and shift/mask headers, selects a symbolic register, uses the corresponding `__SHIFT` and `_MASK` macros to compose or extract bitfields, and performs MMIO reads, writes, or read-modify-write operations through display register access helpers. Hardware then acts on fields such as `*_ENABLE`, `*_SEND`, `*_PENDING`, `*_ACK`, `*_CLR`, `*_LOCK`, `*_DISABLE`, `*_INT`, and `*_MASK`.

## State Model

This chunk does not allocate or mutate software state. It names bit positions for hardware register state. The represented state includes:

- HDMI packet scheduling, generic packet double-buffer pending state, ACR N/CTS programming and readback, HDMI error/AVMUTE/scrambling/deep-color controls, VBI and infoframe packet controls, and HDMI metadata packet state.
- Digital encoder routing, frontend/backend source selection, HPD selection, FIFO enable/reset/calibration/error status, output CRC/test/random pattern controls, and TMDS encoding/control/test/DC-balance state.
- DisplayPort link, video stream, MSA timing, DPHY training/scrambling/CRC/fast-training, secondary packet, audio packet, MST MSE rate/SAT allocation, MSO, DSC, metadata, GSP, ALPM, and AUX-less ALPM state for the `DP1` instance and the beginning of `DP2`.
- VPG, AFMT, and DME instance-2 packet/audio/metadata/power-management state.

Most fields have paired shift and mask macros in this chunk. Some pairs are split across chunk boundaries, so merged research must preserve the surrounding context before treating individual registers as complete.

## Dependencies

The constants depend on the generated DCN 3.5.1 register-layout contract. The companion address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; that file supplies register offsets while this file supplies field shifts and masks.

Direct include consumers visible in this repository include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`

The macros also depend on AMD display register helper conventions that token-paste register and field names into generated identifiers. No helper functions or include guards are visible in this chunk; those live outside the requested line range.

## Risks And Invariants

Generated-map fidelity is the central invariant. A wrong bit position or mask can still compile but program the wrong hardware field, causing HDMI packet timing issues, audio ACR errors, bad infoframes, broken TMDS output, FIFO errors, failed DisplayPort link training, missed or spurious interrupts, incorrect MST slot allocation, ALPM sequencing failures, or metadata/GSP packet loss.

Several visible fields are status, pending, interrupt, acknowledge, clear, lock, or disable fields. This header does not encode access permissions, reset values, read-only behavior, or write-one-to-clear semantics. Consumers must preserve those semantics from hardware documentation and driver conventions.

The repeated instance layout is a copy/paste hazard. `DIG1`/`DIG2`, `DP1`/`DP2`, `VPG2`, `AFMT2`, and `DME2` prefixes are part of the API. Mixing a field from one instance with an offset or register table entry from another can silently target the wrong display block.

The `L` suffix on masks gives C long integer constants. These are intended for 32-bit register fields, but consumers should rely on the established register helpers rather than assumptions about host `long` width or signedness.

Field names that themselves contain `MASK` produce generated macro names such as `HDMI_ERROR_MASK_MASK` or `DP_VID_STREAM_DISABLE_MASK_MASK`. These are expected naming artifacts, not duplicate suffix mistakes.

## Unresolved Cross-Chunk References

The first visible line is not the beginning of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`. Earlier lines define `HDMI_GENERIC14_LINE`, `HDMI_GENERIC0_EN_DB_PENDING`, and the shift macros for the pending fields whose masks appear at lines 28784-28797.

The final visible line stops inside `DP2_DP_MSO_CNTL`. The remaining `DP2_DP_MSO_CNTL` masks and later `DP2_DP_MSO_CNTL1`, DSC, secondary-control extension, DB, metadata, ALPM, GSP, and AUX-less ALPM fields continue after line 31001.

Absolute register offsets, register-list aggregation, legal field values, reset defaults, per-field access direction, and the policy deciding when each field is programmed are outside this chunk. They must be resolved from `dcn_3_5_1_offset.h`, DCN 3.5.1 consumer code, hardware documentation, or the final merged per-file report.


### chunk_679e17cdf391_0015 lines 31002-33220

# Chunk Research: chunk_679e17cdf391_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 31002-33220

## Scope

This chunk is a generated AMD DCN 3.5.1 ASIC register shift/mask header slice. It contains only preprocessor constants in the generated register-field style:

- `#define <register>__<field>__SHIFT <bit_offset>`
- `#define <register>__<field>_MASK <positioned_mask>`

There are no functions, structs, enums, includes, conditionals, or executable statements in this line range. The chunk provides a hardware register bitfield API for display driver code that composes, updates, or decodes MMIO register values for DisplayPort, HDMI/TMDS, VPG, AFMT, DME, and DIG display blocks.

The range begins in the middle of `DP2_DP_MSO_CNTL`: lines 31002-31007 contain only the later masks for secondary ASP/ATP/AIP/ACM/GSP0/GSP1 enable fields, while the matching shifts and two earlier masks are just before this chunk. The range ends in the middle of `AFMT4_AFMT_AUDIO_INFO1`: line 33220 contains the `AFMT_AUDIO_INFO_CA` mask, while the remaining masks for that register continue after the chunk.

Major visible macro groups are:

- `DP2_*` continuation: DisplayPort instance 2 MSO, DSC, secondary packet/GSP, double-buffering, MSA/VBID, metadata transmission, ALPM, auxless ALPM, and GSP8-GSP11 controls.
- `VPG3_*`: video packet generator instance 3 generic packet access/data, frame/immediate update controls, status, memory power, ISRC, and MPEG info fields.
- `AFMT3_*`: audio formatter instance 3 VBI packet control, audio packet control, audio infoframes, IEC 60958 channel status, CRC, ramp, status, source, and memory power fields.
- `DME3_*`: display micro-engine control and memory-control fields.
- `DIG3_*`: digital encoder instance 3 frontend/backend, FIFO, CRC, test pattern, HDMI, ACR, generic packet, DB, and TMDS fields.
- `DP3_*`: DisplayPort instance 3 link, pixel format, stream, DPHY, secondary data packet, MST/MSE, MSO, DSC, DB, ALPM, auxless ALPM, and GSP controls.
- `VPG4_*`: video packet generator instance 4 fields mirroring the visible `VPG3_*` packet/status/power/ISRC/MPEG groups.
- `AFMT4_*` start: audio formatter instance 4 VBI packet control, audio packet control 2, full `AUDIO_INFO0`, and the beginning of `AUDIO_INFO1`.

## APIs And Data Structures

The API surface is the macro namespace itself. Consumers combine these field constants with register addresses from companion offset/register headers and with driver register helper macros. A typical consumer uses a mask to clear or isolate a field and a shift to pack or unpack the raw value.

The visible register-field API is instance-qualified. `DP2_` and `DP3_` identify separate DisplayPort instances. `VPG3_`/`VPG4_` and `AFMT3_`/`AFMT4_` identify corresponding video packet generator and audio formatter instances. `DIG3_` and `DME3_` cover the digital encoder and display micro-engine for instance 3.

Important visible field families include:

- DisplayPort secondary packet and generic stream packet control: `DP*_DP_SEC_CNTL2` through `DP*_DP_SEC_CNTL7`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_GSP_EN_DB_STATUS`.
- DisplayPort multi-stream and timing state: `DP*_DP_MSO_CNTL`, `DP*_DP_MSO_CNTL1`, `DP*_DP_MSA_TIMING_PARAM1` through `PARAM4`, `DP*_DP_MSA_VBID_MISC`, and `DP*_DP_DSC_CNTL`.
- DisplayPort low-power and update state: `DP*_DP_ALPM_CNTL`, `DP*_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, and `DP*_DP_DB_CNTL`.
- DisplayPort instance 3 link/PHY programming: `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_DPHY_*`, `DP3_DP_LINK_FRAMING_CNTL`, and DPHY CRC/training/scrambler controls.
- DisplayPort instance 3 secondary audio and MST/MSE programming: `DP3_DP_SEC_CNTL`, `DP3_DP_SEC_CNTL1`, `DP3_DP_SEC_FRAMING*`, `DP3_DP_SEC_AUD_*`, `DP3_DP_MSE_RATE_*`, `DP3_DP_MSE_SAT*`, and status variants.
- HDMI/TMDS programming for `DIG3`: HDMI control/status/audio/ACR/VBI/infoframe/generic packet registers, generic packet control groups 0-10, HDMI DB control, ACR values/status, TMDS character/control/DC-balancer fields, and DIG frontend/backend controls.
- VPG generic packet state: indexed generic-packet data bytes, frame update and immediate update trigger bits for generic packet slots 0-14, pending bits, generic lock/conflict status, memory light-sleep controls, ISRC bytes, and MPEG infoframe bytes.
- AFMT audio state: audio layout/channel controls, VBI packet controls, audio infoframe bytes, IEC 60958 channel status fields, CRC control/result, ramp controls, audio packet control, audio source selection, status, and memory power fields.

## Control Flow

There is no direct runtime control flow in this chunk. All control behavior is implicit in how other driver code uses the generated constants in register read/modify/write sequences.

The common consumer flow is:

1. Select a hardware register address from a companion generated offset/register definition.
2. Use this header's `__SHIFT` and `_MASK` pair for the relevant field.
3. Compose a 32-bit register value, update the hardware register, or decode a readback/status value.
4. For pending/status fields, poll or test the masked bit until hardware reports the expected state.

Several field names reveal sequencing roles even though no code is present here:

- `*_SEND`, `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, and `*_SEND_DEADLINE_MISSED` are used around scheduled DisplayPort secondary packets and generic stream packets.
- `*_FRAME_UPDATE`, `*_IMMEDIATE_UPDATE`, and matching `*_PENDING` fields describe VPG packet update requests and hardware completion state.
- `*_DB_PENDING`, `*_DB_TAKEN`, `*_DB_TAKEN_CLR`, `*_DB_LOCK`, `*_DB_DISABLE`, and `*_EN_DB_DISABLE` describe double-buffered register update sequencing.
- `*_CONFLICT_OCCURED` and `*_CONFLICT_CLR` expose VPG generic packet locking/conflict status and clearing.
- DPHY training, CRC, scrambler, FIFO, ACR, and MST slot-allocation fields imply programming sequences owned by higher-level display link and encoder code.

## State

The state represented here is hardware register state, not software-owned state.

For `DP2`, the chunk continues late DisplayPort instance 2 definitions. It includes MSO secondary packet enables, DSC mode, GSP1-GSP7 send controls, GSP line-number registers, GSP0-GSP11 double-buffer disable/status bits, send-active/send-in-idle status, DP DB/VUPDATE DB bits, MSA VBID misc fields, metadata transmission controls, ALPM control fields, auxless ALPM timing/wake fields, and GSP8-GSP11 packet payload/control fields.

For `VPG3`, the visible state covers generic packet data access and update latching. It exposes a packet data index, four data bytes, frame update and immediate update request/pending bits for generic packet slots 0-14, lock/conflict status, memory power/light-sleep controls, ISRC data indexing/bytes, and MPEG infoframe bytes/update state.

For `AFMT3`, the chunk contains a mostly complete audio formatter register surface. It defines VBI packet control fields, audio layout/channel/stream controls, audio infoframe fields, IEC 60958 channel-status fields, audio CRC setup/result fields, ramp controls, status bits, audio packet enable/send controls, audio source selection, and AFMT memory power state.

For `DME3` and `DIG3`, the chunk covers encoder-oriented state. `DME3` exposes DME mode, stream/source selection, serializer swap, OE, clock selection, timing sync, ready status, and memory power controls. `DIG3` covers frontend clock/source/stereo CRC fields, output CRC, clock/test/random pattern controls, FIFO controls, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic-packet/DB fields, ACR generated values and readback status, AFMT bridge control, backend enable/symclk/timing controls, TMDS controls, TMDS control character and feedback fields, TMDS DC balancer controls, and version fields.

For `DP3`, this chunk starts at the top of the DisplayPort instance 3 field namespace and continues through late packet and low-power controls. It includes link enable/rate fields, pixel format and MSA colorimetry, stream control, steering FIFO configuration, MSA misc/timing fields, DPHY internal/training/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, secondary data/audio controls, packet framing, timestamp and packet control, MSE rate and slot-allocation tables/status, MSO and DSC controls, DB/VUPDATE DB state, metadata transmission, ALPM, GSP8-GSP11 controls, GSP double-buffer status, and auxless ALPM controls.

For `VPG4`, the visible state mirrors the `VPG3` packet generator pattern: generic packet data indexing/bytes, frame and immediate update request/pending bits for slots 0-14, status/conflict bits, memory light-sleep fields, ISRC data indexing/bytes, and MPEG infoframe fields.

For `AFMT4`, the chunk starts the audio formatter instance 4 pattern. It includes VBI packet control, `AFMT_AUDIO_PACKET_CONTROL2`, full `AFMT_AUDIO_INFO0` field definitions, and the first five `AFMT_AUDIO_INFO1` definitions through the `CA` mask.

## Dependencies

This chunk depends on the broader generated AMD display register-header contract:

- Register addresses are not defined here. Consumers need companion offset/register headers for DCN 3.5.1, typically the generated files adjacent to this mask header.
- The naming convention must remain synchronized with AMD display driver register helpers that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- The constants assume 32-bit hardware register values. Masks are positioned hexadecimal constants with an `L` suffix.
- DisplayPort, HDMI, VPG, AFMT, DME, and DIG hardware blocks are operationally coupled by higher-level driver code, even though this slice has no explicit type or include dependency.
- Access semantics are not encoded in these macros. Read-only, write-one-to-clear, self-clearing, sticky, pending, active, and double-buffered behavior must be known from hardware documentation or existing driver sequences.

## Risks

The primary risk is register data correctness. A wrong shift or mask can silently alter the wrong hardware bits, causing broken link training, bad MST slot allocation, malformed DisplayPort secondary packets, stale generic packet updates, incorrect HDMI infoframes, audio routing errors, CRC/test-pattern confusion, low-power sequencing bugs, or stream enable failures.

Boundary incompleteness is important for this chunk. `DP2_DP_MSO_CNTL` is already in progress at line 31002, so this chunk cannot describe that register completely without the preceding lines. `AFMT4_AFMT_AUDIO_INFO1` is incomplete at line 33220, so this chunk cannot describe that register completely without the following lines.

Generated instance parallelism can hide subtle mistakes. Many `DP2`/`DP3`, `VPG3`/`VPG4`, and `AFMT3`/`AFMT4` groups are structurally similar, but consumers should not infer fields by analogy when a definition is outside the visible line range. Each instance-specific macro must be checked directly.

Several fields appear to be status, pending, clear, or hardware-controlled bits by name. Misusing these as ordinary read/write fields could clear sticky state, wait on the wrong condition, or write a value that hardware ignores or self-clears. The header does not distinguish these access modes.

## Unresolved Cross-Chunk References

- `DP2_DP_MSO_CNTL` begins before this chunk. Lines 30994-31001 contain the visible shifts and earlier masks for `DP_MSO_SEC_ASP_ENABLE`, `DP_MSO_SEC_ATP_ENABLE`, `DP_MSO_SEC_AIP_ENABLE`, `DP_MSO_SEC_ACM_ENABLE`, `DP_MSO_SEC_GSP0_ENABLE`, `DP_MSO_SEC_GSP1_ENABLE`, `DP_MSO_NUM_OF_SSTLINK_MASK`, and `DP_MSO_SEC_STREAM_ENABLE_MASK`.
- Earlier `DP2` link, stream, DPHY, MST/MSE, and initial MSO fields are outside this line range.
- `AFMT4_AFMT_AUDIO_INFO1` continues after line 33220 with `AFMT_AUDIO_INFO_LSV_MASK`, `AFMT_AUDIO_INFO_DM_INH_MASK`, and `AFMT_AUDIO_INFO_LFEPBL_MASK`.
- `AFMT4_AFMT_60958_0` and the rest of the AFMT4 60958, CRC, ramp, status, packet-control, source-control, and memory-power groups begin after this chunk.
- The register address definitions and the driver call sites that use these masks are outside this chunk and must be consulted to connect these constants to actual MMIO operations.


### chunk_2fe43ca667d6_0016 lines 33221-35439

# Chunk Research: chunk_2fe43ca667d6_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 33221-35439

## Scope

This chunk is part of AMD DCN 3.5.1's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, storage definitions, runtime branches, or direct register accesses in this range.

The practical API surface is the macro namespace consumed by AMDGPU display code and register helper macros. The range begins inside the `AFMT4_AFMT_AUDIO_INFO1` mask list, covers most of the fourth display/audio/link instance families (`AFMT4`, `DME4`, `DIG4`, `DP4`), then moves into shared DCIO, UNIPHY, DC GPIO, HPD, DDC, power sequencing, pad-strength, and AUX-pad control fields. It ends inside `DC_GPIO_AUX_CTRL_2`.

## APIs And Register Macro Surface

The chunk exposes field constants for the audio formatter instance 4:

- `AFMT4_AFMT_AUDIO_INFO1`: tail masks for HDMI audio infoframe fields `LSV`, `DM_INH`, and `LFEPBL`; corresponding shifts are before this chunk.
- `AFMT4_AFMT_60958_0`, `_1`, and `_2`: IEC 60958 channel-status fields such as category/source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, valid L/R bits, and channels 2-7.
- `AFMT4_AFMT_AUDIO_CRC_CONTROL` and `AFMT4_AFMT_AUDIO_CRC_RESULT`: CRC enable/continuous/source/channel/count, done, and CRC result fields.
- `AFMT4_AFMT_RAMP_CONTROL0` through `3`: audio ramp max/min/increment/decrement counts, data sign, and test-channel disable fields.
- `AFMT4_AFMT_STATUS`, `AFMT4_AFMT_AUDIO_PACKET_CONTROL`, `AFMT4_AFMT_INFOFRAME_CONTROL0`, `AFMT4_AFMT_AUDIO_SRC_CONTROL`, and `AFMT4_AFMT_MEM_PWR`: audio enable/HBR/FIFO/change status, sample-send and acknowledgement controls, audio infoframe source/update, audio source selection, and AFMT memory power controls.

The metadata engine and digital encoder frontend/backend surface appears as:

- `DME4_DME_CONTROL` and `DME4_DME_MEMORY_CONTROL`: metadata HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, transmission-missed status/clear, and DME memory power force/disable/state/default low-power fields.
- `DIG4_DIG_FE_CNTL`, output CRC, clock/test/random pattern, FIFO control, version, AFMT control, and backend control macros.
- `DIG4_HDMI_*`: HDMI metadata packet, HDMI control/status, audio packet, ACR packet/status, VBI packet, infoframe control, generic packet controls 0-10, gamut/generic content (`GC`), data-island/debug (`DB`) controls, and fixed ACR N values for 32/44.1/48 kHz families.
- `DIG4_TMDS_*`: TMDS control, control-character patterns, feedback, stereo sync, sync character patterns, DC-balance controls, control-bit generators for lanes 0-3, and generated control counts.

The DisplayPort instance 4 surface includes link/video/DPHY/secondary-data/MST/MSO/ALPM definitions:

- Link and stream setup: `DP4_DP_LINK_CNTL`, `DP4_DP_PIXEL_FORMAT`, `DP4_DP_MSA_COLORIMETRY`, `DP4_DP_CONFIG`, `DP4_DP_VID_STREAM_CNTL`, `DP4_DP_STEER_FIFO`, `DP4_DP_MSA_MISC`, timing parameters, VBID/MSA-VBID, and video interrupt fields.
- DPHY controls: internal control, timing, training pattern, symbol fields, 8b/10b, PRBS, scrambling, CRC enable/control/result/MST status, fast training, BS/SR swap, HBR2 pattern, and HBR2 eye pattern fields.
- Secondary-data packet controls: `DP4_DP_SEC_CNTL`, `SEC_CNTL1` through `SEC_CNTL7`, secondary framing 1-4, audio M/N and readback fields, timestamp, packet control, and metadata transmission fields.
- MST/MSE/MSO controls: rate control/update, SAT0-2 configuration and status, SAT update, link timing, miscellaneous controls, MSO control registers, DSC control, and DB control.
- Low-power and replay-like fields: `DP4_DP_ALPM_CNTL`, `DP4_DP_GSP8_CNTL` through `GSP11_CNTL`, `DP4_DP_GSP_EN_DB_STATUS`, and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`.

The shared DCIO/PHY/GPIO portion exposes:

- Generic DC and DCIO controls: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, write-command delay, pin straps, spare, intercept state, pattern generator, BL PWM frame-start display selection, genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.
- UNIPHY link/channel routing: `UNIPHYA_LINK_CNTL`, `UNIPHYA_CHANNEL_XBAR_CNTL`, equivalent B/C link and xbar controls, and D/E channel xbar controls.
- DC GPIO groups: `DC_GPIO_GENERIC_*`, `DC_GPIO_DDC1_*` through `DDC5_*`, `DC_GPIO_DDCVGA_*`, `DC_GPIO_GENLK_*`, and `DC_GPIO_HPD_*` mask/A/EN/Y registers for GPIO mask, output/input, output enable, and observed pin state.
- Panel/power/pad controls: `DC_GPIO_PWRSEQ0_EN`, `DC_GPIO_PWRSEQ1_EN`, `DC_GPIO_PAD_STRENGTH_1`, `DC_GPIO_PAD_STRENGTH_2`, `DC_GPIO_TX12_EN`, `PHY_AUX_CNTL`, `DC_GPIO_AUX_CTRL_0`, `DC_GPIO_AUX_CTRL_1`, and the beginning of `DC_GPIO_AUX_CTRL_2`.

## Control Flow

There is no executable control flow in the chunk. Compile-time consumers combine these constants with register offsets and helper macros to encode register read/modify/write operations, polling loops, interrupt masks, and field extraction.

The field names reveal the hardware sequencing controlled elsewhere:

- AFMT and HDMI audio code programs IEC 60958 channel status, audio infoframes, packet send/update controls, CRC/test-ramp controls, and acknowledges FIFO overflow or audio-enable changes.
- DME metadata programming selects a HUBP requestor, enables the metadata engine, manages double-buffer pending/taken state, and clears missed-transmission status.
- DIG/HDMI/TMDS paths configure encoder source selection, test patterns, FIFO thresholds, HDMI packet scheduling, ACR/audio/VBI/infoframe packets, data-island timing, and TMDS control characters.
- DP4 programming sets link/framing/video stream parameters, trains or tests the DPHY, controls scrambling/CRC, emits secondary-data/audio/MST packets, configures MSO/DSC, and manages ALPM/AUX-less low-power state.
- DCIO/GPIO users gate clocks, reset display blocks, route UNIPHY channels, drive or sample DDC/HPD/genlock/generic pins, configure pad strength/slew/spike filters, and select AUX/HPD pad behavior.

Actual ordering, locking, delays, polling conditions, and error recovery live in AMDGPU display implementation files outside this generated header.

## State

The chunk defines state as hardware register bit positions and masks. Important state classes include:

- Audio/AFMT state: IEC 60958 channel-status payload bits, audio packet send/test/update controls, CRC done/result, FIFO overflow, audio enable, AZ HBR enable, audio enable-change status, source selection, and memory power state.
- Metadata state: DME engine enablement, stream type, requestor ID, double-buffer pending/taken bits, missed-transmission state, and DME memory power state.
- Encoder/HDMI/TMDS state: source selection, bypass/stereo sync, CRC results, pattern generator settings, FIFO controls, HDMI packet schedules, generic packet enables/updates, ACR status, data-island counters, and TMDS symbol/control/DC-balance fields.
- DP link state: link enable/framing, pixel format, MSA/VBID/timing fields, DPHY training/scrambling/CRC/test states, fast-training status, secondary-data/audio/MST/MSO/DSC controls, GSP double-buffer status, and ALPM/AUX-less low-power state.
- DCIO and GPIO state: clock gates, soft reset bits, pin straps, intercept status, pattern generation, UNIPHY routing, generic/DDC/HPD/genlock output/input/output-enable/mask bits, power-sequencer routing, pad drive strength, AUX RX selection, slew/spike-filter/bias/resistance/comparator controls, and the initial HPD AUX-control fields.

## Dependencies

This header fragment depends only on the surrounding include guard and C preprocessor, but the constants are meaningful only with matching DCN 3.5.1 register address definitions and AMD display register helpers.

Key external dependencies include:

- The corresponding DCN 3.5.1 offset/address header for register addresses matching these mask/shift names.
- AMDGPU DC register access helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Higher-level register tables for DCN 3.5.1 resource, link encoder, audio, GPIO, AUX/DDC, HDMI, DP, and DMUB/DCN code paths.
- Hardware register specifications or generated register database inputs for semantic details not present in the macro names.

The repeated `AFMT4`, `DME4`, `DIG4`, and `DP4` prefixes imply instance-specific consumers for display link/encoder instance 4. The GPIO/DDC/HPD macros are shared DCIO symbols and depend on lane/pin numbering conventions used elsewhere.

## Risks

- This is generated-style register data. A wrong mask or shift compiles cleanly but can silently write the wrong hardware bit, fail to clear an interrupt, or corrupt adjacent field state.
- The chunk starts in the middle of `AFMT4_AFMT_AUDIO_INFO1`; standalone analysis misses the earlier fields and shifts for that register.
- The chunk ends in the middle of `DC_GPIO_AUX_CTRL_2`; HPD AUX-control masks after `DC_GPIO_HPD56_SPIKERCEN__SHIFT` are not visible here.
- Field names ending in `_MASK_MASK` can appear in this file where the hardware field itself is named `..._MASK`; string tooling must distinguish generated mask suffixes from field names.
- Many register groups have repeated per-lane or per-packet numbering. Off-by-one mapping between DIG/DP/AFMT instance 4 and physical connectors, DDC lines, HPD lines, or UNIPHY channels is a hardware-integration risk outside this header.
- Some fields are status or write-one-to-clear acknowledgements by naming convention, for example overflow/change/missed-transmission/interrupt-style fields. Consumers need the hardware semantics; mask names alone do not encode access type.
- High-bit masks use `L`-suffixed constants such as `0x80000000L` and `0xC0000000L`. Consumers should follow existing AMD register helper conventions rather than introduce signedness-sensitive arithmetic.

## Unresolved Cross-Chunk References

- Lines before 33221 contain the beginning of `AFMT4_AFMT_AUDIO_INFO1`, including shifts and earlier masks for audio infoframe fields not visible in this chunk.
- Lines after 35439 contain the remainder of `DC_GPIO_AUX_CTRL_2`, including masks for the HPD12/34/56 slew and spike-filter fields and any subsequent DC GPIO/AUX control registers.
- Register offsets, access permissions, reset values, and read/write/clear semantics are outside this `*_sh_mask.h` chunk and must be resolved from the matching offset header, register tables, and AMD display implementation code.
- Runtime consumers of these macros are not visible in this chunk; sequencing and synchronization described above are inferred from generated field names and AMD DC register-header conventions.


### chunk_b472d4d2b41f_0017 lines 35440-37660

# Chunk Research: chunk_b472d4d2b41f_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 35440-37660

## Scope

This chunk is a late generated-header slice for AMD DCN 3.5.1 register shift and mask definitions. It is compile-time register metadata only: there are no functions, structs, enums, storage definitions, or executable statements. The visible API is 2,218 `#define` constants: 1,106 `__SHIFT` macros and 1,112 `_MASK` macros.

The range starts in the middle of `DC_GPIO_AUX_CTRL_2`, after the first HPD fall-slew and spike-RC enable shift fields, and ends immediately after `DC_PERFMON19_PERFCOUNTER_CNTL2` masks. The higher-level register addresses are not in this header slice; consumers pair these field constants with `dcn_3_5_1_offset.h` and the display register helper macros.

## APIs And Data Defined

- The exported macro shape is `<REGISTER>__<FIELD>__SHIFT` for field bit positions and `<REGISTER>__<FIELD>_MASK` for the corresponding bit masks.
- Field values are packed into 32-bit MMIO register values by the AMD display helpers, typically through token-pasting macros such as `SF`, `SRI`, `DSC_SF`, `DDC_MASK_SH_LIST_DCN2`, and panel-control field lists.
- Full-width registers in this chunk use `0xFFFFFFFFL` masks with shift `0`, notably the `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` registers, DSC squared-error counters, and low counter/value registers.

Major register groups visible in this chunk:

- `DC_GPIO_AUX_CTRL_2`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_3`, `DC_GPIO_AUX_CTRL_4`, and `DC_GPIO_AUX_CTRL_5`: HPD tuning fields, generic/HPD GPIO receive enable and pull-up enable bits, AUX termination/swap/hysteresis/control fields, AUX voltage-output tuning, DDC pad I2C-mode selection, DDC 1.2V enable bits, and DDC pad I2C control bits.
- `AUXI2C_PAD_ALL_PWR_OK`: per-pad power-good status bits for `DDC1` through `DDC6`.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, repeated for `DCIO_UNIPHY2`, `DCIO_UNIPHY3`, and `DCIO_UNIPHY4`: 58 full-register reserved/control words per UNIPHY instance, each represented as one full-width `UNIPHY_MACRO_CNTL_RESERVED` field.
- `PWRSEQ0_*` and `PWRSEQ1_*`: two panel power-sequencer instances. Each instance defines GPIO enable/control/mask/A/Y fields for `VARY_BL`, `DIGON`, and `BLON`; panel target, sync, digital-on, and backlight-on control/status fields; power-up/down delays; reference divisors; PWM duty/period/config fields; PWM group-lock/update-pending controls; and spare full-width registers.
- `DSC_TOP0_DSC_TOP_CONTROL`, `DSC_TOP1_DSC_TOP_CONTROL`, and `DSC_TOP2_DSC_TOP_CONTROL`: per-DSC clock enable and display/DSC clock root gate-disable fields.
- `DSCCIF0`, `DSCCIF1`, and `DSCCIF2` interface configuration: underflow recovery/status/interrupt enable, input pixel format, bits-per-component, double-buffer pending status, picture width, and picture height.
- `DSCC0`, `DSCC1`, and `DSCC2`: DSC compressor core fields for slice layout, rate-control buffer model size, double-buffer status, combined overflow/underflow interrupt control/status, PPS config words 0-22, memory power controls, compression error counters, max absolute error counters, and rate-buffer max-fullness levels. `DSCC0` also includes `DSCC_TEST_DEBUG_BUS_ROTATE` in this chunk.
- `DC_PERFMON17_*` and `DC_PERFMON18_*`: complete visible perfmon/perfcounter blocks containing event selection, counted-value selection, increment mode, hardware/run/interrupt controls, counter state lanes 0-7, perfmon state/report count, count-off interrupt fields, run-enable start/stop selects, interrupt status/ack bits, counter-value low/high fields, and read-select fields.
- `DC_PERFMON19_PERFCOUNTER_CNTL` and `DC_PERFMON19_PERFCOUNTER_CNTL2`: the beginning of the next perfmon instance, limited here to counter event/control and counted-value/stop/count-off select fields.

## Control Flow

This chunk has no direct runtime control flow. It influences control flow indirectly when DCN 3.5.1 display code includes the header and builds register tables:

1. DCN 3.5.1 implementation files include `dcn_3_5_1_offset.h` and this shift/mask header.
2. Resource, GPIO, DSC, panel, IRQ, and DMUB code expands token-pasting macros to bind symbolic register fields to these constants.
3. Register helpers clear masks, shift values, and issue MMIO reads/writes.
4. Hardware state then drives driver-side waits, interrupt handling, enable sequencing, and status polling.

Notable runtime flows enabled by these macros include DDC/AUX pad mode setup, panel power and backlight sequencing, DSC encoder programming from a DSC PPS model, DSC memory-power and error-status observation, and perfmon counter programming/readback.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Consumer writes can affect physical display I/O: HPD pad tuning, GPIO receive/pull-up behavior, AUX/DDC electrical mode and voltage controls, panel power sequencing, backlight PWM duty/period, DSC clocks, DSC compression parameters, DSC memory power, and perfmon operation.
- Consumer reads use these masks to observe hardware state: panel power-sequence target/done/state bits, GPIO readback fields, `AUXI2C_PAD_ALL_PWR_OK`, DSC double-buffer update pending, DSCC underflow/overflow status, DSC error counters, rate-buffer fullness, perfmon active/state/status bits, and counter values.
- Several fields are control/status sensitive by naming convention. `*_INT_EN`, `*_STATUS`, `*_ACK`, `*_UPDATE_PENDING`, `*_DONE`, `*_PWR_STATE`, and `*_PWR_FORCE` fields should be treated according to their hardware semantics; this header only exposes bit layout, not legal values or side effects.

## Dependencies

- Direct DCN 3.5.1 include sites visible in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`
- Register addresses come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`.
- `dcn351_resource.c` includes this header and defines the local `SR`, `SRI`, `SRII`, and related macros that combine offset/header symbols into register tables.
- DDC/GPIO consumers depend on `DC_GPIO_AUX_CTRL_5__DDC_PAD<n>_I2CMODE` through `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h`.
- DSC consumers depend on the `DSC_TOP`, `DSCC`, and `DSCCIF` field names matching the `DSC_REG_LIST_DCN20` and `DSC_REG_LIST_SH_MASK_DCN20` conventions in `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h` and later DCN DSC headers.
- Panel/backlight code depends on the PWRSEQ/PWM layout via panel-control register lists and helpers in `dcn301_panel_cntl.*`, `dcn31_panel_cntl.*`, and related resource construction for DCN 3.x parts.
- Some missing or ASIC-specific DSC fields are supplied outside this generated block: `dcn351_resource.c` locally defines `DSCC0_DSCC_CONFIG0__ICH_RESET_AT_END_OF_LINE` shift/mask before including register helper machinery.

## Risks And Invariants

- Generated-map fidelity is the core invariant. A wrong shift or mask can silently write the wrong hardware bits while compiling cleanly.
- Macro spelling is API. Token-pasted users require exact register prefixes, field names, double-underscore separators, and `__SHIFT`/`_MASK` suffixes.
- The chunk starts mid-register. `DC_GPIO_AUX_CTRL_2` masks for `DC_GPIO_HPD12_FALLSLEWSEL`, `HPD34`, `HPD56`, and `*_SPIKERCEN` are visible here, but their shift definitions are just before line 35440.
- The chunk ends mid-perfmon sequence. `DC_PERFMON19_PERFCOUNTER_CNTL` and `CNTL2` are visible, but `DC_PERFMON19_PERFCOUNTER_STATE`, `PERFMON_CNTL`, counter value, and readback fields continue after line 37660.
- PWRSEQ0 and PWRSEQ1 fields are nearly identical. Copying a field from one instance to the other or using the wrong instance prefix would compile in many token-pasting contexts but drive the wrong panel/backlight sequencer.
- DSCC0, DSCC1, and DSCC2 are highly repetitive. Instance skew in PPS config, interrupt bits, memory power, or error counters would affect only one DSC engine and may show up as mode-specific compression failures.
- DSC PPS fields are tightly packed and include multi-field registers such as range QP/BPG entries. Off-by-one range fields or incorrect signedness interpretation for BPG offsets are not detectable from this header alone.
- `DCIO_UNIPHY*_UNIPHY_MACRO_CNTL_RESERVED*` fields are full-register masks named reserved. They should not be treated as documented public controls without hardware guidance.
- Perfmon fields pack multiple state lanes and interrupt status/ack bits into the same registers. Incorrect use of ACK masks can clear latched state, and incorrect read-select fields can return the wrong counter half/value.
- Many masks use the `L` suffix. Consumers should keep them in unsigned 32-bit register paths to avoid signed-extension surprises on masks with bit 31 set, such as `0x80000000L` and `0xE0000000L`.

## Unresolved Cross-Chunk References

- The first `DC_GPIO_AUX_CTRL_2` shift definitions are in the previous chunk, immediately before line 35440.
- The rest of the `DC_PERFMON19` block continues in the next chunk after line 37660.
- Absolute register offsets, base-index mappings, and instance address construction are outside this chunk and must be resolved through `dcn_3_5_1_offset.h` plus DCN 3.5.1 resource/register helper code.
- Field reset defaults, legal enumerated values, read/write permissions, and write-one-to-clear behavior are not encoded here; those details must come from hardware documentation or the consuming AMD display code.
- The generated source database for these constants is not present in this repository slice, so this chunk alone cannot prove the masks match the ASIC register specification.


### chunk_7c9bb70c3c66_0018 lines 37661-39880

# Chunk Research: chunk_7c9bb70c3c66_0018

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`, lines 37661-39880.

## Scope

This chunk is a generated AMD DCN 3.5.1 register shift/mask header segment. It exports preprocessor constants only: each register field appears as paired `__SHIFT` and `__MASK` macros. There are no functions, structs, executable statements, or local runtime control flow in this line range.

The chunk covers the tail of `DC_PERFMON19`, DSC/DSCC instance 3, full or partial `DC_PERFMON20` and `DC_PERFMON21` groups, DWB frame capture/output-gamma controls, host VM controls, DP stream/audio/generic packet controls, DP symbol encoder 0, DP link encoder 0, DP DPHY/SYM32 controls, and the beginning of DP stream encoder 1 clock control.

## Macro API Surface

The API surface is the generated macro namespace consumed by AMD display register helper code. Each macro name follows:

`<register_name>__<field_name>__SHIFT`

`<register_name>__<field_name>_MASK`

Visible register-family groups include:

- `DC_PERFMON19_*`, `DC_PERFMON20_*`, and `DC_PERFMON21_*`: performance monitor counter control, counter state, run/stop selection, current-value low/high reads, interrupt status, interrupt ack, counter-off behavior, and read selector fields.
- `DSC_TOP3_*`, `DSCCIF3_*`, and `DSCC3_*`: DSC clock gating, DSC input-interface config, picture size, slice count, PPS fields, rate-control buffer state, overflow/underflow interrupt enables/status bits, memory power state, squared-error counters, max absolute-error counters, and fullness-level counters.
- `DWB_*` and `FC_*`: display writeback enable/clock gates, memory power control, frame capture mode/window/source dimensions, update locking/pending, CRC controls/masks/results, output format and denorm/min/max fields, MMHUBBUB backpressure counters, host read rate control, overflow status/counter, soft reset, HDR multiplier, gamut-remap coefficients, and large OGAM RAM A/B programming tables.
- `DCHVM_*`: host VM initialization request, dummy full-width control, HVM clock gate controls, memory control, and RIOMMU control/status fields.
- `DP_STREAM_ENC0_*`, `APG0_*`, `DME5_*`, and `VPG5_*`: stream encoder clock/input/audio controls, audio packet generator controls/status/CRC/memory power, DME control/memory control, VPG generic packet access/data, frame and immediate update bits for generic packets, status/conflict bits, memory power fields, ISRC data access, and MPEG info packet fields.
- `DP_SYM32_ENC0_*`: symbol encoder enable/reset/status, video FIFO control, MSA and pixel-format double buffering, MSA data words, hblank control, repeated SDP/GSP controls 0-14, SDP audio controls, metadata packet control, MSA/VBID/video stream controls, panel replay tunneling control, video CRC controls/results/status, memory power, and spare register fields.
- `DP_LINK_ENC0_*`: link encoder clock enable/status and spare full-width field.
- `DP_DPHY_SYM320_*`: DPHY enable/reset/precoder/mode/lane fields, status and pending bits, SAT update, four VC rate controls, SAT VC assignment/status registers, test-pattern configuration, PRBS seeds, square pulse width, custom test-pattern payloads, error status bits, symbol override fields, and CRC config/status/count.
- `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`: the first fields of stream encoder 1 clock control are visible at the chunk end.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time substitution: callers include this header and use the constants in register read/modify/write helpers. Typical consumer behavior is expected to shift a field value by `__SHIFT`, mask it with the paired `__MASK`, and combine it into a 32-bit register value.

The ordering in the file is register-database ordering rather than procedural ordering. Several blocks are repeated per hardware instance or per indexed register lane/channel, such as perfmon instances 19-21, DSCC slice/rate-control fields, DWB OGAM RAM A/B regions, VPG generic packet bits 0-14, DP SYM32 GSP controls 0-14, and DPHY VC/SAT slots 0-3.

## State Represented

The macros describe hardware state fields, not C-owned state. Important state categories visible in this chunk include:

- Enable/reset/clock state: DSC, DWB, DCHVM, DP stream encoder, DP symbol encoder, DP link encoder, DME, VPG, APG, and DPHY enable or gate bits.
- Double-buffer state: DSCC, DSCCIF, DWB update locks/pending bits, DP symbol encoder MSA/pixel format/GSP/metadata pending bits, and VPG frame/immediate update pending bits.
- Interrupt and ack state: perfmon counter interrupts, DSCC rate-buffer overflow/underflow events, DWB overflow status/ack/mask/type bits, and packet/status conflict clear bits.
- Counter and measurement state: perfmon values, DSC error/fullness counters, DWB backpressure and overflow counters, CRC values/counts, DPHY rate/saturation counters, and packet CRC/status fields.
- Memory power state: DSCC memory power, DWB output FIFO/OGAM LUT power, VPG memory power, DME memory control, DP SYM32 encoder memory power, and DCHVM memory control.
- Packet/video configuration state: DSC PPS parameter fields, frame capture windows, gamut-remap and OGAM coefficients, VPG/APG packet data, DP MSA words, SDP/GSP scheduling, audio packet controls, metadata packet controls, VBID/MSA line numbers, video stream enable/status, and DPHY stream/VC/SAT scheduling.

## Dependencies

This header depends only on the C preprocessor and fixed-width literal values. It has no direct includes in this chunk, but its macros are meaningful only with companion generated register-address headers and AMD display helper macros that know how to read and write named registers.

Likely consumers are AMDGPU DCN display code paths that program DCN 3.5.1 hardware through register abstractions. They must pair these shift/mask constants with the matching register offset definitions from nearby generated headers; this file alone does not identify register addresses, reset values, access permissions, or semantic enumerations for field values.

## Risks

- The chunk begins and ends inside larger generated register families. Consumers or researchers must not infer that visible partial groups are complete.
- The macros are all untyped integer literals with `L` suffixes. Misuse in helper code can silently truncate or sign-extend if combined with inappropriate integer types, though the masks are intended for 32-bit register programming.
- Many repeated fields differ only by instance number or bit position. Copy/paste mistakes in consumers can select the wrong perfmon instance, generic packet index, GSP control index, VC slot, or OGAM RAM region.
- Status, pending, ack, and clear bits are mixed with configuration fields in the same generated namespace. Driver code must respect hardware write-one-to-clear, latch, or read-only semantics from hardware documentation; those semantics are not encoded here.
- Several fields define hardware synchronization surfaces, especially double-buffer pending/update bits and stream/packet line-number fields. Incorrect sequencing around these bits can cause display underruns, stale metadata, packet timing bugs, or missed state transitions.
- DPHY, DP SYM32, and stream encoder fields expose low-level link behavior, CRC, test-pattern, symbol override, and virtual-channel rate programming. Bad values can break link training, corrupt stream symbols, or hide diagnostic failures.

## Unresolved Cross-Chunk References

- The chunk starts at `DC_PERFMON19_PERFCOUNTER_STATE`; the matching `DC_PERFMON19_PERFCOUNTER_CNTL` and `DC_PERFMON19_PERFCOUNTER_CNTL2` definitions appear to be before line 37661 and are outside this report.
- `DSCC3_*` PPS and diagnostic fields are complete enough to summarize here, but semantic value meanings for DSC PPS fields are not present in this generated mask header.
- Repeated perfmon and encoder patterns imply neighboring chunks contain adjacent instances, such as earlier perfmon instances, other DSC/DWB/DP blocks, or stream encoder instances.
- The final visible group, `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, is cut off at `DP_STREAM_ENC_CLOCK_ON_SOCCLK_MASK` on line 39880. Remaining stream encoder 1 clock masks and subsequent `DP_STREAM_ENC1` fields are expected in the next chunk.
- Register addresses, reset defaults, enum value meanings, access type, and programming order are unresolved because they live in companion generated address headers, hardware specs, or consumer driver code rather than in this line range.


### chunk_b26891d492b5_0019 lines 39881-42098

# Chunk Research: chunk_b26891d492b5_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 39881-42098

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 register shift/mask header. It contains 2,218 preprocessor `#define` constants: 1,108 `__SHIFT` macros and 1,110 `_MASK` macros. There are no C declarations, functions, structs, enums, or executable statements in this range.

The range starts inside the `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL` field definitions, with only the final two clock-control masks visible here. It then covers the rest of stream-encoder/audio/metadata/HPO DP register-field groups for instances 1 and 2, plus the beginning of instance 3. The range ends inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`; the next chunk continues with `GSP_CONTROL8` and later fields.

## APIs And Data Defined

- The public surface is generated preprocessor constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the least-significant bit position of a field; `_MASK` constants define the already-positioned bit mask used by AMD display register helpers.
- The chunk is field metadata for register blocks, not register offsets. It must be paired with `dcn_3_5_1_offset.h` and register-table macros that name the same registers.
- Visible high-level block families are `DP_STREAM_ENC1/2/3`, `APG1/2/3`, `DME6/7/8`, `VPG6/7/8`, `DP_SYM32_ENC1/2/3`, `DP_LINK_ENC1`, and `DP_DPHY_SYM321`.
- The `DP_STREAM_ENC*` families define fields for clock enable/status bits, pixel and audio input mux selection, clock-ramp FIFO controls/status, and spare registers.
- The `APG*` families define audio packet-generator reset/enable, debug audio generation, packet source selection, audio CRC control/result, audio/HBR/FIFO status, memory-power state, and spare fields.
- The `DME*` families define metadata-engine control state, including HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission flags, and DME memory-power controls.
- The `VPG*` families define generic packet data access, GSP frame-update and immediate-update bits for generic packets 0-14 and their pending bits, generic status, memory power, ISRC data access, and MPEG info packet byte fields.
- The `DP_SYM32_ENC*` families define HPO DP 32-symbol encoder control, video FIFO, MSA double-buffer and payload registers, pixel format, HBLANK control, GSP sideband packet controls 0-14 for instances 1 and 2, SDP/audio/metadata control, VBID/stream/panel replay, video CRC, memory power, and spare fields. Instance 3 is only partially visible in this chunk.
- `DP_DPHY_SYM321` defines DPHY/SYM32 control and status, SAT update and virtual-channel rate controls, test-pattern controls and custom patterns, PRBS seeds, error status, symbol override, and CRC config/status/count fields.

## Control Flow

There is no runtime control flow in the chunk. The constants influence control flow indirectly through register-update helpers and register-table initialization:

1. DCN 3.5.1 code includes this header together with `dcn_3_5_1_offset.h`.
2. Resource code builds register, shift, and mask tables with token-pasting macros such as `SRI(...)`, `VPG_DCN31_REG_LIST_RI(...)`, `DCN31_VPG_MASK_SH_LIST(__SHIFT)`, `DCN31_VPG_MASK_SH_LIST(_MASK)`, `APG_DCN31_REG_LIST_RI(...)`, `DCN31_APG_MASK_SH_LIST(...)`, and `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST(...)`.
3. Runtime code selects the appropriate register-table instance for a stream encoder, VPG, APG, DME, link encoder, or DPHY block.
4. MMIO helpers use each shift/mask pair to compose or extract field values while programming display, audio, metadata, CRC, packet, and test-pattern hardware.

The visible field groups therefore affect behavior only when consumers read, write, or update the corresponding hardware registers.

## State And Data Effects

- The header itself has no mutable state and performs no hardware access.
- Consuming code uses these constants to mutate hardware state in HPO DP stream encoders, DisplayPort packet generators, audio packet generators, metadata engines, symbol encoders, link encoders, and DPHY/SYM32 blocks.
- Fields in this chunk control or report state for clocks, resets, FIFO levels/errors, audio stream routing, metadata double buffering, generic packet updates, infoframe bytes, CRC generation/results, virtual-channel scheduling, test-pattern generation, video stream enablement, VBID bits, panel replay controls, and low-power memory states.
- Many field sets are instance-repeated. The same field names recur across `APG1/2/3`, `VPG6/7/8`, `DME6/7/8`, and `DP_SYM32_ENC1/2/3`; correctness depends on the register-table consumer binding the intended instance to the intended hardware block.
- Status and clear fields share registers in several blocks, for example APG audio FIFO overflow status/clear, DME metadata taken/missed clear bits, and GSP transmission pending/deadline flags. Consumers must preserve unrelated bits when updating write-one or clear-style fields.

## Dependencies

- Direct includers visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk supplies field positions and masks, not MMIO addresses.
- DCN resource construction depends on local macro families in `dcn351_resource.c` to turn generated register names into tables for VPG, APG, and HPO DP stream-encoder objects.
- Runtime access depends on AMD display register helpers that accept register addresses plus mask/shift metadata, such as the `REG_GET`, `REG_SET`, and register-update macro families used throughout display code.
- The naming and field layout are generated ASIC contracts. Their authoritative source is outside this chunk, likely the AMD register database used to generate `asic_reg` headers.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a shift or mask can make a later register update touch the wrong field while still compiling cleanly.
- Shift/mask pairs must stay aligned by field name. Some pairs are split by chunk boundaries: this range starts after the `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL` shifts and first masks, and ends before later `DP_SYM32_ENC3` GSP controls.
- Repeated instance blocks are vulnerable to copy/paste or generation drift. For example `VPG6`, `VPG7`, and `VPG8` have the same packet/update/status shapes, while resource code maps these HPO-side VPG blocks to stream-encoder instances.
- Wide masks such as `0xFFFFFFFFL` for spare/data payload registers and byte-lane masks for packet data are intentional. A checker must not treat broad masks as suspicious without register semantics.
- Several fields are status, pending, or clear bits. Incorrect masks can cause missed IRQ/status handling, stale pending bits, or accidental clearing of neighboring hardware state.
- The chunk does not carry type information. Macro consumers assume values fit the expected integer type and are compatible with generated register helper tables.
- Because this is a generated hardware ABI header, manual edits are high risk unless regenerated and validated against the matching offset header and ASIC register specification.

## Unresolved Cross-Chunk References

- Lines before 39881 contain earlier `DP_DPHY_SYM320` fields and the missing beginning of `DP_STREAM_ENC1_DP_STREAM_ENC_CLOCK_CONTROL`, including its shifts and first masks.
- Lines after 42098 contain the rest of `DP_SYM32_ENC3` GSP controls and likely additional instance-3 SDP/audio/video fields, plus later register families and the closing include guard.
- This chunk cannot verify that every shift/mask macro has a matching offset macro in `dcn_3_5_1_offset.h`; that requires cross-file generated-header analysis.
- The runtime semantics of each field depend on display core code outside this header, especially HPO DP stream encoder, VPG/APG, metadata, DPHY, CRC, and resource-construction paths.
- The generator inputs and ASIC documentation that explain field encodings, legal values, reset values, and side effects are not present in the requested line range.


### chunk_bedd1fbeba63_0020 lines 42099-44316

# Chunk Research: chunk_bedd1fbeba63_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 42099-44316

## Scope

This chunk is a generated DCN 3.5.1 register shift/mask header slice. It is data-only C preprocessor content: 2,218 visible `#define` lines, with no functions, structs, enums, inline helpers, includes, or executable statements. The visible definitions describe bit positions and masks for DP symbol encoder instance 3 (`DP_SYM32_ENC3`), MPCC blender instances 0-3 (`MPCC0` through `MPCC3`), and MPCC output gamma/gamut blocks (`MPCC_OGAM0` through part of `MPCC_OGAM3`).

The chunk starts mid-register-family at `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL8` and ends inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` field set. It contains 1,110 `__SHIFT` macros and 1,108 `_MASK` macros; the mismatch is caused by chunk boundaries, not by an obvious local pattern break.

## APIs And Data Defined

- The exported API is a collection of preprocessor constants named `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. Consumers use these with register read/modify/write helpers to pack and extract hardware bitfields.
- Lines 42099-42252 continue DP secondary data packet generic-stream packet controls for `GSP_CONTROL8` through `GSP_CONTROL14`. Each visible control register repeats fields for video/idle continuous transmission, one-shot triggering and position, double buffering, payload size, SOF reference, deadline-missed/pending status, double-buffer pending status, and a 16-bit transmission line number in bits 31:16.
- Lines 42253-42336 define the remaining visible `DP_SYM32_ENC3` SDP/video/audio/memory fields: stream enable and CRC controls, audio packet enable/mute and concatenation count fields, metadata packet double-buffering and line number, MSA and VBID timing controls, video stream enable/status, panel replay tunneling optimization, CRC result/status fields, memory power control, and a full-width spare register mask.
- Lines 42337-42600 define MPCC blend-plane fields for instances `MPCC0` through `MPCC3`. Each instance has top/bottom source selectors, OPP ID, blend control, stereo/multi-plane control, update-lock selection and status, top/bottom gain values, background RGB/YCbCr component fields, OGAM memory power controls, and idle/busy/disabled status bits.
- Lines 42601-43054 cover `MPCC_OGAM0`, including OGAM mode/select/current status, LUT index/data/control fields, RAMA and RAMB region start/slope/base/end/offset fields for RGB channels, region-pair LUT offset/segment-count fields for regions 0-33, gamut remap format/mode, and two banks of gamut remap matrix coefficients.
- Lines 43055-43486 repeat the same MPCC OGAM field layout for `MPCC_OGAM1`.
- Lines 43487-43932 repeat the same layout for `MPCC_OGAM2`.
- Lines 43933-44316 start `MPCC_OGAM3`, covering OGAM control, LUT control, complete RAMA region programming, and RAMB programming through the first two fields of `RAMB_REGION_32_33`.

## Control Flow

There is no runtime control flow in the chunk. The effective control flow is in downstream AMD display code that includes this header together with the matching register-offset header and uses macro names to build MMIO updates.

Typical use is compile-time token selection: a register-table macro names a register and field, the C preprocessor expands the matching `__SHIFT` and `_MASK` constants, and helper code shifts, masks, writes, or reads the field value. Incorrect values here can alter downstream control decisions indirectly, for example by reading the wrong MPCC busy/status bit, polling a stale double-buffer pending bit, or programming a line-number field into the wrong register bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- For DP_SYM32_ENC3, consumer writes affect secondary data packet transmission state, audio infoframe generation, metadata packet timing, MSA/VBID timing, video stream enable/disable behavior, CRC capture, and encoder memory power policy.
- For MPCC0-3, consumer writes affect plane composition routing, alpha blending mode, global alpha/gain, stereo or frame/field alternation controls, update-lock coordination, background color values, OGAM memory power state, and status polling.
- For MPCC_OGAM0-3, consumer writes affect output gamma LUT selection and load control, piecewise-linear RAMA/RAMB region segmentation for red/green/blue channels, per-channel offsets/slopes/bases/endpoints, and gamut remap coefficient banks.
- Current/status fields such as `MPCC_OGAM_MODE_CURRENT`, `MPCC_OGAM_SELECT_CURRENT`, `MPCC_UPDATE_LOCKED_STATUS`, `MPCC_IDLE`, `MPCC_BUSY`, `AUDIO_MUTE_STATUS`, and DP GSP pending/deadline fields are read-side state views whose mask/shift values must match hardware encoding exactly.

## Dependencies

- This header depends on the rest of `dcn_3_5_1_sh_mask.h` for the complete generated macro set, include guard, neighboring register families, and the missing boundary definitions outside this chunk.
- Consumers need the matching DCN 3.5.1 register-offset header, usually `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`, to map these field definitions to MMIO addresses.
- AMD display register helpers and table macros typically depend on exact token-pasting conventions: register prefix, field name, `__SHIFT`, and `_MASK` suffixes are part of the API.
- Hardware semantics come from DCN 3.5.1 display blocks: DP SYM32 encoder instance 3, MPC/MPCC compositor instances, MPCC output gamma RAMs, and gamut remap hardware. This chunk only records numeric encodings, not validation rules or programming order.
- Related consumer code is outside the chunk, likely under AMD display DCN resource, link encoder/DP, MPC/MPCC, and color/gamma programming paths.

## Risks And Invariants

- Generated-register fidelity is the main invariant. Any changed shift or mask can compile cleanly while programming the wrong hardware bits.
- Shift/mask pairs must remain aligned. For example, single-bit DP GSP enable and pending fields use masks from `0x00000001L` through `0x00000400L`, while `GSP_TRANSMISSION_LINE_NUMBER` uses `0xFFFF0000L` with shift `0x10`.
- The repeated MPCC instance blocks are intentionally similar. Copy/paste or regeneration errors that leave an `MPCC1` macro under an `MPCC2` section, or duplicate a field with the wrong instance prefix, would break token-based consumers even if the numeric value looked plausible.
- OGAM RAM region definitions are dense and repetitive. Region pair registers consistently use low-region LUT offset at bits 8:0, low-region segment count at bits 14:12, high-region LUT offset at bits 24:16, and high-region segment count at bits 30:28. Boundary or off-by-one errors in region numbers would be hard to detect by compilation alone.
- RGB channel suffixes (`_R`, `_G`, `_B`) are semantic. Swapping masks or fields between channels would produce color errors rather than a type or syntax failure.
- Status fields and writable controls share the same macro namespace style. Consumer code must know from hardware documentation whether a field is writable, read-only, current-state, or pending-state; the header itself does not encode access permissions.
- Some masks intentionally cover multi-bit numeric ranges, not booleans. Consumers must range-check values before shifting because these macros do not prevent truncation.

## Unresolved Cross-Chunk References

- Lines before 42099 contain the earlier `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` macros and likely `GSP_CONTROL0` through `GSP_CONTROL7`; this chunk only sees controls 8-14.
- The chunk ends after `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33__MPCC_OGAM_RAMB_EXP_REGION32_NUM_SEGMENTS__SHIFT`. The matching region 33 shift definitions and the `_MASK` definitions for region 32/33 are on following lines outside this requested range.
- Later lines after 44316 continue `MPCC_OGAM3` with remaining RAMB region masks, gamut remap mode/format, coefficient fields, and any subsequent register families.
- Earlier chunks are needed to verify whether `MPCC_OGAM0`, `MPCC_OGAM1`, and `MPCC_OGAM2` start cleanly or whether any preceding macros belong to their offset/address groups.
- The matching offset file and the C consumers are required to determine which of these macros are actually referenced by current build configurations and which are generated but unused.


### chunk_f7463df9bac9_0021 lines 44317-46535

# Chunk Research: chunk_f7463df9bac9_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 44317-46535

## Scope

This chunk is a generated-style hardware register field header section for AMD DCN 3.5.1 display blocks. It contains 2,219 `#define` entries, almost entirely paired `__SHIFT` and `_MASK` constants. There are no C functions, structs, conditionals, or direct executable control flow in this line range. The API surface is the preprocessor namespace consumed by AMD display register helper macros such as `FN`, `FD`, `REG_SET`, `REG_UPDATE`, and `REG_GET` in display driver code.

The chunk begins inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` definition group and ends inside the `AZCONTROLLER1_CORB_SIZE` group, so both edges depend on adjacent chunks for complete register-field coverage.

## APIs and Macro Surface

- `MPCC_OGAM3` output gamma/gamut definitions at lines 44317-44376 cover the tail of RAMB region 32/33 and gamut remap coefficient format, mode, and A/B matrix coefficient fields. Matrix coefficient registers use two 16-bit fields per register, typically low half at shift `0x0` and high half at shift `0x10`.
- `MPC` definitions at lines 44377-44868 cover clock control, soft reset, CRC control/result selection, performance event enable, bypass background color, host read control, DPP/OPP/MPCC pending status, vupdate lock address/config/current fields, DWB muxing, output muxes, denorm controls, and output CSC coefficient fields for outputs 0-3.
- `DC_PERFMON22` and `DC_PERFMON23` at lines 44869-44994 and 45371-45496 define performance counter control, counter state, monitor control, high/low result, and current-value/interrupt-misc fields. These two blocks have mirrored field layouts.
- `AFMT5` at lines 44995-45136 defines audio formatter fields: 60958 channel status words, audio packet controls, infoframe controls, VBI packet control, memory power, ramp controls, status, CRC controls, and CRC results.
- `VPG9` at lines 45137-45304 defines video packet generator fields for generic packet access/data, ISRC data, MPEG info packets, generic status, memory power, and large GSP frame/immediate update control bitmaps.
- `DME9`, `HPO_TOP`, and `DP_STREAM_MAPPER_CONTROL0-3` at lines 45305-45370 define DME control/memory fields, HPO top clock/hardware controls, and stream-mapper enables.
- `ABM0` through `ABM3` at lines 45497-46504 define four repeated adaptive backlight management instances. Each instance includes PWM level/duty/control fields, update sample rate, register locks, ABM control, IPS/CSC coefficient selection, ACE slope/threshold/control fields, HGLS readback state, luma statistics, sample-rate controls, histogram bin shift/index data, histogram result registers 1-24, and backlight master lock.
- `DPIA_MU_RBBMIF` at lines 46505-46520 defines timeout delay/hold, timeout disable, invalid access flag/type/address, timeout readback, and status-clear fields.
- `AZCONTROLLER1` at lines 46521-46535 begins CORB audio controller command ring fields: write pointer, read pointer/reset, control bits, memory error status, and the first three `CORB_SIZE` constants.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. Data flow is indirect and compile-time:

1. Driver modules name a register and field through helper macros.
2. The helper macros concatenate register and field tokens into this header's `REG__FIELD__SHIFT` and `REG__FIELD_MASK` symbols.
3. Register access code uses the shift/mask pair to encode writes or decode reads against memory-mapped hardware registers.

Most groups follow a strict pairing pattern: every field has one `__SHIFT` and one `_MASK`. Multi-field registers split a 32-bit value into named bit ranges. Repeated hardware instances use numbered prefixes (`MPC_OUT0-3`, `DC_PERFMON22/23`, `ABM0-3`, `DP_STREAM_MAPPER_CONTROL0-3`) with identical or near-identical layouts.

## State Represented

The state exposed by this chunk is hardware state, not local software state:

- MPC state includes reset bits, clock-gating/test clock selection, CRC configuration/results, update-pending status, mux routing, output color-space conversion, denormalization, and vupdate locking.
- Perfmon state includes event selection, counter control, run/active/interrupt bits, counter state selectors, monitor current values, and overflow/status fields.
- AFMT/VPG state controls HDMI/DP audio and metadata packet formatting, packet memory power, packet data windows, and update timing.
- HPO/DME/DP stream mapper state controls high-performance output clocks, DME memory/control behavior, and stream enable mapping.
- ABM state covers backlight PWM levels, update cadence, ACE parameters, HGLS/statistics readback, histogram results, and multiple lock/update-pending bits.
- DPIA RBBMIF state exposes timeout and invalid-access diagnostics.
- AZCONTROLLER1 CORB state exposes command-ring pointer, reset, DMA enable, interrupt enable, and size/capability bits.

## Dependencies

This header depends on the matching DCN 3.5.1 register address header and on generated register list structures elsewhere in the AMD display stack. The macros are meaningful only when paired with register address symbols and register access helpers that know how to map a block instance to MMIO addresses.

Consumers are expected to include this through ASIC-specific display register headers, then access fields via token-concatenating helper macros. A missing or incorrect shift/mask here can silently corrupt hardware programming even when C code compiles cleanly.

## Risks

- Boundary incompleteness: line 44317 starts after the `REGION32` shift definitions for `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33`, and line 46535 stops before `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK`.
- Generated macro drift: these constants must match the hardware register spec and the companion address header. Manual edits are high risk because the compiler cannot validate semantic correctness of bit positions.
- Pairing assumptions: register helpers generally assume each used field has both a shift and mask macro. Any missing half, naming mismatch, or suffix typo breaks token concatenation or, worse, causes use of a different field.
- Repeated-instance consistency: `ABM0-3`, `MPC_OUT0-3`, `DC_PERFMON22/23`, and stream-mapper groups are repetitive. Copy-generation errors would be hard to spot visually and could affect only one pipe or instance.
- Lock/update fields: many ABM and MPC fields include register locks, pending bits, and update-at-frame-start controls. Incorrect masks around bit `0x1f`/`0x80000000L` or pending bits could lead to stale programming, missed frame updates, or synchronization issues.
- Full-width masks: many result/data fields use `0xFFFFFFFFL`. Callers must treat these as full 32-bit hardware values and avoid signed-width surprises in local arithmetic.

## Unresolved Cross-Chunk References

- `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_32_33` is incomplete at the start of this chunk. Lines 44315-44316 define the missing `REGION32` shift fields in the previous chunk.
- Earlier `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_*` groups are outside this chunk and are needed to understand the full OGAM RAMB region table.
- `AZCONTROLLER1_CORB_SIZE` is incomplete at the end of this chunk. Line 46536 defines `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK` in the next chunk.
- Later `AZCONTROLLER1` RIRB, immediate command/response, DMA position, stream descriptor, and audio controller fields continue beyond this chunk.
- Address definitions for all registers named here are outside this `_sh_mask` file section and must be resolved from companion ASIC register headers.


### chunk_7ddd84e0974b_0022 lines 46536-48853

# Chunk Research: chunk_7ddd84e0974b_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 46536-48853

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header for AMD display hardware registers. It is data-only C preprocessor content: no functions, structs, enums, includes, conditionals, or executable statements are visible in this range.

The range starts inside the Azalia controller field table at `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK`, then covers HDA/Azalia global/controller fields, display interrupt fields, DCCG/DMU/DMCUB clock and power fields, DCPG domain 22-25 power-gating fields, DCHUBBUB arbitration and SDPIF security fields, HUBP/HUBPREQ/HUBPRET instance fields for planes 0-3, DPP_TOP/MPCC movable color-management fields, a large MPCC_MCM0 color-management block, and the beginning of MPCC_MCM1 shaper RAMA fields. The chunk ends after `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_16_17__...REGION17_NUM_SEGMENTS_MASK`, while the MPCC_MCM1 register family continues in later chunks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,219 visible `#define` lines: 1,109 shift definitions and 1,110 mask definitions. The extra mask is expected because the requested range starts on a mask line whose matching shift line is before this chunk.
- Each `__SHIFT` macro gives the bit offset for a register field; each `_MASK` macro gives the pre-shifted mask literal for the same field.
- These macros are paired with the same-ASIC offset header `dcn_3_5_1_offset.h`; offsets identify register addresses and this file identifies fields inside those registers.
- The visible macro families include:
  - HDA/Azalia controller and endpoint fields: `AZCONTROLLER1_*`, generic `GLOBAL_*`, `INTERRUPT_CONTROL`, `INTERRUPT_STATUS`, `STREAM_SYNCHRONIZATION`, `CORB_*`, `RIRB_*`, immediate command/response fields, and DMA position buffer fields.
  - DCCG and clock-control fields: `DCE_VERSION`, `DCCG_GATE_DISABLE_CNTL2/5/6`, `SYMCLK*`, `PHY*SYMCLK_CLOCK_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`, and `SYMCLK_PSP_CNTL`.
  - DMU/DMCUB fields: `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `DMCUB_INTERRUPT_STATUS`, `DMCUB_SEC_CNTL`, `DMCUB_SCRATCH16` through `DMCUB_SCRATCH23`, `DMCUB_RBBMIF_SEC_CNTL`, `DMCUB_REGION3_TMR_AXI_SPACE`, and LONO clock/power-control fields.
  - Display interrupt and DCPG fields: `DISP_INTERRUPT_STATUS_CONTINUE23/25`, `DCPG_INTERRUPT_DEST2`, domain 22-25 `PG_CONFIG`/`PG_STATUS`, and `DCPG_INTERRUPT_STATUS_3`/`DCPG_INTERRUPT_CONTROL_2/3`.
  - DCHUBBUB/SDPIF fields: QoS and pstate controls, USR retraining watermarks A-D, MALL control/status, host VM controls, SDPIF security/no-allocate fields, and request-rate limiting.
  - HUBP/HUBPREQ/HUBPRET instance fields for visible instances 0-3: HUBP clock gating, VM page config, MALL config/sub-VP/status, debug, UCLK pstate force, status registers, and read-line maximum fields.
  - DPP and MPCC fields: `DPP_TOP0` through `DPP_TOP3` fine-grain clock-gating repeat disable, `MPCC0` through `MPCC3` movable color-management location controls, and MPCC_MCM0/1 shaper, 3DLUT, 1DLUT, RAMA/RAMB, and memory power fields.

## Control Flow

There is no runtime control flow in the chunk. The macros influence consuming code through compile-time token-pasting and register-field helper macros.

Typical consuming flow is:

1. DCN 3.5.1 source includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register tables or helper macros paste a register/field name into the corresponding `__SHIFT` and `_MASK` constants.
3. MMIO update helpers combine an offset, a mask, a shift, and a field value to read-modify-write a hardware register.
4. Hardware state changes in the display controller, audio controller, hubbub, hubp, mpcc, or firmware block according to the target register.

The visible file does not decide branches, loops, ordering, or error handling; those choices are in consumers such as resource setup, IRQ service, DMCUB support, hubbub, hubp, dpp, mpc/mpcc, clock, and audio paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that shape later register accesses. A wrong mask or shift can cause consumers to write the wrong field while still targeting the correct register offset.
- Affected hardware state visible from names includes Azalia CORB/RIRB/DMA/immediate-command state, global audio controller interrupts, stream interrupts/synchronization, DCCG root clock gating, PHY/SYMCLK source selection, DPPCLK/DSCCLK enables, DMU/DMCUB messaging and security state, DCPG power-gating state for domains 22-25, DCHUBBUB pstate/USR/MALL/SDPIF behavior, HUBP MALL and request-status state for instances 0-3, DPP fine-grain clock gating, and MPCC color-management LUT/shaper/memory-power state.
- Many fields are one-bit flags, but several are multi-bit packed fields, for example DMCUB SMU message fields, DCHUBBUB watermarks, SDPIF per-pipe security nibbles, HUBPREQ status bit groups, MPCC 3DLUT data/index/control fields, and MPCC shaper/1DLUT region tables.
- Repeated instance blocks encode regular state layout across pipes or MPCC instances. Copying values between instances is only safe when the generated macro names and masks match the intended hardware instance.

## Dependencies

- Direct users include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`, all of which include `dcn/dcn_3_5_1_sh_mask.h`.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk only defines field positions and masks, not register addresses.
- Consumers depend on AMD display register macros and helpers that expect this exact naming convention, including token-pasted register field lists and read/write/update helpers in the DC, DMUB, IRQ, HUBP, DPP, MPC/MPCC, DCCG, DCHUBBUB, and audio code.
- Neighbor generated headers such as `dcn_3_5_0_sh_mask.h`, `dcn_3_6_0_sh_mask.h`, and later DCN 4.x headers contain related macro families, but this file is the ASIC-specific contract for DCN 3.5.1.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A single changed bit mask, shift, suffix, instance number, or register prefix can compile cleanly but program the wrong hardware field.
- Shift/mask pairs must remain aligned. The chunk-local count has one more mask than shift because line 46536 starts after the matching `AZCONTROLLER1_CORB_SIZE` shift; cross-chunk validators must account for that boundary.
- Token-pasting consumers require exact macro names. Renaming `...__FIELD__SHIFT` or `...__FIELD_MASK` breaks consumers even if the numeric value is unchanged.
- Multi-bit masks must match their shifts. Several fields span nibbles, 10-18 bit value ranges, or high-word fields; incorrect masks may leak writes into adjacent flags.
- Repeated HUBP/HUBPREQ/HUBPRET blocks for instances 0-3 and MPCC/MPCC_MCM blocks for instances 0-1 are easy to miscompare. Similar-looking masks are not evidence that the fields are interchangeable across ASIC revisions.
- The MPCC_MCM region tables are dense and repetitive: RAMA/RAMB shaper and 1DLUT regions pack two region definitions per register with offset fields at bits 0 and 16 and segment-count fields at bits 12 and 28. Off-by-one region numbering would corrupt LUT programming.
- This generated header should not be manually reformatted in ways that disturb macro names, line continuations, numeric suffixes such as `L`, or nearby generated ordering.

## Unresolved Cross-Chunk References

- The matching shift for `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK` is before line 46536.
- The MPCC_MCM1 block continues after line 48853 with additional shaper RAMA regions and likely later RAMB/3DLUT/1DLUT/memory-power definitions.
- The file-level include guard, earlier register families, later register families, and closing `#endif` are outside this chunk.
- Field semantics beyond names and bit positions require the hardware register specification or generated source database, which is not present in this slice.
- Register addresses and base-index information are outside this chunk in `dcn_3_5_1_offset.h`.
- The actual programming order, locking, polling, IRQ handling, and firmware interactions are in consuming `.c` and `.h` files, not in this macro-only range.


### chunk_4ee4d40d7c42_0023 lines 48854-51075

# Chunk Research: chunk_4ee4d40d7c42_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 48854-51075

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header. It contains 2,222 preprocessor `#define` lines and no C functions, structs, enums, include directives, or executable statements. The visible macros describe register bitfield shifts and masks for MPCC MCM instances 1, 2, and 3.

The chunk begins inside the `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_*` table at region pair 18/19. It then finishes the visible `MPCC_MCM1` shaper RAMA/RAMB, 3DLUT, 1DLUT RAMA/RAMB, and memory-power mask definitions; covers a full analogous `MPCC_MCM2` sequence; and starts the analogous `MPCC_MCM3` sequence. The chunk ends inside `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, after the four shift macros but before the matching mask macros.

## APIs And Data Defined

The public API surface is generated macro constants named in the form:

- `MPCC_MCM<n>_<REGISTER>__<FIELD>__SHIFT`
- `MPCC_MCM<n>_<REGISTER>__<FIELD>_MASK`

Within this range the macros define 1,111 visible `__SHIFT` constants and 1,117 visible `_MASK` constants across 390 distinct register names. The uneven count is caused by chunk boundaries: the first line starts after previous masks for earlier regions, and the last line stops before masks for the final visible region pair.

Major visible register families are:

- `MPCC_MCM_SHAPER_*`: shaper LUT mode/current state, RGB offsets and scales, LUT index/data/write-enable fields, and RAMA/RAMB expansion region controls.
- `MPCC_MCM_3DLUT_*`: 3D LUT mode, read/write control, index/data/data-30bit, output offsets, and output normalization factor.
- `MPCC_MCM_1DLUT_*`: 1D LUT control, LUT index/data, RAMA/RAMB start/end/slope/base/offset fields, and many expansion region descriptors.
- `MPCC_MCM_MEM_PWR_CTRL`: power force, disable, low-power mode, and power-state fields for shaper, 3DLUT, and 1DLUT memories.

The repeated region descriptor registers use a stable packed layout:

- Region `N` LUT offset at shift `0x0`, mask `0x000001FFL`.
- Region `N` segment count at shift `0xc`, mask `0x00007000L`.
- Region `N+1` LUT offset at shift `0x10`, mask `0x01FF0000L`.
- Region `N+1` segment count at shift `0x1c`, mask `0x70000000L`.

Start and end controls expose per-channel RGB fields. Shaper RAM start controls use `EXP_REGION_START_*` at shift `0x0` with mask `0x0003FFFFL` and `EXP_REGION_START_SEGMENT_*` at shift `0x14` with mask `0x07F00000L`; shaper RAM end controls use `EXP_REGION_END_*` at shift `0x0` with mask `0x0000FFFFL` and `EXP_REGION_END_BASE_*` at shift `0x10` with mask `0x3FFF0000L`. The 1DLUT RAMA/RAMB controls add separate start slope/base and end slope/base fields, including end-control pairs split across `END_CNTL1_*` and `END_CNTL2_*`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata consumed by AMD display code through token-pasting register helper macros.

The typical consuming flow is:

1. DCN 3.5.1 code includes `dcn_3_5_1_offset.h` for register offsets and `dcn_3_5_1_sh_mask.h` for bitfield shifts and masks.
2. Register-table macros refer to symbolic field names and paste them into `__SHIFT` and `_MASK` macro names.
3. Register update helpers combine an MMIO register offset with these mask/shift constants to isolate or update the requested field.
4. Hardware programming paths use the resulting values to configure MPCC multi-color-management shaper LUTs, 3DLUTs, 1DLUTs, RAM region layouts, and memory power state.

Because this file is generated data, control-flow impact is indirect. A wrong shift or mask would not change C branch structure, but it would cause consumers to read or write the wrong bits when programming display color-management hardware.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes by itself. The constants describe fields in MPCC MCM hardware registers.

The hardware state affected by consumers includes:

- Shaper LUT selection, current mode, offsets, scale factors, LUT addressing/data, write-enable selection, and RAMA/RAMB region geometry.
- 3DLUT mode, write/read indexing, data payload fields, output offsets, and output normalization.
- 1DLUT enable/mode fields, LUT access, RAMA/RAMB piecewise region setup, per-channel start/end slope/base/offset values, and RAM banking.
- Memory power policy/state for the shaper, 3DLUT, and 1DLUT memories in MPCC MCM instances 1 and 2. MPCC_MCM3 memory-power definitions are not visible in this chunk and likely live after the requested range.

The visible packed fields imply value-width constraints: LUT offsets are 9 bits, region segment counts are 3 bits, shaper start values are 18 bits, shaper start-segment values are 7 bits, shaper end values are 16 bits, shaper end-base values are 14 bits, and many offsets or bases use 18- or 19-bit masks. Callers must pre-scale and clamp values before field insertion; this header only supplies masks and shifts.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header and the matching offset header for DCN 3.5.1 resource construction.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for DCN 3.5.1 interrupt-service register definitions, although this MPCC MCM slice is color-management oriented rather than IRQ-specific.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header for DMUB-facing DCN 3.5.1 register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h` is the necessary companion offset file; this chunk supplies bit positions but not register addresses.
- Consumers depend on AMD display register helper macros and MMIO update paths that expect exact generated names with `__SHIFT` and `_MASK` suffixes.
- Neighbor DCN generated headers define closely related MPCC MCM field layouts for other ASIC versions, but this file is the DCN 3.5.1 contract.

## Risks And Invariants

- The core invariant is generated register-map fidelity. Any numeric change to a mask or shift can silently corrupt MPCC color-management programming.
- Macro spelling is part of the API. Token-pasting consumers require exact instance prefixes such as `MPCC_MCM1`, `MPCC_MCM2`, and `MPCC_MCM3`, exact register names, and exact `__SHIFT`/`_MASK` suffixes.
- Repeated blocks should remain structurally aligned across instances. `MPCC_MCM2` appears complete in this chunk; `MPCC_MCM1` and `MPCC_MCM3` are partial because of range boundaries.
- Region pair macros must remain paired. For each `REGION_N_N+1` register, the two shift fields and two mask fields for both regions form one logical unit.
- The shaper and 1DLUT RAMA/RAMB tables use similar names and repeated masks but are not interchangeable. Copying RAMA values into RAMB, or shaper definitions into 1DLUT definitions, would compile if names still exist but program the wrong hardware field.
- Some masks cover high bits, such as `0xFFFF0000L` and `0x70000000L`; sign-sensitive or width-sensitive code must treat these constants as unsigned register-field masks despite the `L` suffix.
- This chunk is not a standalone header. It relies on the include guard and earlier definitions before line 48854 and continues with later definitions after line 51075.

## Unresolved Cross-Chunk References

- Lines before 48854 contain the start of the `MPCC_MCM1` block, including shaper control, offsets/scales, LUT access, RAMA start/end controls, and RAMA region pairs 0/1 through 16/17.
- Lines after 51075 contain the missing mask macros for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, later `MPCC_MCM3` 1DLUT RAMB region pairs, and likely the remaining `MPCC_MCM3` memory-power definitions.
- Field-level behavioral meaning, valid value ranges beyond bit width, update sequencing, and double-buffering requirements are determined by consuming display code and hardware documentation outside this chunk.
- Absolute MMIO addresses are unresolved here; they require the companion `dcn_3_5_1_offset.h` register offsets and base-address machinery used by DCN 3.5.1 consumers.
- The generator or source database for this ASIC register map is not visible in the chunk, so intentional ASIC-specific differences between MPCC_MCM instances must be validated against generated-source provenance or adjacent chunks.


### chunk_19ee80aaef28_0024 lines 51076-53428

# Chunk Research: chunk_19ee80aaef28_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 51076-53428

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 register shift/mask header. It contains preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, or executable statements.

The range begins mid-register with masks for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29` and ends at the last mask for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`. It includes 2,353 source lines, with 2,218 `#define` lines: 1,107 visible `__SHIFT` definitions and 1,111 visible `_MASK` definitions. The four extra masks are from the opening partial register group whose corresponding shifts are before this chunk.

Major visible hardware areas are MPCC MCM LUT/memory power fields, OPP clock gating, OTG0-OTG3 timing/CRC/readback fields, DisplayPort and DIG instance fields for DP0-DP4/DIG0-DIG4, AFMT audio packet fields, DIO/DPIA muxing and clock controls, DC GPIO and power-sequencer drive fields, DSCC/DSC fields, HDMI FRL and TMDS/TB encoder fields, DP 128b/132b symbol encoder/DPHY fields, DLPC trigger/counter fields, DPIA microcontroller/performance fields, and Azalia ACP endpoint fields.

## APIs And Data Defined

- The API surface is macro data for register bitfields. Each macro has the generated shape `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.
- These macros are meant to be paired with register offset macros from the matching DCN 3.5.1 offset header and then consumed by AMD display register access helpers and register-table macros.
- MPCC MCM definitions at lines 51076-51119 cover 1D LUT RAMB exponential region offsets/segment counts and MCM shaper/3DLUT/1DLUT memory power force, disable, low-power-mode, and state fields.
- OTG definitions at lines 51125-51330 repeat the same field shape for OTG0 through OTG3: vertical count stop, DLPC resync/snapshot state, long-vblank status, CRC window double-buffer enable, CRC0/CRC1 window readback rectangles, and DRR vcount tracking.
- DP/DIG definitions at lines 51335-51926 cover DP0-DP4 MSA transmission enable, MST secondary allocation table encryption fields and status mirrors, ALPM scrambled-zero controls, stream/link symbol counters, plus DIG front-end/back-end clock enable/reset/mode, FIFO level, HDMI control, and enable bits for DIG0-DIG4.
- AFMT definitions at lines 51931-51978 and 52435-52442 cover ACP packet type/type-dependent bytes and blank test data enable for AFMT0-AFMT5.
- DIO and GPIO definitions at lines 51981-52247 cover DPIA mux enable/reset/source selection, DDC I2C clock enables, DCN/DIO status, DIO clock-gate disable fields, PSP interrupt status/clear, stream mapper selection, UNIPHY channel crossbar selections, intercept/soft reset, DDCVGA mask, generic/HPD drive strength, transmit impedance, and PWRSEQ0/PWRSEQ1 GPIO control.
- DSCC/DSC definitions at lines 52250-52326 cover per-instance DSCC ICH/reset/interrupt fields and DSC top/debug clock-gating/test fields for instances 0-3.
- HDMI FRL and stream encoder definitions at lines 52329-52432 cover HDMI link encoder enable/reset/clock state, FRL lane count/training/scrambler/training-pattern fields, jitter/meter-buffer/memory-power fields, stream encoder clock/input mux, and clock-ramp FIFO controls/status.
- HDMI TB encoder definitions at lines 52451-52842 cover encoder reset, pixel format/deep color/DSC mode, packet and ACR controls, VBI/audio/infoframe/generic packet scheduling for generic packets 0-14, double-buffer state, ACR CTS/N values, buffer/memory controls, metadata packet controls, active/blank dimensions, CRC control/result, encryption, borrow mode, and input FIFO error.
- DP symbol encoder and DPHY definitions at lines 52845-53001 cover per-encoder FIFO maximum level, MSA transmission enable, BS/symbol counters, 128b/132b DPHY TPS2 period, encryption/SAT VC fields, cipher error, LLCP/cycle counters, and counter control for two DPHY instances.
- DLPC and DPIA definitions at lines 53003-53325 cover DLPC enable/trigger/status/counter fields, DPIA MU global/per-port clock control, per-port reset sequencing, TPI credit status, max credit count, interrupt status/control/ack, microsecond time base, hidden-port status, IO enable, six performance counters, counter index/data, and spare state.
- Azalia definitions at lines 53327-53428 cover F2 codec ACP index/data and F0 endpoint 0-5 ACP packet fields plus endpoint fine-grain clock-gating repeat disable for endpoints 0-4. Endpoint 5's clock-gating field is not visible before the chunk ends.

## Control Flow

There is no direct runtime control flow in this header slice. Runtime display code indirectly uses these constants when constructing read-modify-write operations for DCN 3.5.1 registers.

The typical consuming flow is:

1. DCN 3.5.1 display code includes this `*_sh_mask.h` file and the matching `*_offset.h` file.
2. Register list macros or table initializers paste symbolic register and field names into offset, shift, and mask macro names.
3. MMIO helpers read a register, clear `*_MASK`, shift a field value by `*__SHIFT`, and write the updated value back.
4. Hardware state changes in the display pipeline, output encoders, audio metadata path, DPIA fabric, or power/clock domains according to the programmed fields.

The visible macro groups imply several control paths in consumers: enabling/stopping OTG timing, collecting CRC windows, programming DP MST encryption/SAT state and symbol counters, gating DIG/DIO/DPIA clocks, routing stream/DPIA sources, configuring HDMI FRL/TB packet generation, acknowledging DPIA interrupts, and programming Azalia ACP packet metadata.

## State And Data Effects

- This chunk has no mutable software state. Its definitions are compile-time constants.
- Consumers can use these constants to mutate hardware MMIO state for display timing, output-link configuration, packet scheduling, clock gating, memory power state, interrupt acknowledgement, reset control, GPIO drive behavior, and performance counters.
- Several fields are status/readback fields rather than write controls, including OTG CRC readback windows, OTG/DLPC/DRR counters, DP/DIG/DIO/DPIA clock-on/status bits, DP encryption status/cipher error, HDMI FIFO/CRC/meter status, DSCC interrupt occurrence, and DPIA TPI/interrupt/local status.
- Many blocks are instance replicated. Correct state targeting depends on matching instance prefixes, such as `OTG0`-`OTG3`, `DP0`-`DP4`, `DIG0`-`DIG4`, `DSCC0`-`DSCC3`, `DSC_TOP0`-`DSC_TOP3`, `DP_SYM32_ENC0`-`DP_SYM32_ENC3`, and `DPIA_PORT0`-`DPIA_PORT3`.
- Some fields affect power and reset sequencing directly: MPCC MCM memory power, OPP/DIO/DIG/DSC/endpoint clock-gating repeat-disable fields, HDMI FRL/TB memory power, DCIO soft reset, per-port DPIA reset control, and DLPC trigger clear/status bits.

## Dependencies

- This file depends on consumers including it as part of the generated AMD ASIC register set. It is not useful alone without matching register offsets from `dcn_3_5_1_offset.h`.
- Register access depends on AMD display MMIO helpers and register-field macros that combine `mm<REGISTER>` offsets with `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` constants.
- Hardware semantics depend on DCN 3.5.1 display blocks: MPC/MPCC MCM, OPP, OTG/OPTC, DP/DIG/AFMT, DIO/DCIO/GPIO/PWRSEQ, DSC/DSCC, HDMI FRL/TB, DP 128b/132b DPHY/SYM32, DLPC, DPIA MU, and Azalia.
- Cross-file consumers are expected in AMD display DC resource, link encoder, stream encoder, timing generator, DSC, GPIO, audio, and DPIA support code. This chunk does not show those call sites.
- The exact numeric values should be treated as generated ASIC contract data, likely from AMD's internal register database, not hand-authored logic.

## Risks And Invariants

- The primary invariant is exact bitfield fidelity. Changing a shift or mask can silently write the wrong hardware bits even while the code still compiles.
- Shift/mask pairs must stay paired by exact generated macro name. Token-pasting consumers are sensitive to spelling, instance number, field suffix, and the double-underscore convention.
- The chunk starts inside `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, so a local shift/mask balance check will see four masks without their corresponding shifts.
- The chunk ends after `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` masks. The adjacent `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS` pair, if present, is outside this range.
- Repeated blocks have intentionally identical field layouts across instances. Bulk editing can accidentally copy one instance prefix or field set into another, producing valid C with wrong hardware targeting.
- Some fields are write-one-clear, trigger, reset, power, or interrupt acknowledgement controls. Consumers must not treat all fields as ordinary retained configuration bits.
- Several status fields share the same masks as control mirrors. Generated status/control naming must remain intact so consumers can distinguish readback from programming paths.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` must retain their unsigned-style literal form used throughout the generated header.

## Unresolved Cross-Chunk References

- The shifts for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29` fields are before line 51076.
- Register groups before this chunk define earlier MPCC MCM LUT regions and likely other DCN 3.5.1 bitfields that complete the surrounding generated header.
- Register groups after line 53428 likely continue Azalia endpoint 5 and later endpoint/audio/display definitions, plus the eventual include-guard close.
- The matching offset header is needed to resolve absolute MMIO register addresses; this chunk only supplies field positions.
- The driver code that sequences these fields is outside the chunk, so ordering requirements for resets, power transitions, packet programming, interrupt acknowledgement, and status polling cannot be proven from this slice alone.
- Hardware reset values, access types, and side effects are not encoded in these macros and must come from the register specification or consuming code.


### chunk_93061111f0f9_0025 lines 53429-53464

# Chunk Research: chunk_93061111f0f9_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 53429-53464

## Scope

This chunk is the final block of the DCN 3.5.1 generated shift/mask header. It defines C preprocessor constants for Azalia function 0 endpoint 5, endpoint 6, and endpoint 7 register fields, then closes the include guard with `#endif`.

## APIs and Exposed Macros

The chunk exposes no functions, structs, or runtime APIs. Its interface is a set of `#define` constants used by register-access code to encode or decode bit fields.

Endpoint 5:

- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

Endpoint 6:

- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX__SHIFT` is `0x0`; mask `0x0000003FL`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__SUPPORTS_AI__SHIFT` is `0x6`; mask `0x00000040L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_PACKET_ENABLE__SHIFT` is `0x7`; mask `0x00000080L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT` is `0x8`; mask `0x00000300L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE0__SHIFT` is `0x10`; mask `0x00FF0000L`.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE1__SHIFT` is `0x18`; mask `0xFF000000L`.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

Endpoint 7:

- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX__SHIFT` is `0x0`; mask `0x0000003FL`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__SUPPORTS_AI__SHIFT` is `0x6`; mask `0x00000040L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_PACKET_ENABLE__SHIFT` is `0x7`; mask `0x00000080L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT` is `0x8`; mask `0x00000300L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE0__SHIFT` is `0x10`; mask `0x00FF0000L`.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE_DEPENDENT_BYTE1__SHIFT` is `0x18`; mask `0xFF000000L`.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` is `0x0`.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS_MASK` is `0x00000001L`.

## Control Flow

There is no executable control flow. The only preprocessor flow visible in this chunk is the final `#endif`, which closes the `_dcn_3_5_1_SH_MASK_HEADER` include guard opened at the top of the file. Consumers include this header and use the constants during compilation.

## State and Data Model

The constants describe bit positions and masks for memory-mapped hardware registers:

- `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` packs ACP metadata into a 32-bit register-like value. The fields cover a 6-bit ACP index, single-bit AI support and ACP packet enable flags, a 2-bit ACP type, and two 8-bit type-dependent payload bytes.
- `AZALIA_F0_ENDPOINT_FGCG_REP_DIS` exposes a single bit at bit 0, named `ENDPOINT_FGCG_REP_DIS`, for endpoints 5 through 7 in this range.

The chunk itself owns no mutable software state. Any state changes occur only in external register accessors that combine these masks with register offsets and hardware read/write helpers.

## Dependencies

Direct dependencies are implicit:

- This file depends on its include guard context and on consumers treating the `L`-suffixed hex literals as register masks.
- The corresponding register addresses are not in this file. For the same DCN 3.5.1 ASIC register set, endpoint 5-7 `AZALIA_F0_ENDPOINT_FGCG_REP_DIS` offsets are visible in `dcn_3_5_1_offset.h`.
- No DCN 3.5.1 offset macro for endpoint 5-7 `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` was visible in the quick local references for this exact ASIC header, though similarly named offsets exist in other DCN generations such as 4.2.0.

## Risks

- These are generated hardware definitions; changing any numeric mask or shift can silently corrupt register programming.
- Endpoint 6 and endpoint 7 duplicate the same field layout as earlier endpoints. Manual edits risk introducing endpoint-specific skew that would be hard to detect at compile time.
- The `ACP_TYPE_DEPENDENT_BYTE1` mask uses the top byte, `0xFF000000L`. Callers using signed 32-bit intermediates may need care when shifting or comparing values involving bit 31.
- The line range begins after endpoint 5 ACP data masks and includes only endpoint 5 `FGCG_REP_DIS`; endpoint 5 ACP field definitions are cross-chunk context and should not be inferred as complete from this chunk alone.

## Unresolved Cross-Chunk References

- Endpoint 5 `AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` shift/mask definitions begin before this chunk and are required to document endpoint 5 ACP data completely.
- Endpoint 0-4 definitions precede this chunk and likely establish the repeated endpoint layout pattern.
- Runtime users that call register access helpers are outside this header and must be inspected separately to determine when ACP data fields or `ENDPOINT_FGCG_REP_DIS` are read, written, or left unused.
- The matching address/base/index macros for each register live in offset/base/index headers outside this chunk; those files are needed to connect these masks to concrete MMIO addresses.

