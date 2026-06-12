# Research: sources/linux/sound/soc/amd/include/acp_2_2_enum.h

## Purpose

This header defines generated-style enumeration constants used by ACP 2.2 and related AMD graphics/audio register fields. It provides named values for debug block identifiers, surface formats, tiling modes, endian modes, cache policies, memory type controls, performance monitor modes, and memory power controls. The file is declarative and contains no runtime behavior.

## Important APIs/Data Structures

The main data structures are `typedef enum` declarations. The largest family is `DebugBlockId` plus reduced-index variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`, which map debug block selector values to GPU/SoC block names such as VMC, SDMA, CP, TCP, TCC, TA, TD, and LDS groupings.

Other important enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, address configuration enums such as `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `NumGPUs`, and format enums such as `DepthFormat`, `ZFormat`, `StencilFormat`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`. Power and memory-related selectors include `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow

There is no control flow beyond header inclusion. Consumers use the enumerators as symbolic constants when encoding or decoding hardware register fields described in other register headers.

## Dependencies

The file depends only on the C compiler's enum support and its own include guard. It does not include kernel headers. The numerical values are fixed hardware contract values and must match the register documentation used by the companion ACP headers.

## Integration Points

This file integrates with register field programming wherever fields expect one of these named values instead of an opaque integer. The debug block enums are likely consumed by debug, performance, or indirect register tooling. The surface, tiling, color, and memory enums are broader AMD register vocabulary and may be included alongside ACP generated register headers even when an audio-only driver uses only a subset.

## Risks

Because the enums are hardware encodings, renumbering or deleting values would break binary register programming. Several enum families contain reserved or unused entries; callers must not treat those as valid operational modes without matching hardware documentation. The broad graphics-oriented content in an ACP-named header can invite accidental coupling if consumers assume every enum is relevant to ACP audio operation.

## Test/Build Signals

Primary build signals are successful compilation of headers and consumers. Behavioral validation would come from hardware paths that use specific enum values for debug selection, memory power controls, or register field programming. This file has no executable tests, static assertions, or compile-time range checks.
