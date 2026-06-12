# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_clock.c

## Purpose
Tests Hyper-V clocksource MSRs and reference TSC page behavior, including updates from `KVM_SET_CLOCK` and re-enlightenment behavior.

## Important APIs/Data Structures
Uses `HV_X64_MSR_TIME_REF_COUNT`, `HV_X64_MSR_TSC_FREQUENCY`, `HV_X64_MSR_REFERENCE_TSC`, reenlightenment MSRs, `struct ms_hyperv_tsc_page`, and `KVM_CAP_HYPERV_TIME`.

## Control Flow
Host first validates time-ref-count against host `rdtsc`. Guest enables Hyper-V by writing Guest OS ID, checks MSR time against TSC, enables the reference TSC page, compares page time with the MSR, then syncs around host `KVM_SET_CLOCK` calls. It confirms normal clock resets update the TSC page, reenlightenment keeps scale/offset stable, and disabling the TSC page prevents further updates.

## Dependencies
Requires Hyper-V time capability and a TSC-based host clocksource.

## Integration Points
Combines Hyper-V CPUID setup, MSR emulation, shared guest page updates, KVM clock ioctls, and guest/host clock comparisons.

## Risks
Timing checks have 1% or 10ms tolerances but can still be sensitive to host scheduling. TSC clocksource is mandatory.

## Test/Build Signals
Success requires staged guest syncs through stage 10 followed by `UCALL_DONE`.
