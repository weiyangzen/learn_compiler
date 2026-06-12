# Research: sources/linux/arch/arm64/kvm/vgic/vgic-irqfd.c

## Purpose
This file connects generic KVM IRQ routing and irqfd/MSI injection to the arm64 VGIC backend. It translates routing entries into VGIC SPI or ITS MSI injections and exposes an atomic fast path for irqfd delivery where possible.

## Important APIs/data structures
- Routing/injection helpers:
  `vgic_irqfd_set_irq()`,
  `kvm_set_msi()`,
  `kvm_arch_set_irq_inatomic()`.
- Routing setup helpers:
  `kvm_set_routing_entry()`,
  `kvm_vgic_setup_default_irq_routing()`,
  internal `kvm_populate_msi()`.
- Uses `struct kvm_kernel_irq_routing_entry`, `struct kvm_irq_routing_entry`, and `struct kvm_msi`.

## Control flow
- Userspace routing setup flow:
  `kvm_set_routing_entry()` inspects the requested route type and either:
  installs `vgic_irqfd_set_irq` for `KVM_IRQ_ROUTING_IRQCHIP`,
  or installs `kvm_set_msi` plus MSI payload fields for `KVM_IRQ_ROUTING_MSI`.
- IRQ injection flow:
  `vgic_irqfd_set_irq()` converts an irqchip pin into a guest SPI INTID by adding `VGIC_NR_PRIVATE_IRQS`, validates it, and calls `kvm_vgic_inject_irq()`.
- MSI injection flow:
  `kvm_set_msi()` rejects missing ITS support or deasserted levels, then forwards the MSI payload to `vgic_its_inject_msi()`.
- Atomic fast path:
  `kvm_arch_set_irq_inatomic()` accepts only asserted levels and:
  uses cached ITS translation for MSI when available,
  or injects SPI irqfd routes directly if the VGIC is already initialized,
  otherwise returns `-EWOULDBLOCK`.
- Default routing flow:
  `kvm_vgic_setup_default_irq_routing()` allocates one irqchip route per SPI and installs it with `kvm_set_irq_routing()`.

## Dependencies
- KVM core types from `linux/kvm.h`, `linux/kvm_host.h`.
- Arm VGIC interfaces from `kvm/arm_vgic.h` and local `vgic.h`.
- Optional tracing include `trace/events/kvm.h`.

## Integration points
- Used by generic KVM irqfd and routing infrastructure when the VM has an in-kernel VGIC.
- Depends on VGIC initialization state and ITS presence to decide which delivery mechanisms are valid.
- Default routing setup is invoked from `vgic_init()` so ordinary GSIs map naturally to SPIs.

## Risks
- Atomic injection deliberately supports only a narrow safe subset. Expanding it incorrectly could introduce sleeping or locking in atomic context.
- MSI injection semantics depend on ITS support; returning the wrong error or accepting deassertions would diverge from expected KVM behavior.
- The irqchip-pin-to-SPI mapping assumes pin numbering begins at the SPI space and excludes private IRQs.

## Test/build signals
- Build signal: shared interface surface with generic KVM routing code and VGIC ITS helpers.
- Userspace API signal: irqfd setup, `KVM_SET_GSI_ROUTING`, and MSI injection all hit this file.
- Runtime signal: successful device passthrough or emulated interrupt delivery to guest SPIs/LPIs depends on these injection paths working.
