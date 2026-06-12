# Research: sources/linux/arch/x86/include/uapi/asm/kvm_perf.h

## Purpose
Provides shared constants used to decode x86 KVM perf trace data, especially around VMX/SVM exit reasons.

## Important APIs/Data Structures
Key items are `DECODE_STR_LEN`, the field-name strings `VCPU_ID`, `KVM_ENTRY_TRACE`, `KVM_EXIT_TRACE`, `KVM_EXIT_REASON`, and the inclusion of `svm.h`, `vmx.h`, and `kvm.h` for exit-code definitions.

## Control Flow
No logic is present. Perf tooling or scripts include this header to map trace fields and decode exit reasons with the architecture-specific exit-code namespaces.

## Dependencies
Depends directly on the adjacent KVM, SVM, and VMX UAPI headers.

## Integration Points
Connects perf tracing/analysis with KVM x86 tracepoint schemas and virtualization exit-reason enumerations.

## Risks
Low direct kernel risk, but naming or decode mismatches can confuse tooling and misattribute exit reasons in performance analysis.

## Test/Build Signals
Build signal is successful include resolution in KVM perf tooling. Runtime signal is readable perf output for KVM entry/exit traces.
