# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/sanitizer_coverage_trace_loads_stores.cpp

## Purpose
exercises sanitizer coverage instrumentation behavior for `trace_loads_stores`; lit directives include CHECK, RUN, REQUIRES. Source comments indicate: Tests -fsanitize-coverage=trace-pc,trace-loads,trace-stores.

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`, `__sanitizer_cov_load1`, `__sanitizer_cov_load2`, `__sanitizer_cov_load4`, `__sanitizer_cov_load8`, `__sanitizer_cov_load16`, `__sanitizer_cov_store1`, `__sanitizer_cov_store2`, `__sanitizer_cov_store4`, `__sanitizer_cov_store8`, `__sanitizer_cov_store16`. Local functions/classes: `__sanitizer_cov_load1(uint8_t *addr)`, `__sanitizer_cov_load2(uint16_t *addr)`, `__sanitizer_cov_load4(uint32_t *addr)`, `__sanitizer_cov_load8(uint64_t *addr)`, `__sanitizer_cov_load16(__int128 *addr)`, `__sanitizer_cov_store1(uint8_t *addr)`, `__sanitizer_cov_store2(uint16_t *addr)`, `__sanitizer_cov_store4(uint32_t *addr)`, `__sanitizer_cov_store8(uint64_t *addr)`, `__sanitizer_cov_store16(__int128 *addr)`, `main()`. Data structures/globals detected: `sink`.

## Control Flow
Defined entry/helper units include `__sanitizer_cov_load1(uint8_t *addr)`, `__sanitizer_cov_load2(uint16_t *addr)`, `__sanitizer_cov_load4(uint32_t *addr)`, `__sanitizer_cov_load8(uint64_t *addr)`, `__sanitizer_cov_load16(__int128 *addr)`, `__sanitizer_cov_store1(uint8_t *addr)`, `__sanitizer_cov_store2(uint16_t *addr)`, `__sanitizer_cov_store4(uint32_t *addr)`, `__sanitizer_cov_store8(uint64_t *addr)`, `__sanitizer_cov_store16(__int128 *addr)`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdint.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 68 lines, 1955 bytes. Directive mix: 1 `REQUIRES`, 2 `RUN`, 15 `CHECK`. Representative lines: `REQUIRES: has_sancovcc,stable-runtime,x86_64`; `RUN: %clangxx -O0 %s -fsanitize-coverage=trace-pc,trace-loads,trace-stores -o %t`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: var1: [[ADDR:0x.*]]`; `CHECK: load1: [[ADDR]]`; `CHECK: store1: [[ADDR]]`; `CHECK: var2: [[ADDR:0x.*]]`; `CHECK: load2: [[ADDR]]`.
