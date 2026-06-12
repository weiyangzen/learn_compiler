# Research: sources/linux/arch/s390/include/asm/pai.h

## Purpose
Defines s390 Processor Activity Instrumentation helpers for crypto/NNPA counters and the lightweight kernel-entry/exit hooks that retag counter collection across user/kernel transitions.

## Important APIs/data structures
The main type is `struct qpaci_info_block`; the key helper is `qpaci()`. Important constants include `PAI_CRYPTO_BASE`, `PAI_NNPA_BASE`, and `PAI_CRYPTO_KERNEL_OFFSET`. A global static key `pai_key` gates the fast-path hooks `pai_kernel_enter()` and `pai_kernel_exit()`.

## Control flow
`qpaci()` issues the PAI capability query instruction and returns the effective size when successful. On kernel entry/exit, the static-key gated helpers check perf support, lowcore `ccd` presence, and user-mode state, then set or clear the kernel-offset bit in lowcore so hardware counters are attributed correctly.

## Dependencies
Depends on jump labels, lowcore access, ptrace register helpers, and generic perf event structures embedded in macro accessors.

## Integration points
Used by s390 perf/PAI support and by entry/exit code that needs to flip counting context when a user task enters or leaves the kernel.

## Risks
This code manipulates lowcore counter-designation state on hot paths. Missing mode checks or wrong bit operations could corrupt counter attribution or perturb profiling behavior system-wide.

## Test/build signals
Signals come from PAI-enabled perf event operation, correct capability discovery via `qpaci()`, and counter attribution that changes as expected across user/kernel execution.
