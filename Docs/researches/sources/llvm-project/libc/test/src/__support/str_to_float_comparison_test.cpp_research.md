# Research: sources/llvm-project/libc/test/src/__support/str_to_float_comparison_test.cpp

## Purpose
Compares libc `strtof` and `strtod` results against raw IEEE-754 encodings from a parse-number dataset, tracking exact failures separately from one-bit rounding differences.

## Important APIs/Data Structures
Defines `ParseResult` counters, `ParseStatus`, `hexCharToU32`, `fastHexToU32`, `fastHexToU64`, `parseLine`, `checkBuffer`, `checkFile`, and `updateStatus`. Uses libc `strtof`, `strtod`, `bit_cast`, `fopen`, `fgets`, `fclose`, `getenv`, `strdup`, `strtok`, and `printf`.

## Control Flow
The test uses an embedded six-line buffer unless the `FILES` environment variable names comma-separated external files. Each line is parsed at fixed offsets, converted, bit-cast, compared, and summarized.

## Dependencies
Depends on libc stdio, stdlib, string, bit, and stdint proxy headers plus the unit-test framework.

## Integration Points
Bridges public conversion APIs with external conformance data in the format used by `parse-number-fxx-test-data`.

## Risks
The parser assumes uppercase fixed-width hex fields and fixed column offsets. It allows at most one failure or bit-diff per file internally, but the final assertions require zero totals.

## Test/Build Signals
Passing signal is `ParseStatus::SUCCESS` with `totalFails`, `totalBitDiffs`, and all detailed bit-diff counters equal to zero.
