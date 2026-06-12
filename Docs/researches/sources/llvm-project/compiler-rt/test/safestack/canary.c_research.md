# Research: sources/llvm-project/compiler-rt/test/safestack/canary.c

## Purpose
This file is a SafeStack test/configuration unit for `canary`. Its own leading comment states: Test stack canaries on the unsafe stack.

## Important APIs/Data Structures
The file includes `<assert.h>`, `<stdio.h>`, `<string.h>`; defines functions `__attribute__`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `__attribute__` shaping setup or callbacks. The primary lit command is `%clang_safestack -fno-stack-protector -D_FORTIFY_SOURCE=0 -g %s -o %t.nossp`

## Dependencies
header dependencies: `<assert.h>`, `<stdio.h>`, `<string.h>`; requires `stable-runtime`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the SafeStack runtime; representative commands: `%clang_safestack -fno-stack-protector -D_FORTIFY_SOURCE=0 -g %s -o %t.nossp`, `%run %t.nossp 2>&1 | FileCheck --check-prefix=NOSSP %s`, `%clang_safestack -fstack-protector-all -D_FORTIFY_SOURCE=0 -g %s -o %t.ssp`. Success is generally a zero exit status unless the RUN line uses `not` or explicit FileCheck patterns.

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 5; first is `%clang_safestack -fno-stack-protector -D_FORTIFY_SOURCE=0 -g %s -o %t.nossp` REQUIRES: stable-runtime
