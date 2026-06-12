# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/abort-message-android.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/abort-message-android.cpp` checks HWASan abort-message integration on Android.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `fprintf`, `__hwasan_enable_allocator_tagging`, `malloc`, `free`. File-local functions or entry points: `android_set_abort_message`, `main`. Includes: `stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: ERROR: HWAddressSanitizer:; == abort message start; ERROR: HWAddressSanitizer:; == abort message end.

## Control Flow

The test enters through `android_set_abort_message`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `hwaddress`, `C`, `== abort message start\n%s\n== abort message end\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`stdlib.h`, `stdio.h`, `sanitizer/hwasan_interface.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -DERR=1 %s -o %t && not %run %t 2>&1 | FileCheck %s; %clangxx_hwasan -DERR=2 %s -o %t && not %run %t 2>&1 | FileCheck %s requires: android Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
