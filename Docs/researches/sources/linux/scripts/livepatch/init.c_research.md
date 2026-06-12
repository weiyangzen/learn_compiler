# Research: sources/linux/scripts/livepatch/init.c

## Purpose
`init.c` supplies generic init/exit code for a generated livepatch kernel module.

## Important APIs/Data Structures
It uses global `static struct klp_patch *patch`, generated section `.init.klp_objects`, extension structs `klp_object_ext` and `klp_func_ext`, runtime structs `klp_patch`, `klp_object`, `klp_func`, and `klp_callbacks`, plus livepatch APIs `klp_find_section_by_name()`, `klp_enable_patch()`, and `klp_for_each_object_static()`.

## Control Flow
`livepatch_mod_init()` locates generated object metadata, allocates a null-terminated `klp_object` array, allocates per-object null-terminated function arrays, copies names/functions/sympos/callbacks, sets `patch->mod`, `patch->objs`, and replace mode, then enables the patch. Error paths free partial allocations. `livepatch_mod_exit()` frees per-object function arrays, object array, and patch.

## Dependencies
It depends on Linux kernel module infrastructure, slab allocation, and livepatch headers. Generated metadata sections must be present for successful initialization.

## Integration Points
Livepatch build tooling links this into generated livepatch modules and supplies `.init.klp_objects` metadata.

## Risks
The error cleanup loop appears intended to free prior object function arrays; correctness depends on using the right object index. Missing metadata returns `-EINVAL`. Replace mode changes with `KLP_NO_REPLACE`.

## Test/Build Signals
Build signals are successful module compilation and module metadata `MODULE_INFO(livepatch, "Y")`. Runtime signals are `klp_enable_patch()` success or targeted init errors such as `nothing to patch`.
