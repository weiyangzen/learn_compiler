# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_svm_test.c

## Purpose
Tests Hyper-V enlightenments for nested SVM, especially enlightened MSR bitmap behavior and nested direct TLB flush hypercalls.

## Important APIs/Data Structures
Uses `struct svm_test_data`, VMCB Hyper-V enlightenments, VP assist and partition assist pages, `HV_X64_NESTED_DIRECT_FLUSH`, `HVCALL_FLUSH_VIRTUAL_ADDRESS_SPACE`, and SVM MSR bitmap bits.

## Control Flow
L1 guest initializes Hyper-V, VP assist, and generic SVM state, then sets nested flush enlightenment fields. L2 syncs, exits with `vmmcall`, performs RDMSR accesses under changing MSR bitmap state, and issues direct flush hypercalls. L1 checks expected SVM exit codes for VMMCALL, MSR intercepts, clean-field suppression, direct handling by L0, synthetic trap-after-flush, and final VMMCALL.

## Dependencies
Requires AMD SVM and Hyper-V nested direct flush support.

## Integration Points
Connects SVM VMCB control fields, Hyper-V nested enlightenment structures, guest hypercall execution, and ucall stage synchronization.

## Risks
Specific to AMD/SVM. Clean-bit handling and synthetic exit codes are subtle and prone to false failures if ABI fields evolve.

## Test/Build Signals
Passing means stages 1 through 6 are observed and the guest finishes with `UCALL_DONE`.
