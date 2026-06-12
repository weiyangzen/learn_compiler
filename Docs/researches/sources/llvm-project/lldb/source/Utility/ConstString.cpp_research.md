# Research: sources/llvm-project/lldb/source/Utility/ConstString.cpp

## Purpose
`ConstString.cpp` implements LLDB's uniqued immutable string pool. `ConstString` lets LLDB compare common identifiers cheaply by pointer while still supporting lexical comparison, dumping, memory statistics, and optional mangled/demangled counterpart links.

## Important APIs/data structures
The internal `Pool` owns 256 `StringMap` pools, each protected by a `PoolMutex` and backed by an LLVM bump-pointer allocator. Important APIs are `ConstString` constructors, `SetCString`, `SetString`, `SetCStringWithLength`, `SetTrimmedCStringWithLength`, `GetLength`, `Equals`, `Compare`, `Dump`, `DumpDebug`, `SetStringWithMangledCounterpart`, `GetMangledCounterpart`, and `GetMemoryStats`.

## Control flow
`StringPool()` lazily allocates and intentionally leaks the global pool to avoid shutdown-order issues. Interning hashes a string to one of 256 pools, checks under a shared lock, then inserts under an exclusive lock if missing. Equality first checks pointer identity; case-insensitive paths fall back to `StringRef` comparisons. Mangled counterpart setup updates both the demangled and mangled entries.

## Dependencies
The file depends on `ConstString.h`, `Stream.h`, LLVM `StringMap`, `BumpPtrAllocator`, `DJB`, formatting support, threading primitives, and platform locking (`os_unfair_lock` on Apple, `std::shared_mutex` elsewhere).

## Integration points
`ConstString` is used broadly for file paths, symbols, names, settings keys, and other repeated text where identity comparisons matter. `FileSpec` and many debugger data structures rely on it for efficient storage and comparison.

## Risks
The global pool intentionally never frees memory, so pathological unique-string growth increases process memory. Pointer identity is only valid for strings interned through this pool. The counterpart mechanism assumes both strings are already stable pool entries.

## Test/build signals
`ConstString.cpp` is built into `lldbUtility`. Good tests cover interning identity, case-sensitive and case-insensitive comparisons, embedded-length construction, trimming, mangled counterpart lookup, and concurrent insertion.
