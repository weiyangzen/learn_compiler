# Research: sources/linux/arch/x86/kernel/apic/apic_noop.c

## Purpose
`apic_noop.c` provides a do-nothing APIC driver used when the LAPIC facility is disabled or intentionally replaced with inert callbacks. It preserves call sites by offering no-op implementations instead of forcing every caller to special-case “no APIC”.

## Important APIs/data structures
- No-op callbacks for all major APIC operations: IPI sends, ICR read/write, EOI, register read/write, and secondary-CPU wakeup.
- `noop_apic_read()` and `noop_apic_write()` emit `WARN_ON_ONCE()` if hardware advertises APIC support but the subsystem is not marked disabled.
- `apic_noop`: `struct apic` instance using flat logical destination calculations but otherwise inert behavior.

## Control flow
- Most callbacks immediately return or do nothing.
- `noop_wakeup_secondary_cpu()` returns `-1` to indicate AP startup cannot proceed through this driver.
- `noop_apic_read()`/`write()` act as sanity guards against unexpected use while APIC hardware should still be active.

## Dependencies
- Uses `boot_cpu_has(X86_FEATURE_APIC)` and global `apic_is_disabled` to decide whether warnings are warranted.
- Reuses common APIC-ID helper callbacks from `apic_common.c`.

## Integration points
- `apic.c` installs this driver through `apic_disable()` when APIC support is being torn down or suppressed.
- Caller code can continue invoking generic `apic_*` wrappers even after the real driver is replaced.

## Risks
- The file intentionally hides failures by turning operations into no-ops; that limits blast radius but can also mask incorrect caller assumptions.
- Secondary CPU startup cannot work once this driver is installed.

## Test/build signals
- Warning paths in `noop_apic_read()` and `noop_apic_write()` are the primary runtime diagnostics.
- No initcalls or probe hooks exist; this file is only active when another path explicitly installs `apic_noop`.
