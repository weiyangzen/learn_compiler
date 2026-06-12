# Research: sources/llvm-project/compiler-rt/include/sanitizer/hwasan_interface.h

## Purpose

This header defines the public HWAddressSanitizer interface. It exposes runtime initialization hooks, memory and pointer tag manipulation, stack-transition annotations, thread lifecycle hooks, diagnostics, error-report callbacks, and HWASan allocator entry points.

## Important APIs/Data Structures

- Initialization and options: `__hwasan_init_static()` and the optional user-provided `__hwasan_default_options()`.
- Allocator tagging controls: `__hwasan_enable_allocator_tagging()` and `__hwasan_disable_allocator_tagging()`.
- Tag operations: `__hwasan_tag_memory`, `__hwasan_tag_pointer`, and `__hwasan_get_tag_from_pointer`.
- Non-local control-flow annotations: `__hwasan_handle_longjmp` and `__hwasan_handle_vfork`.
- Thread lifecycle hooks: `__hwasan_thread_enter` and `__hwasan_thread_exit`.
- Diagnostics: `__hwasan_print_shadow`, `__hwasan_print_memory_usage`, and `__hwasan_test_shadow`.
- Error reporting: `__hwasan_set_error_report_callback`.
- Allocator ABI surface: `__sanitizer_posix_memalign`, `__sanitizer_memalign`, `__sanitizer_aligned_alloc`, `__sanitizer___libc_memalign`, `__sanitizer_valloc`, `__sanitizer_pvalloc`, `__sanitizer_free`, `__sanitizer_cfree`, `__sanitizer_malloc_usable_size`, `__sanitizer_mallinfo`, `__sanitizer_mallopt`, `__sanitizer_malloc_stats`, `__sanitizer_calloc`, `__sanitizer_realloc`, `__sanitizer_reallocarray`, and `__sanitizer_malloc`.

The header forward-declares use of `struct mallinfo` through the `__sanitizer_mallinfo()` return type but does not define the structure.

## Control Flow

The intended flow is runtime and libc-integration driven:

1. Statically linked executables may call `__hwasan_init_static()` early enough to modify the GOT before RELRO is applied.
2. The runtime consults `__hwasan_default_options()` when the user provides it.
3. Application or runtime code toggles allocator tagging and manipulates memory or pointer tags through the tag APIs.
4. Non-local jumps and `vfork` paths call the stack shadow cleanup helpers with an accurate destination stack pointer.
5. New threads call `__hwasan_thread_enter()` before instrumented code and `__hwasan_thread_exit()` before any post-exit instrumented code could run.
6. Diagnostics and error callbacks are called on demand by user code or during HWASan reporting.

## Dependencies

The header includes `<sanitizer/common_interface_defs.h>` for `SANITIZER_CDECL` and shared sanitizer ABI definitions. It relies on `size_t` and `intptr_t` coming from that common include. Public declarations are C-compatible and wrapped in `extern "C"` for C++ consumers.

## Integration Points

This file is the integration contract between HWASan runtime, libc startup/thread hooks, allocator interceptors, and applications needing explicit tag control. Static libc startup code can call `__hwasan_init_static`; threading libraries can notify thread enter/exit; custom low-level code can annotate longjmp and vfork paths; allocation wrappers can route through the `__sanitizer_*` allocator functions.

## Risks

- `__hwasan_init_static()` is documented for statically linked executables only. Calling it in regular binaries can conflict with RELRO because it modifies the GOT.
- `__hwasan_tag_memory` requires both address and size to be 16-byte aligned. Violating that contract risks incorrect tagging behavior.
- Longjmp/vfork helpers require an almost exact destination stack pointer. Over-clearing or under-clearing stack shadow can cause false reports or missed bugs.
- No instrumented code should run before `__hwasan_thread_enter()` in a child thread or after `__hwasan_thread_exit()`.
- The allocator declarations expose ABI-level hooks; signature changes can break libc/runtime interposition.
- `struct mallinfo` is not defined here, so consumers may need the platform allocator header if they inspect the returned value.

## Test/Build Signals

- The include guard is `SANITIZER_HWASAN_INTERFACE_H`.
- C and C++ header compile tests should include this file and verify linkage with a HWASan runtime.
- Static-link startup tests should cover `__hwasan_init_static()` timing relative to RELRO.
- Runtime tests should verify aligned memory tagging, pointer tag set/get, `__hwasan_test_shadow` offsets, thread enter/exit ordering, longjmp/vfork stack cleanup, allocator wrappers, and error-report callback invocation.
