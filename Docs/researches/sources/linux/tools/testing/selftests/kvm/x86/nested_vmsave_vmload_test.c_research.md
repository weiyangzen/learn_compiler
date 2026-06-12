# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_vmsave_vmload_test.c

## Purpose
Tests nested SVM VMSAVE/VMLOAD intercepts and the virtual VMLOAD/VMSAVE GPA interpretation controlled by `SVM_MISC2_ENABLE_V_VMLOAD_VMSAVE`.

## Important APIs/Data Structures
Uses SVM-only helpers, `INTERCEPT_VMSAVE`, `INTERCEPT_VMLOAD`, `SVM_MISC2_ENABLE_V_VMLOAD_VMSAVE`, `MSR_KERNEL_GS_BASE`, two test VMCB pages, and nested TDP mapping.

## Control Flow
L1 first enables VMSAVE/VMLOAD intercepts and confirms both instructions exit whether virtual VMSAVE/VMLOAD is disabled or enabled. It then clears intercepts. With virtual mode disabled, L2's VMSAVE/VMLOAD GPA is interpreted as L1 GPA and uses VMCB0. With virtual mode enabled, the same L2 GPA is translated through NPT to VMCB1. Host inspects the selected VMCB's `kernel_gs_base`, changes it to `0xbbbb`, and the guest verifies VMLOAD consumed that change.

## Dependencies
Requires SVM, NPT, and `X86_FEATURE_V_VMSAVE_VMLOAD`.

## Integration Points
Covers nested SVM instruction intercepts, NPT GPA translation, VMCB save area semantics, and host inspection of guest-owned VMCB pages.

## Risks
Highly AMD-specific. Correctness relies on aliasing one L2 GPA to a different L1 GPA through NPT.

## Test/Build Signals
Passes when both VMCB selection cases and intercept cases match expectations.
