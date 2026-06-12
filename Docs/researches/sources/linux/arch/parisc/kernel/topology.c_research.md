# Research: sources/linux/arch/parisc/kernel/topology.c

## Purpose
Builds simple PARISC package/core topology data and registers CPU device objects.

## Important APIs/Data Structures
- Functions: `store_cpu_topology()`, `init_cpu_topology()`.
- Key data structures: `struct cpu_topology`, `struct cpuinfo_parisc`.

## Control Flow
The implementation is organized around store_cpu_topology, init_cpu_topology. Callers enter through those helpers, which then dispatch through local switch/loop logic and architecture-specific kernel APIs rather than maintaining large local object state.

## Dependencies
- Direct header dependencies include `<linux/percpu.h>`, `<linux/sched.h>`, `<linux/sched/topology.h>`, `<linux/cpu.h>`, `<asm/topology.h>`, `<asm/sections.h>`.
- Also depends on nearby PARISC assembly/C code honoring the same register, frame, or symbol conventions.

## Integration Points
- Integrates with neighboring PARISC files through direct symbol references and shared ABI/layout assumptions.

## Risks
- This code depends on exact PARISC register, memory-layout, or firmware assumptions rather than portable kernel defaults.

## Test/Build Signals
- Primary build signal is successful compilation and linkage into the PARISC kernel or vDSO image.
- No dedicated self-tests are defined inside this file; validation is mainly runtime behavior in the architecture paths it serves.
