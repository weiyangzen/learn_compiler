# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_apicv_updates_test.c

## Purpose
This nested VMX test validates APICv inhibit/uninhibit updates across xAPIC/x2APIC transitions and nested guest execution. It verifies that APIC ID normalization, virtual interrupt state, and APIC-access page handling remain coherent.

## Important APIs/Data Structures
The test uses `struct vmx_pages`, APIC access virtualization setup, APIC ID/ICR/ISR registers, and VMCS MSR bitmap control. It installs handlers for good and bad IPI vectors and checks `vcpu_get_stat(vcpu, irq_injections)`.

## Control Flow
L1 modifies APIC ID to inhibit APICv, sends and receives an IPI, then launches L2. L2 switches to x2APIC and exits; L1 verifies APICv can be uninhibited and that a bad APIC-access-page ICR write is ignored. L2 later switches back to xAPIC; L1 verifies APICv inhibition and interrupt delivery/EOI still work.

## Dependencies
The test requires VMX, APIC access virtualization setup, xAPIC/x2APIC helpers, and KVM IRQ injection statistics.

## Integration Points
It integrates nested VMX, APICv state transitions, APIC register virtualization, and interrupt injection accounting.

## Risks
Precise IRQ-injection counts are not asserted because KVM can count reinjections. The test only requires at least two injections.

## Test/Build Signals
Success is `UCALL_DONE`, no bad IPI handler invocation, correct ISR/EOI checks, and at least two IRQ injections.
