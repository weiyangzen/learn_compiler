# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external-swift.cpp

## Purpose
tests ThreadSanitizer behavior for `external-swift`; lit directives include CHECK, RUN.

## Important APIs/Data Structures
Targeted APIs/symbols: `fprintf`, `malloc`, `write`, `__tsan_write8`, `__tsan_external_write`. Local functions/classes: `ExternalWrite(void *addr)`, `RegularWrite(void *addr)`, `main(int argc, char *argv[])`.

## Control Flow
Defined entry/helper units include `ExternalWrite(void *addr)`, `RegularWrite(void *addr)`, `main(int argc, char *argv[])`. Control flow notable for FileCheck validation.

## Dependencies
direct includes/imports: `<thread>`; LLVM lit substitutions/FileCheck drive compilation and execution; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 92 lines, 2509 bytes. Directive mix: 2 `RUN`, 16 `CHECK`. Representative lines: `RUN: %clangxx_tsan %s -o %t`; `RUN: %deflake %run %t 2>&1 | FileCheck %s`; `CHECK: Start.`; `CHECK: WARNING: ThreadSanitizer: Swift access race`; `CHECK: Modifying access of Swift variable at {{.*}} by thread {{.*}}`; `CHECK: Previous modifying access of Swift variable at {{.*}} by thread {{.*}}`; `CHECK: SUMMARY: ThreadSanitizer: Swift access race`; `CHECK: external+external test done.`.
