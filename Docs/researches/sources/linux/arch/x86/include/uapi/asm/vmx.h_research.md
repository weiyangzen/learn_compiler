# Research: sources/linux/arch/x86/include/uapi/asm/vmx.h

## Purpose
Defines Intel VMX exit reason codes and abort codes used by x86 virtualization tooling and KVM trace decoders.

## Important APIs/Data Structures
Important constants are `VMX_EXIT_REASONS_FAILED_VMENTRY`, `VMX_EXIT_REASONS_SGX_ENCLAVE_MODE`, the many `EXIT_REASON_*` values, `VMX_EXIT_REASONS`, `VMX_EXIT_REASON_FLAGS`, and `VMX_ABORT_*` codes.

## Control Flow
Declarative only. Consumers map VMX exit values into readable classifications for tracing, diagnostics, or userspace hypervisor logic.

## Dependencies
Standalone UAPI virtualization header also used by `kvm_perf.h` and related tooling.

## Integration Points
Provides the Intel counterpart to `svm.h` in the x86 virtualization exit-code namespace.

## Risks
Numeric mismatches would confuse KVM trace analysis and any tooling that decodes VMX exits or aborts.

## Test/Build Signals
Build signal is successful inclusion by KVM-related tooling. Runtime signal is correct decoding of VMX exits in trace or diagnostic output.
