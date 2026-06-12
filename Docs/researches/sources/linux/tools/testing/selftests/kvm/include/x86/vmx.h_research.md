# Research: sources/linux/tools/testing/selftests/kvm/include/x86/vmx.h

## Purpose
Defines Intel VMX controls, VMCS field encodings, VMX instruction wrappers, VMX page allocation state, and EPT helpers for nested VMX selftests.

## Important APIs/data structures
VM-execution/entry/exit control masks, `enum vmcs_field`, `struct vmx_msr_entry`, VMX instruction helpers `vmxon()`, `vmxoff()`, `vmclear()`, `vmptrld()`, `vmptrst()`, `vmlaunch()`, `vmresume()`, `vmread()`, `vmwrite()`, `struct vmx_pages`, `union vmx_basic`, `union vmx_ctrl_msr`, and setup helpers for VMX/EPT/APIC virtualization.

## Control flow
Tests prepare VMXON/VMCS/EPT pages, enter VMX operation, load a VMCS, write control and guest/host fields, then launch or resume nested guests.

## Dependencies
Includes x86 processor/MSR context and KVM utility types through consuming headers.

## Integration points
Used by nested VMX tests and eVMCS helpers.

## Risks
VMCS field encodings are ABI-like; wrong controls can cause failed VM-entry. Assembly wrappers report instruction success/failure through flags and must preserve expected host state.

## Test/build signals
Nested VMX tests validate VMXON, VM-entry, VM-exit reasons, EPT mapping, and APIC virtualization setup.
