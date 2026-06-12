# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Posix/coverage-fork.cpp

## Purpose
Ideally a forked-subprocess should only report it's own coverage, not parent's one. But trace-pc-guard currently does nothing special for fork, and thus this test is relaxed.

## Important APIs/Data Structures
Primary local definitions: `foo`, `bar`, `baz`, `main`. Important runtime/library calls and hooks: `fork`, `wait`, `write`, `strlen`, `printf`, `snprintf`.

## Control Flow
Execution enters `foo`, `bar`, `baz`, `main`. A child thread or process path exercises runtime state outside the initial thread. A libc/interceptor call is made on an intentionally sensitive buffer or format path.

## Dependencies
C/C++ dependencies include `<stdio.h>`, `<string.h>`, `<sys/wait.h>`, `<unistd.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`. unsupported configurations are `android`, `iossim`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates POSIX behavior. It integrates with sanitizer coverage output, FORTIFY and printf-family interception, POSIX ASan runtime behavior.

## Risks
Platform feature gates are significant; changing target triples, libc versions, bitness, or runtime mode can legitimately change coverage; Kernel, signal, process, or sandbox behavior can make failures environment-sensitive; Diagnostic text and stack/coverage output are sensitive to unwind mode, symbolization, and optimization level.

## Test/Build Signals
4 RUN directive(s) compile or execute the test. FileCheck patterns assert `Child PID: [[ChildPID:[0-9]+]]`, `[[ChildPID]].sancov: {{.*}} PCs written`, `Parent PID: [[ParentPID:[0-9]+]]`, `[[ParentPID]].sancov: 3 PCs written`. UNSUPPORTED gates: `android`, `iossim`.

## Source Evidence
- RUN directives: 4; first directive: `%clangxx_asan -fsanitize-coverage=func,trace-pc-guard %s -o %t`
- Representative checks: `Child PID: [[ChildPID:[0-9]+]]`, `[[ChildPID]].sancov: {{.*}} PCs written`, `Parent PID: [[ParentPID:[0-9]+]]`, `[[ParentPID]].sancov: 3 PCs written`
