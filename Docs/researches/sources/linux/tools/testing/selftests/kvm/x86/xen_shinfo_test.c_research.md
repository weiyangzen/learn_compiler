# Research: sources/linux/tools/testing/selftests/kvm/x86/xen_shinfo_test.c

## Purpose
This large integration selftest validates KVM Xen shared-info support. It covers shared-info mapping, vCPU info, runstate accounting, event channels, eventfd routing, Xen hypercall interception, timers, `SCHEDOP_poll`, shared-info HVA mode, and locking races.

## Important APIs/Data Structures
The test defines Xen-compatible structures including `shared_info`, `vcpu_info`, `vcpu_runstate_info`, `compat_vcpu_runstate_info`, `pvclock_vcpu_time_info`, and event-channel operation structs. KVM APIs include `KVM_XEN_HVM_CONFIG`, `KVM_XEN_HVM_SET_ATTR`, `KVM_XEN_VCPU_SET_ATTR`, `KVM_XEN_HVM_EVTCHN_SEND`, `KVM_SET_GSI_ROUTING`, and IRQFD assignment.

## Control Flow
Guest code runs a staged script: trigger an upcall, validate runstate transitions and adjustments, test masked/unmasked eventfd channels, send event channels via ioctl and hypercall, configure and restore timers, exercise `SCHEDOP_poll`, switch vCPU info HVA when supported, and run shared-info locking races. Host main dispatches each sync stage, mutates Xen attributes, sends eventfds, manages alarms, and finally validates wallclock, pvclock, and runstate layout across page boundaries in 32-bit and 64-bit modes.

## Dependencies
The test requires `KVM_CAP_XEN_HVM` with shared-info support and conditionally uses runstate, runstate update flag, two-level event channels, event-channel send, shared-info HVA, pthreads, eventfd, signals, and `/dev/zero` remapping.

## Integration Points
It is a broad integration point for KVM's Xen ABI: shared-info cache activation, event-channel routing, timer delivery, hypercall handling, pvclock data, runstate writes, and concurrency around changing shared-info backing.

## Risks
The test has many capability-dependent branches and timeout-sensitive interrupt delivery paths. The locking race intentionally tolerates dropped timer IRQs while shared-info is invalid and rearms as needed.

## Test/Build Signals
Success is reaching `TEST_DONE`, cancelling the race thread cleanly, and passing final clock/runstate sanity checks. Failures include alarm timeouts, missing expected IRQs, wrong Xen attr readback, clock version errors, or runstate structure overruns.
