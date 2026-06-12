# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_type_traits.h

## Purpose
`sanitizer_type_traits.h` implements a small subset of C++ type traits and forwarding helpers without relying on system C++ headers.

## Important APIs/Data Structures
It defines `true_type`, `false_type`, `is_same`, `conditional`, `remove_reference`, `move()`, `forward()`, `integral_constant`, `is_trivially_destructible`, and `is_trivially_copyable`. The trivially-* traits use compiler builtins when available and conservative false fallbacks otherwise.

## Control Flow
All behavior is compile-time template selection except the inline casts in `move()` and `forward()`. Builtin feature checks choose the most precise trait implementation supported by the compiler.

## Dependencies
The header depends on `sanitizer_internal_defs.h` for annotations and on compiler builtins such as `__is_trivially_destructible`, `__has_trivial_destructor`, and `__is_trivially_copyable` when available.

## Integration Points
This header is used throughout sanitizer_common containers and utilities where depending on the host standard library would be unsafe or too heavy for runtime code.

## Risks
Fallbacks for triviality traits report false, which is safe but can disable optimizations. The helpers are only a subset of `<type_traits>`, so callers must not assume full standard-library semantics. Incorrect forwarding use can still create the same lifetime issues as `std::forward`.

## Test/Build Signals
Build signals include sanitizer runtimes compiling in freestanding-like configurations. Unit coverage is expected through sanitizer type-trait and container tests that depend on these traits.
