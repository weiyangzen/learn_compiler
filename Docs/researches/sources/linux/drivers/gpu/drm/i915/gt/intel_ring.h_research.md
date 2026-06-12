# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ring.h

## Purpose
`intel_ring.h` declares the ring-buffer API used by i915 request emission and legacy ringbuffer submission. It centralizes ring allocation, pinning, tail/head accounting, offset validation, and small inline helpers that enforce hardware alignment and cacheline constraints.

## Important APIs/data structures
- `intel_engine_create_ring()` allocates an `intel_ring` for an engine.
- `intel_ring_begin()` reserves command dwords in a request ring.
- `intel_ring_update_space()`, `intel_ring_reset()`, `intel_ring_pin()`, `intel_ring_unpin()`, `intel_ring_get()`, and `intel_ring_put()` manage ring space and lifetime.
- `intel_ring_advance()` verifies that emitted commands match the earlier reservation and that `emit` stays qword aligned.
- `intel_ring_wrap()`, `intel_ring_offset_valid()`, `intel_ring_offset()`, `intel_ring_set_tail()`, and `__intel_ring_space()` encode ring arithmetic around a power-of-two buffer.

## Control flow
Callers reserve space with `intel_ring_begin()`, write commands into the returned pointer, then call `intel_ring_advance()` to assert the final pointer matches `ring->emit`. Submission code converts command pointers back to ring offsets with `intel_ring_offset()` and publishes progress with `intel_ring_set_tail()`. Tail updates first run `assert_ring_tail_valid()`, which checks ring-local range, 8-byte alignment, and a hardware rule that tail must not advance behind head on the same cacheline.

## Dependencies
The header depends on `i915_gem.h` for `GEM_BUG_ON`, `i915_request.h` for `struct i915_request`, and `intel_ring_types.h` for `struct intel_ring`. It also relies on kernel helpers such as `kref_get`, `kref_put`, `READ_ONCE`, `IS_ALIGNED`, `round_down`, and `is_power_of_2`.

## Integration points
The legacy ring submission path uses these helpers when programming `RING_TAIL`, constructing request preambles, and validating ring state on resume/reset. Timeline and context code use ring offsets to connect request sequence state with command-buffer emission.

## Risks
The helpers use `GEM_BUG_ON` for invariants, so malformed offsets, non-power-of-two ring sizes, or mismatched command reservations are fatal in debug paths. The cacheline head/tail rule is subtle: stale `ring->head` is intentionally treated conservatively to avoid programming a tail that can hang hardware. The code assumes pointer arithmetic from `ring->vaddr` is valid and that ring positions are always qword aligned.

## Test/build signals
This header has no direct selftest include. Build coverage comes from every object that includes the ring API, especially `intel_ring_submission.c` and request emission code. Runtime validation is mostly through `GEM_BUG_ON` assertions and ring-submission selftests included from the implementation file.
