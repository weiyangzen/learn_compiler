# Research: sources/linux/arch/arm64/include/asm/cpu_ops.h

## Purpose
Defines the callback table for booting, preparing, disabling, and killing CPUs across different arm64 enable methods.

## Important APIs/Data Structures
- Structs: `cpu_operations`.
- Functions and entry points: `init_bootcpu_ops`, `init_cpu_ops`.
- Important macros/constants: `__ASM_CPU_OPS_H`.

## Control Flow
The file models the CPU hotplug and bring-up lifecycle as function pointers: init, prepare, boot, optional postboot, and hot-unplug callbacks when configured.

## Dependencies
- Direct header dependencies: `<linux/init.h>`, `<linux/threads.h>`.
- Configuration gates visible in this file: `CONFIG_HOTPLUG_CPU`.

## Integration Points
Used by PSCI-, spin-table-, or ACPI-backed CPU enable paths to plug into common SMP and hotplug code.

## Risks
The callbacks represent hard state transitions. Wrong sequencing or missing callbacks can strand a CPU half-online or break hotplug.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_HOTPLUG_CPU`, so meaningful coverage depends on building the relevant arm64 configurations.
