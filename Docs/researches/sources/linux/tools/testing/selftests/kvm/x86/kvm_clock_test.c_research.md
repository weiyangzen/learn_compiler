# Research: sources/linux/tools/testing/selftests/kvm/x86/kvm_clock_test.c

## Purpose
Tests userspace adjustment of KVM clock and realtime offset through `KVM_SET_CLOCK`/`KVM_GET_CLOCK`.

## Important APIs/Data Structures
Uses `struct kvm_clock_data`, pvclock structures, `MSR_KVM_SYSTEM_TIME_NEW`, `__pvclock_read_cycles()`, `KVM_CAP_ADJUST_CLOCK`, `KVM_CLOCK_REALTIME`, and `KVM_CLOCK_HOST_TSC`.

## Control Flow
Guest enables pvclock and syncs observed pvclock cycles once per test case. Host iterates through clock bases and realtime offsets, calls `KVM_SET_CLOCK`, samples `KVM_GET_CLOCK` before and after vCPU run, and asserts the guest-observed clock falls within the host-observed range with required flags set.

## Dependencies
Requires realtime clock adjustment support and TSC-based host clocksource.

## Integration Points
Validates pvclock MSR setup, guest pvclock page reads, KVM clock ioctls, and realtime offset handling.

## Risks
Host scheduling delays widen the expected interval but should not violate ordering. Non-TSC clocksources are skipped.

## Test/Build Signals
Passes when all configured clock scenarios produce guest values between pre-run and post-run `KVM_GET_CLOCK`.
