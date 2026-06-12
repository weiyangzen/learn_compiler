# Research: sources/linux/tools/testing/selftests/kvm/x86/apic_bus_clock_test.c

## Purpose
Verifies that `KVM_CAP_X86_APIC_BUS_CYCLES_NS` correctly configures the virtual APIC bus frequency. The guest programs a one-shot APIC timer, delays, and derives the observed bus frequency from TMICT/TMCCT and TSC elapsed time.

## Important APIs/Data Structures
Uses APIC helpers for xAPIC/x2APIC, `KVM_CAP_X86_APIC_BUS_CYCLES_NS`, `APIC_LVTT`, `APIC_TDCR`, `APIC_TMICT`, and `APIC_TMCCT`. The `tdcrs[]` table maps timer divide register encodings to divide counts.

## Control Flow
`main()` parses optional frequency and delay, then runs once with xAPIC and once with x2APIC. `run_apic_bus_clock_test()` enables the capability before vCPU creation, verifies enabling it again after vCPU creation fails with `EINVAL`, maps the APIC page for xAPIC, and runs `apic_guest_code()`. The guest loops over all divider settings and asserts measured frequency is within 5%.

## Dependencies
Requires KVM APIC bus-cycle capability, guest TSC frequency information, and APIC selftest support.

## Integration Points
Connects VM capability programming, APIC register emulation, guest delay calibration, xAPIC memory mapping, and x2APIC MSR paths.

## Risks
Timing tolerance is sensitive to noisy hosts and inaccurate guest TSC frequency. Very short delays can amplify measurement error.

## Test/Build Signals
The test skips without the capability. Passing requires both APIC modes to report `UCALL_DONE`.
