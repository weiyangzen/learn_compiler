# Research: sources/linux/arch/sparc/lib/atomic_64.S

## Purpose
Hardware-atomic SPARC64 backend that implements both 32-bit and 64-bit atomic arithmetic with CAS/CASX retry loops and backoff support.

## Important APIs/Data Structures
- Generated function families: `arch_atomic_*`, `arch_atomic_*_return`, `arch_atomic_fetch_*`, `arch_atomic64_*`, `arch_atomic64_*_return`, `arch_atomic64_fetch_*`, and `arch_atomic64_dec_if_positive`.
- Important support API: `BACKOFF_SETUP` / `BACKOFF_SPIN` from `asm/backoff.h`.

## Control Flow
Each function loads the current value, computes the updated value, attempts a `cas` or `casx`, and retries with architecture-specific backoff when another core won the race. The `*_return` and `fetch_*` variants differ only in which value they move into `%o0` after a successful swap; `arch_atomic64_dec_if_positive` adds an early exit when the counter is already non-positive.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/asi.h`, `asm/backoff.h`. The code assumes CAS/CASX support and the backoff helper macros provided by the SPARC64 headers. Build-visible context: `lib-$(CONFIG_SPARC64) += atomic_64.o`

## Integration Points
These exports are the low-level architecture backend for the Linux atomic and atomic64 APIs on SPARC64.

## Risks
The code is compact but concurrency-critical: retry labels, return-value selection, and the signed/non-signed treatment in `dec_if_positive` must exactly match the kernel's higher-level semantics.

## Test/Build Signals
The source is 166 lines long and exposes 7 locally visible symbol(s). Observable implementation traits in the file are CAS retry loops. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
