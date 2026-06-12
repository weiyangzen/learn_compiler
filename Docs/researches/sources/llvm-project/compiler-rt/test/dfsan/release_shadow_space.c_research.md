# Research: sources/llvm-project/compiler-rt/test/dfsan/release_shadow_space.c

## Purpose

`sources/llvm-project/compiler-rt/test/dfsan/release_shadow_space.c` checks DFSan shadow-space release behavior after large mappings are discarded.

## Important APIs/Data Structures

Primary APIs/functions visible in the file: `dfsan_interface`, `sscanf`, `strstr`, `mmap`, `dfsan_label`, `dfsan_set_label`, `munmap`, `fprintf`. File-local functions or entry points: `get_rss_kb`, `main`. Includes: `assert.h`, `sanitizer/dfsan_interface.h`, `stdbool.h`, `stdio.h`, `string.h`, `sys/mman.h`, `unistd.h`. Macros/data constants: no file-local macros. The most important observable checks are: f; feof(f); before < 1000000; after_mmap >= before + mmap_cost_kb; after_fixed_mmap <= before + delta + mmap_origin_chain_kb; after_munmap <= before + delta + mmap_origin_chain_kb.

## Control Flow

The test starts from `get_rss_kb` and sets up small labeled values or runtime state, then drives the operation under test. It observes labels, origins, callbacks, process state, or assertions after the operation. notable literals or tokens include `/proc/%ld/task/%ld/smaps`, `r`, `Rss: %ld kB`, `Rss: `.

## Dependencies

This DFSan test depends on `%clang_dfsan`, `%run`, libc/POSIX facilities referenced by its includes (`assert.h`, `sanitizer/dfsan_interface.h`, `stdbool.h`, `stdio.h`, `string.h`, `sys/mman.h`, `unistd.h`), and `<sanitizer/dfsan_interface.h>` when label APIs are used.

## Integration Points

It integrates with compiler-rt DFSan instrumentation, DFSan interceptors/wrappers, lit substitutions for DFSan compilation, and sanitizer runtime label/shadow/origin state.

## Risks

The main risk is ABI or interceptor drift: labels can be lost at call boundaries, signal/thread wrappers can miss shadow state, or assertions can become flaky when runtime state is reused incorrectly.

## Test/Build Signals

Lit/build directives: no inline RUN line; it is exercised through the enclosing lit/CMake suite or by another test file. No explicit REQUIRES/UNSUPPORTED/XFAIL marker is present in this file. Passing signals come from the listed assertions, expected sanitizer reports, FileCheck patterns, configured lit substitutions, or successful suite configuration, depending on whether this file is a test source, helper, data input, or build configuration.
