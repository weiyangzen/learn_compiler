# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Darwin/sandbox-symbolizer.cpp

## Purpose
Validates Darwin AddressSanitizer behavior for sandbox-symbolizer.cpp, using lit commands and FileCheck patterns to lock down diagnostics or platform integration.

## Important APIs/Data Structures
- Includes/imports: <stdlib.h>
- Primary declarations/symbols: main
- The source uses compiler-rt lit substitutions such as %clang_asan, %clangxx_asan, %run, %env_asan_opts, and FileCheck where RUN lines are present.
- ASan runtime APIs, allocator interceptors, platform loader hooks, symbolizers, and sanitizer diagnostic text are the key external interfaces for these tests.

## Control Flow
- The test or utility enters through main(), sets up the relevant runtime state, performs the key operation, and returns success or intentionally triggers sanitizer diagnostics.
- Lit executes the RUN pipeline, often compiling with ASan, running under expected success/failure, and matching output with FileCheck.
- The code path intentionally reaches the memory, loader, initialization, symbolization, or platform API condition named by the test file.

## Dependencies
- Direct includes/imports: <stdlib.h>
- Depends on compiler-rt lit configuration, ASan runtime libraries, target platform tools, and FileCheck.
- Platform directories depend on host OS services such as dyld, syslog/os_log, malloc zones, dlopen, or AIX/Android lit gating as applicable.

## Integration Points
- Integrated into the AddressSanitizer lit suite through directory configuration and RUN lines.
- The file contributes platform-specific regression coverage for ASan diagnostics, runtime options, loader behavior, or helper-object linkage.

## Risks
- ASan tests intentionally trigger memory errors or platform loader behavior; a passing run often means the expected diagnostic appears, not that the program exits normally.
- Platform, architecture, symbolizer, and dynamic-runtime availability strongly affect whether the test is applicable.
- FileCheck patterns must stay aligned with stable diagnostic text while avoiding over-specific addresses or platform noise.

## Test/Build Signals
- Lit directives present: RUN: %clangxx_asan -O0 %s -o %t; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny process-fork)' %t 2>&1 | FileCheck %s; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny process-exec (literal "/usr/bin/atos"))' %t 2>&1 | FileCheck %s; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny mach-priv-task-port)' %t 2>&1 | FileCheck %s; RUN: env ASAN_SYMBOLIZER_PATH="" not %run sandbox-exec -p '(version 1)(allow default)(deny mach-priv-task-port)' %t 2>&1 | FileCheck %s
- Additional lit directives continue in the file (11 total).
- FileCheck/expected diagnostics include: RUN: %clangxx_asan -O0 %s -o %t; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny process-fork)' %t 2>&1 | FileCheck %s; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny process-exec (literal "/usr/bin/atos"))' %t 2>&1 | FileCheck %s; RUN: not %run sandbox-exec -p '(version 1)(allow default)(deny mach-priv-task-port)' %t 2>&1 | FileCheck %s; RUN: env ASAN_SYMBOLIZER_PATH="" not %run sandbox-exec -p '(version 1)(allow default)(deny mach-priv-task-port)' %t 2>&1 | FileCheck %s
- Additional check lines continue in the file (11 total).
