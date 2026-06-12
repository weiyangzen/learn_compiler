# Research: sources/gcc/libphobos/testsuite/libphobos.shared/linkDR.c

## Purpose
This test harness validates the D runtime's library-loading API when the host itself is linked against runtime entry points. It loads a shared library named `lib.so`, runs its exported tests, unloads it through runtime wrappers, and then shuts the runtime down cleanly.

## Important APIs/data structures
- External runtime APIs expected from linked code: `rt_loadLibrary`, `rt_unloadLibrary`, `rt_init`, and `rt_term`.
- Uses `dlopen`-style symbol lookup indirectly by calling `dlsym` on the loaded `dlib` handle to find `runTests`.
- Builds the target shared library path from the directory portion of `argv[0]` plus `"lib.so"`.

## Control flow
- Call `rt_init()` and fail immediately if runtime initialization does not succeed.
- Construct the `lib.so` path beside the executable and load it with `rt_loadLibrary`.
- Resolve `runTests` from the returned handle and assert it succeeds.
- Unload the library with `rt_unloadLibrary`, then call `rt_term()`.
- Return `EXIT_SUCCESS` only if initialization, test execution, unload, and runtime termination all succeed.

## Dependencies
- Depends on linked runtime wrapper functions plus system `<dlfcn.h>` for `dlsym`.
- Requires a sibling shared library exporting `runTests`.
- Uses C standard library memory and string functions.

## Integration points
- Tests the boundary between libphobos runtime loader helpers and OS loader handles.
- Unlike `loadDR.c`, the runtime entry points are linked directly, so this file covers the "host already has runtime symbols" scenario.

## Risks
- Like `host.c`, it assumes `argv[0]` contains a slash.
- `dlsym` and `malloc` results are not separately validated before use beyond `assert(dlib)`.
- The contract for `rt_unloadLibrary` is trusted to preserve loader invariants; if it diverges from the raw `dlclose` semantics expected by tests, diagnosis will be coarse.

## Test/build signals
- Assertions catch missing `lib.so`, missing `runTests`, or runtime loader failures.
- A nonzero exit also signals runtime init/term failure even if `runTests` itself succeeds.
- The file specifically exercises the runtime-managed shared-library lifecycle rather than just linked-symbol calls.
