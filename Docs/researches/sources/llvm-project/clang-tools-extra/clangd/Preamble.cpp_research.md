# Research: sources/llvm-project/clang-tools-extra/clangd/Preamble.cpp

## Purpose
This file implements clangd preamble construction, compatibility checking, and stale-preamble patching. It is a core latency optimization: expensive header parsing is serialized once, reused by main-file AST builds, and augmented with captured includes, macros, diagnostics, pragma metadata, modules, and filesystem status cache.

## Important APIs/Data Structures
Important internals include `CppFilePreambleCallbacks`, `TextualPPDirective`, `DirectiveCollector`, `ScannedPreamble`, `TimerFS`/`TimerFile`, `DiagPatcher`, `scanPreamble()`, `patchDiags()`, and `PreamblePatch`. Exported functions are `buildPreamble()`, `isPreambleCompatible()`, `PreamblePatch` factory/apply/accessor methods, and `computePreambleBounds()`.

## Control Flow
`buildPreamble()` computes preamble bounds, configures diagnostics and AST listeners, forces function bodies to be skipped, disables comment-list PCH writing, wraps the VFS with stat-cache and optional timing layers, calls `PrecompiledPreamble::Build()`, restores invocation state, fills stats, and on success stores diagnostics/includes/pragmas/modules/macros/marks/stat-cache/target-options in `PreambleData`. If a callback is supplied, it hands out a captured AST context with a consuming stat-cache filesystem. `isPreambleCompatible()` recomputes bounds and checks compile-command equality, Clang preamble reuse, and required-module reuse. `PreamblePatch::create()` scans baseline and modified preambles, injects new includes and changed macro directives through a synthetic header, translates diagnostics to matching lines, and records patched marks/macros.

## Dependencies
The implementation depends on Clang precompiled preamble APIs, compiler invocation/setup, preprocessor callbacks, lexer/source-manager utilities, diagnostics, target info, include structures, include-cleaner pragma recording, clangd modules manager, filesystem status cache, tracing/logging, and LLVM VFS/path/error utilities.

## Integration Points
`ParsedAST.cpp` applies `PreamblePatch` and consumes its includes, diagnostics, macros, and marks. `ModulesBuilder` is invoked during preamble construction when `Inputs.ModulesManager` is present, and its result is reused by later AST builds. Feature modules receive diagnostics and before-execute callbacks during preamble construction. Indexing can use `PreambleParsedCallback` with `CapturedASTCtx`.

## Risks
Scanning preamble directives intentionally avoids real filesystem I/O and may miss resolved include data. Patch generation handles new includes and macro definitions but not all conditional/undef semantics, so some stale-preamble edits require rebuilds or can be approximate. Diagnostic patching is line-content based and drops diagnostics/fixes that cannot be translated. Captured AST context is lifetime-safe but not thread-safe. Required-module reuse adds another invalidation axis beyond normal preamble compatibility.

## Test/Build Signals
Tests should cover preamble build success/failure diagnostics, bounds with skip-preamble mode, stat-cache timing, include and macro capture, pragma marks, module prerequisite storage, compatibility with changed compile commands/files/modules, patching newly added includes, macro directive replacement, diagnostic translation/drop behavior, target-option copying, and include-guard propagation. Build signals include Clang preamble callback API changes, preprocessor callback changes, and module-manager contract changes.
