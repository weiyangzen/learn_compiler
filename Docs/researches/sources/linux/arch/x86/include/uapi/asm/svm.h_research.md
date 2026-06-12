# Research: sources/linux/arch/x86/include/uapi/asm/svm.h

## Purpose
Defines AMD SVM/VMCB exit reason codes and VMGEXIT protocol numbers for x86 virtualization UAPI consumers.

## Important APIs/Data Structures
Important constants are the `SVM_EXIT_*` exit reasons, `SVM_VMGEXIT_*` GHCB/SEV-SNP communication codes, `SVM_VMGEXIT_TERM_REASON()`, and `SVM_EXIT_REASONS` tables/macros.

## Control Flow
The header is declarative. KVM tooling, perf decoders, or userspace VMM support code use the numeric exit reasons and VMGEXIT codes to classify guest exits and confidential-computing communication events.

## Dependencies
Standalone UAPI virtualization header that is also included by `kvm_perf.h` and semantically tied to KVM nested/SVM support.

## Integration Points
Provides the architecture-specific AMD virtualization exit namespace shared across tracing, tooling, and KVM interfaces.

## Risks
Exit-reason drift confuses tooling and can break user/kernel agreement around nested-state or confidential guest diagnostics.

## Test/Build Signals
Build signal is inclusion by KVM-related tooling. Runtime signal is correct decoding of SVM exits and VMGEXIT events.
