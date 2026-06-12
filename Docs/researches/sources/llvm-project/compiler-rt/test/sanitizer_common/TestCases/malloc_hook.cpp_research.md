# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/malloc_hook.cpp

## Purpose
checks sanitizer common runtime behavior for `malloc_hook`; lit directives include CHECK, XFAIL, CHECK-DAG. Source comments indicate: Malloc/free hooks are not supported on Windows. Must not be implemented, no other reason to install interceptors..

## Important APIs/Data Structures
Targeted APIs/symbols: `__sanitizer_free_hook`, `__sanitizer_get_ownership`, `__sanitizer_install_malloc_and_free_hooks`, `__sanitizer_malloc_hook`, `free`, `malloc`, `new`, `realloc`, `write`. Local functions/classes: `__sanitizer_malloc_hook(const volatile void *ptr, size_t sz)`, `__sanitizer_free_hook(const volatile void *ptr)`, `MallocHook1(const volatile void *ptr, size_t sz)`, `MallocHook2(const volatile void *ptr, size_t sz)`, `FreeHook1(const volatile void *ptr)`, `FreeHook2(const volatile void *ptr)`, `main()`. Macros/constants: `WRITE`.

## Control Flow
Defined entry/helper units include `__sanitizer_malloc_hook(const volatile void *ptr, size_t sz)`, `__sanitizer_free_hook(const volatile void *ptr)`, `MallocHook1(const volatile void *ptr, size_t sz)`, `MallocHook2(const volatile void *ptr, size_t sz)`, `FreeHook1(const volatile void *ptr)`, `FreeHook2(const volatile void *ptr)`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdlib.h>`, `<unistd.h>`, `<sanitizer/allocator_interface.h>`; LLVM lit substitutions/FileCheck drive compilation and execution.

## Integration Points
This is a lit test case compiled or run by compiler-rt sanitizer test suites. Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 71 lines, 2208 bytes. Directive mix: 1 `RUN`, 2 `XFAIL`, 5 `CHECK`, 2 `CHECK-DAG`. Representative lines: `RUN: %clangxx -O2 %s -o %t && %run %t 2>&1 | FileCheck %s`; `XFAIL: target={{.*windows-msvc.*}}`; `XFAIL: ubsan`; `CHECK: MallocHook`; `CHECK: MH1`; `CHECK: MH2`; `CHECK-DAG: FreeHook{{[[:space:]].*}}FH1{{[[:space:]].*}}FH2`; `CHECK-DAG: MH1{{[[:space:]].*}}MH2`.
