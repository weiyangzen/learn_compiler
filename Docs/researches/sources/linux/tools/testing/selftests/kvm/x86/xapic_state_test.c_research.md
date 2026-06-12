# Research: sources/linux/tools/testing/selftests/kvm/x86/xapic_state_test.c

## Purpose
This test validates xAPIC and x2APIC local APIC state behavior, especially ICR read/write semantics, reserved bits, APIC ID transitions, and read-only x2APIC IDs.

## Important APIs/Data Structures
The file defines `struct xapic_vcpu` with mode and AMD AVIC errata flags. It uses `struct kvm_lapic_state`, `KVM_GET_LAPIC`, `KVM_SET_LAPIC`, `MSR_IA32_APICBASE`, APIC ICR/ICR2/IRR registers, and `KVM_CAP_X2APIC_API`.

## Control Flow
Guest code reads IRR values supplied by the host and writes them into ICR in xAPIC or x2APIC mode. Host loops through many ICR values and validates the resulting LAPIC state with mode-specific reserved-bit behavior. Additional tests switch APIC base between xAPIC and x2APIC to validate APIC_ID formatting and verify x2APIC ID writes are ignored.

## Dependencies
The test depends on APIC helpers, optional AMD AVIC detection, and x2APIC API support for 32-bit IDs.

## Integration Points
It integrates LAPIC state ioctls, guest APIC register accesses, CPUID hiding of x2APIC for xAPIC coverage, and KVM APIC ID ABI.

## Risks
AMD AVIC has known errata for ICR BUSY and ICR2 bits, and the test explicitly accounts for that. Reserved-bit behavior differs between xAPIC and x2APIC, so mode handling must remain precise.

## Test/Build Signals
Success means all ICR patterns round-trip according to expected masks, APIC ID transitions are correct, and x2APIC ID remains read-only.
