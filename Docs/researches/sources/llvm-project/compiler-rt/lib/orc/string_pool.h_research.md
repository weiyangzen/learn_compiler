# Research: sources/llvm-project/compiler-rt/lib/orc/string_pool.h

## Purpose

`string_pool.h` implements a thread-safe intern pool for runtime strings. It returns cheap comparable `PooledStringPtr` handles backed by ref-counted entries and allows explicit cleanup of unreferenced strings.

## Important APIs and Data Structures

Key types are `StringPool` and `PooledStringPtr`. Important APIs are `StringPool::intern`, `clearDeadEntries`, `empty`, the pool destructor, `PooledStringPtr` copy/move/destructor operations, boolean conversion, dereference, equality/ordering, and `std::hash<PooledStringPtr>`.

## Control Flow

`intern` locks the pool, inserts or finds the string, and returns a pointer handle that increments the entry's atomic reference count. Copying a handle increments the count; assignment/destruction decrements it. `clearDeadEntries` removes map entries whose count reached zero. In debug builds, destroying the pool clears dead entries and asserts that no live references remain.

## Dependencies

The header depends on atomics, assertions, functional hashing, mutexes, strings, unordered maps, and standard swap/tie behavior.

## Integration Points

It provides a compact naming primitive for ORC runtime code that needs stable string identity and hashability without copying every string key. It is also covered by the ORC unit-test CMake target through string-pool tests outside this file list.

## Risks

Entries are not automatically erased on last release; callers must invoke `clearDeadEntries` to reclaim dead strings. `PooledStringPtr` hashes and compares by pool entry address, not string content, so handles from different pools for equal strings are distinct. Pool destruction asserts if live handles remain in debug builds.

## Test and Build Signals

Build signals are successful use in containers with `std::hash`. Runtime/test signals include stable interning of repeated strings, correct refcount changes on copy/move/destruction, and dead entries disappearing after cleanup.
