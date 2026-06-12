# Research: sources/llvm-project/libcxx/include/__cxx03/uchar.h

## Purpose
This is the C++03 compatibility wrapper for `<uchar.h>`. In this subset it primarily documents the expected C++11-and-newer UTF conversion interface and establishes libc++ header guards/configuration.

## Important APIs/Data Structures
The synopsis names `mbstate_t`, `size_t`, UTF macros, and conversion functions such as `mbrtoc8`, `c8rtomb`, `mbrtoc16`, `c16rtomb`, `mbrtoc32`, and `c32rtomb`. No active declarations are emitted by this file beyond including configuration.

## Control Flow
The header uses a simple include guard, includes `<__cxx03/__config>`, and marks itself as a system header when configured. There is no `include_next` or inline implementation in this file.

## Dependencies
The only direct dependency is libc++ C++03 configuration. The described APIs depend conceptually on platform Unicode conversion support, but that is not wired here.

## Integration Points
It participates in libc++'s compatibility include tree as the placeholder for `<uchar.h>` semantics in older language modes.

## Risks
Because this file does not forward to a system `<uchar.h>`, consumers expecting declarations from this wrapper alone may not receive them in this configuration.

## Test/Build Signals
Build signals are mostly include-level: the header should compile alone, preserve the guard, and avoid declaring C++20 `char8_t` APIs in unsupported language modes.
