# Research: sources/linux/drivers/gpu/drm/i915/i915_perf.h

## Purpose
`i915_perf.h` is the public internal header for the i915 perf subsystem. It declares lifecycle hooks, DRM ioctl handlers, OA config helpers, context state integration, and timestamp frequency reporting used by the rest of the i915 driver.

## Important APIs/data structures
- Lifecycle APIs: `i915_perf_init`, `i915_perf_fini`, `i915_perf_register`, and `i915_perf_unregister`.
- Global policy APIs: `i915_perf_sysctl_register`, `i915_perf_sysctl_unregister`, and `i915_perf_ioctl_version`.
- DRM ioctl handlers: `i915_perf_open_ioctl`, `i915_perf_add_config_ioctl`, and `i915_perf_remove_config_ioctl`.
- OA integration helpers: `i915_oa_init_reg_state`, `i915_perf_get_oa_config`, and `i915_perf_oa_timestamp_frequency`.
- Refcount helpers: `i915_oa_config_get` wraps `kref_get_unless_zero`; `i915_oa_config_put` wraps `kref_put` with `i915_oa_config_release`.
- The header includes `i915_perf_types.h`, so users receive the definitions of `struct i915_perf`, `struct i915_oa_config`, stream state, OA ops, and related types.

## Control flow
- Driver bind code calls `i915_perf_init`, later `i915_perf_register` when userspace exposure is allowed. Unbind follows the inverse `unregister` then `fini` split.
- DRM ioctl dispatch calls the declared ioctl functions directly with standard `(struct drm_device *, void *, struct drm_file *)` signatures.
- Code that needs an OA config calls `i915_perf_get_oa_config`, then must release it with `i915_oa_config_put`.
- Context image setup calls `i915_oa_init_reg_state` for render engines so active OA state can be inserted into context state.

## Dependencies
- Depends on Linux `kref` and integer types.
- Forward declares DRM, i915, OA config, context, and engine structs to avoid unnecessary include expansion.
- Depends on `i915_perf_types.h` for concrete `struct i915_perf` and `struct i915_oa_config` declarations.

## Integration points
- Included by `i915_perf.c` for implementation and by `i915_query.c` for perf config queries.
- The ioctl declarations plug into i915 DRM ioctl tables outside this file.
- The OA config ref helpers are shared between config idr lookup, dynamic config lifetime management, and active perf streams.

## Risks
- Callers must honor OA config refcount discipline. Using a config without a successful `i915_oa_config_get` or forgetting `i915_oa_config_put` risks use-after-free or leaks.
- `i915_oa_config_get` assumes the pointer passed is valid enough for `kref_get_unless_zero`; callers must obtain it from protected storage such as the metrics idr under lock/RCU rules.
- The header exposes high-level lifecycle ordering but does not enforce the required init/register and unregister/fini sequence.

## Test/build signals
- Build success confirms all forward declarations and included type definitions remain compatible with implementation users.
- Runtime validation is indirect through successful perf init/register, ioctl dispatch, OA config lookup/release, and context-state setup.
- Refcount behavior should be covered by dynamic config add/remove while streams are open.
