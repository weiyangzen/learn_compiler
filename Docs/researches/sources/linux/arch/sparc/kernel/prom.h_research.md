# Research: sources/linux/arch/sparc/kernel/prom.h

## Purpose
This header is the minimal internal PROM/OF bridge used by the SPARC kernel-side PROM support files in this directory. It exposes the internal console-initialization entrypoint and the shared accounting variable for boot-time PROM allocations.

## Important APIs/Data Structures
- `void of_console_init(void);`: internal hook implemented by `prom_32.c` and `prom_64.c`.
- `extern unsigned int prom_early_allocated;`: shared counter updated by `prom_early_alloc()` implementations and reported by `prom_common.c`.
- Included dependencies: `linux/spinlock.h` and `asm/prom.h`.

## Control Flow
There is no executable control flow in the header. Its role is to define the contract between shared PROM code and architecture-specific implementations: `prom_common.c` calls `of_console_init()`, and the per-architecture PROM allocators update `prom_early_allocated`.

## Dependencies
- Relies on the broader PROM API from `asm/prom.h`.
- Included by `prom_common.c`, `prom_32.c`, `prom_64.c`, and `prom_irqtrans.c`.

## Integration Points
The header binds the shared device-tree builder in `prom_common.c` to the arch-specific console-discovery logic and early allocator bookkeeping in `prom_32.c`/`prom_64.c`. Without it, the shared PROM layer would not be able to report console path or early-memory usage consistently.

## Risks
Because the header is intentionally tiny, the main risk is hidden coupling: callers assume `of_console_init()` exists exactly once per build and that `prom_early_allocated` reflects all early PROM allocations. If those invariants drift, diagnostics such as the PROM memory-usage log become misleading.

## Test/Build Signals
This header’s main build signal is successful linkage of `prom_common.c` against whichever PROM implementation is compiled for the target architecture. The variable and function declarations are validated indirectly by boot-time console setup and the PROM device-tree initialization log.
