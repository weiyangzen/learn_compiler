# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/vector_test.cpp

## Purpose
This file validates Scudo's small vector container for basic growth, indexing, resize reduction, and graceful behavior when backing allocation fails.

## Important APIs/Data Structures
The tested type is `scudo::Vector<T, StaticCapacity>`, using `size`, `capacity`, `push_back`, `operator[]`, `resize`, `reserve`, and `back`.

## Control Flow
`Basic` pushes two integers and verifies order. `Stride` pushes 1000 `uptr` values to exercise growth beyond inline/static capacity and rechecks all indexes. `ResizeReduction` shrinks from size two to one. On Linux, `ReallocateFails` records capacity, sets `RLIMIT_AS` to zero, verifies mmap failure is enforced, fills the vector to capacity, attempts `reserve` beyond capacity and `push_back`, and verifies capacity, size, and last element are unchanged.

## Dependencies
The file includes `vector.h` and the unit test shim, plus Linux `<sys/resource.h>` for failure injection. The Linux test uses `MemMapT`, page-size helpers, and `MAP_ALLOWNOMEM`.

## Integration Points
Scudo internal helpers use lightweight dynamic arrays where allocator-controlled failure behavior matters. This test ensures failed growth does not corrupt container state, which is important in low-memory allocator diagnostics.

## Risks
The rlimit failure test may skip on systems where address-space limits do not prevent mmap, such as some qemu environments. The test does not cover erase, move semantics, or non-trivial element destructors.

## Test/Build Signals
Passing tests confirm vector growth, indexing, shrink, and no-change-on-failed-reallocation behavior. Skips in the failure test indicate the environment cannot reliably simulate mmap failure.
