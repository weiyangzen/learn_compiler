# Research: sources/linux/arch/x86/kvm/Kconfig

## Purpose
This file defines the x86 KVM configuration surface: top-level virtualization visibility, x86 KVM core enablement, vendor backends, optional guest features, debug/proving options, and scaling limits.

## Important APIs/data structures
- `menuconfig VIRTUALIZATION`: global menu gate for virtualization-related options.
- Core symbols: `KVM`, `KVM_X86`, `KVM_WERROR`, `KVM_MAX_NR_VCPUS`.
- Vendor symbols: `KVM_INTEL`, `KVM_AMD`.
- Feature toggles: `KVM_SW_PROTECTED_VM`, `KVM_INTEL_TDX`, `KVM_AMD_SEV`, `KVM_IOAPIC`, `KVM_SMM`, `KVM_HYPERV`, `KVM_XEN`, `KVM_PROVE_MMU`, `KVM_INTEL_PROVE_VE`, `X86_SGX_KVM`.
- Select chains pull in many generic KVM capabilities such as MMIO, VFIO integration, IRQ routing, PM notifiers, guest memfd support, and memory-attribute helpers.

## Control flow
- `source "virt/kvm/Kconfig"` imports generic KVM config first.
- The `VIRTUALIZATION` menu gates all subsequent x86 KVM options.
- `KVM_X86` is auto-derived from `KVM` and whether either vendor module is enabled, then selects the generic facilities the x86 backend requires.
- Vendor entries expose Intel VMX and AMD SVM backends, with feature-specific suboptions depending on host capabilities and architecture mode.
- The file ends with `KVM_MAX_NR_VCPUS`, which constrains guest vCPU scaling through Kconfig.

## Dependencies
- Generic KVM config from `virt/kvm/Kconfig`.
- Broad architecture and subsystem symbols including `X86_64`, `X86_LOCAL_APIC`, `IA32_FEAT_CTL`, SGX, TDX host support, PSP/CCP crypto devices, debug settings, and PM support.

## Integration points
- `arch/x86/kvm/Makefile` consumes these symbols to decide which objects are compiled.
- The selected generic symbols shape behavior well outside this directory, including guest memory handling, notifications, VFIO integration, and performance-event support.
- User-visible module names (`kvm`, `kvm-intel`, `kvm-amd`) are documented directly in the help text.

## Risks
- The select graph is dense; enabling one feature can implicitly pull in substantial generic infrastructure.
- Several options are explicitly marked as development/debug-only (`KVM_SW_PROTECTED_VM`, `KVM_PROVE_MMU`, `KVM_INTEL_PROVE_VE`), so production vs validation builds can differ materially.
- Default-`y` confidential-computing options (`KVM_INTEL_TDX`, `KVM_AMD_SEV`) increase the importance of dependency correctness.

## Test/build signals
- Kconfig dependencies and help text are the primary signals here.
- Configuration outcomes are visible in whether `kvm`, `kvm-intel`, and `kvm-amd` modules or built-ins are produced and which optional object groups the Makefile includes.
