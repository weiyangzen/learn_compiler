# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-mode-inmemory.cpp

## Purpose
Validates FDR mode with in-memory buffer processing and no file flushing.

## Important APIs/Data Structures
Uses `__xray_log_select_mode`, `__xray_log_init_mode`, `__xray_patch`, `__xray_log_finalize`, `__xray_log_process_buffers`, `__xray_log_flushLog`, `XRayBuffer`, and counters for calls and buffers.

## Control Flow
The program initializes `xray-fdr`, patches, calls an instrumented function enough times to fill buffers, finalizes, processes buffers through a lambda, flushes, and prints the observed buffer count.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The exact count depends on FDR exposing one header buffer plus ten data buffers; runtime buffer layout changes require expectation updates.

## Test/Build Signals
RUN uses `-fxray-modes=xray-fdr`, `XRAY_FDR_OPTIONS=no_file_flush=true`, checks `Buffers = 11`, and asserts no matching log files were created.
