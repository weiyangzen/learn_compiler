# Research: sources/llvm-project/libc/test/src/string/memmove_test.cpp

## Purpose
`sources/llvm-project/libc/test/src/string/memmove_test.cpp` tests LLVM libc's overlap-safe memory move semantics.

## Important APIs/Data Structures
The important API is `LIBC_NAMESPACE::memmove(void *, const void *, size_t)`. The file uses `MemoryMatcher`, `cpp::array`, `cpp::span`, and a local `Adaptor` for the shared `CheckMemmove` helper.

## Control Flow
Explicit tests check zero-byte moves, identical source and destination, destination before source, destination after source, and one-byte overlap directions with boundary sentinels. `SizeSweep` randomizes a large buffer and checks many sizes and overlap offsets, skipping some large offsets to avoid quadratic runtime. Optional null-pointer death behavior is gated by null-check macros.

## Dependencies
Dependencies are signal macros, config macros, `src/string/memmove.h`, `memory_check_utils.h`, `CPP/span`, `MemoryMatcher`, and `Test.h`. CMake links `libc.src.string.memmove`.

## Integration Points
It integrates public `memmove` with both hand-written overlap examples and the generic memory movement checksum helper.

## Risks
Risks include checksum-based validation in the sweep, which is efficient but less direct than preserving a full pre-copy snapshot. Protected-page over-access checks are not present in this file.

## Test/Build Signals
Build signal: target compiles with memory matcher and helper utilities. Test signal: return pointer, exact buffers for representative overlaps, randomized overlap sweeps, and optional null death checks pass.
