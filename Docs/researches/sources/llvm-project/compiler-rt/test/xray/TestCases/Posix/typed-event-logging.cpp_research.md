# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/typed-event-logging.cpp

## Purpose
Tests XRay typed event logging and typed event printer callback delivery.

## Important APIs/Data Structures
Uses `xray/xray_interface.h`, an always-instrumented `foo`, and a `myprinter(size_t type, const void *ptr, size_t size)` callback for event data.

## Control Flow
The program manually patches, exercises instrumented code and typed events, and validates that type and size reach the printer.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The API is platform-restricted and sensitive to typed-event payload size/type conventions.

## Test/Build Signals
RUN uses Linux aarch64/x86_64 targets with `patch_premain=false:verbosity=1` and FileCheck output checks.
