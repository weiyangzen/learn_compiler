# Research: sources/linux/tools/testing/selftests/kvm/x86/aperfmperf_test.c

## Purpose
Tests `KVM_X86_DISABLE_EXITS_APERFMPERF`, verifying that APERF/MPERF MSR reads normally #GP in guests but, after enabling the disable-exits capability before vCPU creation, guest `RDMSR` reads observe host APERF/MPERF values without KVM interception. It also covers nested L2 reads on VMX or SVM hosts.

## Important APIs/Data Structures
Uses `/dev/cpu/<cpu>/msr`, `KVM_CAP_X86_DISABLE_EXITS`, `KVM_X86_DISABLE_EXITS_APERFMPERF`, `MSR_IA32_APERF`, and `MSR_IA32_MPERF`. Nested state is prepared with `vcpu_alloc_svm()`, `vcpu_alloc_vmx()`, `generic_svm_setup()`, `prepare_vmcs()`, and `vmlaunch()`.

## Control Flow
`main()` first confirms APERF/MPERF are unsupported by default through `guest_no_aperfmperf()`. It pins the host thread, opens the matching host MSR device, enables the KVM capability, starts L1 guest code, and checks every guest-reported APERF/MPERF sample lies between two host MSR reads. The guest loops in L1, then enters L2 if nested virtualization exists.

## Dependencies
Depends on x86 KVM selftest helpers, host MSR device access, APERF/MPERF availability, and optional VMX/SVM nested support.

## Integration Points
Exercises the VM-scoped capability path, host MSR passthrough behavior, nested VMX/SVM MSR handling, and ucall synchronization.

## Risks
Requires readable `/dev/cpu/*/msr` and monotonic host APERF/MPERF deltas. Scheduling, CPU migration, or missing nested support can reduce coverage.

## Test/Build Signals
Skip if the disable-exits capability bit is absent. Success is `UCALL_DONE` after all samples satisfy host-before < guest < host-after.
