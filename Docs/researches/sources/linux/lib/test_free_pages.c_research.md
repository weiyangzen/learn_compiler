# Research: sources/linux/lib/test_free_pages.c

## Purpose
- Stress-tests `free_pages()` with speculative page references to check that freeing high-order pages does not leak memory, both with and without `__GFP_COMP`.

## Important APIs/Data Structures
- `test_free_pages(gfp_t gfp)` loops one million times allocating an order-3 page block, taking an extra page reference, freeing the block, then dropping the reference.
- `m_in()` runs the helper for `GFP_KERNEL` and `GFP_KERNEL | __GFP_COMP`.
- `m_ex()` is an empty module exit hook.

## Control Flow
- On module load, the test logs the GFP mode, runs the allocation/free loop, logs the second mode, runs again, and reports completion.
- The simulated speculative reference models page-cache style transient references across a free path.
- No explicit assertion is made; leaks or refcount bugs are expected to be caught by kernel memory diagnostics.

## Dependencies
- Depends on page allocator APIs, `virt_to_page()`, page refcount helpers, and module infrastructure.
- Requires enough memory and time to run two million order-3 allocation cycles.

## Integration Points
- Integrates as a loadable `lib/` test module for allocator regression testing.
- Useful with debug page allocator, refcount, leak, or sanitizer configurations.

## Risks
- The long tight loop can be expensive on small systems and may create allocation pressure.
- The code assumes `__get_free_pages()` succeeds; a NULL address would produce an invalid `virt_to_page()` conversion.

## Test/Build Signals
- Build signal is successful module compilation.
- Runtime pass signal is reaching `Test completed` without allocator warnings, refcount splats, or leaks reported by enabled debug infrastructure.
