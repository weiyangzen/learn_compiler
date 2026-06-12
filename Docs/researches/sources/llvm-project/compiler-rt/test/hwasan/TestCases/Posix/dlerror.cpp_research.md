# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/dlerror.cpp

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Posix/dlerror.cpp` checks HWASan with POSIX dynamic-loader error strings.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dlerror`, `__hwasan_enable_allocator_tagging`, `pthread_key_t`, `pthread_key_create`, `pthread_key_delete`. File-local functions or entry points: `main`. Includes: `assert.h`, `dlfcn.h`, `pthread.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: pthread_key_create(&keys[i], nullptr) == 0; pthread_key_delete(keys[i]) == 0.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `invalid_file_name.so`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `dlfcn.h`, `pthread.h`, `sanitizer/hwasan_interface.h`, `stdlib.h`, `string.h`, `unistd.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clangxx_hwasan -O0 %s -o %t && env HWASAN_OPTIONS=detect_leaks=1 %run %t unsupported: android Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
