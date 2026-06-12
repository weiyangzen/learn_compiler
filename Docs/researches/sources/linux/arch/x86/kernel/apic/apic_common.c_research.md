# Research: sources/linux/arch/x86/kernel/apic/apic_common.c

## Purpose
`apic_common.c` contains small helper routines shared by multiple APIC driver variants. It centralizes CPU-to-APIC-ID translation and the default logical-destination-register initialization path.

## Important APIs/data structures
- `apic_default_calc_apicid(unsigned int cpu)`: returns `per_cpu(x86_cpu_to_apicid, cpu)`.
- `apic_flat_calc_apicid(unsigned int cpu)`: returns a flat logical destination bit (`1U << cpu`).
- `default_cpu_present_to_apicid(int mps_cpu)`: maps present CPUs to APIC IDs, returning `BAD_APICID` otherwise.
- `default_init_apic_ldr()`: programs `APIC_DFR` and `APIC_LDR` for flat logical mode.

## Control flow
- Driver implementations call these helpers through `struct apic` callback fields instead of duplicating the logic.
- `default_init_apic_ldr()` writes DFR to flat mode, then updates LDR with the current CPU’s logical bit.
- `default_cpu_present_to_apicid()` is a guarded mapping function used when enumerating or targeting CPUs that may not be present.

## Dependencies
- Uses per-CPU `x86_cpu_to_apicid` storage from the APIC subsystem.
- Relies on generic APIC register accessors from `asm/apic.h`.
- Includes `local.h` for shared declarations.

## Integration points
- Consumed by flat, default, physical x2APIC, clustered x2APIC, noop, and Numachip APIC drivers.
- `default_cpu_present_to_apicid()` is exported for KVM-facing callers.

## Risks
- `apic_flat_calc_apicid()` assumes flat logical mode semantics and only makes sense for driver variants that use bitmask destinations.
- `default_init_apic_ldr()` directly programs LAPIC registers, so invoking it on a driver that is not using logical destination mode would be incorrect.

## Test/build signals
- Very small, always-built helper file with no private initcalls.
- Exported symbol `default_cpu_present_to_apicid()` is a strong integration signal that external subsystems depend on this exact mapping behavior.
