# Research: sources/llvm-project/libcxx/include/__memory/destruct_n.h

## Purpose
Provides a small stateful cleanup functor for destroying a counted run of constructed objects.

## Important APIs/Data Structures
`__destruct_n` stores a size and has `__incr<T>`, `__set(size_t, T*)`, and call operator `operator()(T*)`. It specializes behavior for trivially destructible types.

## Control Flow
For nontrivially destructible types, it increments or sets the stored count and later loops over that many objects calling destructors. For trivially destructible types, operations are no-ops.

## Dependencies
Uses `size_t`, `integral_constant`, and `is_trivially_destructible`.

## Integration Points
Used in uninitialized construction paths where a guard tracks how many elements need cleanup after a throw.

## Risks
The stored count must match the number of actually constructed elements. Trivial-destructor elision must not hide side effects, which is why it depends on the standard trait.

## Test/Build Signals
Cover partial construction cleanup, trivially destructible no-op behavior, count increment/set paths, and constexpr C++26 annotations.
