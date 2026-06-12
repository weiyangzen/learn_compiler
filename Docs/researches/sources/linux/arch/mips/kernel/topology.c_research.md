# Research: sources/linux/arch/mips/kernel/topology.c

## Purpose
- Registers per-CPU device objects for MIPS CPUs.
- Provides the architecture-side hookup from present CPUs to the generic CPU device model.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(struct cpu, cpu_devices)` stores one `struct cpu` per present CPU.
- `topology_init()` iterates `for_each_present_cpu`, marks CPU0 non-hotpluggable and others hotpluggable, then calls `register_cpu()`.

## Control Flow
- `subsys_initcall(topology_init)` runs after basic CPU presence information is available.
- Each present CPU gets a registered CPU device, with failures logged but not fatal.

## Dependencies
- Depends on CPU masks, generic CPU-device registration, and per-CPU storage.

## Integration Points
- Feeds the sysfs/device-model view of CPUs used by hotplug and topology-aware generic code.

## Risks
- This file assumes `for_each_present_cpu` has been populated correctly by earlier SMP/boot code; if not, sysfs topology will diverge from actual hardware state.

## Test/Build Signals
- `subsys_initcall(topology_init)` is the registration signal.
- Runtime validation is successful creation of CPU devices and absence of `register_cpu` warnings.
