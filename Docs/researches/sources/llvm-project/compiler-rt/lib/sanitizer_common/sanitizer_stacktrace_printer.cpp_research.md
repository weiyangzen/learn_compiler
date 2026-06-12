# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_stacktrace_printer.cpp

## Purpose
Implements stacktrace printer initialization, function-name cleanup, formatted frame/data rendering, and source/module location formatting.

## Important APIs/Data Structures
- `StackTracePrinter::GetOrInit` lazily creates the printer under a spin mutex.
- `FormattedStackTracePrinter::RenderFrame` expands stack-frame placeholders.
- `RenderNeedsSymbolization` detects whether only `%n`, `%p`, and literals are used.
- `RenderData` formats global variable symbolization output.
- Helper `MaybeBuildIdToBuffer` appends module build IDs.

## Control Flow
Initialization chooses markup or formatted printer based on flags. Rendering walks the format string, appending literals or substituting fields from `AddressInfo`; unsupported specifiers report and die. Source rendering supports Visual Studio style or colon style. Module rendering includes architecture suffix when known.

## Dependencies
Depends on common flags, file/path helpers, Fuchsia/markup selection, symbolizer data, demangling policy, and platform macros for special NetBSD and Apple/Windows interceptor names.

## Integration Points
Stack trace printing and public sanitizer symbolization APIs use this implementation for final report text. Markup mode can replace it when enabled.

## Risks
`RenderFrame` expects `info` to be non-null for formats needing symbolization; mismatch with `RenderNeedsSymbolization` can crash. Unsupported format specifiers are fatal. Demangling/strip behavior differs by platform.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Report-format tests should verify unsupported specifier handling, build ID output, module arch output, path stripping, and VS-style locations.
