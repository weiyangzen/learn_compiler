# Research: sources/linux/arch/x86/kernel/apic/apic_numachip.c

## Purpose
`apic_numachip.c` implements APIC driver support for Numascale NumaConnect/NumaConnect2 systems. It customizes APIC-ID decoding, remote IPI delivery through Numachip CSR windows, secondary CPU wakeup, and CPU topology fixups.

## Important APIs/data structures
- `numachip_system`: detected platform generation selector.
- `numachip_apic_icr_write`: function pointer switched between generation-specific CSR write routines.
- APIC ID helpers: `numachip1_get_apic_id()`, `numachip2_get_apic_id()`.
- IPI routines: `numachip_send_IPI_one()`, mask/all/allbutself helpers, and `numachip_send_IPI_self()`.
- Boot/setup hooks:
  - `numachip_system_init()` maps CSR windows and installs topology/PCI hooks.
  - `fixup_cpu_id()` rewrites package/LLC topology based on node layout.
- Driver objects: `apic_numachip1`, `apic_numachip2`.

## Control flow
- OEM MADT checks detect `"NUMASC"/"NCONNECT"` or `"NUMASC"/"NCONECT2"` and set `numachip_system`.
- `numachip_system_init()` runs as an `early_initcall`, maps the appropriate LCSR range, selects the CSR-based ICR writer, and patches `x86_cpuinit.fixup_cpu_id` and `x86_init.pci.arch_init`.
- At runtime, `numachip_send_IPI_one()` prefers local LAPIC delivery when source and target share the local APIC portion of the destination ID; otherwise it sends through Numachip CSR hardware.
- Secondary CPU wakeup uses CSR writes for INIT and STARTUP delivery.

## Dependencies
- Depends on Numachip-specific headers, CSR accessors, and MSRs.
- Reuses common APIC helpers and standard MMIO LAPIC accessors for non-CSR operations.
- Modifies x86 topology and PCI-init hooks.

## Integration points
- Registered as two APIC driver variants via `apic_driver(...)`.
- Participates in the common APIC probe/OEM-check path from `probe_64.c`.
- CPU-topology fixup affects scheduler/cache topology derived from `cpuinfo_x86`.

## Risks
- Highly platform-specific; incorrect OEM detection or CSR mapping would misroute IPIs.
- `fixup_cpu_id()` rewrites package and LLC IDs, so bugs here would ripple into topology-aware scheduling and NUMA policies.
- The split delivery path in `numachip_send_IPI_one()` depends on APIC-ID bit layout assumptions (`NUMACHIP_LAPIC_BITS`).

## Test/build signals
- Runtime evidence is primarily the early init hook and APIC-driver selection logs.
- Failures would likely show up as AP bring-up problems, broken IPI delivery, or incorrect topology on Numascale hardware.
