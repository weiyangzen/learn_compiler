# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface.cpp

## Purpose
This file implements a small set of public TSan runtime entry points that are not in the generated-style `tsan_interface.inc`, mainly initialization, memory flush, 16-byte PC-qualified accesses, fiber APIs, and raw acquire/release annotations.

## Important APIs/Data Structures
Key APIs are `__tsan_init`, `__tsan_flush_memory`, `__tsan_read16_pc`, `__tsan_write16_pc`, `__tsan_unaligned_read16`, `__tsan_unaligned_write16`, `__tsan_get_current_fiber`, `__tsan_create_fiber`, `__tsan_destroy_fiber`, `__tsan_switch_to_fiber`, `__tsan_set_fiber_name`, `__tsan_acquire`, and `__tsan_release`. The file works with `ThreadState` pointers and uses `CALLERPC` plus pointer-authentication stripping for external PCs.

## Control Flow
`__tsan_init` initializes the runtime using `cur_thread_init`. `__tsan_flush_memory` clears shadow memory. The 16-byte access functions split a 16-byte operation into two 8-byte `MemoryAccess` or `UnalignedMemoryAccess` calls. Fiber APIs forward to `FiberCreate`, `FiberDestroy`, `FiberSwitch`, and `ThreadSetName`. Acquire and release annotations forward to `Acquire` and `Release` on the current thread.

## Dependencies
It includes `tsan_interface.h`, `tsan_interface_ann.h`, `tsan_rtl.h`, sanitizer internal definitions, and pointer-authentication helpers.

## Integration Points
These functions are called by compiler instrumentation, user annotations, and fiber-aware applications. They complement declarations in `tsan_interface.h` and the smaller annotation header, while delegating all stateful work to the core RTL.

## Risks
Splitting 16-byte accesses into two 8-byte accesses can miss obscure interleavings compared with a true 16-byte operation, but matches the runtime's access granularity. External PCs must be stripped correctly on pointer-authenticated platforms. Fiber misuse by clients can corrupt TSan's logical thread model.

## Test/Build Signals
Tests should cover initialization before instrumented code, 16-byte read/write reports, unaligned 16-byte instrumentation, fiber creation/switch/destruction, fiber naming, and explicit acquire/release annotations. Pointer-authentication platforms need PC normalization coverage.
