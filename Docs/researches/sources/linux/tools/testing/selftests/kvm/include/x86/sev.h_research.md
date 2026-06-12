# Research: sources/linux/tools/testing/selftests/kvm/include/x86/sev.h

## Purpose
Declares helpers and constants for AMD SEV, SEV-ES, and SEV-SNP guest creation and launch in KVM selftests.

## Important APIs/data structures
SEV guest-state enum, policy bits, `is_sev_snp_vm()`, `is_sev_es_vm()`, `is_sev_vm()`, launch helpers, `vm_sev_create_with_one_vcpu()`, `vm_sev_launch()`, `snp_default_policy()`, SEV ioctl wrappers, init helpers, `vmgexit()`, encrypted memory registration, and launch update helpers.

## Control flow
Tests create a SEV-family VM, initialize firmware/KVM state, launch-update memory, measure/finish launch, then run guests with encrypted/protected memory attributes.

## Dependencies
Includes PSP-SEV UAPI, `kvm_util.h`, `svm_util.h`, and `processor.h`.

## Integration points
Extends common VM creation and memory helpers with confidential-computing setup.

## Risks
`KVM_MEMORY_ENCRYPT_OP` wrapper works around awkward ioctl ABI; wrong policy bits or memory registration order can fail launch. SNP policy depends on SMT state.

## Test/build signals
Requires SEV-capable host and device; runtime launch and measurement calls validate firmware/KVM support.
