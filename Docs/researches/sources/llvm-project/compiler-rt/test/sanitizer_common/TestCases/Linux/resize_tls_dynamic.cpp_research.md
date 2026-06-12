# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/resize_tls_dynamic.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `resize tls dynamic`. Its own leading comment states: Does not call __tls_get_addr Do not intercept __tls_get_addr FIXME: Investigate Fails because AArch64 uses TLSDESC instead of __tls_get_addr.

## Important APIs/Data Structures
The file includes `<string.h>`, `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx %s -DBUILD_DSO -fPIC -shared -o %t.so`

## Dependencies
header dependencies: `<string.h>`, `<assert.h>`, `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`; unsupported on `i386-linux`, `hwasan, lsan, ubsan, android`, `target=powerpc64{{.*}}`, `aarch64-target-arch`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %s -DBUILD_DSO -fPIC -shared -o %t.so`, `%clangxx --std=c++11 %s -o %t`, `%env_tool_opts=verbosity=3 %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: DTLS_Find [[DTLS:0x[a-f0-9]+]] {{[0-9]+}}`, `CHECK: DTLS_NextBlock [[DTLS]] 0`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 3; first is `%clangxx %s -DBUILD_DSO -fPIC -shared -o %t.so` CHECK directives: 4; sample `CHECK: DTLS_Find [[DTLS:0x[a-f0-9]+]] {{[0-9]+}}` UNSUPPORTED: i386-linux, hwasan, lsan, ubsan, android, target=powerpc64{{.*}}, aarch64-target-arch
