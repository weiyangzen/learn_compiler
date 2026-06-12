# Research: sources/linux/arch/alpha/include/asm/cacheflush.h

## Purpose
This header defines Alpha instruction-cache flush policies for kernel code loading, ptrace breakpoint updates, and generic cacheflush integration.

## Important APIs/data structures
- `flush_icache_range(start, end)`: maps to `imb()` on UP or `smp_imb()` on SMP for kernel-side icache invalidation.
- `flush_icache_user_page(...)`: on UP, reloads a new MM context for executable user mappings instead of globally blasting the icache; on SMP it is externally implemented.
- `flush_icache_pages(...)`: collapses multi-page flush requests to one full-address-space user flush.
- External hooks: `smp_imb()`, `__load_new_mm_context()`.

## Control flow
For kernel/module code, `flush_icache_range` emits a simple instruction-memory barrier. For user executable mappings on UP, `flush_icache_user_page()` checks `VM_EXEC`, compares the target mm against `current->active_mm`, and either reloads the context or zeros the remote CPU-local context slot to force a future reload. SMP builds delegate user-page flushing to an external implementation.

## Dependencies
- `linux/mm.h`, `linux/sched.h`, and generic cacheflush support.
- Alpha MMU context management via `__load_new_mm_context`.

## Integration points
- Used by module loading, ptrace, and any Alpha code that updates executable mappings.
- Connects cache management to Alpha ASN/context semantics rather than brute-force invalidation for user mappings.

## Risks
- The comments call out how context-sensitive these macros are; misuse outside the intended scenarios could be incorrect or overkill.
- SMP and UP behavior diverge, so bugs can be configuration-specific.

## Test/build signals
- Build validation depends on the MMU context symbols resolving.
- Runtime signals include correct execution after module loads and visible user breakpoint/code-modification behavior.
