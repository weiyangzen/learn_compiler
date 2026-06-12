# Research: sources/llvm-project/compiler-rt/test/rtsan/unrecognized_flags.cpp

## Purpose
This file is a RealtimeSanitizer test/configuration unit for `unrecognized flags`. Its own leading comment states: Intent: Make sure we are respecting some basic common flags

## Important APIs/Data Structures
The file defines functions `main`.

## Control Flow
Execution starts in `main`. The primary lit command is `%clangxx -fsanitize=realtime %s -o %t`

## Dependencies
unsupported on `ios`.

## Integration Points
Integrates through lit RUN lines that compile and execute the test under the RealtimeSanitizer runtime; representative commands: `%clangxx -fsanitize=realtime %s -o %t`, `env RTSAN_OPTIONS="verbosity=1,asdf=1" %run %t 2>&1 | FileCheck %s`. FileCheck/output assertions include `CHECK: WARNING: found 1 unrecognized flag(s):`, `CHECK-NEXT: {{.*asdf*}}`

## Risks
platform feature gating must stay aligned with the APIs exercised here FileCheck patterns are coupled to exact diagnostics, symbolization, or profile dump formatting

## Test/Build Signals
RUN directives: 2; first is `%clangxx -fsanitize=realtime %s -o %t` CHECK directives: 2; sample `CHECK: WARNING: found 1 unrecognized flag(s):` UNSUPPORTED: ios
