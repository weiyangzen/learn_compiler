# Research: sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_acc76208528b_0001: lines 1-8495
- chunk_1e3957ecabe9_0002: lines 8496-14962
- chunk_66b062c611ae_0003: lines 14963-20493
- chunk_3bcf433acb6d_0004: lines 20494-21073

## Synthesized Findings

### chunk_acc76208528b_0001 lines 1-8495

# Chunk Research: chunk_acc76208528b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`
Line range: 1-8495

## Scope

This chunk is the opening slice of the generated AMD SOC24 enum header. It contains the AMD MIT-style license, opens the `_soc24_ENUM_HEADER` include guard, defines compatibility aliases from `GL__*` names to `BLEND_*` names when `_DRIVER_BUILD` and `GL_ZERO` are not defined, and then declares generated `typedef enum` constants for SOC24/GC/display register field values.

The range is data-only C declarations. It has no functions, structs, inline helpers, executable statements, or direct MMIO access. It contains 767 visible `typedef enum` starts and 766 enum closures; the count difference is because the requested range ends inside `DP_STREAM_ENC_READ_CLOCK_CONTROL` at line 8495, one line before that enum's closing brace.

Major enum families visible in this chunk include generic GC/cache/perfmon values, SDMA event selectors, display color/scaler/cursor values, DC perf counters, HUBP/HUBBUB/MPC/MPCC/FMT/OPP/OTG timing and CRC values, DMCUB/DMU/DCCG clock and interrupt values, DP/DIG/HDMI/TMDS/DOUT_I2C/DIO/DME/VPG/AFMT values, DP AUX values, HPD values, HPO top values, and the start of DP stream encoder values.

## APIs And Data Defined

- The public API surface is a large set of C enum typedefs whose enumerators encode hardware register field values. Consumers include the header and pass these constants into bitfield setters, packet/register programming paths, or compile-time tables.
- The first compatibility block maps OpenGL-style blend names such as `GL__ZERO`, `GL__ONE`, `GL__SRC_ALPHA`, and `GL__ONE_MINUS_CONSTANT_ALPHA` to `BLEND_*` enumerators. Those aliases only exist outside `_DRIVER_BUILD` and only when `GL_ZERO` is absent.
- Early GC and memory enums cover command processor perfmon modes, SIMD count, GATCL1 request types, GL0/GL1/GL2 cache policies, GL2 NACKs, the large `GL2_OP` operation encoding table, GL2 operation masks, endian selection, MTYPE memory types, perfmon counter/SPM modes, compression modes, read/write policies, scope values, SDMA perf selectors, TCC MTYPE, and UTCL0/UTCL1 fault/request types.
- Display front-end color and pixel-processing enums define color/luma keying, denorm/truncation, crossbar channel selection, pre-CSC/pre-degamma modes, `SURFACE_PIXEL_FORMAT`, cursor modes, scaler coefficients, LUT configuration, color matrix/gamma choices, CRC source selection, and test-clock selectors.
- DC display pipeline enums cover performance counter state and interrupt control, HUBP surface tiling/chunk sizes, VM/page-table and flip/update modes, DMDATA state, response status, HUBBUB memory-power modes, MPC/MPCC blending/gamut/LUT controls, DPG/FMT/OPP/OPTC/OTG timing, CRC, trigger, stereo, update-lock, and vertical interrupt fields.
- System/display infrastructure enums cover DMCUB interrupt/timer fields, RBBMIF invalid-access type, IHC interrupt routing, DMU/SMU interrupt and clock state, DCCG audio DTO and clock-source selections, DIO/DIG stream mapping, DME/VPG metadata routing, AFMT/audio packet controls, DCOH and PHY mux controls.
- Link/output protocol enums cover DPHY, DP link/video/secondary packet/FEC settings, DIG front/back-end controls, HDMI packet/audio/deep-color/scrambler controls, TMDS pattern/transmitter controls, DOUT I2C transaction/arbitration fields, DIO miscellaneous reset/clock/mux fields, DP AUX arbitration/control/timing/error/ack fields, HPD interrupt polarity/ack fields, HPO top clock/test-clock fields, and DP stream mapper/stream encoder fields.
- `DP_STREAM_ENC_READ_CLOCK_CONTROL` starts at line 8493. Both visible enumerators are inside the range, `DP_STREAM_ENC_DCCG = 0` and `DP_STREAM_ENC_DISPLAY_PIPE = 1`, but the closing `} DP_STREAM_ENC_READ_CLOCK_CONTROL;` is on line 8496 outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The declarations influence driver control flow indirectly through the values selected by consuming code.

Typical consuming flow:

1. A SOC24 driver source includes `soc24_enum.h` together with SOC24 offset and mask headers.
2. Runtime code computes or reads a register value using generated masks/shifts from the companion headers.
3. The code writes one of these enum constants into the field, compares a field against an enum constant, or stores the constant in a table used by later register programming.
4. Hardware interprets the numeric value as a cache policy, memory type, perf counter mode, display timing selector, output protocol selector, interrupt ack/mask value, reset state, or link-training/control setting.

Because enum values are hardware ABI data, a wrong value can redirect later branches in driver code or make a register write request a different hardware behavior without changing C control flow in this file.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants affect hardware state when used by consumers: VM PTE memory type, cache allocation policy, GL2 operation encoding, SDMA/perfmon event selection, DCHUB/HUBP surface and flip state, scaler/color/cursor configuration, display timing generator state, audio/infoframe packet behavior, DP/HDMI/TMDS link state, AUX/I2C transactions, HPD interrupt handling, and power/reset/clock gating controls.
- Several enums represent state-machine values, including perfmon start/stop/reset modes, SPM state, flip/update locks, DMDATA completion/underflow/update state, OTG trigger/interrupt/force-count controls, DP AUX error/ack/reset states, and stream encoder active/overflow status.
- Many enums are binary enable/disable or ack/not-ack fields. These are stateful in the hardware even though they are simple integer constants in C.
- Numeric gaps and reserved enumerators are part of the hardware contract. Consumers must preserve the exact values rather than deriving dense C enum ordinals.

## Dependencies

- Direct local include users found in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c`.
- SOC24 register offset and mask headers provide the companion register names, field masks, and shifts. This enum header supplies field values only.
- Generic AMDGPU helpers such as `REG_SET_FIELD`, `RREG32*`, `WREG32*`, SOC15 register access macros, VM PTE construction macros, and generated register tables are the likely use sites for these constants.
- `gmc_v12_0.c` uses SOC24 `MTYPE_*` values to encode GFX12 VM PTE memory type bits. `gfx_v12_0.c` uses `NUM_SIMD_PER_CU` for CU information. MMHUB/GFXHUB v12 code uses MTYPE values while programming memory hub registers.
- The `GL__*` alias block depends on `BLEND_*` enumerators being defined elsewhere when that compatibility path is enabled.
- Similar enum names exist in older ASIC enum headers such as `navi10_enum.h`; same names may be reused across generations but this file is the SOC24-specific value contract.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. These values are register-field encodings, not descriptive application enums.
- The include guard opens here and closes much later in the full file, so this chunk is not a standalone syntactically complete header.
- The requested range ends inside `DP_STREAM_ENC_READ_CLOCK_CONTROL`. Chunk-local parsers will see one unclosed enum unless they include line 8496 or intentionally allow cross-chunk continuation.
- Some enum names are broad and globally visible, for example `ENABLE`, `SCOPE`, `MTYPE`, `ReadPolicy`, `WritePolicy`, and `SURFACE_PIXEL_FORMAT`. Include order or duplicate definitions from other generated headers can cause collisions if translation units mix ASIC generations incorrectly.
- The `GL__*` macros are conditional and map to `BLEND_*` names not defined in this chunk. They can cause compile failures if used in a context where those targets are unavailable.
- Reserved values, spelling anomalies, and sparse ranges should not be normalized by hand. Examples visible in this chunk include reserved enumerators, non-dense operation encodings, and generated names such as `DP_AUX_GTC_SYNC_CONTROL_OFFSET_CALC_MAX_ATTEMPT__4_ATTAMPS`.
- Many enable/disable enums use hardware-specific polarity. Names such as `*_DIS`, `*_EN`, `*_ACK`, `*_CLEAR`, and `*_MASK` should be checked against the field mask documentation before assuming conventional boolean meaning.
- Manual edits are high risk because consumers may compile cleanly while programming wrong field values at runtime.

## Unresolved Cross-Chunk References

- Line 8496 contains the missing close of `DP_STREAM_ENC_READ_CLOCK_CONTROL`; following chunks contain later DP stream encoder and DP SYM32 encoder enums.
- The rest of `soc24_enum.h` after line 8495 contains additional SOC24 enum families and the closing `#endif`.
- Field masks, shifts, and register offsets are outside this chunk, so bit positions and absolute MMIO addresses cannot be verified here.
- Runtime behavior is outside this header in GFX, GMC, GFXHUB, MMHUB, KFD, SDMA, and display/link code that consumes these constants.
- The generator source or hardware register database explaining sparse values, reserved values, aliases, and block ordering is not visible in this chunk.


### chunk_1e3957ecabe9_0002 lines 8496-14962

# Chunk Research: chunk_1e3957ecabe9_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`  
Line range: 8496-14962

## Scope

This chunk is a generated AMD SOC24 register enum header slice. It contains C `typedef enum` declarations and a small set of `#define` constants used as symbolic values for hardware register fields. There are no functions, structs, inline helpers, control-flow statements, memory accesses, or runtime state mutations in this range.

The chunk starts at the closing line of `DP_STREAM_ENC_READ_CLOCK_CONTROL` and then defines 445 enum typedefs plus 27 preprocessor constants. It ends in the middle of the large `PH_PERFCNT_SEL` enum, after `PH_PERF_SEL_SC3_PA4_DATA_FIFO_WE = 0x000001b1`; the remaining entries and closing typedef are outside this chunk.

## API Surface

The public API exposed here is symbolic numeric constants for driver code that programs SOC24 GPU/display/audio/graphics registers. Consumers include this header and use enum names or macro names directly as bitfield values. Major groups visible in the slice:

- DisplayPort stream and symbol encoder values: `DP_STREAM_ENC_RESET_CONTROL`, `DP_STREAM_ENC_STREAM_ACTIVE`, `ENUM_DP_SYM32_ENC_*`, and `ENUM_DP_DPHY_SYM32_*` cover reset, enable, stream activity, CRC mode, pixel encoding, component depth, GSP secondary data packet behavior, DP lane count, training/test pattern selection, output mode, scheduler state, and power states.
- Audio packet generator and display IO values: `APG_*`, `DCIO_*`, `DCIOCHIP_*`, and `PWRSEQ_*` cover APG audio CRC/debug selections, memory power control, Display Core IO clock/debug muxes, GPIO/generic sync routing, GPU timer read/start selection, DIO external vsync muxes, DPCS interrupt state, uniphy routing, AUX/I2C pad tuning, HPD selection, panel power sequencing, PWM enable/override, lock/update controls, and GPIO mask values.
- Azalia/HDA controller, root, endpoint, stream, and codec values: `AZ_*`, `AZALIA_*`, `OUTPUT_STREAM_DESCRIPTOR_*`, `STREAM_*_SYNCHRONIZATION`, `MEM_PWR_*`, and `CC_RCU_*` cover CORB/RIRB size and reset, global control/status, unsolicited response, immediate command status, stream synchronization bits, converter sample format fields, digital converter flags, pin/channel mute controls, widget capabilities, pin capabilities, codec reset, latency counter control, stream descriptor status/interrupt/run/reset fields, and DC audio connectivity.
- Display Stream Compression and display writeback values: `DSCC_*`, `DSCCIF_*`, generic `CLOCK_GATING_DISABLE_ENUM`, `ENABLE_ENUM`, `TEST_CLOCK_MUX_SELECT_ENUM`, `DWB_*`, `FC_*`, and `DWBCP` enums cover DSC version, bits per component, line buffer depth, input format, clock gating, DWB CRC, overflow status, debug select, memory power, frame capture, gamut remap, LUT configuration, OGAM mode, and PWL controls.
- RDPCS/RDPCSTX PHY and link-control values: `RDPCSTX_*`, `RDPCS_*`, and `RPDCSTX_*` cover RDPCS clock enables/gates, soft resets, TX FIFO enable/lane masks, FIFO status, DP Alt Mode interrupt/toggle masks, PHY mux/reference/rate/width/power state/divider/termination settings, debug OCLA/test clock selection, SRAM memory power control, and bit/lane packing.
- RLC and COMP values: `RLC_DOORBELL_MODE`, `RLC_PERFCOUNTER_SEL`, `RLC_PERFMON_STATE`, `RSPM_CMD`, `CSCNTL_TYPE`, `CSDATA_TYPE`, plus `CSDATA_*` and `CSCNTL_*` width macros define queue/doorbell/perfmon/RSPM command selections and command-stream control/data widths.
- Graphics front-end, command processor, cache/request, color-buffer, and primitive-hub values: `GE*`, `VGT_*`, `WD_IA_*`, `CHA_PERF_SEL`, `CHC_PERF_SEL`, `GRBM_PERF_SEL`, `CPC_*`, `CPF_*`, `CPG_*`, `CP_*`, `GCRPerfSel`, `GC_EA_CPWD_PERFCOUNT_SEL`, `GCVML2_*`, `GCUTCL2_PERF_SEL`, `BlendOp`, `BlendOpt`, `CBMode`, `CBPerf*`, `CombFunc`, `MemArbMode`, and the visible prefix of `PH_PERFCNT_SEL`.

The numeric macros in this range are also part of the API: `GSTHREADID_SIZE`, `IQ_*` retry/interrupt constants, `VMID_SZ`, and register-space range constants such as `CONFIG_SPACE*_START/END`, `UCONFIG_SPACE_*`, `PERSISTENT_SPACE_*`, and `CONTEXT_SPACE_*`.

## Control Flow

There is no executable control flow. The only ordering dependency is C declaration order:

- Each enum is independent unless a consumer depends on declaration availability by including this header.
- The first line closes an enum opened before this chunk; line 8496 cannot stand alone outside the full header.
- `PH_PERFCNT_SEL` begins at line 14528 and is incomplete at line 14962, so parsing this chunk in isolation as C is invalid. The full header depends on later lines for the rest of that enum and its closing typedef.

## State and Data Semantics

The state represented here is hardware state, not software-owned mutable state. Each enum maps a named register-field value to an explicit integer, almost always `0x0`, `0x1`, or a dense field encoding. Important semantic patterns:

- Binary enable/reset/status fields use `*_DISABLE/ENABLE`, `*_DEASSERT/ASSERT`, `*_NOT_RESET/RESET`, `*_INACTIVE/ACTIVE`, or similar paired values.
- Power-management fields use recurring encodings for on, light sleep, deep sleep, and shutdown states or force requests.
- Audio format enums encode HDA/Azalia sample rate, divisor, multiplier, channel count, stream type, bits per sample, and digital converter status flags.
- Performance counter enums encode event selector IDs. Large groups such as `GCRPerfSel`, `CBPerfSel`, and `PH_PERFCNT_SEL` are especially sensitive to exact numeric values because driver code writes these selectors directly into performance counter configuration registers.
- Register-space macros encode address ranges; off-by-one or truncation errors in these constants could misclassify register windows.

## Dependencies

This chunk depends on the rest of `soc24_enum.h` for include guards, copyright/license text, earlier alias definitions, and complete declarations split across chunk boundaries. The enums are hardware-contract definitions generated from AMD SOC24 register metadata and depend semantically on matching register headers that define field names, masks, shifts, and register addresses.

Likely consumers are AMDGPU display, audio, graphics, and performance-monitoring code under `drivers/gpu/drm/amd/`, especially code that programs Display Core, Azalia/HDA audio, command processor, graphics front end, color buffer, and performance counter registers. There are no local includes or function calls in this slice.

## Risks

- Boundary risk: the chunk starts after the opening of `DP_STREAM_ENC_READ_CLOCK_CONTROL` and ends before the close of `PH_PERFCNT_SEL`; chunk-only parsing or automated extraction would fail unless adjacent chunks are joined.
- Numeric ABI risk: changing any enum value or macro value can silently program the wrong hardware mode, event selector, register-space range, or power state.
- Name collision risk: this header uses global typedef and enumerator names, including generic names such as `POWER_STATE_ENUM`, `ENABLE_ENUM`, `CLOCK_GATING_DISABLE_ENUM`, `BlendOp`, `CombFunc`, and `MemArbMode`; inclusion order and duplicate generated headers could create conflicts.
- Repeated pattern risk: many enums have nearly identical binary names for enable, mask, status, reset, and interrupt fields. Manual edits are easy to make in the wrong group.
- Reserved/value-gap risk: several enums intentionally include reserved values or non-contiguous encodings. Consumers should not assume all values in a numeric range are valid.
- Performance-counter completeness risk: `PH_PERFCNT_SEL` is a long dense selector table spanning beyond this chunk. Any report or tooling that only sees this chunk will have an incomplete selector domain.

## Unresolved Cross-Chunk References

- `DP_STREAM_ENC_READ_CLOCK_CONTROL` is opened before line 8496; this chunk only contains its closing typedef line.
- Earlier chunks likely define the rest of `DP_STREAM_ENC` and preceding display enum groups that contextualize `DP_STREAM_ENC_RESET_CONTROL` and `DP_STREAM_ENC_STREAM_ACTIVE`.
- `PH_PERFCNT_SEL` continues after line 14962. The closing brace, typedef alias, and later `PH_PERF_SEL_*` constants must be resolved from the next chunk.
- The header guard ending and subsequent enum groups are outside this chunk.
- Register definitions that consume these symbolic values are not in this file slice; resolving exact field-to-enum relationships requires cross-referencing SOC24 register headers and AMDGPU call sites.


### chunk_66b062c611ae_0003 lines 14963-20493

# Chunk Research: chunk_66b062c611ae_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`

Line range: 14963-20493

## Scope

This chunk is a mid-file slice of the generated-style AMD `soc24_enum.h` hardware enumeration header. It exports C `typedef enum` names and `#define` constants used as numeric selectors for GPU register fields, performance counters, texture/filter modes, cache operations, shader processor state, and depth/stencil behavior. There is no executable logic in this range; the main API surface is the set of symbolic constants and their fixed integer encodings.

The chunk starts inside the tail of `PH_PERFCNT_SEL` and ends inside `SU_PERFCNT_SEL`, so both enum definitions are cross-chunk partials.

## APIs and Constants

Visible enum exports include:

- `PH_PERFCNT_SEL` tail entries for primitive/header path performance selectors. The visible part covers `SC3` through `SC7` PA FIFO events, per-SC arbitration/stall/starve/busy/send/credit events, aggregate `PH_PERF_SEL_1..8_SC_ARB_*` selectors, and `PH_PERF_SC0..SC7_FIFO_STATUS_0..3`. The enum closes at line 15553, but its declaration starts before this chunk.
- `PhSPIstatusMode`, selecting largest PA/PH FIFO count, arbiter-selected PA/PH FIFO count, or disabled SPI status mode.
- SC/raster/binning control enums: `BinEventCntl`, `BinMapMode`, `BinSizeExtend`, `BinningMode`, `PkrMap`, `PkrXsel`, `PkrXsel2`, `PkrYsel`, `RbMap`, `RbXsel`, `RbXsel2`, `RbYsel`, `ScMap`, `ScUncertaintyRegionMode`, `ScUncertaintyRegionMult`, `ScXsel`, `ScYsel`, `SeMap`, `SePairMap`, `SePairXsel`, `SePairYsel`, `SeXsel`, and `SeYsel`.
- `SC_PERFCNT_SEL`, a large screen/rasterizer performance selector enum. It spans window-valid/busy counters, stalls/starves by PA/DB/SPI/BCI, primitive/tile/supertile histograms, QZ/P0 HiZ/detail/early-Z counters, PA/SPI/SC FIFO and event signals, PBB batch/bin metrics, PK/VRS counters, backend stalls, VRC/GL1X/VRS/PWS events, and PKR/PC/SPI wave-send metrics.
- VRS enums: `VRSCombinerModeSC` and `VRSrate`.
- TC enums: `TC_EA_CID`, `TC_NACKS`, `TC_OP`, and `TC_OP_MASKS`. `TC_OP` defines read/write, atomic with-return and no-return variants, cache invalidation/writeback operations, NOP return/ack selectors, metadata invalidation, and 32-bit/64-bit operation groups. `TC_OP_MASKS` provides bit masks for denorm flushing, 64-bit operation class, and no-return operation class.
- SPI/PC enums: `CLKGATE_BASE_MODE`, `CLKGATE_SM_MODE`, `CovToShaderSel`, `PC_PERFCNT_SEL`, `SPI_FOG_MODE`, `SPI_LB_WAVES_SELECT`, `SPI_PERFCNT_SEL`, `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PS_LDS_GROUP_SIZE`, `SPI_SAMPLE_CNTL`, `SPI_SHADER_EX_FORMAT`, and `SPI_SHADER_FORMAT`.
- SQ enums and constants: `SH_MEM_ADDRESS_MODE`, `SH_MEM_ALIGNMENT_MODE`, `SQG_PERF_SEL`, `SQ_CAC_POWER_SEL`, `SQ_EDC_INFO_SOURCE`, `SQ_IBUF_ST`, `SQ_IMG_FILTER_TYPE`, `SQ_IND_CMD_CMD`, `SQ_IND_CMD_MODE`, `SQ_INST_STR_ST`, `SQ_INST_TYPE`, `SQ_LLC_CTL`, `SQ_NO_INST_ISSUE`, `SQ_OOB_SELECT`, `SQ_PERF_SEL`, `SQ_ROUND_MODE`, `SQ_RSRC_BUF_TYPE`, `SQ_RSRC_FLAT_TYPE`, `SQ_RSRC_IMG_TYPE`, `SQ_SEL_XYZW01`, `SQ_TEX_*`, `SQ_WATCH_MODES`, `SQ_WAVE_FWD_PROG_INTERVAL`, `SQ_WAVE_SCHED_MODES`, and `SQ_WAVE_TYPE`.
- SQ `#define` exports for `SQ_WAVE_TYPE_PS0`, `SQ_FLAT`, `SQ_SCRATCH`, `SQ_GLOBAL`, `SQIND_*` partition offsets/sizes, decoder address ranges such as `SQ_GFXDEC_*`, `SQDEC_*`, `PFVF_SQDEC_*`, `SQPERFSDEC_*`, `SQPERFDDEC_*`, `SQGFXUDEC_*`, `SQPWRDEC_*`, dispatcher limits, max program SGPR/VGPR counts, exception-bit identifiers, hardware-inserted instruction IDs, waitcnt/dependency partition sizes, and SQ arbiter issued/stalled state IDs.
- GL1/GRBMH/TA/TEX/TCP/TD/GL2/SX/DB/SU-related enums: `GL1A_PERF_SEL`, `GL1C_PERF_SEL`, `GL1XA_PERF_SEL`, `GL1XC_PERF_SEL`, `GRBMH_PERF_SEL`, `TA_PERFCOUNT_SEL`, `TEX_*`, `TVX_TYPE`, `TA_TC_ADDR_MODES`, `TA_TC_REQ_MODES`, `TCP_*`, `TD_PERFCOUNT_SEL`, `GL2A_PERF_SEL`, `GL2C_PERF_SEL`, `SX_BLEND_OPT`, `SX_DOWNCONVERT_FORMAT`, `SX_OPT_COMB_FCN`, `SX_PERFCOUNTER_VALS`, depth/stencil enums, and the beginning of `SU_PERFCNT_SEL`.

## Control Flow

There is no runtime control flow, no macros with branches, and no inline functions in this line range. The file layout is declarative:

1. Section comments group constants by GPU block (`SC`, `TC`, `SPI`, `SQ`, `GL1`, `GRBMH`, `TA`, `TD`, and later depth/stencil/SU-related blocks).
2. Each `typedef enum` binds symbolic names to fixed hexadecimal integer values.
3. Several SQ value groups use `#define` rather than enums for address ranges, sizes, bit positions, exception identifiers, and state IDs.

Consumer control flow exists outside this file: driver code can write these numeric selectors into hardware registers, compare decoded register fields against enum values, or use them for performance counter programming. That code is not visible in this chunk.

## State and Data Model

State represented here is hardware-visible state, not mutable C state. Important data-model patterns visible in the chunk:

- Performance selector enums use sparse and dense numeric ranges that must match the SOC24 hardware ABI. Examples include dense `SC_PERFCNT_SEL` values from `0x0` upward with reserved holes, sparse `SPI_PERFCNT_SEL` stage groups, and large `DB_PERF_SEL_*` ranges inside `PerfCounter_Vals`.
- Many repeated selector families encode instance numbers in the symbol name, not in a nested type: `SC0..SC7`, `PA0..PA7`, `PS0..PS3`, `DB0..DB7`, `GL2C0..GL2C7`, `CLIENT0..CLIENT27`, and shader-engine-specific `SE0..SE3`.
- Reserved names are explicit enum members with fixed encodings. They preserve holes and binary compatibility even when a value has no public semantic meaning.
- The SQ `#define` groups model bitfield offsets/sizes, decoder ranges, maximum resource counts, and special instruction IDs. These are constants used for register decoding or encoding rather than enum domains.
- Several mode enums use small 2-bit or 3-bit domains for register fields, such as texture clamp/filter/depth-compare, stencil operation, Z mode, VRS rate/combiner, cache policies, and compression overrides.

## Dependencies

This chunk has no local `#include`s and no direct dependencies on C functions, types, or macros declared elsewhere in the visible range. Its dependencies are semantic and external:

- It depends on AMD SOC24 hardware register specifications for the exact numeric values and reserved holes.
- It is likely consumed by AMDGPU register programming, debugging, tracing, performance counter, and register decode code elsewhere in the Linux tree.
- The names imply relationships with GPU blocks: `PH`, `SC`, `PA`, `PBB`, `PKR`, `SPI`, `SQ`, `SQC`, `SP`, `GL1`, `GL2`, `TA`, `TC`, `TCP`, `TD`, `SX`, `DB`, and `SU`.
- `TC_OP_MASKS` depends on the bit layout of `TC_OP`; its mask values are meaningful only if the operation encoding remains compatible.
- Texture and shader-resource enums mirror fields in image/buffer/sampler descriptors; DB/SX/SC/VRS enums mirror graphics pipeline state and perf counter selectors.

## Risks

- Numeric ABI risk is high: changing any assigned value can break hardware programming, debug decode, or performance counter selection.
- Partial enum boundaries increase merge risk. This chunk starts with `PH_PERFCNT_SEL` entries whose typedef begins before line 14963, and ends before `SU_PERFCNT_SEL` closes.
- Sparse value ranges and reserved placeholders are intentional. Normalizing or compacting them would silently corrupt hardware encodings.
- Some symbols use similar names across SQ and TEX namespaces, such as `SQ_TEX_CLAMP` versus `TEX_CLAMP`, with different enum type names but related value meanings. Automated consumers must choose the correct namespace.
- `TC_OP_MASK_FLUSH_DENROM` appears to spell `DENROM`, not `DENORM`. If this mirrors generated upstream naming, changing it would break source compatibility; if consumers expect `DENORM`, the typo can cause lookup mistakes.
- `PerfCounter_Vals` is generic and DB-specific by content. The broad type name can collide conceptually with other performance-counter enums even though the C typedef itself is unique in this header.
- There are many line-local reserved names (`SC_PERF_SEL_RESERVED_*`, etc.). They should not be inferred as available programmable events without hardware documentation.

## Unresolved Cross-Chunk References

- `PH_PERFCNT_SEL` begins before line 14963. Earlier chunks are needed to understand its full selector range, enum declaration line, and earlier PH event families.
- `SU_PERFCNT_SEL` begins at line 20281 but does not close within this chunk. Later chunks are needed for the rest of SU performance selectors and the typedef terminator.
- The header guard, includes, licensing, generation metadata, and earlier/later block comments are outside this chunk.
- No consumers are visible here. Cross-file research is required to determine which selectors are actively used by AMDGPU runtime code, debugfs, perf tooling, or register dumps.
- The exact hardware register fields that accept these enum values are not in this chunk; they likely live in adjacent SOC24 register offset/mask headers or generated packet/register tables.


### chunk_3bcf433acb6d_0004 lines 20494-21073

# Chunk Research: chunk_3bcf433acb6d_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`
Line range: 20494-21073

## Scope

This chunk is the tail of a generated AMD SOC24 enum header. It contains C enum typedefs and one preprocessor constant only; there are no functions, inline helpers, structs, branches, loops, allocations, register accesses, or runtime side effects in this range.

The chunk starts inside `SU_PERFCNT_SEL`, closes that enum, then defines full enum blocks for `RMIPerfSel`, `UTCL1PerfSel`, `GC_EA_SE_PERFCOUNT_SEL`, `LSDMA_PERF_SEL`, and `EFC_SURFACE_PIXEL_FORMAT`. It also defines `ROM_SIGNATURE` and ends at the file include guard terminator.

## APIs And Exported Surface

The exported API is a set of named integer constants used by AMDGPU and related kernel code to select hardware performance events, ROM signatures, and surface/pixel formats. The typedef names are part of the C-visible interface:

- `SU_PERFCNT_SEL`: only the final selectors are visible here, covering additional primitive assembly/scan-converter output events, SE4/SE5 primitive filter/cull/output/null/stall counters, engineering-index new-vertex return counters, and final PA busy status. The enum closes at line 20530.
- `RMIPerfSel`: RMI performance selector values from `RMI_PERF_SEL_NONE` through `RMI_PERF_SEL_CONSUMER_PROBEGEN_DB_RTS_RTR`. These encode request, return, FIFO, credit, stall, inflight, early-write-ack, formatter, reorder FIFO, and probegen events for RB/RMI/TC paths.
- `UTCL1PerfSel`: UTCL1 selector values for requests, hits, misses, UTCL2 returns, stalls, invalidations, page-size return buckets, cache-core request/stall/eviction events, miss-handler routing, invalidation latency/collision cycles, and ALOG events.
- `GC_EA_SE_PERFCOUNT_SEL`: graphics EA/per-shader-engine selector values for DRAM, GMI, IO, SARB, return-valid, probe, MAM, flush, chained request, request-size, latency, busy/stall/starvation/idle, coherent request, and turn-around events.
- `LSDMA_PERF_SEL`: LSDMA selector values for ring-buffer, indirect-buffer, execution, memory-controller, semaphore, interrupt, copy-engine, graphics/RLC/page/context, doorbell, ATCL2/UTCL1, L1/MMHUB request/return, command-operation, busy interval, trigger, ECC, and NACK/error events.
- `ROM_SIGNATURE`: macro value `0x0000aa55`, likely used as the expected BIOS/ROM signature literal.
- `EFC_SURFACE_PIXEL_FORMAT`: EFC surface format IDs covering ARGB/RGBA/RGB/BGR packed formats, YCrCb/YCbCr component orders, 10/12/16-bit variants, float/UNORM/SNORM forms, planar 4:2:0 formats, packed 4:2:2 formats, RGB111110/BGR101111 fixed/float formats, and monochrome formats.

All enum values are explicit hexadecimal constants. Several enums have sparse numeric spaces, so consumers must treat the listed values as hardware ABI values rather than ordinal positions.

## Control Flow

There is no executable control flow in this chunk. The effective flow is declarative:

1. Complete the prior `SU_PERFCNT_SEL` declaration.
2. Publish `RMIPerfSel` constants for RMI-related performance counters.
3. Publish `UTCL1PerfSel` constants for UTCL1 and UTCL2 translation/cache performance counters.
4. Publish `GC_EA_SE_PERFCOUNT_SEL` constants for graphics EA shader-engine performance counters.
5. Publish `LSDMA_PERF_SEL` constants for local SDMA performance counters.
6. Publish the ROM signature macro.
7. Publish `EFC_SURFACE_PIXEL_FORMAT` format IDs.
8. Close the `_soc24_ENUM_HEADER` include guard.

Runtime behavior is supplied by external driver code that includes this header and writes or compares these selector values when programming hardware registers or decoding hardware-provided fields.

## State And Data Model

This chunk does not define mutable software state. It models stable hardware-facing numeric domains:

- Performance counter selector state for SU/PA, RMI, UTCL1, GC EA, and LSDMA units. These constants are likely written into performance-monitor select registers or used to identify counter events.
- Memory and interconnect observation domains, including RB/RMI write and read paths, TC request/return paths, credits, FIFOs, inflight counts, stalls, early acks, and probe-generator handshakes.
- Address-translation/cache observation domains for UTCL1 and UTCL2, including hit/miss counts, invalidation traffic, page-size distribution, cache-core occupancy/stalls, eviction counts, and fault/return categories.
- DMA engine observation domains, including ring-buffer/IB state, memory-controller traffic, semaphore and interrupt response paths, context/doorbell activity, MMHUB traffic, ATCL2/UTCL1 interaction, command-operation timing, ECC, and error generation.
- Display/format contract state through `EFC_SURFACE_PIXEL_FORMAT`, where numeric IDs identify pixel memory layouts and component ordering.

The visible values are not self-describing at runtime. Correct use depends on the register field or firmware structure that expects the corresponding enum space.

## Dependencies

- The file-level include guard and earlier typedef declarations begin outside this range. This chunk only shows the closing `#endif`.
- C consumers depend on this header for typed enum constants, but this chunk itself has no includes, function calls, or macro dependencies other than the surrounding guard.
- The semantic meaning of each selector depends on AMD SOC24 hardware documentation and on sibling register headers that define the performance-counter select registers where these enum values are applied.
- `ROM_SIGNATURE` depends on the standard PC/firmware convention that a valid option ROM starts with signature `0xaa55`; this chunk does not show code that reads ROM contents.
- `EFC_SURFACE_PIXEL_FORMAT` consumers must map these hardware format IDs to display, video, or firmware structures outside this chunk. The enum itself does not define bytes-per-pixel, plane layout, endianness, or DRM fourcc mappings.

## Risks And Review Notes

- This is generated hardware contract data. Manual edits can silently break performance counter programming, firmware/ROM validation, or surface format interpretation while still compiling cleanly.
- Many enum values are sparse. For example, `LSDMA_PERF_SEL` skips from `0x15` to `0x18`, from `0x23` to `0x25`, and from `0x2b` to `0x2e`; `EFC_SURFACE_PIXEL_FORMAT` also has gaps between format groups. Code must not assume dense indexing.
- Multiple enum constants have similar names across read/write directions, CIDs, request/return phases, and component orders. A typo or wrong enum space can select a valid but unrelated hardware event.
- The `RMIPerfSel` and related performance enums include many per-CID values, all-CID values, residency, burst, credit, and stall variants. Call sites should ensure the target counter block supports the selected event and that any CID-selection semantics match the hardware register being programmed.
- Surface format names encode component order and bit significance, but the enum does not provide validation helpers. Mistaking ARGB/RGBA or Cr/Cb order can cause visibly wrong color interpretation even though the numeric value is valid.
- The chunk ends the include guard. Any merge or generated-file regeneration should preserve this closing directive exactly once.

## Unresolved Cross-Chunk References

- Previous chunk content defines the beginning and majority of `SU_PERFCNT_SEL`; this chunk starts at `PERF_OUTPUT_PRIM_4_SC` and only contains the final `SU_PERFCNT_SEL` values plus the closing brace.
- Earlier chunks contain the file prologue, guard definition, and many other SOC24 enum spaces that may be used together with the performance selector enums visible here.
- External register headers and AMDGPU source files determine which select registers accept `RMIPerfSel`, `UTCL1PerfSel`, `GC_EA_SE_PERFCOUNT_SEL`, and `LSDMA_PERF_SEL` values.
- External display, firmware, or EFC code is needed to understand how `EFC_SURFACE_PIXEL_FORMAT` maps to memory layout, scanout/composition behavior, or DRM-visible formats.

