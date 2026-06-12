# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan_interceptors.cpp

## Purpose
`dfsan_interceptors.cpp` installs low-level interceptors for allocation, mapping, and TLS operations. It routes libc allocator calls to DFSan's allocator and clears labels for memory that the kernel, loader, or allocator creates or destroys.

## Important APIs/Data Structures
- `interceptors_initialized` prevents double installation.
- `DlsymAlloc` provides temporary allocation before DFSan initialization, mainly for dynamic symbol resolution paths.
- Allocation interceptors cover `malloc`, `calloc`, `realloc`, `reallocarray`, `free`, `cfree`, `aligned_alloc`, `memalign`, `__libc_memalign`, `posix_memalign`, `valloc`, and `pvalloc`.
- Metadata/query interceptors cover `mallinfo`, `mallopt`, `malloc_stats`, and `malloc_usable_size`.
- Mapping interceptors cover `mmap`, `mmap64`, and `munmap`.
- `__tls_get_addr` interception detects dynamically allocated TLS blocks and clears their labels.

## Control Flow
`initialize_interceptors()` calls `INTERCEPT_FUNCTION` for every supported symbol and marks initialization complete. Allocator interceptors use `DlsymAlloc` before DFSan is initialized, then forward to `dfsan_allocator.cpp` wrappers. `mmap` and `mmap64` use internal mmap before initialization; afterward they ensure DFSan is initialized, call the real function, and clear labels over the mapped range. `munmap` clears labels after successful unmapping. `__tls_get_addr` updates sanitizer_common DTLS bookkeeping and clears labels for new dynamic TLS blocks.

## Dependencies
- Depends on `dfsan.h` allocator and label APIs.
- Depends on `dfsan_thread.h` for current thread TLS boundaries.
- Uses interception macros from `interception/interception.h`.
- Uses sanitizer_common allocator dlsym support, allocator interface, errno, POSIX helpers, platform limits, write-exec reporting, and TLS tracking.

## Integration Points
- Called from `DFsanInit()` in `dfsan.cpp` after shadow/origin memory is ready.
- Allocation interceptors are the libc entry points for `dfsan_allocator.cpp`.
- TLS interception complements `DFsanThread::ClearShadowForThreadStackAndTLS()` by handling dynamic TLS allocations after thread initialization.
- Mmap interceptors maintain shadow cleanliness for memory not allocated through the DFSan allocator.

## Risks
- Interceptors must avoid recursive DFSan initialization; `COMMON_INTERCEPTOR_ENTER` guards `dfsan_init_is_running`.
- Missing an allocator entry point can leave heap memory outside DFSan's allocator and break label clearing or size queries.
- `mmap` label clearing rounds to page size; incorrect length handling could over-clear adjacent metadata if mappings are not page-aligned as expected.
- Dynamic loader paths before initialization rely on `DlsymAlloc` ownership checks to avoid freeing temporary allocations through the DFSan allocator.

## Test/Build Signals
- Build depends on platform support for interception and POSIX TLS helpers.
- Tests should cover allocation before/after initialization, `posix_memalign` output pointer label clearing, mmap/munmap label clearing, and dynamic TLS label clearing.
- `detect_write_exec` common flag should still report write-exec mmap cases.
