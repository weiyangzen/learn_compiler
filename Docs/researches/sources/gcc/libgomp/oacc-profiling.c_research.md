# Research: sources/gcc/libgomp/oacc-profiling.c

## Purpose
Implements libgomp's OpenACC profiling interface support: callback registration, enable/disable controls, optional `ACC_PROFLIB` loading, per-thread/global dispatch gating, setup of default profiling structures, and callback invocation.

## Important APIs/Data Structures
- `struct goacc_prof_callback_entry`: linked-list node with callback pointer, reference count, enabled flag, and next pointer.
- Global state: `goacc_prof_enabled`, `goacc_prof_callbacks_enabled[]`, `goacc_prof_callback_entries[]`, `goacc_prof_lock`.
- `goacc_profiling_initialize`
- `acc_prof_register`, `acc_prof_unregister`
- `acc_prof_lookup`
- `acc_register_library`
- `_goacc_profiling_dispatch_p`, `_goacc_profiling_setup_p`
- `goacc_profiling_dispatch`

## Control Flow
- Initialization sets the profiling mutex, marks all event types enabled, and optionally parses `ACC_PROFLIB` as a semicolon-separated list of shared libraries to `dlopen`.
- `acc_prof_register` enables the global fast-path flag on first use, validates event/register kinds, handles toggle special cases, and appends or prepends callback records depending on whether the event is a start or end event.
- `acc_prof_unregister` mirrors registration logic: global/per-thread toggles are handled specially, and normal unregister decrements reference counts until entries can be removed.
- `_goacc_profiling_dispatch_p` checks per-thread enablement and the global enable array under lock; it also asserts non-nesting when requested.
- `_goacc_profiling_setup_p` installs `prof_info` and `api_info` pointers into the current `goacc_thread` unless profiling is already active for an outer construct, then fills default field values.
- `goacc_profiling_dispatch` locks the callback registry, checks whether the event type is globally enabled, and calls each enabled registered callback in list order.

## Dependencies
- `libgomp.h`, `oacc-int.h`, `acc_prof.h`, `secure_getenv.h`.
- `<dlfcn.h>` when `PLUGIN_SUPPORT` is enabled for `ACC_PROFLIB` loading.
- Thread state from `goacc_thread()`.

## Integration Points
- All other OpenACC runtime files call the `_GOACC_PROFILING_*` helpers defined in `oacc-int.h` and implemented here.
- External profiling tools interact through `acc_prof_register`/`acc_prof_unregister` and optional `ACC_PROFLIB` shared libraries.
- Plugin code can dispatch events through `GOMP_PLUGIN_goacc_profiling_dispatch`.

## Risks
- `acc_register_library` is a hard `gomp_fatal("TODO")`, so code expecting library self-registration through that public entry point will fail.
- Profiling callbacks execute under `goacc_prof_lock`; callbacks that reenter profiling-sensitive runtime paths can deadlock unless callers carefully avoid nesting.
- The global fast-path flag is one-way enabled and never disabled, favoring simplicity over dynamic overhead minimization.
- Event ordering for end events depends on reverse-order registration achieved by prepending at register time; subtle list changes would alter callback semantics.

## Test/Build Signals
- Uses `_Static_assert` to guarantee common-field layout compatibility across `acc_event_info` variants.
- Behavior diverges based on `PLUGIN_SUPPORT`; loader paths need coverage when dynamic profiling libraries are enabled.
- Good tests should exercise global toggles, per-thread toggles, duplicate registration reference counts, and nested-construct suppression.
