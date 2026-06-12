# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_win_defs.h

## Purpose
Provides Windows-specific macro infrastructure for calling conventions, symbol decoration, export naming, and a weak-symbol emulation strategy used by sanitizer runtimes.

## Important APIs/Data Structures
- Calling convention and decoration macros: `WINAPI`, `WIN_SYM_PREFIX`, `WIN_EXPORT_PREFIX`, `STRINGIFY`.
- Weak/export emulation macros: `WIN_WEAK_ALIAS`, `WIN_FORCE_LINK`, `WIN_EXPORT`, `WEAK_DEFAULT_NAME`, `WEAK_EXPORT_NAME`, `WIN_WEAK_EXPORT_DEF`, `WIN_WEAK_IMPORT_DEF`.

## Control Flow
This header controls compile-time and link-time behavior. On non-Go Windows builds it expands to linker pragmas that alias unresolved names to default implementations and optionally export `__dll` suffixed symbols for dynamic runtime use. On Go builds it collapses to direct declarations because the weak-emulation scheme is not desired there.

## Dependencies
Depends on `SANITIZER_WINDOWS`, compiler-specific pragmas, and the surrounding build/link model for MSVC, lld-link, and MinGW differences.

## Integration Points
Used by sanitizer components that need weak callbacks or overridable hooks on Windows, especially where ELF-style weak symbols are unavailable. It also underpins the thunk/interception mechanism in the Windows runtime glue.

## Risks
The mechanism is toolchain-sensitive and behaves differently for static vs dynamic linking and for MinGW vs MSVC-style linkers. Incorrect use can lead to unresolved symbols, silently wrong defaults, or exported-name mismatches that only appear at link/load time.

## Test/Build Signals
Primary signals are successful static and dynamic Windows builds and the ability to override or import weak functions in runtime tests. The extensive explanatory comments indicate that link behavior, not runtime logic alone, is the main failure surface.
