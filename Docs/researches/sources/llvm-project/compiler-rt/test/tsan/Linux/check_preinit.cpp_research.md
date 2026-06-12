# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/check_preinit.cpp

## Purpose
tests ThreadSanitizer behavior for `check_preinit`; lit directives include RUN, CHECK, CHECK-DUMP. Source comments indicate: SANITIZER_CAN_USE_PREINIT_ARRAY is undefined on android. Test checks if __tsan_init is called from .preinit_array. Without initialization from .preinit_array, __tsan_init will be called from.

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`, `__tsan_init`. Local functions/classes: `LibConstructor()`, `BinConstructor()`, `OnInitialize()`, `main()`. Data structures/globals detected: `counter`, `lib_constructor_call`, `tsan_init_call`, `bin_constructor_call`.

## Control Flow
Defined entry/helper units include `LibConstructor()`, `BinConstructor()`, `OnInitialize()`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<sanitizer/tsan_interface.h>`, `<stdio.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 61 lines, 1536 bytes. Directive mix: 4 `RUN`, 1 `CHECK-DUMP`, 1 `UNSUPPORTED`, 3 `CHECK`. Representative lines: `RUN: %clang_tsan -fno-sanitize=thread -shared -fPIC -O1 -DBUILD_SO=1 %s -o \`; `RUN: %t.so && \`; `RUN: %clang_tsan -O1 %s %t.so -o %t && %run %t 2>&1 | FileCheck %s`; `RUN: llvm-objdump -t %t | FileCheck %s --check-prefix=CHECK-DUMP`; `CHECK-DUMP: {{[.]preinit_array.*preinit}}`; `UNSUPPORTED: android`; `CHECK: TSAN_INIT 1`; `CHECK: LIB_CONSTRUCTOR 2`.
