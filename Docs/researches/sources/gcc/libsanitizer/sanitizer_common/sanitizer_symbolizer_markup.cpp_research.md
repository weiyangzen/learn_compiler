# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_markup.cpp

## Purpose
This file implements offline symbolization support by emitting Fuchsia-style symbolizer markup instead of resolving symbols immediately. It lets sanitizer reports encode raw PCs, data addresses, module identities, and mappings for later post-processing.

## Important APIs/Data Structures
- `MarkupStackTracePrinter`: `StackTracePrinter` subclass that emits markup frames and context blocks.
- `MarkupSymbolizerTool`: `SymbolizerTool` that pretends symbolization succeeded by formatting addresses into markup placeholders.
- `RenderedModule`: compact snapshot of module identity used to avoid re-emitting module context.
- `RenderModule` and `RenderMmaps`: helper routines that serialize module/build-id and mapping records.

## Control Flow
- `RenderFrame` ignores the usual format string semantics and appends `{{{bt:...}}}` entries after ensuring context has been emitted.
- `RenderData` emits `{{{data:...}}}` records for globals or data addresses.
- `MarkupSymbolizerTool::SymbolizePC` stores a formatted `{{{pc:%p}}}` string as the function name so existing call sites can continue to treat symbolization as successful.
- On non-Fuchsia targets, `RenderContext` lazily emits `{{{reset}}}`, then fetches the current module list from `Symbolizer::GetOrInit()->GetRefreshedListOfModules()`, skipping modules already recorded in `renderedModules_`.
- `RenderMmaps` iterates module ranges and emits one markup mapping per segment, including access flags and module-relative offsets.

## Dependencies
- `sanitizer_symbolizer_markup_constants.h` for the exact wire-format strings.
- `sanitizer_symbolizer.h` for module enumeration and symbolizer access.
- `sanitizer_common.h` for `InternalScopedString`, internal string helpers, and memory primitives.

## Integration Points
- Selected when `common_flags()->enable_symbolizer_markup` is set in the POSIX symbolizer bootstrap path.
- Cooperates with higher-level reporting code through the standard `StackTracePrinter` and `SymbolizerTool` interfaces, which means most of the reporting stack remains unchanged.
- Shares format constants with the Fuchsia-specific implementation in `sanitizer_symbolizer_markup_fuchsia.cpp`.

## Risks
- The implementation deliberately ignores `stack_trace_format`, so callers expecting traditional inline formatting will not get it in markup mode.
- Module deduplication relies on exact equality of base address, UUID bytes, and full path; stale module snapshots could duplicate context if the loaded-module list changes unexpectedly.
- `MarkupSymbolizerTool::Demangle` returns a static buffer, so callers must consume the result before the next demangle request.

## Test/Build Signals
- Built as part of the generic markup symbolizer support and specialized further by the Fuchsia port.
- The code references the public markup specification and uses named constants rather than ad hoc formatting, which is a strong compatibility signal.
- Runtime validation depends on downstream post-processors recognizing emitted `reset`, `module`, `mmap`, `pc`, `bt`, and `data` records.
