# Research: sources/linux/arch/arm/mm/proc-fa526.S

## Purpose
Implements MMU/cache support for the Faraday FA526 core, including BTB handling, scratchpad invalidation, and explicit domain-register initialization.

## Important APIs/Data Structures
- `cpu_fa526_*` hooks for init, fini, reset, idle, D-cache clean, switch_mm, and set_pte.
- `__fa526_setup()`, `fa526_cr1_clear`, `fa526_cr1_set`, and `__fa526_proc_info`.
- `define_processor_functions fa526, dabort=v4_early_abort, pabort=legacy_pabort`.

## Control Flow
- `__fa526_setup()` invalidates caches/TLBs and the I-scratchpad RAM, enables ECR, flushes BTB/prefetch state, sets the domain access register, and computes the final control-register value.
- `cpu_fa526_switch_mm()` performs aggressive cache, I-cache, BTB, and TLB maintenance before loading the new TTBR.
- PTE updates use `armv3_set_pte_ext`, then clean the D-cache line and drain the write buffer.
- Reset explicitly turns BTB off before returning to the reset vector.

## Dependencies
- Shared processor macros and old-style ARM page-table helpers.
- FA526-specific TLB/user/cache model tables referenced from the `proc_info` record.

## Integration Points
- CPU detection uses the `0x66015261` ID/mask pair.
- Domain configuration in setup must match the permissions expected by the FA526 user/TLB support tables.

## Risks
- BTB, scratchpad, and domain-register setup are core-specific; this file is not safely reusable across nearby ARM9 variants.
- Because context switch flushes are broad, performance depends heavily on these maintenance choices being necessary.

## Test/Build Signals
- Build success confirms the FA-specific helper-table references resolve.
- Runtime validation is correct CPU detection, working user/kernel translations, and coherent cache behavior across context switches.
