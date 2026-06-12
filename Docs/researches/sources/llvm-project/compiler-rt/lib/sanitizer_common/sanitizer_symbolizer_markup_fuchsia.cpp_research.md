# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_markup_fuchsia.cpp

## Purpose
Provides Fuchsia-specific symbolizer behavior when sanitizer symbolizer markup is enabled. It avoids online symbolization and relies on Fuchsia log post-processing and process metadata to resolve addresses later.

## Important APIs and Data Structures
Overrides include `Symbolizer::Demangle`, `GetModuleNameAndOffsetForPC`, `SymbolizeFrame`, `SymbolizePC`, `SymbolizeData`, `Symbolizer::PlatformInit`, and `LateInitialize`. It also overrides `StackTracePrinter::NewStackTracePrinter` to return `MarkupStackTracePrinter` and provides an empty `MarkupStackTracePrinter::RenderContext`.

## Control Flow
Demangling wraps the input in symbol markup using a static buffer. PC symbolization always allocates a `SymbolizedStack`, stores a `{{{pc:%p}}}` function marker, and returns it. Data symbolization clears the info, stores the raw address as `start`, and reports success so data rendering proceeds. Platform initialization constructs a `Symbolizer` with no tool list, and late initialization ensures the singleton exists.

## Dependencies
The file is compiled under `SANITIZER_SYMBOLIZER_MARKUP`. It depends on `sanitizer_platform.h`, common sanitizer utilities, stack trace printer interfaces, symbolizer interfaces, markup declarations, and markup constants.

## Integration Points
This file replaces generic online symbolizer behavior for Fuchsia markup builds. Sanitizer report code still calls normal `Symbolizer` and `StackTracePrinter` APIs, but receives markup placeholders and lets external Fuchsia infrastructure resolve them.

## Risks
Suppression matching and module-name lookup intentionally return no information, so suppressions relying on resolved module/function names may not work. The static demangle buffer has overwrite semantics. Because `RenderContext` is empty, correctness depends on Fuchsia logs carrying enough memory layout information outside sanitizer output.

## Test and Build Signals
Build signal is a Fuchsia sanitizer runtime with `SANITIZER_SYMBOLIZER_MARKUP`. Runtime tests should confirm stack frames print as markup, reports can be post-processed by Fuchsia tooling, and missing online symbolization does not break UBSan/ASan paths that expect a non-null function string.
