# Research: sources/linux/kernel/livepatch/state.c

## Purpose
`state.c` tracks semantic system states modified by livepatches and checks whether a new patch can coexist with already installed patches. It supports cumulative livepatch replacement by comparing state ids and versions.

## Important APIs and Data Structures
The file iterates each patch's `struct klp_state` array with the local `klp_for_each_state()` macro. Exported APIs are `klp_get_state()` and `klp_get_prev_state()`. The internal compatibility checks are `klp_is_state_compatible()` and `klp_is_patch_compatible()`.

## Control Flow
`klp_get_state()` scans a single patch for a requested state id. `klp_get_prev_state()` can only run during a transition and returns the latest matching state before `klp_transition_patch` in the active patch list. `klp_is_patch_compatible()` scans all installed patches and rejects a new patch if it cannot handle an older modified state.

## Dependencies
The file depends on livepatch public state structures, `klp_patches` iteration from `core.h`, and the current transition patch from `transition.h`.

## Integration Points
`core.c` calls `klp_is_patch_compatible()` before enabling a patch. Livepatch callbacks or patched code can use `klp_get_state()` and `klp_get_prev_state()` to migrate or reason about semantic state.

## Risks
Compatibility is only as accurate as patch-provided ids and versions. A cumulative replacement patch must list all previously modified states or enabling will fail. Misusing `klp_get_prev_state()` outside a transition triggers a WARN and returns NULL.

## Test/Build Signals
Useful tests exercise cumulative and non-cumulative livepatches with overlapping state ids and increasing versions. Build failures would indicate public livepatch state structure or transition symbol drift.
