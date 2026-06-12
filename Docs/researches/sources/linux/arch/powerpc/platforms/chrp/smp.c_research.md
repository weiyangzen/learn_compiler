# Research: sources/linux/arch/powerpc/platforms/chrp/smp.c

## Purpose
Supplies CHRP SMP operations for MPIC-backed systems. It adapts the generic MPIC SMP helpers to the specific CPU kick and timebase-sharing needs of CHRP machines.

## Important APIs/Data Structures
Defines `smp_chrp_kick_cpu()`, `smp_chrp_setup_cpu()`, and the exported `struct smp_ops_t chrp_smp_ops`. The operations table wires in MPIC message passing and RTAS timebase give/take callbacks.

## Control Flow
When selected by `setup.c`, the SMP core uses `chrp_smp_ops` to probe CPUs, kick secondary cores, set up per-CPU interrupt state, and synchronize timebase state. The custom kick path writes the CPU number at `KERNELBASE`, flushes cache state, and leaves the rest to generic secondary-hold startup flow.

## Dependencies
Depends on MPIC SMP helpers, RTAS timebase support, and low-level PowerPC startup conventions around `KERNELBASE`. It is only meaningful when `CONFIG_SMP` and MPIC-backed CHRP hardware are present.

## Integration Points
Installed by `chrp_init_IRQ()` when a CHRP MPIC exists and the board is not a Pegasos without MPIC support. It connects the machine descriptor’s interrupt setup to the generic architecture SMP framework.

## Risks
The CPU kick mechanism is extremely low-level and assumes firmware/startup code watches the handoff location at `KERNELBASE`. If startup conventions differ, secondary CPUs may never leave hold state or may boot with stale data.

## Test/Build Signals
Build signal is simple inclusion under `CONFIG_SMP`. Runtime signal is successful secondary CPU bring-up, working IPI delivery through MPIC, and correct RTAS-assisted timebase synchronization across CHRP CPUs.
