# Research: sources/llvm-project/libcxx/src/filesystem/int128_builtins.cpp

## Purpose
Supplies a compiler-rt compatible checked multiply helper for `__int128` when filesystem uses 128-bit arithmetic without compiler-rt.

## Important APIs/Data Structures
Defines exported `__muloti4` when `_LIBCPP_HAS_INT128` is true.

## Control Flow
The helper multiplies two signed 128-bit values, computes overflow status, and returns the result expected by UBSAN/compiler runtime conventions.

## Dependencies
Depends on `__config`, `climits`, and compiler support for `__int128`. Direct includes observed in the file include `__config`, `climits`. Notable gates/macros include `_LIBCPP_CLANG_DIAGNOSTIC_IGNORED`, `_LIBCPP_EXPORTED_FROM_ABI`, `_LIBCPP_HAS_INT128`.

## Integration Points
Added to the filesystem source list when compiler-rt is not used, avoiding missing symbols for UBSAN-instrumented filesystem code.

## Risks
Signed overflow detection must avoid undefined behavior; duplicate definitions can occur if compiler-rt also supplies the symbol.

## Test/Build Signals
UBSAN filesystem builds and linker checks validate it.
