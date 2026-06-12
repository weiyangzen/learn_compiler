# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_markup.h

## Purpose
Declares the sanitizer offline markup symbolizer interfaces. It defines the stack trace printer and symbolizer tool used when reports should contain machine-readable markup instead of already-symbolized text.

## Important APIs and Data Structures
`RenderedModule` is a compact identity record containing `full_name`, `base_address`, and a fixed-size build ID buffer. `MarkupStackTracePrinter` overrides `RenderFrame`, `RenderNeedsSymbolization`, and `RenderData`, and stores `InternalMmapVector<RenderedModule> renderedModules_`. `MarkupSymbolizerTool` overrides PC, data, and demangle operations as a `SymbolizerTool`.

## Control Flow
The header declares a printer that emits context before individual frame or data records. Its private `RenderContext` is responsible for module/mmap context on generic platforms. `MarkupSymbolizerTool` participates in the normal symbolizer chain but produces markup placeholders rather than resolving source locations.

## Dependencies
It includes `sanitizer_common.h`, `sanitizer_stacktrace_printer.h`, `sanitizer_symbolizer.h`, and `sanitizer_symbolizer_internal.h`. Those provide `InternalScopedString`, `DataInfo`, `AddressInfo`, `StackTracePrinter`, `SymbolizerTool`, and `kModuleUUIDSize`.

## Integration Points
The implementation lives in `sanitizer_symbolizer_markup.cpp`, with Fuchsia-specific platform overrides in `sanitizer_symbolizer_markup_fuchsia.cpp`. POSIX and Fuchsia initialization paths instantiate the declared classes through standard sanitizer symbolizer and printer factories.

## Risks
The comment typo in the file is harmless, but the API is sensitive to external markup consumers. `RenderedModule::full_name` is stored as a raw `char *` allocated elsewhere and not freed, following sanitizer low-level allocation patterns. Any new renderer must preserve the promise that `RenderNeedsSymbolization` is false for markup output.

## Test and Build Signals
Build failures would come from mismatches with stack printer or symbolizer virtual interfaces. Runtime signals are structured `{{{bt:...}}}`, `{{{data:...}}}`, module, and mmap records in reports. Tests should verify that normal stack trace formatting flags do not request online symbolization through this printer.
