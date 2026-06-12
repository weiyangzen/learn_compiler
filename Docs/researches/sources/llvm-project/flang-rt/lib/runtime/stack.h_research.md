# Research: sources/llvm-project/flang-rt/lib/runtime/stack.h

## Purpose

`stack.h` provides a small runtime-owned stack container that avoids depending on the C++ standard library. It supports optional inline storage for the first `N` elements and dynamically allocates linked-list nodes beyond that capacity.

## Important APIs/Data Structures

- `StackStorage<T, N>` owns raw, aligned byte storage for `N` objects of type `T` without default-constructing them.
- `StackStorage<T, 0>` is a zero-storage specialization used when no inline capacity is requested.
- `Stack<T, N>` exposes `push`, move `push`, `emplace`, `top`, `pop`, and `empty`.
- `Stack<T, N>::List` is the dynamically allocated overflow node containing `next_` and `object_`.
- A `Terminator` reference is stored for allocation failures and runtime checks.

## Control Flow

On push or emplace, the stack checks whether the current size maps to inline storage. If it does, placement new constructs the element in the raw byte slot. Otherwise, a `List` node is allocated through runtime allocation helpers and linked as the top node.

`top()` validates non-emptiness, then returns either the inline object at `size_ - 1` or the `object_` in the head list node.

`pop()` validates non-emptiness, destroys either the inline object or the head list node, frees overflow memory when needed, and decrements the size. The destructor repeatedly pops until the stack is empty.

## Dependencies

- `flang-rt/runtime/memory.h` supplies `New` and `FreeMemory`.
- `flang-rt/runtime/terminator.h` supplies `Terminator` and `RUNTIME_CHECK`.
- The implementation depends on placement new, forwarding, moving, and explicit destruction, but not on `std::vector` or other STL containers.

## Integration Points

- Runtime code can instantiate `Stack<T, N>` where fixed small capacity avoids common heap allocations but still permits unbounded growth.
- All allocation and diagnostics go through Flang runtime infrastructure, making the container usable in freestanding or device-sensitive runtime contexts where STL containers are avoided.
- Inline storage layout is header-only and template-based, so users get type-specific construction and destruction at compile time.

## Risks

- The container is not thread-safe; users must provide external synchronization when sharing a stack.
- Inline objects are manually constructed and destroyed, so misuse after pop or copying the stack would be unsafe; copy and move constructors are deleted.
- Overflow list nodes are LIFO and separate from inline storage; bugs in size accounting would make `top()` select the wrong storage region.
- The destructor assumes `pop()` can run safely for every live element; destructors that throw are not supported in runtime-style code.

## Test/Build Signals

- Unit tests should exercise `N=0`, inline-only use, overflow allocation, transitions from overflow back to inline storage, move-only element types, and destructor invocation counts.
- Runtime checks should crash on `top()` or `pop()` of an empty stack.
- Build failures would expose missing includes for placement new or forwarding if the header is used in a translation unit without indirect standard headers.
