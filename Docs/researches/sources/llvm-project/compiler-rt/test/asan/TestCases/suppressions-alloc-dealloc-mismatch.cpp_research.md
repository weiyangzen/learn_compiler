# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/suppressions-alloc-dealloc-mismatch.cpp

## Purpose
Validates ASan suppression-file handling for a specific report class or matching location, comparing unsuppressed crashes with suppressed runs that should continue and print marker output.

## Important APIs/Data Structures
- Included headers/local helpers: `<stdio.h>`, `<stdlib.h>`, `<string.h>`.
- Local entry points/helpers: `function`, `main`.

## Control Flow
The file uses a single `main` entry point that sets up the memory/control-flow condition under test, performs the access or runtime call, and relies on either process success or an ASan report checked by lit.
Observed local functions: `function`, `main`.

## Dependencies
- ASan lit substitutions such as `%clang_asan`, `%clangxx_asan`, `%env_asan_opts`, `%run`, and `FileCheck` drive compilation and report matching when present.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Unsupported or excluded configurations: `darwin`, `target={{.*windows-msvc.*}} && asan-32-bits`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clangxx_asan -O0 %s -o %t` and later actions vary runtime options, optimization level, or expected failure status.
- `FileCheck` prefixes in the file define the observable contract, usually matching ASan report class, access size, stack frame text, or success-marker output.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Report text and line-sensitive `FileCheck` patterns can be brittle when instrumentation, symbolization, or optimizer behavior changes.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 5 `RUN` directive(s) describe the build/run matrix.
- 4 `CHECK` directive(s) or check-prefixed lines define expected output/report fragments.
- Unsupported: `darwin`, `target={{.*windows-msvc.*}} && asan-32-bits`.
- Expected failures: `android`.
- Representative run coverage: `%clangxx_asan -O0 %s -o %t; %env_asan_opts=alloc_dealloc_mismatch=1 not %run %t 2>&1 | FileCheck --check-prefix=CHECK-CRASH %s; echo "alloc_dealloc_mismatch:function" > %t.supp`.
