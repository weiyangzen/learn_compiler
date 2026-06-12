# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_libbacktrace.h

## Purpose
Declares a `SymbolizerTool` implementation backed by libbacktrace.

## Important APIs/Data Structures
- `LibbacktraceSymbolizer::get` creates a tool with a low-level allocator.
- Overrides `SymbolizePC`, `SymbolizeData`, and `Demangle`.
- `state_` stores the libbacktrace state and is intentionally leaked.

## Control Flow
The public symbolizer fallback chain can include this tool; calls delegate to libbacktrace when support macros and library capabilities allow it.

## Dependencies
Depends on `sanitizer_symbolizer_internal.h`, low-level allocator support, platform macros, and optional libbacktrace availability.

## Integration Points
Used as an in-process symbolization option before or instead of external symbolizer tools on supported POSIX builds.

## Risks
Availability depends on `SANITIZER_LIBBACKTRACE`, `BACKTRACE_SUPPORTED`, and `!BACKTRACE_USES_MALLOC`. The state is leaked by design to avoid unsafe teardown.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Builds with and without libbacktrace should both pass; supported builds should symbolize PCs/data without launching llvm-symbolizer.
