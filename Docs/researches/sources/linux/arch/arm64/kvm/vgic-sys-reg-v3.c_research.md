# Research: sources/linux/arch/arm64/kvm/vgic-sys-reg-v3.c

## Purpose
This file exposes the VGICv3 CPU-interface and virtualization control sysregs to userspace through KVM device attributes and shared sysreg-descriptor machinery. It validates/restores guest-visible ICC/ICH register state and hides EL2 virtualization registers unless nested virtualization is enabled.

## Important APIs/data structures
- Per-register get/set helpers:
  `set_gic_ctlr()` / `get_gic_ctlr()`,
  `set_gic_pmr()` / `get_gic_pmr()`,
  `set_gic_bpr0()` / `get_gic_bpr0()`,
  `set_gic_bpr1()` / `get_gic_bpr1()`,
  `set_gic_grpen0()` / `get_gic_grpen0()`,
  `set_gic_grpen1()` / `get_gic_grpen1()`,
  APR helpers for `ICC_AP0R*`/`ICC_AP1R*`,
  generic `ICH_*` register backing-store helpers.
- `el2_visibility()`: returns `REG_HIDDEN` when the vCPU does not have nested virtualization.
- Descriptor table:
  `gic_v3_icc_reg_descs[]`, describing EL1 ICC sysregs plus EL2 ICH/ICC virtualization registers.
- Public entry points:
  `vgic_v3_get_sysreg_table()`,
  `vgic_v3_has_cpu_sysregs_attr()`,
  `vgic_v3_cpu_sysregs_uaccess()`.
- Attribute-to-ID helper:
  `attr_to_id()`.

## Control flow
- Userspace attribute flow:
  `vgic_v3_has_cpu_sysregs_attr()` translates `kvm_device_attr.attr` into an ARM64 sysreg encoding, looks it up in `gic_v3_icc_reg_descs[]`, and rejects hidden/unknown entries.
- Read/write flow:
  `vgic_v3_cpu_sysregs_uaccess()` wraps the attr as a `struct kvm_one_reg` and delegates to generic sysreg userspace helpers.
- Validation flow inside setters:
  `set_gic_ctlr()` checks that priority bits, ID bits, SEIS, and A3V requested by userspace do not exceed host/KVM capability, then pushes CBPR/EOImode into the VMCR representation.
  APR and ICH APR setters reject indices above `vgic_v3_max_apr_idx(vcpu)`.
  SRE/VTR/ICC_SRE_EL2 setters only accept architecturally mandated values.

## Dependencies
- GIC register definitions from `linux/irqchip/arm-gic-v3.h`.
- KVM/VCPU types from `linux/kvm.h`, `linux/kvm_host.h`, `asm/kvm_emulate.h`.
- VGIC internals from `vgic/vgic.h`.
- Shared sysreg abstractions from `sys_regs.h`.

## Integration points
- Called from the VGIC device attribute handling path for `KVM_DEV_ARM_VGIC_GRP_CPU_SYSREGS`.
- Reuses the generic `kvm_sys_reg_{get,set}_user()` path instead of duplicating sysreg marshaling logic.
- Synchronizes with VGIC CPU interface state carried in `struct vgic_cpu` and global virtualization capability in `kvm_vgic_global_state`.

## Risks
- Userspace migration/restore depends on precise validation. If host capability checks are too weak, KVM could accept impossible state and fail later at run time.
- EL2 register visibility is feature-dependent; exposing ICH/ICC EL2 state without nested virtualization would create an invalid guest ABI.
- The file bridges two representations of some state (`ICC_CTLR_EL1` fields vs `ICH_VMCR_EL2` layout), so conversion bugs can be subtle.

## Test/build signals
- Build signal: relies on both VGIC and generic sysreg infrastructure compiling together.
- Userspace API signal: save/restore tools using VGIC CPU sysreg attributes exercise this file directly.
- Runtime signal: mismatches often surface during VGIC migration, nested virtualization setup, or guest interrupt-priority behavior.
