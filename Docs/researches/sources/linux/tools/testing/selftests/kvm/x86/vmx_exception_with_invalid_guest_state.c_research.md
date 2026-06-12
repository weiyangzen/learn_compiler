# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_exception_with_invalid_guest_state.c

## Purpose
This test verifies KVM's handling of queued exceptions when VMX guest state is invalid and unrestricted guest is disabled. It checks that invalid-state emulation failures are reported consistently and do not destabilize KVM when userspace retries.

## Important APIs/Data Structures
The test uses `struct kvm_sregs` with `tr.unusable`, `struct kvm_vcpu_events`, `KVM_EXIT_INTERNAL_ERROR`, and `KVM_INTERNAL_ERROR_EMULATION`. A SIGALRM handler probes pending exceptions and attempts to enter with invalid state.

## Control Flow
The guest loops on `ud2`, with a handler that keeps RIP on the faulting instruction. Host first sets invalid TR state and runs twice, expecting emulation internal errors. It then clears state, arms a timer, and when the signal handler observes a pending exception, it makes guest state invalid and verifies repeated internal-error exits.

## Dependencies
The test requires Intel host CPU behavior and disabled unrestricted guest mode. It uses interval timers, signals, and KVM event/sregs ioctls.

## Integration Points
It integrates exception injection, invalid guest-state detection, userspace signal interruption, and KVM internal-error reporting.

## Risks
The timer path is timing-sensitive and repeatedly rearms until it catches an exception pending window. It is intentionally limited to a specific VMX configuration.

## Test/Build Signals
Success is repeated `KVM_EXIT_INTERNAL_ERROR` exits with emulation suberror. The test skips unless host is Intel and unrestricted guest is disabled.
