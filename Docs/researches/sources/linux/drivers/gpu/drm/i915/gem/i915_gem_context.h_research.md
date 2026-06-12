# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_context.h

## Purpose
`i915_gem_context.h` exposes the internal GEM context API, inline flag helpers, reference helpers, VM accessors, engine-array locking, engine lookup, iteration, module init/exit, LUT allocation, and SSEU validation.

## Important APIs/Data Structures
- Flag helpers cover closed state, no-error-capture, bannable, recoverable, persistence, low-level user-engine state, and protected-content state.
- Lifecycle declarations mirror `i915_gem_context.c` ioctls and file open/close hooks.
- Reference helpers: `i915_gem_context_get()` and `i915_gem_context_put()`.
- VM helpers: `i915_gem_context_vm()`, `i915_gem_context_has_full_ppgtt()`, and `i915_gem_context_get_eb_vm()`.
- Engine helpers: `i915_gem_context_lock_engines()`, `i915_gem_context_unlock_engines()`, `i915_gem_context_get_engine()`, `i915_gem_engines_iter_init()`, and `for_each_gem_engine`.

## Control Flow
The header contains inline logic for flag manipulation, reference counting, RCU-protected engine lookup, and choosing the execution VM. Engine lookup returns `-ENOENT` if a context has been closed and `-EINVAL` for invalid indices.

## Dependencies
- Includes `i915_gem_context_types.h`, `gt/intel_context.h`, `i915_drv.h`, `i915_gem.h`, `i915_scheduler.h`, and `intel_device_info.h`.
- Relies on lockdep, RCU, kref, GT, VM, and scheduler primitives.

## Integration Points
- Used by execbuf, request submission, VM code, reset/error paths, and GEM ioctls needing context access.
- The `for_each_gem_engine` macro standardizes iteration over sparse engine arrays.
- `i915_gem_context_get_eb_vm()` bridges context-local PPGTT and global GGTT execution paths.

## Risks
- Inline helpers assume correct locking: `i915_gem_context_vm()` requires `ctx->mutex`, and engine accessors require RCU or `engines_mutex`.
- `i915_gem_context_has_full_ppgtt()` asserts consistency between `ctx->vm` and platform full-PPGTT support; misuse on partially initialized contexts can trip `GEM_BUG_ON`.
- `i915_gem_context_set_closed()` asserts the context is not already closed, making double-close bugs fatal in debug builds.

## Test/Build Signals
- Build coverage is broad because many GEM/GT files include this header.
- Functional signal comes through context selftests, execbuf engine selection, VM parameter tests, and close/destroy races.
