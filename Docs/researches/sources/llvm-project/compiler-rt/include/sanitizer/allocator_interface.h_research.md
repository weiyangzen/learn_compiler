# Research: sources/llvm-project/compiler-rt/include/sanitizer/allocator_interface.h

## Purpose
This public sanitizer header exposes allocator introspection and hook APIs shared by sanitizer runtimes. It lets programs query allocation ownership and allocator statistics, install malloc/free hooks, and request allocator purging.

## Important APIs/Data Structures
Important APIs include `__sanitizer_get_estimated_allocated_size`, `__sanitizer_get_ownership`, `__sanitizer_get_allocated_begin`, `__sanitizer_get_allocated_size`, `__sanitizer_get_allocated_size_fast`, `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_heap_size`, `__sanitizer_get_free_bytes`, `__sanitizer_get_unmapped_bytes`, weak hook declarations `__sanitizer_malloc_hook`, `__sanitizer_free_hook`, `__sanitizer_ignore_free_hook`, `__sanitizer_install_malloc_and_free_hooks`, and `__sanitizer_purge_allocator`.

## Control Flow
The header declares C ABI functions under `extern "C"` for C++ users. Hook declarations allow sanitizer runtimes to call user-provided callbacks on allocation and free events, or let users install function pointers through the install API.

## Dependencies
It includes `<stddef.h>` for `size_t` and relies on sanitizer runtimes to provide function implementations. Calling convention macros come from local preprocessor definitions when needed.

## Integration Points
ASan, Scudo, MemProf, and related sanitizer runtimes expose these symbols to instrumented programs and tests. `include/CMakeLists.txt` installs it with sanitizer headers and also with MemProf-only builds when needed.

## Risks
Allocator ownership and size queries are runtime-specific and may have undefined or sentinel behavior for non-owned pointers. Hooks can introduce reentrancy and performance costs. ABI names are public and must remain stable.

## Test/Build Signals
Signals include sanitizer allocator interface tests linking against sanitizer runtimes, hook invocation tests, and statistic queries returning sane values under ASan or other allocator-backed runtimes.
