# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4a45db4a7c5e_0001: lines 1-4833
- chunk_04224cb32bbf_0002: lines 4834-6813

## Synthesized Findings

### chunk_4a45db4a7c5e_0001 lines 1-4833

# Chunk Research: chunk_4a45db4a7c5e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h`
Line range: 1-4833

## Scope and Role

This chunk begins the generated-style AMD DCE 11.2 register enumeration header. It includes the AMD/MIT license block, the `DCE_11_2_ENUM_H` include guard, and 931 visible `typedef enum` declarations that assign symbolic names to hardware register field values.

The file is not executable driver logic. Its public surface is a large set of C enum typedefs used by AMD display code and generated register programming helpers to make bitfield values readable when programming DCE 11.2 display hardware. The visible chunk covers display controller timing, clock, GPIO, graphics plane, HDMI/TMDS/DIG/DP/AUX, formatter, line buffer, scaler, color management, underlay, watermark, and Azalia audio enum families.

The requested range ends exactly at line 4833 on the opening line of `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET`. That enum's body and closing typedef name are outside this chunk, as are the rest of the header and final `#endif`.

## Visible APIs

- The include guard API starts with `#ifndef DCE_11_2_ENUM_H` and `#define DCE_11_2_ENUM_H`, making this header idempotent for C consumers.
- The main API is a set of enum typedef names. Each enum name generally follows `<register>_<field>` naming, and each enumerator generally follows `<register>_<field>_<semantic_value>` or a shorter block-specific semantic prefix.
- CRTC/timing APIs include control, blanking, interlace, sync polarity, trigger A/B source and polarity, force-count, flow control, update locking, vertical interrupts, CRC selection, external timing sync, static-screen override, 3D structure, and horizontal repetition enums.
- Performance and clocking APIs include `PERFCOUNTER_*`, `PERFMON_*`, generic `ENABLE`/`ENABLE_CLOCK`, `DCCG_*`, reference-clock source selections, pixel-rate PLL source selections, DVO clock skew controls, audio DTO source selections, debug clock/output selectors, ramp/fifo/error-detect controls, clock branch resets, and soft-reset selectors.
- DCIO/DCIOCHIP APIs include generic signal mux selections, UNIPHY clock and channel selections, external pad signal selections, GPIO debug controls, HPD mask modes, LVTMA power sequencing, backlight PWM controls, GSL/swaplock/genlock selectors, GPU timer selectors, lane and interrupt selectors, impedance calibration timing, AUX pad/electrical controls, mask/enable field widths, and reference-source selectors.
- DCP graphics plane APIs include graphics enable, depth/format, tiling geometry, array/microtile mode, endian swap, RGBA crossbar routing, update locks, surface update status, DFQ controls, page-flip interrupt controls, prescale/CSC/denorm/rounding/keyer modes, degamma/gamut/regamma/dither controls, cursor and cursor2 modes, LUT programming formats, CRC controls, GSL/flip/stereosync settings, rotation, XDMA underflow, and surface counter controls.
- HDMI/TMDS/DIG/AFMT APIs include HDMI keepout, clock channel rate, null/audio/ACR/infoframe/generic packet send/continuous controls, audio delays, deep color depth, TMDS pixel/color format and control channel test selectors, DIG front-end source/stereosync selections, FIFO/debug/CRC/test-pattern controls, AFMT audio packet/source/CRC controls, and DIG back-end mode/HPD selection.
- DisplayPort APIs include link-training completion, embedded panel mode, pixel encoding, dynamic/YCbCr range, component depth, MSA override controls, lane count, stream-disable deferral/status/masks, video timing and M/N generation, enhanced frame mode, DPHY lane/test/training/CRC/PRBS controls, secondary packet/audio/timestamp controls, MST stream allocation controls, HBR2 pattern mode, fast training controls, AUX arbitration/SW/interrupt/reference/timing/window/threshold/error/reset controls, and AUX GTC sync controls.
- Formatter, line-buffer, scaler, and color-management APIs include FBC idle mask bits, FMT pixel/subsampling/bit-depth/dither/clamp/CRC/debug controls, LB data format, vline/vblank interrupt and sync reset controls, MVP flip/swap-lock controls, LBV pixel/memory/sync controls, SCL coefficient RAM and scaling mode/tap/replication/update/sharpness controls, SCLV interlace/update controls, and `COL_MAN_*` CSC/gamma/prescale/denorm/global-passthrough settings.
- Underlay and watermark APIs include `UNP_*` graphics, tiling, format, color expansion, video format, crossbar, lock/update, stereo/stack interlace, CRC, rotation, pixel drop, buffer mode, plus `WATERMARK_MASK_CONTROL`.
- Azalia audio APIs visible at the end include codec reset, audio port connectivity, controller enable/status, global capabilities/control/status, stream synchronization for streams 0-15, CORB/RIRB sizing and pointer reset, immediate command status, DMA position buffer enable, output stream descriptor status/control/format fields, F2 converter and pin-control fields, latency counter control, and F0 converter/pin/input-converter/input-pin widget capability enums through the beginning of one incomplete input-pin processing-widget enum.

## Control Flow

There is no runtime control flow in this chunk. It contains declarations only: enum constants are consumed by other compilation units when they build register values, compare decoded register fields, or document expected bitfield values.

The only preprocessor flow visible is the header guard. Because the closing `#endif` is after line 4833, this chunk is an opening fragment of a larger guarded header. A consumer cannot compile only this line range as a standalone header because line 4833 starts an enum definition that is completed later.

The implicit flow encoded by the declarations is hardware state-machine selection rather than C execution. Examples include CRTC trigger source selection, interrupt clear/mask/type values, DCCG clock source and reset selectors, DP link-training and AUX transaction controls, HDMI packet send/continuous controls, scaler update locks, and Azalia stream reset/run/status fields. Those enums must be interpreted by code that knows the target register and field layout.

## State and Data Model

- The chunk defines symbolic integer states for DCE 11.2 register fields. Values are explicit hexadecimal constants, so the ABI is the numeric hardware encoding rather than the compiler-assigned enum order.
- Most enums are binary `FALSE/TRUE`, `DISABLE/ENABLE`, `NOOP/FORCE`, masked/unmasked, asserted/deasserted, active/idle, or not-set/set state wrappers.
- Multi-value enums represent mux selections, lane/channel selections, component depth, pixel formats, tiling geometry, PLL/reference sources, timing modes, sample rates, channel counts, FIFO/CRC/debug selectors, scaler tap counts, and packet/audio formatting choices.
- Many fields include reserved or undefined encodings. The header preserves these encodings as named enum constants rather than hiding them, which lets low-level register code express exact hardware values and avoid accidental renumbering.
- Some enum families repeat the same semantic pattern for several hardware instances: `STREAM_0_SYNCHRONIZATION` through `STREAM_15_SYNCHRONIZATION`, GSL0/GSL1/GSL2 selectors, CRTC vertical interrupt 0/1/2 controls, cursor/cursor2 controls, TMDS CTL0-CTL3 controls, DPHY lane 0-3 selections, and RGB component LUT/prescale formats.
- The enum type names do not create storage. The actual mutable state is in hardware registers and in driver code that writes bitfields using these constants.

## Dependencies

- This header depends only on the C preprocessor and C enum syntax in the visible range; there are no `#include` directives or local type dependencies before line 4833.
- Practical consumers depend on companion AMD register headers in the same generated register family, such as address and shift/mask headers, to know which numeric enum value belongs in which register bitfield.
- The semantic dependency is DCE 11.2 hardware documentation. The enum values are register encodings; changing a value changes hardware programming behavior.
- Driver code using these enums is likely under AMDGPU display paths that program CRTC, DCCG, DCIO, DCP, DIG, DP AUX, FMT, LB, SCL, color-management, underlay, watermark, and Azalia audio blocks.
- The chunk relies on the rest of this same header for syntactic completion, because the last visible enum starts at line 4833 and its enumerators are outside the requested range.

## Risks and Invariants

- Numeric values are hardware ABI. Reordering, renaming with value changes, or replacing explicit constants with implicit enum numbering would be unsafe.
- Several enum values are sparse or non-monotonic. Examples visible in this chunk include trigger source selectors, DP/HBR2 patterns, DCP array modes, DCP CRC source selection, SCL horizontal tap counts, and many reserved encodings. Consumers must not assume contiguous values from 0 to the last listed entry.
- The names contain generated spelling and consistency issues such as `OCCURED`, `PROGRASSIVE`, `PAHSE`, `RESETET`, `ATTAMPS`, `STEAM`, `CAPABLILITY`, and `PROCESING`. These are part of the exposed token API in this header; correcting spelling can break users even if numeric values stay unchanged.
- Some enum names are generic enough to collide if used carelessly outside guarded include scopes, notably `ENABLE`, `ENABLE_CLOCK`, `SurfaceEndian`-style families later in the file, and short enumerator names in some block-specific enums. This chunk itself defines globally visible C enum tags, typedefs, and enumerators.
- Many enum typedefs have identical two-value layouts but distinct type names. Collapsing them to a shared enum would reduce duplication but would lose register-field context and can obscure code review of hardware programming.
- The chunk ends mid-declaration. Any automated chunk parser must treat `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET` as unresolved until the next chunk supplies its enumerators and closing typedef.
- Because the header is generated-style documentation, manual edits risk drifting from ASIC register specs and from matching generated address/mask headers.

## Unresolved Cross-Chunk References

- The body and closing typedef for `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET` continue after line 4833.
- The rest of `dce_11_2_enum.h` after this chunk contains additional enum families not covered here and the closing `#endif /* DCE_11_2_ENUM_H */`.
- Actual register address definitions, bit shifts, and masks are not in this chunk. Cross-reference companion `dce_11_2_*` headers to map these values to concrete registers and fields.
- This chunk does not show any driver call sites. Consumers that write CRTC, DCP, DCCG, DCIO, DIG/DP/HDMI/FMT/LB/SCL/UNP/Azalia registers are needed to determine which enum constants are actively used and which are documentation-only.
- Runtime behavior for interrupt ack/mask fields, clock/reset sequencing, link training, AUX transactions, scaler updates, and audio stream control is implemented outside this header in AMDGPU display driver code.


### chunk_04224cb32bbf_0002 lines 4834-6813

# Chunk Research: chunk_04224cb32bbf_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_enum.h`
Line range: 4834-6813

## Scope

This chunk is the final 1,980-line slice of the generated DCE 11.2 register enum header. It starts inside the `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_AUDIO_WIDGET_CAPABILITIES_PROCESSING_WIDGET` enum body and runs through the end of the file, including the closing `#endif /* DCE_11_2_ENUM_H */`.

The content is entirely `typedef enum` declarations and enum constants for AMD display/audio/register fields. There are no functions, structs, macros, includes, executable statements, or conditional sub-blocks inside the requested range.

## APIs And Data Defined

The chunk contributes C enum typedefs used as symbolic names for hardware register field values. The declarations are public within any translation unit that includes this header, but they do not allocate storage.

The visible range contains 226 `typedef enum` declarations. Major groups are:

- Azalia/HD-audio input pin and F2 converter fields: pin capabilities, HBR capability, converter format stream type, sample base rate/multiple/divisor, bits per sample, channel count, digital converter enable, input pin enable, unsolicited response enable, and per-multichannel mute bits.
- Blender (`BLND_*`) fields: blend mode, stereo type/polarity, feedthrough, alpha mode, overlap-only, multiplied mode, stereo-sampling mode, forced frame/top polarity, PTI enable, SuperAA degamma/regamma enable, underflow interrupt ack/mask, vertical-update locks, debug mux, and test debug write enable.
- Common surface/tiling/enumeration domains: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, pipe/bank interleave sizes, shader-engine/GPU tile sizing, `DebugBlockId` and older/by-N debug block variants, color/depth/stencil/compression formats, buffer/image data and numeric formats, tile split/sample split/pipe config/bank dimensions, cache policy, memory type, perfmon modes, and surface array/tiling modes.
- Display interrupt/reset/control fields: HPD interrupt ack/polarity/RX ack, DP debug enables/error modes/FIFO interrupt controls, power-management assert reset, DAC/TMDS mux selection, soft-reset bits for DAC, I2S/SPDIF, DB clock, FMT0-FMT5, MVP, ABM, DVO, DIGA-DIGG FE/BE, DPDBG, DIGLPA/B FE/BE, stereo sync selection, DCO debug block/clock selectors, HDMI RX status timer type, and FMT420 memory source selection.
- DOUT I2C/DDC fields: transfer start/stop, controller reset, reset-send, software status reset, DDC line selection, transaction count, debug reference selection, arbitration priority/queue/abort/register-use flags, ack value, DDC speed threshold, SDA/SCL drive behavior, EDID detect mode, stop-on-NACK behavior, data-index write, EDID reset-before-read, and read-request interrupt type.
- Video blender (`BLNDV_*`) mirrors of the BLND controls and locks.
- DPCSTX debug/link fields: config-clock selector, TX symbol clock selector, TX symbol clock divide-by-two selector, debug clock selector, and DVI link mode.

Most enum values are small hardware encodings such as `0x0`/`0x1` booleans, selector ordinals, reserved values, and fixed format IDs. Some domain enums are larger maps, especially `DebugBlockId`, color/surface formats, data formats, and DCO debug block selection.

## Control Flow

There is no direct control flow. The header only gives names to numeric register values. Runtime behavior comes from external driver code that may use these constants while composing register writes, decoding register reads, selecting display/audio paths, handling interrupts, or configuring tiling/format/debug hardware.

Because this chunk ends the header guard, preprocessing control flow from earlier lines matters: all declarations in this chunk are protected by `DCE_11_2_ENUM_H`, but no new conditional compilation is introduced here.

## State And Data Effects

The chunk has no mutable state and performs no I/O. Its effects are compile-time only:

- It adds enum tags, typedef names, and enumerator identifiers to the C namespace.
- It gives register field values symbolic names but does not enforce range checks or type safety at runtime.
- It affects generated code only if consumers reference these enum constants instead of raw integer literals.

Hardware state changes are indirect and outside this chunk. If a consumer writes one of these values into a register field, the resulting behavior depends on the associated register definition in sibling offset/mask headers and the ASIC programming sequence.

## Dependencies

- The file-level dependency is the header guard declared before this range: `DCE_11_2_ENUM_H`.
- The enum names correspond to DCE 11.2 register documentation and are expected to align with generated register offset/mask headers for the same ASIC block, such as DCE 11.2 register field definitions outside this file.
- No C library or kernel headers are needed by this chunk; plain C enum syntax is sufficient.
- Several names in this chunk, including `SurfaceEndian`, `DebugBlockId`, `BLND_CONTROL_BLND_MODE`, `DOUT_I2C_CONTROL_GO`, `AZALIA_F2_CODEC_INPUT_CONVERTER_CONTROL_CONVERTER_FORMAT_STREAM_TYPE`, and `DPCSTX_DVI_LINK_MODE`, also appear in sibling AMD ASIC enum headers. The project must avoid including conflicting generated enum headers together unless their guards and inclusion strategy prevent duplicate type/enumerator definitions.

An `rg` scan under `sources/linux/drivers/gpu/drm/amd` did not find direct `#include` references to `dce_11_2_enum.h` in this snapshot, so immediate consumers are not visible from this chunk alone.

## Risks And Invariants

- The requested start line is syntactically mid-enum: line 4833 contains the `typedef enum ... {` opener and line 4834 begins the first visible enumerator. Chunk-local parsers must not treat this range as a standalone C translation unit.
- The final line is the file-level closing guard. Removing or moving it would break the whole header, not only this chunk.
- Enum numeric values are hardware ABI. Renaming constants is mostly a source-compatibility issue, but changing values can misprogram registers.
- Reserved values are explicitly named in several enums. Callers may rely on those names for masking, validation, or documentation, even when the hardware behavior is undefined or reserved.
- Several large generic enum names are not DCE-prefixed (`SurfaceEndian`, `ArrayMode`, `DebugBlockId`, `ColorFormat`, etc.). These are collision-prone if multiple AMD generated enum headers are included in one compilation unit.
- Spelling in generated identifiers appears intentionally preserved from source documentation, including names like `PROCESING`, `QUATER`, and `TRACTION`. Correcting spelling would be an API break for any source that references those identifiers.
- The BLND and BLNDV groups are near-mirrors. Bulk edits must keep their value maps aligned where the hardware expects identical encodings, while still preserving the `V`-specific names.

## Unresolved Cross-Chunk References

- The opening of the first enum in this range is on line 4833, outside the chunk.
- Earlier Azalia F0 input converter and input pin capability enums are in the previous chunk and complete the context for the first visible declarations.
- The matching register offset, shift, and mask macros for these enum values are outside this file and are needed to determine exact register-field placement.
- No generator or upstream register database is visible here, so the authoritative source for the enum ordering and reserved-value meanings remains outside the chunk.
- Actual call sites that include this header or use these enum constants were not visible via direct include search under the AMD driver tree; integration may happen through generated aggregate headers or may be dormant in this snapshot.

