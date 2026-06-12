# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/patching-unpatching.cpp

## Purpose
C++ patch/unpatch baseline test for a single executable.

## Important APIs/Data Structures
Uses `__xray_set_handler`, `__xray_patch`, `__xray_unpatch`, `XRayEntryType`, a `called` flag, and one always-instrumented function.

## Control Flow
It exercises the same before-patch, after-patch, after-unpatch sequence as the C test.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
It does not inspect logs or function IDs, so it is a focused handler-state test.

## Test/Build Signals
RUN builds normally and with `-fno-xray-function-index`; FileCheck verifies handler activation only in the patched window.
