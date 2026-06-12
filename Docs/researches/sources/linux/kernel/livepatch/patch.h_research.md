# Research: sources/linux/kernel/livepatch/patch.h

## Purpose
`patch.h` defines the internal interface for livepatch function patching through ftrace. It documents the central `struct klp_ops` abstraction and exports object-level patch and unpatch helpers to the rest of the livepatch subsystem.

## Important APIs and Data Structures
`struct klp_ops` contains a global-list `node`, a `func_stack` of `struct klp_func` entries for one original function, and the registered `struct ftrace_ops`. The header declares `klp_find_ops()`, `klp_patch_object()`, `klp_unpatch_object()`, `klp_unpatch_objects()`, and `klp_unpatch_objects_dynamic()`.

## Control Flow
The header itself has no executable flow, but its contract is stack-based: the front of `func_stack` wins, and replacing one function version is done by adding or removing `klp_func` nodes rather than rewriting all users.

## Dependencies
It includes `<linux/livepatch.h>`, `<linux/list.h>`, and `<linux/ftrace.h>` for livepatch object definitions, list mechanics, and ftrace hook storage.

## Integration Points
`patch.c` implements this API. `core.c` uses it to patch loaded objects and remove patches from unloading modules. `transition.c` uses `klp_find_ops()` to inspect current function stacks while checking whether tasks can safely switch patch states.

## Risks
The API exposes internals whose users must already hold the proper livepatch synchronization or be in a documented lockless path. `klp_unpatch_objects_dynamic()` is specialized for atomic replace NOP cleanup and can be wrong if used for ordinary static patch objects.

## Test/Build Signals
Compile-time users validate the interface. Runtime validation comes from livepatch stacking, replacement, module unload, and transition tests where ftrace redirection must remain consistent while functions are added and removed.
