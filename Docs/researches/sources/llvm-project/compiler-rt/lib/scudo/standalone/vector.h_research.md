# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/vector.h

## Purpose
Defines Scudo’s low-level POD vector with inline storage and page-mapped external growth.

## Important APIs/Data Structures
`VectorNoCtor<T, StaticNumEntries>` implements storage operations; `Vector<T, StaticNumEntries>` adds construction/destruction and forbids copying/moving.

## Control Flow
The vector starts on `LocalData`; `push_back`, `reserve`, and `resize` grow by mapping a rounded page-sized `MemMapT`, copying POD bytes, and unmapping prior external storage. `destroy` unmaps only external buffers.

## Dependencies
Depends on `mem_map.h`, Scudo page-size helpers, `roundUpPowerOfTwo`, checks, and C `memcpy/memset`.

## Integration Points
Used by Scudo internals needing a small dynamic array without libc++ allocator dependencies.

## Risks
Only POD semantics are supported because elements are byte-copied and zero-filled. Allocation failure silently leaves push/resize without growing, so callers must tolerate unchanged size in those paths.

## Test/Build Signals
Build signal is header template instantiation. Runtime tests should cover inline-to-external growth, reserve failure behavior, and destruction unmapping.
