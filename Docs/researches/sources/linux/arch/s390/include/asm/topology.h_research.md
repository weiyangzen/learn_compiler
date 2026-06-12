# Research: sources/linux/arch/s390/include/asm/topology.h

## Purpose

Defines CPU topology identifiers, polarization/capacity queries, and scheduler-facing topology hooks for s390.

## Important APIs/Data Structures

- Primary data structures: `struct cpu_topology_s390`.
- Key macros/constants: `_ASM_S390_TOPOLOGY_H`, `topology_physical_package_id(cpu)`, `topology_thread_id(cpu)`, `topology_sibling_cpumask(cpu)`, `topology_core_id(cpu)`, `topology_core_cpumask(cpu)`, `topology_book_id(cpu)`, `topology_book_cpumask(cpu)`, ....
- Callable helpers or declarations: `topology_init_early`, `topology_cpu_init`, `topology_set_cpu_management`, `topology_schedule_update`, `store_topology`, `update_cpu_masks`, ....
- Direct dependencies pulled into the interface: `<linux/cpumask.h>`, `<asm/numa.h>`, `<asm-generic/topology.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/cpumask.h>`, `<asm/numa.h>`, `<asm-generic/topology.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 110 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
