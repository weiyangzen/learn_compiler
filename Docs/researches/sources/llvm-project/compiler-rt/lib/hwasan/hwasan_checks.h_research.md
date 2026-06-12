# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_checks.h

## Purpose
This header implements fast HWASan memory access checks used by compiler-emitted callbacks and interceptors. It compares pointer tags against shadow memory tags and triggers architecture-specific traps or direct reporting.

## Important APIs/Data Structures
The central enums are `ErrorAction` and `AccessType`. `SigTrapEncoding` encodes recoverability, load/store, and access size. Key helpers are templated `SigTrap`, `ShortTagSize`, `PossiblyShortTagMatches`, `CheckAddress`, and `CheckAddressSized`.

## Control Flow
Fixed-size checks untag the pointer, read one shadow tag, and call `PossiblyShortTagMatches`; on mismatch they trap and optionally mark execution unreachable. Sized checks scan all covered shadow bytes and then validate the tail short granule. Fuchsia paths call `HandleTagMismatch` directly with captured registers; Linux-style paths emit architecture-specific trap instructions decoded later.

## Dependencies
It depends on allocator declarations for tag type context, mapping helpers, register capture support, and sanitizer common utilities. It relies on tag constants and `AccessInfo` from `hwasan.h`.

## Integration Points
This header is used by `hwasan.cpp` load/store ABI functions, memintrinsics, and common interceptors. Its trap encodings must match `hwasan_linux.cpp` signal decoding and assembly mismatch stubs.

## Risks
Any mismatch in encoding or register convention breaks error reporting. Short-granule logic intentionally reads the last byte of a granule, so it must only do so under conditions where that memory is valid.

## Test/Build Signals
Access-check tests, recoverable HWASan tests, Fuchsia direct reporting, and Linux SIGTRAP decoding are primary signals. Build success across AArch64, x86_64, and RISC-V validates inline assembly constraints.
