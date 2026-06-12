# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-reinit.cpp

## Purpose
Stress-tests repeated FDR reinitialization while another thread continuously executes instrumented code.

## Important APIs/Data Structures
Uses `std::atomic_flag`, `std::thread`, instrumented `func`, and XRay FDR select/init/patch/finalize/flush APIs.

## Control Flow
A worker thread spins on `func`; the main thread initializes FDR with `no_file_flush=true`, emits many calls, finalizes and flushes, then repeats that lifecycle three more times before stopping the worker.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
This is race-sensitive and is disabled on AArch64/ARM due to known intermittent failures.

## Test/Build Signals
RUN builds and runs with `XRAY_OPTIONS=verbosity=1`; success is no crash or assertion failure, with cleanup of `xray-log.fdr-reinit*`.
