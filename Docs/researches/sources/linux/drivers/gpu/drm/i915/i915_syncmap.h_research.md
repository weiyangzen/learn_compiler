# Research: sources/linux/drivers/gpu/drm/i915/i915_syncmap.h

## Purpose
`i915_syncmap.h` exposes the opaque syncmap interface for tracking the latest synchronized seqno per fence context.

## Important APIs/data structures
It forward-declares `struct i915_syncmap`, defines `KSYNCMAP` as radix fanout 16, and declares `i915_syncmap_init()`, `i915_syncmap_set()`, `i915_syncmap_is_later()`, and `i915_syncmap_free()`.

## Control flow
Users initialize a root pointer to NULL, query whether a context/seqno is already covered, set newer synchronization points after emitting waits, and free the map when the owning timeline no longer needs it.

## Dependencies
The header includes Linux integer types and deliberately hides the tree layout from callers.

## Integration points
Intel timeline code and request dependency construction use this API to avoid redundant software-fence or semaphore dependencies.

## Risks
Callers pass `struct i915_syncmap **` because the implementation updates the pointer as a lookup cache. Treating it as a stable root value would be incorrect.

## Test/build signals
Build verifies opaque usage. Runtime/selftest coverage confirms set/is-later/free behavior and context ID distribution handling.
