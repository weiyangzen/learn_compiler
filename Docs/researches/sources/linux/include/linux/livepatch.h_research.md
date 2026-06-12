# Research: sources/linux/include/linux/livepatch.h

## Purpose
Defines the kernel livepatch core interface: patch, object, function, state metadata, transition helpers, shadow variable APIs, module load hooks, and relocation support.

## Important APIs/Data Structures
Key structures are `struct klp_func`, `struct klp_object`, `struct klp_state`, and `struct klp_patch`. Iteration macros traverse static arrays and dynamic lists. Public APIs include `klp_enable_patch`, `klp_module_coming`, `klp_module_going`, `klp_copy_process`, `klp_update_patch_state`, `klp_patch_pending`, shadow-object allocation/free helpers, state lookup helpers, and `klp_apply_section_relocs`.

## Control Flow
With `CONFIG_LIVEPATCH`, patch modules describe objects and functions, `klp_enable_patch` registers and transitions them, module coming/going hooks bind patches to late-loaded modules, and per-task state is updated until the transition completes. Without livepatch, most helpers are no-op stubs returning success or false.

## Dependencies
Includes module, ftrace, completion, list, livepatch external callback definitions, and scheduler transition helpers. It references kobjects, work structs, completions, tasks, modules, and ELF relocation data.

## Integration Points
Integrates with ftrace redirection, module loading, sysfs kobjects, task flags, scheduler switching, and livepatch module tooling.

## Risks
Patch state has subtle `patched`/`transition` combinations. Incorrect symbol names or `old_sympos` values can patch the wrong function or fail. Shadow data lifetime and forced transitions require careful cleanup.

## Test/Build Signals
Configuration controls most compilation. Runtime signals include sysfs livepatch state, task `TIF_PATCH_PENDING`, module load/unload behavior, successful relocation application, and transition completion.
