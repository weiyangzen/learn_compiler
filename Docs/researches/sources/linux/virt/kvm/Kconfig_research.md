# Research: sources/linux/virt/kvm/Kconfig

## Purpose
Common KVM capability and feature configuration symbols shared across architectures.

## Important APIs/data structures
Defines `KVM_COMMON`, dirty-ring capability symbols, async page fault toggles, IRQ/MSI/VFIO/read-only memory features, guest memfd support, and generic hardware enabling options.

Observed top-level signals: `config KVM_COMMON`, `config HAVE_KVM_PFNCACHE`, `config HAVE_KVM_IRQCHIP`, `config HAVE_KVM_IRQ_ROUTING`, `config HAVE_KVM_DIRTY_RING`.

## Control flow
Architecture Kconfig files select these symbols to enable common KVM code paths and advertise capabilities.

## Dependencies
Depends on broader kernel symbols such as `KVM`, `EVENTFD`, `MMU_NOTIFIER`, `IRQ_BYPASS_MANAGER`, `XARRAY_MULTI`, and architecture selectors.

## Integration points
Controls compilation and behavior of common files such as async page fault, dirty ring, and coalesced MMIO helpers.

## Risks
Incorrect selection can expose unsupported userspace ABI bits or compile common code without architecture support.

## Test/build signals
Architecture KVM builds should select the intended symbols and compile matching common KVM objects.
