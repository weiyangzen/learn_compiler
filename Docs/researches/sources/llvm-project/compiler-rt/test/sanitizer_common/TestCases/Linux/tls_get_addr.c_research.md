# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/tls_get_addr.c

## Purpose
This file is a sanitizer_common test/configuration unit for `tls get addr`. Its own leading comment states: `__tls_get_addr` is somehow not invoked. These don't intercept __tls_get_addr. FIXME: Fails for unknown reasons. Fails because AArch64 uses TLSDESC instead of __tls_get_addr.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<dlfcn.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `__sanitizer_get_dtls_size`, `Thread`, `main`, `GetTls`.

## Control Flow
Execution starts in `main`, with helper functions such as `__sanitizer_get_dtls_size`, `Thread`, `GetTls` shaping setup or callbacks. The primary lit command is `%clang -g %s -o %t`

## Dependencies
header dependencies: `<assert.h>`, `<dlfcn.h>`, `<pthread.h>`, `<stdio.h>`, `<stdlib.h>`; requires `glibc`; unsupported on `powerpc64le-target-arch`, `aarch64-target-arch`; expected failures for `i386-linux`, `lsan,hwasan,ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clang -g %s -o %t`, `%clang -g %s -DBUILD_SO -fPIC -o %t-so.so -shared`, `%run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK-COUNT-2: __sanitizer_get_dtls_size:`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clang -g %s -o %t` CHECK directives: 1; sample `CHECK-COUNT-2: __sanitizer_get_dtls_size:` REQUIRES: glibc UNSUPPORTED: powerpc64le-target-arch, aarch64-target-arch XFAIL: i386-linux, lsan,hwasan,ubsan
