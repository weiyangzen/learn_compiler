# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/profiling-multi-threaded.cpp

## Purpose
Verifies XRay profiling mode lifecycle and flush behavior in a multi-threaded program.

## Important APIs/Data Structures
Uses instrumented `f0 -> f1 -> f2`, `std::thread`, XRay log select/init/finalize/process/flush APIs, and a buffer counter.

## Control Flow
The test runs once with `no_flush=1` and once normally; the program selects profiling mode, patches, emits calls from multiple threads, finalizes, processes buffers, and flushes.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Buffer contents are not checked; thread scheduling affects profile details but not the coarse file-count signal.

## Test/Build Signals
RUN expects one generated `xray-log.profiling-multi-*` file across both runs.
