# Research: sources/llvm-project/compiler-rt/test/tsan/Linux/check_memcpy.c

## Purpose
tests ThreadSanitizer behavior for `check_memcpy`; lit directives include RUN, REQUIRES. Source comments indicate: Test that verifies TSan runtime doesn't contain compiler-emitted memcpy/memmove calls. It builds the binary with TSan and check's its objdump..

## Important APIs/Data Structures
Local functions/classes: `main()`.

## Control Flow
Defined entry/helper units include `main()`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
LLVM lit substitutions/FileCheck drive compilation and execution; Linux system interfaces; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner. Expected output is coupled to FileCheck labels in the file.

## Risks
platform availability and OS-version differences; fragile diagnostic text or stderr/stdout matching.

## Test/Build Signals
Source size: 13 lines, 551 bytes. Directive mix: 1 `REQUIRES`, 2 `RUN`. Representative lines: `REQUIRES: shared_unwind, x86_64-target-arch`; `RUN: %clang_tsan -O1 %s -o %t`; `RUN: llvm-objdump -d -l %t | FileCheck --implicit-check-not="{{(callq|jmpq) .*<(__interceptor_.*)?mem(cpy|set|move)>}}" %s`.
