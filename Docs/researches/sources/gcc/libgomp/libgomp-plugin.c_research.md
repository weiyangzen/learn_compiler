# Research: sources/gcc/libgomp/libgomp-plugin.c

## Purpose
`libgomp-plugin.c` exports a small set of non-hidden bridge functions so offload plugins can use `libgomp` allocation, diagnostics, and target-launch helpers without reaching into hidden internals directly.

## Important APIs/Data Structures
- Allocation bridges: `GOMP_PLUGIN_malloc`, `GOMP_PLUGIN_malloc_cleared`, `GOMP_PLUGIN_realloc`.
- Diagnostic bridges: `GOMP_PLUGIN_debug`, `GOMP_PLUGIN_error`, `GOMP_PLUGIN_fatal`.
- Target bridge: `GOMP_PLUGIN_target_rev`.
- All functions are simple wrappers over `gomp_malloc`, `gomp_vdebug`, `gomp_verror`, `gomp_vfatal`, and `gomp_target_rev`.

## Control Flow
- Each exported function forwards directly to the internal runtime helper with minimal translation.
- The variadic debug/error/fatal wrappers build a `va_list`, then dispatch into the shared runtime formatting paths.
- `GOMP_PLUGIN_target_rev` passes a reverse-argument-launch request through to the core target runtime.

## Dependencies
- Depends on `libgomp.h` and the ABI declarations in `libgomp-plugin.h`.
- Uses `stdlib.h` only indirectly through the forwarded runtime helpers.

## Integration Points
- Plugins implementing the `GOMP_OFFLOAD_*` contract include `libgomp-plugin.h` and link against these exported symbols.
- Diagnostic behavior is intentionally unified with the main runtime through `error.c`.
- Allocation behavior stays consistent with internal runtime expectations because plugins use the same allocators.

## Risks
- This file is ABI glue: any signature drift relative to `libgomp-plugin.h` breaks plugin loading.
- `GOMP_PLUGIN_fatal` terminates the process through the shared fatal path, so plugin misuse has process-wide consequences.
- Because these functions are explicitly non-hidden, visibility mistakes here would show up at dynamic-link time.

## Test/Build Signals
- Very small forwarding layer; main verification is successful plugin linkage and symbol resolution.
- Variadic formatting paths should match the runtime's diagnostics exactly.
- Offload/plugin integration tests are the main place this file gets exercised.
