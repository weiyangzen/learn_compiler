# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_apic_access_test.c

## Purpose
This nested VMX test validates L2 launch and resume behavior when APIC-access virtualization is enabled. It checks both a valid memory-backed APIC-access address and an unbacked high GPA that KVM cannot emulate.

## Important APIs/Data Structures
The test uses `struct vmx_pages`, `prepare_virtualize_apic_accesses()`, VMCS controls `CPU_BASED_ACTIVATE_SECONDARY_CONTROLS`, `SECONDARY_EXEC_VIRTUALIZE_APIC_ACCESSES`, and the `APIC_ACCESS_ADDR` VMCS field.

## Control Flow
L1 prepares VMX, sets APIC-access virtualization, syncs the initial APIC access GPA, launches L2, then changes `APIC_ACCESS_ADDR` to an unbacked high GPA and syncs again. Host observes the first sync via I/O and expects `KVM_EXIT_INTERNAL_ERROR` with emulation suberror after the high GPA is used.

## Dependencies
The test requires VMX support and selftest VMX page allocation. It depends on KVM's current inability to handle unbacked APIC-access addresses.

## Integration Points
It integrates VMCS APIC-access configuration, nested VMX execution, and KVM internal error reporting.

## Risks
The unbacked-address behavior is explicitly a KVM limitation rather than architectural behavior. If KVM gains support for the case, the expected result must change.

## Test/Build Signals
Success is initial L2 VMCALL with backed APIC-access page, followed by `KVM_EXIT_INTERNAL_ERROR/KVM_INTERNAL_ERROR_EMULATION` for the high GPA.
