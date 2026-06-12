# Research: sources/llvm-project/libc/src/__support/CPP/atomic.h

## Purpose
Implements libc-local atomic wrappers over compiler builtins with optional scoped memory support.

## Important APIs/Data Structures
Defines `MemoryOrder`, `MemoryScope`, `Atomic<T>`, `AtomicRef<T>`, `atomic_thread_fence`, and `atomic_signal_fence`. Atomic operations include load/store, compare exchange, exchange, fetch add/or/and/sub, and non-atomic initialization `set`.

## Control Flow
Methods translate enum orders/scopes to builtin arguments, choose scoped builtins when available, and otherwise use GNU `__atomic` builtins. `AtomicRef` applies the same operations to an external object.

## Dependencies
Depends on type traits, unique object representation checks, macros, and architecture properties.

## Integration Points
Used where libc needs lock-free-style atomics without `<atomic>`, including synchronization primitives and low-level runtime code.

## Risks
Only trivially copyable, movable/assignable types with unique object representations are allowed. Memory scope falls back to zero without scoped builtin macros, which may hide target-specific intent.

## Test/Build Signals
CMake target `atomic`; build failures are expected for unsupported types via static assertions. Runtime tests should cover memory ordering and integral fetch operations.
