# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_posix_test.cpp

## Purpose
This POSIX-only test validates sanitizer helpers for pthread destructor iteration counts and safe memory probing/copying.

## Important APIs/Data Structures
It uses `GetPthreadDestructorIterations`, `IsAccessibleMemoryRange`, `TryMemCpy`, `MemCpyAccessible`, `InternalMmapVector`, and POSIX `mprotect`. A pthread key destructor re-registers itself to test iteration limits.

## Control Flow
One test creates a pthread key and spawns threads with destructor iteration counts at and above the sanitizer-reported limit. Memory tests allocate page-backed buffers, mark pages `PROT_NONE`, verify accessibility queries, try safe copies, and compare `MemCpyAccessible` output with inaccessible pages zeroed.

## Dependencies
The file is guarded by `SANITIZER_POSIX` and depends on pthreads, `sys/mman.h`, sanitizer common helpers, and GoogleTest.

## Integration Points
Safe memory probing and partial copying support stack scanning, reporting, and runtime diagnostics when arbitrary application addresses may be inaccessible.

## Risks
The tests depend on page protection behavior and platform pthread destructor semantics; Solaris is explicitly different. Large allocations can be affected by resource limits.

## Test/Build Signals
Passing on POSIX targets signals destructor iteration detection and guarded memory-copy helpers work across accessible and protected ranges.
