# Research: sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3e513afbd5a7_0001: lines 1-8612
- chunk_fa90dc3f3113_0002: lines 8613-15195
- chunk_eda4c6b7cc47_0003: lines 15196-21033
- chunk_c7074c4ca480_0004: lines 21034-22477

## Synthesized Findings

### chunk_3e513afbd5a7_0001 lines 1-8612

# Chunk Research: chunk_3e513afbd5a7_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 1-8612

## Scope

This chunk is the opening slice of the generated AMD SoC21 enum header. It contains the AMD MIT-style license, opens the `_soc21_ENUM_HEADER` include guard, defines non-driver-build `GL__*` compatibility aliases for blend constants, and then declares hardware enum values from the top-level `Chip Enums` section through `HPO_TOP_TEST_CLK_SEL`.

The range is data-only C header content. It contains no functions, structs, inline helpers, executable statements, or register accesses. The visible API is a large collection of `typedef enum ... { ... } NAME;` declarations whose enumerators encode hardware register-field values for GFX/cache/perf, SDMA, display pipe, hub, color, timing, audio, link, AUX, I2C, DIO, DME, VPG, AFMT, and HPO_TOP blocks.

The chunk contains 789 complete `typedef enum` declarations. It ends after the complete `HPO_TOP_TEST_CLK_SEL` enum and immediately before the body of the next `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET` enum, so it is not a complete standalone header slice.

## APIs And Data Defined

- Include guard API: `_soc21_ENUM_HEADER` is opened here and closed much later in the file.
- Conditional compatibility aliases: when `_DRIVER_BUILD` and `GL_ZERO` are not defined, `GL__ZERO`, `GL__ONE`, `GL__SRC_COLOR`, and related `GL__*` names alias blend enum values such as `BLEND_ZERO` and `BLEND_ONE`. The target `BLEND_*` enum values are outside this chunk.
- Public enum typedefs: every visible enum is exported as both an enum tag and typedef name, for example `DSM_DATA_SEL`, `SDMA_PERF_SEL`, `SURFACE_PIXEL_FORMAT`, `CURSOR_MODE`, `DP_PIXEL_ENCODING`, `TMDS_COLOR_FORMAT`, `DIO_DBG_BLOCK_SEL`, and `HPO_TOP_TEST_CLK_SEL`.
- GFX/cache/perf/VM-related values appear first: DSM error injection controls, SIMD count, GATCL/UTCL request and fault types, GL0/GL1/GL2/TCC cache policies, `MTYPE`, `TCC_MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `RMI_CID`, read/write policies, and SDMA performance selector enums.
- Display color and scaler values include CNVC, DSCL, CM, MPCC OGAM/MCM, DPG, FMT, OPP, and color-space/gamma/LUT controls. `SURFACE_PIXEL_FORMAT` is the largest early display data enum, mapping hardware numeric values to ARGB/RGBA/YUV planar, packed, float, mono, and fixed formats.
- HUBP/HUBPREQ/HUBPRET/CURSOR values define surface layout, PTE/meta chunk sizing, DCC flags, MALL use, virtual memory page/group sizing, flip behavior, request FIFO sizing, crossbar routing, memory power controls, cursor mode/pitch/request/stereo/system/TMZ controls, and metadata update states.
- Timing and composition values include MPC configuration, MPCC blending/stereo/overlap controls, OPP pipe CRC/test/debug controls, DSCRM enablement, and a large OTG group covering master update locks, stereo, trigger sources, CRC, vertical interrupts, dynamic refresh, sync polarity, vtotal control, and update locks.
- Firmware/control and clocking values include DMCUB timer/window/access enums, RBBMIF invalid register access type, IHC interrupt destination/status enums, DMU/SMU interrupt and clock-on controls, and DCCG DTO/clock/reset/test-clock/source-selection enums.
- Link/output values include HPD interrupt controls, DP DPHY/test/link-training/FEC/DSC/secondary packet/pixel encoding enums, DIG/HDMI/TMDS packet and encoding controls, DP AUX arbitration/PHY/error/reset/timing enums, DOUT I2C arbitration/control/DDC/transaction enums, DIO miscellaneous debug/power/reset/protection controls, DME/VPG memory power controls, AFMT audio packet/CRC/source/infoframe controls, and HPO_TOP clock gating/test-clock controls.

## Control Flow

There is no runtime control flow in this chunk. The enums are compile-time symbolic constants that are later consumed by register programming, table construction, and bitfield update code.

The typical consuming flow is:

1. A SoC21/GFX11/DCN source file includes `soc21_enum.h` directly or indirectly alongside generated offset and shift/mask headers.
2. Code uses enum constants as numeric register-field payloads or as symbolic names in generated field tables.
3. Register helpers such as `REG_SET_FIELD`, `REG_UPDATE`, `HUBP_SF`, `SE_SF`, `TF_SF`, and related token-pasting macros combine field names with matching `*_SHIFT`/`*_MASK` definitions from other headers.
4. The resulting values are written to hardware registers by the relevant display, graphics, KFD, or firmware-control code.

Visible direct inclusion in this repository is `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, which includes `soc21_enum.h` for GFX11 queue manager setup. That file uses `SH_MEM_ALIGNMENT_MODE_UNALIGNED`, but that specific enum is outside this line range, so this chunk is only the first part of the include's needed API.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers treat the enumerator values as hardware ABI constants. Changing a value changes the bit pattern programmed into a register field.
- Display state affected by downstream consumers includes surface format selection, cursor setup, scaler mode, color conversion, LUT selection, gamma/remap behavior, DCC and surface flip behavior, OTG timing/trigger/CRC/interrupt state, DP/HDMI/TMDS stream encoding, AUX transactions, I2C/DDC transactions, AFMT audio packets, and memory power states.
- GFX/KFD/perf state affected by downstream consumers includes cache policy, memory type, UTCL/GATCL request behavior, SDMA performance event selection, and hardware performance-monitor modes.
- Many enums encode enable/disable or status polarity where `0` is not always "disabled" semantically. Examples include some reset, ready, mask, and request-state enums. Callers must use the named constant or a checked hardware table rather than assuming boolean polarity.
- Several enums intentionally have sparse values or reserved holes, including SDMA performance selectors, DIO debug block selection, DP pattern controls, and surface pixel formats. Dense-range iteration over these enum domains would be unsafe unless it explicitly accounts for reserved encodings.

## Dependencies

- Matching register field widths, masks, and shifts live in generated `*_sh_mask.h` headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`, especially GC/GFX and DCN SoC21-era headers. This chunk provides field values, not field positions.
- Register offsets live in generated `*_offset.h` headers under the same `asic_reg` tree. Enum constants here are meaningful only when paired with the correct register and field definitions.
- Direct user visible in this checkout: `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c` includes this header with `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`.
- Display code uses matching field names heavily even when this exact header is not directly included in a source file. Examples include `SURFACE_PIXEL_FORMAT` in HUBP programming, `CURSOR_MODE` in HUBP/DPP cursor setup, and `DP_PIXEL_ENCODING`/`TMDS_COLOR_FORMAT` in stream encoder programming.
- Neighbor enum headers such as `navi10_enum.h`, `vega10_enum.h`, and `soc24_enum.h` define related ASIC-generation contracts. Some names and values match across generations, but this file is SoC21-specific and should not be generalized without comparing generated sources.
- The conditional `GL__*` aliases depend on `BLEND_*` enumerators that are later in `soc21_enum.h`, outside this chunk.

## Risks And Invariants

- Numeric fidelity is the primary invariant. These values are hardware contracts; changing a single literal can compile cleanly while programming the wrong register field value.
- Typedef and enumerator names are API surface. Token-pasting register helpers, generated field tables, and C code rely on exact spelling such as `SURFACE_PIXEL_FORMAT`, `DP_PIXEL_ENCODING`, `TMDS_COLOR_FORMAT`, and `CACHE_POLICY`-style field names.
- The header is generated-style and global. Many enumerator names are short or generic, such as `ENABLE`, `SOFT_RESET`, `INT_MASK`, `NOT_SENT`, and `FORCE_SENT`; adding unrelated enums or including conflicting headers can create namespace collisions.
- Several enums use shared or generic enumerator names across hardware concepts. Consumers should avoid assuming a value's meaning from the numeric literal alone; the same literal can represent different hardware semantics in different fields.
- Reserved entries and gaps must be preserved. They often document invalid hardware encodings and keep later values aligned with the register spec.
- Boolean-looking enums are not uniformly active-high or active-low. For example some fields name `*_MASKED` at `0` and `*_UNMASK` at `1`, while others encode enable/disable or reset state differently.
- The chunk starts the include guard but does not close it. Parsing only this line range as a standalone C header will fail unless the parser tolerates incomplete preprocessing structure.
- The `GL__*` aliases refer forward to blend constants not visible in this chunk. A local-only symbol resolver will incorrectly mark them unresolved unless it merges later chunks.
- The line range ends on a section boundary but before the next enum definition. A chunk-local enum counter sees only complete declarations through `HPO_TOP_TEST_CLK_SEL`.

## Unresolved Cross-Chunk References

- Lines after 8612 contain the `DP_STREAM_MAPPER` enum body begun by the comment at the end of this chunk, additional display and graphics enum groups, the `BLEND_*` constants referenced by the early `GL__*` aliases, `SH_MEM_ALIGNMENT_MODE` used by the direct KFD include consumer, and the final `#endif`.
- The exact register fields associated with these enum values require matching `soc21`/`gc_11_0_0`/DCN shift-mask headers outside this chunk.
- The runtime paths that decide which values to program are outside this file, primarily in KFD queue manager code, amdgpu GFX/GMC interrupt and memory setup, and AMD display HUBP/DPP/DIO/OTG/DCCG/DMUB resource and hardware-sequencer code.
- The generator or hardware database that produced `soc21_enum.h` is not present in this chunk, so reserved holes, spelling anomalies, and ASIC-generation deltas cannot be independently verified here.
- Other chunks of the same file are needed to determine whether every conditional alias, generic field name, and later SoC21 enum remains namespace-compatible with this opening slice.


### chunk_fa90dc3f3113_0002 lines 8613-15195

# Chunk Research: chunk_fa90dc3f3113_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 8613-15195

## Scope

This chunk is a middle slice of the generated-style SOC21 enum header. It contains C `typedef enum` declarations only: no functions, structs, executable statements, register offsets, bit masks, or include-guard boundaries are visible in this range.

The range defines 483 enum typedef blocks. It starts with the final enum from the preceding `DP_STREAM_MAPPER` section, then covers complete enum sections for HDMI/DP display encoders, APG/DCIO/PWRSEQ, Azalia audio, DSC/DWB/RDPCS, GDS/CB/SC/TC/GL2/RLC, and the beginning of SPI. The range ends in the middle of `SPI_PERFCNT_SEL`, so that enum is not complete in this chunk.

## APIs And Data Defined

The exported API is a set of globally visible C enum type names and enumerator constants. These names are part of the compile-time contract used by SOC21 driver code and generated register programming code to avoid raw numeric literals when programming hardware fields.

The visible enum sections are:

- Pre-section carry-over: `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET`, mapping a DP stream to link 0, link 1, or reserved.
- `HDMI_STREAM_ENC`: 10 enums for HDMI stream encoder double-buffer disable, DSC mode, enable/reset/read-clock controls, ODM combine mode, overflow/underflow status, programmable overwrite level selection, pixel encoding, and stream-active state.
- `HDMI_TB_ENC`: 32 enums for HDMI transport block packet generation and state, including borrow-buffer memory power state, borrow mode, ACP/ACR/audio-info/general-control/generic/ISRC/metadata packet send/continuous controls, CRC tap/type, deep color depth, DSC mode, enable/reset/sync phase, pixel encoding, and input FIFO error type.
- `DP_STREAM_ENC`: 5 enums for DP stream encoder overflow/underflow, overwrite level selection, read-clock source, reset control, and stream-active status.
- `DP_SYM32_ENC`: 19 enums for HPO DP symbol encoder state, including audio mute, one-shot versus continuous mode, CRC validity, component depth, enable/reset, GSP deadline/trigger/payload settings, memory power force/default state, overflow/pending states, pixel encoding/type, SDP priority, SOF reference, and video-stream defer behavior.
- `DP_DPHY_SYM32`: 18 enums for DP physical-symbol layer CRC start/end/tap choices, CRC symbol-count selection, enable/reset/status, encryption type, mode, lane count, rate-update pending, SAT update status, stream override, and training-pattern selection.
- `APG`: 14 enums for audio packet generator CRC channel selection, continuous CRC control, ACP type, DTO base/divider/multiplier, debug muxing, DP ASP channel override, memory power state/force/disable, packet source selection, and ramp sign.
- `DCIO`: 32 enums for display I/O routing and debug controls: PWM frame-start display selection, clock test selection/gating, async debug selects, DCRXPHY/DSYNC resets, generic clock sources, GPU timer read/start controls, genlock/swaplock masks, external vsync muxing, DPCS interrupt state, HPO encoder source selection, UNIPHY channel crossbar/impedance/link controls, and HPD mask enabling.
- `DCIO_CHIP`: 21 enums for AUX/I2C/GPIO/pad-level chip controls, including AUX voltage/current/slew/hysteresis/receiver/spike/VOD settings, GPIO masks, HPD selection, I2C compensation/slew/receiver/VPH, inversion/mask/pad mode/power-down, and 27 MHz reference source selection.
- `PWRSEQ`: 17 enums for panel power sequencing and backlight PWM controls, including PWM override enables, debug input clock selection, PWM enable/fractional enable, group lock/readback/update controls, GPIO mask enabling, panel BLON/DIGON target/polarity, sync polarity, target state, and VARY_BL override.
- `AZCONTROLLER`: 35 enums for HDA/Azalia controller state, including CORB/RIRB sizes and pointer resets, global capabilities/status/control bits, immediate command status, RIRB interrupt controls, stream synchronization bits for streams 0 through 15, DMA position buffer enable, and generic enable/status reserved states.
- `AZENDPOINT`: 28 enums for F2 codec output converter/pin controls, including converter format bits per sample, channel count, sample divisor/multiple/base rate, stream type, digital converter keepalive/digital enable/V bit, DP/HBR/HDMI capabilities, multichannel mute and mode fields, unsolicited response enabling, and output widget enable.
- `AZF0CONTROLLER`: 6 enums for audio controller soft reset and memory power disable/force/select controls.
- `AZF0ROOT`: 2 enums for root audio input/port connectivity.
- `AZINPUTENDPOINT`: 17 enums for F2 input converter format/digital controls and input pin multichannel mute, unsolicited response, and widget input enable fields.
- `AZROOT`: 1 enum for F2 codec function reset.
- `AZF0STREAM`: 1 enum for Azalia latency counter control.
- `AZSTREAM`: 14 enums for output stream descriptor status/control fields, including completion/error/FIFO interrupt status and enables, stream reset/run, traffic priority, and stream format bits per sample, channel count, sample divisor/multiple/base rate.
- `AZF0ENDPOINT`: 34 enums for F0 converter and pin widget capability reporting, including amplifier override/presence, channel capability, connection list, digital/format override, LR swap, power control, processing widget, stripe, widget type, unsolicited response, multichannel mode, HBR capability, and pin capability flags.
- `AZF0INPUTENDPOINT`: 35 enums mirroring F0 input converter and input pin widget/pin capability reporting, including input-pin DP/HDMI flags.
- `DSCC`, `DSCCIF`, and `DSC_TOP`: 15 enums total for display stream compression component depth, DSC version, enable/reset, line-buffer depth, memory power controls/state, compressed-interface input pixel format, top-level clock gating, enable, and test clock muxing.
- `DWB_TOP` and `DWBCP`: 21 enums for display writeback CRC source/continuous mode, overflow interrupt/status, debug/test clock selection, memory power state/force, frame-capture eye/rate/stereo polarity, gamut remap coefficient/mode, OGAM LUT segmentation, host/read/debug color selection, OGAM mode, PWL disable, and OGAM source select.
- `RDPCSPIPE`: 49 enums for redriver/retimer DP/HDMI PCS pipe controls, including lane/APB/pipe/SRAM clocks, FIFO and SRAM resets/enables, debug and interrupt masks, DP-alt toggle state, encoder and pack modes, PHY CR mux/para/ref range, SRAM init/load status, MPLLB dividers, DP TX termination/detect/rate/width/pstate, PHY interface width/rate/reference alt clock, test clock selection, lane pack/order controls, and RDPCS memory power controls.
- `GDS`: 1 large `GDS_PERFCOUNT_SELECT` enum for global data share performance counter event selection.
- `CB`: 11 enums for color buffer/blend behavior: blend operations and optimization, CB mode, clear/op filter selections, a large `CBPerfSel` event selector, RAM list selection, CMASK codes, combine functions, memory arbiter mode, and source format.
- `SC`: 27 enums for scan converter/binning/raster mapping and performance state: bin events/map/size/mode, coverage-to-shader selection, packer/RB/SC/SE map and coordinate selectors, a large `SC_PERFCNT_SEL` event selector, uncertainty region mode/multiplier, VRS combiner mode, and VRS rate encoding.
- `TC`: 4 enums for texture/cache client IDs, NACK fault reasons, a large `TC_OP` memory operation selector, and masks that classify operation encodings.
- `GL2`: 4 enums for GL2 client IDs, NACK fault reasons, a large `GL2_OP` memory operation selector, and masks that classify operation encodings.
- `RLC`: 4 enums for RLC doorbell mode, perf counter select, perfmon state, and RSPM command values.
- `SPI`: 5 visible enum starts for clock-gate base/mode, fog mode, late-bin waves select, and the beginning of `SPI_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow in this chunk. Each declaration is static compile-time data describing the numeric values accepted by hardware register fields or reported from those fields.

Typical consuming control flow is external:

1. SOC21 display, graphics, audio, or KFD code includes generated offset/mask headers plus `soc21_enum.h`.
2. Driver code selects an enumerator such as a pixel format, reset state, packet send mode, memory power state, performance counter event, or hardware operation code.
3. The selected value is shifted or packed through register helper macros and written to MMIO, or a readback value is decoded against these enum constants.

The only direct include found in the limited tree search is `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, which includes `soc21_enum.h` beside `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`. Many display-side symbols in this chunk also match semantic constants used by DCN HPO encoder code and generated DCN mask headers, but those files often get equivalent definitions through their own generation path rather than directly including this SOC21 enum header.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes. The enum values describe mutable hardware state in consumers:

- Display stream state: HDMI/DP encoder enable/reset/status fields, DSC mode, ODM combine mode, pixel encoding, component depth, stream activation, FIFO errors, CRC selection/status, packet transmit controls, audio mute, and video defer behavior.
- Display I/O and panel state: DCIO clock/debug/mux controls, UNIPHY channel and HPD controls, AUX/I2C/GPIO pad configuration, panel power sequencing, and backlight PWM behavior.
- Audio state: Azalia CORB/RIRB/controller reset, stream descriptor run/reset/status fields, converter stream format, input/output pin capabilities, unsolicited response controls, HBR/HDMI/DP capability flags, and widget enable/mute states.
- Compression and writeback state: DSC enable/version/depth/line-buffer and memory power controls, DWB capture rate/eye/stereo settings, CRC sources, writeback overflow state, gamut remap, and OGAM LUT controls.
- Graphics/performance state: RDPCS PHY/pipe control values, GDS/CB/SC/SPI performance event IDs, blend and CMASK encodings, raster/binning/VRS encodings, TC/GL2 client and operation IDs, and RLC perf/RSPM/doorbell state.

Because the declarations are global C symbols, the local failure mode is usually compile-time name collision or missing-name failure. Runtime failure appears in consumers as hardware misprogramming if an enum value is changed, removed, or applied to the wrong generation/register field.

## Dependencies

- The full file include guard and license are before this chunk; this range depends on the earlier `#if !defined (_soc21_ENUM_HEADER)` / `#define _soc21_ENUM_HEADER` context and the closing `#endif` near the end of the file.
- These enum names are intended to pair with SOC21 generated register offset and mask headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`, especially DCN/display, GC, and audio register headers that define the corresponding register fields.
- Register programming depends on AMDGPU/DC register helper macros outside this chunk, such as field packing/update helpers that combine enum values with `__SHIFT` and `_MASK` definitions.
- KFD SOC21 queue-management code includes this header together with GC 11 offset/mask headers. The visible KFD use in this search is from earlier enum values outside this chunk (`SH_MEM_ALIGNMENT_MODE_UNALIGNED`), showing the header is a broad SOC21 enum namespace rather than a chunk-local dependency.
- Display HPO code references names equivalent to several `DP_SYM32_ENC_*` enumerators visible here, and DCN 3.x generated mask headers provide the field names those values are packed into. Those are semantic cross-references; direct inclusion paths may differ.
- Similar enum domains exist in other ASIC-family headers such as `navi10_enum.h`, `soc24_enum.h`, and `vega10_enum.h`. They are comparison points, not substitutes for SOC21 numeric contracts.

## Risks And Invariants

- Numeric fidelity is the main invariant. These values are hardware ABI data; changing a literal can silently select a different hardware mode, packet behavior, perf event, cache operation, or fault code.
- Enumerator spelling is API. Code may reference the unscoped constants directly, and generated helpers may assume exact names. Renaming an enum type or enumerator can break builds even when the numeric value is unchanged.
- The header uses many generic enumerator names, especially in CB/SC sections (`BLEND_*`, `COMB_*`, `SOURCE_*`) and power/reset sections. Because C enum constants share one namespace, collisions with other generated headers or OpenGL-style aliases are a real risk; the file-level guards and include ordering matter.
- Several domains use reserved values or sparse encodings. Consumers must not treat every enum as a dense zero-based range. Examples include `HDMI_TB_ENC_ACR_N_MULTIPLE`, `GDS_PERFCOUNT_SELECT`, `CBPerfSel`, `SC_PERFCNT_SEL`, `TC_OP`, `GL2_OP`, and `SPI_PERFCNT_SEL`.
- Some names encode status readbacks rather than writable controls, such as overflow, pending, FIFO full/empty, reset done/status, CRC valid, and NACK/fault enums. Using them as writable policy values would be a consumer bug.
- Repeated families must stay aligned across instances and stages. Examples include Azalia stream synchronization 0-15, multichannel mute 0-7, pixel shader PS0-PS3 performance events, SA/SQ export counters, RDPCS lane/PHY controls, and SC/CB performance selectors.
- The chunk ends inside `SPI_PERFCNT_SEL`; any analysis or generated documentation must not report that enum as complete from this chunk alone.
- This is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from matching offset/mask headers.

## Unresolved Cross-Chunk References

- Lines 8580-8612 contain the `DP_STREAM_MAPPER Enums` section header and comment introducing `DP_STREAM_MAPPER_DP_STREAM_LINK_TARGET`; this chunk starts at the enum body line, so the section header is outside the requested range.
- Lines 1-8612 contain the include guard, GL alias macros for non-driver builds, earlier SOC21 enum sections, and the beginning of the display enum sequence. Those definitions are required to understand whole-file namespace and collision behavior.
- Lines 15196-15272 continue and close `SPI_PERFCNT_SEL`, adding accumulator/export/starvation/stall/throttle/busy events. This chunk stops at `SPI_PERF_RA_ACCUM1_SIMD_FULL_GS`, so the SPI perf event domain is incomplete here.
- Lines after 15272 continue the SPI enum section and later SOC21 enum sections through the final `#endif`; downstream chunks must cover those values before a per-file merged report can claim full coverage.
- Matching register field masks, shifts, offsets, and actual programming call sites are outside this enum header. This chunk identifies semantic value domains but cannot by itself identify every register field that accepts each value.


### chunk_eda4c6b7cc47_0003 lines 15196-21033

# Chunk Research: chunk_eda4c6b7cc47_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 15196-21033

## Scope

This chunk is a generated-style AMD SOC21 GPU register enumeration header segment. It contains no functions, executable statements, or runtime algorithms. Its API surface is the set of C `typedef enum` names, enumerator constants, and `#define` constants that other AMDGPU register programming code can include and use as symbolic encodings for hardware register fields, packet/event selectors, performance counter mux selectors, cache policies, shader/texture modes, command processor selectors, and graphics pipeline modes.

The chunk starts inside the existing `SPI_PERFCNT_SEL` enum and ends inside the `PH_PERFCNT_SEL` enum, so both boundaries depend on adjacent chunks for complete enum definitions.

## Public API Surface

The visible APIs are compile-time constants. Major groups in this line range are:

- Tail of `SPI_PERFCNT_SEL`, covering SPI shader/export performance selectors for resource allocator accumulators, export arbitration, pixel shader allocation/starvation, export stalls, shader/vgpr write paths, export throttling, and SPI busy state.
- SPI register-field enums: `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PS_LDS_GROUP_SIZE`, `SPI_SAMPLE_CNTL`, `SPI_SHADER_EX_FORMAT`, and `SPI_SHADER_FORMAT`.
- SQ enums and values: shader memory address/alignment modes, SQ/SQG performance selectors, cache/resource descriptor selectors, texture sampler modes, thread-trace masks, wave/watch/debug states, SQ indirect register partitions, SQ register-address ranges, shader exception bit numbers, inserted instruction IDs, wait-counter partitions, dependency-counter sizes, and SQ EDC FUE control bits.
- COMP constants: `CSCNTL_TYPE`, `CSDATA_TYPE`, and width defines for control/data type, address, and payload fields.
- GE/VGT/WD/GB constants: geometry engine performance selectors, vertex grouper/tessellator draw/event/index/primitive/topology/source/stage modes, WD IA draw encodings, GS thread ID size, GB EDC DED mode, and tiling table sizes.
- GLX/GL1/TA/TEX/TCP/TD/GL2 constants: cache hierarchy and texture path performance selectors, sampler address/filter/border/format enums, TA-TC request/address modes, TCP cache/watch/opcode/DSM policies, TD texture data performance selectors, and GL2A/GL2C performance selectors.
- GRBM and CP constants: global/per-shader-engine GRBM performance selectors, pipe compatibility, CPC/CPF/CPG latency statistics and performance selectors, CP perf window selectors, scratch atomic op selector, ME/pipe/ring IDs, perfmon states, SEM/IQ/VMID/SRCID and register-space range defines.
- SX, DB, PA/SU, and PH constants: shader export/blend/downconvert optimization modes, depth-buffer compare/flush/watermark/PRT/Z/stencil/pixel-pipe enums, large DB performance selector table, PA `SU_PERFCNT_SEL`, and beginning of PH `PH_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow in this chunk. The file contributes declarations only:

- `typedef enum NAME { ... } NAME;` creates integer constants and a typedef for hardware field values.
- `#define NAME literal` creates preprocessor constants for bit positions, field sizes, register ranges, and special values.

Any control-flow impact is indirect: callers elsewhere may branch on, program registers with, or validate against these symbolic values. This chunk does not itself enforce validity, ordering, range bounds, or hardware availability.

## State and Data Model

The state represented here is hardware configuration and telemetry namespace, not software-owned mutable state.

- Most enum values are small integer encodings intended to be written into register bitfields or packet fields.
- Performance selector enums, including `SQ_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `GL2C_PERF_SEL`, `GRBM*_PERF_SEL`, `CPC/CPF/CPG_PERFCOUNT_SEL`, `SX_PERFCOUNTER_VALS`, `PerfCounter_Vals`, `SU_PERFCNT_SEL`, and `PH_PERFCNT_SEL`, map human-readable hardware event names to perf-counter mux IDs.
- Several enums deliberately include reserved or dummy values, such as `*_RSVD_*`, `*_RESERVED_*`, `DUMMY_LAST`, `DUMMY_END`, and sparse numeric gaps. Consumers must preserve explicit numeric assignments rather than infer dense ranges.
- Bit-mask and shift pairs appear for SQ thread-trace token/register/wave-type masks. The `*_BIT` constants define mask values, while the `*_SHIFT` constants define bit indices.
- Register-space and field-partition defines encode address ranges or bitfield start/size values, for example `SQIND_*`, `SQ_GFXDEC_*`, `SIMM16_WAITCNT_*`, `CONFIG_SPACE*`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, and `CONTEXT_SPACE_*`.

## Dependencies

This header segment depends only on the C compiler/preprocessor and on the surrounding header structure. It does not include other files or refer to types from other headers in the visible lines.

Downstream dependencies are expected in AMDGPU register programming, command submission, debugging, and performance-monitoring code that includes `soc21_enum.h` and uses these constants with SOC21 register definitions. The constants must align with separate register offset/field headers and hardware packet definitions; this chunk does not show those consumers.

Cross-block semantic dependencies are visible by naming:

- SPI/SQ/TA/TCP/TD/GL1/GL2/GRBM/CP/SX/DB/PA/PH perf selector values are likely consumed by perf counter setup paths.
- VGT and CP event/state constants overlap in purpose with command processor event packets and draw/dispatch programming.
- Texture and sampler enums in SQ and TEX groups represent similar concepts with different naming conventions, so consumers must select the namespace expected by the relevant register field.
- Cache-policy and request-mode enums under SQ/TEX/TA/TCP/GL1/GL2 are tightly coupled to memory hierarchy register fields outside this chunk.

## Risks and Edge Cases

- The chunk begins mid-enum at `SPI_PERF_RA_ACCUM2_SIMD_FULL_GS = 0x000000ca`; earlier `SPI_PERFCNT_SEL` members and the enum declaration are outside this chunk. A merged report must reconstruct that enum from the previous chunk.
- The chunk ends mid-enum at `PH_PERF_SEL_SC5_PA3_FIFO_FULL = 0x00000297`; the remainder and closing typedef of `PH_PERFCNT_SEL` are outside this chunk. Any parser or summarizer that treats this chunk alone as standalone C will see an incomplete enum.
- Numeric gaps are common and likely intentional hardware encodings. Examples include sparse performance selectors and skipped reserved values. Code must not convert these to implicit sequential enums.
- Several identifiers are generic or globally named, such as `UNDEF`, `STALL`, `OVERRUN`, `POINTLIST`, `LINESTRIP`, and `TRISTRIP`. Because they are plain C enum constants, they enter the global namespace and can collide if incompatible headers are combined.
- Some enum families duplicate concepts with different prefixes, for example SQ texture clamp/filter/depth compare names versus TEX clamp/filter/depth compare names. Accidentally mixing them may compile because all are integer constants, but may program the wrong field namespace.
- Very large perf selector enums are easy to truncate or mismerge. `SQ_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `GL2C_PERF_SEL`, `PerfCounter_Vals`, `SU_PERFCNT_SEL`, and `PH_PERFCNT_SEL` should be handled as explicit lookup tables.
- Reserved/dummy values should be preserved for ABI and hardware documentation fidelity, even when they appear unused.

## Unresolved Cross-Chunk References

- Start boundary: `SPI_PERFCNT_SEL` is opened before line 15196. Earlier members, its comment header, and its `typedef enum` line are in the preceding chunk.
- End boundary: `PH_PERFCNT_SEL` continues after line 21033. Later SC5, additional shader engine/pipe entries, and the closing `} PH_PERFCNT_SEL;` are in the following chunk.
- Hardware register consumers are not visible in this chunk. References from register offset headers, packet builders, perf counter setup code, shader debug/thread-trace code, and texture/cache programming code must be researched elsewhere.
- The meaning of client indices, shader-engine indices, cache-channel indices, and pipe/PA/SC numbering is only implicit in names here; topology-specific interpretation requires adjacent SOC21 register documentation or consumer code.


### chunk_c7074c4ca480_0004 lines 21034-22477

# Chunk Research: chunk_c7074c4ca480_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h`
Line range: 21034-22477

## Scope

This chunk is the final slice of a generated-style AMD SoC21 enum header. It contains C enum constants, one preprocessor constant, section comments, and the closing header guard. There are no functions, structs, global variables, executable statements, or inline helper APIs in this range.

The range starts in the middle of `PH_PERFCNT_SEL`, at `PH_PERF_SEL_SC5_PA3_NULL_WE`, and continues through the end of that enum. It then defines several complete enum blocks for PH, RMI, PMM/GCR, UTCL1, IH, SEM, LSDMA, SMUIO ROM signature, and UVD EFC surface pixel formats before closing `_soc21_ENUM_HEADER`.

## APIs And Data Defined

The public interface exposed by this chunk is a set of C symbols used as numeric register field values or hardware selector values:

- `PH_PERFCNT_SEL` tail: performance counter selector values for PH scan converters `SC5`, `SC6`, and `SC7`, including PA FIFO reads/writes/full/empty/status, arbiter stall/starvation/busy events, sync windows, credit counters, pipe-transition events, per-SC arbitration rollups, and FIFO status selectors. The enum closes at line 21394.
- `PhSPIstatusMode`: three mode values for PH SPI status reporting: largest PA/PH FIFO count, arbiter-selected PA/PH FIFO count, and disabled.
- `RMIPerfSel`: two RMI performance selectors for all-CID write and read requests.
- `GCRPerfSel`: PMM/GCR selector values for request classes from SDMA0, SDMA1, CPC, CPG, CPF, RLC, PM, and PIO, plus virtual/physical/all request selectors, TLB shootdown selectors, outstanding request clock selectors, and UTCL2 request/return/filter/credit events.
- `UTCL1PerfSel`: UTCL1 performance selectors for requests, hits, misses, miss-handler behavior, UTCL2 traffic and return faults, stalls, bypass requests, and invalidation classes.
- `IH_CLIENT_TYPE`: interrupt handler client type selector values for graphics VMID, multimedia VMID, multi-VMID, and reserved.
- `IH_INTERFACE_TYPE`: interrupt handler interface values for legacy and register-write interfaces.
- `IH_PERF_SEL`: interrupt handler performance selectors for cycle/idle/input/buffer states, ring buffer fullness/overflow/pointer events, MC write state, BIF line events, client interrupts, per-VF RB0/RB1/RB2 full/overflow/writeback/wrap/drain-drop/load-rptr events, and assorted error/drop events.
- `IH_RING_ID`: interrupt, request, translation, and reserved ring IDs.
- `IH_VF_RB_SELECT`: VF ring-buffer selection modes based on client function ID, IH function ID, PF, or reserved.
- `SEM_PERF_SEL`: semaphore performance selectors for cycle/idle, request signal and wait states from SDMA/UVD/VCE/ACP/ISP/VP8/CPG/CPC clients, CPC offline engine waits and poll waits, MC read/write traffic, ATC traffic, XNACK, and invalidations.
- `LSDMA_PERF_SEL`: local SDMA performance selectors for ring/IB command state, executor idle, SRBM register send, MC read/write traffic, semaphore and interrupt handshakes, copy engine state/stalls, context changes, doorbells, L1/ATCL2/MMHUB traffic, invalidation/XNACK events, command-operation markers, CE/F32 trigger ranges, DRAM ECC, and NACK generation errors.
- `ROM_SIGNATURE`: a constant value `0x0000aa55` for the SMUIO ROM signature.
- `EFC_SURFACE_PIXEL_FORMAT`: UVD EFC surface pixel format values covering RGB/RGBA/ARGB/YCrCb variants, 10-bit and 12-bit MSB/LSB encodings, float/unorm/snorm 16-bit formats, planar 4:2:0 formats, packed 4:2:2 formats, fixed/float 11-11-10 or 10-11-11 formats, and mono formats.

These names are compile-time C enum constants or macros. Their numeric values are the ABI-like contract with hardware register fields and any driver code that programs or decodes those fields.

## Control Flow

There is no runtime control flow in this chunk. The file content is declarative: enum declarations, comments, one `#define`, and a final `#endif`.

The implied control flow is external. Driver code includes this header, selects one of these constants, writes that selector into a performance counter/control register, or decodes a register field against one of these enum values. For example, an IH perf counter configuration path may choose an `IH_PERF_SEL_*` value, while an EFC/UVD path may interpret a surface format using `EFC_SURFACE_PIXEL_FORMAT`.

## State And Data Effects

This chunk does not allocate storage or mutate state. It defines symbolic constants for hardware-visible state and counter selection domains:

- PH symbols describe scan-converter/PA FIFO and arbiter events, including state such as FIFO fullness, EOP handling, credits, starvation, and per-SC status.
- GCR and UTCL1 symbols describe GPU memory translation/cache request state, TLB invalidation classes, outstanding requests, miss-handler behavior, and UTCL2 responses.
- IH symbols describe interrupt ring state, virtual-function ring events, client interrupts, pointer wrap/load events, dropped interrupts, overflow, and writeback activity.
- SEM and LSDMA symbols describe synchronization, DMA, copy-engine, MMHUB, ATCL2/L1, memory-controller, interrupt, and invalidation traffic.
- `EFC_SURFACE_PIXEL_FORMAT` values describe image/surface layout state consumed by video/EFC hardware.

Correctness of the numeric values is significant because consumers often pass these values directly to MMIO register fields. A wrong value can select the wrong hardware event or pixel format without a C type error.

## Dependencies

This header slice depends on surrounding declarations in the same generated header for syntactic and semantic context:

- `PH_PERFCNT_SEL` begins before line 21034, so this chunk only contains the tail of that enum.
- The include guard `_soc21_ENUM_HEADER` begins earlier and is closed at line 22477.
- These enum values are meaningful only with companion SoC21 register headers and driver code that knows which register fields consume each enum domain.
- Hardware naming dependencies include PH/PA/SC, SPI status, RMI, PMM/GCR, UTCL1/UTCL2, IH, SEM, LSDMA, SMUIO ROM, and UVD EFC blocks.
- There are no local `#include` directives, conditional compilation branches, macro-generated enum bodies, or calls to helper macros in the visible range.

The code also depends on the C rule that enum constants are integer constants and on consumers using the matching enum namespace for the target register field. C does not enforce that an `IH_PERF_SEL` value is only used in an IH register field.

## Risks And Invariants

- The chunk starts mid-enum. A reader must combine it with the previous chunk to understand the full `PH_PERFCNT_SEL` domain and its opening typedef.
- Numeric continuity is a core invariant for most performance selector enums. `PH_PERFCNT_SEL` continues to `0x000003ff`; `IH_PERF_SEL` reaches `0x00000192`; `SEM_PERF_SEL` reaches `0x000000b4`; `LSDMA_PERF_SEL` reaches `0x0000007b`. Manual insertion or renumbering would change the hardware contract.
- Some enums intentionally contain numeric gaps. Examples visible here include `LSDMA_PERF_SEL` skipping from `0x15` to `0x18`, from `0x23` to `0x25`, and later gaps before CE FIFO/info selectors; `EFC_SURFACE_PIXEL_FORMAT` also has gaps between format families. Consumers should not assume dense ranges.
- Names are highly repetitive across SC, PA, RB, VF, engine, and format families. Copy/paste mistakes can compile cleanly while mapping a selector to the wrong unit or event.
- Several enum domains reuse the same numeric values from zero upward. Type names and target registers, not raw values, distinguish them.
- The final `#endif` means accidental edits near the end of this chunk can break inclusion of the entire generated header.
- `ROM_SIGNATURE` is a macro rather than an enum value, so it participates in preprocessor substitution and can collide if another included header defines the same macro name.

## Unresolved Cross-Chunk References

- The beginning of `PH_PERFCNT_SEL`, including its typedef line and earlier selector families through `SC5_PA3_FIFO_FULL`, is before this chunk.
- The surrounding header guard opening and any top-level includes/comments are outside this range.
- Actual register addresses, field masks, and access helpers that consume these enum values are in other generated headers or driver source files.
- Hardware behavior for each selector, including counter width, reset behavior, privilege/virtualization constraints, and programming order, is not visible in this enum-only slice.
- Consumers that map `EFC_SURFACE_PIXEL_FORMAT` to DRM/V4L2/video formats are outside this chunk.
- No following source chunk is required for this file after line 22477 because this range ends at the header guard close.

