# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_interface.h

## Purpose

This header redeclares the public C sanitizer allocator interface for runtime-internal use. It lets common sanitizer code call exported allocator query functions, hook installation APIs, weak hook symbols, purge hooks, and memory profile printers without including public installed headers.

## Important APIs/Data Structures

The file declares `extern "C"` functions such as `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_ownership`, `__sanitizer_get_allocated_begin`, `__sanitizer_get_allocated_size`, `__sanitizer_get_current_allocated_bytes`, heap/free/unmapped byte queries, and `__sanitizer_install_malloc_and_free_hooks`. Weak extension points include `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`, `__sanitizer_purge_allocator`, and `__sanitizer_print_memory_profile`.

## Control Flow

There is no executable control flow in this header. It establishes ABI declarations and uses `SANITIZER_INTERFACE_ATTRIBUTE` and `SANITIZER_WEAK_ATTRIBUTE` to control symbol visibility and override behavior.

## Dependencies

It depends on `sanitizer_internal_defs.h` for `uptr` and sanitizer symbol attributes. The implementation side is distributed across sanitizer runtimes and common support code, including the default hook definitions in `sanitizer_common.cpp`.

## Integration Points

Allocator implementations expose these C symbols to users and to internal sanitizer modules. Hook installation integrates with `RunMallocHooks` and `RunFreeHooks`; allocator statistics queries integrate with combined allocator implementations; weak purge/profile hooks allow runtimes to provide optional functionality.

## Risks

This file is ABI-sensitive: signature, calling convention, visibility, and weak-symbol changes can break external clients or sanitizer runtimes. Because it redeclares public functions, divergence from the public interface would cause link or behavior mismatches.

## Test/Build Signals

Relevant signals are compiler-rt builds on ELF, Mach-O, and COFF targets, allocator interface tests, dynamic-link tests that verify weak overrides, and sanitizer API tests that call the exported query and hook functions.
