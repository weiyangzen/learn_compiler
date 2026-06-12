# Research: sources/linux/include/linux/platform_data/atmel.h

## Purpose
Provides an Atmel platform power-management helper declaration with a safe fallback when Atmel PM is disabled.

## Important APIs/Data Structures
`at91_suspend_entering_slow_clock()` is declared under `CONFIG_ATMEL_PM`; otherwise an inline stub returns `0`.

## Control Flow
Callers can query whether suspend is entering slow-clock mode without wrapping every call in configuration guards.

## Dependencies
No includes are present.

## Integration Points
Used by Atmel/AT91 platform code and drivers needing suspend clock-mode awareness.

## Risks
The fallback return value `0` means non-Atmel-PM builds always report not entering slow clock. Callers must treat this as a configuration-dependent signal.

## Test/Build Signals
Compile with and without `CONFIG_ATMEL_PM`. Runtime suspend tests should confirm slow-clock state reporting on supported Atmel platforms.
