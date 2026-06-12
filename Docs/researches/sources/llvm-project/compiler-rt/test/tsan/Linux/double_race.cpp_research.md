# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/double_race.cpp

## Purpose
tests ThreadSanitizer behavior for `double_race`; lit directives include CHECK, CHECK-NOT, RUN. Source comments indicate: A reproducer for a known issue. See reference to double_race.cpp in tsan_rtl_report.cpp for an explanation..

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`, `pthread_create`, `pthread_join`, `__sanitizer_report_error_summary`, `__tsan_symbolize_external`. Local functions/classes: `main()`. Data structures/globals detected: `buf`, `nreport`, `kEventPCBits`.

## Control Flow
Defined entry/helper units include `main()`. Control flow notable for thread creation, FileCheck validation.

## Dependencies
direct includes/imports: `"../test.h"`, `<memory.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; symbolizer path and debug-info dependence; locale/libc formatting differences.

## Test/Build Signals
Source size: 51 lines, 1428 bytes. Directive mix: 1 `RUN`, 4 `CHECK`, 3 `CHECK-NOT`. Representative lines: `RUN: %clangxx_tsan -O1 %s -o %t && %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: WARNING: ThreadSanitizer: data race`; `CHECK: Write of size 8 at {{.*}} by thread T1:`; `CHECK: #0 {{.*}}memset`; `CHECK: #{{[12]}} Thread`; `CHECK-NOT: bad PC passed to __tsan_symbolize_external`; `CHECK-NOT: __sanitizer_report_error_summary`; `CHECK-NOT: WARNING: ThreadSanitizer: data race`.
