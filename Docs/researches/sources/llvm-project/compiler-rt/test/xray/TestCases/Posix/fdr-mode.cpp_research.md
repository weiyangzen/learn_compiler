# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-mode.cpp

## Purpose
Tests file-backed FDR logging, duration threshold filtering, argument logging, and YAML conversion.

## Important APIs/Data Structures
Defines instrumented `fA`, `fB`, `fC`, and `fArg` with `clang::xray_log_args(1)`, and drives XRay FDR log lifecycle APIs.

## Control Flow
The test runs once with zero threshold to capture calls and once with a high threshold to exercise filtered output, then converts each log with `llvm-xray convert --symbolize`.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Timing thresholds and FDR record details are target-sensitive; several architectures are explicitly unsupported.

## Test/Build Signals
RUN uses `xray_mode=xray-fdr`, converts generated logs to YAML, and checks `TRACE` and `UNWRITE` FileCheck prefixes.
