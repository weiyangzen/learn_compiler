# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_nested_vmcb12_gpa.c

## Purpose
This test verifies KVM nested SVM handling of invalid or unmappable VMCB12 guest physical addresses for `VMRUN`, `VMLOAD`, `VMSAVE`, and nested VM-exit.

## Important APIs/Data Structures
The file uses `KVM_ONE_VCPU_TEST` harness entries, `struct svm_test_data`, `struct kvm_x86_state`, and VMCB12 GPA state in `state->nested.hdr.svm.vmcb_pa`. It computes an unmappable GPA by scanning VM memslots.

## Control Flow
Invalid GPA tests pass `-1ULL` to raw SVM instructions and expect guest `#GP`. Unmappable GPA tests pass an address just beyond all memslots and expect `KVM_EXIT_INTERNAL_ERROR` with emulation suberror. The VM-exit case first enters L2 with a valid VMCB, then overwrites saved nested state with an unmappable VMCB GPA and expects shutdown on the next exit.

## Dependencies
The test requires SVM and the KVM selftest harness. It depends on nested-state save/load support for the VM-exit case.

## Integration Points
It integrates raw SVM instruction emulation, nested VMCB address validation, internal-error reporting, and saved nested-state mutation.

## Risks
The invalid and unmappable cases intentionally expect different failure modes. Treating both as `#GP` or both as internal error would miss ABI distinctions.

## Test/Build Signals
Each harness subtest must observe its expected exit or sync marker. The suite skips without SVM.
