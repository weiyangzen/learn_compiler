# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-afe-clk.h

## Purpose
This header exposes MT6797 clock-control functions to the AFE platform driver.

## Important APIs/Data Structures
- `mt6797_init_clock()` resolves platform clocks.
- `mt6797_afe_enable_clock()` enables the clock tree for active AFE access.
- `mt6797_afe_disable_clock()` disables the clock tree on suspend/remove.

## Control Flow
The header defines call boundaries only. The platform driver uses the functions during probe and runtime PM transitions.

## Dependencies
It forward-declares `struct mtk_base_afe` and relies on implementation files for concrete type definitions.

## Integration Points
The header links `mt6797-afe-pcm.c` to `mt6797-afe-clk.c` within the combined platform object.

## Risks
The functions operate on platform-private clock state; callers must initialize `afe->platform_priv` before use and must not call enable/disable before successful init.

## Test/Build Signals
Compilation of the MT6797 platform object validates the prototypes. Runtime signal is successful clock initialization and PM resume/suspend.
