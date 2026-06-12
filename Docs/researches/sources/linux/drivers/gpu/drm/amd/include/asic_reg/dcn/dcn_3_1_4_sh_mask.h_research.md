# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_80fa1fdd2d68_0001: lines 1-2579
- chunk_05b7a490b2de_0002: lines 2580-4948
- chunk_ada84b62d4fd_0003: lines 4949-7220
- chunk_8fdbeccc6807_0004: lines 7221-9707
- chunk_75905c9f07df_0005: lines 9708-12040
- chunk_9bf271e2bc6a_0006: lines 12041-14359
- chunk_20bf0bcb1589_0007: lines 14360-17026
- chunk_15397d8795cb_0008: lines 17027-19545
- chunk_f692886d57a8_0009: lines 19546-22080
- chunk_7e758aee9552_0010: lines 22081-24594
- chunk_5d9f599b2ceb_0011: lines 24595-27110
- chunk_c2460ceec3cc_0012: lines 27111-29615
- chunk_e04cf0352dcd_0013: lines 29616-32158
- chunk_ac83d1833d87_0014: lines 32159-34620
- chunk_5a92d16f4466_0015: lines 34621-36994
- chunk_d3960dacbb3f_0016: lines 36995-39388
- chunk_ff5f85ea3049_0017: lines 39389-41795
- chunk_5bae435cc422_0018: lines 41796-44209
- chunk_5c2bfdca7c89_0019: lines 44210-46617
- chunk_e676b816e28c_0020: lines 46618-49120
- chunk_a607f6eee327_0021: lines 49121-51594
- chunk_dfe2c41e982d_0022: lines 51595-54034
- chunk_33aa9878d26d_0023: lines 54035-56478
- chunk_cf1326e8c942_0024: lines 56479-59001
- chunk_8603ba93cff4_0025: lines 59002-61509
- chunk_c8eab9c44086_0026: lines 61510-61832

## Synthesized Findings

### chunk_80fa1fdd2d68_0001 lines 1-2579

# Chunk Research: chunk_80fa1fdd2d68_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 1-2579

## Scope

This chunk is the opening portion of a generated AMD DCN 3.1.4 register shift/mask header. It contains the SPDX/MIT license, include guard `_dcn_3_1_4_SH_MASK_HEADER`, and 2,041 `#define` entries in the requested range. The visible API is entirely preprocessor constants: each hardware register field is represented as a `__SHIFT` macro and usually a corresponding `_MASK` macro.

No C functions, structs, enums, inline helpers, or executable statements are defined in this chunk.

## API Surface

The macros follow a stable naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned bit mask.
- Register comments such as `//AZF0STREAM0_AZALIA_FIFO_SIZE_CONTROL` group fields under a register.
- `// addressBlock: ...` comments group registers under hardware address blocks.

Visible address blocks:

- `dce_dc_hda_azcontroller_azdec` at line 29: CORB/RIRB command ring, immediate command/response, and DMA position buffer fields.
- VGA legacy indexed blocks at lines 117, 165, 310, and 372: sequencer, CRTC, graphics controller, and attribute controller fields.
- `azendpoint_sinkinfoind` at line 454: sink manufacturer/product IDs, port IDs, sink description length, and description bytes 0-17.
- Audio CRC result blocks at lines 526, 553, 580, and 607: input CRC and CRC result registers for channel 0-7.
- `azf0stream0_streamind` through `azf0stream15_streamind` at lines 634-964: repeated stream FIFO sizing and latency counter fields for streams 0-15.
- `azf0endpoint0_endpointind` at line 986 and `azf0endpoint1_endpointind` at line 1530: complete visible endpoint macro sets for converter, pin, sink info, channel status override, LPIB, coding type, format change, remote keepalive, and audio interrupt status fields.
- `azf0endpoint2_endpointind` at line 2074: starts endpoint 2 and continues through line 2579, but this chunk ends before the endpoint 2 block is complete.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard:

- `#ifndef _dcn_3_1_4_SH_MASK_HEADER`
- `#define _dcn_3_1_4_SH_MASK_HEADER`

Consumers include this header to obtain constants for register-field packing/unpacking. Runtime behavior is controlled elsewhere by code that applies these masks and shifts to MMIO or indexed register values.

## State Model

The chunk describes hardware-visible state, not software-owned state.

- AZ controller state includes CORB/RIRB read/write pointers, reset bits, DMA enable bits, memory error indication, response interrupts, immediate command busy/result-valid bits, and DMA position buffer base/enable fields.
- VGA state covers legacy sequencer reset/clock/map/font fields, CRTC horizontal/vertical timing fields, cursor location and enable bits, graphics controller set/reset/read/write mode fields, and attribute palette/mode fields.
- Audio sink state includes EDID-like sink identity and text-description bytes.
- CRC state exposes 32-bit per-channel CRC result registers for two input CRC banks and two output/result banks.
- Stream state exposes FIFO minimum/maximum size, maximum latency support, latency counter reset, worst-case/cumulative latency, and cumulative request count for streams 0-15.
- Endpoint state describes HD-audio converter and pin capability/control state: audio widget capabilities, converter format, channel/stream IDs, digital converter status bits, stream format capabilities, supported sample sizes/rates, stripe control, GTC embedding and deltas, pin capabilities, unsolicited response controls, pin sense, speaker/channel allocation, audio descriptors, multichannel enables, lipsync/HBR, sink info, hot-plug/audio-enabled state, IEC 60958 channel-status override fields, association info, LPIB snapshots, coding type, format-change state, remote keepalive, and audio interrupt status.

## Dependencies

This header has no `#include` directives in the visible range. It depends on external generated companion headers and driver code for meaning and use:

- Register address headers normally provide matching register offsets or index addresses.
- AMD DCN/DM audio and display code normally consumes these `__SHIFT` and `_MASK` symbols through register access helpers/macros.
- The field meanings map to hardware specifications for DCN 3.1.4, HD Audio/Azalia, HDMI/DP audio, VGA compatibility registers, and IEC 60958 channel-status metadata.

The constants use `L`-suffixed integer literals, including full-width values such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L`. Callers must use types that preserve the intended 32-bit bit patterns.

## Risks

- The file is generated-style register metadata. Manual edits risk desynchronizing masks/shifts from silicon documentation and companion address headers.
- Many repeated endpoint and stream blocks differ only by numeric prefix. Copy/paste or generation mistakes could silently target the wrong stream/endpoint while compiling cleanly.
- Signedness and width are relevant for masks with bit 31 set, for example `0x80000000L`. Consumers should treat register values as unsigned 32-bit quantities.
- Several fields are write-sensitive hardware controls or status/clear bits, including reset, interrupt, unsolicited response force, format changed, and hot-plug/audio enabled fields. Incorrect read-modify-write handling in consumers can acknowledge, force, or clear hardware state unintentionally.
- This chunk provides no semantic constraints for legal field values. For example, sample-rate, channel-allocation, descriptor, and IEC 60958 fields require higher-level validation elsewhere.
- Endpoint 0/1/2 blocks are highly repetitive; downstream abstractions that assume identical endpoint layouts should still account for chunk/file boundaries and any later endpoint-specific differences.

## Unresolved Cross-Chunk References

- The include guard opened in this chunk is not closed within lines 1-2579, so the closing `#endif` is in a later chunk.
- `azf0endpoint2_endpointind` is incomplete at the chunk boundary. Line 2579 stops after `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED__FORMAT_CHANGE_RESPONSE__SHIFT`; the corresponding masks and the remainder of endpoint 2 are expected in a later chunk.
- Further endpoint blocks after endpoint 2 are not visible here, so the full endpoint count and any endpoint-specific deviations cannot be confirmed from this chunk alone.
- Macro consumers are not visible in this header slice; actual register access ordering, locking, MMIO/index selection, and field validation must be researched in driver source files or companion generated register address headers.


### chunk_05b7a490b2de_0002 lines 2580-4948

# Chunk Research: chunk_05b7a490b2de_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 2580-4948

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register bitfield mask/shift section for Azalia HDMI/DP audio codec endpoint instances. It contains only C preprocessor `#define` constants and register-name comments; there are no functions, structs, enums, include directives, variables, or executable statements in this range.

The visible slice contains 2,049 `#define` lines: 1,026 mask macros, 1,023 shift macros, and 306 distinct register-name prefixes. The range begins inside the `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED` group with mask definitions whose matching shift definitions are before line 2580. It then covers complete `azf0endpoint3_endpointind` through `azf0endpoint6_endpointind` address blocks and begins `azf0endpoint7_endpointind`, ending after only the first `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE__TAG__SHIFT` definition.

## APIs And Macro Surface

The public API exported by this chunk is the AMD register-header bitfield convention:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

Driver code includes this header with companion DCN 3.1.4 register-address headers and uses these constants to decode hardware register values or compose read-modify-write values for Azalia codec endpoint registers. Typical consumers clear a field with `~FIELD_MASK`, encode with `value << FIELD__SHIFT`, and extract with `(reg & FIELD_MASK) >> FIELD__SHIFT`.

The macro namespace is dominated by endpoint-prefixed names:

- `AZF0ENDPOINT2_*` at the beginning of the chunk, limited to the tail of pin format-change, wireless display, remote keepalive, audio enable status, and audio interrupt status fields.
- `AZF0ENDPOINT3_*`, `AZF0ENDPOINT4_*`, `AZF0ENDPOINT5_*`, and `AZF0ENDPOINT6_*`, each exposing the same complete converter, pin, sink-info, channel-status override, LPIB, coding, keepalive, enable, and interrupt-status register fields.
- `AZF0ENDPOINT7_*` at the end of the chunk, covering converter fields and early pin parameter fields before stopping at the start of pin unsolicited-response control.

Major register families repeated per complete endpoint include:

- Converter parameters and controls: audio widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, supported size/rates, stripe control, ramp rate, GTC embedding, and GTC counter delta/min/max.
- Pin parameters and controls: pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, speaker/channel allocation, audio descriptors 0-13, multichannel enable and enable2, lipsync/HBR responses, sink info 0-8, hot-plug control, forced unsolicited response, default configuration, multichannel mode, association info, output status, LPIB snapshot/LPIB/timer snapshot, coding type, format changed, wireless display identification, and remote keepalive.
- Codec channel-status override registers: `CODEC_CS_OVERRIDE_0` through `CODEC_CS_OVERRIDE_8`, covering IEC channel-status-style byte/bit fields and override enable controls.
- Audio status and interrupt registers: audio enable state, audio-enabled interrupt status, audio-disabled interrupt status, and audio-format-changed interrupt status.

## Control Flow

There is no direct software control flow in this chunk. The macros indirectly support control flow in display/audio driver code that programs or polls the Azalia hardware state machine.

Hardware sequencing implied by the fields includes:

- Converter setup flow: callers configure sample/channel format, channel/stream IDs, digital converter enable/status bits, keepalive, ramp rate, stream formats, and supported rates before or while enabling audio routing.
- Presentation-time/GTC flow: GTC embedding enable, offset-changed, clear-min/max-delta, embedding group, and counter delta/min/max fields support timing capture and synchronization sequences.
- Pin discovery/configuration flow: pin capabilities, widget control, configuration defaults, sink info, audio descriptors, speaker allocation, multichannel controls, coding type, lipsync, HBR, wireless display identification, and keepalive fields describe the HDMI/DP audio sink path that higher-level code must interpret in a coherent order.
- Hotplug and unsolicited-response flow: hot-plug presence, unsolicited tag/enable, forced response, pin sense, format-change reason/response, audio enable/disable flags, masks, and interrupt type fields imply interrupt service routines that acknowledge or mask hardware events.
- LPIB flow: snapshot-control, snapshot data, and timer snapshot fields support audio playback position capture. Consumers must coordinate snapshot request/enable bits with readback registers.

## State Modeled By The Macros

The chunk models hardware register state rather than software-owned data structures.

Important state categories include:

- Audio format state: number of channels, bits per sample, sample base divisor/multiple/rate, stream type, channel ID, stream ID, coding type, stream format support, audio rate capability, and audio bit capability.
- Digital converter state: digital enable, validity, validity configuration, pre-emphasis/copyright/non-audio/professional/level bits, channel-status category/code fields, and keepalive.
- Endpoint capability state: converter and pin audio-widget capabilities, pin impedance/jack/headphone/output/input/balanced I/O/HDMI/DP/VREF/EAPD capabilities, stripe capability, and power/control support flags.
- Sink and descriptor state: audio descriptor SAD fields such as coding type, channel count, supported rates, supported sample sizes, max bitrate, profile, byte indexes, speaker allocation, sink manufacturer/product identifiers, port IDs, connection info, and sink description bytes.
- Multichannel state: per-channel speaker mappings for channels 0-7, mute/enable bits for channels 0-7, channel count, channel enable, multichannel mode, and enable2 variants.
- Hotplug and event state: presence detect, unsolicited response tag and enable, forced codec response, pin sense, audio enabled/disabled/format-changed flags, interrupt masks, interrupt types, and audio enable status.
- Channel-status override state: consumer/professional, copyright, additional format info, category code, source/channel numbers, sampling frequency, clock accuracy, word length, original sampling frequency, validity, and per-byte override enables.
- Playback-position/timing state: LPIB snapshot controls, LPIB value, LPIB timer snapshot, presentation-time embedding group, GTC counter delta, and min/max observed delta.

## Dependencies

This chunk is meaningful only with surrounding generated AMD display headers and the AMDGPU/DC display register access infrastructure:

- Register offset/address macros for these field names are not in this chunk; they live in companion DCN 3.1.4 register offset headers.
- Callers depend on AMDGPU register read/write helpers and generated macro utilities elsewhere in the driver tree to apply these masks and shifts to MMIO values.
- Adjacent chunks are needed for complete boundary register records. The `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED` shift definitions precede line 2580, and most of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` follows after line 4948.
- Semantic encodings are not defined here. Values for audio coding types, channel allocations, sink-info byte meanings, stream formats, rate/bit capabilities, response reasons, interrupt types, and channel-status codes require hardware documentation or consuming driver code.
- Sibling ASIC-version headers may expose similar endpoint macro names with generation-specific masks and field availability. Code must include the header matching the target DCN 3.1.4 ASIC.

## Risks And Invariants

- Manual edits are high risk. A wrong mask or shift can silently corrupt audio endpoint programming, causing absent HDMI/DP audio, bad sample format selection, wrong channel mapping, broken sink capability reporting, missed audio interrupts, or invalid channel-status packets.
- The endpoint blocks are intentionally repetitive. Endpoint 3 through endpoint 6 should remain structurally aligned, and endpoint 7 is expected to continue the same pattern after this chunk.
- Boundary splits are significant. This range is not a complete semantic unit because it begins mid-register group and ends after only one field definition from the endpoint7 unsolicited-response group.
- Several generated names intentionally contain repeated words such as `*_MASK_MASK` for fields named `MASK`. These are part of the API and should not be normalized.
- Full-width masks such as `0xFFFFFFFFL` and high-position fields should be handled as unsigned register values to avoid signedness-sensitive behavior in downstream C code.
- Field widths do not validate inputs. Consumers must range-check or mask values before shifting into fields for sample formats, channel indexes, descriptor bytes, sink info bytes, GTC deltas, LPIB values, and interrupt masks.
- Status, mask, acknowledge, and force fields may have side effects when written. This header does not encode read-only/write-one-to-clear/write-one-to-set behavior, so usage must follow hardware documentation and existing driver conventions.

## Unresolved Cross-Chunk References

- Lines before 2580 contain the missing shift definitions and earlier fields for `AZF0ENDPOINT2_AZALIA_F0_CODEC_PIN_CONTROL_FORMAT_CHANGED`; this chunk only sees its masks.
- Lines after 4948 continue `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` with the missing mask definitions and likely the rest of endpoint7 pin/audio status surface.
- Earlier endpoint0-endpoint2 definitions and later endpoint7-plus definitions are outside this range; cross-endpoint consistency must be validated with those neighboring chunks.
- Register offsets, address block base mappings, and endpoint instancing rules are outside this mask/shift slice.
- Higher-level AMDGPU/DC code that consumes these constants for Azalia endpoint initialization, ELD/sink capability handling, HDMI/DP audio format programming, hotplug/unsolicited-response handling, GTC/LPIB timing, and interrupt handling is outside this source range.
- Hardware reset defaults, legal enum values, write ordering, and side-effect rules for the represented registers are not visible in this generated header chunk.


### chunk_ada84b62d4fd_0003 lines 4949-7220

# Chunk Research: chunk_ada84b62d4fd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 4949-7220

## Scope

This chunk is a generated-style slice of the DCN 3.1.4 register shift/mask header. It contains preprocessor constants only: field `__SHIFT` values and field `_MASK` values for Azalia F0 audio endpoint register fields. There are no functions, structs, enums, storage definitions, inline helpers, conditionals, or executable statements in this range.

The visible range contains 2,025 `#define` lines, 231 comment lines, and 8 `addressBlock` comments. It begins in the middle of the `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` field group and ends exactly after `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_SUPPORTED_SIZE_RATES`. The next input endpoint 7 pin-parameter group begins on line 7221, outside this chunk.

## APIs And Data Defined

The exported API surface is a macro namespace of hardware field metadata. Consumers combine a register value with these constants to extract or update bitfields, typically through AMDGPU/DCN register helper macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` names.

Major visible macro families:

- Tail of output `AZF0ENDPOINT7` pin control, including unsolicited response enable/tag, pin sense, widget output enable, speaker/channel allocation, audio descriptors 0-13, multichannel enables, lipsync, HBR, sink info, hot-plug control, forced unsolicited response, configuration default, codec status overrides, LPIB snapshots, coding type, format-change reporting, wireless display identification, remote keepalive, and audio enable/disable/format-change interrupt status.
- Input endpoint address blocks `azf0inputendpoint0_inputendpointind` through `azf0inputendpoint6_inputendpointind`, each with a repeated group layout for input converter and input pin controls.
- Start of input endpoint address block `azf0inputendpoint7_inputendpointind`, covering converter audio widget capabilities, converter format, channel/stream ID, digital converter control, stream formats, and supported size/rates.

The repeated input endpoint groups expose fields for:

- Converter audio widget capabilities: audio channel capability, input/output amplifier presence, override capability, format override, stripe, processing widget, unsolicited-response capability, connection list, digital, power control, left/right swap, delay, and type.
- Converter format: channel count, bits per sample, sample base divisor/multiple/rate, and stream type.
- Converter stream routing and digital control: channel ID, stream ID, digital enable, validity/configuration/preemphasis/copy/non-audio/professional bits, category code, and keepalive.
- Stream capability registers: full `STREAM_FORMATS` masks plus supported audio rate and bit capabilities.
- Input pin audio widget and pin capabilities: amplifier/processing/digital/power properties, impedance sense, trigger, jack detect, output/input capability, balanced pins, HDMI/DP capability, VREF, and EAPD.
- Input pin control/status: unsolicited response tag/enable, input pin sense presence/eldvalid, widget input enable, multichannel enable/mute/channel ID groups, HBR capability/enable, channel allocation, hot-plug audio enable/clock gating, forced unsolicited response, configuration default, LPIB snapshot/timer state, input activity/status-control interrupt enables, and HDMI/DP-style infoframe fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map ordering:

1. Complete most of output endpoint 7 pin-control field metadata after a field group started in the previous chunk.
2. Emit complete input endpoint blocks 0 through 6 with identical field layouts and endpoint-specific macro prefixes.
3. Start input endpoint block 7 and emit its converter-side metadata through supported size/rate fields.

Runtime sequencing, polling, locking, read-modify-write behavior, interrupt handling, and endpoint selection are all implemented by code that includes this header. This chunk only supplies numeric constants for bit placement.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers by itself, allocate memory, mutate driver state, or interact with hardware.

The constants indirectly affect hardware programming wherever consumer code uses them against Azalia F0 codec registers. Incorrect values would cause consumers to read or modify the wrong bits within a 32-bit register value. The most relevant state surfaces represented here are:

- Audio endpoint capability reporting, including HDMI/DP capability bits and supported sample rates/bit depths.
- Audio stream format and channel/stream routing for input converter endpoints.
- Digital converter state such as digital enable, category code, non-audio/professional flags, and keepalive.
- Pin control state, including unsolicited response enables, hot-plug audio enable, widget input/output enable, HBR enablement, channel allocation, configuration defaults, infoframe validity, and LPIB snapshots.
- Interrupt/status metadata for audio enabled, disabled, format changed, and input-activity/infoframe-change events.

## Dependencies

Visible and inferred dependencies:

- This file is the shift/mask partner for DCN 3.1.4 register offset headers in the same generated ASIC register tree. Consumers need both the address/offset macro and these field macros to perform correct register access.
- AMDGPU display and audio code likely accesses these constants through register helper macros that build field masks from the generated naming convention rather than through typed APIs.
- The chunk relies on C preprocessor global macro semantics. Once included, every macro in this range enters the including translation unit's macro namespace.
- Hardware register documentation or AMD's register database is the authoritative source for these bit positions. Local source inspection can verify structure and consistency but not silicon truth.
- The repeated endpoint blocks imply a dependency on instance selection elsewhere: code must choose endpoint 0-7 consistently with the register address being accessed.

## Risks And Invariants

- Boundary risk: line 4949 starts with `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE__ENABLE__SHIFT`; the same register's comment and `TAG__SHIFT` macro are on lines 4947-4948 in the previous chunk.
- Boundary risk: line 7220 ends after endpoint 7 converter supported size/rates. The next field group, `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, begins on line 7221 in the following chunk.
- Every field generally appears as a shift/mask pair. A missing or mismatched pair would break common read/write-field helper assumptions.
- The input endpoint blocks 0-6 are intentionally repetitive. Generation or copy errors are hard to spot because most identifiers differ only by endpoint number.
- The output endpoint 7 section has a different shape from the input endpoint sections. Consumers must not mix `AZF0ENDPOINT7_*` output-pin macros with `AZF0INPUTENDPOINT7_*` input-pin/converter macros.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` depend on consumers treating the register value as a 32-bit quantity. Signed intermediate types or unguarded shifts could create subtle bugs outside this header.
- Some registers expose status or interrupt fields while others expose writable controls. This header does not encode access type, write-one-to-clear behavior, reserved bits, or ordering constraints.
- All names are global preprocessor symbols. Including incompatible ASIC-family shift/mask headers in one translation unit can produce redefinition hazards or accidental use of the wrong family's constants.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_05b7a490b2de_0002` contains the start of `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_UNSOLICITED_RESPONSE` and earlier endpoint 7 pin-capability fields.
- Next chunk `chunk_8fdbeccc6807_0004` contains the continuation of `azf0inputendpoint7_inputendpointind`, beginning with endpoint 7 input pin audio widget capability fields and likely the remaining endpoint 7 input pin controls.
- File-level include guard, license/header context, preceding Azalia output endpoint blocks, later input endpoint/register families, and the final `#endif` are outside this chunk.
- Register address macros are not present here; they must be resolved from the matching DCN 3.1.4 offset header or other generated register-address metadata.
- Actual users, access sequencing, interrupt handling, and hardware side effects must be resolved in AMDGPU display/audio consumer code and hardware documentation.


### chunk_8fdbeccc6807_0004 lines 7221-9707

# Chunk Research: chunk_8fdbeccc6807_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 7221-9707

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header slice. It does not define executable functions, data objects, structs, or inline helpers. Its API surface is preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these macros with register addresses from companion `*_offset.h` headers and register access helpers elsewhere in the AMDGPU DC display stack. The macros encode bit positions and bit masks for HDA/Azalia audio codec endpoints, legacy VGA display control, DCCG clock-generation controls, DFS display clock divider controls, and the opening fields of DC perfmon0 counter control.

## APIs and Macro Families

### Tail of `AZF0INPUTENDPOINT7` input-pin codec fields

Lines 7221-7399 continue the seventh F0 Azalia input endpoint. Visible registers cover input pin audio widget capabilities, pin capabilities, unsolicited response control, input pin sense, widget input enable, multichannel enables for channels 0-7, HBR capability/enable, channel allocation, hot-plug audio enable state, forced unsolicited response payloads, default configuration response fields, LPIB snapshot/timer state, input activity/status interrupts, and audio infoframe fields.

Important fields include `AUDIO_CHANNEL_CAPABILITIES`, `INPUT_AMPLIFIER_PRESENT`, `UNSOLICITED_RESPONSE_CAPABILITY`, `DIGITAL`, `POWER_CONTROL`, `TYPE`, `HDMI`, `DP`, `TAG`, `ENABLE`, `PRESENCE_DETECT`, `IN_ENABLE`, `MULTICHANNEL*_ENABLE`, `MULTICHANNEL*_MUTE`, `MULTICHANNEL*_CHANNEL_ID`, `HBR_CAPABLE`, `HBR_ENABLE`, `AUDIO_ENABLED`, `PORT_CONNECTIVITY`, `LPIB`, `INPUT_ACTIVITY`, `CHANNEL_LAYOUT`, and `INFOFRAME_VALID`.

The chunk begins after related `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_*` fields in the previous chunk, so the full endpoint context is cross-chunk.

### `azendpoint_descriptorind` audio descriptor fields

Lines 7434-7562 define `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`. Each descriptor exposes speaker allocation, audio format code, channel count, sample rates, byte-3 payload, maximum bit rate, and bits-per-sample style fields. These are compact, repeated descriptor macros likely used to publish EDID/audio capability payloads through Azalia codec verbs.

### VGA/MMHUBBUB display decode fields

Lines 7563-7913 cover legacy VGA memory and display control. The first address block is indexed `dce_dc_mmhubbub_vga_dispdec[72..76]` and includes `VGA_MEM_WRITE_PAGE_ADDR` and `VGA_MEM_READ_PAGE_ADDR`. The following unindexed block defines:

- render/sequencer reset controls: `VGA_RENDER_CONTROL`, `VGA_SEQUENCER_RESET_CONTROL`
- mode and memory surface controls: `VGA_MODE_CONTROL`, `VGA_SURFACE_PITCH_SELECT`, `VGA_MEMORY_BASE_ADDRESS`, `VGA_DISPBUF*_SURFACE_ADDR`, `VGA_MEMORY_BASE_ADDRESS_HIGH`
- HDP/cache/test/QoS controls: `VGA_HDP_CONTROL`, `VGA_CACHE_CONTROL`, `VGA_TEST_CONTROL`, `VGA_QOS_CTRL`
- per-display VGA controls: `D1VGA_CONTROL` through `D6VGA_CONTROL`
- status/interrupt registers: `VGA_STATUS`, `VGA_INTERRUPT_CONTROL`, `VGA_STATUS_CLEAR`, `VGA_INTERRUPT_STATUS`
- classic VGA indexed/data registers: `CRTC8_IDX`, `CRTC8_DATA`, `SEQ8_IDX`, `SEQ8_DATA`, `GRPH8_IDX`, `GRPH8_DATA`, `ATTR*`, `DAC_*`, `GEN*`
- source muxing: `VGA_SOURCE_SELECT`

These macros expose state bits for VGA access status, display switching, auto-triggering, sequencer reset blanking, per-CRTC VGA enable/timing selection, memory disable/soft reset, cache invalidation, and surface addressing.

### HDA immediate command interfaces

Lines 7915-7929 define output and input immediate-command data/index fields for `AZENDPOINT0` and `AZINPUTENDPOINT0`. These are broad write fields: data is 32 bits and index is 17 bits. They form a low-level command transport surface for Azalia endpoint register access rather than semantic codec fields.

### DCCG display clock-generation fields

Lines 7933-8932 are the largest visible API region. They define DCCG/DISPDEC clocking controls:

- PHY pixel-clock resync: `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`
- DP/DTB DTO enable and parameter registers: `DP_DTO_DBUF_EN`, `DP_DTO[0-3]_PHASE`, `DP_DTO[0-3]_MODULO`, `DTBCLK_DTO*_PHASE`, `DTBCLK_DTO*_MODULO`, `DTBCLK_DTO_DBUF_EN`
- DSC/DPP clock DTO params: `DSCCLK[0-3]_DTO_PARAM`, `DPPCLK[0-3]_DTO_PARAM`, `DSCCLK_DTO_CTRL`, `DPPCLK_DTO_CTRL`
- CGTT and gate disable controls: `DPREFCLK_CGTT_BLK_CTRL_REG`, `DISPCLK_CGTT_BLK_CTRL_REG`, `SOCCLK_CGTT_BLK_CTRL_REG`, `SYMCLK_CGTT_BLK_CTRL_REG`, `DCCG_GATE_DISABLE_CNTL`, `DCCG_GATE_DISABLE_CNTL2`, `DCCG_GATE_DISABLE_CNTL3`, `DCCG_GATE_DISABLE_CNTL4`, `DCCG_GATE_DISABLE_CNTL5`
- display and DPP frequency transition controls: `DISPCLK_FREQ_CHANGE_CNTL`, `MILLISECOND_TIME_BASE_DIV`, `MICROSECOND_TIME_BASE_DIV`
- OTG pixel-rate controls: `OTG[0-3]_PIXEL_RATE_CNTL`, `OTG[0-3]_PHYPLL_PIXEL_RATE_CNTL`, `OTG_PIXEL_RATE_DIV`
- symbol/HDMI/PHY clock controls: `SYMCLK[A-E]_CLOCK_ENABLE`, `FORCE_SYMCLK_DISABLE`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `HDMISTREAMCLK0_DTO_PARAM`, `PHY[A-E]SYMCLK_CLOCK_CNTL`
- audio DTO controls: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO[0-1]_PHASE`, `DCCG_AUDIO_DTO[0-1]_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_PHASE`, `DCCG_AUDIO_DTBCLK_DTO_MODULO`
- vsync counter/latch controls: `DCCG_VSYNC_OTG[0-5]_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, `DCCG_VSYNC_CNT_INT_CTRL`
- misc: `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`, `DCCG_GLOBAL_FGCG_REP_CNTL`, `DC_MEM_GLOBAL_PWR_REQ_CNTL`, `DCCG_CAC_STATUS`, `DCCG_CAC_STATUS2`, `DCCG_SOFT_RESET`, `DMCUBCLK_CNTL`, `DCE_VERSION`, `DCCG_GTC_*`

The naming shows repeated lane/channel patterns. For example, OTG0-OTG3 pixel-rate controls share the same fields with numeric suffixes: pixel-rate source, DTBCLK DTO enable/status, DP DTO enable/status, add/drop pixel, pipe DTO source select, DIO FIFO error, and DIO error count.

### DFS display clock divider

Lines 8936-8958 define `DENTIST_DISPCLK_CNTL` in `dce_dc_dccg_dccg_dfs_dispdec`. It exposes DISPCLK/DPPCLK divider fields and handshaking bits: write divider, read divider, change mode, change toggle, done toggle, and change-done status. This is the only visible DFS register in this chunk.

### Azalia F2 root, output endpoint, and input endpoint fields

Lines 8960-9698 define Azalia F2 codec-indirect registers:

- Root/function-level codec parameters: vendor/device ID, revision ID, subordinate node count, power state set/actual, subsystem ID bytes, converter synchronization, reset, group type, supported size/rates, stream formats, and power-state capability flags.
- Output converter controls: converter format fields, channel/stream ID, digital converter flags (`DIGEN`, `V`, `VCFG`, `PRE`, `COPY`, `NON_AUDIO`, `PRO`, `L`, `CC`, `KEEPALIVE`), stripe control/capability, ramp rate, GTC embedding, audio widget capabilities, supported size/rates, and stream formats.
- Output pin controls: connection list, widget output enable, unsolicited response, pin sense, configuration default fields and byte-sliced variants, speaker allocation, channel allocation, down-mix info, audio descriptor and descriptor data, multichannel enables, lipsync, HBR, sink info index/data, multichannel mode, channel-status override bytes, association info, output status, LPIB snapshot/timer, coding type, format change status, wireless display identification, remote keepalive, pin widget capabilities, pin capabilities, and connection-list length.
- Input converter and input pin controls: input converter format/channel-stream/digital-converter fields, input converter widget capabilities/rates/formats, input pin widget enable, unsolicited response, pin sense, configuration default fields and byte-sliced variants, channel allocation, separate multichannel enables 0-7, HBR, LPIB snapshot/timer, input status, infoframe, channel status low/high, input pin widget capabilities, and input pin capabilities.

These macros have companion value enums in `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` for many `AZALIA_F2_CODEC_*` fields, so semantic values are not fully represented in this mask header.

### Opening of DC perfmon0 fields

Lines 9700-9707 start `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and define only the first six `DC_PERFMON0_PERFCOUNTER_CNTL` shift macros visible in this chunk: event select, cvalue select, increment mode, hardware control select, run-enable mode, and count-off-start-disable. The corresponding remaining shifts and masks continue after line 9707 and are unresolved in this chunk.

## Control Flow

There is no runtime control flow in this slice. The effective control flow is compile-time symbol selection:

1. Driver source includes the DCN 3.1.4 generated register headers.
2. Code selects a register address macro from offset headers and a field macro from this shift/mask header.
3. Register helper macros/functions shift values by `__SHIFT`, mask them with `_MASK`, and issue MMIO or indirect-register operations.

The visible register fields imply runtime flows outside this header:

- Azalia codec verb handling and HDMI/DP audio setup read or write the codec, converter, pin, ELD/descriptor, HBR, channel status, LPIB, infoframe, and unsolicited response fields.
- DCCG code programs display/audio DTO phase and modulo registers, gates and ungates clock roots, observes frequency-change done bits, and selects OTG/PHY/DP/DTB clock sources.
- VGA compatibility paths configure memory apertures, CRTC/VGA muxing, render controls, reset blanking, and interrupt/status bits.
- Perfmon setup uses the `DC_PERFMON0_PERFCOUNTER_CNTL` fields started at the chunk boundary.

## State

This header itself stores no mutable state. It defines bit layouts for hardware state held in DCN registers.

State represented by the macros includes:

- Audio codec state: codec power, reset, IDs, converter stream formats, channel stream IDs, channel status, keepalive, GTC embedding, HBR, multichannel mapping, LPIB counters, presence detect, speaker/channel allocation, audio descriptors, input activity, and infoframe validity.
- VGA state: memory page selection, surface addresses, VGA mode selection, per-display VGA enable/rotate/timing selection, sequencer reset behavior, status and interrupt latches, cache/HDP/reset controls, and source selection.
- Clock state: DISPCLK/DPPCLK/DSCCLK/DP/DTB/audio DTO phase/modulo, gate-disable bits, CGTT turn-on/off delays, soft reset bits, frequency-change handshakes, OTG pixel-rate source/adjustment/error fields, PHY/SYM/HDMI clock source and enable bits, vsync latch/counter values, time-base divisors, GTC DTO values, and DMCUB clock source.
- Perfmon state: counter event/control fields at the end boundary, with masks and additional fields continuing in the next chunk.

## Dependencies

Visible dependencies are compile-time and hardware-contract oriented:

- This file depends on exact DCN 3.1.4 register specifications. Any mismatch changes how AMDGPU programs hardware fields.
- The macros are used with register address definitions, usually from generated `dcn_3_1_4_offset.h` and related ASIC register headers in the same include tree.
- Runtime code typically consumes the masks through AMDGPU/DC register helper macros such as field update/read helpers, not directly as standalone logic.
- `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` contains semantic enum values for many `AZALIA_F2_CODEC_*` fields visible here.
- Adjacent ASIC versions, such as other `dcn_*_sh_mask.h` files, contain analogous macro families; changes need version-specific care.

## Risks

- Because the file is generated and consumed by macro name, renaming, deleting, or manually reformatting macros can break compile-time register access.
- Incorrect masks or shifts can silently program the wrong hardware bits. High-risk areas include clock gating/DTO controls, soft reset bits, VGA memory control, and Azalia HBR/channel-status fields because they affect display timing, audio stream validity, or legacy display access.
- Several repeated numeric patterns are easy to confuse manually: OTG0-OTG3, DPPCLK0-DPPCLK3, DSCCLK0-DSCCLK3, DTBCLK_DTO0-DTBCLK_DTO3, multichannel 0-7, and PHY/SYM clock lanes A-E/G.
- There are near-duplicate channel-pair and single-channel multichannel register layouts in the Azalia F2 pin section; a consumer must distinguish paired registers like `MULTICHANNEL01_ENABLE` from single-channel registers like `MULTICHANNEL1_ENABLE`.
- The line range cuts through logical register groups at both ends. A chunk-local review cannot verify completeness of the `AZF0INPUTENDPOINT7` input converter context before line 7221 or the `DC_PERFMON0_PERFCOUNTER_CNTL` masks after line 9707.

## Unresolved Cross-Chunk References

- Lines before 7221 contain the preceding `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_CONVERTER_*` definitions. The chunk starts at input pin widget capabilities, so the full endpoint 7 converter-to-pin relationship must be resolved from the previous chunk.
- `AZF0INPUTENDPOINT7_AZALIA_F0_CODEC_INPUT_PIN_CONTROL_INFOFRAME` appears at line 7391 and its complete field set is visible, but it belongs to a larger repeated endpoint family likely defined for endpoints 0-6 in earlier chunks.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13` are visible here, but their address definitions and any descriptor-indexing scheme are outside this shift/mask slice.
- VGA register addresses and any ASIC-specific address-array mapping for `dce_dc_mmhubbub_vga_dispdec[72..76]` are outside this chunk.
- DCCG register address macros and runtime programming sequences are not in this header; they must be correlated with offset headers and DC clock manager code.
- The `DENTIST_DISPCLK_CNTL` divider field meanings need companion enum or clock code context to interpret legal divider encodings.
- `DC_PERFMON0_PERFCOUNTER_CNTL` is incomplete at the end of the chunk. Its remaining shifts, all masks, and following perfmon counter registers continue after line 9707.


### chunk_75905c9f07df_0005 lines 9708-12040

# Chunk Research: chunk_75905c9f07df_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 9708-12040

## Scope

This chunk is a middle slice of the generated DCN 3.1.4 ASIC register shift/mask header. It contains 2,333 source lines and 2,186 `#define` constants. The chunk starts inside the `DC_PERFMON0_PERFCOUNTER_CNTL` register field list and ends inside the `DISP_INTERRUPT_STATUS` register field list, so it is not a syntactically or semantically complete register-block slice by itself.

The visible content defines preprocessor constants only. There are no C functions, structs, enums, inline helpers, includes, or conditional directives in this range.

## APIs And Constants Defined

The exported surface is a large set of register-field macro names with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed as compile-time constants by AMD display register access code and register-list macros elsewhere in the driver. The visible groups cover these address blocks:

- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`: tail of `DC_PERFMON0_PERFCOUNTER_CNTL`, then `DC_PERFMON0_PERFCOUNTER_CNTL2`, `DC_PERFMON0_PERFCOUNTER_STATE`, `DC_PERFMON0_PERFMON_CNTL`, `DC_PERFMON0_PERFMON_CNTL2`, counter-value interrupt/status, and high/low read registers.
- `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`: complete visible `DC_PERFMON1` performance-counter/perfmon field set.
- `dce_dc_dmu_dc_pg_dispdec`: display power-gating domain config/status registers for domains 0-3 and 16-19, plus DCPG interrupt status/control and `DC_IP_REQUEST_CNTL`.
- `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: complete visible `DC_PERFMON2` performance-counter/perfmon field set.
- `dce_dc_dmu_dmu_misc_dispdec`: DMU pipe disable, clock control, memory power control, SMU interrupt, zero-skipping control/status, and deep-sleep force allowance fields.
- `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware address/checksum, RAM access, event trigger, interrupt routing/status, communication mailbox, perfmon interrupt routing/status, DPRX interrupt routing/status, continuation interrupt registers, and interrupt counters.
- `dce_dc_dmu_ihc_dispdec`: GPU timer start/read controls and the beginning of display interrupt status for pipe/link 1.

Representative register families include `DC_PERFMON0/1/2_*`, `DOMAIN*_PG_*`, `DCPG_INTERRUPT_*`, `DMU_*`, `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, `DMCU_PERFMON_INTERRUPT_*`, `DMCU_DPRX_INTERRUPT_*`, `DC_GPU_TIMER_*`, and the first part of `DISP_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The practical flow is compile-time substitution:

1. Driver code includes this generated header, usually through AMD DC register headers.
2. Register-access helpers combine a field value with the `__SHIFT` and `_MASK` macros to encode or decode a 32-bit MMIO register value.
3. Callers write fields such as interrupt enables, clear bits, memory power force bits, mailbox commands, or perfmon configuration fields to hardware registers.
4. Callers read status fields such as DMCU interrupt occurrences, power-gating states, perfmon counter state, GPU timer reads, or display interrupt bits and decode them with the same constants.

Because the file only provides numeric constants, ordering in this chunk does not create runtime sequencing. Hardware behavior is driven by the register accesses in other source files.

## State And Hardware Effects

The macros do not allocate or mutate C state. They describe bit positions and masks for external display hardware state:

- Perfmon state: `DC_PERFMON0/1/2` fields configure event selection, counter value source, increment mode, run-enable mode, hardware stop controls, counter state, interrupt status/ack bits, and readback selection.
- Power-gating state: `DOMAIN*_PG_CONFIG` and `DOMAIN*_PG_STATUS` expose domain power force and status fields; DCPG interrupt registers expose power-up/down occurrence, clear, mask, type, and select fields for domains 0-3 and 16-19.
- DMU and DMCU control state: fields cover DMCU enable/reset/status, firmware program-counter/start/end/ISR addresses, IRAM/ERAM access, events, scratch, clock gating, and memory power controls.
- Interrupt routing state: DMCU interrupt status/enable/XIRQ selection macros map many display, AUX, HPD, ABM, perfmon, DPRX, and DCPG events either to the host or to the microcontroller.
- Mailbox state: `MASTER_COMM_*` and `SLAVE_COMM_*` data/command/control fields define the host-to-DMCU and DMCU-to-host communication registers.
- Timer and IHC state: `DC_GPU_TIMER_*` and `DISP_INTERRUPT_STATUS` fields describe GPU timer read/start-position controls and top-level display interrupt status bits.

Incorrect constants in this chunk would not fail locally, but would silently encode or decode the wrong hardware bit.

## Dependencies

This chunk depends on the surrounding generated register-header contract:

- Register address definitions are not present here; they are expected in sibling generated headers such as DCN 3.1.4 offset/address headers.
- Field accessor macros in AMDGPU DC code typically require both a register address macro and the matching `__SHIFT`/`_MASK` macros from this file.
- The constants assume 32-bit register fields; masks are written as hexadecimal literals with an `L` suffix.
- Register names and field names must match the naming expected by DC hardware abstraction macros and by higher-level display code that references DMCU, DMU, DCPG, IHC, and perfmon registers.

No local type definitions or functions are required in this chunk because the C preprocessor consumes these definitions directly.

## Risks And Invariants

- Boundary risk: line 9708 starts after earlier `DC_PERFMON0_PERFCOUNTER_CNTL` fields such as event selection and run-enable fields; any merge must include the previous chunk for the complete register definition.
- Boundary risk: line 12040 ends before the remaining `DISP_INTERRUPT_STATUS` masks for ABM and continuation bits; the next chunk is needed to complete that register and the following continuation status registers.
- Generated-file risk: manual edits can desynchronize this mask header from the corresponding offset header or from AMD hardware register specifications.
- Bitfield integrity risk: every `__SHIFT` must match its `_MASK`. Several registers reuse dense interrupt layouts where status, clear, enable, and XIRQ select fields share related bit positions; a one-bit error can route or clear the wrong interrupt.
- Naming risk: fields such as `*_INT_MASK_MASK` encode a hardware field named `*_INT_MASK`; the doubled `MASK_MASK` suffix is intentional in this generated naming scheme and should not be normalized away.
- Register-family repetition risk: `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2` are nearly identical. Bulk replacement or deduplication must preserve instance numbers and address-block association.
- Status/clear aliasing risk: many interrupt status and clear fields intentionally use the same mask value. Consumers need to know whether a register access is read-status or write-clear from the register semantics, not from the mask name alone.

## Unresolved Cross-Chunk References

- The start of `DC_PERFMON0_PERFCOUNTER_CNTL` is before line 9708 and is required to describe all fields in that register.
- The rest of `DISP_INTERRUPT_STATUS` and the `DISP_INTERRUPT_STATUS_CONTINUE*` chain begin after line 12040.
- The header guard, include context, and any generated-file metadata are outside this chunk.
- The address/offset macros that pair with these shift/mask constants are outside this file range.
- Runtime users that program DMCU firmware loading, perfmon counters, DCPG power domains, IHC timers, mailbox commands, and interrupt routing are outside this chunk and must be researched separately to confirm which fields are active on DCN 3.1.4.


### chunk_9bf271e2bc6a_0006 lines 12041-14359

# Chunk Research: chunk_9bf271e2bc6a_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 12041-14359

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor `#define` constants for register bit positions and bit masks. There are no functions, structs, enums, storage definitions, includes, or executable statements in this line range.

The effective API exported by this chunk is the set of macro names following the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended for register field packing, extraction, write-masking, interrupt status decoding, interrupt destination routing, timeout diagnostics, and DMCUB memory-region programming elsewhere in the AMDGPU display driver.

## Register And Macro Families

The chunk starts in the middle of the `DISP_INTERRUPT_STATUS` register family. Lines 12041-12044 are mask definitions for base display interrupt status fields whose corresponding shift definitions are in the previous chunk. The first complete block in this chunk is `DISP_INTERRUPT_STATUS_CONTINUE` at line 12045.

Major visible macro groups:

- `DISP_INTERRUPT_STATUS_CONTINUE` through `DISP_INTERRUPT_STATUS_CONTINUE25` at lines 12045-13019. These define display interrupt status continuation registers and a chained continuation bit, usually bit 31, that points to the next status register.
- `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY` at lines 12809-12868. These define packed 3-bit start-position fields for display pipes/timing domains D1-D8.
- Interrupt destination-routing registers at lines 13020-13936, including `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG*_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST`.
- `DMCUB_RBBMIF_SEC_CNTL` under `addressBlock: dce_dc_dmu_fgsec_dispdec` at lines 13937-13944. This defines DMCUB RBBMIF trust-level and source-id fields.
- RBBMIF timeout/status/disable diagnostics under `addressBlock: dce_dc_dmu_rbbmif_dispdec` at lines 13945-14064, including timeout delay, timeout source/status, timeout acknowledge/mask, per-client timeout-disable bits for clients 0-38, and invalid-access status flags.
- DMCUB region programming under `addressBlock: dce_dc_dmu_dmcub_dispdec` at lines 14065-14254. This covers region offsets/high offsets, top-address fields with enable bits, and region 3 code-window base/top/offset fields for CW0-CW7.
- DMCUB interrupt enable/ack/status blocks starting at lines 14255, 14294, and 14333. The chunk ends while defining `DMCUB_INTERRUPT_STATUS`.

## API Semantics

The macros are low-level hardware ABI constants. Callers are expected to use them with register helper macros or inline accessors elsewhere in the driver, for example by shifting a field value by `__SHIFT`, masking with `_MASK`, or testing whether a status bit is set.

The `DISP_INTERRUPT_STATUS_CONTINUE*` groups expose status bits for:

- OPTC/OTG timing events, underflow events, vertical interrupts, DRR timing updates, V update/vstartup/vready events, CPU self-service, and GSL vsync gaps.
- DIG/DisplayPort fast-training and video-stream-disable interrupts for DIGB through DIGH in this chunk.
- HPD, AUX, I2C/DDC, audio endpoint, and DCIO/DIO related events.
- DCCG, DMU, DIO, WB, DPP, MPC, HUBBUB, HUBP, DSC, and HPO perfmon counter interrupts.
- DCPG power domain up/down events, ABM ready/update events, DMCUB mailbox/timer/general data interrupts, DMCUB undefined-address and whitelist-invalid-access faults, DPIA interrupts, and MMHUBBUB warmup.

The interrupt destination groups expose one bit per interrupt source to route or classify interrupt delivery. Most field names are the same as their status counterparts with `_DEST` added, so downstream code can configure destination policy using the same hardware source vocabulary used for status decoding.

The DMCUB/RBBMIF groups expose control and diagnostic state for DMCUB bus interface security, timeout handling, invalid access reporting, DMCUB memory window address ranges, and DMCUB interrupt enable/ack/status handling.

## Control Flow

There is no software control flow in this chunk. The relevant control-flow model is hardware/event flow encoded in bit layouts:

- The display interrupt status registers form a continuation chain. `DISP_INTERRUPT_STATUS` bit 31 continues into `DISP_INTERRUPT_STATUS_CONTINUE`, and each complete `DISP_INTERRUPT_STATUS_CONTINUE*` block in this chunk commonly has a bit 31 mask named for the next continuation register. Consumers must follow these continuation bits to discover whether later status registers contain pending events.
- Interrupt source status and interrupt destination registers mirror each other by subsystem. A typical driver path will decode a pending source bit from a `DISP_INTERRUPT_STATUS_CONTINUE*` register, then use the corresponding `*_INTERRUPT_DEST` bit to determine or program where that source is routed.
- DMCUB interrupt control is split into enable, acknowledge, and status registers. The visible convention is that a bit name in `DMCUB_INTERRUPT_ENABLE` enables an interrupt, the aligned bit in `DMCUB_INTERRUPT_ACK` acknowledges it, and the aligned bit in `DMCUB_INTERRUPT_STATUS` reports it. The chunk ends before the full status/type family is visible.
- RBBMIF timeout state flows from configuration (`RBBMIF_TIMEOUT`), through status (`RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_STATUS_FLAG`), and through masking/disable control (`RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`).

## State Represented

All state is external hardware register state. This header does not own or mutate state; it describes how other code addresses state fields.

Important state fields visible in this chunk:

- Interrupt pending state across display, audio, AUX, HPD, I2C/DDC, DMCUB, HUBP/HUBBUB, WB, DPP, MPC, DSC, HPO, DCPG, and MMHUBBUB subsystems.
- Interrupt routing/destination state for DCCG, DMU, DCPG, MMHUBBUB, writeback, DCHUB, DPP perf counters, MPC, OPP, OPTC/OTG, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO.
- Timer start-position programming for VREADY, flip, V update without lock, and flip-away events. These registers pack multiple 3-bit domain fields into a single 32-bit register.
- RBBMIF timeout delay, request-hold timing, timed-out client bitmaps, timeout operation/read-write status, timeout ack/mask state, FIFO status, invalid-access type, and invalid-access address.
- DMCUB memory region offsets and high offsets, top-address fields, enable bits, and region 3 CW0-CW7 base/top/offset fields.
- DMCUB interrupt enable, acknowledgement, and partial status fields for timers, inbox/outbox ready/done, GPINT0-GPINT6, GPINT_IH, undefined-address faults, instruction-fetch faults, and data-write faults.

## Dependencies And Integration Points

This file is part of the AMDGPU DCN ASIC register include set. The macros are likely consumed together with register offset headers and generated register-list tables for DCN 3.1.4. The chunk itself does not include those dependencies, but its names depend on the generated naming contract shared by AMD display register-access code.

Integration points visible from naming:

- Display interrupt handlers and interrupt source tables depend on the `DISP_INTERRUPT_STATUS_CONTINUE*` masks to map hardware events to software interrupt sources.
- Interrupt routing setup depends on the `*_INTERRUPT_DEST` masks.
- DMCUB mailbox, firmware, and microcontroller support depends on `DMCUB_INTERRUPT_*` masks and DMCUB region address programming fields.
- RBBMIF diagnostics and security/error handling depend on `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT*`, `RBBMIF_STATUS*`, and `RBBMIF_INT_STATUS` fields.
- Hardware address-window programming depends on the split low/high offset fields and top-address enable bits in the `DMCUB_REGION*` blocks.

## Risks

- The chunk begins and ends mid-family. A reader using only this chunk lacks complete definitions for the preceding base `DISP_INTERRUPT_STATUS` shifts and the following `DMCUB_INTERRUPT_STATUS` completion and `DMCUB_INTERRUPT_TYPE` block.
- These constants are hardware ABI. A single incorrect shift or mask would silently target the wrong bit, causing missed interrupts, false interrupt handling, bad routing, broken DMCUB mailbox behavior, or incorrect timeout/security diagnostics.
- Many groups are highly repetitive but not fully uniform. For example, continuation registers vary in which OTG/DIG/HUBP/DPP instances appear and which bit positions are populated. Mechanical assumptions across blocks could introduce subtle instance-numbering bugs.
- Register fields are packed into 32-bit values with sparse gaps. Code that assumes dense fields or derives masks from shifts without respecting the explicit mask can corrupt neighboring fields.
- Several fields report fault, timeout, whitelist, invalid-access, or undefined-address conditions. Mishandling these bits can hide security or firmware-interface failures.
- DMCUB region top-address fields combine a 29-bit top address with an enable bit at bit 31. Updating the address without preserving the enable bit, or vice versa, can disable or misconfigure a region.

## Unresolved Cross-Chunk References

- Lines before 12041 contain the beginning of the `DISP_INTERRUPT_STATUS` block, including shift definitions for the masks visible at lines 12041-12044.
- The previous chunk likely contains file-level boilerplate, include guards, and earlier register families that establish this generated header's full context.
- The next chunk contains the remaining `DMCUB_INTERRUPT_STATUS` mask definitions beyond line 14359 and the following DMCUB interrupt type/control families.
- Consumers that map these masks to register addresses need the paired DCN 3.1.4 offset header; this chunk provides field positions only, not register addresses.
- The semantic meaning of destination bit values is not defined in this chunk. The macros identify destination fields, but the legal destination encoding/policy is determined by hardware documentation or consuming AMDGPU code outside this chunk.


### chunk_20bf0bcb1589_0007 lines 14360-17026

# Chunk Research: chunk_20bf0bcb1589_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 14360-17026

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains C preprocessor constants that describe bit offsets and bit masks for 32-bit hardware registers. There are no function bodies, structs, runtime branches, storage definitions, include directives, or conditional compilation blocks in the requested range.

The range starts in the middle of `DMCUB_INTERRUPT_STATUS`: line 14360 is already in the mask half of that register and earlier status shifts and first masks are outside the chunk. From there it covers the rest of the DMCUB interrupt/mailbox/control metadata, MCIF writeback buffer-manager fields, MMHUBBUB and VGAIF fields, HDA/Azalia windows and audio controller fields, DCHUBBUB SDPIF/return-path/arbitration/perfmon fields, and the beginning of DCN VM context page-table fields. It ends after `DCN_VM_CONTEXT10_PAGE_TABLE_BASE_ADDR_LO32`; the start/end address fields for context 10 and later contexts continue after the chunk.

## APIs And Data Contract

The public API is a set of generated preprocessor symbols consumed by AMDGPU/DC register-access code. For each visible hardware field, the header normally provides:

- `<REGISTER>__<FIELD>__SHIFT`: the low bit position of the field within the register.
- `<REGISTER>__<FIELD>_MASK`: the bit mask used to isolate or update that field.

Most full-width payload registers use shift `0x0` and mask `0xFFFFFFFFL`; narrower control/status fields use masks such as `0x00000001L`, `0x000000FFL`, `0x0000FFFFL`, or high-half masks like `0xFFFF0000L`. The constants are not self-sufficient: consumers must combine them with matching register address/offset definitions from companion DCN 3.1.4 headers and with AMD display register helper macros.

Major visible API families are:

- DMCUB control and messaging: tail of `DMCUB_INTERRUPT_STATUS`, full `DMCUB_INTERRUPT_TYPE`, extended interrupt status/context/ack, fault-address registers, secure reset/fault control, memory QoS control, inbox/outbox base/size/read/write pointers for mailboxes 0 and 1, timer trigger/current/window fields, scratch registers 0-15, `DMCUB_CNTL`, GPINT data in/out registers, low-speed wake interrupt enable, memory power control, processor id, soft reset, and GPINT data inputs 2-6.
- MCIF writeback and MMHUBBUB writeback: `MCIF_WB_*` buffer manager, buffer pitch/status/address/size/resolution, arbitration, clock/SCLK/P-state/self-refresh, VMID, minimum time-to-output, and watermark fields.
- MMHUBBUB core controls: warmup configuration/control/base/region/VMID, minimum TTO, top-level control, SMU watermark control, WBIF miscellaneous/outstanding counters, VGA source split, memory power status/control, clocking, soft reset, error status, and client unit id fields.
- VGAIF fields: `MCIF_CONTROL`, write-combine control, and phase outstanding counters.
- DC perfmon groups: `DC_PERFMON3_*`, `DC_PERFMON4_*`, and `DC_PERFMON5_*` counter control/state/monitor/value/interrupt fields for the visible MMHUBBUB, HDA, and DCHUBBUB perfmon address blocks.
- HDA/Azalia windows: stream index/data pairs for output streams 0-15, endpoint index/data pairs for endpoints 0-7, input endpoint index/data pairs for input endpoints 0-7, `AZ_CLOCK_CNTL`, Azalia controller clock/audio DTO/DMA/ring/CRC/memory power fields, codec root parameter/control fields, GTC group offsets, and display audio port connectivity fields.
- DCHUBBUB SDPIF/VM aperture fields: SDPIF config registers, physical VM request, force-IO status, framebuffer base/top/offset, AGP bottom/top/base, local HBM address start/end/lock control, and SDPIF memory power controls/status.
- DCHUBBUB return path and memory/CRC fields: return-path memory power, CRC control/results, DCC statistic controls/counters, compression buffer control, DET0-DET3 controls, memory power mode/status, compression-buffer memory power latencies, reserved-space fields, and debug control.
- DCHUBBUB arbitration and timing: outstanding request controls, saturation level, QoS force, DRAM state control, watermark sets A-D for urgent data, memory trip time, self-refresh entry/exit, Z8 entry/exit, DRAM clock change, fractional urgent bandwidth, host VM control, watermark change control, timeout enable, global timer, surface-check address pairs, VTG0-VTG3 controls, DCHUBBUB soft reset, DCHUBBUB/DCFCLK clock controls, vline snapshot, control/status, timeout detection/interrupts, frequency monitor, and test debug index/data.
- DCN VM context page tables: context 0 through context 9 are complete in this range, each with page-table depth/block-size control plus page-table base, start, and end address high/low fields. Context 10 starts at its control and base address high/low fields only.

## Control Flow

There is no executable control flow in this chunk. The only local ordering is the generated register-map order:

1. Finish the visible portion of DMCUB interrupt status and define the remaining DMCUB control, messaging, timer, scratch, GPINT, reset, and memory-power field metadata.
2. Enter the `dce_dc_mmhubbub_mcif_wb0_dispdec` address block and define writeback buffer manager fields for buffer state, addresses, sizes, arbitration, timing, VMID, and P-state interaction.
3. Define MMHUBBUB, VGAIF, HDA/Azalia, and DCHUBBUB address-block field metadata in the order generated from the ASIC register database.
4. Finish with the start of the `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec` VM request interface, covering VM contexts 0-9 and the beginning of context 10.

Runtime control flow is entirely in consumers outside this file. Typical caller behavior is to select an ASIC-specific register list, use the companion address macro for a register, then use these `__SHIFT` and `_MASK` constants with helpers such as read-modify-write field updates, packed register writes, or masked reads.

Several field names imply runtime sequencing requirements that this header does not implement: interrupt ack/status handling, mailbox pointer updates, buffer lock and new-content handoff, writeback buffer switching, audio indirect-index writes, CRC one-shot completion polling, memory-power force/status polling, watermarks and P-state transitions, soft resets, clock gating, timeout detection, and VM context programming.

## State And Semantics

This chunk defines immutable compile-time register metadata. It does not allocate software state and does not access hardware by itself. The fields describe mutable state in several hardware units:

- DMCUB state includes firmware-facing interrupts, timer events, inbox/outbox rings, general-purpose interrupt payload registers, scratch registers, fault address reporting, secure/soft reset status, and local memory power/QoS controls.
- MCIF writeback state includes buffer manager enable/interrupt/lock controls, per-buffer active/locked/overflow/new-content/TMZ/status bits, luma/chroma pitch and addresses, buffer resolution and size, arbitration slice/time-per-pixel controls, watermark/P-state controls, VMID selection, and minimum TTO.
- MMHUBBUB and DCHUBBUB state covers display memory hub timing, warmup, return paths, compression buffer sizing and interrupts, DCC statistics, DET allocation, memory power modes and statuses, clock control, soft reset, and data fabric request behavior.
- HDA/Azalia state is mostly indirect-window plumbing: repeated `INDEX` and `DATA` register pairs select stream, endpoint, input-endpoint, or codec-root indexed registers. Controller fields also describe DTO phase/module, DMA snoop/isochronous settings, CRC controls/results, cyclic-buffer sync, output stream arbitration, and audio memory power.
- Perfmon state includes counter event selection, increment/run/stop modes, counter state readback, current-value interrupt status/ack bits, monitor run controls, and high/low value reads.
- VM state includes DCN VM framebuffer/AGP/local-HBM apertures and VM context page-table controls. Context fields pair 32-bit high/low page directory base values with start/end logical page number ranges; high start/end fields expose only the high 4 bits, while low fields are full-width.

The generated field names encode the intended grouping but not legal enum values. For example, `*_MODE`, `*_SEL`, `*_STATE`, `*_QOS`, `*_MEM_PWR_MODE`, page-table depth, and page-table block-size masks identify bit layout only. The allowed values and required update order must come from hardware documentation or the driver code using these macros.

## Dependencies And Consumers

This chunk depends on the broader AMD DCN register-header ecosystem:

- Companion DCN 3.1.4 offset/address headers provide register addresses for names such as `DMCUB_INTERRUPT_TYPE`, `MCIF_WB_BUFMGR_SW_CONTROL`, `AZALIA_CONTROLLER_CLOCK_GATING`, `DCHUBBUB_ARB_HOSTVM_CNTL`, and `DCN_VM_CONTEXT0_CNTL`.
- AMD display register helper macros/functions combine the address definitions with these masks and shifts for MMIO reads/writes and field updates.
- DCN 3.1.4 display code includes this header directly, including `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`.
- Hardware-specific generated register-list tables outside this chunk likely map these raw symbols into higher-level structs for DMCUB, Hubbub, writeback, audio, VM, interrupt, and perfmon programming.

No local include guard, license, generator metadata, or top-level macro aliases are visible in the requested lines. Those are cross-chunk context.

## Risks And Edge Cases

- The chunk boundaries split register groups. `DMCUB_INTERRUPT_STATUS` begins before line 14360, so this chunk only has the later status masks; context 10 VM page-table fields continue after line 17026.
- These are hardware ABI constants. A wrong shift or mask compiles cleanly but can corrupt unrelated hardware fields, mis-handle interrupts, point a mailbox at the wrong address, or program an invalid VM aperture.
- Many macros are generated and repetitive across buffers, endpoints, streams, watermarks, VTGs, perfmon instances, and VM contexts. Copy/paste fixes are risky because one instance number or suffix can be wrong while the bit pattern still looks plausible.
- High-bit masks use `L` constants such as `0x80000000L`, `0xE0000000L`, `0xF0000000L`, `0xFF000000L`, and `0xFFFF0000L`. Consumers should use unsigned register types or established helper macros to avoid signedness and sign-extension surprises in ad hoc arithmetic.
- Several fields are status/ack/clear pairs. Generic read-modify-write code must respect write-one-to-clear or write-ack semantics where applicable; this header does not encode access type.
- Indirect Azalia stream/endpoint/input endpoint windows reuse a small index/data pattern. The visible masks describe the window register layout, not the indexed register namespace behind it. Using the wrong index aperture can access the wrong logical audio register.
- Memory power, clock gating, soft reset, timeout, watermark, CRC, and VM page-table fields require sequencing and polling in driver code. The mask header gives no delay, readiness, or lock ordering rules.
- VM context fields are repeated with identical bit positions. A table-driven user must keep context number, address macro, and mask prefix aligned; mixing a context 7 address with context 8 masks would likely compile but be semantically wrong.

## Unresolved Cross-Chunk References

- The earlier part of `DMCUB_INTERRUPT_STATUS`, including its register comment, all shift macros, and first masks through `DMCUB_INBOX1_READY_INT_STAT_MASK`, is in the previous chunk.
- The DMCUB interrupt enable and ack groups immediately preceding the visible status tail are outside this range.
- `DCN_VM_CONTEXT10_PAGE_TABLE_START_ADDR_*`, `DCN_VM_CONTEXT10_PAGE_TABLE_END_ADDR_*`, and contexts after 10 continue after line 17026.
- Matching register offset/address definitions for every field family are outside this shift/mask header chunk.
- Legal enum values, reset values, access permissions, side effects, and required programming sequences are not represented here and must be resolved from adjacent generated headers, consumer driver code, or hardware documentation.


### chunk_15397d8795cb_0008 lines 17027-19545

# Chunk Research: chunk_15397d8795cb_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 17027-19545

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register field shift/mask header segment. It contains preprocessor constants and address-block comments only; it defines no C functions, structs, enums, variables, or executable statements.

The range starts in the middle of the DCN VM context register family, at `DCN_VM_CONTEXT10_PAGE_TABLE_START_ADDR_HI32`, then covers the tail of DCN VM context/default/fault fields and the first three display hub pipe instances. It includes complete `HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, `DC_PERFMON6`, `HUBP1`, `HUBPREQ1`, `HUBPRET1`, `CURSOR0_1`, `DC_PERFMON7`, and `HUBP2` groups, plus the beginning of `HUBPREQ2` through part of `HUBPREQ2_DCN_DMDATA_VM_CNTL`.

## APIs And Data Defined

The chunk defines the public macro surface used by AMD display register-access code:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a register field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

The visible register groups are:

- `DCN_VM_CONTEXT10` through `DCN_VM_CONTEXT15`: page-table start/end fields for context 10 and full control/base/start/end field sets for contexts 11-15. Page-directory/base and logical-page-number fields split high and low address words; context control exposes page-table depth and block size.
- `DCN_VM_DEFAULT_ADDR_*` and `DCN_VM_FAULT_*`: default VM address, SPA/snoop flags, fault control, fault status, and fault address fields.
- `HUBP0_*`, `HUBP1_*`, and `HUBP2_*`: hub pipe surface configuration, address and tiling layout, primary/secondary viewport start and dimension, request-size configuration, hub pipe control/status, clock gating/status, VMPG configuration, debug registers, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ0_*` and `HUBPREQ1_*`: surface pitch, VMID, primary/secondary surface and meta-surface addresses for luma/chroma planes, surface TMZ/DCC control, flip control and flip interrupts, in-use and earliest-in-use readback, expansion modes, TTU/QoS controls, DMDATA VM status, VM aperture/TLB control, blank/destination/prefetch/timing parameters, cursor request settings, memory power controls/status, and late flip/vblank parameter extensions.
- `HUBPREQ2_*`: same repeated hub request schema as instances 0 and 1 from pitch/address/control fields through `HUBPREQ2_DCN_DMDATA_VM_CNTL`; the requested range ends before the final `DMDATA_VM_DONE_MASK` and before the later aperture, TLB, blank, destination, prefetch, and memory-power fields for instance 2.
- `HUBPRET0_*` and `HUBPRET1_*`: hub return control, memory power control/status, read-line controls, read-line values/status, and interrupt fields.
- `CURSOR0_0_*` and `CURSOR0_1_*`: cursor enable/mode/pitch/size/position/hotspot/stereo/address, cursor memory power state, and DMDATA address/control/QoS/status/software data fields for two cursor instances.
- `DC_PERFMON6_*` and `DC_PERFMON7_*`: performance counter control, counter source selection, counter state, perfmon enable/clear/start/stop, current-value interrupt configuration/status, and high/low value fields.

These constants are not standalone hardware addresses. They are intended to be combined with the matching DCN 3.1.4 offset definitions from `dcn_3_1_4_offset.h` and with display register helper macros such as `HUBP_SF(...)` that populate per-block register field tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual macro definition order, grouped by generated register block comments.

The constants imply external hardware programming flows:

- VM setup code writes context page-table controls and base/start/end logical page registers, then uses fault-control and fault-status fields to enable, clear, and inspect DCN VM faults.
- Hub pipe setup code programs format, rotation, mirroring, tiling, viewport dimensions, request sizes, and hub pipe control bits before enabling scanout or performing surface flips.
- Hub request programming writes addresses, pitches, VMID, DCC/TMZ metadata, TTU/QoS, prefetch, vblank, flip, and nominal delivery parameters; flip status/interrupt fields allow consumers to wait for or acknowledge surface flips.
- Cursor programming writes cursor surface address, size, position, hotspot, mode, memory power, and associated DMDATA state.
- Performance monitoring code selects event sources, starts/stops counters, clears counters, and reads high/low counter values through the `DC_PERFMON6` and `DC_PERFMON7` fields.

## State And Data Effects

This chunk itself creates no storage and mutates no state. All definitions are compile-time constants.

State effects occur only when external code uses these macros in MMIO read/modify/write operations:

- `*_ENABLE`, `*_SOFT_RESET`, `*_CLEAR`, `*_INTERRUPT_EN`, `*_INT_STATUS`, `*_UNDERFLOW_CLEAR`, and memory-power fields can change live display hardware behavior.
- Surface address, meta address, pitch, tiling, viewport, DCC, TMZ, VMID, and TLB fields control which memory is scanned out and how it is interpreted.
- Flip-control fields such as `SURFACE_UPDATE_LOCK`, `SURFACE_FLIP_TYPE`, `SURFACE_FLIP_PENDING`, GSL, stereo-sync, triple-buffer, and pending-delay fields coordinate double-buffered scanout updates.
- TTU, QoS, prefetch, nominal, vblank, blank-offset, and per-line-delivery fields affect memory-request timing and underflow risk.
- Status/readback fields such as in-use addresses, earliest-in-use addresses, clock-on bits, no-outstanding-request bits, fault status, DMDATA done/fault/late/underflow, and performance counter values expose hardware state; the header does not encode whether reads are latched or whether writes are write-one-to-clear.

## Dependencies

The file is guarded by `_dcn_3_1_4_SH_MASK_HEADER`. This chunk depends on the surrounding generated header for include guards, licensing, and adjacent register definitions.

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`, which supplies the corresponding register offsets and base indices.
- DCN 3.1.4 consumers such as `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, which include both the offset and mask headers.
- AMD display register helper macros and structs outside this chunk, especially hub pipe field-list macros such as `HUBP_SF(...)`, which combine register names and field names with the `__SHIFT`/`_MASK` definitions.
- Sibling ASIC generated headers such as other `dcn_*_sh_mask.h` files, which show the same naming contract across DCN versions but must not be mixed blindly with this DCN 3.1.4 offset set.

No kernel API, allocation primitive, locking primitive, or external library call is declared directly in this range.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. The range begins after `DCN_VM_CONTEXT10_CNTL` and `DCN_VM_CONTEXT10_PAGE_TABLE_BASE_ADDR_*` were already defined, and it ends before `HUBPREQ2_DCN_DMDATA_VM_CNTL__DMDATA_VM_DONE_MASK` plus the rest of the `HUBPREQ2` block.
- Every mask must match its field shift and width. A one-bit error changes MMIO programming silently and can affect display memory addressing, flips, VM fault handling, power control, or interrupt clearing.
- Instance prefixes are part of the API. `HUBP0`/`HUBP1`/`HUBP2`, `HUBPREQ0`/`HUBPREQ1`/`HUBPREQ2`, `HUBPRET0`/`HUBPRET1`, `CURSOR0_0`/`CURSOR0_1`, and `DC_PERFMON6`/`DC_PERFMON7` must remain distinct even when field layouts are repeated.
- The header provides bit locations but not access semantics. Valid enum values, reset values, volatile behavior, sequencing requirements, and write-one-to-clear rules must be supplied by hardware documentation or consumer code.
- Address and field headers must come from the same ASIC register database. Combining these DCN 3.1.4 masks with another DCN version's offsets can target correct-looking field names at wrong addresses.
- Generated macro names are global preprocessor symbols. Duplicate or stale definitions can produce compile-time redefinition diagnostics or harder-to-debug incorrect macro expansion if include ordering changes.

## Unresolved Cross-Chunk References

- The start of the `DCN_VM_CONTEXT10` register set, including its `CNTL` and page-table base address fields, is before this chunk.
- The end of `HUBPREQ2_DCN_DMDATA_VM_CNTL` and the remaining `HUBPREQ2` aperture, TLB, blank, destination, prefetch, vblank, flip, nominal, per-line-delivery, cursor, and memory-power fields are after this chunk.
- Register addresses for every field are in `dcn_3_1_4_offset.h`, outside the requested range.
- The code that consumes these masks for register table initialization and MMIO access is outside the chunk.
- Hardware access details such as enumerated field meanings, reset defaults, update-lock ordering, interrupt clear behavior, and readback latching are not visible in this header segment.


### chunk_f692886d57a8_0009 lines 19546-22080

# Chunk Research: chunk_f692886d57a8_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 19546-22080

## Scope

This chunk is a contiguous slice of the generated DCN 3.1.4 register shift/mask header for AMD display hardware. It contains preprocessor constants only: 2,110 visible `#define` lines, split into 1,056 `__SHIFT` definitions and 1,054 `_MASK` definitions. There are no C functions, structs, enums, branches, or storage declarations in the requested range.

The line range starts at the final mask field for `HUBPREQ2_DCN_DMDATA_VM_CNTL` and then covers the rest of several DCN display register blocks:

- Late `HUBPREQ2` VM, prefetch, flip, nominal, delivery, cursor-settings, and memory-power fields.
- Complete `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` field definitions.
- Complete `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9` field definitions.
- DPP instance 0 blocks for `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and the beginning-to-middle of `CM0`.
- `CM0_CM_GAMCOR_RAMA` region fields and most of `CM0_CM_GAMCOR_RAMB` region fields through the first mask of `CM0_CM_GAMCOR_RAMB_REGION_26_27`.

## APIs And Data Contract

This header exposes generated macro names following the AMD display register convention:

```c
#define <REGISTER>__<FIELD>__SHIFT <bit-position>
#define <REGISTER>__<FIELD>_MASK   <bit-mask>L
```

The macros are consumed indirectly by register-helper macros such as `FD_SHIFT`, `FD_MASK`, `REG_FIELD`, `SR`, `HUBP_SF`, `TF_SF`, `IPP_SF`, `DMUB_SF`, and irq-service register tables. The paired shift and mask constants form the field contract for read-modify-write operations and packed field extraction. The paired definitions must agree: a field shifted by `__SHIFT` must land inside the corresponding `_MASK`.

Visible API groups include:

- `HUBP3_*`: surface format, tiling, viewport, request-size, blanking, soft reset, clock-gating, VM page, debug, and performance measurement fields for hub pipe instance 3.
- `HUBPREQ2_*` and `HUBPREQ3_*`: request-side surface pitch, address, meta-address, flip-control, VM aperture/TLB, DMDATA VM, TTU QoS, prefetch, blanking, flip, nominal, line-delivery, cursor, and memory-power fields.
- `HUBPRET2_*` and `HUBPRET3_*`: return-side DET buffer control, pack/crossbar fields, memory-power control/status, read-line reporting, and interrupt fields.
- `CURSOR0_2_*` and `CURSOR0_3_*`: cursor enable/mode/format, expansion mode, address, size, position, hot spot, stereo, destination offset, memory-power, DMDATA address/control/QoS/status, and software data fields.
- `DC_PERFMON8_*` and `DC_PERFMON9_*`: perf counter source, clear/send/overflow controls, state, global perfmon mode, window controls, and counter value fields.
- `DPP_TOP0_*`: DPP clock/reset, CRC value/control, and host-read rate fields.
- `CNVC_CFG0_*` and `CNVC_CUR0_*`: input pixel format, conversion controls, float conversion bias/scale, color key ranges, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrices for normal and B paths, and cursor conversion controls.
- `DSCL0_*`: scaler coefficient RAM, scaler mode/taps/init/ratios, manual replication, DSCL control/update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format, memory-power, OBUF control, and OBUF memory-power fields.
- `CM0_*`: color-management bypass/update, post-CSC and gamut-remap matrices for normal and B paths, bias, gamma-correction control/LUT access, and gamma-correction region metadata for RAM A and RAM B.

## Control Flow

There is no local runtime control flow. Build-time control flow is pure macro substitution:

1. DCN314 source files include `dcn_3_1_4_offset.h` for register offsets and this file for field positions.
2. Register-list macros instantiate arrays or structs of offsets, masks, and shifts.
3. Runtime driver code calls register helper operations such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_READ`, and `REG_WRITE`.
4. Those helpers use the generated mask/shift values to pack or unpack fields in memory-mapped display controller registers.

The visible chunk therefore participates in hardware programming paths for plane fetch, VM/page-table behavior, flip interrupts, cursor state, performance counters, DPP color conversion/scaling, CRC, and gamma correction, but it does not itself choose those paths.

## State And Semantics

All state represented here is hardware register state, not C-owned memory. The macros describe bit layout for 32-bit MMIO registers. Semantic state includes:

- Plane fetch state: `HUBP3` and `HUBPREQ3` fields describe surface format, tiling, viewport windows, swath/PTE/meta request sizing, VM apertures, TLB mode, flip state, in-use addresses, prefetch timing, delivery timing, and underflow/timeout status.
- Cursor state: `CURSOR0_2` and `CURSOR0_3` fields describe cursor image format, position, stereo behavior, address, power state, and DMDATA behavior.
- Interrupt and status state: `HUBPREQ*`, `HUBPRET*`, `HUBP3`, and `DC_PERFMON*` fields include clear/status bits, flip interrupt controls, read-line status, overflow flags, and perf counter state.
- Clock and power state: `HUBP3_HUBP_CLK_CNTL`, `HUBPREQ*_HUBPREQ_MEM_PWR_*`, `HUBPRET*_HUBPRET_MEM_PWR_*`, `CURSOR0_*_CURSOR_MEM_PWR_*`, `DSCL0_DSCL_MEM_PWR_*`, and `DSCL0_OBUF_MEM_PWR_CTRL` describe clock enable/gating and SRAM/memory power controls.
- DPP pixel pipeline state: `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and `CM0` fields describe format conversion, color-keying, alpha handling, pre/post CSC matrices, gamut remap, scaling coefficients, line-buffer format, CRC, and gamma-correction LUT/region controls.

Many fields are read-only status or current-mode mirrors by convention, such as `*_CURRENT`, `*_STATUS`, `*_STATE`, `*_INUSE`, `*_EARLIEST_INUSE`, `*_UPDATE_PENDING`, and `*_DONE`. Other fields are control bits or packed numeric parameters. The chunk does not encode access permissions, reset values, valid enum values, or sequencing constraints; those come from hardware specs and consuming driver code.

## Dependencies

Direct dependencies visible from the repository include:

- `dcn_3_1_4_offset.h`, which supplies the matching `reg*` offsets and base indices for the register names whose field masks are defined here.
- DCN314 consumers: `display/dc/resource/dcn314/dcn314_resource.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dmub/src/dmub_dcn314.c` include this header.
- AMD display register helper layers such as `reg_helper.h` and `dmub_reg.h`, which expand field names into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` references.
- Per-block register-field lists in hubp, cursor, dpp, ipp, perfmon, irq, and DMUB code. These lists rely on exact macro spelling and on synchronization between offset and sh/mask headers.
- Hardware-generated naming conventions shared with other DCN versions. Instance suffixes such as `2`, `3`, `8`, `9`, and `0` map these field definitions to repeated hardware blocks.

## Risks And Edge Cases

- The chunk begins in the middle of the `HUBPREQ2_DCN_DMDATA_VM_CNTL` definition group: the related `__SHIFT` lines and most masks are before line 19546. A chunk-local parser would see only `DMDATA_VM_DONE_MASK` for that register.
- The chunk ends in the middle of `CM0_CM_GAMCOR_RAMB_REGION_26_27`: only the four shifts and the first mask are visible. The remaining masks for region 26/27 are on following lines outside the requested range.
- This is generated register metadata. Manual edits are high risk because one wrong bit position can silently corrupt MMIO writes or reads while still compiling successfully.
- Mask/shift mismatches are not checked locally. A wrong `_MASK` can either clobber adjacent hardware fields during writes or return wrong values during reads.
- Register names must remain aligned with `dcn_3_1_4_offset.h`. A valid field macro without the matching register offset, or vice versa, breaks generated register tables at compile time.
- Fields with clear/status semantics, such as interrupt clear, underflow clear, timeout clear, overflow clear, and VM fault/underflow clear bits, are especially sensitive to incorrect masks because writes may acknowledge or lose hardware events.
- Power and clock-gating fields can affect hardware availability. Bad values in `*_MEM_PWR_*`, `*_CLOCK_ENABLE`, and gate-disable fields may cause hangs, blank output, or unreliable status reads.
- Color/scaler/gamma fields are dense packed numeric data. Off-by-one masks in matrix, coefficient, LUT, or region fields can produce subtle visual corruption rather than obvious failures.

## Unresolved Cross-Chunk References

- Lines before 19546 are needed to complete the `HUBPREQ2_DCN_DMDATA_VM_CNTL` field group that this chunk starts inside.
- Lines after 22080 are needed to complete `CM0_CM_GAMCOR_RAMB_REGION_26_27` and the rest of the CM0 gamma-correction RAMB region definitions.
- The corresponding offset declarations in `dcn_3_1_4_offset.h` are outside this chunk and are required to map these field definitions to actual MMIO addresses.
- The consuming register-field list macros are outside this chunk, so the exact subset of fields instantiated for each runtime object cannot be proven from this slice alone.
- Hardware access semantics, legal enum values, reset values, and sequencing rules are not represented in this sh/mask header and must be recovered from AMD display documentation or from higher-level DCN driver code.


### chunk_7e758aee9552_0010 lines 22081-24594

# Chunk Research: chunk_7e758aee9552_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 22081-24594

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header slice. It contains only C preprocessor constants and register/address-block comments. There are no functions, structs, enums, local variables, branches, loops, or runtime statements.

The exported constants define bit offsets (`__SHIFT`) and bit masks (`_MASK`) for parts of DPP0 and DPP1 display pipeline blocks. The chunk starts in the middle of `CM0_CM_GAMCOR_RAMB_REGION_26_27`, covers the tail of DPP0 color-management gamma/shaper/3DLUT definitions, then covers DPP0 perfmon instance 10, DPP1 top/CNVC/cursor/scaler blocks, and much of DPP1 color management. It ends in the middle of `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G`.

## APIs And Exports

The API surface is preprocessor-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field's register mask.

Major exported register families in this chunk:

- `CM0_CM_GAMCOR_RAMB_REGION_*`: tail of DPP0 gamma-correction RAM B region map, including the last masks for region pair `26_27` and complete region pairs `28_29`, `30_31`, and `32_33`.
- `CM0_CM_BLNDGAM_*`: DPP0 blend gamma control, LUT index/data/control, RAM A and RAM B start/slope/base/end/offset registers, and region-pair maps for regions `0_1` through `32_33`.
- `CM0_CM_HDR_MULT_COEF`, `CM0_CM_MEM_PWR_CTRL`, `CM0_CM_MEM_PWR_STATUS`, `CM0_CM_DEALPHA`, and `CM0_CM_COEF_FORMAT`: DPP0 HDR multiplier, gamma/blend-gamma memory power force/disable/status, dealpha enable/blend mode, and coefficient format fields.
- `CM0_CM_SHAPER_*`: DPP0 shaper LUT control/data/write-enable, per-channel offsets/scales, RAM A/RAM B start and end controls, and region-pair maps for regions `0_1` through `32_33`.
- `CM0_CM_MEM_PWR_CTRL2`, `CM0_CM_MEM_PWR_STATUS2`, and `CM0_CM_3DLUT_*`: DPP0 shaper and HDR 3D LUT memory power controls/status plus 3D LUT mode, index, data, 30-bit data, read/write control, output normalization, per-channel output offsets/scales, and test debug index/data.
- `DC_PERFMON10_*`: DPP0 performance monitor counter controls, counter state, perfmon global control, interrupt/status/ack fields, high/low compare or readback fields, and current counter value fields.
- `DPP_TOP1_*`: DPP1 clock enable/gating, soft reset controls for CNVC/DSCL/CM/OBUF, CRC value/control, and host read rate.
- `CNVC_CFG1_*` and `CNVC_CUR1_*`: DPP1 converter surface format, format expansion/conversion/bypass/clamp/crossbar/update-pending controls, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, pre-degamma/pre-realpha, and cursor enable/mode/color/scale-bias fields.
- `DSCL1_*`: DPP1 scaler coefficient RAM select/data, scaler mode and taps, two-tap/manual replicate controls, horizontal/vertical ratios and initial phases, black color, update/autocal, overscan, OTG blanking, recout/MPC sizes, line-buffer data format/partitioning/counters, DSCL memory power control/status, OBUF control, and OBUF memory power state.
- `CM1_CM_*`: DPP1 color-management control, post-CSC matrices, gamut-remap matrices, bias, gamma-correction control/LUT/RAM A/RAM B region maps, blend-gamma control/LUT/RAM A region maps, and the beginning of blend-gamma RAM B start/base controls.

Common field layouts repeat across these families:

- RAM region-pair registers pack two regions with LUT offset fields at shifts `0x0` and `0x10`, and segment-count fields at shifts `0xc` and `0x1c`.
- Many coefficient and coordinate registers pack two 16-bit fields at shifts `0x0` and `0x10`.
- Per-channel color registers repeat for `R`, `G`, and `B`, or for color aliases such as `CR_R`, `Y_G`, and `CB_B`.
- Memory power controls use paired force/disable fields and corresponding state fields.

## Control Flow

There is no executable control flow. The only ordering is declarative:

- Register comments group related `#define` constants.
- `addressBlock` comments mark transitions between generated hardware blocks.
- For most registers, all shift macros are emitted before the corresponding mask macros.
- Hardware instances are encoded in names, for example `CM0`, `DC_PERFMON10`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, and `CM1`.

Runtime behavior is external. Driver code including this header uses these macros with companion register-address definitions and MMIO helper macros/functions to pack values into registers, extract values from register reads, poll state fields, or program LUT/register sequences.

## State Model

This chunk describes hardware register state, not software-owned memory.

The represented state includes:

- DPP0 color pipeline state for blend gamma, shaper LUTs, gamma RAM A/B region geometry, HDR multiplier, coefficient formats, dealpha behavior, 3D LUT contents/mode, output normalization/scaling, debug access, and CM memory power state.
- DPP0 performance-monitor state for event selection, counter increment/run/interrupt modes, counter state for eight counters, current values, threshold/high-low values, and interrupt status/acknowledge bits.
- DPP1 top-level pipeline state for clocks, resets, CRC configuration/results, and host read throttling.
- DPP1 converter and cursor state for pixel format, alpha handling, channel crossbar, color keying, pre-CSC matrices, pre-degamma/pre-realpha, cursor mode, cursor colors, and cursor scaling/bias.
- DPP1 scaler and buffer state for coefficient RAM programming, scaling modes/taps/ratios/phases, viewport/recout/MPC sizing, line-buffer partitioning/counters, DSCL memory power, and OBUF control/power.
- DPP1 color-management state for post-CSC, gamut remap, bias, gamma correction RAM A/B region maps, blend-gamma RAM A region maps, and partial blend-gamma RAM B setup.

The constants do not encode reset values, access permissions, write-one-to-clear behavior, timing constraints, or whether a field is latched/current/pending beyond field names such as `*_CURRENT`, `*_UPDATE_PENDING`, `*_STATUS`, and `*_ACK`.

## Dependencies

Direct dependencies are include-time and generated-header conventions:

- Consumers need C preprocessor support for `#define`.
- Consumers must include this header before referencing these macro names.
- Consumers need companion DCN 3.1.4 register offset/address headers because this chunk provides masks and shifts only.
- Consumers need AMDGPU/DC register access helpers that apply shifts and masks consistently.
- Correctness depends on the hardware register specification and generator that produced `dcn_3_1_4_sh_mask.h`; this chunk alone cannot validate whether a field is writable, readable, reserved, or side-effecting.

There are no local includes, type dependencies, or function dependencies inside this line range.

## Risks And Fragility

- Boundary incompleteness: lines 22081-22083 contain only the final masks for `CM0_CM_GAMCOR_RAMB_REGION_26_27`; its comment and shift macros are in the previous chunk.
- Boundary incompleteness: line 24594 contains only the shift macro for `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G`; its mask and subsequent RAM B base/end/offset/region definitions are in the next chunk.
- Mask/shift coupling is implicit. A consumer using a mask from this chunk with a shift from another hardware generation, DPP instance, or adjacent register can silently corrupt adjacent fields.
- The file is highly repetitive and generated. Single-symbol generation mistakes are hard to detect visually because DPP0/DPP1, RAM A/RAM B, and channel variants intentionally look nearly identical.
- Several masks use high bits or all bits, such as `0x80000000L`, `0xE0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers should treat these as unsigned register masks to avoid signed `long` surprises in arithmetic or comparisons.
- Status/ack/pending and memory-power fields can have hardware side effects or timing requirements. The header does not distinguish safe read-modify-write fields from latched, read-only, write-one-to-clear, or sequencing-sensitive fields.
- LUT programming fields such as index/data/write-enable and RAM selection fields imply ordered programming sequences, but this header exposes only bit positions. Incorrect sequencing must be guarded by higher-level driver code.
- Cross-instance assumptions are risky: equivalent-looking `CM0_*` and `CM1_*` fields may share layouts but still require the matching instance register address and pipeline context.

## Unresolved Cross-Chunk References

- Previous chunk: the full `CM0_CM_GAMCOR_RAMB_REGION_26_27` definition is incomplete here; the region comment, all shift macros, and the `REGION26_LUT_OFFSET_MASK` are before line 22081.
- Previous chunk: earlier DPP0 `CM0_CM_GAMCOR_RAMA_*` and most `CM0_CM_GAMCOR_RAMB_*` definitions provide the context for the tail of gamma-correction RAM B region maps seen at this chunk start.
- Next chunk: `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G` is incomplete here; the matching `CM_BLNDGAM_RAMB_EXP_REGION_START_BASE_G_MASK` and subsequent `START_BASE_CNTL_R`, end controls, offsets, and RAM B region maps continue after line 24594.
- Whole-file context: include guards, generated provenance comments, and surrounding DCN 3.1.4 macro families are outside this chunk.
- External context: register addresses, reset values, valid enumerations, access policies, and programming sequences are not present in this `sh_mask` slice.


### chunk_5d9f599b2ceb_0011 lines 24595-27110

# Chunk Research: chunk_5d9f599b2ceb_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 24595-27110

## Scope

This chunk is a generated-style slice of the DCN 3.1.4 register shift/mask header. It exports C preprocessor constants for bit positions and bit masks in AMD display-controller hardware registers. There are no functions, structs, enums, storage objects, inline helpers, preprocessor conditionals, or executable statements in this range.

The range contains 2,114 visible `#define` lines across 2,516 source lines. It starts in the middle of the CM1 color-management blending-gamma RAM B start-base definitions and ends in the middle of the CM2 shaper RAM A region descriptor table.

## APIs And Data Defined

The API surface is the global generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: already-shifted mask for that field.

Major visible register groups:

- `CM1_CM_*`: tail of DPP1 color-management definitions, including blending gamma RAM B endpoint/offset/region descriptors, HDR multiplier, memory power control/status, dealpha, coefficient-format selectors, shaper LUT controls and RAM A/RAM B region descriptors, 3D LUT mode/index/data/read-write controls, 3D LUT output normalization/offsets, and CM test/debug index/data fields.
- `DC_PERFMON11_*`: DPP1 perfmon counter control, counter state, perfmon control, interrupt status/ack fields, and high/low counter readout fields.
- `DPP_TOP2_*`: DPP2 top-level clock enable/gating, soft reset, CRC value/control, and host-read control fields.
- `CNVC_CFG2_*` and `CNVC_CUR2_*`: DPP2 converter configuration, pixel format, format control, floating-point bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrices, coefficient format, pre-degamma, pre-realpha, and cursor0 control/color/floating-point scale-bias fields.
- `DSCL2_*`: DPP2 scaler coefficient RAM access, scaler mode/tap/manual replicate/filter-init/filter-ratio fields, DSCL control/update/autocal, overscan, OTG blanking mirrors, recout/MPC size, line-buffer data/memory counters, DSCL memory power/status, and output-buffer control/memory-power fields.
- `CM2_CM_*`: DPP2 color-management definitions, including post-CSC and B-bank post-CSC matrix pairs, gamut-remap and B-bank gamut-remap matrix pairs, bias fields, gamma-correction LUT controls, gamma-correction RAM A/RAM B PWL endpoint/offset/region descriptors, blending-gamma LUT controls, blending-gamma RAM A/RAM B PWL endpoint/offset/region descriptors, HDR multiplier, CM memory power/status, dealpha, coefficient-format selectors, and the beginning of shaper LUT/RAM A definitions.

Common field layout patterns include 16-bit packed pairs at bits 0 and 16, 18-bit or 19-bit PWL base/offset values, 9-bit LUT offsets plus 3-bit segment counts in paired region descriptor registers, single-bit enable/status fields, 2-bit memory power states, 24-bit LUT data fields, full 32-bit data/debug fields, and high-half packed scale/slope values.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated register order:

1. Finish part of the already-open CM1 blending-gamma RAM B register sequence.
2. Complete the remaining CM1 shaper, 3D LUT, memory-power, and debug field definitions.
3. Define DPP1 performance-monitor fields.
4. Define DPP2 top, converter, cursor, and scaler fields.
5. Begin the DPP2 color-management block and proceed through post-CSC, gamut remap, gamma correction, blending gamma, memory power, and shaper fields.
6. Stop inside the CM2 shaper RAM A region table.

Actual sequencing, polling, double-buffering, and MMIO access are supplied by AMD display driver code that includes this generated header and pairs these field masks with register offset macros and register helper APIs.

## State And Data Effects

This slice has no direct state effects. It does not perform MMIO, allocate memory, mutate kernel or driver state, take locks, or emit code.

The constants indirectly control hardware state when consumers compose register writes or decode register reads. The represented hardware surfaces include DPP color pipeline state, shaper and gamma PWL RAM descriptors, 3D LUT programming and readback, color-space conversion matrices, converter formatting and cursor state, scaler ratios and filter setup, line-buffer and output-buffer power state, DPP clock/reset/CRC controls, performance-counter configuration, and CM memory-power controls.

## Dependencies

Visible and inferred dependencies:

- The matching DCN 3.1.4 offset header supplies register-address macros for these field shift/mask definitions.
- AMDGPU display code normally consumes these macros through generated register tables and helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and field-list initialization macros.
- Register instance mappings outside this header connect logical instances such as CM1, DC_PERFMON11, DPP_TOP2, CNVC_CFG2, CNVC_CUR2, DSCL2, and CM2 to the hardware blocks in this ASIC.
- The file depends on generated ASIC register metadata. It does not include semantic enum values, reset defaults, reserved-bit policies, write-one-to-clear rules, or legal programming sequences.
- Consumers must keep this shift/mask header synchronized with the corresponding offset header and any per-ASIC register tables. A version mismatch can compile while targeting the wrong bit fields.

## Risks And Invariants

- Boundary risk: line 24595 is only the mask for `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G__CM_BLNDGAM_RAMB_EXP_REGION_START_BASE_G`; the related comment and shift macro are before this chunk.
- Boundary risk: line 27110 ends after `CM2_CM_SHAPER_RAMA_REGION_4_5__CM_SHAPER_RAMA_EXP_REGION5_LUT_OFFSET_MASK`; the matching `EXP_REGION5_NUM_SEGMENTS_MASK` and later shaper RAM A/RAM B region descriptors continue after this chunk.
- Macro correctness depends on exact generated names. Repeated CM1/CM2, RAM A/RAM B, RGB channel, normal/B-bank, and region-pair patterns make copy-like naming or mask mistakes difficult to detect by compilation alone.
- Packed pair registers require consumers to mask and shift each field exactly. Examples include matrix coefficient pairs, black color channels, scale pairs, 3D LUT data pairs, blanking ranges, recout size, and region descriptors.
- Region descriptor registers are not densely packed: LUT offsets occupy low and high 9-bit fields while segment counts sit at bits 12 and 28. Generic bit-packing assumptions can corrupt adjacent fields.
- Several control registers contain desired mode fields beside current/status fields, such as CM post-CSC, gamut remap, gamma correction, blending gamma, shaper, perfmon state, update pending, and memory power status. Consumers need read/write discipline from higher-level code.
- Memory power force/disable/state fields use narrow 1- or 2-bit masks across CM, shaper, HDR 3D LUT, DSCL line buffer, LUT, and output buffer memories. Unmasked writes can disturb neighboring power-control fields.
- LUT index/data/control registers expose host programming paths. Correct color programming depends on ordering, bank selection, write masks, and update/pending behavior not encoded in this chunk.
- Full-width masks such as `0xFFFFFFFFL`, high-half masks such as `0xFFFF0000L`, and signed-looking high-bit masks require callers to use unsigned-width register helpers consistently.
- This global macro namespace assumes compatible ASIC generated headers. Including a different ASIC family's shift/mask header in the same translation unit can create duplicate definitions or silently wrong layouts.

## Unresolved Cross-Chunk References

- The start of the `CM1_CM_BLNDGAM_RAMB_START_BASE_CNTL_G` register definition is before line 24595.
- Earlier CM1 color-management definitions, including the start of the blending-gamma RAM B sequence and preceding CM1 post-CSC/gamut/gamma controls, are outside this chunk.
- The CM2 shaper RAM A region table continues after line 27110, beginning with the missing mask for region 5 segment count and then later region pairs.
- Later file content, any remaining CM2 shaper RAM B/3D LUT/test-debug definitions, subsequent address blocks, and the final include-guard close are outside this range.
- Numeric meanings of mode/select/current fields, LUT programming order, double-buffer update timing, perfmon event IDs, scaler coefficient semantics, memory-power state meanings, and reset/default values are not encoded here and must be resolved from consumer code or hardware documentation.


### chunk_c2460ceec3cc_0012 lines 27111-29615

# Chunk Research: chunk_c2460ceec3cc_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 27111-29615

## Scope

This chunk is a middle slice of the generated DCN 3.1.4 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here. The visible API is a collection of `#define` constants that give bit shifts and masks for display hardware register fields.

The range starts inside the `CM2_CM_SHAPER_RAMA_REGION_4_5` macro group, continues through the end of the CM2 color-management shaper and 3D LUT groups, covers DC perf monitor 12, then switches to DPP3 register blocks: DPP top, CNVC config/cursor, DSCL scaler/output buffer, and a large part of CM3 color management. It ends mid-group in `CM3_CM_SHAPER_RAMB_REGION_30_31`, before the mask macros for that register appear.

## APIs And Data Defined

- The public API surface is roughly 2,117 visible `#define` lines named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are intended to be paired with matching register offset macros from the DCN 3.1.4 offset header. The offset header identifies which MMIO register to access; this header identifies which bits within the register carry each field.
- The largest visible families are `CM2_*`, `CM3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, `DC_PERFMON12_*`, `DPP_TOP3_*`, and `DSCL3_*`. The macro prefixes identify display pipeline instances or shared block instances, for example CM2 for DPP2 color-management fields and CM3/CNVC3/DSCL3 for DPP3 fields.
- The chunk includes repeated RAM region definitions for piecewise-linear LUT programming. Region-pair registers such as `*_REGION_6_7`, `*_REGION_8_9`, and so on define low-region `LUT_OFFSET` at shift `0x0`, low-region `NUM_SEGMENTS` at `0xc`, high-region `LUT_OFFSET` at `0x10`, and high-region `NUM_SEGMENTS` at `0x1c`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- CM2 definitions in this range cover shaper RAM A/B region controls, shaper memory power controls/status, 3D LUT mode/index/data/read-write control, output normalization/offsets, and CM test debug index/data.
- `DC_PERFMON12_*` definitions cover performance counter selection, counted value type, hardware stop and counter-off selection, per-counter state selection, perfmon run/interrupt controls, interrupt status/ack bits for counters 0-7, and 64-bit counter value high/low split fields.
- DPP3 top definitions cover DPP control flags, soft reset, CRC values/control, and host read control.
- CNVC3 definitions cover surface pixel format, format conversion controls, floating-point conversion bias/scale, color keyer controls and channel values, alpha LUTs, pre-dealpha, pre-degamma, pre-realpha, and pre-CSC matrix coefficients for normal and B coefficient sets.
- CNVC cursor definitions cover cursor enable/mode, 2x magnification, pitch, lines-per-chunk, address-translation modes, color slots, and cursor floating-point scale/bias.
- DSCL3 definitions cover scaler coefficient RAM access, scaling mode and tap control, manual replication, horizontal/vertical scale ratios and filter initial phases for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line buffer format and memory controls/status, DSCL memory power controls/status, output buffer control, and output buffer memory power control.
- CM3 color-management definitions cover bypass/update-pending state, post-CSC mode and matrices, gamut-remap mode and matrices, bias fields, gamcor and blend gamma LUT control, RAM A/B start/end/base/slope/offset/region fields, HDR multiplier coefficient, memory power control/status, dealpha, coefficient format, shaper control/offset/scale/LUT/write-mask fields, and most CM3 shaper RAM A/B region fields through the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The effective consuming flow is compile-time macro expansion followed by runtime MMIO access in other AMD display code:

1. A DCN 3.1.4 source file or register table includes this header and the matching offset/base header.
2. Register-access helper macros paste a register name and field name into these `__SHIFT` and `_MASK` constants.
3. Writers compute field values by shifting and masking before issuing MMIO writes; readers mask and shift MMIO register values back into field values.
4. Higher-level display logic uses those accesses to program color conversion, LUT loading, cursor conversion, scaler behavior, line-buffer/output-buffer power state, and perfmon counters.

Because this is generated hardware metadata, all behavioral impact is indirect. A wrong shift or mask can make otherwise correct consuming code program the wrong field, corrupt adjacent fields, miss a status bit, or fail to acknowledge an interrupt.

## State And Data Effects

- The chunk itself has no mutable C state and performs no I/O.
- Its constants describe mutable hardware state owned by display MMIO registers.
- Visible color-management state includes CM bypass/update-pending flags, post-CSC and gamut-remap modes, matrix coefficient fields, bias fields, degamma/gamma/blend-gamma modes, LUT indices/data, RAM region descriptors, shaper scales/offsets, and 3D LUT output controls.
- Visible scaler/CNVC/cursor state includes pixel format conversion, color keying, alpha/pre-CSC/pre-degamma/pre-realpha controls, cursor format/color/scale settings, scaler tap selection, filter ratios/init phases, overscan, viewport output sizing, black color, and line buffer/output buffer memory state.
- Visible power-management state includes CM2 and CM3 shaper/HDR 3D LUT memory controls plus DSCL3 line-buffer, DSCL, and output-buffer memory power force/disable/mode/state fields.
- Visible diagnostic state includes CM2 test debug access, DPP3 CRC control and CRC values, and DC perf monitor 12 counter state, run control, interrupt status/ack, and counter values.

## Dependencies

- This header depends on the generated register naming contract shared across AMD DCN headers. The macros are useful only when consumers use the exact same register and field tokens.
- The matching offset definitions for `dcn_3_1_4` are required to locate the MMIO registers; this chunk only defines bit positions and masks.
- Consumers are expected to be AMD DRM display code under `drivers/gpu/drm/amd/display`, especially DCN 3.1.4 resource/register-table code and block implementations for DPP top, CNVC, DSCL, CM, and perfmon.
- The macro values are normally consumed by register helper layers such as read/modify/write helpers, field-update macros, and generated register lists. Those consumers enforce the convention that `*_MASK` already contains the shifted field mask while `*__SHIFT` gives the right shift count.
- Hardware semantics depend on the DCN 3.1.4 ASIC register specification or generator input. The source database is not present in this chunk.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Shifts and masks must match the ASIC register map. A one-bit error can silently alter adjacent control bits or misread status.
- Macro names are part of the API. Token-pasting consumers break at compile time if register names, field names, or suffix conventions change.
- Repeated PWL region groups have a strict pair pattern. For each pair register, region N fields occupy low bits and region N+1 fields occupy high bits. Copying a field number, mask, or shift from the wrong pair would compile but program the wrong LUT region.
- The chunk boundaries are not semantically complete. Line 27111 is only the final mask from `CM2_CM_SHAPER_RAMA_REGION_4_5`, whose earlier shifts and masks are outside this chunk. Lines 29611-29615 start `CM3_CM_SHAPER_RAMB_REGION_30_31` but do not include its masks.
- Several fields use full-width or high-bit masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`; signedness and width assumptions must remain compatible with existing kernel macro usage.
- Status/ack fields in perfmon and memory-power registers are especially sensitive: using a write mask as an acknowledge bit or reading a stale current-mode field can change synchronization behavior in consumers.
- Generated formatting looks repetitive, but duplication is intentional across pipeline instances and RAM banks. Deduplication or manual consolidation would remove the macro names that downstream code expects.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to see the complete `CM2_CM_SHAPER_RAMA_REGION_4_5` definition that this range begins within.
- The following chunk is needed for the rest of `CM3_CM_SHAPER_RAMB_REGION_30_31`, subsequent `CM3_CM_SHAPER_RAMB_REGION_32_33`, CM3 memory power/3D LUT fields, and later blocks in the same header.
- Offset/base-index definitions are outside this file chunk, so absolute MMIO addresses and register instance placement cannot be verified here.
- The actual read/write/update code paths that consume these masks are outside the chunk; this report infers usage from generated AMD DCN register-header conventions.
- The hardware generator input or ASIC documentation that explains reserved bits, legal enum values, and field side effects is not visible in this source range.


### chunk_e04cf0352dcd_0013 lines 29616-32158

# Chunk Research: chunk_e04cf0352dcd_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 29616-32158

## Scope

This chunk is a generated DCN 3.1.4 ASIC register field mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for display-engine MMIO register fields. There are no functions, structs, function calls, branches, loops, locks, or direct register accesses in this line range.

The range starts in the middle of the `CM3_CM_SHAPER_RAMB_REGION_30_31` mask list, continues through the remaining visible CM3 color-management/shaper and 3D LUT fields, then covers DPP3 performance-monitor fields, OPP/FMT/DPG/OPPBUF/OPP pipe/pipe-CRC instances 0-3, OPP top and DSCRM instances 0-3, an OPP performance-monitor block, ODM/OPTC input instances 0-3, a full `OTG0` timing-generator field set, and the beginning of `OTG1` through part of `OTG1_OTG_TRIGA_CNTL`.

## Exported APIs and Macro Families

- The file-level API is the macro namespace itself. Each register field is represented by a shift constant and a mask constant named as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, with cases where the hardware field name already includes `MASK` producing names such as `CM3_CM_3DLUT_READ_WRITE_CONTROL__CM_3DLUT_WRITE_EN_MASK_MASK` and `OTG*_OTG_V_TOTAL_CONTROL__OTG_SET_V_TOTAL_MIN_MASK_MASK`.
- `CM3_*` macros at lines 29616-29695 expose the tail of color-management instance 3. Visible fields include shaper RAMB region 30/31 masks, complete shaper RAMB region 32/33 offsets and segment counts, shaper/HDR 3D LUT memory power force/disable/status fields, 3D LUT mode/size/current mode, 3D LUT index/data/30-bit data controls, RAM select/read/write controls, output normalization and RGB output offset/scale fields, and test-debug index/data fields.
- `DC_PERFMON13_*` macros at lines 29698-29835 describe the DPP3 display performance monitor. The fields cover per-counter event/value selection, increment mode, hardware control and run-enable modes, count-off controls, restart and interrupt enable, active state, counter-control selectors, counted-value type, hardware stop selectors, counter-state selectors for counters 0-7, global perfmon state/report count/count-off interrupt controls, clock/run-enable start/stop selection, per-counter interrupt status/ack bits, and high/low counter-value readback.
- `FMT0_*` through `FMT3_*` macros define formatter instances 0-3. Each instance exposes clamp lower/upper values for R/G/B, dynamic expansion enable/mode, formatter control fields for stereo override, spatial dither frame counter behavior, pixel encoding, subsampling mode/order, CbCr bit-reduction bypass, double-buffer pending status, bit-depth/truncation/spatial and temporal dither controls, dither random seeds and RGB/YCbCr offsets, clamp enable/color format, side-by-side stereo active width, 4:2:0 map-memory power state, and 4:2:2 left-edge extra pixel count.
- `DPG0_*` through `DPG3_*` macros describe display pattern generator instances 0-3. Visible fields include enable, mode, dynamic range, bit depth, vertical/horizontal resolution selectors, field polarity, ramp offsets/increments, active dimensions, two-color R/G/B or Cr/Y/Cb values, X offset and segment width, and double-buffer pending status.
- `OPPBUF0_*` through `OPPBUF3_*` macros cover output-pixel-processor buffer controls: active width, display segmentation, overlap pixel count, pixel repetition, double-buffer pending, 3D vactive spacing, dummy RGB data, and padded-pixel count.
- `OPP_PIPE0_*` through `OPP_PIPE3_*` macros provide OPP pipe clock and bypass controls: clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC3_*` macros define OPP pipe CRC controls and readback registers. They include CRC enable/continuous enable, stereo and interlace modes, pixel/source selection, one-shot pending status, CRC mask, and result readback fields for A/R/G/B/C components.
- `OPP_TOP_CLK_CONTROL` and `OPP_ABM_CONTROL` at lines 30796-30816 expose top-level OPP clock-gating disables/status/test clock fields and ABM pipe source select.
- `DSCRM0_*` through `DSCRM3_*` at lines 30817-30864 define DSC forward configuration for four instances: forward enable, OPP pipe source select, double-buffer update pending, and forward enable status.
- `DC_PERFMON14_*` at lines 30865-31002 defines the OPP-side performance monitor with the same general counter-control, state, interrupt, clock/run-enable, and value-readback shape as `DC_PERFMON13_*`.
- `ODM0_*` through `ODM3_*` at lines 31003-31246 describe OPTC input/ODM instances. Each instance exposes input soft reset, underflow interrupt enable/type/status/clear/current status, double-buffer pending, number of input/output segments, segment source selects, data format and DSC mode, DSC bytes per pixel, segment and DSC slice widths, input clock gate/enable/status bits, memory select/status, and spare register fields.
- `OTG0_*` at lines 31247-32047 is a full timing-generator instance field set. It includes H/V totals, blanking and sync timing, sync polarity and divide controls, dynamic refresh rate min/max/mid V-total controls, V-total and nominal-vsync interrupts, trigger A/B routing and manual trigger, force-count-now controls, flow control, stereo and interlace controls/status, pixel readback, current status/position/frame counters, count control/reset, vertical sync control, snapshot controls, interrupt controls, update locks and double-buffer controls, master enable, vertical interrupt positions and controls, CRC controls/windows/data/masks, static-screen control, 3D structure control, global swap-lock/status/control/update-lock fields, clock/startup/update/ready parameters, global update controls, manual trigger/flow controls, DRR timing status/ranges/windows, constant DTO phase/modulo, request control, DSC start position, pipe update status, and spare register state.
- `OTG1_*` begins at line 32050. This chunk includes early OTG1 horizontal/vertical timing, sync controls, V-total dynamic controls and interrupts, nominal-vsync status, vertical blank/sync controls, and the first part of `OTG1_OTG_TRIGA_CNTL`. The range ends after `OTG_TRIGA_FREQUENCY_SELECT_MASK`, before the visible register's delay and clear mask definitions.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by the field names and repeated register families:

- Register writers elsewhere combine the matching offset register with these masks and shifts to compose MMIO values, read field values, update selected bits, poll status fields, and acknowledge interrupt/status events.
- Formatter, DPG, OPPBUF, DSCRM, ODM, and OTG fields include several double-buffer pending/update bits. That implies staged programming in which software writes configuration, triggers or waits for hardware update boundaries, then polls pending/status fields before assuming the new state is active.
- CRC blocks follow a configure-arm-read flow: choose source, pixel/stereo/interlace mode, enable one-shot or continuous collection, optionally apply masks/windows, then read result registers.
- Perfmon blocks follow a configure-run-service-read flow: select events/counter modes, enable clocks/run conditions, handle per-counter or count-off interrupts/status/ack bits, and read high/low count values.
- ODM/OPTC input fields imply routing and format setup before enabling a path: segment counts and sources, data/DSC mode, bytes per pixel, width, clock, memory selection, underflow handling, and double-buffer status.
- OTG fields imply the normal timing-generator setup sequence: program scan timing, syncs, DRR parameters, triggers, flow/stereo/interlace behavior, update locks, interrupt positions, CRC windows, and global sync/lock behavior around master enable and update boundaries.

## State Represented

The macros describe hardware register bit layout, not software-owned state. Visible hardware state categories include:

- CM3 color-management state for shaper LUT segmentation, memory power, 3D LUT indexing/data format/RAM selection, 3D LUT output normalization/offset/scale, and test debug access.
- DPP3 and OPP perfmon state for selected events, per-counter configuration, active/counting state, interrupt status/ack, run gating, clock enable, and 32-bit value readback split into high/low registers.
- OPP formatter state for clamp ranges, dynamic expansion, pixel encoding/subsampling, bit-depth truncation, spatial and temporal dithering, random seed/offset values, stereo active width, 4:2:0 memory power, and 4:2:2 edge handling.
- Test-pattern/output-buffer/output-pipe state for generated colors and dimensions, ramp parameters, segmentation and overlap, 3D dummy/padding parameters, pipe clock status, digital bypass, and CRC capture/readback.
- DSC forwarding state for four DSCRM instances, including source selection, enable status, and double-buffer pending status.
- ODM input state for four instances, including source routing, segment topology, DSC format parameters, width, clocks, memory select/status, underflow interrupt/status/clear fields, soft reset, and spare state.
- OTG0 timing-generator state for complete scan timing, current scan position and counters, sync and trigger status, flow-control status, stereo/interlace status, update-lock and double-buffer behavior, global synchronization and swap-lock status, DRR state, CRC capture data, static-screen detection, vertical interrupts, DSC start position, and pending flip/DC/cursor update status.
- OTG1 state is only partially represented in this chunk and is limited to early timing, V-total/nominal-vsync interrupt state, and partial trigger-A configuration/status.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and the generated AMD ASIC register-header naming convention. It must be paired with companion DCN 3.1.4 register address/base-index headers, especially the matching offset definitions for `CM3`, `DC_PERFMON13`, `FMT*`, `DPG*`, `OPPBUF*`, `OPP_PIPE*`, `OPP_PIPE_CRC*`, `DSCRM*`, `DC_PERFMON14`, `ODM*`, and `OTG*`.

The expected consumers are AMDGPU Display Core register access helpers and block-specific DC code that pass register offsets plus these masks and shifts into read/modify/write helpers. This chunk does not define enum values for multi-bit fields, valid value ranges, units, reset defaults, write-one-to-clear behavior, required ordering, or power/clock prerequisites.

## Risks

- The line range starts mid-register: `CM3_CM_SHAPER_RAMB_REGION_30_31` has only mask macros visible here, with its comment and shift definitions outside the chunk. A report or generator using only this chunk cannot fully describe that register.
- The line range ends mid-register: `OTG1_OTG_TRIGA_CNTL` includes shifts through `OTG_TRIGA_CLEAR` and masks only through `OTG_TRIGA_FREQUENCY_SELECT`. The delay and clear masks are expected in following lines and are not visible here.
- These constants directly define MMIO bit placement. A wrong mask or shift can corrupt unrelated fields in the same register, causing display timing, routing, clocking, CRC, underflow, or perfmon failures that may be hard to trace.
- Several fields are status, interrupt, ack, clear, or mask bits adjacent to ordinary configuration bits. Callers must preserve unrelated bits and follow the hardware's clear/ack semantics, which are not documented in this header.
- Repeated instance families invite copy/paste or generated-table drift. FMT/DPG/OPPBUF/OPP pipe/CRC instances 0-3, DSCRM0-3, ODM0-3, and OTG0/OTG1 should be compared against hardware specs or adjacent generated chunks before assuming all instances are identical.
- Multi-bit selector fields expose width and position only. Legal values for event selectors, source selectors, data formats, DSC modes, timing divide modes, trigger sources, CRC modes, and DRR parameters must come from other headers, driver code, or hardware documentation.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on unsigned-style MMIO handling. Consumers should avoid signed integer assumptions when composing or testing values.

## Unresolved Cross-Chunk References

- Lines before 29616 contain the beginning of `CM3_CM_SHAPER_RAMB_REGION_30_31` and earlier CM3 shaper RAMB region definitions needed to understand the region sequence from 0 through 31.
- Later lines continue `OTG1_OTG_TRIGA_CNTL` after line 32158 and likely define the missing `OTG_TRIGA_DELAY_MASK` and `OTG_TRIGA_CLEAR_MASK`, then continue the rest of the OTG1 timing-generator block.
- Companion generated offset/base-index headers for DCN 3.1.4 are required to bind these field masks to actual MMIO addresses.
- Driver source outside this header is required to resolve enum meanings, valid timing and width ranges, latch/update sequencing, interrupt clear behavior, clock and power-domain prerequisites, and how these macros are grouped into register tables.
- Adjacent chunks are needed to compare whether OPP/FMT/DPG/CRC/ODM/OTG instance layouts remain consistent before and after instances 0-3 and the partial OTG1 block.


### chunk_ac83d1833d87_0014 lines 32159-34620

# Chunk Research: chunk_ac83d1833d87_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 32159-34620

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register field header slice. It contains preprocessor constants only: 2,143 `#define` entries in the requested line range, split into 1,071 `__SHIFT` definitions and 1,072 `_MASK` definitions. There are no functions, structs, enums, or executable statements in this range.

The chunk starts mid-register at the tail of `OTG1_OTG_TRIGA_CNTL`, covers the rest of the `OTG1` timing-generator field masks, covers complete `OTG2` and `OTG3` timing-generator sections, then enters shared OPTC misc and OPTC perfmon register fields. The final line is the first field of `DC_PERFMON15_PERFMON_CNTL2`, so that register continues in the next chunk.

## APIs And Exported Macro Surface

The public surface is the macro namespace consumed by DCN 3.1.4 display code after including the matching offset header:

- `OTG1_*`, `OTG2_*`, and `OTG3_*` field macros for timing-generator programming.
- Shared OPTC misc field macros under `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_CTRL3`, `ODM_MEM_PWR_STATUS`, and `OPTC_MISC_SPARE_REGISTER`.
- OPTC performance-monitor field macros beginning with `DC_PERFMON15_PERFCOUNTER_CNTL`, `DC_PERFMON15_PERFCOUNTER_CNTL2`, `DC_PERFMON15_PERFCOUNTER_STATE`, `DC_PERFMON15_PERFMON_CNTL`, and the start of `DC_PERFMON15_PERFMON_CNTL2`.

Each register field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask.

These macros are intended to be used by higher-level helper macros such as `FD_MASK`, `FD_SHIFT`, `SF`, or DCN register-list initializers. The direct include sites visible in this repository are `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, each paired with `dcn_3_1_4_offset.h`.

## Register Areas Covered

The `OTG1` part begins at line 32159 after prior-chunk definitions for `OTG1_OTG_TRIGA_CNTL`. It then covers timing trigger, force-count, flow control, stereo, master enable, interlace, readback, status counters, snapshots, interrupts, update locks, vertical interrupts, CRC windows/data, static-screen detection, 3D structure control, global swap lock, master update, clock control, dynamic refresh rate, DSC start position, pipe update status, and spare register fields.

`OTG2` starts at line 32853 with address block `dce_dc_optc_otg2_dispdec` and includes a complete per-instance timing-generator field set. This starts at basic horizontal/vertical timing registers (`OTG2_OTG_H_TOTAL`, blanking, sync, vertical total min/max/mid/control) and continues through the same trigger/status/interrupt/CRC/GSL/DRR/DSC/pipe-update/spare pattern used for `OTG1`.

`OTG3` starts at line 33656 with address block `dce_dc_optc_otg3_dispdec` and repeats the same complete per-instance field pattern through `OTG3_OTG_SPARE_REGISTER` at line 34454.

The shared OPTC misc block starts at line 34459. It defines source selection for global swap lock readiness and timing sync, OPTC clock gating/test clock controls, ODM memory power force/disable/status fields for memory slices 0-7, and a small misc spare register.

The OPTC DC perfmon block starts at line 34538. It defines counter control, counter-control extension, eight counter state selectors packed into one register, perfmon state/report/interrupt control, and begins `DC_PERFMON15_PERFMON_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time macro expansion:

1. DCN 3.1.4 implementation files include `dcn_3_1_4_offset.h` for register addresses and this header for bit layout.
2. Register-list and field-list macros in display code reference symbolic register/field names.
3. Preprocessor concatenation resolves those references to the `__SHIFT` and `_MASK` constants in this header.
4. Runtime register helpers use those constants to read, write, mask, shift, and update MMIO register fields.

For the OTG fields, downstream runtime behavior includes timing generator enable/disable, vblank/vline interrupt programming, CRC collection, update locking, dynamic refresh-rate updates, global swap lock synchronization, and display pipe update-status polling. Those behaviors are not implemented here; this chunk only supplies the bit encodings.

## State Represented

The macros describe hardware state rather than C state. Notable state groups include:

- Timing generator configuration: horizontal/vertical totals, blank intervals, sync locations, interlace/stereo controls, master enable, output mux, and count modes.
- Trigger and flow-control state: TRIGA/TRIGB source selection, polarity, input status, occurrence flags, manual trigger bits, force-count-now controls, and manual flow-control bits.
- Status/readback state: vblank/hblank/active/sync indicators, current frame/vf/hv counters, pixel-data readback, snapshot positions, pipe update pending flags, and global sync status.
- Interrupt state: vstartup, vupdate, vertical interrupt lines 0-2, CRC interrupt enables/status/clears, DRR timing events, and nominal-vsync events.
- CRC state: CRC source selection, continuous/field/window modes, window coordinates, data readbacks, and output signature masks.
- Global synchronization and update state: update locks, double-buffer controls, global swap lock controls/windows, master update lock/mode, and global control registers.
- Power and clock state: OTG clock gating status/control, OPTC clock-control fields, and ODM memory power force/disable/status bits.
- Performance-monitor state: event select, increment mode, run-enable mode, counter active/off/int bits, counter state selectors, report count, counter-off interrupt state, and run-enable start/stop selectors.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It is guarded by `_dcn_3_1_4_SH_MASK_HEADER`, declared near the top of the file outside this chunk.
- The numeric register offsets and base-index macros live in `dcn_3_1_4_offset.h`; these masks are only useful when paired with those offsets.
- The display code depends on stable macro names. Macro-generation helpers in `dcn314_resource.c` and DMUB code use preprocessor token concatenation, so renaming or omitting a field can break builds even if no direct textual reference to a fully expanded macro appears in `rg`.
- IRQ source mapping in `irq_service_dcn314.c` ties vertical interrupt sources such as `OTG1/2/3_VERTICAL_INTERRUPT0_CONTROL` to DAL IRQ sources; this chunk supplies field masks for programming/acknowledging those registers, while IV source IDs live elsewhere.

## Risks And Edge Cases

The largest risk is register-definition drift. These constants must match the DCN 3.1.4 hardware specification and the companion offset header exactly. A wrong mask or shift may compile cleanly but program the wrong hardware bits.

Chunk boundaries cut through logical registers. This chunk begins with only the final two masks for `OTG1_OTG_TRIGA_CNTL`; the corresponding earlier shift/mask fields are in the previous chunk. It also ends after only `DC_PERFMON15_PERFMON_CNTL2__PERFMON_CNTOFF_INT_TYPE__SHIFT`; the rest of that register's fields and masks are in the next chunk. Any merged report must avoid treating those boundary registers as incomplete in the original file.

Many fields are write-one-to-clear or status/control pairs by naming convention, including `*_CLEAR`, `*_ACK`, `*_INT_STATUS`, and `*_OCCURRED`. This header does not encode access semantics, so downstream code must know whether a mask is safe for read-modify-write or requires special write behavior.

The OTG1/OTG2/OTG3 sections are highly repetitive. Copy-generation errors can be hard to spot because a wrong instance prefix or stale field value may still look syntactically consistent.

Some macro names contain repeated words such as `PERFCOUNTER_OFF_MASK_MASK`; this appears to follow register-field naming convention rather than a C typo. Consumers must use the exact generated names.

## Unresolved Cross-Chunk References

The prior chunk contains the beginning of `OTG1_OTG_TRIGA_CNTL` and earlier `OTG1` timing fields such as horizontal/vertical total and sync definitions. This chunk only sees the end of that register and later `OTG1` fields.

The next chunk continues `DC_PERFMON15_PERFMON_CNTL2` with additional shifts and masks, then proceeds into subsequent DCN register blocks. This chunk cannot fully describe the complete `DC_PERFMON15` perfmon value/readback surface because `DC_PERFMON15_PERFMON_CVALUE_INT_MISC`, low/high value registers, and any following block definitions are outside the requested range.

The actual runtime consumers of every individual field are distributed through generated register-table macros and DCN helper code outside this header. This chunk identifies include-level dependencies, but a complete field-by-field usage map requires cross-referencing `dcn314_optc`, IRQ programming helpers, perfmon support, and common DCN register access macros across other chunks/files.


### chunk_5a92d16f4466_0015 lines 34621-36994

# Chunk Research: chunk_5a92d16f4466_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 34621-36994

## Scope

This chunk is a generated DCN 3.1.4 shift/mask header slice. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts mid-register at the remaining `DC_PERFMON15_PERFMON_CNTL2` fields, continues through the rest of the `DC_PERFMON15` visible counter-value registers, then covers DIO I2C, DIO miscellaneous control/status, HPD0-HPD4 hot-plug-detect blocks, `DC_PERFMON16`, and most of the DP AUX0-AUX3 bitfield definitions. The range ends mid-register inside `DP_AUX3_AUX_DPHY_TX_CONTROL`; several masks for that same register are immediately outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This range contains 2,374 `#define` lines: 1,091 visible `__SHIFT` macros, 1,088 visible `_MASK` macros, and a small number of alias or continuation definitions that do not fit those suffix counts.
- These constants describe bit positions and masks for 32-bit MMIO registers. They are normally paired with register offsets from `dcn_3_1_4_offset.h`.
- Address blocks visible in this slice are:
  - `dce_dc_dio_dout_i2c_dispdec`
  - `dce_dc_dio_dio_misc_dispdec`
  - `dce_dc_dio_hpd0_dispdec` through `dce_dc_dio_hpd4_dispdec`
  - `dce_dc_dio_dio_dcperfmon_dc_perfmon_dispdec`
  - `dce_dc_dio_dp_aux0_dispdec` through the start of `dce_dc_dio_dp_aux3_dispdec`

Major register families covered:

- `DC_PERFMON15` tail fields: `PERFMON_CNTL2`, counter-value interrupt/status/ack fields, counter low/high readback fields, and low/high value registers.
- DIO I2C engine fields: global I2C control, arbitration, interrupt control, software status, DDC1-DDC5 hardware status, speed/setup registers, four transaction descriptors, data FIFO/index fields, EDID detect control, and read-request interrupts.
- DIO miscellaneous fields: scratch registers, DP ALPM wake interrupts, DIO memory power status/control, DIO clock controls, power-management controls, digital soft reset bits, HDMI RX status timer controls, generic interrupt message/clear bits, and per-link A-F control bits.
- HPD0-HPD4 fields: interrupt status/control, HPD sense and delayed sense, RX interrupt status, polarity, mask, ack, enable, fast train control, and toggle filter timing.
- `DC_PERFMON16`: full perf-counter control, control2, state, perfmon control/control2, counter-value interrupt/status/ack fields, and value readback fields.
- DP AUX0-AUX2: complete visible AUX control, software control, arbitration, interrupt control, software status, link-service status, data ports, DPHY TX/RX controls and status, GTC sync controls/status/error reporting, and PHY wake controls.
- DP AUX3: AUX control through LS data, DPHY TX reference control, and the first part of DPHY TX control.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through compile-time register table construction and MMIO access helpers.

Typical consumer flow:

1. DCN314 source includes `dcn_3_1_4_offset.h` and `dcn_3_1_4_sh_mask.h`.
2. Register-list and field-list macros paste register and field tokens into names such as `DP_AUX0_AUX_CONTROL__AUX_RESET_MASK`.
3. Driver structures store the resulting offsets, masks, and shifts.
4. Runtime helpers such as `REG_UPDATE`, `REG_GET`, and component-specific AUX/I2C/IRQ helpers use those constants to read, write, or update MMIO register fields.

For this chunk, the main runtime paths affected by consumers are I2C/DDC transactions, AUX transactions, HPD IRQ handling, DIO clock/reset/power programming, link control, and performance counter setup/readback.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used to isolate fields in hardware registers.
- Consumer-visible state includes:
  - I2C controller state: transaction count, DDC select, software/hardware transfer completion, NACK/timeout/overflow status, and read-request interrupts.
  - HPD state: current sense, delayed sense, RX interrupt status, IRQ masks/acks, polarity, connection/disconnection filter timers, and fast-training status.
  - DIO state: scratch registers, clock gating/control, memory power gating, ALPM wake events, digital soft resets, generic interrupt clear/message fields, and per-link enable/status fields.
  - AUX state: AUX enable/reset, arbitration ownership between software and DMCU, software and link-service transaction status, AUX data indices, DPHY timing/status, GTC synchronization status/error reporting, and PHY wake timing.
  - Perfmon state: counter event selection, run/stop gating, interrupt enable/status/ack, counter-state selection, and counter readback.

Because these are bit masks and shifts, a single incorrect value can preserve compilation while causing later MMIO writes to modify the wrong bitfield.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`; for example it defines offsets such as `regDC_I2C_CONTROL`, `regHPD0_DC_HPD_INT_STATUS`, `regDC_PERFMON16_PERFCOUNTER_CNTL`, and `regDP_AUX0_AUX_CONTROL`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` include this header.
- I2C consumers use field-list macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.h` and operations in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_i2c_hw.c`.
- AUX consumers use macros in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_aux.h`, including token-pasted field definitions for `DP_AUX0_AUX_*` registers. DCN314 resource setup also uses `DP_AUX0_AUX_CONTROL__AUX_RESET_MASK` for AUX engine reset masks.
- HPD and IRQ consumers include generic IRQ code and DCN314 IRQ service tables, which depend on exact HPD field naming and mask values.
- The generated macro names are cross-ASIC patterns. Similar names appear in other DCN/DCE shift-mask headers, but DCN 3.1.4 remains its own hardware contract.

## Risks And Invariants

- The key invariant is generated hardware-register fidelity. Numeric masks and shifts must match the DCN 3.1.4 register specification exactly.
- Register and field names are part of the API. Token-pasting macros require exact spelling, instance numbers, double-underscore separators, and suffixes.
- The chunk starts mid-register. `DC_PERFMON15_PERFMON_CNTL2__PERFMON_CNTOFF_INT_TYPE__SHIFT` is defined before this range, while the remaining shifts and all masks for that register are in this chunk.
- The chunk ends mid-register. `DP_AUX3_AUX_DPHY_TX_CONTROL` has all five visible shifts and only `AUX_TX_PRECHARGE_LEN_MASK` inside this range; the remaining masks are on lines 36995-36998.
- AUX arbitration fields intentionally include alias-style definitions: `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ` share the same shift/mask, and the DMCU equivalents also share the same shift/mask. Duplicate-value checks must account for these aliases.
- Repeated DP AUX0-AUX3 blocks must remain instance-consistent. Copying an AUX0 macro into AUX1/AUX2/AUX3 or vice versa may compile but route operations to the wrong AUX engine.
- Repeated HPD0-HPD4 blocks must preserve instance-specific prefixes. Interrupt routing and hot-plug detection depend on matching the correct HPD instance.
- Some fields expose status and ack bits in the same register group. Consumers often use write-one-to-ack behavior for interrupt/status registers; wrong masks can lose or spuriously clear hardware events.
- `SPARE_*` fields are still part of the generated ABI. Removing them may break table generation or future consumers even if current runtime code does not use them.

## Unresolved Cross-Chunk References

- Lines before 34621 contain the start of `DC_PERFMON15_PERFMON_CNTL2`; this chunk cannot independently verify that full register's shift/mask pairing.
- Lines after 36994 contain the remaining `DP_AUX3_AUX_DPHY_TX_CONTROL` masks, `DP_AUX3_AUX_DPHY_RX_CONTROL*`, TX/RX status, GTC sync, PHY wake, later AUX blocks if present, and the rest of the file.
- Register offsets and base indexes are outside this file slice and must be resolved through `dcn_3_1_4_offset.h`.
- The actual runtime sequencing for I2C, AUX, HPD, DIO reset/power, and perfmon programming is outside this generated header.
- The hardware register generator or source database is not visible here, so the authoritative reason for field widths, reserved gaps, alias fields, and block repetition remains external.


### chunk_d3960dacbb3f_0016 lines 36995-39388

# Chunk Research: chunk_d3960dacbb3f_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`, lines 36995-39388.

## Scope

This chunk is part of a generated AMD DCN 3.1.4 ASIC register shift/mask header. It contains preprocessor `#define` constants only: register field `__SHIFT` values and corresponding bit `MASK` values. There are no functions, structs, enums, inline helpers, or executable control-flow constructs in this line range.

The chunk begins in the middle of the `DP_AUX3_AUX_DPHY_TX_CONTROL` register definition, continues through complete address blocks for AUX4, DIG0 VPG, DIG0 AFMT, DME0, DIG0, and DP0, and ends in the middle of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`.

## API Surface

The exposed API is the macro namespace consumed by AMDGPU Display Core register access code. Each macro name follows the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit MMIO register value.

Major register families covered:

- `DP_AUX3_*` tail fields: AUX DPHY RX timing/status, AUX GTC sync control/status/error fields, and PHY wake control.
- `DP_AUX4_*`: complete DisplayPort AUX channel 4 control surface, including AUX enable/reset, software transaction control/status/data, link service status/data, arbitration, interrupts, DPHY TX/RX timing and status, GTC sync controls/status, and PHY wake handshake fields.
- `VPG0_*`: DIG0 video packet generator generic packet data, frame/immediate update triggers and pending bits, generic status, memory power controls, ISRC data access, and MPEG infoframe fields.
- `AFMT0_*`: audio formatter fields for VBI/audio packet control, audio infoframes, IEC 60958 channel status, audio CRC, ramp/test audio controls, audio status/acks, source select, and memory power controls.
- `DME0_*`: metadata engine control and memory power controls, including requestor ID, enable, stream type, double-buffer pending/taken/clear, transmission-missed status, and low-power state.
- `DIG0_*`: digital front-end/back-end controls, output CRC, test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffering, TMDS pattern/control fields, audio formatter clock control, DIG version, and force-disable.
- `DP0_*`: DisplayPort link, stream, main stream attribute, DPHY, training, CRC, secondary data packet/audio, MST/MSE, MSO, DSC, metadata, ALPM, generic secondary packet slots 8-11, GSP enable double-buffer status, and AUX-less ALPM controls.
- `VPG1_*` head fields: VPG1 generic packet access/data and the beginning of frame update control fields.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow exists in register programming sequences outside this header:

- Consumers write field values by applying a `*_MASK` and shifting by `*_SHIFT`.
- Consumers poll status fields such as `*_DONE`, `*_PENDING`, `*_ACTIVE`, `*_RESET_DONE`, `*_LOCK_*`, `*_DB_TAKEN`, `*_INT`, or `*_STATUS`.
- Consumers acknowledge or clear state through fields ending in `*_ACK`, `*_CLR`, or `*_CLEAR`.
- Double-buffered update sequences are visible in `*_DB_PENDING`, `*_DB_TAKEN`, `*_DB_TAKEN_CLR`, VPG frame/immediate update pending fields, DP GSP send pending/active/deadline fields, and ALPM pending/immediate fields.

## State Model

The macros describe hardware state encoded in MMIO registers. Important state categories visible in this chunk include:

- AUX transaction state: software and link-service request/done bits, timeout state, RX overflow, HPD disconnect, invalid start/stop/sync conditions, reply byte counts, CP IRQ/update bits, and arbiter ownership.
- AUX physical/link timing state: DPHY transmit precharge/output-enable timing, receive windows, symbol period measurements, detection thresholds, and PHY wake go/pending/priority/ack fields.
- AUX GTC sync state: enable/configuration knobs, potential/definite error thresholds, lock acquisition/maintenance, lock lost/timeout/error status, retry limits, and ACK fields.
- VPG packet state: indexed generic packet bytes, generic packet frame/immediate update request and pending bits for slots 0-14, generic lock/conflict status, ISRC/MPEG payload bytes, and VPG memory power state.
- AFMT/audio state: audio layout/channel/stream selection, HDMI/DP audio packet controls, IEC 60958 channel status, audio CRC enable/result, FIFO overflow and enable-change status, audio test ramp configuration, and audio memory power state.
- DIG/HDMI/TMDS state: source selection, bypass, clock enables, FIFO reset/error, metadata and infoframe generation, HDMI ACR CTS/N values and readback, generic packet send controls, TMDS control-character patterns, DC balancer settings, and DIG disable/version state.
- DP link state: link enable/training/DPHY controls, stream timing and M/N values, VBID/MSA metadata, CRC/training status, secondary packet transmission, MST/MSE allocation, MSO, DSC, metadata transmission, ALPM, GSP scheduling, and AUX-less ALPM wake/FEC timing/interrupt state.

## Dependencies

This header depends on the generated ASIC register address headers and on AMDGPU display register helper macros used elsewhere. The chunk itself only provides field encodings; it does not provide register addresses, read/write helpers, or semantic validation.

Likely consumers include DCN link encoder, AUX, HDMI/DP stream encoder, audio formatter, packet generator, metadata, MST/MSE, ALPM, and diagnostics code that use these names through register tables and helper macros such as field set/get/read/write wrappers. Correct use requires pairing these masks with the matching DCN 3.1.4 register address definitions from the same generated register family.

## Risks

- Because this is generated hardware ABI data, changing any value can silently corrupt MMIO programming. A wrong shift/mask can affect unrelated bits in a hardware register.
- Several fields are status or acknowledgement bits, not ordinary configuration bits. Treating `*_ACK`, `*_CLR`, or interrupt clear fields as persistent configuration can lose events.
- Some fields alias the same bit under different semantic names, such as AUX arbiter request versus pending request fields. Consumers must respect the hardware-defined read/write semantics for each alias.
- The line range crosses register and address-block boundaries. Reviewing or regenerating only this chunk can miss adjacent fields required to complete the first and last registers.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, and full high-bit masks require unsigned 32-bit handling by consumers. Sign extension or incorrect intermediate types can produce bad field values on some build paths.
- Repeated register templates for packet slots, GSP slots, ACR rates, MSE SAT entries, and TMDS lanes are easy to mistype in hand-written users. Slot number consistency matters.
- Some comments indicate empty register headings, notably `AFMT0_AFMT_INTERRUPT_STATUS`, with no fields in this chunk. This may be intentional generation output, but consumers should not assume every comment has associated macros.

## Unresolved Cross-Chunk References

- Lines before 36995 contain the start of `DP_AUX3_AUX_DPHY_TX_CONTROL`; this chunk only includes its final mask definitions and not the corresponding field shifts or register comment.
- Lines before this chunk likely contain earlier `DP_AUX3_*` AUX control, SW status/data, LS status/data, and DPHY TX definitions needed for a complete AUX3 view.
- Lines after 39388 contain the remainder of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including the remaining frame-update masks and probably later VPG1 registers.
- Address definitions for all registers are outside this `*_sh_mask.h` chunk and must be researched in the matching DCN 3.1.4 register address header.
- Runtime semantics for write-one-to-clear, read-only status, double-buffer timing, and hardware sequencing are not encoded here; they must be resolved from display driver users or hardware documentation.


### chunk_ff5f85ea3049_0017 lines 39389-41795

# Chunk Research: chunk_ff5f85ea3049_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 39389-41795

## Scope

This chunk is a generated AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts inside the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` mask list, then covers the rest of DIG1 VPG generic packet fields, full DIG1 AFMT audio packet fields, DIG1 DME metadata fields, DIG1 DIG/HDMI/TMDS fields, and a large DP1 DisplayPort block. It then begins the corresponding DIG2 VPG, AFMT, DME, DIG, and HDMI definitions. The chunk ends inside `DIG2_HDMI_GENERIC_PACKET_CONTROL0`, after the first few generic packet mask definitions.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,169 macros across 148 visible register names. The visible address blocks are:

- `dce_dc_dio_dig1_vpg_vpg_dispdec`, continued from the previous chunk.
- `dce_dc_dio_dig1_afmt_afmt_dispdec`.
- `dce_dc_dio_dig1_dme_dme_dispdec`.
- `dce_dc_dio_dig1_dispdec`.
- `dce_dc_dio_dp1_dispdec`.
- `dce_dc_dio_dig2_vpg_vpg_dispdec`.
- `dce_dc_dio_dig2_afmt_afmt_dispdec`.
- `dce_dc_dio_dig2_dme_dme_dispdec`.
- `dce_dc_dio_dig2_dispdec`, continued into the next chunk.

The DIG1 VPG block exposes generic packet data, frame-update and immediate-update request/pending bits for generic slots 0-14, lock/conflict status, memory power state, ISRC1/2 indexed data, and MPEG infoframe bytes/update fields. The start of the `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` register is outside this chunk; this chunk has the latter mask entries plus the complete immediate-update register.

The AFMT1 and AFMT2 blocks define HDMI/DP audio formatting fields: VBI packet audio limits, audio layout/channel enable and DP stream ID, HDMI audio infoframe payload bytes, IEC 60958 channel-status fields, audio CRC control/result, ramp test controls, AFMT status/acknowledge bits, audio sample send/test controls, infoframe source/update, audio source selection, and AFMT memory power control. `AFMT*_AFMT_INTERRUPT_STATUS` appears only as a register comment with no visible field macros.

The DME1 and DME2 blocks define metadata engine control and memory power fields. Control fields include HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, and transmission-missed status/clear. Memory fields include DME memory power force/disable/state and default low-power state.

The DIG1 block defines frontend and backend display encoder fields, output CRC controls/results, test/random patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI double-buffer controls, TMDS control-character and DC-balancer fields, TMDS control generator fields, version, and force-disable. The DIG2 block begins the same pattern through HDMI generic packet control 0.

The DP1 block is the largest complete group in this chunk. It defines DisplayPort link status/configuration, pixel format, MSA/VBID fields, video stream enable/status, steering FIFO status/interrupts, video M/N timing, link framing, DPHY controls, 8b/10b, PRBS, scrambler, CRC, MST CRC, fast training, secondary-data-packet controls, audio M/N, MSE/MST slot allocation and status, MSO secondary stream controls, DSC mode, generic SDP controls for GSP0-GSP11, double-buffer status, metadata transmission, ALPM and AUX-less ALPM controls.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is implied through generated constants used by C code that includes this header together with the matching offset header.

The typical consuming flow is:

1. Select the register offset macro from `dcn_3_1_4_offset.h`.
2. Use a matching `__SHIFT` and `_MASK` macro from this header to pack, clear, or extract a field.
3. Read, write, or read-modify-write the 32-bit MMIO register through AMD display register helper macros.
4. For repeated DIG/VPG/AFMT/DME instances, use the same programming sequence with the correct instance-numbered macro namespace, such as `DIG1_*` versus `DIG2_*`.

The register groups imply hardware sequencing even though this file does not implement it. Examples include setting generic packet payload bytes before asserting frame/immediate update bits, polling pending/taken bits for double-buffered updates, acknowledging FIFO or training status bits after reading status, and programming DP link/secondary-packet state in link-training or stream-enable flows.

## State And Side Effects

The macros themselves create no runtime state and perform no reads or writes. They are compile-time constants for 32-bit hardware register bit positions and masks.

When consumed by driver code, the fields represent hardware state in these areas:

- Generic packet and infoframe state for VPG/HDMI/DP, including payload bytes, line numbers, send/continuous modes, update locks, pending status, and missed-deadline status.
- Audio formatter state, including AFMT channel layout, IEC 60958 channel status, audio infoframe contents, CRC generation, ramp-test generation, FIFO overflow status, and memory power state.
- Display encoder state, including DIG frontend source selection, backend enable, TMDS encoding and control-character generation, FIFO calibration/error state, output CRC, test patterns, and HDMI deep-color/scrambling/error state.
- DP link state, including video stream enable/status, link framing, DPHY FEC/scrambler/training/CRC controls, MST/MSE allocation, secondary-data-packet enable and timing, DSC mode, metadata transmission, ALPM sleep/wakeup, and AUX-less ALPM timing.
- Double-buffered hardware update state in `*_DB_*`, `*_PENDING`, `*_TAKEN`, `*_TAKEN_CLR`, and `*_EN_DB_*` fields.

Many fields are packed into shared 32-bit registers. Consumers must preserve unrelated bits when only changing one field unless the hardware sequence requires a full register write. Several status and acknowledge-style fields likely have read-only or write-one-to-clear behavior, but access semantics are not encoded in this header.

## Dependencies

This header depends on the matching DCN 3.1.4 offset/address header for actual MMIO register addresses. The macros here supply only field positions and masks.

Runtime consumers are AMDGPU DC display code and generated register-table helpers that combine offsets, masks, and shifts through `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_SET_FIELD`, or similar access macros. The address-block comments place these constants in DIO/DIG/VPG/AFMT/DME/DP display-output programming paths, especially HDMI audio/infoframes, DP link training, secondary packet programming, MST/MSO slot allocation, ALPM, and metadata packet transmission.

The chunk also depends semantically on the hardware register database that generated it. Legal enumerated values, reset values, read/write permissions, polling requirements, and timing rules are outside this file.

## Risks And Invariants

- Boundary incompleteness: the chunk starts after the first `VPG1_VPG_GSP_FRAME_UPDATE_CTRL` shift and mask definitions and ends before the remaining `DIG2_HDMI_GENERIC_PACKET_CONTROL0` masks.
- Shift/mask pairs must stay aligned by exact register and field name. Mixing `DIG1_*` with `DIG2_*`, `VPG1_*` with `VPG2_*`, or `AFMT1_*` with `AFMT2_*` would compile only if a caller also changes names consistently, but would target a different hardware instance.
- Repeated patterns are intentional. VPG1/VPG2, AFMT1/AFMT2, DME1/DME2, and DIG1/DIG2 blocks mirror each other; DP1 has its own larger DP-specific surface. Mechanical edits should preserve instance numbering and repeated bit layouts unless checked against the register database.
- Generated-header errors are high impact. A wrong mask or shift can silently corrupt hardware programming for audio packets, HDMI infoframes, DP link training, MST slot allocation, ALPM, metadata packets, or encoder enable/disable flows.
- Status, pending, taken, clear, ack, missed, and error fields encode hardware handshakes. The header does not state which fields are read-only, write-one-to-clear, self-clearing, or require polling.
- Wide masks such as `0xFFFF0000L`, `0xFF000000L`, `0xFFF00000L`, and `0x80000000L` assume 32-bit register semantics. Consumers should avoid signedness or widening surprises when composing values.
- Some names preserve generator spelling, for example `CONFLICT_OCCURED`. These spellings are API identifiers and should not be normalized without updating all consumers.
- The empty `AFMT*_AFMT_INTERRUPT_STATUS` comments may be intentional placeholders for registers with no fields in this generated database; absence of macros should not be treated as a parse failure without checking adjacent ASIC headers.

## Unresolved Cross-Chunk References

- The previous chunk is required for the beginning of `VPG1_VPG_GSP_FRAME_UPDATE_CTRL`, including early shift definitions and the first frame-update masks.
- The next chunk is required for the rest of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` and later DIG2 HDMI/DIG/TMDS/DP definitions.
- The companion `dcn_3_1_4_offset.h` header is required to map these fields to actual register offsets and base indexes.
- Driver call sites are required to determine which fields are actively programmed, which are diagnostic-only, and what ordering, delays, or polling loops are required.
- Hardware documentation or the generator source database is required for legal enum values, access permissions, reset values, reserved-bit handling, and write-one-to-clear semantics.


### chunk_5bae435cc422_0018 lines 41796-44209

# Chunk Research: chunk_5bae435cc422_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`  
Line range: 41796-44209

## Scope

This chunk is a header-only slice of generated AMD DCN 3.1.4 ASIC register field definitions. It exports preprocessor constants for bit shifts and bit masks, with no C functions, structs, runtime branches, or storage definitions. Consumers are expected to combine these `__SHIFT` and `_MASK` constants with register addresses and read/modify/write helpers defined elsewhere in the AMDGPU Display Core stack.

The slice starts in the middle of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` mask definitions and ends in the middle of `DP3_DP_DPHY_8B10B_CNTL`. The visible content contains 2,168 `#define` entries grouped by register comment headers.

## API Surface

The public surface is the macro namespace for several display pipeline instances:

- `DIG2_*`: tail of DIG2 HDMI generic packet control, HDMI general-control/deep-color/ACR, AFMT, DIG back-end, TMDS, version, and force-disable field masks.
- `DP2_*`: nearly complete DP2 DisplayPort link, video timing, DPHY, secondary packet, multi-stream, MSO, DSC, metadata, ALPM, GSP, and AUX-less ALPM field masks.
- `VPG3_*`: VPG3 generic packet data access, generic packet frame/immediate update state, status, memory power, ISRC data, and MPEG infoframe fields.
- `AFMT3_*`: AFMT3 VBI/audio packet, audio infoframe, IEC 60958 channel status, audio CRC, ramp/test, status, interrupt placeholder, source select, and memory power fields.
- `DME3_*`: DME3 metadata engine control and memory power fields.
- `DIG3_*`: DIG3 front-end, CRC/test/fifo, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packets, AFMT, DIG back-end, TMDS, version, and force-disable fields.
- `DP3_*`: beginning of DP3 DisplayPort link, pixel format, MSA, stream control, steer FIFO, DPHY, video timing, framing, VBID, interrupt, symbol, and 8b/10b control fields.

Macro naming follows the local generated convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field start bit.
- `<REGISTER>__<FIELD>_MASK` gives the full bit mask as a 32-bit literal with `L` suffix.
- Register group comments such as `//DP2_DP_SEC_CNTL2` delimit field sets but do not define symbols.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative:

1. A partial DIG2 HDMI generic packet control group continues from the previous chunk.
2. DIG2 HDMI, AFMT, back-end, and TMDS field definitions finish the DIG2 display encoder-related section.
3. The `dce_dc_dio_dp2_dispdec` address block introduces DP2 definitions, covering link setup, stream enable/disable, PHY training/test/CRC, secondary data packet handling, MST/MSO controls, metadata, GSP, and ALPM.
4. VPG3, AFMT3, and DME3 address blocks define packet generation, audio formatting, and metadata engine fields for the DIG3 path.
5. The `dce_dc_dio_dig3_dispdec` block defines DIG3 core, HDMI, AFMT, and TMDS fields, mirroring much of the earlier DIG2 naming pattern with instance number 3.
6. The `dce_dc_dio_dp3_dispdec` block begins DP3 definitions and continues into the next chunk.

Runtime behavior is created by downstream code that includes this header and writes hardware registers using the masks. Important visible state-machine/control bits include stream enable/status, link training complete/status, generic packet send/pending/active/deadline fields, double-buffer pending fields, FIFO overflow flags/acks, CRC enable/result-valid, metadata DB pending/taken/missed, ALPM wake/sleep state, FEC active/ready state, and interrupt mask/status/clear bits.

## State Encoded By The Macros

This chunk maps hardware register state into named bitfields. Significant state categories are:

- HDMI generic packet state: DIG2 and DIG3 expose `HDMI_GENERIC0` through `HDMI_GENERIC14` send, continuous-send, line-reference, immediate-send, pending, line-number, enable double-buffer pending, and update-lock-disable fields.
- HDMI control and timing state: DIG3 includes HDMI enable/status, deep-color and pixel packing controls, clock channel rate, ACR source/auto-send/layout, VBI null/send behavior, infoframe update, GC AVMUTE, ACR N/CTS status, and DB control fields.
- DP2 link/video/PHY state: DP2 exposes link training complete/status, pixel encoding/depth, lane count, stream enable/status/disabling, TU size and overflow, MSA timing/colorimetry/VBID, link framing, DPHY FEC/scrambler/bypass/training pattern/symbol/8b10b/PRBS/scrambler/CRC/fast-training controls, and test pattern controls.
- DP2 packet and stream metadata state: `DP2_DP_SEC_*`, `DP2_DP_GSP*`, `DP2_DP_MSE_*`, `DP2_DP_MSO_*`, `DP2_DP_SEC_METADATA_TRANSMISSION`, and `DP2_DP_DB_CNTL` fields describe secondary packet, generic stream packet, MST allocation timing, MSO segmenting, metadata, and double-buffer behavior.
- DP2 power management state: `DP2_DP_ALPM_CNTL` and `DP2_DP_AUXLESS_ALPM_CNTL*` expose sleep/wake sequencing, PHY standby/sleep, FEC transition pending bits, hardware ALPM mode status, wake interrupt state, frame/line numbers, and sleep pattern selection.
- VPG3 packet RAM/update state: indexed packet data bytes, generic packet frame/immediate update and pending bits for packet slots 0-14, conflict/lock status, memory power state, ISRC bytes, and MPEG infoframe bytes.
- AFMT3 audio state: audio layout/channel enable/stream ID, audio infoframe bytes, IEC 60958 channel-status fields, CRC controls/results, ramp generator controls, FIFO overflow and enable-change acknowledgements, source select, and memory power.
- DME3 metadata state: metadata engine enable, stream type, HUBP requestor ID, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory low-power fields.
- DIG3 encoder state: source selection, stereosync, bypass/split-link/input-pixel selection, Dolby Vision, CRC/test/random/fifo, back-end enable/reset, TMDS character/control generation, and force-disable/version state.
- DP3 beginning state: same class of DP link/video/PHY fields as the beginning of DP2, but only through the first masks of `DP3_DP_DPHY_8B10B_CNTL` in this chunk.

## Dependencies And Integration

The chunk depends on the rest of `dcn_3_1_4_sh_mask.h` for surrounding include guards, adjacent register groups, and full macro continuity. It also depends on companion ASIC register headers for register addresses and register index definitions; this file only provides masks and shifts.

Downstream dependencies are likely AMD Display Core register access layers that use generated macros in patterns such as field extraction, field insertion, and read/modify/write. Because these are preprocessor definitions, no linker-visible ABI is produced. The integration contract is textual and compile-time: macro names and values must match the hardware register specification exactly.

The `DIG2`, `DP2`, `VPG3`, `AFMT3`, `DME3`, `DIG3`, and `DP3` prefixes imply repeated hardware instances. Code that abstracts per-DIG or per-DP behavior likely relies on consistent field names across numbered instances, so instance-number drift or missing fields can break macro table generation or per-instance register programming.

## Risks

- Boundary truncation risk: the line range begins after the `DIG2_HDMI_GENERIC_PACKET_CONTROL0` `__SHIFT` entries and after its first packet-slot masks, so this chunk alone cannot validate that group.
- Boundary truncation risk: the line range ends after `DP3_DP_DPHY_8B10B_CNTL__DPHY_8B10B_RESET_MASK`; the remaining DP3 8b/10b masks and subsequent DP3 blocks must be checked in the next chunk.
- Generated-value risk: a single wrong hex mask or shift silently changes hardware programming. The repetitive pattern makes human review error-prone, especially for packet slots, pending/status bits, and high-bit masks such as `0x80000000L`.
- Semantic risk: several fields are status/ack/clear/pending bits, not ordinary configuration bits. Misusing masks without observing hardware write-one-to-clear or double-buffer timing semantics can cause missed interrupts, stale pending bits, or dropped metadata/packet updates.
- Instance-copy risk: DIG2 and DIG3, and DP2 and DP3, share many patterns but are not fully identical within this chunk. Automated consumers should not assume every instance has the same complete visible field set from this slice alone.
- Literal-type risk: masks use `L` suffix and include high bits. Consumers should use unsigned-width-safe operations when shifting, masking, or complementing these values.
- Documentation gap: register comments identify blocks but the header does not encode read/write permissions, reset values, side effects, or timing requirements. Those must come from hardware specs or higher-level driver code.

## Unresolved Cross-Chunk References

- The start of `DIG2_HDMI_GENERIC_PACKET_CONTROL0` is in a previous chunk; this report only sees packet-slot 3-7 masks at the beginning of the range.
- Earlier DIG2 blocks and address block headers are not visible here, so the full DIG2 context and whether preceding HDMI/AFMT definitions are complete must be resolved during merge.
- The DP3 block is incomplete in this range. It starts at line 44058 and continues beyond line 44209, so later DP3 DPHY and secondary-packet definitions must be reconciled with the next chunk.
- Include guards, file-level provenance, generated-source comments, and any macro helper definitions are outside this chunk.
- The register address definitions that pair with these mask/shift macros are in companion headers, not in this slice.


### chunk_5c2bfdca7c89_0019 lines 44210-46617

# Chunk Research: chunk_5c2bfdca7c89_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 44210-46617

## Scope and Role

This chunk is a generated AMD DCN 3.1.4 register field mask header slice. It contains preprocessor constants only: visible hardware fields are exported as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. There are no C functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The range starts inside the `DP3_DP_DPHY_8B10B_CNTL` register, after its shift definitions and first mask, then covers the rest of the DIG3 DisplayPort secondary-data/MSE/MSO/AUX-less ALPM surface, the DIG4 VPG/AFMT/DME/DIG/HDMI/TMDS surface, and the beginning of the DIG4 DisplayPort surface. It ends inside `DP4_DP_GSP8_CNTL`, before several remaining GSP8 mask definitions and before the later DP4 GSP9-GSP11 blocks.

## Visible APIs and Register Surfaces

The exported API is the macro namespace consumed by AMDGPU display register access code. Major visible families are:

- `DP3_DP_*` tail definitions for DisplayPort instance 3, including DPHY PRBS/scrambler/CRC/fast-training controls, secondary data packet controls, audio M/N readback, MSE rate and stream allocation tables, MSO controls, DSC enable, DB/vupdate handshakes, VBID overrides, metadata transmission, ALPM, AUX-less ALPM, and GSP8-GSP11 packet scheduling.
- `VPG4_VPG_*` generic packet and video packet generator fields for generic packet data access, frame/immediate GSP update controls for generic packets 0-11, generic status, memory power state, ISRC packet access/data, and MPEG infoframes.
- `AFMT4_AFMT_*` audio formatter fields for VBI/audio packet controls, audio infoframes, IEC 60958 channel-status words, audio CRC control/results, ramp generator controls, formatter status, source selection, infoframe control, and AFMT memory power.
- `DME4_DME_*` display metadata engine fields for metadata source/requestor selection, enable, stream type, double-buffer pending/taken/clear/disable flags, transmission-missed status/clear, and DME memory power control.
- `DIG4_*` frontend/backend display encoder fields, output CRC, test/random/clock patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI GCP and DB controls, HDMI ACR values/status, AFMT enable, TMDS control-character and DC-balancer controls, version, and forced disable.
- `DP4_DP_*` beginning of DisplayPort instance 4, including link status/configuration, pixel format, colorimetry, video stream and timing, steer FIFO, DPHY controls/symbols/8b10b/PRBS/scrambler/CRC/fast training, secondary data/audio/MSE/MSO/DSC/DB/VBID/metadata/ALPM controls, and a partial `DP4_DP_GSP8_CNTL`.

These macros are not callable APIs, but they are source-level ABI for register-table code and `REG_GET`/`REG_UPDATE` style helpers. The naming convention binds register names, field names, shifts, and masks together.

## Control Flow

There is no local control flow in this chunk. The file contributes compile-time numeric constants used by external display driver code to compose, update, and decode memory-mapped register values.

Runtime sequencing is implicit in consumers outside this file. For example, external code may program DPHY link training before enabling a stream, configure VPG/AFMT/DME packet generation before DB updates, or poll pending/taken/status bits after writes. This chunk only defines bit positions and masks; it does not encode ordering, access modes, polling loops, write-one-to-clear behavior, or reset/default values.

## State and Data Model

The represented state is hardware register state, not RAM-backed program state. Each `__SHIFT` macro gives a field's least-significant bit position, and each `MASK` macro gives the occupied bit range in a 32-bit register value.

Important state groups visible in this range include:

- DP3/DP4 link and PHY state: training status, DPHY bypass/skew/scrambler, PRBS generation, CRC capture, MST CRC phase status, HBR2 pattern control, fast training request/status, link framing, MSA/VBID fields, and video timing.
- DP secondary packet state: stream/ASP/ATP/AIP/ACM/GSP/MPG enable bits, GSP line references and line numbers, send/pending/active/deadline-missed flags, GSP enable double-buffer disable/status, and metadata packet enable/line controls.
- DP audio and stream-allocation state: audio N/M values and readback, packet coding/version/channel count controls, MSE rate controls, SAT slot/count tables, SAT update handshakes, link timing, and MSO/DSC controls.
- Power and update handshakes: DP and HDMI double-buffer pending/taken/clear/lock/disable fields, VPG/AFMT/DME memory power force/disable/state fields, AFMT/DME metadata DB controls, and ALPM/AUX-less ALPM sleep/wakeup interrupt state.
- HDMI/TMDS state for DIG4: packet controls, generic packet enables, send triggers and pending/deadline flags, ACR packet generation and N/CTS values, guard-band/control-character fields, TMDS sync and DC-balance fields, and forced disable.
- VPG/AFMT/DME packetization state: indexed generic packet data bytes, frame/immediate update controls for many GSP packet slots, audio channel status/infoframe payload fields, MPEG/ISRC payload data, metadata requestor selection, and missed-transmission status.

The DP3 and DP4 blocks are structurally parallel for many register groups, but the chunk contains only the tail of DP3 and only a partial DP4 GSP8 block. DIG4 VPG, AFMT, DME, HDMI, and TMDS blocks are full instance-specific macro groups within this slice.

## Dependencies

The chunk has no direct C dependency beyond the C preprocessor. Practical dependencies are generated-header contracts:

- Companion DCN 3.1.4 address headers provide register offsets. This `_sh_mask` file only provides field bit layouts.
- AMDGPU display code depends on exact macro names and values when using generated register access tables, register-offset structs, and `REG_SET`, `REG_UPDATE`, `REG_GET`, or equivalent field helpers.
- Numeric values depend on the AMD ASIC register database for DCN 3.1.4. The chunk does not carry access permissions, reset values, enumerated field meanings, clock-domain rules, or legal programming sequences.
- Conceptual dependencies include DisplayPort main-link training, MST/MSE/MSO scheduling, DSC, DP secondary data packet rules, HDMI infoframe/generic packet handling, HDMI ACR/audio formatting, TMDS encoding controls, VPG packet buffers, DME metadata delivery, and display memory-power management.

## Risks and Invariants

- This is hardware ABI metadata. Any wrong bit shift or mask can silently program the wrong field or misread a status bit.
- `__SHIFT` and `MASK` pairs must remain consistent. A shift at bit `0x10` must have a mask whose least-significant set bit is bit 16 and whose width matches the hardware field.
- Macro names are part of the driver source contract. Renaming or removing a macro can break consumers even when the numeric value is unchanged.
- Mirrored DP3/DP4 register families should remain structurally aligned unless the ASIC database intentionally differs. MSE, MSO, SEC, DB, VBID, metadata, ALPM, and DPHY groups are especially repetitive.
- Status, pending, taken, active, deadline-missed, clear, and ACK fields are mixed with ordinary configuration bits. This header does not indicate read-only, write-one-to-clear, or latch semantics, so consumers must get those semantics elsewhere.
- Packet and metadata controls involve scheduling by line number, any-line flags, send triggers, and double-buffer controls. Incorrect field use can miss vertical/horizontal timing deadlines or transmit stale secondary data.
- DPHY, link-training, ALPM, DSC, and MSO fields are hardware-sensitive. Incorrect writes may destabilize link bring-up, stream timing, power-state transitions, or multi-stream allocation.
- Several names expose reserved-like or spare surfaces such as `DP*_DP_DPIA_SPARE` and generic data payload fields. Their presence as masks does not imply unrestricted software use.

## Unresolved Cross-Chunk References

- Lines before 44210 contain the comment, all shift definitions, and the `DPHY_8B10B_RESET_MASK` for `DP3_DP_DPHY_8B10B_CNTL`. This chunk only includes `DPHY_8B10B_EXT_DISP_MASK` and `DPHY_8B10B_CUR_DISP_MASK`.
- The start of the broader `dce_dc_dio_dp3_dispdec` address block and earlier DP3 link/video/DPHY field groups are outside this range.
- Lines after 46617 complete `DP4_DP_GSP8_CNTL` with the remaining masks for `SEND_ANY_LINE`, `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, and `LINE_NUM`, then continue into DP4 GSP9-GSP11 and later register groups.
- Register offsets, reset values, access types, legal values, and programming order are not present in this `_sh_mask` slice and must be resolved from companion generated headers, hardware documentation, and AMDGPU call sites.


### chunk_e676b816e28c_0020 lines 46618-49120

# Chunk Research: chunk_e676b816e28c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 46618-49120

## Scope

This chunk is a generated AMD DCN 3.1.4 register bitfield header slice. It contains only preprocessor constants: hardware register fields are exported as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macro pairs. There are no C functions, structs, enums, storage definitions, local include directives, or executable statements in this range.

The visible line range contains 2102 `#define` statements: 1050 shift constants and 1052 mask constants. The two extra masks are caused by chunk boundaries: the range starts in the tail of `DP4_DP_GSP8_CNTL` masks and ends in the middle of `DSCC0_DSCC_PPS_CONFIG15` masks.

The chunk covers these generated register groups:

- Tail of DP4 GSP secondary-packet control, including `DP4_DP_GSP8_CNTL` tail masks and complete `DP4_DP_GSP9_CNTL`, `DP4_DP_GSP10_CNTL`, `DP4_DP_GSP11_CNTL`, `DP4_DP_GSP_EN_DB_STATUS`, and `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`.
- `addressBlock: dce_dc_dcio_dcio_dispdec`, with DC generic clock selection, DCIO clock/reference controls, UNIPHY link inversion and channel crossbar fields, pinstraps, intercept state, pattern generator, genlock/swaplock pad controls, and DCIO soft reset fields.
- `addressBlock: dce_dc_dcio_dcio_chip_dispdec`, with GPIO mask/value/enable/status fields for generic GPIOs, DDC1 through DDC5, DDCVGA, genlock, HPD, power-sequencing pins, TX/RX/pullup enables, AUX pad controls, and AUX/I2C pad power-good status.
- `addressBlock: dce_dc_dcio_dcio_uniphy1_dispdec` through `dcio_uniphy4_dispdec`, each defining `UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57` single-field reserved masks.
- `addressBlock: dce_dc_pwrseq0_dispdec_pwrseq_dispdec` and `dce_dc_pwrseq1_dispdec_pwrseq_dispdec`, with duplicated panel power sequence, GPIO, delay, ref-div, backlight PWM, group lock, and spare fields.
- Start of DSC 0 definitions: `DSC_TOP0_*`, `DSCCIF0_*`, `DSCC0_DSCC_*`, interrupt/status fields, and `DSCC0_DSCC_PPS_CONFIG0` through the beginning of `PPS_CONFIG15`.

## APIs And Exports

The public API is the macro namespace consumed by DCN 3.1.4 display code and generic AMD register helper macros. This header supplies masks and shifts only; companion offset headers provide actual register addresses.

Important exported surfaces visible here:

- DP secondary-data/GSP control:
  - `DP4_DP_GSP9_CNTL`, `DP4_DP_GSP10_CNTL`, and `DP4_DP_GSP11_CNTL` define MSO enable fields, per-GSP enable bits, line-reference selection, idle/send/send-any-line controls, pending/active/deadline-missed status bits, and 16-bit line numbers.
  - `DP4_DP_GSP_EN_DB_STATUS` exposes double-buffer update pending bits for GSP0 through GSP11.
  - `DP4_DP_AUXLESS_ALPM_CNTL1` through `CNTL5` define AUX-less ALPM PHY sleep timing, wakeup/FEC scheduling, hardware mode state, frame/line counters, and wakeup interrupt status/clear fields.
- DCIO display control:
  - `DC_GENERICA` and `DC_GENERICB` select generic outputs and UNIPHY PLL-derived clock sources.
  - `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `DC_PINSTRAPS`, `INTERCEPT_STATE`, `DCIO_PATTERN_GEN_*`, `DCIO_GSL_*`, and `DCIO_SOFT_RESET` expose control/status bits for clocks, straps, intercept states, pattern generation, genlock/swaplock pads, and resets of UNIPHY/DSYNC/PWRSEQ instances.
  - `UNIPHYA/B/C_LINK_CNTL` expose lane inversion fields; `UNIPHYA/B/C/D/E_CHANNEL_XBAR_CNTL` expose four per-channel source selectors.
- GPIO and AUX/DDC pads:
  - `DC_GPIO_GENERIC_*` exports mask, output value, output enable, and input/readback fields for generic GPIO A through G.
  - `DC_GPIO_DDC1_*` through `DC_GPIO_DDC5_*` and `DC_GPIO_DDCVGA_*` export clock/data mask, pull-down or pull-up control, receive-state, AUX pad mode, AUX polarity, hardware power-down enable, drive-strength, output value, output enable, and readback fields.
  - `DC_GPIO_GENLK_*` and `DC_GPIO_HPD_*` expose genlock/HSYNC/VSYNC/swaplock and HPD pad mask, enable, output, and readback fields.
  - `DC_GPIO_AUX_CTRL_0` through `CTRL_5`, `PHY_AUX_CNTL`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_TX12_EN`, and `AUXI2C_PAD_ALL_PWR_OK` describe AUX pad termination, drive tuning, slew, hysteresis, DP/DN swap, I2C pad mode, voltage enable, PHY power, and related pad-level controls.
- UNIPHY reserved control:
  - `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED0` through `RESERVED57`, and the equivalent `UNIPHY2`, `UNIPHY3`, and `UNIPHY4` blocks, each export a full 32-bit reserved field as one shift/mask pair.
- Panel power sequencing and backlight PWM:
  - `PWRSEQ0_*` and `PWRSEQ1_*` define the same API shape for two power-sequencer instances: GPIO power-seq enables, pin control and masks, panel target/state bits, power-up/down delays, reference divisors, PWM active fraction/period/enable controls, frame-start update recognition, lock/update-pending bits, and spare registers.
- Display Stream Compression:
  - `DSC_TOP0_DSC_TOP_CONTROL` and `DSC_TOP0_DSC_DEBUG_CONTROL` expose DSC enable, memory power, clock enable, and forced debug read controls.
  - `DSCCIF0_DSCCIF_CONFIG0/1` define DSCCIF bits-per-component, active flag, slice/chunk widths, and slice counts.
  - `DSCC0_DSCC_CONFIG0/1`, `DSCC0_DSCC_STATUS`, and `DSCC0_DSCC_INTERRUPT_CONTROL_STATUS` define DSCC slice topology, RC buffer model size, double-buffer pending status, rate-buffer overflow/underflow occurrence bits, RC-model overflow occurrence bits, and corresponding interrupt enables.
  - `DSCC0_DSCC_PPS_CONFIG0` through partial `PPS_CONFIG15` expose DSC PPS fields such as DSC version, PPS identifier, line buffer depth, bits per component, bits per pixel, VBR/simple/native format flags, chunk size, picture/slice geometry, delay/scale/BPG offsets, RC model/edge/quant/tgt offsets, buffer thresholds, and the beginning of range parameters.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order: comments name address blocks and registers, then each register's field shifts are listed before masks.

The hardware sequencing implied by the names is outside this header:

1. DP4 secondary-data/GSP macros are used by consumers that program packet send timing and poll pending/active/deadline status.
2. AUX-less ALPM macros imply a state machine around PHY sleep, wakeup, FEC enable, hardware-mode enable/status, frame/line scheduling, and interrupt clearing.
3. DCIO and GPIO macros support board/link bring-up flows where pads, AUX/DDC buses, HPD inputs, genlock/swaplock pads, and UNIPHY routing are configured before link training or display enable.
4. PWRSEQ0/PWRSEQ1 macros support panel/backlight power transitions, including delay programming, state polling, PWM enable, and double-buffered PWM group updates.
5. DSC/DSCC macros support compression configuration and monitoring, including programming PPS fields and handling overflow/underflow interrupts.

Any runtime ordering, locking, polling, delay insertion, interrupt acknowledgement, or register read/modify/write policy is implemented in display driver code that includes this header.

## State And Data Semantics

The constants describe 32-bit MMIO register fields. State represented by this chunk is hardware state, not C-owned mutable state.

Common patterns visible in the field definitions:

- Single-bit controls/status bits use masks such as `0x00000001L`, `0x00010000L`, `0x40000000L`, and `0x80000000L`.
- Packed multi-bit fields use byte, nibble, or halfword masks, for example 16-bit DP/GSP line numbers, 8-bit panel delay slots, 12-bit/16-bit DSC rate-control and geometry values, and packed per-pad drive/tuning fields.
- Full-register spare or reserved fields use `0xFFFFFFFFL`, including `DCIO_SPARE`, `PWRSEQ0_PWRSEQ_SPARE`, `PWRSEQ1_PWRSEQ_SPARE`, and every `DCIO_UNIPHY<N>_UNIPHY_MACRO_CNTL_RESERVED<M>` field.
- Repeated hardware instances are encoded in the macro prefix:
  - DP GSP indices in `GSP8` through `GSP11` and pending bits for `GSP0` through `GSP11`.
  - DDC/AUX pad indices 1 through 6, with DDC1 through DDC5 and DDCVGA visible as separate register groups.
  - HPD pins 1 through 6.
  - PWRSEQ instances 0 and 1, with nearly identical field layouts.
  - UNIPHY macro instances 1 through 4, each with 58 reserved control registers.
- Some fields are explicitly status or pending bits, such as `SEND_PENDING`, `SEND_ACTIVE`, `SEND_DEADLINE_MISSED`, `*_EN_DB_PENDING`, `ALPM_*_PENDING`, `PANEL_PWRSEQ_DONE`, `BL_PWM_GRP1_REG_UPDATE_PENDING`, `DSCC_DOUBLE_BUFFER_REG_UPDATE_PENDING`, and DSC rate-buffer overflow/underflow occurrence bits.
- Some fields are likely write-sensitive control bits, such as `DP_ALPM_WAKEUP_SEND`, `DP_ALPM_WAKEUP_INTERRUPT_CLEAR`, `DCIO_SOFT_RESET`, `PANEL_PWRSEQ_TARGET_STATE`, and PWM lock/update controls. The header does not encode access semantics.

## Dependencies And Integration

This header belongs to `drivers/gpu/drm/amd/include/asic_reg/dcn/` and follows AMDGPU's generated register convention:

- `_offset.h` headers provide register addresses.
- `_sh_mask.h` headers provide bit shifts and masks.
- Display code combines addresses, masks, and shifts through register helper macros to read, write, update, and decode MMIO fields.

Repository searches show `dcn_3_1_4_sh_mask.h` is included with `dcn_3_1_4_offset.h` by DCN 3.1.4 implementation files including:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`

The exact consumers of each macro in this chunk are not visible in the chunk itself. Similar macro names appear in other ASIC generation headers, so consumers may rely on cross-generation naming stability for shared register tables or helper macro expansion.

## Risks

- Generated register masks are high-impact data: an incorrect shift or mask compiles cleanly but can program the wrong hardware bit at runtime.
- This chunk starts and ends mid-register-group. `DP4_DP_GSP8_CNTL` lacks its preceding shift definitions in this chunk, and `DSCC0_DSCC_PPS_CONFIG15` lacks its remaining masks and any following PPS configuration fields here.
- Repeated blocks create generator-drift risk. PWRSEQ0 and PWRSEQ1 appear structurally identical; UNIPHY1 through UNIPHY4 reserved fields are mechanically repeated; DDC/AUX/HPD pad fields are index-repeated. A single per-instance deviation should be checked against hardware specs, not assumed to be a typo or valid variant.
- Many macros expose hardware-owned status and pending bits without access policy. Consumers must know which bits are read-only, write-one-to-clear, double-buffered, latched, or sampled at frame boundaries.
- ALPM, power sequencing, PWM lock/update, and DSC interrupt fields imply sequencing requirements. Misordered writes can cause missed wakeups, panel timing violations, stale PWM values, or missed/uncleared DSC error interrupts.
- `0x80000000L` and `0xFFFFFFFFL` masks use an `L` suffix. Linux-supported targets normally treat these as intended, but consumers should avoid signed arithmetic assumptions when combining masks.
- The UNIPHY reserved macros expose full-width fields. Even if available to code, writing reserved fields can be hardware-sensitive and should be limited to explicitly validated bring-up or workaround paths.
- DSC PPS fields are compact protocol data. Incorrect packing of bits-per-pixel, chunk size, geometry, RC thresholds, or range parameters may produce display corruption rather than an obvious driver error.

## Unresolved Cross-Chunk References

- Lines before 46618 contain the start of `DP4_DP_GSP8_CNTL`, including its register comment and shift definitions. This chunk only sees its final masks.
- Additional DP0 through DP4 GSP blocks, earlier DP4 packet controls, and any surrounding DP address-block context are outside this chunk.
- Base MMIO offsets for all visible masks are not present here; they must be resolved from `dcn_3_1_4_offset.h` and the corresponding generated register tables.
- Runtime register access helpers and call sites are outside this chunk. Inclusion sites identify DCN 3.1.4 DMUB, IRQ, and resource code as consumers, but this chunk does not show which macros are actively used.
- `DSCC0_DSCC_PPS_CONFIG15` continues beyond line 49120. The remaining `RANGE_MAX_QP0`, `RANGE_BPG_OFFSET0`, later range groups, and subsequent DSC PPS/RC configuration fields must be resolved in the next chunk.
- Later chunks likely continue DSC/DSCC definitions for additional PPS configuration registers and may also define duplicated DSC instances. The final merged report should reconcile whether this chunk covers only DSC instance 0 or the beginning of a repeated DSC instance sequence.


### chunk_a607f6eee327_0021 lines 49121-51594

# Chunk Research: chunk_a607f6eee327_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 49121-51594

## Scope

This chunk is a data-only slice of the generated DCN 3.1.4 shift/mask register header for AMD display hardware. It defines C preprocessor constants for bitfield shifts and masks, not executable code. The visible range starts in the middle of `DSCC0_DSCC_PPS_CONFIG15` with three mask macros for DSC range QP/BPG fields, continues through repeated DSC compressor instances and performance monitor blocks, then enters display writeback (`DWB`) top/control/gamut/output-gamma definitions. It ends in the middle of `DWB_OGAM_RAMA_REGION_30_31`, after two shift macros and before the matching region 30/31 mask macros.

The requested range contains 2,135 `#define` lines: 1,067 `__SHIFT` definitions and 1,068 `_MASK` definitions. There are no functions, structs, enums, inline helpers, or include directives in this slice.

## APIs And Data Defined

The public API surface is the generated macro namespace used by AMD display register access code. Each field has a pair shaped like:

- `<REGISTER>__<FIELD>__SHIFT`, containing the bit offset within a 32-bit register.
- `<REGISTER>__<FIELD>_MASK`, containing the bit mask for the same field.

The major visible register families are:

- Tail of `DSCC0` DSC compressor packet-parameter-set (`PPS`) and status fields: range min/max QP and BPG offsets for PPS config 15-22, memory low-power controls, squared error counters, max absolute error counters, rate buffer fullness fields, rate-control buffer fullness fields, and debug bus rotate fields.
- `DC_PERFMON17` through `DC_PERFMON20`, paired with DSC instances 0-3. Each block exposes a repeated performance counter layout: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, low/high counter readback fields, and read select fields.
- Complete visible `DSC_TOP1/2/3`, `DSCCIF1/2/3`, and `DSCC1/2/3` mask blocks. These include top-level DSC clock/debug controls, DSCC input format and dimensions, DSCC slice/config/status/interrupt fields, PPS config 0-22 fields, memory power control, error metrics, rate buffers, and debug bus rotation.
- `DWB` top/writeback block fields beginning at `DWB_ENABLE_CLK_CTRL`, including DWB clock enable/gating, memory power controls, frame-capture mode, capture window/source geometry, update lock/pending state, CRC controls and values, output format/range fields, MMHUBBUB backpressure counters, host read throttle, overflow status/counters, soft reset, and debug select.
- `DC_PERFMON21`, the writeback-associated performance monitor block, with the same counter/control/state/readback shape as the DSC perfmon blocks.
- `DWB` color processing fields under `dwbcp`: HDR multiplier, gamut-remap mode/coefficient format, gamut-remap matrices A and B, output gamma (`OGAM`) control, LUT index/data/control, RAM A start/end/base/slope/offset fields per RGB channel, and RAM A region descriptors for region pairs 0-1 through the first two fields of 30-31.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by register-table macros and MMIO helpers elsewhere in the AMD display driver.

The implied consuming flow is:

1. A DCN 3.1.4 implementation includes this `*_sh_mask.h` header together with the matching generated offset header.
2. Register-list or field-update macros paste symbolic register and field names into the `__SHIFT` and `_MASK` macro names.
3. Generic read/modify/write helpers use the mask to clear or isolate a field and the shift to position the caller-provided value.
4. Hardware state changes occur only in the external caller that writes the corresponding register.

This chunk therefore affects control flow indirectly. Wrong masks or shifts can make otherwise-correct C code program the wrong bits for DSC setup, performance monitoring, writeback capture, CRC, overflow handling, gamut remap, or output gamma.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable hardware state owned by external display code.

Visible hardware state includes:

- DSC compressor state for instances 0-3: PPS rate-control parameters, slice counts, RC model/buffer parameters, initial/final offsets, line BPG offsets, flatness and quantization limits, memory power policy/state, error metrics, and interrupt status/ack/mask bits.
- Perfmon state for DSC and writeback blocks: event selection, counted value type, increment/run/stop modes, counter state selection, report count, count-off interrupt status/ack, current value high/low readback, and counter interrupt status/ack bits.
- Writeback state: enable and clock-gating bits, output FIFO and OGAM LUT memory power state, frame capture enable/rate/window/source geometry, update lock/pending state, CRC masks and signatures, output format/denorm/min/max, host read rate, overflow flags/acks/interrupt controls, and soft reset/debug bits.
- Writeback color-processing state: HDR multiplier, two gamut-remap matrices, OGAM LUT indexing/data access, ROM/LUT mode and RAM select, RAM A start/end/base/slope/offset values, and region-pair LUT offset/segment counts.

## Dependencies

- This header depends on the matching DCN 3.1.4 register-offset header for register addresses. The macros here only describe field positions within registers.
- Consumers depend on the generated naming convention exactly: `<block/register>__<field>__SHIFT` and `<block/register>__<field>_MASK`. Token-pasting register helpers will fail to compile if names are changed even when values are unchanged.
- Register write helpers in AMD display code are expected to combine these masks and shifts with raw register values, usually through generated register lists and generic `REG_GET`, `REG_SET`, or update-style macros.
- Field meanings also depend on the hardware register specification used to generate this file. The chunk does not contain value enumerations for fields such as pixel format, memory power state, perfmon event selection, debug selection, or output format.
- The repeated DSC/perfmon instance numbering depends on adjacent offset/base definitions and on external code deciding which hardware instance is active for a stream or writeback path.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit shift or mask error can silently alter adjacent hardware fields during read/modify/write operations.
- The chunk starts mid-register: `DSCC0_DSCC_PPS_CONFIG15__RANGE_MIN_QP0_MASK`, `RANGE_MAX_QP0_MASK`, and `RANGE_BPG_OFFSET0_MASK` are present, but their shifts and the preceding `RC_BUF_THRESH12/13` fields are outside the requested line range.
- The chunk ends mid-register: `DWB_OGAM_RAMA_REGION_30_31__DWB_OGAM_RAMA_EXP_REGION30_LUT_OFFSET__SHIFT` and `...REGION30_NUM_SEGMENTS__SHIFT` are visible, but the region 31 shifts and all masks for `DWB_OGAM_RAMA_REGION_30_31` are outside this chunk.
- Repeated DSC instances must remain instance-consistent. `DSCC1`, `DSCC2`, and `DSCC3` have highly regular copies of PPS/config/status/error/rate/debug fields; copy/paste or generator drift in one instance would compile but target wrong semantics for that instance.
- Perfmon blocks `DC_PERFMON17` through `DC_PERFMON21` repeat the same field layout under different prefixes. Consumers may rely on this regularity when building per-instance perfmon tables.
- Some masks use nearly all bits of a 32-bit word, including `0xFFFFFFFFL` for low counter/error values and high-bit fields such as interrupt ack/status masks. Signedness assumptions in consumers must treat these as unsigned bit masks, not signed arithmetic values.
- Several fields have duplicated words in their generated names, such as `PERFCOUNTER_OFF_MASK_MASK` and `DWB_OVERFLOW_STATUS__DWB_DATA_OVERFLOW_MASK_MASK`. These are intentional field-name plus suffix constructs and should not be simplified manually.
- There are no local type checks. Invalid values wider than the mask are the responsibility of external setter macros or callers.

## Unresolved Cross-Chunk References

- Lines before 49121 contain the opening of this header, include guard, prior register blocks, and the missing shift/mask context for the beginning of `DSCC0_DSCC_PPS_CONFIG15`.
- Lines after 51594 contain the rest of `DWB_OGAM_RAMA_REGION_30_31`, later RAM A/RAM B OGAM region definitions, subsequent DWB or DCN register blocks, and the closing guard.
- The matching `dcn_3_1_4_offset.h` file is required to map these field definitions to actual MMIO addresses.
- The generated source database or hardware spec that defines legal values for fields is not visible here.
- External AMD display implementation files decide when these fields are read or written, which values are legal for a given ASIC/display mode, and how DSC, perfmon, writeback, gamut remap, and OGAM state transitions are sequenced.


### chunk_dfe2c41e982d_0022 lines 51595-54034

# Chunk Research: chunk_dfe2c41e982d_0022

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 51595-54034

## Scope

This chunk is a generated DCN 3.1.4 register shift/mask header segment. It provides preprocessor constants for bitfield shifts and masks only; it does not define functions, structs, executable logic, or storage. The visible API is the macro namespace consumed by AMDGPU/DC display register access helpers elsewhere.

The chunk starts in the middle of DWB OGAM RAMA region macros, then covers DWB OGAM RAMB, DCHVM, HPO DisplayPort stream/audio/metadata/video-packet/symbol/link/DPHY encoder instance 0, and the same family for encoder instance 1 through the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment at the requested end line.

## API Surface

- `DWB_OGAM_RAMA_REGION_30_31` and `DWB_OGAM_RAMA_REGION_32_33` expose the tail of RAM A output gamma region LUT offset and segment-count fields. Each paired region register packs an even region at bits 0-14/12-14 and an odd region at bits 16-30/28-30.
- `DWB_OGAM_RAMB_*` defines RAM B output gamma programming fields for B/G/R channels: start value and start segment, start base/slope, end base/end/slope, channel offset, and paired region descriptors for regions 0 through 33. Masks show 18-bit start/base/slope style fields, 19-bit offsets, 16-bit end/slope packing, and 9-bit LUT offsets plus 3-bit segment counts for each region.
- `DCHVM_*` exposes host-VM/display HVM controls: init request, dummy register, clock gating/clock-request modes, GPU VM retention memory power request/status, RIOMMU prefetch request/power status, and RIOMMU active/prefetch-done status.
- `DP_STREAM_ENC0_*` and `DP_STREAM_ENC1_*` expose HPO DP stream encoder controls: stream encoder clock enable/status on `DISPCLK`, `SOCCLK`, `DPSTREAMCLK`, and `SYMCLK32`; pixel/audio stream source mux selects; clock ramp adjuster FIFO enable/reset/read level/read clock source/reset-done/active/error state; FIFO calibration/overwrite controls; and spare registers.
- `APG0_*` and `APG1_*` expose audio packet generator controls: reset/reset done, enable, DP audio stream ID, channel-count override, debug audio generation, ACP/audio-info source selection, audio CRC control/result, APG status, output active, memory power controls, and spare registers.
- `DME5_*` and `DME6_*` expose metadata engine controls for HPO streams 0 and 1: HUBP requestor ID, metadata engine enable, stream type, double-buffer pending/taken/clear/disable, transmission missed status/clear, and memory power controls.
- `VPG5_*` and `VPG6_*` expose video packet generator controls for generic SDP data: indexed generic packet access, four-byte data payload writes, frame-update and immediate-update bits for generic packets 0-14 plus matching pending bits, generic lock/conflict status, VPG memory power, ISRC indexed data, and MPEG info fields.
- `DP_SYM32_ENC0_*` and `DP_SYM32_ENC1_*` expose symbol32 encoder controls: enable/reset/reset-done, pixel-to-symbol FIFO controls, double-buffer controls for MSA and pixel format, pixel encoding/component depth, MSA payload registers 0-8, HBLANK minimum symbol width, GSP SDP controls 0-14, SDP/audio/metadata controls, MSA/VBID timing line controls, video stream enable/defer/status, panel replay optimization, video CRC controls/results/status, memory power, and spare registers.
- `DP_LINK_ENC0_*` and `DP_LINK_ENC1_*` expose link encoder clock enable/on-`SYMCLK32` status and spare fields.
- `DP_DPHY_SYM320_*` and `DP_DPHY_SYM321_*` expose DPHY symbol32 controls for two instances: DPHY enable/reset, precoder enable, mode, lane count, status/current mode/rate and SAT pending state, SAT update trigger, VC rate controls 0-3, SAT VC allocation/status 0-3, test pattern config/seeds/custom words, protocol error status, per-stream symbol override, and CRC config/status/count fields. The requested chunk ends at the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment, so the visible CRC status/count macros for this block continue past the nominal line range.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register order:

1. Complete the previous OGAM RAMA/RAMB gamma region table.
2. Define DCHVM control/status masks.
3. Define HPO DP stream encoder 0 support blocks: stream encoder, APG0, DME5, VPG5, SYM32 encoder 0, link encoder 0, and DPHY SYM320.
4. Define HPO DP stream encoder 1 support blocks: stream encoder, APG1, DME6, VPG6, SYM32 encoder 1, link encoder 1, and DPHY SYM321.

Consumers impose sequencing outside this header, for example reset before enable, wait for reset-done/status bits, program double-buffered SDP/MSA/pixel-format fields, and poll pending bits. This chunk only supplies the bit positions and masks used by those external sequences.

## State

No C state is declared here. The macros describe hardware register state:

- Gamma RAM state for DWB OGAM RAMB and the tail of RAMA includes per-channel start/end/offset values and piecewise region segmentation.
- DCHVM state includes host VM init/prefetch requests, clock gating modes, memory retention power state, and RIOMMU activity.
- Stream/audio/video packet state includes clock enables, mux selections, FIFO reset/calibration/status, APG enable/status/CRC state, DME metadata buffer handoff state, VPG packet update pending bits, and generic packet conflict status.
- Symbol/link/DPHY state includes stream enable/status, packet scheduler controls, video CRC results, memory power state, lane/mode/status fields, SAT VC allocation, test pattern settings, error flags, symbol override fields, and DPHY CRC values.

Several fields are status or clear-style bits (`*_RESET_DONE`, `*_PENDING`, `*_STATUS`, `*_CLR`, `*_DONE_CLEAR`, `*_TRANSMISSION_MISSED_CLR`, `*_CONFLICT_CLR`). Misclassifying them as ordinary persistent configuration bits in callers can lead to stale status, missed handshakes, or unintentionally cleared events.

## Dependencies

- Depends on C preprocessor inclusion by DCN register access code. There are no local includes in this chunk, but these macro names are normally paired with address definitions from sibling generated headers and with register access helper macros that combine `*_SHIFT` and `*_MASK`.
- The address block comments map macro families to hardware IP blocks: `dce_dc_dchvm_hvm_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_apg_apg_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_dme_dme_dispdec`, `dce_dc_hpo_dp_stream_enc{0,1}_vpg_vpg_dispdec`, `dce_dc_hpo_dp_sym32_enc{0,1}_dispdec`, `dce_dc_hpo_dp_link_enc{0,1}_dispdec`, and `dce_dc_hpo_dp_dphy_sym32{0,1}_dispdec`.
- Instance numbering is not one-to-one across blocks: stream/APG/SYM32/link/DPHY use instance 0 or 1, while DME/VPG use `DME5`/`VPG5` for stream encoder 0 and `DME6`/`VPG6` for stream encoder 1. Consumers must preserve those generated names rather than deriving them with a simple shared index.

## Risks

- This file is generated hardware definition data. Manual edits risk breaking register programming across the AMD display driver and should be avoided unless the source generator or hardware spec also changes.
- Bitfield widths are encoded only by masks. Callers must clamp values before shifting; for example many selector fields are 3 bits, many line-number fields occupy bits 16-31, DPHY VC rate splits 25-bit `Y` plus 7-bit `X`, and OGAM region entries pack two region descriptors per register.
- Many repeated blocks differ only by instance prefix. Copy/paste or macro-generation mistakes can silently target the wrong hardware instance, especially around `VPG5` versus `VPG6`, `DME5` versus `DME6`, and `DP_DPHY_SYM320` versus `DP_DPHY_SYM321`.
- Some field names include generated spelling quirks such as `CONFLICT_OCCURED`. Callers and research reports should use the exact generated spelling when referring to macro names.
- The requested range cuts across block boundaries. Line 51595 begins after the start of `DWB_OGAM_RAMA_REGION_30_31`, and line 54034 stops at the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment before its in-range macros are visible. Adjacent chunks are needed for complete per-block coverage.

## Unresolved Cross-Chunk References

- Previous chunk: earlier DWB OGAM RAMA start/base/slope/end/offset fields and RAMA regions before 30 are outside this range. The first in-range macros are the tail of `DWB_OGAM_RAMA_REGION_30_31`, so the owning address block and the complete RAMA table are unresolved here.
- Next chunk: `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` and `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_COUNT` definitions continue after line 54034, followed by the start of HPO DP stream encoder 2. The full DPHY SYM321 CRC status/count API is only partially visible at this chunk boundary.
- External code references: actual register addresses, enum values for encoded fields, hardware programming order, polling timeouts, and reset/enable semantics are not present in this shift/mask header and must be resolved from sibling address headers, DCN HPO stream/link encoder code, or hardware documentation.


### chunk_33aa9878d26d_0023 lines 54035-56478

# Chunk Research: chunk_33aa9878d26d_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 54035-56478

## Scope

This chunk is a generated DCN 3.1.4 register shift/mask header slice. It defines C preprocessor constants for bit-field positions (`__SHIFT`) and field masks (`_MASK`) used by AMD display code when programming MMIO registers. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range begins inside the tail of `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS`, includes the final `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_COUNT` field definitions, then covers HPO DP stream encoder 2 and 3 sub-blocks, MPCC0 through MPCC3 compositor blocks, and the first large portion of MPCC OGAM0 LUT/PWL state. It ends mid-register at `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, after two shift definitions but before the remaining shifts and masks for that register.

## APIs And Data Defined

The public API surface is 2,128 `#define` constants. Each register field normally appears as a pair of macros:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for the field in a 32-bit register value.

Major visible address blocks and macro families:

- `dce_dc_hpo_dp_stream_enc2_dispdec`: `DP_STREAM_ENC2_*` fields for HPO stream encoder 2 clock enable/status (`DP_STREAM_ENC_CLOCK_*`), pixel/audio mux source selection, clock-ramp FIFO enable/reset/status/calibration, and spare register access.
- `dce_dc_hpo_dp_stream_enc2_apg_apg_dispdec`: `APG2_*` audio packet generator fields for APG reset/enable, DP audio stream id, debug audio generation, ACP/audio-info source selection, audio CRC control/result, FIFO overflow status/clear, output-active status, memory power controls, and spare register.
- `dce_dc_hpo_dp_stream_enc2_dme_dme_dispdec`: `DME7_*` metadata engine fields for HUBP requestor id, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and DME memory power controls.
- `dce_dc_hpo_dp_stream_enc2_vpg_vpg_dispdec`: `VPG7_*` video packet generator fields for generic packet indexed byte access, generic packet frame/immediate update and pending bits for slots 0-14, generic packet status, VPG memory power, ISRC byte access, and MPEG info/update fields.
- `dce_dc_hpo_dp_sym32_enc2_dispdec`: `DP_SYM32_ENC2_*` fields for the HPO DP 32-symbol stream encoder: enable/reset, video FIFO, MSA double buffering and data words, pixel format, hblank sizing, GSP sideband packet controls 0-14, SDP stream/audio/metadata controls, MSA/VBID line controls, video stream enable/status, panel replay optimization, video CRC control/result/status, memory power, and spare register.
- The same HPO stream/APG/DME/VPG/SYM32 families repeat for stream encoder 3 as `DP_STREAM_ENC3_*`, `APG3_*`, `DME8_*`, `VPG8_*`, and `DP_SYM32_ENC3_*`.
- `dce_dc_mpc_mpcc0_dispdec` through `dce_dc_mpc_mpcc3_dispdec`: `MPCC0_*` through `MPCC3_*` fields for top/bottom source selection, OPP id, compositor mode and alpha/gain/background blending controls, stereo/mode controls, update lock selection/status, top/bottom gain values, background RGB/YCbCr components, OGAM memory power controls, and idle/busy/disabled status.
- `dce_dc_mpc_mpcc_ogam0_dispdec`: `MPCC_OGAM0_*` fields for output gamma control, LUT index/data/control, RAMA start/slope/base/end/offset controls, RAMA region descriptors for regions 0-33, and RAMB start/slope/base/end/offset controls plus RAMB region descriptors through the partial start of region 20-21.

Notable repeated field layouts:

- VPG frame/immediate update registers place update bits for generic packets 0-14 in bits 0-14 and pending bits in bits 16-30.
- `DP_SYM32_ENC[2-3]_SDP_GSP_CONTROL[0-14]` share the same fields: video/idle continuous transmission, one-shot trigger and position, double buffering, payload size, SOF reference, deadline missed/pending status, double-buffer pending, and a 16-bit transmission line number.
- MPCC0-3 have identical per-instance field layouts, with only the instance prefix changing.
- OGAM RAMA/RAMB region pair registers encode even/odd region LUT offsets and segment counts in the same positions: offset at bits 0 and 16, segment count at bits 12 and 28.

## Control Flow

There is no runtime control flow in this chunk. The control relationship is compile-time macro expansion:

1. DCN314 display sources include `dcn_3_1_4_offset.h` and this matching `dcn_3_1_4_sh_mask.h`.
2. Register-list and field-list macros paste register and field names into the `__SHIFT` and `_MASK` symbols defined here.
3. Static register, shift, and mask tables are initialized for hardware blocks such as HPO stream encoders, VPG, APG, and MPCC.
4. Runtime driver code uses those tables through register helper macros to compose read-modify-write values for hardware registers.

Concrete consumers visible in this repository include `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which builds `hpo_dp_se_shift`/`hpo_dp_se_mask` from `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST`, `vpg_shift`/`vpg_mask` from `DCN31_VPG_MASK_SH_LIST`, and `apg_shift`/`apg_mask` from `DCN31_APG_MASK_SH_LIST`.

## State

The macros describe hardware register state rather than owning software state. The visible state domains are:

- HPO DP stream state: clock gates, stream input muxing, audio muxing, FIFO reset/active/error/calibration status, symbol encoder enable/reset, video stream enable/status, and CRC status.
- Sideband packet state: VPG generic packet data slots, GSP frame/immediate update pending bits, SDP/GSP transmission triggers, audio packet enables, metadata packet double-buffering and line selection.
- Audio packet generator state: APG enable/reset, DP audio stream id, debug-generation channel masks, CRC counters/results, audio/HBR enable status, FIFO overflow status and clear bit, and memory power state.
- Metadata engine state: DME enable, HUBP requester id, DB pending/taken state, DB disable, missed-transmission status, and memory power state.
- MPC compositor state: MPCC routing, blending mode, alpha/gain/background values, stereo mode/polarity state, update lock status, memory power state, and idle/busy/disabled status.
- OGAM state: LUT host/index/data access, active/current OGAM mode/select bits, PWL disable, RAMA/RAMB piecewise-linear region starts, slopes, bases, ends, offsets, LUT offsets, and segment counts.

Fields ending in `_STATUS`, `_PENDING`, `_DONE`, `_CURRENT`, `_ACTIVE`, `_BUSY`, `_IDLE`, `_DISABLED`, or `_PWR_STATE` are likely readback/status fields. Fields ending in `_CLEAR` or `_CLR` are likely write-one-to-clear or explicit clear controls, but the exact semantics are not documented in this header.

## Dependencies

This chunk depends on the matching offset header for register addresses and base indexes. The `*_sh_mask.h` macros alone only define bit positions and masks; usable MMIO access also requires symbols from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`.

The definitions are consumed indirectly through display block headers and helper macros, especially:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`, which includes this file and instantiates DCN314 register, shift, and mask tables.
- HPO DP stream encoder code using `DCN3_1_HPO_DP_STREAM_ENC_MASK_SH_LIST`.
- VPG/APG creation paths using `DCN31_VPG_MASK_SH_LIST` and `DCN31_APG_MASK_SH_LIST`.
- MPC/OGAM code paths using MPCC and `MPCC_OGAM0_*` field lists, with similar field references visible in `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h`, `dcn32_mpc.h`, and `dcn42_mpc.h`.

There is also an instance-mapping dependency visible in DCN314 resource setup: VPG register blocks for HPO DP use VPG[6] through VPG[9] for HPO_DP[0] through HPO_DP[3], while APG[0] through APG[3] map directly to HPO_DP[0] through HPO_DP[3]. In this chunk, `VPG7`/`APG2` and `VPG8`/`APG3` therefore correspond to different HPO instance numbering schemes.

## Risks

- Generated-header correctness is critical: a wrong shift or mask silently programs the wrong hardware bits. The code type-checks as ordinary integer macros, so many errors would only surface as display, audio, metadata, CRC, or power-management failures.
- The chunk contains many repeated per-instance blocks. Copy-generation mistakes could leave one instance mismatched while neighboring instances appear correct.
- Partial chunk boundaries are risky for research and automated extraction. Line 54035 starts after the `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` comment and field context, and line 56478 ends before the full `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21` field set.
- Status/clear bits such as APG FIFO overflow clear, DME DB taken clear, metadata missed clear, CRC done clear, and GSP pending/status bits require correct write semantics in runtime code. This header gives bit positions only, not whether bits are read-only, write-one-to-clear, self-clearing, or latched.
- Several fields are wide packed values, including full 32-bit MSA data, 16-bit line numbers, 18/19-bit LUT data and gamma values, and 9-bit LUT offsets. Callers must pre-shift and mask values through helpers rather than writing raw unbounded values.
- The HPO mapping comment says VPG uses offset index 5-8 while actually mapping to VPG instances 6-9. Consumers that assume textual prefix numbering directly matches HPO instance numbering can address the wrong packet generator.

## Unresolved Cross-Chunk References

- The `DP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` register begins before this chunk. Its comment and earlier context are outside the requested range, while this chunk only shows `CRC_DONE` and `CRC_VALUE` shift/mask definitions plus the following `CRC_COUNT`.
- `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21` continues after this chunk. Lines 56477-56478 define only `REGION20_LUT_OFFSET__SHIFT` and `REGION20_NUM_SEGMENTS__SHIFT`; the `REGION21` shifts and all masks for this register are outside the range.
- MPCC OGAM0 appears to start here but does not include all surrounding MPCC OGAM registers in the file. Earlier gamut-remap or later remaining RAMB region definitions may be needed for a complete OGAM register contract.
- Runtime semantics for field values, enumerations, reset values, and access types are not present in this generated mask header. They must be resolved from hardware documentation or the display block code that writes these fields.


### chunk_cf1326e8c942_0024 lines 56479-59001

# Chunk Research: chunk_cf1326e8c942_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 56479-59001

## Scope

This chunk is a generated-style AMD DCN 3.1.4 register shift/mask header segment. It contains only C preprocessor constants and address-block/register comments. There are no functions, structs, variables, branches, loops, or executable statements in this range.

The range starts in the middle of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, continues through the tail of `MPCC_OGAM0`, covers complete visible `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` output-gamma/gamut-remap macro blocks, then covers MPC configuration, MPC output mux/denorm/output CSC blocks for outputs 0-3, and begins the MPC RMU block through the first mask of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`.

## APIs And Data Defined

The exported API is a large macro namespace for 32-bit register field packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the corresponding bit mask.

This slice defines 2,091 `#define` constants across 415 visible register names. Main groups are:

- `MPCC_OGAM0_*`: tail of output gamma RAMB region definitions for regions 20-33 plus gamut-remap coefficient format, gamut-remap mode/current fields, and A/B bank gamut-remap matrix coefficients.
- `MPCC_OGAM1_*`, `MPCC_OGAM2_*`, `MPCC_OGAM3_*`: repeated MPCC output gamma blocks containing OGAM control, LUT index/data/control, RAMA and RAMB start/end/offset/region fields for B/G/R channels, and gamut-remap coefficient/mode/matrix fields.
- `MPC_CLOCK_CONTROL`, `MPC_SOFT_RESET`, `MPC_CRC_*`, `MPC_PERFMON_EVENT_CTRL`, `MPC_BYPASS_BG_*`, `MPC_HOST_READ_CONTROL`, `MPC_DPP_PENDING_STATUS`, `MPC_PENDING_STATUS_MISC`, and `*_VUPDATE_LOCK_SET*`: MPC global control, reset, CRC, pending-status, bypass background, host-read, and vupdate-lock field constants.
- `MPC_DWB0_MUX`: mux and mux-status fields for DWB0.
- `MPC_OUT0_*` through `MPC_OUT3_*`: output mux/rate-control/flow-control fields, denorm clamp and mode fields, output CSC coefficient format, CSC mode/current fields, and A/B bank CSC matrix coefficients.
- `MPC_RMU_*` and `MPC_RMU0_SHAPER_*`: RMU mux/status and memory-power controls, RMU0 shaper mode/current fields, RGB shaper offsets/scales, LUT index/data/write-mask fields, and the start of RMU0 shaper RAMA piecewise-region programming.

Common packed-field layouts recur throughout the chunk: 16-bit coefficient pairs use low/high halfwords (`0x0000FFFFL` and `0xFFFF0000L`), piecewise region pairs use LUT offset at bits 0 and 16 plus segment counts at bits 12 and 28, and status/current mirrors are placed in higher bits such as `0x00000180L`, `0x00000200L`, or mux status nibbles.

## Control Flow

There is no software control flow in this chunk. The only ordering is the generated register-block ordering.

The implied runtime flow exists in external AMD display code that includes this header:

1. Select the matching DCN 3.1.4 register address from `dcn_3_1_4_offset.h`.
2. Use these shift/mask constants with register helper macros to compose, read, or update one field inside a 32-bit register value.
3. Program hardware blocks such as MPCC OGAM, MPC global state, output muxes, denorm clamps, output CSC matrices, or RMU shaper LUT/region state.
4. For double-buffered fields, compare requested fields with visible `*_CURRENT`, `*_STATUS`, pending-status, or vupdate-lock fields when driver code needs to observe hardware latch state.

The MPCC OGAM blocks imply a color-programming sequence around LUT RAM selection, LUT data writes, RAMA/RAMB piecewise region setup, and mode/select updates. The MPC output blocks imply routing/output setup followed by denorm and CSC programming. The RMU shaper block implies mux and memory-power setup before writing shaper offsets, scales, LUT data, and piecewise region metadata.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They affect the preprocessor namespace only.

When consumed by driver code, the constants describe mutable hardware state:

- MPCC output gamma state: mode/select, PWL disable, LUT addressing/data, host/read/debug controls, RAMA/RAMB start/end/slope/base/offset metadata, region LUT offsets, region segment counts, gamut-remap coefficient format, remap mode/current state, and A/B matrix coefficient banks.
- MPC global state: display clock gating control, soft reset bits for MPCC/SFR/SFT/global MPC, CRC enable/source/mode/lock/result state, perfmon enable, bypass background AR/GB color values, host read rate control, update-pending status for DPP/OPP/MPCC/DWB paths, and vupdate lock-set bits for four instances.
- MPC output state: output mux selection/status, rate-control overflow/error acknowledgement/disable/control, flow-control mode/count, denorm clamp ranges and mode, output CSC coefficient format, CSC mode/current state, and A/B bank output CSC matrix coefficients.
- RMU state: RMU0/RMU1 mux and status, memory power force/disable/state/low-power fields, RMU0 shaper LUT mode/current, RGB offset and scale values, shaper LUT index/data/write enables, and RAMA piecewise-region start/end/region metadata.

Several fields are likely read-only or status/current mirrors, while others are write controls or write-one-to-ack fields, but access permissions and side-effect semantics are not encoded in this header slice.

## Dependencies

This `_sh_mask` header depends on the companion DCN 3.1.4 offset header for actual register addresses:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`

Runtime consumers depend on AMDGPU DC register helper macros and generated register tables that pair register names with these `__SHIFT` and `_MASK` symbols. Typical callers use helpers such as field set/get or read-modify-write wrappers rather than using the constants directly.

The semantic dependencies are the DCN 3.1.4 hardware register specification and the surrounding AMD display pipeline code. This chunk does not define valid enum values, reset values, access widths beyond the visible masks, power-domain requirements, sequencing constraints, or latch timing.

## Risks And Invariants

- The chunk boundaries are not register-block boundaries. Line 56479 omits the first two shift definitions for `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`; line 59001 omits the remaining masks for `MPC_RMU0_SHAPER_RAMA_REGION_18_19`.
- Repeated instance blocks are intentional. `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` mirror the same OGAM/RAMA/RAMB/gamut-remap layout, and `MPC_OUT0` through `MPC_OUT3` mirror output mux/denorm/CSC layouts.
- Shift/mask pairing is mandatory. Mixing an instance number, RAM bank, color channel, coefficient bank, or field suffix can compile successfully while targeting the wrong hardware bits.
- Coefficient fields use signed-looking `L`-suffixed masks such as `0xFFFF0000L` and reset/control fields use high-bit masks such as `0x80000000L`; consumers should treat them as register bit patterns and avoid signed arithmetic assumptions.
- Current/status fields should not be assumed writable merely because they have masks in this header. The header does not distinguish control, status, clear-on-write, read-only, or latched fields.
- Piecewise region definitions are highly mechanical: each pair encodes two regions in one register with offset and segment-count fields. Any generated value drift would silently alter color/shaper LUT interpretation.
- Power and reset fields in `MPC_SOFT_RESET` and `MPC_RMU_MEM_PWR_CTRL` can affect active display hardware when written by consumers; this header gives no safe sequencing guidance.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `MPCC_OGAM0_MPCC_OGAM_RAMB_REGION_20_21`, earlier RAMB regions, and the rest of the `MPCC_OGAM0` OGAM setup.
- Subsequent chunk is needed for the rest of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, later RMU0 shaper RAMA/RAMB regions, RMU1 shaper/3DLUT blocks if present, and the remainder of the file-level generated order.
- The companion `dcn_3_1_4_offset.h` file is required to map these field definitions to concrete register addresses.
- Driver source outside this header is required to identify which fields are actively used on DCN 3.1.4, which status bits need polling or acknowledgement, and which mode/current fields are double-buffered by hardware.
- Hardware documentation or register database input is required to verify legal field values, reset values, read/write permissions, and programming order for OGAM, MPC output CSC, vupdate locks, and RMU shaper memory power.


### chunk_8603ba93cff4_0025 lines 59002-61509

# Chunk Research: chunk_8603ba93cff4_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 59002-61509

## Scope

This chunk is a generated C preprocessor slice from the DCN 3.1.4 shift/mask register-field header. It contains only `#define` constants and register-name comments; there are no functions, structs, enums, conditionals, include directives, or executable statements.

The range starts in the middle of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, continues through MPC RMU0/RMU1 shaper and 3DLUT field definitions, covers DC performance monitor instances 22 and 23, HPO HDMI AFMT/VPG/DME/HPO/DP stream mapper fields, and then enters OPP ABM blocks for ABM0 through ABM3. It ends in the middle of `ABM3_DC_ABM1_ACE_THRES_34`.

## APIs And Data Defined

- The public API surface is generated macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This chunk has 2,119 `#define` lines: 1,060 shift constants and 1,059 mask constants. The one-count mismatch is caused by the requested line range ending before all masks for `ABM3_DC_ABM1_ACE_THRES_34`.
- Shift values identify bit positions inside 32-bit MMIO registers, commonly `0x0`, `0x8`, `0x10`, `0x1c`, `0x1f`, and nearby packed-field positions.
- Mask values identify the exact bitfield width and placement, for example full-register `0xFFFFFFFFL`, single-bit lock/status masks such as `0x80000000L`, and packed subfields such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

Major visible macro groups include:

- `MPC_RMU0_SHAPER_RAMA_REGION_18_19` tail and `MPC_RMU0_SHAPER_RAMA_REGION_20_21` through `32_33`, defining region LUT offsets and segment counts for RMU0 shaper RAM A.
- Complete `MPC_RMU0_SHAPER_RAMB_*` start/end/region definitions for RGB channels and region pairs `0_1` through `32_33`.
- `MPC_RMU0_3DLUT_*` controls for 3D LUT mode, index, data, 30-bit data, read/write control, normalization factor, and output offsets.
- `MPC_RMU1_SHAPER_*`, `MPC_RMU1_SHAPER_RAMA_*`, `MPC_RMU1_SHAPER_RAMB_*`, and `MPC_RMU1_3DLUT_*`, mirroring the RMU0 shaper/3DLUT field layout for RMU1.
- `DC_PERFMON22_*` and `DC_PERFMON23_*`, covering perf counter source selection, enable/clear/status bits, test/debug fields, and low/high counter value fields.
- `AFMT5_AFMT_*`, defining HDMI audio formatter packet, channel-status, CRC, ramp, infoframe, interrupt/status, source-control, and memory-power fields.
- `VPG9_VPG_*`, defining generic packet, GSP frame/immediate update, generic status, memory power, ISRC, and MPEG info packet fields.
- `DME9_DME_*`, defining DME enable, stream number, pixel encoding/depth, component depth, source select, memory power, and force-on controls.
- `HPO_TOP_*` and `DP_STREAM_MAPPER_CONTROL*`, defining HPO clock-gating/hardware-control fields and DP stream-link target fields.
- `ABM0_*`, `ABM1_*`, `ABM2_*`, and the beginning of `ABM3_*`, defining backlight PWM levels, ABM enable/update controls, ACE slope/threshold fields, histogram/luma-statistics sample/readout fields, and master/update locks.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver control flow indirectly when included by DCN 3.1.4 code and passed to register access helper macros.

The typical consuming flow is:

1. DCN 3.1.4 code includes this header with the matching offset header.
2. Register-list macros expand `SR`, `SRI`, `SF`, `ABM_SF`, `HWS_SF`, or related token-pasting helpers into register addresses plus field shift/mask tables.
3. Runtime helpers such as `REG_SET`, `REG_UPDATE`, `REG_GET`, and `REG_WAIT` use the generated shift/mask constants to pack or extract field values.
4. The resulting MMIO operations program hardware blocks such as MPC RMU shaper/3DLUT, HPO stream output, HDMI packet/audio formatting, performance counters, and ABM/backlight processing.

Incorrect constants here do not alter C branching directly, but they can make later branches observe wrong hardware state or program the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants are compile-time data for field packing and extraction in MMIO registers.
- Consumer-visible state includes RMU shaper LUT region layout, 3D LUT RAM selection/read/write/data state, display performance counter configuration/results, HDMI AFMT packet/audio/status state, VPG generic packet scheduling, DME stream format controls, HPO clock and IO enable state, DP stream mapper routing, and ABM/PWM/ACE/histogram/luma-statistics state.
- Several fields are synchronization or double-buffering controls, including lock bits, update-pending bits, missed-frame clear bits, readback double-buffer enables, frame-start update selectors, and master-lock ignore bits.
- Many ABM histogram and result registers are full 32-bit fields; consumers should treat those as hardware-produced statistics rather than normal writable configuration fields unless the relevant block documentation says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` include `dcn_3_1_4_sh_mask.h` with the matching `dcn_3_1_4_offset.h`.
- The offset companion `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h` supplies register offsets/base indexes; this chunk supplies only bit positions and masks.
- MPC RMU shaper/3DLUT fields are consumed through MPC register field lists in files such as `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn30/dcn30_mpc.h` and implemented by MPC register-access code.
- ABM fields are consumed through ABM register and mask lists in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h` and ABM LCD programming code.
- HPO and DP stream mapper fields are consumed by HPO stream encoder and hardware sequencing code, including `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_stream_encoder.*` and DCN resource/hwseq tables.
- The register access macro layer supplies the actual read/modify/write semantics; this header only provides constants used by that layer.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently update the wrong hardware bits while still compiling cleanly.
- Shift and mask pairs must remain aligned by exact macro name. Token-pasting consumers rely on names such as `MPC_RMU0_3DLUT_MODE__MPC_RMU_3DLUT_MODE__SHIFT` and the corresponding `_MASK`.
- Repeated instance blocks are intentionally near-identical. RMU0/RMU1 and ABM0/ABM1/ABM2/ABM3 must preserve instance prefixes even when field names inside the register use shared names such as `ABM1_*`.
- Packed shaper region registers have a regular two-region layout: lower region LUT offset at shift `0x0`, lower segment count at `0xc`, upper region LUT offset at `0x10`, and upper segment count at `0x1c`. Any deviation needs hardware-source justification.
- Lock/update fields at high bits, especially bit 31 masks, are risky because writing them in the wrong sequence can interact with double-buffered register updates or block-level master locks.
- Full-width result fields such as perf counter values, histogram bin results, and packet data should not be narrowed by generated tooling or typed wrappers.
- The requested chunk boundaries are not semantic boundaries. Local validators must account for the start and end partial registers before reporting missing pairs.

## Unresolved Cross-Chunk References

- Lines before 59002 contain the start of `MPC_RMU0_SHAPER_RAMA_REGION_18_19`, including its comment and shift definitions plus the first mask in that register group.
- Lines after 61509 contain the remaining masks for `ABM3_DC_ABM1_ACE_THRES_34`, followed by the rest of the ABM3 block and later generated register-field definitions.
- The matching offset macros, absolute MMIO base tables, and register-list definitions are outside this chunk, so absolute addresses cannot be resolved from this slice alone.
- Hardware access ordering, allowed field values, and read-versus-write restrictions are defined by consumers and hardware documentation outside this generated shift/mask slice.
- The generation source for this ASIC register database is not visible in the chunk, so apparent repetitions, naming asymmetries, and legacy field names should be treated as generated hardware contract unless cross-checked against that source.


### chunk_c8eab9c44086_0026 lines 61510-61832

# Chunk Research: chunk_c8eab9c44086_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 61510-61832

## Scope

This chunk is the tail of the generated AMD DCN 3.1.4 shift/mask register-field header. It contains only preprocessor constants and comments; there are no C functions, structs, global variables, inline helpers, or runtime statements in this range.

The range starts in the middle of `ABM3_DC_ABM1_ACE_THRES_34` mask definitions, continues through the remaining ABM3 ABM1 ACE/HG/LS/HGLS/backlight fields, then defines DPIA MU RBBMIF timeout/status fields and HDA Azalia controller/endpoint immediate command fields. The chunk ends with the file's closing `#endif`.

## APIs And Data Defined

The exposed API is a set of `#define` symbols whose names encode register names and hardware bit fields. Each field normally has:

- `...__FIELD__SHIFT`: bit position used when extracting or composing the field.
- `...__FIELD_MASK`: mask used to isolate the field in the register value.

The ABM3 ABM1 portion covers:

- Tail masks for `ABM3_DC_ABM1_ACE_THRES_34`, including ACE master-lock ignore, double-buffer readback, update-pending, and lock bits.
- `ABM3_DC_ABM1_ACE_CNTL_MISC` missed-frame status and clear bits for ACE register writes.
- `ABM3_DC_ABM1_HGLS_REG_READ_PROGRESS` in-progress, missed-frame, and clear bits for HG, LS, and BL register reads.
- `ABM3_DC_ABM1_HG_MISC_CTRL` histogram control fields: bin-count selection, VMAX/fine-mode/bin-width controls, overscan pixel processing, HGLS double-buffer readback, frame-start display selection, update-at-frame-start, master-lock ignore, update-pending, and HGLS lock.
- LS readback/result fields for sum of luma, raw and filtered min/max luma, pixel count, sum-of-luma MSBs, min/max pixel-value thresholds, and min/max pixel-value counts.
- HG/LS sample-rate controls, including enable, frame-counter reset, frame-count value, initial count value on reset, and shared HGLS lock bit.
- HG histogram bin shift flag/index registers and `ABM3_DC_ABM1_HG_RESULT_1` through `ABM3_DC_ABM1_HG_RESULT_24`, all represented as full 32-bit result words.
- `ABM3_DC_ABM1_BL_MASTER_LOCK`, a bit-31 backlight master-lock field.

The DPIA MU portion covers:

- `DPIA_MU_RBBMIF_TIMEOUT_CTRL`: 20-bit timeout delay and upper timeout hold fields.
- `DPIA_MU_RBBMIF_TIMEOUT_CTRL2`: timeout disable bit.
- `DPIA_MU_RBBMIF_STATUS`: invalid-access flag/type/address, timeout readback status, and invalid-access status clear.

The Azalia/HDA controller and endpoint portion covers:

- CORB fields for write/read pointers, read-pointer reset, DMA engine enable, memory-error interrupt enable/status, and CORB size/capability.
- RIRB fields for lower/upper base addresses, write-pointer reset, response interrupt count, DMA enable, response interrupt/overrun controls, status bits, and RIRB size/capability.
- Immediate command output/input/status fields for codec address, verb/payload, data/index aliases, response readback, busy, and result-valid bits.
- DMA position buffer lower/upper base address fields, including enable and unimplemented low bits.
- Endpoint aliases for output and input immediate command data/index registers.

Full-register fields use masks such as `0xFFFFFFFFL`. Narrow fields use masks consistent with their shift and width, such as `0x00FFFFFFL` for 24-bit counters, `0x000003FFL`/`0x03FF0000L` for 10-bit luma values, and `0x80000000L` for bit-31 lock/reset/clear flags.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is the generated header order:

1. Finish the visible ABM3 ABM1 register-field definitions.
2. Switch address-block comments to `dce_dpia_dpia_mu0_dpiadec` and define DPIA MU timeout/status field constants.
3. Switch to `dce_dc_hda_azcontroller_azdec` and define HDA CORB/RIRB/immediate-command/DMA-position field constants.
4. Define minimal endpoint and input-endpoint immediate-command aliases.
5. Close the header guard with `#endif`.

External driver code supplies the actual control flow by including this header, reading or writing the matching MMIO registers, and applying these masks/shifts through AMD register helper macros.

## State And Data Effects

This chunk has no storage and mutates no software state directly. It describes hardware state that other DCN 3.1.4 code may read or write:

- ABM3 ABM1 ACE/HGLS state for adaptive brightness/backlight control, histogram and luma statistic collection, double-buffer update status, missed-frame reporting, and register locking.
- DPIA MU RBBMIF state for invalid register accesses and timeout handling.
- HDA Azalia controller state for command/output rings, response/input rings, immediate codec commands, immediate responses, and DMA position buffer configuration.

Correctness of these constants affects every consumer that composes register writes or decodes register readbacks for these blocks. The constants themselves are compile-time substitutions only.

## Dependencies

This chunk depends on generated companion register-address headers and AMD display register-access infrastructure:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h` provides matching `reg...` address and `..._BASE_IDX` constants for the registers named here.
- DCN 3.1.4 display code includes this header together with the offset header, including `display/dmub/src/dmub_dcn314.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dc/resource/dcn314/dcn314_resource.c`.
- Register helper macros outside this file combine the address constants with these `_SHIFT` and `_MASK` definitions.
- The field layouts depend on the DCN 3.1.4 hardware register specification for ABM3, DPIA MU, and HDA/Azalia blocks.

There are no local includes, conditionals, or macro expansions visible in this slice beyond simple object-like `#define` directives.

## Risks And Invariants

- The chunk starts mid-register: the `ABM3_DC_ABM1_ACE_THRES_34` shift definitions and earlier masks are outside this range. A reader needs the previous chunk for the complete field list.
- The chunk ends at the file guard close. Any missing or malformed `#endif` would affect the entire generated header, but the visible closing directive is present.
- Shift/mask pairs must remain numerically consistent. For example, bit-31 fields use shift `0x1f` and mask `0x80000000L`, while the 24-bit LS counters use `0x00FFFFFFL`.
- Several HDA logical registers share the same address in the offset header but expose different byte/bit views here, such as CORB control/status/size and RIRB control/status/size. Consumers must use the correct field names for the intended register view.
- Repeated full-width fields, especially `ABM3_DC_ABM1_HG_RESULT_1` through `_24`, are easy to mistype. Such mistakes would compile because these are only macros, but they would decode or program the wrong hardware field.
- `0xFFFFFFFFL` and `0x80000000L` are signed `long` literals on some C ABIs. Consumers should treat them as register bit patterns in unsigned integer contexts.
- Clear/status bits such as missed-frame clear and invalid-access status clear likely have hardware side effects when written. This header does not express write-one-to-clear or ordering requirements; those must be handled by callers and hardware docs.

## Unresolved Cross-Chunk References

- The beginning of `ABM3_DC_ABM1_ACE_THRES_34` is before line 61510, so the full threshold register field contract is not visible here.
- Earlier ABM3 ABM1 ACE threshold, slope, and control fields are outside this chunk and are needed to understand the full ACE programming sequence.
- The companion offset definitions are outside this chunk; they are required to map these masks/shifts to concrete register addresses and base indices.
- Runtime users of these symbols are outside this header slice, so locking protocols, polling loops, register write ordering, and side-effect handling cannot be confirmed here.
- Similar definitions in other DCN generation headers suggest repeated hardware schemas, but cross-version compatibility is not established by this chunk alone.

