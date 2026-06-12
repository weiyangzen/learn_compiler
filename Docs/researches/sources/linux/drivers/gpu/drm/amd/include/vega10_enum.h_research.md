# Research: sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_47fb3920a35f_0001: lines 1-7651
- chunk_9b0c280828ee_0002: lines 7652-15210
- chunk_4c98275fbea6_0003: lines 15211-21530
- chunk_2fcca1816196_0004: lines 21531-22532

## Synthesized Findings

### chunk_47fb3920a35f_0001 lines 1-7651

# Chunk Research: chunk_47fb3920a35f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 1-7651

## Scope

This chunk is the opening 7,651-line slice of the generated Vega10 AMDGPU enum header. It starts with the AMD MIT-style license, opens the `_vega10_ENUM_HEADER` include guard, adds non-driver OpenGL blend alias compatibility macros under `_DRIVER_BUILD`/`GL_ZERO`, defines the guarded `GDS_PERFCOUNT_SELECT` enum, and then declares a large set of typed integer constants for chip, display, audio, scaler, memory, tiling, cache, and performance-monitor register fields.

The range is data-only C header content. It contains no functions, structs, executable statements, dynamic allocation, or runtime control flow. It declares 707 complete `typedef enum` blocks across these visible sections: `GDS DATA_TYPE` (1), `Chip` (74), `AZSTREAM` (14), `BLNDV` (26), `LBV` (10), `CRTC` (136), `FMT` (26), `HPD` (3), `LB` (35), `DIG` (104), `DCP` (125), `DC_PERFMON` (32), `SCL` (28), `SCLV` (4), `DPRX_SD` (2), `AZF0STREAM` (1), `BLND` (26), `AZF0ENDPOINT` (34), and `AZF0INPUTENDPOINT` (26 complete enums before the chunk boundary).

The chunk ends at the comment for `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI enum`; that enum body starts after line 7651 and is outside this report.

## APIs And Data Defined

- The public API surface is C enum types and enumerators whose numeric values match Vega10 hardware register-field encodings. Consumers include the header and use names such as `MTYPE_UC`, `ARRAY_2D_TILED_THIN1`, `ADDR_SURF_MICRO_TILING_DISPLAY`, `PERFMON_COUNTER_MODE_*`, `FMT_*`, `CRTC_*`, `DCP_*`, `AZALIA_F0_*`, and `GDS_PERF_SEL_*` instead of raw field values.
- Lines 24-42 define compatibility aliases `GL__ZERO`, `GL__ONE`, `GL__SRC_COLOR`, and related blend-factor names to corresponding `BLEND_*` enumerators when building outside `_DRIVER_BUILD` and when `GL_ZERO` is not defined. The `BLEND_*` targets are not declared in this slice.
- `GDS_PERFCOUNT_SELECT` is independently protected by `ENUMS_GDS_PERFCOUNT_SELECT_H`. It maps GDS performance counter selectors for address/bank conflicts, write/read buffer events, shader-engine/shader-array GDS operations, atomics, compare-exchange, byte/short operations, GWS release, and GWS bypass.
- The `Chip` section defines memory power controls, address/tile geometry, pixel/color/depth/stencil/surface/buffer/image formats, numeric format modes, FMASK/ASTC encodings, pipe/bank/row tiling, swizzle modes, request/fault types, cache policy and memory type values, RMI client ids, performance monitor modes, and DSM error-injection selectors.
- Display controller sections define register field values for audio streams, vertical and non-vertical blender blocks, line buffers, CRTC timing/interrupt/update-lock/CRC/test-pattern/external-sync/static-screen/3D-structure controls, format conversion and dithering, hot-plug detection, digital link/audio/HDMI/TMDS controls, display controller plane/cursor/LUT/CSC/CRC/GSL/XDMA controls, DC perfmon state/counter controls, scaler controls, scaler-viewport controls, and DisplayPort receiver stream descriptor pixel encoding/depth.
- Audio endpoint sections define Azalia/HDA codec converter and pin widget capability encodings for widget type, left/right swap, power control, digital capability, connection lists, unsolicited responses, processing/striping, format/amplifier overrides, amplifier presence, channel capability, pin EAPD/balanced/input/output/headphone/jack/impedance capabilities, multichannel mode, HBR capability, and the start of the input-endpoint pin capability set.
- Many enum values are simple booleans (`FALSE`/`TRUE`, disabled/enabled, status set/not set), while others are sparse hardware encodings. Examples include CRTC trigger source selectors, CRTC flow-control sources, surface formats, swizzle modes, and perfmon modes.

## Control Flow

There is no runtime control flow in this chunk. The only conditional flow is preprocessor gating:

1. `_vega10_ENUM_HEADER` prevents multiple inclusion of the full header.
2. `_DRIVER_BUILD` and `GL_ZERO` decide whether the `GL__*` blend aliases are emitted.
3. `ENUMS_GDS_PERFCOUNT_SELECT_H` separately prevents duplicate declaration of `GDS_PERFCOUNT_SELECT`.

The consuming runtime flow is indirect. Driver code includes this header, combines these enum values with register shift/mask headers, and writes or decodes packed hardware registers. For example, memory-management code programs MTYPE fields with `MTYPE_UC`, display code tests or sets CRTC/FMT/Azalia fields, and tiling code compares tiling flags against `ARRAY_*` or `ADDR_SURF_*` encodings.

## State And Data Effects

- This header has no mutable state and performs no I/O.
- Its constants affect hardware state only when consumers pack them into register writes or compare them against register/metadata values.
- Memory and VM consumers use visible values such as `MTYPE_NC`, `MTYPE_WC`/`MTYPE_RW`, `MTYPE_CC`, and `MTYPE_UC` to select cacheability/coherency behavior in PTE and hub configuration.
- Surface and display consumers use visible format and tiling values to encode framebuffer metadata, display scanout configuration, color/depth/stencil interpretation, byte swapping, swizzle mode, pipe/bank layout, and macro/micro tiling.
- Display pipeline consumers use the CRTC, FMT, LB/LBV, BLND/BLNDV, DIG, DCP, SCL/SCLV, HPD, and Azalia values to configure timing generation, interrupts, vblank/vline acknowledgements, update locks, dithering, scaling, cursor/plane state, display audio, HDMI/TMDS behavior, and debug/test paths.
- Performance-monitoring constants select counter accumulation modes, sampled performance monitor widths, counter states, off-mask behavior, interrupt modes, and GDS/DC event sources.

## Dependencies

- Direct in-tree includes of `vega10_enum.h` are visible in `amdkfd/kfd_device_queue_manager_v9.c`, `amdgpu/amdgpu_amdkfd_gfx_v9.c`, `amdgpu/gfx_v9_0.c`, `amdgpu/gfx_v9_4_3.c`, `amdgpu/gmc_v9_0.c`, `amdgpu/mmhub_v1_0.c`, `amdgpu/mmhub_v1_7.c`, `amdgpu/mmhub_v1_8.c`, `amdgpu/mmhub_v9_4.c`, `amdgpu/gfxhub_v1_0.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/athub_v1_0.c`, `amdgpu/nbio_v6_1.c`, and `amdgpu/nbio_v7_0.c`.
- Consumers usually pair this enum header with generated offset and shift/mask headers such as `gc/gc_9_4_3_sh_mask.h` or hub/display register headers. Those files supply register names, bit shifts, and masks; this file supplies legal semantic field values.
- Register helper infrastructure such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32`, `WREG32`, SOC15 helpers, and PTE encoding macros turns these enum constants into actual MMIO or page-table state.
- Neighbor ASIC enum headers (`navi10_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and older UVD/SMU enum headers) contain many same type and enumerator names. This header therefore depends on include ordering and guards to avoid duplicate declarations in translation units.
- The `GL__*` aliases depend on `BLEND_*` identifiers from later in this file or from adjacent generated enum content outside this chunk.

## Risks And Invariants

- Numeric values are ABI-like hardware contracts. Changing an enumerator value can silently program the wrong register field while still compiling.
- The type and enumerator names are part of the public compile-time surface. Many consumers rely on bare identifiers, so renaming or removing values is a source-level break.
- Duplicate enum names across ASIC headers are a collision risk. Including multiple ASIC enum headers in one translation unit can fail unless their guards or declarations are coordinated.
- Several enums intentionally have alias or sparse values. `MTYPE_WC` and `MTYPE_RW` both equal `0x1`; trigger/source selectors skip values; reserved values are sometimes named explicitly. Validation must not assume dense, unique, zero-based sequences.
- The visible range starts the full-file include guard but does not close it, so this slice is not a standalone compilable header.
- The line range ends immediately before a new enum body, so chunk-local parsers must not assume the following comment has a matching `typedef enum` within this chunk.
- Generated spelling quirks are observable API. Examples include long Azalia names, `CAPABLILITY`/`PROCESING` spellings, and `_RESERVED` names; correcting them manually would break existing references or generated-header consistency.
- The `GDS_PERFCOUNT_SELECT` enum has its own guard while most other enums do not. That asymmetry appears intentional and should not be normalized without checking all include combinations.

## Unresolved Cross-Chunk References

- The `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI` enum begins after line 7651, along with the remainder of `AZF0INPUTENDPOINT` and all later sections of `vega10_enum.h`.
- The closing `_vega10_ENUM_HEADER` guard is outside this chunk.
- The definitions of the `BLEND_*` names targeted by the non-driver `GL__*` aliases are outside the visible range or in another included generated block.
- Register offsets, shifts, masks, reset values, access rules, and side effects are outside this enum-only slice.
- The hardware database or generator that produced the enum values is not present, so reserved gaps, aliases, and spelling anomalies must be treated as generated input rather than inferred mistakes.


### chunk_9b0c280828ee_0002 lines 7652-15210

# Chunk Research: chunk_9b0c280828ee_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 7652-15210

## Scope

This chunk is a declaration-only segment of the Vega10 generated enum header. It contains `typedef enum` definitions and a small tail of `#define` constants for AMD display, audio, memory, color-buffer, texture-cache, shader-processor-input, and shader-queue hardware register fields. There are no functions, structs, global variables, or executable statements in this range.

The chunk begins in the middle of the Azalia F0 input-pin capability area with `AZALIA_F0_CODEC_INPUT_PIN_PARAMETER_CAPABILITIES_HDMI` and related one-bit capability enums. It then moves through complete section banners for `UNP`, `DP`, `COL_MAN`, empty `MCIF_WB`, `DP_AUX`, `DSI`, `DCIO_CHIP`, `AZCONTROLLER`, `AZENDPOINT`, `AZF0CONTROLLER`, `AZF0ROOT`, `AZINPUTENDPOINT`, `AZROOT`, `DCCG`, `DCI`, `DCIO`, `AOUT`, `DCO`, `DOUT_I2C`, `FBC`, `DPCSRX`, `DPCSTX`, `CB`, `TC`, `SPI`, and `SQ`. It ends at the `SQDEC_END` macro.

## APIs And Constants

The public surface is the set of enum type names, enum constants, and final macros exposed by including `vega10_enum.h`. These names are hardware ABI values rather than type-safe software abstractions; users are expected to write them into register fields defined elsewhere.

Section counts visible in this chunk:

- `UNP`: 28 enums for underlay graphics format, tiling, crossbar, update locks, stereo flips, CRC source/line selection, rotation, pixel drop, and buffer mode.
- `DP`: 66 enums for DisplayPort stream/link training, MSA color metadata, lane counts, overflow/status ack and mask bits, DPHY training/scrambler/CRC/test controls, secondary data packet controls, MST/MSE fields, and fast-training status.
- `COL_MAN`: 13 enums for color-management update locking, input/output CSC modes, prescale, gamma, denorm clamp, regamma, global passthrough, degamma, and gamut remap modes.
- `MCIF_WB`: section banner only; no enums in this line range.
- `DP_AUX`: 31 enums for AUX HPD selection, software transaction triggers, arbitration, interrupt/status ack, DPHY TX/RX timing windows, GTC sync controls, error acknowledgements, and reset/done state.
- `DSI`: 70 enums for command/video source and destination formats, flag clearing, bit swapping, clock gating, ULPS, lane enablement, controller/video/command modes, packet/header behavior, interrupt masks/status acks, and debug/CRC controls.
- `DCIO_CHIP`: 26 enums for HPD selection, sync selection, GPIO/double-buffer behavior, muxing, polarity, and DCIO chip-level control fields.
- `AZCONTROLLER`: 35 enums for generic Azalia controller register enable/status, stream descriptor status, FIFO and interrupt controls, traffic priority, stream reset/run, format sample-rate/channel fields, controller wake/status, and debug/status values.
- `AZENDPOINT`: 27 enums for Azalia converter and pin-widget stream type, channel count, sample base, bits per sample, converter/channel selection, digital converter controls, presence detect, and pin-capability bits.
- `AZF0CONTROLLER`: one soft-reset enum.
- `AZF0ROOT`: two codec/root connectivity and length enums.
- `AZINPUTENDPOINT`: 17 input converter, channel, digital control, pin widget, unsolicited-response, connection-select, and capability enums.
- `AZROOT`: one codec function reset enum.
- `DCCG`: 54 enums for display clock gating, DFS bypass/enable controls, DTO sources, DPREFCLK programming, clock/reset selectors, pipe/DPP/performance counter muxing, GPU timer, and link/ramp controls.
- `DCI`: three enums for pipe count and pipe/surface status.
- `DCIO`: 68 enums for generic source selection, stereo sync selection, generic control/status, GSL timing/unlock, GPU timer reads, clock gating, external vsync mux/masks, soft resets, lane/interrupt selections, impedance calibration, and async debug selections.
- `AOUT`: 11 enums for audio output enable, FIFO, CRC, I2S format/alignment/order/polarity, and SPDIF inversion.
- `DCO`: 47 enums for DP debug path enable/input/error/overflow controls, power/reset controls, mux selection, many display/audio block soft resets, stereo sync source selection, DCO debug block selection, HDMI RX status timer type, and FMT420 memory source.
- `DOUT_I2C`: 22 enums for I2C go/reset/send-reset/status-reset, DDC selection, transaction count, arbitration, ack, speed threshold, DDC drive mode, stop-on-NACK, data-index writes, EDID reset, and interrupt type.
- `FBC`: one `FBC_IDLE_MASK_MASK_BITS` enum defining mask bits for pipe, display clock, DCCG, and other framebuffer-compression idle sources.
- `DPCSRX` and `DPCSTX`: three enums each for DPCS RX/TX clock and symbol-clock/debug-clock selection.
- `CB`: 14 enums for color-buffer number format, component swap, mode, rounding, source/export format, blend operations and combiner functions, blend optimization, CMASK code/addressing, memory arbitration, and performance selectors. `CBPerfSel` is a large selector table ending at `CB_PERF_SEL_RBP_INSERT_MISSING_LAST_QUAD = 0x194`.
- `TC`: six enums for texture-cache operation masks, operation codes, CHUB credit values, nack causes, and EA client IDs.
- `SPI`: eight enums for sample control, fog mode, point-sprite override, SPI performance counter selection, shader export formats, and clock-gate modes. `SPI_PERFCNT_SEL` spans shader-stage window/busy/wave/resource counters through allocation, export, and clock-gate counters ending at `SPI_PERF_PC_ALLOC_ACCUM = 0xc4`.
- `SQ`: 39 enums plus 16 macros covering texture sampling fields, resource descriptor types, selector swizzles, wave/thread-trace token types, perf selectors, indirect command controls, EDC source, rounding, interrupt word encoding, export/RAT instructions, instruction-buffer states, shader memory modes, live-buffer counter selections, and SQ register partitions/debug ranges.

The final macros define:

- `SQ_WAVE_TYPE_PS0 = 0x0`.
- SQ indirect-register partition offsets and sizes for global regs, local regs, wave hardware regs, wave SGPRs, and wave VGPRs.
- SQ graphics decode range `SQ_GFXDEC_BEGIN = 0xa000`, `SQ_GFXDEC_END = 0xc000`, and `SQ_GFXDEC_STATE_ID_SHIFT = 0xa`.
- SQ decode range `SQDEC_BEGIN = 0x2300`, `SQDEC_END = 0x23ff`.

## Control Flow

There is no runtime control flow. The only ordering is textual: enum constants are assigned fixed integer values, usually matching register-field encodings. Control behavior is implied by consumers that write these constants to memory-mapped GPU registers or use them to decode register snapshots.

Several enum groups encode hardware state-machine or command behavior despite not executing anything here. Examples include DP link training completion and video stream disable ack/mask fields, DPHY fast-training controls, DP AUX transaction triggers and arbitration ownership, DSI lane/controller enablement and interrupt acks, Azalia stream run/reset and FIFO/descriptor error fields, DCCG/DCIO reset and clock-gate controls, SPI/SQ performance selectors, and `SQ_IND_CMD_CMD`/`SQ_IND_CMD_MODE` for shader queue indirect commands.

## State Model

This header does not own mutable state. It names literal states and bitfield encodings for external hardware state:

- Boolean enable/disable, ack/mask, reset/done, and present/not-present fields are generally encoded as `0x0` and `0x1`.
- Multiplexers and selectors encode lane, pipe, clock, stream, source, channel, debug, and perf-counter choices.
- Pixel/display formats encode component depth, YCbCr/RGB metadata, DSI source/destination formats, CB number format, blend/source formats, SPI shader export formats, and SQ resource/texture fields.
- Performance-counter enums encode selector indexes. Large tables such as `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL` are effectively register-programming ABI tables.
- SQ partition macros model fixed address windows in the shader queue indirect register space.

## Dependencies

The direct dependency is normal C enum/macro syntax; no local includes or type references are introduced in this chunk. Practical dependencies are cross-file and hardware-register based:

- Register address and bitfield macros in adjacent AMD GPU headers must pair with these enum constants for writes to be meaningful.
- Driver code in the AMD DRM display, audio, and GPU paths can use these symbols when programming Vega10 registers.
- Numeric encodings depend on Vega10 hardware specifications. They must not be renumbered, auto-generated differently, or collapsed as ordinary C enum implementation details.
- The top-level include guard and GL blend aliases are outside this chunk but affect how symbols such as `BLEND_ZERO` relate to earlier `GL__*` aliases.

## Risks

- Boundary truncation: the chunk starts after the beginning of the Azalia F0 input-pin capability family. Earlier sibling enums such as DP and EAPD capability are outside this range, so any per-file summary must merge this chunk with the previous one to avoid treating the Azalia capability family as starting at HDMI.
- Boundary continuation: the chunk ends immediately after `SQDEC_END`. Later SQ instruction/opcode macro tables and later hardware blocks continue after this line, so the SQ section is not complete at this chunk boundary.
- Generated-header fragility: many names are long, mechanically generated register-field identifiers. Manual edits risk spelling drift that would break consumers using exact symbol names.
- ABI value risk: enum values are hardware encodings. Reordering, deduplicating, or converting to implicit enum values would change register programming semantics.
- Dense selector-table risk: `CBPerfSel`, `SPI_PERFCNT_SEL`, and `SQ_PERF_SEL` contain hundreds of adjacent numeric selectors. Off-by-one errors, omitted reserved values, or mistaken hex constants would be difficult to detect by compilation alone.
- Duplicate semantic labels: many blocks reuse generic states such as enable/disable, true/false, ack/mask, reset/done, or source select with block-specific prefixes. Consumers must use the block-specific enum constants for the intended register field rather than assuming semantically similar constants are interchangeable.
- Reserved/undefined values: entries such as `UNDEF`, reserved SQ live-buffer selections, dummy SQ perf selectors, and named reserved modes document hardware-reserved encodings. Treating these as valid operating modes may produce undefined hardware behavior.

## Unresolved Cross-Chunk References

- The preceding chunk defines the opening of the Azalia F0 input-pin capability family and likely more Azalia endpoint fields that should be summarized together with lines 7652-7729.
- The following chunk continues SQ value definitions beyond `SQDEC_END`, likely including opcode/register/source constants that relate to `SQ_WAVE_TYPE`, `SQIND_PARTITIONS`, `SQ_GFXDEC`, and `SQDEC`.
- Register address/field headers are not in this chunk; mapping each enum to its exact register bitfield requires the corresponding Vega10 register definition headers.
- No local consumers are visible in this chunk. Usage paths in DRM display/audio/perf-counter programming must be researched outside this oversized header.


### chunk_4c98275fbea6_0003 lines 15211-21530

# Chunk Research: chunk_4c98275fbea6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`  
Line range: 15211-21530

## Scope

This chunk is a generated-style C header fragment for Vega10 GPU register, packet, shader ISA, and performance-counter values. It contains no executable functions, callbacks, structs, or data storage definitions. Its API surface is the set of exported preprocessor constants and `typedef enum` types that downstream AMDGPU code can include when programming registers, decoding command packets, constructing shader instruction fields, or selecting hardware performance counters.

The chunk starts after earlier SQ address-window constants and begins with SQ decoder range macros. It ends in the middle of `RMIPerfSel`; the enum is opened inside this chunk and closed later, beyond the requested range.

## API Surface

The visible API consists of numeric ABI constants:

- SQ macro constants for decoder address ranges, dispatcher limits, program SGPR/VGPR limits, exception bit encodings, hardware-inserted instruction IDs, wait-count field partitions, EDC FUE selectors, instruction encoding masks/fields, opcode values, special source encodings, hardware register IDs, DPP/SDWA controls, message IDs, and scalar/vector/data-share/memory/image opcodes.
- `CSDATA_TYPE` plus width macros for command/status data fields.
- VGT draw, primitive, tessellation, geometry-shader, cache-invalid, distribution, shader-stage, event, and performance-counter enums, including `VGT_EVENT_TYPE`, `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`, and WD draw metadata enums.
- GB and TP/TCP/TCC/TCA enums for tiling table sizes, texture address modes, texture/cache performance selections, cache policy controls, watch modes, data-select/memory injection selectors, and cache-client performance selections.
- GRBM and per-shader-engine GRBM performance selector enums for global and SE-local busy or clean state reporting.
- CP enums for ring, pipe, ME identifiers, stream and CP perfmon state, perfmon enable policy, CPG/CPF/CPC performance selections, tag RAM selection, semaphore/IQ response macros, VMID width, and config/uconfig/context register-space bounds.
- SX and DB enums for blending optimization, render-target downconversion, shader export performance selections, depth/stencil/z behavior, DB performance selections, ring counter selection, memory arbitration watermarks, DFSM flush events, and pixel-pipe counters.
- TA/TEX/VTX/TVX enums for sampler border color, chroma key, clamp and filter modes, texture dimensions, format component interpretation, anisotropy, request size, vertex fetch behavior, texture/vertex data formats, swizzles, endian mode, texture instruction classes, resource validity, and numeric formats.
- PA/SU/SC enums for primitive assembly and raster performance counters, raster configuration maps/selectors, binning controls, and coverage-to-shader selection.
- `RMIPerfSel` starts at line 21419 and visible entries cover RMI busy/clock/window events, ATC invalidation per VMID, UTCL1 miss/stall/fifo events, RB/RMI write and read request/return traffic, RMI/TC request traffic, XNACK/PRT/skid/reorder FIFO events, probe path handshake events, and early write ACK events through line 21530.

The chunk also intentionally repeats generic macro names such as `SQ_F`, `SQ_LT`, `SQ_EQ`, `SQ_LE`, `SQ_GT`, and `SQ_GE` under both integer and floating comparison value sections with identical numeric values. These are preprocessor definitions, not enum-scoped names.

## Control Flow

There is no runtime control flow in this range. The only ordering semantics are compile-time declaration order and numeric ordering of enum members and macros. Several value groups encode hardware state transitions or command operations, for example perfmon states `DISABLE_AND_RESET`, `START_COUNTING`, and `STOP_COUNTING`, VGT/DB flush event codes, and shader opcodes for branches, waits, memory operations, atomics, messages, and image sampling. Actual sequencing is implemented by code that writes registers or emits packets elsewhere; this header only names the numeric fields.

## State And Data Model

The state represented here is hardware-visible state rather than in-memory software state:

- Register-space bounds split config, persistent, context, and uconfig address ranges.
- Opcode, instruction-encoding, and source/destination macros define stable bit patterns consumed by shader assemblers, disassemblers, or command builders.
- Performance-counter enums map selector fields to hardware event sources across VGT, IA, WD, TA, TD, TCP, TCC, TCA, GRBM, CP, SX, DB, SU, SC, and RMI blocks.
- Cache, memory, texture, raster, depth/stencil, and binning enums represent register field values written into GPU block configuration registers.

No mutable variables, initialization routines, or ownership rules are present. The stability requirement is ABI-level: numeric values must match Vega10 hardware documentation and the register headers used by the rest of the AMDGPU driver.

## Dependencies

This chunk has no local `#include` dependency and introduces no dependency on functions or types outside the header beyond ordinary C enum/preprocessor syntax and the surrounding include guard from earlier/later chunks. Its meaningful dependencies are external and implicit:

- Hardware register definitions and bitfield macros elsewhere in the AMDGPU source tree consume these constants as field values.
- Packet emission, shader debug, perf counter, and register programming code must use the exact numeric values defined here.
- The enclosing `vega10_enum.h` include guard and earlier enum sections are outside this chunk; downstream consumers see this chunk only as part of the full header.

## Risks

- Numeric drift is the main risk. Any changed value can silently program the wrong hardware selector, opcode, register-space range, or packet field.
- Preprocessor macros are globally scoped. Repeated generic names like `SQ_F` and `SQ_LT` can collide with other included headers or make section-local intent unclear, even when the values happen to match.
- Some enum names are broad, for example `ForceControl`, `ZOrder`, `StencilOp`, and `PerfCounter_Vals`; these names can conflict with other unprefixed C identifiers in large include graphs.
- This file appears generated or imported from hardware XML/spec data. Manual edits are high risk because many sections have dense sequential values and reserved holes.
- The chunk ends mid-`RMIPerfSel`, so any parser, merger, or generated report treating this range as a standalone valid C fragment will see an unterminated enum.
- Spelling anomalies are preserved as ABI names, such as `DB_PEFF_SEL_prezl_tile_mem_stall`; correcting them would break consumers that reference the current symbol.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the full header, include guard, earlier enum definitions, and SQ address-window constants immediately before this range. This chunk depends on that context for a syntactically complete header.
- `RMIPerfSel` continues after line 21530 and closes at line 21652 in the next chunk; entries from `RMI_PERF_SEL_RMI_RB_32BRDRET_VALID_CID7` onward are only partially visible here.
- The next chunk also begins the `IH_PERF_SEL` section after the RMI enum closes. Any whole-file report should connect this chunk's RMI section with the later IH/SEM/SDMA sections.
- Uses of these constants are not visible in this chunk. The consumers likely live in Vega10 register programming, performance-monitoring, shader debug, packet emission, or generated register-header companion files elsewhere in `drivers/gpu/drm/amd`.


### chunk_2fcca1816196_0004 lines 21531-22532

# Chunk Research: chunk_2fcca1816196_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/vega10_enum.h`
Line range: 21531-22532

## Scope

This chunk is the final section of the generated Vega10 enum header. It starts inside the tail of the `RMIPerfSel` enum and then contains complete definitions for `IH_PERF_SEL`, `SEM_PERF_SEL`, `SDMA_PERF_SEL`, `ROM_SIGNATURE`, and three XDMA enum groups before closing the `_vega10_ENUM_HEADER` include guard.

The content is data-only C header surface: enum tags, enum typedef names, enumerator constants, one `#define`, section comments, and the final `#endif`. There are no functions, structs, inline helpers, register accessors, or executable statements in this range.

## APIs And Data Defined

- `RMIPerfSel` tail, lines 21531-21652: completes the RMI performance selector enum with values `0x6f` through `0xe7`. Visible selectors cover remaining RMI/RB 32-byte read-return valid/NACK signals, RMI-to-TC write/read requests by client ID, TC-to-RMI return-valid signals, UTCL1/UTC request and busy signals, probe/fault/XNACK/PRT/latency FIFO signals, TCIW/skid/reorder FIFO activity, ready/return handshake combinations across XBAR/probegenerator/demux/formatter/consumer paths, and early write-ack selectors by client ID/NACK.
- `IH_PERF_SEL`, lines 21662-22175: defines interrupt handler performance selector encodings from `0x00000000` to `0x000001ff`. It includes base cycle/idle/input/buffer counters, ring buffer 0-2 full/overflow/write-pointer/read-pointer/wrap events, MC write events, BIF line 0 edge events, per-VF variants for RB0/RB1/RB2 status, per-client interrupt selectors for clients 0-31, and many explicit `ReservedNNN` placeholders.
- `SEM_PERF_SEL`, lines 22185-22360: defines semaphore performance selectors from `0x00000000` to `0x000000ad`. It covers request-signal and request-wait sources for SDMA, UVD, VCE, ACP, ISP, VP8, CPG, CPC immediate queues, CPC offline engines E0-E31, CPC poll-wait counters for CPC1/CPC2 offline engines, memory-controller request/return events, and ATC request/return/XNACK/invalidation events.
- `SDMA_PERF_SEL`, lines 22370-22461: defines SDMA performance selectors. The low range covers idle, ring/indirect-buffer command status, SRBM register sends, MC read/write status, semaphore and interrupt request/response events, packet count, copy-engine events, queue/context/doorbell events, L1/ATCL2 invalidation and XNACK/ACK events, and DMA L1/MC send events. It intentionally skips some numeric slots and ends with tag-delay counters at `0xfe` and `0xff`.
- `ROM_SIGNATURE`, line 22471: defines the SMUIO ROM signature constant as `0x0000aa55`.
- `ENUM_XDMA_LOCAL_SW_MODE`, lines 22481-22485: defines three local surface swizzle/tile modes: 256B display swizzle, 64KB display swizzle, and 64KB display swizzle with an extra `_X` variant.
- `ENUM_XDMA_SLV_ALPHA_POSITION`, lines 22495-22500: defines slave-side alpha byte lane positions `7_0`, `15_8`, `23_16`, and `31_24`.
- `ENUM_XDMA_MSTR_ALPHA_POSITION`, lines 22510-22515: defines the same alpha byte lane positions for the XDMA master side.
- `ENUM_XDMA_MSTR_VSYNC_GSL_CHECK_SEL`, lines 22521-22528: defines master-side VSYNC/GSL pipe selectors for pipes 0-5.

## Control Flow

There is no runtime control flow in this chunk. The only ordering that matters is C declaration order and numeric enum value assignment, and every visible enumerator has an explicit integer value.

Consumers use these names as compile-time constants when programming hardware perf-counter selectors, interpreting generated register fields, or selecting XDMA/SMUIO encodings. Any behavioral effect is indirect: a driver writes one of these numeric values into a register field defined elsewhere, and the hardware interprets the selector.

## State And Data Effects

- This chunk introduces no mutable state and performs no memory or MMIO access by itself.
- The constants can affect hardware state when used by callers to program performance-monitor selector registers, SDMA/SEM/IH perf counters, RMI/UTCL1/ATC-related counters, ROM signature checks, or XDMA format/control fields.
- The `IH_PERF_SEL` reserved enumerators preserve numeric spacing up to `0x1ff`. Their names are part of the C enum namespace even though they represent unavailable hardware selector slots.
- The enum tags, typedef names, and enumerator names all live in normal C header scope. Including this header exposes a large global symbol set rather than a namespaced object.
- The final `#endif` at line 22531 closes the file-level include guard, so this chunk also terminates the public header boundary.

## Dependencies

- Direct include users of `vega10_enum.h` in this tree include GFX9/Vega AMDGPU and KFD code such as `amdkfd/kfd_device_queue_manager_v9.c`, `amdgpu/gfx_v9_0.c`, `amdgpu/gfx_v9_4_3.c`, `amdgpu/gmc_v9_0.c`, `amdgpu/nbio_v6_1.c`, `amdgpu/nbio_v7_0.c`, `amdgpu/mmhub_v1_0.c`, `amdgpu/mmhub_v1_7.c`, `amdgpu/mmhub_v1_8.c`, `amdgpu/mmhub_v9_4.c`, `amdgpu/gfxhub_v1_0.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/athub_v1_0.c`, and `amdgpu/amdgpu_amdkfd_gfx_v9.c`.
- The actual register fields that accept these selector values are not defined in this chunk. They are expected to come from matching Vega10 register offset and shift/mask headers plus the AMDGPU MMIO helper code that writes selected values into hardware registers.
- Similar enum names and some identical enumerator names appear in other ASIC-generation headers such as `navi10_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and `include/asic_reg/oss/*_enum.h`. Those are cross-generation analogs, not interchangeable dependencies.
- The chunk depends on preceding lines for the opening include guard and the beginning of `RMIPerfSel`; this range is not a standalone compilable header fragment.

## Risks And Invariants

- Numeric encodings are the primary invariant. Changing one value silently changes the hardware event or mode selected by consumers.
- The visible line range starts mid-`RMIPerfSel`; any per-enum analysis must merge with earlier chunks to reconstruct the complete selector table and confirm there are no accidental duplicates or gaps beyond those intentionally generated.
- `ReservedNNN` entries in `IH_PERF_SEL` are intentional placeholders. Removing or renumbering them would change subsequent symbolic values and may also break code that expects complete reserved slots.
- Common enum names such as `IH_PERF_SEL`, `SEM_PERF_SEL`, and `SDMA_PERF_SEL` are reused across multiple ASIC headers. Including multiple generation enum headers in one C translation unit can create tag, typedef, or enumerator collisions unless guarded by build structure.
- Some visible sequences have intentional numeric gaps, especially `SDMA_PERF_SEL` between `0x15` and `0x18`, `0x23` and `0x25`, `0x2b` and `0x2e`, `0x32` and `0x33`, and the jump from `0x5e` to `0xfe`. Gap-filling by hand would be unsafe without the ASIC source database.
- `ROM_SIGNATURE` is a plain macro with a generic name. It may conflict if multiple ASIC enum headers defining the same macro are included together.
- The final include-guard close is part of the chunk. Any generated merge or split must preserve exactly one matching `#endif` for `_vega10_ENUM_HEADER`.

## Unresolved Cross-Chunk References

- Lines before 21531 contain the `RMIPerfSel` typedef opening and earlier RMI selector values, including the first entries in the `RMI_RB_32BRDRET_VALID_*` family that this chunk continues.
- Earlier chunks also contain the header prologue, include guard definition, and all preceding Vega10 enum blocks needed to understand global name-collision risk across the full file.
- The register fields that consume `RMIPerfSel`, `IH_PERF_SEL`, `SEM_PERF_SEL`, `SDMA_PERF_SEL`, `ROM_SIGNATURE`, and XDMA constants are outside this chunk in other generated Vega10 register headers and driver implementation files.
- The generator or authoritative ASIC register database is not visible here, so the reason for reserved slots, numeric gaps, and cross-generation differences cannot be proven from this chunk alone.

