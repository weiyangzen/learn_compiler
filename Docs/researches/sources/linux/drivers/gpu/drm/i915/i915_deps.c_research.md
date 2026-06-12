# Research: sources/linux/drivers/gpu/drm/i915/i915_deps.c

## Purpose
`i915_deps.c` implements a compact dependency-fence collector used by GT migration and related code. It stores refcounted `dma_fence` pointers, coalesces fences by context, can fall back to synchronous waits on allocation pressure, and can later wait all collected dependencies.

## Important APIs/Data Structures
- Public APIs: `i915_deps_init()`, `i915_deps_fini()`, `i915_deps_add_dependency()`, `i915_deps_add_resv()`, and `i915_deps_sync()`.
- `struct i915_deps` stores a single inline fence slot, an active fence-pointer array, number of dependencies, allocated size, and GFP flags.
- `I915_DEPS_MIN_ALLOC_CHUNK` sets the minimum heap allocation size when growing beyond the single inline slot.
- `i915_deps_grow()` handles array growth and wait-on-allocation-failure fallback.

## Control Flow
1. Initialization points `deps->fences` at the inline `single` slot with capacity one.
2. Adding a dependency ignores `NULL`, immediately handles already signaled fences, coalesces same-context fences by keeping the later fence, or grows the array and stores a referenced fence.
3. If array allocation fails, the new fence is waited synchronously according to `ttm_operation_ctx`; on wait/error failure, the collection is finalized.
4. Adding a reservation object iterates all read/write reservation fences under `dma_resv_assert_held()` and adds each dependency.
5. Sync iterates collected fences, honoring `no_wait_gpu`, waiting interruptibly or uninterruptibly as requested, and returns the first wait or fence error.
6. Finalization drops all fence references and frees the heap array when used.

## Dependencies
- Uses Linux `dma_fence` and `dma_resv` APIs.
- Uses TTM `struct ttm_operation_ctx` for no-wait and interruptible wait policy.
- Uses slab allocation and i915 allocation helper macros.

## Integration Points
- Intended for GT migration dependency collection and future async unbind/migration fence coalescing.
- Reservation-object integration lets callers import implicit synchronization fences from GEM/TTM resources.

## Risks
- On error from add paths, `i915_deps_fini()` is called internally; callers must not assume the collection remains valid with retained references after an error.
- Same-context coalescing ignores context zero, preserving all zero-context fences.
- Allocation-failure fallback can block unless `ctx->no_wait_gpu` rejects unsignaled fences.
- `i915_deps_fini()` does not reset fields after freeing; callers should not reuse without `i915_deps_init()`.

## Test/Build Signals
- Unit tests should cover single-fence inline storage, growth beyond one fence, same-context replacement, signaled-fence errors, allocation-failure fallback, `no_wait_gpu`, interruptible waits, and reservation-object iteration.
- Build signal is availability of TTM and dma-resv APIs.
