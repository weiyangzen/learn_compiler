# Research: sources/linux/arch/arm64/kvm/vgic/vgic-kvm-device.c

## Purpose
This file implements the KVM device API surface for virtual GIC devices. It handles userspace configuration of base addresses, IRQ counts, register access, maintenance IRQ selection, initialization, and model-specific capability probing for VGICv2, VGICv3, and VGICv5.

## Important APIs/data structures
Important entrypoints include:
- Common helpers: `vgic_check_iorange()`, `kvm_vgic_addr()`, `vgic_set_common_attr()`, `vgic_get_common_attr()`
- Device registration: `kvm_register_vgic_device()`
- V2 userspace access: `vgic_v2_parse_attr()`, `vgic_v2_attr_regs_access()`
- V3 userspace access: `vgic_v3_parse_attr()`, `vgic_v3_attr_regs_access()`
- Device ops tables: `kvm_arm_vgic_v2_ops`, `kvm_arm_vgic_v3_ops`, `kvm_arm_vgic_v5_ops`

The code manipulates `struct kvm_device_attr`, `struct vgic_reg_attr`, and `struct vgic_dist` state under KVM-wide locking.

## Control flow
The file divides work into common and model-specific paths:
1. Userspace creates a VGIC KVM device, which selects the model-specific `kvm_device_ops`.
2. Address writes go through `kvm_vgic_addr()`, which validates alignment, size, and model type, then sets distributor/CPU/redistributor bases.
3. Control attributes go through `vgic_set_common_attr()`, which handles IRQ-count sizing, `INIT`, and for v3 `SAVE_PENDING_TABLES`.
4. Register attributes for v2/v3 lock the VM and all vCPUs, ensure the VGIC is initialized when required, then route to model-specific MMIO or sysreg uaccess helpers.

The v3 path has an extra pre-init allowance for a small ID-register subset so userspace can size or feature-configure the VGIC before full initialization.

## Dependencies
This file depends on `vgic.h` core initialization helpers, the v2/v3 MMIO uaccess helpers from `vgic-mmio-v2.c` and `vgic-mmio-v3.c`, redistributor-base management in `vgic-v3.c`, and ITS device registration in `vgic-its.c`. It also uses KVM locking primitives and usercopy helpers.

## Integration points
This is the primary integration point between VMM userspace and the in-kernel VGIC implementation. The device ops tables registered here are consumed by `KVM_CREATE_DEVICE`/`KVM_SET_DEVICE_ATTR`/`KVM_GET_DEVICE_ATTR` flows. Lower-level MMIO and runtime backend code are hidden behind the attr-access helpers invoked here.

## Risks
The locking is intentionally heavy because userspace register access races with running vCPUs and VGIC lazy initialization. Any relaxation would risk state corruption. Another subtle area is model gating: wrong type checks would allow userspace to configure incompatible address types or control attributes on the wrong VGIC model. The pre-init v3 register allowance is narrow on purpose and easy to regress.

## Test/build signals
Build signals include successful registration of all requested KVM device ops and linkage against v2/v3/v5 backends. Runtime signals are successful `KVM_CREATE_DEVICE` and attribute flows from userspace, especially address programming, `INIT`, register state save/restore, and v3 pending-table save requests. No tests live in this file itself.
