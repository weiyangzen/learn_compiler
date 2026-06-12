# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/profiling-single-threaded.cpp

## Purpose
Single-thread companion test for XRay profiling mode and no-flush behavior.

## Important APIs/Data Structures
Uses instrumented `f0 -> f1 -> f2`, XRay profiling mode APIs, and a `process_buffer` counter.

## Control Flow
The program selects profiling, patches, initializes, performs the call chain, finalizes, processes buffers, and flushes; lit runs with and without no-flush.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
It validates lifecycle and file emission, not semantic profile contents.

## Test/Build Signals
RUN expects two `xray-log.profiling-single-*` files after two executions.
