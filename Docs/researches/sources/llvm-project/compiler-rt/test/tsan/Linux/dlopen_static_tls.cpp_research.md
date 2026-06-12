# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/dlopen_static_tls.cpp

## Purpose
tests ThreadSanitizer behavior for `dlopen_static_tls`; lit directives include RUN, UNSUPPORTED, CHECK. Source comments indicate: A test for loading a dynamic library with static TLS. Such static TLS is a hack that allows a dynamic library to have faster TLS, but it can be loaded only iff all threads happened to allocate some excess.

## Important APIs/Data Structures
Targeted APIs/symbols: `dlopen`, `dlsym`, `fprintf`, `printf`, `pthread_create`, `pthread_join`, `write`, `__tsan_tls_initialization`. Local functions/classes: `sofunc()`, `main(int argc, char *argv[])`. Data structures/globals detected: `x`, `y`, `ready`.

## Control Flow
Defined entry/helper units include `sofunc()`, `main(int argc, char *argv[])`. Control flow notable for thread creation, dynamic library loading, runtime symbol lookup, FileCheck validation.

## Dependencies
direct includes/imports: `"../test.h"`, `<dlfcn.h>`, `<string>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 85 lines, 2572 bytes. Directive mix: 2 `RUN`, 1 `UNSUPPORTED`, 1 `CHECK`. Representative lines: `RUN: %clangxx_tsan -O1 %s -DBUILD_SO -fPIC -shared -o %t-so.so`; `RUN: %clangxx_tsan -O1 %s %link_libcxx_tsan -o %t && %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: target={{(aarch64|powerpc64).*}}`; `CHECK: DONE`.
