# Research: sources/linux/arch/arm64/include/asm/tlbbatch.h

## Purpose
This header defines arm64-specific state carried across batched TLB invalidation operations.

## Important APIs/data structures
The only exported type is `struct arch_tlbflush_unmap_batch`, which conditionally contains `cpumask_var_t cpumask` when `CONFIG_ARM64_ERRATUM_4193714` is enabled.

## Control flow
There is no code here, but the comment documents the intended lifecycle: the batch object tracks CPUs that need a follow-up SME DVMSync after a TLB batch completes on hardware affected by the erratum.

## Dependencies
It depends on `linux/cpumask.h`.

## Integration points
`asm/tlbflush.h` uses this structure in `sme_dvmsync_add_pending()`, `sme_dvmsync_batch()`, and `arch_tlbbatch_flush()`.

## Risks
The structure is small but configuration-sensitive. Callers must not assume the `cpumask` member exists unless the erratum configuration is enabled.

## Test/build signals
Validation comes from erratum-affected systems that exercise batched unmap/TLB flush paths. Build coverage on both erratum-enabled and disabled configs is useful because the structure shape changes.
