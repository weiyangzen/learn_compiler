# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/strtol_strict.c

## Purpose
Exercises the ASan `strtol` interceptor with `strict_string_checks` enabled and disabled, covering unterminated buffers, invalid bases, no-digit cases, and end-pointer behavior.

## Important APIs/Data Structures
- Included headers/local helpers: `<assert.h>`, `<stdlib.h>`, `<string.h>`, `<stdio.h>`, `<sanitizer/asan_interface.h>`.
- Local entry points/helpers: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `main`.
- Important sanitizer or platform hooks present in the file: `ASAN_POISON_MEMORY_REGION`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, `test7`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `shadow-scale-3`.
- Unsupported or excluded configurations: `win32-static-asan`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_asan -D_CRT_SECURE_NO_WARNINGS -DTEST1 %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- The behavior depends on ASan interceptor options; libc differences or missing interception can convert expected crashes into passes.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 22 `RUN` directive(s) describe the build/run matrix.
- 14 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Requires: `shadow-scale-3`.
- Unsupported: `win32-static-asan`.
- Representative run coverage: `%clang_asan -D_CRT_SECURE_NO_WARNINGS -DTEST1 %s -o %t; %run %t test1 2>&1; %env_asan_opts=strict_string_checks=false %run %t test1 2>&1`.
