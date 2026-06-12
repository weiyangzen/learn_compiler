# Research: sources/linux/arch/loongarch/kernel/topology.c

## Purpose
Provides the LoongArch CPU hotplug eligibility policy used by the generic topology/CPU hotplug code.

## Important APIs/data structures
- `arch_cpu_is_hotpluggable(int cpu)` returns whether a CPU may be hot-unplugged.

## Control flow
- On hotplug-enabled builds, the function returns false for I/O-master CPUs and true for the rest.

## Dependencies
- CPU topology helpers such as `io_master(cpu)` and generic CPU hotplug code.

## Integration points
- Keeps the generic hotplug framework from removing CPUs that must retain platform I/O-master duties.

## Risks
- Correctness depends entirely on the platform’s `io_master` mapping.

## Test/build signals
- Runtime hotplug attempts against boot/master vs non-master CPUs are the practical validation.
