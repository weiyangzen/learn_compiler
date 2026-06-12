# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/oss_3_0_1_enum.h

## Purpose

`oss_3_0_1_enum.h` is a generated AMD GPU enum-definition header for OSS 3.0.1 register fields and packet-facing encoded values. It gives names to numeric encodings used by interrupt clients, performance monitor selectors, debug block identifiers, tiling modes, surface and buffer formats, cache policies, memory types, performance counter modes, array layouts, and memory power controls. The file has no executable behavior; its role is to make register programming and decoding use named constants that match the hardware specification.

## Important APIs and Data Structures

- Include guard: `OSS_3_0_1_ENUM_H`.
- Interrupt and performance enums:
  - `IH_CLIENT_ID` defines source ID ranges for display, VGA, capture, VIP, ROM, BIF, SAM, SRBM, UVD, VMC, RLC, PDMA, and clock-gating interrupt clients.
  - `IH_PERF_SEL`, `SEM_PERF_SEL`, `SRBM_PERFCOUNT1_SEL`, and `SDMA_PERF_SEL` define selector values for block-specific performance counter muxes.
  - `PERFMON_COUNTER_MODE` and `PERFMON_SPM_MODE` define counter accumulation, active-cycle, sample, dirty, SPM clamp, and test modes.
- Register bus and routing enums:
  - `SYS_GRBM_GFX_INDEX_SEL` and `SRBM_GFX_CNTL_SEL` identify blocks selected through indexed SYS/SRBM control registers.
- Debug enums:
  - `DebugBlockId` maps a wide set of debug blocks and per-instance graphics/cache blocks to IDs.
  - `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide grouped encodings for coarser debug block selection.
- Surface, address, and tiling enums:
  - `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect` describe memory layout and address swizzle encodings.
- Format and pipeline enums:
  - `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT` name data, depth/stencil, image, buffer, export, and numeric format encodings.
- Memory/cache/power enums:
  - `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow

There is no runtime control flow in this header. Preprocessor control flow is limited to the include guard. The implied consumer flow is:

1. Select a register offset from the matching OSS 3.0.1 offset header.
2. Select field masks and shifts from the matching shift/mask header.
3. Use one or more enum constants from this header as field payloads.
4. Compose, write, read back, or decode the register value through AMDGPU register-access helpers.

For decoding paths, the flow is reversed: read a register or event payload, mask and shift the relevant field, then compare the numeric value to one of these enum constants.

## Dependencies

- The header has no C include dependencies and only requires enum support from the C compiler.
- Its constants depend on the OSS 3.0.1 hardware specification. The numeric values are not arbitrary application-level IDs.
- It is intended to be consumed together with `oss_3_0_1_d.h` for register offsets and `oss_3_0_1_sh_mask.h` for bit placement.
- Some enum tags and enumerator names are generic, such as `SurfaceFormat`, `ColorFormat`, `RESERVED0`, and `RESEVERED0`. Consumers must avoid conflicting definitions by relying on include guards and by not redefining similarly named global enums in the same compilation unit.

## Integration Points

- Interrupt handling can use `IH_CLIENT_ID` to classify interrupt source ID ranges and `IH_PERF_SEL` to configure IH performance counters.
- Semaphore and synchronization diagnostics can use `SEM_PERF_SEL` for request, wait, poll-wait, memory-controller, ATC, and XNACK-related counter selection.
- SRBM and system routing code can use `SRBM_PERFCOUNT1_SEL`, `SYS_GRBM_GFX_INDEX_SEL`, and `SRBM_GFX_CNTL_SEL` when selecting blocks for status, control, or performance observation.
- SDMA monitoring can use `SDMA_PERF_SEL` to count ring, IB, memory-controller, semaphore, interrupt, doorbell, context-change, cache, ATC, and L1 events.
- Debug infrastructure can use `DebugBlockId` and its grouped variants for block selection when programming debug snapshot, trigger, or trace registers.
- Display, memory, graphics, and resource setup code can use the tiling, format, array, cache, and memory-type enums when constructing register fields for surfaces, buffers, images, compression, depth/stencil state, and address configuration.
- Power-management code can use the memory power control enums to encode force, disable, and dynamic sleep/shutdown policy fields.

## Risks

- Enum numeric values encode hardware-visible bitfield payloads. Renumbering, sorting, or normalizing them would break register programming even if C compilation still succeeds.
- Several enum families contain reserved values, typo-preserved names, or sparse sequences. These should be preserved as generated because they may reflect documented gaps or compatibility names.
- The file uses C `typedef enum` declarations with global enumerator names. Name collisions are possible if unrelated headers define the same enumerator tokens in the same translation unit.
- Some encodings are closely related but not interchangeable, such as `ColorFormat` versus `SurfaceFormat`, `BUF_DATA_FORMAT` versus `IMG_DATA_FORMAT`, and `BUF_NUM_FORMAT` versus `IMG_NUM_FORMAT`.
- The debug block ID variants are grouped by stride (`BY2`, `BY4`, `BY8`, `BY16`). Accidentally using a grouped selector where the full `DebugBlockId` encoding is required would target the wrong debug block.
- This file does not indicate field widths or shifts. Values must be combined with the correct masks from the companion shift/mask header.

## Test and Build Signals

- Build signal: C translation units including this header should compile cleanly as long as they do not introduce conflicting global enum names.
- Static validation signal: the file contains 70 `typedef enum` blocks and should remain guarded by `OSS_3_0_1_ENUM_H`.
- Driver validation signal: correct operation of interrupt classification, performance counter selection, debug block selection, tiling/address configuration, surface and buffer format setup, and memory power programming on OSS 3.0.1 hardware indicates the encodings remain aligned with the ASIC.
- Regression signal: incorrect event attribution, broken performance counters, invalid debug snapshots, corrupted surface layout, wrong image/buffer interpretation, or memory power-state failures are plausible symptoms of enum drift or misuse.
