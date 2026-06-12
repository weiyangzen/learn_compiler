# Research: sources/gcc/libphobos/libdruntime/rt/dylib_fixes.c

## Purpose
This macOS-oriented shim ensures druntime initialization and termination run automatically when the runtime is loaded as a dynamic library.

## Important APIs/data structures
- Weak symbol: `_Dmain`.
- External runtime hooks: `rt_init()` and `rt_term()`.
- Constructor/destructor functions: `initializer` and `finalizer`.

## Control flow
- On library load, the constructor calls `rt_init()`.
- On library unload, the destructor calls `rt_term()`.
- `_Dmain` is declared weak so the runtime can coexist with clients that may or may not define a D entry point.

## Dependencies
- Depends on compiler support for constructor/destructor attributes.
- Assumes druntime exports `rt_init` and `rt_term`.

## Integration points
- Supports dynamic-library deployment on OS X/macOS, where startup/teardown behavior differs from normal executable paths.
- Bridges the object loader lifecycle to druntime global initialization.

## Risks
- The file is intentionally simple but assumes `rt_init`/`rt_term` are safe in dylib load/unload contexts.
- Ordering relative to other constructors/destructors can matter in complex embedding scenarios.

## Test/build signals
- No target guards in-file, but the source purpose is OS X-specific and would typically be selected via surrounding source lists.
- Constructor/destructor attributes are the main build/runtime signal that this file participates in loader-driven startup, not explicit user calls.
