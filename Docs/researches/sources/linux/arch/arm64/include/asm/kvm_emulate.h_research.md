# Research: sources/linux/arch/arm64/include/asm/kvm_emulate.h

## Purpose
Collects the inline helpers and function declarations that drive arm64 KVM exception injection, instruction skipping, guest register access, syndrome decoding, and nested-virtualization context classification.

## Important APIs/Data Structures
Important interfaces include exception-type constants, `kvm_inject_*()` helpers, `vcpu_el1_is_32bit()`, `vcpu_reset_hcr()`, register/pstate/PC accessors, privilege and mode helpers, nested-context detectors such as `is_hyp_ctxt()` and `is_nested_ctxt()`, syndrome decoders like `kvm_vcpu_get_esr()`, `kvm_vcpu_dabt_get_rd()`, `kvm_vcpu_trap_get_class()`, and write-fault classification in `kvm_is_write_fault()`.

## Control Flow
The header’s runtime logic sits in many small inline decision points. vCPU reset builds a baseline HCR and conditionally forces TVM trapping on non-FWB CPUs. Register accessors normalize AArch64 and AArch32 views, exception injection helpers route sync/SError/SEA/nested traps, and a long tail of ESR/HPFAR/condition-code decoders feed abort, sysreg, WFx, and nested EL2 emulation paths. The control flow is designed so the main KVM run loop can cheaply ask narrow questions about the current trap without duplicating bitfield logic.

## Dependencies
Depends on generic KVM host types, `asm/esr.h`, `asm/debug-monitors.h`, `asm/kvm_arm.h`, `asm/kvm_hyp.h`, `asm/kvm_nested.h`, `asm/ptrace.h`, CPU capability checks, and virtual-feature probing helpers.

## Integration Points
This header is consumed by most arm64 KVM trap handlers, MMU fault code, sysreg emulation, nested virtualization support, and guest run-loop logic. It is effectively the shared decode layer between raw EL2 fault state and higher-level emulation code.

## Risks
These helpers decide whether faults are writes, translations, permission errors, nested WFx traps, or host-context transitions. Any bug can mis-handle memory faults, inject the wrong exception, or classify nested EL2 state incorrectly, which tends to manifest as guest corruption rather than immediate host crashes.

## Test/Build Signals
Signals include passing KVM selftests for exception injection, nested virtualization, AArch32 guests, and memory-fault handling; successful guest boot across 32-bit and 64-bit modes; and absence of misdecoded syndrome regressions under trap-heavy workloads.
