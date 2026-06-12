# Research: sources/linux/tools/testing/selftests/kvm/include/x86/evmcs.h

## Purpose
Implements guest-side helpers for Hyper-V Enlightened VMCS testing on x86 nested VMX.

## Important APIs/data structures
`struct hv_enlightened_vmcs`, clean-field masks, `current_evmcs`, `enable_evmcs`, `vcpu_enable_evmcs()`, `evmcs_enable()`, `evmcs_vmptrld()`, `load_evmcs()`, `evmcs_vmptrst()`, `evmcs_vmread()`, `evmcs_vmwrite()`, `evmcs_vmlaunch()`, and `evmcs_vmresume()`.

## Control flow
Tests allocate Hyper-V pages, enable eVMCS, load the enlightened VMCS through the VP assist page, update fields through switch-based VMREAD/VMWRITE emulation, then enter L2 via VMX launch/resume assembly.

## Dependencies
Includes `hyperv.h` and `vmx.h`; relies on VMCS field encodings and VP assist page state.

## Integration points
Connects Hyper-V nested enlightenment tests to the generic VMX helper model.

## Risks
The large switch mappings must stay synchronized with VMCS field encodings. Clean-field bits affect what KVM believes changed; stale bits can hide state updates.

## Test/build signals
Build validates field names; nested Hyper-V/VMX tests validate eVMCS entry, field access, and synthetic exit behavior.
