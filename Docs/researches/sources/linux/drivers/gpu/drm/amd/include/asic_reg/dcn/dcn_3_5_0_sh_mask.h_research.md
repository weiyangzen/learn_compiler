# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_980a5987fef5_0001: lines 1-2228
- chunk_04d472862bb9_0002: lines 2229-4430
- chunk_1936ca19825f_0003: lines 4431-6601
- chunk_ce26dc7f4225_0004: lines 6602-8820
- chunk_f14ba0f310b5_0005: lines 8821-11039
- chunk_e2c5ad5c8546_0006: lines 11040-13259
- chunk_2027e20d90d3_0007: lines 13260-15478
- chunk_e1c92bb37ff1_0008: lines 15479-17699
- chunk_65d769bb23ec_0009: lines 17700-19918
- chunk_bd36e7b3beba_0010: lines 19919-22136
- chunk_cb5f4afa34b1_0011: lines 22137-24355
- chunk_b99677e9a703_0012: lines 24356-26573
- chunk_425e6a77185d_0013: lines 26574-28795
- chunk_21ec59b67af7_0014: lines 28796-31013
- chunk_fb7d7f628d2f_0015: lines 31014-33232
- chunk_f2111a3b4d6f_0016: lines 33233-35450
- chunk_0d78714783d2_0017: lines 35451-37671
- chunk_46d6c64d6d52_0018: lines 37672-39891
- chunk_8b29db63af91_0019: lines 39892-42110
- chunk_a1e9f1281618_0020: lines 42111-44328
- chunk_a748166fe6f1_0021: lines 44329-46547
- chunk_f8218853ca40_0022: lines 46548-48865
- chunk_6831c283ddc5_0023: lines 48866-51087
- chunk_c3ad7d03d138_0024: lines 51088-53440
- chunk_23ce95e2a200_0025: lines 53441-53485

## Synthesized Findings

### chunk_980a5987fef5_0001 lines 1-2228

# Chunk Research: chunk_980a5987fef5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 1-2228

## Scope

This chunk is the opening slice of the generated DCN 3.5.0 shift/mask header. It contains the AMD MIT-style license, opens the `_dcn_3_5_0_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for early HDA/Azalia display-audio register groups.

The range is data-only C preprocessor content. It contains no functions, structs, enums, typedefs, inline helpers, executable statements, or direct register accesses. The visible definitions cover AZ controller ring-buffer/command fields, codec pin-control sink-identification fields, audio CRC channel fields, per-stream Azalia FIFO/latency fields for streams 0-15, and repeated AZF0 endpoint codec/converter/pin-control fields for endpoints 0-2 plus the first part of endpoint 3. The chunk ends at `AZF0ENDPOINT3_AZALIA_F0_PIN_CONTROL_CODEC_CS_OVERRIDE_2__IEC_60958_CS_SAMPLING_FREQUENCY_OVRRD_EN_MASK`; endpoint 3 continues after this range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk has 2,203 `#define` lines: 1,101 `__SHIFT` constants, 1,101 `_MASK` constants, and the include-guard definition.
- It defines 419 unique register names in the requested range. Each field normally has a pair of constants: a bit position such as `0x8` or `0x1f`, and a mask such as `0x0000FF00L`, `0x80000000L`, or `0xFFFFFFFFL`.
- `AZCONTROLLER0_*` macros describe HDA controller CORB/RIRB queue pointers, DMA enable/status bits, immediate command/response fields, and DMA position-buffer base-address fields.
- `AZALIA_F2_CODEC_PIN_CONTROL_*` and `SINK_DESCRIPTION0` through `SINK_DESCRIPTION17` expose sink manufacturer/product IDs, sink description length, port IDs, and one-byte sink-description slots.
- `AZALIA_INPUT_CRC{0,1}_CHANNEL{0-7}` and `AZALIA_CRC{0,1}_CHANNEL{0-7}` expose 32-bit CRC result fields for audio input/output channel groups.
- `AZF0STREAM0` through `AZF0STREAM15` repeat the same 14 field macros per stream: FIFO minimum/maximum size, maximum latency support, latency counter reset, worst-case latency count, cumulative latency count, and cumulative request count.
- `AZF0ENDPOINT0`, `AZF0ENDPOINT1`, and `AZF0ENDPOINT2` each contribute a full visible endpoint block of 470 macros in this chunk. These include converter widget capabilities, converter format and stream/channel IDs, digital converter control, stream format/rate support, stripe/ramp/GTC fields, pin widget and pin capability fields, unsolicited response, pin sense, speaker/channel allocation, audio descriptors 0-13, multichannel controls, lipsync/HBR, sink info, hot-plug/audio enable status, format-change interrupts, IEC 60958 channel-status override fields, and related status fields.
- `AZF0ENDPOINT3` contributes 394 macros before the line-range cutoff, ending within the IEC 60958 channel-status override sequence.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by compile-time token-pasting helpers in DCN 3.5 display code.

The typical consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` for register offsets and this `dcn_3_5_0_sh_mask.h` for field positions and masks.
2. Register-table macros pass a register token and field token to helpers such as `SF(...)`, `FD_MASK(...)`, and `FD_SHIFT(...)`.
3. Token pasting forms names like `AZF0ENDPOINT0_AZALIA_F0_CODEC_ENDPOINT_INDEX__AZALIA_ENDPOINT_REG_INDEX_MASK` or `...__SHIFT`.
4. The resulting constants initialize shift/mask tables used by MMIO read-modify-write helpers.

For example, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header and initializes audio shift/mask data through `DCE120_AUD_COMMON_MASK_SH_LIST(__SHIFT)` and `DCE120_AUD_COMMON_MASK_SH_LIST(_MASK)`. `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` also includes this header and initializes DMUB register masks and shifts with `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)`.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants become compile-time data used by register accessors to isolate, extract, or update specific hardware fields.
- Consumer-visible state affected by these constants includes HDA/Azalia command and response rings, immediate codec command status, DMA position buffers, stream FIFO sizing and latency counters, audio CRC values, endpoint codec capability reporting, audio stream format, channel assignment, speaker allocation, sink metadata, hot-plug/audio enable state, format-change status, lipsync/HBR state, and IEC 60958 channel-status overrides.
- Full-width fields use `0xFFFFFFFFL` masks with shift `0x0`; byte/nibble/bit fields use narrower masks. Consumers are expected to combine these masks with shifts rather than reinterpret them as standalone values.
- The repeated endpoint and stream blocks encode instance-specific state through the macro prefix. Reusing endpoint 0 field constants for another endpoint would compile in some table shapes but could bind the wrong hardware register or field.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; field masks in this chunk are meaningful only when paired with the correct register offsets.
- Direct DCN 3.5 consumers include:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`
- Helper macros outside this chunk define the token-pasting contract, including `BASE(...)`, `SF(...)`, `FD_MASK(...)`, `FD_SHIFT(...)`, `REG_OFFSET_EXP(...)`, and register-list macros such as `AUD_COMMON_MASK_SH_LIST_BASE(...)` and `DMUB_DCN35_FIELDS()`.
- Semantic enum values for some audio codec fields are declared outside this header, including generated SoC enum material such as `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`.
- The actual MMIO update behavior lives in AMD display register helper code and audio/DMUB/resource implementations, not in this generated mask header.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently update the wrong hardware bit while preserving C compilation.
- Every field in this chunk is represented as a `SHIFT`/`MASK` pair. Pairing must remain exact; changing a field name in only one of the two macros breaks token-pasting consumers.
- Numeric suffixes in repeated stream and endpoint prefixes are semantic instance IDs, not cosmetic text. Copy/paste drift between `AZF0STREAM0` through `AZF0STREAM15` or `AZF0ENDPOINT0` through later endpoint blocks can corrupt per-instance audio programming.
- Full-width masks and zero shifts are intentional for 32-bit data/result fields; validators should not treat repeated `0xFFFFFFFFL` masks as suspicious by default.
- Several fields intentionally use sparse or high-bit masks, such as `AUDIO_ENABLED` at bit 31 and IEC 60958 override-enable bits. Any conversion to smaller integer types or signed arithmetic would be risky.
- This line range opens but does not close the include guard. It is not a standalone compilable header fragment.
- The chunk boundary cuts through a repeated endpoint block. Local completeness checks will report `AZF0ENDPOINT3` as incomplete unless they account for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2228 contain the remainder of `AZF0ENDPOINT3`, later endpoint blocks, other DCN 3.5 shift/mask families, and the final `#endif`.
- `AZF0ENDPOINT4` and later endpoint definitions are outside this chunk; endpoint-count assumptions cannot be finalized from this range alone.
- Some related indexed endpoint and stream register fields appear much later in this same header, including `AZF0ENDPOINT*_AZALIA_F0_CODEC_ENDPOINT_INDEX/DATA` and `AZF0STREAM*_AZALIA_STREAM_INDEX/DATA`; they are not visible in this chunk except through consumer references.
- The matching register offsets and base-index values are in `dcn_3_5_0_offset.h`, outside this chunk.
- Runtime call paths that program the audio controller, endpoint codec state, and DMUB/audio tables are outside the chunk, so this report can identify field surfaces but not all conditions under which each field is written.


### chunk_04d472862bb9_0002 lines 2229-4430

# Chunk Research: chunk_04d472862bb9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 2229-4430

## Scope

This chunk is a data-only slice of the generated DCN 3.5 register shift/mask header. It contains Azalia/HDA display-audio endpoint bitfield constants under `AZF0ENDPOINT*` and `AZF0INPUTENDPOINT*` prefixes.

The requested range covers the tail of output endpoint 3, all visible output endpoints 4 through 7, all of input endpoint 0, and the opening `AUDIO_WIDGET_CAPABILITIES` shift fields for input endpoint 1. It contains no functions, structs, enums, inline helpers, executable code, include guards, or register offsets.

There are 2,202 visible `#define` lines in this range: 1,108 `__SHIFT` macros and 1,094 `_MASK` macros. The shift/mask count mismatch is caused by the chunk ending after the 14 shift definitions for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES`, before the matching masks.

## APIs And Data Defined

- The public API is a macro set named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the bit position of a field inside an indexed Azalia codec register.
- `_MASK` macros define the already-positioned 32-bit field mask, usually with an `L` suffix.
- The visible prefixes are `AZF0ENDPOINT3`, `AZF0ENDPOINT4`, `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0`, and `AZF0INPUTENDPOINT1`.

Major visible register groups:

- `AZF0ENDPOINT3`: continuation of the endpoint 3 output pin block. Visible definitions cover IEC 60958 channel-status overrides 3-8, pin association info, digital output status, LPIB snapshot/value/timer fields, coding type, format-change status and response fields, wireless display identification, remote keepalive, audio enable status, and enabled/disabled/format-changed interrupt status fields.
- `AZF0ENDPOINT4` through `AZF0ENDPOINT7`: four repeated output endpoint blocks. Each block includes converter widget capabilities, converter format, channel/stream ID, digital converter controls, stream-format and size/rate capabilities, stripe/ramp/GTC controls and counters, pin widget capabilities, pin capabilities, unsolicited response, pin sense, widget control, channel speaker allocation, audio descriptors 0-13, multichannel enable groups, lipsync and HBR response, sink info 0-8, hot-plug control, forced unsolicited response, configuration defaults, multichannel mode, IEC 60958 channel-status overrides 0-8, association info, digital output status, LPIB fields, coding type, format-change fields, wireless-display identification, remote keepalive, and audio interrupt status.
- `AZF0INPUTENDPOINT0`: complete input endpoint 0 definitions. The converter side includes input converter widget capabilities, converter format, channel/stream ID, digital converter controls, stream formats, and supported size/rates. The input pin side includes pin widget and capability fields, unsolicited response, input pin sense, input widget control, multichannel enable groups 0-7, HBR response, channel allocation, hot-plug control, forced unsolicited response, configuration defaults, LPIB fields, input status/control, and audio infoframe fields.
- `AZF0INPUTENDPOINT1`: partial start of input endpoint 1. Only the 14 shift definitions for input converter `AUDIO_WIDGET_CAPABILITIES` are in this chunk; masks and later input endpoint 1 fields continue after the range.

## Control Flow

There is no direct runtime control flow. This header contributes compile-time constants that later DCN 3.5 display code uses through register access helpers.

The typical consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` and `dcn_3_5_0_sh_mask.h`.
2. Register helper macros bind an Azalia indexed-register name to its `ixAZF0...` offset and bind fields to matching `__SHIFT` and `_MASK` constants.
3. MMIO or indexed-register helpers read, write, or update a hardware register field by combining the offset, mask, and shift.
4. Hardware behavior changes or status is decoded for display audio stream setup, endpoint pin control, hot-plug and unsolicited responses, channel allocation, HBR, LPIB snapshots, infoframes, and interrupt/status handling.

The chunk therefore affects control flow indirectly. A bad field macro can make otherwise valid runtime code branch on the wrong status bit, acknowledge the wrong interrupt, enable the wrong audio path, or program the wrong endpoint-local field.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes by itself.
- Its constants describe hardware-visible state in AMD DCN 3.5 Azalia/HDA display-audio indexed registers.
- Consumer writes can affect converter format, stream and channel IDs, digital converter flags, channel-status override bytes, GTC embedding, pin widget enablement, channel speaker allocation, audio descriptor data, multichannel lane enables/mutes/channel IDs, hot-plug audio enablement, forced unsolicited response payloads, configuration defaults, remote keepalive, and interrupt masks.
- Consumer reads can observe pin sense, sink information, LPIB snapshots, GTC counter deltas, digital output status, format-change reasons/responses, audio enable status, interrupt flags/types, input activity, channel layout, and infoframe validity/data.
- Repeated endpoint blocks intentionally expose the same field layout under different endpoint prefixes. The endpoint prefix selects the hardware instance; the field suffix describes the register bit shape.
- Masks are pre-shifted. Callers must not treat values such as `0x0000FF00L` or `0x80000000L` as unshifted field widths.

## Dependencies

- Direct include consumers in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`. It supplies the `ixAZF0...` indexed-register offsets and endpoint index/data register addresses corresponding to these shift/mask definitions.
- Consumers depend on AMD display register helper conventions that paste register and field names into exact `*_MASK` and `*__SHIFT` identifiers.
- The field semantics are the Azalia/HDA display-audio endpoint model: output and input codec endpoints, converter widgets, pin widgets, IEC 60958 channel status, HDMI/DP audio descriptors and infoframes, HBR audio, unsolicited responses, hot-plug state, and link-position buffer snapshots.
- Neighboring ASIC headers such as other `dcn_*_sh_mask.h` and older `dce_*_sh_mask.h` files carry similar Azalia layouts, but this file is the DCN 3.5 contract.

## Risks And Invariants

- Exact generated-register fidelity is the primary invariant. A numeric typo in a shift or mask can silently corrupt MMIO/indexed-register access while still compiling cleanly.
- Macro spelling is part of the ABI between generated headers and register helper macros. Endpoint number, register name, field name, double-underscore separator, and suffix must remain exact.
- Shift/mask pairs must agree. Single-bit high fields such as bit `0x1f` must pair with masks like `0x80000000L`; multi-bit fields must cover the correct width at the shifted position.
- Repeated endpoint blocks must remain instance-consistent. Accidentally copying an `AZF0ENDPOINT6` definition into the endpoint 7 block, or an input endpoint field into an output endpoint block, would target the wrong hardware endpoint.
- Some registers intentionally expose full-register masks such as `0xFFFFFFFFL`; others are sparse flags or packed nibble/byte fields. Width should be validated against the hardware register source, not inferred from neighboring fields.
- Status, interrupt, acknowledge, force, lock, and clear-like fields are side-effect sensitive in consumers. This header names bit positions but does not encode read-only, write-one-to-clear, or legal-value behavior.
- The chunk boundary is not a complete semantic unit. Endpoint 3 begins earlier in the file, and input endpoint 1 continues after this range.
- Manual edits are high risk unless regenerated from the authoritative register database and checked against `dcn_3_5_0_offset.h`.

## Unresolved Cross-Chunk References

- Earlier lines contain the beginning of output endpoint 3, including its converter blocks, pin capability/control blocks, audio descriptors, sink info, multichannel enable groups, multichannel mode, and channel-status overrides 0-2.
- Lines after 4430 contain the matching masks for `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` and the rest of input endpoint 1.
- The include guard, license/header comments, top-level Azalia controller registers, earlier endpoint definitions, later input endpoints, and closing `#endif` are outside this range.
- Absolute register addresses and indexed endpoint index/data registers are outside this chunk in `dcn_3_5_0_offset.h`.
- Runtime call sites that decide when to program or read these fields are outside this generated header; this chunk exposes the field API but not the policy for audio setup, hot-plug, interrupt handling, or stream routing.


### chunk_1936ca19825f_0003 lines 4431-6601

# Chunk Research: chunk_1936ca19825f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 4431-6601

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It defines C preprocessor constants for register bitfield positions (`__SHIFT`) and bitfield masks (`_MASK`) used by AMD display and audio register access code.

The range is data-only preprocessor content. It contains no functions, structs, enums, executable statements, or include-guard boundaries. It starts in the middle of the `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` field list, covers the rest of Azalia input endpoints 1 through 7, covers HDMI/DP-style audio descriptor fields, and then moves into DCCG clocking, DTO, gate-control, time-base, performance monitor, and OTG pixel-rate bitfields. It ends mid-register in `OTG1_PIXEL_RATE_CNTL`, after the `DPDTO1_ENABLE_STATUS_MASK` definition.

## APIs And Data Defined

- The public API surface is the set of `#define` macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the starting bit position for a field. `*_MASK` macros encode the field mask as a 32-bit hexadecimal value with an `L` suffix.
- These macros are intended to be paired with matching register offset macros from `dcn_3_5_0_offset.h` and consumed by AMD display register helper macros that pack, mask, update, or decode MMIO register fields.
- The Azalia input endpoint block repeats a common register shape for endpoints 1-7. Endpoint 1 is partial because its first `AUDIO_WIDGET_CAPABILITIES` shifts are in the previous chunk; endpoints 2-7 are complete within this chunk.
- Audio descriptor macros cover `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`, each exposing `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, `DESCRIPTOR_BYTE_2`, and `SUPPORTED_FREQUENCIES_STEREO` fields.
- Immediate-command macros expose write fields for `AZENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_OUTPUT_INTERFACE_{DATA,INDEX}` and `AZINPUTENDPOINT0_AZENDPOINT_IMMEDIATE_COMMAND_INPUT_INTERFACE_{DATA,INDEX}`.
- DCCG/display-clock macros cover PHY PLL pixel-clock resync controls, DP DTO DBUF enables, DSCCLK DTO phase/modulo parameters, DPREFCLK/REFCLK/SOCCLK/DISPCLK/SYMCLK clock-gating turn-on/off delays, DCCG gate-disable controls, stream/symbol/DTB clock source selection and enables, perfmon enable/run/mode fields, display sleep/time-base controls, and pixel-rate DTO controls.
- The chunk includes the start of per-OTG pixel-rate fields for `OTG0_PIXEL_RATE_CNTL`, `DP_DTO0_PHASE`, `DP_DTO0_MODULO`, `OTG0_PHYPLL_PIXEL_RATE_CNTL`, and the first part of `OTG1_PIXEL_RATE_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through call sites that select or update hardware fields.

Typical consuming flow:

1. DCN 3.5.0 display code includes this header and the matching offset header.
2. Register-table macros paste symbolic register and field names into `mm<REGISTER>`, `<REGISTER>__<FIELD>__SHIFT`, and `<REGISTER>__<FIELD>_MASK`.
3. Helpers build masked values, commonly by shifting a value by the `__SHIFT` amount and applying the `_MASK`.
4. MMIO helpers write or update the register field, causing hardware-side effects in audio endpoint configuration, unsolicited-response reporting, clock source selection, gate control, DTO programming, perf monitoring, or OTG pixel-rate control.

Because this is a generated bitfield contract, incorrect values do not create local C control-flow bugs; they route later read-modify-write operations to the wrong bit positions.

## State And Data Effects

- The chunk has no mutable program state and performs no I/O.
- Its constants describe hardware register layout. Consumers use them to mutate hardware state via MMIO.
- Audio endpoint state affected by consumers includes converter stream format, stream/channel ID routing, digital converter flags, supported formats/rates, pin widget capabilities, pin sensing, unsolicited response configuration, multichannel enable/mute/channel IDs, HBR enable/capability reporting, hot-plug audio enable, LPIB snapshots, input status, and audio infoframe fields.
- Audio descriptor state affected by consumers includes maximum channel count and supported sample-frequency bytes used for audio capability reporting.
- Clocking and DCCG state affected by consumers includes PHY PLL pixel-clock resync, deep-color DTO status/control fields, DP DTO DBUF enables, DSC clock DTO parameters, reference clock source selection, DCCG deep-sleep/GTC DTO values, symbol and DTB clock enables, root/local gate-disable bits, clock-gating timing delays, time-base divisors, and performance counter selection/enables.
- OTG/DTO state affected by consumers includes pixel-rate source selection, DTBCLK/DP DTO enables, DTO enable statuses, add/drop pixel controls, pipe DTO source selection, DIO FIFO error fields, DP DTO0 phase/modulo, and OTG0 PHY PLL pixel-rate source selection.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; it supplies register offsets and base indexes for the symbolic registers named here.
- Consumers are expected in AMD DCN 3.5 display, audio, clock, DCCG, and resource code through generated register tables and helper macros such as field-update/read helpers. This chunk alone does not identify every call site.
- Azalia/HDA audio behavior depends on the larger display-audio implementation and on hardware codec verb handling; this header only defines field locations.
- DCCG and OTG pixel-rate behavior depends on clock-manager and display-clock code that computes DTO phase/modulo values and selects valid clock sources.
- Register field meanings are tied to AMD's generated ASIC register database. The generator/source database is not present in this chunk.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers depend on the register and field names matching the generated table shape.
- Each `__SHIFT` value must correspond to its companion `_MASK`. A wrong shift or mask can silently corrupt adjacent fields during read-modify-write operations.
- Repeated Azalia endpoint blocks should remain structurally consistent across endpoints, except where the chunk boundary cuts endpoint 1. Copying a field from the wrong endpoint number would compile but program the wrong register table entry.
- Several masks intentionally cover multi-bit fields, such as channel IDs, channel allocation, configuration defaults, clock source selections, perfmon OTG selection, time-base divisors, and DIO error counts. A validator must not assume every mask is a single bit.
- Full-width masks such as `0xFFFFFFFFL` are intentional for raw data, LPIB, timer snapshot, DTO, and status readback fields.
- High-bit masks such as `0x80000000L` are used for fields like presence detect, infoframe valid, audio enabled, and DISPCLK change-forward-correction disable. Consumers must use unsigned-safe arithmetic when combining field values.
- DCCG gate-disable and clock-enable fields are hardware-control bits; inversion of enable/disable semantics is a risk at the call-site level even though the macro names are clear.
- The range begins and ends in the middle of logical register groups, so chunk-local completeness checks will falsely flag missing companions for endpoint 1's earlier shifts and `OTG1_PIXEL_RATE_CNTL`'s later masks.

## Unresolved Cross-Chunk References

- Lines before 4431 contain the earlier `AZF0INPUTENDPOINT1_AZALIA_F0_CODEC_INPUT_CONVERTER_PARAMETER_AUDIO_WIDGET_CAPABILITIES` shift definitions and possibly the preceding endpoint 0/1 context.
- Lines after 6601 contain the remaining `OTG1_PIXEL_RATE_CNTL` masks and likely additional OTG/DTO pixel-rate register fields.
- The matching register offsets, base indexes, and instance mappings are outside this chunk in `dcn_3_5_0_offset.h`.
- The generated register database that justifies field widths, reserved bits, and per-ASIC differences is not visible here.
- The implementation code that decides when to program Azalia endpoint fields, DCCG clocking fields, and OTG pixel-rate fields is outside this header slice.


### chunk_ce26dc7f4225_0004 lines 6602-8820

# Chunk Research: chunk_ce26dc7f4225_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 6602-8820

## Scope Summary

This chunk is a generated AMD DCN 3.5.0 register shift/mask header slice. It contains only C preprocessor constants for hardware register bit fields. There are no functions, types, local variables, executable statements, inline helpers, branches, or loops.

The visible API surface is 2,219 `#define` lines: 1,119 `__SHIFT` constants and 1,100 `_MASK` constants. The mismatch is from chunk boundaries: the range starts with the tail masks of `OTG1_PIXEL_RATE_CNTL` and ends after the first three masks of `DISP_INTERRUPT_STATUS_CONTINUE19`.

Major register families covered by this chunk:

- Display clock generation and timing fields: `OTG*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, `OTG*_PHYPLL_PIXEL_RATE_CNTL`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DCCG_*`, `SYMCLK*`, `DSCCLK_DTO_CTRL`, `DTBCLK_DTO*`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `HDMISTREAMCLK0_DTO_PARAM`, and `DENTIST_DISPCLK_CNTL`.
- Audio clock and codec fields: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO*_PHASE`, `DCCG_AUDIO_DTO*_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_*`, and a large `AZALIA_F2_CODEC_*` block for root, function, converter, pin-control, input converter, and input pin registers.
- Performance, power, DMU, timer, and status fields: `DC_PERFMON0/1/2_*`, `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, `DCPG_INTERRUPT_*`, `DC_IP_REQUEST_CNTL`, `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_*`, `DMU_MISC_ALLOW_DS_FORCE`, and `DC_GPU_TIMER_*`.
- Display interrupt status chain fields: `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE19`, with the chunk ending before the `DISP_INTERRUPT_STATUS_CONTINUE19` masks are complete.

The register order is generated hardware-register order, not a software dependency order. Within each complete register group, the generator emits all shift constants first and then all mask constants.

## APIs And Data Surface

The exported surface is a set of macro constants named in the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers combine these with register-address macros from companion generated headers and driver token-pasting helpers. A field update normally clears bits with the `_MASK`, shifts a value by `__SHIFT`, then writes the resulting MMIO value.

Important API groups visible in this chunk:

- `OTG1/2/3_PIXEL_RATE_CNTL` fields expose pixel-rate source selection, DTBCLK DTO enable/status, DP DTO enable/status, add/drop pixel controls, pipe DTO source selection, DIO FIFO error bits, and DIO error count fields. `OTG1` is partial at the start; `OTG2` and `OTG3` are complete.
- `DP_DTO1/2/3_PHASE` and `DP_DTO1/2/3_MODULO` provide full 32-bit phase/modulo fields for DisplayPort DTO programming.
- `OTG1/2/3_PHYPLL_PIXEL_RATE_CNTL` exposes PHY PLL pixel-rate source and pixel-rate PLL source selection.
- DCCG and DPP clock groups expose DPP clock turn-on/off delays, per-DPP DTO phase/modulo values, SYMCLK A-E enable/source selection, soft reset bits for refclk, DVO, audio DTO, DP refclk, AMCLK, and PLL config interfaces, DPPCLK DTO double-buffer controls, DTBCLK DTO phase/modulo values, HDMI stream/char clock controls, gate-disable bits, and dentist DISPCLK divider/change-status fields.
- Audio DTO groups expose audio DTO source selection, DTO selection, 512FBR DTO selection bits, audio DTO phase/module registers, and audio DTBCLK DTO phase/modulo.
- `DCCG_VSYNC_*` groups expose OTG latch values, VSYNC counter enable/reset/select/state fields, and VSYNC counter interrupt enable/ack/mode/polarity/status fields.
- `AZALIA_F2_CODEC_*` groups define HDA/HDMI audio codec data such as vendor/device ID, revision, subordinate node counts, power state, subsystem ID bytes, converter format, channel/stream ID, digital converter controls, stripe control, ramp rate, GTC embedding, widget capabilities, pin sense, default configuration bytes, speaker/channel allocation, audio descriptors, multichannel enable groups, lipsync, HBR, sink-info index/data, channel status, coding type, format-change status, keepalive, input status, and infoframe fields.
- `DC_PERFMON0/1/2_*` groups define performance counter selection/configuration, counter state, perfmon enable/control, current-value interrupt/misc fields, high/low counter values, and current-value low registers.
- `DOMAIN0/1/2/3/16/17/18/19_PG_CONFIG` and matching `_PG_STATUS` groups define power force-on, power gate, desired power state, and PGFSM power status fields for display power domains.
- `DCPG_INTERRUPT_STATUS`, `DCPG_INTERRUPT_STATUS_2`, and `DCPG_INTERRUPT_CONTROL_1` define power-domain interrupt status and mask/control bits.
- `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, and `ZSC_STATUS` define display microcontroller, SMU interrupt, zero-speed clock, and deep-sleep force/status controls.
- `DC_GPU_TIMER_*` groups define timer start positions for v-update/vstartup and timer read control fields.
- `DISP_INTERRUPT_STATUS*` groups expose a chained interrupt summary bitmap across display blocks, including OTG timing interrupts, HUBP/HUBBUB/OPP/OPTC/perfmon interrupts, DMCUB outbound mailbox interrupts, GPIO pad interrupts, DPCS IHC error interrupts, DCPG power-down interrupts, AZ endpoint audio events, and DIGG DP fast-training/video-stream-disable events.

## Control Flow And Programming Model

There is no direct control flow in this header. Runtime behavior is implied by how AMD display code consumes these constants:

1. DCN 3.5 resource, IRQ, DMUB, clock, audio, and power-management code includes this generated shift/mask header with the matching offset header.
2. Driver list macros build per-block `*_shift` and `*_mask` tables by token-pasting register and field names into these generated macro identifiers.
3. Register helpers such as `REG_UPDATE`, `REG_SET`, `REG_READ`, and block-specific wrappers use the tables to update MMIO fields.
4. Hardware then acts on the programmed fields: clocks are enabled or gated, DTO ratios are applied, resets are asserted/deasserted, audio codec state is exposed or updated, power domains change state, counters count, and interrupt status bits are reported.

The chunk contains many control/status/clear-style fields but does not encode access semantics. For example, fields named `*_STATUS`, `*_ACK`, `*_CLEAR`, `*_MASK`, `*_ENABLE`, or `*_INTERRUPT` require consumers to know whether they are read-only, write-one-clear, write-one-set, latched status, or read/write controls from the hardware spec and surrounding driver code.

The display interrupt status groups form an implied chained status walk: each `DISP_INTERRUPT_STATUS_CONTINUE*` register has a continuation bit at bit 31 pointing to the next status register. This chunk includes `DISP_INTERRUPT_STATUS` through the beginning of `DISP_INTERRUPT_STATUS_CONTINUE19`; downstream IRQ service code must interpret the chain consistently with IRQ source metadata.

## State Represented

The macros describe hardware state layout, not software-owned state. The main state categories visible here are:

- Pixel, display, symbol, DSC, HDMI, and audio clock state: DTO phase/modulo values, DTO enable/double-buffer flags, clock source selectors, clock enable bits, gate-disable fields, soft-reset bits, and dentist DISPCLK divider/change state.
- Timing and synchronization state: VSYNC latch values, VSYNC counter enable/reset/selection, counter state, interrupt mode/polarity/ack/status, OTG pixel-rate controls, and GPU timer start/read positions.
- Audio codec state: HDA/Azalia node capabilities, power-state fields, converter format/channel/stream settings, digital converter configuration, pin configuration, pin sense, channel/speaker allocation, multichannel enable state, lipsync/HBR/keepalive settings, sink info, channel status, input status, and infoframe contents.
- Performance monitoring state: perf counter configuration, counter selection, counter state, perfmon enable and sampling controls, current-value interrupt settings, and high/low counter snapshots for perfmon instances 0, 1, and 2.
- Power-management state: domain power force-on/gate controls, desired power state, PGFSM status, DCPG interrupt status/masks, DC IP request, DMU clock deep-sleep flags, SMU interrupt control, and zero-speed clock status.
- Interrupt state: a broad display interrupt summary chain covering OTG events, HUBP/HUBBUB events, DMCUB events, GPIO events, DPCS errors, DCPG power-down, audio endpoint events, and DIGG DP events.

Several fields are full 32-bit data payloads, such as DTO phase/modulo values, codec descriptors, sink-info data, LPIB values, timer reads, and perfmon low counter values. Many others are single-bit control or status fields, with packed multi-bit fields for source selectors, dividers, counters, IDs, channel maps, and capability values.

## Dependencies

Direct dependencies are preprocessor-level:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` include `dcn/dcn_3_5_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` initializes `dccg_shift` and `dccg_mask` with `DCCG_MASK_SH_LIST_DCN35(__SHIFT)` and `DCCG_MASK_SH_LIST_DCN35(_MASK)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.h` defines `DCCG_MASK_SH_LIST_DCN35`, which directly references visible fields such as `DPPCLK_DTO_CTRL__DPPCLK*_DTO_DB_EN`, `DPPCLK0_DTO_PARAM`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, `OTG*_PIXEL_RATE_CNTL`, `DCCG_AUDIO_DTO_SOURCE`, `DENTIST_DISPCLK_CNTL`, and `SYMCLK*`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/pg/dcn35/dcn35_pg_cntl.h` defines power-gate register and mask/shift lists that consume the visible `DOMAIN*_PG_CONFIG`, `DOMAIN*_PG_STATUS`, and `DC_IP_REQUEST_CNTL` fields.
- `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/dcn/irqsrcs_dcn_1_0.h` maps AZ endpoint audio format/enabled/disabled events and DIGG DP events to `DISP_INTERRUPT_STATUS_CONTINUE19` field names visible at the end of this chunk.
- Audio programming paths in `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_audio.c` use the broader Azalia register model. This chunk defines `AZALIA_F2_*` fields, while many common display audio helpers use endpoint or `AZALIA_F0_*` naming; the generated offset and resource mapping decide which node/register variant is used for a specific ASIC path.

The matching generated offset header is required for MMIO addresses. This file supplies only field positions and masks. Enum values for fields such as converter sample rate, bits per sample, stream type, source selectors, power states, divider values, and interrupt source IDs are outside this chunk, with some Azalia-related enums in generated SOC enum headers.

## Risks And Invariants

Key risks:

- Bit layout correctness is critical. A wrong shift or mask can program the wrong clock, reset, power, audio, perfmon, or interrupt bit and lead to display instability, audio failures, missed interrupts, power-gating failures, or bad diagnostics.
- Token spelling is API. Driver field-list macros synthesize names from register and field tokens. Renaming a macro, changing instance digits, or changing suffixes such as `__SHIFT` and `_MASK` breaks table initialization or silently disconnects a field from its consumer.
- The chunk starts and ends inside register groups. Treating the slice as a complete standalone register set would miss the start of `OTG1_PIXEL_RATE_CNTL` and most masks for `DISP_INTERRUPT_STATUS_CONTINUE19`.
- Several complete groups are replicated by instance number, such as `OTG2`/`OTG3`, `DPPCLK0` through `DPPCLK3`, `DTBCLK_DTO0` through `DTBCLK_DTO3`, `SYMCLKA` through `SYMCLKE`, `DC_PERFMON0` through `DC_PERFMON2`, and multiple power domains. Instance-to-instance divergence should be assumed generated and hardware-specific, not hand-edited casually.
- Many registers mix controls with status or acknowledgement bits. Read-modify-write code must avoid accidentally acknowledging interrupts, clearing status, forcing resets, or changing gate controls while updating adjacent fields.
- The field names do not carry width or range validation beyond masks. Callers must ensure values fit the field before shifting, or rely on helpers that mask values correctly.
- Reserved or undocumented semantic values are not described here. The presence of a bit mask does not imply every numeric value is legal or safe.

Useful invariants:

- Complete register groups normally provide one shift and one mask per field.
- Full-width payload fields use `0xFFFFFFFFL`; narrow fields use masks that align with the visible shift.
- Continuation bits in `DISP_INTERRUPT_STATUS*` groups consistently use bit 31 (`0x80000000L`) to point to the next status register.
- Power-domain config groups use a repeated two-field pattern: `DOMAIN_POWER_FORCEON` and `DOMAIN_POWER_GATE`. Matching status groups use `DOMAIN_DESIRED_PWR_STATE` and `DOMAIN_PGFSM_PWR_STATUS`.
- Perfmon instances 0, 1, and 2 follow the same register schema: `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, `PERFMON_CVALUE_INT_MISC`, `PERFMON_CVALUE_LOW`, `PERFMON_HI`, and `PERFMON_LOW`.

## Unresolved Cross-Chunk References

- Lines before 6602 contain the start of `OTG1_PIXEL_RATE_CNTL`, including shifts and earlier masks for pixel-rate source, DTO enable/status, add/drop pixel, and related fields. This chunk contains only the final five masks for that register.
- OTG0 pixel-rate, DP DTO0, PHYPLL0, and related pipe-0 clock fields are outside this chunk; this range covers OTG1 tail plus OTG2 and OTG3.
- Several DCN 3.5 DCCG fields referenced by `DCCG_MASK_SH_LIST_DCN35`, such as `DPPCLK_CTRL`, `PHY*SYMCLK_CLOCK_CNTL`, `DPSTREAMCLK_CNTL`, `OTG_PIXEL_RATE_DIV`, `DTBCLK_P_CNTL`, and later gate-disable registers, are outside this line range.
- `DISP_INTERRUPT_STATUS_CONTINUE19` is incomplete. This chunk has all visible shifts for AZ endpoint format/enabled/disabled events, DIGG DP fast-training, DIGG DP video stream disable, and the continue-to-20 bit, but only masks for endpoint0-2 format-changed events. The remaining masks and `DISP_INTERRUPT_STATUS_CONTINUE20` are in the next chunk.
- The offset/address definitions for every register are outside this file or outside this chunk. This report covers only field positions and masks, not register addresses.
- Runtime call paths for audio programming, DCCG clock programming, power gating, perfmon setup, timer reads, and IRQ handling are outside the chunk. The chunk identifies the available bit-field surface but not every higher-level policy that uses it.
- Semantic enumerations for Azalia converter formats, audio capabilities, DTO source selectors, clock divider values, power states, and interrupt source IDs must be resolved from generated enum headers, hardware documentation, or higher-level AMD display code.


### chunk_f14ba0f310b5_0005 lines 8821-11039

# Chunk Research: chunk_f14ba0f310b5_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 8821-11039

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask register-field header. It contains only C preprocessor constants in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern. It defines no functions, structs, enums, executable statements, or standalone runtime data objects.

The range starts in the mask half of `DISP_INTERRUPT_STATUS_CONTINUE19` and ends in the middle of `DC_PERFMON4_PERFCOUNTER_CNTL`. Complete visible register-field groups cover display interrupt continuation registers, interrupt destination registers, DMCUB/RBBMIF control and fault state, MCIF writeback/MMHUBBUB fields, DC performance monitor 3, Azalia stream index/data fields, and Azalia clock control. Because this is a `*_sh_mask.h` file, the actual MMIO offsets live in the matching `dcn_3_5_0_offset.h` file.

## APIs And Data Defined

- The public API surface is a set of generated macros consumed by token-pasting register helpers. For each field, the header typically provides a bit shift and a bit mask.
- `DISP_INTERRUPT_STATUS_CONTINUE19` through `DISP_INTERRUPT_STATUS_CONTINUE25` expose status bits for Azalia endpoint audio events, DP fast-training/video-stream-disable events, OTG vupdate/vstartup/vready/no-lock/DRR events, DCPG domain power events, DSC perf counters, and DMCUB timer/mailbox/general/fault events.
- `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST2`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, `DSC_INTERRUPT_DEST`, and `HPO_INTERRUPT_DEST` map interrupt sources to destination/routing bits.
- `DC_GPU_TIMER_START_POSITION_*` groups provide 3-bit timer start-position fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY` across display pipes.
- DMCUB/RBBMIF groups include security, timeout, timeout-disable, status, region offset/top/base-address, interrupt enable/ack/status/type, external interrupt, fault-address, mailbox, timer, scratch, GPINT, memory power, and control fields.
- MCIF writeback/MMHUBBUB groups include buffer manager controls/status, pitch, four buffer status/status2 blocks, arbitration, buffer Y/C low and high addresses, buffer resolution, VMID/security, watermarks, warmup setup, clock/power/reset controls, and outstanding counters.
- `DC_PERFMON3_*` defines the full visible perfmon3 counter/control/state/counter-value field set: event selection, counted-value selection, increment/run-enable modes, interrupt enable/status/ack bits, eight counter state slots, control-off selection, and high/low counter-value access.
- `AZF0STREAM0_AZALIA_STREAM_INDEX` through `AZF0STREAM7_AZALIA_STREAM_DATA` define repeated stream register index/data windows, each with an 8-bit indexed-register selector, a write-enable bit, and a 32-bit data payload.
- `AZ_CLOCK_CNTL` exposes Azalia stream/control clock gate disable fields and a `DCIPG_TEST_CLK_SEL` field.
- The final visible group begins `DC_PERFMON4_PERFCOUNTER_CNTL`, but only fields through `PERFCOUNTER_HW_CNTL_SEL_MASK` are inside this chunk.

## Control Flow

There is no direct runtime control flow in this range. The macros affect control flow indirectly through AMD display register helper paths:

1. DCN 3.5 source files include `dcn_3_5_0_offset.h` and this `dcn_3_5_0_sh_mask.h`.
2. Register tables and helper macros paste a register and field name into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
3. Read/write/update helpers use the offset macro from the matching offset header plus the mask/shift macro from this file to isolate or update a hardware field.
4. The resulting MMIO operations configure interrupt routing, acknowledge DMCUB mailbox/GPINT events, program firmware windows, update writeback buffers and MMHUBBUB controls, or read perf counter/audio status fields.

Concrete visible consumers include DCN 3.5 DMUB and IRQ code: `dmub_dcn35.h` lists many DMCUB register and field macros from this range, `dmub_dcn35.c` updates `DMCUB_INTERRUPT_ENABLE__DMCUB_GPINT_IH_INT_EN` and `DMCUB_INTERRUPT_ACK__DMCUB_GPINT_IH_INT_ACK`, and `irq_service_dcn35.c` uses the DMCUB outbox enable/ack fields for `DC_IRQ_SOURCE_DMCUB_OUTBOX`.

## State And Data Effects

- The chunk itself has no storage and mutates no state.
- Consumers use these constants to manipulate hardware state through MMIO fields. A field write can enable or disable interrupts, acknowledge pending events, clear fault state, route interrupts, gate clocks, reset soft blocks, configure DMCUB windows/mailboxes, change writeback buffer state, or control perfmon counting.
- Several fields represent read-only or status-like state from hardware, including interrupt status bits, buffer active/locked/overflow/current-line fields, RBBMIF timeout/status flags, DMCUB fault addresses, memory power state, outstanding counters, and perf counter active/status bits.
- Acknowledgement fields are stateful side-effect fields. Examples in this range include `DMCUB_INTERRUPT_ACK`, `RBBMIF_INT_STATUS__RBBMIF_TIMEOUT_ACK`, DMCUB external interrupt ack, writeback software interrupt ack, and perfmon counter/control-off interrupt ack bits.
- Full-register fields with `0xFFFFFFFFL` masks, such as many DMCUB mailbox pointers, scratch registers, address fields, timer values, Azalia stream data, and perfmon low values, indicate that consumers may read or write the entire 32-bit register value through a named field.

## Dependencies

- The matching offset macros are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies bit positions only, not register addresses.
- DCN 3.5 display code includes this header from `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- Token-pasting helper layers such as `DMUB_SR`, `DMUB_SF`, `IRQ_REG_ENTRY`, `IRQ_REG_ENTRY_DMUB`, `REG_READ`, `REG_WRITE`, and `REG_UPDATE` depend on the exact macro names and on the presence of both shift and mask definitions for requested fields.
- Hardware semantics depend on DCN 3.5.0 generated register metadata outside this header, firmware/DMUB mailbox contracts, interrupt-source mappings, and display block instance counts.
- This chunk is closely coupled to adjacent generated chunks in the same file because it starts and ends inside complete register-field groups.

## Risks And Invariants

- Exact generated values are the primary invariant. Changing a mask or shift can silently write the wrong bitfield while preserving successful compilation.
- Macro names are part of the API. Renaming, changing instance numbers, or changing field spelling breaks token-pasting consumers even if the numeric constant is unchanged.
- Shift/mask pairs must stay consistent. For single-bit fields, `MASK` should match `1 << SHIFT`; for multi-bit fields, the mask width must match the hardware field width. Manual edits to either side are high risk.
- Interrupt continuation registers use bit 31 as a next-status continuation flag in several groups. Misinterpreting these as independent source bits could break interrupt traversal logic.
- Several families are instance-repeated (`OTG0` through `OTG5`, Azalia streams 0-7, writeback buffers 1-4, DMCUB region3 CW0-CW7). Copy/paste or generator errors that shift one instance can route or program the wrong hardware block.
- Some status/ack fields likely have write-one-to-clear or pulse semantics in consumers. Treating them as normal persistent bits can lose interrupts or leave faults uncleared.
- The chunk contains a likely generated duplication around `MCIF_WB_WATERMARK__MCIF_WB_CLI_WATERMARK_MASK__SHIFT` appearing twice in the visible range. Because this is generated hardware metadata, this should be verified against the authoritative register spec before deciding whether it is benign or a generator defect.
- Boundary-local validation will be misleading: line 8821 lacks the earlier `DISP_INTERRUPT_STATUS_CONTINUE19` shifts and initial masks, and line 11039 lacks the remaining `DC_PERFMON4_PERFCOUNTER_CNTL` masks after `PERFCOUNTER_HW_CNTL_SEL_MASK`.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE19` is before this chunk, including the shifts and early masks for audio format-change endpoint fields.
- The remainder of `DC_PERFMON4_PERFCOUNTER_CNTL` and following perfmon4 registers are after this chunk.
- The include guard, license header, and many earlier register-field groups are outside the requested range; the closing `#endif` is also outside it.
- Offset/base-index definitions in `dcn_3_5_0_offset.h` are required to resolve actual MMIO addresses for every register named here.
- The runtime code that programs most interrupt destinations, MCIF writeback fields, MMHUBBUB controls, perfmon counters, and Azalia stream registers is outside this chunk.
- The generated source database or register specification for DCN 3.5.0 is not visible, so reserved bits, access types, reset values, and authoritative field meanings cannot be fully verified from this slice alone.


### chunk_e2c5ad5c8546_0006 lines 11040-13259

# Chunk Research: chunk_e2c5ad5c8546_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 11040-13259

## Scope

This chunk is a generated AMD DCN 3.5 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, types, variables, or executable statements. The visible API is a large set of `#define` names whose structure encodes hardware block, register, field, and whether the constant is a field `__SHIFT` or `_MASK`.

The range starts inside the `DC_PERFMON4_PERFCOUNTER_CNTL` field list, so the first visible entries are masks whose corresponding shifts are in the previous chunk. It ends inside `HUBP1_DCSURF_TILING_CONFIG`, after the first `SW_MODE` mask and before the remaining masks for fields whose shifts are visible here.

## APIs And Data Defined

- Defines 2,220 macros in this line range: 1,108 `__SHIFT` macros and 1,112 `_MASK` macros. The mismatch is boundary-driven: the chunk starts with tail masks for `DC_PERFMON4_PERFCOUNTER_CNTL` and ends before all masks for `HUBP1_DCSURF_TILING_CONFIG`.
- Completes most of `DC_PERFMON4` after the first-register tail, including counter control 2, per-counter state selectors for counters 0-7, perfmon run/control, count-off interrupt fields, current-value interrupt status/ack fields, and high/low read fields.
- Defines a broad Azalia/HD-audio display-audio section: codec endpoint index/data pairs 0-7, controller clock gating, DTO phase/module and forced DTO selection, audio SOCCLK behavior, underflow filler sample, data/BDL/CORB/RIRB/DP DMA controls, global capabilities, stream arbitration, CRC engines, memory power control/status, root/function parameter fields, codec power/reset/subsystem/synchronization controls, GTC group offsets, audio port connectivity override fields, stream index/data pairs 8-15, and input endpoint index/data pairs 0-7.
- Defines `DCHUBBUB` and related hub/bubbub fields for SDPIF configuration and errors, physical VM request behavior, force-IO status, framebuffer/AGP/local-HBM address windows, memory power controls for SDPIF, return path, compbuf, DET, and hubbub memory, CRC capture, DCC statistics, compbuf and DET allocation, debug controls, arbitration outstanding limits, saturation/QoS force, DRAM state, watermark sets A-D, host VM, watermark-change handling, timeout controls, global timer, surface-check address/status registers, VTG0-VTG3 controls, soft reset, clock gating, DCFCLK timing, latency/performance measurement, vline snapshot, control/status, timeout interrupt, FMON, and test debug index/data.
- Defines full `DC_PERFMON5` and full `DC_PERFMON6` perfmon field families with the same layout as `DC_PERFMON4`: counter event/value/inc/run/interrupt selectors, counter-state muxing for eight counters, perfmon state/report/count-off interrupt control, current-value interrupt status/ack, current-value low/high, and perfmon low/high read fields.
- Defines `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15` fields for page table depth/block size, page table base address high/low, start logical page high/low, and end logical page high/low.
- Defines global DCN VM default address and fault-control/status fields, including VM-range protection, fault disable/clear, fault VMID, protection fault, multiple-write fault, and fault address high/low.
- Defines the start of hub pipe instance 0: `HUBP0` surface format, rotation, mirroring, alpha plane, address/tiling config, primary/secondary viewport starts and dimensions for luma/chroma, request-size config for luma/chroma, hubp blank/reset/VTG/TTU/timeout/underflow control, hubp clock control, VMPG config, and DCFCLK/DPPCLK measurement windows.
- Defines `HUBPREQ0` request-side fields for surface pitch, VMID, primary/secondary luma/chroma surface addresses, metadata addresses, TMZ/DCC surface control, flip control and flip interrupt state, in-use and earliest-in-use addresses with VMID, expansion mode, TTU/QoS watermarks, DMDATA VM control, VM aperture, L1 TLB control, blanking/destination/prefetch/vblank/flip/nominal timing parameters, per-line delivery, cursor settings, reference-frequency conversion, DRQ limits, and request memory power control/status.
- Defines `HUBPRET0` return-side fields for DET enable/mode, memory power control/status, read-line control/value/status, and return-side interrupt mask/type/clear/status.
- Defines `CURSOR0_0` fields for cursor enable/mode/2x magnification/pitch/line-per-chunk, cursor address high/low, size, position, hot spot, stereo behavior, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- Starts hub pipe instance 1 with `HUBP1_DCSURF_SURFACE_CONFIG`, `HUBP1_DCSURF_ADDR_CONFIG`, and the beginning of `HUBP1_DCSURF_TILING_CONFIG`.

## Control Flow

There is no local control flow. The file contributes constants that the C preprocessor expands at driver build time.

The implicit runtime flow is in external AMDGPU DC code:

- ASIC-specific register tables select DCN 3.5 offsets and field masks/shifts.
- Register helper macros combine a register offset with these field constants to pack write values or extract read values.
- Display-audio code programs Azalia endpoint, stream, codec-function, DMA, CRC, and power fields.
- Hub/bubbub code programs VM apertures, memory power, DCHUBBUB arbitration and watermarks, timing, clock/reset, timeout, debug, and performance-measurement fields.
- HUBP/HUBPREQ/HUBPRET/cursor code programs surface format, tiling, addresses, flips, QoS/TTU, VM/TLB, cursor fetch, DMDATA, interrupts, and memory power for hub pipe instance 0 and the start of instance 1.
- Perfmon code configures counter selection, start/stop triggers, counted value type, interrupt acknowledgement, and high/low value reads for DC perfmon instances 4-6.

## State And Data Effects

- This chunk declares no storage and directly mutates no software state.
- The constants indirectly define MMIO bit layout. Any consumer using these macros writes or reads hardware register state in DCN display, display audio, hub/bubbub, VM, HUBP, cursor, DMDATA, and performance-monitor blocks.
- Several fields are status/clear or status/ack pairs: Azalia CRC completion, DCHUBBUB SDPIF errors, force-IO sticky status, ROB overflow, timeout interrupt clear, DCC stat clear, HUBP timeout/underflow clear, HUBPREQ flip clear, DMDATA fault/underflow clear, HUBPRET interrupt clear, cursor DMDATA underflow clear, and perfmon counter interrupt ack.
- Address-bearing fields are split across low/high registers and sometimes duplicated for luma/chroma, primary/secondary, metadata, in-use, earliest-in-use, page table base, page range, and fault/default addresses. Correct pairing of high/low and plane-specific fields is required by callers.
- Repeated instance suffixes are semantically important. `DCN_VM_CONTEXT0` through `DCN_VM_CONTEXT15`, `DC_PERFMON4` through `DC_PERFMON6`, `AZF0ENDPOINT*`, `AZF0INPUTENDPOINT*`, `AZF0STREAM*`, `VTG*`, and `HUBP/HUBPREQ/HUBPRET/CURSOR0_0` macros select distinct hardware instances or windows even when their field layout is parallel.

## Dependencies

- Depends on companion DCN 3.5 register offset headers for the corresponding address macros. This file defines bit positions and masks, not MMIO addresses.
- Depends on AMDGPU DC register accessor infrastructure that expects generated names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Depends on the hardware register database used to generate this header. Legal enumerations, reset values, side effects, and access permissions are not encoded here.
- Depends on cross-file display code for semantic mapping from driver concepts to field values, such as pixel formats, tiling modes, page-table depth, VM system access mode, QoS levels, DCC block sizes, flip modes, interrupt types, power modes, and perfmon event selectors.
- The visible generated layout appears intentionally parallel with other DCN generated headers, so downstream code likely relies on field-name stability across ASIC versions.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A wrong mask or shift can compile cleanly while programming the wrong hardware bits at runtime.
- Every complete field normally needs both a shift and mask definition. This chunk intentionally violates that locally only because of chunk boundaries; validation must check the full source file.
- Fields with `_CLEAR`, `_ACK`, `_STATUS`, `_INT`, `_ENABLE`, `_FORCE`, `_DIS`, `_GATE_DIS`, `_SOFT_RESET`, and memory-power names have behavioral side effects. Treating them as ordinary cached state can clear events, leave interrupts asserted, or disrupt clocks/power.
- Wide masks such as `0xFFFFFFFFL`, high-bit masks such as `0x80000000L`, and high-nibble VMID/read-selector fields require unsigned-width-safe packing and extraction in consumers.
- Surface, metadata, VM, and fault address fields are split and replicated across luma/chroma and primary/secondary variants. Mixing these fields can lead to wrong memory fetches, VM faults, or corrupt display output.
- The repeated `DCN_VM_CONTEXT*` blocks must remain structurally consistent unless the ASIC register database intentionally diverges a context. The visible range shows identical field layout for contexts 0-15.
- `HUBP0`, `HUBPREQ0`, `HUBPRET0`, `CURSOR0_0`, and the start of `HUBP1` are instance-specific. Code generation or manual mapping must not collapse instance 0 and instance 1 names.
- The line range cuts through logical blocks at both ends, so local analysis cannot prove completeness of `DC_PERFMON4_PERFCOUNTER_CNTL` or `HUBP1_DCSURF_TILING_CONFIG`.

## Unresolved Cross-Chunk References

- Lines before 11040 contain the initial `DC_PERFMON4_PERFCOUNTER_CNTL` shift macros and early masks for event/value/inc/hardware-control fields that pair with the first masks visible here.
- Lines after 13259 contain the remaining `HUBP1_DCSURF_TILING_CONFIG` masks and likely the rest of hub pipe instance 1 plus following repeated display-pipe blocks.
- Companion offset definitions for all registers named in this chunk are outside this chunk.
- Call sites that program Azalia, DCHUBBUB, DCN VM, HUBP/HUBPREQ/HUBPRET, cursor/DMDATA, and DC perfmon registers are outside this header, so exact sequencing, locking, polling, and interrupt handling are unresolved here.
- Legal values for encoded fields such as pixel format, rotation, tiling `SW_MODE`, page-table depth/block size, VM system access mode, DCC indication block, flip mode, stereo sync mode, QoS/TTU controls, memory-power mode, endpoint/stream indexes, and perfmon events are not defined in this chunk.


### chunk_2027e20d90d3_0007 lines 13260-15478

# Chunk Research: chunk_2027e20d90d3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 13260-15478

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It contains C preprocessor constants that encode bit positions and bit masks for hardware register fields. There are no functions, structs, storage definitions, includes, branches, or conditional compilation blocks in the requested range.

The range starts in the middle of the `HUBP1_DCSURF_TILING_CONFIG` register definition: only the last three masks for that register are visible here, while its `SW_MODE` shift/mask and all shift fields are in the previous chunk. From there the chunk covers complete repeated register-field families for HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon instances 1, 2, and most of 3. It ends in the middle of `CURSOR0_3_DMDATA_CNTL`: the `DMDATA_UPDATED` and `DMDATA_REPEAT` masks are visible, but the remaining `DMDATA_MODE` and `DMDATA_SIZE` masks continue after line 15478.

## APIs And Data Contract

The public API is a flat namespace of generated preprocessor symbols. For each visible register field, this header usually provides:

- `<REGISTER>__<FIELD>__SHIFT`: the field's low bit within the 32-bit register.
- `<REGISTER>__<FIELD>_MASK`: the mask used to isolate or update that field.

The constants are intended to be paired with matching register offset/address definitions from DCN 3.5.0 offset headers and AMD display register helper macros. Full-width address and data payload fields use shift `0x0` and mask `0xFFFFFFFFL`; high-address fields commonly use `0x0000FFFFL`; coordinate, pitch, width, and height fields commonly use 14-bit low/high-half masks such as `0x00003FFFL` and `0x3FFF0000L`; control/status fields use narrower masks such as `0x00000001L`, `0x0000000FL`, or high-bit masks like `0x80000000L`.

Major visible API families are:

- `HUBP1`, `HUBP2`, and `HUBP3` display hub pipe fields: surface config, address config, tiling config, primary/secondary viewport start and dimension fields for luma and chroma planes, request-size config, HUBP control, clock control, VMPG config, and DCFCLK/DPPCLK measurement-window controls.
- `HUBPREQ1`, `HUBPREQ2`, and `HUBPREQ3` request-side fields: surface pitch, VMID, primary/secondary surface addresses, chroma surface addresses, primary/secondary meta-surface addresses, surface control, flip control, flip-control extension, flip interrupts, in-use and earliest-in-use address readbacks, expansion mode, TTU/QoS controls, VM aperture controls, TLB controls, blank offsets, destination dimensions, prefetch settings, vblank/flip/nominal timing parameters, per-line delivery timing, cursor settings, reference-to-pixel frequency ratio, DRQ limit, request memory power controls/status, and additional vblank/flip VM/PTE/meta timing parameters.
- `HUBPRET1`, `HUBPRET2`, and `HUBPRET3` return-side fields: return-path control/crossbar fields, memory power controls/status, read-line interval and reported-line controls, read-line windows, vblank/read-line interrupts, read-line values, and read-line status bits.
- `CURSOR0_1`, `CURSOR0_2`, and partial `CURSOR0_3` cursor fields: cursor control, surface address, size, position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address, DMDATA control, QoS, status, software control, and software data. The `CURSOR0_3` block is truncated at `DMDATA_CNTL`.
- `DC_PERFMON7` and `DC_PERFMON8` performance-monitor fields: perf counter control, secondary control, counter state, perfmon control, current-value interrupt status/ack, current low value, high value/read select, and low value.

The instance suffixes encode hardware pipe or block instance numbers. For example, `HUBPREQ2_*` macros must be used with the `HUBPREQ2` register addresses, not with the equivalent `HUBPREQ1` or `HUBPREQ3` address macros, even though many bit layouts are identical.

## Control Flow

There is no executable control flow in this chunk. The only local ordering is the generated register-map order:

1. Finish `HUBP1_DCSURF_TILING_CONFIG` and then define the remaining `HUBP1` viewport, request-size, control, clock, VMPG, and measurement-window fields.
2. Define the full `HUBPREQ1` request path, then `HUBPRET1`, `CURSOR0_1`, and `DC_PERFMON7`.
3. Repeat the same broad HUBP/HUBPREQ/HUBPRET/CURSOR/perfmon pattern for instance 2, using `DC_PERFMON8`.
4. Repeat the HUBP/HUBPREQ/HUBPRET pattern for instance 3 and enter `CURSOR0_3`, ending before that cursor metadata block is complete.

Runtime control flow is in consumer driver code outside this header. Typical consumers choose an ASIC-specific register address, combine it with these masks and shifts, and perform masked MMIO reads, read-modify-writes, or packed field writes. Several field names imply runtime sequencing that is not represented here: surface address programming, update locking, flip pending/clear/interrupt handling, vblank timing programming, TTU/QoS setup, memory-power force/status polling, clock gating, soft reset, cursor image updates, DMDATA update/repeat/status handling, and perfmon run/interrupt/ack sequencing.

## State And Semantics

This chunk defines immutable compile-time metadata. It does not allocate software state and does not access hardware by itself. The fields describe mutable hardware state in the DCN display pipe:

- Surface and viewport state: pixel format, rotation, mirroring, alpha-plane enable, address tiling geometry, pitch/meta-pitch, primary and secondary plane base addresses, chroma plane addresses, metadata addresses, luma/chroma viewport start and dimensions, and destination dimensions after scaling.
- Request and flip state: VMID selection, surface TMZ and DCC enable/status fields, surface update lock, flip type, pending status, stereo-sync flip selection, triple-buffer/GSL controls, in-use and earliest-in-use address reporting, and flip/vblank VM/PTE/meta timing controls.
- Memory request timing and QoS state: swath height, chunk sizes, PTE/meta/VM group sizes, expansion modes, TTU watermarks, fixed QoS levels, ramp disable flags, reference-cycle delivery timing, prefetch/vblank/nominal parameters, per-line delivery timing, and DRQ limit.
- HUBP/HUBPREQ/HUBPRET operational state: blanking, outstanding request indicators, soft reset, VTG selection, timeout/underflow status and clears, clock-gating state, memory power force/disable/low-speed modes, request memory status, return-path DET base/crossbar selection, read-line windows, and vblank/read-line interrupt status.
- Cursor and DMDATA state: cursor enable/request mode, magnification, mode, TMZ, pitch, lines per chunk, latency-measure fields, cursor surface address, dimensions, screen position, hot spot, stereo offsets, destination offset, cursor memory power, DMDATA address/TMZ, DMDATA update/repeat/mode/size, QoS, underflow status, and software DMDATA payload controls. The instance 3 DMDATA control masks are only partially visible.
- Perfmon state: event selection, current-value source, increment and run-enable modes, hardware control selection, restart and interrupt enable, counter-active state, counter state readback, current-value interrupt status/ack bits for counters 0-7, monitor enable/window controls, read selectors, and high/low value readback fields.

The header does not encode legal enum values, reset values, access permissions, write-one-to-clear behavior, or required wait/poll ordering. Names such as `*_MODE`, `*_SEL`, `*_STATE`, `*_STATUS_CLEAR`, `*_UNDERFLOW_CLEAR`, `*_MEM_PWR_FORCE`, and `*_INT_ACK` identify bit layout only; semantic rules must be resolved in consumer code or hardware documentation.

## Dependencies And Consumers

This chunk depends on the wider generated AMD DCN register-header ecosystem:

- Companion DCN 3.5.0 offset/address headers provide register addresses for names such as `HUBP1_DCSURF_PRI_VIEWPORT_START`, `HUBPREQ1_DCSURF_SURFACE_PITCH`, `HUBPRET3_HUBPRET_INTERRUPT`, `CURSOR0_3_DMDATA_CNTL`, and `DC_PERFMON7_PERFCOUNTER_CNTL`.
- AMD display register helper macros/functions combine address definitions with these `__SHIFT` and `_MASK` constants for register field access.
- Higher-level DCN hubp, hubbub/request, cursor, interrupt, and perfmon code is expected to consume these generated symbols through ASIC-specific register tables.
- Adjacent instance blocks in this same file provide the repeated layout context. This chunk visibly relies on instance symmetry across `1`, `2`, and `3`, but the source of truth remains the generated macro name and bit value, not inferred symmetry.

No include guard, generator comment, license text, or alias table is visible inside the requested lines. Those are outside this chunk.

## Risks And Edge Cases

- The chunk boundaries split two register groups. `HUBP1_DCSURF_TILING_CONFIG` begins before line 13260, and `CURSOR0_3_DMDATA_CNTL` continues after line 15478.
- These constants are hardware ABI. An incorrect mask or shift can compile cleanly while programming the wrong bits, corrupting surface geometry, address state, flip behavior, cursor state, interrupt handling, or memory-power controls.
- Repetition across instances 1, 2, and 3 creates copy/paste risk. Many fields have identical masks, so using a `HUBPREQ2` mask with a `HUBPREQ3` address, or a cursor instance 1 mask with a cursor instance 2 address, may look plausible but targets the wrong hardware block.
- Several control/status groups include clear, ack, status, pending, and interrupt-enable fields. Generic read-modify-write code must respect side effects such as write-one-to-clear or write-one-to-ack; this header does not distinguish read-only, write-only, sticky, or self-clearing bits.
- High-bit masks use `L`-suffixed constants such as `0x80000000L`, `0xF0000000L`, and `0xFFFC0000L`. Consumers should use the established unsigned register helper path rather than ad hoc signed arithmetic.
- Address fields are split into low 32-bit and high 16-bit pieces, with VMID sometimes sharing a high-address register. Code must keep low/high/VMID writes aligned and correctly ordered.
- Chroma (`_C`) and luma/non-`_C` fields often have parallel layouts but control different planes. Accidentally reusing the wrong suffix can misprogram chroma pitch, viewport, surface address, or timing without a compiler diagnostic.
- Timing and QoS fields such as TTU, vblank, flip, prefetch, nominal, and per-line delivery parameters are just bit layouts. Valid value ranges and inter-field relationships are not enforced by the macros.

## Unresolved Cross-Chunk References

- The beginning of `HUBP1_DCSURF_TILING_CONFIG`, including its register comment and all visible shift definitions plus `SW_MODE_MASK`, is in the previous chunk.
- The `HUBP1_DCSURF_SURFACE_CONFIG` and `HUBP1_DCSURF_ADDR_CONFIG` groups are before this range; only later `HUBP1` fields are visible here.
- The remainder of `CURSOR0_3_DMDATA_CNTL`, specifically `DMDATA_MODE_MASK` and `DMDATA_SIZE_MASK`, and the following `CURSOR0_3_DMDATA_QOS_CNTL`, `DMDATA_STATUS`, `DMDATA_SW_CNTL`, and `DMDATA_SW_DATA` fields continue after line 15478.
- Matching DCN 3.5.0 register offset/address macros are outside this shift/mask chunk.
- Legal enum values, reset values, access permissions, register side effects, interrupt clear/ack semantics, and required programming sequences must be resolved from consumer driver code, adjacent generated headers, or hardware documentation.


### chunk_e1c92bb37ff1_0008 lines 15479-17699

# Chunk Research: chunk_e1c92bb37ff1_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 15479-17699

## Scope

This chunk is a generated AMD DCN 3.5 shift/mask header segment. It contains preprocessor constants only: no C functions, structs, enums, runtime branches, or executable statements. The visible API is 2,218 `#define` macros: 1,108 `__SHIFT` constants and 1,110 `_MASK` constants.

The range begins inside `CURSOR0_3_DMDATA_CNTL`, after the `DMDATA_UPDATED` and `DMDATA_REPEAT` shifts/masks from the preceding chunk, and ends after the masks for `DC_PERFMON11_PERFMON_CNTL`, immediately before `DC_PERFMON11_PERFMON_CNTL2` and later `DC_PERFMON11_PERFMON_CVALUE_*` fields in the following chunk.

Major visible areas:

- Tail of `CURSOR0_3` DMDATA control/status/software data fields.
- Complete `DC_PERFMON9` field definitions.
- DPP0 top-level, CNVC0 converter, cursor, DSCL0 scaler/output-buffer, and CM0 color-management/gamma-correction fields.
- Complete `DC_PERFMON10` field definitions.
- DPP1 top-level, CNVC1 converter, cursor, DSCL1 scaler/output-buffer, and CM1 color-management/gamma-correction fields.
- Start of `DC_PERFMON11`, through `PERFCOUNTER_CNTL`, `PERFCOUNTER_CNTL2`, `PERFCOUNTER_STATE`, and `PERFMON_CNTL`.

## APIs

The exported API is a flat macro namespace for MMIO register-field programming:

- `REGISTER__FIELD__SHIFT` gives the bit position for a hardware register field.
- `REGISTER__FIELD_MASK` gives the matching 32-bit mask, normally with an `L` literal suffix.
- Register instance ownership is encoded in prefixes such as `DPP_TOP0`, `CNVC_CFG0`, `DSCL0`, `CM0`, `DPP_TOP1`, `CNVC_CFG1`, `DSCL1`, `CM1`, and `DC_PERFMON9/10/11`.

Important macro families in this chunk:

- `CURSOR0_3_DMDATA_*`: cursor-associated DMDATA mode/size masks, QoS mode/level/deadline delta, done/underflow/clear status, software updated/repeat/size, and software data payload.
- `DC_PERFMON9_*` and `DC_PERFMON10_*`: full performance monitor register-field sets, including event selection, counted-value selection, increment mode, hardware/run enable controls, counter-off/restart/interrupt controls, per-counter state selectors, perfmon state/report count, counter-off interrupt status/ack, current-value interrupt status/ack bits, high/low counter value fields, and read selectors.
- `DC_PERFMON11_*`: the beginning of another performance monitor instance, covering counter controls, counter control 2, counter state, and perfmon control through line 17699.
- `DPP_TOP0_*` and `DPP_TOP1_*`: DPP instance clock enables/gating controls, soft reset bits, CRC captured values, CRC control and trigger fields, and host-read control.
- `CNVC_CFG0_*` and `CNVC_CFG1_*`: converter surface pixel format, format control, fixed-point conversion bias/scale, color-key control and values, alpha 2-bit LUT entries, pre-dealpha, pre-CSC mode, pre-CSC matrix coefficients for primary and alternate paths, coefficient format, pre-degamma, and pre-realpha fields.
- `CNVC_CUR0_*` and `CNVC_CUR1_*`: cursor enable/mode/format/2x-magnify/degamma/expansion/HDR-mult fields, cursor color registers, and cursor floating-point scale/bias.
- `DSCL0_*` and `DSCL1_*`: scaler coefficient RAM tap selection/data, scaler mode, luma/chroma tap controls, DSCL control, 2-tap hardcoded/sharpness controls, manual replication, horizontal/vertical scale ratios and filter phases, black color, update/autocal, overscan, OTG blank geometry, recout/MPC geometry, line-buffer format/memory, vertical counter, DSCL memory power control/status, and output-buffer controls.
- `CM0_CM_*` and `CM1_CM_*`: color-management control, post-CSC and alternate post-CSC matrices, gamut remap and alternate gamut remap matrices, bias, gamma-correction control, LUT index/data/write controls, RAM A/B piecewise start/end/slope/base/offset settings, RAM A/B region pair descriptors, HDR multiplier, gamma RAM memory power control/status, dealpha, coefficient format, and for CM0 only in this chunk, `CM0_CM_TEST_DEBUG_INDEX`.

Repeated gamma-correction region-pair registers use a stable packing pattern: lower region LUT offset at bits 0-8, lower region segment count at bits 12-14, upper region LUT offset at bits 16-24, and upper region segment count at bits 28-30. This pattern appears for `CM0_CM_GAMCOR_RAMA/RAMB_REGION_*` and `CM1_CM_GAMCOR_RAMA/RAMB_REGION_*`.

These macros are consumed with companion register-address headers and AMDGPU display/DC register access helpers. This chunk does not provide register addresses, legal enum values, side-effect semantics, or programming sequences.

## Control Flow

There is no executable control flow in this chunk. The practical compile-time use is:

1. DCN 3.5 display code includes this generated shift/mask header.
2. Register helpers choose a register address from companion offset headers.
3. Driver code combines a matching `__SHIFT` and `_MASK` pair to pack, extract, or update MMIO fields.

The definition order follows generated hardware block order rather than runtime call order:

1. Finish the DPP3 cursor DMDATA field set from the previous chunk.
2. Define the `DC_PERFMON9` performance monitor instance.
3. Define DPP0 top, converter, cursor, scaler, output-buffer, and color-management fields.
4. Define the `DC_PERFMON10` performance monitor instance.
5. Define DPP1 top, converter, cursor, scaler, output-buffer, and color-management fields.
6. Start the `DC_PERFMON11` performance monitor instance.

Within most registers, shift macros precede the matching mask macros. The first register in this chunk is an exception because the line range starts after part of `CURSOR0_3_DMDATA_CNTL` was already emitted.

## State

This header describes hardware register state, not mutable C program state. Visible state categories include:

- Cursor DMDATA state: DMDATA transfer mode/size, QoS behavior, completion/underflow status and clear bit, software-update/repeat/size controls, and software-provided data.
- Perfmon state: event selection, counted-value source/type, increment mode, hardware start/stop controls, run-enable behavior, counter-off controls, restart, interrupt enable/status/ack, individual counter states, report counts, high/low count values, and read selectors for perfmon instances 9 and 10, plus the first part of instance 11.
- DPP top-level state: clock enable and clock-gating disable controls, soft reset of CNVC/DSCL/CM/OBUF subblocks, CRC capture and comparison controls, CRC result values, and host-read behavior.
- Converter and cursor state: pixel format, alpha modes, color format/expansion/degamma/HDR multiplier selections, floating-point bias/scale, color-keying, alpha LUT entries, pre-dealpha, pre-CSC matrices and alternate matrices, pre-degamma, pre-realpha, cursor format/mode/magnification/degamma/expansion, cursor colors, and cursor FP scale/bias.
- Scaler/output state: scaler coefficient RAM data path, scaler enable/mode/tap configuration, 2-tap hardcoded/sharpness controls, manual replication, luma/chroma horizontal and vertical scaling ratios and initial phases, black color, update/autocal controls, overscan and blank-window geometry, recout/MPC sizes, line-buffer format and memory partitions, memory power controls/status, vertical counter, and OBUF memory controls.
- Color-management state: CM bypass/update and CSC/gamut remap mode, post-CSC matrices, alternate post-CSC matrices, gamut remap matrices, alternate gamut remap matrices, bias, gamma-correction LUT index/data/write masks, RAM A/B piecewise curve parameters, region offset/segment descriptors, HDR multiplier coefficient, gamma RAM memory power force/disable/status, dealpha, coefficient format, and CM0 test debug index/write-enable.

Transitions such as soft reset, update pending, LUT write enable, perf counter restart, interrupt acknowledgement, underflow clear, and memory power force/disable are represented only as bit positions and masks. Their timing, read/write semantics, and hardware side effects are defined outside this chunk.

## Dependencies

- Companion DCN 3.5 register offset/address headers are required to map these field masks to actual MMIO addresses.
- AMDGPU DC register helpers depend on exact generated names and the pairing of `REGISTER__FIELD__SHIFT` with `REGISTER__FIELD_MASK`.
- Runtime display code supplies pipe/DPP instance selection, locking, double-buffer update sequencing, interrupt handling, power sequencing, and value validation.
- Hardware documentation or generator metadata is required for legal values of multi-bit fields such as perfmon event IDs, scaler modes, tap counts, format controls, pixel formats, CSC/gamut modes, memory power states, CRC selections, cursor modes, and LUT write modes.
- Adjacent chunks are needed to complete the partial `CURSOR0_3_DMDATA_CNTL` context before this line range and the remainder of `DC_PERFMON11` after this line range.

## Risks And Edge Cases

- The chunk starts with only two masks from `CURSOR0_3_DMDATA_CNTL`; the matching shifts and earlier masks are outside the requested range. A report or validator limited to this chunk will see that register as incomplete.
- The chunk ends immediately before `DC_PERFMON11_PERFMON_CNTL2`; `DC_PERFMON11` is therefore only partially represented here, unlike `DC_PERFMON9` and `DC_PERFMON10`.
- Macro names are highly repetitive across DPP instance numbers, CM RAM banks, RGB channel suffixes, matrix rows, and region-pair numbers. Pairing a mask from `CM0` with a `CM1` register address, or a `RAMA` mask with a `RAMB` address, can compile but program the wrong hardware field.
- Some generated field names intentionally include doubled terms such as `PERFCOUNTER_OFF_MASK_MASK` because the hardware field is named `PERFCOUNTER_OFF_MASK`. Renaming would break generated consumers.
- Masks are untyped integer constants. Callers must preserve the intended 32-bit register width, shift values correctly, and ensure values do not overflow the mask.
- Status and ack fields expose only bit locations. The header does not indicate read-only, write-one-to-clear, latch, polling, or ordering requirements.
- Memory power, soft reset, LUT programming, scaler update, and CRC trigger fields are side-effecting hardware controls; this chunk does not encode required delays, synchronization, or safe update windows.
- Similar-looking layouts across DCN generations and DPP instances should not be assumed equivalent without checking the matching DCN 3.5 address and mask headers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CURSOR0_3_DMDATA_CNTL`, including `DMDATA_UPDATED__SHIFT`, `DMDATA_REPEAT__SHIFT`, `DMDATA_MODE__SHIFT`, `DMDATA_SIZE__SHIFT`, `DMDATA_UPDATED_MASK`, and `DMDATA_REPEAT_MASK`.
- The preceding chunk also contains nearby `CURSOR0_3_DMDATA_ADDRESS_HIGH/LOW` fields, which are part of the same cursor DMDATA programming sequence but outside this requested range.
- The following chunk contains the continuation of `DC_PERFMON11`, beginning with `DC_PERFMON11_PERFMON_CNTL2` and then `DC_PERFMON11_PERFMON_CVALUE_INT_MISC`, counter value low/high, and related fields.
- Companion offset headers and driver call sites are required to determine which runtime paths program these fields and whether all exposed bitfields are actively used on this ASIC.


### chunk_65d769bb23ec_0009 lines 17700-19918

# Chunk Research: chunk_65d769bb23ec_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 17700-19918

## Scope

This chunk is part of a generated AMD DCN 3.5 register shift/mask header. It contains only preprocessor constants, not executable code. The constants define bit positions (`__SHIFT`) and bit masks (`_MASK`) for display pipeline register fields. The visible register blocks cover the tail of `DC_PERFMON11`, the full visible DPP/CNVC/DSCL/CM instance-2 block, the full visible `DC_PERFMON12` block, the matching instance-3 DPP/CNVC/DSCL/CM block, the full visible `DC_PERFMON13` block, and the beginning of `FMT0`.

## APIs and Data Surface

- Public API surface is macro-only. Consumers include this header and combine these constants with register read/modify/write helpers elsewhere in the AMD DRM display stack.
- Naming convention is stable and machine-oriented: `<register>__<field>__SHIFT` gives the low bit, while `<register>__<field>_MASK` gives the full field mask.
- The chunk exposes field definitions for:
  - `DC_PERFMON11_PERFMON_*` tail fields: counter-off interrupt type, clock enable, run-enable start/stop selection, counter interrupt status/ack bits, counter value high/low read fields, and read selector fields.
  - `DPP_TOP2_*` and `DPP_TOP3_*`: DPP clock gating/test selection, soft reset controls for CNVC/DSCL/CM/OBUF, CRC output fields and CRC control, plus host-read throttling.
  - `CNVC_CFG2_*` and `CNVC_CFG3_*`: surface pixel format, alpha plane enable, format expansion/conversion/bypass/crossbar controls, FP bias/scale per component, color keying, alpha 2-bit LUT, pre-dealpha/pre-realpha, pre-CSC mode and matrix coefficients, coefficient format, and pre-degamma controls.
  - `CNVC_CUR2_*` and `CNVC_CUR3_*`: cursor enable, expansion/mode, width, line-per-chunk, bit-depth conversion, color registers, and FP scale/bias fields.
  - `DSCL2_*` and `DSCL3_*`: scaler coefficient RAM tap select/data, scaler mode/taps, 2-tap controls, manual replication, horizontal/vertical ratios and init values, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format/memory/v-counter, DSCL memory power control/status, and OBUF control/memory power.
  - `CM2_*` and `CM3_*`: color-management control, post-CSC control and coefficient matrices, gamut remap control and matrices, bias fields, gamma-correction LUT index/data/control, RAM A/RAM B gamma region start/end/slope/base/offset/region metadata, HDR multiplier coefficient, CM memory power control/status, dealpha, and coefficient-format fields.
  - `DC_PERFMON12_*` and `DC_PERFMON13_*`: complete visible perf-counter control/state/control2/perfmon-control/value/interrupt macro families for instances 12 and 13.
  - `FMT0_*` beginning: RGB clamp lower/upper fields, dynamic expansion control, FMT control for stereo sync, spatial dither counters, pixel encoding/subsampling, CbCr reduction bypass, double-buffer pending, and the first `FMT_BIT_DEPTH_CONTROL` fields through `FMT_SPATIAL_DITHER_EN_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow lives in external driver code that:

1. Chooses a display block instance, for example DPP/CNVC/DSCL/CM instance 2 or 3.
2. Reads a hardware register.
3. Clears a field using the corresponding `_MASK`.
4. Inserts a value shifted by the corresponding `__SHIFT`.
5. Writes the register back, or reads masked status bits such as `*_UPDATE_PENDING`, `*_MEM_PWR_STATE`, `*_PERFCOUNTER_INT*_STATUS`, or `*_PERFCOUNTER_ACTIVE`.

The macro layout suggests several hardware programming sequences but does not implement them here: DPP clock/reset setup, CNVC pixel-format conversion and pre-CSC programming, DSCL scaler coefficient/init programming, CM post-CSC/gamut/gamma programming, perfmon counter setup/read/ack, and FMT clamp/dither programming.

## State and Register Semantics

- State is hardware-resident. These macros describe bitfields in memory-mapped DCN registers and do not allocate C storage.
- Status-like fields visible in the chunk include `CNVC_UPDATE_PENDING`, `FMT_DOUBLE_BUFFER_REG_UPDATE_PENDING`, `DSCL_MEM_PWR_STATE`, `GAMCOR_MEM_PWR_STATE`, `PERFCOUNTER_ACTIVE`, `PERFCOUNTER_CNT[0-7]_STATE`, `PERFCOUNTER_INT[0-7]_STATUS`, and `PERFMON_CNTOFF_INT_STATUS`.
- Write/control fields include clock gates, soft resets, CRC enable/mode/mask fields, CNVC bypass/format/crossbar/dealpha/realpha/pre-CSC controls, scaler ratios/init/update/autocal controls, memory power force/disable selectors, gamma LUT control/index/data fields, perf-counter event/inc/run/interrupt controls, and FMT clamp/dither controls.
- Many coefficient and threshold fields are packed two-per-register into low and high 16-bit halves, for example CSC matrix pairs, color-key low/high values, clamp lower/upper values, and gamma end/slope pairs.
- GAMCOR region descriptors use repeated packed fields: LUT offset in low bits, segment count near bit 12, second region offset starting at bit 16, and second segment count near bit 28.

## Dependencies

- Correct use depends on matching register address definitions, likely from the companion `dcn_3_5_0_offset.h` or other generated ASIC register headers. This chunk only supplies shifts and masks.
- Consumers depend on AMD display register helper macros/functions that apply masks and shifts, usually through generated register-field tables or `REG_GET`, `REG_SET`, `REG_UPDATE`-style helpers elsewhere in the driver.
- The repeated instance numbering (`2`, `3`, `12`, `13`, and `FMT0`) depends on surrounding chunks for the same macro families on adjacent hardware instances.
- Hardware interpretation depends on the DCN 3.5 register specification. The header does not document enum values for fields such as pixel format, CRC source, perf-counter event selection, CSC modes, gamut remap modes, or memory power states.

## Risks and Pitfalls

- Because this is generated hardware ABI data, small mask/shift errors can silently program the wrong bits and cause display corruption, bad color conversion, broken scaling, incorrect perf counters, or power-management faults.
- Several field names are duplicated across instances with only numeric prefixes changed. Manual edits or hand-written consumers are prone to copy/paste errors between instance 2 and instance 3, or between perfmon instances 11, 12, and 13.
- The chunk starts in the middle of `DC_PERFMON11` and ends in the middle of `FMT0_FMT_BIT_DEPTH_CONTROL`; validation must include adjacent chunks before concluding those register families are complete.
- Status and ack fields share nearby bits in perfmon interrupt registers. External code must distinguish read-only status behavior from write-one-to-clear or ack behavior according to the hardware spec; this header does not encode access type.
- Packed fields with high-bit masks such as `0xE0000000L`, `0xFFFF0000L`, and `0x80000000L` rely on consumers treating masks as unsigned register values. Signed interpretation in ad hoc code would be risky.
- Memory power control/status fields for DSCL and CM expose force/disable/state controls; incorrect sequencing around clock gates or soft resets could leave blocks inaccessible or reporting stale state.

## Unresolved Cross-Chunk References

- Lines before 17700 contain the beginning of `DC_PERFMON11`, including earlier `PERFCOUNTER_*` and `PERFMON_CNTL` fields needed to describe that perfmon instance fully.
- Lines after 19918 continue `FMT0_FMT_BIT_DEPTH_CONTROL`; this chunk only reaches `FMT_SPATIAL_DITHER_EN_MASK`, so the remaining dither, temporal, and FRC masks must be resolved in the next chunk.
- Instance 0/1 and later instance definitions for DPP, CNVC, DSCL, CM, PERFMON, and FMT are outside this chunk. Cross-instance consistency should be checked against adjacent chunks rather than inferred from this slice alone.
- Register offsets, access attributes, reset values, enum meanings, and sequencing requirements are not present in this header chunk and must be recovered from companion generated headers and driver code.


### chunk_bd36e7b3beba_0010 lines 19919-22136

# Chunk Research: chunk_bd36e7b3beba_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 19919-22136

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It defines C preprocessor constants for packed MMIO register fields, using the generated naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, structs, local variables, branches, loops, or executable statements. The API surface is the macro namespace consumed by AMDGPU display code when composing or decoding DCN 3.5.0 register values.

The chunk starts in the middle of `FMT0_FMT_BIT_DEPTH_CONTROL`: earlier shift definitions and the first masks for this register are in the previous chunk. It ends in the middle of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`: the green shift and both masks continue in the next chunk.

## APIs And Register Families

### OPP/FMT/DPG instances 0-3

Lines 19919-20641 cover the tail of OPP0 and then full repeated groups for OPP/FMT/DPG instances 1-3:

- `FMT0_*` tail: remaining bit-depth-control masks, dither random seeds, clamp control, side-by-side stereo active width, 4:2:0 memory power control, and 4:2:2 left-edge extra-pixel control.
- `FMT1_*`, `FMT2_*`, and `FMT3_*`: clamp lower/upper component fields, dynamic expansion enable/mode, formatter control for stereo sync, spatial dither frame counter setup, pixel encoding, subsampling, CbCr bit reduction bypass, double-buffer pending, truncation, spatial/temporal dithering, FRC selectors, dither seeds, clamp mode, stereo width, map420 memory power, and 422 edge handling.
- `DPG0_*` through `DPG3_*`: display pattern generator enable/mode, dynamic range, bit depth, vertical/horizontal resolution selectors, field polarity, ramp offsets/increments, active dimensions, two-color RGB/YCbCr pattern values, x-offset/segment width, and double-buffer pending status.
- `OPPBUF0_*` through `OPPBUF3_*`: output buffer active width, segmentation, overlap pixels, pixel repetition, double-buffer pending, 3D vactive space sizes, dummy data, and padded segment pixels.
- `OPP_PIPE0_OPP_PIPE_CONTROL` through `OPP_PIPE3_OPP_PIPE_CONTROL`: pipe clock enable, clock-on status, and digital bypass enable.
- `OPP_PIPE_CRC0_*` through `OPP_PIPE_CRC3_*`: CRC control, continuous/stereo/interlace modes, pixel/source selection, one-shot pending, CRC mask, and A/R/G/B/C result fields.

The OPP instance groups are structurally repeated, so consumers usually select the instance through generated register lists and use the matching instance-specific field macros.

### OPP top, ABM, and DSC forward controls

Lines 20642-20689 define shared output-pixel-processing controls:

- `OPP_TOP_CLK_CONTROL`: DISPCLK gate disable fields, test clock select, and ABM0-ABM3 clock-on status bits.
- `OPP_ABM_CONTROL`: ABM backlight PWM source selection.
- `DSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `DSCRM3_DSCRM_DSC_FORWARD_CONFIG`: DSC forward enable, OPP pipe source selection, double-buffer update pending, and forward-enable status for four DSC remapper instances.

These macros describe global/shared OPP routing and clock state rather than per-pixel formatting registers.

### DC_PERFMON14

Lines 20690-20815 define a complete `DC_PERFMON14` performance monitor macro family:

- `DC_PERFMON14_PERFCOUNTER_CNTL`: event select, counter value select, increment mode, hardware control select, run-enable mode, count-off start disable, restart, interrupt enable, off mask, active state, selected counter, and high threshold.
- `DC_PERFMON14_PERFCOUNTER_CNTL2`: counted value type, hardware start/stop selectors, count-off selector, secondary select, and high-threshold second field.
- `DC_PERFMON14_PERFCOUNTER_STATE`: current state and state selectors for counters 0-7.
- `DC_PERFMON14_PERFMON_CNTL` and `PERFMON_CNTL2`: monitor state, report count, count-off boolean/interrupt handling, clock enable, and run-enable start/stop selectors.
- `DC_PERFMON14_PERFMON_CVALUE_INT_MISC`, `CVALUE_LOW`, `HI`, and `LOW`: per-counter interrupt status/ack bits, high/low current-value windows, and read selector.

These fields expose both programming state and readback/interrupt state for display performance counting.

### ODM/OPTC input instances 0-3

Lines 20816-21015 define four repeated ODM input/OPTC input groups:

- `ODM*_OPTC_INPUT_GLOBAL_CONTROL`: soft reset, underflow interrupt enable/type/status/clear, current underflow status, and double-buffer pending.
- `ODM*_OPTC_DATA_SOURCE_SELECT`: input/output segment counts and source selectors for segments 0-3.
- `ODM*_OPTC_DATA_FORMAT_CONTROL`: data format and DSC mode.
- `ODM*_OPTC_BYTES_PER_PIXEL`: DSC bytes-per-pixel field.
- `ODM*_OPTC_WIDTH_CONTROL`: segment width and DSC slice width.
- `ODM*_OPTC_INPUT_CLOCK_CONTROL`: input clock gate disable, enable, and clock-on status.
- `ODM*_OPTC_MEMORY_CONFIG`: memory select and memory-select status.
- `ODM*_OPTC_INPUT_SPARE_REGISTER`: full-width spare register field.

These macros are used by ODM combine/split paths, DSC forwarding, and timing generator input routing.

### OTG0 timing generator

Lines 21016-21700 define a broad OTG0 timing-generator family:

- Horizontal and vertical timing: total, blank start/end, sync start/end/control, vertical total min/max/mid, and vertical total control/status.
- Trigger and force controls: TRIGA/TRIGB setup, manual triggers, force-count-now, stereo force next eye, manual force vsync next line, and trigger manual control.
- Core OTG state: OTG control, interlace control/status, pixel data readback, status, current position, frame counters, count control/reset, vertical sync control, snapshot status/control/position/frame.
- Interrupts and double-buffering: interrupt masks/types for vsync/triggers/global-sync events, update lock, double-buffer update pending bits, update instantly, and DRR timing buffer update mode.
- Vertical interrupts: interrupt 0/1/2 positions, enables, statuses, clears, and types.
- CRC capture: CRC control, capture-window coordinates for CRC0/CRC1 window A/B, CRC0-CRC3 data readbacks, and CRC signature masks.
- Static-screen and 3D structure: static-screen event/frame/CPU interrupt/status/override fields; 3D structure enable, update mode, stereo select override, frame-count reset/pending/count.
- Global synchronization: GSL vsync gap, master update mode/lock, clock control, vstartup/vupdate/vready params, global sync status flags, GSL control/window, vupdate keepout, global controls 0-4, and DRR timing interrupt/status/change/window/control fields.
- Miscellaneous request/DSC/update state: M constant DTO fields, request control, DSC start position, pipe update status, and spare register.

This is the densest control-plane section in the chunk. Many OTG0 fields are status, pending, interrupt, or timing latch bits that consumers must sequence around vertical update windows.

### OTG1 beginning

Lines 21702-22136 begin the same timing-generator macro family for OTG1. The visible portion covers:

- Horizontal and vertical timing totals, blanks, syncs, min/max/mid, vertical total control/status, and nominal-vsync status.
- TRIGA/TRIGB trigger controls and manual trigger fields.
- Force-count, stereo, interlace, pixel readback, status, position, frame/vf/hv counts, count control/reset, and vertical sync control.
- Stereo status/control and snapshot status/control/position/frame.
- Interrupt control, update lock, double-buffer update state, master enable, and vertical interrupt 0/1/2 controls.
- CRC control, CRC0/CRC1 capture windows, CRC0-CRC3 data readbacks, and only the first shift definition for `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`.

The rest of OTG1 CRC signature masks and later OTG1 static-screen/global-sync/DRR controls are outside this chunk.

## Control Flow And State

There is no runtime control flow in this header. The implied control flow is in downstream register users:

1. Choose a generated register address from the companion offset/header files.
2. Use these `*_MASK` and `*__SHIFT` macros to pack or extract individual fields.
3. Read/modify/write MMIO registers through AMDGPU display register helpers.
4. Poll or handle status, pending, and interrupt fields where required by hardware sequencing.

The state represented here includes formatter dither/clamp/subsampling state, display pattern generator state, OPP buffer and pipe clock state, OPP CRC state, DSC forwarding routes, performance-monitor counters and interrupts, ODM input routing/underflow/clock state, and OTG0/OTG1 timing, trigger, update, interrupt, CRC, static-screen, global-sync, and DRR state.

## Dependencies

- This file supplies only shift and mask constants. Correct register addresses, base indices, and instance lists must come from the companion DCN 3.5.0 ASIC register offset headers and display block register tables.
- Consumers are AMDGPU DC display code paths that combine these macros with register access helpers such as generated `REG_FIELD`, `REG_SET`, `REG_GET`, or equivalent AMD display macros.
- The macro names are ASIC- and instance-specific. Reusing these masks with another DCN version or a mismatched instance register can silently set the wrong bits.
- Several repeated instance groups depend on external code selecting consistent FMT/DPG/OPPBUF/OPP_PIPE/OPP_PIPE_CRC, ODM, DSCRM, and OTG instances.

## Risks

- Generated-header drift is high impact: a wrong shift or mask can corrupt adjacent packed fields in hardware registers.
- This chunk has partial boundary registers. `FMT0_FMT_BIT_DEPTH_CONTROL` is incomplete at the start, and `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` is incomplete at the end; cross-chunk merging is required for full register coverage.
- Packed-register updates require read/modify/write discipline unless a full-register overwrite is intentional.
- Status, clear, ack, pending, and interrupt fields share registers with enables and configuration fields in several families; careless writes can lose events or clear state unexpectedly.
- Timing-generator and double-buffer fields are sequencing-sensitive. Updating OTG timing, trigger, DRR, or global-sync fields without respecting pending/update-lock semantics can cause display glitches.
- Indexed or readback-style fields, especially CRC and perfmon read selectors, require consumers to follow the hardware access sequence defined outside this header.

## Unresolved Cross-Chunk References

- Previous chunk: full `FMT0_FMT_CONTROL` and the first `FMT0_FMT_BIT_DEPTH_CONTROL` shift/mask definitions.
- Next chunk: completion of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`, `OTG1_OTG_CRC_SIG_BLUE_CONTROL_MASK`, and later OTG1 static-screen/3D/global-sync/DRR/request/update fields.
- Companion files: DCN 3.5.0 register address definitions and AMD display block register tables are needed to map these field masks to actual MMIO addresses.


### chunk_cb5f4afa34b1_0011 lines 22137-24355

# Chunk Research: chunk_cb5f4afa34b1_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 22137-24355

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains C preprocessor constants for register bitfield shifts and masks, not executable code. Every visible API item is a `#define` whose name follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`.

The range starts inside the `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` register: the red-field shift for that register is outside this chunk, while the green-field shift and both masks are visible. It then finishes the tail of the OTG1 mask block, covers the full OTG2 output timing generator mask block, covers most of the OTG3 output timing generator mask block, and ends inside `DC_I2C_READ_REQUEST_INTERRUPT`, after only the DDC1 read-request masks are visible.

After OTG3, the chunk also defines shared display timing, OPTC, ODM memory-power, perfmon15, and DC I2C controller fields.

## APIs And Data Defined

- The public API surface is a generated macro table for DCN 3.5.0 register fields. Consumers include this header to pass field shifts and masks into AMD display register update helpers.
- Shift macros encode the starting bit position of a field, for example `OTG2_OTG_CONTROL__OTG_MASTER_EN__SHIFT 0x0`, `OTG3_OTG_GLOBAL_CONTROL2__DCCG_VUPDATE_MODE__SHIFT 0x1f`, and `DC_I2C_CONTROL__DC_I2C_TRANSACTION_COUNT__SHIFT 0x14`.
- Mask macros encode the bitfield mask in the register word, for example `OTG2_OTG_STATUS__OTG_V_UPDATE_MASK 0x00000008L`, `ODM_MEM_PWR_CTRL__ODM_MEM7_PWR_FORCE_MASK 0x30000000L`, and `DC_I2C_DATA__DC_I2C_INDEX_WRITE_MASK 0x80000000L`.
- The visible OTG1 tail includes CRC signature masks, static-screen control, 3D structure control, global swap lock and GSL windows, master/global update controls, DRR timing status/ranges, M_CONST DTO phase/modulo, DSC start position, pipe update status, and spare register fields.
- OTG2 appears as a complete repeated timing-generator field set: horizontal and vertical timing, min/max/mid vertical total and dynamic refresh rate controls, trigger A/B controls, force-count and force-vsync controls, stereo/interlace/status/readback counters, snapshot and interrupt controls, update locks and double-buffer status, vertical interrupt windows, CRC controls/data, static-screen controls, global sync/update controls, GSL, DRR, DTO, DSC, pipe update, and spare fields.
- OTG3 appears with the same repeated structure as OTG2 through `OTG3_OTG_SPARE_REGISTER`, covering timing, triggers, status counters, interrupts, CRCs, static screen, global sync/update, GSL, DRR, DTO, DSC, and pipe-update fields.
- Shared post-OTG fields include `GSL_SOURCE_SELECT` for ready-source and timing-sync selection, `OPTC_CLOCK_CONTROL` for display clock gating/test-clock state, `ODM_MEM_PWR_CTRL`/`ODM_MEM_PWR_CTRL3`/`ODM_MEM_PWR_STATUS` for ODM memory power modes and states, and `OPTC_MISC_SPARE_REGISTER`.
- `DC_PERFMON15_*` defines a performance monitor block: counter control selectors, counter state/selection bits for counters 0-7, perfmon run/count-off control, counter interrupt status/ack bits, current value low/high fields, and read selectors.
- `DC_I2C_*` defines the display I2C engine field API: control, arbitration, interrupt control, software status, DDC1-DDC5 hardware status, DDC1-DDC5 speed/setup, four transaction descriptors, indexed data buffer access, EDID detect control, and the beginning of read-request interrupt fields.

## Control Flow

There is no runtime control flow in this chunk. The control flow is generated indirectly when display driver code composes register read/modify/write operations with these macros.

The typical consuming flow is:

1. A DCN 3.5.0 implementation includes this `dcn_3_5_0_sh_mask.h` header together with the matching offset header.
2. Register tables or helper macros select a register name and field name, using token-pasted `__SHIFT` and `_MASK` constants.
3. Register update helpers shift a field value by the `__SHIFT` amount, mask it with the `_MASK` value, and merge it into the MMIO register word.
4. Hardware state changes when those computed writes target OTG, OPTC, ODM, perfmon, or DC I2C registers.

Within the hardware behavior modeled by the fields, visible control relationships include OTG enable/disable and clock/reset sequencing, update-lock and double-buffer commit timing, interrupt mask/status/ack/clear paths, DRR event and vertical-total update handling, trigger A/B edge detection and manual trigger paths, CRC capture and pending status, GSL sync windows, and I2C transaction start/stop/count plus arbitration and interrupt completion.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Its constants define the bit layout used to mutate hardware MMIO state in consumers.
- OTG state represented in this chunk includes timing totals and blank/sync windows, master enable state, interlace/stereo state, live status counters, frame/vblank/hblank state, vertical interrupt status, CRC result fields, static screen detection, update-lock state, GSL sync status, DRR update status, DSC start position, and pipe update pending flags.
- Shared OPTC/ODM fields affect display clock gating and ODM memory power state when programmed by consumers.
- Perfmon15 fields affect counter event selection, start/stop gating, count-off interrupt behavior, current counter values, and interrupt acknowledgement.
- DC I2C fields affect DDC channel selection, software/hardware transfer ownership, abort/reset behavior, transaction descriptors, data-buffer index/data access, EDID detect timing, DDC speed/setup, and completion/read-request interrupt state.
- Several fields are write-one or clear/ack style by naming convention, such as `*_CLEAR`, `*_ACK`, and `*_INT_STATUS`; incorrect use can lose interrupts or leave stale status pending.

## Dependencies

- This header is meaningful only with the matching DCN 3.5.0 register offset header, which supplies the addresses for the registers whose fields are described here.
- Consumers depend on AMD display register helpers that accept shift/mask pairs, commonly through generated register-field tables and macros in the DRM AMD display code.
- OTG field consumers are expected in output timing generator, OPTC, IRQ, DRR, CRC, global sync lock, stereo/interlace, DSC positioning, and pipe update paths.
- DC I2C fields depend on the display DDC/I2C engine code that arbitrates software and firmware/hardware ownership, schedules transaction descriptors, reads/writes the indexed data buffer, and handles EDID-detect/read-request interrupts.
- Perfmon15 fields depend on display performance-monitor code that selects events, controls run windows, reads counter values, and acknowledges counter interrupts.
- Numeric values are generated ASIC contract data; correctness depends on AMD's register database/generator rather than local derivation.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers will fail to compile if register names, field names, or suffixes are changed.
- Shift and mask values must stay paired. A matching name with a wrong numeric value can compile cleanly while programming the wrong bits.
- Repeated OTG1/OTG2/OTG3 register blocks are intentionally similar but instance-specific. Copying an OTG2 field into OTG3, or vice versa, can produce silent wrong-instance programming.
- Many fields are single-bit control/status/ack bits packed beside multi-bit selectors. A wrong mask width can corrupt adjacent control bits, especially in interrupt, update-lock, GSL, DRR, and I2C arbitration registers.
- Fields ending in `_MASK_MASK`, such as `DC_I2C_READ_REQUEST_INTERRUPT__DC_I2C_DDC1_READ_REQUEST_MASK_MASK`, are not duplicate suffix mistakes in this generated style: the register field itself is named `..._MASK`, and the macro suffix adds the mask role.
- This chunk begins and ends inside register definitions. Chunk-local validation will falsely report missing paired macros for the first `OTG1_OTG_CRC_SIG_RED_GREEN_MASK` field and the later `DC_I2C_READ_REQUEST_INTERRUPT` DDC2-DDCVGA masks unless adjacent chunks are considered.
- Hardware status and interrupt fields are volatile by nature. Consumers must not treat values represented by these masks as stable cached state.
- ODM memory-power and clock-gating fields are sensitive to sequencing. Incorrect programming could leave display blocks inaccessible or incorrectly powered during active scanout.
- DC I2C transaction count, data-buffer index, start/stop, stop-on-NACK, and arbitration fields are tightly coupled; a wrong field definition can cause EDID/DDC hangs, partial reads, or conflicts with firmware-owned transfers.

## Unresolved Cross-Chunk References

- Lines before 22137 contain the missing beginning of `OTG1_OTG_CRC_SIG_RED_GREEN_MASK`, including at least `OTG_CRC_SIG_RED_MASK__SHIFT`, and earlier OTG1 definitions.
- Lines after 24355 contain the remaining masks for `DC_I2C_READ_REQUEST_INTERRUPT`, including DDC2-DDC6/DDCVGA read-request masks and likely the final ack-enable/int-type masks.
- The surrounding file contains additional register-field blocks not visible here, so full generated-header consistency cannot be established from this chunk alone.
- The matching offset header and register access code are outside this chunk; this report cannot verify absolute MMIO addresses or the concrete call sites that use these field macros.
- Hardware semantics for selector enumerations are not encoded here. Values for fields such as trigger source selection, GSL timing sync selection, DRR average-frame mode, I2C DDC select, and perfmon event/read selectors must be resolved from register documentation or consuming code.


### chunk_b99677e9a703_0012 lines 24356-26573

# Chunk Research: chunk_b99677e9a703_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 24356-26573

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The visible range starts inside `DC_I2C_READ_REQUEST_INTERRUPT`, after the shift definitions and DDC1 masks, and ends inside `VPG0_VPG_MPEG_INFO0`, before that register's last two masks. Complete visible groups cover DIO scratch/power/link controls, HPD0-HPD4 hotplug-detect fields, `DC_PERFMON16`, DP AUX0-AUX4 register fields, and the start of VPG0 generic-packet metadata fields.

## APIs And Data Defined

- The API surface is a generated macro namespace of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the field bit offset within a 32-bit hardware register.
- `_MASK` macros define the field bit mask as hexadecimal literals with an `L` suffix.
- These macros pair with same-named register offsets from the matching DCN 3.5.0 offset header and are consumed by register read/modify/write helpers and register-table macros elsewhere in AMD display code.
- This chunk contains 2,218 visible `#define` lines.

Major visible register families:

- `DC_I2C_READ_REQUEST_INTERRUPT`: DDC2-DDC6 and DDCVGA read-request occurrence, interrupt, acknowledge, mask bits, plus global acknowledge-enable and interrupt-type masks. The matching shifts and DDC1 masks are before the chunk.
- `DIO_*`: scratch registers `DIO_SCRATCH0` through `DIO_SCRATCH7`; DisplayPort ALPM wake status for DIGA-DIGG; DIO memory power status/control/light-sleep force fields; DIO power-management reset/busy bits; HDMI Rx status timer fields; and link encoder-selection fields for `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL`.
- `HPD0_*` through `HPD4_*`: repeated hotplug-detect interrupt status/control, HPD timer/enable control, fast-train delay/enable, and connect/disconnect debounce filter fields. HPD5 is not visible in this chunk.
- `DC_PERFMON16_*`: performance counter selection/control, counter state selection for counters 0-7, perfmon run/report/control state, interrupt status/ack bits, current value low/high, and read selection fields.
- `DP_AUX0_*` through `DP_AUX4_*`: five repeated AUX channel field sets covering channel enable/reset/control, software transaction control, register arbitration, interrupt control, software and link-service status/data windows, DPHY TX/RX timing/status, GTC sync control/error/controller/status, and AUX PHY wake control.
- `VPG0_*`: generic packet access/data bytes, frame-update and immediate-update bits for generic slots 0-14 with matching pending bits, generic lock/conflict status, VPG/GSP memory power state, ISRC access/data bytes, and the first half of MPEG info0 fields.

## Control Flow

There is no runtime control flow in this range. The macros influence runtime behavior only when included by C code that builds field updates for MMIO registers.

Typical consuming flow:

1. A DCN 3.5 display source includes this `*_sh_mask.h` header and the matching `dcn_3_5_0_offset.h`.
2. Register helper macros paste a symbolic register and field name into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. The helper clears the masked bits, shifts the caller's value by the shift constant, masks it, and writes the resulting 32-bit value to the MMIO register identified by the offset header.
4. Status paths read a register and use the same mask/shift pair to extract interrupt, state, byte-count, pending, or error fields.

The control decisions themselves are outside this header, but wrong constants here can redirect branch decisions in consumers that poll HPD status, AUX completion/error bits, perfmon interrupt bits, GTC sync status, or VPG update-pending flags.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware register bit layout and are compile-time data.
- State affected by consumers includes DDC read-request interrupt acknowledgement/masking, DIO scratch and power-management registers, link-to-encoder selection, HPD interrupt/debounce/fast-train behavior, DC performance monitor configuration and interrupt status, DP AUX transaction state, AUX low-speed update state, AUX DPHY timing, AUX GTC sync lock/error state, AUX PHY wake handshakes, and VPG generic-packet update state.
- Many register families expose paired status and acknowledge bits in one register block, for example HPD interrupt ack/en bits, AUX software/link-service done/ack/mask bits, GTC sync error ack bits, perf counter interrupt status/ack bits, and VPG conflict clear.
- Repeated blocks are state-equivalent across instances but target distinct hardware channels: HPD0-HPD4, DP_AUX0-DP_AUX4, DIO_LINKA-DIO_LINKF, and DIGA-DIGG ALPM/power fields.

## Dependencies

- The matching register offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies bit positions, not MMIO addresses.
- Consumers rely on AMD display register helper macros that combine `*_MASK` and `*__SHIFT` constants for read/modify/write operations.
- The DP AUX definitions are normally used with AUX/DDC/HPD logic in AMDGPU display code; actual transaction sequencing, timeout policy, and error handling are outside this generated header.
- HPD fields depend on IRQ/hotplug code that interprets `DC_HPD_INT_STATUS`, `DC_HPD_SENSE`, `DC_HPD_RX_INT_STATUS`, and the control ack/en bits.
- `DC_PERFMON16_*` fields depend on DC performance-monitor infrastructure that chooses event IDs, counted-value type, counter control selection, report count, and interrupt mode.
- VPG0 fields depend on generic stream-packet programming code that writes indexed packet bytes and coordinates frame or immediate updates.

## Risks And Invariants

- Exact bit-layout fidelity is the main invariant. A changed shift or mask can silently write the wrong field in a hardware register.
- Shift and mask pairs must remain consistent. For each field, the mask must align with the bit position and width implied by the shift.
- Repeated instance blocks must remain structurally identical where the hardware is identical. HPD0-HPD4 and DP_AUX0-DP_AUX4 are copy-shaped blocks; an instance-specific typo would compile but target the wrong field semantics for one connector/AUX channel.
- Some fields intentionally share the same bit position and mask under different names, especially `AUX_SW_USE_AUX_REG_REQ`/`AUX_SW_PENDING_USE_AUX_REG_REQ` and `AUX_DMCU_USE_AUX_REG_REQ`/`AUX_DMCU_PENDING_USE_AUX_REG_REQ`. Duplicate-mask checks must treat these as aliases, not automatic errors.
- Several macros contain field names ending in `MASK`, producing names like `...__AUX_SW_DONE_MASK_MASK` and `...__DC_I2C_DDC2_READ_REQUEST_MASK_MASK`. This is expected for hardware fields named `*_MASK`.
- Status/ack/control bits often sit in the same register word. Consumers must use masked updates carefully to avoid acknowledging or clearing unrelated pending events.
- The requested range is not a standalone syntactic or semantic unit: it starts in the middle of one register field set and ends in the middle of another.
- Because this is a generated ASIC contract, manual edits should be treated as high risk unless validated against the original register database and existing DCN 3.5.0 driver behavior.

## Unresolved Cross-Chunk References

- Lines before 24356 contain the `DC_I2C_READ_REQUEST_INTERRUPT` shift definitions and DDC1 masks that pair with the DDC2-DDCVGA masks visible here.
- Lines after 26573 contain the remaining `VPG0_VPG_MPEG_INFO0` masks, the `VPG0_VPG_MPEG_INFO1` fields, subsequent VPG/AFMT/audio packet field blocks, and the eventual closing region of the header.
- HPD5 and possible later HPD-related fields are outside this chunk, so the full hotplug instance count cannot be confirmed from this range alone.
- DP_AUX5 or later AUX instances, if present for this ASIC, are outside the requested range.
- Register offsets, base indices, and absolute MMIO addresses are not visible here and must be resolved from the matching offset/base headers.
- The actual users of these masks and shifts are outside the chunk, so runtime expectations such as write-one-to-clear behavior, polling loops, and timeout/error policy must be verified in consumer source files.


### chunk_425e6a77185d_0013 lines 26574-28795

# Chunk Research: chunk_425e6a77185d_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 26574-28795

## Scope

This chunk is a generated AMD DCN 3.5.0 ASIC register shift/mask header segment. It contains preprocessor constants only: each hardware bitfield normally appears as a `__SHIFT` macro and a matching `_MASK` macro, with no functions, structs, executable statements, or include logic. The visible range contains 2,219 `#define`s: 1,113 shift definitions and 1,106 mask definitions.

The chunk starts in the middle of the `VPG0_VPG_MPEG_INFO0` field set and ends in the middle of the `DIG1_HDMI_GENERIC_PACKET_CONTROL10` field set, so both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Exposed Interface

The public interface is the macro namespace consumed by AMDGPU/DC display code through register access helpers. The definitions encode bit positions and masks for packed MMIO register fields. Callers typically combine a register address macro from a sibling offset header with these `_SHIFT` and `_MASK` names through generated helper tables or register read-modify-write macros.

Major macro families in this slice:

- `VPG0_*` MPEG infoframe fields for the tail of VPG0 MPEG metadata.
- `AFMT0_*` audio formatter fields for HDMI/DP audio packet layout, channel status, CRC, ramp test controls, status/acks, infoframe source/update, audio source selection, and AFMT memory power state.
- `DME0_*` metadata engine control and memory power fields.
- `DIG0_*` digital frontend/backend, HDMI packet, HDMI ACR, AFMT bridge, TMDS, CRC, FIFO, and generic packet control fields.
- `DP0_*` DisplayPort link, pixel format, stream timing, DPHY/FEC/training/test/CRC, secondary data packet, MST/MSE/MSO, DSC, metadata, ALPM, generic secondary packet, and AUX-less ALPM fields.
- `VPG1_*`, `AFMT1_*`, and `DME1_*`, mirroring the same video packet generator, audio formatter, and metadata-engine concepts for instance 1.
- `DIG1_*` digital and HDMI fields for instance 1 up to the start of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`.

The naming convention carries semantic structure:

- Prefix before the first double underscore names the register, such as `DP0_DP_SEC_CNTL6`.
- Text after the double underscore names the bitfield, such as `DP_SEC_GSP7_SEND_PENDING`.
- `__SHIFT` gives the bit offset.
- `_MASK` gives the already shifted bit mask, usually with an `L` suffix.

## Control Flow

There is no runtime control flow in this chunk. Hardware control flow is implied by status/command field pairs:

- Send/continuous/pending/active/deadline-missed fields for HDMI generic packets and DP secondary data packets.
- Interrupt/ack/mask fields for HDMI errors, DP video stream disable, FIFO/TU overflow, DPHY CRC, and AUX-less ALPM wake events.
- Double-buffer and update fields such as VPG generic packet frame/immediate update controls, HDMI generic packet update lock disable, DP MSE SAT update, DP DB pending/taken/taken-clear, and metadata DB pending/taken/clear.
- Power-control fields such as `*_MEM_PWR_DIS`, `*_MEM_PWR_FORCE`, and `*_MEM_PWR_STATE`.

Consumers of this header drive behavior by writing these fields in the correct order around hardware state machines. This file only provides the constants needed to address those fields.

## State Modeled by the Macros

The register fields visible here model several DCN display-output state machines:

- Video packet generator state: generic packet access/data, GSP frame and immediate update controls, generic status, ISRC data, MPEG info bytes, and VPG memory power state. In this chunk VPG0 is only represented by the final MPEG fields, while VPG1 has broader coverage.
- Audio formatter state: HDMI audio/VBI packet controls, IEC 60958 channel status words, audio infoframe fields, audio CRC controls/results, ramp-test controls, FIFO overflow and audio enable status, channel swapping, layout override, stream ID, HBR override, source selection, and AFMT memory power state.
- Metadata engine state: requestor ID, stream type, engine enable, DB pending/taken/taken-clear/disable, transmission-missed flags, and DME memory power fields.
- DIG/HDMI state: frontend source selection, FIFO calibration/reset/error, output CRC, HDMI metadata packet generation, HDMI scrambling/deep color/control/status, ACR packet generation and N/CTS values, VBI/ACP/ISRC/null/GC packets, audio/MPEG infoframes, 15 HDMI generic packet slots, generic-packet line scheduling, immediate-send pending bits, HDMI DB handshake, TMDS pattern/control/DC-balancer fields, and DIG version.
- DisplayPort state: link training complete/status, pixel encoding/depth/PPC mode, lane count, stream enable/status/disable-defer, steer FIFO/TU overflow, MSA misc and timing parameters, M/N generation, link framing, DPHY FEC/scrambler/bypass/training/test symbols/PRBS/CRC/MST CRC/fast training, secondary-data packet controls, audio timestamp/N/M fields, MSE SAT and rate controls/status, MSO controls, DSC enable/control, DB handshake, metadata transmission, ALPM sleep/standby/wakeup sequencing, GSP8-GSP11 controls, GSP enable DB status, and AUX-less ALPM timing/interrupt fields.

## Dependencies

This header segment depends on the generated register-address companion headers and the AMD DC register-access macros that know how to combine register addresses, masks, and shifts. By itself it does not define addresses or perform access.

Likely direct consumers are DCN 3.5 display code under AMDGPU DRM, especially modules configuring:

- HDMI/DP stream setup and packet scheduling.
- Audio formatter programming.
- DisplayPort link training, MST/MSE/MSO, DSC, FEC, and ALPM.
- VPG and DME generic/metadata packet injection.
- Register field tables built from generated `*_MASK_SH_LIST_*` style macros in nearby DCN headers.

The instance suffixes (`0`, `1`) imply that higher-level code chooses the correct register block based on link/pipe/engine instance. Cross-instance consistency matters because many AFMT/DME/DIG fields are repeated with only the instance prefix changed.

## Risks and Gotchas

- The file is generated hardware ABI data. Manual edits can silently corrupt register programming even if the code still compiles.
- Shift/mask mismatches are especially dangerous because the compiler cannot validate that a `_MASK` corresponds to its `__SHIFT`.
- This chunk contains fields with write-one-to-clear or handshake semantics visible by name, such as `*_ACK`, `*_CLR`, `*_PENDING`, `*_TAKEN`, and `*_MISSED`. Callers must preserve hardware-required ordering and avoid broad writes that clear unrelated status bits.
- Several fields are status or result fields, for example CRC result/valid, FIFO error/calibrated, HDMI active/error status, DPHY FEC active/ready status, and ALPM current/wakeup state. Treating these as ordinary writable controls would be a logic bug in consumers.
- Repeated generic packet fields are dense and patterned (`HDMI_GENERIC0` through `HDMI_GENERIC14`, `DP_SEC_GSP*`). Off-by-one instance/slot mapping errors are easy when generating tables from these names.
- Boundary incompleteness is material: the first visible `VPG0_VPG_MPEG_INFO0` macros are only the MB1/MB2 masks, without the checksum/MB0 shifts and masks in the preceding lines; the final `DIG1_HDMI_GENERIC_PACKET_CONTROL10` register lacks its later shift definitions and all masks in this chunk.
- Macro names ending in `_MASK_MASK` are not duplicated typos in this context; they represent fields whose hardware name itself ends in `MASK`, followed by the generated mask suffix.

## Unresolved Cross-Chunk References

- Lines before 26574 complete `VPG0_VPG_MPEG_INFO0`, including checksum and MB0 fields, and contain earlier VPG0 generic/ISRC definitions needed for a full VPG0 report.
- Lines after 28795 complete `DIG1_HDMI_GENERIC_PACKET_CONTROL10` with GSP8-GSP14 pending shifts, the line mask, and all pending masks, then continue into additional DIG1/HDMI fields.
- Earlier/later chunks are needed to compare all instance families. This range includes full `DP0` coverage but no `DP1`, partial `DIG1`, and only the tail of `VPG0`.
- Address macros for these field names are outside this file or outside this chunk; validating register offsets and access ordering requires the corresponding `*_offset.h`/register-list headers and the DCN 3.5 implementation code that consumes them.


### chunk_21ec59b67af7_0014 lines 28796-31013

# Chunk Research: chunk_21ec59b67af7_0014

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 28796-31013

## Scope

This chunk is a generated AMD DCN 3.5.0 register shift/mask header segment. It contains 2,218 preprocessor exports and no C functions, structs, enums, storage definitions, includes, or executable statements. The API surface is entirely `#define` constants using the naming pattern `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.

The constants describe bit positions and masks for display engine register fields in the `DIG1`, `DP1`, `VPG2`, `AFMT2`, `DME2`, `DIG2`, and beginning `DP2` blocks. Runtime code uses these macros indirectly through AMD display register access helpers to compose, update, and decode memory-mapped hardware register values.

## API Surface

The chunk begins in the middle of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`, covering the high `HDMI_GENERIC*_EN_DB_PENDING` fields and the `HDMI_GENERIC14_LINE` mask. It then completes the `DIG1` HDMI/TMDS tail: double-buffer status/control, HDMI ACR CTS/N fields for 32/44/48 kHz families, ACR status, audio format clock control, backend source/HPD selection, TMDS sync/control characters, DC balancer fields, and TMDS generated-control fields for lanes/control bits 0-3.

The `DP1` section is the largest complete block in this span. It exports masks and shifts for DisplayPort link status, pixel format, MSA colorimetry/configuration/misc/timing, video stream control, steer FIFO, video M/N timing, link framing, HBR2 test pattern, VBID/MSA placement, video-disable interrupt state, DPHY control/training/symbol/8b10b/PRBS/scrambler/CRC/Fast Training fields, secondary data packet control/framing/audio timestamp/audio M/N packet fields, MST MSE rate and slot allocation tables/status, DPIA spare bits, MSO control, DSC control, expanded secondary packet controls, double-buffer control, metadata transmission, ALPM and AUX-less ALPM controls, and GSP8-GSP11 controls/status.

The `VPG2` section provides generic packet data access, four byte-wide generic packet data fields, generic stream packet frame-update and immediate-update controls with pending bits for generic packets 0-14, generic status, memory power control, ISRC access/data, and MPEG info packet payload fields.

The `AFMT2` section exports audio formatter masks for VBI packet control, audio packet timing/layout/channel control, audio infoframe bytes, IEC 60958 channel-status fields, audio CRC control/result/status, ramp generator control, infoframe control, audio source select, and memory power state.

The `DME2` section defines dynamic metadata engine controls, including metadata enable, line reference, HDMI metadata line, and memory power controls.

The `DIG2` section mirrors much of the earlier `DIG1` digital/HDMI/TMDS surface for the second digital engine: frontend enable/reset/source selection, output CRC, clock/test/random patterns, FIFO control and calibration state, HDMI metadata/control/status/audio/ACR/VBI/infoframe controls, generic packet controls 0-10, HDMI general control, HDMI double-buffer control, ACR values/status, AFMT clock control, backend routing, and TMDS controls.

The chunk then starts the `DP2` block and reaches the first field of `DP2_DP_MSO_CNTL`. Visible `DP2` exports cover link/pixel/MSA/video/DPHY/CRC/fast-training/secondary-packet/MST-MSE timing and allocation fields analogous to the earlier `DP1` register set.

## Control Flow

There is no direct control flow in this chunk. The only operational effect occurs at compile time when the C preprocessor makes the constants available to code that includes `dcn_3_5_0_sh_mask.h`.

Consumer control flow is external: driver code chooses a register, combines a field value with the corresponding `__SHIFT` and `_MASK`, writes it through register helper macros, or reads a register and decodes fields using these constants. Hardware state machines then act on fields such as `*_SEND`, `*_PENDING`, `*_ACK`, `*_LOCK`, `*_ENABLE`, interrupt mask/clear bits, ALPM sequencing bits, DPHY training fields, and MST slot-allocation update bits.

## State Model

This chunk defines symbolic access to hardware register state; it does not allocate software state. The state represented by these constants includes:

- HDMI generic packet line scheduling, immediate sends, double-buffer pending state, ACR N/CTS values, error status, AVMUTE/general-control state, infoframe and VBI packet control, deep color and scrambling settings.
- Digital backend/frontend routing state, FIFO calibration/reset/error state, test pattern/CRC/readback state, and TMDS encoding/test/DC-balance state.
- DisplayPort link training, pixel/MSA/video timing, DPHY training/scrambling/CRC/FEC/fast-training status, secondary packet transmission, MST MSE rate/SAT allocation, MSO, metadata, and ALPM/AUX-less ALPM state.
- VPG and AFMT packet/audio state for the second instance, including packet payload bytes, frame/immediate update pending flags, audio channel metadata, CRC, and power state.

Most definitions are paired shift/mask constants. Correct use requires matching the shift and mask for the same register field; mixing instances, such as `DIG1` with `DIG2` or `DP1` with `DP2`, can silently write the wrong hardware block.

## Dependencies

The macros depend on the generated register naming and layout contract for AMD DCN 3.5.0 ASIC headers. The companion offset header, `dcn_3_5_0_offset.h`, supplies register addresses; this file supplies bitfield positions and masks. Known include consumers visible in the repository include DMUB DCN 3.5 code paths that include both `dcn/dcn_3_5_0_offset.h` and `dcn/dcn_3_5_0_sh_mask.h`, for example `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`.

No local include guards or helper macros are visible in this chunk; they are outside the requested line range. The constants also depend on external register access helpers in AMD display code, but those helpers are not defined in this span.

## Risks

The main risk is register-definition drift. These generated constants must match the hardware specification and companion offset header exactly; a wrong bit shift or mask can cause bad display programming, missed interrupts, stuck pending bits, broken audio/video packet timing, link-training failures, incorrect MST slot allocation, or power-state sequencing issues.

Several fields are status, pending, ack, clear, or mask bits. Driver writers must preserve write-one-to-clear and read-only semantics from the hardware spec; this header does not encode access permissions. The `L`-suffixed hex constants are intended as 32-bit register masks, but their C type may be `long`, so consumers should avoid assumptions that depend on signedness or width beyond normal register-helper usage.

The repeated instance structure increases copy/paste risk. `DIG1` and `DIG2`, and `DP1` and `DP2`, expose nearly identical field names with different prefixes. Automated generation reduces risk, but manual references in driver code can still accidentally target the wrong instance.

## Unresolved Cross-Chunk References

The first visible line is not the start of `DIG1_HDMI_GENERIC_PACKET_CONTROL10`. Earlier lines in the previous chunk define `HDMI_GENERIC14_LINE__SHIFT` and `HDMI_GENERIC0` through `HDMI_GENERIC7` pending shifts for the same register. This report treats `DIG1_HDMI_GENERIC_PACKET_CONTROL10` as partial.

The final visible line is only `DP2_DP_MSO_CNTL__DP_MSO_NUM_OF_SSTLINK__SHIFT`. The remaining `DP2_DP_MSO_CNTL` shifts/masks and following `DP2_DP_MSO_CNTL1` fields continue after line 31013 in the next chunk.

The file-level include guard, generation metadata if any, full macro namespace, and later instances beyond the start of `DP2_DP_MSO_CNTL` are outside this chunk. The exact runtime call sites for every individual field are also outside this chunk and should be resolved from the merged per-file report or consumer-source research.


### chunk_fb7d7f628d2f_0015 lines 31014-33232

# Chunk Research: chunk_fb7d7f628d2f_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 31014-33232

## Scope

This chunk is a generated AMD DCN 3.5 register field header slice. It contains only preprocessor constants, all in the `#define <register>__<field>__SHIFT` and `#define <register>__<field>_MASK` style. These constants form a hardware register bitfield API for display driver code that needs to compose, update, or decode MMIO register values.

The range begins one line after the first field of `DP2_DP_MSO_CNTL`, so the `DP_MSO_NUM_OF_SSTLINK__SHIFT` definition is outside this chunk while the matching mask is inside it. The range ends inside `AFMT4_AFMT_AUDIO_INFO0`; only the shift fields and the checksum mask are visible, with the remaining masks continuing after line 33232.

The visible macro groups cover:

- `DP2_*` continuation: DisplayPort instance 2 MSO, DSC, secondary packet/GSP, double-buffering, MSA/VBID, ALPM, auxless ALPM, and GSP8-GSP11 controls.
- `VPG3_*`: video packet generator 3 generic packet access/data, GSP update controls, status, memory power, ISRC, and MPEG info fields.
- `AFMT3_*`: audio formatter 3 VBI/audio packet controls, audio infoframes, IEC 60958 channel status, CRC, ramp, status, source, and memory power fields.
- `DME3_*`: display micro-engine control and memory-control fields.
- `DIG3_*`: digital encoder 3 frontend/backend, HDMI, TMDS, FIFO, CRC, metadata, ACR, generic-packet, and test-pattern fields.
- `DP3_*`: DisplayPort instance 3 link, stream, DPHY, secondary packet, MST/MSE, MSO, DSC, ALPM, auxless ALPM, DB, MSA/VBID, and GSP controls.
- `VPG4_*`: video packet generator 4 fields mirroring the visible `VPG3_*` packet/status/power/ISRC/MPEG groups.
- `AFMT4_*` start: audio formatter 4 VBI control, audio packet control 2, and the beginning of audio infoframe 0.

## APIs And Data Structures

The API surface is the macro namespace itself. No C functions, structs, enums, or inline helpers are defined in this chunk. Each register field generally appears as a pair:

- `...__SHIFT` gives the bit offset to use when packing or extracting the field.
- `..._MASK` gives the already-positioned mask for isolating the field in a 32-bit register value.

The macros are partitioned by hardware block and instance number. `DP2_` and `DP3_` represent separate DisplayPort link instances with mostly parallel register layouts. `VPG3_`/`VPG4_`, `AFMT3_`/`AFMT4_`, `DME3_`, and `DIG3_` represent the companion packet/audio/encoder blocks for related display pipelines.

The most prominent field families are:

- DisplayPort secondary-data and generic stream packet controls: `DP*_DP_SEC_CNTL2` through `DP*_DP_SEC_CNTL7`, `DP*_DP_GSP8_CNTL` through `DP*_DP_GSP11_CNTL`, and `DP*_DP_GSP_EN_DB_STATUS`.
- DisplayPort transport/link programming: `DP3_DP_LINK_CNTL`, `DP3_DP_PIXEL_FORMAT`, `DP3_DP_CONFIG`, `DP3_DP_VID_STREAM_CNTL`, `DP3_DP_STEER_FIFO`, `DP3_DP_VID_TIMING`, `DP3_DP_LINK_FRAMING_CNTL`, DPHY training/CRC/scrambler/FEC-adjacent symbol controls, and MST/MSE slot allocation registers.
- DisplayPort low-power and update controls: `DP*_DP_ALPM_CNTL`, `DP*_DP_AUXLESS_ALPM_CNTL1` through `CNTL5`, and `DP*_DP_DB_CNTL`.
- HDMI/TMDS programming for DIG3: HDMI control/status/audio/ACR/VBI/infoframe/generic-packet registers, TMDS control-character and DC-balancer registers, and backend/AFMT bridge control.
- VPG generic packet state: indexed packet data access, per-generic-packet frame and immediate update request bits with corresponding pending bits, generic lock/conflict status, memory power controls, ISRC data bytes, and MPEG infoframe bytes.
- AFMT audio state: audio layout and channel selection, audio infoframe bytes, IEC 60958 channel-status bits, audio CRC control/result, ramp controls, packet enable/send settings, and audio source selection.

## Control Flow

There is no runtime control flow in the chunk. The preprocessor exposes constants that other driver code can use in register read/modify/write sequences. The implicit control-flow pattern for consumers is:

1. Select an instance-specific register macro from the companion address header or register table.
2. Use the matching `__SHIFT` and `_MASK` macros from this file to pack a field value or decode a field from a readback value.
3. Write the composed value to hardware, or poll/read status fields such as pending, active, conflict, lock, CRC, MST slot allocation, DB taken, and GSP send status bits.

The chunk itself cannot show those call sites, but the naming makes several hardware sequencing points visible. `*_SEND`, `*_SEND_PENDING`, `*_SEND_ACTIVE`, `*_SEND_IN_IDLE`, `*_FRAME_UPDATE`, `*_IMMEDIATE_UPDATE`, `*_PENDING`, `*_DB_PENDING`, `*_DB_TAKEN`, and `*_EN_DB_DISABLE` fields are meant to coordinate packet updates and double-buffered register latching. `*_DEADLINE_MISSED` fields expose failure status for scheduled secondary packets.

## State

The state represented here is hardware register state, not software-owned variables.

For `DP2`, this chunk continues from an earlier DP2 block and covers late DisplayPort packet/update state. It defines MSO stream enables for secondary packets, a DSC mode bit, GSP1-GSP7 send and line-number controls, GSP0-GSP11 double-buffer disable/status bits, DB latch status, MSA/VBID misc fields, metadata transmission controls, ALPM/auxless ALPM timing and wake fields, and GSP8-GSP11 packet fields.

For `DIG3` and `DP3`, the chunk contains a broad instance-3 pipeline surface. `DIG3` holds HDMI/TMDS encoder state, including generic packet enable/send/status bits, ACR N/CTS values and readback status, audio packet controls, FIFO watermarks, CRC/test-pattern controls, and TMDS serializer/control-character fields. `DP3` starts at basic link and stream controls, then proceeds through DPHY training/symbol/CRC controls, secondary audio/data packet controls, MST allocation tables and status, MSA timing, MSO/DSC, DB status, ALPM, auxless ALPM, and GSP8-GSP11 controls.

For `VPG3`/`VPG4`, the visible state is packet-generator data and update state. Both instances expose indexed generic-packet data bytes, per-packet frame/immediate update triggers and pending bits for generic packet slots 0-14, lock/conflict status, memory light-sleep controls, ISRC data access, and MPEG infoframe bytes.

For `AFMT3`/`AFMT4`, the visible state is HDMI/DP audio packet formatting. AFMT3 is complete in this chunk and includes VBI/audio packet controls, audio infoframe fields, 60958 channel-status fields, CRC/ramp/status controls, packet send controls, source control, and memory power bits. AFMT4 begins the same pattern but is cut off during `AFMT4_AFMT_AUDIO_INFO0`.

## Dependencies

The chunk depends on the surrounding generated header contract:

- Consumers must know the corresponding register addresses, usually from the matching `dcn_3_5_0_offset.h` or register-list headers. This chunk only defines field positions and masks, not register addresses.
- The macros assume 32-bit register fields; masks use `L`-suffixed hexadecimal constants such as `0x000000FFL` and `0xF0000000L`.
- Field names and instance prefixes must remain synchronized with AMD display driver register access tables and generated `reg_helper` style macros that expect `<register>__<field>__SHIFT` and `<register>__<field>_MASK` naming.
- The DisplayPort, HDMI, VPG, AFMT, DME, and DIG hardware blocks are coupled operationally even though this file has no explicit includes or type references in the visible range.

No local include directives, conditional compilation blocks, typedefs, or external declarations are visible in this slice.

## Risks

The main risk is data correctness. A wrong shift or mask silently targets the wrong hardware bitfield, which can cause broken link training, invalid infoframes, audio routing errors, incorrect MST slot allocation, failed low-power sequencing, or stale double-buffered packet state. Because these are generated constants, hand edits are especially risky and should be checked against the hardware register source.

Boundary completeness is another risk. The first visible register group is missing one shift definition from the previous line, and the final `AFMT4_AFMT_AUDIO_INFO0` group is incomplete. Any merged report or automated parser should avoid treating this chunk as a complete standalone description of those two registers.

Instance parallelism can hide copy/paste or generator defects. The `DP2` and `DP3` late packet-control groups, and the `VPG3`/`VPG4` and `AFMT3`/`AFMT4` groups, are structurally similar but not all fully visible here. Consumers should not infer unavailable instance definitions from visible sibling instances without checking adjacent chunks.

Several fields expose write-one-to-clear, pending, active, or hardware-updated status semantics by name, but this header does not encode access permissions. Code using these masks still needs the hardware programming guide or established driver sequences to know whether a bit is read-only, sticky, self-clearing, double-buffered, or safe to update while the stream is active.

## Unresolved Cross-Chunk References

- `DP2_DP_MSO_CNTL__DP_MSO_NUM_OF_SSTLINK__SHIFT` is at line 31013, just before this chunk, while its mask is visible at line 31021.
- Earlier DP2 register groups, including DP2 link/stream/DPHY/MST setup before `DP2_DP_MSO_CNTL`, are outside this chunk.
- `AFMT4_AFMT_AUDIO_INFO0` continues after line 33232 with the remaining masks for `CC`, `CT`, `CHECKSUM_OFFSET`, and `CXT`.
- The rest of `AFMT4` audio info, 60958, CRC, ramp, status, packet control, source, and memory-power groups are expected after this chunk based on the visible AFMT3 pattern but are not included in this line range.
- Register address definitions and higher-level driver code that consume these masks are outside this file slice.


### chunk_f2111a3b4d6f_0016 lines 33233-35450

# Chunk Research: chunk_f2111a3b4d6f_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 33233-35450

## Scope

This chunk is a late slice of the generated DCN 3.5.0 register shift/mask header. It contains 2,218 preprocessor definitions: 1,109 `__SHIFT` macros and 1,109 `_MASK` macros. There are no functions, structs, enums, storage definitions, executable statements, or include-guard boundaries in this range.

The visible API surface is the generated bitfield contract for several DCN display-output blocks: the tail of AFMT4 audio fields, DME4 metadata/memory control, DIG4 HDMI/TMDS/frontend/backend fields, DP4 DisplayPort main-link and secondary-packet fields, DCIO/UNIPHY routing and reset fields, and DC GPIO/DDC/HPD/AUX pad-control fields. The range starts inside `AFMT4_AFMT_AUDIO_INFO0`, so the first register's earlier shift and checksum mask definitions are in the previous chunk. It ends at the last `DC_GPIO_AUX_CTRL_1` mask before `DC_GPIO_AUX_CTRL_2` begins in the next chunk.

## APIs And Register Macro Surface

- The public interface is a set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` values are bit offsets within 32-bit hardware registers. `_MASK` values are already-positioned hexadecimal masks, usually `L`-suffixed.
- These macros are intended to be paired with DCN 3.5.0 offset/base-index definitions from `dcn_3_5_0_offset.h` and consumed by AMD display register helpers that paste register and field names into shift/mask symbols.

Major visible register groups:

- `AFMT4_*`: HDMI/DP audio formatter 4 fields for audio infoframe words, IEC 60958 channel status, audio CRC control/result, ramp-test controls, audio status and packet control, infoframe update/source selection, audio source selection, and AFMT memory power control.
- `DME4_*`: metadata engine control and memory-control fields, including HUBP requestor selection, engine enable, stream type, double-buffer pending/taken state, clear/disable bits, missed-transmission state, and DME memory power force/disable/state/default-low-power fields.
- `DIG4_*` HDMI/TMDS/frontend/backend fields: DIG source select, stereo sync, digital bypass, output CRC, test/random/static patterns, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic packet controls, HDMI control/status, ACR N/CTS programming/status, backend control, TMDS control characters, sync patterns, DCBalancer control, and DIG version.
- `DP4_*`: DisplayPort link, pixel-format, MSA, video stream/timing, link framing, DPHY training/pattern/scrambling/CRC/fast-training, secondary-data packet control, audio M/N readback, MST/MSE allocation tables, MSO, DSC, metadata transmission, ALPM, generic stream packet controls 8-11, GSP double-buffer status, AUX-less ALPM controls, and DP database control fields.
- DCIO and PHY-routing fields: `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`, `UNIPHYA/B/C_*`, `UNIPHYD/E_CHANNEL_XBAR_CNTL`, write-command delay, pinstraps, spare bits, intercept state, pattern generation, BL PWM frame-start display selection, GSL/genlock/swaplock pad controls, and `DCIO_SOFT_RESET`.
- GPIO/DDC/HPD/AUX pad fields: generic GPIO mask/A/EN/Y, DDC1-DDC5 and DDCVGA mask/A/EN/Y, GENLK mask/A/EN/Y, HPD mask/A/EN/Y, power-sequence output-vsync selection, pad-strength controls, `PHY_AUX_CNTL`, TX12 generic enables, and AUX/DDCVGA slew, spike-rejection, bias, resistor, RX, and comparator-selection controls.

## Control Flow

There is no local C control flow. The macros affect runtime behavior only when included by display driver code that performs MMIO register reads, writes, and field updates.

The hardware-side flows implied by the field names include:

- Audio formatter setup: program audio infoframes, IEC 60958 channel-status fields, packet-send controls, CRC/ramp test controls, FIFO-overflow acknowledgements, and AFMT memory power state.
- Metadata and packet flow: enable DME metadata transmission, observe double-buffer taken/pending/missed state, and program HDMI generic packets or DP secondary data packets with frame-update/immediate-update behavior.
- HDMI/TMDS output flow: configure HDMI keepout, scrambling, deep color, ACR packets, VBI/audio/infoframe packet generation, TMDS control symbols, DCBalancer, and DIG backend enablement.
- DisplayPort output flow: configure link/pixel format, video timing, MSA/VBID fields, DPHY training and test patterns, scrambling/CRC, fast training, MST/MSE scheduling, MSO, DSC, ALPM, AUX-less ALPM, and generic stream packets.
- DCIO/GPIO flow: select clock and UNIPHY routing, assert or release soft resets, control pinstraps/pattern generators, and manipulate DDC/HPD/generic GPIO pad direction, output enable, input state, slew, spike rejection, and drive strength.

Actual sequencing, locking, polling, interrupt handling, and legal value selection are outside this header.

## State And Data Effects

- The chunk itself has no mutable software state and performs no I/O.
- Its constants describe hardware register state used by consumers to construct or decode 32-bit MMIO values.
- Consumer writes can mutate AFMT audio packet state, DME metadata state, HDMI and DP packet-generation state, DIG/TMDS/frontend/backend state, DP link-training and MST/MSO/DSC/ALPM state, DCIO reset/clock/routing state, and GPIO/DDC/HPD/AUX pad state.
- Consumer reads can observe audio enable/HBR/FIFO-overflow flags, metadata pending/taken/missed flags, HDMI packet errors and AVMUTE, DIG FIFO reset/error/calibration status, DP CRC/fast-training/MSE/GSP/ALPM statuses, intercept state, GPIO input `Y` bits, HPD/DDC state, AUX pad wake/routing, and memory power state fields.
- Naming conventions mark some side-effect-sensitive fields: `_ACK`, `_CLR`, `_RESET`, `_RESET_DONE`, `_UPDATE`, `_DB_*`, `_PENDING`, `_STATUS`, `_MASK`, and `_FORCE` fields need the consuming code to respect hardware read/write semantics.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk provides masks and shifts but not addresses.
- DCN 3.5.0 display code depends on generated register-table macros and MMIO helper conventions that combine offsets, masks, and shifts by symbolic register and field name.
- The semantic contract depends on AMD's generated ASIC register database or hardware documentation. This chunk exposes bit positions but not reset defaults, legal field values, access type, or write-one-to-clear behavior.
- Repeated instance prefixes are meaningful: `AFMT4`, `DME4`, `DIG4`, and `DP4` refer to display/audio/link instance 4, while the unnumbered DCIO/GPIO/UNIPHY macros describe shared routing and pad-control registers.
- GPIO/DDC/HPD consumers depend on lane and pin numbering conventions, including DDC1-DDC5, DDCVGA, HPD1-HPD6, AUX1-AUX6, and generic GPIO A-G fields.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A wrong numeric shift or mask compiles cleanly but can program or decode the wrong hardware bits.
- Macro spelling is part of the API. Token-pasting helpers require exact register prefixes, field names, double-underscore separators, and suffixes.
- Shift/mask pairing must stay synchronized. This chunk has an even local count of 1,109 shifts and 1,109 masks, but the first visible register is still logically split by the chunk boundary.
- Some field names include `MASK` as part of the hardware field name, producing symbols such as `HDMI_ERROR_MASK_MASK` or interrupt mask fields that are not malformed duplicates.
- High-bit masks such as `0x80000000L` and full-width/multi-bit masks are intentional. Consumers should use the existing AMD register-helper arithmetic rather than assuming signed-safe plain integer behavior or single-bit fields.
- Repeated field layouts must remain instance-consistent. Accidentally mixing `DIG4`, `DP4`, `AFMT4`, or DME4 definitions with another instance would select the wrong physical block.
- Status, acknowledge, clear, reset, update, and double-buffer fields can have hardware side effects when written. This header cannot distinguish safe read masks from write-one-to-clear or latch-update semantics beyond the names.
- DC GPIO, DDC, HPD, AUX, and pad-strength masks touch board-facing pins. Incorrect values can break hotplug detection, EDID/DDC access, AUX reception, panel power sequencing, or signal integrity.

## Unresolved Cross-Chunk References

- Lines before 33233 contain the start of `AFMT4_AFMT_AUDIO_INFO0`, including its checksum shift/mask and other preceding AFMT4 audio packet control definitions.
- Lines after 35450 continue with `DC_GPIO_AUX_CTRL_2`, starting HPD pad slew/spike/bias controls that are not included here.
- Absolute register offsets, base indexes, and instance mappings must be resolved from `dcn_3_5_0_offset.h` and the DCN 3.5.0 register-list initializers.
- Runtime consumers that program these fields are outside this chunk, so packet, link-training, GPIO, reset, and power-management sequencing is inferred from field names and AMD register-header conventions.
- Legal values, reset defaults, field access type, and reserved-bit requirements are not represented by these masks and require hardware documentation or generated-register metadata outside this slice.


### chunk_0d78714783d2_0017 lines 35451-37671

# Chunk Research: chunk_0d78714783d2_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: `35451-37671`

## Scope

This chunk is generated register metadata for AMD DCN 3.5.0 display hardware. It defines C preprocessor constants for register bit shifts and masks; it does not define functions, structs, enums, or runtime data.

The range starts inside the `DC_GPIO_AUX_CTRL_1` mask list and then covers complete macro groups for:

- DC GPIO/AUX/DDC/HPD pad control: `DC_GPIO_AUX_CTRL_2`, `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_AUX_CTRL_3`, `DC_GPIO_AUX_CTRL_4`, `DC_GPIO_AUX_CTRL_5`, and `AUXI2C_PAD_ALL_PWR_OK`.
- Full-width reserved UNIPHY macro control registers for `DCIO_UNIPHY1` through `DCIO_UNIPHY4`, each `RESERVED0` through `RESERVED57`.
- Panel power sequencing and backlight PWM fields for `PWRSEQ0` and `PWRSEQ1`.
- Display Stream Compression top/interface/core field maps for `DSC_TOP0..2`, `DSCCIF0..2`, and `DSCC0..2`.
- DC performance monitor field maps for `DC_PERFMON17`, `DC_PERFMON18`, and the first `DC_PERFMON19_PERFCOUNTER_CNTL` register.

## APIs And Macro Surface

There is no callable API in this chunk. The exposed surface is a set of `#define` names consumed by AMDGPU display code and helper macros.

The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register-value position.

The companion register-address names are not in this file; they live in `dcn_3_5_0_offset.h` as `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`. Examples visible from that paired offset header include `regDC_GPIO_AUX_CTRL_2`, `regPWRSEQ0_PANEL_PWRSEQ_CNTL`, `regDSCC0_DSCC_CONFIG0`, and `regDC_PERFMON19_PERFCOUNTER_CNTL`.

Important macro families in this chunk:

- GPIO/AUX pad fields configure HPD fall slew/spike filtering, HPD comparator selection, generic GPIO receiver enables, GPIO pullups, AUX DP/DN swap, AUX hysteresis tuning, AUX VOD tuning, DDC I2C mode, DDC 1.2V enable, and per-pad I2C control.
- UNIPHY reserved fields map each reserved register as one full 32-bit `UNIPHY_MACRO_CNTL_RESERVED` field with shift `0x0` and mask `0xFFFFFFFFL`.
- PWRSEQ fields cover GPIO power-sequence enable/control/mask/output, panel target and observed states, delay counters, reference divisors, backlight PWM enable/debug/lock/period fields, and spare register bits.
- DSC/DSCC fields cover DSC top control, DSCCIF slice/interface configuration, DSCC slice counts, interrupt status/control fields, PPS configuration payload fields, memory power control, error counters, maximum absolute errors, and rate-buffer fullness counters.
- PERFMON fields cover performance-counter event selection, counted-value type, hardware stop/count-off controls, counter state selection, C-value interrupt/misc fields, and counter low/high value fields.

## Control Flow

There is no local control flow. These constants participate in control flow only when included by C sources that perform register programming or field extraction.

The usual downstream pattern is indirect: code includes `dcn_3_5_0_offset.h`, includes this shift/mask header, then uses register helpers from `reg_helper.h` or display block-specific register lists to compose MMIO writes and reads. A field write normally combines the register address from the offset header with the matching `__SHIFT` and `_MASK` constants from this header.

The hardware-visible flows represented by the fields are:

- AUX/DDC/HPD pad setup before link detection, AUX transactions, or I2C-over-DDC access.
- Panel power and backlight sequencing through `PWRSEQ0` and `PWRSEQ1`.
- DSC encoder setup and PPS programming for up to three DSCC instances.
- Performance monitor selection and sampling through `DC_PERFMON17`, `DC_PERFMON18`, and the beginning of `DC_PERFMON19`.

## State And Invariants

The file itself has no mutable state. The state described by the constants is in DCN hardware registers.

Key invariants visible in this chunk:

- Every complete field group pairs each `__SHIFT` define with a matching `_MASK` define for the same register and field.
- Register fields must remain aligned with their paired `dcn_3_5_0_offset.h` register addresses and base indices.
- Repeated hardware instances use nearly identical layouts: `PWRSEQ0` and `PWRSEQ1` mirror each other; `DSC_TOP0..2`, `DSCCIF0..2`, and `DSCC0..2` mirror each other; `DC_PERFMON17` and `DC_PERFMON18` mirror each other.
- DSCC PPS fields are packed according to Display Stream Compression PPS layout expectations: bpp increments, slice dimensions, initial delays, RC model values, RC buffer thresholds, and range QP/BPG fields occupy fixed bit positions.
- Full-register counters and error accumulators use `0xFFFFFFFFL` masks; mixed fields such as max absolute error split lower and upper 16-bit lanes.
- Some DSCC configuration fields are not complete in this generated header. Nearby DCN resource files locally define `DSCC0_DSCC_CONFIG0__ICH_RESET_AT_END_OF_LINE__SHIFT` and `_MASK`, indicating at least one missing or manually supplied field outside this header chunk.

## Dependencies

Visible and implied dependencies include:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h` for the matching register addresses and base indices.
- `reg_helper.h` and AMD display register helper macros that consume `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.
- DCN 3.5 display resource and block initialization code, including files that include this header such as `dcn35_resource.c`, `irq_service_dcn35.c`, and `dmub_dcn35.c`.
- Panel control, AUX/I2C, link encoder, DSC, IRQ, and performance-monitor code paths that program the represented hardware blocks.
- Hardware register specifications or generator inputs for DCN 3.5.0; this chunk appears generated and is not self-validating.

## Risks

- A wrong shift or mask silently programs the wrong hardware bits. In this range that could affect HPD detection, DDC/AUX communication, panel power sequencing, backlight PWM, DSC stream compression, or performance counter reporting.
- The repeated DSCC and PWRSEQ instance layouts make copy-generation errors hard to spot by review; one instance may differ unintentionally from its siblings.
- The chunk begins and ends in the middle of larger logical areas, so local inspection cannot confirm complete register-family coverage.
- Reserved UNIPHY macros expose full 32-bit masks. Treating reserved registers as ordinary writable fields risks programming undocumented hardware state if a consumer misuses them.
- DSC PPS fields are dense and externally specified. Any field-width mismatch can create malformed PPS programming while still compiling cleanly.
- Locally defined missing DSCC fields in `dcn35_resource.c` suggest the generated header may be incomplete for some driver expectations; future generated-header refreshes could collide with those local definitions.

## Unresolved Cross-Chunk References

- `DC_GPIO_AUX_CTRL_1` starts before this chunk at line `35411`; this chunk only contains its final four comparator-selection masks.
- `DC_PERFMON19_PERFCOUNTER_CNTL` starts at line `37650` and completes within this chunk, but the next `DC_PERFMON19` registers (`CNTL2`, `STATE`, and later PERFMON fields) continue after line `37671`.
- Earlier and later portions of `dcn_3_5_0_sh_mask.h` are needed to verify complete coverage of the DC GPIO, DCIO, PWRSEQ, DSCC, and PERFMON register families.
- The matching `reg*` address definitions are outside this source file in `dcn_3_5_0_offset.h`; this chunk cannot validate address/mask pairing by itself.
- Runtime usage is outside this header, mainly in DCN 3.5 display resource, IRQ, AUX/I2C, panel, DSC, DMUB, and register-helper code paths.


### chunk_46d6c64d6d52_0018 lines 37672-39891

# Chunk Research: chunk_46d6c64d6d52_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 37672-39891

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It starts inside the `DC_PERFMON19` performance monitor register group at `DC_PERFMON19_PERFCOUNTER_CNTL2` and ends inside the `DP_DPHY_SYM320` DisplayPort DPHY/SYM32 register group at `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_STATUS`.

The content is data-only C preprocessor material. It contains no functions, structs, enums, inline helpers, branches, loops, or executable statements. The visible API is 2,218 `#define` constants: 1,109 `__SHIFT` macros and 1,109 `_MASK` macros.

## APIs And Data Defined

- The public surface is a set of field constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode the starting bit position for a hardware field.
- `_MASK` macros encode the field mask for a 32-bit register value, generally as hexadecimal constants with an `L` suffix.
- This header is consumed together with the matching DCN 3.5.0 offset header; offsets identify MMIO registers, while this chunk identifies how values are packed into and unpacked from those registers.

Major visible register families:

- `DC_PERFMON19`, `DC_PERFMON20`, and `DC_PERFMON21`: performance counter control, secondary control, per-counter state, global perfmon control, count-off interrupt control, current-value interrupt/status fields, and low/high readback fields.
- `DSC_TOP3`, `DSCCIF3`, and `DSCC3`: Display Stream Compression clock control, input interface configuration, DSC slice/rate/PPS fields, interrupt/status bits, memory power controls, squared error and maximum absolute error readbacks, and rate-buffer fullness counters.
- `DWB` and `FC`: display writeback clock, memory power, flow-control/window/source geometry, update, CRC, output format, overflow, host-read, HDR multiplier, gamut remap, and output gamma LUT/region programming fields. The `DWB_OGAM_RAMA_*` and `DWB_OGAM_RAMB_*` blocks describe two banks of output-gamma ramp state.
- `DCHVM`: display VM control, clock, memory, RIOMMU control, and RIOMMU status fields.
- `DP_STREAM_ENC0`: stream encoder clock, pixel/audio mux, clock-ramp FIFO status/control, and spare fields.
- `APG0`: audio packet generator reset/control, debug generator, packet control, audio CRC control/result, status, memory power, and spare fields.
- `DME5`: display metadata engine control and memory power fields.
- `VPG5`: video packet generator generic packet access/data, frame-update and immediate-update controls for generic stream packet slots 0-14, generic status, memory power, ISRC packet access/data, and MPEG info bytes.
- `DP_SYM32_ENC0`: DisplayPort SYM32 stream encoding fields for video FIFO, MSA double buffering, pixel format, MSA payload words, generic secondary data packet controls, SDP audio, metadata packets, VBID/stream/panel replay controls, video CRC, memory power, and spare fields.
- `DP_LINK_ENC0`: DisplayPort link encoder clock and spare fields.
- `DP_DPHY_SYM320`: DisplayPort DPHY/SYM32 control/status, stream allocation table update, virtual-channel rates and slot assignments, test-pattern/PRBS/custom pattern controls, error status, symbol override, and CRC configuration/status fields.

## Control Flow

There is no direct runtime control flow in this chunk. Runtime behavior is affected indirectly when DCN 3.5 display code uses these macros through register helper layers.

The usual consuming flow is:

1. DCN 3.5 code includes `dcn_3_5_0_offset.h` and `dcn_3_5_0_sh_mask.h`.
2. Register tables or helper macros bind symbolic register names to offsets and field names to the matching `__SHIFT` and `_MASK` constants.
3. MMIO helpers read, write, or update registers by clearing a field mask and shifting the new value into place, or by masking readback/status values.
4. Hardware blocks react to the programmed fields: perfmon counters count selected events, DSC/DSCC compresses streams, DWB captures/scales/color-converts output, VPG/DME/APG emit metadata/audio packets, and DP SYM32/DPHY blocks encode and validate DisplayPort stream symbols.

Several visible fields influence polling or interrupt-driven consumer control flow by naming convention: `*_STATUS`, `*_INT_EN`, `*_INT_STATUS`, `*_ACK`, `*_UPDATE_PENDING`, `*_RESET_DONE`, `*_FIFO_ERROR`, `*_CRC_DONE`, and DP DPHY error bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Its constants are compile-time data used to construct MMIO writes and decode MMIO reads.
- Consumer writes can change hardware state in performance monitoring, DSC setup, DWB capture/output color pipeline, display VM clock/memory behavior, DP stream and link encoding, packet generation, audio packet generation, metadata generation, and DP DPHY test/CRC behavior.
- Consumer reads can observe hardware state such as perfmon current values and interrupt flags, DSC error/fullness counters, DWB overflow and gamma state, DCHVM/RIOMMU status, APG/VPG status, DP FIFO/reset status, DP stream CRC values, and DP DPHY allocation/error/CRC status.
- Fields with `ACK`, `CLR`, `RESET`, `UPDATE`, and interrupt names are side-effect sensitive in consuming code; the header exposes bit positions but not read/write/clear semantics.

## Dependencies

- The matching register-address companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`.
- Direct repo consumers of `dcn_3_5_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, which initializes DCN 3.5 register tables for DMUB service code.
- Related DCN 3.5 DMUB declarations live in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.h`; the service object stores offset, shift, and mask tables.
- Register helper conventions in AMD display code depend on exact macro spelling and token pasting: register prefix, double-underscore field separator, `__SHIFT` suffix, and `_MASK` suffix are part of the API.
- This file is ASIC-version-specific. Neighbor headers such as other `dcn_*_sh_mask.h` files may have similar field families, but these numeric shifts and masks are the DCN 3.5.0 contract.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A single wrong bit shift or mask can silently program or decode the wrong hardware field while still compiling cleanly.
- The line range starts after the beginning of `DC_PERFMON19_PERFCOUNTER_CNTL`; this chunk contains `DC_PERFMON19_PERFCOUNTER_CNTL2` and later fields, but not the full `DC_PERFMON19` block.
- The line range ends before `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_COUNT`; the DP DPHY CRC group is incomplete at this chunk boundary.
- Repeated families must remain instance-consistent. `DC_PERFMON19/20/21`, DSCC instance 3, VPG instance 5, and DP instance 0 names identify physical hardware instances; cross-copying an instance prefix would create a valid macro name pattern with the wrong target.
- Large packed registers such as `DSCC3_DSCC_INTERRUPT_CONTROL_STATUS`, `VPG5_VPG_GSP_*_UPDATE_CTRL`, `DP_SYM32_ENC0_DP_SYM32_ENC_SDP_GSP_CONTROL*`, and `DP_DPHY_SYM320_DP_DPHY_SYM32_SYMBOL_OVERRIDE` pack many adjacent fields. Off-by-one shifts or mismatched masks would affect neighboring status, enable, or packet-selection bits.
- Some masks span high bits, for example `0xE0000000L`, `0xF0000000L`, and `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when composing values, even though this header itself only defines constants.
- Status/acknowledge/interrupt masks should not be treated as ordinary writable configuration bits without consulting the hardware contract; naming alone does not encode whether a field is read-only, write-one-to-clear, latched, or self-clearing.
- DWB output-gamma ramp definitions are dense and repetitive across RAM A/RAM B and color channels. A local mechanical edit could preserve macro syntax while corrupting the LUT bank, region, offset, base, or slope mapping.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the `DC_PERFMON19` register group, including `DC_PERFMON19_PERFCOUNTER_CNTL` definitions immediately before line 37672.
- The following chunk continues the `DP_DPHY_SYM320` CRC block with `DP_DPHY_SYM320_DP_DPHY_SYM32_CRC_COUNT`, then proceeds into later stream encoder and audio packet generator instances.
- Absolute register offsets and base indices are outside this chunk and must be resolved from `dcn_3_5_0_offset.h`.
- Legal enumerated values, reset defaults, access permissions, and write-one-to-clear behavior are not defined in this generated shift/mask chunk. Those semantics must come from AMD hardware documentation or from the consuming display driver code.
- This chunk does not include the generator source for the register database, so it cannot independently prove that the DCN 3.5.0 constants match the ASIC specification.


### chunk_8b29db63af91_0019 lines 39892-42110

# Chunk Research: chunk_8b29db63af91_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 39892-42110

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It contains only C preprocessor `#define` constants for hardware register bitfields; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts at the tail of the `DP_DPHY_SYM320` CRC definitions, then covers complete blocks for HPO stream encoder/audio/video packet/DP PHY instances, and ends mid-way through the `DP_SYM32_ENC3` SDP GSP control definitions. The chunk has 2,219 visible `#define` lines: 1,114 `__SHIFT` definitions and 1,105 `_MASK` definitions. The shift/mask count is uneven because both boundaries split surrounding register groups.

Major visible line groups are:

- `DP_DPHY_SYM320`: only `DP_DPHY_SYM32_CRC_COUNT` symbol-count shift/mask at lines 39892-39893.
- Instance 1 stream path: `DP_STREAM_ENC1` at lines 39894-39937, `APG1` at 39938-39995, `DME6` at 39996-40021, `VPG6` at 40022-40189, `DP_SYM32_ENC1` at 40190-40651, and `DP_LINK_ENC1` at 40652-40657.
- `DP_DPHY_SYM321` at lines 40658-40841, including control/status, virtual-channel rate/SAT, test-pattern, error-status, symbol-override, and CRC fields.
- Instance 2 stream path: `DP_STREAM_ENC2` at lines 40842-40885, `APG2` at 40886-40943, `DME7` at 40944-40969, `VPG7` at 40970-41137, and `DP_SYM32_ENC2` at 41138-41599.
- Instance 3 stream path start: `DP_STREAM_ENC3` at lines 41600-41643, `APG3` at 41644-41701, `DME8` at 41702-41727, `VPG8` at 41728-41895, and the beginning of `DP_SYM32_ENC3` at 41896-42110.

## APIs And Data Defined

The public API surface is a set of macros with the generated naming contract:

- `REGISTER__FIELD__SHIFT` gives the bit position used to shift a field value.
- `REGISTER__FIELD_MASK` gives the already-shifted bit mask for that field.
- Consumers form these names with token-pasting helpers such as `FD_SHIFT(reg, field)` and `FD_MASK(reg, field)`, so the macro spelling is part of the ABI between generated headers and display driver code.

The visible register families define fields for:

- DP stream encoder clocks, input muxing, audio muxing, clock-ramp FIFO enable/reset/status/error, calibrated FIFO levels, and spare registers for instances 1-3.
- APG audio packet generator reset/enable, stream ID, channel-count override, debug audio generation, ACP/audio-info packet source selection, audio CRC generation/result/status, FIFO overflow status/clear, output-active status, memory power, and spare registers for APG1-APG3.
- DME metadata engine control for instances numbered `DME6`, `DME7`, and `DME8`: HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear, disable, missed-transmission status/clear, and memory power state.
- VPG generic packet support for instances `VPG6`, `VPG7`, and `VPG8`: generic packet byte access, 15 generic SDP frame-update bits, 15 immediate-update bits, update-pending bits, generic status, memory power state, ISRC 1/2 data access, and MPEG info bytes.
- `DP_SYM32_ENC1` and `DP_SYM32_ENC2` complete high-performance DP stream symbol encoder field maps: encoder enable/status, video FIFO and timing MSA fields, pixel format and double-buffer update controls, hblank control, 15 SDP GSP control registers, SDP/audio packet control, metadata packet control, VBID/MSA/stream control, panel replay, video CRC control/results/status, memory power, and spare.
- `DP_LINK_ENC1` clock control/spare and `DP_DPHY_SYM321` physical-symbol encoder control/status/test/CRC fields.
- The beginning of `DP_SYM32_ENC3`, through `DP_SYM32_ENC_SDP_GSP_CONTROL7` line-number and the first two masks for control 7.

## Control Flow

This chunk has no runtime control flow. Its effect appears when other DCN35 display code initializes register tables and later uses register helpers:

1. DCN35 code includes `dcn_3_5_0_offset.h` for register offsets and this file for masks/shifts.
2. Resource and object headers paste instance names through macros such as `SRI_ARR`, `SRI`, and `SE_SF` to build register-address tables and field tables.
3. Register helpers such as `REG_UPDATE`, `REG_UPDATE_2`, `REG_GET`, `REG_WAIT`, and DMUB-specific helpers receive the shift/mask constants through `FD(...)`-style tuples.
4. Runtime display paths then use those tables to program HPO DP stream encoders, VPG/APG packet generators, metadata engines, DP PHY test/CRC controls, and link/stream encoder clocks.

The visible definitions influence control indirectly: an incorrect mask or shift can make an otherwise valid register write alter the wrong bits, leave status polling unable to observe completion, or decode a status bit incorrectly.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. It supplies compile-time constants that consumers use for MMIO bitfield manipulation.

The hardware state affected by consumers includes DP stream clock enables, pixel/audio input selection, FIFO reset and calibration status, APG audio packet and CRC state, DME metadata packet scheduling and double buffering, VPG generic/ISRC/MPEG packet payload state, DP symbol encoder MSA/pixel-format/SDP/audio/video CRC state, memory-power controls, and DP PHY test-pattern/CRC/error-status state.

Several fields are status or clear-on-write style controls visible by name, including `*_RESET_DONE`, `*_PENDING`, `*_TAKEN_CLR`, `*_TRANSMISSION_MISSED_CLR`, `*_DONE_CLEAR`, `*_FIFO_OVERFLOW_STATUS_CLEAR`, CRC status/results, and update-pending bits. These names imply consumers must preserve normal read-modify-write discipline and avoid treating every field as a simple persistent configuration bit.

## Dependencies

- Direct include users of this generated header include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk only defines bitfield positions and masks, not register addresses.
- Token-pasting consumers depend on `FD_SHIFT` and `FD_MASK` definitions in `dmub_reg.h` and on display register helper conventions in `reg_helper.h`.
- DCN35 resource/object headers reference these families through instance-generic names, for example `SRI_ARR(VPG_GSP_FRAME_UPDATE_CTRL, VPG, id)`, `SRI_ARR(DME_CONTROL, DME, id)`, and HPO DP stream encoder register/field lists.
- Runtime users are spread across HPO stream encoder code, DIO stream encoder metadata handling, VPG packet programming, APG/audio support, and resource initialization. This chunk alone does not show those call sites.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A one-bit shift or mask error can silently corrupt display hardware programming.
- Macro spelling is an API. Renaming `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` breaks token-pasting consumers even if the numeric value remains unchanged.
- Instance numbering is non-obvious and must be preserved: the visible stream paths pair `DP_STREAM_ENC1/APG1/DP_SYM32_ENC1` with `DME6/VPG6`, then `DP_STREAM_ENC2/APG2/DP_SYM32_ENC2` with `DME7/VPG7`, and then `DP_STREAM_ENC3/APG3/DP_SYM32_ENC3` with `DME8/VPG8`.
- Many register groups are repeated across instances with near-identical fields. Copy/paste or generator drift can compile cleanly while mapping a field to the wrong instance or bit.
- Some masks cover multi-bit fields, such as FIFO error, payload size, line number, MSA data, CRC counts, packet bytes, and memory power state. Callers must shift values before masking through the established helper path rather than writing raw field values directly.
- Status and clear fields share registers with control fields. Incorrect read-modify-write handling around clear bits can acknowledge events unintentionally or fail to clear sticky state.
- The range is not a standalone syntactic or semantic unit: it starts after the beginning of `DP_DPHY_SYM320` CRC fields and ends before completing `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`.

## Unresolved Cross-Chunk References

- Earlier lines contain the start of `DP_DPHY_SYM320` CRC definitions, including CRC config/status fields that precede the visible `CRC_COUNT` pair.
- Later lines contain the remaining masks for `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`, subsequent GSP controls 8-14, and the rest of the `DP_SYM32_ENC3` stream encoder field map.
- The corresponding register offsets and base-index values are in `dcn_3_5_0_offset.h`, outside this chunk.
- The higher-level register-list macros that decide which fields are actually stored in DCN35 structures are outside this chunk, mainly in DCN35 resource headers and reused DCN30/DCN31/HPO stream encoder headers.
- Hardware semantics beyond field names, such as allowed enum values for mux selections, stream type, payload size, memory power states, CRC start/end events, and DP PHY test-pattern modes, are not defined in this generated mask slice.


### chunk_a1e9f1281618_0020 lines 42111-44328

# Chunk Research: chunk_a1e9f1281618_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 42111-44328

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It contains only preprocessor constants: `#define` macros for register field bit positions (`__SHIFT`) and masks (`_MASK`). It has no functions, structs, enums, executable statements, or local runtime control flow.

The range starts inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`: the field shifts and the first two masks for that register are before line 42111, while the remaining masks begin this chunk. It then completes most of the `DP_SYM32_ENC3` secondary data packet, audio, metadata, video, CRC, memory-power, and spare field definitions. After that, it covers MPCC compositor instance controls for `MPCC0` through `MPCC3`, then MPCC output gamma/gamut programming blocks for `MPCC_OGAM0`, `MPCC_OGAM1`, `MPCC_OGAM2`, and the beginning through most of `MPCC_OGAM3`.

The chunk ends inside `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31`: only `MPCC_OGAM_RAMB_EXP_REGION30_LUT_OFFSET__SHIFT` is visible at line 44328; the remaining shifts and masks for that register continue after the requested range.

## APIs And Data Defined

- Public API surface is generated C macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,218 visible `#define` lines: 1,105 shift macros and 1,113 mask macros. The mask count is higher because the chunk starts with trailing masks from `GSP_CONTROL7` and ends on an incomplete shift-only boundary for `MPCC_OGAM3` RAMB region 30/31.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` through `GSP_CONTROL14` expose generic secondary data packet scheduling fields: continuous video/idle transmission enables, one-shot trigger and position, double-buffer enable/pending, payload size, SOF reference, deadline-missed and pending status, and 16-bit transmission line number in the high halfword.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_CONTROL`, `SDP_AUDIO_CONTROL0/1`, and `SDP_METADATA_PACKET_CONTROL` define stream SDP enable/priority/CRC control, audio packet enables and mute/status bits, ASP concatenation sample-count limits, and metadata packet double-buffering, SOF reference, pending, and line-number fields.
- `DP_SYM32_ENC3_DP_SYM32_ENC_VID_*` defines MSA line scheduling, VBID compressed-stream flag timing, video stream enable/defer/status, panel replay tunneling optimization, CRC enable/results/status, memory power force/disable/state/default-low-power fields, and a full-width spare register.
- `MPCC0` through `MPCC3` define compositor plane routing and blend controls: top/bottom selection, OPP ID, MPCC mode, alpha blend mode, premultiplied alpha, overlap-only blend, background bits-per-component, bottom gain mode, global alpha/gain, stereo/field/frame mode controls, update lock selection/status, gains, background RGB/YCrCb values, OGAM memory power control, and idle/busy/disabled status.
- `MPCC_OGAM0` through `MPCC_OGAM2` are mostly complete in this range. Each instance defines OGAM mode/select/current state, LUT index/data/control, RAMA and RAMB piecewise-linear region start/end/base/slope/offset fields for B/G/R channels, region-pair LUT offsets and segment counts for regions 0-33, gamut remap coefficient format/mode, and two banks of 3x4 gamut remap matrix coefficients (`*_A` and `*_B`).
- `MPCC_OGAM3` is partial: the chunk covers OGAM control, LUT access, RAMA setup/regions through 32/33, RAMB start/end/offset, and RAMB regions 0/1 through the first shift of 30/31. Its gamut remap fields and the rest of RAMB region programming are outside this range.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMD display register helpers and register tables.

The implied consuming flow is:

1. A DCN 3.5.0 display source includes this shift/mask header with the matching register offset header.
2. Register helper macros token-paste register and field names to obtain the corresponding `__SHIFT` and `_MASK` constants.
3. Read/modify/write helpers clear a masked field, shift a caller-provided value into position, and write the resulting MMIO register value.
4. Hardware state changes in the DP SYM32 encoder, MPCC compositor, MPCC output gamma LUT, gamut remap matrix, or memory power controls.

Instance repetition is part of the control contract. Consumers expect `MPCC0` through `MPCC3` to share the same field layout, and expect each `MPCC_OGAMn` block to follow the same LUT/RAMA/RAMB/gamut-remap pattern where the hardware instance is complete.

## State And Data Effects

- The header itself has no mutable state and performs no direct reads or writes.
- Consumers use the DP SYM32 fields to configure secondary packet transmission, audio SDP behavior, metadata packet timing, video stream enablement, panel replay optimization, CRC collection, and encoder memory power state.
- Consumers use MPCC fields to route top/bottom inputs, bind MPCCs to OPPs, configure blending and stereo modes, program background colors and gains, lock updates, and inspect idle/busy/disabled status.
- Consumers use MPCC OGAM fields to program output gamma LUT entries, select the active LUT/programming mode, define PWL region ranges and slopes for RAMA/RAMB, apply per-channel offsets, and program gamut remap matrices.
- Several visible fields represent hardware status or pending state, not ordinary writable configuration: examples include `GSP_TRIGGER_TRANSMISSION_DEADLINE_MISSED`, `GSP_TRIGGER_TRANSMISSION_PENDING`, `GSP_DOUBLE_BUFFER_PENDING`, `AUDIO_MUTE_STATUS`, `VID_STREAM_STATUS`, `CRC_VALID`, `MEM_PWR_STATE`, `MPCC_UPDATE_LOCKED_STATUS`, `MPCC_IDLE`, `MPCC_BUSY`, `MPCC_DISABLED`, and `*_CURRENT` mode/select fields.
- Many line-number and paired-coefficient fields share registers with unrelated control bits or neighbor fields. Correct consumers must preserve the non-target bits during updates.

## Dependencies

- The matching register-offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk only gives field layout.
- Consumers depend on AMD display register access helpers such as generated register lists and `REG_GET`, `REG_SET`, `REG_UPDATE`, and multi-field update macros that combine offset, mask, and shift data.
- DP SYM32 encoder fields are likely consumed by DCN HPO DisplayPort stream/packet/video/audio programming code.
- MPCC and MPCC OGAM fields are likely consumed by DCN MPC/MPCC compositor and color-management code that programs blending, output gamma, and gamut remap state.
- Correct semantics also depend on the ASIC register database that generated this file. This chunk does not define reset values, access permissions, latch timing, write-one-to-clear behavior, or hardware side effects except where field names imply status/pending/current behavior.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong mask or shift silently misprograms MMIO fields while still compiling.
- Shift/mask pairs must stay synchronized by register and field name. Boundary fragments in this chunk make automated pair counting misleading unless surrounding chunks are included.
- Repeated slot and instance layouts invite generator or copy/paste drift. `GSP_CONTROL8` through `GSP_CONTROL14`, `MPCC0` through `MPCC3`, and complete `MPCC_OGAM0` through `MPCC_OGAM2` should preserve identical field shapes across repeated hardware instances.
- Status/current/pending fields should not be treated as ordinary writable configuration by callers. Misuse can cause stale packet state interpretation, missed SDP updates, incorrect mute/status handling, or invalid MPCC readiness checks.
- Memory power fields can force or disable memory/power states for DP SYM32 and MPCC OGAM SRAM blocks. Incorrect writes can make dependent blocks unavailable or prevent low-power behavior.
- PWL RAMA/RAMB region fields are tightly coupled: start, start segment, start slope, start base, end base, end slope, offset, LUT offset, and segment count must be programmed consistently for each color channel and region pair.
- Gamut remap coefficient registers pack two 16-bit coefficients per 32-bit register. Callers must preserve the paired coefficient when updating only one field.
- The chunk lacks register offsets and hardware access attributes, so no safety can be inferred from these macros alone.

## Unresolved Cross-Chunk References

- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` starts before this range. Its visible masks at lines 42111-42119 depend on shifts and two earlier masks from the previous chunk.
- Earlier `DP_SYM32_ENC3` fields before GSP control 7 are outside this chunk, so the full SYM32 encoder instance cannot be audited from this range alone.
- `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` continues after line 44328 with the remaining shifts and all masks.
- `MPCC_OGAM3` RAMB region 32/33 and likely gamut-remap coefficient format/mode/matrix fields also continue after this chunk.
- Actual call sites, register offset macros, base address tables, and helper macro definitions are outside this source range.


### chunk_a748166fe6f1_0021 lines 44329-46547

# Chunk Research: chunk_a748166fe6f1_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 44329-46547

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains data-only C preprocessor definitions for register field positions and masks used by AMD display hardware support code. The range has no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The slice starts inside the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` field group, continues through MPCC gamut remap and a large MPC block, then covers two DC performance monitor instances, AFMT/VPG/DME/HPO/DP stream fields, four repeated ABM instances, a small DPIA RBBMIF status block, and ends at the `AZCONTROLLER1_CORB_READ_POINTER` mask group.

## APIs And Data Defined

- The visible API surface is 2,219 `#define` directives: 1,109 `__SHIFT` macros and 1,110 `MASK` macros. The one-extra mask count is because the first visible field group begins after its matching shift macro in the previous chunk.
- Macro names follow the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` convention. Consumers combine these names with token-pasting register helpers and companion address macros.
- `__SHIFT` constants provide bit offsets such as `0x0`, `0xc`, `0x10`, `0x1f`; `MASK` constants provide field masks such as `0x00000001L`, `0x0000FFFFL`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- The chunk defines remaining `MPCC_OGAM3` RAMB region 30/31 masks, region 32/33 shifts/masks, gamut remap coefficient format/mode, and A/B color-matrix coefficient fields.
- The MPC block defines clock gating/test clock selection, soft reset bits for MPCC/SFR/SFT/MPC, CRC control/source/result fields, bypass background color fields, host read rate control, DPP and MPC pending status bits, vupdate lock set bits for instances 0-3, DWB mux selection, output mux/rate/flow-control fields for `MPC_OUT0` through `MPC_OUT3`, denorm clamp fields, and output CSC coefficient fields for all four outputs.
- `DC_PERFMON22` and `DC_PERFMON23` each expose counter control, counter state, performance monitor control, interrupt status/ack fields, counter-value low/high fields, and read selector fields.
- `AFMT5` defines audio formatter packet controls, audio packet/sample controls, IEC 60958 channel status fields, ramp and CRC fields, audio source select, and AFMT memory power controls.
- `VPG9` defines generic packet access/control/update, GSP frame and immediate-update timing fields, memory power controls, ISRC packet access/control, and MPEG info packet fields.
- `DME9` defines metadata engine control and memory low-power/default-state fields.
- `HPO_TOP` defines HPO clock-control, clock-enable, clock-ramp, PHY mux, stream encoder mux, and hardware I/O enable fields.
- `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3` define DP stream link-target and link-enable fields.
- `ABM0` through `ABM3` repeat the same adaptive backlight management schema: BL1 PWM levels/duty-cycle controls, PWM ABM control and update sample rate, group-two lock/update fields, ABM enable/bypass, IPCSC coefficient select, ACE offset/slope and threshold fields, ACE missed-frame status/clear fields, histogram/luma/read-progress controls, luma statistics, sampling controls, histogram bin shift/index fields, 24 histogram result registers, and BL master lock.
- `DPIA_MU_RBBMIF_*` defines timeout delay/hold/disable and invalid-access status/type/address/clear fields.
- `AZCONTROLLER1_CORB_WRITE_POINTER` and `AZCONTROLLER1_CORB_READ_POINTER` define the first visible command output ring buffer pointer fields for the following Azalia/HDA controller block.

## Control Flow

There is no runtime control flow in this header chunk. The effective consumer flow is compile-time:

1. DCN 3.5 support files include `dcn_3_5_0_offset.h` for register addresses and this `dcn_3_5_0_sh_mask.h` for field layouts.
2. Register helper macros paste register and field identifiers into the generated `__SHIFT` and `MASK` macro names.
3. Driver code uses the shift and mask constants in read/modify/write sequences against 32-bit MMIO registers.
4. Hardware side effects then occur in the display controller, audio formatter, packet generator, metadata engine, HPO/DP mapper, ABM, DPIA RBBMIF, or Azalia controller blocks.

The ordering of definitions is generated register-map ordering, not executable ordering. Repeated instance groups such as `MPC_OUT0`-`MPC_OUT3`, `DC_PERFMON22`/`23`, and `ABM0`-`ABM3` are still important because consumers and reviewers use the repeated shape to detect generation drift.

## State And Data Effects

- The chunk itself has no mutable software state and performs no hardware access.
- Its constants define how driver code interprets and updates hardware register state for DCN 3.5 display processing and auxiliary blocks.
- MPC-related fields can affect or observe muxing, flow control, update-pending state, soft reset, CRC capture, CSC/gamut-remap coefficients, denorm clamp limits, bypass background color, and DWB routing.
- PERFMON fields describe counter enable/run modes, event selection, counted value type, counter state selection, interrupt status/ack, and low/high counter readback.
- AFMT/VPG/DME/HPO/DP fields describe audio/video packet generation, metadata path control, clock/power gating, stream routing, and memory power state.
- ABM fields describe adaptive backlight state: user/ambient/target/current levels, final/minimum duty cycle, automatic update behavior, frame-start double-buffering locks, ACE parameters, luma statistics, histogram readback, and missed-frame status/clear bits.
- DPIA RBBMIF fields expose timeout and invalid MMIO access state, including status-clear semantics implied by `RBBMIF_INVALID_ACCESS_STATUS_CLEAR`.
- The final Azalia CORB fields describe command ring write/read pointers and read pointer reset state; subsequent controller controls continue outside the chunk.

## Dependencies

- Direct DCN 3.5 consumers include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`.
- Those same consumers include the companion `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies field shifts/masks only, not register addresses.
- The macros are generated hardware ABI data. Their semantic meaning depends on the DCN 3.5 register database, hardware programming guide, and the register helper macros used throughout AMD display code.
- Value enumerations, reset values, access permissions, and write-one-to-clear behavior are not encoded here. They must be inferred from field names, hardware docs, or consuming code.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error would compile cleanly but target the wrong hardware field.
- Shift/mask pairs must remain synchronized. The chunk boundary splits the `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` group, so local pair-count checks need to account for the missing first shift definition.
- Token spelling is part of the API. Register helper macros depend on exact generated names, including instance prefixes like `MPC_OUT3`, `DC_PERFMON23`, `ABM2`, `VPG9`, and `AZCONTROLLER1`.
- Repeated blocks must stay structurally identical where the hardware instances are identical. Drift across `ABM0`-`ABM3`, `MPC_OUT0`-`MPC_OUT3`, or the two PERFMON instances is high risk because it may only break one instance.
- High-bit masks such as `0x80000000L` are common for locks, acks, clear bits, and status bits. Consumers must keep them in unsigned/bitwise contexts and avoid signed comparisons.
- Full-register masks like `0xFFFFFFFFL` are intentional for luma sums, histogram results, packet payloads, and counter low values; they should not be treated as malformed subfield masks.
- Fields named `*_LOCK`, `*_UPDATE_PENDING`, `*_CLEAR`, `*_ACK`, `*_STATUS`, and `*_RESET` have hardware sequencing implications that are not enforced by this header.
- Manual edits to this file are risky because the file is generated and shared across low-level display, interrupt, resource, and DMUB code paths.

## Unresolved Cross-Chunk References

- Lines before 44329 contain the earlier `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31__MPCC_OGAM_RAMB_EXP_REGION30_LUT_OFFSET__SHIFT` macro and previous MPCC OGAM region definitions.
- Lines after 46547 continue the `AZCONTROLLER1` Azalia/HDA controller field block, including CORB control/status/size, RIRB base/pointer/control/status/size, immediate command/response registers, DMA position buffer fields, endpoint immediate-command fields, and later global capability definitions.
- Runtime call paths that program these fields are outside this generated header chunk; this report identifies field layout data but not every MMIO write sequence.
- Absolute register offsets, block base addresses, per-instance register lists, and macro expansion helpers are outside this chunk and must be resolved through the companion offset header and DCN 3.5 resource/IRQ/DMUB source files.
- Hardware reset defaults, valid enum values, read/write permissions, sticky status behavior, and required polling/locking sequences are unresolved from this chunk alone.


### chunk_f8218853ca40_0022 lines 46548-48865

# Chunk Research: chunk_f8218853ca40_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`  
Line range: 46548-48865

## Scope

This chunk is a generated-style C preprocessor register field map for DCN 3.5 display hardware. It contains only `#define` constants for bit shifts and masks; it declares no functions, structs, enums, inline helpers, storage, or executable control flow. The public API surface is the macro namespace consumed by AMDGPU display code and register-access helper macros elsewhere in the driver.

## APIs And Register Families

- Azalia/HDA controller and endpoint fields:
  - `AZCONTROLLER1_CORB_*`, `RIRB_*`, immediate command/response, DMA position, and related output/input endpoint macros define command ring, response ring, immediate verb, codec address, busy/result-valid, and DMA position buffer fields.
  - Generic HDA-style `GLOBAL_CAPABILITIES`, version, payload capability, global control/status, wake, state-change, interrupt control/status, wall clock, stream synchronization, and CORB base-address fields follow.
  - `AZCONTROLLER0_WALL_CLOCK_COUNTER_ALIAS` and `AZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS` expose alias wall-clock fields.
  - Later `AZALIA_*`, `AZ_CLOCK_CNTL`, and `AZ_MEM_GLOBAL_PWR_REQ_CNTL` define payload capability packing, clock gating, turn-on/off delays, and global memory power request disable fields.
- DCE/DCCG/clock gating:
  - `DCE_VERSION` exposes major/minor version fields.
  - `DCCG_GATE_DISABLE_CNTL5`, `DCCG_GATE_DISABLE_CNTL2`, and `DCCG_GATE_DISABLE_CNTL6` define root gate disable bits for `SYMCLK[A-E]`, PHY symbol clocks, `DPPCLK[0-3]`, `DSCCLK[0-3]`, and `HDMISTREAMCLK0`.
  - `SYMCLK[A-E]_CLOCK_ENABLE`, `PHY[A-E]SYMCLK_CLOCK_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`, and `SYMCLK_PSP_CNTL` define per-clock enable/source-select/force-on controls.
- DMCUB/DMU and power/interruption fields:
  - `DMCUB_RBBMIF_SEC_CNTL`, `DMCUB_SEC_CNTL`, `DMCUB_REGION3_TMR_AXI_SPACE`, and `DMCUB_SCRATCH16` through `DMCUB_SCRATCH23` define security-level, timer AXI-space, interrupt status, and scratch-register fields.
  - `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `ZSC_CNTL`, `DMU_*_CGTT_BLK_CTRL_REG`, `ZPR_CLK_UNGATE_DELAY`, and `LONO_MEM_PWR_REQ_CNTL` define clock-source, deep-sleep clock-stop, gate-disable, SMU message interrupt, LONO/ZSC power, delay, and memory request controls.
- Display interrupt and display power-gating:
  - `DISP_INTERRUPT_STATUS_CONTINUE23`, `DISP_INTERRUPT_STATUS_CONTINUE25`, and `DCPG_INTERRUPT_DEST2` define status/destination masks for DCPG domains 22-25 and DSC0-5 underflow/core-error interrupts.
  - `DOMAIN22_PG_CONFIG/STATUS` through `DOMAIN25_PG_CONFIG/STATUS`, `DCPG_INTERRUPT_STATUS_3`, `DCPG_INTERRUPT_CONTROL_2`, and `DCPG_INTERRUPT_CONTROL_3` define power force/gate/status and interrupt mask/clear fields for late DCPG domains. `DCPG_INTERRUPT_CONTROL_2` begins before this chunk's domain-22 group and appears to cover domains 16-19, while `DCPG_INTERRUPT_CONTROL_3` covers domains 22-25 completely.
- DCHUBBUB and SDPIF:
  - `DCHUBBUB_ARB_QOS_FORCE`, `DCHUBBUB_ARB_DRAM_STATE_CNTL`, `DCHUBBUB_ARB_USR_RETRAINING_CNTL`, watermark registers A-D, host-VM control, watermark change control, and MALL control define p-state, c-state, user retraining, watermark, HostVM, and MALL state fields.
  - `DCHUBBUB_SDPIF_CFG[0-2]`, `DCHUBBUB_SDPIF_PIPE_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_NOALLOC`, `DCHUBBUB_SDPIF_PIPE_DMDATA_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_DCCMETA_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_CURSOR0_SEC_LVL`, `DCHUBBUB_SDPIF_PIPE_GPUVM_SEC_LVL`, and `SDPIF_REQUEST_RATE_LIMIT` define SDPIF security/noalloc/rate-limit fields for pipes 0-3.
- HUBP/HUBPREQ/HUBPRET instances:
  - `HUBP0` through `HUBP3` repeat the same masks for HUBP clock control, VM page config, MALL config, sub-viewport start-line fields, debug registers, and MALL status bits.
  - `HUBPREQ0` through `HUBPREQ3` repeat UCLK p-state force and status registers for MPTE row readiness, chunk request coordinates, self-refresh, p-state change allowance, user retraining, QoS urgent, vblank, HUBP enable, recovery/flush, and flip-active state.
  - `HUBPRET0` through `HUBPRET3` expose read-line vblank maximum fields.
- DPP and MPCC:
  - `DPP_TOP0_DPP_CONTROL` through `DPP_TOP3_DPP_CONTROL` define DPP fine-grain clock-gating repeat-disable fields.
  - `MPCC0_MPCC_MOVABLE_CM_LOCATION_CONTROL` through `MPCC3_*` define movable color-management location control/current bits.
  - `MPCC_MCM0_*` defines a large color-management macro set: shaper control, offsets/scales, LUT index/data/write enable, shaper RAM A/B region start/end metadata, 3D LUT index/data/read-write/output norm/offset/scale, 1D LUT control/index/data/LUT-control, 1D LUT RAM A/B PWL region metadata, and memory power control for shaper/3DLUT/1DLUT blocks.
  - `MPCC_MCM1_*` starts a second MPCC MCM instance with shaper control, offsets/scales, LUT metadata, and RAMA region definitions through the `REGION_14_15` mask group. The final region group is cut off at line 48865.

## Control Flow

There is no runtime control flow in this chunk. The implicit flow is compile-time macro substitution: driver source code includes this header, then register helpers combine a register value with a `*_MASK` and `*_SHIFT` pair to extract, clear, or insert a field. The order of macros follows hardware register blocks and instances, not an algorithm.

## State Model

The chunk defines symbolic access to hardware state rather than owning software state. The named fields describe:

- Audio controller ring state, immediate command state, DMA position buffer state, global HDA controller state, stream interrupt state, and wall-clock counters.
- Display clock and clock-gating state for symbol clocks, PHY symbol clocks, DPP clocks, DSC clocks, DMU clocks, Azalia clocks, and DPP top blocks.
- Power-gating state for DCPG domains 22-25, LONO/ZSC, Azalia memory, DWB, component buffer, and MPCC MCM SRAM-backed LUT memories.
- Interrupt status, destination, mask, and clear state for streams, controller global interrupts, DCPG domain events, DSC events, DMCUB events, and SMU messages.
- Display memory path state including DCHUBBUB arbitration, p-state/c-state gating, SDPIF security/noalloc configuration, HUBP MALL use, HUBPREQ p-state force/status, and MPCC color LUT contents/configuration.

Because all fields are hard-coded masks and shifts, correctness depends on alignment with the generated register address header and the ASIC hardware specification.

## Dependencies

- This header is expected to be consumed with sibling DCN 3.5 register headers, especially the corresponding address/offset header for `dcn_3_5_0` and higher-level AMD Display Core register tables.
- Macro consumers likely use AMDGPU/DC register helper conventions such as mask/shift field programming, where names are paired by `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- The repeated indexed blocks (`HUBP0-3`, `HUBPREQ0-3`, `DPP_TOP0-3`, `MPCC0-3`, `MPCC_MCM0-1`) depend on external instance-address mappings; this chunk only supplies bit layout, not base addresses or instance enumeration.
- Hardware behavior is external: some fields are status-only, some are write-one-clear interrupt fields, and some are control fields. This chunk does not encode access permissions or sequencing requirements.

## Risks

- A single incorrect mask/shift silently corrupts MMIO field programming. Risk is highest in dense packed fields such as interrupt masks, HUBPREQ status registers, MALL status bits, SDPIF security nibbles, and MPCC LUT region tables.
- Repeated instance blocks are visually similar. Copy-generation errors between `HUBP0-3`, `HUBPREQ0-3`, `DPP_TOP0-3`, or `MPCC_MCM0/1` could compile cleanly while targeting wrong bit positions or incomplete feature sets.
- Several macro names include doubled suffixes such as `*_MASK_MASK`, which is consistent with fields named `*_MASK` but can confuse ad hoc code generation or string-based tooling that assumes a single `_MASK` suffix.
- The chunk includes write/clear/status interrupt fields but no semantics. Consumers must know whether a field is level, sticky, write-one-clear, mask-enable, or destination-routing from register docs or neighboring driver code.
- The line range cuts through larger generated sequences. Partial visibility can hide required companion fields, especially around `DCPG_INTERRUPT_CONTROL_2` and the truncated `MPCC_MCM1` RAMA table.

## Unresolved Cross-Chunk References

- The preceding chunk likely contains the start of the Azalia controller definitions and may define related `AZCONTROLLER0` fields that mirror the `AZCONTROLLER1` fields seen here.
- `DCPG_INTERRUPT_CONTROL_2` appears mid-family in this chunk and likely continues a domain set from earlier lines; verifying domains 16-21 requires adjacent chunks.
- `HUBPRET0` through `HUBPRET3` are visible here, but only `HUBPRET_READ_LINE_CTRL0` fields are in this slice; any adjacent HUBPRET registers require neighboring chunks.
- `MPCC_MCM1` begins near the end of the range and is incomplete. Later chunks should contain the remaining `MPCC_MCM1` shaper RAMA regions plus any RAMB, 3DLUT, 1DLUT, and memory power fields analogous to `MPCC_MCM0`.
- The file-level report must reconcile these masks with the companion register-address definitions and with consumer code to determine which fields are actively used versus generated-but-unused.


### chunk_6831c283ddc5_0023 lines 48866-51087

# Chunk Research: chunk_6831c283ddc5_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 48866-51087

## Scope

This chunk is a generated-style register bitfield header fragment for DCN 3.5 MPCC MCM blocks. It contains only C preprocessor `#define` constants for field shifts and masks; it does not define functions, structs, enums, runtime data, or executable control flow. The visible macros describe MPCC color-management register fields for the tail of `MPCC_MCM1`, the full visible `MPCC_MCM2` block, and most of the visible `MPCC_MCM3` block up to an incomplete `1DLUT_RAMB_REGION_26_27` field group.

## APIs and Exports

The exported API surface is a large set of macro constants consumed by AMDGPU/DC display register access helpers. Each macro follows the local naming convention:

- `<block>_<register>__<field>__SHIFT`
- `<block>_<register>__<field>_MASK`

The primary block prefixes in this chunk are:

- `MPCC_MCM1_MPCC_MCM_*`: starts midstream at the final mask for `SHAPER_RAMA_REGION_14_15`, then covers the rest of MPCC MCM1 shaper RAM regions, 3DLUT, 1DLUT, and memory power fields.
- `MPCC_MCM2_MPCC_MCM_*`: covers a complete repeated set for shaper, 3DLUT, 1DLUT, and memory power fields visible in this chunk.
- `MPCC_MCM3_MPCC_MCM_*`: covers shaper, 3DLUT, and 1DLUT fields through the first three shift macros of `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27`.

Visible register families include:

- Shaper LUT control and data: `SHAPER_CONTROL`, `SHAPER_LUT_INDEX`, `SHAPER_LUT_DATA`, `SHAPER_LUT_WRITE_EN_MASK`, per-channel `SHAPER_OFFSET_*`, `SHAPER_SCALE_R`, and `SHAPER_SCALE_G_B`.
- Shaper RAM A/B piecewise-linear region descriptors: `SHAPER_RAMA_*` and `SHAPER_RAMB_*`, including start controls, end controls, and paired region registers `REGION_0_1` through `REGION_32_33` where present.
- 3D LUT programming and output normalization: `3DLUT_MODE`, `3DLUT_INDEX`, `3DLUT_DATA`, `3DLUT_DATA_30BIT`, `3DLUT_READ_WRITE_CONTROL`, `3DLUT_OUT_NORM_FACTOR`, and `3DLUT_OUT_OFFSET_{R,G,B}`.
- 1D LUT programming and RAM A/B regions: `1DLUT_CONTROL`, `1DLUT_LUT_INDEX`, `1DLUT_LUT_DATA`, `1DLUT_LUT_CONTROL`, `1DLUT_RAMA_*`, and `1DLUT_RAMB_*`.
- Memory power control for MCM submemories: `MEM_PWR_CTRL` fields for shaper, 3DLUT, and 1DLUT force/disable/low-power/state bits in `MPCC_MCM1` and `MPCC_MCM2`; the corresponding `MPCC_MCM3` memory power block begins after this chunk.

## Bitfield Layout Patterns

Most paired region registers share a fixed packing pattern:

- Region N `LUT_OFFSET`: shift `0x0`, mask `0x000001FFL`.
- Region N `NUM_SEGMENTS`: shift `0xc`, mask `0x00007000L`.
- Region N+1 `LUT_OFFSET`: shift `0x10`, mask `0x01FF0000L`.
- Region N+1 `NUM_SEGMENTS`: shift `0x1c`, mask `0x70000000L`.

The shaper RAM start controls use a 18-bit start value at shift `0x0` with mask `0x0003FFFFL`, plus a start segment field at shift `0x14` with mask `0x07F00000L`. Shaper RAM end controls pack a 16-bit end field at shift `0x0` with mask `0x0000FFFFL` and a base field at shift `0x10` with mask `0x3FFF0000L`.

The 1DLUT RAM A/B start/end controls differ from shaper end controls: start, start slope, start base, and end base fields use 18-bit masks `0x0003FFFFL`; end value plus end slope registers use lower and upper 16-bit masks `0x0000FFFFL` and `0xFFFF0000L`. 1DLUT per-channel offsets use mask `0x0007FFFFL`.

3DLUT control fields expose mode, size, index, data, 30-bit data lanes, read/write controls, output normalization, and per-channel offset/scale pairs. Output offset registers pack offset in the low 16 bits and scale in the high 16 bits.

`MEM_PWR_CTRL` groups pack force, disable, low-power mode, and state fields for shaper, 3DLUT, and 1DLUT memories across low, middle, and high bit positions. In this chunk the complete `MEM_PWR_CTRL` shift/mask groups are visible for `MPCC_MCM1` and `MPCC_MCM2`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is declarative: other driver code includes this header and uses the constants to compose, mask, read, or update MMIO register fields. The effective control flow exists in external register helper macros and DCN programming code that pair these `*_SHIFT` and `*_MASK` definitions with register addresses from sibling ASIC register headers.

## State Model

The hardware state represented by these definitions is MPCC MCM color pipeline state:

- Shaper LUT state, including LUT mode, index/data write path, write enable masks, per-channel offsets/scales, and RAM A/B piecewise-linear region topology.
- 3DLUT state, including LUT mode/size, index/data transport, read/write status and select bits, output normalization, and RGB output offset/scale.
- 1DLUT state, including mode/select/current state bits, host/index/data controls, RAM A/B region topology, per-channel start/end/slope/base fields, and offsets.
- Memory power state for shaper/3DLUT/1DLUT SRAMs where the full `MEM_PWR_CTRL` group is present.

The macros themselves hold no mutable state. They encode hardware field contracts that must match the register specification exactly.

## Dependencies

This chunk depends on surrounding generated register headers for complete use:

- Register address definitions are not present here and are expected in the corresponding DCN 3.5 register header files.
- Higher-level register access macros in AMDGPU/DC code are expected to consume these shift/mask names by convention.
- The naming and layout repeat across MPCC MCM instances, so code may rely on table-generated structures or macro concatenation patterns elsewhere in the driver.
- Adjacent chunks provide the missing beginning and ending of several logical register groups, especially because this chunk starts and ends inside repeated field sequences.

## Risks

- Boundary truncation risk: line 48866 is only the final `MASK` macro for `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_14_15`; the corresponding shifts and earlier masks are outside this chunk.
- Boundary truncation risk: line 51087 stops after `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27__...REGION27_LUT_OFFSET__SHIFT`; the remaining shift and masks for that same register are in the next chunk.
- Because these constants are generated hardware contracts, a single wrong mask or shift can silently corrupt color-management programming, LUT loading, or memory power control.
- Many repeated region groups differ only by instance number, RAM side, and region index. Manual edits are therefore prone to copy/paste errors that compile cleanly.
- Mask constants use `L` suffixes and packed 32-bit values. Consumers must avoid sign/width assumptions if these are promoted in expressions, though the masks here are conventional for kernel register programming.
- Incomplete logical groups at chunk boundaries should not be evaluated as absent hardware support; the missing macros are visible cross-chunk references, not necessarily missing definitions.

## Unresolved Cross-Chunk References

- The full `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_14_15` group begins before line 48866 and should be reconciled with the prior chunk.
- Earlier `MPCC_MCM1` shaper control, scale, RAMA start, offset, and lower RAMA region definitions begin before this chunk.
- The `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` group continues after line 51087 with at least `REGION27_NUM_SEGMENTS__SHIFT` and four masks.
- The `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, `30_31`, `32_33`, and `MPCC_MCM3_MPCC_MCM_MEM_PWR_CTRL` definitions follow after this chunk.
- Whole-file consumers need adjacent chunks to verify whether all MPCC MCM instances expose identical macro families and whether any generation differences are intentional.


### chunk_c3ad7d03d138_0024 lines 51088-53440

# Chunk Research: chunk_c3ad7d03d138_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 51088-53440

## Scope

This chunk is a generated-style slice of the DCN 3.5 shift/mask register header. It defines preprocessor constants for register field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no functions, structs, enums, storage objects, conditionals, or executable statements in the requested range.

The range begins in the middle of the `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` field group and ends in the middle of the `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA` field group. The visible body covers display timing, DP/HDMI link and stream encoders, DSC, DIO/DCIO/GPIO control, DLPC, DPIA MU, and Azalia/AFMT audio packet fields.

## APIs And Data Defined

This header exports compile-time field metadata consumed by AMD display register helper macros. The API surface is the naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `<REGISTER>__<FIELD>_MASK`: mask for the same field in the 32-bit register value.

Major visible register families:

- `MPCC_MCM3` fields for the tail of 1D LUT RAMB region 26/27, complete region pairs 28/29 through 32/33, and `MPCC_MCM_MEM_PWR_CTRL` fields for shaper, 3D LUT, and 1D LUT memory power force/disable/low-power/state bits.
- `OPP_TOP_CLK_CONTROL` and `OPTC_DLPC_CONTROL` single-register fields for clock gating and DLPC snapshot muxing.
- `OTG0` through `OTG3` fields for vertical count stop, DLPC resync/snapshot, long vblank status, CRC window readback for CRC0/CRC1 windows A/B on X/Y axes, and DRR vcount tracking.
- `DP0` through `DP4` fields for VBID MSA transmission, MSE SAT encryption controls/status for six slots, ALPM scrambled-zero behavior, stream/link symbol counters, and link cycle counter controls.
- `DIG0` through `DIG4` fields for front-end/back-end mode, clock enables, soft resets, clock-on status bits, FIFO maximum level, HDMI Dolby Vision/TMDS controls, and stream mapper link target.
- `AFMT0` through `AFMT5` fields for audio content protection packet type/dependent bytes and blank test-data enable.
- `DIO`, `DC`, `DCIO`, `UNIPHYA` through `UNIPHYE`, `INTERCEPT`, and `PWRSEQ0/1` fields for DPIA muxing, DDC I2C clock enables, DCN/DIO status, DIO clock gating, PSP interrupt status/clear, stream mapping, PHY channel crossbar enables, DLPC reset/intercept state, GPIO drive strength/impedance, and panel power-sequence GPIO control.
- `DSCC0` through `DSCC3` and `DSC_TOP0` through `DSC_TOP3` fields for DSC config, interrupt status/enable, FGCG reporting disable, dynamic DSCCLK clock gating, and DSC debug/test clock mux.
- `HDMI_*` and `HDMI_TB_ENC_*` fields for HDMI link encoder enable/reset/clocking, FRL lane training and jitter/meter-buffer controls, stream encoder clock/input/FIFO controls, FRL and borrow-buffer memory power controls, metadata and VBI packet controls, generic packet controls 0-2 for generic packets 0-14, generic packet line references, ACR CTS/N fields and status, buffer levels, active/blank timing, CRC controls/results, encryption, mode, and input FIFO status.
- `DP_STREAM_ENC0` through `DP_STREAM_ENC3`, `DP_SYM32_ENC0` through `DP_SYM32_ENC3`, and `DP_DPHY_SYM320/321` fields for stream FIFO max level, MSA transmission enable, BS/LLCP/cycle counters, DPHY SAT VC encryption settings/status, encryption/cipher error status, and short last TPS2 period.
- `DLPC_*` fields for DLPC enablement across OTG/OPP/MPCC/DWB/DISPCLK/RAMP domains, current count, snapshot, power-up, OTG resync, ZSC/LONO power-up, spare, and counter initialization.
- `DPIA_*` fields for global and per-port MU clock/reset control, TPI status and max credit count, interrupt status/control/local ack, microsecond reference control, hidden port adapter status, glue I/O enable, six performance counter controls, performance index/data, and spare.
- `AZALIA_F2` and `AZF0ENDPOINT0` through partial `AZF0ENDPOINT5` fields for audio content protection index/data, packet enable, type/dependent bytes, AI support, and endpoint FGCG reporting disable.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish an MPCC MCM 1D LUT RAMB region pair and memory power-control section.
2. Define OTG timing/CRC/readback groups for OTG0-OTG3.
3. Alternate DP and DIG encoder groups for instances 0-4.
4. Define AFMT0-4 audio packet fields, DIO/DCIO/GPIO/UNIPHY/PWRSEQ fields, and DSC/DSCC fields.
5. Define HDMI link, FRL, stream, and TMDS/TERB encoder fields, followed by AFMT5.
6. Define DP stream/SYM32/DPHY, DLPC, DPIA MU/perf, and Azalia endpoint fields.

Runtime sequencing, polling, locking, and write ordering live in consumers that include this header and pair these masks with register offsets.

## State And Data Effects

This chunk has no direct side effects. It does not read or write hardware, allocate memory, mutate driver state, or perform synchronization.

The constants indirectly affect hardware state when driver code uses them with MMIO helpers. A wrong shift or mask in this range can corrupt field writes or reads for display pipeline memory power state, timing generator status, DP/HDMI link encoding, DSC interrupts, GPIO/power sequencing, DPIA mux and MU control, or audio packet metadata.

Several fields are status/readback-oriented (`*_STATUS`, `*_READBACK`, `*_PENDING`, `*_ERROR`, `*_RESET_DONE`, `*_CALIBRATED`, `*_ACTIVE`), while others are control bits (`*_ENABLE`, `*_RESET`, `*_DIS`, `*_FORCE`, `*_INT_EN`). The header itself does not encode access type, so consumers must know which fields are read-only, write-one-to-clear, sticky, double-buffered, or timing-sensitive.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h` supplies the matching `mm*` register offsets and base indices for these field definitions.
- DCN 3.5 display code includes this header from `display/dmub/src/dmub_dcn35.c`, `display/dc/irq/dcn35/irq_service_dcn35.c`, and `display/dc/resource/dcn35/dcn35_resource.c`.
- Register helper macros in AMD display code depend on the exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` spellings to build field read/write operations.
- The broader AMDGPU display stack supplies register-access wrappers, SOC/IP base addressing, instance tables, link/encoder resource mapping, IRQ handling, and DMUB/DC resource setup. This chunk only supplies field layout constants.
- The generated register database or silicon documentation is the external source of truth for field positions and masks; the local source alone cannot prove that the field layout matches hardware.

## Risks And Invariants

- Boundary risk: the first line is only the `REGION27_NUM_SEGMENTS__SHIFT` entry for `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27`; the earlier shift entries for region 26 and region 27 LUT offset are before this chunk.
- Boundary risk: the chunk ends after three shift entries for `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`; its remaining shifts, masks, and endpoint FGCG field are after this chunk.
- Shift/mask pairs must stay synchronized. Most complete fields in this range have one shift and one mask; partial boundary groups do not.
- Repeated instance families (`OTG0-3`, `DP0-4`, `DIG0-4`, `DSCC/DSC_TOP0-3`, `DP_SYM32_ENC0-3`, `DPIA_PORT0-3`, `AZF0ENDPOINT0-4`) rely on generated consistency. Instance-number copy errors are hard to detect because many masks are identical across instances.
- Several fields span high bits, including `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Consumers must use unsigned-width-safe operations when composing or extracting values.
- Field names such as `OTG_DRR_CONTOL2` preserve hardware/header spelling. Renaming to a corrected spelling would break existing macro consumers.
- The chunk mixes control and status definitions without type information. Incorrectly writing status or readback masks, or polling control-only fields, would be a consumer-side bug not prevented by this header.
- HDMI generic packet controls are dense and repetitive across packet indices 0-14. Off-by-one field use can direct packets to the wrong slot, line reference, immediate-send bit, or pending bit.
- Global DIO/DCIO/GPIO/DLPC/DPIA controls can affect multiple display outputs or USB-C/DPIA paths, unlike per-link DP/DIG/OTG fields.

## Unresolved Cross-Chunk References

- The earlier `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` shift definitions are before line 51088.
- The rest of `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA`, later `AZF0ENDPOINT5` masks, and subsequent Azalia endpoint groups are after line 53440.
- Matching register offsets, `_BASE_IDX` values, and any register block comments live in `dcn_3_5_0_offset.h` and other chunks of this file.
- Field access semantics such as read-only, write-one-to-clear, double-buffering, reset values, valid enum values, and required sequencing are not present in this macro-only slice.
- File-level license, include guard, earlier/later generated register groups, and final `#endif` are outside the requested line range.


### chunk_23ce95e2a200_0025 lines 53441-53485

# Chunk Research: chunk_23ce95e2a200_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 53441-53485

## Scope

This chunk is the final section of a generated AMD DCN 3.5.0 register shift/mask header. It contains preprocessor constants for Azalia function 0 endpoints 5, 6, and 7, specifically ACP data fields and the endpoint fine-grain clock-gating repeat-disable field. The chunk ends with the file-level `#endif` for the header guard or conditional include wrapper.

There are no C functions, structs, enums, inline helpers, or runtime statements in this range.

## APIs

The public API surface is a set of `#define` constants consumed by register access code:

- `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_TYPE__SHIFT`, `ACP_TYPE_DEPENDENT_BYTE0__SHIFT`, and `ACP_TYPE_DEPENDENT_BYTE1__SHIFT` define bit positions 8, 16, and 24 for endpoint 5 ACP data fields.
- `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__ACP_INDEX_MASK`, `SUPPORTS_AI_MASK`, `ACP_PACKET_ENABLE_MASK`, `ACP_TYPE_MASK`, `ACP_TYPE_DEPENDENT_BYTE0_MASK`, and `ACP_TYPE_DEPENDENT_BYTE1_MASK` define the endpoint 5 ACP data bit masks.
- `AZF0ENDPOINT5_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__ENDPOINT_FGCG_REP_DIS__SHIFT` and `_MASK` define a one-bit endpoint 5 repeat-disable field at bit 0.
- `AZF0ENDPOINT6_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__...` defines the complete endpoint 6 ACP data shift and mask set: index bits 0-5, `SUPPORTS_AI` bit 6, `ACP_PACKET_ENABLE` bit 7, `ACP_TYPE` bits 8-9, byte 0 bits 16-23, and byte 1 bits 24-31.
- `AZF0ENDPOINT6_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__...` defines the endpoint 6 one-bit repeat-disable field.
- `AZF0ENDPOINT7_AZALIA_F0_CODEC_PIN_CONTROL_ACP_DATA__...` repeats the same ACP data layout for endpoint 7.
- `AZF0ENDPOINT7_AZALIA_F0_ENDPOINT_FGCG_REP_DIS__...` defines the endpoint 7 one-bit repeat-disable field.

These macros are intended to be paired with register-address macros from companion generated headers or earlier chunks, then used by AMDGPU/DCN register read-modify-write helpers to isolate or compose field values.

## Control Flow

There is no runtime control flow. The preprocessor simply binds symbolic names to integer constants during compilation.

The only preprocessor control-flow visible in the chunk is the closing `#endif` at line 53485. Its opening directive is outside the requested range, so this chunk only confirms that the header's conditional region terminates here.

## State And Side Effects

The chunk defines no storage and performs no side effects. It contributes compile-time constants only.

The implied hardware state represented by these constants is:

- ACP data layout for Azalia F0 codec pin-control registers on endpoints 5, 6, and 7.
- A one-bit `ENDPOINT_FGCG_REP_DIS` control for endpoints 5, 6, and 7.

Any actual state mutation occurs in consumers that use these masks and shifts to read or write memory-mapped GPU audio/display registers. Those consumers are outside this chunk.

## Dependencies

This chunk depends on the surrounding generated register-header ecosystem:

- Register address definitions for `AZF0ENDPOINT5`, `AZF0ENDPOINT6`, and `AZF0ENDPOINT7` are not present here and must come from companion offset headers or earlier sections of this file family.
- Field access macros or helper functions that combine `*_SHIFT` and `*_MASK` constants are outside this chunk.
- The numeric layout must match the ASIC register specification for DCN 3.5.0 Azalia endpoint ACP data registers.
- The final `#endif` depends on an opening include guard or conditional compilation directive before this range.

No external libraries or runtime symbols are referenced directly.

## Risks And Edge Cases

- The chunk begins mid-endpoint-5 definition set. Endpoint 5 `ACP_INDEX__SHIFT`, `SUPPORTS_AI__SHIFT`, and `ACP_PACKET_ENABLE__SHIFT` are likely in the previous chunk, so endpoint 5 is incomplete if this range is read in isolation.
- Endpoint 6 and endpoint 7 have complete visible ACP data shift/mask pairs, but their register offsets are not visible here.
- The masks use `L` suffixes. On normal kernel targets this is harmless, but any nonstandard use in narrower compile-time contexts should preserve the intended 32-bit values, especially `0xFF000000L`.
- A copy/paste or generator error would be easy to miss because endpoint 5, 6, and 7 definitions intentionally repeat the same bit layout with only the endpoint number changed.
- The final `#endif` means appending additional generated definitions after this range would require reopening or moving the surrounding guard.

## Unresolved Cross-Chunk References

- The earlier lines for endpoint 5 ACP data shifts are outside this chunk.
- The opening preprocessor directive matched by the final `#endif` is outside this chunk.
- The register offset/header definitions that name the corresponding endpoint registers are outside this chunk.
- Consumers that interpret `ACP_TYPE`, `ACP_TYPE_DEPENDENT_BYTE0`, `ACP_TYPE_DEPENDENT_BYTE1`, and `ENDPOINT_FGCG_REP_DIS` are outside this chunk, so the semantic meaning of field values is not visible here.

