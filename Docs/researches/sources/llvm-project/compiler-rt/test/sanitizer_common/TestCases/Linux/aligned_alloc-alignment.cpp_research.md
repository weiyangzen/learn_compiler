# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Linux/aligned_alloc-alignment.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `aligned alloc alignment`. Its own leading comment states: Alignment is not a power of 2: Size is not a multiple of alignment: Alignment is 0: The same for allocator_may_return_null=1:

## Important APIs/Data Structures
The file includes `<assert.h>`, `<errno.h>`, `<stdio.h>`, `<stdlib.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx %collect_stack_traces -O0 %s -o %t`

## Dependencies
header dependencies: `<assert.h>`, `<errno.h>`, `<stdio.h>`, `<stdlib.h>`; requires `stable-runtime`; unsupported on `android, ubsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Linux; representative commands: `%clangxx %collect_stack_traces -O0 %s -o %t`, `%env_tool_opts=allocator_may_return_null=0 not %run %t 17 2>&1 | FileCheck %s`, `%env_tool_opts=allocator_may_return_null=0 not %run %t 8 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: {{ERROR: .*Sanitizer: invalid alignment requested in aligned_alloc}}`, `CHECK: {{#0 .*}}{{aligned_alloc|memalign}}`, `CHECK: {{#[12] .*main .*aligned_alloc-alignment.cpp:}}[[@LINE-4]]`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Linux-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 7; first is `%clangxx %collect_stack_traces -O0 %s -o %t` CHECK directives: 5; sample `CHECK: {{ERROR: .*Sanitizer: invalid alignment requested in aligned_alloc}}` REQUIRES: stable-runtime UNSUPPORTED: android, ubsan
