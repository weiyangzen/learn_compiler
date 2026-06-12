# Research: sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/release-shadow.c

## Purpose

`sources/llvm-project/compiler-rt/test/hwasan/TestCases/Linux/release-shadow.c` tests that retagging a large region to tag zero releases shadow RSS.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `mmap`, `madvise`, `munmap`, `sscanf`, `__hwasan_tag_memory`, `fprintf`. File-local functions or entry points: `sync_rss`, `current_rss`, `test_rss_difference`, `main`. Includes: `assert.h`, `fcntl.h`, `stdio.h`, `stdlib.h`, `sys/auxv.h`, `sys/mman.h`, `sys/stat.h`, `sys/types.h`, `unistd.h`, `sanitizer/hwasan_interface.h`. Macros/data constants: no file-local macros. The most important observable checks are: statm_fd >= 0; read(statm_fd, &buf, sizeof(buf)) > 0; sscanf(buf, "%zu %zu", &size, &rss) == 2; success_count > total_count * 0.8; rss_before <= rss_after.

## Control Flow

The test enters through `main`, sets up allocations, mappings, threads, fork/context state, or tagged pointers, then verifies HWASan behavior through assertions, RSS checks, or expected diagnostics. notable literals or tokens include `/proc/self/statm`, `diff %zu\n`, `starting rss %zu\n`, `shadow pages: %zu\n`, `p = %p\n`.

## Dependencies

This HWASan test depends on `%clang_hwasan`, HWAddressSanitizer runtime support, target OS/kernel behavior, and includes (`assert.h`, `fcntl.h`, `stdio.h`, `stdlib.h`, `sys/auxv.h`, `sys/mman.h`, `sys/stat.h`, `sys/types.h`, `unistd.h`, `sanitizer/hwasan_interface.h`).

## Integration Points

It integrates with HWASan tag instrumentation, allocator interceptors, platform-specific lit features, and FileCheck or assertion-based diagnostics.

## Risks

HWASan tests are sensitive to pointer-tagging support, kernel behavior, allocator alignment, thread/fork semantics, and shadow-memory layout; platform drift can create flakes or missed reports.

## Test/Build Signals

Lit/build directives: %clang_hwasan -mllvm -hwasan-globals=0 -mllvm -hwasan-instrument-stack=0 %s -o %t && %run %t 2>&1 requires: pointer-tagging Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
