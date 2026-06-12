# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerBuiltins.h

## Purpose
This header provides libFuzzer's non-MSVC wrappers around compiler builtins used by the fuzzing engine. It hides platform conditionals behind small helpers for byte swapping, leading-zero counts, popcount, and caller-PC capture.

## Important APIs and Data Structures
The public surface in namespace `fuzzer` is `Bswap(uint8_t/uint16_t/uint32_t/uint64_t)`, `Clzll(unsigned long long)`, and `Popcountll(unsigned long long)`. It also defines `GET_CALLER_PC()` as `__builtin_return_address(0)` for supported non-MSVC compilers.

## Control Flow
There is no runtime control flow beyond inline calls to compiler builtins. The whole implementation is guarded by `#if !LIBFUZZER_MSVC`, leaving MSVC to `FuzzerBuiltinsMsvc.h`.

## Dependencies
It depends on `FuzzerPlatform.h` for `LIBFUZZER_MSVC` and on `<cstdint>` for fixed-width integer types. It assumes the compiler supports GCC/Clang builtins such as `__builtin_bswap32`, `__builtin_clzll`, and `__builtin_popcountll`.

## Integration Points
Mutation, tracing, hashing, and platform utility code can include this header to use portable names without directly spelling compiler-specific intrinsics. The MSVC twin provides the same conceptual API so call sites can stay shared.

## Risks
`__builtin_clzll(0)` is undefined, so callers must not pass zero unless they intentionally accept compiler-specific behavior. `GET_CALLER_PC()` depends on frame/optimization behavior and should only be used where approximate caller identity is acceptable.

## Test and Build Signals
Signals are successful compilation on non-MSVC toolchains, correct byte-order transformations in unit tests that exercise builtins indirectly, and no duplicate definitions when platform selection chooses this file instead of the MSVC variant.
