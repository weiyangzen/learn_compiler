# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_msrs_test.c

## Purpose
This file tests KVM ownership and validation of VMX-related MSRs, including control MSR fixed bits and `IA32_FEATURE_CONTROL` behavior when CPU features are hidden or exposed.

## Important APIs/Data Structures
The test uses `vcpu_get_msr()`, `vcpu_set_msr()`, `_vcpu_set_msr()`, VMX MSRs such as `MSR_IA32_VMX_BASIC`, `MSR_IA32_VMX_*_CTLS`, `MSR_IA32_VMX_EPT_VPID_CAP`, and `MSR_IA32_FEAT_CTL`. It iterates bitmaps with Linux bitmap helpers.

## Control Flow
`vmx_save_restore_msrs_test()` toggles fixed-0 and fixed-1 bits to verify KVM enforces/tweaks owned bits. `ia32_feature_control_msr_test()` hides and restores CPUID features while toggling associated feature-control bits, then verifies reserved bits fail.

## Dependencies
The test requires VMX and `KVM_CAP_DISABLE_QUIRKS2`. It does not run guest code.

## Integration Points
It integrates vCPU CPUID feature mutation with MSR validation and KVM's VMX control MSR ownership rules.

## Risks
MSR return conventions are subtle: `_vcpu_set_msr()` returning zero is treated as failure to set. Feature-control behavior depends on hidden CPUID feature combinations.

## Test/Build Signals
Success is no assertion during bit toggling and reserved-bit rejection checks. Skips occur without VMX or disable-quirks2 capability.
