# Research: sources/linux/scripts/gcc-plugins/stackleak_plugin.c

## Purpose
`stackleak_plugin.c` implements a GCC plugin that tracks the deepest kernel stack usage by inserting calls to `__sanitizer_cov_stack_depth()` after dynamic stack allocation and initially in functions, then removing unnecessary instrumentation once final frame sizes are known.

## Important APIs/data structures
- Plugin arguments: `track-min-size`, `arch`, `disable`, and `verbose`.
- `track_function_decl` is the GGC-rooted declaration for `__sanitizer_cov_stack_depth`.
- `stackleak_instrument` is a generated GIMPLE pass inserted before `optimized`.
- `stackleak_cleanup` is a generated RTL pass inserted before `*free_cfg`.
- Helpers insert either normal GIMPLE calls or x86 inline asm calls when `no_caller_saved_registers` support is present.

## Control flow
Plugin init validates version and arguments, creates pass registration structures, registers start-unit/GGC/pass callbacks, or exits early when disabled. The GIMPLE pass instruments `alloca()` sites and function entries unless special leaf-function cases apply. The RTL cleanup pass keeps instrumentation for functions with `alloca()` or large frames and deletes it otherwise.

## Dependencies
It depends on `gcc-common.h`, GIMPLE and RTL pass generators, GCC frame-size APIs, cgraph updates, and architecture-specific assumptions for x86 `current_stack_pointer` asm instrumentation.

## Integration points
Kbuild passes plugin arguments based on stackleak configuration. Runtime support must provide `__sanitizer_cov_stack_depth()` and, for x86 asm optimization, `current_stack_pointer`.

## Risks
Pass ordering is essential: inserting calls after frame size is known would be too late, but cleanup before final frame size would be inaccurate. Architecture-specific asm is guarded but still fragile. Sections such as `.noinstr.text`, `.entry.text`, and init sections are intentionally skipped.

## Test/build signals
Signals include verbose instrumentation logs, GIMPLE/RTL dumps showing insertions and removals, no instrumentation in excluded sections, and retained tracking for `alloca()` or frames at/above `track-min-size`.
