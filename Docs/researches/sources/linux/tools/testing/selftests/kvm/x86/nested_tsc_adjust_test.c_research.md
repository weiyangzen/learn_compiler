# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_tsc_adjust_test.c

## Purpose
Tests `IA32_TSC_ADJUST` updates when L1 and L2 write `IA32_TSC`, including the unusual case where L2 writes TSC while L1 does not intercept the write.

## Important APIs/Data Structures
Uses `MSR_IA32_TSC`, `MSR_IA32_TSC_ADJUST`, `TSC_ADJUST_VALUE`, `TSC_OFFSET_VALUE`, nested VMX/SVM setup, VMX `TSC_OFFSET`, and SVM `vmcb->control.tsc_offset`.

## Control Flow
L1 first writes TSC backward and checks TSC_ADJUST decreased. It then launches L2 with a large TSC offset. L2 computes L1's TSC view, writes TSC backward again, and checks TSC_ADJUST decreased further. L1 verifies the final adjustment after L2 exits via vmcall/vmmcall. Host prints reported adjustment values and waits for done.

## Dependencies
Requires VMX or SVM nested support and TSC adjust MSR behavior.

## Integration Points
Covers nested TSC offsetting, passthrough WRMSR-to-TSC behavior, TSC_ADJUST accounting, and guest-host ucall reporting.

## Risks
Assumes initial TSC is below the chosen adjustment magnitude. Timing and offset math must keep values in expected ranges.

## Test/Build Signals
Passing means reported TSC_ADJUST values are at or below the expected negative adjustment thresholds.
