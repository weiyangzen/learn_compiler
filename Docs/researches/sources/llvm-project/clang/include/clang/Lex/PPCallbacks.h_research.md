# Research: sources/llvm-project/clang/include/clang/Lex/PPCallbacks.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/PPCallbacks.h`

- **Purpose:** Defines the main observer interface for Clang preprocessor activity. `PPCallbacks` is the extension point for include handling, macro lifecycle, conditional directives, pragmas, module imports, and `#embed`/`__has_*` queries; `Preprocessor::addPPCallbacks()` chains instances through `PPChainedCallbacks`.
- **Important symbols / deps:** Rich callback surface includes `FileChanged`, `InclusionDirective`, `MacroDefined`, `SourceRangeSkipped`, `If`/`Elif`/`Else`/`Endif`, module callbacks, pragma callbacks, and newer embed-related hooks using `LexEmbedParametersResult`. Depends on `SourceLocation`, `SourceManager`, `IdentifierInfo`, `MacroDefinition`, `ModuleLoader`, `PragmaIntroducerKind`, and LLVM containers/function refs.
- **Integration / risks / study notes:** `PPChainedCallbacks` forwards nearly every event to both children and ORs skip decisions for missing include/embed files, so ordering matters for side effects. Lifetime management is notable: `releasePreservedDescendants` and `releaseIfPreserved` let callers detach owned callback subtrees safely. `HasInclude` and some destructors are only declared here, so behavior details live elsewhere.
