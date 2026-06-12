# Research: sources/linux/arch/sh/include/asm/topology.h

## Purpose
Provides SH CPU topology defaults and scheduler topology stubs.

## Important APIs/Data Structures
- Primary callable routines include `cpu_coregroup_mask`.
- Important macros and constants include `_ASM_SH_TOPOLOGY_H`, `cpu_to_node(cpu)`, `cpumask_of_node(node)`, `pcibus_to_node(bus)`, `cpumask_of_pcibus(bus)`, `mc_capable()`, `topology_core_cpumask(cpu)`.
- Direct include dependencies visible in the file are `<asm-generic/topology.h>`.

## Control Flow
- The file's executable flow is concentrated in `cpu_coregroup_mask`, which are the main entry points other SH code reaches.

## Dependencies
- Direct include dependencies are `<asm-generic/topology.h>`.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_NUMA`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- SMP state and bring-up bugs often only appear on multi-core hardware and can hang CPUs before useful logging exists.

## Test/Build Signals
- Build validation includes successful compilation and linkage of entry points such as `cpu_coregroup_mask`.
- File shape signal: this header is 28 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
