# Research: sources/llvm-project/clang/lib/Tooling/Transformer/Stencil.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/lib/Tooling/Transformer/Stencil.cpp`
- Purpose: implements `Stencil` evaluation, turning match results into replacement text by concatenating literals, selected source, or computed expression forms.
- Important symbols: node lookup/printing (`getNode`, `printNode`), stencil classes `RawTextStencil`, `DebugPrintNodeStencil`, `UnaryOperationStencil`, `SelectorStencil`, `AccessStencil`, `IfBoundStencil`, `SelectBoundStencil`, `SequenceStencil`, `RunStencil`; public constructors like `expression`, `deref`, `maybeDeref`, `addressOf`, `access`, `selectBound`, `run`, `catVector`.
- Dependencies/integration: depends on `RangeSelector`, `SourceCode`, `SourceCodeBuilders`, AST matchers, and feeds `RewriteRule` replacements/notes.
- Risks/study notes: `SelectorStencil` validates and normalizes ranges before text extraction, so macro-invalid ranges surface here; `UnaryOperationStencil` distinguishes hard failure from “leave text unchanged” paths, which matters for pointer-like expressions and implicit `this`.
