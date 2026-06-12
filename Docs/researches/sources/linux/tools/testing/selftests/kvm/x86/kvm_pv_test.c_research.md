# Research: sources/linux/tools/testing/selftests/kvm/x86/kvm_pv_test.c

## Purpose
Tests enforcement of KVM paravirtual feature CPUID and CPUID behavior of `KVM_FEATURE_PV_UNHALT` when HLT exits are disabled.

## Important APIs/Data Structures
Uses arrays of KVM PV MSRs and hypercalls, `KVM_CAP_ENFORCE_PV_FEATURE_CPUID`, `KVM_CAP_X86_DISABLE_EXITS`, `KVM_X86_DISABLE_EXITS_HLT`, `KVM_CPUID_FEATURES`, and `X86_FEATURE_KVM_PV_UNHALT`.

## Control Flow
The first phase clears the KVM PV feature leaf, enables enforcement, and guest-tests that PV MSRs #GP on read/write and selected hypercalls return `-KVM_ENOSYS`. The host prints current test items from custom ucalls. The second phase verifies PV_UNHALT CPUID can be set normally, then that disabling HLT exits before vCPU creation causes KVM to clear PV_UNHALT except when the KVM signature is deliberately corrupted.

## Dependencies
Requires PV feature enforcement capability; PV_UNHALT subtest additionally requires disable-HLT-exit support.

## Integration Points
Covers KVM PV MSR gating, hypercall dispatch gating, CPUID feature mutation, and VM-scoped disable-exits ABI.

## Risks
PV_UNHALT functional behavior is noted as FIXME; current coverage is CPUID filtering only.

## Test/Build Signals
Passing requires all forbidden PV interfaces to fail as expected and PV_UNHALT filtering checks to match.
