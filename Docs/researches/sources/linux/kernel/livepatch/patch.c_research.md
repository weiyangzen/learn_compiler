# Research: sources/linux/kernel/livepatch/patch.c

## Purpose
`patch.c` implements the livepatch ftrace redirection layer. It maps each original function to a `struct klp_ops` ftrace hook and manages a stack of replacement `struct klp_func` entries so livepatches can be layered or removed.

## Important APIs and Data Structures
`klp_ops` instances are held on the local `klp_ops` list. Each contains an ftrace ops object and a `func_stack`, where the first livepatch function is the active target. Exported internal APIs are `klp_find_ops()`, `klp_patch_object()`, `klp_unpatch_object()`, `klp_unpatch_objects()`, and `klp_unpatch_objects_dynamic()`.

## Control Flow
`klp_patch_object()` iterates object functions and calls `klp_patch_func()`. If no ftrace hook exists for `old_func`, a `klp_ops` is allocated, a filter IP is installed, and the ftrace handler is registered. If one exists, the new function is pushed onto the stack. Unpatching removes a function from the stack and unregisters ftrace only when the stack becomes singular.

## Dependencies
The file depends on ftrace, RCU list operations, livepatch structs, and transition state values from `transition.h`.

## Integration Points
`core.c` calls this when enabling patches and when loading or unloading patched modules. `transition.c` queries `klp_find_ops()` for stack safety checks. The ftrace handler uses `current->patch_state` and `func->transition` to choose either the new function or the previous/original implementation.

## Risks
The ftrace handler is lockless and noinstr-sensitive, so memory barriers and RCU ordering are critical. Incorrect stack ordering, premature function removal, or missing ftrace synchronization can redirect execution to freed code. NOP functions intentionally avoid changing the instruction pointer.

## Test/Build Signals
Build requires ftrace IP modification support used by livepatch. Runtime signals include ftrace registration/filter errors, WARNs from invalid patch state, and livepatch transition tests that exercise stacked patches, atomic replace, and unpatching.
