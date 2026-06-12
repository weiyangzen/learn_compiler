# Research: sources/llvm-project/libc/src/__support/fixedvector.h

## Purpose
Defines `FixedVector<T, CAPACITY>`, a constexpr-friendly vector-like container backed by fixed-size `cpp::array` storage.

## Important APIs/Data Structures
- Constructors build from iterator ranges or repeated values while asserting capacity.
- `push_back`, `pop_back`, `back`, `operator[]`, `empty`, `size`, `reset`, and static `destroy` provide the mutable API.
- `begin/end` and `rbegin/rend` expose iterator access limited to `item_count`.

## Control Flow
- Push returns `false` when full rather than reallocating.
- Pop and reset zero used storage with `inline_memset` before adjusting `item_count`.
- Bounds are enforced by `LIBC_ASSERT` in debug/assert-enabled builds.

## Dependencies
- Depends on libc `cpp::array`, iterator helpers, `libc_assert.h`, config macros, and string memory `inline_memset`.
- Does not allocate or own dynamic resources.

## Integration Points
- Acts as a drop-in fixed-storage replacement for dynamically allocated containers in libc internals.
- The static `destroy` API mirrors dynamic data structures so callers can be generic over container strategy.

## Risks
- Zeroing `T` storage assumes byte-zeroing is safe enough for the stored type; non-trivial object semantics are not managed.
- Iterator constructors assume compatible iterators where `begin + CAPACITY` is valid.

## Test/Build Signals
- Unit tests should cover capacity boundaries, reset/destroy zeroing, iterator ranges, and const/non-const iteration.
- Compile tests should include constexpr construction and simple non-POD types only if the container is intended to support them.
