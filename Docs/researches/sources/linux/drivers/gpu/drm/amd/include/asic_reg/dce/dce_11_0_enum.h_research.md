# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a60e8a524a1e_0001: lines 1-4749
- chunk_feb8829224cd_0002: lines 4750-6129

## Synthesized Findings

### chunk_a60e8a524a1e_0001 lines 1-4749

# Chunk Research: chunk_a60e8a524a1e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h`
Line range: 1-4749

## Scope

This chunk is the first part of AMD's generated DCE 11.0 register enumeration header. It opens the `DCE_11_0_ENUM_H` include guard and defines typed symbolic constants for DCE display, link, audio, formatter, scaler, color, underlay, blender, and debug register fields. The file is data-only: it declares `typedef enum` types and enumerators, with no executable functions, macros beyond the guard, storage, or inline logic.

The chunk contains 899 complete enum typedefs and starts one additional enum, `DebugBlockId`, at line 4599. The requested range ends at line 4749 on `DBG_BLOCK_ID_TCC6 = 0x95`, before the enum closes in the next chunk.

## APIs And Constants

- Header-level API: `#ifndef DCE_11_0_ENUM_H` / `#define DCE_11_0_ENUM_H` begins at lines 24-25. The closing `#endif` is outside this chunk at the end of the file.
- CRTC and master update enums cover timing generator controls, sync polarity, trigger selection, force-count behavior, stereo/3D controls, snapshot/update interrupts, CRC selection, static-screen detection, test pattern mode, and master update locking. Representative API names include `CRTC_CONTROL_CRTC_DISABLE_POINT_CNTL`, `CRTC_TRIGA_CNTL_CRTC_TRIGA_SOURCE_SELECT`, `CRTC_INTERRUPT_CONTROL_CRTC_*`, `CRTC_CRC_CNTL_*`, and `MASTER_UPDATE_MODE_*`.
- Performance monitor enums cover counter source, counter state, count-off behavior, active/run modes, and interrupt type through `PERFCOUNTER_*` and `PERFMON_*`.
- DCIO and DCIOCHIP enums define generic signal muxes, UNIPHY clock/select fields, HPD and AUX/GPIO pad modes, LVTMA power sequencing, backlight PWM controls, GSL/swaplock selection, clock/test/reset selectors, GPU timer readback, impedance calibration, and chip-level pad masks.
- DCP enums define primary graphics plane state: enablement, keyer/alpha mode, graphics depth and format, tiling parameters, bank and tile split modes, surface update locks, page-flip interrupts, prescale/CSC/denorm/rounding/gamma/dither settings, cursor and cursor2 modes, LUT access/data formats, CRC, GSL/XDMA controls, rotation, regamma, and surface counter events.
- HDMI, TMDS, DIG, AFMT, DP, and DPHY enums define link and stream programming values: HDMI packet generation and infoframe/audio sends, TMDS pixel encoding and transmitter masks, DIG front/back-end controls, audio formatter CRC/source/packet controls, DisplayPort stream configuration, DP AUX arbitration and PHY timing windows, DP secondary packet and MST controls, DPHY test/training/PRBS/CRC fields, and fast-training status.
- FMT, LB/LBV, SCL/SCLV, COL, and UNP enums define display pipe pixel formatting, dithering, CRC, line buffer state, vertical line/vblank interrupts, scaler tap/filter/control values, color manager CSC/gamma/denorm modes, and underlay graphics/video surface controls.
- Azalia audio enums cover codec reset, controller capabilities/status, CORB/RIRB controls, immediate command status, DMA position buffer enablement, output stream descriptor control/format fields, F2 codec converter and pin controls, F0 converter/pin capability reporting, input converter and input pin controls, and multi-channel mute/mode fields.
- Blender enums define standard `BLND_*` control values through line 4598: blend mode, stereo type/polarity, feedthrough and alpha mode, stereo/stacking/multi-sample mode controls, underflow interrupt ack/mask, vertical update locks for DCP/SCL/BLND clients, debug mux select, and test debug write enable.
- `DebugBlockId` starts at line 4599 and enumerates GPU debug block IDs. Within this chunk it maps IDs from `DBG_BLOCK_ID_RESERVED = 0x0` through `DBG_BLOCK_ID_TCC6 = 0x95`; the remaining entries and typedef close are in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The only structural flow is C preprocessing include-guard flow: first include defines `DCE_11_0_ENUM_H`, later includes skip the header body. All enum values become compile-time integer constants consumed by register access code.

Downstream control flow is visible in direct include consumers. `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c` includes this header with `dce_11_0_d.h` and `dce_11_0_sh_mask.h`, then uses names from this chunk as register-field selectors in `REG_UPDATE`, `REG_UPDATE_2`, `REG_UPDATE_4`, `REG_GET`, and `REG_SET_*` paths for DP PHY bypass, PRBS, link training completion, DP framing, DIG back-end mode, HPD association, and MST allocation table updates. `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c` includes the same triplet and uses color-manager field names in `get_reg_field_value` and `set_reg_field_value` while programming output CSC matrices and underlay color conversion mode.

## State And Data Model

- This chunk introduces no mutable state, no storage duration objects, and no allocation.
- The effective state represented by the constants is hardware register state. The enum names encode register block, register field, and allowed field value.
- Most boolean fields use `_FALSE = 0x0` and `_TRUE = 0x1`, but several fields encode hardware-specific multi-value domains with reserved gaps, repeated aliases, or non-linear values.
- The enum type names are global C identifiers. Many are generic across ASIC generations, for example `DP_PIXEL_ENCODING`, `TMDS_PIXEL_ENCODING`, `HDMI_PACKET_GEN_VERSION`, and `AUDIO_LAYOUT_SELECT`, so they rely on include discipline to avoid collisions with other generated enum headers.
- The chunk boundary leaves the `DebugBlockId` type incomplete at line 4749. The type cannot compile unless lines 4750 onward from the same physical header are also present.

## Dependencies

- This header has no include dependencies of its own beyond the C compiler's enum syntax.
- It is meant to be paired with DCE 11.0 offset and shift/mask headers, especially `dce_11_0_d.h` and `dce_11_0_sh_mask.h`, which provide register addresses and bitfield masks/shifts for the symbolic field names used here.
- Direct includes found in this repository are:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_link_encoder.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_opp_csc_v.c`
- The generated names also align with equivalent enum sets in other ASIC headers such as `vega10_enum.h`, `navi10_enum.h`, `soc21_enum.h`, and `soc24_enum.h`; those are cross-generation analogs, not dependencies.

## Risks And Edge Cases

- Manual edits are risky because values are hardware ABI. A renamed enumerator can break builds; a changed numeric value can silently program the wrong register field.
- The file defines unscoped C enum names in the global namespace. Including another generated ASIC enum header in the same translation unit can cause duplicate type or enumerator definitions for generic names.
- Several fields have reserved encodings that are still named constants, such as `_RESERVED`, `_RESERVED0`, or unused debug IDs. Callers must not infer that every named value is valid for normal programming.
- Some enums have sparse values or hardware-specific aliases. Code that assumes zero-based dense iteration over an enum would be wrong for trigger sources, masks, debug block IDs, audio formats, and many mux selectors.
- The first chunk alone is syntactically incomplete because it cuts through `DebugBlockId`; any tooling that processes chunks independently as C must account for the open enum and missing include-guard close.

## Unresolved Cross-Chunk References

- `DebugBlockId` continues in chunk `chunk_feb8829224cd_0002` starting at line 4750 with `DBG_BLOCK_ID_TCC7 = 0x96`, later closes at line 4855, and is followed by down-sampled debug ID enums such as `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- The include guard close `#endif /* DCE_11_0_ENUM_H */` is outside this chunk.
- Later surface, tiling, color/depth format, memory power, HPD, reset, DOUT I2C, and BLNDV enum families are outside this range and should be covered by the second chunk's report.


### chunk_feb8829224cd_0002 lines 4750-6129

# Chunk Research: chunk_feb8829224cd_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_enum.h`  
Line range: 4750-6129

## Scope

This chunk is the final slice of the generated DCE 11.0 ASIC register enum header. It begins inside the large `DebugBlockId` enum, covers the tail of that enum, then defines many standalone `typedef enum` value sets for reduced debug block IDs, surface addressing and data formats, cache/performance modes, memory power controls, HPD/DP debug controls, display soft resets, DCO debug selectors, DOUT I2C controls, and BLNDV blender controls. The chunk ends at the file terminator `#endif /* DCE_11_0_ENUM_H */`.

The file contains no functions or executable logic. Its API surface is the exported enum type names and enumerator constants used by other generated register headers and AMDGPU/DCE display code when programming register fields.

## APIs And Data Defined

- Completes the base `DebugBlockId` enum that started before this chunk, with visible tail values for TCC, SPS, TA, TD, LDS, and unused debug block slots through `0xfe`.
- Defines reduced debug block selector enums `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`. These compress the base block map at coarser strides and preserve explicit numeric encodings.
- Defines surface and tiling enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Defines color, depth, format, and compare enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Defines cache/performance/memory controls: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.
- Defines display interrupt/debug/reset selectors: HPD interrupt acknowledge/polarity enums, DP debug enable/input/error/FIFO interrupt enums, `PM_ASSERT_RESET`, DAC/TMDS mux selectors, and soft-reset enums for DACA, audio blocks, DB clock, FMT0-FMT5, MVP, ABM, DVO, DIG A-G FE/BE, DPDBG, and DIGLP A/B FE/BE.
- Defines display controller debug muxes: `GENERICA_STEREOSYNC_SEL`, `GENERICB_STEREOSYNC_SEL`, `DCO_DBG_BLOCK_SEL`, and `DCO_DBG_CLOCK_SEL`.
- Defines DOUT I2C control/arbitration/DDC/EDID/read-request enums for transfer start, soft reset, reset signaling, status reset, DDC line selection, transaction count, debug reference selection, SW priority, queued-go behavior, abort, register-request ownership, ACK cleanup, speed threshold, data/clock drive settings, EDID detect mode, stop-on-NACK behavior, indexed writes, EDID pre-reset, and interrupt type.
- Defines BLNDV blender/video enums for blend mode, stereo type/polarity, feedthrough, alpha mode, multiplied mode, stereo/multiview sampling mode, frame/field alternation, forced next-frame/top polarity, PTI, SuperAA degamma/regamma, underflow interrupt ACK/mask, vertical update locks for DCP graph/surface/cursors/SCL/BLND, debug mux selection, and test-debug write enable.

## Control Flow

There is no runtime control flow in this chunk. The visible C constructs are enum declarations with fixed integer values. Runtime behavior enters indirectly when other code includes this header and writes these constants into hardware register fields, compares decoded field values against them, or uses them as table indices.

The only structural flow is declaration order:

1. The range starts mid-`DebugBlockId` and closes that enum.
2. Debug block selector variants are declared from denser to coarser groupings.
3. Addressing, tiling, format, cache, memory, and performance enums follow.
4. Display-specific interrupt/reset/debug/I2C/blender field enums close the file.

## State And Data Effects

- The chunk itself has no storage, no mutable state, and no side effects.
- The constants define ABI-like numeric encodings for hardware register fields. Their effects appear only through consumers that program DCE 11.0 registers.
- Many enums include reserved or unused values, which are still part of the encoding space and should be preserved because register fields may legally read back such values or require reserved encodings to remain stable.
- Several enums describe binary field states where `0` and `1` have semantic meaning, such as reset assertion, interrupt ACK, mask enable, I2C start, and BLNDV locks.
- Format enums encode packed pixel/data layouts and numeric interpretation; mismatches can affect memory layout, rendering, compression, and image/buffer fetch behavior.

## Dependencies

- The entire header depends on the include guard and earlier declarations in `dce_11_0_enum.h`; this chunk starts inside a previously opened `DebugBlockId` declaration.
- Consumers are expected to be AMDGPU/DCE register definition and programming code under `drivers/gpu/drm/amd`, especially generated register headers that name fields with these enum types or constants.
- Numeric values must match the DCE 11.0 hardware specification and the sibling generated headers for register offsets, masks, and shifts.
- Surface/tiling/format enums depend conceptually on AMD GPU address library and graphics hardware conventions, though no direct include or function dependency is visible in this chunk.
- DOUT I2C and HPD/DP debug enums depend on display connector/DDC/AUX control paths elsewhere in the driver.

## Risks And Invariants

- The chunk boundary is not syntactically independent: line 4750 is inside `DebugBlockId`, whose opening typedef and earlier values are in the previous chunk.
- The file ends at line 6129, so this chunk owns the final `#endif`. Any generated-header merge must preserve that terminator exactly once.
- The main invariant is numeric stability. Renumbering, sorting, deduplicating, or deleting enum members would silently change hardware programming values.
- Reduced debug block enums (`*_BY2`, `*_BY4`, `*_BY8`, `*_BY16`) are not simple aliases of every base enum member; they select stride-specific representatives and reserved positions. Consumers must not assume all base `DebugBlockId` names exist in every reduced enum.
- The format enums contain similarly named but distinct domains, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`. Sharing values by name across domains would be unsafe unless the target register field expects that exact enum family.
- Some values are sparse or intentionally non-contiguous, including `ColorArray`, `PERFMON_COUNTER_MODE_RESERVED = 0xf`, BLNDV stereo sampling modes using even values, and many reserved format entries. Range checks that assume dense encodings would be wrong.
- Several field names encode active operations (`*_SOFT_RESET_1`, `*_ACK_TRUE`, `START_TRANSFER`, `ABORT_CURRENT_TRANSFER`). Accidentally writing these constants can reset blocks, clear interrupts, or abort I2C transfers.
- Spelling artifacts such as `QUATER`, `TRACTION`, double underscores in some DOUT names, and generated reserved labels are part of the public generated token set. Cleanup renames would break source compatibility.

## Unresolved Cross-Chunk References

- The beginning of `DebugBlockId`, including its typedef opening and values before `DBG_BLOCK_ID_TCC7`, is outside this chunk.
- The file prologue, include guard opening, generator provenance, and any earlier enum families are outside this range.
- Actual register fields that consume these enum values are not visible here; they should be checked in sibling DCE 11.0 register/mask/shift headers and display driver code.
- The hardware specification or generator that proves these numeric encodings is not present in this chunk.
- No tests or compile-time assertions in this range verify that enum values match masks, shifts, or valid field widths.

