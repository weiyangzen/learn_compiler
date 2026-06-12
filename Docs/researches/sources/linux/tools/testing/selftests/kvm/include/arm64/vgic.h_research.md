# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/vgic.h

## Purpose
Declares ARM Generic Interrupt Controller helpers for KVM selftests that need an in-kernel VGICv3 or ITS.

## Important APIs/data structures
`REDIST_REGION_ATTR_ADDR()` encodes redistributor region attributes; setup helpers include `kvm_supports_vgic_v3()`, `__vgic_v3_setup()`, `vgic_v3_setup()`, `__vgic_v3_init()`, and `vgic_its_setup()`. IRQ helpers include `kvm_arm_irq_line()`, `kvm_irq_set_level_info()`, `kvm_irq_write_ispendr()`, and `kvm_irq_write_isactiver()`.

## Control flow
A test creates a VM and vCPUs, initializes VGIC device state, then injects or toggles interrupt lines through device attributes or KVM IRQ-line APIs.

## Dependencies
Includes `linux/kvm.h` and `kvm_util.h`; relies on ARM KVM device attributes and IRQ constants.

## Integration points
Used by ARM interrupt, timer, and irqchip tests; complements common `vm_create_irqchip()` behavior where explicit VGIC control is required.

## Risks
Private interrupts require a vCPU argument while shared interrupts do not. Redistributor attribute encoding is compact and sensitive to address/count/index errors.

## Test/build signals
Requires VGICv3 support on the host; skip or setup failure indicates missing KVM device capability.
