# Research: sources/linux/include/linux/bcm47xx_wdt.h

## Purpose
This header defines the shared BCM47xx watchdog wrapper used by platform-specific watchdog implementations to expose hardware timer programming through the Linux watchdog framework.

## Important APIs/Data Structures
`struct bcm47xx_wdt` contains function pointers `timer_set` and `timer_set_ms`, a maximum timeout in milliseconds, private driver data, the embedded `struct watchdog_device`, a software timer, and atomic soft tick accounting. `bcm47xx_wdt_get_drvdata()` returns the private driver data.

## Control Flow
A driver fills the function pointers and hardware limits, registers or manages the embedded watchdog device, and may use the software timer to emulate or refresh shorter hardware windows. Consumers can retrieve implementation-specific state through the inline accessor.

## Dependencies
It depends on Linux timers, atomic types through included headers, fixed-width types, and the watchdog class API.

## Integration Points
BCM47xx platform watchdog drivers, hardware timer backends, watchdog core registration, and soft-refresh logic integrate through this structure.

## Risks
Risks include timeout unit confusion between ticks and milliseconds, stale private data, software timer races, and exposing a max timeout inconsistent with hardware.

## Test/Build Signals
Build signals are watchdog-core compatibility and platform config coverage. Runtime signals include correct timeout programming, soft timer refresh behavior, watchdog ping/stop/start tests, and no atomic underflow in soft tick accounting.
