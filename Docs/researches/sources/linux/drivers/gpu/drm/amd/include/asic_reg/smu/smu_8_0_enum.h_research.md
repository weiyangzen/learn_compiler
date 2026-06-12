# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_8_0_enum.h

## Purpose

`smu_8_0_enum.h` defines symbolic enumeration values used with SMU 8.0 and related AMD GPU register fields. It translates hardware field encodings into named C enum constants for debug block selection, surface layout, tiling, formats, cache/memory policy, performance monitor modes, and memory power-control fields. Like the companion register-address headers, it is a hardware contract header rather than an implementation file.

## Important APIs/Data Structures

The public API is a collection of named `typedef enum` types plus four address-range macros at the end, all protected by `SMU_8_0_ENUM_H`.

Important enum groups include:

- `DebugBlockId` maps a dense set of debug block selectors from `DBG_BLOCK_ID_RESERVED` through graphics, memory, command processor, shader, texture/cache, color/depth, TCP/TCC, TA/TD, and LDS block IDs. It preserves many `UNUSED` and `RESERVED` slots to keep numeric encodings aligned with hardware.
- `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide coarser selector variants. They compress related debug block IDs for hardware fields that address blocks at wider granularity.
- Surface and address-configuration enums include `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- Rendering and resource format enums include `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Tiling and cache/memory policy enums include `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `GATCL1RequestType`, `TCC_CACHE_POLICIES`, and `MTYPE`.
- Performance and array-shape enums include `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, and `ENUM_NUM_SIMD_PER_CU`.
- Memory power-control enums include `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.
- `CG_SRBM_START_ADDR`, `CG_SRBM_END_ADDR`, `CG_SRBM_DEC0_START_ADDR`, and `CG_SRBM_DEC0_END_ADDR` define register decode ranges associated with the CG/SRBM area.

These enums are not type-safe hardware abstractions by themselves. They are named integer encodings that call sites place into specific register fields using masks and shifts defined elsewhere.

## Control Flow

There is no executable control flow. The file affects compilation by defining enum tags, enum typedef names, and constants. Runtime behavior emerges when driver code writes one of these enum values into a hardware field or compares a decoded field against the enum.

The implied data flow is:

- Driver code chooses a semantic option such as a tiling mode, image format, performance monitor mode, or memory power-control request.
- The enum constant supplies the numeric encoding.
- A separate register field macro or helper inserts the value into the correct bit range.
- Hardware interprets the final register value according to the SMU/GPU register specification.

## Dependencies

The header has no local includes and depends only on standard C enum syntax plus the C preprocessor. It depends semantically on matching register-field definitions in the same ASIC register corpus. For example, an enum such as `ArrayMode` or `PERFMON_COUNTER_MODE` is only correct when used with a field whose specification expects that exact encoding.

The file also depends on the driver selecting the proper ASIC-generation header. Reusing these constants for a different GPU generation can be wrong even when names look familiar.

## Integration Points

The enum values integrate with code that programs graphics, memory, power, and debug registers. Likely consumers include:

- Debug/performance code that selects blocks with `DebugBlockId*` and configures counters with `PERFMON_COUNTER_MODE` or `PERFMON_SPM_MODE`.
- Surface and memory-layout programming code that uses `ArrayMode`, pipe/bank/row configuration enums, tile split/sample split, and `PipeConfig`.
- Resource descriptor or render backend setup code that uses color, depth/stencil, buffer, image, and numeric format enums.
- Cache and request-policy code using `GATCL1RequestType`, `TCC_CACHE_POLICIES`, and `MTYPE`.
- Memory power-management paths using the `MEM_PWR_*` enums to force, disable, or select sleep/shutdown behavior.
- Register decode code that uses the `CG_SRBM_*` range macros to classify address ranges.

## Risks

The key risk is encoding drift. The enum names are only correct if their numeric values match the hardware fields for SMU 8.0. A single shifted value in a format, tiling, debug block, or memory power enum can produce rendering corruption, incorrect debug/perf captures, invalid resource descriptors, or unstable power behavior.

Several names are generic, such as `COLOR_8_8_8_8`, `ARRAY_2D`, `CONFIG_4_BANK`, and `FORCE_LIGHT_SLEEP_REQ`. Because they are unscoped C enum constants, they can collide with other included headers that define the same identifiers. The file relies on the broader AMDGPU register-header ecosystem avoiding incompatible duplicate names in the same translation unit.

Reserved and unused values are intentionally present. Removing or renumbering them would change ABI-like hardware encodings. There is also overlap between similarly named enum families, such as color formats versus surface formats and buffer data formats versus image data formats; consumers must use the family expected by the target register field.

## Test/Build Signals

Build success is the first signal: translation units including this header should compile without enum redefinition or identifier collision errors. Static validation can check that the include guard is intact and that enum values remain numeric constants in the documented order.

Behavioral signals come from higher-level driver tests or hardware bring-up:

- Surface creation, rendering, depth/stencil, texture, and buffer tests exercise the format and tiling enums.
- Performance monitor and debug capture tests exercise `DebugBlockId*`, counter mode, and SPM mode encodings.
- Power-management tests exercise memory power-control values and should watch for sleep/shutdown misprogramming.
- Address decode or register access tests can validate the `CG_SRBM_*` range macros.

There is no meaningful standalone unit test for this header because it contains no functions. Regressions usually appear as compile failures, incorrect packed register values, graphics corruption, failed perf/debug capture, or ASIC-specific power-management faults.
