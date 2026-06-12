# Research: sources/linux/arch/x86/kvm/vmx/vmx_onhyperv.c

## Purpose
`vmx_onhyperv.c` contains the VMX-on-Hyper-V specific control sanitization logic for KVM's enlightened VMCS path. Its job is to reconcile KVM's computed VMCS control configuration with the subset of control fields defined by eVMCS version 1, preventing KVM from attempting to use VMX controls that Hyper-V's enlightened structure cannot represent.

## Important APIs/Data Structures
The file exports one substantive function, `evmcs_sanitize_exec_ctrls(struct vmcs_config *vmcs_conf)`. The input structure `struct vmcs_config` is treated as the authoritative set of execution, entry, and exit control masks that KVM intends to use for VMCS programming.

The local macro `evmcs_check_vmcs_conf(field, ctrl)` is the core mechanism. For a given `vmcs_conf` field, it computes `unsupported = vmcs_conf->field & ~EVMCS1_SUPPORTED_<ctrl>`, emits a one-time warning if unsupported bits are present, and then masks the field down to the supported subset. The macro is reused for primary execution controls, pin-based controls, secondary and tertiary execution controls, VM-entry controls, and VM-exit controls.

The file also defines `DEFINE_STATIC_KEY_FALSE(__kvm_is_using_evmcs)`, which provides the global jump-label state that other code uses to fast-path between native VMCS operations and Hyper-V enlightened VMCS operations.

## Control Flow
The control flow is a short linear sanitation pass.

When `evmcs_sanitize_exec_ctrls()` is called, it sequentially checks `cpu_based_exec_ctrl`, `pin_based_exec_ctrl`, `cpu_based_2nd_exec_ctrl`, `cpu_based_3rd_exec_ctrl`, `vmentry_ctrl`, and `vmexit_ctrl`. Each step computes unsupported bits relative to the matching `EVMCS1_SUPPORTED_*` mask. If the result is nonzero, the code logs a one-shot warning through `pr_warn_once()` and mutates the configuration in place to drop the unsupported bits. There is no fallback negotiation logic in this file beyond masking and warning.

The static key definition has no runtime flow in this file by itself, but it is part of the global enable/disable path for enlightened VMCS mode and is consumed by inline accessors in the companion header.

## Dependencies
The file depends on `capabilities.h` for `struct vmcs_config` and on `vmx_onhyperv.h` for the supported eVMCS control masks and related declarations. It also relies on kernel infrastructure for static keys and logging, though those arrive indirectly through included headers.

Semantically, it depends on the `EVMCS1_SUPPORTED_*` mask definitions being kept in sync with the Hyper-V eVMCS layout. If those masks lag hardware or Hyper-V capabilities, this file will either mask off usable controls or fail to warn about newly introduced mismatches.

## Integration Points
This code integrates at the boundary where KVM has already assembled its VMCS control policy but needs to decide whether that policy is representable in Hyper-V's enlightened nested virtualization ABI. It is therefore a gatekeeper between generic VMX capability selection and the alternative VMCS encoding used when running KVM as a Hyper-V guest.

The exported static key symbol integrates with `vmx_onhyperv.h` and `vmx_ops.h`, where `kvm_is_using_evmcs()` selects eVMCS-specific read/write/load paths. The sanitization function integrates with whatever VMX initialization code populates `struct vmcs_config` before nested Hyper-V support is activated.

## Risks
The main risk is silent feature reduction. The function intentionally mutates `vmcs_conf` in place, which means later code sees only the reduced control set. If callers do not separately reason about the consequences, KVM may appear to support a feature on bare metal but quietly disable it under Hyper-V enlightened mode.

A second risk is maintenance drift between VMX capability exposure and eVMCS field coverage. The file explicitly documents the assumption that newly exposed VMX features should already have eVMCS fields. When that assumption breaks, KVM will only warn once and then mask the feature away. That avoids hard failure but can hide incomplete support.

## Test/Build Signals
Build coverage is straightforward: the file should compile when Hyper-V-related VMX code is enabled and provide the static key symbol plus `evmcs_sanitize_exec_ctrls()`. There are no compile-time assertions in this file.

Runtime signals are more meaningful. `pr_warn_once()` is the primary indicator that KVM's VMCS configuration contains bits unsupported by eVMCS v1. Successful execution with no warnings suggests that the active VMX control selection fits within the known Hyper-V enlightened VMCS contract.
