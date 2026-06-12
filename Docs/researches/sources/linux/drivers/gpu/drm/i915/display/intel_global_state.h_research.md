# Research: sources/linux/drivers/gpu/drm/i915/display/intel_global_state.h

## Purpose
Declares the data model and API for display-global atomic objects whose state participates in i915 atomic commits outside normal DRM object state.

## Important APIs/Data Structures
- `struct intel_global_state_funcs` supplies per-object duplicate and destroy callbacks.
- `struct intel_global_obj` links an object into the display global object list and points at the current state.
- `struct intel_global_state` tracks owning object, containing atomic state, optional commit dependency, refcount, and `changed/serialized` flags.
- Prototypes cover object lifecycle, state lookup, swap/clear, locking/serialization, commit setup/wait/done, and serialization query.

## Control Flow
The header's contract requires objects to be initialized with an initial state and funcs, atomic users to duplicate via `intel_atomic_get_global_obj_state()`, mark changed or serialized through lock helpers, then rely on swap/clear and commit dependency functions during commit lifecycle.

## Dependencies
Uses Linux `kref` and `list_head` plus forward declarations for i915 display and atomic state.

## Integration Points
Included by global-state-owning display modules and the atomic core that coordinates commit lifecycle.

## Risks
Callback implementations must allocate compatible derived state objects and destroy them correctly. Misusing `changed` or `serialized` can skip hardware state swaps or fail to serialize dependent commits.

## Test/Build Signals
Compile coverage for all global state users. Runtime validation through atomic commit stress, dependency waits, and cleanup assertions.
