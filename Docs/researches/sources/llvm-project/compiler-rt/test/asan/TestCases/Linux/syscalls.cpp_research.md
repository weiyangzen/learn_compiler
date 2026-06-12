# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Linux/syscalls.cpp

## Purpose
This Linux AddressSanitizer test exercises `syscalls.cpp` and records the expected compile/run outcome through lit directives and FileCheck patterns.

## Important APIs/Data Structures
Primary local definitions: `main`. Important runtime/library calls and hooks: `glob`, `__sanitizer`.

## Control Flow
Execution enters `main`. FileCheck expects `AddressSanitizer`.

## Dependencies
C/C++ dependencies include `<assert.h>`, `<errno.h>`, `<glob.h>`, `<stdio.h>`, `<string.h>`, `<sanitizer/linux_syscall_hooks.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Linux behavior. It integrates with threading and TLS state, stack poisoning/unpoisoning and unwinding, Linux-specific ASan runtime behavior.

## Risks
The expected result is often a failing process, so a missing crash can be as important as an unexpected crash.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `AddressSanitizer`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O0 %s -o %t && not %run %t 2>&1 | FileCheck %s`
- Representative checks: `AddressSanitizer: stack-buffer-{{.*}}erflow`, `READ of size {{.*}} at {{.*}} thread T0`, `{{#[0-9]+ .*}} in __sanitizer_syscall{{.*}}recvmsg`
