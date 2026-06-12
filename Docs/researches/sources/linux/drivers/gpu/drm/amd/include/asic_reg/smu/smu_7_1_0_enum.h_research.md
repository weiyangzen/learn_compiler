# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_0_enum.h

## Purpose

This generated AMDGPU SMU 7.1.0 enumeration header defines numeric constants used to interpret register fields, firmware message IDs, surface/tile encodings, debug-block IDs, data formats, cache policies, and performance-monitor modes. It complements address headers such as `smu_7_1_0_d.h` by describing values that can be written into or read out of fields, rather than where registers are located.

The header is a compile-time ABI between driver code and SMU 7.1.0 hardware documentation. It contains macros and C enum typedefs, but no functions or executable logic.

## Important APIs/Data Structures

The interface is guarded by `SMU_7_1_0_ENUM_H` and consists of preprocessor constants plus typedef enums.

Important macro constants:

- `CG_SRBM_START_ADDR` and `CG_SRBM_END_ADDR` define a clock/SRBM address range.
- `RCU_CCF_*`, `RCU_SAM_*`, `KEYS_CHAIN_ADR`, `SAMU_KEY_SADR`, `SAMU_KEY_EADR`, and `RCU_SMU_*` define reset/control-unit, SAMU, key, and SMU byte/bit sizing constants.
- `SMC_MSG_*` defines firmware command IDs for tests, PHY/DDI lane power, cascade PLL control, x16 power-off, LCLK DPM configuration, cache flushes, VPC accumulator, BAPM, TDC, LPM, HTC, thermal, voltage, TDP, PM control, NBDPM, loadline, reset, and voltage operations.
- `SMC_VERSION_MAJOR`, `SMC_VERSION_MINOR`, `SMC_HEADER_SIZE`, and `ROM_SIGNATURE` define firmware/header identification constants.

Important enum groups:

- Endian, tiling, and address configuration: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Debug block selection: `DebugBlockId`, `DebugBlockId_OLD`, `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Depth/color/render state: `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, and `SurfaceFormat`.
- Buffer/image format encodings: `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Surface addressing and cache/perf state: `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `TCC_CACHE_POLICIES`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray`.

## Control Flow

The header has no runtime control flow. Its practical flow is type/value selection during compilation:

1. Driver or generated register code includes the header.
2. Code chooses a named enum value or `SMC_MSG_*` constant instead of writing raw numeric literals.
3. The selected value is packed into a register field, sent as an SMC command, or used to decode a hardware-reported value.

The SMC message constants are the closest thing to a protocol flow: a caller chooses an `SMC_MSG_*` value, writes optional arguments through mailbox registers defined elsewhere, submits the message, and interprets the response. This header only supplies the message IDs.

## Dependencies

The file has no includes and uses only C enum typedef syntax plus macros. It depends on consumers compiling as C or C-compatible C++ and on AMDGPU generated-register conventions that pair enum names with field definitions in separate headers.

It also has a conceptual dependency on the SMU 7.1.0 address definitions and bitfield definitions: these enum values become meaningful only when associated with the correct register field, firmware mailbox, or hardware table entry.

## Integration Points

The `SMC_MSG_*` values integrate with SMU/SMC firmware mailbox code that submits commands such as power-management enable/disable, reset, voltage control, thermal limits, and DPM configuration.

The tiling, pipe, bank, row, and format enums integrate with graphics memory layout, surface setup, render backend, image/buffer resource descriptors, and address-library style calculations. The debug-block enums integrate with debug/performance infrastructure that selects hardware blocks at different aggregation granularities. The performance-monitor enums integrate with counter programming and streaming-performance-monitor collection. Cache-policy and surface-array enums provide field values for GPU memory and rendering behavior.

## Risks

- Numeric enum values are hardware ABI values. Renumbering, reusing, or translating them through unrelated software enums would corrupt register programming or command submission.
- Similar-looking enums are not interchangeable. For example, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` overlap conceptually but use distinct value domains and reserved slots.
- The debug block families represent different encodings: `DebugBlockId` is not equivalent to `DebugBlockId_OLD`, and the `_BY2`, `_BY4`, `_BY8`, and `_BY16` variants collapse the old block space at different strides.
- Reserved values are intentionally present in several enums. Treating them as valid modes can select unsupported hardware behavior.
- `SMC_MSG_*` values are sparse around reset and voltage commands; code must use named constants rather than assuming a contiguous command table.
- The header does not bind enum values to specific bit widths. Consumers must use matching field masks from companion generated headers to avoid truncation or overflow.

## Test/Build Signals

Build signals are successful compilation of SMU 7.1.0 consumers that reference the typedef enums and message constants. Since no code is executed here, the main compile-time checks are include-guard behavior, enum syntax, and symbol availability.

Runtime signals would come from consumers: accepted SMC firmware messages, correct decode of debug block selections, valid surface and image/buffer programming, sane tiling/address calculations, and functioning perf-counter modes. Hardware errors, command rejection, bad resource descriptors, or invalid performance data would indicate that a consumer used the wrong enum domain or paired values with the wrong register fields.
