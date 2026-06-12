# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-single-thread.cpp

## Purpose
Checks a single-thread FDR log can be emitted through legacy option spelling and converted to YAML.

## Important APIs/Data Structures
Uses an always-instrumented noinline `fn` and runtime configuration keys such as `xray_fdr_log` and `xray_fdr_log_func_duration_threshold_us`.

## Control Flow
The executable patches before main, calls `fn`, emits an FDR log, and the lit script converts the first log with `llvm-xray`.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The environment line uses legacy option names and unusual assignment syntax, so option parsing changes can affect it.

## Test/Build Signals
RUN selects the generated `fdr-logging-1thr-*` file and checks its YAML conversion with FileCheck.
