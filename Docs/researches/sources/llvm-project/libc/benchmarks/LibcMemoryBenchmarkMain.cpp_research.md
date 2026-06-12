# Research: sources/llvm-project/libc/benchmarks/LibcMemoryBenchmarkMain.cpp

## Purpose
This file implements the standalone JSON-producing benchmark executable for one selected libc memory function implementation.

## Important APIs/Data Structures
It defines command-line options such as `--study-name`, `--size-distribution-name`, `--sweep-mode`, `--sweep-min-size`, `--sweep-max-size`, `--aligned-access`, `--output`, and `--num-trials`. Internal classes include `MemfunctionBenchmarkBase`, `MemfunctionBenchmarkSweep`, and `MemfunctionBenchmarkDistribution`.

## Control Flow
CMake selects a memory function by defining one `LIBC_BENCHMARK_FUNCTION_*` macro. `main()` parses options, checks environment requirements and alignment power-of-two constraints, selects sweep or distribution mode, runs trials through the generic `benchmark()` loop, and writes a serialized `Study` JSON document.

## Dependencies
It depends on `JSON.h`, generic and memory benchmark headers, memory distributions, libc namespace memory functions, LLVM command-line/error/filesystem/JSON/MathExtras/raw-stream utilities, C string support, and POSIX `isatty`/`fileno` for progress display.

## Integration Points
Per-implementation executables created by benchmark CMake compile this file with different function macros and names, enabling apples-to-apples JSON studies for memory routines.

## Risks
Debug builds are rejected by preprocessor error. Users must choose exactly one of sweep mode or a named distribution. `AlignedAccess` zero is documented as disabling randomization but is still converted through `MaybeAlign`, so command-line semantics need care.

## Test/Build Signals
Successful runs produce a JSON study on stdout or the requested output file. Fatal diagnostics signal invalid alignment, missing distribution, CPU scaling, or output-file errors.
