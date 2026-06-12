# Research: sources/llvm-project/compiler-rt/lib/tsan/tests/rtl/tsan_mutex.cpp

## Purpose
This file tests TSan mutex, spin mutex, read/write mutex, static mutex, and disabled benchmark scenarios at the public annotation/interface level.

## Important APIs/data structures
It uses `UserMutex`, `ScopedThread`, `MemLoc`, the `ThreadSanitizer` fixture, sanitizer atomic helpers, `tsan_interface.h`, and `tsan_interface_ann.h`.

## Control flow
Basic tests create user mutexes, lock/unlock them through main and helper threads, and verify synchronization suppresses races. Read/write mutex tests check shared-read and exclusive-write semantics. Static mutex tests validate linker/static initialization paths. Disabled benchmark tests model singleton and stop-flag patterns.

## Dependencies
It depends on runtime test utilities, gtest, sanitizer atomics, and the TSan public mutex annotation interface.

## Integration points
The tests exercise `SyncVar` metadata, vector-clock release/acquire logic, mutex flags, and report suppression through synchronization.

## Risks
Read/write mutex behavior is sensitive to recursive and read-lock flag handling. Static initialization must match `MutexFlagLinkerInit` semantics. Disabled benchmarks may not track current performance expectations.

## Test/build signals
Passing mutex RTL tests indicates public mutex annotations create correct happens-before edges and no spurious races in common mutex patterns.
