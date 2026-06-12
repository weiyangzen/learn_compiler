# Research: sources/linux/arch/arm/include/asm/cpu.h

## Purpose
Defines the per-CPU architectural identity data stored for ARM CPUs.

## Important APIs/data structures
- `struct cpuinfo_arm` with `cpuid` and, on SMP builds, `loops_per_jiffy`
- `DECLARE_PER_CPU(struct cpuinfo_arm, cpu_data)`

## Control flow
There is no executable logic; the header defines the data shape for per-CPU ARM information.

## Dependencies
Depends on generic per-CPU and CPU core headers.

## Integration points
Consumed by ARM CPU identification, delay calibration, and any code needing fast per-CPU `cpuid` access.

## Risks
Struct layout changes would affect all users of `cpu_data`. The limited field set here reflects an intentionally small architecture-level per-CPU contract.

## Test/build signals
Build signal is successful declaration and use of the `cpu_data` per-CPU object.
