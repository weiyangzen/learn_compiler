# Research: sources/linux/tools/testing/selftests/kvm/include/x86/svm_util.h

## Purpose
Declares higher-level AMD SVM helper routines and data allocation state for nested SVM KVM selftests.

## Important APIs/data structures
`struct svm_test_data` stores VMCB, host save area, MSR bitmap, and NPT addresses in guest virtual, host virtual, and guest physical forms. Helpers include `vmmcall()`, `stgi()`, `clgi()`, `vcpu_alloc_svm()`, `generic_svm_setup()`, `run_guest()`, `kvm_cpu_has_npt()`, `vm_enable_npt()`, and `open_sev_dev_path_or_exit()`.

## Control flow
Tests allocate SVM pages, initialize VMCB state, enter nested guests with `run_guest()`, and use `vmmcall()` to exit from L2 to L1.

## Dependencies
Includes `<asm/svm.h>`, local `svm.h`, and `processor.h`.

## Integration points
Supports nested SVM and SEV-related tests.

## Risks
`vmmcall()` deliberately clobbers most GPRs and seeds RAX/RCX to avoid accidental Hyper-V hypercall interpretation. NPT enablement depends on host CPU/KVM features.

## Test/build signals
Nested SVM tests validate allocation, VMCB setup, NPT, and VMMCALL exits.
