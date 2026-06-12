# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_markup_fuchsia.cpp

## Purpose
This file specializes sanitizer symbolization for Fuchsia-style markup mode. Instead of online symbolization, it wires the `Symbolizer` and `StackTracePrinter` entry points to emit markup-only placeholders and effectively disables traditional in-process symbol resolution.

## Important APIs/Data Structures
- `Symbolizer::Demangle`, `Symbolizer::SymbolizePC`, and `Symbolizer::SymbolizeData`: Fuchsia-specific overrides that produce markup values.
- `StackTracePrinter::NewStackTracePrinter`: returns `MarkupStackTracePrinter`.
- `Symbolizer::PlatformInit` and `LateInitialize`: construct and initialize the platform symbolizer instance.

## Control Flow
- `Symbolizer::Demangle` wraps names in `{{{symbol:...}}}` and returns a reusable static buffer.
- `GetModuleNameAndOffsetForPC` and `SymbolizeFrame` both return `false`, signaling that module/inline-frame resolution is intentionally unavailable in this mode.
- `SymbolizePC` allocates a `SymbolizedStack`, then stores a markup-wrapped PC string in `info.function`.
- `SymbolizeData` clears the `DataInfo` and records the raw address as `start`.
- `RenderContext` is a no-op on Fuchsia because the broader Fuchsia logging system provides enough process and mapping context externally.

## Dependencies
- Enabled by `SANITIZER_SYMBOLIZER_MARKUP`.
- Depends on the generic markup types and constants plus the core sanitizer symbolizer interfaces.

## Integration Points
- Acts as the platform implementation selected on Fuchsia-like markup configurations.
- Relies on external log post-processing rather than sanitizer-side pretty printing.
- Uses the same `MarkupStackTracePrinter` type as the generic markup implementation, but overrides its context behavior.

## Risks
- All online symbolization features that depend on real module names, offsets, or local variable frames are intentionally unavailable.
- Static-buffer demangling has the usual overwrite-on-next-call limitation.
- Correctness depends on external tooling understanding the emitted markup stream and having separate module-layout information.

## Test/Build Signals
- The stubbed `false` returns are deliberate and communicate the product direction clearly.
- The code path is only compiled when markup support is enabled, which is the main build gate.
- Successful runtime use is indicated by consistent markup output rather than human-readable symbol names.
