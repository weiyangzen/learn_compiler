# Research: sources/linux/tools/testing/selftests/kvm/x86/xss_msr_test.c

## Purpose

This KVM selftest validates KVM handling of the IA32_XSS MSR on x86. It checks that a newly created vCPU exposes a zero initial `MSR_IA32_XSS` value when XSAVES is available, that writing the current zero value succeeds, and that any future support for non-zero values is accompanied by save/restore list coverage.

## Important APIs/Data Structures

- `vm_create_with_one_vcpu()` creates the VM and vCPU used for MSR checks.
- `kvm_cpu_has(X86_FEATURE_XSAVES)` gates the test to hosts supporting XSAVES.
- `vcpu_get_msr()` reads `MSR_IA32_XSS`.
- `vcpu_set_msr()` writes a known-good value and asserts success through the helper.
- `_vcpu_set_msr()` attempts potentially unsupported writes and returns the raw `KVM_SET_MSRS` result.
- `kvm_msr_is_in_save_restore_list()` checks whether `MSR_IA32_XSS` is included in KVM's vCPU migration/save-restore MSR list.

## Control Flow

The test creates a VM with one vCPU and requires XSAVES support. It reads `MSR_IA32_XSS`, asserts that it is zero, and writes the same value back. It then asks whether `MSR_IA32_XSS` is in KVM's save/restore list and iterates over all 64 bit positions, trying to set exactly one bit at a time.

Each `_vcpu_set_msr()` result must be either `0` for failure at the first entry or `1` for one successfully written entry. If any non-zero IA32_XSS value succeeds, the test asserts that the MSR is present in the save/restore list, preserving migration correctness when KVM eventually supports guest supervisor xstate bits.

## Dependencies

The source depends on KVM selftest headers `test_util.h`, `kvm_util.h`, and `vmx.h`, plus `<sys/ioctl.h>` for ioctl-related declarations. It relies on x86 feature detection for `X86_FEATURE_XSAVES` and kernel UAPI behavior for `KVM_SET_MSRS`.

## Integration Points

This file integrates with KVM's x86 MSR access helpers and the common KVM selftest binary framework. Its key kernel contracts are IA32_XSS initialization, set-MSR error reporting, and the MSR save/restore list used by userspace VMMs for vCPU state migration.

## Risks

The test intentionally allows either rejection or future acceptance of non-zero IA32_XSS values, but it requires save/restore list coverage once acceptance exists. Incorrect return value assumptions for batched MSR writes could make the test brittle if helper semantics change. The test is skipped on hosts without XSAVES, so it does not cover older hardware or emulation paths lacking that CPU feature.

## Test/Build Signals

Pass signals are successful VM creation, zero IA32_XSS initialization, successful zero write, and valid results for all 64 single-bit writes. Failures report through `TEST_ASSERT()` with `KVM_IOCTL_ERROR(KVM_SET_MSRS, r)` for invalid raw ioctl results or with the explicit save/restore-list assertion when a non-zero IA32_XSS write succeeds without migration support.
