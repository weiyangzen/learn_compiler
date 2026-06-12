# Research: sources/linux/arch/powerpc/kernel/pmc.c

## Purpose
This file serializes ownership of PowerPC performance monitoring hardware and provides the default PMU interrupt-disabling behavior when no profiler/perf backend has claimed the counters.

## Important APIs/Data Structures
- `perf_irq_t perf_irq`: global callback for PMU interrupts, defaulting to `dummy_perf`.
- `reserve_pmc_hardware(perf_irq_t new_perf_irq)`: exclusive reservation API.
- `release_pmc_hardware()`: release API.
- `power4_enable_pmcs()`: POWER4-specific enable sequence on PPC64.
- `pmc_owner_lock` and `pmc_owner_caller`: ownership tracking and debugging state.
- `dummy_perf(struct pt_regs *regs)`: fallback handler that disables PMU interrupt generation on the current CPU/PMU type.

## Control Flow
- `reserve_pmc_hardware()` takes `pmc_owner_lock`, rejects concurrent reservations with `-EBUSY`, records the caller address for diagnostics, and installs either the provided interrupt handler or `dummy_perf`.
- `release_pmc_hardware()` clears ownership, warns on mismatched release, and restores `dummy_perf`.
- `dummy_perf()` uses architecture/config-specific register sequences to disable PMU interrupt enable bits:
  - Freescale embedded PMR path
  - IBM PMU path on PPC64/Book3S-32
  - generic MMCR0 PMXE clear on other systems.
- `power4_enable_pmcs()` programs `HID0` using the required synchronization sequence documented for POWER4.

## Dependencies
- PowerPC CPU feature tables and SPR/PMR accessors: `cur_cpu_spec`, `mtspr`, `mfspr`, `mtpmr`, `mfpmr`.
- Locking: `DEFINE_RAW_SPINLOCK`.
- PMU type constants from `asm/pmc.h` / `asm/cputable.h`.

## Integration Points
- Perf/profiling backends reserve PMU hardware through `reserve_pmc_hardware()` and install their interrupt callback in `perf_irq`.
- Exception/interrupt handling code elsewhere dispatches PMU interrupts via the global `perf_irq`.

## Risks
- Ownership is global and serialized only by a raw spinlock; misuse by multiple PMU users causes hard reservation failures rather than arbitration.
- The default interrupt handler only disables PMU interrupt sources; if a caller forgets to reserve/install a handler, performance events silently stop instead of being processed.
- Architecture-specific register clearing depends on correct PMU type detection.

## Test/Build Signals
- Build signals: exported reservation/release symbols and a PPC64-only PMC enable helper.
- Runtime signals:
  - warnings about `"PMC hardware busy"` indicate double reservation
  - PMU interrupt storms should stop once `dummy_perf` runs
  - POWER4 systems need the explicit `power4_enable_pmcs()` path to observe working counters.
