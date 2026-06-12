# Research: sources/llvm-project/libcxx/include/__format/enable_insertable.h

## Purpose

`enable_insertable.h` defines an internal opt-in variable template used by format buffering to decide whether a back-inserted container can be bulk-inserted efficiently.

## Important APIs and Data Structures

- `namespace std::__format`.
- `template<class _Container> inline constexpr bool __enable_insertable = false;`
- The variable template is available in C++20 and later, matching the availability of `<format>`.

## Control Flow

There is no runtime control flow. Other headers specialize or consult this variable at compile time. In `buffer.h`, it contributes to the `__insertable` concept, which also verifies character value type and an `insert(end, first, last)` operation.

## Dependencies

The header depends only on libc++ configuration and namespace macros. It deliberately avoids including container or iterator headers.

## Integration Points

`__format/buffer.h` includes this file to detect optimized container-inserter buffering for `back_insert_iterator`. Containers that are safe and beneficial for bulk insertion can opt in by specializing `__enable_insertable`.

## Risks

The default is false to avoid assuming that arbitrary containers support efficient or semantically correct bulk insertion. Incorrectly opting a container in can change formatting performance paths and may expose invalid `insert` behavior or iterator invalidation assumptions.

## Test/Build Signals

Signals include default non-insertable behavior for unspecialized containers, successful specialization by approved containers, `buffer.h` selecting `__container_inserter_buffer` only when the full `__insertable` concept is satisfied, and no pre-C++20 availability.
