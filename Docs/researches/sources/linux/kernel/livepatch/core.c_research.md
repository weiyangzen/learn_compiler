# Research: sources/linux/kernel/livepatch/core.c

## Purpose
`core.c` is the livepatch subsystem coordinator. It registers livepatch modules, builds their sysfs representation, resolves livepatch relocation symbols, applies patches to already loaded objects, handles module load/unload notifications, and tears down disabled or replaced patches.

## Important APIs and Data Structures
Key globals are `klp_mutex`, the coarse subsystem lock, `klp_patches`, the active patch list, and `klp_root_kobj`, the `/sys/kernel/livepatch` root. Exported or cross-file APIs include `klp_enable_patch()`, `klp_apply_section_relocs()`, `klp_module_coming()`, `klp_module_going()`, `klp_find_section_by_name()`, `klp_free_patch_async()`, `klp_free_replaced_patches_async()`, `klp_unpatch_replaced_patches()`, and `klp_discard_nops()`.

## Control Flow
`klp_enable_patch()` validates a `struct klp_patch`, checks state compatibility, pins the module, initializes kobjects and object/function lists, then calls `__klp_enable_patch()`. Enabling initializes a transition, runs pre-patch callbacks, registers loaded objects through `klp_patch_object()`, starts the task transition, and tries to complete it. Disabling is driven by the `enabled` sysfs store path and `__klp_disable_patch()`.

## Dependencies
The file depends on module loading, kallsyms, ELF relocation helpers, sysfs/kobject lifetime, livepatch public structs, and the local `patch`, `state`, and `transition` modules.

## Integration Points
It integrates with module loader callbacks for late module patching, ftrace patching via `patch.c`, task consistency via `transition.c`, and livepatch state compatibility via `state.c`. Sysfs exposes patch state, transition, force, replace, stack order, and object patched status.

## Risks
Symbol lookup ambiguity, bad `.klp.sym.*` or `.klp.rela.*` naming, relocation ordering, module unload races, and kobject/module reference lifetime are the major hazards. Atomic replace adds dynamically allocated NOP functions, so cleanup must distinguish static and dynamic objects.

## Test/Build Signals
Build coverage requires `CONFIG_LIVEPATCH` and architecture relocation support. Runtime signals include `/sys/kernel/livepatch/*`, `pr_warn()` messages for callback or symbol failures, module load refusal on failed late patching, and transition completion notices.
