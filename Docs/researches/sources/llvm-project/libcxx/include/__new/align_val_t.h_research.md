# Research: sources/llvm-project/libcxx/include/__new/align_val_t.h

## Purpose

Defines `std::align_val_t`, the tag type used by aligned allocation and deallocation overloads.

## Important APIs/data structures

Provides `enum class align_val_t : size_t` in normal C++17-and-later modes and a fallback enum form for older compatibility paths. The header avoids redefining the type on MSVC configurations where vcruntime supplies it.

## Control flow

There is no runtime control flow. Preprocessor gates decide whether libc++ declares the type or defers to platform runtime headers.

## Dependencies

Depends on `size_t`, libc++ configuration, and platform detection for vcruntime-provided definitions.

## Integration points

Consumed by global aligned `operator new/delete`, internal allocation helpers, and any C++17 code that selects over-aligned allocation overloads.

## Risks

Type definition must exactly match the ABI expected by compiler-generated aligned allocation calls. Double definition with platform runtimes or wrong availability in language modes would break builds or overload resolution.

## Test/build signals

Build signals include aligned allocation tests under C++17 and platform compatibility tests on MSVC/vcruntime targets.
