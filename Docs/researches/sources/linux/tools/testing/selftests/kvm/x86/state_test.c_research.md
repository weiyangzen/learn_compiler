# Research: sources/linux/tools/testing/selftests/kvm/x86/state_test.c

## Purpose
This is a broad KVM_GET/SET state save/restore test for x86 vCPUs. It covers general register state, XSAVE state, optional nested SVM/VMX state, shadow VMCS behavior, and state restoration into recreated VMs.

## Important APIs/Data Structures
The key structure is `struct kvm_x86_state`, captured by `vcpu_save_state()` and restored through `vcpu_load_state()`. The test also uses `struct kvm_regs`, `struct kvm_cpuid2`, XSAVE buffers, `struct svm_test_data`, `struct vmcb`, and `struct vmx_pages`.

## Control Flow
Guest code first dirties supported XSAVE components, then optionally enters nested SVM or VMX. On every `GUEST_SYNC`, the host saves vCPU state, releases and recreates the VM/vCPU, reloads the state, and verifies register equivalence. Nested VMX paths test launched state and shadow VMCS persistence; nested SVM paths test V_GIF and nRIP handling.

## Dependencies
The file depends on KVM state save/restore helpers, optional `KVM_CAP_NESTED_STATE`, CPU XSAVE features, and optional VMX/SVM hardware. Some MPX instruction bytes are hand-encoded because modern compilers removed direct mnemonic support.

## Integration Points
It integrates KVM vCPU state migration with nested virtualization and XSAVE ABI rules, including loading XSAVE into a dummy vCPU without CPUID and with empty CPUID.

## Risks
This is highly sensitive to xfeature ABI changes and nested state encoding. Off-by-default xfeatures are intentionally out of scope; extending coverage to AMX-like features would require different setup.

## Test/Build Signals
Success means every sync survives save/recreate/load with matching registers and nested checks. Failures appear as guest assertions, nested-state mismatches, or XSAVE load errors.
