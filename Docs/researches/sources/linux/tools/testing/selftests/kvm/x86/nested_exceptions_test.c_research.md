# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_exceptions_test.c

## Purpose
Validates nested exception handling for pending and injected #SS events, including #GP during delivery, #DF morphing, and nested triple fault/shutdown behavior.

## Important APIs/Data Structures
Uses `KVM_CAP_EXCEPTION_PAYLOAD`, `struct kvm_vcpu_events`, #SS/#GP/#DF vectors and error-code constants, VMX exception bitmap, SVM intercept exception bitmap, and `KVM_VCPUEVENT_VALID_PAYLOAD`.

## Control Flow
L1 configures nested VMX or SVM with an empty IDT and varying exception intercepts. Host first lets L2 request #SS, queues it as pending, checks immediate-exit preserves the event, then runs to let L1 intercept #SS. Subsequent host steps inject #SS so delivery causes #GP, then #DF, then triple fault as L1 disables relevant intercepts. Host-side `assert_ucall_vector()` coordinates the requested vector transitions.

## Dependencies
Requires VMX or SVM and exception payload support.

## Integration Points
Exercises KVM_GET/SET_VCPU_EVENTS, nested exception interception, architecture-specific error-code semantics, interruptibility clearing, and triple-fault exit mapping.

## Risks
Intel and AMD differ in #GP error-code external-event bit handling. The test encodes those differences explicitly.

## Test/Build Signals
Passing requires the host-observed vector sequence #SS, #GP, #DF, fake triple fault marker, then done.
