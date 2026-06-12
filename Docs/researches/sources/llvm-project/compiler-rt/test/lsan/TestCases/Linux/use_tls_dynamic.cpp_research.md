# Research: sources/llvm-project/compiler-rt/test/lsan/TestCases/Linux/use_tls_dynamic.cpp

## Purpose

This source is a LeakSanitizer regression test for threaded sanitizer behavior, allocator interception, reallocation interception, C++ allocation interception. The file-level comments state: Test that dynamically allocated TLS space is included in the root set. This is known to be broken with glibc-2.27+ but it should pass with Bionic https://bugs.llvm.org/show_bug.cgi?id=37804

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `malloc`, `dlopen`. Header dependencies expose `assert.h`, `dlfcn.h`, `stdio.h`, `stdlib.h`, `string`, `sanitizer_common/print_address.h`.

## Control Flow

The lit script builds and runs the program through 5 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `assert.h`, `dlfcn.h`, `stdio.h`, `stdlib.h`, `string`, `sanitizer_common/print_address.h`. lit substitutions/tools used by the `RUN:` lines include `%clangxx`, `%s`, `%t-so.so`, `%clangxx_lsan`, `%t`, `%env_lsan_opts`, `%run`. Runtime options are passed through `%env_lsan_opts`.

## Integration Points

The test integrates with the LeakSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Platform/feature gates are explicit: `XFAIL: glibc-2.27`; `UNSUPPORTED: target={{(arm|powerpc).*}},i386-linux && !android`. The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Stack layout, frame pointers, tail calls, and optimization level can affect whether the intended lifetime or unwinding condition is preserved. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 5 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Feature annotations constrain where the signal is meaningful: `XFAIL: glibc-2.27`; `UNSUPPORTED: target={{(arm|powerpc).*}},i386-linux && !android`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clangxx %s -DBUILD_DSO -fPIC -shared -o %t-so.so; %clangxx_lsan %s -o %t; %env_lsan_opts="report_objects=1:use_stacks=0:use_registers=0:use_ld_allocations=0:use_tls=0" not %run %t 2>&1 | FileCheck %s`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
