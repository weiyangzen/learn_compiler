# Research: sources/linux/arch/x86/kvm/kvm-asm-offsets.c

## Purpose
This file generates assembly-visible structure offsets for x86 KVM virtualization backends. It is a build-time helper, not a runtime component.

## Important APIs/data structures
- The only function, `common()`, emits offset definitions through `OFFSET()` and separator markers through `BLANK()`.
- It references `struct vcpu_svm`, `struct kvm_vmcb_info`, `struct svm_cpu_data`, and `struct vcpu_vmx`.
- Generated symbols include offsets for cached register arrays, VMCB pointers, `spec_ctrl`, and VMX/SVM backend-specific fields.

## Control flow
- At build time, the compiler emits raw assembly from this file, and post-processing extracts the `OFFSET()` values.
- The function conditionally emits SVM offsets if `CONFIG_KVM_AMD` is enabled and VMX offsets if `CONFIG_KVM_INTEL` is enabled.
- There is no runtime path; correctness is entirely about matching C structure layout to handwritten assembly expectations.

## Dependencies
- Depends on `linux/kbuild.h` for the offset-generation macros and on the backend headers `vmx/vmx.h` and `svm/svm.h`.

## Integration points
- Consumed by assembly modules in the KVM x86 backend that need exact offsets into C structures.
- Tied directly to backend structure layout changes; any field movement in VMX/SVM code must be reflected by regenerating these offsets during build.

## Risks
- Offset drift silently breaks low-level assembly paths, often catastrophically.
- Because the file is tiny and build-only, regressions are easy to miss if assembly consumers are not exercised.

## Test/build signals
- `#define COMPILE_OFFSETS` marks the special build mode.
- The file’s entire value is in successful build generation; runtime tests do not cover it directly.
- Conditional emission by backend config provides a clear build-matrix signal for Intel vs AMD KVM support.
