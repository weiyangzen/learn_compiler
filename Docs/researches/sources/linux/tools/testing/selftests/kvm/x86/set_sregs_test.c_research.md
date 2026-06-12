# Research: sources/linux/tools/testing/selftests/kvm/x86/set_sregs_test.c

## Purpose
This file tests `KVM_SET_SREGS` validation for APIC base, CR0, and CR4. It is a regression guard for invalid `IA32_APIC_BASE` values and unsupported control-register bits.

## Important APIs/Data Structures
The main structure is `struct kvm_sregs`. Helpers use `_vcpu_sregs_set()`, `vcpu_sregs_get()`, guest CPUID feature checks, and CR feature masks such as `X86_CR4_OSXSAVE`, `X86_CR4_PKE`, `X86_CR0_NW`, and `X86_CR0_PG`.

## Control Flow
`main()` first creates a barebones VM without setting guest CPUID and verifies only always-allowed CR4 bits can be set. It then creates a normal VM, attempts invalid and valid APIC base values, computes supported CR4 bits from KVM CPU features, and calls `test_cr_bits()`. `test_cr_bits()` sets supported state, validates CPUID side effects for OSXSAVE/OSPKE, then tries unsupported/reserved bits and illegal CR0 combinations.

## Dependencies
The test depends on KVM selftest processor feature helpers and the x86 architectural constraints for control registers and APIC base.

## Integration Points
It integrates sregs validation with CPUID exposure, especially dynamic OSXSAVE and OSPKE bits. It also tests KVM's guarantee that failed `KVM_SET_SREGS` does not mutate vCPU state.

## Risks
Feature gating must match KVM's supported guest CPUID model, not just host hardware. Incorrectly adding a CR4 bit to the allowed mask can hide validation regressions.

## Test/Build Signals
Success requires valid CR/APIC values to set and invalid values to fail without state mutation. Failures report the rejected or accepted bit value directly.
