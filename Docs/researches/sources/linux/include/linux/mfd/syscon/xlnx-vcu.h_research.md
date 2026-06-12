# Research: sources/linux/include/linux/mfd/syscon/xlnx-vcu.h

## Purpose
This header defines Xilinx VCU syscon register offsets for encoder/decoder enablement, clocks, frame geometry, color format, status, and gasket setup.

## Important APIs and Data Structures
The dominant symbol family is `VCU_ENC` across 39 lines. Representative macros/constants: `VCU_ECODER_ENABLE`, `VCU_DECODER_ENABLE`, `VCU_MEMORY_DEPTH`, `VCU_ENC_COLOR_DEPTH`, `VCU_ENC_VERTICAL_RANGE`, `VCU_ENC_FRAME_SIZE_X`, `VCU_ENC_FRAME_SIZE_Y`, `VCU_ENC_COLOR_FORMAT`, `VCU_ENC_FPS`, `VCU_MCU_CLK`, `VCU_CORE_CLK`, `VCU_PLL_BYPASS`, `VCU_ENC_CLK`, `VCU_PLL_CLK`, `VCU_ENC_VIDEO_STANDARD`, `VCU_STATUS`, and 13 more. Enums and enum-style groups: none declared in this header.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; device-tree compatible/phandle lookups resolve to the intended regmap.
