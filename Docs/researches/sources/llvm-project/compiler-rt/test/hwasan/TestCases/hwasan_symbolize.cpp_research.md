# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/hwasan_symbolize.cpp

## Purpose

This source is a HWAddressSanitizer regression test for heap buffer overflow diagnostics, threaded sanitizer behavior, allocator interception, symbolization output. The file-level comments state: LINKIFY: <a href="http://test.invalid/hwasan_symbolize.cpp:[[@LINE-1]]"> LINKIFY: <a href="http://test.invalid/hwasan_symbolize.cpp:[[@LINE-6]]">

## Important APIs and Data Structures

Entry points/helpers: `main`. Stateful globals/buffers include `sink`. Important runtime/library APIs exercised include `__hwasan_enable_allocator_tagging`, `malloc`. Header dependencies expose `sanitizer/hwasan_interface.h`, `stdlib.h`.

## Control Flow

The lit script builds and runs the program through 6 `RUN:` directives. At runtime, `main` selects behavior from command-line arguments, allocates and releases memory, matches diagnostics with FileCheck.

## Dependencies

Source headers: `sanitizer/hwasan_interface.h`, `stdlib.h`. lit substitutions/tools used by the `RUN:` lines include `%t`, `%clang_hwasan`, `%s`, `%t/hwasan_symbolize_test`, `%S`, `%t/hwasan_symbolize_test.linkify`, `%env_hwasan_opts`, `%run`. Runtime options are passed through `%env_hwasan_opts`.

## Integration Points

The test integrates with the HWAddressSanitizer lit suite through its `RUN:` lines, compiler substitutions, environment variables, and FileCheck expectations. It validates the sanitizer runtime, compiler instrumentation, and report formatting at the source level rather than through a library API.

## Risks

The expected failure path is part of the contract; changing exit status or report wording can break the test even if the sanitizer still detects the bug. Concurrency/process behavior can be timing-sensitive and platform-dependent. Report formatting and binary metadata assumptions are fragile across linkers, debug info modes, and path normalization. Allocator behavior depends on sanitizer options, quarantine/tagging policy, and system allocation limits.

## Test and Build Signals

There are 6 `RUN:` directives; successful lit execution is the primary build/test signal. FileCheck prefixes present in the source include `CHECK`. Compilation through sanitizer-aware clang substitutions verifies instrumentation and runtime linkage. Execution through `%run` verifies the runtime behavior under lit's sanitizer launcher environment.

## Source Notes

Representative `RUN:` coverage: `rm -rf %t && mkdir -p %t; %clang_hwasan -Wl,--build-id -g %s -o %t/hwasan_symbolize_test; echo '[{"prefix": "'"%S"'/", "link": "http://test.invalid/{file}:{line}"}]' > %t/hwasan_symbolize_test.linkify`. Top-level source cues were used for the purpose statement; no outside files were needed for this report.
