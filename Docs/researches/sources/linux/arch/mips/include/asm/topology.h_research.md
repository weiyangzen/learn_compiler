# Research: sources/linux/arch/mips/include/asm/topology.h

## Purpose
Maps generic topology queries onto the MIPS CPU topology model. It provides package/core/sibling macros so scheduler and topology users can reason about SMT or multi-core layouts.

## Important APIs/Data Structures
Key structs: `struct cpumask`. Prominent macros/constants: `topology_physical_package_id`, `topology_core_id`, `topology_core_cpumask`, `topology_sibling_cpumask`, `cpu_primary_thread_mask`.

## Control Flow
Compile-time aliasing only. The header forwards generic topology queries to MIPS-provided per-CPU topology state and masks.

## Dependencies
Direct dependencies: `topology.h`, `linux/smp.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by scheduler topology code, CPU hotplug, and any subsystem querying package or sibling relationships.

## Risks
Wrong mappings skew scheduler placement and load balancing rather than causing immediate build failures.

## Test/Build Signals
Build behavior depends on `CONFIG_SMP`. The file is mostly declarative and is centered on exported types rather than callable code paths.
