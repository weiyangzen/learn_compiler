# Research: sources/linux/drivers/iommu/irq_remapping.c

## Purpose

This file provides the x86 interrupt-remapping orchestration layer. It parses early boot parameters, selects Intel, AMD, or Hyper-V interrupt-remapping backend operations, enables/disables remapping, wires fault handling into CPU hotplug, and exposes common state for IOMMU interrupt remapping.

## Important APIs/Data Structures

- Global state includes `irq_remapping_enabled`, `irq_remap_broken`, `disable_sourceid_checking`, `no_x2apic_optout`, `disable_irq_post`, and `enable_posted_msi`.
- `remap_ops` points to the selected backend `struct irq_remap_ops`.
- Public functions include `irq_remapping_prepare()`, `irq_remapping_enable()`, `irq_remapping_disable()`, `irq_remapping_reenable()`, `irq_remap_enable_fault_handling()`, `irq_remapping_cap()`, `set_irq_remapping_broken()`, and `panic_if_irq_remap()`.
- Early parameters are `nointremap` and `intremap=...`.

## Control Flow

Early boot parsing can disable interrupt remapping, disable source-ID checking, force x2APIC opt-out behavior, disable interrupt posting, or enable posted MSI support when configured. `irq_remapping_prepare()` returns early if remapping is disabled, then probes Intel, AMD, and Hyper-V backends in order and stores the first backend whose `prepare()` succeeds.

`irq_remapping_enable()` calls the selected backend `enable()` callback. If the backend sets `irq_remapping_enabled`, the code replaces `x86_apic_ops.restore` so crash/shutdown paths restore the boot IRQ mode by disconnecting the BSP APIC in a remapping-aware way. Disable and reenable are thin wrappers around optional backend callbacks. Fault handling registers a CPU hotplug dynamic state and invokes the backend fault handler on the current CPU.

## Dependencies

The file depends on x86 APIC, CPU feature, HPET, MSI, PCI, IRQ domain, and backend IOMMU headers. It is only meaningful when x86 interrupt remapping backends are configured, and it uses `cpuhp_setup_state()` for per-CPU fault handling setup.

## Integration Points

Intel VT-d, AMD IOMMU, and Hyper-V IOMMU code provide the concrete `irq_remap_ops`. x86 boot code calls the prepare/enable sequence, IRQ/MSI code can query capabilities with `irq_remapping_cap()`, and panic paths can use `panic_if_irq_remap()` to stop unsafe transitions when remapping is active.

## Risks

The backend selection order is fixed and only one backend can own `remap_ops`. Early parameter parsing is string-prefix based, so option spelling and comma placement matter. The global flags alter security-sensitive interrupt source-ID and posting behavior. Fault handling depends on backend callbacks being safe for CPU hotplug invocation.

## Test/Build Signals

Build coverage requires `CONFIG_IRQ_REMAP` and at least one supported backend. Runtime signals include boot logs showing interrupt remapping enablement, successful x2APIC/MSI operation, working per-CPU fault handling, and correct behavior for `intremap=off`, `nointremap`, `intremap=nosid`, `intremap=nopost`, and posted MSI options.
