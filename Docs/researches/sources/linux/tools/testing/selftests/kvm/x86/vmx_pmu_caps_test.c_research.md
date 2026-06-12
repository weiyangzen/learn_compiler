# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_pmu_caps_test.c

## Purpose
This test validates KVM handling of `MSR_IA32_PERF_CAPABILITIES` for VMX PMU support. It checks guest write protection, userspace-controlled values, immutable versus fungible bits, LBR behavior, and PDCM/PMU CPUID interactions.

## Important APIs/Data Structures
The key data structure is `union perf_capabilities`, which exposes fields such as LBR format, PEBS format, SMM freeze, full-width write, and perf metrics. The test uses `KVM_ONE_VCPU_TEST` and MSRs `MSR_IA32_PERF_CAPABILITIES` and `MSR_LBR_TOS`.

## Control Flow
`main()` requires PMU and PDCM support, loads host PERF_CAPABILITIES, and runs harness tests. Guest code verifies every attempted WRMSR to PERF_CAPABILITIES causes `#GP`. Host tests validate pre-run writes, post-run immutability, fungible feature toggles, rejection of unsupported immutable bits/formats, LBR disablement when PMU CPUID is cleared, and zero exposure when PDCM is hidden.

## Dependencies
The test depends on enabled KVM PMU, PDCM CPUID, PMU version property, and host feature MSR reporting.

## Integration Points
It integrates CPUID filtering, KVM MSR get/set validation, guest WRMSR exception injection, and LBR MSR availability.

## Risks
Multi-bit LBR and PEBS formats need dedicated iteration to avoid false positives. Host capability differences strongly affect which paths execute.

## Test/Build Signals
Success is all harness subtests passing, with full-width write asserted as always supported. Skips occur if PMU/PDCM/version prerequisites are missing.
