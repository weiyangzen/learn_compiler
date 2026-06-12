# Research: sources/linux/tools/testing/selftests/kvm/x86/evmcs_smm_controls_test.c

## Purpose
Tests that VMX SMM exit handling validates eVMCS/VMCS12 controls before re-entering nested guest mode on `RSM`.

## Important APIs/Data Structures
Uses `KVM_CAP_HYPERV_ENLIGHTENED_VMCS`, `KVM_CAP_NESTED_STATE`, `KVM_CAP_X86_SMM`, SMRAM setup, `struct hv_enlightened_vmcs`, `setup_smram()`, `inject_smi()`, and `vcpu_nested_state_get()`.

## Control Flow
The L1 guest enables Hyper-V eVMCS, enters VMX operation, loads eVMCS, prepares VMCS, and launches L2. L2 syncs with the host. The host injects SMI, observes the real-mode SMI handler stage, mutates eVMCS pin controls to set `PIN_BASED_VIRTUAL_NMIS` without `PIN_BASED_NMI_EXITING`, forces KVM to copy eVMCS into cached nested state, and resumes. Correct behavior is `KVM_EXIT_SHUTDOWN` from triple fault instead of returning to L2.

## Dependencies
Requires Intel VMX, nested state, eVMCS, and SMM KVM capabilities.

## Integration Points
Combines Hyper-V enlightened VMCS, SMM/SMRAM setup, nested-state save path, VMCS control validation, and shutdown exits.

## Risks
Highly architecture- and capability-specific. It intentionally corrupts nested controls, so any change in validation timing may affect expected shutdown.

## Test/Build Signals
Passes when invalid controls are detected during RSM and KVM exits with shutdown.
