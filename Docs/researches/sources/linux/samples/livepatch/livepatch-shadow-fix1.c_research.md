# Research: sources/linux/samples/livepatch/livepatch-shadow-fix1.c

## Purpose

Livepatch sample that fixes the leak in `livepatch-shadow-mod` by attaching leaked allocation pointers as shadow variables.

## Important APIs and Data Structures

Uses livepatch `klp_func` replacements for `dummy_alloc` and `dummy_free`, shadow variable APIs `klp_shadow_alloc()`, `klp_shadow_get()`, `klp_shadow_free()`, `klp_shadow_free_all()`, constructor/destructor callbacks, and `MODULE_INFO(livepatch, "Y")`.

## Control Flow

Patched allocation creates the dummy and leak allocation, stores the leak pointer in a `SV_LEAK` shadow variable, and returns the dummy. Patched free retrieves the shadow variable, frees the leak through a destructor if present, then frees the dummy. Exit frees any remaining `SV_LEAK` variables.

## Dependencies

Depends on livepatch core, livepatch shadow-variable API, slab allocation, and matching `struct dummy` layout/function names in the target module.

## Integration Points

Targets object `livepatch_shadow_mod`; intended to be loaded after the buggy module to demonstrate shadow variables extending existing objects.

## Risks

Dummy layout and target function names must stay in sync with the target module; dummies allocated before patching lack `SV_LEAK` and still leak; shadow cleanup must not double-free data.

## Test and Build Signals

Build with livepatch samples. Runtime signals are livepatch enablement, logs showing prevented leaks for patched allocations, and `klp_shadow_free_all()` cleanup on unload.
