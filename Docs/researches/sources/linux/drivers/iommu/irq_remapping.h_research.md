# Research: sources/linux/drivers/iommu/irq_remapping.h

## Purpose

This header defines the private interface shared by x86 interrupt-remapping infrastructure and backend IOMMU drivers. It keeps backend operations and common global flags internal to the IOMMU layer rather than exposing them through public kernel headers.

## Important APIs/Data Structures

- `struct irq_remap_ops` contains backend capability bits and callbacks: `prepare`, `enable`, `disable`, `reenable`, and `enable_faulting`.
- Extern declarations expose common state: `irq_remap_broken`, `disable_sourceid_checking`, `no_x2apic_optout`, `irq_remapping_enabled`, and `disable_irq_post`.
- Backend providers export `intel_irq_remap_ops`, `amd_iommu_irq_ops`, and `hyperv_irq_remap_ops`.
- When `CONFIG_IRQ_REMAP` is absent, `irq_remapping_enabled`, `irq_remap_broken`, and `disable_irq_post` collapse to constant macros.

## Control Flow

There is no executable flow in this header. The main control effect is compile-time: with interrupt remapping enabled it declares the backend contract; without it, it supplies constants that let call sites compile and optimize away remapping paths.

## Dependencies

The header forward-declares IRQ and MSI structures to avoid pulling in heavy headers. It depends on `CONFIG_IRQ_REMAP` to decide whether to expose the real backend interface or stub constants.

## Integration Points

`irq_remapping.c` consumes the backend ops declared here. Intel, AMD, and Hyper-V IOMMU interrupt-remapping implementations define the referenced `irq_remap_ops` objects. Other IOMMU-layer code can read the common flags without depending on backend-specific headers.

## Risks

The fallback macros intentionally report remapping as disabled and interrupt posting as disabled. Code that needs a real variable must only use it under `CONFIG_IRQ_REMAP`. Capability bit assignments must remain consistent with the enum used by `irq_remapping_cap()`.

## Test/Build Signals

Build signals are successful compilation with both `CONFIG_IRQ_REMAP=y` and disabled configurations. Useful checks are that backend objects resolve when enabled and no undefined references remain when disabled.
