# Research: sources/linux/arch/sparc/include/uapi/asm/swab.h

## Purpose
Provides SPARC64-specific byte-swap load helpers implemented with alternate-address-space loads.

## Important APIs/Data Structures
- Inline helpers `__arch_swab16p()`, `__arch_swab32p()`, and `__arch_swab64p()` perform endian-swapped loads via `ASI_PL` on 64-bit SPARC.
- 32-bit builds instead define `__SWAB_64_THRU_32__` to fall back through generic helpers.

## Control Flow
On 64-bit SPARC, callers pass a pointer and receive a swapped value via `lduha`, `lduwa`, or `ldxa` using the little-endian primary ASI. This avoids separate byte-shuffle instructions.

## Dependencies
Depends on `<linux/types.h>` and `<asm/asi.h>`.

## Integration Points
Used by generic swab/endian infrastructure when architecture-optimized pointer-based swap primitives are enabled.

## Risks
The helpers assume privileged/architecturally valid use of `ASI_PL` and correct alignment semantics. They are tightly coupled to SPARC64 hardware behavior.

## Test/Build Signals
Build signal is successful inline-assembly compilation for 64-bit SPARC. Runtime validation is correct endian-swapped load behavior.
