# Research: sources/linux/tools/testing/selftests/kvm/x86/smm_test.c

## Purpose
This file tests KVM System Management Mode support, including SMI injection, RSM handling, save/restore while in SMM, and interaction with nested VMX/SVM execution.

## Important APIs/Data Structures
The test uses `KVM_CAP_X86_SMM`, `setup_smram()`, `inject_smi()`, `vcpu_save_state()`, `vcpu_load_state()`, and nested helpers `vcpu_alloc_svm()`/`vcpu_alloc_vmx()`. The SMI handler is a byte array running in real-address mode and reports a fixed `SMRAM_STAGE` through port I/O.

## Control Flow
`main()` creates one vCPU, installs SMRAM, optionally allocates nested VMX/SVM state, and runs through staged guest syncs. Guest code enables x2APIC, self-sends SMI, optionally enters L2, and syncs at specific stages. The host injects SMI during L2 at stages 8 and 10 and performs state save/recreate/load after most exits.

## Dependencies
The test depends on SMM capability, optional nested-state capability, VMX or SVM hardware for nested coverage, and selftest SMRAM setup helpers.

## Integration Points
It integrates SMM entry/exit with APIC SMI delivery, nested guest execution, and KVM x86 state migration.

## Risks
The SMI handler is intentionally minimal and mode-independent; changing it can break real-mode execution. Save/restore while in SMM and nested execution is a fragile cross-feature area.

## Test/Build Signals
Expected exits are I/O syncs with stage numbers or `SMRAM_STAGE`, ending with `DONE`. Assertion failures indicate wrong SMM stage handling, failed nested execution, or broken state restore.
