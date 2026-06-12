# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/aarch64/emupac.c

## Purpose
Validates AArch64 pointer-authentication emulation builtins by exercising signing, authentication, stripping, and modifier behavior in a unit-style runtime test.

## Important APIs/Data Structures
- Included headers/local helpers: `<stdbool.h>`, `<stdint.h>`, `<stdio.h>`, `<stdlib.h>`.
- External/runtime APIs declared or called prominently include `uint64_t __emupac_pacda(uint64_t ptr, uint64_t disc);`, `uint64_t __emupac_autda(uint64_t ptr, uint64_t disc);`, `register uintptr_t x30 __asm__("x30") = 1ULL << 55;`, `__asm__ __volatile__("xpaclri" : "+r"(x30));`, `__asm__ __volatile__(".arch_extension pauth\npacda %0, %1"`, `__asm__ __volatile__("mrs %0, id_aa64isar1_el1" : "=r"(aa64isar1));`, `__asm__ __volatile__("mrs %0, id_aa64isar2_el1" : "=r"(aa64isar2));`.
- Local entry points/helpers: `pac_supported`, `fpac_supported`, `crash_if_crash_tests_unsupported`, `main`.

## Control Flow
The executable dispatches from `main` based on a command-line selector. Each lit `RUN` line invokes one selector under specific ASan options, so one source file covers several isolated crash or non-crash scenarios.
Observed local functions: `pac_supported`, `fpac_supported`, `crash_if_crash_tests_unsupported`, `main`.

## Dependencies
- Builtins tests depend on `%clang_builtins`, `%librt`, `%run`, compiler-rt builtin headers such as `int_lib.h`/`fp_test.h` when included, and target features emitted by the builtins CMake/lit configuration.
- Source-level dependencies are limited to the included headers listed above plus the runtime symbols declared in the file.
- Required lit features: `librt_has_emupac`.

## Integration Points
- Lit integration is explicit through `RUN` directives; the first action is `%clang_builtins %s %librt -o %t` and later actions vary runtime options, optimization level, or expected failure status.

## Risks
- The lit feature guards are part of the test contract; changing them can silently expand the test to unsupported targets or hide a real regression.
- Target-specific ABI/platform assumptions mean host-only edits may pass locally while failing on the intended architecture or OS.
- Floating-point expectations are sensitive to rounding mode, NaN payload handling, host long-double format, and target floating-point ABI.

## Test/Build Signals
- 5 `RUN` directive(s) describe the build/run matrix.
- Requires: `librt_has_emupac`.
- Representative run coverage: `%clang_builtins %s %librt -o %t; %run %t 1; %run %t 2`.
