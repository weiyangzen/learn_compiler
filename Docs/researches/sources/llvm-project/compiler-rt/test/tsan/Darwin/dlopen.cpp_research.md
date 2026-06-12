# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/dlopen.cpp

## Purpose
tests ThreadSanitizer behavior for `dlopen`; lit directives include RUN, REQUIRES, XFAIL. Source comments indicate: Checks that on OS X 10.11+ (where we do not re-exec anymore, because interceptors work automatically), dlopen'ing a TSanified library from a non-instrumented program exits with a user-friendly message..

## Important APIs/Data Structures
Targeted APIs/symbols: `dlopen`, `dlsym`, `fprintf`. Local functions/classes: `foo()`, `main(int argc, char *argv[])`.

## Control Flow
Defined entry/helper units include `foo()`, `main(int argc, char *argv[])`. Control flow notable for dynamic library loading, runtime symbol lookup, FileCheck validation.

## Dependencies
direct includes/imports: `<dlfcn.h>`, `<pthread.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 44 lines, 1541 bytes. Directive mix: 1 `REQUIRES`, 1 `XFAIL`, 8 `RUN`, 1 `CHECK`, 1 `CHECK-NOT`, 1 `CHECK-FAIL-NOT`, 1 `CHECK-FAIL`. Representative lines: `REQUIRES: osx-autointerception`; `XFAIL: darwin-remote`; `RUN: %clangxx_tsan %s -o %t.so -shared -DSHARED_LIB`; `RUN: %clangxx_tsan -fno-sanitize=thread %s -o %t`; `RUN: %clangxx_tsan %s -### 2>&1 \`; `RUN: | grep "libclang_rt.tsan_osx_dynamic.dylib" \`; `RUN: | sed -e 's/.*"\(.*libclang_rt.tsan_osx_dynamic.dylib\)".*/\1/' \`; `RUN: | tr -d '\n' > %t.tsan_dylib_path`.
