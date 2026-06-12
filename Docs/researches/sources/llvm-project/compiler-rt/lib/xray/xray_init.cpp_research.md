# Research: sources/llvm-project/compiler-rt/lib/xray/xray_init.cpp

## Purpose

`xray_init.cpp` initializes the main XRay runtime, registers sled maps for the executable and DSOs, and optionally patches instrumentation points before `main`.

## Important APIs and Data Structures

The file defines global initialization state (`XRayInitialized`, `XRayFlagsInitialized`), mutexes, `XRayInstrMaps`, `XRayNumObjects`, `__xray_register_sleds()`, `__xray_init()`, `__xray_register_dso()`, and `__xray_deregister_dso()`. It uses weak section-boundary symbols for the instrumentation map and function index.

## Control Flow

`__xray_init()` serializes startup, checks MPROTECT, initializes flags once, verifies an instrumentation map exists, allocates the object table, registers the main binary as object 0, marks XRay initialized, and optionally calls `__xray_patch()`. DSO registration first forces main initialization, then appends a loaded object and optionally patches it. DSO deregistration validates the id and marks the object unloaded.

## Dependencies

It depends on sanitizer common utilities, file/control headers, XRay public interface, allocator, defs, flags, and internal interface declarations.

## Integration Points

`xray_interface.cpp` consumes the global object table to patch sleds and query function ids. `xray_dso_init.cpp` calls the DSO registration APIs. Constructors and preinit-array entries wire initialization into process startup.

## Risks

Object 0 is assumed to be the main executable. Too many functions or objects fail registration. Initialization must precede handler installation and patching. DSO unload marks objects inactive without unpatching, so patch callers must check loaded state.

## Test and Build Signals

Signals include startup tests with and without instrumentation maps, preinit/constructor behavior on supported platforms, DSO load/unload tests, max object/function checks, and `patch_premain` tests.
