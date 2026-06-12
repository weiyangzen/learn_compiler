# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/patch-premain-dso.cpp

## Purpose
Ensures pre-main patching covers both executable and directly linked DSO instrumentation.

## Important APIs/Data Structures
Uses `__xray_set_handler`, an executable always-instrumented function, and an external DSO function from split-file input.

## Control Flow
The executable links the DSO with rpath, installs the handler in `main`, and calls executable then DSO functions.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
It only observes calls after handler installation, so very early pre-main behavior is inferred from patched state.

## Test/Build Signals
RUN builds with `-fxray-shared`, runs `patch_premain=true,verbosity=1`, and checks handler enter/exit for both functions.
