# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/cache.S

## Purpose
This file provides nVHE-local wrappers for data-cache clean/invalidate to PoC and instruction-cache invalidate to PoU operations.

## Important APIs/Data Structures
- Exported symbols are `__pi_dcache_clean_inval_poc`, `dcache_clean_inval_poc`, `__pi_icache_inval_pou`, and `icache_inval_pou`.

## Control Flow
- The data-cache helper delegates directly to `dcache_by_line_op civac`.
- The instruction-cache helper uses an alternative sequence: on CPUs with `ARM64_HAS_CACHE_DIC`, an `isb` suffices; otherwise it walks cache lines with `invalidate_icache_by_line`.

## Dependencies
- Depends on assembler cache-operation macros and alternative patching support.

## Integration Points
- Used by nVHE memory-management and pKVM code when changing page contents or permissions that require cache maintenance.

## Risks
- Cache-maintenance mistakes become execution or coherency bugs elsewhere, not local errors.

## Test/Build Signals
- Build signal is successful assembly and alternative patch generation.
- Runtime validation is indirect through correct code/data visibility after mapping changes.
