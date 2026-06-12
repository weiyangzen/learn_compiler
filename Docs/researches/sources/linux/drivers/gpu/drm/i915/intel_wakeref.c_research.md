# Research: sources/linux/drivers/gpu/drm/i915/intel_wakeref.c

## Purpose
Implements generic i915 wakeref lifecycle helpers that acquire runtime PM on first use, call subsystem get/put callbacks, defer final release, and provide auto-delay wakerefs.

## Important APIs/data structures
Implements `__intel_wakeref_get_first()`, `__intel_wakeref_put_last()`, `__intel_wakeref_init()`, `intel_wakeref_wait_for_idle()`, `intel_wakeref_auto*()`, and `intel_ref_tracker_show()`. Uses `struct intel_wakeref`, callback ops, delayed work, mutexes, atomics, timers, and optional ref trackers.

## Control flow
First acquisition takes a runtime PM wakeref, locks the wakeref mutex, stores the PM cookie, and invokes `ops->get()`. Final put may run synchronously or schedule delayed work; it invokes `ops->put()` and releases runtime PM only if the callback completes. Auto wakeref extends suspend delay through a timer.

## Dependencies
Depends on `intel_runtime_pm`, Linux wait-bit, timers, workqueues, mutexes, refcounting, and DRM printing.

## Integration points
Used by i915 subsystems needing nested resource activation on top of runtime PM. The auto wakeref is embedded in `intel_runtime_pm` for userfault mmap suspend delay handling.

## Risks
Callback failures retain the wakeref and require the callback owner to reschedule release. Async put ordering depends on delayed work and the wakeref mutex. Misbalanced counts trigger debug BUGs.

## Test/build signals
Debug builds use stronger `BUG_ON` behavior and ref tracker output. Idle waits and final driver release checks expose leaked or stuck wakerefs.
