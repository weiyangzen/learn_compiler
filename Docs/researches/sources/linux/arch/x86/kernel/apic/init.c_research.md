# Research: sources/linux/arch/x86/kernel/apic/init.c

## Purpose
`init.c` initializes the APIC callback dispatch layer. It converts the installed `struct apic` driver’s function pointers into static calls, supports early callback overrides, and switches dispatch when a new APIC driver is installed.

## Important APIs/data structures
- `DEFINE_APIC_CALL(...)` creates `DEFINE_STATIC_CALL_NULL()` sites for APIC operations such as `eoi`, `read`, `write`, `send_IPI*`, `icr_*`, and secondary-CPU wakeup.
- `struct apic_override __x86_apic_override`: temporary override container for boot-time patching.
- `apic_setup_apic_calls()`: initializes static-call targets from the current driver.
- `apic_install_driver(struct apic *driver)`: changes the global APIC driver and updates dispatch.

## Control flow
- At boot, `apic_setup_apic_calls()` copies `eoi` into `native_eoi` if necessary and patches all static-call targets to the current driver.
- `apic_install_driver()` replaces the global `apic` pointer, adjusts `max_apic_id` for x2APIC-aware drivers, preserves the original EOI callback when hypervisors may wrap it, reapplies any overrides, and repatches static calls.
- Override callbacks are restored before each static-call update so early boot overrides survive driver replacement.

## Dependencies
- Depends on the global `apic` pointer and `struct apic` definition from `asm/apic.h`.
- Uses static call infrastructure and `x2apic_max_apicid` when x2APIC is configured.

## Integration points
- Every generic APIC wrapper elsewhere in the subsystem relies on these static-call targets.
- Hypervisor/KVM/Hyper-V style callback overrides depend on `native_eoi` preservation and override reapplication.

## Risks
- Driver switching must happen before widespread APIC use; NULL or stale static-call targets would break interrupt delivery.
- Preserving `native_eoi` is subtle but required so hypervisor overrides do not erase the hardware-native EOI callback.

## Test/build signals
- Runtime logs announce static-call initialization and driver switches.
- `EXPORT_STATIC_CALL_TRAMP_GPL` for selected IPI paths indicates external GPL code may call through the APIC static-call trampolines.
