# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace_printer.h

## Purpose
Declares the stacktrace rendering interface and the default format-string-based implementation.

## Important APIs/Data Structures
- `StackTracePrinter` is the base interface with `GetOrInit`, `RenderFrame`, `RenderNeedsSymbolization`, `RenderSourceLocation`, `RenderModuleLocation`, and `RenderData`.
- `FormattedStackTracePrinter` supports format placeholders for frame number, PC, module, offset, function, source, line, column, and module-location variants.

## Control Flow
Clients ask `GetOrInit` for the singleton printer, test whether a format requires symbolization, and render frame/data records into `InternalScopedString` buffers.

## Dependencies
Depends on sanitizer common string utilities, internal definitions, and symbolizer data structures.

## Integration Points
Used by `sanitizer_stacktrace_libcdep.cpp` and public symbolization APIs to produce human-readable diagnostics.

## Risks
The base class cannot use pure virtual functions, so accidental calls to unimplemented base methods fail at runtime. Format placeholder support must stay synchronized with `RenderNeedsSymbolization`.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Format tests should cover every placeholder, DEFAULT expansion, data rendering, and formats that avoid symbolization.
