# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/dso-dep-chains.cpp

## Purpose
Checks XRay object ID assignment and instrumentation across linked DSOs, dlopened DSOs, and DSO dependency chains under `RTLD_LOCAL` and `RTLD_GLOBAL`.

## Important APIs/Data Structures
Uses `__xray_set_handler`, `__xray_unpatch`, loader APIs, helper macros that generate one-function DSOs, and function ID decoding into object/function components.

## Control Flow
The executable links libraries `a` and `b->c`, loads `d` and `e->f`, calls each chain, unloads, repeats with global loading, and verifies object IDs are distinct and not reused in the checked windows.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The test assumes one instrumented function per generated DSO and stable loader dependency behavior on supported 64-bit targets.

## Test/Build Signals
RUN builds six shared libraries and an executable with XRay shared instrumentation; FileCheck captures object IDs and validates call nesting.
