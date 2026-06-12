# Research: sources/llvm-project/compiler-rt/tools/gwp_asan/options_parser_fuzzer.cpp

## Purpose
Provides a libFuzzer harness for the GWP-ASan optional options parser.

## Important APIs/Data Structures
Implements `LLVMFuzzerTestOneInput`, uses `FuzzedDataProvider`, and calls `gwp_asan::options::initOptions` with consumed bytes as a string.

## Control Flow
Each fuzz input is converted to one parser string; success is returning zero without crash, assertion, or sanitizer report.

## Dependencies
Depends on libFuzzer's `FuzzedDataProvider` and `gwp_asan/optional/options_parser.h`.

## Integration Points
Built by the GWP-ASan CMake fuzzer target with the parser implementation.

## Risks
It checks robustness rather than semantic option results; embedded NUL handling follows `c_str()` parser behavior.

## Test/Build Signals
Runtime signal is libFuzzer finding parser crashes or sanitizer failures.
