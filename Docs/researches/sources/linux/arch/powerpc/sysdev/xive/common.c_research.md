# Research: sources/linux/arch/powerpc/sysdev/xive/common.c

## Purpose
This file is the shared XIVE interrupt-controller core for powerpc. It owns Linux-facing interrupt flow for XIVE sources regardless of backend, including queue scanning, source EOI/masking, IRQ domain setup, SMP IPI plumbing, per-CPU queue lifecycle, debug exposure, and handoff to backend-specific operations through `struct xive_ops`.

## Important APIs/data structures
- `struct xive_ops *xive_ops`: backend vtable selected by native or sPAPR initialization. Core paths call `populate_irq_data`, `configure_irq`, `setup_queue`, `update_pending`, `get_ipi`, `put_ipi`, and optional debug/setup hooks.
- `struct xive_cpu` from `xive-internal.h`: per-CPU state carrying queue descriptors, pending-priority bitmap, cached CPPR, and IPI state.
- `struct xive_q`: queue ring state used by `xive_read_eq()` and `xive_scan_interrupts()`, with `qpage`, `idx`, `toggle`, `count`, and `pending_count`.
- `struct xive_irq_data`: per-interrupt software state attached to each Linux virq, including ESB mappings, trigger/EOI pages, target CPU, flags, and saved/stale P-state tracking.
- Exported/global state:
  - `bool __xive_enabled`
  - `void __iomem *xive_tima`
  - `u32 xive_tima_offset`
  - `xive_core_init()`
  - `xive_queue_page_alloc()`
  - `xive_shutdown()`
- IRQ chip interfaces:
  - `xive_irq_chip` for device interrupts
  - `xive_ipi_chip` for per-CPU IPIs
- IRQ domain interfaces:
  - `xive_irq_domain_ops`
  - `xive_ipi_irq_domain_ops`

## Control flow
- Initialization:
  - `xive_core_init()` stores TIMA/backend parameters, installs `ppc_md.get_irq = xive_get_irq`, creates the default IRQ domain, allocates boot-CPU queue state via `xive_prepare_cpu()`, then enables the CPU with `xive_setup_cpu()`.
  - `xive_prepare_cpu()` allocates `struct xive_cpu`, lets the backend prefill it, and ensures the active queue exists.
- Interrupt receive path:
  - `xive_get_irq()` asks the backend to perform an acknowledge cycle via `update_pending()`, then calls `xive_scan_interrupts()` to consume the highest-priority pending EQ entry.
  - `xive_scan_interrupts()` walks `pending_prio`, peeks/consumes queue entries via `xive_read_eq()`, repairs queue accounting when queues become empty, and writes CPPR back to TIMA if the best pending priority changed.
- EOI path:
  - `xive_irq_eoi()` EOIs the source unless disabled/passed-through/flagged `NO_EOI`, clears saved P-state, then peeks queues with `xive_do_queue_eoi()` and requests external-interrupt replay if more work is pending.
  - `xive_do_source_eoi()` selects StoreEOI, LSI load-EOI, or PQ clear/retrigger semantics depending on source flags.
- Mask/unmask/retrigger:
  - `xive_do_source_set_mask()` uses ESB state transitions to preserve pending level/edge state across masking.
  - `xive_irq_retrigger()` forces PQ=`11` then EOIs for MSI resend.
- Affinity/routing:
  - `xive_pick_irq_target()` chooses a queue target, preferring CPUs whose `chip_id` matches the source chip and whose queue accounting says capacity remains.
  - `xive_irq_startup()` programs backend routing and unmasks the source.
  - `xive_irq_shutdown()` masks the source, reprograms hardware to `XIVE_BAD_IRQ`, and defers queue-account decrement to empty-queue observation.
  - `xive_irq_set_vcpu_affinity()` transitions interrupts into or out of KVM passthrough mode while preserving pending state.
- SMP/IPI lifecycle:
  - `xive_init_ipis()` creates a dedicated IPI IRQ domain with one logical IPI per NUMA node.
  - `xive_setup_cpu_ipi()` obtains backend IPI hardware, populates `ipi_data`, configures it to the CPU queue, and unmasks it.
  - `xive_cleanup_cpu_ipi()` masks/deconfigures backend IPI state without `iounmap()` because it can run from unsafe contexts like kexec IPIs.
- CPU hotplug/teardown:
  - `xive_smp_disable_cpu()` migrates interrupts away, disables CPPR, flushes stale queued interrupts with resend/EOI logic, then re-enables CPPR.
  - `xive_teardown_cpu()` disables interrupt flow, calls optional backend teardown, destroys IPI state, and frees queue resources.

## Dependencies
- Linux IRQ core: `irq_domain`, `irq_chip`, descriptors, affinity masks, `handle_fasteoi_irq`, `handle_percpu_irq`.
- PowerPC low-level interfaces: TIMA MMIO registers from `asm/xive-regs.h`, `ppc_md.get_irq`, `smp_ops->cause_ipi`, CPU topology helpers, and `force_external_irq_replay()`.
- Backend-specific implementations through `xive_ops`, supplied by `native.c` or `spapr.c`.
- Optional facilities:
  - `CONFIG_SMP` for IPI and hotplug support
  - `CONFIG_XMON` for xmon dump helpers
  - `CONFIG_DEBUG_FS` / `CONFIG_GENERIC_IRQ_DEBUGFS` for inspection
  - KVM/IRQ forwarding support via `irqd_is_forwarded_to_vcpu()`

## Integration points
- Called from backend init once TIMA mapping and queue priority are known.
- Provides exported helpers consumed by other XIVE/KVM code:
  - `is_xive_irq()`
  - `xive_cleanup_irq_data()`
  - `xive_core_init()`
  - `xive_queue_page_alloc()`
- Installs the platform interrupt fetch routine and default IRQ domain, so all downstream XIVE-mapped devices rely on this file.
- Debug integration:
  - xmon helpers `xmon_xive_get_irq_config()` and `xmon_xive_get_irq_all()`
  - debugfs files under `xive/`

## Risks
- Queue accounting is intentionally deferred with `pending_count`; mismatches here can strand capacity or overfill queues.
- ESB state tracking relies on `saved_p`/`stale_p`; ordering mistakes could lose edge interrupts or misreport active state.
- Several teardown paths avoid `iounmap()` for safety, so callers must tolerate temporary mappings during crash/kexec flows.
- `xive_irq_domain_alloc()` loops `nr_irqs`, but it clears status on `virq` rather than `virq + i`; that looks easy to overlook during maintenance.
- Affinity fallback can intentionally break requested CPU masks if no target queue has space.
- Queue scanning assumes CPPR ordering invariants from hardware/backend ACK cycles; backend bugs surface as “odd ack CPPR” errors.

## Test/build signals
- Build signals:
  - Compiles under powerpc kernel configs with optional `CONFIG_SMP`, `CONFIG_XMON`, and debugfs permutations.
  - Exposes `machine_arch_initcall(..., xive_core_debug_init)` indirectly through backends.
- Runtime signals:
  - `pr_info` confirms backend name and queue priority during `xive_core_init()`.
  - Debugfs `xive/ipis`, `xive/interrupts`, `xive/eqs/*`, and `store-eoi` expose queue/ESB state.
  - `pr_err`/`WARN_ON` paths flag descriptor loss, invalid targets, and unexpected CPPR/ACK behavior.
