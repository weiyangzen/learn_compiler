# Research: sources/linux/tools/testing/selftests/bpf/bpf_atomic.h

## Purpose
Provides kernel-like atomic, READ/WRITE_ONCE, compare-exchange, and memory-barrier helpers usable in BPF selftest programs.

## Important APIs/data structures
Defines `READ_ONCE`, `WRITE_ONCE`, `cmpxchg`, `try_cmpxchg*`, `smp_mb/rmb/wmb`, acquire/release load/store macros, conditional load macros, and atomic counter helpers.

## Control flow
Macros lower to volatile accesses, LLVM/GCC atomic builtins, barriers, and architecture-aware fast paths. `CONFIG_X86_64` controls whether read/write barriers can be compiler barriers or need full memory barriers.

## Dependencies
Includes `vmlinux.h`, BPF helper headers, and `bpf_experimental.h`; uses `cond_break_label` for bounded conditional waits.

## Integration points
Supports BPF-side concurrency tests and data structures that need Linux-style atomic semantics without including kernel headers directly.

## Risks
These are macro implementations, so type qualification and address-space qualifiers matter. The comments call out an LLVM address-space qualifier issue handled by `__unqual_typeof`.

## Test/build signals
Compilation across BPF targets and verifier acceptance of loops using conditional load macros are key signals.
