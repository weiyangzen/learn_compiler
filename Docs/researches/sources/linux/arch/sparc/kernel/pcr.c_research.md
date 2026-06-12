# Research: sources/linux/arch/sparc/kernel/pcr.c

## Purpose
Provides the generic sparc64 performance-counter register abstraction used by perf, the NMI watchdog, and other PMC consumers. It selects chip-specific `pcr_ops`, manages deferred low-priority work from level-15 interrupts, and negotiates hypervisor performance services on sun4v systems.

## Important APIs/data structures
- `deferred_pcr_work_irq()` and `arch_irq_work_raise()`: bridge from high-PIL performance interrupts to ordinary deferred IRQ work.
- `const struct pcr_ops *pcr_ops`: exported global dispatch table.
- Direct register backends: `direct_pcr_read()`, `direct_pcr_write()`, `direct_pic_read()`, `direct_pic_write()`, `direct_picl_value()`.
- sun4v/chip-specific backends: `n2_pcr_write()`, `n2_picl_value()`, `n4_pcr_read()/write()`, `n4_pic_read()/write()`, `n5_*`, `m7_*`.
- Hypervisor registration helpers: `register_perf_hsvc()`, `unregister_perf_hsvc()`, `setup_sun4v_pcr_ops()`.
- `pcr_arch_init()`: top-level architecture initialization entry.

## Control flow
- `pcr_arch_init()` first registers the appropriate sun4v hypervisor service group when running under a hypervisor.
- It then selects `pcr_ops` based on `tlb_type` and `sun4v_chip_type`:
  - direct register access for cheetah/cheetah_plus,
  - hypervisor-backed or ASI-backed access for Niagara/T-series/M7,
  - no support for spitfire and unknown CPUs.
- Finally it calls `nmi_init()`, which depends on the chosen `pcr_ops`.
- Deferred work flow is separate: PIL-15 performance IRQ paths can schedule lower-priority work via `arch_irq_work_raise()`, which is serviced by `deferred_pcr_work_irq()`.

## Dependencies
- SPARC NMI/softint support, `asm/pcr.h`, `asm/asi.h`, hypervisor helper functions, local CPU clock data, IRQ-work support.

## Integration points
- `perf_event.c` consumes `pcr_ops` for PMU register access.
- NMI watchdog code uses the `nmi_picl_value`, enable, and disable values in the selected ops.
- Exports `pcr_ops` with GPL visibility for other in-arch users.

## Risks
- Platform support is gated by CPU-type detection; unsupported chips simply lose PMU functionality.
- Hypervisor registration failure aborts PMU support on sun4v.
- Register access sequences encode hardware errata workarounds inline, especially for PIC writes.

## Test/build signals
- `pcr_arch_init()` returning success is the critical initialization signal.
- Failure paths log hvapi registration problems.
- There are no direct tests; downstream success is inferred from working perf/NMI watchdog initialization.
