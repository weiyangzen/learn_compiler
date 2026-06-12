# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fixedsize-logging.cpp

## Purpose
Confirms basic XRay logging creates a fixed-size log file and announces it at verbosity 1.

## Important APIs/Data Structures
Contains one always-instrumented `foo` and relies on `xray_mode=xray-basic` selected through `XRAY_OPTIONS`.

## Control Flow
The process patches before main, calls `foo`, and the runtime prints the log-file path.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
It validates file creation visibility, not log contents; diagnostic wording is part of the checked contract.

## Test/Build Signals
RUN checks the log-file announcement and function output, then removes `fixedsize-logging-*`.
