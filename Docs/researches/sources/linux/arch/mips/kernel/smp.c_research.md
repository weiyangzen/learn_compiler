# Research: sources/linux/arch/mips/kernel/smp.c

## Purpose
- Provides the generic MIPS SMP layer above platform-specific `plat_smp_ops`.
- Manages CPU maps, IPI allocation/dispatch, secondary startup synchronization, and SMP-aware TLB maintenance.

## Important APIs/Data Structures
- Global maps include `__cpu_number_map`, `__cpu_logical_map`, `cpu_sibling_map`, `cpu_core_map`, `cpu_foreign_map`, and `cpu_coherent_mask`.
- `register_smp_ops()`, `mips_smp_send_ipi_single()`, `mips_smp_send_ipi_mask()`, `start_secondary()`, `smp_prepare_cpus()`, `smp_prepare_boot_cpu()`, and `__cpu_up()` are the main orchestration APIs.
- `mips_smp_ipi_allocate()` and `mips_smp_ipi_free()` manage generic IRQ-domain-backed IPIs.
- `flush_tlb_*()` functions implement SMP-aware TLB invalidation strategies.

## Control Flow
- Early boot parses `nosmt`/`smt=` parameters, initializes IPI infrastructure, and records the chosen platform ops.
- `smp_prepare_boot_cpu()` and `smp_prepare_cpus()` seed boot CPU state, topology maps, and platform preparation.
- `start_secondary()` performs per-CPU trap and timer setup, runs platform `init_secondary`, calibrates delay, synchronizes counters, marks the CPU online, and finally calls platform `smp_finish`.
- TLB invalidation helpers choose between global invalidation mechanisms, targeted IPIs, or direct context dropping depending on hardware capabilities and `mm` sharing.

## Dependencies
- Depends on IRQ domains, OF interrupt discovery, CPU hotplug, timer setup, TLB/cache/MMU helpers, and platform `plat_smp_ops`.
- Uses generic scheduler and call-function IPI handlers.

## Integration Points
- Every platform SMP backend plugs in through `mp_ops`.
- Exposes exported CPU topology maps and TLB flush entry points to the rest of the architecture and core MM code.
- Integrates with count-register synchronization via `synchronise_count_slave()` from `sync-r4k.c`.

## Risks
- CPU-map correctness is foundational; bad sibling/core maps distort IPI routing, topology reporting, and TLB shootdown scope.
- IPI allocation depends on IRQ-domain availability and has explicit edge cases for partially configured firmware/device trees.
- TLB flushing has multiple hardware-dependent fast paths, including MMID/global invalidate paths, so subtle CPU capability mistakes can produce stale translations.

## Test/Build Signals
- `early_initcall(mips_smp_ipi_init)` is the main boot-time setup signal.
- Exported symbols and `plat_smp_ops` registration are key link-time integration points.
- Runtime signals include successful CPU online sequencing, working IPIs, and absence of TLB-consistency failures under multi-CPU memory activity.
