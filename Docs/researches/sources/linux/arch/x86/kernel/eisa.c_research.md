# Research: sources/linux/arch/x86/kernel/eisa.c

## Purpose
This file performs minimal runtime detection of an EISA bus on x86 by checking the legacy system signature in low physical memory.

## Important APIs/data structures
- `eisa_bus_probe()`: initcall that sets the global `EISA_bus` flag when the signature matches.

## Control flow
- The probe exits early for Xen PV guests that are not the initial domain and for SEV-SNP guests where such low-memory probing is not appropriate.
- It maps physical address `0x0FFFD9`, checks for the ASCII `EISA` signature, sets `EISA_bus = 1` on success, and unmaps the probe region.

## Dependencies
- Legacy EISA globals, low-memory mapping helpers, Xen guest detection, and confidential-computing platform checks.

## Integration points
- Supplies the generic EISA subsystem with the architecture-specific detection bit.

## Risks
- The probe is intentionally tiny but still assumes legacy low-memory access is valid on the platform.
- False negatives are possible on unusual firmware layouts or environments that mask the signature.

## Test/build signals
- Runs at `subsys_initcall` time.
- Runtime validation is the presence or absence of EISA subsystem activation on legacy-capable systems.
