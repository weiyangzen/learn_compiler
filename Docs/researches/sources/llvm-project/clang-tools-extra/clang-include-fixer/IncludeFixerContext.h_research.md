# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/IncludeFixerContext.h

## Purpose
Declares the serializable/context object used to describe one include-fixer run for a source file: unresolved symbols, matched candidates, headers, and replacement names.

## Important APIs/Data Structures
`IncludeFixerContext` contains nested `HeaderInfo` and `QuerySymbolInfo`. Public getters expose the first symbol identifier/range, file path, all header infos, and all query symbol infos.

## Control Flow
The sema source collects query symbols and matched `SymbolInfo`s, then constructs this context. Replacement generation uses the first header candidate and all query ranges.

## Dependencies
Depends on `find-all-symbols/SymbolInfo.h`, Clang tooling `Range`, STL strings/vectors, and LLVM YAML mapping friendship for serialization support elsewhere.

## Integration Points
Consumed by `createIncludeFixerReplacements`, tool/plugin output code, and diagnostics. It is the handoff object between symbol lookup and edit generation.

## Risks
Some getters assume non-empty `QuerySymbolInfos`; empty contexts are valid by default construction but unsafe for those accessors. Candidate ranking is not stored separately from `HeaderInfos`, so callers rely on vector order.

## Test/Build Signals
Tests should construct contexts with zero, one, and many candidates and verify accessor behavior expected by replacement code. Build requires tooling core and symbol info headers.
