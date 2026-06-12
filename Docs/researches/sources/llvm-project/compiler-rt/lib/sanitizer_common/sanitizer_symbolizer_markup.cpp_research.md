# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_markup.cpp

## Purpose
Implements offline symbolizer markup support shared by sanitizer runtimes. Instead of resolving addresses online, it emits structured markup records for PCs, data addresses, modules, and memory mappings so a post-processor can symbolize later.

## Important APIs and Data Structures
`MarkupStackTracePrinter` renders frames and data records with constants from `sanitizer_symbolizer_markup_constants.h`. `MarkupSymbolizerTool` synthesizes function strings such as `{{{pc:%p}}}`, marks data addresses as successful, and wraps demangling requests as symbol markup. `RenderedModule` entries track module name, base address, and build ID to avoid re-emitting context.

## Control Flow
Frame and data rendering call `RenderContext` first, then append `kFormatFrame` or `kFormatData`. `RenderNeedsSymbolization` always returns false, making custom stack trace format symbolization unsupported for this printer. On non-Fuchsia targets, `RenderContext` emits a reset marker the first time, refreshes the loaded module list, skips modules already recorded in `renderedModules_`, renders each new module and its mappings, then stores a compact identity copy for later comparisons.

## Dependencies
The file depends on `sanitizer_common.h`, `sanitizer_symbolizer.h`, markup constants, `LoadedModule` ranges and UUIDs, internal mmap vectors, and the global `Symbolizer` module list. Fuchsia excludes the generic context-rendering path because its logging infrastructure provides module context separately.

## Integration Points
The POSIX symbolizer initialization adds `MarkupSymbolizerTool` when `enable_symbolizer_markup` is set. `StackTracePrinter::NewStackTracePrinter` can return `MarkupStackTracePrinter` on Fuchsia. Reports and stack printers consume these APIs through the standard `StackTracePrinter` and `SymbolizerTool` interfaces.

## Risks
Markup output is a contract with external symbolization tools; format changes can break post-processing. `MarkupSymbolizerTool::Demangle` uses a static buffer, so concurrent callers must tolerate overwrite semantics like other sanitizer demanglers. Module identity compares only base address, UUID bytes up to the current module UUID size, and full name; incomplete build IDs may cause duplicate or missed context records.

## Test and Build Signals
Useful signals include sanitizer runs with `enable_symbolizer_markup=true`, post-processing with LLVM symbolizer markup tooling, and checks that module/mmap records appear once before backtrace records on non-Fuchsia targets. Build coverage requires targets where `SANITIZER_SYMBOLIZER_MARKUP` or the POSIX markup option is enabled.
