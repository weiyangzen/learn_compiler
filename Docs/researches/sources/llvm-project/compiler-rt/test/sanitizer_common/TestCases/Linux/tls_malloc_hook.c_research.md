# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/tls_malloc_hook.c

## Purpose
This file is a sanitizer_common test/configuration unit for `tls malloc hook`. Its own leading comment states: Test that we don't crash accessing DTLS from malloc hook. No allocator and hooks.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<dlfcn.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `Thread`, `__sanitizer_malloc_hook`, `main`, `GetTls`.

## Control Flow
Execution starts in `main`, with helper functions such as `Thread`, `__sanitizer_malloc_hook`, `GetTls` shaping setup or callbacks. The primary lit command is `%clang %s -o %t`

## Dependencies
header dependencies: `<assert.h>`, `<dlfcn.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`; requires `glibc`; expected failures for `ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clang %s -o %t`, `%clang %s -DBUILD_SO -fPIC -o %t-so.so -shared`, `%run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: __sanitizer_malloc_hook:`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clang %s -o %t` CHECK directives: 1; sample `CHECK: __sanitizer_malloc_hook:` REQUIRES: glibc XFAIL: ubsan
