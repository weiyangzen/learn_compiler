# Research: sources/linux/include/linux/alloc_tag.h

## Purpose
This header defines allocation callsite tagging for memory allocation profiling, including codetag integration, per-cpu counters, debug validation, and allocation wrapper macros.

## Important APIs/Data Structures
Key types are `struct alloc_tag_counters`, `struct alloc_tag`, `struct alloc_tag_kernel_section`, `struct alloc_tag_module_section`, and `struct codetag_bytes`. Macros/functions include `DEFINE_ALLOC_TAG()`, `mem_alloc_profiling_enabled()`, `alloc_tag_read()`, `alloc_tag_add()`, `alloc_tag_sub()`, `alloc_tag_set_inaccurate()`, `alloc_tag_record()`, `alloc_hooks_tag()`, and `alloc_hooks()`.

## Control Flow
When profiling is enabled, each allocation callsite defines an `alloc_tag` in a special ELF section. Allocation wrappers save the current task tag, perform the allocation, and restore the previous tag. Allocation and free paths add/subtract bytes and call counts from per-cpu counters through codetag references. Disabled builds compile most operations to no-ops.

## Dependencies
It depends on codetag infrastructure, percpu counters, preemption/current task state, static keys, cpumasks, IRQ flags, modules, and memory profiling config symbols.

## Integration Points
Allocator callsites wrap allocation expressions with `alloc_hooks()` to attribute memory usage. Debug/profiling code reads top users through codetag sections.

## Risks
References must be set and cleared exactly once; debug mode warns on stale or missing tags. Per-cpu counter updates require correct preemption/context assumptions. Module percpu handling has special weak-percpu behavior.

## Test/Build Signals
Signals include builds with profiling enabled/disabled/debug/module variants, accurate byte/call accounting under allocation/free tests, and debug warnings for intentionally malformed tag use.
