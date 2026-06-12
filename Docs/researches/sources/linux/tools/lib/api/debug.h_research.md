# Research: sources/linux/tools/lib/api/debug.h

## Purpose
This public header defines libapi's logging callback type and callback configuration function.

## Important APIs/Data Structures
- Include guard: `__API_DEBUG_H__`.
- `typedef int (*libapi_print_fn_t)(const char *, ...);`.
- `void libapi_set_print(libapi_print_fn_t warn, libapi_print_fn_t info, libapi_print_fn_t debug);`.

## Control Flow
- No runtime control flow in the header; it defines the public ABI used by `debug.c` and callers.

## Dependencies
- No external includes are needed for the declarations.
- Implementation is provided by `sources/linux/tools/lib/api/debug.c`.

## Integration Points
- Installed as `include/api/debug.h` by the libapi makefile.
- Allows higher-level tools to integrate libapi diagnostics into their own logging systems.

## Risks
- The callback type is variadic but lacks a compiler format annotation.
- API does not expose getters or scoped configuration, so logging state is process-global.

## Test/Build Signals
- Consumers compile by including `api/debug.h` and linking with `libapi.a`.
- Tests can set callbacks and trigger code paths using `pr_warn`/`pr_info` internally.
