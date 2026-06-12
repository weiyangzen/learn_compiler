# Research: sources/linux/drivers/media/platform/arm/mali-c55/Makefile

## Purpose
This Makefile defines the component object list for the Mali-C55 ISP driver and links it when `CONFIG_VIDEO_MALI_C55` is enabled.

## Important APIs/Data Structures
- `mali-c55-y` aggregates `mali-c55-capture.o`, `mali-c55-core.o`, `mali-c55-isp.o`, `mali-c55-params.o`, `mali-c55-resizer.o`, `mali-c55-stats.o`, and `mali-c55-tpg.o`.
- `obj-$(CONFIG_VIDEO_MALI_C55) += mali-c55.o` makes the aggregate built-in or modular.

## Control Flow
kbuild compiles each listed object and links them into one `mali-c55.o`. The platform driver entry point comes from `mali-c55-core.o`, while the other objects provide registration helpers and entity implementations referenced from the core file.

## Dependencies
The object list must stay aligned with declarations in `mali-c55-common.h`. Missing any listed object would leave unresolved symbols for entity registration, streaming, parameter, or interrupt helpers.

## Integration Points
- Tied to the Kconfig symbol `CONFIG_VIDEO_MALI_C55`.
- Integrates all media graph entities into one driver module rather than separate modules.

## Risks
- Link order is generally not critical for C symbols, but all source files must compile against a consistent shared header/API set.
- Adding a new entity implementation requires updating both this Makefile and the shared registration flow.

## Test/Build Signals
No build was run for this report. The expected build artifact is `mali-c55.o` or `mali-c55.ko` containing all seven component objects.
