# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/stack_container_dynamic_lib.c
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on contiguous-container annotation interfaces; public sanitizer interface calls; expected diagnostics for container-overflow; observable calls such as __sanitizer_annotate_contiguous_container, assert, snprintf, printf.

Source notes/comments that clarify intent:
- Test to demonstrate compile-time disabling of container-overflow checks
- in order to handle uninstrumented libraries
- Mimic a closed-source library compiled without ASan
- Mimic multiple files being linked into a single executable,

## Important APIs/Data Structures
Key local definitions observed in the source:
- `init`
- `destroy`
- `push`
- `pop`
- `push_value_to_stack`
- `do_push_value_to_stack`
- `main`
Types declared in the file:
- `Stack`
Runtime, libc, platform, or sanitizer APIs used:
- `__sanitizer_annotate_contiguous_container`
- `assert`
- `snprintf`
- `printf`

## Control Flow
The lit harness has 10 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Container helper loops move logical begin/end positions, then verify poisoned and unpoisoned shadow bytes around the storage boundaries. Expected output fragments are matched with FileCheck, usually after a `not %run` command when ASan is expected to terminate the process.

## Dependencies
- Headers: `assert.h`, `sanitizer/common_interface_defs.h`, `stdio.h`, `stdlib.h`, `string.h`, `dlfcn.h`.
- Lit metadata: RUN=10, UNSUPPORTED=1.
- Compile-time symbols/macros observed: `DSHARED_LIB`, `DMULTI_SOURCE`, `ASAN_OPTIONS`, `CONTAINER`, `OVERFLOW`, `D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`, `SHARED_LIB`, `MULTI_SOURCE`, `RTLD_NOW`, `BOOM`, `SUCCESS`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- LLVM FileCheck diagnostics matching for ASan stderr/stdout reports.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Platform gating is part of correctness; changing target triples, features, or unsupported lists can make the test run in environments where its assumptions do not hold.
- FileCheck patterns are coupled to ASan report wording and stack formatting; runtime message changes may require coordinated updates.
- The test intentionally triggers undefined or invalid memory behavior, so optimizer changes must preserve the faulting access used to exercise ASan.

## Test/Build Signals
- `UNSUPPORTED: target={{.*windows-.*}}`
- `RUN: %clang_asan -fno-sanitize=address -DSHARED_LIB %s %fPIC -shared -o %t-so.so`
- `RUN: %clang_asan -DMULTI_SOURCE %s -c -o %t-object.o`
- `RUN: %clang_asan %s -c -o %t-main.o`
- `RUN: %clang_asan -o %t %t-main.o %t-object.o %libdl`
- `RUN: not %run %t 2>&1 | FileCheck %s`
- `RUN: %env_asan_opts=detect_container_overflow=0 %run %t 2>&1 | FileCheck --check-prefix=CHECK-NO-CONTAINER-OVERFLOW %s`
- `RUN: %clang_asan -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ -DMULTI_SOURCE %s -c -o %t-object.o`
- `RUN: %clang_asan -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ %s -c -o %t-main.o`
- `RUN: %clang_asan -D__SANITIZER_DISABLE_CONTAINER_OVERFLOW__ -o %t %t-main.o %t-object.o %libdl`
- `RUN: %run %t 2>&1 | FileCheck --check-prefix=CHECK-NO-CONTAINER-OVERFLOW %s`
- FileCheck expectations include: `CHECK: AddressSanitizer: container-overflow`; `CHECK-NO-CONTAINER-OVERFLOW: SUCCESS`.

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
