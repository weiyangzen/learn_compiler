# Research: sources/linux/arch/mips/kernel/smp-bmips.c

## Purpose
- Provides Broadcom BMIPS-specific SMP bring-up, IPI, hotplug, reset-vector, and CPU-local setup code.
- Supports multiple BMIPS families with different interrupt and boot mechanisms.

## Important APIs/Data Structures
- Global control state includes `bmips_smp_enabled`, `bmips_booted_mask`, `bmips_cpu_offset`, and reset vector constants.
- `bmips_smp_setup()`, `bmips_prepare_cpus()`, `bmips_boot_secondary()`, `bmips_init_secondary()`, and `bmips_smp_finish()` implement the platform SMP lifecycle.
- Two `plat_smp_ops` instances, `bmips43xx_smp_ops` and `bmips5000_smp_ops`, publish family-specific callbacks.
- `bmips_ebase_setup()`, `bmips_set_reset_vec()`, and `bmips_cpu_setup()` manage exception-vector relocation and CPU feature programming.

## Control Flow
- Early setup detects CPU family, computes logical/physical CPU maps, and installs BMIPS-specific ebase setup.
- CPU0 prepares per-CPU IPI interrupts, then `bmips_boot_secondary()` programs boot stack/GP and chooses warm-restart or cold-boot sequence.
- Secondaries run `bmips_init_secondary()`, then `bmips_smp_finish()` enables timer and software interrupts before entering the generic SMP idle path.
- Hotplug support disables IRQ routing, flushes local TLB/cache state, and uses `play_dead()` plus warm restart vectors for re-entry.

## Dependencies
- Relies heavily on BMIPS CP0 registers, platform CBR/ZSCM accessors, cache/TLB helpers, and generic MIPS SMP entry points.
- Uses generic scheduler IPI handlers and hotplug helpers.

## Integration Points
- Hooks into generic `smp.c` through `plat_smp_ops`.
- Supplies board-level exception base relocation via `board_ebase_setup` and optional NMI setup hooks.
- Exposes `bmips_cpu_setup()` and `bmips_ebase_setup()` for early boot integration beyond SMP.

## Risks
- Reset-vector programming and family-specific CP0 register writes are hardware-fragile; wrong sequencing can strand CPUs or misroute interrupts.
- BMIPS43xx uses a locked shared action-mask scheme for IPIs, so ordering bugs can drop or merge interrupts.
- Hotplug and warm-restart behavior depend on low-level cache/TLB coherency and restart vector correctness.

## Test/Build Signals
- Build-time signal is the presence of two `plat_smp_ops` tables plus exported BMIPS setup functions.
- Runtime signals include successful CPU enumeration, secondary boot logs, working IPIs, and hotplug transitions without hangs.
