# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/logging-modes.cpp

## Purpose
Verifies registration and use of a custom XRay logging mode.

## Important APIs/Data Structures
Defines `printing_handler`, `next_buffer`, mode init/finalize/flush callbacks, `process_buffer`, and uses `XRayBuffer` plus log status enums.

## Control Flow
The program registers mode `custom`, selects it, initializes with string and binary config, patches, calls `callme`, finalizes, processes one synthetic buffer, flushes, and checks missing-mode selection.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The synthetic buffer validates API flow rather than real records; callback contracts must remain aligned with XRay mode registration.

## Test/Build Signals
RUN builds with `-fxray-modes=none` and checks handler output around `called me!`.
