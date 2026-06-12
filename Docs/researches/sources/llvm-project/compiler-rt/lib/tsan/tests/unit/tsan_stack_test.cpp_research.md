# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/unit/tsan_stack_test.cpp

## Purpose
This file tests TSan stack trace container behavior for variable-size and buffered stack traces.

## Important APIs/data structures
It uses `VarSizeStackTrace`, `BufferedStackTrace`, template helpers `TestStackTrace` and `TestTrim`, and stack trace fields from sanitizer common.

## Control flow
Template helpers initialize traces, inspect stored PCs, and test trimming behavior. Tests run the same logic for variable-size and buffered traces.

## Dependencies
It depends on `tsan_sync.h`, `tsan_rtl.h`, gtest, and string utilities.

## Integration points
Stack traces feed report symbolization, stack depot entries, and trace replay reconstruction.

## Risks
Different stack trace implementations must preserve compatible semantics for size, trace buffer, and trimming. Off-by-one errors affect report top frames.

## Test/build signals
Passing stack trace tests indicates basic PC storage and trimming behavior are stable.
