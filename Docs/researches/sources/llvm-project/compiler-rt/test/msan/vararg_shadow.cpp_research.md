# Research: sources/llvm-project/compiler-rt/test/msan/vararg_shadow.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/msan/vararg_shadow.cpp` is a regression test that exercises MemorySanitizer instrumentation, origins, interceptors, or runtime interfaces. The file focuses on `vararg_shadow.cpp` / vararg shadow, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `__attribute__`, `print_shadow`, `test1`, `test2`, `test`, `main`.

Data structures/classes declared locally: `my_va_list`, `IntInt`, `Int64Int64`, `DoubleDouble`, `Double4`, `DoubleFloat`, `LongDouble2`, `LongDouble4`.

Notable globals or test data: `gr_offs`, `vr_offs`, `gp_offset`, `fp_offset`, `tmp`, `kMsanParamTlsSize`, `a`, `b`, `args`.

Sanitizer/runtime APIs exercised: `__msan_test_shadow`, `__msan_dump_shadow`, `__msan_poison`, `__msan_print_shadow`.

External C/C++/POSIX APIs under test: `memset`, `strcmp`.

Headers show dependencies on `sanitizer/msan_interface.h`, `stdarg.h`, `stdint.h`, `stdio.h`, `string.h`.

Preprocessor feature switches/macros include `DEBUG_VARARG_SHADOW_TEST`, `TEST`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x7, #ifdef x7, if ( x2, for ( x7, often matching separate `RUN` macro variants. The lit flow has 14 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `sanitizer/msan_interface.h`, `stdarg.h`, `stdint.h`, `stdio.h`, `string.h`.

literal test flags/substitutions: `%clang`, `%clangxx`, `%run`, `FileCheck`.

Platform annotations: XFAIL: target={{(loongarch64|mips|powerpc64).*}}.

## Integration Points

Integrated through lit `RUN` commands that compile with MemorySanitizer-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemorySanitizer shadow/origin semantics and interceptor coverage for libc, POSIX, C++ ABI, and sanitizer-interface calls.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. The test depends on exact shadow poisoning and diagnostic offsets, so optimizer, interceptor, or ABI changes can shift expected reports.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clangxx_msan -fno-sanitize-memory-param-retval -fsanitize-memory-track-origins=0 -O3 %s -o %t; RUN: %run %t char 2>&1 | FileCheck %s --implicit-check-not="ArgShadow"; RUN: %run %t int 2>&1 | FileCheck %s --implicit-check-not="ArgShadow"; ... (14 total).

FileCheck/diagnostic anchors include 6 annotated expectation line(s), covering prefixes or messages such as: CHECK-COUNT-1: ArgShadow fn:test1 n:1 i:[[ARGI:[[:xdigit:]]{2}]] {{[^]]+}}] [[ARGI]]; CHECK-COUNT-4: ArgShadow fn:test1 n:4 i:[[ARGI:[[:xdigit:]]{2}]] {{[^]]+}}] [[ARGI]]; CHECK-COUNT-20: ArgShadow fn:test1 n:20 i:[[ARGI:[[:xdigit:]]{2}]] {{[^]]+}}] [[ARGI]]; CHECK-COUNT-1: ArgShadow fn:test2 n:1 i:[[ARGI:[[:xdigit:]]{2}]] {{[^]]+}}] [[ARGI]]; CHECK-COUNT-4: ArgShadow fn:test2 n:4 i:[[ARGI:[[:xdigit:]]{2}]] {{[^]]+}}] [[ARGI]]; ... .

The source declares gating annotations: XFAIL: target={{(loongarch64|mips|powerpc64).*}}.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%clangxx`, `%run`, `FileCheck`.
