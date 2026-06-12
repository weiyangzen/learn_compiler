# Research: sources/linux/arch/alpha/include/asm/mmu.h

## Purpose
This header defines the Alpha MMU context type stored in each `mm_struct`.

## Important APIs/data structures
- `typedef unsigned long mm_context_t[NR_CPUS];`: one ASN/version word per CPU.

## Control flow
No runtime logic; it establishes the data shape consumed by MMU-context management code.

## Dependencies
- `NR_CPUS` from the generic kernel environment.

## Integration points
- Used by `mm_struct` on Alpha and by `mmu_context.h` logic that manages ASNs per CPU.

## Risks
- The per-CPU array shape assumes Alpha context management always tracks state by CPU, which drives memory footprint and logic elsewhere.

## Test/build signals
- Validation is by successful MM build and use of `mm->context` across Alpha context-switch/TLB code.
