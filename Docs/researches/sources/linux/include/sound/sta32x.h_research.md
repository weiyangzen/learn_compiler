# Research: sources/linux/include/sound/sta32x.h

## Purpose
Declares platform configuration constants and data for the STA32x digital amplifier codec, including output mode, channel mapping, and thermal behavior.

## Important APIs/Data Structures
- Structures: `sta32x_platform_data`.
- Key macros/constants include `__LINUX_SND__STA32X_H`, `STA32X_OCFG_2CH`, `STA32X_OCFG_2_1CH`, `STA32X_OCFG_1CH`, `STA32X_OM_CH1`, `STA32X_OM_CH2`, `STA32X_OM_CH3`, `STA32X_THERMAL_ADJUSTMENT_ENABLE`, `STA32X_THERMAL_RECOVERY_ENABLE`.

## Control Flow
The header has declarative flow only: board data, device-tree/ACPI glue, or driver defaults populate the platform-data struct before probe, and the matching codec/platform driver reads those fields while programming registers and audio routes.

## Dependencies
No direct `#include` dependencies are declared; the header relies on includers or primitive C definitions where applicable.

## Integration Points
The integration point is the boundary between board/firmware description and the codec/platform driver probe path. Consumers use the struct fields to select register defaults and routing policy.

## Risks
Platform-data values directly influence codec register programming; wrong defaults can mute paths, invert GPIO polarity, or misconfigure microphone/speaker routing.

## Test/Build Signals
Build coverage is the matching codec or platform driver plus any board files using the platform-data struct. Runtime signals include successful probe, sane register programming, working jack/GPIO/mic/speaker routing, and no missing-field warnings.
