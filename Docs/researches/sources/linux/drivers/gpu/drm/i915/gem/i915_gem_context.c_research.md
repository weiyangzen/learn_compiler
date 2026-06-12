# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_context.c

## Purpose
`i915_gem_context.c` implements i915 GEM context creation, delayed proto-context finalization, engine-map construction, context parameter ioctls, VM create/destroy ioctls, lifecycle shutdown, stale engine cleanup, reset statistics, and module setup for context handle LUT allocation.

## Important APIs/Data Structures
- Public lifecycle/ioctl functions: `i915_gem_context_open()`, `i915_gem_context_close()`, `i915_gem_context_create_ioctl()`, `i915_gem_context_destroy_ioctl()`, `i915_gem_context_getparam_ioctl()`, `i915_gem_context_setparam_ioctl()`, `i915_gem_context_reset_stats_ioctl()`, `i915_gem_vm_create_ioctl()`, and `i915_gem_vm_destroy_ioctl()`.
- Lookup and reference helpers: `i915_gem_context_lookup()`, `i915_gem_context_release()`, `i915_gem_engines_iter_next()`.
- Proto-context path: `proto_context_create()`, `set_proto_ctx_param()`, `set_proto_ctx_engines()`, `set_proto_ctx_vm()`, `set_proto_ctx_sseu()`, and `finalize_create_context_locked()`.
- Engine construction: `default_engines()`, `user_engines()`, `intel_context_set_gem()`, `perma_pin_contexts()`, and `alloc_engines()`.
- Shutdown and cleanup: `context_close()`, `engines_idle_release()`, `kill_context()`, `kill_engines()`, `lut_close()`, and `i915_gem_context_release_work()`.

## Control Flow
File open initializes per-file xarrays for real contexts, proto-contexts, and VMs, then creates and registers default context id 0. New context creation validates capability, wedge and ban state, constructs a proto-context, applies create extensions, and either finalizes immediately on graphics version greater than 12 or stores the proto-context for delayed finalization. Delayed finalization happens on lookup when a reserved context id has no real context but has a proto-context.

Context parameter setting is split between proto-contexts and live contexts. VM and engine arrays are only accepted on proto-contexts to avoid live races. Other live parameters update flags, priority, SSEU, persistence, or debug context image state. Engine-array extensions validate physical, load-balanced, bonded, and parallel submission layouts before creating `intel_context` instances.

Close/destroy removes contexts from xarrays, marks them closed, swaps out engine arrays, waits for active engine retirement through software fences, revokes or kills unfinished work when necessary, clears handle/VMA LUT state, removes client tracking, and drops the final reference through deferred work.

## Dependencies
- GT and scheduler dependencies: `intel_context`, engine lookup/user APIs, GuC submission checks, heartbeat/reset helpers, timelines, rings, GPU commands, and scheduler caps.
- GEM dependencies: file-private state, VM/PPGTT handling, request activity, object/VMA LUTs, software fences, and tracing.
- DRM/userspace dependencies: syncobj, user extension walking, capability checks, copy_to/from_user, and uAPI structs.
- PXP integration for protected contexts and runtime PM wakerefs.

## Integration Points
- Execbuf uses context lookup and engine arrays to map user engine indices to `intel_context` execution targets.
- VM ioctls and context VM parameters share the per-file `vm_xa`.
- Client accounting receives accumulated per-engine runtime when old engine arrays retire.
- Reset/error code updates guilty/active counts read by reset-stats ioctl.
- Protected content contexts coordinate with PXP session start and runtime PM.

## Risks
- Proto-context delayed creation is race-sensitive and relies on `proto_context_lock` plus coordinated `context_xa`/`proto_context_xa` state.
- Engine close/kill paths juggle RCU, software fences, active request references, and reset fallback; ordering mistakes can leak pinned contexts or reset too broadly.
- User engine extension validation has many platform and submission-mode restrictions, especially for bonding and parallel submit.
- Live context image injection is debug-only and intentionally racy if userspace configures a context concurrently with execution.
- Persistent/non-persistent behavior depends on hangcheck, preemption, and engine reset capabilities.

## Test/Build Signals
- Selftests included under `CONFIG_DRM_I915_SELFTEST`: `mock_context.c` and `i915_gem_context.c`.
- Build signals include xarray, RCU, and user extension API coverage.
- Runtime validation includes GEM context create/destroy, context parameter, VM bind/create/destroy, engine map, parallel submit, protected content, reset stats, and close-with-active-work tests.
- Failures often appear as `-EINVAL`/`-ENOENT` uAPI errors, leaked contexts, hung requests, or reset/ban behavior changes.
