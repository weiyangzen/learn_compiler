# Research: sources/linux/tools/testing/selftests/kvm/include/x86/apic.h

## Purpose
Defines x86 local APIC/x2APIC constants and guest helpers for KVM selftests.

## Important APIs/data structures
APIC base MSR fields, APIC register offsets, ICR/LVT/vector masks, `apic_disable()`, `xapic_enable()`, `x2apic_enable()`, `get_bsp_flag()`, xAPIC memory-mapped read/write helpers, and x2APIC MSR read/write helpers.

## Control flow
Guest tests enable an APIC mode, access APIC registers through MMIO or MSRs, and use assertion wrappers for expected or unexpected WRMSR faults.

## Dependencies
Includes `processor.h` for MSR and safe assembly helpers, and `ucall_common.h` for guest assertions.

## Integration points
Used by interrupt, APIC virtualization, x2APIC, and nested virtualization tests.

## Risks
xAPIC helpers assume `APIC_DEFAULT_GPA` is mapped. x2APIC writes can fault and must use safe wrappers when testing invalid accesses.

## Test/build signals
Runtime APIC tests validate register access, fault behavior, and interrupt delivery.
