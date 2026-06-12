# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/throw_catch.cpp

## Purpose
Tests interaction between ASan instrumentation and C++ exception control flow, especially stack unwinding, call/invoke lowering, and use-after-return or use-after-scope diagnostics.

## Important APIs/Data Structures
- Included headers/local helpers: `"defines.h"`, `<assert.h>`, `<sanitizer/asan_interface.h>`, `<stdio.h>`.
- Local entry points/helpers: `Throw`, `ThrowAndCatch`, `TestThrow`, `TestThrowInline`, `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `Throw`, `ThrowAndCatch`, `TestThrow`, `TestThrowInline`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -fsanitize-address-use-after-return=never -O %s -o %t && %run %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 1 `RUN` directive(s) describe the build/run matrix.
- Representative run coverage: `%clangxx_asan -fsanitize-address-use-after-return=never -O %s -o %t && %run %t`.
