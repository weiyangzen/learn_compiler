# Research: sources/llvm-project/compiler-rt/test/profile/instrprof-value-prof-reset.c

## Purpose
This file is a profile runtime instrumentation test/configuration unit for `instrprof value prof reset`. Its own leading comment states: IR level instrumentation IR level instrumentation, dynamic allocation

## Important APIs/Data Structures
The file defines functions `callee_0`, `callee_1`, `callee_2`, `getCalleeFunc`, `main`.

## Control Flow
Execution starts in `main`, with helper functions such as `callee_0`, `callee_1`, `callee_2`, `getCalleeFunc` shaping setup or callbacks. The primary lit command is `%clang_profgen -O2 -mllvm -enable-value-profiling=true -mllvm -vp-static-alloc=true -mllvm -vp-counters-per-site=3 -o %t %s`

## Dependencies
dependencies are expressed through the compiler-rt lit/CMake harness and platform libc/runtime availability.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the profile runtime instrumentation runtime; representative commands: `%clang_profgen -O2 -mllvm -enable-value-profiling=true -mllvm -vp-static-alloc=true -mllvm -vp-counters-per-site=3 -o %t %s`, `env LLVM_PROFILE_FILE=%t.profraw %run %t`, `llvm-profdata merge -o %t.profdata %t.profraw`. FileCheck/output assertions include `CHECK: callee_2, 3`, `CHECK-NEXT: callee_1, 0`, `CHECK-NOT: callee_0,`

## Risks
FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting raw profile layout, value profiling counts, and llvm-profdata formatting changes can break expectations

## Test/Build Signals
RUN directives: 12; first is `%clang_profgen -O2 -mllvm -enable-value-profiling=true -mllvm -vp-static-alloc=true -mllvm -vp-counters-per-site=3 -o %t %s` CHECK directives: 3; sample `CHECK: callee_2, 3`
