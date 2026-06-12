# Research: sources/gcc/libitm/config/x86/target.h

## Purpose
Defines the x86 jump-buffer layout, cache-line constant, spin hint, and optional Intel RTM helpers used by libitm. It is the target-side contract that supports both software longjmp recovery and hardware transactional fast paths.

## Important APIs/Data Structures
`gtm_jmpbuf` stores the saved stack pointer/CFA and preserved registers, with x86_64 also storing `r12-r15`, a shadow-stack pointer, and `rip`. The header defines `STRICT_ALIGNMENT`, `HW_CACHELINE_SIZE`, `cpu_relax()`, and, when `HAVE_AS_RTM` is set, `USE_HTM_FASTPATH`, `HTM_CUSTOM_FASTPATH`, and the helper family `htm_available`, `htm_init`, `htm_begin`, `htm_begin_success`, `htm_commit`, `htm_abort`, `htm_abort_should_retry`, and `htm_transaction_active`.

## Control Flow
Most of the logic is runtime feature detection for RTM via `cpuid`, including explicit blacklisting of Intel models known to have broken TSX behavior. When RTM is allowed, helper functions expose begin/commit/abort/retry primitives used by `beginend.cc` and by the custom assembly fast path.

## Dependencies
Depends on `<x86intrin.h>`, `<cpuid.h>`, and the assembly implementation in `config/x86/sjlj.S`. `beginend.cc` and the shared lock’s `htm_fastpath` control variable consume the HTM helper API.

## Integration Points
This header is central to x86 libitm because it unifies software abort recovery, CET shadow-stack storage, and RTM hardware fast paths. The duplicated policy link with `config/x86/sjlj.S` is especially strong on x86_64 where `HTM_CUSTOM_FASTPATH` is enabled.

## Risks
CPU feature detection is intentionally conservative because TSX can be microcode-disabled or broken on specific model/stepping combinations; this logic is easy to stale-date. The jump-buffer layout also has to remain synchronized with the assembly and CET feature set, which increases maintenance risk.

## Test/Build Signals
Builds with and without `HAVE_AS_RTM` are both meaningful. Runtime tests should cover RTM available/unavailable systems, software abort recovery, and CET-enabled environments.
