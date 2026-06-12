# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2216b2d44593_0001: lines 1-3172
- chunk_a76dd55615d6_0002: lines 3173-5540
- chunk_a4dd3a66a681_0003: lines 5541-7889
- chunk_70e99dbd0d4d_0004: lines 7890-10359
- chunk_36981deac00e_0005: lines 10360-12781
- chunk_3e9ebe4c51bb_0006: lines 12782-15099
- chunk_aa37ad008426_0007: lines 15100-17736
- chunk_e4c5620b748a_0008: lines 17737-20265
- chunk_3d0719c13ff9_0009: lines 20266-22742
- chunk_c4dd23c24c89_0010: lines 22743-25263
- chunk_c4f10fa074c0_0011: lines 25264-27793
- chunk_8f7c6b96e009_0012: lines 27794-30320
- chunk_82fa33e637ce_0013: lines 30321-32785
- chunk_1f604f14ff88_0014: lines 32786-35338
- chunk_ff7cf55a64cf_0015: lines 35339-37806
- chunk_40fe6af70fd7_0016: lines 37807-40214
- chunk_ae2c890a6b19_0017: lines 40215-42634
- chunk_58a67541e1ef_0018: lines 42635-45035
- chunk_dcd456a217b9_0019: lines 45036-47453
- chunk_bf88bc5ee130_0020: lines 47454-49914
- chunk_2b4c71b8555d_0021: lines 49915-52384
- chunk_0398273afcfc_0022: lines 52385-54801
- chunk_936525dc795a_0023: lines 54802-57297
- chunk_96d963503f1a_0024: lines 57298-59790
- chunk_0251d120e083_0025: lines 59791-62251
- chunk_fd0fc9365287_0026: lines 62252-64715
- chunk_16797868146b_0027: lines 64716-67232
- chunk_84bffc49f8f5_0028: lines 67233-67286

## Synthesized Findings

### chunk_2216b2d44593_0001 lines 1-3172

# Chunk Research: chunk_2216b2d44593_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 1-3172

## Scope and Purpose

This chunk is the opening portion of a generated AMD DCN 4.2.0 register shift/mask header. It defines preprocessor constants for hardware register bitfields, grouped by generated `addressBlock` comments. There are no C functions, structs, variables, includes, or executable statements in this range.

The file starts with the MIT SPDX tag, AMD copyright, and include guard `_dcn_4_2_0_SH_MASK_HEADER`. The chunk then covers DC audio controller fields, performance/debug buses, display and link debug registers, AUX/HPD/HDMI/DP stream/link encoder debug registers, Azalia CRC/stream latency registers, and the beginning of Azalia endpoint 0 codec parameter/control fields. The requested range ends inside the `azf0endpoint0_endpointind` address block and inside the `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` mask list.

## APIs

The API surface is entirely macro-based. Each visible bitfield normally has two constants:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these constants with register read/write helpers from AMDGPU DC code to extract, test, clear, or place bitfields in MMIO/register values. This header itself does not provide packing helpers; callers or local register macros are responsible for applying masks and shifts consistently.

Major macro families visible in this chunk:

- `AZCONTROLLER0_*`: HDA/Azalia CORB/RIRB DMA pointers, controls, sizes, immediate command/response fields, DMA position buffer base fields, and wall clock alias.
- `PERFMON_DEBUG*`: DC perfmon debug ID, eight low/high clock perf counters, event selectors, start/stop controls, and counter-off bits.
- `MCIF_WB_*`, `DCHUBBUB_*`, `ODM[0-3]_*`, `RBBMIF_*`, `IHC_*`, `DMU_*`, and `DCPG_*`: mostly full-width debug bus/status fields.
- `DP[0-4]_*`, `DIG[0-4]_*`: repeated DisplayPort frontend/debug, DP reference-clock debug data, DIG backend clockgen, and DIG VPG debug fields for five link instances.
- `DIO_*`, `DIGA` through `DIGE` debug fields: DIO/RBBMIF, DME, and resync FIFO debug buses, plus `I2C_DEBUG_BUS` at bits 31:18.
- `APG_*`, `DCOH_TOP_*`, `DP_AUX[0-4]_*`, `HPD[0-4]_*`, `HPO_TOP_*`: debug IDs and per-block debug data.
- `HDMI_*`, `DP_STREAM_ENC[0-3]_*`, `DP_SYM32_ENC[0-3]_*`, `DP_LINK_ENC[0-3]_*`, `DP_DPHY_SYM32[0-3]_*`: stream/link/symbol-clock/debug-bus fields.
- `AZALIA_*`: sink information, input CRC result channels, output CRC result channels, per-stream FIFO/latency/debug registers, and the start of endpoint 0 codec/converter/pin register fields.

Most debug registers expose a single full-width field with `SHIFT 0x0` and `MASK 0xFFFFFFFFL`. Nontrivial fields in this chunk include pointer low bits and reset flags, base-address alignment masks, FIFO size fields, audio format fields, codec digital-converter bits, stream/channel IDs, stripe capability/control fields, and audio widget capability fields.

## Control Flow

There is no runtime control flow. The only compile-time flow in this chunk is the include guard:

- Lines 4-5 open `_dcn_4_2_0_SH_MASK_HEADER`.
- The closing `#endif` is outside this chunk because the source file continues well past line 3172.

The effective runtime behavior belongs to register access call sites that include this header, usually through DCN 4.2 register lists and field access macros. Those consumers choose a register, use the corresponding `_MASK`/`__SHIFT` constants, and perform MMIO reads/writes through AMDGPU/DC helper layers.

## State and Data Model

This chunk does not allocate or mutate software state. Its data model is a compile-time namespace for hardware register layouts:

- Register comments name the register being described.
- `addressBlock` comments group registers by generated hardware block, instance, and debug-indirect namespace.
- `__SHIFT` constants identify the least-significant bit of a field.
- `_MASK` constants identify the field width and position in the register value.
- Many blocks are repeated per hardware instance with only the instance number changing, such as `DP0` through `DP4`, `DIG0` through `DIG4`, `DP_AUX0` through `DP_AUX4`, `HPD0` through `HPD4`, stream encoders 0-3, link encoders 0-3, and Azalia streams 0-15.

The visible register field model is mixed:

- Full-width debug or CRC values use `MASK 0xFFFFFFFFL`.
- Narrow status/control fields use single-bit or small bit-range masks, for example CORB/RIRB enable/status bits, immediate command busy/result-valid bits, and latency counter reset.
- Address fields split aligned base addresses from unimplemented low bits, for example RIRB and DMA position lower base fields with address masks starting at bit 7.
- Azalia stream fields encode FIFO min/max sizes and latency support in one register, followed by full-width latency counters and stream debug data.
- Endpoint 0 codec fields encode HDA-style audio widget capabilities, converter format, channel/stream ID, digital converter flags, supported stream formats, supported rates/sizes, stripe control, ramp rate, and pin widget capability fields.

## Dependencies

Direct dependencies inside this chunk are limited to the C preprocessor. The header does not include other files and does not reference C types, functions, or variables.

Practical dependencies are external:

- Register address definitions for the same DCN 4.2.0 ASIC generation, likely in companion generated `*_offset.h` or register list headers.
- AMDGPU/DC register access macros that combine register offsets with these field masks and shifts.
- Hardware documentation or generated register databases that define the authoritative bit layout.
- Downstream DCN 4.2 display, audio, AUX, HPD, HDMI, DP, and debug code that uses these symbolic field names instead of hard-coded masks.

The naming scheme assumes consumers use matching DCN 4.2.0 register names. A mask from this header is not self-validating and can be compiled against an unrelated register if a call site supplies the wrong symbol.

## Risks and Edge Cases

- This is generated hardware ABI data. A changed mask or shift can silently alter MMIO programming and may cause display/audio failures, link training problems, invalid debug output, or hardware hangs rather than compile-time errors.
- Most macros are plain integer constants with an `L` suffix. Correct signedness and width depend on the expression context in consumers; values such as `0xFFFFFFFFL` and `0xF0000000L` should normally be used in unsigned 32-bit register operations.
- The large number of repeated blocks creates copy/paste-style risk in manual inspection. `DP0` through `DP4`, `DIG0` through `DIG4`, AUX/HPD instances, stream encoders, link encoders, DPHY blocks, and Azalia streams differ mainly by prefix, so using a field for the wrong instance can compile cleanly.
- Debug bus fields are mostly opaque full-width values. This header names their storage bits but not their semantic encodings; interpreting debug data requires separate block-specific documentation or driver knowledge.
- Fields that expose control bits, such as CORB/RIRB DMA enable/reset, immediate command status, FIFO size, converter format, digital-converter flags, and latency counter reset, are not protected by any helper API here. Consumers must preserve reserved bits and obey hardware sequencing rules elsewhere.
- The chunk boundary is in the middle of an address block and a field definition group, so endpoint 0 pin widget capability analysis is incomplete in this report.

## Unresolved Cross-Chunk References

- The include guard closes after this chunk; lines 1-3172 are not a standalone complete header.
- `azf0endpoint0_endpointind` begins at line 3069 and continues after line 3172. This chunk ends after `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES__INPUT_AMPLIFIER_PRESENT_MASK`; the remaining pin widget capability masks and subsequent endpoint 0 fields are outside this range.
- Address blocks after this chunk include the rest of endpoint 0, endpoints 1-7, input endpoints 0-7, DSC/DPIA and many later DCN blocks. Those later chunks are needed to understand the complete generated register namespace.
- Register address constants are not present in this `*_sh_mask.h` chunk. Mapping these masks to actual MMIO offsets requires companion generated headers.
- Runtime usage, register programming order, and any field validation live in AMDGPU/DC consumer source files and are not visible in this chunk.


### chunk_a76dd55615d6_0002 lines 3173-5540

# Chunk Research: chunk_a76dd55615d6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 3173-5540

## Overview

This chunk is a generated AMD DCN 4.2.0 register shift/mask header region for Azalia F0 endpoint registers. It contains only preprocessor constants and address-block comments; there are no functions, declarations with storage, inline helpers, conditionals, or executable statements.

The visible range starts in the middle of `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES` masks, continues through the remainder of endpoint 0, contains full macro blocks for endpoints 1, 2, and 3, and ends in the middle of endpoint 4 `AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE` before that register's masks appear on the following lines.

Across the requested lines there are 2,055 `#define` entries. The constants follow the generated AMD register naming convention:

- `...__FIELD__SHIFT` gives the bit offset of a field.
- `...__FIELD_MASK` gives the unshifted bit mask for that field.
- Comment lines identify the logical register group, and `// addressBlock: azf0endpointN_endpointind` marks endpoint-indirect address blocks.

## APIs and Interfaces

The exported interface is the set of C preprocessor macros for register-field extraction and composition. Consumers include DCN 4.2 display code that includes `dcn/dcn_4_2_0_offset.h` together with this file, such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`

The matching address constants live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, where the same endpoint registers are exposed as `ixAZF0ENDPOINTN_...` offsets. This chunk supplies field layout only; it does not supply register addresses or base indices.

Major macro families visible in this chunk include:

- Endpoint 0 pin-side tail: pin parameter capabilities, unsolicited response, pin sense, widget control, channel/speaker allocation, ACP data, audio descriptors 0-13, multichannel enable/mode, sink info, hot-plug control, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change status, remote keepalive, audio enable/disable/format interrupt status, and endpoint fine-grain clock-gating repeat disable.
- Endpoints 1-3 full blocks: converter debug/capability/format/channel-stream/digital-converter/rate/stripe/ramp macros followed by the same pin-side macro families listed above.
- Endpoint 4 prefix: converter macros, pin widget/capability macros, basic pin controls, ACP data, audio descriptors 0-13, and the shift half of multichannel-pair enable.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual:

- Endpoint 0 continues from previous lines and completes before endpoint 1 begins.
- `// addressBlock: azf0endpoint1_endpointind`, `azf0endpoint2_endpointind`, `azf0endpoint3_endpointind`, and `azf0endpoint4_endpointind` introduce repeated endpoint-specific macro sets.
- Within each register group, all `__SHIFT` macros precede the corresponding `_MASK` macros.
- Endpoint 4 is incomplete at line 5540; its `MULTICHANNEL_ENABLE` masks and later pin-control groups continue after this chunk.

Runtime sequencing is determined by consumer code that reads or writes DCN/Azalia registers through the DRM AMD display register helper infrastructure. This header only makes the bit positions available to that code.

## State and Data Model

The chunk describes hardware register state for HDMI/DP audio over Azalia HDA-style endpoint widgets. It does not allocate kernel state itself.

Important state modeled by the macros:

- Converter stream format: number of channels, bits per sample, sample-base divisor/multiple/rate, and stream type.
- Converter stream routing: channel ID and stream ID.
- Digital converter control: `DIGEN`, validity/config/pre-emphasis/copyright/non-audio/professional/channel-status fields, and keepalive.
- Pin widget capabilities: digital, connection-list, unsolicited-response, processing, stripe, power-control, LR-swap, audio-channel capability, delay, and widget type fields.
- Pin capabilities: impedance sense, trigger requirement, jack detect, headphone drive, input/output capable, balanced I/O, HDMI, VREF, EAPD, and DP fields.
- Pin controls and responses: unsolicited response tag/enable/force, pin sense, out enable, speaker/channel allocation, HDMI/DP connection flags, extra connection info, LFE level, level shift, down-mix inhibit, lip-sync, HBR capability/enable, configuration default, hot-plug/audio-enabled status, coding type, and format-change acknowledgements.
- Audio data descriptors: descriptor slots 0-13 carry max channels, supported frequencies, descriptor byte 2, and in descriptor 0 an additional stereo-supported-frequencies byte.
- Multichannel controls: pair-mode `01/23/45/67` enable, mute, and channel-id fields plus single-channel `1/3/5/7` fields in the `ENABLE2` register for endpoints 0-3.
- Sink metadata: manufacturer/product IDs, sink-description length, two port ID words, and description bytes.
- IEC 60958 channel-status overrides: mode, source number, clock accuracy, word length, sampling frequency, original sampling frequency, coefficients, MPEG surround, CGMS-A, and per-channel numbers.
- LPIB and timer snapshots: lock, wrap count, LPIB value, and LPIB timer snapshot fields.
- Audio interrupt/status fields: audio enable status plus enabled/disabled/format-changed flag, mask, and type fields.

The numeric masks are mostly 32-bit values with an `L` suffix. Some masks consume high bits, for example `0x80000000L`, `0xF0000000L`, and `0xFFFFFFFFL`, so consumers must treat them as bit patterns rather than signed numeric magnitudes.

## Dependencies

This header depends on the broader generated ASIC register-header contract:

- `dcn_4_2_0_offset.h` supplies corresponding endpoint register offsets. Without it, these masks identify fields but not where the hardware registers are located.
- AMD display register helper macros, such as the local `REG_STRUCT`, `SR`, `SRI`, `REG_SET`, `REG_UPDATE`, or related patterns in display code, normally combine offset constants with these masks and shifts.
- The surrounding header guard and SPDX/copyright header are outside this chunk at the top of the file.
- Semantic names such as `AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_TYPE` and related enum values appear in other generated enum headers such as `navi10_enum.h` and `soc21_enum.h`; this chunk only provides raw bit positions.
- Hardware behavior is defined by the DCN 4.2/Azalia register specification, not by logic in this header.

## Risks and Edge Cases

- This file appears generated. Manual edits risk diverging from the authoritative register database and from matching offset/enum headers.
- The chunk boundaries split register definitions: endpoint 0's `AUDIO_WIDGET_CAPABILITIES` shifts are above line 3173, and endpoint 4's `MULTICHANNEL_ENABLE` masks are below line 5540. Any per-register analysis must merge adjacent chunks for complete field sets.
- Repeated endpoint blocks look mechanically identical but must not be collapsed by hand in this header because each endpoint macro name is part of the public preprocessor interface used by generated register lists and display code.
- High-bit masks with an `L` suffix can be signed on 32-bit long ABIs. Existing kernel register helper code usually treats masks as unsigned bitfields, but ad hoc arithmetic or comparisons could be error-prone.
- Field names ending in `_MASK` also appear as field names, producing macro names such as `AUDIO_ENABLED_MASK_MASK`. This is intentional generated naming, but it is easy to misread when searching or scripting.
- The masks and shifts encode hardware ABI. A one-bit error can silently misprogram audio routing, advertised audio capabilities, sink metadata, HBR support, unsolicited responses, or interrupt acknowledgement behavior.
- Because there is no executable code, compile coverage only proves macro syntax and referenced names; it does not validate that field values match silicon documentation.

## Unresolved Cross-Chunk References

- Lines before 3173 contain the beginning of endpoint 0 and the missing shifts for `AZF0ENDPOINT0_AZALIA_F0_CODEC_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`.
- Lines after 5540 contain the endpoint 4 `MULTICHANNEL_ENABLE` masks and the rest of endpoint 4, likely followed by endpoints 5-7 based on the matching offsets in `dcn_4_2_0_offset.h`.
- Full address mapping requires the corresponding `dcn_4_2_0_offset.h` chunk for `ixAZF0ENDPOINTN_...` values and base-index definitions.
- Full use sites are outside this chunk in DCN 4.2 resource, IRQ, GPIO, clock-manager, and DMUB code that include this mask header.
- The generation source for this header is not visible here, so any suspected mismatch must be resolved against the ASIC register generation inputs or official hardware register database.


### chunk_a4dd3a66a681_0003 lines 5541-7889

# Chunk Research: chunk_a4dd3a66a681_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 5541-7889

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for HDA/Azalia display audio endpoint registers. It contains C preprocessor constants only: `*_SHIFT` constants for bit positions and `*_MASK` constants for extracting or updating fields within MMIO register values.

The range starts inside the `AZF0ENDPOINT4` output endpoint's pin-control block, covers complete output endpoint blocks `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`, covers complete input endpoint block `AZF0INPUTENDPOINT0`, and ends at the beginning of `AZF0INPUTENDPOINT1` after its channel-allocation field. It does not open or close the file-level include guard and is not a standalone compilable header fragment.

## APIs And Data Defined

- The public surface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible prefixes are `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, and `AZF0INPUTENDPOINT1`.
- The chunk contains 2,045 `#define` lines. By visible prefix, the split is 212 for `AZF0ENDPOINT4`, 472 each for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7`, 234 for `AZF0INPUTENDPOINT0`, and 183 for `AZF0INPUTENDPOINT1`.
- Output endpoint definitions cover converter debug, audio widget capabilities, converter format, channel/stream ID, digital converter status bits, supported stream formats and sample rates, stripe/ramp controls, pin capabilities, unsolicited response control, pin sense, widget control, channel speaker mapping, ACP data, audio descriptors 0-13, multichannel enable maps, lipsync, HBR, sink info, hotplug, configuration defaults, IEC 60958 channel-status override registers, association info, LPIB snapshots, coding type, format changed status, wireless display identification, remote keepalive, audio enable/status interrupts, and endpoint fine-grain clock-gating reporting disable.
- Input endpoint definitions cover the input converter equivalent of debug/capability/format/channel-stream/digital converter/stream format/sample-rate fields plus input pin capability, input pin sense, input widget enable, multichannel input maps, HBR, channel allocation, hotplug, unsolicited response force, configuration defaults, LPIB snapshots, input activity/status control, and input infoframe fields.
- Numeric masks are mostly 32-bit register masks with `L` suffixes. Common full-register fields use `0xFFFFFFFFL`; single-bit flags use masks such as `0x00000001L`, `0x00000010L`, or `0x80000000L`; packed multichannel fields use nibble-aligned masks such as `0x000000F0L`, `0x00F00000L`, and `0xF0000000L`.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time metadata for register read, write, and update helpers elsewhere in the AMD display driver.

The consuming flow is indirect:

1. DCN 4.2.0 display or audio code includes this `dcn_4_2_0_sh_mask.h` header together with the matching offset/base-address headers.
2. Register-table macros paste register and field names into `*_SHIFT` and `*_MASK` names.
3. MMIO helper code reads a register value, clears bits with the field mask, shifts a value by the field shift, and writes the updated value back.
4. Hardware state changes occur only in the consuming register-access code, not in this header.

## State And Data Effects

- This chunk declares immutable preprocessor constants and has no storage, functions, side effects, or mutable state.
- Consumers can use these fields to affect Azalia endpoint state: audio converter enable/status, stream/channel assignment, sample format, IEC 60958 channel status overrides, pin presence and unsolicited responses, HBR and multichannel audio configuration, EDID/sink-description derived metadata, LPIB position snapshots, hotplug/audio-enabled status, and audio interrupt status/masks.
- The repeated endpoint blocks imply per-endpoint hardware state. A macro for endpoint 5 is not interchangeable with the same field name under endpoint 6 or 7, even when masks and shifts are numerically identical.
- Input endpoint fields differ from output endpoint fields in naming and exposed controls: input endpoints use `CODEC_INPUT_*`, `INPUT_PIN_*`, input activity/status, and infoframe fields, while output endpoints expose audio descriptor, sink info, speaker/channel, ACP data, and IEC 60958 override fields.

## Dependencies

- This header depends on C preprocessor inclusion and exact token names; no C types or functions are declared here.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, which supplies the corresponding register offsets and base-index metadata.
- It is part of the DCN 4.2.0 ASIC register contract under `drivers/gpu/drm/amd/include/asic_reg/dcn`; generated register-table code in AMD display uses these names via token pasting.
- Runtime use depends on AMDGPU/DC MMIO helpers and register-update macros that combine offset constants, mask constants, and shift constants.
- Field semantics are inherited from the HDA/Azalia and AMD DCN hardware register specifications; this chunk only encodes bit layout.

## Risks And Invariants

- The central invariant is exact generated bit layout. Any manual change to a shift or mask can make consumers read or write the wrong bits while still compiling.
- Endpoint instance prefixes are part of the API. Copying an `AZF0ENDPOINT5` macro into an endpoint 6 or 7 table would target the wrong symbolic register even if the field mask is identical.
- Shift/mask pairs must stay consistent. For example, a mask occupying bits 8-15 must match a shift of `0x8`; mismatches will corrupt packed fields.
- Many blocks are intentionally repetitive. Duplicate masks across endpoint instances are expected and should not be treated as dead code or accidental duplication.
- Several fields cover high bits, including `AUDIO_ENABLED`, `PRESENCE_DETECT`, and `INFOFRAME_VALID` at bit `0x1f`; consumers must use unsigned-width-safe operations when shifting and masking.
- Full-register masks such as `0xFFFFFFFFL` rely on consumer code handling the literal type correctly on the target compiler and architecture.
- The chunk begins and ends mid-address-block, so local completeness checks must account for cross-chunk continuation.

## Unresolved Cross-Chunk References

- Lines before 5541 contain the beginning of `AZF0ENDPOINT4`, including its converter, pin capability, audio descriptor, and the shift half of `AZF0ENDPOINT4_AZALIA_F0_CODEC_PIN_CONTROL_MULTICHANNEL_ENABLE`; this chunk starts at that register's mask definitions.
- Lines after 7889 continue `AZF0INPUTENDPOINT1` with hotplug-control masks and the rest of its input pin-control registers, then likely later input endpoint instances and the file closing guard.
- The matching offset definitions for these symbolic registers are outside this chunk in `dcn_4_2_0_offset.h`.
- The consuming DCN 4.2.0 audio/resource code that decides when to program these fields is outside this header.
- The generated source database or script that produced the masks and shifts is not visible here, so this chunk cannot independently verify whether the encoded bit positions match the hardware specification.


### chunk_70e99dbd0d4d_0004 lines 7890-10359

# Chunk Research: chunk_70e99dbd0d4d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 7890-10359

## Scope and Role

This chunk is a generated-style section of the DCN 4.2.0 shift/mask register header. It contains C preprocessor constants only: no functions, structs, enums, include directives, conditionals, or executable control flow.

The visible range has 2,002 `#define` entries. Each macro exposes either a bit-field shift (`__SHIFT`) or a bit-field mask (`_MASK`) for a hardware register field. These symbols are consumed by AMDGPU/DC display code together with matching register offset macros from sibling offset headers.

The chunk starts mid-register at line 7890 with `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION__CHANNEL_ALLOCATION_MASK`. The corresponding `CHANNEL_ALLOCATION__SHIFT` and the address-block context for input endpoint 1 are immediately before this range. The chunk ends mid-register at line 10359 inside `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`; the remaining fields for that stream descriptor continue after this range.

## Visible API Surface

The API surface is a large set of macro names whose naming convention encodes:

- hardware block or instance, such as `AZF0INPUTENDPOINT2`, `DPIA_PORT_AUX5`, or `AZSTREAM0_0`
- register name, such as `AZALIA_F0_CODEC_INPUT_CONVERTER_CONTROL_DIGITAL_CONVERTER`
- field name, such as `DIGEN`, `SUPPORTED_FREQUENCIES`, or `STREAM_RUN`
- either a shift value or a bit mask

Major visible groups are:

- Tail of `AZF0INPUTENDPOINT1` input-pin control fields: hot-plug control, unsolicited response force, default configuration response, LPIB snapshot/timer, input status, and audio infoframe fields.
- Full repeated `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7` address blocks. Each endpoint defines input converter and input pin fields for audio widget capabilities, converter format, channel/stream IDs, digital converter status/control, supported stream formats and rates, pin capabilities, unsolicited responses, pin sense, widget control, multichannel enable maps, HBR response, channel allocation, hot-plug control, configuration defaults, LPIB snapshot state, input activity/status, and infoframe decoding.
- `dscc_dsccdebugind0`, `dscc_dscc_dispclk_debugind0`, `dsccif_dsccifdebugind`, and `dsc_top_dsc_topdebugind` debug blocks. These provide selector, enable, and data masks for DSCC, DSCC display-clock, DSCCIF, and DSC top debug buses.
- `dpia_port0` through `dpia_port5` debug blocks with debug ID and debug bus fields.
- `dpia_port_ml0` through `dpia_port_ml5` multi-lane debug blocks. Each has a test debug ID and seven debug-data registers.
- `dpia_port_aux0` through `dpia_port_aux5` AUX debug blocks. Each has a test debug ID and seven AUX test debug registers.
- `dpia_mu0_dpia_mu_debugind`, with a `DPIA_MU_DEBUG_ID` selector field.
- `azendpoint_descriptorind`, defining `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes max channels, supported frequencies, descriptor byte 2, and stereo-frequency support fields.
- HDA/Azalia decoder command blocks: `AZENDPOINT0`, `AZINPUTENDPOINT0`, and `AZROOT0` immediate command data/index fields.
- Start of output stream descriptor blocks: complete `AZSTREAM0_0` stream descriptor fields through link-position alias, and the first fields of `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The header provides symbolic constants that become immediate values during preprocessing and compilation.

Effective control flow occurs in consumers that combine these masks and shifts with MMIO register offsets. Typical call-site behavior would read a register, isolate fields with `_MASK`, shift field values with `__SHIFT`, and write modified values back through AMDGPU display register access helpers. Ordering-sensitive behavior, such as programming stream descriptors, forcing unsolicited responses, reading LPIB snapshots, or selecting a debug bus ID before sampling debug data, is not represented in this header.

## State and Data Model

This chunk describes hardware register bit layout, not software-owned mutable state.

Important state domains visible in the macros include:

- HDA/Azalia input endpoint audio state: converter format, number of channels, sample rate encoding, bits per sample, stream type, stream/channel IDs, digital converter flags, stream format capability masks, supported size/rate capability fields, pin capabilities, widget control, HBR enable/capability, channel allocation, hot-plug audio enable, unsolicited response payload/force, default configuration response fields, LPIB position snapshots, cyclic buffer wrap count, input activity, channel layout, and infoframe validity.
- Multichannel routing state for input endpoints 2-7: two enable registers per endpoint map multichannel slots 0-7 to enable, mute, and channel-ID fields.
- Debug selector/data state for DSCC, DSCC display clock, DSCCIF, DSC top, DPIA per-port debug buses, DPIA multi-lane debug buses, AUX debug buses, and the DPIA MU debug selector.
- Audio descriptor state for up to 14 descriptors: max channel count, supported frequency bitmap, descriptor byte 2, and stereo frequency bitmap.
- HDA immediate command interface state: 32-bit command data payloads and 17-bit command index payloads for endpoint, input endpoint, and root command paths.
- Output stream descriptor state for stream 0: run/reset bits, interrupt enables, stripe/priority/stream-number fields, completion/error/FIFO status flags, link position, cyclic buffer length, last valid index, FIFO size, audio stream format, buffer descriptor list lower/upper base address, and link-position alias.
- Partial output stream descriptor state for stream 1: the chunk includes only the first shift fields for reset, run, interrupt enables, stripe control, traffic priority, and stream number.

The masks encode field widths and positions, but they do not encode access permissions, reset values, write-one-to-clear behavior, read side effects, timing constraints, or legal value ranges beyond bit width.

## Dependencies

- This chunk depends only on the C preprocessor at the file level.
- It is semantically paired with DCN 4.2.0 register offset headers, especially matching `dcn_4_2_0_offset.h` symbols, because shifts/masks need register addresses to be useful.
- Runtime use depends on AMDGPU/DC register access helpers and generated register tables that map logical display/audio/DPIA objects to these hardware symbols.
- Hardware interpretation depends on the DCN 4.2.0 register specification and HDA/Azalia, DisplayPort/DPIA, DSC, and audio descriptor conventions.
- The repeated endpoint and port-instance blocks depend on caller-side instance selection. The header does not validate whether endpoint 2-7, port 0-5, AUX 0-5, or stream 0-1 is the intended physical block.

## Risks and Invariants

- Manual edits are high risk. A wrong mask or shift compiles cleanly but causes consumers to read, clear, or set the wrong hardware bits.
- Shift/mask pairs are the core invariant. For most visible fields, a `__SHIFT` macro and a matching `_MASK` macro appear together. The range boundaries intentionally break that invariant for the first line and the final `AZSTREAM1_0` register.
- The input endpoint blocks are nearly identical across endpoints 2-7. Copying a macro from the wrong endpoint would target the wrong audio input path while preserving a plausible field name and bit layout.
- Debug blocks often have selector/data coupling. Code must program the appropriate `*_DEBUG_ID` or test debug ID before interpreting `*_DEBUG_*` data fields; this relationship is implied by names but not enforced by the macros.
- Several fields represent status or latched hardware state, such as input activity, FIFO ready, FIFO/descriptor error, buffer completion interrupt status, LPIB snapshots, and pin sense. The header cannot distinguish read-only status from writeable control bits.
- Buffer descriptor list base-address fields include unimplemented lower bits and implemented address bits. Consumers must preserve alignment and avoid treating the full lower-base register as an arbitrary 32-bit address field.
- Audio format fields are compact encodings, not literal sample rates or channel counts. Consumers need the HDA format encoding rules when composing values from `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, and `SAMPLE_BASE_RATE`.

## Unresolved Cross-Chunk References

- The chunk begins after the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_CHANNEL_ALLOCATION__CHANNEL_ALLOCATION__SHIFT` macro and after earlier input endpoint 1 fields. Full endpoint 1 coverage is in the previous chunk.
- The repeated `AZF0INPUTENDPOINT2` through `AZF0INPUTENDPOINT7` masks likely mirror address and offset definitions in sibling offset chunks. This chunk alone cannot map these fields to MMIO addresses.
- `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` is cut off at line 10359. Its remaining shifts, masks, and subsequent stream 1 descriptor registers are in the next chunk.
- Runtime users that program these fields are outside this source range. The chunk does not reveal which driver paths configure input endpoints, DPIA debug selectors, audio descriptors, or output stream descriptors.
- Field access rules, reset values, and side-effect semantics require the hardware register specification or generated metadata not present in this chunk.


### chunk_36981deac00e_0005 lines 10360-12781

# Chunk Research: chunk_36981deac00e_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 10360-12781

## Scope

This chunk is a generated-style AMD DCN 4.2.0 register shift/mask header segment. It does not define executable code, functions, structs, or runtime control flow. Its API surface is a large set of C preprocessor constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these field constants with register address macros from sibling offset/header files to read, write, and modify hardware registers in the AMDGPU display and audio stack.

The chunk starts inside the `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` definition and ends inside `DC_PERFMON1_PERFCOUNTER_STATE`, so both boundaries depend on neighboring chunks for complete register definitions.

## Address Blocks and Register Families

### HDA Azalia stream descriptors

Visible blocks:

- `dce_dc_hda_azstream1_azdec` partial, from line 10360
- `dce_dc_hda_azstream2_azdec`
- `dce_dc_hda_azstream3_azdec`
- `dce_dc_hda_azstream4_azdec`
- `dce_dc_hda_azstream5_azdec`
- `dce_dc_hda_azstream6_azdec`
- `dce_dc_hda_azstream7_azdec`

Each stream block exposes the same output stream descriptor fields:

- `CONTROL_AND_STATUS`: stream reset/run bits, interrupt enables, FIFO/descriptor error enables and status, stream number, stripe control, traffic priority, and FIFO ready status.
- `LINK_POSITION_IN_CURRENT_BUFFER` and alias: full-width link position fields.
- `CYCLIC_BUFFER_LENGTH`: full 32-bit cyclic buffer size.
- `LAST_VALID_INDEX`: low 8-bit BDL last-valid-index field.
- `FIFO_SIZE`: low 16-bit FIFO size field.
- `FORMAT`: number of channels, bits per sample, sample divisor, sample multiple, and base rate.
- `BDL_POINTER_LOWER_BASE_ADDRESS`: lower base address split between unimplemented low 7 bits and implemented address bits `[31:7]`.
- `BDL_POINTER_UPPER_BASE_ADDRESS`: full 32-bit upper base address.

These constants are the hardware contract for configuring HD Audio output DMA streams attached to display audio.

### DCCG display clock generator

Block: `dce_dc_dccg_dccg_dispdec`.

This is the largest complete section in the chunk and covers display clock, PHY clock, DTO, gating, reset, VSYNC, and status registers. Major groups include:

- PHY PLL pixel clock resync controls for PHY A-E.
- DisplayPort DTO and stream clock controls, including `DP_DTO_DBUF_EN`, `DP_DTO{0..3}_PHASE`, and `DP_DTO{0..3}_MODULO`.
- DP reference clock, DISPCLK, SOCCLK, SYMCLK, DPPCLK, DSCCLK, DTBCLK, DPIA, HDMI stream/character clock, and CGTT block controls.
- DCCG gate disable registers `DCCG_GATE_DISABLE_CNTL` through `DCCG_GATE_DISABLE_CNTL6`.
- DCCG soft reset controls and clock enable controls for SYMCLK A-E.
- Pixel-rate controls for OTG0-OTG3 and PHYPLL pixel-rate controls.
- Time-base dividers for microsecond and millisecond timing.
- Audio DTO source and phase/module controls.
- VSYNC latch values for OTG0-OTG5 and VSYNC counter/interrupt controls.
- Miscellaneous status and control registers such as `DCE_VERSION`, `DCCG_CAC_STATUS`, `DCCG_CAC_STATUS2`, `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, and `DCCG_TEST_CLK_SEL`.

This section is purely declarative but it is high risk because these fields govern display timing, clock gating, clock-source selection, divider/modulo programming, and reset behavior.

### DFS display clock dentist

Block: `dce_dc_dccg_dccg_dfs_dispdec`.

The visible register is `DENTIST_DISPCLK_CNTL`, which defines fields for DISPCLK dentist/divider programming and related change/request state. This block is separate from the main DCCG block and likely pairs with a distinct base index/address range in the offset header.

### Azalia codec root and function nodes

Block: `azroot_f2codecind`.

Visible root/function parameter and control registers include:

- Root codec vendor/device ID, revision ID, and subordinate node count.
- Function power state and subsystem ID response words.
- Converter synchronization and reset controls.
- Function parameters for subordinate node count, group type, supported size/rates, stream formats, and power states.

These constants describe HDA codec verb/response fields used for display audio enumeration and codec function control.

### Azalia output endpoint codec node

Block: `azendpoint_f2codecind`.

This section covers output converter and pin widget registers:

- Converter format, channel/stream ID, digital converter controls, stripe control, and ramp rate.
- Converter capabilities for widget capabilities, supported size/rates, and stream formats.
- Pin controls for connection list, widget control, unsolicited response, pin sense, default configuration dwords, speaker allocation, channel allocation, downmix, ACP index/data, audio descriptor index/data, multichannel enable groups, lipsync, HBR, sink info, multichannel mode, output status, LPIB snapshot/readback, coding type, format-changed status, wireless display identification, and remote keepalive.
- Codec channel-status override registers `AZALIA_F2_PIN_CONTROL_CODEC_CS_OVERRIDE_0` through `_8`.
- Pin association and pin capability parameter registers.

This is metadata for HDMI/DP audio endpoint behavior and ELD/infoframe-style audio capabilities.

### Azalia input endpoint codec node

Block: `azinputendpoint_f2codecind`.

This mirrors part of the output endpoint surface for input-side converter and pin widgets:

- Input converter format, channel/stream ID, digital converter, and capability parameter fields.
- Input pin widget, unsolicited response, pin sense, default configuration, channel allocation, multichannel enable fields, HBR, LPIB snapshot/readback, input status, infoframe, channel-status low/high, and capability parameters.

The input endpoint section shares many field names with output endpoints but uses the `AZALIA_F2_CODEC_INPUT_*` prefix; callers must not mix these prefixes when composing register operations.

### DC performance monitor 0 and 1

Blocks:

- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`
- `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec` partial

`DC_PERFMON0` is complete in this chunk:

- `PERFCOUNTER_CNTL`: event select, counted-value select, increment mode, hardware control selection, run-enable mode, count-off behavior, restart, interrupt enable, off mask, active status, and counter control select.
- `PERFCOUNTER_CNTL2`: counted value type, hardware stop selectors, count-off select, and select field.
- `PERFCOUNTER_STATE`: state and state-select fields for counters 0-7.
- `PERFMON_CNTL` and `PERFMON_CNTL2`: perfmon state, report count, count-off interrupt enable/status/ack, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`: per-counter interrupt status/ack fields plus high counted-value bits.
- `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`: low/high value readout and read selector fields.

`DC_PERFMON1` begins in this chunk with `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, and most of `PERFCOUNTER_STATE`; the last two `PERFCOUNTER_STATE` masks and later `DC_PERFMON1` registers continue after line 12781.

## APIs and Dependencies

The only API exported by this chunk is macro-based register metadata. There are no callable APIs or type definitions.

Direct dependencies are implicit:

- Register address macros, usually named `mm<REGISTER>` and `<REGISTER>_BASE_IDX`, must come from the matching DCN 4.2.0 offset/header files.
- AMDGPU register access helpers use these masks and shifts to compose values. Typical usage patterns in AMD display code are field extraction, field insertion, and read-modify-write sequences.
- Hardware sequencing depends on the AMD display core and audio driver code choosing the right register block instance and using these constants with matching register addresses.

Because this is a generated hardware header, the masks and shifts are not self-validating. The correctness source is the ASIC register specification or the generator inputs that produced this file.

## Control Flow and State

There is no C control flow in this chunk. Runtime control flow appears only in downstream consumers that:

1. Select a register address for a stream, clock, codec, or perfmon block.
2. Use a `__SHIFT` constant to align a field value.
3. Use a `_MASK` constant to clear, set, or extract the field.
4. Write the resulting register value to hardware or interpret a hardware readback.

The state represented here is hardware register state:

- HDA stream run/reset, buffer descriptors, stream format, FIFO/error/interrupt state.
- Display clock generator state including gating, reset, DTO phase/modulo, pixel-rate selection, and VSYNC counters.
- Azalia codec/root/endpoint state and advertised audio capabilities.
- Performance counter configuration, status, interrupt state, and counter values.

## Risks

- The chunk starts mid-register. Lines 10353-10359, outside this chunk, define several `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` shifts that are required for a complete view of that register.
- The chunk ends mid-register. Lines 12782-12783, outside this chunk, complete the `DC_PERFMON1_PERFCOUNTER_STATE` masks; later `DC_PERFMON1` perfmon control/value registers also continue after this range.
- Many fields are repeated across stream instances and endpoint variants. Copying one prefix into another register operation would compile but target the wrong hardware field contract.
- Address and mask headers must match the same ASIC generation. Pairing this DCN 4.2.0 mask header with older DCE/DCN offset definitions can silently produce invalid register programming.
- Several registers control clocks, resets, and gating. Incorrect field values can cause display timing failures, audio loss, stuck clocks, or hardware hangs.
- Interrupt status/ack fields for HDA stream and perfmon registers require correct write semantics from downstream code; the header names do not encode whether a status bit is write-one-to-clear or read-only.
- Full-width masks such as `0xFFFFFFFFL` rely on consumers using unsigned-width-safe operations. Signed `long` width differences are usually tolerated in kernel macros but remain a portability concern outside the kernel context.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the start of `dce_dc_hda_azstream1_azdec`, including the address-block comment and first `CONTROL_AND_STATUS` shift fields.
- Earlier chunks likely contain `AZSTREAM0_0` and the full pattern used by `AZSTREAM1_0` through `AZSTREAM7_0`.
- The following chunk is needed for the completion of `DC_PERFMON1_PERFCOUNTER_STATE` and the remaining `DC_PERFMON1_PERFMON_*` registers.
- Offset/address definitions for all registers are outside this `_sh_mask.h` chunk and must be correlated before tracing actual register accesses.
- Downstream consumers in AMD display/audio code are outside this chunk; this report cannot confirm which of these fields are actively used versus generated but unused.


### chunk_3e9ebe4c51bb_0006 lines 12782-15099

# Chunk Research: chunk_3e9ebe4c51bb_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 12782-15099

## Scope and Role

This chunk is a middle slice of the generated AMD DCN 4.2.0 shift/mask register-field header. It contains no C functions, structs, enums, or runtime branches. Its exported API is a set of preprocessor constants used by AMD display driver code to encode and decode MMIO register fields for DCN 4.2.0 display, DMU, power-gating, performance-counter, timer, and interrupt blocks.

Within the requested range there are 2,191 visible `#define` entries: 1,102 `__SHIFT` constants and 1,089 `_MASK` constants. The imbalance is expected for this chunk boundary: the range starts with two trailing masks from `DC_PERFMON1_PERFCOUNTER_STATE` and ends after shift definitions for the start of `DIG_INTERRUPT_DEST`, before that register's masks appear in the next chunk.

## APIs and Macro Families

The visible API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: already-positioned bit mask for the same field.

Major macro groups visible in this chunk:

- Lines 12782-12852: tail of `DC_PERFMON1_PERFCOUNTER_STATE`, plus `DC_PERFMON1_PERFMON_CNTL`, `DC_PERFMON1_PERFMON_CNTL2`, `DC_PERFMON1_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON1_PERFMON_CVALUE_LOW`, `DC_PERFMON1_PERFMON_HI`, and `DC_PERFMON1_PERFMON_LOW`.
- Lines 12854-13153, address block `dce_dc_dmu_dc_pg_dispdec`: display power-gating domain fields for domains 0-3, 16-19, and 22-26; `DCPG_INTERRUPT_STATUS*`; `DCPG_INTERRUPT_CONTROL_*`; `DC_IP_REQUEST_CNTL`; and `LONO_MEM_PWR_REQ_CNTL`.
- Lines 13155-13291, address block `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: complete `DC_PERFMON2_*` performance-counter control, state, interrupt, counter-value, high, and low field definitions.
- Lines 13293-13389, address block `dce_dc_dmu_dmu_misc_dispdec`: DMU miscellaneous fields including pipe disable, DMU clock control, DMCUB/SMU interrupt control, zero-skip control/status, deep-sleep force allowance, display/SOC clock CGTT block controls, and ZPR clock ungate delay.
- Lines 13391-15099, address block `dce_dc_dmu_ihc_dispdec`: GPU timer start-position/read selectors, a long `DISP_INTERRUPT_STATUS` continuation chain through `DISP_INTERRUPT_STATUS_CONTINUE25`, and interrupt destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DCHUB perf counters, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, and the beginning of DIG.

The `DISP_INTERRUPT_STATUS*` family is the largest group. It maps display interrupt summary bits across many continuation registers: OTG/OPTC underflow and timing events, DIG/AUX/HPD events, writeback and DCHUB events, DPP and MPC perf-counter events, DCPG power events, DSC perf/core-error events, DMCUB mailbox/timer/fault events, DPIA, HPO perfmon, and MMHUBBUB warmup.

The interrupt destination families mirror many of those status sources and define where the interrupt handler controller routes events. Examples include `DMU_INTERRUPT_DEST*` for DMCUB timer/mailbox/fault events, `DCPG_INTERRUPT_DEST*` for power-domain up/down events, and `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST` for per-timing-generator events such as DRR timing, vupdate, snapshot, force-count, trigger, vertical, vstartup, vready, vsync nominal, and vupdate-no-lock.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by consumers that combine these macros with matching register offsets and hardware access helpers.

The visible field layout does imply hardware traversal patterns:

- `DISP_INTERRUPT_STATUS` and many `DISP_INTERRUPT_STATUS_CONTINUE*` registers contain a high-bit continuation field, so interrupt-summary readers must follow the continuation chain when the corresponding bit is set.
- `DCPG_INTERRUPT_CONTROL_*` fields pair interrupt mask bits with clear bits for each represented power domain, so control-flow in driver interrupt handlers likely masks, observes, and clears domain up/down events using these constants.
- `PERFMON*_CNTL`, `PERFCOUNTER_STATE`, and counter-value fields describe a configure, enable, sample, and interrupt-ack pattern for hardware performance counters.
- `*_INTERRUPT_DEST` fields are routing configuration data, not status. Driver code must program them consistently with the status registers and interrupt service tables.

## State and Data Semantics

This header has no mutable software state. It models hardware state by assigning stable bit positions and masks to fields in DCN 4.2.0 registers.

Important represented hardware state includes:

- Performance-monitor state: selected event, value source, increment mode, hardware control selectors, counter state selectors, counter-off interrupt enable/status/ack, high/low counter values, and read-select fields for `DC_PERFMON1` tail definitions and full `DC_PERFMON2` definitions.
- Display power-gating state: per-domain force-on and gate request bits, desired power state, PGFSM status, power-up/down interrupt occurrence, masks, and clear bits for domains 0-3, 16-19, and 22-26.
- DMU miscellaneous state: disabled DC pipe mask, DMU clock and reference clock controls, DMCUB-to-SMU and SMU interrupt controls, zero-skip controls/status, memory power request disable, CGTT block controls, and clock ungate delay.
- IHC/display interrupt state: status bits spanning display pipelines, OTGs, DIG links, AUX/HPD, writeback, DCHUB, DPP, MPC, DCPG, DSC, DMCUB, DPIA, HPO, and MMHUBBUB.
- Interrupt routing state: destination selectors for DCCG, DMU, DCPG, hub, writeback, DPP/MPC/perf counters, OPTC/OTG, and the start of DIG routing.
- GPU timer state: per-display start-position fields for vupdate, vstartup, vready, flip, vupdate-no-lock, and flip-away, plus timer read selection/readback.

Masks are already shifted constants with an `L` suffix. Callers should use them with the AMD display register helper convention rather than treating them as unshifted field widths.

## Dependencies and Integration Points

This chunk depends only on the C preprocessor, but it is not useful alone. It must be paired with the matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` and the AMD display register helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming scheme.

Repository consumers that include this exact mask header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

Those consumers supply the actual register access flow, IRQ tables, GPIO mappings, clock-manager programming, resource initialization, and DMUB register table construction. This chunk only supplies field metadata.

## Risks

- The file is generated-style hardware metadata. Manual edits can introduce silent MMIO corruption if a shift or mask is off by one bit.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` sequence is broad and sparse. Missing or mismatched continuation bits can make interrupt handlers miss downstream status registers.
- Interrupt status and interrupt destination registers have similar event names but different semantics. Using a destination mask as a status mask, or vice versa, would configure routing instead of acknowledging or testing an interrupt.
- Some field names preserve hardware naming quirks such as `OCCURED`. Search tools and generated tables must match the exact spelling.
- This chunk crosses address blocks and functional areas, so a partial merge or per-block regeneration could accidentally mix incompatible offset and mask versions.
- The header encodes bit layout only. It does not express access type, reset value, write-one-to-clear behavior, sticky status behavior, or sequencing constraints; those must come from hardware specs or higher-level driver code.

## Unresolved Cross-Chunk References

- The chunk starts after the `DC_PERFMON1_PERFCOUNTER_STATE` shift definitions. Lines before 12782 are needed to see the complete register family and verify all counter-state fields have matching shift/mask pairs.
- The chunk ends inside `DIG_INTERRUPT_DEST`. Lines after 15099 are needed for `DIGH_FAST_TRAINING_COMPLETE_INTERRUPT_DEST__SHIFT` and the corresponding masks for all DIG video-stream-disable and fast-training-complete destination fields.
- The full `DISP_INTERRUPT_STATUS` chain starts in this chunk but may be interpreted by IRQ code and field-list macros outside this slice; whole-file research should reconcile these fields with `irq_service_dcn42.c`.
- Field completeness should be checked against `dcn_4_2_0_offset.h` and the adjacent chunks because this chunk contains only masks/shifts, not register addresses or register-list membership.


### chunk_aa37ad008426_0007 lines 15100-17736

# Chunk Research: chunk_aa37ad008426_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 15100-17736

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice. It contains 2,101 preprocessor `#define` constants that describe bit positions and masks for display interrupt routing, DMCUB, MMHUBBUB/MCIF writeback, DC perfmon, Azalia/HDA audio, codec stream/endpoint indirection, and DCHUBBUB SDPIF/VM registers.

There are no callable C functions or runtime branches in this range. The practical API is the macro namespace consumed by AMD display register helper layers such as `REG_UPDATE`, `REG_SET`, `REG_GET`, `SF`, `DMUB_SF`, and `HUBBUB_SF`. Address offsets are intentionally not in this file; consumers pair these mask/shift macros with sibling DCN 4.2.0 offset headers.

The chunk starts in the middle of `DIG_INTERRUPT_DEST` and ends exactly at the final mask for `DCHUBBUB_SDPIF_MEM_PWR_CTRL`.

## APIs and Macro Families

### Interrupt destination fields

Lines 15100-15329 define the tail of display interrupt routing masks:

- `DIG_INTERRUPT_DEST` maps DIGA-DIGH video stream disable and fast training complete interrupt destination bits. The chunk only includes the last shift and all visible masks for this register.
- `I2C_DDC_HPD_INTERRUPT_DEST` covers software I2C done, DDC1-DDC6/VGA hardware done, and DDC read request destination fields. The VGA read-request field is spelled `INTERRPUT` in the generated macro names, so consumers must use the generated typo exactly.
- `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, `HPO_INTERRUPT_DEST`, and `DPP_INTERRUPT_DEST` expose one-bit routing fields for ALPM, DPCS TX/RX errors, HPD/HPD RX, Azalia endpoint events, AUX SW/LS done, DSC core/perfmon events, HPO ALPM wake/perfmon, and DPP histogram-ready events.

These fields feed interrupt service and mask table code rather than direct algorithms in this header.

### DMU RBBMIF security and timeout

Lines 15348-15479 cover `dce_dc_dmu_fgsec_dispdec` and `dce_dc_dmu_rbbmif_dispdec`:

- `DMCUB_RBBMIF_SEC_CNTL` defines DMCUB RBBMIF security level, trust level, and source/unit ID fields.
- `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG` describe timeout delay/hold, decoded timeout clients, timeout address/op/read-write/ack/mask bits, per-client timeout-disable bits for clients 0-39, and invalid-access/read-timeout/fifo status flags.

The RBBMIF macros are state inspection and fault-control definitions. Their correctness matters when diagnosing DMCUB bus hangs or masking individual timeout clients.

### DMCUB memory regions, interrupts, and mailboxes

Lines 15480-16230 are the largest DMCUB block:

- Region address programming macros define low/high offsets and top-address/enable fields for regions 0, 1, 2, 4, 5, 6, and 7. Region 3 is represented as code-window channels `CW0` through `CW7`, each with base, top/enable, offset, and high-offset fields. Region 3 also has `DMCUB_REGION3_TMR_AXI_SPACE`.
- `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, `DMCUB_INTERRUPT_STATUS`, and `DMCUB_INTERRUPT_TYPE` define timer, inbox/outbox, GPINT0-GPINT6, GPINT IH, undefined address fault, register inbox, register outbox, instruction fetch fault, data write fault, power-up trigger, and OTG resync interrupt bits.
- External interrupt and fault address registers include `DMCUB_EXT_INTERRUPT_STATUS`, `DMCUB_EXT_INTERRUPT_CTXID`, `DMCUB_EXT_INTERRUPT_ACK`, `DMCUB_INST_FETCH_FAULT_ADDR`, `DMCUB_DATA_WRITE_FAULT_ADDR`, and `DMCUB_UNDEFINED_ADDRESS_FAULT_ADDR`.
- `DMCUB_SEC_CNTL`, `DMCUB_MEM_CNTL`, `DMCUB_CNTL`, `DMCUB_CNTL2`, `DMCUB_MEM_PWR_CNTL`, `DMCUB_TIMER_CURRENT`, `DMCUB_PROC_ID`, and `DMCUB_IDLE_HYSTERESIS_CSR` expose security level/unit ID/reset/fault-clear controls, QoS, enable/reset/light-sleep/traceport controls, memory power state, timer state, processor ID, and idle hysteresis state.
- Ring/mailbox macros cover full-width base/size/read/write pointers for `DMCUB_INBOX0`, `DMCUB_INBOX1`, `DMCUB_OUTBOX0`, and `DMCUB_OUTBOX1`.
- Scratch and GPINT data registers are mostly full-width payload fields: `DMCUB_SCRATCH0` through `DMCUB_SCRATCH23`, `DMCUB_GPINT_DATAIN0` through `DMCUB_GPINT_DATAIN6`, and `DMCUB_GPINT_DATAOUT`.
- Register mailbox macros expose `HOST_INTERRUPT_CSR`, `DMCUB_REG_INBOX0_*`, `DMCUB_REG_OUTBOX0_*`, `DMCUB_REG_INBOX1_*`, `DMCUB_REG_INBOX2_*`, `DMCUB_REG_INBOX3_*`, and `DMCUB_REG_INBOX4_*` full-width data or ready/response fields.

These are consumed directly by DCN 4.2 DMUB code; for example `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c` includes this header and updates `DMCUB_INTERRUPT_ENABLE.DMCUB_GPINT_IH_INT_EN`.

### MCIF writeback and MMHUBBUB

Lines 16231-16652 define writeback and memory hub support:

- `MCIF_WB_BUFMGR_SW_CONTROL`, `MCIF_WB_BUFMGR_STATUS`, and `MCIF_WB_BUF_PITCH` cover writeback buffer manager enable, interrupt enable/ack/status, lock, address fence, current/next buffer, buffer tag, current line, and luma/chroma pitch fields.
- `MCIF_WB_BUF_1_STATUS` through `MCIF_WB_BUF_4_STATUS` and matching `STATUS2` registers repeat a four-buffer layout for active/locked/overflow/disable/mode/tag/next/line state plus new content, color depth, TMZ, per-plane overrun, and eye flag fields.
- Address and size registers define low/high Y/C addresses for buffers 1-4, luma/chroma sizes, and per-buffer width/height resolution.
- Control fields include arbitration/time-per-pixel, SCLK and NB P-state controls, debug index/data, VCE slice size, clock gating, self refresh, multi-level QoS, security level, VMID, min time-to-urgent, and TMZ.
- `dce_dc_mmhubbub_mmhubbub_dispdec` adds watermark, warmup, memory power, clock, reset, DMU error, client unit ID, warmup security, and warmup VMID fields.

These macros are used by writeback/MMHUBBUB register lists in code such as `display/dc/mmhubbub/dcn32/dcn32_mmhubbub.h`, and the DCN 4.2 resource stack includes the same generated DCN 4.2 mask header.

### DC perfmon blocks

Lines 16653-16790 define `DC_PERFMON3_*` for MMHUBBUB perfmon. Lines 16907-17044 define the parallel `DC_PERFMON4_*` block for Azalia/HDA perfmon.

Both blocks expose the same logical interface:

- `PERFCOUNTER_CNTL` selects events, counted value source, increment mode, run-enable mode, restart, interrupt enable/status, activity, and selected counter.
- `PERFCOUNTER_CNTL2` selects counted value type, hardware stop sources, count-off source, and control bank.
- `PERFCOUNTER_STATE` encodes state and selector bits for counters 0-7.
- `PERFMON_CNTL` and `PERFMON_CNTL2` drive perfmon state, report count, count-off behavior, interrupt type, clock enable, and run-enable start/stop selectors.
- `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW` expose counter interrupt status/ack bits and readable high/low counter values.

The repeated structure means consumer structs can map these registers mechanically, but the numeric instance suffix (`3` vs. `4`) is semantically tied to different hardware blocks.

### Azalia/HDA streams, controller, root, and endpoints

Lines 16791-17573 cover HDA/Azalia audio:

- `AZF0STREAM0` through `AZF0STREAM15` each provide an indirect stream index register with `AZALIA_STREAM_REG_INDEX` and `AZALIA_STREAM_REG_WRITE_EN`, plus a full-width stream data register.
- `AZ_CLOCK_CNTL`, `AZ_MEM_GLOBAL_PWR_REQ_CNTL`, and `AZ_STRAPS` describe audio clock gating/test clock/delay fields, global memory power request disable, audio port connectivity, and audio stream count straps.
- `AZALIA_CONTROLLER_CLOCK_GATING`, `AZALIA_AUDIO_DTO`, `AZALIA_AUDIO_DTO_CONTROL`, `AZALIA_SOCCLK_CONTROL`, `AZALIA_UNDERFLOW_FILLER_SAMPLE`, DMA control registers, RIRB/DP/CORB controls, global/output/input payload capabilities, stream arbitration, and CRC/control/result registers define the controller-level audio behavior.
- `AZALIA_MEM_PWR_CTRL` and `AZALIA_MEM_PWR_STATUS` define global Azalia memory power force/disable/mode/status plus input stream 0-5 memory power force/disable/state fields.
- `AZALIA_F0_CODEC_ROOT_*` macros expose codec root vendor/device/revision IDs, channel count, resync FIFO, group type, supported rates/bits, stream formats, power states, function power/reset/subsystem/converter sync, and audio port connectivity override fields.
- `AZF0ENDPOINT0` through `AZF0ENDPOINT7` provide indirect output endpoint index/data access, while `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7` provide indirect input endpoint index/data access.

The stream and endpoint macros are a classic index/data hardware API: software selects an internal HDA register number with the index field and reads or writes the data register. The masks here do not encode the meaning of the selected internal register; that interpretation lives outside this chunk.

### DCHUBBUB SDPIF and VM

Lines 17574-17736 define `dce_dc_dchubbubl_hubbub_sdpif_dispdec`:

- `DCHUBBUB_SDPIF_CFG0` exposes outstanding request, port/data/response status, request credit error and clear bits, flush/request credit enable, port control, `DF_CSTATE_DISALLOW`, and credit disconnect delay.
- `DCHUBBUB_SDPIF_CFG1` covers PRQ error detect/status/clear, force snoop, and max outstanding request fields.
- `DCHUBBUB_SDPIF_CFG2` covers dGPU address-present, host VM security level, and unit ID bitmask fields.
- `VM_REQUEST_PHYSICAL`, framebuffer base/top/offset, AGP bottom/top/base, local HBM start/end, and local HBM lock fields define VM aperture and physical-request controls.
- `DCHUBBUB_FORCE_IO_STATUS_0` and `_1` expose force-IO status, sticky/clear, pipe ID, request type, and split address fields.
- Per-pipe security/noalloc fields cover pipe 0-3 for base pipe security, noalloc, DM data, DCC metadata, cursor0, 3DLUT, and GPUVM accesses.
- `SDPIF_REQUEST_RATE_LIMIT` and `DCHUBBUB_SDPIF_MEM_PWR_CTRL` define request throttling and SDPIF memory power controls.

DCN hubbub code consumes these fields through generated register tables; for example `display/dc/hubbub/dcn42/dcn42_hubbub.c` updates `DCHUBBUB_SDPIF_CFG0.SDPIF_PORT_CONTROL`.

## Control Flow

There is no executable control flow in this chunk. The compile-time flow is:

1. The preprocessor exposes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
2. Display driver register-table macros collect these constants into per-block `shift` and `mask` structs.
3. Runtime helpers combine register offsets from offset headers with these masks/shifts to perform read-modify-write, set, get, interrupt mask, and status operations.

The main implicit ordering is by hardware address block: interrupt destination fields first, then DMU/DMCUB, writeback/MMHUBBUB, perfmon, Azalia/HDA, and SDPIF/VM.

## State and Data Mutations

This header mutates no runtime state. It defines compile-time constants that allow other code to mutate hardware state safely.

Important hardware state represented by the constants includes:

- Interrupt routing state for DIG, I2C/DDC, DIO, DCIO, HPD, AZ, AUX, DSC, HPO, and DPP events.
- DMCUB firmware-visible memory regions, secure levels, interrupts, timers, scratch registers, GPINT payloads, and mailbox rings.
- RBBMIF timeout masks/status, fault addresses, and invalid-access flags.
- Writeback buffer manager state, writeback buffer addresses/sizes/resolution, VMID/security/TMZ, warmup, watermark, memory power, and clock/reset state.
- Perfmon counter selection, run state, interrupt status/ack, and counter values.
- HDA stream/endpoint indirect register selection, Azalia controller DMA/CRC/clock/power state, codec root parameters, and port connectivity overrides.
- SDPIF credit/port/request status, VM aperture configuration, per-pipe security levels, noalloc flags, request rate limiting, and SDPIF memory power control.

## Dependencies

This chunk depends on the surrounding generated register ecosystem:

- Register address offsets and base indices from sibling DCN 4.2.0 offset headers, not from this mask header.
- Register access helper macros and structs in the display stack, including `REG_UPDATE`, `REG_SET`, `REG_GET`, `SF`, `DMUB_SF`, `HUBBUB_SF`, `SR`, and related per-block register lists.
- DCN 4.2 consumers that include `dcn/dcn_4_2_0_sh_mask.h`, including DMUB, IRQ, GPIO, clock manager, and resource code.
- Shared hardware semantics from AMD's generated register database. The header gives bit geometry only; it does not define legal field values, reset defaults, sequencing requirements, or side effects.
- Cross-generation code that reuses macro names and helper structures from older DCN/DCE files. Many names in this chunk match DCN 3.x and DCE-era blocks but may have DCN 4.2-specific additions such as `DF_CSTATE_DISALLOW` in `DCHUBBUB_SDPIF_CFG0`.

## Risks and Edge Cases

- The chunk starts mid-register at `DIG_INTERRUPT_DEST`, so any per-register audit must include the preceding chunk for the complete shift list and register comment.
- Generated spellings are API: `DC_I2C_DDCVGA_READ_REQUEST_INTERRPUT_DEST` contains a typo. Correcting it locally would break code expecting the generated name.
- Several registers use full-width `0xFFFFFFFFL` masks. Consumers must avoid shifting by 32 or assuming a narrower signed type when extracting these fields.
- Some masks use the high bit, such as `0x80000000L`. Code should keep values unsigned or use existing AMD helper macros to avoid signed-long surprises on unusual build assumptions.
- Repeated register families are easy to mis-index. Examples include DMCUB region windows, MCIF writeback buffers 1-4, perfmon3/perfmon4, Azalia streams 0-15, and endpoints/input endpoints 0-7.
- Indirect index/data registers (`AZF0STREAM*`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`) require sequencing outside this chunk. The masks alone do not protect against reading stale data or writing the wrong indirect index.
- Several fields are status/ack/clear style bits, including DMCUB interrupts, RBBMIF timeout ack, MCIF writeback interrupts, perfmon interrupt acks, Azalia CRC completion, and SDPIF error clears. Consumers must respect write-one-to-clear or hardware-specific semantics from the programming guide and existing driver code.
- Region and aperture fields split addresses across low/high registers or mask off alignment bits. Incorrect composition can silently truncate DMCUB or SDPIF/VM addresses.
- Per-pipe SDPIF security fields in this chunk cover pipe 0-3 only; other pipe coverage, if present for this ASIC, would be outside this range.
- This generated header is likely regenerated from hardware XML/database inputs. Manual edits would be fragile and could desynchronize masks from offsets and driver tables.

## Unresolved Cross-Chunk References

- The complete `DIG_INTERRUPT_DEST` register definition begins before line 15100, so its earlier shift fields are outside this chunk.
- The register address definitions for all macros in this range are outside this file or outside this chunk; this report sees only masks/shifts.
- Legal enumerated values for fields such as security levels, trust levels, interrupt destination values, perfmon event selectors, Azalia stream indices, memory power states, and SDPIF response statuses are not visible here.
- Hardware reset values, access permissions, volatile/clear-on-read behavior, and write-one-to-clear behavior are not encoded in the generated mask names.
- DMCUB firmware protocols for mailbox payloads, scratch register meanings, GPINT messages, and region assignments are implemented in DMUB firmware/driver code outside this header.
- MCIF writeback programming order, buffer ownership semantics, and interrupt handling are in DWB/MMHUBBUB implementation files outside this chunk.
- HDA/Azalia codec verbs and indirect endpoint/stream register maps are not visible in this chunk.
- SDPIF and VM aperture sequencing depends on hubbub/resource code and platform memory-management setup outside this chunk.
- The next source chunk likely continues after `DCHUBBUB_SDPIF_MEM_PWR_CTRL`; any following SDPIF, hubbub, or unrelated register families are not covered here.

## Research Notes

This is a generated hardware contract rather than hand-written control logic. The most important maintenance rule is to treat the macro names, shifts, and masks as a coupled ABI with the offset headers and AMD display helper structs. Any behavioral analysis of a specific register write must follow the consumer path from a DCN 4.2 source file through the generated register table into these mask/shift macros.


### chunk_e4c5620b748a_0008 lines 17737-20265

# Chunk Research: chunk_e4c5620b748a_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 17737-20265

## Scope

This chunk is a generated AMD DCN 4.2.0 register shift/mask header slice. It contains preprocessor definitions for hardware register bit fields, not executable code. Each visible API item follows the generated contract:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range defines 2,094 `#define` constants across DCHUBBUB return-path, DCHUBBUB core arbitration/status/VM, HUBP0, HUBPREQ0, HUBPRET0, CURSOR0, DC_PERFMON6, and the beginning of HUBP1. The chunk starts at `DCHUBBUB_SDPIF_MEM_PWR_STATUS`, whose companion control register is in the previous chunk, and ends inside `HUBP1_DCHUBP_MALL_SUB_VP`, before that register's remaining field and masks.

## Address Blocks And Register Groups

Visible address blocks:

- `dce_dc_dchubbubl_hubbub_ret_path_dispdec`: return-path memory power, CRC, DCC statistics, compression buffer, DET sizing, memory power modes/status, debug index/data.
- `dce_dc_dchubbubl_hubbub_dispdec`: DCHUBBUB arbitration, watermarks A-D, host VM control, watermark change control, MALL control, timeout control/status, global timer, surface check addresses, VTG controls, soft reset, clock controls, latency/performance measurement, FMON, debug index/data.
- `dce_dc_dchubbubl_dchubbub_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON5_*` counter/control/value masks.
- `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`: DCN VM context 0-15 page table controls, base/start/end addresses, default address, VM fault control/status/address.
- `dce_dc_dcbubp0_dispdec_hubp_dispdec`: HUBP0 surface format/tiling/viewport/request-size/control/clock/MALL/debug/measurement/status masks.
- `dce_dc_dcbubp0_dispdec_hubpreq_dispdec`: HUBPREQ0 surface pitch/address/meta-address/control/flip/TTU/VM/aperture/prefetch/timing/nominal/delivery/cursor/memory-power/status masks.
- `dce_dc_dcbubp0_dispdec_hubpret_dispdec`: HUBPRET0 control, memory power, read-line controls, interrupt fields, read-line value/status masks.
- `dce_dc_dcbubp0_dispdec_cursor0_dispdec`: CURSOR0 control, surface address, size/position/hot spot/stereo, cursor memory power, DMDATA, and HUBP 3DLUT masks.
- `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON6_*` counter/control/value masks.
- `dce_dc_dcbubp1_dispdec_hubp_dispdec`: beginning of HUBP1 surface, viewport, request-size, control, clock, VMPG, MALL config, and partial MALL sub-viewport fields.

## APIs And Data Contract

The exported API is the macro namespace consumed by AMD display register helper code. The `*_SHIFT` constants encode bit positions, and the `*_MASK` constants encode the corresponding bit masks, generally as `L`-suffixed integer literals. Downstream code can combine them with register addresses from companion offset headers and helper macros that set, clear, or extract bit fields.

Important visible register contracts include:

- DCHUBBUB memory/CRC/DCC/DET/COMPBUF contracts: memory power force/disable/status fields, CRC enable/source/pipe/surface/data-source selectors, CRC value fields, DCC stat control and counters, compression-buffer and DET sizing fields, and memory-power latency/status fields.
- DCHUBBUB arbitration contracts: outstanding request limits, saturation/QOS force fields, DRAM/C-state/P-state/deep-sleep control, HVM and USR retraining controls, repeated watermark sets A-D for urgency, self-refresh enter/exit including Z8 variants, UCLK/FCLK P-state changes, and fractional urgency bandwidth.
- DCHUBBUB status/debug contracts: surface checker address/in-use fields, VTG controls, soft reset, clock gating, DCFCLK delays, performance measurement, timeout detection/interrupt status, FMON filtering, and test-debug index/data.
- VM request interface contracts: 16 repeated VM context register groups with page-table depth/block-size and 64-bit page directory/start/end logical page-number fields, plus default address and fault reporting controls.
- HUBP0/HUBP1 contracts: surface format, address config, tiling config, primary/secondary viewport starts and dimensions for luma/chroma, request-size config, HUBP blank/reset/underflow/timeout/TTU controls, clock gating/status, VMPG, MALL, debug, measurement, and MALL status fields.
- HUBPREQ0 contracts: surface pitch/addressing, flip programming and interrupt fields, current/in-use addresses, expansion, TTU/QOS, DMDATA VM control, system aperture, L1 TLB, blank/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor timing, memory power, UCLK P-state forcing, and status registers.
- HUBPRET0 contracts: HUBP return control, memory power, read-line tracking, and interrupt enable/status/clear/mask fields.
- CURSOR0 contracts: cursor enable/mode/format, TMZ and pitch fields, surface address and geometry, stereo/destination offset, memory power, DMDATA address/control/QOS/status/software access, and 3DLUT control/address/DLG fields.
- DC_PERFMON5 and DC_PERFMON6 contracts: performance counter selection, state, run-window/trigger controls, current value, high/low capture registers, and interrupt/control bits.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants, and control flow is entirely in downstream C code that includes this header and uses these constants in register access paths.

The practical flow is:

1. A DCN 4.2 component includes `dcn/dcn_4_2_0_sh_mask.h`.
2. Register table code selects a hardware register address from a companion offset/header definition.
3. Helper macros or inline functions use the visible shift/mask constants to compose writes or decode reads.
4. Hardware state changes occur through MMIO register access outside this file.

## State And Semantics

The chunk defines immutable compile-time constants. It does not allocate storage and has no C variables, functions, structs, or local state.

The semantic state modeled by the constants is hardware state:

- Power state: DCHUBBUB SDPIF/return-path/COMPBUF/DET/METAFIFO/DCC-skid/HUBPREQ/HUBPRET/CURSOR memory power fields, sleep/wake/enter latency fields, clock gating, and soft-reset controls.
- Display fetch and timing state: HUBP viewport, tiling, request size, prefetch, vblank, flip, nominal timing, per-line delivery, cursor, VTG, and read-line fields.
- Memory-management state: VM contexts 0-15, page table base/start/end bounds, VM default address, VM fault control/status/address, aperture, DMDATA VM, and L1 TLB controls.
- Arbitration/QOS state: watermarks A-D, urgency bandwidth, self-refresh, Z8, P-state/F-state controls, host VM force controls, MALL selection/status, and timeout status.
- Debug/performance state: CRC/DCC stats, DCHUBBUB measurement, FMON, perfmon blocks, status registers, debug muxes, and test debug index/data.

Repeated groups are a major part of the semantics. For example, VM context 0-15 fields are structurally identical with only the context number changed, and DCHUBBUB watermark groups A-D repeat the same kinds of urgency/self-refresh/P-state fields for different watermark sets. HUBP1 begins mirroring the earlier HUBP0 register layout, but the visible chunk stops before the HUBP1 group is complete.

## Dependencies

This header depends only on the C preprocessor and its include guard. Its constants are meaningful when paired with:

- DCN 4.2 register address definitions from companion generated headers, especially the matching DCN 4.2 offset/address headers.
- AMD display register helper macros that apply `*_SHIFT` and `*_MASK` constants to MMIO values.
- DCN 4.2 display code that includes this file, including visible includes in `display/dmub/src/dmub_dcn42.c`, `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `display/dc/gpio/dcn42/*`, `display/dc/irq/dcn42/irq_service_dcn42.c`, and `display/dc/resource/dcn42/dcn42_resource.c`.
- Firmware/shared command structures for some cursor field names, such as `CURSOR0_0_CURSOR_CONTROL__*` fields mirrored in `display/dmub/inc/dmub_cmd.h`.

The source is generated hardware-description data. Correctness depends on the ASIC register specification matching the generated shifts and masks.

## Risks And Edge Cases

- The chunk starts with `DCHUBBUB_SDPIF_MEM_PWR_STATUS`; `DCHUBBUB_SDPIF_MEM_PWR_CTRL` and `SDPIF_REQUEST_RATE_LIMIT` are immediately before the requested range. A per-file merge must connect these as one logical SDPIF group.
- The chunk ends after `HUBP1_DCHUBP_MALL_SUB_VP__SUB_VP_START_LINE_S0__SHIFT`; the `S1` shift and all masks for this register are in the next chunk. Using only this chunk would leave the register contract incomplete.
- Many macros have nearly identical repeated names. Off-by-one copy/generation errors in context numbers, HUBP instance numbers, or watermark set letters would compile cleanly but target the wrong field.
- Several masks occupy high bits or full 32-bit widths, such as `0xFFFFFFFFL`, `0x80000000L`, and high-bit status/clear fields. Signedness assumptions in consumers can cause subtle issues if values are not handled as unsigned register values.
- Some control/status registers combine writable control bits, write-one-clear bits, interrupt enables, and read-only status bits in the same register. Incorrect helper usage can accidentally clear or preserve hardware state incorrectly.
- Power, reset, MALL, VM fault, and P-state/QOS fields affect global display behavior. A wrong mask can create display hangs, underflow, stale faults, memory-power sequencing problems, or incorrect low-power entry/exit.
- The generated name `DCHUBBUB_ARB_DISABL_EXIT_DEEPSLEEP_WHEN_PREFETCH_START_PENDING` appears misspelled as `DISABL`; downstream code must use the generated spelling exactly.
- HUBP0 and HUBP1 share field shapes, but this chunk only contains a complete HUBP0 block and an incomplete HUBP1 prefix. Consumers must not infer that all HUBP1 masks are visible here.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the DCHUBBUB SDPIF group, including `SDPIF_REQUEST_RATE_LIMIT` and `DCHUBBUB_SDPIF_MEM_PWR_CTRL`.
- The next chunk completes `HUBP1_DCHUBP_MALL_SUB_VP` and continues the rest of HUBP1, likely including HUBPREQ1, HUBPRET1, cursor/perfmon, and later repeated pipe instances.
- Register address definitions are outside this file or in earlier/later generated headers; this chunk only supplies shift/mask values.
- The helper macros that consume these constants, such as register field setters/getters, are outside the requested range.
- Hardware behavior for field values is not described in this header. The chunk exposes bit positions and masks, but value enumerations and sequencing rules must come from the ASIC specification or the DCN driver code that programs these registers.


### chunk_3d0719c13ff9_0009 lines 20266-22742

# Chunk Research: chunk_3d0719c13ff9_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 20266-22742

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for AMD display HUBP-related blocks. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include guards are defined in this range.

The chunk starts in the middle of `HUBP1_DCHUBP_MALL_SUB_VP`, continues through the remaining HUBP1 debug/MALL status fields, then covers full field definitions for the `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON7` address blocks. It then covers full `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` blocks, followed by the start of `HUBP3` and the beginning of `HUBPREQ3`. The chunk ends at the `//HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` comment before that register's field macros.

There are 2,122 visible `#define` lines. The main macro prefixes in this chunk are `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `DC_PERFMON7`, `HUBP2`, `HUBPREQ2`, `HUBPRET2`, `CURSOR0_2`, `DC_PERFMON8`, `HUBP3`, and the first `HUBPREQ3` address-field macros.

## APIs And Data Defined

The public API surface is the set of generated `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define bit positions and masks for register fields. They are consumed through token-pasting register access macros such as `HUBP_SF(...)`, `REG_UPDATE(...)`, `REG_GET(...)`, and table initializers in the DCN display code.

Major visible API groups:

- `HUBP1` tail fields: completes `DCHUBP_MALL_SUB_VP`, then defines debug DB/debug mux/perf measurement/MALL status fields. MALL status exposes request, response, in-use, prefetch, retrieve, cursor-local, CRQ/MRQ/DRQ busy/outstanding, and SubVP state bits.
- `HUBPREQ1` and `HUBPREQ2`: define surface pitch, VMID, primary/secondary luma and chroma surface addresses, primary/secondary meta addresses, DCC/TMZ surface control, flip control, flip interrupt state, in-use and earliest-in-use addresses, expansion mode, TTU/QoS controls, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor fetch settings, memory power control/status, UCLK pstate force, and request status registers.
- `HUBPRET1` and `HUBPRET2`: define return-path/control fields for DET buffer base, crossbar source selection, pack disable, memory power control/status, read-line controls, read-line values/status, and interrupt masks/status/clear bits.
- `CURSOR0_1` and `CURSOR0_2`: define cursor enable/mode/request mode/magnify/pitch/lines-per-chunk fields, cursor base address/size/position/hot spot/stereo/destination offset, cursor memory power state, DMDATA address/control/QoS/status/software data fields, and HUBP 3DLUT control/address/DLG parameter fields.
- `DC_PERFMON7` and `DC_PERFMON8`: define perf counter control, counter clear/send, counter event selection, counter state, perfmon enable/mode/state, sample delay, sticky status, test debug index/data, event-control selection, counter value high/low fields, and high/low output registers.
- `HUBP2` and `HUBP3`: define surface config/address/tiling/viewport fields, request-size configuration, HUBP control including underflow status/clear, clock control/gating status, VMPG config, MALL config/SubVP, debug muxes, measurement windows, and MALL status.
- `HUBPREQ3` beginning: defines pitch, VMID, primary/secondary surface address low/high and chroma variants through `HUBPREQ3_DCSURF_SECONDARY_SURFACE_ADDRESS_HIGH_C`.

## Control Flow

There is no direct runtime control flow. The chunk affects control flow indirectly by supplying compile-time field metadata used by hardware register access helpers.

Typical consuming flow:

1. DCN 4.2 code includes `dcn_4_2_0_offset.h` and this matching `dcn_4_2_0_sh_mask.h`.
2. Resource initialization in `dcn42_resource.c` expands register-list and mask/shift-list macros, including `HUBP_REG_LIST_DCN42_RI(id)` and `HUBP_MASK_SH_LIST_DCN42(...)`.
3. Token-pasting macros combine instance-specific register names, offsets from the offset header, and these mask/shift constants into register tables such as `hubp_regs`, `hubp_shift`, and `hubp_mask`.
4. HUBP implementation code then calls register helpers to program or read fields for surfaces, flips, VM, cursor, MALL/SubVP, return-path, and perf counters.

If a shift or mask is wrong, later `REG_UPDATE`, `REG_SET`, or `REG_GET` operations can write or read the wrong bits while still targeting the intended register address.

## State And Data Effects

The chunk has no mutable state and performs no hardware access by itself. Its constants describe hardware state layouts for consumers.

Consumer-visible state covered by this range includes:

- Surface fetch state: tiling, viewport, pitch, luma/chroma addresses, meta addresses, DCC enable/independent-block controls, and TMZ bits.
- Flip/update state: update lock, flip type, stereo sync, pending status, pending delay/min time, GSL enable/mask, triple-buffer enable, flip interrupt masks/types/clear/status.
- VM and memory request state: VMID, system aperture, L1 TLB controls, DMDATA VM controls, request sizing, TTU/QoS, prefetch, blank/vblank/nominal timing, destination dimensions, and UCLK pstate force.
- Power and clock state: HUBPREQ/HUBPRET/CURSOR memory power controls and status, HUBP clock enable/gate disable/clock-on status, VMPG and MALL configuration.
- Cursor and DMDATA state: cursor format/control/address/position, cursor request mode, stereo fields, DMDATA address/control/QoS/status/software path, and cursor 3DLUT DMA fields.
- Diagnostic state: HUBPREQ debug, HUBP debug muxes, measurement windows, MALL status bits, HUBPREQ status registers, HUBPRET interrupts/read-line status, and DC perf monitor counter state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c` includes this header and initializes `hubp_shift`/`hubp_mask` with `HUBP_MASK_SH_LIST_DCN42(__SHIFT)` and `HUBP_MASK_SH_LIST_DCN42(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn42/dcn42_hubp.h` extends the HUBP mask/shift list for DCN 4.2, including cursor/HUBP 3DLUT fields whose instance variants appear in this chunk for `CURSOR0_1` and `CURSOR0_2`.
- The register offset partner is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`; this chunk only defines field positions and masks, not MMIO offsets.
- Shared HUBP register-list and consumer code comes through older DCN layers such as `dcn32_resource.h`, `dcn35_hubp.h`, `dcn31_hubp.h`, `dcn20_hubp.c`, `dcn21_hubp.c`, `dcn32_hubp.c`, and `dcn35_hubp.c`.
- Other DCN 4.2 users include DMUB, IRQ, GPIO, clock-manager, and resource files that include this generated header, though this chunk's visible fields are most directly tied to HUBP/HUBPREQ/HUBPRET/cursor/perfmon programming.

## Risks And Invariants

- Exact generated values are the core invariant. A single wrong `__SHIFT` or `_MASK` silently corrupts bitfield programming.
- Mask and shift pairs must remain synchronized. For example, address-high masks are 16-bit fields while address-low masks are 32-bit fields; treating them uniformly would corrupt address programming.
- Instance suffixes are semantically significant. `HUBPREQ1_*`, `HUBPREQ2_*`, and `HUBPREQ3_*` usually have the same field layout, but token-pasting consumers require the correct instance number to bind to the matching register table entry.
- This chunk begins and ends on register-block boundaries only partially. Local validation must not report `HUBP1_DCHUBP_MALL_SUB_VP` or `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` as malformed solely because their adjacent definitions are outside the requested line range.
- Repeated block shapes are intentional. `HUBPREQ1` and `HUBPREQ2`, `HUBPRET1` and `HUBPRET2`, `CURSOR0_1` and `CURSOR0_2`, `DC_PERFMON7` and `DC_PERFMON8`, and `HUBP2` and `HUBP3` repeat field layouts for different hardware instances.
- Several fields are status or clear bits, not ordinary writable configuration fields. Misusing masks such as underflow clear, flip clear, interrupt clear, memory power status, or perf counter clear can change hardware state rather than just observe it.
- Security-sensitive and compression-sensitive fields are present: TMZ surface/meta bits and DCC enable/independent-block fields must match surface allocation metadata and driver policy.
- Clock/power-gating fields influence hardware availability. Incorrect HUBP clock gate or memory power programming can make later register operations unreliable even if the bitfield access compiles.

## Unresolved Cross-Chunk References

- Lines before 20266 contain the start of `HUBP1_DCHUBP_MALL_SUB_VP` and earlier `HUBP1` surface/config/control fields, including the missing comment and preceding shift definitions for that register.
- Lines after 22742 contain the `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` field macros, the rest of `HUBPREQ3`, likely matching `HUBPRET3`, `CURSOR0_3`, perfmon, later instances, and the closing parts of this generated header.
- The matching offset header is required to resolve which MMIO address each field belongs to; this chunk alone only provides bit layout.
- Runtime semantics of enumerated field values, such as flip type, cursor mode, MALL selection, perf event selectors, TTU modes, VM modes, and power-gating controls, are not defined here.
- The generator or register database that produced these masks is outside the chunk, so hardware-authoritative reasons for field widths, reserved gaps, and instance numbering cannot be verified locally.


### chunk_c4dd23c24c89_0010 lines 22743-25263

# Chunk Research: chunk_c4dd23c24c89_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 22743-25263

## Scope

This chunk is a generated-style slice of the AMD DCN 4.2.0 shift/mask header. It contains preprocessor constants only: `__SHIFT` values and `_MASK` values for bitfields in display hardware registers. There are no functions, structs, enums, variables, conditionals, or executable statements in the requested range.

The range contains 2,116 `#define` lines and 9 visible `addressBlock` comments. It starts in the middle of the `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` register group and ends inside the `DC_PERFMON10_PERFCOUNTER_STATE` group.

The visible address blocks cover the tail of the HUBP request path for instance 3, HUBP return path for instance 3, cursor instance 3, HUBP performance monitor instance 9, DPP top/config/color/scaler blocks for DPP0, the CM0 color-management block, and the beginning of DPP performance monitor instance 10.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMD display register-table code:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field inside a register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for that field.

Major groups in this chunk:

- `HUBPREQ3_*`: surface metadata addresses, DCC/TMZ surface control, flip control and flip interrupts, in-use and earliest-in-use addresses, TTU/QoS controls, VM/aperture/TLB fields, blanking/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor request settings, memory power controls/status, UCLK p-state forcing, and HUBPREQ status registers.
- `HUBPRET3_*`: HUBP return control, memory power controls/status, read-line controls and read-line values/status, and interrupt mask/type/clear/status fields.
- `CURSOR0_3_*`: cursor control, address, size, position, hot spot, stereo, destination offset, cursor memory power state, DMDATA address/control/QoS/status/software access, and HUBP 3DLUT control/address/DLG parameter fields.
- `DC_PERFMON9_*`: performance-counter control, counted-value selection, counter state, perfmon state/report count, run-enable start/stop selection, counter interrupt status fields, and perfmon counter value registers.
- `DPP_TOP0_*`: DPP control/clock/reset/disable/status fields, soft reset, CRC values and CRC control, and host-read control.
- `CNVC_CFG0_*`: pixel format, format control, fixed-point conversion bias/scale, color keyer controls and channel values, alpha LUTs, pre-dealpha, pre-CSC mode and matrix coefficients for A/B paths, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR0_*`: cursor color-management controls, cursor color entries, floating-point scale/bias, matrix mode, and A/B cursor matrix coefficients.
- `DSCL0_*`: scaler coefficient RAM selection/data, scaler modes and taps, DSCL control/update/autocal, filter ratios/init values for luma/chroma, black color, overscan, OTG blanking, recout/MPC sizes, line-buffer format/control/status, scaler memory power controls/status, output-buffer control/power, EASF modes, SC matrix, EASF ring estimator and bilateral-filter tuning, iSharp mode and LUT controls, noise thresholds/gains, and sharpening PWL segments.
- `CM0_*`: post-CSC control and coefficients for A/B paths, bias, gamma-correction control/LUT access, RAM A/B gamma-region setup for RGB channels, HDR multiplier, memory power controls/status, dealpha, coefficient format, test debug access, histogram controls/scales/coefficients/biases/lock/index/data/status, and histogram interrupt control.
- `DC_PERFMON10_*`: beginning of DPP performance monitor 10, including counter control, counter control 2, and the first four shift macros for `PERFCOUNTER_STATE`.

These macros are field metadata, not register offsets. The matching register addresses live in `dcn_4_2_0_offset.h`; consumers combine offsets with the shift/mask constants here through AMD display register helper tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish the open `dce_dc_dcbubp3_dispdec_hubpreq_dispdec` field definitions.
2. Define `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9` field metadata.
3. Define DPP0 top, conversion config, cursor color-management, scaler, and color-management field metadata.
4. Start `DC_PERFMON10` field metadata.

Runtime sequencing is in consumers that program these registers, for example plane setup, flips, scaler programming, cursor updates, color pipeline programming, memory power management, histogram collection, and performance monitoring.

## State And Data Effects

This header chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, or acquire locks.

The constants do affect hardware behavior indirectly when used by DCN 4.2 display code. Incorrect masks or shifts would cause consumers to write the wrong bits within otherwise-correct registers. Affected hardware state includes:

- Surface address metadata, DCC enablement, TMZ fields, flip state, flip interrupts, and in-use address readback for HUBPREQ3.
- Request/return buffering, read-line accounting, and HUBPRET3 interrupt handling.
- Cursor plane positioning, format, stereo controls, DMDATA handling, and cursor-local 3DLUT programming.
- DPP0 format conversion, color keying, pre/post color-space conversion matrices, cursor color matrixing, gamma correction RAMs, histogram capture, and HDR multiplier.
- DSCL0 scaler mode, tap selection, filter coefficients, overscan/viewport dimensions, line-buffer behavior, EASF/iSharp sharpening controls, and scaler memory power state.
- DC performance monitor counter selection, gating, interrupt status, and sampled counter values.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` supplies the corresponding `mm<REGISTER>` offsets and `_BASE_IDX` values for these field definitions.
- DCN 4.2 consumers include this header alongside the offset header, including `display/dmub/src/dmub_dcn42.c`, `display/dc/irq/dcn42/irq_service_dcn42.c`, `display/dc/gpio/dcn42/hw_factory_dcn42.c`, `display/dc/gpio/dcn42/hw_translate_dcn42.c`, `display/dc/resource/dcn42/dcn42_resource.c`, and `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`.
- Register table macros such as `TF_SF(...)` in DPP headers consume field names like `CM0_CM_GAMCOR_CONTROL` and `DSCL0_SCL_MODE` to populate typed register/shift/mask structures.
- AMD display register helpers depend on the naming invariant that `REG__FIELD__SHIFT` and `REG__FIELD_MASK` pair with the same field and with the correct register offset macro.
- Hardware register database generation is an external dependency. This source slice does not prove the values match DCN 4.2.0 hardware documentation.

## Risks And Invariants

- Boundary risk: the chunk starts at line 22743, after the `//HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` comment on line 22742. Tools that require the heading inside the chunk may treat the first two macros as ungrouped unless they inspect the prior line.
- Boundary risk: the chunk ends at line 25263 inside `DC_PERFMON10_PERFCOUNTER_STATE`, so only `CNT0/SEL0` and `CNT1/SEL1` shift macros are visible here. The remaining shifts and all masks for that register are in the next chunk.
- Shift/mask pairing is the core invariant. Most complete fields in this range have both `__SHIFT` and `_MASK` definitions; incomplete boundary groups must be resolved across neighboring chunks.
- Many masks are full-width or high-bit masks such as address fields and interrupt/status fields. Signedness or truncation mistakes in consumers would be risky if constants are stored in too-small types.
- Several fields encode state or side effects, such as interrupt clear bits, flip pending/status bits, memory power force/disable bits, LUT index/data windows, debug index/data windows, and histogram lock/status fields. The header does not indicate read-only, write-one-to-clear, or latch semantics.
- Repeated blocks are highly regular and easy to misuse by instance number: `HUBPREQ3/HUBPRET3/CURSOR0_3` are instance-3 HUBP/cursor fields, while `DPP_TOP0/CNVC_CFG0/CM_CUR0/DSCL0/CM0` are DPP0 pipeline fields.
- Color, scaler, gamma, EASF, iSharp, and histogram fields are numerically dense. A wrong shift or mask can silently corrupt image quality rather than causing an obvious failure.
- Performance-monitor fields expose event selection, run gating, counter state, and interrupt status. Incorrect use could produce misleading diagnostics without affecting normal display output.
- The macro namespace is global after inclusion. Including incompatible ASIC-family shift/mask headers in the same translation unit could redefine identical register names with different field layouts.

## Unresolved Cross-Chunk References

- The register comment for `HUBPREQ3_DCSURF_PRIMARY_META_SURFACE_ADDRESS` is immediately before this chunk at line 22742.
- Earlier `HUBPREQ3` surface pitch, VMID, primary/secondary surface-address, and secondary high-C definitions are before this range and complete the same `dce_dc_dcbubp3_dispdec_hubpreq_dispdec` address block.
- The matching `dcn_4_2_0_offset.h` offset macros are outside this file and are required to map these field definitions to real MMIO addresses.
- The remainder of `DC_PERFMON10_PERFCOUNTER_STATE`, plus later `DC_PERFMON10` perfmon control/value fields, follows line 25263.
- Runtime semantics for write-one-to-clear bits, status polling, LUT programming order, memory power sequencing, and locking are not encoded here; they must be resolved in DCN 4.2 consumer code or hardware documentation.


### chunk_c4f10fa074c0_0011 lines 25264-27793

# Chunk Research: chunk_c4f10fa074c0_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 25264-27793

## Scope

This chunk is a generated DCN 4.2.0 register shift/mask header slice for DPP instance 1 and the start of DPP instance 2. It contains C preprocessor constants only: each visible API is a `#define` for either a field bit position (`__SHIFT`) or a field bit mask (`_MASK`).

The range starts mid-register in `DC_PERFMON10_PERFCOUNTER_STATE`, after the associated `DC_PERFMON10_PERFCOUNTER_CNTL` and `CNTL2` definitions from the previous chunk. It then covers complete DPP1 top, CNVC, cursor, DSCL, color-management, and DC perfmon blocks, followed by DPP2 top, CNVC, cursor, and the beginning of DSCL2. The range ends mid-register in `DSCL2_DSCL_EASF_H_BF_CNTL`; that register's remaining shift and mask macros continue in the next chunk.

The visible range contains 2,117 `#define` lines. Major prefix counts are: `DC_PERFMON10` 90, `DPP_TOP1` 58, `CNVC_CFG1` 134, `CM_CUR1` 80, `DSCL1` 540, `CM1` 558, `DC_PERFMON11` 126, `DPP_TOP2` 58, `CNVC_CFG2` 134, `CM_CUR2` 80, and `DSCL2` 259.

## APIs And Data Defined

The API surface is macro-only and follows the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers combine these symbols with matching register-offset macros and MMIO helper code.

Visible address-block groups include:

- `DC_PERFMON10` tail fields for perf-counter state, perfmon control, count-off interrupt behavior, current value/status/ack, low/high counter value, and perfmon read selection.
- `DPP_TOP1` and `DPP_TOP2` top-level controls for DPP clock enable/gating disable, soft resets for CNVC/DSCL/CM/OBUF/HIST subblocks, DPP CRC result/control registers, and host-read rate control.
- `CNVC_CFG1` and `CNVC_CFG2` conversion/configuration controls for surface pixel format, alpha plane enable, format expansion/conversion, CNVC bypass and alignment, clamp behavior, update-pending status, channel crossbar selection, FP bias/scale, color keyer channels, 2-bit alpha LUTs, pre-dealpha, pre-CSC mode and matrix coefficients for A/B sets, coefficient format, pre-degamma, and pre-realpha.
- `CM_CUR1` and `CM_CUR2` cursor color-management fields for cursor mode/enable/2x magnification/pitch/line-buffer settings, cursor color entries, floating-point scale/bias, matrix mode, and cursor matrix coefficients for A/B sets.
- `DSCL1` full scaler block definitions for coefficient RAM tap selection/data, scaler mode, tap control, 2-tap controls, manual replication, horizontal/vertical luma/chroma scale ratios and filter init values, black color, DSCL update/autocal, extended overscan, OTG blanking, recout/MPC sizes, line-buffer format and memory partitioning, memory power controls/status, OBUF controls, EASF horizontal/vertical controls, sharpness/color-space matrices, ring-estimation controls, BF PWL segments, image-sharpening mode, nonlinear delta controls, noise detection/gain PWL, LBA PWL segments, and sharpening LUT memory power.
- `CM1` color-management definitions for CM enable/control, post-CSC controls and A/B matrix coefficients, bias registers, gamma-correction control/LUT access, RAM A and RAM B start/end/slope/base/offset/region programming, HDR multiplier coefficient, memory power control/status, dealpha, coefficient format, test-debug index/data, histogram control, histogram scale/coefficient/bias inputs, lock/index/data/status, and histogram interrupt control.
- `DC_PERFMON11` complete DPP1 perfmon block for counter control, counted value type, hardware stop/count-off selections, per-counter state, perfmon control, interrupt status/ack, counter value, high/low access, and read selection.
- `DSCL2` begins the DPP2 scaler block and covers the same early DSCL register families as `DSCL1` through the first fields of `DSCL2_DSCL_EASF_H_BF_CNTL`.

Common mask patterns are 32-bit register masks such as `0xFFFFFFFFL`, low/high 16-bit paired fields such as `0x0000FFFFL` and `0xFFFF0000L`, 14-bit geometry fields packed at bits 0 and 16, and bit/nibble-aligned control fields. The numeric values encode layout only; they do not encode reset values, access permissions, or legal semantic ranges.

## Control Flow

There is no executable control flow in this chunk. The header contributes compile-time constants used by downstream AMDGPU/DC code.

The implied consumer flow is:

1. DCN 4.2.0 code includes this shift/mask header with the matching offset/base-address header.
2. Generated register tables or helper macros paste register and field tokens into the names defined here.
3. Register access helpers read a 32-bit MMIO value, isolate fields with `_MASK`, shift values by `__SHIFT`, and write updated values back when programming hardware.
4. Hardware-visible behavior occurs in those consumers, not in this file.

Some register families imply ordering-sensitive consumer behavior that the header does not enforce: selector/data access for coefficient RAM, gamma LUTs, histogram RAM, and test-debug registers; update-pending or update-trigger sequencing for CNVC/DSCL/CM state; and status/ack handling for perfmon and histogram interrupts.

## State And Data Effects

This chunk declares immutable preprocessor constants and has no storage, functions, mutable state, or side effects.

The hardware state domains described by these macros include:

- DPP clocking and reset state for DPP instances 1 and 2.
- CRC capture configuration and CRC result readback.
- Surface format conversion, alpha processing, color keying, pre-degamma, and pre-CSC setup for CNVC instances 1 and 2.
- Cursor format, positioning-related buffer controls, cursor colors, and cursor color-space conversion matrices for cursor color-management instances 1 and 2.
- DPP1 DSCL scaler state: tap/coefficient selection, scaling ratios, viewport/output sizing, line-buffer memory partitioning, memory power, overscan/blanking geometry, EASF/ring-estimation/bright-feature tuning, image-sharpening controls, PWL tables, and sharpening LUT power state.
- DPP1 CM state: post-CSC matrices, gamma-correction LUT/RAM programming, histogram capture/status/interrupt state, HDR multiplier, memory power, and debug access.
- DPP1 perfmon state for counters 10 and 11, including count configuration, run/stop behavior, count-off interrupt status/ack, selected counter readback, and current counter value.
- DPP2 early DSCL state through EASF horizontal BF control; later DSCL2 tuning registers are outside this chunk.

Because this is generated register metadata, the same field names under instance-specific prefixes are distinct APIs. For example, `DSCL1_SCL_MODE__SCL_MODE_MASK` and `DSCL2_SCL_MODE__SCL_MODE_MASK` may have the same bit layout but refer to different hardware instances when paired with their offset macros.

## Dependencies

- This chunk depends only on the C preprocessor syntactically; no types, functions, or declarations are introduced.
- It is semantically paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` and related generated DCN 4.2.0 offset/base headers that supply addresses for these symbolic registers.
- Runtime use depends on AMDGPU display-core register access helpers and generated register tables that combine offsets, masks, and shifts.
- Field meanings depend on the DCN 4.2.0 hardware register specification. This header records bit positions and masks, not behavioral rules.
- The repeated DPP1/DPP2 and perfmon instance blocks depend on caller-side instance selection. The preprocessor cannot validate whether a consumer used the intended physical block.

## Risks And Invariants

- Shift/mask consistency is the core invariant. A mask occupying bits 16-31 must match shift `0x10`; a bad generated value will compile cleanly but corrupt unrelated register bits.
- Range boundaries intentionally break complete-register pairing. `DC_PERFMON10_PERFCOUNTER_STATE` begins with shifts in this chunk after preceding `DC_PERFMON10` definitions, and `DSCL2_DSCL_EASF_H_BF_CNTL` ends before all of its fields and masks are visible.
- Repeated DPP instance macros are deliberately similar. Treating the `1` and `2` instance prefixes as interchangeable would program or read the wrong hardware instance once offsets are applied.
- Selector/data register families need external sequencing. `SCL_COEF_RAM_TAP_SELECT` must be interpreted with `SCL_COEF_RAM_TAP_DATA`, gamma LUT index/control must bracket LUT data access, histogram index/data/status fields require histogram control context, and test-debug index/data fields require matching debug selection.
- Several fields expose status, pending, interrupt-status, or ack semantics, such as `CNVC_UPDATE_PENDING`, `PERFCOUNTER_INT*_STATUS`, `PERFCOUNTER_INT*_ACK`, `PERFMON_CNTOFF_INT_STATUS`, `PERFMON_CNTOFF_INT_ACK`, `CM_HIST_STATUS`, and `CM_HIST_INT_CONTROL`. The macros cannot tell readers which fields are read-only, write-one-to-clear, sticky, or timing-sensitive.
- Full-register masks with `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on consumers using unsigned-width-safe arithmetic and preserving unaffected bits during read-modify-write operations.
- Generated headers should normally be regenerated from the ASIC register source rather than hand-edited; manual edits risk silently diverging from the matching offset header and hardware specification.

## Unresolved Cross-Chunk References

- Lines before 25264 contain the beginning of the `DC_PERFMON10` block, including `DC_PERFMON10_PERFCOUNTER_CNTL`, `DC_PERFMON10_PERFCOUNTER_CNTL2`, and the context leading into `DC_PERFMON10_PERFCOUNTER_STATE`.
- Lines after 27793 continue `DSCL2_DSCL_EASF_H_BF_CNTL`, then the remaining DSCL2 EASF BF, PWL, image-sharpening, and later DPP2/CM/perfmon fields.
- The matching offset/base definitions for every symbolic register are outside this chunk in the DCN 4.2.0 generated offset headers.
- Runtime users that decide when to program DPP top, CNVC, cursor, DSCL, CM, perfmon, histogram, or debug fields are outside this header.
- Access permissions, reset values, write-one-to-clear behavior, legal value encodings, and required programming order are not represented in this chunk and must be resolved from consumer code or the hardware register specification.


### chunk_8f7c6b96e009_0012 lines 27794-30320

# Chunk Research: chunk_8f7c6b96e009_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 27794-30320

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 4.2.0 display register header. It contains preprocessor constants only: no functions, structs, enums, inline code, or executable statements.

The requested range starts in the middle of `DSCL2_DSCL_EASF_H_BF_CNTL` and ends in the middle of `CM3_CM_GAMCOR_RAMB_REGION_4_5`. Within those boundaries it covers:

- The tail of DPP2 DSCL EASF horizontal bilateral-filter control.
- DPP2 DSCL EASF vertical bilateral-filter control, EASF PWL tables, iSharp controls, and iSharp PWL/LUT memory power control.
- DPP2 color-management post-CSC, gamma correction RAM A/B, memory power, histogram, and histogram interrupt fields.
- DPP2 DC performance monitor 12 fields.
- DPP3 top-level DPP control/CRC/host-read fields.
- DPP3 CNVC pixel-format, format, color-key, alpha, pre-dealpha, pre-CSC, pre-degam, and pre-realpha fields.
- DPP3 cursor color/matrix fields.
- DPP3 DSCL scaler, line buffer, memory power, EASF, and iSharp fields.
- DPP3 color-management post-CSC and gamma correction RAM A/B fields through the first fields of `CM3_CM_GAMCOR_RAMB_REGION_4_5`.

The chunk has 2,114 visible `#define` lines representing 393 distinct register-comment groups.

## APIs And Data Defined

The public API surface is a set of symbolic register-field constants named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are consumed by AMD display code through token-pasting register helpers and `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated table macros. The matching offset header supplies the register address; this header supplies the bit position and bit mask for each field inside the register.

Major field families in this chunk include:

- `DSCL2_*` and `DSCL3_*` scaler fields for coefficient RAM selection/data, scaler mode, tap control, manual replication, scale ratios, filter init values, black color, recout/MPC sizes, line-buffer format and memory control, DSCL memory power status/control, output buffer control, EASF modes, ring-estimator gains/reductions, bilateral filters, PWL segments, and iSharp controls.
- `CM2_*` and `CM3_*` color-management fields for overall CM enable/mode control, post-CSC coefficient matrices, CSC biases, gamma-correction mode/control, LUT index/data/control, RAM A/B start/end/offset/channel controls, region LUT offsets, segment counts, memory power, dealpha, coefficient format, test/debug access, histogram control/data/status, and histogram interrupt control.
- `DC_PERFMON12_*` fields for performance-counter control, event-selection, counter state, perfmon control, interrupt/threshold compare fields, and counter value registers.
- `DPP_TOP3_*` fields for DPP enable/shutdown, clocking, debug bits, soft reset, CRC values/control, and host-read control.
- `CNVC_CFG3_*` fields for surface pixel format, format expansion, alpha/keying, FP conversion bias/scale, pre-dealpha, pre-CSC matrix coefficients/biases, pre-degamma, and pre-realpha.
- `CM_CUR3_*` fields for cursor mode, expansion, color values, FP scale/bias, and cursor matrix coefficients.

Repeated generated patterns are significant API contracts. Examples include:

- `*_PWL_SEGn` registers usually expose input/base/slope fields, with final segments sometimes omitting slope fields.
- Gamma region registers such as `CM2_CM_GAMCOR_RAMA_REGION_0_1` pack two regions into one register, with `LUT_OFFSET` and `NUM_SEGMENTS` fields at the repeated shifts `0x0`, `0xc`, `0x10`, and `0x1c`.
- Channel-specific gamma controls repeat for B/G/R suffixes and RAM A/RAM B banks.
- DSCL2 and DSCL3 blocks largely share the same field layout with instance-numbered prefixes.

## Control Flow

There is no direct runtime control flow in this chunk. It affects control flow indirectly by determining what bits the display driver reads, writes, or updates when higher-level code programs DPP scaler, color, cursor, histogram, and performance-monitor blocks.

The implied consuming flow is:

1. A DCN 4.2 consumer includes `dcn_4_2_0_offset.h` and this `dcn_4_2_0_sh_mask.h`.
2. Register-list macros bind a logical register name to its offset, shift, and mask constants.
3. Driver helpers build masked writes by shifting a field value by `__SHIFT` and applying the corresponding `_MASK`.
4. Hardware state changes occur through MMIO writes to the register address from the offset header.

Field order within this generated header is not runtime sequencing, but the register groups imply common programming sequences: DSCL mode/tap/ratio setup before active scaling, CM post-CSC and gamma RAM programming before enabling color transforms, histogram lock/index/data/status access around histogram reads, perfmon counter selection before enabling counters, and memory power controls before reading status bits.

## State And Data Effects

This header has no mutable software state. Its constants describe hardware bit layouts for DCN 4.2.0 display pipeline state.

Consumer writes using these fields can affect:

- DSCL2/DSCL3 scaler configuration, EASF filter behavior, iSharp sharpening, line-buffer format, output-buffer behavior, and DSCL memory power.
- CM2/CM3 color transform state, including post-CSC matrices, bias registers, gamma-correction LUTs, RAM A/B region tables, RAM channel start/end/offset parameters, HDR multiplier, dealpha, and coefficient format.
- Histogram collection state, including source selection, coefficients, biases, locking/indexing, interrupt thresholds, saturation counters, and status flags.
- DPP3 top-level DPP enable/shutdown, CRC capture, host-read access, and reset state.
- CNVC_CFG3 pixel conversion, alpha handling, keyer values, pre-CSC, pre-degamma, and pre-realpha state.
- CM_CUR3 cursor color and matrix conversion state.
- DC_PERFMON12 counter selection, compare thresholds, interrupt state, and counter values.

Consumer reads using these fields can observe memory-power status, histogram status, perfmon values/status, CRC values, line-buffer counters, and other hardware state.

## Dependencies

- Actual register addresses are outside this chunk and come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`.
- Known local includers of this header are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- Register access depends on AMD display register-helper macros and generated register tables that paste these field names into read/write/update expressions.
- Semantic validation depends on the DCN 4.2.0 hardware register database that generated this file; the generator input is not visible in this chunk.
- Closely related instance blocks outside this range define adjacent DPP/DSCL/CM/CNVC/CURSOR/perfmon instances and are needed to verify instance-wide consistency.

## Risks And Invariants

- Numeric values are hardware ABI. A wrong shift or mask can write the wrong bitfield while still compiling cleanly.
- Shift/mask pairs must match exactly. For example, a field shifted to `0x1c` usually has a high-nibble or high-field mask; mismatching the mask can clobber neighboring fields.
- Token spelling is part of the API. Consumers use macro concatenation, so changing register names, field names, instance numbers, or suffix conventions can break builds or silently disconnect fields from generated tables.
- The chunk boundaries split register groups. Local completeness checks must account for missing preceding and following field defines at the boundaries.
- Repeated DSCL2/DSCL3 and CM2/CM3 layouts invite copy/paste or generation drift. Some differences may be intentional per instance, so automatic comparison should flag differences for review rather than rewriting them.
- PWL and gamma-region tables have regular packing patterns, but final segment registers may intentionally omit fields. A naive "all segments have slope" rule would report false positives.
- Several fields control memory power, resets, LUT indexing, histogram locks, or interrupt status. Incorrect masks in these areas can cause hangs, stale readings, lost interrupts, or corrupted display/color programming.
- Masks use `L`-suffixed constants. Keeping the generated integer form matters for compatibility with existing macro arithmetic and compiler expectations in this codebase.

## Unresolved Cross-Chunk References

- Lines before 27794 contain the start of `DSCL2_DSCL_EASF_H_BF_CNTL`, including `SCL_EASF_H_BF1_EN`, `SCL_EASF_H_BF2_MODE`, and `SCL_EASF_H_BF3_MODE` shift definitions.
- Lines after 30320 contain the rest of `CM3_CM_GAMCOR_RAMB_REGION_4_5`, including region 5 segment count and the masks for regions 4 and 5, followed by later RAMB region registers.
- The matching offset definitions for every register named here are outside this chunk in `dcn_4_2_0_offset.h`.
- The actual DCN 4.2.0 register tables and helper macros that bind these masks to software objects are outside this chunk.
- Hardware meaning for each field value, allowed ranges, reset values, and programming ordering constraints are not encoded here and must be resolved from hardware docs, generated register metadata, or the driver code that uses these macros.


### chunk_82fa33e637ce_0013 lines 30321-32785

# Chunk Research: chunk_82fa33e637ce_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 30321-32785

## Scope

This chunk is a generated AMD DCN 4.2.0 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no C functions, structs, branches, loops, calls, locks, allocations, or direct register reads/writes in this range.

The range starts inside the `CM3_CM_GAMCOR_RAMB_REGION_4_5` register definition, continues through the rest of visible CM3 gamma-correction RAMB region and histogram fields, then covers DPP3 performance-monitor fields, DCOH AUX/HPD/mux/top fields, OPP formatter/pattern/buffer/pipe/CRC instance 0, all formatter instance 1 fields, and the beginning of DPG instance 1 through the first two shifts of `DPG1_DPG_COLOUR_B_CB`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Register fields are represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with hardware fields that already include `MASK` producing doubled names in other parts of this generated file.
- `CM3_CM_GAMCOR_RAMB_REGION_*` covers the tail of gamma-correction RAMB region 4/5 and complete visible region pairs 6/7 through 32/33. Each complete pair exposes LUT offset and number-of-segments fields for two adjacent regions, using low and high half-register bit positions.
- `CM3_CM_HDR_MULT_COEF`, `CM3_CM_MEM_PWR_CTRL`, `CM3_CM_MEM_PWR_STATUS`, `CM3_CM_DEALPHA`, `CM3_CM_COEF_FORMAT`, `CM3_CM_TEST_DEBUG_INDEX`, and `CM3_CM_TEST_DEBUG_DATA` expose CM3 HDR multiplier, GAMCOR/HIST memory power force/disable/status, dealpha enable/blend controls, coefficient format selectors, and test debug index/data access.
- `CM3_CM_HIST_*` exposes CM3 histogram configuration and readout. Fields include channel/source selection, per-channel crossbar selection, histogram format and read-channel mask, scale/coefficient/bias values, lock/index/data registers, ready/overflow/skipped/incomplete/current status flags, buffer-in-use state, skipped-frame count, and ready interrupt status/ack/enable.
- `DC_PERFMON13_*` describes the DPP3 display performance monitor. The register fields cover counter event/value/control selection, increment and run-enable modes, count-off and restart control, counter active state, secondary counter selectors, counted value type, hardware stop sources, per-counter state selection/status for counters 0-7, perfmon global state/report/count-off interrupt control, clock/run start/stop control, per-counter interrupt status/ack, and high/low count readback.
- `DP_AUX0_*` through `DP_AUX4_*` define five DP AUX controller instances with the same layout. Each instance includes control/reset/HPD selection/test mode, software transaction control, AUX register arbitration against DMCU/software users, interrupt ack/status/mask bits, software and link-service status/error summaries, indexed software and link-service data access, DPHY TX/RX timing controls and status, and PHY wake request/status fields.
- `HPD0_*` through `HPD4_*` define hot-plug-detect instances. The fields expose sense/status and delayed sense, HPD and HPD RX interrupt status/control/ack/enable/polarity, HPD enable and timers, fast-train AUX/delay controls, and connect/disconnect toggle-filter delays.
- `DPIA_MUX0_*` through `DPIA_MUX5_*` each provide a DPIA mux control register with enable/reset/reset-done, encoder type selection, and DIG/HPO DP source selection.
- `PHY_MUX0_*` through `PHY_MUX4_*` each provide HPO DP/HDMI encoder selection, encoder type selection, and a port type register.
- `DCOH_TOP_CLOCK_CONTROL`, `DCOH_DCN_STATUS`, and `DCOH_TOP_SPARE` expose DCOH top-level clock gating controls, DCN active status, and a spare register field.
- `FMT0_*` and `FMT1_*` expose formatter instances 0 and 1. Each instance includes RGB clamp lower/upper values, dynamic expansion control, pixel encoding and subsampling controls, spatial/temporal dithering and truncation controls, random seeds and color offsets, clamp enable/color format, side-by-side stereo width, 4:2:0 map-memory power state, and 4:2:2 edge handling.
- `DPG0_*` describes a complete display pattern generator instance: enable/mode/dynamic range/bit depth/resolution/field polarity, ramp offset and increments, active dimensions, two colors for R/Cr, G/Y, and B/Cb, segment offset/width, and double-buffer pending status.
- `OPPBUF0_*` describes output pixel processor buffer instance 0: active width, display segmentation, overlap pixels, pixel repetition, double-buffer pending, 3D vactive spacing, dummy RGB data, and padded segment pixels.
- `OPP_PIPE0_OPP_PIPE_CONTROL` exposes OPP pipe clock enable/on status and digital bypass enable. `OPP_PIPE_CRC0_*` exposes OPP pipe CRC enable/mode/source/pixel/stereo/interlace controls, one-shot pending status, CRC mask, and A/R/G/B/C result readback fields.
- `DPG1_*` begins near the end of this chunk. The visible part includes control, ramp, dimensions, R/Cr and G/Y color pairs, and only the shift definitions for B/Cb color pair fields before the chunk stops.

## Control Flow and Programming Model

This chunk has no executable control flow. Its programming model is implied by the bit-field names and by how AMDGPU display code normally consumes generated register headers:

- Callers combine companion register address macros with these shift/mask constants in register read/modify/write helpers.
- Configuration fields and status fields often share a register; consumers must preserve unrelated bits when updating a single field.
- CM3 gamma and histogram fields imply a staged color-management flow: program GAMCOR RAMB region offsets/segment counts and related coefficients, control histogram source/channel/crossbar/format, lock or index histogram RAM access, then read data/status or service ready interrupts.
- Perfmon fields imply a configure-run-service-read sequence: select events and counted value types, enable counter/perfmon clock and run conditions, poll or acknowledge per-counter/count-off interrupt state, and read high/low counter values.
- AUX fields imply arbitration and transaction sequencing: request software ownership of AUX registers, program request data and transaction length, trigger software or link-service activity, poll done/error/status fields, acknowledge interrupts, then release or mark done with the arbiter.
- HPD fields imply interrupt-driven connector detection: enable sense and RX interrupts, configure polarity and filter timers, handle status and ack bits, and optionally use fast-training delay controls.
- Formatter, DPG, and OPPBUF fields expose double-buffer pending/status bits, implying writes are latched at hardware update boundaries rather than taking effect atomically at every MMIO write.
- CRC fields imply a configure-arm-read flow: choose source/pixel/stereo/interlace behavior, enable one-shot or continuous CRC capture, then read component result registers.

## State Represented

The macros describe hardware register layout, not software-owned state. Visible state categories include:

- CM3 color/gamma state: gamma-correction RAMB region LUT offsets and segment counts, HDR multiplier, GAMCOR and histogram memory power force/disable/state, dealpha mode, coefficient formats, test debug index/data, and histogram control/readback/status/interrupt state.
- DPP3 perfmon state: event selection, counter run and active status, counter state selectors, counted values, global perfmon state, interrupt status/ack bits, and count readback registers.
- DP AUX state for AUX0-AUX4: controller enable/reset state, HPD association, software transaction parameters, arbitration ownership and pending status, interrupt masks/acks/status, transaction reply/error state, indexed data registers, DPHY timing/receive/transmit state, and PHY wake request/ack/error state.
- HPD state for HPD0-HPD4: live and delayed sense, interrupt/RX interrupt status and ack/enable/polarity controls, detection timers, fast-train delay enables, and toggle-filter delays.
- DCOH routing and top state: DPIA mux reset/enable/source selection, PHY mux encoder/port selection, DCOH clock-gating controls, DCN active status, and top spare bits.
- OPP output state: formatter clamp/dither/truncation/encoding/subsampling/memory-power state, pattern-generator dimensions/colors/ramp/segment state, output-buffer segmentation/3D/dummy data state, OPP pipe clock/bypass state, and CRC configuration/result state.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and the generated AMD ASIC register naming convention. It must be paired with the matching DCN 4.2.0 register address and base-index headers so these masks and shifts can be applied to concrete MMIO offsets.

Expected consumers are AMDGPU Display Core register tables and helpers for DPP/CM, DCOH AUX and HPD handling, mux routing, OPP formatter/pattern/buffer/CRC setup, and display diagnostics/perfmon code. This chunk does not define enum meanings, legal selector values, reset defaults, units, access permissions, write-one-to-clear semantics, timing requirements, or required clock/power sequencing.

## Risks

- The range starts mid-register. Lines before 30321 contain the comment and several shift definitions for `CM3_CM_GAMCOR_RAMB_REGION_4_5`, so this chunk alone cannot fully reconstruct that register.
- The range ends mid-register. It includes only `DPG1_DPG_COLOUR_B_CB__DPG_COLOUR0_B_CB__SHIFT` and `DPG1_DPG_COLOUR_B_CB__DPG_COLOUR1_B_CB__SHIFT`; the corresponding masks and later DPG1 registers continue after line 32785.
- These constants directly control MMIO bit placement. Any incorrect shift or mask, or use with the wrong instance address, can silently modify adjacent hardware fields.
- The AUX and HPD register groups contain adjacent status, ack, mask, enable, and error fields. Misinterpreting ack or clear semantics can drop interrupts, leave stale status set, or race connector/AUX transaction handling.
- Repeated instance families invite table drift or copy/paste mistakes. AUX0-AUX4, HPD0-HPD4, DPIA_MUX0-5, PHY_MUX0-4, FMT0/FMT1, and DPG0/partial DPG1 should be validated as generated families rather than hand-edited definitions.
- Multi-bit selector fields expose width and position only. Valid values for event selectors, AUX timing parameters, HPD timers, source selectors, encoder type selectors, pixel encodings, dither modes, color formats, CRC modes, and DPG modes must come from hardware documentation or driver enum/code context.
- High-bit masks such as `0x80000000L` and full-register result masks rely on unsigned MMIO handling. Signed arithmetic or unmasked shifts in callers could produce incorrect tests or writes.

## Unresolved Cross-Chunk References

- Previous lines are needed for the complete `CM3_CM_GAMCOR_RAMB_REGION_4_5` definition and earlier CM3 GAMCOR RAMB region setup.
- Following lines are needed for the complete `DPG1_DPG_COLOUR_B_CB` masks and the rest of DPG1, OPPBUF1, and subsequent OPP instance definitions.
- Companion DCN 4.2.0 offset/base-index headers are required to bind these field definitions to register addresses.
- Driver source outside this header is required to determine legal field values, transaction ordering, interrupt clear behavior, double-buffer update boundaries, power/clock prerequisites, and register-table grouping.
- Adjacent chunks are needed to compare the repeated AUX/HPD/mux/FMT/DPG/OPP instance layouts and to understand whether this slice aligns with other generated DCN 4.2.0 register-family definitions.


### chunk_1f604f14ff88_0014 lines 32786-35338

# Chunk Research: chunk_1f604f14ff88_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 32786-35338

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 shift/mask header. It defines C preprocessor constants for hardware register bitfields, using the generated naming form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range is data-only header content. It contains no functions, structs, enums, inline helpers, conditionals, loops, or executable statements. The visible content spans 2,121 `#define` lines: 1,062 shift macros and 1,059 mask macros. The mismatch is caused by the requested line boundaries starting and ending inside register groups.

Major visible address blocks include OPP output buffer, OPP pipe, OPP pipe CRC, FMT, DPG, OPP top, DSCRM DSC forwarding, DC performance monitor, ODM input, OTG0 timing-generator, and the first half of OTG1 timing-generator bit definitions.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMD display register-table code. Each macro supplies either a bit offset or bit mask for packing, extracting, or updating a hardware register field.

Visible OPP/FMT/DPG definitions include:

- Tail of `DPG1_DPG_COLOUR_B_CB`, plus `DPG1_DPG_OFFSET_SEGMENT` and `DPG1_DPG_STATUS`.
- `OPPBUF1`, `OPPBUF2`, and `OPPBUF3` output-buffer controls for active width, display segmentation, overlap pixels, pixel repetition, 3D parameters, dummy color data, padded segment pixels, and double-buffer pending state.
- `OPP_PIPE1`, `OPP_PIPE2`, and `OPP_PIPE3` pipe control bits for clock enable/on state and digital bypass.
- `OPP_PIPE_CRC1`, `OPP_PIPE_CRC2`, and `OPP_PIPE_CRC3` CRC controls, masks, and result registers for A/R/G/B/C channels.
- `FMT2` and `FMT3` formatter fields for component clamp bounds, dynamic expansion, pixel encoding, subsampling, color clamp format, bit-depth truncation, spatial and temporal dithering, random seeds, side-by-side stereo active width, 4:2:0 memory power, and 4:2:2 edge pixel control.
- `DPG2` and `DPG3` display-pattern-generator fields for enable/mode, dynamic range, bit depth, active dimensions, ramp controls, generated colors, segment offsets, and double-buffer status.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` fields for OPP clock gating/status and ABM backlight PWM selection.
- `DSCRM0` through `DSCRM3` DSC forward configuration fields for enabling DSC forwarding, selecting OPP pipe source, double-buffer pending state, and enable status.

Visible monitoring and ODM definitions include:

- `DC_PERFMON14_*` fields for selecting performance counter events and counted values, run/stop modes, interrupt enable/status/ack bits, counter state selection for counters 0-7, report count, high/low counter values, and read selectors.
- `ODM0` through `ODM3` input controls for soft reset, underflow interrupt/status/clear bits, double-buffer pending state, source segment selection, DSC data format and bytes per pixel, segment and slice widths, input clock gating, memory selection/status, and spare registers.
- `ODM0_OPTC_RSMU_UNDERFLOW` is present only for ODM0 in this range; ODM1-ODM3 expose the regular underflow threshold and input controls but not an RSMU-specific underflow register in this slice.

Visible OTG definitions include nearly all of `OTG0` and the first portion of `OTG1`:

- Horizontal and vertical timing totals, blanking, sync parameters, v-total min/max/mid, v-total control, v-count stop controls, nominal vsync status, and vblank windows.
- Trigger A/B controls, manual triggers, force-count-now controls, stereo force/status/control, OTG enable/control, deep low-power control, frame sync, interlace control/status, pixel readback, status counters, count reset, and manual vsync force.
- Snapshot controls, interrupt controls, update lock, double-buffer control, master enable, vertical interrupt 0/1/2 positions and controls.
- CRC controls for four CRC lanes, CRC windows, CRC data outputs, AES CRC output, CRC signature masks, and CRC window readback registers.
- Static-screen control, 3D structure control, GSL vsync-gap/control/window fields, master update mode/lock, clock control, vstartup/vupdate/vready parameters, global sync status, global control registers, DRR timing interrupt/status/control fields, DTO constants, request/update status, p-state, encryption, and spare register fields.
- `OTG1` is visible from `OTG1_OTG_H_TOTAL` through the first five `OTG1_OTG_3D_STRUCTURE_CONTROL` shift fields; the masks and final `F_COUNT` shift for that register are outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through generated register access tables and field helper macros.

The usual consuming flow is:

1. A DCN 4.2 source file includes `dcn_4_2_0_sh_mask.h` together with the matching offset header.
2. Register-list macros paste a register name and field name into these `__SHIFT` and `_MASK` symbols.
3. Hardware helper macros use the shift/mask pair to encode field values before MMIO writes or to extract fields after MMIO reads.
4. Higher-level display code uses those helpers while programming OPP, FMT, DPG, ODM, OTG, CRC, performance monitor, DSC forwarding, interrupt, and timing-generator state.

Because the macros are generated compile-time constants, a wrong value does not create local C control-flow changes, but it can cause later hardware programming branches to observe wrong status bits or write incorrect field values.

## State And Data Effects

This chunk has no mutable software state and performs no direct I/O. Its constants describe hardware MMIO bit layouts.

Consumer-visible hardware state includes:

- OPP output buffering, pipe clocks, bypass controls, DSC forwarding, ABM clock routing, and OPP pipe CRC capture/result state.
- Formatter state such as clamp bounds, truncation, spatial/temporal dithering, random seeds, pixel encoding, 4:2:0/4:2:2 handling, stereo width, and low-power memory controls.
- DPG test-pattern state, including generated colors, resolution controls, ramp behavior, and segment offsets.
- DC performance-monitor state, including event selection, run/stop policy, counter states, interrupt status/ack bits, and high/low sampled counter values.
- ODM input state for segmentation, source selection, DSC output formatting, clock gating, memory selection, and underflow reporting.
- OTG timing-generator state for scan timing, vertical interrupts, update locks, double-buffering, CRC windows/results, static-screen detection, stereo/3D, global sync, GSL, DRR, p-state, encryption, and status readback.

Several fields represent write-one/clear, status, pending, or enable bits by convention in their names, for example `*_CLEAR`, `*_STATUS`, `*_PENDING`, `*_INT_EN`, `*_INT_STATUS`, and `*_ACK`. Correct mask/shift values are therefore stateful contracts with hardware even though the header itself is static data.

## Dependencies

- Direct known include users for this generated DCN 4.2.0 mask header include:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, supplies the register addresses paired with these field layouts.
- Display code commonly consumes these symbols through token-pasting macros such as `SF(...)`, `SRI(...)`, `REG_FIELD(...)`, or generation-specific register-list macros. Exact macro spelling is part of the API.
- Runtime MMIO access depends on AMD DC register helpers such as read/write/update wrappers and the resource tables that bind offsets, shifts, and masks to hardware blocks.
- Adjacent generated ASIC headers for nearby DCN versions are useful for comparison but are not substitutes; this file is the DCN 4.2.0 register-field contract.

## Risks And Invariants

- Exact generated values are the key invariant. Changing a single shift or mask can silently corrupt MMIO field programming even when compilation succeeds.
- Shift and mask pairs must stay aligned. A correct field requires both macros to describe the same bit range; this range contains partial register groups at both boundaries, so chunk-local pair counts are not expected to match.
- Token-pasting consumers require exact names. Renaming `OTG0_OTG_GLOBAL_SYNC_STATUS__VUPDATE_EVENT_CLEAR_MASK` or changing instance prefixes such as `FMT2`/`FMT3`, `OPPBUF1`/`OPPBUF2`/`OPPBUF3`, or `OTG0`/`OTG1` can break builds or misbind register tables.
- Repeated instance blocks are intentionally similar but instance-specific. Copying an instance prefix incorrectly can compile while programming the wrong pipe, formatter, ODM segment, or timing generator.
- Some masks occupy high bits such as `0x80000000L`, and many full-register fields use `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when combining masks and shifted values.
- Status and clear fields can be behaviorally sensitive. Misprogramming fields named `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, `*_DOUBLE_BUFFER_PENDING`, or `*_UPDATE_LOCK` can lose interrupts, leave stale pending state, or disturb timing updates.
- OTG timing fields control display scanout. Incorrect values can affect vblank/vupdate sequencing, DRR timing, global sync lock, CRC capture, stereo/3D selection, or static-screen detection.
- Generated formatting and ordering are not executable requirements, but they are useful review aids. Manual edits should avoid reformatting large unrelated regions because it obscures generated-register diffs.

## Unresolved Cross-Chunk References

- Lines before 32786 contain the start of `DPG1_DPG_COLOUR_B_CB`, including the corresponding shift macros. This chunk begins with only the two mask macros for that register.
- Lines after 35338 contain the rest of `OTG1_OTG_3D_STRUCTURE_CONTROL`, including `OTG_3D_STRUCTURE_F_COUNT__SHIFT` and all masks for the register.
- Later chunks are needed for the remainder of `OTG1` after 3D structure control and any subsequent OTG/OPTC blocks in this generated header.
- The source generator or register database that produced these constants is not visible in this chunk, so hardware-authoritative reasons for field widths, reserved gaps, and instance-specific omissions remain external.
- The matching offset header and DCN 4.2 resource/register-list code are required to map these field definitions to absolute MMIO addresses and to identify which subset is used on each ASIC configuration.


### chunk_ff7cf55a64cf_0015 lines 35339-37806

# Chunk Research: chunk_ff7cf55a64cf_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 35339-37806

## Scope

This chunk is a generated-style DCN 4.2.0 shift/mask header slice. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD display code to pack, update, poll, and decode hardware register fields.

The range is data-only preprocessor content. It has no functions, structs, enums, branches, loops, direct MMIO access, or local runtime state. It contains the tail of the `OTG1_OTG_3D_STRUCTURE_CONTROL` field group, the end of the OTG1 timing-generator block, complete visible OTG2 and OTG3 timing-generator/misc blocks, the OPTC misc block, a DC perfmon15 block, and the beginning of the DIO DDC/I2C block. It ends mid-register at `DC_I2C_DDC2_SPEED`.

Visible address-block comments divide the content into:

- End of `dce_dc_optc_otg1_dispdec`, from `OTG1_OTG_3D_STRUCTURE_CONTROL` tail through OTG1 GSL, master-update, DRR, DTO, request, pipe-update, pstate, encryption, and spare-register fields.
- `dce_dc_optc_otg2_dispdec`, covering OTG2 horizontal/vertical timing, trigger, status, snapshot, interrupt, update-lock, double-buffer, vertical-interrupt, CRC, static-screen, 3D, GSL, global-sync, master-update, DRR, DTO, request, pipe-update, pstate, encryption, and spare fields.
- `dce_dc_optc_otg3_dispdec`, repeating the same OTG timing-generator field families for instance 3.
- `dce_dc_optc_optc_misc_dispdec`, covering GSL source selection, OPTC DLPC/clock control, ODM memory power control/status, and a misc spare register.
- `dce_dc_optc_optc_dcperfmon_dc_perfmon_dispdec`, covering DC perfmon15 counter control, state, interrupt/ack, value, and readback fields.
- Start of `dce_dc_dio_dout_i2c_dispdec`, covering common DC I2C control/arbitration/interrupt/status fields, DDC1-DDC5 hardware status, DDC1 speed/setup, and most of DDC2 speed.

## APIs And Data Defined

- The exposed API is a flat set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- OTG1 tail fields include 3D structure frame count masks, GSL vsync-gap configuration/status, master-update mode/lock controls, clock enable/gating/reset/status bits, vstartup/vupdate/vready timing parameters, global sync interrupt/status fields, GSL windows, vupdate keepout, global update-lock controls, DRR timing interrupt/status, DRR vtotal ranges, DTO phase/modulo, request mode, pipe-update pending status, pstate keepout, encryption level, and spare bits.
- OTG2 and OTG3 each define the full visible per-instance timing-generator register family. Major field groups include horizontal total/blank/sync and timing divide controls; vertical total/min/max/mid, DRR selection, stop count, blank/sync, nominal vsync interrupt, and force-lock controls; trigger A/B source/pipe/polarity/edge/delay/clear fields; force-count-now fields; stereo/interlace controls and status; pixel readback; live status and counters; snapshot controls and frame/position capture; interrupt masks and types; update locks and double-buffer pending bits; vertical interrupt 0/1/2 line and status/clear/type fields; CRC enables, window controls, signature data, readbacks, and one-shot pending bits; static-screen controls; 3D structure controls; GSL/global-sync/master-update controls; DRR state; DTO state; request mode; pipe-update status; pstate; encryption; and spare registers.
- OPTC misc macros define source routing for GSL ready and timing-sync signals (`GSL_SOURCE_SELECT`), DLPC snapshot muxing, OPTC clock gate/status/test clock controls, and ODM memory power force/disable/status fields for memories 0 through 7.
- Perfmon15 macros define counter event selection, counted-value source/type, increment/run/active/restart/interrupt controls, counter state selectors for counters 0 through 7, perfmon run state/report count, count-off interrupt controls, interrupt status/ack bits for counters 0 through 7, high/low value fields, and read selectors.
- DC I2C macros define command-engine control (`GO`, soft reset, send reset, SW status reset, DDC select, transaction count, debug ref select), arbitration between SW/DMCU users, interrupt status/ack/mask bits for software and DDC1-DDC6/DDCVGA hardware completion, software transfer status/error/NACK bits, DDC1-DDC5 hardware status and EDID-detect state, DDC1 speed/setup timing/enables, and the beginning of DDC2 speed fields.

## Control Flow

There is no local control flow. These macros influence runtime control flow only after consumers paste register and field names into register helper tables.

The typical consuming flow is:

1. DCN 4.2 code includes the matching offset header and this `dcn_4_2_0_sh_mask.h` header.
2. Register-list macros such as `SF(...)`, `I2C_SF(...)`, `SR(...)`, and `SRI(...)` name a register and field.
3. Token-pasting expands those names into the `__SHIFT` and `_MASK` constants in this file.
4. Runtime helpers such as `REG_UPDATE`, `REG_GET`, `REG_SET`, and related table-driven accessors use the constants to manipulate MMIO fields.

Visible consumers include `sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.h`, which loads many OTG and GSL fields through `SF(...)`, and `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h`, which loads I2C fields through `I2C_SF(...)`. Runtime code then uses those tables for display timing setup, global swap lock, CRC capture, interrupts, and DDC/I2C transfers.

## State And Data Effects

- The chunk itself is immutable compile-time data and has no side effects.
- The constants describe mutable hardware state in OTG timing generators 1-3, OPTC misc, DC perfmon15, and DIO I2C/DDC logic.
- OTG state represented here includes programmed timing boundaries, active/blank/sync status, frame/vblank/hv counters, interlace/stereo state, force-vsync and trigger events, snapshot state, update-lock and double-buffer pending state, static-screen detection, DRR timing state, DTO values, pstate keepout state, encryption requirement, and CRC data.
- Global synchronization state represented here includes GSL source selection, GSL windows, vsync-gap detection, global/master update locks, vstartup/vupdate/vready events and interrupt status/clear controls, and digitizer update position/field/eye selection.
- Perfmon state represented here includes event selection, run/count-off controls, counter state, counter interrupt status/ack, and 48-bit-style value readback split across high/low fields.
- I2C/DDC state represented here includes the selected DDC line, transaction count, software command start/reset state, arbitration request/done flags, hardware/software completion interrupts, software errors such as timeout/abort/NACK/buffer overflow, EDID-detect status for several DDC engines, and DDC timing/setup values.

## Dependencies

- This file supplies field masks and shifts only. The matching address and base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, outside this chunk.
- Direct include users for this exact header include DCN 4.2 resource, IRQ, GPIO, clock-manager, and DMUB code, such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`.
- `dcn42_optc.h` depends on OTG/GSL/CRC/global-control field names matching its `SF(...)` table entries. Although that table often names `OTG0_*` macros directly, the same layout is repeated by instance-specific OTG1/OTG2/OTG3 macro families in this chunk for offset-table instancing and IRQ/resource tables.
- `dce_i2c_hw.h` depends on the common I2C field names exposed here through `I2C_COMMON_MASK_SH_LIST_*`, especially `DC_I2C_CONTROL`, `DC_I2C_ARBITRATION`, `DC_I2C_SW_STATUS`, `DC_I2C_DDC1_SPEED`, and `DC_I2C_DDC1_SETUP`.
- IRQ service code depends on the vertical interrupt and vupdate/no-lock status fields being numerically correct for source-id handling and interrupt acknowledgement.
- Nearby generated DCN headers contain similar macro families, but the values here are the DCN 4.2.0 contract and should not be inferred from older ASIC generations.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong mask or shift can still compile but cause the driver to write, poll, clear, or acknowledge the wrong hardware bits.
- Each shift and mask pair must agree on field width and low bit. Multi-bit fields such as line counts, vtotal ranges, GSL windows, CRC window coordinates, perfmon event selectors, DDC prescale, and transaction counts are especially sensitive.
- Token-pasted names are API surface. Renaming register prefixes, field names, `_MASK`, or `__SHIFT` suffixes breaks compile-time table initialization.
- Repetition across OTG2 and OTG3 is intentional. Instance prefixes must not be collapsed or copied across the wrong OTG instance, because the same field layout controls different timing-generator hardware.
- Several fields are handshake or event bits (`*_CLEAR`, `*_ACK`, `*_PENDING`, `*_OCCURRED`, `*_INT_STATUS`, `*_MASK`, `*_REQ`, `*_DONE`). Incorrect masks can produce stuck waits, lost interrupts, accidental write-one-to-clear acknowledgements, or missed I2C completion/error handling.
- `DC_I2C_INTERRUPT_CONTROL` has fields named `*_MASK_MASK` because the hardware field is named `*_MASK` and the generated suffix is also `_MASK`. This is ugly but intentional API spelling for token-pasted consumers.
- `OTG*_OTG_DRR_CONTOL2` appears misspelled as `CONTOL2` rather than `CONTROL2`. That spelling is part of the generated register name and must remain consistent with offset and consumer macros.
- Full-register masks such as `0xFFFFFFFFL` describe 32-bit payload/readback fields; narrowing or sign-changing them would affect helper packing on 32-bit and 64-bit builds.
- The file is generated-style hardware definition data. Manual sorting, deduplication, or cosmetic cleanup is risky because apparent repetition often maps to separate hardware instances.

## Unresolved Cross-Chunk References

- Lines before 35339 contain the beginning of `OTG1_OTG_3D_STRUCTURE_CONTROL`, including earlier `__SHIFT` definitions for fields whose masks continue at the start of this chunk.
- Lines after 37806 contain the remaining `DC_I2C_DDC2_SPEED` mask, subsequent DDC2 setup/status fields, and likely additional DDC/I2C transaction/data/timebase definitions needed for a complete I2C engine view.
- Register offsets, base indexes, reset values, access types, and reserved-bit semantics are not present in this shift/mask chunk and must be resolved from `dcn_4_2_0_offset.h`, ASIC register specifications, or consuming driver code.
- Valid enumerated values for fields such as trigger source select, GSL ready source, perfmon event select, I2C DDC select, interrupt type, stereo/interlace modes, and pstate/encryption levels are not documented in this header slice.
- The actual per-instance mapping between generic register-table entries and OTG1/OTG2/OTG3 names is assembled in resource and OPTC code outside this chunk.


### chunk_40fe6af70fd7_0016 lines 37807-40214

# Chunk Research: chunk_40fe6af70fd7_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 37807-40214

## Scope

This chunk is a generated AMD DCN 4.2 register shift/mask header slice. It contains no executable functions, structs, enums, or inline helpers. Its API surface is the set of `#define` constants naming register bitfield shifts and masks. Driver code uses these constants with register access helpers to pack, update, and decode hardware register fields.

The chunk starts in the middle of `DC_I2C_DDC2_SPEED`: only `DC_I2C_DDC2_SPEED__DC_I2C_DDC2_PRESCALE_MASK` is inside this chunk, while the related shifts and other masks are above the requested range. It ends after the complete `DP0_DP_AUXLESS_ALPM_CNTL2` field definitions; the next chunk continues with `DP0_DP_AUXLESS_ALPM_CNTL3`.

## Register Blocks Covered

- DC I2C/DDC control:
  - Completes part of DDC2 speed, then defines DDC2-DDC5 setup fields for data/clock drive, EDID detect, enable, delays, and time limits.
  - Defines DDC3-DDC5 speed fields for threshold, stall filtering, start/stop timing, and prescale.
  - Defines `DC_I2C_TRANSACTION0` through `DC_I2C_TRANSACTION3` transaction descriptors: read/write direction, stop-on-NACK, start/stop control, and byte count.
  - Defines indexed I2C data access and EDID detect control.
  - Defines `DC_I2C_READ_REQUEST_INTERRUPT` bits for DDC1-DDC6 and DDCVGA request occurred/int/ack/mask plus global ack-enable and interrupt-type controls.

- DIO misc:
  - Defines scratch registers `DIO_SCRATCH0` through `DIO_SCRATCH7`.
  - Defines DP ALPM wakeup interrupt status bits per DIGA-DIGG.
  - Defines memory power state/control fields for I2C and DPA-DPG memories, including light-sleep disable/force state.
  - Defines DIO clock gating controls for display, reference, SOC, symbol, front-end, DP reference, and HDCP-related clocks.
  - Defines power-management reset/busy fields, HDMI RX status timer fields, PSP interrupt status/clear fields, and DIO enable status.

- DIG stream mapper:
  - Defines `DIG0_STREAM_MAPPER_CONTROL` through `DIG4_STREAM_MAPPER_CONTROL`, each exposing a `DIG_STREAM_LINK_MAPPER` bitfield. These map DIG streams to link instances.

- DC perfmon instance 16:
  - Defines performance counter control, state, perfmon control, current-value interrupt/miscellaneous fields, and low/high counter value fields.
  - Important state fields include counter enable/reset/clear, test debug index/data, counter mode, event select, windowing, overflow, accumulated value, and interrupt clear/status/mask.

- VPG0 generic/secondary data packet controls:
  - Defines generic packet data indexing and byte lanes.
  - Defines frame-update and immediate-update controls for VPG generic packets 0-14, with matching pending bits.
  - Defines generic lock/conflict status and clear, VPG memory power controls, and ISRC1/2 indexed data access.

- APG0 audio packet generator:
  - Defines reset and enable controls, DP audio stream ID, ASP channel count override, debug generator controls, packet source selection, ACP and audio info debug fields.
  - Defines IEC 60958 channel-status fields, audio CRC control/result fields, ramp debug controls, status/overflow/clear fields, debug audio DTO fields, memory power controls, and spare register.

- DME0 metadata engine:
  - Defines metadata hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable fields, missed-transmission status/clear, and memory power controls.

- DIG0 display encoder front-end/back-end, HDMI, and TMDS:
  - Defines FE source/stereosync/bypass, FE clock mode/enable/reset/gated-clock statuses, FE enable, output CRC, test/random pattern, and FIFO controls/status.
  - Defines HDMI metadata, core HDMI control/status, audio packet delay, ACR send/select/source/auto-send/N-multiple, VBI packet sends, infoframe and generic packet controls 0-10, Dolby Vision related fields, DB pending/taken/lock/disable, ACR CTS/N programmed and readback values, and FE audio source/APG clock enable.
  - Defines BE clock mode/enable/reset/HDCP reset, BE source selection, dual-link/swap/RB switch/HPD select, BE enable, TMDS sync/control character/pattern/DC balance/control-bit generation fields, and DIG version type.

- DP0 DisplayPort link/stream block:
  - Defines link training and status, pixel format, MSA colorimetry/misc/timing/VBID, lane configuration, video stream enable/status/defer/keepout, steer FIFO, DPHY controls, training pattern selection, symbols, 8b/10b, PRBS, scrambler, CRC controls/results/status, TU control, pixel-format double-buffering, secondary-data packet control, audio N/M/readbacks, timestamp, packet control, MSE rate/SAT/update/status/link timing/misc, HBR2 pattern, hblank, MSO controls, SEC controls 2-7, DP double-buffer control/status, metadata transmission, ALPM control, GSP8-GSP11 controls, GSP enable double-buffer status, and AUX-less ALPM controls 1-2.

## API Surface

Every macro follows the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned 32-bit bit mask.

Consumers are expected to combine a field value with `SHIFT` and `MASK`, usually through AMD register helper macros rather than by open-coded arithmetic. The constants are effectively ABI-like for the DCN 4.2 hardware register layout: renaming or changing a value would break callers that program or decode those fields.

## Control Flow and State

There is no C control flow in this chunk. The hardware state represented by the fields includes:

- I2C/DDC transaction state and interrupts.
- DIO memory/clock/power-management state.
- Performance counter enable, window, overflow, and interrupt state.
- Generic packet update and pending state for VPG/DP/HDMI packets.
- Audio packet generator enable, debug, CRC, FIFO overflow, and DTO state.
- DIG front-end/back-end enable/reset/FIFO/CRC/test-pattern state.
- HDMI packet scheduling, audio clock regeneration, metadata, Dolby Vision, and double-buffer state.
- DisplayPort stream/link state, DPHY/FEC/scrambler/CRC state, MST/MSE slot allocation state, secondary packet scheduling, MSO, GSP, and ALPM/AUX-less ALPM state.

Several fields are write-to-command or write-to-clear style by naming convention, such as `*_ACK`, `*_CLEAR`, `*_CLR`, `*_RESET`, `*_SEND`, `*_DB_TAKEN_CLR`, and `*_TRANSMISSION_MISSED_CLR`. Several fields are status/pending/readback style, such as `*_STATUS`, `*_PENDING`, `*_TAKEN`, `*_DONE`, `*_ACTIVE`, `*_MISSED`, and `*_READBACK`. Correct call-site behavior depends on the hardware register semantics outside this header.

## Dependencies

- This header depends on the generated DCN 4.2 register map and must match companion address headers for the same ASIC generation. The macros only define field positions; register addresses are elsewhere.
- The naming is coupled to AMD display core register helper conventions that construct register field lists from `REG__FIELD` names.
- Many blocks are channelized or instanced by name: DDC1-DDC6/DDCVGA, DIG0-DIG4, DIGA-DIGG, APG0, VPG0, DME0, and DP0. Cross-instance code likely expects matching definitions for other DIG/DP/APG/VPG instances in other ranges of this oversized file.
- Fields such as HDMI, DP, MSA, MSE, MSO, GSP, ALPM, FEC, HDCP, Dolby Vision, IEC 60958, ACP, and ISRC are tied to display protocol specifications, but this header does not encode semantic validation rules.

## Risks

- Because the file is generated register metadata, hand editing any shift or mask risks silent hardware programming failures.
- The chunk boundary splits `DC_I2C_DDC2_SPEED`; a reader using only this report would miss the DDC2 threshold/filter/start-stop shift/mask definitions and the DDC2 prescale shift from the preceding chunk.
- Bitfield names with suffixes like `_MASK_MASK` are generated from fields that themselves end in `_MASK`; tooling must not collapse or deduplicate these names.
- Some mask widths are broad, including full 32-bit fields and high-bit fields such as `0x80000000L`; consumers must preserve unsigned/register-width behavior when manipulating them.
- Write-one-to-clear or command-like fields cannot be safely inferred from masks alone. For example, clear/ack/send/reset fields require hardware-sequence knowledge from call sites or register documentation.
- Many repeated packet controls have numbered generic/GSP fields. Off-by-one mistakes in generated tables or manual mapping would affect packet scheduling and double-buffering.
- Several status/control fields share registers, so read-modify-write callers must mask carefully to avoid clearing sticky status or asserting command bits unintentionally.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `DC_I2C_DDC2_SPEED`, including the comment header and most field definitions.
- Earlier chunks likely define DDC1 speed/setup/status fields and possibly DDC6/DDCVGA setup/status fields that are referenced by the shared read-request interrupt register in this chunk.
- Later chunks continue the DP0 AUX-less ALPM register family with `DP0_DP_AUXLESS_ALPM_CNTL3` and following DP0 symbol-count/status registers.
- Address definitions for all registers named here are outside this `*_sh_mask.h` chunk and must be correlated with companion generated address headers.
- Equivalent definitions for other instances, such as DP1+, DIG5+, APG1+, VPG1+, or DME1+, are not visible in this chunk and must be checked elsewhere before generalizing instance behavior.


### chunk_ae2c890a6b19_0017 lines 40215-42634

# Chunk Research: chunk_ae2c890a6b19_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 40215-42634

## Scope and Role

This chunk is a generated DCN 4.2.0 shift/mask header segment. It contains only C preprocessor constants for hardware register fields: no functions, structs, enums, include directives, conditionals, or executable driver logic.

Within this range there are 2,166 `#define` entries across 2,420 source lines and nine visible `addressBlock` comments. Each field normally appears as a `__SHIFT` macro plus a matching `_MASK` macro. These symbols are consumed with matching register offsets from `dcn_4_2_0_offset.h` by AMDGPU display register-access helpers.

The chunk starts mid-address-block in the tail of `DP0` DisplayPort definitions at `DP0_DP_AUXLESS_ALPM_CNTL3`. Earlier `DP0` link, stream, secondary packet, and initial ALPM fields are outside this line range. The chunk ends inside `DIG2_DIG_TEST_PATTERN`; remaining masks for that register and the rest of the `DIG2`/`DP2` family continue after line 42634.

## Visible API Surface

The public API is entirely macro based. Macro names encode hardware instance, register, field, and whether the value is a shift or mask, for example `DP1_DP_SEC_CNTL2__DP_SEC_GSP4_SEND__SHIFT` or `DIG1_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH_MASK`.

Major visible groups are:

- Tail of `DP0` link/stream support: AUX-less ALPM control and interrupt status, stream and link symbol counters, panel replay tunneling optimization, and DPHY fast-training control/status.
- `dce_dc_dio_dig1_vpg_vpg_dispdec`: `VPG1` generic packet indexed data access, frame-update and immediate-update controls for generic packets 0-14, pending status bits, VPG memory power controls, and ISRC1/ISRC2 indexed data.
- `dce_dc_dio_dig1_apg_apg_dispdec`: `APG1` audio packet generator reset/enable state, debug packet/audio info fields, IEC 60958 channel-status debug words, audio CRC controls/results, debug ramp generation, audio FIFO/output status, debug audio DTO controls, memory power, and spare bits.
- `dce_dc_dio_dig1_dme_dme_dispdec`: `DME1` metadata engine control and memory power control. Fields include requestor ID, engine enable, stream type, double-buffer pending/taken flags, taken/missed clear bits, DB disable, and transmission-missed status.
- `dce_dc_dio_dig1_dispdec`: `DIG1` front-end and back-end stream-encoder fields. This includes source selection, FE clock/reset/gating, FE enable, output CRC, clock/test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, HDMI status, HDMI GC, HDMI double-buffer control, ACR N/CTS programming and readback, audio control, BE clock/control/enable, TMDS control characters and sync/DC-balance generation, and the DIG version register.
- `dce_dc_dio_dp1_dispdec`: most of the `DP1` stream/link encoder field layout. This covers link status, pixel format, MSA colorimetry/misc/timing values, stream control, steer FIFO, DPHY controls and training/test/CRC state, TU control, pixel-format double-buffering, secondary data packet controls, audio N/M/timestamp fields, MSE/MST slot allocation tables and status, HBLANK/MSO controls, GSP secondary packet send controls, DP double-buffer controls, metadata transmission, ALPM and AUX-less ALPM, GSP8-GSP11 enable/DB status, symbol counters, panel replay tunneling optimization, and fast-training control/status.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`: `VPG2` generic packet, frame-update, immediate-update, status, memory power, and ISRC data fields. This mirrors the `VPG1` layout in this chunk.
- `dce_dc_dio_dig2_apg_apg_dispdec`: `APG2` audio packet generator fields mirroring `APG1`, including reset/enable, debug generation, packet/audio debug payloads, 60958 channel status, audio CRC, ramp, status, DTO, memory power, and spare fields.
- `dce_dc_dio_dig2_dme_dme_dispdec`: `DME2` metadata engine and memory power fields mirroring `DME1`.
- Start of `dce_dc_dio_dig2_dispdec`: `DIG2` FE source/clock/enable, output CRC, clock pattern, and the beginning of test pattern fields.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is preprocessor symbol substitution after the header is included.

The implied runtime control flow lives in downstream display code. Driver code chooses a logical block instance, uses register-list macros to map generic names such as `DP_SEC_CNTL2`, `HDMI_GENERIC_PACKET_CONTROL0`, `DME_CONTROL`, or `VPG_GSP_FRAME_UPDATE_CTRL` to concrete instance-prefixed registers, and then uses these masks/shifts through helpers such as `REG_UPDATE`, `REG_SET`, and `REG_GET`.

Several visible register groups imply ordered hardware interactions that this header cannot enforce:

- Indexed VPG packet access requires programming `VPG_GENERIC_DATA_INDEX` before using the byte-wide data fields.
- VPG frame/immediate update controls have corresponding pending bits; software normally sets update bits and may poll or observe pending state.
- DME metadata control has double-buffer pending/taken/missed flags and clear bits; correct sequencing depends on the metadata programming path.
- HDMI generic packet and DP secondary packet controls split send/continuous/line controls across many packed registers, with pending/status bits in adjacent fields.
- DP MSE/MST slot allocation uses `DP_MSE_SAT0` through `DP_MSE_SAT2` plus `DP_MSE_SAT_UPDATE`; consumers must program slot/source fields and then trigger/update as a unit.
- ALPM, AUX-less ALPM, panel replay, and fast-training fields interact with link training and vertical-blank timing; the masks expose bit positions but not timing rules.
- APG audio CRC and FIFO status fields include done/status/clear bits whose read/write side effects are only known from hardware metadata or consumer code.

## State and Data Model

This chunk models hardware state as immutable bit-layout constants. The software-owned data model is external; here, each macro describes a field position and width inside a 32-bit register.

Important state domains visible in the chunk include:

- DisplayPort link and video stream state: link training complete/status, embedded-panel mode, pixel encoding/component depth/dynamic range, MSA values, VBID, stream enable/blanking/status, steer FIFO selection, DPHY lane/symbol controls, training patterns, 8b/10b and scrambling controls, DPHY CRC, transfer-unit parameters, HBLANK, MSO mode/counts, and stream/link symbol counters.
- DisplayPort secondary packet state: `DP_SEC_CNTL`, `DP_SEC_CNTL1`, and `DP_SEC_CNTL2` through `DP_SEC_CNTL7` expose audio, timestamp, metadata, GSP, and PPS send/continue/pending style fields. These include fields for GSP4-GSP14, GSP8-GSP11 DB status, metadata transmission line references, and ALPM-related packet controls.
- MST/MSE state: slot allocation table fields encode stream source and slot counts for multiple allocation entries, update triggers, link timing, misc control, and status readback for the same allocation table entries.
- Low-power and replay state: ALPM and AUX-less ALPM fields encode sleep pattern/line timing, FEC wake timing, hardware-mode enable/status/current state, frame number, interrupt mask/occurred/status/clear, and wakeup frame/line reporting. Panel replay tunneling optimization exposes enable, double-buffer enable, and pending bits.
- VPG generic-packet state: each VPG instance exposes indexed generic data bytes, frame-update and immediate-update request bits for generic packets 0-14, pending bits for the same slots, generic double-buffer pending/current status, memory power state, and indexed ISRC1/2 data bytes.
- APG audio state: reset/done, APG enable and DP stream ID, ASP channel-count override, debug generation payload controls, ACP/audio-info debug fields, IEC 60958 channel status words, audio CRC enable/count/channel/result/done/clear, debug ramp min/max/inc/dec data, audio output/fifo overflow status, debug DTO base/multiplier/divider, output-active status, and APG memory power state.
- DME metadata state: metadata engine enable, requestor ID, stream type, DB pending/taken/taken clear, DB disable, transmission missed/missed clear, and DME memory power state.
- DIG/HDMI/TMDS state: FE/BE source, clock/reset/gating and enable bits; output CRC setup/result; test pattern and random pattern state; FIFO watermarks/limits and stereo field handling; HDMI keepout, scrambling, deep color, audio/ACR/VBI/infoframe/generic-packet controls; ACR N/CTS programmed and readback fields; TMDS control characters, sync patterns, DC balancer, and generated control bits.

The repeated `DIG1`/`VPG1`/`APG1`/`DME1` and `DIG2`/`VPG2`/`APG2`/`DME2` groups are instance-specific copies. They expose similar field layouts with different register prefixes; callers must select the correct physical instance rather than treating same-shaped macros as interchangeable.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, supplies register addresses and base indices for these same symbolic register names.
- DCN 4.2 resource/register-list code maps generic driver-facing register names to instance-prefixed hardware symbols. Visible consumers in this tree include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.h`, which lists DIG HDMI generic packet controls, DP secondary controls, DME controls, and VPG controls.
- DIO stream encoder headers and implementations consume these field names through `SE_SF(...)` and register helper macros. Related patterns are visible in `dcn42_dio_stream_encoder.h` for HDMI color fields and in older DCN stream encoder headers for DP secondary/GSP, HDMI generic packet, and DME metadata fields.
- VPG code uses `VPG_GSP_FRAME_UPDATE_CTRL` fields to request per-generic-packet frame updates.
- Link encoder code uses `DP_MSE_SAT*` and `DP_MSE_SAT_UPDATE` fields for MST slot allocation programming.
- APG/DME/VPG/DIG semantics depend on DCN 4.2 hardware register metadata. This header does not include reset values, access permissions, legal enum values, timing restrictions, or write-one-to-clear annotations.

## Risks and Invariants

- A wrong shift or mask compiles cleanly but can cause MMIO helpers to write or read the wrong hardware bits. Risk is highest for reset/enable, clock-gating, metadata, packet-send, MST slot allocation, ALPM, interrupt-clear, and memory-power fields.
- Shift/mask pairing is the main structural invariant, but chunk boundaries break it. The start relies on prior `DP0` definitions, and the final `DIG2_DIG_TEST_PATTERN` register is incomplete in this chunk.
- Repeated instance blocks are easy to confuse. `DIG1_*` and `DIG2_*`, `DP0_*` and `DP1_*`, or `VPG1_*` and `VPG2_*` fields can have identical bit layouts but target different hardware blocks.
- Pending/status/clear fields are not distinguishable from ordinary writable controls by macro form. Consumers must know which bits are read-only, write-one-to-clear, self-clearing, latched, or double-buffered.
- Indexed data registers are under-specified in this header. For VPG generic packet and ISRC data, the index/data coupling is encoded only by names and comments.
- Several fields encode compact protocol values rather than literal units: DP pixel format, MSA misc/colorimetry, audio sample/channel status, HDMI deep-color depth, ACR values, MSE slot counts, ALPM line/frame numbers, and fast-training timing values.
- Large packed control registers for HDMI generic packets and DP secondary packets contain many adjacent one-bit fields. Automated edits or copy/paste changes risk cross-packet off-by-one errors.
- Memory power fields in VPG/APG/DME blocks expose force/disable/state/default-low-power controls; incorrect programming could affect block availability or power-management behavior outside the local encoder path.

## Unresolved Cross-Chunk References

- The `DP0` address block begins before line 40215. Full `DP0` coverage requires the previous chunk for link controls, MSA, secondary packet controls, MSE/MSO, and initial ALPM fields.
- The `DIG2_DIG_TEST_PATTERN` definition is cut off at line 42634. Its remaining masks, subsequent `DIG2` FIFO/HDMI/TMDS fields, and the corresponding `DP2` block are expected in later chunks.
- Whole-file instance symmetry cannot be established from this chunk alone. `DIG0`/`DP0` earlier fields and later `DIG3`/`DIG4` or `DP2+` blocks must be merged to determine all supported DIO instances.
- Register offsets and base indices are outside this file and must be resolved from the companion offset header chunks.
- Runtime users and exact access rules are outside this generated header. The merged report should connect these macros to DCN 4.2 stream encoder, link encoder, VPG, APG, DME, resource, and power-management code paths.
- Hardware reset values, enum meanings, write-clear behavior, and timing constraints remain unresolved without the ASIC register specification or generator metadata.


### chunk_58a67541e1ef_0018 lines 42635-45035

# Chunk Research: chunk_58a67541e1ef_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 42635-45035

## Scope

This chunk is a generated-style slice of the DCN 4.2.0 register shift/mask header. It defines preprocessor constants for AMD display hardware register fields; it contains no functions, structs, enums, executable statements, storage objects, or conditional compilation.

The requested range contains 2,169 `#define` lines across 217 visible register comment blocks: 1,083 `__SHIFT` constants and 1,086 `_MASK` constants. The count mismatch is due to chunk boundaries: the range starts inside `DIG2_DIG_TEST_PATTERN` after its shift definitions and first two masks, and ends after only the `DIG3_TMDS_STEREOSYNC_CTL_SEL__SHIFT` macro while its mask continues after the range.

## APIs And Data Defined

The exported API is the global C preprocessor macro namespace used by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register surfaces in this range:

- Tail of `DIG2` display encoder definitions for the `dce_dc_dio_dig2_dispdec` block: random/test pattern seed and FIFO controls; HDMI metadata, audio, ACR, VBI, generic packet, general control, double-buffer, and ACR status registers; DIG front-end/back-end audio/clock/source controls; TMDS control, feedback, sync character, control-bit, DC balancer, and CTL generator fields; and `DIG2_DIG_VERSION`.
- Full `DP2` DisplayPort block for `dce_dc_dio_dp2_dispdec`: link control/status, pixel format and MSA fields, stream enable/timing/M/N generation, link framing, DPHY training/FEC/scrambler/CRC/PRBS/test-symbol controls, TU and steer FIFO status, secondary packet/audio/GSP controls, MST/MSE/MSO slot allocation and status fields, double-buffer controls, ALPM and auxless ALPM fields, symbol counters, panel replay tunneling fields, and fast-training controls/status.
- `VPG3` video packet generator block for `dce_dc_dio_dig3_vpg_vpg_dispdec`: generic packet indexed data access, frame/immediate updates for generic slots 0-14 with pending status, generic lock/conflict status, memory power fields, and ISRC data access.
- `APG3` audio packet generator block for `dce_dc_dio_dig3_apg_apg_dispdec`: reset/enable controls, DP audio stream ID/channel override, debug generator and packet source selection, ACP and audio info debug fields, IEC 60958 channel status fields, audio CRC controls/results, ramp generator fields, status/overflow fields, debug DTO settings, memory power, and spare field.
- `DME3` dynamic metadata engine block for `dce_dc_dio_dig3_dme_dme_dispdec`: metadata hub requestor ID, engine enable, stream type, double-buffer pending/taken/disable fields, missed-transmission status/clear, and DME memory power fields.
- Start of `DIG3` display encoder definitions for `dce_dc_dio_dig3_dispdec`: FE/BE source, clock, enable, FIFO, CRC, test/random pattern, HDMI metadata/audio/ACR/VBI/generic packet/DB fields, and the first TMDS controls through the `DIG3_TMDS_STEREOSYNC_CTL_SEL` shift.

Prefix distribution in this slice is 526 `DIG2` defines, 850 `DP2` defines, 152 `VPG3` defines, 134 `APG3` defines, 26 `DME3` defines, and 481 `DIG3` defines.

## Control Flow

There is no runtime control flow in this chunk. The only observable order is generated register-map order:

1. Continue the already-open DIG2 display encoder block.
2. Enter `dce_dc_dio_dp2_dispdec` and define the DisplayPort 2 field map.
3. Enter DIG3-side VPG, APG, and DME packet/metadata sub-blocks.
4. Enter the DIG3 display encoder block and define it through the first TMDS stereo-sync field.

Runtime sequencing, polling, locking, double-buffer commits, interrupt acknowledgement, packet scheduling, and link-training decisions are implemented by driver code that includes this header and combines these masks with matching register offset macros.

## State And Data Effects

This header chunk has no direct state effects. It does not perform MMIO, mutate driver state, allocate memory, take locks, or communicate with firmware.

The constants indirectly control hardware state when consumers use them to compose register writes or decode register reads. Visible state surfaces include:

- DIG2/DIG3 encoder enable, reset, clock-gate visibility, source selection, audio muxing, FIFO reset/calibration/error reporting, output CRC, generated test patterns, and TMDS control generation.
- HDMI packet state including metadata enable/missed status, scrambling/deep-color/Dolby Vision controls, AVMUTE, audio packet errors, ACR CTS/N values, generic packet send/continuous/immediate-send state, per-packet line numbers, update-lock controls, and double-buffer pending/taken status.
- DP2 link and stream state: link training complete/status, pixel encoding and component depth, MSA timing/misc/VBID fields, stream enable/status, M/N generation, framing, FEC and DPHY status, scrambler/PRBS/CRC controls, secondary packet enable/send/pending/deadline fields, MST slot allocation, MSO secondary-packet enables, ALPM sleep/wakeup/FEC state, and fast-training status.
- VPG3 packet RAM/indexed-data state, generic packet frame/immediate update triggers, pending bits, generic conflict/lock status, ISRC indexed data, and VPG memory power state.
- APG3 audio/debug generation state, packet source selection, IEC 60958 channel status payload fields, CRC/ramp test controls, FIFO overflow status/clear, DTO configuration, and APG memory power state.
- DME3 metadata transmission state, including engine enable, stream type, metadata double-buffer state, missed transmission reporting/clear, and memory power controls.

## Dependencies

Visible and inferred dependencies:

- Paired register offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`; these shift/mask macros only describe fields, not MMIO addresses.
- AMDGPU DCN display code consumes these macros through register helper layers that shift field values, apply masks, and issue MMIO reads/writes.
- This file is likely generated from an ASIC register database. The hardware database and display IP specification are external to this chunk and define whether fields are read-only, write-one-to-clear, double-buffered, reserved, or normal controls.
- Macro names are global after inclusion. Correctness depends on the DCN 4.2.0 namespace remaining synchronized across generated offset, shift/mask, and any register-list headers.
- Several fields depend on protocol-level behavior outside this header: HDMI generic packet scheduling, DP secondary data packet/GSP ordering, MST/MSE slot allocation, ALPM wake/sleep sequencing, and fast link training.

## Risks And Invariants

- Boundary risk: lines 42635-42638 contain only the last four masks for `DIG2_DIG_TEST_PATTERN`; the register comment, all shifts, and earlier masks are before this chunk.
- Boundary risk: line 45035 defines only `DIG3_TMDS_STEREOSYNC_CTL_SEL__TMDS_STEREOSYNC_CTL_SEL__SHIFT`; the matching mask and following TMDS sync/DC-balance/generator fields are after this chunk.
- The chunk mixes writable controls, status bits, pending bits, acknowledge/clear bits, and readback fields. Consumers must preserve the semantic differences; for example `*_PENDING`, `*_STATUS`, `*_MISSED`, `*_ACK`, `*_CLR`, and readback fields are not interchangeable with enable bits.
- Double-buffered fields appear repeatedly across HDMI, DP, VPG, DME, and panel replay controls. Incorrect masks can make software believe an update is pending/taken on the wrong packet slot or can commit a stale line-number/enable value.
- Generic packet macros are highly repetitive across packet slots 0-14 for both HDMI and VPG. Copy or generation errors are difficult to spot because adjacent fields often differ only by slot number and bit offset.
- DP2 secondary packet and GSP fields interleave enable, send, pending, active, deadline-missed, any-line, line-reference, and line-number controls. Incorrect use can produce missing or late secondary data packets, especially in MST/MSO paths.
- DP2 ALPM and fast-training fields are timing-sensitive. Misprogramming sleep/wakeup line numbers, immediate/pending controls, FEC enable timing, or training state bits can affect link stability and panel wake behavior.
- DPHY/FEC/scrambler/CRC/test-pattern definitions affect link bring-up and diagnostics. A wrong shift/mask here could produce failed training, misleading CRC status, or incorrect lane/link test symbols.
- APG3 and DME3 memory power controls must be coordinated with active packet/audio/metadata operation. Incorrect preservation of power-state fields could cause packet loss or stale status reads.
- Reserved bits are mostly not named in this visible range, so consumers should avoid broad register writes and should use read-modify-write helpers where required by the register contract.

## Unresolved Cross-Chunk References

- The beginning of `DIG2_DIG_TEST_PATTERN`, including its comment, shift macros, and the masks for `DIG_TEST_PATTERN_OUT_EN` and `DIG_HALF_CLOCK_PATTERN_SEL`, is before this chunk.
- Earlier DIG2 front-end, clock, enable, output CRC, and clock pattern definitions are before line 42635 and are needed for a complete DIG2 display encoder view.
- The rest of the DIG3 TMDS block begins after this chunk, including the matching mask for `DIG3_TMDS_STEREOSYNC_CTL_SEL` and subsequent sync character, DC balancer, and CTL generator definitions.
- Later DIG3 display encoder and any following DP/VPG/APG/DME blocks are outside this chunk.
- Matching offset definitions, register access wrappers, protocol sequencing code, interrupt handlers, and hardware ownership/firmware rules are outside the requested range.


### chunk_dcd456a217b9_0019 lines 45036-47453

# Chunk Research: chunk_dcd456a217b9_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 45036-47453

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 shift/mask header. It defines C preprocessor constants for bitfield shifts and masks in DIO/DIG/VPG/APG/DME/DP display blocks. The range is data-only: it has no functions, structs, enums, runtime expressions, or include-guard boundaries.

The requested range starts inside the `DIG3` TMDS block, covers the complete `dce_dc_dio_dp3_dispdec` block, then covers the `DIG4` VPG/APG/DME/DIG blocks, and begins the `dce_dc_dio_dp4_dispdec` block. It ends inside `DP4_DP_SEC_CNTL2`, so the remaining `DP4_DP_SEC_CNTL2` fields and later DP4 fields are outside this chunk.

There are 2,167 visible `#define` lines and six visible address-block markers. Every definition follows the generated naming convention `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a large set of generated field constants consumed by AMD display register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `SE_SF`, and `LE_SF`.
- Each field normally has a pair of constants: a bit shift and a bit mask. Examples include `DP3_DP_LINK_CNTL__DP_LINK_STATUS__SHIFT` with `DP3_DP_LINK_CNTL__DP_LINK_STATUS_MASK`, and `DIG4_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH__SHIFT` with `DIG4_HDMI_CONTROL__HDMI_DEEP_COLOR_DEPTH_MASK`.
- The leading `DIG3` tail defines TMDS synchronization, TMDS control bits, DC balancer controls, generated TMDS CTL data selection/delay/invert/modulation fields, and `DIG3_DIG_VERSION`.
- The `DP3` block defines field layouts for DisplayPort link/stream controls, pixel format, MSA colorimetry and timing, DPHY training/test/CRC/scrambler/PRBS controls, transfer-unit status, double-buffer controls, secondary data packet controls, generic secondary packet slots, MST/MSE stream allocation tables, MSO controls, metadata transmission, ALPM/auxless ALPM, symbol counters, panel replay tunneling optimization, and fast-training status.
- The `VPG4` block defines generic packet access/data fields, frame-update and immediate-update controls for generic packet slots 0-14, VPG generic status/conflict fields, memory power fields, and indexed ISRC data access fields.
- The `APG4` block defines audio packet generator debug controls and APG memory power state controls.
- The `DME4` block defines metadata engine enable/requestor/stream-type/double-buffer/missed-transmission fields and DME memory power controls.
- The `DIG4` block defines stream encoder/front-end and back-end fields, HDMI metadata and packet controls, HDMI status, ACR CTS/N fields, generic HDMI packet controls for slots 0-14, HDMI double-buffer status, audio stream source selection, TMDS controls, output CRC/test pattern/FIFO fields, and `DIG4_DIG_VERSION`.
- The visible `DP4` block repeats the DP3-style DisplayPort definitions for instance 4 through `DP4_DP_SEC_CNTL2__DP_SEC_GSP1_SEND_ANY_LINE__SHIFT`.

## Control Flow

There is no runtime control flow in this header slice. The control flow impact is indirect through token-pasting register helpers:

1. DCN 4.2.0 source includes `dcn_4_2_0_offset.h` and this matching `dcn_4_2_0_sh_mask.h`.
2. Resource and hardware object setup code builds register-address tables from offset macros, then builds field shift/mask tables from this header.
3. Runtime display code calls helpers such as `REG_UPDATE(HDMI_GENERIC_PACKET_CONTROL0, HDMI_GENERIC0_SEND, value)` or `LE_SF(DP0_DP_DPHY_CNTL, DPHY_FEC_EN, mask_sh)`.
4. Those helpers rely on the generated register/field constants to isolate, shift, and merge the correct bits in MMIO register values.

The visible fields therefore shape display behavior during stream/link encoder setup, HDMI/DP packet scheduling, DisplayPort training, MST/MSO slot allocation, ALPM transitions, metadata transmission, FIFO/reset handling, audio clock-regeneration programming, and debug/status polling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to modify hardware state in DIG3, DP3, VPG4, APG4, DME4, DIG4, and DP4 blocks.
- Status and acknowledge fields expose hardware state, including DP link training completion/status, stream enable/status, FIFO reset/overflow, DPHY CRC validity and phase errors, MSE allocation status, DP/HDMI packet pending/taken bits, ALPM wakeup/enable state, fast-training completion, VPG conflict status, HDMI active AVMUTE/audio error, and metadata transmission missed flags.
- Control fields program hardware state, including stream enables, pixel format/depth, DP M/N generation, training pattern and DPHY test modes, FEC/scrambler/PRBS controls, secondary packet slot enables and line numbers, HDMI generic packet sends and line references, audio ACR CTS/N values, TMDS symbol/control generation, memory power forcing, and metadata engine enablement.
- Several fields are paired with `*_PENDING`, `*_TAKEN`, `*_ACK`, `*_CLR`, or `*_STATUS` bits. Callers must respect the expected hardware handshake; this file only supplies bit positions.

## Dependencies

- Direct DCN 4.2.0 include users include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`.
- `dcn42_resource.c` includes both this mask header and `dcn_4_2_0_offset.h`; its `SR`/`SR_ARR` macros build addresses from generated offsets while field tables rely on these shift/mask names.
- Stream encoder dependencies are visible through register-list and mask-list families such as `SE_DCN35_REG_LIST`, `SE_COMMON_MASK_SH_LIST_DCN35`, and related DCN 4.2 DIO stream encoder code. Those macros expect fields like `HDMI_GENERIC*_SEND`, `HDMI_ACR_*`, `DP_SEC_*`, `DME_CONTROL`, `DIG_FE_*`, and `DIG_FIFO_*`.
- Link encoder dependencies are visible through `LINK_ENCODER_MASK_SH_LIST_DCN35` and related DCN 4.2 link encoder code. It expects DP DPHY, TMDS, link-training, MSE SAT, DP config, and DIG back-end fields that this chunk defines for DP3/DP4/DIG4 instances.
- VPG dependencies are visible through `dcn31_vpg.h`, whose register and mask lists expect VPG generic packet access/data/update/status/memory-power fields matching the VPG4 definitions in this range.
- The matching offset header supplies register addresses; this chunk supplies only field positions and masks. Correct MMIO access requires both headers and the base-offset table in the DCN 4.2 resource context.

## Risks And Invariants

- Exact generated macro names are an ABI-like contract for token-pasting macros. Renaming a register prefix, field name, `__SHIFT` suffix, or `_MASK` suffix can break compilation or silently disconnect a field from its consumer.
- Numeric shift/mask fidelity is critical. A one-bit error can cause register helpers to modify adjacent hardware controls, especially in dense packet-control registers where every bit or nibble represents a different packet slot.
- DP3 and DP4 blocks are intentionally near-duplicates for different hardware instances. Copy/paste or regeneration drift between instance prefixes can compile but program the wrong encoder instance if offsets and fields are mismatched elsewhere.
- Some masks cover multi-bit packed fields, such as generic packet slot nibbles, MSA timing halves, ACR CTS/N values, MSE slot counts, line numbers, and FIFO levels. Callers depend on the mask width as much as the shift value.
- Several status/clear/ack bits share registers with enable/request bits. Incorrect masks can acknowledge interrupts, clear missed-transmission flags, or trigger packet sends unexpectedly.
- HDMI and DP packet controls have double-buffer and pending/taken semantics. Field definitions alone do not enforce sequencing; consumers must still poll or clear the right status bits before reprogramming packet state.
- The visible `DP4_DP_SEC_CNTL2` group is incomplete because the range ends after `DP_SEC_GSP1_SEND_ANY_LINE__SHIFT`. Chunk-local pair validation will falsely report many missing DP4 SEC CNTL2 masks unless it accounts for continuation in the next chunk.
- The range starts at a single `DIG3_TMDS_STEREOSYNC_CTL_SEL` mask line whose matching register comment and shift are above the requested range. Chunk-local completeness checks must treat the `DIG3` opening as a cross-chunk continuation.

## Unresolved Cross-Chunk References

- Earlier lines contain the beginning of `DIG3_TMDS_STEREOSYNC_CTL_SEL` and the rest of the DIG3/VPG3/APG3/DME3 definitions, which are needed to understand the full DIG3 instance.
- Later lines contain the rest of `DP4_DP_SEC_CNTL2`, later DP4 secondary-packet controls, metadata/ALPM/status fields, and subsequent address blocks.
- The corresponding `dcn_4_2_0_offset.h` register offsets and `*_BASE_IDX` values are outside this chunk, so absolute MMIO addresses cannot be resolved here.
- The higher-level DCN 4.2 stream/link encoder implementations decide legal programming order, default values, polling loops, and hardware workarounds; this chunk only exposes raw bit layouts.
- The generated source database for DCN 4.2.0 is not present in the chunk, so semantic meaning beyond field names and nearby consumer patterns remains inferred from naming and existing AMD display code.


### chunk_bf88bc5ee130_0020 lines 47454-49914

# Chunk Research: chunk_bf88bc5ee130_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 47454-49914

## Scope

This chunk is a generated AMD DCN 4.2.0 register bitfield header slice. It contains only preprocessor constants in the standard `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` forms. There are no functions, structs, enums, include directives, local variables, or executable C statements in this range.

The requested range contains 2140 `#define` statements: 1068 shift constants and 1072 mask constants. The mask/shift imbalance is explained by chunk boundaries: the first visible register, `DP4_DP_SEC_CNTL2`, starts after several earlier shift definitions, and the range ends at `DSCC3_DSCC_PPS_CONFIG9`, before the following DSC PPS fields.

Major visible register groups:

- Tail of DP4 secondary-packet controls: `DP4_DP_SEC_CNTL2` through `DP4_DP_DPHY_FAST_TRAINING_STATUS`.
- DSC top/control/interface/compressor definitions for DSC instances 0 through 2, including their companion performance monitor blocks `DC_PERFMON17`, `DC_PERFMON18`, and `DC_PERFMON19`.
- Start of DSC instance 3, including `DSC_TOP3`, `DSCCIF3`, and `DSCC3` through `DSCC3_DSCC_PPS_CONFIG9`.

## APIs And Exports

The exported API is a macro namespace used by AMDGPU DCN register helper code. This file supplies field masks and shifts only; companion offset headers provide MMIO register addresses.

Important exported surfaces in this chunk:

- DP4 secondary-data/GSP control:
  - `DP4_DP_SEC_CNTL2` exports send, pending, deadline-missed, send-any-line, and `DP_SEC_GSP11_PPS` fields for GSP secondary packets. The chunk begins at `DP_SEC_GSP2_SEND__SHIFT`, while masks also include `GSP1`, so the first `GSP1` shift definitions are outside this range.
  - `DP4_DP_SEC_CNTL3` through `DP4_DP_SEC_CNTL6` expose 16-bit line-number fields for GSP1 through GSP7 and double-buffer disable bits for GSP0 through GSP11.
  - `DP4_DP_SEC_CNTL7` exposes active and send-in-idle status/control bits for GSP0 through GSP7.
  - `DP4_DP_GSP8_CNTL` through `DP4_DP_GSP11_CNTL` define per-GSP MSO enable, secondary-packet enable, line reference, send-in-idle, send, send-any-line, pending, active, deadline-missed, and line-number fields.
  - `DP4_DP_GSP_EN_DB_STATUS` exports double-buffer pending status bits for GSP0 through GSP11.
- DP4 link, metadata, power, and training controls:
  - `DP4_DP_DB_CNTL` defines DP double-buffer pending/taken/clear/lock/disable fields and vupdate double-buffer status/clear bits.
  - `DP4_DP_MSA_VBID_MISC` exposes MSA stereo-sync and VBID override fields plus a VBID6 line reference/line-number pair.
  - `DP4_DP_SEC_METADATA_TRANSMISSION` defines secondary metadata packet enable, line reference, MSO metadata packet enable, and packet line fields.
  - `DP4_DP_ALPM_CNTL` and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5` expose ALPM/auxless ALPM sleep, standby, wakeup, FEC, hardware-mode, frame/line scheduling, interrupt mask/status/clear, and pending fields.
  - `DP4_DP_STREAM_SYMBOL_COUNT_*` and `DP4_DP_LINK_SYMBOL_COUNT_*` expose stream BS, link SR, and link-cycle counters plus enable/reset fields.
  - `DP4_DP_SYM8_ENC_VID_PANEL_REPLAY_CONTROL` exposes panel replay tunneling optimization and double-buffer controls.
  - `DP4_DP_DPHY_FAST_TRAINING` and `STATUS` expose fast-training capability/start/timing fields, stream-reset behavior, state, interrupt/status mask, and acknowledge fields.
- DSC top blocks for instances 0 through 3:
  - `DSC_TOP<N>_DSC_TOP_CONTROL` exports DSC clock enable, display/DSC clock root-gate disable, fine-grain clock-gating repeat disable, and dynamic clock-gate enable fields.
  - `DSC_TOP<N>_DSC_DEBUG_CONTROL`, `DSC_SPARE_DEBUG`, `DSC_TOP_TEST_DEBUG_INDEX`, and `DSC_TOP_TEST_DEBUG_DATA` expose debug enable, clock mux selection, full-width spare/debug data, debug index, and bus rotation fields.
- DSCCIF blocks for instances 0 through 3:
  - `DSCCIF<N>_DSCCIF_CONFIG0` exports input pixel format, bits-per-component, and double-buffer update pending fields.
- DSCC compressor blocks:
  - `DSCC0`, `DSCC1`, and `DSCC2` are complete in this range. They define compressor topology/configuration, interrupt control/status, PPS configuration 0 through 22, memory power control, distortion/error counters, output/rate-buffer fullness counters, test debug selectors/data, and display-clock debug access.
  - `DSCC3` is partial. It includes config/status, interrupt control/status, and PPS configuration 0 through 9.
  - Common DSCC fields include ICH reset, slices per line, alternate ICH encoding, vertical slice count, rate-control buffer model size, disable ICH, output-buffer thresholds, double-buffer update pending, rate-control model overflow interrupts, output-buffer overflow/underflow interrupts, and end-of-frame-not-reached reporting.
  - PPS fields cover DSC protocol parameters such as version, PPS identifier, line buffer depth, bits per component/pixel, VBR/simple/native format flags, chunk size, picture/slice geometry, initial transmit/decode delay, scale values/intervals, first/second-line BPG offsets, non-first/non-second-line offsets, slice BPG offset, initial/final offsets, flatness QP, RC model size, RC edge factor, quant increment limits, target offsets, buffer thresholds, and range-min/max QP and BPG offsets for complete instances.
- Performance monitor blocks:
  - `DC_PERFMON17`, `DC_PERFMON18`, and `DC_PERFMON19` export the same counter/perfmon field layout for DSC0, DSC1, and DSC2 address blocks.
  - Visible fields include event select, counted value select/type, increment mode, hardware control/stop selections, run-enable mode, counter-off selection, restart/interrupt enable, active status, counter state selectors for counters 0 through 7, perfmon state/report count, counter-off interrupt status/ack, clock enable, start/stop selectors, interrupt status/ack bits for counters 0 through 7, high/low counted values, and read selector fields.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order: comments identify register or address blocks, shift macros generally appear before mask macros for each register, and repeated hardware instances are emitted in ascending instance order.

Runtime control flow is implied but not implemented here:

1. DisplayPort programming code combines DP4 offsets with these masks/shifts to configure secondary packets, metadata, ALPM, counters, panel replay controls, and fast training.
2. DSC setup code programs `DSC_TOP`, `DSCCIF`, and `DSCC` registers for the selected compressor instance, then monitors double-buffer pending/status and interrupt bits.
3. Interrupt paths can enable, observe, and clear DSCC overflow/underflow/end-of-frame and perfmon events using the occurrence, interrupt-enable, status, and clear/ack fields.
4. Performance-monitor code selects events/counters, starts or stops monitoring, reads high/low values, and acknowledges counter interrupts.

Any locking, polling, retry loops, write-one-to-clear behavior, ordering constraints, or register read/modify/write mechanics are outside this header.

## State And Data Semantics

The constants describe hardware-owned 32-bit MMIO fields, not C-owned mutable state.

Patterns visible in this chunk:

- Single-bit fields use masks such as `0x00000001L`, `0x00000010L`, `0x01000000L`, and `0x80000000L`.
- Packed control fields use nibble, byte, 10-bit, 12-bit, 16-bit, 18-bit, 20-bit, or 24-bit masks depending on the register field. Examples include 16-bit GSP line numbers, 16-bit picture/slice geometry, 10-bit bits-per-pixel or transmit-delay fields, 12-bit scale-decrement intervals, and 18-bit rate-control model sizes.
- Full-width debug, spare, and counter-data fields use `0xFFFFFFFFL`.
- Repeated indexed hardware state is encoded in macro prefixes: `GSP0` through `GSP11`, DSC/DSCC instances 0 through 3, and perfmon instances 17 through 19.
- Status/pending fields are common: `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_DEADLINE_MISSED`, `*_DB_PENDING`, `*_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DP_ALPM_*_PENDING`, `DPHY_FAST_TRAINING_COMPLETE_OCCURRED`, `DSCC_*_OCCURRED`, `PERFCOUNTER_ACTIVE`, and `PERFCOUNTER_INT*_STATUS`.
- Clear/ack fields are present but access semantics are not encoded in the macro names alone, for example `DP_DB_TAKEN_CLR`, `DP_VUPDATE_DB_TAKEN_CLR`, `DP_ALPM_WAKEUP_INTERRUPT_CLEAR`, `DPHY_FAST_TRAINING_COMPLETE_ACK`, DSCC `*_CLEAR*`, `PERFMON_CNTOFF_INT_ACK`, and `PERFCOUNTER_INT*_ACK`.

## Dependencies And Integration

This header sits under `drivers/gpu/drm/amd/include/asic_reg/dcn/` and follows AMDGPU generated-register conventions:

- `dcn_4_2_0_offset.h` supplies register addresses.
- `dcn_4_2_0_sh_mask.h` supplies field shifts and masks.
- AMD display code normally includes both and passes the constants to register accessor macros/tables.

Repository include sites for `dcn_4_2_0_sh_mask.h` and the paired offset header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

The exact call sites for each macro are not visible inside this chunk. Consumers may also use generated register lists or cross-generation macro naming conventions rather than spelling every macro directly.

## Risks

- Generated mask/shift mistakes compile cleanly but can program or decode the wrong hardware bit, especially in dense PPS, ALPM, interrupt, and perfmon fields.
- The chunk begins mid-register at `DP4_DP_SEC_CNTL2`; `DP_SEC_GSP1_*__SHIFT` definitions and the register comment are outside this range even though corresponding masks are visible.
- The chunk ends at `DSCC3_DSCC_PPS_CONFIG9`; later `DSCC3` PPS fields and all `DSCC3` memory/debug/counter fields are outside this chunk.
- DSCC0 through DSCC2 are mechanically repeated, while DSCC3 is partial here. Merged research must avoid treating missing DSCC3 fields as absent from the ASIC.
- Many status fields likely have hardware-specific access rules: read-only, sticky, write-one-to-clear, double-buffered, frame-latched, or side-effecting. This header does not encode those rules.
- The `0x80000000L`, `0xE0000000L`, `0xF0000000L`, and `0xFFFFFFFFL` masks use an `L` suffix. Kernel code normally handles these as intended, but consumers should avoid signed arithmetic assumptions when composing masks.
- DSC PPS packing is protocol-sensitive. Incorrect width, shift, or order for geometry, BPP, BPG, QP, RC model, or range fields can produce display corruption rather than a simple software error.
- Perfmon control fields combine event selection, run controls, interrupt status/ack, and read selectors in compact registers. Incorrect read/ack ordering can lose samples or leave interrupts asserted.
- Debug/spare full-width registers are exported as ordinary masks; writes should be limited to validated debug or workaround flows.

## Unresolved Cross-Chunk References

- Lines before 47454 contain the start of `DP4_DP_SEC_CNTL2`, including its comment and the `DP_SEC_GSP1_*__SHIFT` definitions.
- Earlier DP4 registers and address-block context, including `DP4_DP_MSO_CNTL`, `DP4_DP_MSO_CNTL1`, `DP4_DP_STEER_FIFO_CNTL`, and preceding GSP/packet controls, are outside this chunk.
- Register addresses for all visible fields are not present here; they must be resolved from `dcn_4_2_0_offset.h`.
- Runtime users, register tables, helper macros, locking, and interrupt handlers are outside this chunk. Include sites identify likely DCN 4.2 consumers but not exact per-field use.
- `DSCC3_DSCC_PPS_CONFIG10` and later `DSCC3` PPS, memory power, error, fullness, debug, and any perfmon blocks continue after line 49914.
- The final merged report should reconcile the repeated DSC instance pattern across chunks so DSC0 through DSC3 are described as a family rather than as unrelated macro blocks.


### chunk_2b4c71b8555d_0021 lines 49915-52384

# Chunk Research: chunk_2b4c71b8555d_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 49915-52384

## Scope

This chunk is a generated AMD DCN 4.2 register field shift/mask header slice. It contains no functions, types, or executable statements; its API surface is the set of preprocessor constants named `<register>__<field>__SHIFT` and `<register>__<field>_MASK`. These constants are consumed by AMD display register helper macros such as `REG_UPDATE`, `REG_GET`, `SRI`, `SRI_ARR`, and `SE_SF` after the paired offset header supplies register addresses.

The range begins at `DSCC3_DSCC_PPS_CONFIG10` and ends inside `APG6_APG_MEM_PWR`. The final `APG6_APG_MEM_PWR` register is cut mid-definition by the chunk boundary: this chunk includes the shifts plus `APG_MEM_PWR_DIS_MASK` and `APG_MEM_PWR_FORCE_MASK`, while `APG_MEM_PWR_STATE_MASK` and `APG_MEM_DEFAULT_LOW_POWER_STATE_MASK` are visible immediately after the range.

## Register API Groups

The chunk covers these generated register groups:

- DSCC3 display stream compression fields: `DSCC3_DSCC_PPS_CONFIG10` through `DSCC3_DSCC_PPS_CONFIG22`, DSCC memory power controls, squared-error counters, max absolute error counters, output/rate-buffer fullness counters, and test/debug index/data registers.
- DSC-local performance monitor block: `DC_PERFMON20_*` for perf counter control, state, monitor control, current-value/int/misc fields, and low/high counter words.
- DWB0 writeback top and color pipeline: `DWB_ENABLE_CLK_CTRL`, `DWB_MEM_PWR_CTRL`, frame capture window/source sizing, update/CRC controls, host-read/overflow/debug registers, and DWB color processing registers for gamut remap, OGAM LUT access, and RAM A/RAM B piecewise gamma regions.
- Writeback performance monitor block: `DC_PERFMON21_*`, same shape as `DC_PERFMON20_*`.
- DCHVM host-VM block: `DCHVM_CTRL0`, `DCHVM_CTRL1`, `DCHVM_CLK_CTRL`, `DCHVM_MEM_CTRL`, `DCHVM_RIOMMU_CTRL0`, and `DCHVM_RIOMMU_STAT0`.
- HPO DP stream encoder instance 0: `DP_STREAM_ENC0_*`, `APG5_*`, `DME5_*`, `VPG5_*`, and `DP_SYM32_ENC0_*`.
- HPO DP link/DPHY instance 0: `DP_LINK_ENC0_*` and `DP_DPHY_SYM320_DP_DPHY_SYM32_*`.
- Start of HPO DP stream encoder instance 1: `DP_STREAM_ENC1_*` and `APG6_*` fields through the partial `APG6_APG_MEM_PWR` definition.

## Control Flow

There is no runtime control flow in this header. Control flow enters indirectly through hardware object constructors and register helper calls:

- `dcn42_resource.c` includes this header and initializes shift/mask structs using list macros such as `DCN4_2_HPO_DP_STREAM_ENC_MASK_SH_LIST`, `DCN3_2_HPO_DP_LINK_ENC_MASK_SH_LIST`, `DWBC_COMMON_MASK_SH_LIST_DCN30`, `DCN31_VPG_MASK_SH_LIST`, and `DCN31_APG_MASK_SH_LIST`.
- HPO DP stream encoder code uses the stream and symbol encoder fields during enable/reset, stream selection, FIFO reset, MSA programming, SDP/GSP packet programming, audio setup, CRC, and hblank control.
- HPO DP link encoder code uses DPHY control/status, training-pattern, slot-allocation-table, and VC-rate fields for link bring-up, test pattern programming, and state reads.
- DWB code uses the DWB fields to configure frame capture, output formatting, CRC, overflow status, gamut remap coefficients, OGAM LUT writes, and RAM A/RAM B gamma programming.
- Hubbub/DCHVM code uses the DCHVM fields for host VM initialization, memory power state, clock gating, RIOMMU prefetch, and RIOMMU activity/status checks.
- DSC code uses `DSCC3_*` fields for DSC PPS programming and DSC status/debug accounting, but the register-list macro names in common DSC code omit the instance prefix and are bound through per-instance generated address/field tables.

## State Represented

The macros describe hardware state layout, not software-owned state. Important state categories in this slice include:

- DSC rate-control/PPS state: flatness QPs, RC model size, buffer thresholds, range min/max QPs, BPG offsets, memory power state, error counters, fullness counters, and debug bus selection.
- Performance monitor state: counter enable/reset, counter event selection, counter state machine state, overflow/interrupt bits, and low/high/current counter value fields for DSC and writeback perf monitors.
- DWB state: clock enables/gating status, memory power request/state, frame capture mode, window/source dimensions, update latching, CRC masks/results, overflow flags/counters, soft reset, debug selection, gamut remap matrix values, OGAM mode/current state, LUT index/data path, and gamma region parameters.
- DCHVM state: host VM init requests, clock gate modes/status, GPUVM return memory power, RIOMMU prefetch requests, power status, and RIOMMU active/done bits.
- HPO DP stream/link state: stream encoder clocks, input muxes, audio APG clock, FIFO reset/enable/status, symbol encoder resets/enables, video MSA and pixel format fields, SDP/GSP packet controls, metadata/audio packet controls, ALPM controls/status, DPHY reset/enable/mode/lane count, VC rate and SAT tables, eDP ASSR/config fields, test-pattern seeds/custom patterns, error status, and symbol counters.
- VPG/APG/DME state: generic packet access/data and status, GSP frame/immediate update controls, ISRC packet data, VPG/APG memory power controls, APG debug audio generation, and metadata engine control/status.

## Dependencies

This chunk depends on the paired generated register address header `dcn_4_2_0_offset.h`; the shift/mask constants here are useful only when matched with the corresponding `mm` register addresses and base indices. It also depends on the display register-helper layer that interprets the generated constants through field-list macros:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c` includes this header and binds the constants into per-block register/mask/shift structs.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.h` defines the DCN42 HPO DP stream/link register-list macros for the stream, DPHY, VPG, APG, and DME blocks.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.[ch]` and `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn42/dcn42_hpo_dp_link_encoder.c` use many of the HPO DP fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dwb/dcn30/` uses the DWB and DWB color-management fields through `DWBC_COMMON_*` tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn42/dcn42_hubbub.h` consumes the DCHVM shift/mask fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn20/dcn20_dsc.h` shows the common DSC register-list shape for the DSCC PPS/error/fullness/debug fields.

## Risks

- Because this file is generated register ABI data, any incorrect mask or shift silently corrupts hardware register programming. Failures would show up as display bring-up issues, DSC compression artifacts, writeback failures, HPO DP link training problems, bad metadata/audio packet emission, or power-management regressions.
- The chunk contains many repeated instance-pattern fields (`DP_STREAM_ENC0` vs `DP_STREAM_ENC1`, `APG5`/`APG6`, `DME5`, `VPG5`). Copy/paste or generator instance-index drift is a specific risk, especially because DCN42 maps HPO DP instances to VPG/APG block numbers with offsets.
- Some registers contain write-one-to-clear or status-like fields by naming convention, such as overflow flags, reset-done bits, interrupt status, and `*_CLR` fields. Misusing generic `REG_UPDATE` sequences on these fields can accidentally clear or preserve sticky hardware state.
- ALPM, SAT/VC-rate, FIFO reset, and clock-control fields participate in hardware sequencing. Correct bit positions are necessary but not sufficient; callers must still preserve programming order and polling semantics.
- The reportable slice ends before the final two `APG6_APG_MEM_PWR` masks. A consumer reviewing only this chunk could miss that the register definition continues outside the requested line range.

## Unresolved Cross-Chunk References

- DSCC3 context before line 49915 contains `DSCC3_DSCC_PPS_CONFIG0` through `CONFIG9`, top-level DSCC control/status, and interrupt fields needed to understand the complete DSC PPS programming sequence.
- Lines after 52384 finish `APG6_APG_MEM_PWR` and then continue into `DME6_*` and `VPG6_*`, which are the matching metadata/video packet blocks for HPO DP stream encoder instance 1.
- The paired address definitions in `dcn_4_2_0_offset.h` are outside this chunk; they determine the actual MMIO locations and instance base-index calculations.
- Enum values for many fields are defined elsewhere, not in this header slice: examples include DP symbol encoder pixel encoding/depth values, DPHY mode/lane values, DWB output formats, DSC rate-control interpretation, APG/VPG packet type semantics, and DCHVM power-state meanings.
- Runtime sequencing is implemented outside this chunk in HPO DP stream/link encoder, DWB, hubbub, DSC, and resource-construction code. This chunk only reveals the bit layout those modules rely on.


### chunk_0398273afcfc_0022 lines 52385-54801

# Chunk Research: chunk_0398273afcfc_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 52385-54801

## Scope

This chunk is part of the generated DCN 4.2.0 ASIC register shift/mask header for AMD display hardware. It contains C preprocessor constants only: no functions, types, storage, or executable statements. The exported surface is a dense set of `#define` macros whose names encode register blocks, register names, bitfield names, and whether the value is a bit shift or mask.

The line window starts inside the APG6 memory-power register block, then covers most of the instance-1 HPO DisplayPort stream stack, all of the instance-2 HPO DisplayPort stream stack present in this repeated pattern, and the beginning of instance 3 through the first VPG8 immediate-update mask. The chunk ends mid-register at `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL`.

## APIs And Register Macro Surface

The public API in this chunk is the set of register field constants consumed by AMD display code through generated register-list macros and register access helpers. Every field generally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major address blocks and macro families visible here:

- `APG6`, `APG7`, `APG8`: audio packet generator debug and memory-power fields. The chunk starts with the final two `APG6_APG_MEM_PWR` masks whose shifts are in the previous chunk; later APG7 and APG8 include complete debug generator and memory power definitions.
- `DME6`, `DME7`, `DME8`: Display Metadata Engine control and memory-control fields. These expose metadata hubp requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable fields, missed-transmission status and clear fields, plus DME memory power force/disable/state/default low-power fields.
- `VPG6`, `VPG7`, `VPG8`: Video Packet Generator generic-packet access/data fields, GSP frame-update control fields, immediate-update control fields, generic status, memory power, and ISRC data access. VPG8 is incomplete in this chunk because the line range cuts off after `VPG_GENERIC0_IMMEDIATE_UPDATE_MASK`.
- `DP_SYM32_ENC1`, `DP_SYM32_ENC2`: 32-symbol DisplayPort stream encoder fields. These cover encoder enable/reset/status, video FIFO, MSA double buffering, pixel format, MSA0-MSA8 payload registers, horizontal blanking, SDP generic-stream packet controls 0-14, SDP audio controls, metadata packet control, VBID/stream/panel replay controls, CRC controls/results/status, symbol count, ALPM sleep/wake/request/ready/hardware/status/start/interrupt controls, memory power, and spare register fields.
- `DP_LINK_ENC1`, `DP_LINK_ENC2`: link encoder clock-control and spare fields.
- `DP_DPHY_SYM321`, `DP_DPHY_SYM322`: DisplayPort DPHY symbol32 control/status, SAT update, virtual-channel rate controls, SAT VC0-VC3 and status registers, eDP config/ASSR, ALPM sleep/wake/control, test pattern config, PRBS seeds, custom test-pattern words, error status, symbol count status, and symbol count control.
- `DP_STREAM_ENC2`, `DP_STREAM_ENC3`: stream encoder clock control, input/audio muxing, clock-ramp FIFO status/control, and spare fields. `DP_STREAM_ENC1` is only represented by the tail context before this chunk; its corresponding support blocks start at APG6/DME6/VPG6/DP_SYM32_ENC1 inside this chunk.

There are no callable C APIs in this chunk. The API contract is compile-time availability and correctness of numeric constants for register access code.

## Control Flow

There is no runtime control flow. The only ordering is source-order grouping:

1. Tail of APG6 memory power masks.
2. Instance-1 DME6 and VPG6 blocks.
3. Instance-1 `DP_SYM32_ENC1`, `DP_LINK_ENC1`, and `DP_DPHY_SYM321` blocks.
4. Instance-2 `DP_STREAM_ENC2`, APG7, DME7, VPG7, `DP_SYM32_ENC2`, `DP_LINK_ENC2`, and `DP_DPHY_SYM322` blocks.
5. Start of instance-3 `DP_STREAM_ENC3`, APG8, DME8, VPG8 blocks.

At compile time, C sources include this header and use the macros in register descriptor tables or `REG_SET`/`REG_UPDATE`-style helpers. At runtime, those helpers are responsible for actual control flow, read/modify/write semantics, polling, and hardware ordering. This chunk only supplies field positions and masks.

## State Model

The chunk describes hardware register state but does not own software state.

Important hardware state represented by the macros includes:

- Metadata engine state: DME enable, stream type, DB pending/taken handshake, disable, missed transmission status, and clear bits.
- Packet update state: VPG generic packet index/data, frame-update and immediate-update request bits for generic packets 0-14, plus corresponding pending bits.
- Lock/conflict state: VPG generic lock status, conflict occurred, and conflict clear.
- Memory power state: APG, DME, VPG, and DP_SYM32 memory power disable/force/state/default low-power fields.
- DP stream state: encoder enable/reset/reset-done, video FIFO enable/reset/reset-done/overflow, pixel format, video MSA, VBID, stream enable, panel replay enable, CRC control/result/status, and symbol counters.
- Secondary data packet state: SDP generic stream packet controls 0-14 with continuous transmission, line number, priority, and line reference fields; audio packet payload/metadata controls.
- ALPM state: sleep/wake line numbers, ignore flags, TP1 duration, enable/status, interrupt enable/clear/status.
- DPHY/link state: clock enable, link encoder clocks, DPHY enable/reset/link-rate status, VC rate/count fields, SAT values/status, eDP ASSR values, test pattern mode, PRBS seeds, custom test pattern data, error counters/status, and symbol-count enable/clear/status.

The constants use `L`-suffixed integer literals and are suitable for bitwise composition into 32-bit register values. A few audio/controller-like masks in this file elsewhere are narrower, but this chunk's DP/VPG/DME blocks are predominantly 32-bit register fields.

## Dependencies And Integration

This header is protected by `_dcn_4_2_0_SH_MASK_HEADER` and is included by DCN 4.2 display code such as:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

The chunk is paired with companion generated headers in the same ASIC register set, especially the address/header files that define register offsets and instance lists. The shift/mask names must stay aligned with those register offset macros and with DCN 4.2 register table initializers. The same naming pattern also appears in older DCN headers, which suggests this file is generated from hardware register descriptions and consumed by common display code using per-generation include selection.

## Risks

- A wrong shift or mask silently corrupts hardware register programming because all downstream register helper code trusts these generated constants.
- Because this chunk covers repeated instance families, copy-generation mistakes can affect only one stream instance (`6/7/8`, `ENC1/2/3`, `SYM321/322`) while leaving neighboring instances correct, making failures topology-dependent.
- The range starts mid-register (`APG6_APG_MEM_PWR`) and ends mid-register (`VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL`), so chunk-local validation cannot prove those two register definitions are complete.
- Field clear bits such as `METADATA_DB_TAKEN_CLR`, `METADATA_TRANSMISSION_MISSED_CLR`, `VPG_GENERIC_CONFLICT_CLR`, CRC clears, ALPM interrupt clears, and DPHY error clears may be write-one-to-clear or otherwise side-effectful in hardware. The mask definitions themselves do not encode access type, so consumers need the register specification or higher-level access wrappers.
- Status and pending bits share registers with control bits in several blocks. Incorrect read/modify/write usage by consumers can accidentally preserve, clear, or trigger state, but that behavior is outside this generated header.
- The repeated `SDP_GSP_CONTROL0` through `CONTROL14` families have many similar line-number and priority fields. Human edits would be especially error-prone; this should remain generated.

## Unresolved Cross-Chunk References

- The beginning of `APG6_APG_MEM_PWR` is in the previous chunk: this line range only includes `APG_MEM_PWR_STATE_MASK` and `APG_MEM_DEFAULT_LOW_POWER_STATE_MASK`, not the corresponding shifts or earlier masks.
- The full `DP_STREAM_ENC1` clock/input/audio/FIFO/spare block begins before line 52385; this chunk continues from its associated APG6/DME6/VPG6/DP_SYM32_ENC1 support blocks.
- The `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL` block continues after line 54801 with the remaining immediate-update masks, pending masks, VPG8 status, memory power, ISRC fields, and then the `DP_SYM32_ENC3` block.
- Whole-file consumers depend on companion address-register macros outside this chunk, likely in `dcn_4_2_0_offset.h` or related generated files. This chunk alone cannot map any mask/shift macro to a numeric register offset.
- No access permissions, reset values, volatility semantics, or write-one-to-clear semantics are visible in this shift/mask header. Those details must come from the hardware register source used to generate the file or from higher-level AMD display code.


### chunk_936525dc795a_0023 lines 54802-57297

# Chunk Research: chunk_936525dc795a_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 54802-57297

## Scope

This chunk is a generated register field shift/mask header slice for AMD DCN 4.2.0 display hardware. It contains preprocessor constants only; there are no C functions, structs, enums, inline helpers, or executable control paths in this range. The exported surface is the macro namespace used by AMDGPU/DC register access helpers to compose and decode memory-mapped register fields.

The line range begins in the middle of the `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL` field list, then covers:

- Tail fields for `VPG8` generic packet/status/power/ISRC access registers.
- `dce_dc_hpo_dp_sym32_enc3_dispdec`, including `DP_SYM32_ENC3_*` control, video FIFO, MSA, SDP/GSP, audio SDP, metadata packet, CRC, symbol-count, ALPM, interrupt, memory-power, and spare fields.
- `dce_dc_hpo_dp_link_enc3_dispdec`, including link encoder clock and spare fields.
- `dce_dc_hpo_dp_dphy_sym323_dispdec`, including DPHY enable/reset/mode/lane mapping, virtual-channel rate/SAT fields, eDP ASSR/ALPM fields, test-pattern/PRBS/custom payload fields, error status, and symbol counters.
- `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`, repeated MPCC blender/compositor field definitions.
- `dce_dc_mpc_mpcc_ogam0_dispdec` and `dce_dc_mpc_mpcc_ogam1_dispdec`, complete visible OGAM LUT, RAM A/B curve-region, and gamut-remap field definitions.
- Start of `dce_dc_mpc_mpcc_ogam2_dispdec`, through part of the RAM A region field definitions.

## API Surface

The macros follow the generated naming scheme:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value.

Consumers normally use these constants through register helper macros elsewhere in the AMD display stack, for example read/modify/write helpers that need the mask and shift pair for a field. The definitions are intentionally flat and global in the preprocessor namespace.

Important visible macro families:

- `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL` exposes generic packet immediate-update and pending bits for generic packet slots 1-14 and pending bits 0-14. Since this chunk starts at line 54802, the shift definitions and the generic0 immediate-update mask are not visible here.
- `VPG8_VPG_GENERIC_STATUS`, `VPG8_VPG_MEM_PWR`, `VPG8_VPG_ISRC1_2_ACCESS_CTRL`, and `VPG8_VPG_ISRC1_2_DATA` expose status, conflict clear, GSP memory power, indexed ISRC data selection, and byte-lane fields.
- `DP_SYM32_ENC3_*` macros describe HPO DisplayPort symbol32 encoder instance 3. They include stream enable/reset/status bits, pixel-to-symbol FIFO controls, pixel format and MSA programming, 15 repeated `SDP_GSP_CONTROLn` packet controls, SDP audio controls, metadata packet scheduling, video CRC, symbol counters, ALPM sleep/wake programming, and encoder memory-power controls.
- `DP_LINK_ENC3_*` provides link encoder clock gate/on-status style fields and a spare register.
- `DP_DPHY_SYM323_*` describes the corresponding DP DPHY symbol32 block. It covers enable/reset, mode, lane count, stream/source mapping, SAT and VC counters, eDP/ASSR values, ALPM configuration, test-pattern generator configuration, PRBS seeds, custom test payloads, error status bits, and LLCP/cycle count controls.
- `MPCC0_*` to `MPCC3_*` define repeated Multi-Plane Compositor Channel fields: top/bottom input selection, OPP id, blending mode, alpha/global gain, stereo mode, update lock selection/status, top/bottom gains, movable color-management location control, background color components, OGAM memory-power control, and idle/busy/disabled status.
- `MPCC_OGAM0_*` and `MPCC_OGAM1_*` define output gamma control for MPCC instances 0 and 1: mode/select/current fields, LUT index/data/control, RAM A and RAM B start/end/offset/region segment programming, coefficient format, remap mode/current state, and two banks of gamut-remap matrix coefficients.
- `MPCC_OGAM2_*` starts the same OGAM pattern for MPCC instance 2 but is truncated by the chunk boundary after `MPCC_OGAM2_MPCC_OGAM_RAMA_REGION_10_11`.

## Control Flow

There is no runtime control flow in this chunk. Ordering is generated by hardware address block and register name:

1. Complete or tail a register family by listing all visible field shifts.
2. Follow with masks for those same fields.
3. Move to the next register comment or address block comment.

The repeated families imply expected driver sequencing, but the sequencing is not implemented here. For example, driver code may enable/reset `DP_SYM32_ENC3`, poll reset/status bits, program MSA/SDP fields, enable stream transmission, and then inspect CRC or symbol count status. MPCC users may program blending/gain/update-lock fields before checking status. Those flows are only inferable from field names; this header provides constants, not policy.

## State Model

The represented state is hardware register state, not software-owned memory:

- Boolean state bits: enable/reset/status/pending/clear fields for VPG, DP encoder, DPHY, ALPM, CRC, MPCC, and OGAM.
- Indexed or data state: ISRC byte data, MSA data words, LUT index/data, PRBS seeds, custom test-pattern words, gamut-remap coefficients.
- Timing/scheduling state: line numbers, SOF references, frame numbers, ALPM offsets, SDP/GSP transmission line numbers.
- Power state: VPG GSP memory power, DP encoder memory power, MPCC OGAM memory power.
- Diagnostic state: FIFO overflow, CRC valid/result, DPHY error status, symbol counts, MPCC idle/busy/disabled status.

Because macros are constants, they do not enforce access type. Some fields look write-one-to-clear or status-only by naming, such as conflict clear, CRC valid ack, interrupt clear, pending, reset done, current state, and error/status bits. Correct read/write behavior must come from the hardware programming guide or higher-level driver code.

## Dependencies

This chunk depends on the broader generated DCN ASIC register header set:

- Matching address/offset definitions are expected in companion `dcn_4_2_0_offset.h` or related generated headers. The mask/shift macros here are not useful alone without register addresses.
- Register access helpers elsewhere in AMDGPU/DC consume the `__SHIFT` and `_MASK` naming contract. Any rename or mismatch can break macro-based field programming even though this file has no C symbols.
- The block instance suffixes (`VPG8`, `ENC3`, `LINK_ENC3`, `SYM323`, `MPCC0`-`MPCC3`, `MPCC_OGAM0`-`MPCC_OGAM2`) must align with other generated instance definitions and driver tables.
- Hardware specification consistency is an external dependency. The header encodes bit layout truth for DCN 4.2.0; compiler checks only catch duplicate macro syntax, not semantic register mistakes.

## Risks

- Chunk boundary risk: line 54802 starts mid-register, so a per-file synthesis must join this with the previous chunk to avoid reporting an incomplete `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL` definition.
- Chunk boundary risk: line 57297 ends mid-`MPCC_OGAM2` RAM A region family. Later OGAM2 RAM A regions, RAM B regions, and gamut-remap fields likely continue in the next chunk.
- Generated repetition risk: MPCC and OGAM instances are highly repetitive. A single bad suffix, copied mask, or missing field in generated input can silently target the wrong bit or instance.
- Mask/shift pairing risk: callers assume each field has a matching shift and mask. The visible chunk generally follows that pattern, but boundary-truncated families should be validated during merged-file review.
- Status/control ambiguity: fields named `*_CLEAR`, `*_ACK`, `*_PENDING`, `*_CURRENT`, `*_STATUS`, and `*_ERROR_STATUS` require access semantics not represented by masks alone. Misusing them in write paths can clear diagnostics, fail to clear interrupts, or write reserved/status bits.
- Width risk: many masks use full-width `0xFFFFFFFFL`, high-bit masks such as `0xFFFF0000L`, and signed-looking `long` suffixes. Consumers should continue to use unsigned register helper types to avoid sign-extension surprises on unusual build paths.
- Hardware sequencing risk: reset, enable, stream, memory-power, and ALPM fields have implicit ordering requirements. This header does not encode required waits, polls, or double-buffer commit points.

## Unresolved Cross-Chunk References

- Previous chunk should contain the beginning of `VPG8_VPG_GSP_IMMEDIATE_UPDATE_CTRL`, including visible or missing `__SHIFT` definitions and the `VPG_GENERIC0_IMMEDIATE_UPDATE_MASK`.
- Previous chunks likely contain `VPG8` address block headers and earlier VPG packet/control registers needed to explain the full VPG8 programming model.
- Other chunks should contain sibling HPO DP encoder/link/DPHY instances (`ENC0`-`ENC2` or later instances) for comparing whether instance 3 matches the generated pattern.
- Next chunk should continue `MPCC_OGAM2`, because this slice stops after partial RAM A region definitions and does not show RAM B, gamut-remap, or closing fields for OGAM2.
- Per-file merge should correlate these `_MASK`/`__SHIFT` macros with register offset definitions and AMD display code references to determine which fields are actively used versus generated but unused.


### chunk_96d963503f1a_0024 lines 57298-59790

# Chunk Research: chunk_96d963503f1a_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 57298-59790

## Scope And Role

This chunk is part of a generated AMD DCN 4.2.0 ASIC register shift/mask header. It contains C preprocessor constants for hardware register fields, not executable code. The constants define bit positions (`__SHIFT`) and masks (`_MASK`) used by AMDGPU/DCN register helpers to compose, update, and decode 32-bit register values.

The range spans display color-pipeline register surfaces in the MPC area: MPCC OGAM instance 2 tail fields, complete MPCC OGAM instance 3 fields, MPC output color-space conversion/denormalization fields, RMCM instance 0 and most of RMCM instance 1 shaper/3D LUT/gamut-remap fields, and the beginning of DC performance monitor 22 counter-control fields. It starts inside an `MPCC_OGAM2` region register and ends inside `DC_PERFMON22_PERFCOUNTER_STATE`, so both boundaries require adjacent chunks for complete register definitions.

## APIs And Entry Points

- `MPCC_OGAM2_*` macros cover the tail of OGAM2 RAM A region definitions, full RAM B start/end/offset/region definitions, and OGAM2 gamut-remap coefficient format, mode, and matrix coefficient registers.
- `MPCC_OGAM3_*` macros define OGAM3 control, LUT index/data/control, RAM A and RAM B start/end/offset/region descriptors, and gamut-remap format/mode/matrix coefficients.
- `MPC_OUT0_*` through `MPC_OUT3_*` macros define MPC output mux selection, denormalization control, G/Y and B/CB clamps, CSC mode, and two-bank CSC coefficient registers for four output pipes.
- `MPC_OUT_CSC_COEF_FORMAT` defines global output CSC coefficient format fields. `MPC_OCSC_TEST_DEBUG_INDEX` and `MPC_OCSC_TEST_DEBUG_DATA` expose output CSC debug-register index/data access fields.
- `MPC_RMCM0_*` macros cover RMCM0 shaper control, shaper scale/offset, shaper LUT index/data/write-enable, shaper RAM A/B region programming, 3D LUT mode/index/data/read-write control, 3D LUT output normalization/offset/scale, gamut-remap format/mode/matrix, memory power control, fast-load select/status, RMCM control, and test debug index/data.
- `MPC_RMCM1_*` macros mirror RMCM1 shaper, 3D LUT, gamut-remap, memory power, fast-load, and control fields, but this chunk does not include RMCM1 test-debug macros if those exist elsewhere.
- `DC_PERFMON22_*` macros begin the DC performance monitor 22 API with performance counter control, counter control 2, and a partial counter-state register.

These macros are consumed as compile-time API names by register access code elsewhere. A caller typically masks a value with a `_MASK` constant and shifts it using the matching `__SHIFT` constant; this file does not provide accessor functions.

## Control Flow

There is no runtime control flow in this chunk. The effective structure is generated and declarative:

- Comment lines identify register names and `addressBlock` boundaries.
- Each register has one or more `#define` entries for field shifts followed by matching field masks.
- Repeated color blocks use stable patterns: RAM region registers encode two neighboring regions per 32-bit register, color matrix registers encode two 16-bit coefficients per register, and per-output CSC blocks repeat for outputs 0 through 3.
- OGAM and RMCM LUT blocks define index/data/control fields that are expected to be driven by external programming sequences, but no sequencing is encoded here.
- DC perfmon fields expose counter selection, count modes, run/stop control, interrupt enable/mask/status, and per-counter state selectors; actual polling, interrupts, and start/stop behavior are implemented by code outside this header.

## State And Invariants

- No C objects, functions, mutable variables, or runtime state are declared here. Hardware state is represented only by symbolic bit fields for MMIO registers.
- Every complete field in the range should have a shift/mask pair. Consumers rely on masks matching shifts and field widths exactly.
- Most register values are 32-bit fields with `L`-suffixed integer constants. Single-bit fields use one-bit masks; packed fields commonly use masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, `0x70000000L`, `0x0000FFFFL`, and `0xFFFF0000L`.
- OGAM RAM region registers pack an even region in low bits and the following odd region in high bits. Region LUT offsets occupy 9-bit fields; number-of-segment fields occupy 3-bit fields.
- Start/end/base/slope/offset controls are per color channel (`B`, `G`, `R`) and duplicated for RAM A and RAM B. The same pattern appears for MPCC OGAM and RMCM shaper RAMs, though RMCM shaper end controls use a combined end/end-base layout.
- Gamut-remap and CSC matrix registers expose two coefficient banks (`A` and `B`) and pack coefficient pairs such as `C11/C12`, `C13/C14`, `C21/C22`, `C23/C24`, `C31/C32`, and `C33/C34`.
- RMCM memory power fields distinguish shaper memory and 3D LUT memory force/disable/low-power/state bits. Fast-load status distinguishes done, soft underflow, and hard underflow bits.
- `DC_PERFMON22_PERFCOUNTER_STATE` encodes state and state-select fields for counters 0 through 7, but this chunk includes only the shifts and masks through `PERFCOUNTER_STATE_SEL3_MASK`; remaining masks are beyond the line range.

## Dependencies

- This header depends on companion generated DCN 4.2.0 register address headers for the actual register offsets and address blocks. This chunk supplies shifts and masks only.
- Consumers are AMDGPU/DCN display code that programs MPC/MPCC/RMCM color processing, LUTs, gamut remap, output CSC, denormalization, and performance monitoring.
- Semantic correctness depends on AMD DCN hardware register documentation or generator metadata for access type, reset values, write-one-to-clear behavior, and legal enumerations. None of those properties are represented by these macros.
- The `addressBlock` comments tie the macros to generated blocks including `dce_dc_mpc_mpcc_ogam3_dispdec`, `dce_dc_mpc_mpc_ocsc_dispdec`, `dce_dc_mpc_mpc_rmcm0_dispdec`, `dce_dc_mpc_mpc_rmcm1_dispdec`, and `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`.
- The macros rely only on the C preprocessor and integer constants. There are no local includes, types, inline helpers, or function declarations in this span.

## Risks And Edge Cases

- The chunk starts with the final two masks for `MPCC_OGAM2_MPCC_OGAM_RAMA_REGION_10_11`; the shifts and lower masks for that register are in the previous chunk. Treating this range as a complete OGAM2 register block would miss earlier RAM A control and region fields.
- The chunk ends before completing `DC_PERFMON22_PERFCOUNTER_STATE`; masks for counters 4 through 7 and later perfmon control/value registers continue after line 59790.
- The macro names are long and highly repetitive. Copying an `MPCC_OGAM2`, `MPCC_OGAM3`, `MPC_RMCM0`, or `MPC_RMCM1` name into the wrong instance can compile but program the wrong hardware block.
- The generated constants use signed `long` suffixes. Kernel register code normally handles these as unsigned register-width values, but ad hoc signed arithmetic around masks such as `0xFFFF0000L`, `0xFFFFFFFCL`, or `0xE0000000L` can be brittle.
- LUT and fast-load fields expose control/status surfaces but do not encode required programming order, synchronization, or polling rules. Misordered writes could corrupt color state or observe underflow/status bits incorrectly.
- Perfmon interrupt/status fields are only named bit positions. Whether a bit is read-only, write-one-to-clear, sticky, or level-triggered must be determined outside this chunk.
- Repeated register layouts make generator or transcription errors hard to spot by local inspection; the field patterns look intentionally regular across instances and outputs.

## Unresolved Cross-Chunk References

- Register address macros, base-address selection, indirect register access rules, and higher-level `REG_SET`/`REG_GET` helpers are outside this chunk.
- The complete beginning of the `MPCC_OGAM2` block, including earlier control, LUT, RAM A start/end/offset, and `RAMA_REGION_10_11` shift definitions, is in the previous chunk.
- The remainder of `DC_PERFMON22_PERFCOUNTER_STATE` and subsequent `DC_PERFMON22_PERFMON_*` value/control/interrupt registers are in the next chunk.
- Driver functions that program output gamma, shaper LUTs, 3D LUTs, gamut remap, output CSC, denormalization, memory power, fast loading, and perfmon counters are outside this generated header range.
- Legal field values and hardware sequencing requirements for mode fields, matrix coefficient formats, LUT index/data writes, memory power state transitions, and perfmon counter selection are not resolved here.


### chunk_0251d120e083_0025 lines 59791-62251

# Chunk Research: chunk_0251d120e083_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 59791-62251

## Scope

This chunk is a generated AMD DCN 4.2 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, branches, loops, or runtime allocations in the chunk itself. The constants are hardware ABI data used by display driver register helper macros to pack, unpack, update, and poll memory-mapped DCN registers.

The line window begins inside the tail of the `DC_PERFMON22_PERFCOUNTER_STATE` definitions, completes the `DC_PERFMON22` control/value register fields, fully covers MPCC MCM instances 0 and 1 for color-management registers, and starts MPCC MCM instance 2 shaper RAM A definitions before ending mid-family.

## APIs and Exported Constants

The "API" exposed by this chunk is a large set of `#define` names with the standard generated shape:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used when encoding or extracting a register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in a 32-bit register value.

`DC_PERFMON22` fields in this chunk cover:

- Counter state continuation for counters 4-7 from `DC_PERFMON22_PERFCOUNTER_STATE`, including `PERFCOUNTER_CNTn_STATE` and `PERFCOUNTER_STATE_SELn`.
- `DC_PERFMON22_PERFMON_CNTL`: `PERFMON_STATE`, report count, count-off boolean logic, interrupt enable/status/ack fields.
- `DC_PERFMON22_PERFMON_CNTL2`: count-off interrupt type, perfmon clock enable, and run-enable start/stop selectors.
- `DC_PERFMON22_PERFMON_CVALUE_INT_MISC`: per-counter interrupt status and ack bits for counters 0-7 plus high bits of the current counter value.
- `DC_PERFMON22_PERFMON_CVALUE_LOW`, `DC_PERFMON22_PERFMON_HI`, and `DC_PERFMON22_PERFMON_LOW`: full-width low/current values, high value, and read-select fields.

The dominant export area is the `dce_dc_mpc_mpcc_mcm*_dispdec` address blocks for MPCC MCM color-management hardware:

- `MPCC_MCM0_*` from lines 59869-60950.
- `MPCC_MCM1_*` from lines 60953-62034.
- `MPCC_MCM2_*` begins at line 62037 and continues only through `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` shifts and most masks before the chunk ends.

For MCM0 and MCM1, the chunk defines complete shift/mask groups for:

- Shaper LUT control, RGB offsets/scales, LUT index/data, write enable mask, RAM A and RAM B PWL region programming.
- 3D LUT mode, index/data, 30-bit data path, read/write control, output normalization, and RGB output offset/scale.
- 1D LUT control, index/data, write/read control, RAM A and RAM B start/end/slope/base/offset registers, and paired region descriptors from 0/1 through 32/33.
- First and second gamut remap coefficient format/mode registers and packed matrix coefficient pairs `C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34` for coefficient banks A and B.
- `MPCC_MCM*_MPCC_MCM_MEM_PWR_CTRL` fields for shaper, 3DLUT, and 1DLUT memory power force/disable/low-power mode/state.
- 3DLUT fast-load select and status fields, including done, soft underflow, and hard underflow bits.

## Control Flow

There is no direct runtime control flow in this chunk. Control flow is indirect through consumers that use these constants with AMD display register helper macros such as `REG_SET`, `REG_SET_2`, `REG_SET_4`, `REG_UPDATE`, `REG_UPDATE_2`, `REG_GET`, and `REG_WAIT`.

Observed consumers in the repository include `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn42/dcn42_mpc.h`, which maps representative `MPCC_MCM0_*` masks and shifts into MPC field tables via `SF(...)`. Runtime MPC code then uses those field tables when programming color blocks. Similar historical consumers exist under `dcn32`, where code powers MCM memories on/off, polls memory power state, selects LUT RAM A/B, writes 1D LUT and shaper LUT payloads, writes PWL region registers, and programs 3D LUT and gamut-remap fields.

The practical flow is:

1. `dcn_4_2_0_sh_mask.h` provides register field constants for DCN 4.2.
2. DCN 4.2 display modules include the generated header and build register tables.
3. MPC color-management code selects an MPCC index, chooses a RAM bank or mode, and uses the generated shifts/masks to compose register writes.
4. Hardware state is observed through `*_CURRENT`, `*_MEM_PWR_STATE`, interrupt status, perfmon value, and fast-load status fields.

## State

This chunk describes hardware state, not software-owned state.

Important state categories represented here:

- Perfmon state: enable/state, report-count, clock-enable, count-off interrupt configuration/status/ack, selected counter values, read select, and per-counter interrupt latches.
- Shaper LUT state: active/current shaper mode, selected LUT mode, host write controls, RGB fixed-point offsets/scales, RAM A/B PWL start/end/region layout.
- 3D LUT state: mode/current mode, size, RAM selection, 30-bit enable, write-enable mask, read-select, packed data registers, output normalization, output offsets/scales, and fast-load completion/underflow flags.
- 1D LUT state: active/current mode and selected RAM, PWL-disable flag, host write/read controls, RGB channel writes, RAM A/B region definitions, endpoint slope/base/offset controls.
- Gamut remap state: coefficient format, active/current modes, and matrix coefficient banks A/B for first and second remap stages.
- Memory power state: force/disable/low-power mode/state for shaper, 3DLUT, and 1DLUT memories on MCM0 and MCM1.

Most fields are repeated per MPCC MCM instance. The constants for MCM0 and MCM1 use identical field layouts, suggesting indexed hardware blocks where register addresses vary by instance but bit layouts stay stable.

## Dependencies

The chunk depends on the generated register model for DCN 4.2. Its constants must agree with the address header and with the tables in DCN 4.2 display code:

- Included by DCN 4.2 modules such as `display/dc/resource/dcn42/dcn42_resource.c`, `display/dc/irq/dcn42/irq_service_dcn42.c`, `display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `display/dmub/src/dmub_dcn42.c`, and GPIO translation/factory code.
- Consumed through MPC register table macros in `display/dc/mpc/dcn42/dcn42_mpc.h`.
- Uses the broader AMD display register-helper convention where fields from `*_sh_mask.h` populate shift/mask structs and register helper macros apply them to MMIO writes and reads.

Cross-generation comparisons visible through repository search show analogous definitions in DCN 2.x, 3.x, 4.1, and 4.2 headers. That repetition is useful for spotting generated drift but is not itself a runtime dependency.

## Risks

- These values are hardware ABI constants. A wrong shift or mask can silently program the wrong bits, corrupting display color processing, memory power state, perfmon behavior, or interrupt handling.
- The shaper, 1DLUT, and 3DLUT region macros are highly repetitive. Copy-generation errors are plausible, especially in paired region registers where each register packs two region offsets and two segment counts.
- Some field names are reused across many instance-prefixed registers. Consumers often map only one instance prefix, such as `MPCC_MCM0_*`, into generic arrays. Any mismatch between instance register addresses and shared masks would be hard to diagnose from compile-time checks alone.
- Several fields are status or ack bits. Using a status mask as an ack mask, or writing an ack bit with the wrong polarity, could lose interrupts or leave stale interrupt state.
- Memory power fields affect LUT RAM availability. Incorrect `*_MEM_PWR_FORCE`, `*_MEM_PWR_DIS`, or `*_MEM_PWR_STATE` masks could make subsequent LUT programming time out or race powered-down memory.
- The chunk ends while defining `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, so validating MCM2 completeness requires the next chunk.

## Unresolved Cross-Chunk References

- The first eight lines are a continuation of `DC_PERFMON22_PERFCOUNTER_STATE`; counters 0-3 and the register comment/header are in the previous chunk.
- Address and base-register definitions are outside this file or in earlier generated address headers. This chunk only provides field shifts and masks.
- Full MCM2 coverage is incomplete in this chunk. The next chunk is needed for the final `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` mask and the rest of MCM2 shaper RAM B, 3DLUT, 1DLUT, gamut remap, memory power, and fast-load definitions.
- Later MPCC MCM instances, if present for this ASIC, are not visible in this chunk.
- The chunk does not show the `dcn42_mpc.h` register address arrays or runtime code that decides which MCM instance is programmed for a given pipeline; those consumers must be consulted in merged per-file or cross-file research.


### chunk_fd0fc9365287_0026 lines 62252-64715

# Chunk Research: chunk_fd0fc9365287_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 62252-64715

## Scope

This chunk is a generated AMD DCN 4.2.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,087 `#define` lines and 369 `//` comment lines in the requested range. There are no functions, types, variables, include directives, conditionals, or executable statements.

The range starts in the middle of `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, exposing only the final two mask definitions for region 33. It then covers the rest of the MPCC MCM2 color-management fields, a complete MPCC MCM3 color-management block, MPC global configuration/status fields, HPO HDMI stream encoder fields, and most of the HPO HDMI TB encoder packet-control fields. The range ends at the first shift definition for `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`, so that final register's remaining fields continue in the next chunk.

## APIs And Data Contract

The exposed API is a large set of C preprocessor symbols used by AMD register helper macros. Names follow the generated convention:

- `REGISTER__FIELD__SHIFT`: low-bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned mask for `FIELD`.

Consumers are expected to combine these with companion register address definitions and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_N`, `FN`, `FD`, or CGS-style field helpers. This file supplies field layout metadata only; it does not provide MMIO addresses, access functions, or sequencing rules.

Representative register families in this chunk include:

- `MPCC_MCM2_MPCC_MCM_SHAPER_RAMB_*`, `MPCC_MCM2_MPCC_MCM_3DLUT_*`, `MPCC_MCM2_MPCC_MCM_1DLUT_*`, gamut remap, memory power, and fast-load fields.
- `MPCC_MCM3_MPCC_MCM_*` and `MPCC_MCM3_MPC_MCM_*`, mirroring the same shaper, 3D LUT, 1D LUT, gamut remap, memory power, and fast-load schema for MPCC MCM instance 3.
- `MPC_*` global fields for clock gating, soft reset, CRC control/results, pending update status, vupdate lock sets, HUBP 3DLUT fast-load config, and DWB muxing.
- `HDMI_STREAM_ENC_*` fields for stream encoder clocks, input muxing, clock-ramp FIFO status/control, and audio input/APG clock control.
- `HDMI_TB_ENC_*` fields for HDMI transport block enable/reset, pixel format, ACR/VBI/GC packets, and generic packet channels 0 through 14.

The constants are numeric bitfield contracts. A mismatch between a shift and its mask, or a typo in the generated register/field token, can either break macro expansion at compile time or silently pack values into the wrong hardware bits.

## Control Flow

There is no local control flow. All behavior is supplied by external driver code that includes this header. The implied runtime flow is:

1. A DCN 4.2 display path chooses an MPCC/MPC/HPO HDMI register address from a companion address header.
2. A register helper expands a register and field token into this chunk's `__SHIFT` and `_MASK` constants.
3. The helper composes, extracts, or read-modify-writes a register value.
4. Hardware state changes in color-management LUTs, gamut remap matrices, MPC status/control logic, or HDMI stream/packet encoder blocks.

This chunk does not encode ordering, locking, polling, delays, reset completion waits, update-lock protocol, or error handling.

## State And Semantics

The state described here is hardware register layout, not software storage.

The MPCC MCM2 portion covers the tail of shaper RAM A metadata, full shaper RAM B breakpoint/region metadata, 3D LUT indexing/data/read-write controls, 1D LUT controls and RAM A/RAM B piecewise-linear regions, first and second gamut remap coefficient matrices, memory power controls, and 3D LUT fast-load status. Region registers use repeated paired-region fields: a lower region's LUT offset and segment count at low bits, and the next region's offset and segment count at higher bits. LUT and matrix registers commonly split 16-bit values across lower and upper halfwords.

The MPCC MCM3 portion mirrors the color-management model for another MPCC MCM instance. It starts at an `addressBlock: dce_dc_mpc_mpcc_mcm3_dispdec` comment and includes shaper control/offset/scale/index/data/write-enable fields, shaper RAM A/RAM B region metadata, 3D LUT controls/data, 1D LUT controls/data, first and second gamut remap matrices, memory power controls, and fast-load select/status fields.

The MPC configuration portion starts at `addressBlock: dce_dc_mpc_mpc_cfg_dispdec`. It represents global MPC state: display clock gate disable bits for pipes 0-3, soft-reset bits for MPCC/SFR/SFT/global MPC blocks, CRC enable/source/update-lock/result fields, DPP/OPP/MPCC/DWB pending status, vupdate lock set bits for sets 0-3, HUBP0-HUBP3 3DLUT fast-load mode/format/bias/scale, and DWB0 mux selection/status.

The HPO HDMI stream encoder portion describes clock and FIFO state: stream/APG clock enables and clock-domain status bits, input mux source selection, FIFO enable/reset/pixel-format/status/error fields, FIFO level calibration and read-start fields, and audio source/APG clock controls.

The HPO HDMI TB encoder portion describes packetization state: encoder enable/reset/done, deep-color depth, pixel encoding, DSC mode, packet-per-line/island limits, ACR send/continuous/source/auto-send/N-multiple/audio-priority bits, VBI packet sends and line references for GC/ISRC/ACP/audio info, GC AVMUTE/default-phase/active status, and generic packet controls. `HDMI_TB_ENC_GENERIC_PACKET_CONTROL0` fully covers generic packet slots 0-7 with `SEND`, `CONT`, `LOCK_EN`, and `LINE_REFERENCE` bits. `CONTROL1` fully covers slots 8-14 with the same four-bit per-slot pattern, ending before slot 15 because this hardware block exposes channels 0-14 here.

Field names indicate hardware side effects where consumer code writes them:

- `*_EN`, `*_DIS`, `*_FORCE`, `*_RESET`, `*_RESET_DONE`, and clock fields affect enable/reset/power sequencing.
- `*_CURRENT`, `*_STATUS`, `*_DONE`, `*_PENDING`, `*_ERROR`, and CRC result fields are readback/status-oriented.
- LUT index/data/write-enable and fast-load fields control color table programming.
- Gamut remap coefficient fields carry matrix values for color conversion.
- HDMI packet fields control sideband packet emission and line placement.

## Dependencies

This chunk depends on the rest of `dcn_4_2_0_sh_mask.h` for file guards, licensing, earlier and later register groups, and complete generated context. It also depends on companion DCN 4.2.0 address headers for actual register offsets or indices; this `_sh_mask` file does not define where registers live.

Visible address-block comments identify three local hardware namespaces:

- `dce_dc_mpc_mpcc_mcm3_dispdec`
- `dce_dc_mpc_mpc_cfg_dispdec`
- `dce_dc_hpo_hdmi_stream_enc0_dispdec`
- `dce_dc_hpo_hdmi_tb_enc0_dispdec`

MPCC MCM2 continues from an address block opened before this chunk. MPCC MCM3 mirrors the MCM2 schema, so shared consumer code may depend on macro-name regularity across MPCC instances. The HDMI stream encoder and TB encoder fields likely pair with HPO HDMI encoder programming code outside this header.

## Risks And Edge Cases

- The chunk boundaries split register groups. The first two lines are only masks for `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33`, and the final line is only the first shift for `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`.
- Generated repetition is high. A one-token difference between `MPCC_MCM2`, `MPCC_MCM3`, `MPCC_MCM`, and `MPC_MCM` can select a different hardware instance or matrix register while still compiling.
- Shift/mask pairs must remain aligned. For example, many packed 16-bit coefficient/data fields use shifts `0x0`/`0x10` with masks `0x0000FFFFL`/`0xFFFF0000L`; high-bit flags use masks such as `0x80000000L`.
- Some field names themselves end in `_MASK`, producing generated names such as `...WRITE_EN_MASK__SHIFT` and `...WRITE_EN_MASK_MASK`. These are intentional field-name expansions, but they are easy to confuse with the `_MASK` suffix convention.
- Control/status fields do not encode access semantics. The header cannot say whether a status bit is sticky, self-clearing, read-only, write-one-to-clear, or requires polling.
- Reset, memory power, clock, fast-load, CRC update-lock, FIFO calibration, and HDMI packet fields likely have sequencing constraints outside this chunk. Treating them as independent toggles in consumer code can cause underflow, stale LUT data, invalid packet timing, or missed reset completion.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with an `L` suffix should be used as register bit patterns, not signed arithmetic values.
- The header has no local validation that masks are contiguous, fit the declared shift, avoid reserved bits, or match the hardware specification.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `MPCC_MCM2_MPCC_MCM_SHAPER_RAMA_REGION_32_33` comment and its region 32 shift/mask definitions plus region 33 shift definitions.
- The MPCC MCM2 address-block comment and earlier shaper RAM A, shaper control, offset, scale, and LUT write-enable context are before this range.
- The next chunk is needed for the rest of `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`, including immediate-send pending fields and masks for generic packet channels.
- Companion address headers are needed to map every visible `REGISTER` token to an actual DCN 4.2 register address or indirect index.
- Runtime consumers are outside this slice, so programming order for color LUT loads, gamut remap updates, memory power transitions, CRC locking, vupdate locks, HDMI FIFO reset/calibration, and packet sends cannot be proven here.
- The hardware register generator or source specification that produced these constants is not visible in this chunk, so semantic meaning beyond field names and bit positions remains externally defined.


### chunk_16797868146b_0027 lines 64716-67232

# Chunk Research: chunk_16797868146b_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`  
Line range: 64716-67232

## Scope Notes

This chunk is a generated AMD DCN 4.2.0 register shift/mask header segment. It contains no functions, types, executable statements, or runtime initialization. Its API surface is a large set of C preprocessor constants for composing and extracting MMIO register bitfields.

The range begins inside the `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2` field group and ends inside the `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` field group. Complete definitions for both cut register groups require adjacent chunks.

## APIs And Register Field Constants

The exported interface follows the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers pair these constants with register offsets from `dcn_4_2_0_offset.h` and AMD display register helpers.

Major register areas covered in this chunk:

- HDMI transmit block encoder tail fields: generic packet immediate-send and pending bits for packet slots 0-14, generic packet line/EMP placement registers, DB pending/disable state, ACR CTS/N values for 32/44/48 kHz families, ACR status, buffer prefill override controls, borrow-buffer memory power, metadata packet enable/reference/missed/line fields, horizontal active/blank counters, CRC control/results, encryption enable, mode enable/disable, and input FIFO status.
- HPO HDMI stream encoder blocks:
  - `APG9_*` packet-generator debug and memory power controls.
  - `VPG9_*` generic packet access/data, frame-update and immediate-update bitmaps for 15 generic packet slots, status conflict/lock fields, memory power state, and ISRC data indexed access.
  - `DME9_*` metadata engine controls, DB/taken/missed status/clear fields, metadata stream type, HUBP requestor ID, and DME memory power controls.
- HPO HDMI link/FRL/top blocks: link enable/reset/clock control, FRL lane count/training/scrambler/training-pattern fields, jitter and meter-buffer status, FRL meter-buffer memory power, HPO top clock-gating disable/test-clock fields, and HPO IO enable.
- DP stream mapper fields for mapper controls 0-3, each exposing `DP_STREAM_LINK_TARGET`.
- `DC_PERFMON23_*` performance-monitor fields: counter event selection, count value selection, increment/run/interrupt/restart controls, per-counter state selection, perfmon state/report count, counter-off interrupt status/ack, 64-bit-ish counter value low/high/read-select fields, and per-counter interrupt status/ack bits.
- `ABM0_*` through `ABM3_*` adaptive backlight management blocks. Each repeated ABM instance exposes PWM ambient/user/target/current/final/minimum duty fields, ABM enable and auto-update controls, IPSCS coefficients, ACE PWL index/data/lock/update-pending/readback controls, missed-frame flags, histogram/luma/statistical counters, sample rates, histogram bin shift/index registers, result index/data, and master lock.
- `DPIA_MU_*` and `DPIA_*` fields for DPIA micro-unit/global glue state: global clock gating, per-port clock source/enables/clock-on state for ports 0-3, per-port software resets and reset-done flags, per-port TPI credit/status fields, max credit count, interrupt status/control/local ack, timeout controls/status, microsecond reference control, port adapter status, glue reset/status, six performance counter controls, perf counter index/data, and spare register.
- HDA/Azalia controller blocks: global capabilities/version/payload capabilities, global control/status, wake and state-change status, interrupt control/status for 16 streams plus controller/global bits, wall clock, stream synchronization, CORB/RIRB base addresses/pointers/control/status/size, immediate command/response interfaces, DMA position buffer base addresses, endpoint/input/root immediate-command windows, and output stream descriptor fields for streams 0-6 plus the start of stream 7.

## Control Flow

There is no runtime control flow in this header chunk. Compile-time behavior is limited to macro substitution after inclusion.

The implied usage flow in external driver code is:

1. Select a register offset macro from the paired DCN 4.2.0 offset header.
2. Read, write, or update that register through AMDGPU/DC register helpers such as generated `REG_*`, `*_SF`, or `*_MASK_SH_LIST` style abstractions.
3. Use this chunk's `__SHIFT` values to normalize field values and `MASK` values to preserve or replace only selected bits.
4. For hardware state machines, poll or clear status/ack fields such as `*_PENDING`, `*_MISSED`, `*_INT_STATUS`, `*_ACK`, `*_RESET_DONE`, `*_BUSY`, and `*_FIFO_READY` in the required sequence defined by the consuming driver, not by this header.

## State And Data Model

The state represented here is hardware register state:

- HDMI/VPG generic-packet state uses one bit per packet slot for update, immediate update, send, and pending status. The slot count visible here is 15 (`0` through `14`), with packed bitmaps in low and high halves of 32-bit registers.
- Line-placement registers pack two generic packet line numbers into a 32-bit register, usually with a 15-bit line field plus a high `EMP` flag per half. `HDMI_GENERIC14` has a single-entry line register.
- Memory-power registers repeat a pattern of power disable, force, state, and default low-power fields across borrow buffer, VPG GSP memory, DME memory, and FRL meter-buffer memory.
- ABM state is replicated across four OPP ABM instances. Important hardware state includes 17-bit PWM level/duty fields, 12-bit luma min/max thresholds, 24-bit pixel counts, full-width histogram shift/index/result registers, missed-frame flags with separate clear bits, and lock/update-pending bits for double-buffered ACE data.
- DPIA state is split between global MU controls and four port instances. Per-port fields distinguish software reset requests from reset-done status and distinguish requested clock enables from observed clock-on status.
- HDA/Azalia state includes controller-global capability/status registers, ring-buffer DMA state for CORB/RIRB, immediate codec command state, wall clock state, stream synchronization bits, and repeated output stream descriptor state for streams 0-6.
- HDA stream descriptor fields include run/reset/interrupt enables, completion/error/FIFO-ready status, buffer position, cyclic buffer length, last valid index, FIFO size, packed format fields, BDL lower/upper base addresses, and a link-position alias.

Because these are macros, this file allocates no memory and mutates no C state. All side effects occur in external code that writes the hardware registers described by these constants.

## Dependencies

This chunk depends structurally on the rest of `dcn_4_2_0_sh_mask.h` for the header guard, namespace continuity, and adjacent register groups. It depends operationally on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, which supplies the matching register address macros.

Direct include sites for the DCN 4.2.0 offset and shift/mask headers include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`

ABM macros from this namespace are also shaped to feed the generic ABM register-field list patterns in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h`. HDA/Azalia and DPIA fields may be used through generated register tables or indirect macro expansion rather than direct textual references to every exact field name.

## Risks And Edge Cases

- The chunk starts after the first `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2` shift definition. Any report or generated parser that treats line 64716 as a complete register group will miss `HDMI_GENERIC0_IMMEDIATE_SEND__SHIFT` from the previous chunk.
- The chunk ends before the rest of `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`; only the first six shift macros for stream 7 are visible here. Masks and remaining status shifts are in the next chunk.
- Many fields are status or clear bits, not ordinary configuration bits. Examples include `*_PENDING`, `*_MISSED`, `*_MISSED_FRAME_CLEAR`, `*_INT_ACK`, `*_RESET_DONE`, `*_BUSY`, and `*_FIFO_READY`. Blind read/modify/write logic can clear, acknowledge, or race hardware state if the consuming code does not follow the block-specific protocol.
- ABM and ACE registers include lock and double-buffer update-pending semantics. Updating PWL or luma/histogram related registers without respecting `*_LOCK`, `*_MASTER_LOCK`, and `*_DBUF_REG_UPDATE_PENDING` can produce missed-frame status or partially applied backlight behavior.
- Address fields such as CORB/RIRB/DMA-position and stream BDL lower base addresses split unimplemented low bits from address bits. Callers must preserve alignment requirements and should not treat the full low register as a byte-address field.
- Several masks use 16-bit-looking constants such as `0x00FFL`, `0xFFFFL`, or `0x4000L` for HDA registers, while other fields are full 32-bit. The access width and register semantics come from the offset/register-access layer, not from the literal width alone.
- Repeated ABM and HDA stream groups are highly regular. A single typo or generator drift in one instance can be hard to spot by review because surrounding instances look nearly identical.
- These constants describe ASIC-specific hardware. Hand-editing shifts or masks is high risk because failures can appear as display bring-up, link-training, audio DMA, interrupt, or backlight regressions far from the edited header.

## Unresolved Cross-Chunk References

- The beginning of `HDMI_TB_ENC_GENERIC_PACKET_CONTROL2`, including its comment and `HDMI_GENERIC0_IMMEDIATE_SEND__SHIFT`, is before line 64716.
- Earlier HDMI transmit block encoder fields, including generic packet control groups that determine send/continuous/lock/line-reference behavior, are before this chunk and are needed to understand the control relationships with the immediate-send fields here.
- The next chunk is required for the remainder of `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` and likely the rest of stream 7's descriptor registers.
- The actual register offsets for every macro in this chunk are outside this file in `dcn_4_2_0_offset.h`.
- Runtime ordering, locking, polling, interrupt acknowledgement, and indexed-data access protocols are defined in AMDGPU/DC implementation code and hardware specs, not in this generated shift/mask chunk.


### chunk_84bffc49f8f5_0028 lines 67233-67286

# Chunk Research: chunk_84bffc49f8f5_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 67233-67286

## Scope

This chunk is the final slice of the generated DCN 4.2.0 shift/mask header. It covers the tail of the `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS` bitfield definitions, the remaining `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` HDA/Azalia output stream descriptor field definitions, and the closing `#endif` for the header include guard.

The range is data-only C preprocessor content. It defines symbolic bit shifts and masks for hardware MMIO register fields; it contains no functions, structs, enums, inline helpers, or executable statements.

## APIs And Data Defined

- The exported API is a set of `#define` macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- For `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, this chunk defines visible shifts for `TRAFFIC_PRIORITY`, `STREAM_NUMBER`, `BUFFER_COMPLETION_INTERRUPT_STATUS`, `FIFO_ERROR`, `DESCRIPTOR_ERROR`, and `FIFO_READY`, then masks for the full visible control/status field set:
  - low control bits: `STREAM_RESET`, `STREAM_RUN`, `INTERRUPT_ON_COMPLETION_ENABLE`, `FIFO_ERROR_INTERRUPT_ENABLE`, and `DESCRIPTOR_ERROR_INTERRUPT_ENABLE`;
  - scheduling/identity fields: `STRIPE_CONTROL`, `TRAFFIC_PRIORITY`, and `STREAM_NUMBER`;
  - status/error bits: `BUFFER_COMPLETION_INTERRUPT_STATUS`, `FIFO_ERROR`, `DESCRIPTOR_ERROR`, and `FIFO_READY`.
- Full-width descriptor value registers are represented with shift `0x0` and mask `0xFFFFFFFFL`: `LINK_POSITION_IN_CURRENT_BUFFER`, `CYCLIC_BUFFER_LENGTH`, `BDL_POINTER_UPPER_BASE_ADDRESS`, and `LINK_POSITION_IN_CURRENT_BUFFER_ALIAS`.
- `LAST_VALID_INDEX` is an 8-bit field at shift `0x0` with mask `0x000000FFL`.
- `FIFO_SIZE` is a 16-bit field at shift `0x0` with mask `0xFFFFL`.
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_FORMAT` defines HDA stream format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, and `SAMPLE_BASE_RATE`.
- `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_BDL_POINTER_LOWER_BASE_ADDRESS` splits the lower buffer descriptor list pointer into unimplemented low bits `0x0000007FL` and the implemented address bits `0xFFFFFF80L`, implying 128-byte alignment for the lower address field.

These field macros pair with register offset macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`, where the matching `regAZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` registers are defined around offsets `0x4b7058` through `0x4b705f`, with the link-position alias at `0x4b7859`.

## Control Flow

There is no direct runtime control flow in this chunk. The macros participate in control flow indirectly through register access helpers and token-pasting macros used elsewhere in AMD display code.

The typical consuming flow is:

1. A DCN 4.2.0 implementation file includes `dcn_4_2_0_sh_mask.h` and the matching offset header.
2. Register table macros bind a symbolic `regAZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_*` offset to its corresponding field masks and shifts.
3. MMIO read/write/update helpers use the shift and mask constants to isolate, compose, or test individual HDA output stream descriptor fields.
4. Hardware state changes when those helpers program stream run/reset, interrupt enables, audio format, cyclic buffer length, last valid BDL index, or BDL pointer registers.

Because this is the final header slice, line 67286 only closes the include guard opened earlier in the file. It does not close a local block introduced inside this chunk.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants describe hardware register state for the AZSTREAM7_1 output stream descriptor in the DCN 4.2.0 HDA/Azalia audio block.
- Consumer writes to `CONTROL_AND_STATUS` can reset or run the stream, enable completion/error interrupts, set stripe/priority/stream-number fields, or acknowledge/status-check completion and error bits depending on register semantics outside this chunk.
- Consumer reads from `LINK_POSITION_IN_CURRENT_BUFFER` or its alias observe the current DMA link position within the active cyclic buffer.
- Consumer writes to `CYCLIC_BUFFER_LENGTH`, `LAST_VALID_INDEX`, `FORMAT`, and BDL pointer registers configure the stream buffer layout and audio sample format.
- The lower BDL pointer field layout reserves/unimplements bits 0-6 and places the usable lower base address at bit 7, so callers must preserve alignment and avoid treating the field as an arbitrary 32-bit byte address.

## Dependencies

- Matching register addresses are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`.
- This header is included by DCN 4.2 display implementation files such as `dmub/src/dmub_dcn42.c`, `dc/irq/dcn42/irq_service_dcn42.c`, `dc/clk_mgr/dcn42/dcn42_clk_mgr.c`, `dc/gpio/dcn42/hw_translate_dcn42.c`, `dc/gpio/dcn42/hw_factory_dcn42.c`, and `dc/resource/dcn42/dcn42_resource.c`.
- Register access depends on AMD display infrastructure that combines generated offset, base-index, mask, and shift macros into MMIO operations.
- The same AZSTREAM7_1 field layout appears in other generated DCN shift/mask headers, including older variants such as `dcn_1_0_sh_mask.h` and `dcn_3_1_6_sh_mask.h`; this suggests a stable HDA stream descriptor contract, but DCN 4.2.0 consumers must still use the DCN 4.2.0 offset map.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong mask or shift can make a register update alter the wrong hardware bit while still compiling cleanly.
- The chunk starts mid-definition for `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`; the `STREAM_RESET`, `STREAM_RUN`, interrupt-enable, and `STRIPE_CONTROL` shift macros are just before the requested range. Any field completeness check must account for that previous slice.
- The `FORMAT` masks are narrow and adjacent. Incorrect shifting or failure to mask input values can corrupt neighboring audio format fields.
- `BDL_POINTER_LOWER_BASE_ADDRESS` must keep the low unimplemented bits separate from the implemented address field. Treating the full 32-bit value as writable address data risks misaligned or invalid BDL programming.
- `FIFO_SIZE` and `FORMAT` share the same offset in the matching offset header, so consumers must respect register semantics and access width/aliasing rules from the hardware specification.
- The `L` suffix on mask constants preserves the generated macro form. Mechanical rewrites that change literal types could affect warning behavior or macro arithmetic in consumers.
- The final `#endif` is part of the whole header's syntactic correctness. Removing or duplicating it would break all users of `dcn_4_2_0_sh_mask.h`.

## Unresolved Cross-Chunk References

- Lines before 67233 contain the beginning of `AZSTREAM7_1_OUTPUT_STREAM_DESCRIPTOR_CONTROL_AND_STATUS`, including the register comment and the first six visible `__SHIFT` macros.
- The include guard name and all preceding DCN 4.2.0 register field definitions are outside this chunk.
- Field behavior such as write-one-to-clear status handling, read-only bits, reset values, and legal encodings for audio format fields is not documented in this generated header.
- The code paths that decide when AZSTREAM7_1 is enabled, reset, or programmed are outside this chunk in the AMD display/audio integration code.
- Absolute MMIO address calculation depends on the matching offset header and SoC base address tables, not on this shift/mask slice alone.

