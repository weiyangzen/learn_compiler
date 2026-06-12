# Research: sources/linux/arch/x86/boot/startup/exports.h

## Purpose
Publishes the small set of position-independent startup routines that runtime SEV code is allowed to call after symbol prefixing has confined the rest of the startup subtree.

## Important APIs/Data Structures
- `PROVIDE(...)` aliases names such as `early_set_pages_state`, `snp_cpuid`, and `sev_es_terminate` to their `__pi_*` prefixed startup implementations.

## Control Flow
There is no runtime logic. During linking, these `PROVIDE` directives create non-prefixed aliases only for selected startup routines, letting core-kernel SEV code call into them even though the startup build renamed all startup symbols with `__pi_`.

## Dependencies
Depends on the symbol-prefixing policy enforced by `startup/Makefile` and on matching `__pi_*` definitions in the startup objects.

## Integration Points
This file is the explicit escape hatch from the startup isolation model. The exported names are exactly the SEV/SNP helpers that shared runtime code in `boot/compressed` or the core kernel expects to reuse.

## Risks
Forgetting to add a required alias breaks linkage, while exporting too much weakens the isolation that the startup build rules are trying to enforce. The file therefore needs to stay intentionally narrow.

## Test/Build Signals
Build signal is successful resolution of runtime SEV references to `__pi_*` startup implementations. Runtime signal is indirect through shared SEV helpers remaining callable after relocation and startup handoff.
