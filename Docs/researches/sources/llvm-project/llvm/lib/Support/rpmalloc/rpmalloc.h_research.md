# Research: sources/llvm-project/llvm/lib/Support/rpmalloc/rpmalloc.h

Source group: `group-006395-d9a58b18f17a`
Grouped report: `Docs/researches/groups/group-006395-d9a58b18f17a_research.md`

## `sources/llvm-project/llvm/lib/Support/rpmalloc/rpmalloc.h`
- Purpose: public C API for the allocator plus portability/export attributes and optional first-class heap API.
- Important symbols: `rpmalloc_config_t` exposes custom `memory_map`/`memory_unmap`, error/map-fail callbacks, page/span sizing, huge-page toggle, and optional page naming; statistics structs are `rpmalloc_global_statistics_t` and `rpmalloc_thread_statistics_t`.
- Configuration surface: `RPMALLOC_CONFIGURABLE` enables runtime span/page sizing; `RPMALLOC_FIRST_CLASS_HEAPS` exposes heap-scoped allocation APIs; flags `RPMALLOC_NO_PRESERVE` and `RPMALLOC_GROW_OR_FAIL` affect aligned realloc semantics.
- API shape: initialization/finalization (`rpmalloc_initialize*`, `rpmalloc_finalize`, thread init/finalize), standard allocation entry points (`rpmalloc`, `rpfree`, `rpcalloc`, `rprealloc`, aligned variants), stats, usable-size query, and optional heap-specific calls like `rpmalloc_heap_alloc`.
- Dependencies/integration: plain C header with `extern "C"` guard; implementation details such as `heap_t` remain opaque except when first-class heaps are enabled.
- Risks/study notes: several comments encode ABI/semantic requirements not enforced by the type system, especially custom mapper alignment, alignment `< span_size`, and single-threaded use of heap APIs.
