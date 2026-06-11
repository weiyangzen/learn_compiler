# Research: sources/llvm-project/clang/lib/Format/MacroExpander.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/MacroExpander.cpp`
Purpose: parses configured macro definitions and expands matching macro calls into synthetic `FormatToken` sequences annotated with macro-expansion provenance.

Important symbols/configuration:
- `MacroExpander::Definition`: parsed macro form with `Name`, `Params`, `Body`, `ArgMap`, `ObjectLike`.
- `DefinitionParser`: tiny parser over formatter tokens for style-provided macro-definition strings.
- `MacroExpander` constructor parses all configured macros into `ObjectLike` or arity-indexed `FunctionLike` maps.
- `expand(...)`: substitutes arguments once, copies macro-body tokens as hidden tokens, and sets `MacroCtx` roles plus expansion boundary counters.

Dependencies:
- `Macros.h`, `FormatTokenLexer`, `Encoding.h`.
- clang `SourceManager`, `Lexer`, `IdentifierTable`.
- style-provided macro definition strings.

Integration role:
- Provides formatter-local macro semantics without invoking the C preprocessor.
- Supplies inserted expanded token streams for parsing/annotation while retaining linkage to original call tokens.

Risks:
- Deliberately limited model: no recursion, stringification, token concatenation, variadics, or repeated argument expansion.
- Invalid macro definitions are silently discarded.
- “Expand each argument at most once” can diverge from real macro semantics but avoids conflicting formatting inferences.

Study notes:
- This is a formatter approximation layer, not a general preprocessor.
- The macro-context tagging (`MR_ExpandedArg`, `MR_Hidden`) is the important output for later reconstruction.
