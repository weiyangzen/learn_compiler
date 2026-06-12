# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_win_defs.h

## Purpose
`sanitizer_win_defs.h` centralizes Windows calling-convention, symbol-prefix, export, force-link, and weak-alias macros for sanitizer runtimes.

## Important APIs/Data Structures
Key macros are `WINAPI`, `WIN_SYM_PREFIX`, `WIN_EXPORT_PREFIX`, `STRINGIFY`, `WIN_WEAK_ALIAS`, `WIN_FORCE_LINK`, `WIN_EXPORT`, `WEAK_DEFAULT_NAME`, `WEAK_EXPORT_NAME`, `WIN_WEAK_EXPORT_DEF`, and `WIN_WEAK_IMPORT_DEF`.

## Control Flow
The macros expand to linker pragmas such as `/alternatename`, `/include`, and `/export` to emulate weak symbols and exported defaults on MSVC-style Windows links. Go sanitizer builds bypass most weak-symbol machinery.

## Dependencies
The header is gated by `SANITIZER_WINDOWS`, depends on `sanitizer_platform.h`, and has conditional behavior for x86 name decoration, MinGW export syntax, MSVC linker pragma support, and `SANITIZER_GO`.

## Integration Points
Windows sanitizer runtime libraries use these macros to expose weak interfaces and to keep object files with default implementations linked even when static libraries would otherwise drop them.

## Risks
Weak-emulation semantics differ from ELF weak symbols, especially across DLL boundaries. Linker pragmas can be ignored or interpreted differently by non-MSVC linkers. Incorrect decoration or export prefixes cause unresolved symbols or wrong exports.

## Test/Build Signals
Build signals include successful static and DLL sanitizer runtime links on MSVC and MinGW. Runtime or link-test signals include clients overriding weak functions and DLL exports with `__dll` suffix being discoverable.
