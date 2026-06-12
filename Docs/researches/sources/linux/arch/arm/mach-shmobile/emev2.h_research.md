# Research: sources/linux/arch/arm/mach-shmobile/emev2.h

## Purpose
This header is a minimal forward declaration for Emma Mobile EV2 SMP support. It exists so machine setup code can reference the EV2-specific `smp_operations` without depending on the implementation file directly.

## Important APIs/Data Structures
Its only exported interface is `extern const struct smp_operations emev2_smp_ops;`. That object defines how Linux prepares and boots secondary CPUs on EMEV2 systems.

## Control Flow
There is no control flow in the file itself. Runtime control flows through whichever machine descriptor assigns `.smp = smp_ops(emev2_smp_ops)`.

## Dependencies
It depends on `smp-emev2.c` actually defining `emev2_smp_ops` and on ARM SMP infrastructure providing `struct smp_operations`.

## Integration Points
`setup-emev2.c` is the direct consumer in this subset, using the declaration in its `DT_MACHINE_START` block. The header keeps the machine descriptor and SMP implementation loosely coupled.

## Risks
The file is structurally simple, so risk is mainly stale declarations if the implementation symbol changes. Because it is a one-symbol interface, mismatch errors would likely appear at link time rather than compile time.

## Test/Build Signals
Build success is the primary signal: `setup-emev2.c` must link against `smp-emev2.c`. Runtime confirmation comes when EMEV2 kernels can prepare and wake secondary CPUs.
