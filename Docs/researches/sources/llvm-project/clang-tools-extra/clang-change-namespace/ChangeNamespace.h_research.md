# Research: sources/llvm-project/clang-tools-extra/clang-change-namespace/ChangeNamespace.h

## Purpose

`ChangeNamespace.h` declares the public callback class for the namespace-changing refactoring. It documents the tool behavior and exposes the matcher registration, match callback, and end-of-translation-unit movement hook.

## Important APIs/data structures

- `ChangeNamespaceTool` derives from `ast_matchers::MatchFinder::MatchCallback`.
- The constructor accepts old/new namespace names, a file regex, allowed symbol regex patterns, an output replacement map, and a fallback formatting style.
- Public methods are `registerMatchers()`, `run()`, and `onEndOfTranslationUnit()`.
- Private structs `MoveNamespace` and `InsertForwardDeclaration` capture delayed text movement and forward-declaration reinsertion.
- Important state includes `OldNamespace`, `NewNamespace`, `DiffOldNamespace`, `DiffNewNamespace`, `FilePatternRE`, `MoveNamespaces`, `InsertFwdDecls`, using/alias declaration sets, constructor-initializer type locs, processed function refs, and allowed-symbol regexes.

## Control flow

Clients construct `ChangeNamespaceTool`, ask it to register matchers with a `MatchFinder`, run a frontend action over source files, and finally rely on `onEndOfTranslationUnit()` to perform text movement after all symbol-fix replacements have been collected. The class separates per-match edits from final namespace relocation to avoid stale offsets.

## Dependencies

The header depends on Clang AST matcher callbacks, `clang::format`, tooling replacements, LLVM regex, Clang AST declarations and type locations through included matcher headers, and standard strings/maps/vectors.

## Integration points

The standalone driver in `tool/ClangChangeNamespace.cpp` creates this class and passes `RefactoringTool::getReplacements()` into it. The implementation in `ChangeNamespace.cpp` fills that map, which the driver formats, prints, dumps as YAML, or writes in place.

## Risks

The class owns no replacement map; it mutates a caller-provided map by reference, so lifetime and clearing behavior matter. The delayed movement data stores file offsets and source-manager pointers, making correctness dependent on applying earlier replacements only through shifted positions. The file regex gates both matching and final replacement retention.

## Test/build signals

Build signals include this header compiling for both library and tool targets. Test signals should verify constructor normalization of namespace strings, correct matcher registration effects, delayed movement after reference fixes, and stable behavior when no namespace or file matches are found.
