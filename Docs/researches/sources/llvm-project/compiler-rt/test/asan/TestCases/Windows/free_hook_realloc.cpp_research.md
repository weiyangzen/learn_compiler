# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/free_hook_realloc.cpp

## Purpose
Check that free hook doesn't conflict with Realloc. common tests on Windows.

## Important APIs/Data Structures
Primary local definitions: `__sanitizer_free_hook`, `main`. Important runtime/library calls and hooks: `malloc`, `realloc`, `free`, `write`, `__sanitizer`.

## Control Flow
Execution enters `__sanitizer_free_hook`, `main`. The test allocates memory, then deliberately uses a boundary, lifetime, or ownership case.

## Dependencies
C/C++ dependencies include `<stdlib.h>`, `<io.h>`, `<sanitizer/allocator_interface.h>`. lit dependencies include `%clangxx_asan`, `FileCheck`, `%run`.

## Integration Points
The report belongs to the compiler-rt ASan lit suite and validates Windows behavior. It integrates with allocation/deallocation diagnostics, Windows ASan runtime behavior.

## Risks
Risk is mainly drift between the test assumptions and compiler-rt lit substitution behavior.

## Test/Build Signals
2 RUN directive(s) compile or execute the test. FileCheck patterns assert `FreeHook`, `Passed`.

## Source Evidence
- RUN directives: 2; first directive: `%clangxx_asan -O2 %s -o %t`
- Representative checks: `FreeHook`, `Passed`
