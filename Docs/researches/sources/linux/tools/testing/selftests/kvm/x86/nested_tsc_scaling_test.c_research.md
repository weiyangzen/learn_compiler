# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_tsc_scaling_test.c

## Purpose
Verifies nested TSC scaling when L1's TSC is scaled down by KVM and L2's TSC is scaled up by L1.

## Important APIs/Data Structures
Uses `KVM_CAP_TSC_CONTROL`, `KVM_GET_TSC_KHZ`, `KVM_SET_TSC_KHZ`, VMX `TSC_MULTIPLIER` and `TSC_OFFSET`, SVM `MSR_AMD64_TSC_RATIO`, and ucall commands for sleep/check.

## Control Flow
Host measures approximate L0 TSC frequency, creates L1, randomly chooses a scale-down factor from 2 to 10, and sets L1 TSC KHz accordingly. L1 measures its own TSC frequency, configures L2 TSC scaling (VMX multiplier or SVM ratio), launches L2, and measures again after L2 exits. L2 measures its TSC. Host sleeps on request and compares L1 to L0/factor and L2 to L1*4 within 1%.

## Dependencies
Requires VMX or SVM, TSC control capability, and TSC-based host clocksource.

## Integration Points
Exercises KVM vCPU TSC frequency control, nested VMX/SVM TSC scaling, and guest/host timing ucalls.

## Risks
Sleep-based frequency measurement is approximate. Random L1 factor changes runtime values, though tolerance is fixed.

## Test/Build Signals
Passes when all measured L1 and L2 frequencies fall inside 1% tolerance.
