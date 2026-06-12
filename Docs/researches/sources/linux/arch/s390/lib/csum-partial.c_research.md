# Research: sources/linux/arch/s390/lib/csum-partial.c

## Purpose
This file provides s390 implementations of partial checksum routines, with an optimized vector path that can optionally copy the source buffer while computing the checksum.

## Important APIs/Data Structures
The main internal helper is `csum_copy()`, which underlies both exported functions: `csum_partial()` and `csum_partial_copy_nocheck()`. It uses on-stack vector/FPU state via `DECLARE_KERNEL_FPU_ONSTACK8` and vector instructions such as `fpu_vcksm`.

## Control Flow
`csum_partial()` calls `csum_copy()` with `copy=false`; `csum_partial_copy_nocheck()` sets `copy=true` and a zero initial sum. Inside `csum_copy()`, the function chooses a scalar fallback when vector extensions are unavailable, otherwise it enters a kernel-FPU section, processes the buffer in 64/32/16-byte chunks, handles any tail fragment, reduces partial vector sums, and returns the final checksum word.

## Dependencies
It depends on s390 checksum helpers, vector/FPU save-restore support, CPU feature detection for vector extensions, and generic `memcpy()` for the fallback copy path.

## Integration Points
These are exported symbols consumed by networking and other kernel checksum users. The implementation also interacts with architecture-specific FPU rules, so callers benefit from a checksum routine that already manages vector register ownership correctly.

## Risks
The main risk is misuse of the kernel FPU/vector context or mishandling odd-length tails. Another subtle risk is that the scalar fallback runs `cksm()` over `dst`, so the copy path assumes `dst` has been populated first.

## Test/Build Signals
Successful export and linkage into network call sites is the build signal. Runtime correctness is typically validated indirectly by network checksums and any architecture checksum selftests or packet-path regressions.
