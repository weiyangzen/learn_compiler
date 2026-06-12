# Research: sources/llvm-project/compiler-rt/test/sanitizer_common/TestCases/Darwin/malloc_zone.cpp

## Purpose
This file is a sanitizer_common test/configuration unit for `malloc zone`. Its own leading comment states: Check that malloc_default_zone and malloc_zone_from_ptr return the sanitizer-installed malloc zone even when MallocStackLogging (MSL) is requested. This prevents crashes in certain situations. Note that the sanitizers and MSL cannot be used together. If both are enabled, MSL

## Important APIs/Data Structures
The file includes `<malloc/malloc.h>`, `<stdlib.h>`, `<stdio.h>`; defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `echo "leak:create_and_insert_msl_lite_zone" >> lsan.supp`

## Dependencies
header dependencies: `<malloc/malloc.h>`, `<stdlib.h>`, `<stdio.h>`; expected failures for `ubsan`, `darwin && lsan`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the sanitizer_common runtime on Darwin; representative commands: `echo "leak:create_and_insert_msl_lite_zone" >> lsan.supp`, `%clangxx -g %s -o %t`, `%run %t | FileCheck %s`. FileCheck/output assertions include `CHECK: default zone name: {{a|l|t}}san`, `CHECK: zone1: 1`, `CHECK: zone2: 1`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting allocator/interceptor behavior can vary with libc, sanitizer options, and architecture Darwin-specific headers or syscalls limit portability

## Test/Build Signals
RUN directives: 5; first is `echo "leak:create_and_insert_msl_lite_zone" >> lsan.supp` CHECK directives: 3; sample `CHECK: default zone name: {{a|l|t}}san` XFAIL: ubsan, darwin && lsan
