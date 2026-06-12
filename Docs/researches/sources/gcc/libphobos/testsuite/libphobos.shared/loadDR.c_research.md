# Research: sources/gcc/libphobos/testsuite/libphobos.shared/loadDR.c

## Purpose
This harness verifies that the D runtime can be loaded dynamically as a shared object, its loader-management entry points can be resolved at runtime, and those entry points can then load and unload a second shared library that exports `runTests`.

## Important APIs/data structures
- Direct loader APIs: `dlopen`, `dlsym`, `dlclose`.
- Runtime symbols resolved from the first handle: `rt_init`, `rt_term`, `rt_loadLibrary`, `rt_unloadLibrary`.
- Secondary symbol resolved from the loaded test library: `runTests`.
- Uses a `goto Lexit` cleanup pattern so the runtime shared object is always closed before return.

## Control flow
- Require exactly one argument beyond the program name; otherwise fail immediately.
- `dlopen(argv[1], RTLD_LAZY)` loads the runtime shared object and asserts success.
- Resolve runtime entry points with `dlsym`.
- Call `rt_init()`. If it fails, skip library testing and jump to the shared cleanup path.
- Construct the sibling `lib.so` path relative to `argv[0]`, load it with `rt_loadLibrary`, resolve `runTests`, assert success, and unload it with `rt_unloadLibrary`.
- If `rt_term()` succeeds, set the result to `EXIT_SUCCESS`.
- `Lexit` closes the runtime handle with `dlclose` and returns the accumulated result.

## Dependencies
- System dynamic loader, runtime shared object path passed in `argv[1]`, and a colocated `lib.so`.
- C standard library allocation and string helpers.
- Assumes the runtime shared object exposes all four required loader-management symbols with compatible signatures.

## Integration points
- Complements `linkDR.c` by covering the case where the host starts without any direct runtime linkage.
- Validates the runtime as a plugin-like component that can bootstrap itself and then manage further library loads.

## Risks
- `dlsym` results for the runtime entry points are not checked explicitly before first call.
- The same `argv[0]` slash assumption appears here.
- The test relies on a strict two-stage loader stack; failures can come from the OS loader, runtime initialization, runtime wrapper APIs, or the secondary library, but the file reports them mostly through assertions and exit status.

## Test/build signals
- `EXIT_SUCCESS` requires all of: runtime load, symbol resolution, runtime init, secondary library load, `runTests`, runtime-managed unload, runtime term, and final `dlclose`.
- Assertion failures highlight loader or symbol problems early.
- The argument-count check makes invocation shape part of the test contract.
