# Research: sources/linux/drivers/platform/surface/aggregator/bus.h

## Purpose
`bus.h` provides the local registration interface for the optional Surface Aggregator bus. It hides whether bus support is compiled in behind real functions or no-op stubs.

## Important APIs and Data Structures
- `ssam_bus_register()` registers the SSAM bus when `CONFIG_SURFACE_AGGREGATOR_BUS` is enabled.
- `ssam_bus_unregister()` unregisters the SSAM bus when enabled.
- Inline stubs return success or do nothing when bus support is disabled.

## Control Flow
Callers can unconditionally call `ssam_bus_register()` during core init and `ssam_bus_unregister()` during exit. Preprocessor selection determines whether those calls reach `bus.c` or compile away to stubs.

## Dependencies
- Includes `<linux/surface_aggregator/controller.h>`.
- Depends on `CONFIG_SURFACE_AGGREGATOR_BUS`.
- Real implementations are in `bus.c`.

## Integration Points
- `core.c` uses this interface during module initialization and cleanup.
- The aggregator Makefile conditionally links `bus.o`, matching the stub behavior here.

## Risks
- When bus support is disabled, callers see successful registration even though no client bus exists; dependent features must have their own Kconfig dependency on `SURFACE_AGGREGATOR_BUS`.
- This header only covers bus registration, not client-device helper declarations, which live in public SSAM headers.

## Test and Build Signals
- Builds with `CONFIG_SURFACE_AGGREGATOR_BUS=y` should link against `bus.c`.
- Builds with `CONFIG_SURFACE_AGGREGATOR_BUS=n` should still compile `core.c` via the inline stubs.
