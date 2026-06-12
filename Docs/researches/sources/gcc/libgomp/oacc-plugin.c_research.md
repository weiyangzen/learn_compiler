# Research: sources/gcc/libgomp/oacc-plugin.c

## Purpose
Exposes a narrow plugin-facing OpenACC bridge from libgomp. The file lets plugins retrieve thread-local OpenACC state, default launch dimensions, and profiling dispatch access without depending on larger internal implementation details.

## Important APIs/Data Structures
- `GOMP_PLUGIN_async_unmap_vars`
- `GOMP_PLUGIN_goacc_thread`
- `GOMP_PLUGIN_acc_thread`
- `GOMP_PLUGIN_acc_default_dim`
- `GOMP_PLUGIN_goacc_profiling_dispatch`
- `struct goacc_thread`: returned directly or used to expose `target_tls`.

## Control Flow
- `GOMP_PLUGIN_async_unmap_vars` is intentionally obsolete and immediately terminates with `gomp_fatal`.
- `GOMP_PLUGIN_goacc_thread` simply returns the current thread's `goacc_thread()` pointer.
- `GOMP_PLUGIN_acc_thread` extracts the plugin-owned `target_tls` field from the current `goacc_thread`, returning `NULL` when no thread state exists.
- `GOMP_PLUGIN_acc_default_dim` validates the requested dimension index against `GOMP_DIM_MAX` and returns `goacc_default_dims[i]`.
- `GOMP_PLUGIN_goacc_profiling_dispatch` forwards directly into `goacc_profiling_dispatch`.

## Dependencies
- `libgomp.h` for fatal handling and `goacc_default_dims`.
- `oacc-plugin.h`, `oacc-int.h`, and `acc_prof.h`.

## Integration Points
- Consumed by libgomp plugins that need thread state, default dimensions, or profiling callback dispatch.
- Forms part of the plugin ABI declared in `oacc-plugin.h`.

## Risks
- Returning raw internal thread pointers exposes plugin code to libgomp layout stability concerns.
- The obsolete `GOMP_PLUGIN_async_unmap_vars` remains exported only to fail fast; stale plugins calling it will crash.
- `GOMP_PLUGIN_acc_default_dim` hard-fails on invalid dimension indices.

## Test/Build Signals
- Very small adapter layer; correctness depends mostly on ABI stability.
- Plugin integration tests should cover both null-thread and active-thread cases.
