# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/apic.c

## Purpose
Provides guest-side x86 APIC mode helpers for KVM selftests, covering APIC disable, xAPIC enable, and x2APIC enable.

## Important APIs/Data Structures
- `apic_disable()` clears APIC enable and x2APIC extension bits in `MSR_IA32_APICBASE`.
- `xapic_enable()` transitions out of x2APIC when needed, enables APIC in the base MSR, and sets the software-enable bit in `APIC_SPIV`.
- `x2apic_enable()` enables APIC and x2APIC in the base MSR and sets x2APIC `APIC_SPIV`.

## Control Flow
The helpers read `MSR_IA32_APICBASE`, adjust required mode bits, and update the spurious interrupt vector register. `xapic_enable()` handles the SDM-required sequence of disabling APIC before enabling xAPIC from x2APIC mode.

## Dependencies
Includes `apic.h`, which provides MSR constants, APIC register constants, `rdmsr()`, `wrmsr()`, and xAPIC/x2APIC register accessors.

## Integration Points
Used by x86 guest tests that need explicit APIC mode configuration before interrupt delivery, timer tests, or APIC virtualization checks.

## Risks
These routines run in guest context and assume the relevant MSRs/registers are accessible. Incorrect mode transitions can produce #GP or leave software APIC disabled even when the MSR enable bit is set.

## Test/Build Signals
Build validates the APIC access helpers are available. Runtime signal is successful interrupt/APIC behavior in tests that call these helpers.
