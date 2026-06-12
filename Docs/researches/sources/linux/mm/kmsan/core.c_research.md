# Research: sources/linux/mm/kmsan/core.c

## Purpose

`core.c` implements the core KMSAN metadata operations: poisoning and unpoisoning memory, propagating shadow/origin metadata across copies, creating chained origins, checking memory for uninitialized bytes, and validating metadata contiguity. It is the main internal engine used by compiler hooks, allocator hooks, report generation, and page metadata code.

## Important APIs/Data Structures

- `kmsan_enabled` gates runtime activity after initialization.
- `DEFINE_PER_CPU(struct kmsan_ctx, kmsan_percpu_ctx)` provides a fallback context for interrupts where `current->kmsan_ctx` is unavailable.
- `kmsan_internal_task_create()` initializes a task KMSAN context and unpoisons `thread_info`.
- `kmsan_internal_poison_memory()` and `kmsan_internal_unpoison_memory()` write shadow and origin state for a range.
- `kmsan_internal_memmove_metadata()` copies shadow bytes and chains origins using memmove direction semantics.
- `kmsan_internal_chain_origin()` creates Stack Depot origin-chain records capped by `KMSAN_MAX_ORIGIN_DEPTH`.
- `kmsan_internal_set_shadow_origin()` writes shadow bytes and origin slots while respecting 4-byte origin granularity.
- `kmsan_internal_check_memory()` walks shadow/origin metadata and calls `kmsan_report()` for contiguous poisoned ranges with the same origin.
- `kmsan_metadata_is_contiguous()` checks that a range maps to a single contiguous metadata backing range or is fully untracked.

## Control Flow

Poisoning saves the current stack with extra bits that encode depth and use-after-free state, then fills shadow with nonzero bytes and origins with the saved handle. Unpoisoning clears both shadow and origins where the corresponding shadow slot is fully initialized.

Metadata copies are byte-wise for shadow but origin-wise in `KMSAN_ORIGIN_SIZE` slots. If copied data is poisoned, the old origin is chained to the current store stack so reports can show propagation history. If source metadata is missing, destination memory is treated as initialized.

Memory checking splits work by page-sized chunks, skips untracked pages, and groups reports by origin. When a poisoned byte appears, the matching origin slot is read; when the origin changes or initialized memory resumes, the current report range is emitted.

## Dependencies

The file depends on Stack Depot and stack tracing for origins, KMSAN metadata lookup from `shadow.c`, report formatting from `report.c`, task and interrupt context state, page/vmalloc helpers, and constants declared in `kmsan.h`. It also uses low-level `__memset`, alignment helpers, and kernel allocation flags.

## Integration Points

Compiler instrumentation uses these functions through `instrumentation.c`; allocator and DMA/user-copy hooks call them through `hooks.c`; page/vmalloc metadata management depends on `kmsan_metadata_is_contiguous()` and metadata lookups; reporting depends on origin handles created and chained here.

## Risks

Origin granularity is four bytes, so unaligned writes must avoid clearing origins for neighboring poisoned bytes. Metadata contiguity failures indicate dangerous cross-range accesses and can produce warnings. Origin chaining can allocate through Stack Depot, so callers must use runtime guards correctly. Missing metadata intentionally suppresses reports, so incorrect metadata setup causes false negatives. Incorrect `kmsan_in_runtime()` use can create recursion or missed initialization events.

## Test/Build Signals

Relevant KUnit coverage includes kmalloc/page poisoning, unpoisoning, `kmsan_check_memory()`, memcpy propagation across aligned and unaligned ranges, initialized gaps, long origin chains, use-after-free origin bits, and Stack Depot roundtrips. Build signals include successful non-instrumented compilation of `core.o` and absence of KMSAN recursion warnings during boot and tests.
