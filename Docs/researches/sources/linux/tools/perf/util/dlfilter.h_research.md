# Research: sources/linux/tools/perf/util/dlfilter.h

## Purpose
This header defines perf's internal state object and call wrappers for `perf script --dlfilter` support.

## Important APIs/data structures
- `struct dlfilter` stores the shared-object path and handle, plugin private data, current session/event/sample/evsel/machine/address context, dlfilter ABI sample/address buffers, plugin lifecycle function pointers, filter function pointers, and exported callback table pointer.
- `dlfilter__new()`, `dlfilter__start()`, `dlfilter__do_filter_event()`, and `dlfilter__cleanup()` form the lifecycle API.
- Inline `dlfilter__filter_event()` and `dlfilter__filter_event_early()` guard null filter state and missing plugin callbacks before dispatch.
- `list_available_dlfilters()` and `get_filter_desc()` support user-facing discovery.

## Control flow
Callers create a filter with `dlfilter__new()`, start it once with a perf session, then use the inline wrappers as events are processed. The wrappers return zero when no filter or relevant callback is present, making the feature optional in event loops. Cleanup stops the filter, closes the shared object, and frees state.

## Dependencies
The header forward-declares most perf and ABI types and therefore depends on users including full definitions where needed. It also references `struct option` in the discovery function declaration through surrounding command infrastructure.

## Integration points
Event processing code integrates through the inline wrappers, while the implementation integrates with the public plugin ABI through `struct perf_dlfilter_fns`, `struct perf_dlfilter_sample`, and `struct perf_dlfilter_al`. The session pointer allows lifecycle callbacks to access session-scoped context indirectly through helper functions.

## Risks
`struct dlfilter` intentionally stores mutable per-event context, so it is not a reentrant or thread-independent object unless higher-level code serializes access. Plugin function pointers are optional; callers must use the wrappers or perform equivalent checks. ABI structs are owned by the event dispatch frame, so plugins must not retain pointers beyond the callback unless the ABI explicitly says they may copy data.

## Test/build signals
Compile tests should cover users that include only this header plus required forward declarations. Runtime tests should verify null-filter no-op behavior, early and normal callback dispatch, lifecycle cleanup after partial initialization failure, and discovery function declarations matching command option code.
