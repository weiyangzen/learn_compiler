# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-thread-order.cpp

## Purpose
Verifies multi-thread FDR logs convert correctly and preserve expected thread/function ordering markers.

## Important APIs/Data Structures
Uses atomics, `std::thread`, instrumented `f1`/`f2`, and FDR log lifecycle APIs.

## Control Flow
The program coordinates two thread paths, finalizes FDR logs, and the test converts all generated files from the output directory.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Thread scheduling can vary, so checks must remain focused on invariant ordering; target support is restricted.

## Test/Build Signals
RUN converts `%t/*` with `llvm-xray` and checks program output plus `TRACE` YAML records.
