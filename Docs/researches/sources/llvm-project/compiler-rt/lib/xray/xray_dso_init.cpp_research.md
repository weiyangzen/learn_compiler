# Research: sources/llvm-project/compiler-rt/lib/xray/xray_dso_init.cpp

## Purpose

`xray_dso_init.cpp` provides constructor and destructor hooks for instrumented shared libraries so their XRay sled maps are registered with, and later deregistered from, the main XRay runtime.

## Important APIs and Data Structures

The file references weak hidden section-boundary symbols for `__start_xray_instr_map`, `__stop_xray_instr_map`, `__start_xray_fn_idx`, and `__stop_xray_fn_idx`. It stores the returned object id in static `__xray_object_id` and calls `__xray_register_dso()` and `__xray_deregister_dso()`.

## Control Flow

At DSO load, `__xray_init_dso()` runs as a priority-zero constructor and registers the DSO's sled and function-index ranges. At DSO unload, `__xray_finalize_dso()` runs as a priority-zero destructor and deregisters the saved object id.

## Dependencies

It depends on sanitizer atomics indirectly through included runtime headers, `xray_defs.h`, `xray_flags.h`, and `xray_interface_internal.h`. Apple builds provide empty placeholder section arrays as a temporary build workaround.

## Integration Points

The main runtime in `xray_init.cpp` owns the global object table. `xray_interface.cpp` later patches objects by object id and consults the loaded flag set during deregistration.

## Risks

Registration must happen after the main runtime is available and before patching attempts target the DSO. Deregistration deliberately marks the object unloaded without unpatching, so any stale patch attempts must respect the loaded flag. Empty Apple arrays are called out as build-only and likely not runtime-complete.

## Test and Build Signals

Signals include DSO instrumentation tests that load and unload shared libraries, object-id validity during patching, no crashes when a DSO has no usable XRay map, and successful Darwin builds despite the placeholder arrays.
