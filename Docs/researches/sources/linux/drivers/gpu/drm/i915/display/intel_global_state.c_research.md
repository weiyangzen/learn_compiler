# Research: sources/linux/drivers/gpu/drm/i915/display/intel_global_state.c

## Purpose
Implements i915 display "global object" atomic state management for non-CRTC/plane resources that still need atomic duplication, locking, swapping, serialization, dependency waits, and cleanup.

## Important APIs/Data Structures
- `struct intel_global_objs_state` stores object pointer plus current/old/new states in an atomic transaction.
- `struct intel_global_commit` contains a `kref` and completion used to serialize dependent commits.
- Public APIs initialize/cleanup objects, get old/new/global state, swap/clear state, lock or serialize global state, set up commit dependencies, wait for dependencies, mark commit done, and query serialization coverage.

## Control Flow
When an atomic state first requests a global object, the code asserts at least one modeset lock is held, expands the transaction array, duplicates object state, refs the old state, and records both. If a new global state is marked changed, swap requires all CRTC locks, replaces `obj->state`, and keeps the old state in the atomic transaction for rollback/cleanup. Serialized states allocate a new completion; changed nonserialized states carry the previous commit. Later commits wait for old completions and complete new serialized commits after hardware programming.

## Dependencies
Uses DRM modeset locks/acquire contexts, i915 atomic/display types, kernel `kref`, completions, lists, memory allocation, and object-specific duplicate/destroy callbacks.

## Integration Points
Used by display subsystems with global state objects, likely bandwidth/watermark/power resources. Integrates with atomic transaction lifetime through i915's `intel_atomic_state`.

## Risks
Locking discipline is central: read access requires a modeset lock, write/changed state requires all CRTC locks. Missing completion signaling can time out later commits. Reference counts must balance old/new state retention across clear, swap, and object cleanup.

## Test/Build Signals
Build catches structure/API drift with atomic state. Runtime signals include absence of "Global state not read locked" warnings, no 10-second dependency timeouts, balanced krefs during cleanup, and correct serialized behavior under overlapping atomic commits.
