# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_user.c

## Purpose
`intel_engine_user.c` turns internally discovered engines into the stable user-visible engine namespace. It sorts engines, assigns UABI class and instance ids, renames engines for logs, builds the red-black lookup tree used by ioctl paths, fixes legacy ring indices, derives scheduler capabilities, and reports context isolation by UABI class.

## Important APIs/data structures
Public functions are `intel_engine_lookup_user()`, `intel_engine_add_user()`, `intel_engines_driver_register()`, `intel_engines_has_context_isolation()`, and `intel_engine_class_repr()`. The local `uabi_classes[]` table maps internal classes to DRM UABI classes, using `I915_NO_UABI_CLASS` for internal-only `OTHER_CLASS`. `struct legacy_ring` tracks class-local legacy execbuf ring numbering while iterating sorted engines.

## Control flow
Engine discovery adds each engine to `i915->uabi_engines_llist` through `intel_engine_add_user()`. Driver registration drains that lockless list with `llist_del_all()`, converts it to a normal list, sorts by UABI class and hardware instance, skips engines on GTs with unrecoverable errors, assigns UABI class/instance numbers, renames engines, inserts exposed engines into `i915->uabi_engines`, and validates lookup in debug selftest builds. After registration it calls `set_scheduler_caps()`, which intersects capabilities across all exposed engines so the global capability mask only advertises features available consistently.

## Dependencies
The file depends on Linux list sorting, lockless lists, red-black trees through `struct intel_engine_cs`, DRM debug printing, `i915_drv.h`, `intel_engine.h`, `intel_gt.h`, and GuC submission feature checks through `uc/intel_guc_submission.h`.

## Integration points
The red-black tree is the lookup surface for userspace engine class/instance requests. Engine names produced here are used in logging and debug output. The legacy index mapping keeps older execbuf default mappings aligned with the modern UABI order. Scheduler capability derivation feeds `i915->caps.scheduler`.

## Risks
The registration path assumes the sorted order and incremental right-child insertion preserve red-black ordering. Class mapping changes can break UABI compatibility if instance numbering shifts unexpectedly. Skipped incomplete engines affect class counts and lookup results. Global scheduler capability reporting is conservative because one engine lacking a feature disables that capability for all.

## Test/build signals
Debug selftest code validates every assigned class/instance lookup and context isolation consistency. Runtime signals include correct engine query results, stable engine names, scheduler capability bits, and legacy ring compatibility for existing execbuf users.
