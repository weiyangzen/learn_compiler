# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/compressed_pair.h

## Purpose
Implements libc++'s compact two-object storage utility, exploiting empty-base optimization for allocator/deleter-like members.

## Important APIs/Data Structures
`__compressed_pair<T1, T2>` and its element storage helpers provide constructors, `first()`, `second()`, and swap/access support for the two stored values.

## Control Flow
The pair stores each member through a compressed element wrapper. Empty non-final types can be stored as base classes, while non-empty or final types are stored as data members. Constructors forward arguments to the individual elements.

## Dependencies
Depends on libc++ configuration, type traits for emptiness/finality, forwarding/move utilities, and swap support.

## Integration Points
Used by `unique_ptr`, allocator-aware containers, and other internals to store a pointer plus possibly-empty deleter or allocator without unnecessary object size growth.

## Risks
EBO rules affect ABI and object layout. Reference members, final classes, and identical element types need careful handling so addresses and constructors remain correct.

## Test/Build Signals
Build signals are stable layout in ABI tests and successful use with empty, non-empty, final, reference, and const element types. Test signals include object size expectations, accessor correctness, forwarding constructors, and swap behavior.
