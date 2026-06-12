# Research: sources/linux/arch/arm64/include/asm/vmap_stack.h

## Purpose
- Provides ARM64-specific allocation for virtually mapped task stacks.

## Important APIs/data structures
- `arch_alloc_vmap_stack(size_t stack_size, int node)` allocates a stack with `THREAD_ALIGN`, `THREADINFO_GFP`, and then clears any KASAN tag from the returned pointer.

## Control flow
- The helper delegates allocation to `__vmalloc_node()` and immediately normalizes the pointer with `kasan_reset_tag()` so the generic stack code sees a usable virtual address.

## Dependencies
- Depends on vmalloc, page-table, memory-layout, and thread-info constants such as `THREAD_ALIGN`.

## Integration points
- Used by generic VMAP stack support to guarantee ARM64 stacks share the same alignment needed for overflow detection.

## Risks
- Changing alignment semantics would break overflow detection assumptions mentioned in the file comment.
- Returning a tagged pointer instead of resetting the tag would leak KASAN state into stack setup paths.

## Test/build signals
- Mostly configuration-driven through VMAP stack support and KASAN presence; there is no local test harness.
