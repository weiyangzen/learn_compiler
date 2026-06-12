# Research: sources/linux/arch/x86/kvm/vmx/hyperv.h

## Purpose
This header is the VMX/Hyper-V interface surface for Enlightened VMCS support. It defines sentinel values and status enums for the enlightened VMCS pointer, provides inline predicates for checking eVMCS state, and conditionally exposes Hyper-V-specific function prototypes when KVM Hyper-V support is enabled.

## Important APIs/Data Structures
- Sentinel macros:
  - `EVMPTR_INVALID`: indicates no valid enlightened VMCS pointer is available.
  - `EVMPTR_MAP_PENDING`: indicates mapping is not yet complete.
- `enum nested_evmptrld_status`: enumerates `EVMPTRLD_DISABLED`, `EVMPTRLD_SUCCEEDED`, `EVMPTRLD_VMFAIL`, and `EVMPTRLD_ERROR`.
- Inline helpers under `CONFIG_KVM_HYPERV`:
  - `evmptr_is_valid(u64 evmptr)`
  - `nested_vmx_is_evmptr12_valid(struct vcpu_vmx *vmx)`
  - `evmptr_is_set(u64 evmptr)`
  - `nested_vmx_is_evmptr12_set(struct vcpu_vmx *vmx)`
  - `nested_vmx_evmcs(struct vcpu_vmx *vmx)`
  - `guest_cpu_cap_has_evmcs(struct kvm_vcpu *vcpu)`
- Prototypes for the Hyper-V/eVMCS implementation functions in `hyperv.c`.
- Stub inline fallbacks when `CONFIG_KVM_HYPERV` is disabled, returning conservative false/NULL values.

## Control Flow
- The file's main control structure is compile-time feature gating with `#ifdef CONFIG_KVM_HYPERV`.
- In the enabled case, helpers perform simple predicate checks on `vmx->nested.hv_evmcs_vmptr`, `vmx->nested.hv_evmcs`, and `vcpu->arch.hyperv_enabled`.
- In the disabled case, all predicates collapse to safe negative results so callers can compile unconditionally without sprinkling their own `#ifdef`s.

## Dependencies
- Includes `<linux/kvm_host.h>`, `"vmcs12.h"`, and `"vmx.h"`.
- Depends on `struct vcpu_vmx`, `struct hv_enlightened_vmcs`, `struct vmcs12`, and KVM vCPU Hyper-V enablement state.
- Function prototypes tie this header to the implementation in `hyperv.c`.

## Integration Points
- Used by nested VMX code to test whether eVMCS is enabled, whether an eVMCS pointer has been set or fully validated, and to retrieve the mapped enlightened VMCS structure.
- The configuration stubs make this header a stable integration layer for callers regardless of whether Hyper-V support is compiled in.
- `guest_cpu_cap_has_evmcs()` bridges CPUID exposure policy with KVM's explicit userspace enablement of eVMCS.

## Risks
- Because callers may rely on the distinction between "set" and "valid", the separate sentinel semantics must remain consistent across the implementation.
- The compile-time stub behavior can hide accidental dependence on Hyper-V support unless runtime testing covers both configurations.
- `guest_cpu_cap_has_evmcs()` encodes policy, not just hardware capability; changing it can alter guest-visible feature exposure.

## Test/Build Signals
- Build signal: the header should compile for both `CONFIG_KVM_HYPERV=y` and `n`, with callers able to use the same API surface in either case.
- Runtime signal: correct behavior is reflected in nested Hyper-V guests seeing eVMCS only when both Hyper-V CPUID exposure and explicit KVM enablement are present.
- No local tests exist; confidence comes from nested Hyper-V/eVMCS execution and feature-probing paths.
