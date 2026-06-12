# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/Windows/unsymbolized.cpp
## Purpose
This Windows ASan lit test validates sanitizer behavior against Windows runtime, heap, thread, symbolization, or exception machinery. It focuses on expected diagnostics for heap-use-after-free; observable calls such as printf, malloc, free.

Source notes/comments that clarify intent:
- When we link a binary without the -debug flag, ASan should print out VAs
- instead of RVAs. The frames for main and do_uaf should be above 0x400000,
- which is the default image base of an executable.

## Important APIs/Data Structures
Key local definitions observed in the source:
- `main`
- `do_uaf`
Runtime, libc, platform, or sanitizer APIs used:
- `printf`
- `malloc`
- `free`

## Control Flow
The lit harness has 4 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `../defines.h`, `stdio.h`, `stdlib.h`.
- Lit metadata: RUN=4, REQUIRES=1.
- Compile-time symbols/macros observed: `OUT`, `ATTRIBUTE_NOINLINE`.

## Integration Points
- Windows ASan lit substitutions, MSVC/clang-cl compilation modes, and CRT linkage options.
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- Windows ABI, loader, heap, and symbolization behavior can vary across architectures and CRT modes, so diagnostics may be sensitive to build flags and OS behavior.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: rm -f %t.pdb`
- `RUN: %clangxx_asan -c -O2 %s -o %t.obj`
- `RUN: lld-link /nologo /OUT:%t.exe %t.obj -defaultlib:libcmt -nodefaultlib:msvcrt -defaultlib:oldnames %asan_static_runtime_thunk %asan_lib`
- `RUN: not %run %t.exe 2>&1 | FileCheck %s`
- `REQUIRES: lld-available`
- FileCheck expectations include: `CHECK: AddressSanitizer: heap-use-after-free`; `CHECK: #0 {{0x[a-f0-9]+ \(.*[\\/]unsymbolized.cpp.*.exe\+(0x40|0x14000)[a-f0-9]{4}\)}}`; `CHECK: #1 {{0x[a-f0-9]+ \(.*[\\/]unsymbolized.cpp.*.exe\+(0x40|0x14000)[a-f0-9]{4}\)}}`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
