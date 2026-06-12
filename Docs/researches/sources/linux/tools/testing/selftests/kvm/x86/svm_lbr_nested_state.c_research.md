# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_lbr_nested_state.c

## Purpose
This test verifies nested SVM save/restore handling for Last Branch Record state, both with nested LBR virtualization enabled and disabled. It ensures L1 and L2 branch MSR state is preserved across KVM state migration.

## Important APIs/Data Structures
The file defines `struct lbr_branch` and uses LBR MSRs `MSR_IA32_DEBUGCTLMSR`, `MSR_IA32_LASTBRANCHFROMIP`, and `MSR_IA32_LASTBRANCHTOIP`. Nested behavior is controlled through `vmcb->control.misc_ctl2` and `SVM_MISC2_ENABLE_V_LBR`.

## Control Flow
L1 records a branch and syncs to force host save/restore. L2 records its own branch, syncs to force another save/restore, then exits. L1 syncs again and checks either that L1 MSRs remain intact and L2 state is in the VMCB when LBRV is enabled, or that shared MSRs contain L2 values when disabled.

## Dependencies
The test requires SVM and `kvm_is_lbrv_enabled()`. It depends on the KVM x86 state save/restore helpers and guest MSR access to LBR state.

## Integration Points
It integrates nested SVM VMCB state, LBR MSR virtualization, and VM recreation through `vcpu_save_state()`/`vcpu_load_state()`.

## Risks
The test assumes LBR MSRs record the local dummy branch reliably. Any change in LBR virtualization semantics or debugctl handling can affect expected ownership of MSR versus VMCB values.

## Test/Build Signals
Both disabled and enabled nested LBRV modes must reach `UCALL_DONE`. Failures appear as guest assertions on MSR/VMCB branch values or unexpected ucall exits.
