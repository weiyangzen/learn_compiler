# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/dlopen.cpp

## Purpose
Verifies that XRay can patch, unpatch, and repatch instrumentation in an executable and a DSO loaded with `dlopen`.

## Important APIs/Data Structures
Uses `__xray_set_handler`, `__xray_patch`, `__xray_unpatch`, `XRayEntryType`, `dlopen`, `dlsym`, `dlclose`, and always-instrumented executable/DSO functions.

## Control Flow
The split-file test builds `testlib.so` and `main.o`, loads the DSO, resolves the mangled function, installs a handler, calls both functions patched, unpatches and calls both again, repatches and repeats, then unloads the DSO.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Mangled-symbol lookup and strict output ordering are brittle if the function signature, loader behavior, or XRay status enum formatting changes.

## Test/Build Signals
RUN builds shared and executable objects with `-fxray-instrument -fxray-shared`, runs with `XRAY_OPTIONS=patch_premain=true`, and FileCheck verifies enter/exit handler lines and successful patch status.
