# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_state2.c

## Purpose
Livepatch module testing migratable system state for cumulative livepatches.

## Important APIs/Data Structures
Uses `klp_get_prev_state`, `klp_get_state`, `CONSOLE_LOGLEVEL_STATE_VERSION 2`, state callbacks, and `klp_patch.replace = true`.

## Control Flow
On patching, it reuses previous state memory if present or allocates new storage. Post-patch either takes over prior state or stores and changes `console_loglevel`. Unpatch either passes state back to a previous patch or restores/frees it when no previous state exists.

## Dependencies
Depends on livepatch state migration APIs, printk globals, and slab allocation.

## Integration Points
Used by `test-state.sh` for takeover, compatible cumulative patches, reload, and cleanup scenarios. Included by `test_klp_state3.c`.

## Risks
Ownership transfer of `state->data` must match livepatch stack order to avoid double-free or lost restoration. Expected messages are precise.

## Test/Build Signals
Passing logs include "already allocated", "taking over", "passing back", or allocation/restoration messages as appropriate.
