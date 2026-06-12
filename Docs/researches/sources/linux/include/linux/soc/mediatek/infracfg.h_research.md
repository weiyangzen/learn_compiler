# Research: sources/linux/include/linux/soc/mediatek/infracfg.h

## Purpose
Catalogs MediaTek infracfg/topaxi bus-protection, clamp, reset, and miscellaneous register offsets and masks for multiple SoCs, and declares shared bus-protection helpers.

## Important APIs/Data Structures
Macros cover MT8365, MT8195, MT8192, MT8188, MT8186, MT8183, MT8173, MT8167, MT2701, MT7622, and MT6735 protection registers and bit masks. Clamp and SMI LARB reset macros describe media fabric isolation. APIs are `mtk_infracfg_set_bus_protection()` and `mtk_infracfg_clear_bus_protection()`.

## Control Flow
Power-domain or reset code writes SET registers, polls status registers, and writes CLR registers to isolate or reconnect bus paths. The helper functions abstract common set/clear behavior for a regmap and mask.

## Dependencies
Depends on `BIT()`/`GENMASK()` and `struct regmap` in consumers. Values are tied to MediaTek infracfg register maps.

## Integration Points
MediaTek power-domain, multimedia, GPU, connectivity, audio, and display drivers use these masks to safely sequence domain transitions.

## Risks
Offsets and masks are SoC-specific; applying the wrong macro family can isolate the wrong bus or hang transactions. Multi-step masks encode required hardware sequencing.

## Test/Build Signals
Build signals are MediaTek infracfg and power-domain users compiling. Runtime signals include bus-protection acknowledgement, no timeout during transitions, and resumed multimedia/connectivity blocks.
