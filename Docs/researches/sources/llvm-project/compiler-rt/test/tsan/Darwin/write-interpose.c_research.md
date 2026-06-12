# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/write-interpose.c

## Purpose
tests ThreadSanitizer behavior for `write-interpose`; lit directives include RUN, CHECK, UNSUPPORTED. Source comments indicate: Test that dylibs interposing write, and then calling functions intercepted by TSan don't deadlock (self-lock) Note that running the below command with out `lock_during_write` should.

## Important APIs/Data Structures
Targeted APIs/symbols: `printf`, `write`. Local functions/classes: `my_write(int fd, const void *buf, size_t count)`, `main()`. Data structures/globals detected: `interpose_substitution`, `os_unfair_lock_s`. Macros/constants: `INTERPOSE`.

## Control Flow
Defined entry/helper units include `my_write(int fd, const void *buf, size_t count)`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<stdio.h>`, `<os/lock.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; locale/libc formatting differences.

## Test/Build Signals
Source size: 52 lines, 1682 bytes. Directive mix: 3 `RUN`, 1 `UNSUPPORTED`, 2 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t`; `RUN: %clang_tsan %s -o %t.dylib -fno-sanitize=thread -dynamiclib -DSHARED_LIB`; `RUN: env DYLD_INSERT_LIBRARIES=%t.dylib TSAN_OPTIONS=verbosity=2:lock_during_write=disable_for_current_process %run %t 2>&1 | FileCheck %s`; `UNSUPPORTED: darwin-remote`; `CHECK: Interposed write called: fd={{[0-9]+}}, count={{[0-9]+}}`; `CHECK: Write test completed`.
