# Research: sources/linux/arch/mips/include/asm/mach-rm/cpu-feature-overrides.h

## Purpose
This header hard-codes the CPU capability model for the RM200-class machine family. It overrides generic MIPS feature probing so common code compiles and branches as if the platform always has the specified characteristics.

## Important APIs/data structures
- Feature macros such as `cpu_has_tlb`, `cpu_has_4k_cache`, `cpu_has_llsc`, `cpu_has_64bits`, `cpu_has_userlocal`, and revision flags like `cpu_has_mips32r1`.
- `cpu_has_dc_aliases` derives from `PAGE_SIZE < 0x4000`, making one property configuration-sensitive rather than purely constant.

## Control flow
There is no runtime logic. Control flow is compile-time:
1. Generic MIPS headers include a machine-specific override header.
2. Preprocessor symbols resolve capability checks.
3. Generic MMU/cache/exception code compiles different code paths or inlines based on these values.

## Dependencies
- Depends on `PAGE_SIZE` being defined for `cpu_has_dc_aliases`.
- Consumed by generic MIPS architecture code expecting the `cpu_has_*` macro family.

## Integration points
- Affects TLB handling, cache maintenance, exception behavior, instruction-set enablement, and SMP/MT support decisions across the MIPS port.
- Machine selection logic must ensure this header is only active for the intended RM platform.

## Risks
- The model is intentionally static; if a board variant ships with a slightly different CPU stepping, generic code may be built with incorrect assumptions.
- Some flags reflect historical expectations rather than runtime detection, which raises maintenance risk when old platforms are repurposed.

## Test/build signals
- Build signal is that capability-gated generic MIPS code compiles cleanly for the RM target.
- Runtime signal is absence of misdetected feature faults, especially around cache, LL/SC, and 64-bit assumptions.
