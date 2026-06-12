# Research: sources/linux/include/vdso/clocksource.h

## Purpose
This header defines generic vDSO clock mode values and imports architecture-specific clocksource modes.

## Important APIs/Data Structures
`enum vdso_clock_mode` includes generic states such as none, timens, and max, with architecture additions included from `<asm/vdso/clocksource.h>` when available.

## Control Flow
vDSO time readers examine `vdso_clock.clock_mode` to decide whether fast-path cycle conversion is possible or whether to enter a namespace/slow path.

## Dependencies
It includes `<vdso/limits.h>` and conditionally architecture-specific vDSO clocksource definitions.

## Integration Points
It integrates with `vdso/datapage.h` and `vdso/helpers.h`, especially `vdso_is_timens_clock()`.

## Risks
Clock mode numeric values are shared between kernel-updated VVAR data and user-executed vDSO code. Architecture additions must not collide with generic sentinel values.

## Test/Build Signals
Signals include successful vDSO time calls for supported clock modes and correct fallback behavior for unsupported or time-namespace modes.
