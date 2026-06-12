# Research: sources/linux/tools/testing/selftests/kvm/x86/msrs_test.c

## Purpose
Comprehensively tests architectural and KVM-defined MSR get/set behavior, reset values, feature gating, reserved value rejection, vCPU migration/context switching, and optional ONE_REG access.

## Important APIs/Data Structures
Uses `struct kvm_msr`, macros `MSR_TEST*`, global `msrs[]`/`idx`, `KVM_GET_MSR_INDEX_LIST`, `KVM_GET_REG_LIST`, `KVM_{G,S}ET_ONE_REG`, `vcpu_get_msr()`, `vcpu_set_msr()`, and guest safe RDMSR/WRMSR helpers.

## Control Flow
`test_msrs()` builds a table of MSRs, creates three vCPUs, clears feature bits on one vCPU to exercise unsupported paths, and loops over each MSR twice across all vCPUs. The guest reads reset values, writes test values, reports them, and checks unsupported/reserved behavior. Host verifies save/restore list consistency, reads guest-written state, resets via MSR or ONE_REG, and checks KVM-defined register behavior. `main()` repeats with ONE_REG if supported.

## Dependencies
Depends on many x86 CPU feature descriptors, KVM ignore-msrs parameter behavior, and optional ONE_REG capability.

## Integration Points
Covers guest MSR emulation, userspace MSR ioctls, KVM save/restore lists, CPUID feature gating, and cross-vCPU MSR state isolation.

## Risks
Large table can become stale as new MSRs/features appear. `ignore_msrs` forces some negative tests to be skipped.

## Test/Build Signals
Passing requires all guest and host checks across three vCPUs and optional ONE_REG mode to complete without guest aborts.
