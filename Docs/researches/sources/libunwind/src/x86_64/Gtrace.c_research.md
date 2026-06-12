# Research: sources/libunwind/src/x86_64/Gtrace.c

## Purpose
Implements the x86_64 fast-trace path used by `unw_backtrace()` and high-frequency stack sampling.

## Important APIs/Data Structures
`tdep_trace()`, `unw_trace_cache_t`, `trace_cache_*()` helpers, `pthread_once`, `pthread_key_create`, `mempool_*()`, `unw_step()`.

## Control Flow
Maintains either a thread-local or global hash table of compact frame descriptions keyed by RIP. On a cache miss it reconstructs frame properties by reinitializing a cursor and performing one `unw_step()`, then reuses the cached frame metadata to advance CFA/RIP/RBP/RSP cheaply on later samples until it hits an unusual frame.

## Dependencies
Depends on `pthread` weak symbols, the mempool utility, [Gstash_frame.c](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/Gstash_frame.c) semantics, and [ucontext_i.h](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/ucontext_i.h) for signal-frame offsets.

## Integration Points
Backs `unw_backtrace()` and related fast-path APIs. `Ltrace.c` is the local-only variant, while `Gperf-trace`, `Lperf-trace`, `Gtest-trace`, `Ltest-trace`, and `Lrs-race` are the clearest consumers in this subset.

## Risks
The cache deliberately drops prior contents when expanding, stores negative frame knowledge, and depends on thread-destruction ordering. Any bug in cached frame classification can produce systematically wrong traces at high speed.

## Test/Build Signals
Explicitly performance-tested by `Gperf-trace` and `Lperf-trace`, and stress-tested for cache-race behavior by `Lrs-race`.
