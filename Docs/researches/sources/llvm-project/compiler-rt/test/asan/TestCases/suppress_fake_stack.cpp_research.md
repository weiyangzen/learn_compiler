# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/suppress_fake_stack.cpp

## Purpose
Checks the public ASan fake-stack suppression API around use-after-return instrumentation and verifies whether stack frames are placed on the real stack according to compile-time and runtime options.

## Important APIs/Data Structures
- Included headers/local helpers: `"defines.h"`, `<cassert>`, `<sanitizer/asan_interface.h>`.
- Local entry points/helpers: `IsOnRealStack`, `main`.
- Important sanitizer or platform hooks present in the file: `__asan_suppress_fake_stack`, `__asan_unsuppress_fake_stack`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `IsOnRealStack`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan %s -o %t && env ASAN_OPTIONS=detect_stack_use_after_return=1 %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The primary risk is changing the test stimulus without updating the lit expectations, which could reduce coverage or make the test flaky.

## Test/Build Signals
- 3 `RUN` directive(s) describe the build/run matrix.
- Representative run coverage: `%clangxx_asan %s -o %t && env ASAN_OPTIONS=detect_stack_use_after_return=1 %run %t; %clangxx_asan %s -mllvm -asan-use-after-return=runtime -o %t && env ASAN_OPTIONS=detect_stack_use_after_return=1 %run %t; %clangxx_asan %s -mllvm -asan-use-after-return=always -o %t && %run %t`...`
