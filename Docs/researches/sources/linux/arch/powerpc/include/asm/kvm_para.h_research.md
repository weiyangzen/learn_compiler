# Research: sources/linux/arch/powerpc/include/asm/kvm_para.h

## Purpose
Implements the PowerPC KVM paravirtualization query helpers used by generic code. It wraps guest detection and the architecture-specific hypercall used to discover available KVM paravirtual features.

## Important APIs/Data Structures
Important APIs are `kvm_para_available()`, `kvm_arch_para_features()`, `kvm_arch_para_hints()`, and `kvm_check_and_clear_guest_paused()`. `kvm_arch_para_features()` issues `epapr_hypercall0_1(KVM_HCALL_TOKEN(KVM_HC_FEATURES), &r)` when the guest check passes.

## Control Flow
The runtime flow is short: first decide whether paravirtual support is available by combining `CONFIG_KVM_GUEST` and `is_kvm_guest()`, then optionally perform a single ePAPR hypercall to fetch feature bits, else return zero. Hints and paused-state support are currently stubbed out.

## Dependencies
Dependencies are `kvm_guest.h`, UAPI paravirtual constants, and the ePAPR hypercall calling convention. The implementation also assumes the hypercall returns nonzero on failure and that feature bits fit in the returned register value.

## Integration Points
This header integrates with generic paravirt consumers that want feature discovery without directly embedding KVM guest checks or PowerPC hypercall details.

## Risks
Risk is modest: if guest detection is wrong or the ePAPR hypercall ABI changes, callers will quietly see zero features and may disable optimizations. The permanently false paused-state helper also means users must not assume x86-style semantics exist here.

## Test/Build Signals
Build signals are config-driven and simple. Runtime validation should cover both native and KVM guest kernels, plus a guest environment where the `KVM_HC_FEATURES` hypercall succeeds and one where it fails cleanly.
