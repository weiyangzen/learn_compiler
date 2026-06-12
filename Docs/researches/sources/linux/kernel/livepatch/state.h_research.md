# Research: sources/linux/kernel/livepatch/state.h

## Purpose
`state.h` is the small internal declaration point for livepatch state compatibility checking.

## Important APIs and Data Structures
It declares `bool klp_is_patch_compatible(struct klp_patch *patch);`. The relevant data structure is `struct klp_patch`, specifically its state array as defined by the public livepatch API.

## Control Flow
The header contains no executable logic. It allows the core enable path to ask the state module whether a candidate patch can be enabled over the current active patch stack.

## Dependencies
It includes `<linux/livepatch.h>` for `struct klp_patch` and uses normal C linkage between `core.c` and `state.c`.

## Integration Points
`core.c` calls `klp_is_patch_compatible()` while holding `klp_mutex` before it initializes and enables a patch. `state.c` provides the implementation and uses `core.h` and `transition.h` for active-patch traversal.

## Risks
Because this header intentionally exposes only one function, callers cannot inspect partial compatibility detail. Any future state API expansion should keep the same locking assumptions: compatibility is evaluated against the live patch list while serialized by the livepatch core.

## Test/Build Signals
Compile-time errors here indicate mismatch between the state module and core enable path. Runtime validation is visible when incompatible livepatches are rejected before ftrace patching begins.
