# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/throw_invoke_test.cpp

## Purpose
Tests interaction between ASan instrumentation and C++ exception control flow, especially stack unwinding, call/invoke lowering, and use-after-return or use-after-scope diagnostics.

## Important APIs/Data Structures
- Included headers/local helpers: `"defines.h"`, `<stdio.h>`.
- External/runtime APIs declared or called prominently include `__asm__ __volatile__("" : : "r" (x) : "memory");`.
- Local entry points/helpers: `ReallyThrow`, `Throw`, `CheckStack`, `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `ReallyThrow`, `Throw`, `CheckStack`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Unsupported or excluded configurations: `android, MSVC`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan %s -o %t && %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 2 `RUN` directive(s) describe the build/run matrix.
- Unsupported: `android, MSVC`.
- Representative run coverage: `%clangxx_asan %s -o %t && %run %t; %clangxx_asan %s -o %t -static-libstdc++ && %run %t`.
