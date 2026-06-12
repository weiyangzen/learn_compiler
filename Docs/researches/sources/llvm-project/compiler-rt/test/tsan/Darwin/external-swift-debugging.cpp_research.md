# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external-swift-debugging.cpp

## Purpose
tests ThreadSanitizer behavior for `external-swift-debugging`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `write`, `__tsan_get_report_data`, `__tsan_get_report_tag`, `__tsan_get_report_mop`, `__tsan_external_write`, `__tsan_on_report`. Local functions/classes: `ExternalWrite(void *addr)`, `main(int argc, char *argv[])`. Data structures/globals detected: `count`, `tag`, `i`.

## Control Flow
Defined entry/helper units include `ExternalWrite(void *addr)`, `main(int argc, char *argv[])`. Control flow notable for FileCheck validation, looped exercising.

## Dependencies
direct includes/imports: `<dlfcn.h>`, `<thread>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 89 lines, 3123 bytes. Directive mix: 2 `RUN`, 12 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Start.`; `CHECK: WARNING: ThreadSanitizer: Swift access race`; `CHECK: Modifying access of Swift variable at {{.*}} by thread {{.*}}`; `CHECK: #0 ExternalWrite`; `CHECK: Previous modifying access of Swift variable at {{.*}} by thread {{.*}}`; `CHECK: #0 ExternalWrite`.
