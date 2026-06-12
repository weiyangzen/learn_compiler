# Research: sources/llvm-project/compiler-rt/test/rtsan/Darwin/dlopen.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `dlopen`. Its own leading comment states: Checks that on OS X 10.11+ dlopen'ing a RTsanified library from a non-instrumented program exits with a user-friendly message. Launching a non-instrumented binary that dlopen's an instrumented library should fail. Launching a non-instrumented binary with an explicit DYLD_INSERT_LIBRARIES should work.

## Important APIs/Data Structures
The file includes `<dlfcn.h>`, `<stdio.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t.so -shared -DSHARED_LIB`

## Dependencies
header dependencies: `<dlfcn.h>`, `<stdio.h>`; requires `osx-autointerception`; expected failures for `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime on Darwin; representative commands: `%clangxx -fsanitize=realtime %s -o %t.so -shared -DSHARED_LIB`, `%clangxx %s -o %t`, `%clangxx -fsanitize=realtime %s -### 2>&1 \`. FileCheck/output assertions include `CHECK: Hello world.`, `CHECK-NOT: ERROR: Interceptors are not working.`, `CHECK-FAIL-NOT: Hello world.`

## Risks
platform feature gating must stay aligned with the APIs exercised here process, thread, signal, dynamic loader, or kernel interactions can be timing- and platform-sensitive FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 10; first is `%clangxx -fsanitize=realtime %s -o %t.so -shared -DSHARED_LIB` CHECK directives: 6; sample `CHECK: Hello world.` REQUIRES: osx-autointerception XFAIL: ios
