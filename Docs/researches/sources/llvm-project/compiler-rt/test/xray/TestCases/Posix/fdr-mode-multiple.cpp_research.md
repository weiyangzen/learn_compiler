# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/fdr-mode-multiple.cpp

## Purpose
Extends the in-memory FDR test to prove FDR can be finalized, flushed, reinitialized, and used again.

## Important APIs/Data Structures
Uses the same XRay FDR lifecycle APIs as `fdr-mode-inmemory.cpp`, with a cumulative `buffers` counter over two full cycles.

## Control Flow
After one 11-buffer cycle, the program reinitializes `xray-fdr`, repatches, emits another large stream, processes buffers again, and expects the cumulative count to reach 22.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
The cumulative counter is intentional; resetting it or changing header-buffer processing would alter the expected value.

## Test/Build Signals
RUN checks `Buffers = 11` and `Buffers = 22` while verifying `no_file_flush=true` left no log files.
