# Research: sources/llvm-project/libc/test/src/stdlib/malloc_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/stdlib/malloc_test.cpp` smoke-tests LLVM libc's in-tree `malloc` and `free` implementation under configurations that actually provide it.

## Important APIs/Data Structures
Important APIs are `LIBC_NAMESPACE::malloc(size_t)` and `LIBC_NAMESPACE::free(void *)`. The tests inspect returned pointers and perform a simple byte write through allocated storage.

## Control Flow
`Allocate` requests ten bytes, checks the pointer is non-null, writes through the first byte, and frees it. `Nullptr` verifies `free(nullptr)` is accepted. `LargeAllocation` requests an intentionally huge allocation and expects a null result.

## Dependencies
Dependencies are `src/stdlib/malloc.h`, `src/stdlib/free.h`, and `Test.h`. CMake only adds this hermetic target for baremetal or GPU targets, excluding NVPTX, and links libc `malloc` and `free`.

## Integration Points
It integrates allocator smoke coverage into `libc-stdlib-tests` only where LLVM libc owns the allocator implementation.

## Risks
Risks include very shallow allocator coverage: alignment, reuse, fragmentation, errno, and multiple allocations are not tested. The large-allocation result may depend on target address-space constraints, which is why the CMake gate matters.

## Test/Build Signals
Build signal: the gated hermetic target is generated only on supported targets. Test signal: small allocation is usable, null free is harmless, and oversized allocation fails cleanly.
