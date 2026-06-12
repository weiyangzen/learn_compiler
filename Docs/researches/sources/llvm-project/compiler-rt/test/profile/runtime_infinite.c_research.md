# Research: sources/llvm-project/compiler-rt/test/profile/runtime_infinite.c

## Purpose
This file is a profile runtime instrumentation test/configuration unit for `runtime infinite`. Its own leading comment states: The waiting loop never exits via the normal path before the profile is dumped and the program is terminated. This tests checks that the entry of main is properly instrumented

## Important APIs/Data Structures
The file defines functions `doSth`, `noerror`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `doSth`, `noerror` shaping setup or callbacks. The primary lit command is `%clang_pgogen -mllvm -do-counter-promotion=false -O2 -o %t %s`

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the profile runtime instrumentation runtime; representative commands: `%clang_pgogen -mllvm -do-counter-promotion=false -O2 -o %t %s`, `env LLVM_PROFILE_FILE=%t.profraw %run %t`, `llvm-profdata show -function main -counts  %t.profraw| FileCheck  %s`. FileCheck/output assertions include `CHECK-LABEL: main`, `CHECK: [10001, 1]`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting raw profile layout, value profiling counts, and llvm-profdata formatting changes can break expectations

## Test/Build Signals
RUN directives: 3; first is `%clang_pgogen -mllvm -do-counter-promotion=false -O2 -o %t %s` CHECK directives: 2; sample `CHECK-LABEL: main`
