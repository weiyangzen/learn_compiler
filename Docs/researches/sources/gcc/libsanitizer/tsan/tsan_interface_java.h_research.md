# Research: sources/gcc/libsanitizer/tsan/tsan_interface_java.h

## Purpose
This header defines the public JVM-oriented ThreadSanitizer ABI for verifying Java or mixed Java/C++ programs. It describes how a JVM can report managed-heap lifetime, locking, and explicit synchronization events to the native TSan runtime.

## Important APIs/Data Structures
- Type alias `jptr` represents Java heap addresses and sizes.
- Runtime lifecycle: `__tsan_java_init` and `__tsan_java_fini`.
- Heap callbacks: `__tsan_java_alloc`, `__tsan_java_free`, `__tsan_java_move`, `__tsan_java_finalize`, `__tsan_java_find`.
- Lock modeling: `__tsan_java_mutex_lock/unlock`, read-lock forms, and recursive unlock/restore helpers.
- Explicit synchronization: `__tsan_java_acquire`, `__tsan_java_release`, `__tsan_java_release_store`.

## Control Flow
- Declarative only: the file defines the ABI that a JVM must call into.
- The comments document ordering requirements, such as calling `__tsan_java_init` before all other callbacks and using `__tsan_java_finalize` on the finalizer thread before batches of finalizers.

## Dependencies
- No runtime-internal TSan headers are exposed here; the file defines its own export macro and stays C-compatible.

## Integration Points
- JVM implementations or adapters include this header to drive the TSan runtime from Java events.
- The comments explicitly route ordinary memory accesses to `__tsan_readN/writeN` and volatile or atomic operations to the standard atomic ABI, so this header is one part of a larger mixed-language contract.

## Risks
- The semantics are only partially self-contained; callers must combine this API correctly with the native memory and atomic interfaces.
- The recursive lock/unlock pair has a strict handshake contract through the returned recursion count.

## Test/Build Signals
- The documentation includes concrete usage guidance and test references, which is a stronger-than-usual sign that the ABI is meant for external embedders rather than internal-only use.

