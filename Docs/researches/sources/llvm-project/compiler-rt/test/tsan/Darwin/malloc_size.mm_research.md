# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/malloc_size.mm

## Purpose
tests ThreadSanitizer behavior for `malloc_size`; lit directives include CHECK, RUN. Source comments indicate: Test that malloc_zone_from_ptr returns a valid zone for a 0-sized allocation. Test that malloc_size does not crash for an invalid pointer..

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `malloc_size`, `mmap`. Local functions/classes: `describe_zone(void *p)`, `main()`. Data structures/globals detected: `some_global`, `s`.

## Control Flow
Defined entry/helper units include `describe_zone(void *p)`, `main()`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<malloc/malloc.h>`, `<stdio.h>`, `<stdlib.h>`, `<sys/mman.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 67 lines, 1494 bytes. Directive mix: 2 `RUN`, 10 `CHECK`. Representative lines: `RUN: %clang_tsan %s -o %t -framework Foundation`; `RUN: %run %t 2>&1 | FileCheck %s`; `CHECK: size = 0x40`; `CHECK: zone = 0x{{[0-9a-f]+}}`; `CHECK: size = 0x1`; `CHECK: zone = 0x{{[0-9a-f]+}}`; `CHECK: size = 0x0`; `CHECK: zone = no zone`.
