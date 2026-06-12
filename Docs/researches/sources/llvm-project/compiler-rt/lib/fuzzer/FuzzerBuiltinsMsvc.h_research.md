# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerBuiltinsMsvc.h

## Purpose
This header provides MSVC-compatible implementations of the builtin helpers exposed by `FuzzerBuiltins.h`. It replaces GCC/Clang builtins with Windows intrinsics and CRT helpers so libFuzzer can build under MSVC.

## Important APIs and Data Structures
The API mirrors the non-MSVC header: `GET_CALLER_PC()`, `Bswap` overloads, `Clzll(uint64_t)`, and `Popcountll(unsigned long long)`. It uses `_ReturnAddress`, `_byteswap_ushort`, `_byteswap_ulong`, `_byteswap_uint64`, `_BitScanReverse`, `_BitScanReverse64`, `__popcnt`, and `__popcnt64`.

## Control Flow
The implementation is enabled only under `LIBFUZZER_MSVC`. `Clzll` branches by target architecture: 32-bit-style targets scan high and then low 32-bit halves, while ARM/x64 use `_BitScanReverse64`; a zero input returns 64. `Popcountll` similarly chooses either two 32-bit popcounts or one 64-bit popcount.

## Dependencies
It depends on `FuzzerPlatform.h`, `<intrin.h>`, `<cstdint>`, and `<cstdlib>`. Correct behavior depends on MSVC intrinsic availability and architecture macros such as `_M_ARM` and `_M_X64`.

## Integration Points
This header is the Windows/MSVC counterpart to libFuzzer code expecting builtin helpers. It lets shared mutation and tracing code compile without embedding MSVC-specific conditionals at every call site.

## Risks
Architecture guards must match MSVC intrinsic support exactly. The manual `Clzll` implementation differs from GCC undefined behavior by returning 64 for zero, so shared callers should not rely on zero behavior being identical across compilers.

## Test and Build Signals
Signals include successful MSVC compilation, correct linker recognition of `_ReturnAddress`, and unit or runtime tests that exercise byte-swap/popcount/leading-zero behavior on both 32-bit and 64-bit Windows targets.
