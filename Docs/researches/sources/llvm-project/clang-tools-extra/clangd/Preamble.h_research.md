# Research: sources/llvm-project/clang-tools-extra/clangd/Preamble.h

## Purpose
This header declares clangd's preamble reuse model. It captures the expensive header-prefix parse of a translation unit, metadata gathered during that parse, compatibility checks, and patching support for using an older preamble with modified file contents.

## Important APIs/Data Structures
`CapturedASTCtx` keeps compiler invocation, diagnostics, targets, file/source managers, preprocessor, AST context, and stat cache alive for asynchronous preamble consumers. `PreambleData` stores version, compile command, target options, `PrecompiledPreamble`, diagnostics, includes, pragma includes, prerequisite modules, macros, pragma marks, stat cache, and include-guard state. `PreambleBuildStats` records timing/size metrics. `buildPreamble()`, `isPreambleCompatible()`, `PreamblePatch`, and `computePreambleBounds()` are the main APIs.

## Control Flow
Clients build or reuse `PreambleData`, check compatibility against new inputs, and when parsing with a stale-but-usable baseline create a `PreamblePatch`. The patch can inject new directives through a synthetic header, provide adjusted preamble includes/diagnostics/marks/macros, and force the main parse to use the baseline target options.

## Dependencies
The header depends on clangd compiler, diagnostics, filesystem, headers, macro collection, modules builder, include-cleaner records, Clang source/target/compiler/preamble/lexer/tooling APIs, and path support.

## Integration Points
`ParsedAST` consumes `PreambleData` and `PreamblePatch` during AST builds. `ModulesBuilder` contributes `RequiredModules` stored in the preamble. Indexing and include-cleaner consume captured includes, pragmas, macros, and diagnostics. `PreambleParsedCallback` allows preamble AST indexing on captured context.

## Risks
Preamble reuse correctness depends on compile-command equality, Clang `CanReuse()`, filesystem state, and module reuse validation. Patching is deliberately limited and mainly handles includes plus macro directives; unsupported directive changes can force less precise behavior. `CapturedASTCtx` exposes non-thread-safe AST structures despite making lifetime safe.

## Test/Build Signals
Tests should cover compatibility decisions, stat cache reuse, module prerequisite invalidation, include/macro patching, diagnostic translation, target-option stability, include-guard propagation, and callback lifetime. Build signals include Clang `PrecompiledPreamble`, `PreambleBounds`, and header-search API changes.
