# Research: sources/llvm-project/libc/src/__support/CPP/span.h

## Purpose
Implements a trimmed dynamic-extent `span` view.

## Important APIs/Data Structures
`cpp::span<T>` exposes element/value types, pointer constructors, array and `cpp::array` constructors, `data`, `size`, `empty`, iterators, element access, `front`, `back`, `subspan`, `first`, and `last` style slicing.

## Control Flow
Constructors store pointer and size; slicing methods return new spans with adjusted pointer/count. Const-view compatibility is enforced with type traits.

## Dependencies
Depends on `array.h`, `limits.h`, `type_traits.h`, `<stddef.h>`, and libc macros.

## Integration Points
Used across support containers, allocators, and stream utilities for non-owning contiguous buffers.

## Risks
No static extent, bounds checking, fancy iterators, or broad implicit conversions. Callers must ensure lifetime and bounds.

## Test/Build Signals
CMake target `span`; tests should cover mutable-to-const construction and slicing behavior.
