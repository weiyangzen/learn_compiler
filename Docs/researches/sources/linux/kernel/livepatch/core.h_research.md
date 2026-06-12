# Research: sources/linux/kernel/livepatch/core.h

## Purpose
`core.h` is the internal livepatch core interface shared by the livepatch implementation files. It exposes the global lock and patch list, common iteration helpers, patch cleanup entry points, replacement helpers, object loaded-state logic, and callback wrappers.

## Important APIs and Data Structures
The header declares `extern struct mutex klp_mutex` and `extern struct list_head klp_patches`. It defines `klp_for_each_patch()` and `klp_for_each_patch_safe()` around the active patch list. It declares cleanup and replacement functions: `klp_free_patch_async()`, `klp_free_replaced_patches_async()`, `klp_unpatch_replaced_patches()`, and `klp_discard_nops()`.

## Control Flow
The inline callback helpers centralize pre/post behavior. `klp_pre_patch_callback()` calls an object's optional `pre_patch` callback and records whether a later post-unpatch callback is allowed. `klp_post_patch_callback()`, `klp_pre_unpatch_callback()`, and `klp_post_unpatch_callback()` call optional object callbacks at the matching lifecycle points.

## Dependencies
It depends on `<linux/livepatch.h>` for `struct klp_patch`, `struct klp_object`, callback definitions, list members, and livepatch state fields.

## Integration Points
`core.c`, `transition.c`, and `patch.c` use these declarations to coordinate patch list traversal, callback execution, and object loaded checks. `klp_is_object_loaded()` defines the shared rule that vmlinux is always loaded while module objects require `obj->mod`.

## Risks
Because these helpers are inlined into several paths, callback state such as `post_unpatch_enabled` must remain consistent across error handling, forced transitions, and module unload cleanup. The patch-list helpers assume callers hold `klp_mutex` unless they are in a documented lockless path.

## Test/Build Signals
Failures here surface as compile-time linkage errors when internal function names drift, or as runtime callback ordering problems in livepatch enable, disable, replace, and module load/unload tests.
