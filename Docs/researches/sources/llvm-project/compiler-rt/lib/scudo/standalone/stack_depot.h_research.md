# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/stack_depot.h

## Purpose
`stack_depot.h` implements a compact stack trace depot for optional allocation/deallocation stack recording. It stores stack frames in a ring buffer and indexes traces by hash.

## Important APIs and Data Structures
`MurMur2HashBuilder` provides a 32-bit Murmur2-style incremental hash over frame words. `StackDepot` stores configuration fields, a mutex-protected ring end, and variable-length storage immediately after the object: `RingSize` atomic `u64` entries followed by a hash table of atomic `u32` ring positions. Public APIs include `init`, `isValid`, `insert`, `find`, `at`, `disable`, and `enable`.

## Control Flow
`insert` hashes the trace, checks whether the table points to an existing matching marker, and if not locks `RingEndMu`, writes a marker containing size and hash, writes frames into the ring with wraparound, updates the table, and advances `RingEnd`. `find` reads the table and marker atomically, validates hash and size, recomputes the hash from stored frames, and returns ring position and size only if the trace is still coherent.

## Dependencies
The file depends on atomic helpers, common math/power-of-two checks, and hybrid mutexes.

## Integration Points
Allocator code that records stack traces can place a `StackDepot` in a preallocated buffer, call `insert` to get hash IDs, and later use `find` plus `at` to recover frames. `disable` and `enable` support fork-safety by blocking inserts while allowing lookups.

## Risks
Insertion is intentionally racy with respect to table and ring reads; correctness relies on rechecking hashes. Hash collisions can still return no trace or the wrong matching hash class. The caller must allocate enough trailing storage and call `isValid` to guard corrupted or incompatible depot layouts.

## Test and Build Signals
Stack-depot behavior is normally exercised through allocator stack-recording tests when enabled. Compile-time alignment assertion ensures the trailing atomic ring is correctly aligned.
