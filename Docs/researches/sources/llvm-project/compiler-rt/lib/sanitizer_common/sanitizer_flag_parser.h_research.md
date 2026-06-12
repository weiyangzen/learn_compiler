# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flag_parser.h

## Purpose
`sanitizer_flag_parser.h` defines the typed handler framework for sanitizer runtime flags. It lets option registration bind a textual flag name to a concrete variable and parser without pulling in higher-level libraries.

## Important APIs/Data Structures
`FlagHandlerBase` supplies virtual `Parse` and `Format`. `FlagHandler<T>` specializes parsing and formatting for `bool`, `HandleSignalMode`, `const char *`, `int`, `uptr`, and `s64`. `FlagParser` stores registered handlers and exposes parsing from strings, environment variables, and files. `RegisterFlag` constructs handlers in the low-level allocator.

## Control Flow
The header-level control flow is in template specializations. Boolean parsing accepts `0/no/false` and `1/yes/true`; signal mode also accepts `2/exclusive`; numeric handlers use decimal `internal_simple_strtoll` and require full consumption of the value.

## Dependencies
It includes `sanitizer_common.h`, `sanitizer_internal_defs.h`, and `sanitizer_libc.h`. It depends on sanitizer integer types, formatting helpers, string comparison, and `HandleSignalMode` from the common flags header path.

## Integration Points
`sanitizer_flags.cpp` uses `RegisterFlag` to register every `COMMON_FLAG`. Tool-specific runtimes can register their own handler-backed variables through the same parser. `PrintFlagDescriptions` relies on `Format` to show current values.

## Risks
Adding a new flag type requires a `FlagHandler<T>` specialization or parsing will use the unspecialized base behavior and fail. `const char *` values point to parser-allocated copies, so lifetime is long but ownership is implicit. Numeric parsing is decimal-only.

## Test/Build Signals
Compilation of `COMMON_FLAG` declarations validates that each flag type has a handler. Runtime parser tests should verify formatting, invalid values, signal-mode aliases, and truncation reporting for long string values.
