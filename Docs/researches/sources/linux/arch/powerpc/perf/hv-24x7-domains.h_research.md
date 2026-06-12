# Research: sources/linux/arch/powerpc/perf/hv-24x7-domains.h

## Purpose
Acts as a domain definition list for the hypervisor 24x7 PMU. It centralizes domain numbers, index-key names, and physical-vs-virtual classification, to be expanded by macros in other files.

## Important APIs/data structures
- Repeated `DOMAIN(name, num, index_kind, is_physical)` entries for:
  `PHYS_CHIP`, `PHYS_CORE`, `VCPU_HOME_CORE`, `VCPU_HOME_CHIP`, `VCPU_HOME_NODE`, and `VCPU_REMOTE_NODE`.
- The fields encode catalog/hcall domain number, sysfs/perf index naming, and whether the domain is physical.

## Control flow
- `hv-24x7.h` expands this file to build `enum hv_perf_domains`.
- `hv-24x7.c` expands it in `domain_is_valid()` and `is_physical_domain()` switch statements.
- The data indirectly controls sysfs formatting, permission checks, and request construction.

## Dependencies
- Pure macro include file; it depends on the includer defining a `DOMAIN(...)` macro with the desired expansion.

## Integration points
- Provides a single source of truth for domain enumeration across request formatting, validation, and hypervisor permission logic.
- Bridges user-visible perf event syntax (`chip`, `core`, `vcpu`) with hypervisor domain IDs.

## Risks
- Because multiple files generate code from it, any edit changes enum values and validation behavior simultaneously.
- Domain numbering is assumed to match both catalog and hcall interfaces; if firmware diverged, this simple table would become insufficient.

## Test/build signals
- The X-macro style indicates deliberate reuse and helps avoid duplicated domain tables.
- Build failures are likely if the macro contract changes, but semantic mistakes would mostly show up at runtime in event validation or request formatting.
