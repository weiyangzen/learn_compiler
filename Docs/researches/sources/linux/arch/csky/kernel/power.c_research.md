# Research: sources/linux/arch/csky/kernel/power.c

## Purpose
This implementation file provides the power.c architecture-specific runtime logic for sources/linux/arch/csky/kernel. The visible entry points center on `void`, `EXPORT_SYMBOL`, `machine_power_off`, `machine_halt`, and `machine_restart` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `void`, `EXPORT_SYMBOL`, `machine_power_off`, `machine_halt`, and `machine_restart`. Direct dependencies exposed in the file include `linux/reboot.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `void`, `EXPORT_SYMBOL`, `machine_power_off`, `machine_halt`, and `machine_restart` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/reboot.h`.

## Integration Points
`sources/linux/arch/csky/kernel/power.c` integrates upward with generic kernel subsystems through exported routines such as `void`, `EXPORT_SYMBOL`, `machine_power_off`, `machine_halt`, and `machine_restart` and downward with architecture support from `linux/reboot.h`. It is typically selected when the `sources/linux/arch/csky/kernel` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
