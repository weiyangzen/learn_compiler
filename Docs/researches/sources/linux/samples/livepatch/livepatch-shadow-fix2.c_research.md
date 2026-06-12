# Research: sources/linux/samples/livepatch/livepatch-shadow-fix2.c

## Purpose

Second shadow-variable livepatch sample that adds a per-dummy check counter while retaining the leak fix on free.

## Important APIs and Data Structures

Uses `klp_shadow_get_or_alloc()` for `SV_COUNTER`, `klp_shadow_get/free/free_all()`, livepatch replacements for `dummy_check` and `dummy_free`, and livepatch patch metadata.

## Control Flow

Patched `dummy_check` ensures a counter shadow variable exists and increments it before evaluating expiration. Patched `dummy_free` frees any leak shadow variable, logs and removes the counter shadow variable, and frees the dummy. Exit cleans up remaining counter shadows.

## Dependencies

Depends on livepatch shadow-variable APIs, target module function names/layout, and prior or concurrent leak shadow variable semantics from fix1.

## Integration Points

Targets `livepatch_shadow_mod` and is intended to layer on top of `livepatch-shadow-fix1` in the sample workflow.

## Risks

Layering assumptions matter: without fix1, `SV_LEAK` may not exist for many objects; allocation with `GFP_NOWAIT` can fail silently; target layout drift breaks the replacement functions.

## Test and Build Signals

Build with livepatch samples. Runtime signals are counter logs on dummy free, continued leak prevention for shadowed leaks, and cleanup of `SV_COUNTER` shadows on unload.
