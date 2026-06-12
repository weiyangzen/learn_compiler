# Research: sources/linux/arch/loongarch/kernel/cacheinfo.c

## Purpose
Populates per-CPU cache sharing maps from LoongArch cache descriptors so generic cacheinfo can report topology accurately.

## Important APIs/Data Structures
Key types: `cpu_cacheinfo`, `cacheinfo`, `cache_desc`. Key entry points: `cpumask_set_cpu`, `for_each_online_cpu`, `cache_cpumap_setup`.

## Control Flow
Main functions in this unit include `cpumask_set_cpu`, `for_each_online_cpu`, `cache_cpumap_setup`. The main path iterates online CPUs, consults LoongArch cache descriptors, and populates shared CPU masks so generic cacheinfo can report which CPUs share each cache level.

## Dependencies
Direct dependencies visible in this file include `linux/cacheinfo.h`, `linux/topology.h`, `asm/bootinfo.h`, `asm/cpu-info.h`.

## Integration Points
Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
