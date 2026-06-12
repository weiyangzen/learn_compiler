# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_context_types.h

## Purpose
`i915_gem_context_types.h` defines the core data structures backing i915 GEM contexts, proto-contexts, engine arrays, engine-array iterators, and user-specified engine descriptions.

## Important APIs/Data Structures
- `struct i915_gem_engines` holds a sparse array of `intel_context *`, a destruction fence, a context backpointer, and either stale-list or RCU-free linkage.
- `struct i915_gem_engines_iter` tracks iteration over an engine array.
- `enum i915_gem_engine_type` distinguishes invalid, physical, balanced, and parallel engine entries.
- `struct i915_gem_proto_engine` stores user requested physical/virtual/parallel engine data and optional SSEU config.
- `struct i915_gem_proto_context` stores mutable creation-time parameters before a real context is finalized.
- `struct i915_gem_context` stores device/file/client links, engine array, optional syncobj, VM, refcount, user flags, scheduler attrs, protected-content state, LUTs, hang counters, and stale engine tracking.

## Control Flow
No functions are implemented, but the comments describe the proto-context control model: context ids may initially reserve `context_xa` slots while mutable state lives in `proto_context_xa`, and real context creation occurs when lookup requires an executable context.

## Dependencies
- Includes kernel primitives for atomics, lists, kref, mutexes, radix tree, RCU, and types.
- Includes `gt/intel_context_types.h`, `i915_scheduler.h`, and `i915_sw_fence.h`.
- Forward declares device, file-private, VM, timeline, ring, and pid structures.

## Integration Points
- Consumed by `i915_gem_context.c` and `i915_gem_context.h`.
- Engine arrays are used by execbuf to map user indices to hardware contexts.
- Proto-context structures support uAPI compatibility for older userspace that set VM/engine params after create.
- Context client/runtime fields integrate with DRM client accounting and reset statistics.

## Risks
- The structures encode concurrency contracts in comments rather than types; misuse of `proto_context_lock`, `engines_mutex`, `ctx->mutex`, RCU, or stale locks can cause races.
- Flexible engine arrays require allocation with enough trailing storage; direct stack allocation would be invalid.
- The context flags are bit indices, not masks, so callers must use bit operations consistently.
- Protected-content fields require lifecycle coordination with runtime PM and PXP session state.

## Test/Build Signals
- Compile coverage catches layout and include dependency errors.
- Runtime validation comes from context creation, engine map, proto-context, VM sharing, reset, and protected-content tests.
- Selftests in `i915_gem_context.c` exercise many invariants indirectly.
