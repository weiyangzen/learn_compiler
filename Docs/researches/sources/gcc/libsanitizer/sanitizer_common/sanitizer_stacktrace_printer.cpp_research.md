# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace_printer.cpp

## Purpose
This file implements the default stack-trace renderer used by sanitizer reports when markup mode is not overriding it. It owns format-string interpretation, demangling/stripping policy, and source/module location rendering.

## Important APIs/Data Structures
Key entry points are `StackTracePrinter::GetOrInit`, `StripFunctionName`, `FormattedStackTracePrinter::RenderFrame`, `RenderNeedsSymbolization`, `RenderData`, `RenderSourceLocation`, and `RenderModuleLocation`. Internal helpers include `DemangleFunctionName`, `MaybeBuildIdToBuffer`, and `NewStackTracePrinter`.

## Control Flow
`GetOrInit` lazily allocates either a markup or formatted printer. `RenderFrame` scans a format string one character at a time, substituting placeholders from `AddressInfo` and deciding when to render source locations versus module+offsets; `RenderNeedsSymbolization` preflights the format to avoid unnecessary symbolizer work when only `%n` and `%p` are requested.

## Dependencies
It depends on common flags, file/path helpers, Fuchsia markup support, symbolizer types, and low-level allocation. Demangling is delegated through the symbolizer path or platform-specific logic.

## Integration Points
`sanitizer_stacktrace_libcdep.cpp` uses this renderer for report output and public symbolization APIs. The build-id and stripped-function-name logic also affects how module and interceptor frames appear in crash reports.

## Risks
Unsupported format specifiers call `Die()`, so user-configurable formatting must stay in sync with the renderer. The demangling and prefix-stripping paths intentionally rewrite some runtime function names, which improves readability but can hide exact internal symbol names.

## Test/Build Signals
Tests should cover all supported `%` specifiers, Visual Studio style formatting, build-id rendering, and the no-symbolization fast path. Runtime confidence is also visible in readable, stable crash reports.
