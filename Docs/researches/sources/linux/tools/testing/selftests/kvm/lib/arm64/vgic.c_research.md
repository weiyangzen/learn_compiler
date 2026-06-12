# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/vgic.c

## Purpose
This file provides host-side ARM64 VGIC and ITS setup helpers for KVM selftests. It creates VGICv3/ITS KVM devices, maps their guest MMIO regions, initializes them, and exposes host-side IRQ injection and state-poking helpers.

## Important APIs/data structures
Public APIs include `kvm_supports_vgic_v3()`, `__vgic_v3_setup()`, `__vgic_v3_init()`, `vgic_v3_setup()`, `_kvm_irq_set_level_info()`, `kvm_irq_set_level_info()`, `_kvm_arm_irq_line()`, `kvm_arm_irq_line()`, `kvm_irq_write_ispendr()`, `kvm_irq_write_isactiver()`, and `vgic_its_setup()`. It uses KVM device attribute groups for VGIC address, control, IRQ count, level info, distributor registers, redistributor registers, and ITS address/control.

## Control flow
Support probing creates a barebones VM and tests `KVM_DEV_TYPE_ARM_VGIC_V3`. `__vgic_v3_setup()` creates the VGIC device, sets IRQ count, programs distributor and redistributor-region addresses, and identity maps those regions into the guest. `vgic_v3_setup()` additionally verifies the requested vCPU count matches created vCPUs and initializes the device. IRQ helpers translate ARM INTIDs to KVM IRQ_LINE encoding or manipulate VGIC register attributes directly. `vgic_its_setup()` creates and initializes the ITS device and maps its MMIO region.

## Dependencies
The file depends on ARM KVM device UAPI, GIC address/size constants, `kvm_util` device-attribute helpers, and VM virtual mapping helpers.

## Integration points
ARM64 `processor.c` uses `__vgic_v3_setup()` and `__vgic_v3_init()` for default irqchip creation/finalization. Guest-side GIC code relies on the mapped MMIO regions established here.

## Risks
`vgic_poke_irq()` currently only supports private interrupts for vCPU 0. Callers must create all vCPUs before `vgic_v3_setup()`. Address constants must not conflict with other guest mappings.

## Test/build signals
Passing setup means KVM device creation and attribute programming ioctls succeed. Runtime IRQ tests validate line injection, pending/active register writes, and guest acknowledgement paths.
