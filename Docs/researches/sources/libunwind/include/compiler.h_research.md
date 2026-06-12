# Research: sources/libunwind/include/compiler.h

## Purpose
This header centralizes compiler-attribute abstractions used by libunwind internals. It hides GCC/clang-style attribute syntax behind portable macros so the rest of the codebase can express visibility, aliasing, inlining, and warning-suppression policies consistently.

## Important APIs/Data Structures
- Attribute macros: `CONST_ATTR`, `UNUSED`, `NOINLINE`, `NORETURN`, `ALIAS`, `ALWAYS_INLINE`, `HIDDEN`, `WEAK`.
- Utility macro: `ARRAY_SIZE(a)`.

## Control Flow
- There is no runtime control flow; the header is purely preprocessor-level policy.
- Compilation paths differ depending on whether GCC-style attributes are available.

## Dependencies
- Depends on compiler support for GNU-style `__attribute__` semantics where used.
- Included by internal headers such as `libunwind_i.h`.

## Integration Points
- Shapes symbol visibility and code-generation choices across the internal implementation.
- `HIDDEN` and `ALIAS` are especially relevant for symbol export control and architecture-dispatched entry points.

## Risks
- Portability is sensitive to compiler behavior; unsupported attributes can become warnings or build failures on new toolchains.
- Incorrect alias or visibility annotations can create ABI or linker issues that are hard to debug.

## Test/Build Signals
- Signals are compile-time: warning level, successful symbol resolution, and expected visibility in built objects.
- No direct runtime tests originate from this header.
