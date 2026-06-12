# Research: sources/llvm-project/compiler-rt/test/asan/TestCases/contiguous_container.cpp
## Purpose
This ASan lit test validates compiler-rt instrumentation, runtime interceptors, or public sanitizer interfaces for a focused memory-safety scenario. It focuses on contiguous-container annotation interfaces; public sanitizer interface calls; observable calls such as __asan_address_is_poisoned, __asan_poison_memory_region, assert, __sanitizer_annotate_contiguous_container, __sanitizer_verify_contiguous_container.

Source notes/comments that clarify intent:
- Test __sanitizer_annotate_contiguous_container.
- The prefix of the first incomplete granule can switch from poisoned to
- unpoisoned but not otherwise.
- The suffix of the last incomplete granule must be poisoned the same as

## Important APIs/Data Structures
Key local definitions observed in the source:
- `RoundDown`
- `GetPoisonedState`
- `TestContainer`
- `Throw`
- `ThrowAndCatch`
- `TestThrow`
- `main`
Types declared in the file:
- `T`
Runtime, libc, platform, or sanitizer APIs used:
- `__asan_address_is_poisoned`
- `__asan_poison_memory_region`
- `assert`
- `__sanitizer_annotate_contiguous_container`
- `__sanitizer_verify_contiguous_container`
- `__sanitizer_contiguous_container_find_bad_address`
- `__asan_unpoison_memory_region`
- `__sanitizer_annotate_double_ended_contiguous_container`
- `__sanitizer_verify_double_ended_contiguous_container`
- `__sanitizer_double_ended_contiguous_container_find_bad_address`
- `atoi`

## Control Flow
The lit harness has 1 RUN directive(s) that compile and execute the file with ASan-specific substitutions or environment variables. Execution enters `main`, sets up the tested allocation/state, performs the intentional valid or invalid access, and relies on assertions or FileCheck output to classify the result. Container helper loops move logical begin/end positions, then verify poisoned and unpoisoned shadow bytes around the storage boundaries.

## Dependencies
- Headers: `defines.h`, `algorithm`, `numeric`, `vector`, `assert.h`, `sanitizer/asan_interface.h`, `stdio.h`, `stdlib.h`, `string.h`.
- Lit metadata: RUN=1.
- Compile-time symbols/macros observed: `ATTRIBUTE_NOINLINE`.

## Integration Points
- compiler-rt ASan lit substitutions for instrumented C/C++ compile and run steps.
- Public sanitizer interface headers and runtime entry points exposed by compiler-rt.
- C library and CRT interceptors implemented or wrapped by ASan.

## Risks
- Allocator quarantine, redzone size, and interception options affect whether the expected access lands in poisoned shadow memory.

## Test/Build Signals
- `RUN: %clangxx_asan -fexceptions -O %s -o %t && %env_asan_opts=detect_stack_use_after_return=0 %run %t`

## Research Scope
- This report was derived from the listed source file only, using its directives, includes, symbols, comments, and expected output patterns.
