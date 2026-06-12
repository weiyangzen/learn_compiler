# Research: sources/linux/arch/mips/kernel/smp-mt.c

## Purpose
- Implements SMP bring-up for classic MIPS MT systems where VPEs and TCs are exposed directly.
- Discovers VPE/TC topology and boots secondary VPEs from a single core.

## Important APIs/Data Structures
- `smvp_copy_vpe_config()`, `smvp_vpe_init()`, and `smvp_tc_init()` initialize per-VPE and per-TC hardware state.
- `vsmp_boot_secondary()`, `vsmp_init_secondary()`, `vsmp_smp_finish()`, `vsmp_smp_setup()`, and `vsmp_prepare_cpus()` implement the platform lifecycle.
- `const struct plat_smp_ops vsmp_smp_ops` exports the callbacks to generic SMP code.

## Control Flow
- `vsmp_smp_setup()` disables MT temporarily, reads `mvpconf0`, computes sibling count, initializes all TCs/VPEs, and marks available CPUs.
- `vsmp_boot_secondary()` programs restart PC, SP, GP, TC status, VPE activation, and cache visibility for the idle thread state.
- Secondaries mask/unmask the expected interrupt lines in `vsmp_init_secondary()`, then enable timer interrupts and optional FPU affinity bookkeeping in `vsmp_smp_finish()`.

## Dependencies
- Depends on MIPS MT CP0 register programming, generic MIPS SMP entry code, clock/timer state, and optional MT FPU-affinity support.

## Integration Points
- Plugged into generic `smp.c` via `vsmp_smp_ops`.
- Shares interrupt setup assumptions with GIC-capable and Malta-style systems through `mips_gic_present()` handling.

## Risks
- Assumes a near 1:1 mapping of TC to VPE during boot and binds excess TCs to the last VPE; hardware variants that break this assumption may misboot.
- The code runs with MT and VPE state partially disabled during setup, so interruption or wrong ordering can leave the core in an inconsistent configuration state.

## Test/Build Signals
- Build signal is the exported `vsmp_smp_ops` table.
- Runtime signals are detection logs for available secondary CPUs and successful secondary entry into the online idle loop.
