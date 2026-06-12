# Research: sources/gcc/libsanitizer/include/sanitizer/hwasan_interface.h

## Purpose
Declares the public HWASan runtime interface used by programs, libc hooks, and allocators to initialize the runtime, manipulate memory/pointer tags, manage thread and non-local-jump boundaries, inspect shadow state, and access HWASan-backed allocation entry points.

## Important APIs/data structures
The API surface groups naturally into startup/configuration (`__hwasan_init_static`, `__hwasan_default_options`), allocator tagging control, explicit memory/pointer tag operations, non-local jump and `vfork` stack cleanup, thread enter/exit hooks, shadow/report helpers (`__hwasan_print_shadow`, `__hwasan_print_memory_usage`, `__hwasan_test_shadow`, `__hwasan_set_error_report_callback`), and a large block of malloc-family entry points re-exported with `__sanitizer_*` names. `struct mallinfo` appears as an opaque libc ABI type in the declarations but is not defined here.

## Control flow
The comments define several lifecycle protocols. Static executables may call `__hwasan_init_static` very early before RELRO is applied. Child threads are expected to call `__hwasan_thread_enter` before instrumented code and `__hwasan_thread_exit` before teardown completes. Longjmp and `vfork` support require explicit stack shadow clearing calls with destination stack pointers. Manual memory-tagging requires 16-byte alignment for address and size.

## Dependencies
Includes only `sanitizer/common_interface_defs.h`, keeping the public ABI decoupled from HWASan internals. Actual implementations live across the HWASan runtime, including thread management, poisoning, allocator, and reporting code.

## Integration points
This header is the external face of the private machinery described in `hwasan_thread.*`, `hwasan_report.*`, and the setjmp/tag-mismatch assembly. Libc startup and thread libraries are expected consumers of the init/thread hooks. The allocator function block integrates HWASan's allocator with callers that expect conventional libc allocation entry points.

## Risks
Several APIs are low-level and easy to misuse: `__hwasan_init_static` is only valid for statically linked executables, memory-tagging requires strict alignment, and longjmp/vfork cleanup depends on nearly exact destination stack addresses. The allocator declarations also expose libc-adjacent ABI surface that must stay compatible with platform expectations.

## Test/build signals
The strongest signals are successful linkage of the public entry points and correct behavior in static-startup, thread-lifecycle, and longjmp/vfork integration tests. The comment-heavy declarations make it clear that protocol compliance matters as much as type correctness.
