# Research: sources/linux/arch/arm64/include/asm/paravirt.h

## Purpose
Exposes the arm64 paravirtual time initialization hook when paravirtualization is enabled, and a no-op fallback otherwise.

## Important APIs/Data Structures
The only interface is `pv_time_init()`.

## Control Flow
At build time, `pv_time_init()` either resolves to a real initialization function under `CONFIG_PARAVIRT` or compiles away as an empty do-while stub.

## Dependencies
Depends on the paravirtualization Kconfig choice and the actual timer implementation elsewhere in the architecture code.

## Integration Points
Called by arm64 early timekeeping setup when running under a paravirtualized environment that supplies clock or timer services.

## Risks
Low local complexity, but if the real implementation contract drifts, timekeeping initialization in guests can fail very early.

## Test/Build Signals
Signals are successful paravirtual guest boots with correct clocksource initialization.
