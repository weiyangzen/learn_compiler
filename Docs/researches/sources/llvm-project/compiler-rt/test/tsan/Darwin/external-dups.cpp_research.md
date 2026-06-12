# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external-dups.cpp

## Purpose
tests ThreadSanitizer behavior for `external-dups`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `__tsan_external_write`, `__tsan_external_register_tag`. Local functions/classes: `ExternalWrite(void *addr)`, `main(int argc, char *argv[])`. Data structures/globals detected: `i`.

## Control Flow
Defined entry/helper units include `ExternalWrite(void *addr)`, `main(int argc, char *argv[])`. Control flow notable for FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<thread>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 58 lines, 1410 bytes. Directive mix: 2 `RUN`, 6 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Start.`; `CHECK: WARNING: ThreadSanitizer: race on HelloWorld`; `CHECK: First phase done.`; `CHECK: WARNING: ThreadSanitizer: race on HelloWorld`; `CHECK: Second phase done.`; `CHECK: ThreadSanitizer: reported 2 warnings`.
