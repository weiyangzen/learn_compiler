# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/patching-unpatching-dso.cpp

## Purpose
Tests explicit patch/unpatch transitions for a linked DSO and executable together.

## Important APIs/Data Structures
Uses `__xray_set_handler`, `__xray_patch`, `__xray_unpatch`, `XRayPatchingStatus`, a `called` flag, and instrumented executable/DSO functions.

## Control Flow
With pre-main patching disabled, it calls functions before patching, patches and calls both, unpatches and calls both again.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The flag only indicates some handler traffic; FileCheck sequence carries the stronger behavioral assertion.

## Test/Build Signals
RUN checks no handler before patching, handler output while patched, and no handler after unpatching.
