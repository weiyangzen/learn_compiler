# Research: sources/gcc/libsanitizer/tsan/tsan_interface.cpp

## Purpose
This file provides a small set of concrete ThreadSanitizer ABI entry points that are not generated from `tsan_interface.inc`. It covers process initialization, 16-byte access helpers with explicit PCs, unaligned 16-byte helpers, fiber lifecycle APIs, and the public acquire/release annotation hooks.

## Important APIs/Data Structures
- `__tsan_init()` boots the runtime via `Initialize(cur_thread_init())`.
- `__tsan_flush_memory()` forwards to `FlushShadowMemory()`.
- `__tsan_read16_pc` and `__tsan_write16_pc` split 16-byte accesses into two 8-byte `MemoryAccess` calls.
- Fiber APIs: `__tsan_get_current_fiber`, `__tsan_create_fiber`, `__tsan_destroy_fiber`, `__tsan_switch_to_fiber`, `__tsan_set_fiber_name`.
- Synchronization annotations: `__tsan_acquire` and `__tsan_release`.
- Core runtime state is `ThreadState`, obtained from `cur_thread()` or `cur_thread_init()`.

## Control Flow
- Initialization enters through `__tsan_init`, which ensures a current thread exists and then initializes the runtime.
- 16-byte read/write helpers strip pointer authentication from explicit PCs and report two adjacent 8-byte operations.
- Unaligned 16-byte helpers use the caller PC instead of an explicit one and report two `UnalignedMemoryAccess` operations.
- Fiber APIs map directly to runtime helpers such as `FiberCreate` and `FiberSwitch`.
- Acquire/release annotations are one-step wrappers around runtime happens-before primitives.

## Dependencies
- Public declarations from `tsan_interface.h` and `tsan_interface_ann.h`.
- Runtime services from `tsan_rtl.h`.
- Pointer-auth stripping from `sanitizer_ptrauth.h`.

## Integration Points
- Compiler-emitted instrumentation and external runtimes call these ABI symbols directly.
- Fiber-capable schedulers use the exported fiber API to move TSan thread state between logical execution contexts.
- Annotation libraries and user code rely on `__tsan_acquire`/`__tsan_release` as low-level synchronization hooks.

## Risks
- The 16-byte helpers intentionally model wide accesses as two 8-byte operations, so precision depends on the runtime’s assumptions about adjacent words.
- All entry points assume `cur_thread()` state is valid once initialization has completed; misuse before `__tsan_init` can break accounting.
- Fiber switching correctness depends on callers pairing create/switch/destroy operations consistently.

## Test/Build Signals
- The file is minimal glue code with no local conditional compilation beyond the shared headers, so ABI drift is the main maintenance risk.
- The use of `SANITIZER_INTERFACE_ATTRIBUTE` and `extern "C"` confirms these symbols are part of the externally visible runtime interface.

