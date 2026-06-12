# Research: sources/linux/tools/perf/util/perf-hooks.h

## Purpose
`perf-hooks.h` declares the perf hook descriptor model and public registry APIs.

## Important APIs/data structures
`perf_hook_func_t` is a `void (*)(void *ctx)` callback. `struct perf_hook_desc` stores the hook name, a pointer to the installed function pointer, and a hook context pointer. X-macro expansion from `perf-hooks-list.h` declares generated function pointers and descriptors. Public APIs are `perf_hooks__invoke`, `perf_hooks__recover`, `perf_hooks__set_hook`, and `perf_hooks__get_hook`.

## Control flow
Users install a hook by name with `perf_hooks__set_hook`, retrieve with `perf_hooks__get_hook`, and invoke through descriptors, usually via generated `__perf_hook_desc_<name>` objects.

## Dependencies
The header depends on the hook list X-macro and standard function pointer semantics. The implementation adds error-pointer behavior for unknown names.

## Integration points
Included by code that defines hook points or installs hook callbacks. The generated descriptor symbols provide stable hook identities.

## Risks
Hook names and generated symbol names are coupled to the X-macro identifiers. Callers of `perf_hooks__get_hook` must handle `ERR_PTR(-ENOENT)` rather than assuming null for missing hooks.

## Test/build signals
Build validates X-macro expansion and symbol generation. Runtime tests should set, get, invoke, and recover hook callbacks.
