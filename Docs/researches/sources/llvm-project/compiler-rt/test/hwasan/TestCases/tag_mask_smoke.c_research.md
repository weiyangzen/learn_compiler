# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/tag_mask_smoke.c

## Purpose

This source is a HWAddressSanitizer regression test for allocator interception. The file-level comments state: / Running this once doesn't really prove anything, but it is a smoke test / that we don't crash. DUMP: [alloc] {{.*}} 10{{$}}

## Important APIs and Data Structures

Entry points/helpers: `main`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `__hwasan_get_tag_from_pointer`, `__hwasan_disable_allocator_tagging`, `malloc`, `free`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 2 `RUN:` directives. At runtime, `main` allocates and releases memory.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%clang_hwasan`, `%s`, `%t`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 2 `RUN:` directives; successful lit execution is the primary build/test signal. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `%clang_hwasan -O0 %s -o %t; %env_hwasan_opts=tag_bits=7 %run %t 2>&1`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
