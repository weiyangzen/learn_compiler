# Research: sources/linux/tools/testing/selftests/kvm/x86/tsc_msrs_test.c

## Purpose
This test verifies KVM semantics for `MSR_IA32_TSC` and `MSR_IA32_TSC_ADJUST`, including interactions between guest writes, host writes, and the host-side TSC offset.

## Important APIs/Data Structures
The file uses `vcpu_get_msr()`, `vcpu_set_msr()`, guest `rdmsr()`/`wrmsr()`, and kselftest result reporting. Constants such as `UNITY`, `HOST_ADJUST`, and `GUEST_STEP` round values to avoid real TSC drift noise.

## Control Flow
Guest code walks through staged writes to TSC and TSC_ADJUST and syncs with the host. The host mirrors each stage, validating visible MSR values before and after guest runs, and explicitly sets host-side TSC and TSC_ADJUST values.

## Dependencies
The test depends on KVM x86 TSC MSR support and stable-enough timing for rounded comparisons.

## Integration Points
It integrates guest MSR emulation, host `KVM_SET_MSRS`, and kselftest staged result output.

## Risks
The rounding avoids most timing races but hides sub-`UNITY` differences. The test assumes the intended KVM ABI distinction between guest writes and host offset writes remains stable.

## Test/Build Signals
There are five planned kselftest stages. A passing run reports all stages passed and exits through `ksft_finished()`.
