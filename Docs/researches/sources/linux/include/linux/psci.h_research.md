# Research: sources/linux/include/linux/psci.h

## Purpose
Declares the generic PSCI interface used by ARM-family kernel code for firmware-mediated CPU and system power management.

## Important APIs/Data Structures
Exposes PSCI operation tables, version helpers, CPU suspend/on/off integration points, system reset/off entry points, and related availability checks as declared by this header.

## Control Flow
Callers use the exported PSCI function pointers or helper routines after firmware discovery has populated the PSCI operations. Unsupported configurations compile through stubs or unavailable operations depending on the declarations selected.

## Dependencies
Ties into ARM firmware calling conventions, CPU idle/hotplug flows, and platform reset/poweroff code through included kernel and UAPI PSCI definitions.

## Integration Points
Integrates architecture boot code, SMP bring-up, CPU idle states, suspend/resume, and system reset paths with firmware.

## Risks
PSCI calls cross into firmware and require exact function IDs, calling convention, and version handling. Misinterpreting feature availability can fail CPU hotplug or power transitions.

## Test/Build Signals
Build on PSCI and non-PSCI ARM configurations. Runtime signals include successful CPU on/off, suspend, and reset behavior through firmware-backed platforms.
