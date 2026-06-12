# Research: sources/linux/tools/testing/selftests/kvm/x86/recalc_apic_map_test.c

## Purpose
This test stresses edge cases and race windows in `kvm_recalculate_apic_map()`. It attempts to expose APIC map bugs by racing LAPIC state updates with APIC base toggling across the maximum selftest vCPU count.

## Important APIs/Data Structures
The key objects are an array of `struct kvm_vcpu *`, `struct kvm_lapic_state`, and MSR writes to `MSR_IA32_APICBASE`. Constants define disabled LAPIC state, x2APIC-enabled APIC base, and `MAX_XAPIC_ID`.

## Control Flow
`main()` creates `KVM_MAX_VCPUS` vCPUs, enables x2APIC for all of them to avoid xAPIC ID aliasing, starts a background thread that repeatedly calls `KVM_SET_LAPIC` on vCPU0, and loops for five seconds toggling the last vCPU between x2APIC and disabled APIC states. It then cancels and joins the race thread.

## Dependencies
The test depends on pthread cancellation, time-based stress looping, APIC selftest helpers, and sufficient `KVM_MAX_VCPUS` to exceed the xAPIC ID space.

## Integration Points
It hits KVM through `KVM_SET_LAPIC` and APIC base MSR updates, both of which can force APIC map recalculation. It does not need guest code.

## Risks
This is a stress test, not a deterministic functional assertion. Timing, CPU count, and host scheduling can affect whether a broken kernel reproduces the race.

## Test/Build Signals
The success signal is no crash and no failed ioctl assertions during the timed race. A build requires pthread and standard KVM selftest support.
