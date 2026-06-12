# Research: sources/gcc/libstdc++-v3/src/c++20/cow-string-inst.cc

## Purpose
Builds the C++20 string explicit-instantiation unit for the legacy reference-counted copy-on-write string ABI.

## Important APIs/Data Structures
- Defines `_GLIBCXX_USE_CXX11_ABI 0`
- Includes `"string-inst.cc"`
- Enforces `#if ! _GLIBCXX_USE_DUAL_ABI # error`

## Control Flow
No runtime control flow exists. The file simply reuses the implementation from `string-inst.cc` under the old ABI setting, then fails the build if dual-ABI support is not enabled.

## Dependencies
- Depends entirely on `string-inst.cc`.
- Requires `_GLIBCXX_USE_DUAL_ABI` to be true in the active configuration.

## Integration Points
This file allows libstdc++ to emit both ABI variants of the C++20 string instantiations when dual-ABI builds are configured. The Makefiles treat it as an extra instantiation source only under `ENABLE_DUAL_ABI`.

## Risks
- Any symbol set mismatch between this wrapper and `string-inst.cc` will surface as ABI skew between old and new string modes.
- Compiling it in the wrong configuration intentionally hard-fails the build.

## Test/Build Signals
- `Makefile.am` and `Makefile.in` include it only under dual-ABI conditionals.
- The explicit `#error` is the strongest build-time validation in this file.
