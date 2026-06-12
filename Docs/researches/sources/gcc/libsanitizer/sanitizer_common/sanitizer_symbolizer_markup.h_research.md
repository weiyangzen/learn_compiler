# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_markup.h

## Purpose
This header defines the public sanitizer-side types for offline symbolizer markup printing and address formatting.

## Important APIs/Data Structures
- `RenderedModule`: stores `full_name`, `base_address`, and a fixed-size `uuid` copy used to identify already-rendered modules.
- `MarkupStackTracePrinter`: overrides `RenderFrame`, `RenderNeedsSymbolization`, and `RenderData`, and owns `renderedModules_`.
- `MarkupSymbolizerTool`: overrides `SymbolizePC`, `SymbolizeData`, and `Demangle` to produce markup-compatible placeholders.

## Control Flow
- The file itself is declarative, but it defines the two main extension points used during markup-mode reporting:
  - `MarkupStackTracePrinter` transforms stack/data output.
  - `MarkupSymbolizerTool` satisfies symbolizer API calls without true symbol resolution.
- `RenderContext` is private, which forces all context emission to happen through printer methods rather than external callers mutating printer state directly.

## Dependencies
- `sanitizer_stacktrace_printer.h`, `sanitizer_symbolizer.h`, and `sanitizer_symbolizer_internal.h`.
- `sanitizer_common.h` for internal vector and string support.

## Integration Points
- Included by both the generic markup implementation and the Fuchsia-specific specialization.
- Fits into the same virtual interfaces used by non-markup printers and symbolizers, letting the rest of the runtime select markup mode with minimal branching.

## Risks
- `RenderedModule` stores raw `char *` ownership without an explicit destructor, so lifecycle depends on the low-level allocator strategy used by the runtime.
- The printer does not expose any path-stripping or format-customization semantics beyond the overridden virtuals, which is intentional but restrictive.

## Test/Build Signals
- The file is small and interface-oriented, so most correctness signals come from successful compilation against the symbolizer and stack printer abstractions.
- The explicit comments call out known behavior mismatches, such as ignoring `stack_trace_format`, which helps downstream maintainers understand expected output differences.
