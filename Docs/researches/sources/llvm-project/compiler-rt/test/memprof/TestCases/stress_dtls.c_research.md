# Research: sources/llvm-project/compiler-rt/test/memprof/TestCases/stress_dtls.c

## Purpose

`sources/llvm-project/compiler-rt/test/memprof/TestCases/stress_dtls.c` is a regression test that exercises MemProfiler instrumentation/runtime behavior. The file focuses on `stress_dtls.c` / stress dtls, compiling a small program and checking sanitizer diagnostics or clean execution through lit `RUN` lines.

## Important APIs and Data Structures

Functions/entry points: `main`.

Notable globals or test data: `my_tls`, `Functions`, `stack`, `i`, `dtls`, `NULL`, `num_threads`, `num_libs`, `lib`, `buf`, `t`.

External C/C++/POSIX APIs under test: `dlopen`, `dlerror`, `dlsym`, `pthread_create`, `pthread_join`.

Headers show dependencies on `assert.h`, `dlfcn.h`, `pthread.h`, `stdint.h`, `stdio.h`, `stdlib.h`.

Preprocessor feature switches/macros include `SO_NAME`, `_GNU_SOURCE`, `MAX_N_FUNCTIONS`, `DTLS_SIZE`.

## Control Flow

Execution enters `main`, prepares local buffers/objects or OS resources, deliberately initializes or poisons selected state, calls the API under test, and validates the sanitizer result with assertions and FileCheck-visible output. Branching/variant structure is visible through #if x2, #ifndef x2, if ( x5, for ( x3, often matching separate `RUN` macro variants. The lit flow has 9 `RUN` line(s), so the same source may be compiled with different defines, sanitizer options, or expected-failure polarity.

## Dependencies

Headers: `assert.h`, `dlfcn.h`, `pthread.h`, `stdint.h`, `stdio.h`, `stdlib.h`.

literal test flags/substitutions: `%clang`, `%run`, `FileCheck`.

Platform annotations: REQUIRES: memprof-64-bits.

## Integration Points

Integrated through lit `RUN` commands that compile with MemProfiler-oriented substitutions and compare stdout/stderr with FileCheck or command exit status. Connects to MemProfiler allocation profiling, profile dumping, and stack/context reporting checks.

## Risks

Platform annotations are part of correctness; broadening support can make the test fail on unsupported libc, kernel, or architecture combinations. OS interactions can be sensitive to kernel/libc behavior, resource limits, ASLR, signal timing, or descriptor cleanup.

## Test and Build Signals

Primary build/test signals are the lit `RUN` lines: RUN: %clang_memprof -x c -DSO_NAME=f0 %s -shared -o %t-f0.so -fPIC; RUN: %clang_memprof -x c -DSO_NAME=f1 %s -shared -o %t-f1.so -fPIC; RUN: %clang_memprof -x c -DSO_NAME=f2 %s -shared -o %t-f2.so -fPIC; ... (9 total).

FileCheck/diagnostic anchors include 11 annotated expectation line(s), covering prefixes or messages such as: CHECK: ==__tls_get_addr:; CHECK: Creating thread 0; CHECK: ==__tls_get_addr:; CHECK: Creating thread 1; CHECK: ==__tls_get_addr:; ... .

The source declares gating annotations: REQUIRES: memprof-64-bits.

Relevant compiler/runtime knobs visible in the file include `%clang`, `%run`, `FileCheck`.
