# Research: sources/linux/arch/powerpc/include/asm/pmc.h

## Purpose
Provides the public interface for reserving PowerPC performance-monitor-counter hardware and for tracking whether PMU state is currently owned by Linux, firmware, or virtualization layers.

## Important APIs/data structures
The header defines `perf_irq_t`, the global callback pointer `perf_irq`, the reservation API `reserve_pmc_hardware()`/`release_pmc_hardware()`, and counter enable entry points `ppc_enable_pmcs()` plus `power4_enable_pmcs()`. On 64-bit Book3S systems it also exposes `ppc_set_pmu_inuse()` and, when HV KVM is possible, `ppc_get_pmu_inuse()`.

## Control flow
PMU users reserve hardware by installing a performance interrupt handler, enable counters, and later release ownership. On Book3S 64-bit systems, `ppc_set_pmu_inuse()` propagates PMU-in-use state into `lppaca` for LPAR firmware paths and into the PACA for HV/KVM-visible tracking.

## Dependencies
The interface depends on `struct pt_regs` from `asm/ptrace.h`, and on `lppaca`, PACA, and firmware feature checks when `CONFIG_PPC_BOOK3S_64` is enabled. Behavior is heavily config-gated across pSeries, HV KVM, and non-64-bit builds.

## Integration points
This is consumed by perf, oprofile-style PMU drivers, and low-level interrupt code that must coordinate PMC ownership with firmware and virtualization. The inline state setters tie the PMU contract directly into pSeries LPAR and KVM Book3S HV bookkeeping.

## Risks
Ownership tracking diverges by platform: some builds update only PACA, some also update `lppaca`, and non-64-bit builds reduce the API to no-ops. Mismanaging reservation or forgetting to clear in-use state can break perf interrupts, guest/host coordination, or firmware expectations.

## Test/build signals
Build signals come from Book3S 64-bit, pSeries, KVM HV, and non-64-bit kernel configurations all compiling the guarded paths. Runtime signals include successful PMC reservation, interrupt delivery through `perf_irq`, and correct PMU ownership transitions during perf workloads and guest execution.
